# Backup lógico com pg_dump e retenção segura

Guia genérico para um **backup provisório**: quando um servidor PostgreSQL não tem nenhum backup e a solução definitiva (por exemplo, [pgBackRest](backups-pgbackrest.md) com arquivo de WAL) ainda demora, um `pg_dump` diário, corrido **a partir de outro servidor**, protege os dados já, sem reiniciar nada.

> Os endereços são marcadores: `IP_SERVIDOR` (o servidor a copiar) e `IP_ORIGEM` (o servidor que corre o backup).

## Índice
- [1. pg_dump ou pgBackRest](#1-pg_dump-ou-pgbackrest)
- [2. Utilizador só de leitura](#2-utilizador-só-de-leitura)
- [3. Atenção: RLS e large objects](#3-atenção-rls-e-large-objects)
- [4. No servidor que corre o backup](#4-no-servidor-que-corre-o-backup)
- [5. O que o script deve fazer](#5-o-que-o-script-deve-fazer)
- [6. Retenção segura](#6-retenção-segura)
- [7. Testar o restore](#7-testar-o-restore)

## 1. pg_dump ou pgBackRest

| | `pg_dump` (lógico) | pgBackRest (físico) |
| :--- | :--- | :--- |
| No servidor a copiar | Um utilizador, uma linha no `pg_hba.conf`, `reload` | `archive_mode` (**obriga a reiniciar**) e configuração |
| Recupera até | Ao momento do dump (ex.: ontem às 23:00) | Qualquer momento (PITR) |
| Restaurar | Uma base de cada vez, fácil | O cluster inteiro (ou bases selecionadas) |
| Tamanho grande | Lento | Incrementais rápidos |

Os dois não se excluem: manter o `pg_dump` diário depois de ligar o pgBackRest dá **duas proteções diferentes**.

## 2. Utilizador só de leitura

No servidor a copiar:

```bash
su - postgres -c "psql -c 'CREATE ROLE backup_dump LOGIN BYPASSRLS;'"
su - postgres -c "psql -c 'GRANT pg_read_all_data TO backup_dump;'"
su - postgres -c psql             # dentro: \password backup_dump  e depois  \q
su - postgres -c "psql -c 'SHOW hba_file;'"
echo 'host    all     backup_dump     IP_ORIGEM/32     scram-sha-256' >> <caminho do hba_file>
su - postgres -c "psql -c 'SELECT pg_reload_conf();'"
su - postgres -c "psql -c \"SELECT line_number, database, user_name, address, auth_method, error FROM pg_hba_file_rules WHERE user_name::text LIKE '%backup_dump%';\""
```

- **`pg_read_all_data`** (PostgreSQL 14+): lê todas as tabelas, vistas e sequências, sem poder alterar nada. É o mínimo de que o `pg_dump` precisa, sem dar superutilizador.
- O `reload` aplica o `pg_hba.conf` **sem reiniciar** e sem cortar ligações.
- No `pg_hba.conf` vale **a primeira linha que corresponder**: se já houver uma regra mais geral antes (ex.: toda a rede), é essa que conta. Confirmar com `pg_hba_file_rules`.

## 3. Atenção: RLS e large objects

- **Row level security:** o `pg_read_all_data` **não** ignora as políticas de RLS, e o `pg_dump` falha nas tabelas que as tenham. Por isso o utilizador leva **`BYPASSRLS`** (só um superutilizador o pode dar).
- **Large objects:** **não** são cobertos pelo `pg_read_all_data`. Antes de confiar no backup, contar em cada base:

```bash
for BD in $(psql -h IP_SERVIDOR -U backup_dump -d postgres -Atc "SELECT datname FROM pg_database WHERE datallowconn AND NOT datistemplate"); do
  echo "$BD: $(psql -h IP_SERVIDOR -U backup_dump -d "$BD" -Atc 'SELECT count(*) FROM pg_largeobject_metadata;')"
done
```

Qualquer número diferente de 0 obriga a rever a estratégia (permissões nos large objects ou outro utilizador).

## 4. No servidor que corre o backup

```bash
mkdir -p /var/lib/pgsql/backups
chown postgres:postgres /var/lib/pgsql/backups
chmod 700 /var/lib/pgsql/backups        # os dumps têm dados reais
pg_dump --version                        # versão maior >= à do servidor
```

Password no `.pgpass` do `postgres`, nunca no script. Correr `read -rs PGPW` sozinho (não fica no histórico) e depois:

```bash
printf 'IP_SERVIDOR:5432:*:backup_dump:%s\n' "$PGPW" >> /var/lib/pgsql/.pgpass; unset PGPW
chown postgres:postgres /var/lib/pgsql/.pgpass; chmod 600 /var/lib/pgsql/.pgpass
```

O `libpq` ignora o `.pgpass` se as permissões forem mais abertas do que `600`.

## 5. O que o script deve fazer

- **Globais** (utilizadores e permissões) sem passwords: `pg_dumpall --globals-only --no-role-passwords` (o utilizador de backup não pode ler as passwords).
- **Uma base de cada vez**, em formato *custom* comprimido: `pg_dump -Fc`. Permite restaurar uma base, ou uma tabela, sem as outras.
- Lista das bases tirada do servidor (`pg_database`, sem *templates*), para apanhar bases novas sem mexer no script.
- **Verificar cada dump** com `pg_restore --list` e escrever `OK` ou `ERRO` por base num log.
- `--lock-wait-timeout`, para desistir em vez de ficar preso atrás de um *lock* forte.
- `flock`, para não correrem dois ao mesmo tempo.
- Servidor por variável (`HOST=${HOST:-IP_SERVIDOR}`), para testar primeiro contra um servidor de testes.
- Agendar fora do horário de uso, e **só depois** de um primeiro backup à mão (para medir quanto tempo demora).

## 6. Retenção segura

O erro clássico:

```bash
find "$DEST" -mindepth 1 -maxdepth 1 -type d -mtime +7 -exec rm -rf {} +
```

Apaga tudo o que tem mais de 7 dias, **mesmo que os backups recentes tenham falhado**. Uma semana de falhas silenciosas e não sobra nenhum backup bom.

**Regra:** só apagar uma cópia antiga quando houver **N cópias boas mais recentes**. Exemplo, com uma marca `.ok` escrita só quando todas as bases do dia passaram na verificação:

```bash
MANTER=7
# pastas do tipo AAAA-MM-DD com a marca .ok, da mais recente para a mais antiga
mapfile -t BOAS < <(ls -1d "$DEST"/20??-??-??/ 2>/dev/null | sort -r | while read -r d; do [ -f "$d/.ok" ] && echo "$d"; done)
if [ "${#BOAS[@]}" -gt "$MANTER" ]; then
  LIMITE=${BOAS[$((MANTER-1))]}          # a 7.ª cópia boa mais recente
  for d in "$DEST"/20??-??-??/; do
    [[ "$d" < "$LIMITE" ]] && rm -rf -- "$d"
  done
fi
```

- Só apaga pastas **mais antigas** do que a 7.ª cópia boa mais recente.
- Se as últimas noites falharam, nada é apagado: as cópias falhadas ficam para análise, e as boas antigas continuam lá.
- Vigiar o espaço em disco, porque com falhas seguidas o espaço cresce.

## 7. Testar o restore

Um backup só conta depois de restaurado. Num servidor de testes, numa base **temporária**:

```bash
createdb -U postgres teste_restore
pg_restore -U postgres -d teste_restore --no-owner /caminho/AAAA-MM-DD/base.dump
psql -U postgres -d teste_restore -c "SELECT count(*) FROM <tabela>;"     # comparar com a origem
dropdb -U postgres teste_restore                                          # se forem dados reais, apagar no fim
```

## Ver também
- [Backups com pgBackRest](backups-pgbackrest.md)
- [Teste de restore numa VM](teste-restore-vm.md)
- [Replicação em streaming](replicacao-streaming.md)
