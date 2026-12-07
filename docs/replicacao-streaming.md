# Replicação em streaming (primário → réplica)

Guia genérico para pôr um PostgreSQL (16 a 18) a replicar para um segundo servidor, com **slot de replicação**, **limite de WAL** e **caminho de volta**. Baseado num ensaio feito durante o estágio, com Oracle Linux 9 e PostgreSQL 18.

> Os endereços são marcadores: `IP_PRIMARIO`, `IP_REPLICA`. O caminho dos dados (`PGDATA`) depende da instalação: `/var/lib/pgsql/data` no módulo do sistema (`dnf module install postgresql:18`), `/var/lib/pgsql/18/data` nos pacotes PGDG. Confirmar sempre com `SHOW data_directory;` e `SHOW hba_file;`.

## Índice
- [1. Como funciona](#1-como-funciona)
- [2. Assíncrona ou síncrona](#2-assíncrona-ou-síncrona)
- [3. Slot e max_slot_wal_keep_size](#3-slot-e-max_slot_wal_keep_size)
- [4. Antes de começar: versões iguais e bloqueadas](#4-antes-de-começar-versões-iguais-e-bloqueadas)
- [5. Passos](#5-passos)
- [6. Verificar](#6-verificar)
- [7. Recuo](#7-recuo)
- [8. Mudar parâmetros com réplicas: a ordem importa](#8-mudar-parâmetros-com-réplicas-a-ordem-importa)

## 1. Como funciona

O primário escreve cada alteração no **WAL** (*write-ahead log*). A réplica liga-se ao primário com um utilizador de replicação, recebe o WAL em contínuo (*streaming*) e aplica-o. A réplica fica **só de leitura** (`pg_is_in_recovery() = t`) e pode ser promovida a primário se o primário falhar.

A réplica começa com uma cópia completa do primário, feita com o `pg_basebackup`.

## 2. Assíncrona ou síncrona

| | Assíncrona (por omissão) | Síncrona |
| :--- | :--- | :--- |
| Commit no primário | Confirma logo, sem esperar pela réplica | Espera que a réplica confirme |
| Se a réplica cair | O primário continua normalmente | **Com uma só réplica síncrona, os commits param** até ela voltar |
| Se o primário morrer | Podem perder-se os últimos segundos de transações | Não se perde nada confirmado |
| Configuração | Nada a fazer | `synchronous_standby_names` |

**Com dois servidores, a assíncrona é a escolha segura para começar.** Muitos guias usam a síncrona com uma só réplica, mas aí a réplica passa a ser um ponto único de falha para as escritas.

A síncrona faz mais sentido com **três ou mais** servidores e quorum, por exemplo:

```
synchronous_standby_names = 'ANY 1 (no1, no2, no3)'
```

Assim, basta uma réplica qualquer confirmar, e a queda de uma não bloqueia o primário.

## 3. Slot e max_slot_wal_keep_size

**Sem slot**, o primário recicla o WAL quando já não precisa dele. Se a réplica estiver parada (manutenção, falha de rede) e o primário apagar WAL que ela ainda não recebeu, a réplica fica sem forma de recuperar e tem de ser refeita com um `pg_basebackup` novo.

**Com slot**, o primário guarda o WAL até a réplica o confirmar. O risco passa a ser o contrário: uma réplica parada muito tempo faz o WAL acumular **até encher o disco do primário**, e aí cai o primário.

**`max_slot_wal_keep_size`** põe um teto a esse WAL. Se for ultrapassado, o slot é invalidado (a réplica tem de ser refeita), mas o primário fica protegido.

```sql
ALTER SYSTEM SET max_slot_wal_keep_size = '10GB';   -- ajustar ao espaço livre
```

O estado vê-se em `pg_replication_slots.wal_status`: `reserved` (dentro do limite), `extended`, `unreserved` (perto de perder WAL) e `lost` (slot invalidado).

## 4. Antes de começar: versões iguais e bloqueadas

- Primário e réplica têm de ter a **mesma versão maior** (ex.: 18). É boa prática terem também a mesma versão menor (ex.: 18.7).
- Bloquear as versões com o `versionlock` do `dnf`, para um `dnf upgrade` não atualizar um servidor e não o outro:

```bash
dnf install -y 'dnf-command(versionlock)'
dnf versionlock add postgresql postgresql-server postgresql-private-libs pgbackrest
dnf versionlock list
```

- Para atualizar mais tarde: `dnf versionlock delete <pacote>`, atualizar **primeiro a réplica**, depois o primário, e voltar a bloquear.
- Pacotes que dependem de outro sistema (por exemplo, o agente de monitorização, que tem de ser compatível com a versão do servidor de monitorização) podem ficar de fora com `dnf upgrade --exclude='nome*'` e ser bloqueados até se decidir.

## 5. Passos

### 5.1 No primário: confirmar valores

```bash
su - postgres -c "psql -c 'SHOW hba_file;' -c 'SHOW wal_level;' -c 'SHOW max_wal_senders;' -c 'SHOW data_checksums;'"
```

Esperado: `wal_level = replica` e `max_wal_senders` > 0 (valores por omissão a partir do PostgreSQL 10).

### 5.2 No primário: `pg_hba.conf`

```bash
cp -p $PGDATA/pg_hba.conf /root/pg_hba.conf.antes_replicacao
echo 'host    replication     rep_user        IP_REPLICA/32           scram-sha-256' >> $PGDATA/pg_hba.conf
```

- Aceitar o utilizador de replicação **só a partir do IP da réplica**, não da rede toda.
- `all` na coluna da base de dados **não** inclui `replication`: é preciso uma linha própria.
- No `pg_hba.conf` vale **a primeira linha que corresponder**.

### 5.3 No primário: utilizador, limite, reinício e slot

```bash
su - postgres -c "createuser --replication -P rep_user"
su - postgres -c "psql -c \"ALTER SYSTEM SET max_slot_wal_keep_size = '10GB';\""
systemctl restart postgresql
su - postgres -c "psql -c \"SELECT pg_create_physical_replication_slot('slot_replica');\""
su - postgres -c "psql -c \"SELECT line_number, database, user_name, address, auth_method, error FROM pg_hba_file_rules WHERE database::text LIKE '%replication%';\""
```

`pg_hba_file_rules` mostra as regras tal como o PostgreSQL as leu. A coluna `error` tem de estar vazia: é assim que se apanha um erro de escrita antes de alguém ficar sem acesso.

### 5.4 Na réplica: `mv` em vez de `rm`

```bash
systemctl stop postgresql
systemctl is-active postgresql          # tem de dizer inactive
mv $PGDATA ${PGDATA}.antiga
su - postgres -c "pg_basebackup -R -h IP_PRIMARIO -U rep_user -D $PGDATA -S slot_replica -P"
systemctl start postgresql
```

- Muitos guias apagam os dados da réplica (`rm -rf`). Com **`mv`**, se o `pg_basebackup` falhar, volta-se atrás em segundos. Apaga-se a pasta antiga dias depois, quando a réplica estiver estável.
- `-R` cria o `standby.signal` e escreve o `primary_conninfo` no `postgresql.auto.conf`; com `-S`, escreve também o `primary_slot_name`.
- Se a réplica tinha backups agendados (cron), desligá-los antes: a configuração de backup de um primário não serve numa réplica.

## 6. Verificar

```bash
# primário
su - postgres -c "psql -c 'SELECT client_addr, state, sync_state FROM pg_stat_replication;'"   # streaming | async
su - postgres -c "psql -c 'SELECT slot_name, active, wal_status FROM pg_replication_slots;'"    # t | reserved
# réplica
su - postgres -c "psql -Atc 'SELECT pg_is_in_recovery();'"                                       # t
```

Teste funcional: criar uma tabela no primário, lê-la na réplica, e confirmar que um `INSERT` na réplica dá erro de *read-only*. Apagar a tabela no fim.

## 7. Recuo

- **Réplica:** parar, `mv $PGDATA ${PGDATA}.falhada`, `mv ${PGDATA}.antiga $PGDATA`, arrancar, e repor o cron se foi desligado.
- **Primário:** `SELECT pg_drop_replication_slot('slot_replica');` (um slot sem réplica continua a guardar WAL até ao limite) e repor o `pg_hba.conf` com `pg_reload_conf()`.

## 8. Mudar parâmetros com réplicas: a ordem importa

Alguns parâmetros (`max_connections`, `max_worker_processes`, `max_wal_senders`, `max_prepared_transactions`, `max_locks_per_transaction`) **não podem ser menores na réplica do que no primário**: se forem, a réplica não arranca ou para a recuperação.

- **Para subir:** primeiro as réplicas, depois o primário.
- **Para descer:** primeiro o primário, depois as réplicas.

Exemplo de uma janela com um só reinício, que também ativa o arquivo de WAL:

```bash
cp -p $PGDATA/postgresql.auto.conf /root/postgresql.auto.conf.antes_janela
su - postgres -c "psql -c 'ALTER SYSTEM SET max_connections = 300;'"
su - postgres -c "psql -c \"ALTER SYSTEM SET archive_mode = on;\" -c \"ALTER SYSTEM SET archive_command = '/bin/true';\""
time systemctl restart postgresql          # mede a paragem
```

- `archive_command = '/bin/true'` liga o arquivo sem enviar nada. Mais tarde troca-se pelo comando real (ex.: pgBackRest) **só com um `reload`**, sem novo reinício. O `archive_mode` é que obriga a reiniciar.
- **Recuo:** se o servidor não arrancar, **não dá para usar `ALTER SYSTEM RESET`** (não há onde correr SQL). Repõe-se o ficheiro:

```bash
cp -p /root/postgresql.auto.conf.antes_janela $PGDATA/postgresql.auto.conf
systemctl start postgresql
```

- Ensaiar a janela primeiro num laboratório, com `time`, para saber quanto tempo o serviço vai estar parado.

## Ver também
- [Backups com pgBackRest](backups-pgbackrest.md)
- [Backup lógico com pg_dump e retenção segura](backup-pg-dump.md)
- Documentação oficial: *High Availability, Load Balancing, and Replication* (capítulo 26) e `pg_basebackup`.
