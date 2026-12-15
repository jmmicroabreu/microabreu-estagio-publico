# Servidor de backups pgBackRest com cópia cifrada para um NAS

Como montar, num servidor próprio, o **repositório central** do pgBackRest (*repository host*) para um primário com réplica, com uma **segunda cópia num NAS por SFTP**. Inclui os problemas encontrados na instalação real e a ordem que funcionou. Oracle Linux 9.9, PostgreSQL 18 e pgBackRest 2.60.1.

Complementa [Backups com pgBackRest](backups-pgbackrest.md) (um só servidor) e [Restore e failover com um servidor de backups](restore-e-failover-pgbackrest.md) (os testes). Não inclui endereços, nomes de máquinas, contas nem segredos reais: use os seus no lugar de `<...>`.

## Índice
- [1. Desenho](#1-desenho)
- [2. Preparar o servidor de backups](#2-preparar-o-servidor-de-backups) (inclui a [firewall](#24-firewall-e-ssh))
- [3. Ligar os servidores de base de dados (repo1)](#3-ligar-os-servidores-de-base-de-dados-repo1)
- [4. Segunda cópia no NAS (repo2)](#4-segunda-cópia-no-nas-repo2)
- [5. Agendamento](#5-agendamento)
- [6. Limpar um ambiente de testes](#6-limpar-um-ambiente-de-testes)
- [7. Lições](#7-lições)

## 1. Desenho

```
 PRIMARIO ──WAL (archive-push, assíncrono)──►┐
 REPLICA  ◄──backup (backup-standby=prefer)──┤  SERVIDOR_BACKUPS ──SFTP, cifrado──► NAS
          ◄────── SSH nos dois sentidos ─────┘  repo1 (cifrado)                     repo2 (outra passphrase)
```

- Os servidores de base de dados **nunca guardam os próprios backups**: é o servidor de backups que os vai buscar por SSH.
- Duas placas no servidor de backups: uma na **rede interna** do PostgreSQL (sem gateway, `ipv4.never-default yes`) e outra com saída para a Internet, para as atualizações e o NAS.
- O IP que o NAS (ou a firewall dele) tem de autorizar é o **IP público de saída** (`curl ifconfig.me`), não o IP privado da placa.

## 2. Preparar o servidor de backups

**Ordem:** rede → `dnf update` (e `reboot` se mudar o kernel) → pgBackRest.

### 2.1 Instalar o pgBackRest (Oracle Linux 9.9)

O pgBackRest vem do repositório PGDG, só da parte "common". No Oracle Linux 9.9 o endereço do repositório usa `rhel-$releasever_major.$releasever_minor` e o *minor* fica vazio (erro 404). Fixar `rhel-9`:

```bash
dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86_64/pgdg-redhat-repo-latest.noarch.rpm
cp /etc/yum.repos.d/pgdg-redhat-all.repo /root/pgdg-redhat-all.repo.bak
sed -i 's/rhel-\$releasever_major\.\$releasever_minor-/rhel-9-/' /etc/yum.repos.d/pgdg-redhat-all.repo
dnf config-manager --set-disabled 'pgdg1*'                     # só fica o pgdg-common
dnf config-manager --save --setopt='pgdg-common.includepkgs=pgbackrest*,pgdg-libssh2*'
dnf clean metadata && dnf install -y pgbackrest
dnf versionlock add pgbackrest                                 # mesma versão em todos os servidores
```

- Sem o `pgdg-libssh2` no `includepkgs`, a instalação falha com `filtered out by exclude filtering`.
- Não criar ficheiros em `/etc/dnf/vars/` para o *minor*: afetam o sistema todo.
- Se uma atualização do pacote do repositório deixar um `.rpmnew`, repetir a correção.

### 2.2 Disco do repositório

Disco próprio em LVM + XFS. Antes de montar, tornar o **ponto de montagem vazio imutável**: se um dia o disco não montar, o pgBackRest falha com erro em vez de encher o disco do sistema.

```bash
pvcreate /dev/<disco> && vgcreate backupvg /dev/<disco>
lvcreate -l 90%FREE -n backups backupvg                        # 10 % livres para crescer ou snapshots
mkfs.xfs /dev/backupvg/backups
mkdir -p /backups && chattr +i /backups                        # com o disco DESMONTADO
echo '/dev/mapper/backupvg-backups /backups xfs defaults,nofail 0 0' >> /etc/fstab
systemctl daemon-reload && mount -a && df -h /backups
```

### 2.3 Utilizador, pastas e configuração

```bash
id pgbackrest || useradd -m -s /bin/bash pgbackrest
mkdir -p /backups/pgbackrest /var/log/pgbackrest /var/spool/pgbackrest
chown pgbackrest:pgbackrest /backups/pgbackrest /var/log/pgbackrest /var/spool/pgbackrest
chmod 750 /backups/pgbackrest
mv /etc/pgbackrest.conf /etc/pgbackrest.conf.original          # o exemplo do pacote
mkdir -p /etc/pgbackrest && touch /etc/pgbackrest/pgbackrest.conf
chown root:pgbackrest /etc/pgbackrest /etc/pgbackrest/pgbackrest.conf
chmod 750 /etc/pgbackrest && chmod 640 /etc/pgbackrest/pgbackrest.conf
restorecon -Rv /backups /var/log/pgbackrest /var/spool/pgbackrest /etc/pgbackrest   # SELinux ativo
```

### 2.4 Firewall e SSH

O servidor de backups tem chaves para os servidores de base de dados e para o NAS: o SSH exposto à Internet é o maior risco. Numa VM nova, confirmar que o `firewalld` está ligado (no ensaio estava desligado e o SSH já tinha centenas de tentativas de login vindas de fora).

```bash
rpm -q firewalld || dnf install -y firewalld
systemctl enable --now firewalld
nmcli con mod <placa interna> connection.zone internal      # SSH para os servidores de BD pela rede interna
nmcli con up <placa interna>
firewall-cmd --permanent --zone=public --remove-service=cockpit   # se não for usado
firewall-cmd --reload
firewall-cmd --list-all --zone=public
```

Na interface pública, por ordem de preferência:

1. **VPN** para a administração e o SSH fechado na interface pública.
2. Se todos os administradores tiverem IP fixo: SSH só a partir desses IPs (*rich rule* com `source address="<IP>/32" service name="ssh" accept` e `--remove-service=ssh`).
3. Se acederem de sítios variados (o nosso caso): SSH aberto, mas **só por chave** (`PasswordAuthentication no`, `PermitRootLogin prohibit-password`) e com `fail2ban` no `sshd`.

Testar sempre o login numa **segunda sessão** antes de fechar a primeira.

## 3. Ligar os servidores de base de dados (repo1)

1. **Chaves SSH `ed25519` sem passphrase nos dois sentidos:** `pgbackrest` (servidor de backups) ↔ `postgres` (cada servidor de base de dados). Só as públicas se copiam. Testar com `-o StrictHostKeyChecking=accept-new`, porque o `su -c "ssh ..."` não consegue perguntar pela chave de host.
2. **Passphrase do repositório** (`openssl rand -base64 48`), guardada em dois sítios fora do servidor. **Definir antes do `stanza-create`**: depois não se liga a cifra sem recriar o repositório.
3. Servidor de backups, `/etc/pgbackrest/pgbackrest.conf`:
   ```ini
   [global]
   repo1-path=/backups/pgbackrest
   repo1-retention-full=4
   repo1-cipher-type=aes-256-cbc
   repo1-cipher-pass=<passphrase do repo1>
   compress-type=zst
   start-fast=y
   backup-standby=prefer
   log-level-file=detail

   [main]
   pg1-host=<primario>
   pg1-path=/var/lib/pgsql/data
   pg2-host=<replica>
   pg2-path=/var/lib/pgsql/data
   ```
4. Primário e réplica (igual nos dois), `/etc/pgbackrest/pgbackrest.conf` (`root:postgres`, `640`):
   ```ini
   [global]
   repo1-host=<servidor de backups>
   repo1-host-user=pgbackrest
   compress-type=zst
   archive-async=y
   archive-push-queue-max=5GiB
   log-level-file=detail

   [main]
   pg1-path=/var/lib/pgsql/data
   ```
   - `compress-type=zst` também aqui: são os servidores de base de dados que comprimem os WAL.
   - `archive-async` com limite: se o servidor de backups cair, o `pg_wal` não enche. Passado o limite, os WAL são descartados do arquivo e fica um buraco até ao próximo backup completo. Vigiar `pg_stat_archiver.failed_count`.
   - A pasta `/var/spool/pgbackrest` tem de existir e ser do `postgres`.
5. `archive_mode = on` e `archive_command = 'pgbackrest --stanza=main archive-push %p'` nos dois servidores (o `archive_mode` pede reinício; réplica primeiro).
6. No servidor de backups, como `pgbackrest`, **logo a seguir** à mudança da configuração dos nós:
   ```bash
   pgbackrest --stanza=main stanza-create
   pgbackrest --stanza=main check                 # sem saída = ok
   pgbackrest --stanza=main --type=full backup
   pgbackrest info                                # status: ok, cipher: aes-256-cbc
   ```
7. **Restore de teste** para uma pasta à parte, com `--archive-mode=off` (ver [Restore e failover](restore-e-failover-pgbackrest.md)).

Resultado no ensaio: base de 38 MB → 4,6 MB no repositório (`zst` + cifra) em cerca de 5 s.

## 4. Segunda cópia no NAS (repo2)

O SFTP do pgBackRest autentica **só por chave**. Até haver chave, o NAS só se testa à mão (`sftp -P <porta> <conta>@<nas>`).

1. Chave privada do NAS em `/home/pgbackrest/.ssh/<chave>` (`600`).
2. Chave de host do NAS no `known_hosts` do `pgbackrest`. Com porta diferente da 22, o `ssh-keyscan -p <porta>` grava a linha como `[<nas>]:<porta>`, e o pgBackRest procura o nome simples: corrigir a linha para `<nas>`.
3. Servidor de backups, acrescentar ao `[global]` (passphrase **diferente** da do repo1):
   ```ini
   repo2-type=sftp
   repo2-sftp-host=<nas>
   repo2-sftp-host-port=<porta>
   repo2-sftp-host-user=<conta>
   repo2-sftp-private-key-file=/home/pgbackrest/.ssh/<chave>
   repo2-sftp-known-host=/home/pgbackrest/.ssh/known_hosts
   repo2-sftp-host-key-hash-type=sha1
   repo2-path=/<pasta>/pgbackrest
   repo2-retention-full=8
   repo2-cipher-type=aes-256-cbc
   repo2-cipher-pass=<passphrase do repo2>
   ```
   Sem `repo2-sftp-host-key-hash-type` o pgBackRest dá o erro `[037]`.
4. Primário e réplica, acrescentar `repo2-host=<servidor de backups>` e `repo2-host-user=pgbackrest`, para o arquivo de WAL chegar também ao repo2.
5. `stanza-create`, `check` e o primeiro completo só no repo2: `pgbackrest --stanza=main --repo=2 --type=full backup`.
6. Se a chave do NAS for renovada periodicamente, registar a data e pôr um lembrete; depois de trocar, `pgbackrest --stanza=main --repo=2 check`.

Resultado no ensaio: o mesmo backup de 4,6 MB em cerca de 164 s pela Internet.

## 5. Agendamento

Crontab do `pgbackrest` no servidor de backups, fora do horário de trabalho, com o repo2 meia hora depois:

```cron
0 20 * * 0    /usr/bin/pgbackrest --stanza=main --type=full backup
0 20 * * 1-6  /usr/bin/pgbackrest --stanza=main --type=incr backup
30 20 * * 0   /usr/bin/pgbackrest --stanza=main --repo=2 --type=full backup
30 20 * * 1-6 /usr/bin/pgbackrest --stanza=main --repo=2 --type=incr backup
```

- Os WAL continuam a ser arquivados a toda a hora; com `archive_timeout = 5min` há sempre um WAL fechado a cada 5 minutos, mesmo com pouca atividade.
- Desligar os crons antigos dos servidores de base de dados (se tinham repositório local).

## 6. Limpar um ambiente de testes

Quando a stanza de ensaio deixar de ser precisa:

1. Tirar as linhas dessa stanza do cron (guardar uma cópia antes).
2. No `archive_command` dos servidores, mudar para a stanza nova ou para `/bin/true` com `pg_reload_conf()`. **Nunca deixar o `archive_command` vazio com `archive_mode = on`**: os WAL acumulam-se até encher o disco.
3. No servidor de backups:
   ```bash
   pgbackrest --stanza=main stop
   pgbackrest --stanza=main --repo=1 stanza-delete
   pgbackrest --stanza=main --repo=2 stanza-delete
   ```
   O `stanza-delete` exige o `stop` antes; confirmar na documentação quando é preciso `--force`.
4. Apagar as bases e pastas de teste (incluindo as de restores).

## 7. Lições

1. PGDG no Oracle Linux 9.9: fixar `rhel-9` no `pgdg-common` e incluir o `pgdg-libssh2` no `includepkgs`.
2. `chattr +i` no ponto de montagem vazio, antes de montar, e `nofail` no `fstab`.
3. A passphrase define-se **antes** do `stanza-create`. Repo1 e repo2 com passphrases diferentes, guardadas fora do servidor.
4. `su -c "ssh ..."` não responde à pergunta da chave de host: `StrictHostKeyChecking=accept-new`.
5. SFTP: `repo2-sftp-host-key-hash-type` é obrigatório (`[037]`) e o `known_hosts` tem de ter o nome simples do NAS.
6. Para subir o `max_connections`, réplica primeiro e depois o primário (numa réplica não pode ser menor do que no primário).
7. Ligar o `firewalld` logo no início e proteger o SSH na interface pública (VPN, IPs fixos ou só chave com `fail2ban`) antes de pôr chaves no servidor.
8. Correr os comandos de limpeza um a um: se o `cp` do `root` tiver o alias `cp -i`, numa colagem em bloco a linha seguinte é lida como resposta.
