# HammerDB

## O que é

O **HammerDB** é uma ferramenta gratuita e de código aberto para fazer **testes de carga (benchmarks)** a bases de dados. Funciona com PostgreSQL, Oracle, SQL Server, MySQL, MariaDB e Db2. É mantido pela TPC (*Transaction Processing Performance Council*).

Simula muitos utilizadores a trabalhar ao mesmo tempo e mede quantas transações a base de dados aguenta.

## Conceitos principais

- **Dois tipos de teste:**
  - **TPROC-C**: carga **OLTP** (muitas transações pequenas). Simula uma empresa de armazéns que recebe encomendas. É baseado no TPC-C. É o tipo de carga da maioria das aplicações de gestão.
  - **TPROC-H**: carga **analítica** (consultas grandes, relatórios). Baseado no TPC-H.
- **Warehouses (armazéns).** Definem o tamanho dos dados. Cada armazém ocupa cerca de **100 MB**. 100 armazéns ≈ 10 GB.
- **Virtual Users (VU).** Utilizadores simulados, cada um numa ligação à BD. Regra prática: não usar mais VUs do que armazéns.
- **Resultados:**
  - **NOPM** (*New Orders Per Minute*): a métrica principal. Serve para comparar entre bases de dados diferentes.
  - **TPM** (*Transactions Per Minute*): transações por minuto, segundo o próprio PostgreSQL. Só serve para comparar testes no mesmo tipo de BD.
- **Rampup e duration.** *Rampup*: minutos de aquecimento (não contam). *Duration*: minutos de medição.
- **Timed vs test.** O driver *test* mostra o que cada VU faz (para verificar). O driver *timed* é o que dá resultados.
- **Interfaces:** GUI, linha de comandos (`hammerdbcli`) e web (`hammerdbws`). A CLI é a melhor para os nossos servidores sem ambiente gráfico.

## Ligação ao estágio

- Dá **números** para saber se o cluster aguenta a carga real, e quanto.
- Permite comparar **antes e depois** de uma mudança:
  - antes e depois da **replicação** entre dois servidores;
  - ligação direta ao PostgreSQL (5432) vs pelo **PgBouncer**;
  - com e sem `firewalld` ativa;
  - com o pgBackRest a fazer backup durante o teste;
  - mudanças no `postgresql.conf` (`shared_buffers`, `work_mem`, etc.);
  - disco do sistema vs disco DATA de 300 GB.
- Testar se as medidas funcionam é uma exigência da NIS2 (ver [nis2.md](nis2.md)).

## Cuidados antes de começar

- **Nunca correr em produção.** Só em servidores de teste ou numa VM de restore.
- Criar uma **base de dados própria** (`tpcc`) e um utilizador próprio (`tpcc`). Não usar bases de dados com dados reais.
- **WAL e backups.** O teste gera muito WAL. Com `archive_mode = on`, tudo vai para o repositório do pgBackRest. Ver o espaço livre antes e depois (`df -h /var/lib/pgsql`, `pgbackrest info`). No fim, apagar a BD `tpcc`.
- **Combinar com a equipa** antes de carregar um servidor partilhado.
- Começar pequeno: **10 armazéns** (~1 GB).
- Correr o HammerDB **noutra máquina** (ex.: outro servidor ou uma VM). Se correr no próprio nó, o HammerDB come CPU à BD e os números ficam piores.
- Não guardar passwords no GitHub. No script, usar uma variável de ambiente.

## Passo a passo: TPROC-C contra um servidor de teste

### 1. Instalar o HammerDB na máquina cliente

```bash
# Descarregar o .tar.gz mais recente para Linux em https://github.com/TPC-Council/HammerDB/releases
cd /opt
tar xzf HammerDB-*-Prod-Lin-*.tar.gz      # ajustar ao nome do ficheiro
cd HammerDB-*/

# O HammerDB precisa da biblioteca cliente do PostgreSQL (libpq)
dnf install -y postgresql            # já traz a libpq
./hammerdbcli                         # testar; sair com "exit"
```

Dentro da CLI, `librarycheck` confirma se a libpq foi encontrada.

### 2. Preparar o PostgreSQL no servidor

```bash
su - postgres -c "psql -c \"CREATE ROLE tpcc LOGIN;\""
su - postgres -c "psql"     # e depois: \password tpcc
su - postgres -c "psql -c \"CREATE DATABASE tpcc OWNER tpcc;\""
```

O `pg_hba.conf` tem de aceitar a rede da máquina cliente com `scram-sha-256`. Se a `firewalld` estiver ativa, a porta 5432 tem de estar aberta para a máquina cliente.

> O HammerDB também consegue criar a BD e o utilizador sozinho (com `pg_superuser`). Aqui fazemos à mão para não dar a password do `postgres` ao script.

### 3. Script para criar o schema (`build.tcl`)

```tcl
puts "A criar o schema TPROC-C"
dbset db pg
dbset bm TPC-C
diset connection pg_host <IP-do-servidor>
diset connection pg_port 5432
diset connection pg_sslmode disable
diset tpcc pg_user tpcc
diset tpcc pg_pass $::env(TPCC_PASS)
diset tpcc pg_dbase tpcc
diset tpcc pg_count_ware 10
diset tpcc pg_num_vu 4
diset tpcc pg_storedprocs true
buildschema
waittocomplete
```

```bash
export TPCC_PASS='...'        # escrever à mão; não guardar em ficheiro
./hammerdbcli auto build.tcl
```

Notas:
- `pg_storedprocs true` usa procedimentos (*procedures*), que existem desde o PostgreSQL 11. É o recomendado.
- Se o build se queixar de já existir BD/utilizador, ver as opções `pg_superuser`/`pg_defaultdbase` no manual.
- No fim, confirmar: `psql -h <IP> -U tpcc tpcc -c "\dt"` deve mostrar 9 tabelas (`warehouse`, `district`, `customer`, `orders`, `new_order`, `order_line`, `item`, `stock`, `history`).

### 4. Script para correr o teste (`run.tcl`)

```tcl
puts "A correr o TPROC-C"
dbset db pg
dbset bm TPC-C
diset connection pg_host <IP-do-servidor>
diset connection pg_port 5432
diset tpcc pg_user tpcc
diset tpcc pg_pass $::env(TPCC_PASS)
diset tpcc pg_dbase tpcc
diset tpcc pg_storedprocs true
diset tpcc pg_driver timed
diset tpcc pg_rampup 2
diset tpcc pg_duration 5
diset tpcc pg_allwarehouse true
diset tpcc pg_timeprofile true
loadscript
vuset vu 4
vuset logtotemp 1
vucreate
vurun
waittocomplete
```

```bash
./hammerdbcli auto run.tcl
```

O resultado aparece no fim, numa linha do tipo:
`TEST RESULT : System achieved X NOPM from Y PostgreSQL TPM`

### 5. Repetir com mais utilizadores

Correr com 1, 2, 4, 8 e 10 VUs (mudar `vuset vu`). Apontar os NOPM numa tabela. O ponto onde o NOPM deixa de subir é o limite do servidor. Com 4 cores, deve ser perto de 4 a 8 VUs.

| VUs | NOPM | TPM | CPU (%) | Notas |
| ---: | ---: | ---: | ---: | :--- |
| 1 | | | | |
| 2 | | | | |
| 4 | | | | |
| 8 | | | | |

Enquanto corre, ver no nó: `top`, `vmstat 5`, `iostat -x 5` (pacote `sysstat`).

### 6. Testar pelo PgBouncer

Trocar `pg_port 5432` pela porta do PgBouncer (ex.: 6432) e repetir. Atenção:
- com `pool_mode = transaction`, as *stored procedures* funcionam, mas convém confirmar;
- o tamanho do pool (`default_pool_size`) tem de chegar para os VUs.

> **Atenção: o PgBouncer não faz failover.** Só faz *pooling* de ligações. Não troca para uma réplica se o primário cair, nem distribui leituras pelas réplicas. Para a alta disponibilidade é preciso juntar outra peça: por exemplo PgBouncer + Pgpool-II, ou o **Patroni**.

### 7. Limpar

```bash
su - postgres -c "psql -c \"DROP DATABASE tpcc;\""
su - postgres -c "psql -c \"DROP ROLE tpcc;\""
su - postgres -c "pgbackrest --stanza=main info"     # ver o espaço do repositório
```

## Próximos passos práticos

1. Ler o manual do HammerDB (capítulos de *Quick Start* e *PostgreSQL TPROC-C*) em hammerdb.com/docs.
2. Combinar com a equipa qual máquina corre o HammerDB e quando.
3. Fazer o primeiro teste com 10 armazéns e 4 VUs num servidor de teste.
4. Preencher a tabela de VUs, e depois repetir pelo PgBouncer.
5. Guardar os resultados e os scripts (sem passwords) num repositório.

## Fontes

- [HammerDB: release notes 4.12](https://www.hammerdb.com/docs4.12/ch01s01.html)
- [EDB: How to Benchmark PostgreSQL Using HammerDB](https://www.enterprisedb.com/index.php/blog/how-to-benchmark-postgresql-using-hammerdb-open-source-tool)
- [HammerDB blog](https://hammerdb.com/blog)
