# Restore e failover com um servidor de backups (pgBackRest)

O que testar quando os backups do pgBackRest estão num **servidor de backups à parte** (*repository host*) e há um primário com uma réplica: recuperar até um minuto exato, recuperar **uma só base de dados** sem afetar as outras, e garantir que o arquivo de WAL e os backups continuam depois de um failover.

Pressupõe os backups configurados como em [Backups com pgBackRest](backups-pgbackrest.md) e a replicação como em [Replicação em streaming](replicacao-streaming.md). Tudo foi testado num laboratório com três VMs (primário, réplica e servidor de backups), PostgreSQL 18 e pgBackRest 2.60.

## Índice
- [1. Montagem](#1-montagem)
- [2. Restore até um minuto exato (PITR)](#2-restore-até-um-minuto-exato-pitr)
- [3. Recuperar só uma base de dados](#3-recuperar-só-uma-base-de-dados)
- [4. Failover: o arquivo e os backups continuam](#4-failover-o-arquivo-e-os-backups-continuam)
- [5. Lista de verificação](#5-lista-de-verificação)

## 1. Montagem

```
 PRIMARIO  ──WAL (archive-push)──────────────►┐
 REPLICA   ◄──backup (backup-standby)─────────┤  SERVIDOR_BACKUPS (repository host)
           ◄──── SSH nos dois sentidos ───────┘  /var/lib/pgbackrest
```

Servidor de backups, `/etc/pgbackrest/pgbackrest.conf`:

```ini
[global]
repo1-path=/var/lib/pgbackrest
repo1-retention-full=4
compress-type=zst
start-fast=y
backup-standby=prefer
log-level-console=info
log-level-file=detail

[main]
pg1-host=IP_DO_PRIMARIO
pg1-path=/var/lib/pgsql/data
pg2-host=IP_DA_REPLICA
pg2-path=/var/lib/pgsql/data
```

Servidores de base de dados (primário e réplica):

```ini
[global]
repo1-host=IP_DO_SERVIDOR_BACKUPS
repo1-host-user=pgbackrest
compress-type=zst
log-level-console=info
log-level-file=detail

[main]
pg1-path=/var/lib/pgsql/data
```

E, **em todos** os servidores de base de dados (também na réplica):

```sql
ALTER SYSTEM SET archive_mode = 'on';                                         -- precisa de reinício
ALTER SYSTEM SET archive_command = 'pgbackrest --stanza=main archive-push %p';
-- só nas réplicas:
ALTER SYSTEM SET restore_command = 'pgbackrest --stanza=main archive-get %f "%p"';
```

Porquê cada escolha:

| Escolha | Porquê |
| :--- | :--- |
| `backup-standby=prefer` (e não `y`) | Com `y`, se não houver réplica (por exemplo, logo a seguir a um failover) o backup falha: `ERROR: [056]: unable to find standby cluster`. Com `prefer` usa a réplica quando existe e o primário quando não |
| `compress-type=zst` também nos servidores de base de dados | São eles que comprimem os WAL antes de os enviar |
| `archive_mode` e `archive_command` também na réplica | Numa réplica ficam inativos. Se ela for promovida, o arquivo continua sozinho |
| `restore_command` nas réplicas | Uma réplica atrasada vai buscar ao repositório os WAL que o primário já apagou, em vez de ter de ser refeita. Uma réplica criada com `pg_basebackup` **não** o tem; uma criada com `pgbackrest restore` tem |
| SELinux ativo nos servidores de base de dados | `setsebool -P postgresql_can_rsync on`, senão o `archive_command` não consegue usar o `ssh`. Testar com `pgbackrest check`, não com um `ssh` à mão (corre noutro contexto do SELinux) |

## 2. Restore até um minuto exato (PITR)

Feito **numa pasta à parte**, num servidor de base de dados (de preferência a réplica), sem tocar na pasta de dados verdadeira. O servidor vai buscar o backup e os WAL ao servidor de backups sozinho, por causa do `repo1-host`.

```bash
install -d -o postgres -g postgres -m 700 /var/lib/pgsql/restore_teste
su - postgres -c "pgbackrest --stanza=main --pg1-path=/var/lib/pgsql/restore_teste \
  --type=time --target='AAAA-MM-DD HH:MM:SS+00' --target-action=promote --archive-mode=off restore"
su - postgres -c "pg_ctl -D /var/lib/pgsql/restore_teste -o '-p 5433' -l /tmp/restore_teste.log start"
su - postgres -c "psql -p 5433 -c 'SELECT datname FROM pg_database ORDER BY 1;'"
```

- **`--archive-mode=off` é obrigatório.** Sem ele, a cópia promovida envia para o repositório WAL de uma timeline nova, misturados com os do primário.
- Os logs da cópia ficam em `<pasta>/log/` (o `logging_collector` vem ligado), não no ficheiro do `-l`. Procurar `recovery stopping before commit of transaction …` e `selected new timeline ID`.
- `recovery ended before configured recovery target was reached` quer dizer que não há nenhuma transação depois da hora pedida.
- Antes de repetir, confirmar com `pg_ctl -D <pasta> status` que não ficou uma cópia a correr (o pgBackRest recusa: `unable to restore while PostgreSQL is running`).

No fim:

```bash
su - postgres -c "pg_ctl -D /var/lib/pgsql/restore_teste stop"
rm -rf /var/lib/pgsql/restore_teste /tmp/restore_teste.log
```

## 3. Recuperar só uma base de dados

Cenário: várias bases no mesmo servidor (por exemplo, uma por cliente). Numa delas apagaram-se dados por engano; as outras continuaram a trabalhar. Repor o servidor inteiro para trás faria as outras perderem trabalho.

1. Anotar a hora antes do erro.
2. Restore do servidor inteiro **à parte**, até essa hora, como na secção 2 (porta 5433).
3. Copiar só essa base da cópia para uma **base nova** no primário (nunca por cima da original):
   ```bash
   su - postgres -c "pg_dump -p 5433 -Fc -d BASE -f /tmp/BASE.dump"
   su - postgres -c "createdb -h IP_DO_PRIMARIO BASE_recuperada"
   su - postgres -c "pg_restore -h IP_DO_PRIMARIO -d BASE_recuperada /tmp/BASE.dump"
   ```
4. Com quem usa a aplicação: trocar os nomes (`ALTER DATABASE … RENAME TO …`, com as ligações a essa base fechadas) ou copiar só as linhas apagadas.
5. Parar a cópia, apagar a pasta e **apagar o dump** (tem dados reais).

A ter em conta:
- O passo 2 restaura **todas** as bases. Com muitas bases, demora mais e precisa de disco livre para uma cópia inteira. Isto entra no dimensionamento do disco e no tempo de recuperação que se promete.
- Para o `pg_restore -h` no primário, o `~/.pgpass` do `postgres` na máquina onde corre precisa de uma linha para o primário.

## 4. Failover: o arquivo e os backups continuam

1. Primário parado; réplica promovida (`SELECT pg_promote();`).
2. **Arquivo:** o novo primário já tinha `archive_mode` e `archive_command`, por isso continua a arquivar sozinho, na timeline nova. O `pgbackrest check` avisa que não chega ao antigo primário, mas termina com `completed successfully`.
3. **Backups:** com `backup-standby=prefer`, o backup seguinte é tirado do primário (`unable to find a standby to perform the backup, using primary instead`). O aviso `a timeline switch has occurred … enabling delta checksum` é normal depois de uma promoção.
4. **Antigo primário como réplica do novo:**
   - Criar **primeiro** o slot no novo primário. Um slot criado depois de o WAL ter sido reciclado não o recupera.
   - `pg_rewind --target-pgdata=/var/lib/pgsql/data --source-server='host=NOVO_PRIMARIO user=postgres dbname=postgres' --write-recovery-conf`. Se o antigo primário parou de forma limpa antes da promoção, a resposta é `no rewind required`: basta o `standby.signal`, o `primary_conninfo` e o slot.
   - O `--write-recovery-conf` escreve o `primary_conninfo` com o utilizador do `pg_rewind`. Corrigir para o utilizador de replicação que o `pg_hba.conf` aceita, e acrescentar o `primary_slot_name`.
   - Se a réplica parar com `requested WAL segment … has already been removed`, falta-lhe o `restore_command` (ou aponta para a stanza errada). Corrigir e `SELECT pg_reload_conf();`: vai buscar os WAL em falta ao repositório e passa a `streaming`, sem reinício.
5. Backup incremental a partir da nova réplica, para confirmar que tudo voltou ao normal.

## 5. Lista de verificação

- [ ] `backup-standby=prefer` no servidor de backups.
- [ ] `compress-type=zst` no servidor de backups **e** nos servidores de base de dados.
- [ ] `archive_mode` e `archive_command` em **todos** os servidores de base de dados.
- [ ] `restore_command` nas réplicas, a apontar para a stanza certa.
- [ ] Slot de cada réplica criado antes de ser preciso.
- [ ] Stanza criada **antes** de apontar o `archive_command` para o servidor de backups.
- [ ] SELinux: `postgresql_can_rsync` ligado onde estiver ativo; `pgbackrest check` OK.
- [ ] Procedimentos ensaiados: PITR para uma pasta à parte e recuperação de uma só base.
- [ ] Ordem para desligar o laboratório: réplica, primário, servidor de backups. Para ligar: ao contrário. Com o servidor de backups em baixo, os WAL acumulam-se no primário.

## Ver também

- [Backups com pgBackRest](backups-pgbackrest.md)
- [Replicação em streaming](replicacao-streaming.md)
- [Teste de restore numa VM](teste-restore-vm.md)
