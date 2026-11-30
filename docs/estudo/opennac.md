# OpenNAC

## O que é

**NAC** quer dizer *Network Access Control*: controlo de acesso à rede. Um NAC decide **quem e o quê** se pode ligar à rede, e **a que parte** da rede fica ligado.

O **OpenNAC** é uma solução NAC de código aberto, criada pela empresa espanhola **OpenCloud Factory**. Há uma versão comunitária e a versão comercial *OpenNAC Enterprise*. É usado muito em Espanha e Portugal, por isso aparece com frequência em escolas, autarquias e empresas.

## Conceitos principais

- **802.1X.** É a norma para autenticar equipamentos antes de lhes dar rede. Tem três papéis:
  - *Supplicant*: o PC ou telemóvel que se quer ligar.
  - *Authenticator*: o switch ou o ponto de acesso Wi-Fi.
  - *Authentication server*: o servidor **RADIUS** (aqui, o OpenNAC).
- **RADIUS.** Protocolo que o switch usa para perguntar ao servidor "este equipamento pode entrar?". A resposta pode trazer a **VLAN** onde o equipamento deve ficar.
- **EAP.** Formas de autenticação dentro do 802.1X:
  - *EAP-TLS*: com certificado no equipamento (o mais seguro).
  - *PEAP / EAP-TTLS*: com utilizador e password (ex.: conta do AD).
- **MAB (MAC Authentication Bypass).** Para equipamentos que não sabem fazer 802.1X (impressoras, câmaras, telefones IP). O switch envia o endereço MAC como identificação. É menos seguro, porque um MAC pode ser copiado.
- **Atribuição dinâmica de VLAN.** Conforme quem é, o equipamento vai para uma VLAN diferente: professores, alunos, convidados, impressoras, quarentena.
- **Profiling / descoberta.** O NAC descobre que tipo de equipamento é (sistema operativo, fabricante) a partir de DHCP, SNMP, etc. Assim mantém um **inventário** automático.
- **Postura (compliance).** Verifica se o PC cumpre regras (antivírus ativo, sistema atualizado). Se não cumprir, vai para uma VLAN de **quarentena** até ser corrigido.
- **Portal cativo.** Página web onde os convidados se registam antes de terem internet.
- **Integrações.** Active Directory/LDAP, firewalls (incluindo WatchGuard, para regras por utilizador), SIEM para enviar eventos.

## Ligação ao estágio

- O NAC protege a rede **de acesso** (onde estão os PCs e os equipamentos). A infraestrutura PostgreSQL está numa rede de **servidores** (DMZ e rede interna das BD). O NAC não protege diretamente os nós, mas evita que um equipamento desconhecido chegue perto deles.
- A ideia é a mesma que já usamos no `pg_hba.conf`: só deixar entrar quem é conhecido, e cada um só na parte de que precisa. O NAC faz isto ao nível da rede; o `pg_hba.conf` ao nível da base de dados.
- Em organizações com muitos tipos de utilizadores (ex.: escolas), um NAC separa alunos, professores e serviços administrativos.
- Inventário de ativos e controlo de acessos são exigências da NIS2. O NAC ajuda nas duas.

## Próximos passos práticos

1. Ver se há OpenNAC (ou outro NAC) na rede onde se trabalha, e em que cenário.
2. Ler a documentação oficial do OpenNAC (OpenCloud Factory). Começar pela arquitetura e pela parte de 802.1X.
3. Rever as bases de rede: VLANs, trunks, RADIUS. Se faltar base, ver primeiro um vídeo sobre 802.1X.
4. Laboratório possível (pequeno):
   - uma VM com o OpenNAC (ou, para perceber o conceito, uma VM com **FreeRADIUS**);
   - um switch que suporte 802.1X (pode ser um virtual em GNS3/EVE-NG);
   - testar um PC com PEAP e uma "impressora" com MAB, cada um a cair numa VLAN diferente.
5. Fazer uma tabela simples: tipo de equipamento → como se autentica → em que VLAN fica.
