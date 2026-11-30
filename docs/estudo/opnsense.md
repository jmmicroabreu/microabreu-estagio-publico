# OPNsense

## O que é

O **OPNsense** é uma **firewall de código aberto e gratuita**, baseada em **FreeBSD**. Nasceu em 2015 como um *fork* do **pfSense**. É mantido pela empresa holandesa **Deciso**, que também vende equipamentos e uma versão *Business Edition* com suporte.

Instala-se num PC, num servidor físico ou numa **VM** (KVM, Proxmox, VMware, Hyper-V). Faz o mesmo papel de uma Firebox da WatchGuard: firewall, router, VPN e, com plugins, funções de UTM.

## Conceitos principais

- **Interfaces.** Cada placa de rede é uma interface: `WAN` (internet), `LAN` (interna), e outras que se criam (`OPT1`, DMZ, etc.). As **VLANs** também aparecem como interfaces.
- **Regras de firewall.**
  - Ficam **por interface** e aplicam-se ao tráfego que **entra** nessa interface.
  - São lidas de cima para baixo; a primeira que bate ganha (*quick*).
  - Por defeito tudo é bloqueado na WAN.
  - Há também **regras flutuantes** (*floating*), que valem para várias interfaces ao mesmo tempo.
  - A firewall é **stateful**: a resposta a uma ligação permitida passa sozinha.
- **Aliases.** Nomes para grupos de IPs, redes, portas ou até listas da internet (ex.: lista de IPs maliciosos). Iguais aos aliases da WatchGuard.
- **NAT.**
  - *Outbound NAT*: as máquinas internas saem com o IP público.
  - *Port forward*: um pedido no IP público vai para um servidor interno.
  - *1:1 NAT*: um IP público para um IP interno.
- **VPN.**
  - **WireGuard**: simples e rápida (integrada desde a versão 24.x).
  - **IPsec**: para ligar sedes (site-to-site).
  - **OpenVPN**: para utilizadores remotos.
- **IDS/IPS: Suricata.** Analisa o tráfego e deteta ou bloqueia ataques com regras (ex.: ET Open). Faz o papel do *IPS* da WatchGuard.
- **Zenarmor (Sensei).** Plugin de inspeção de aplicações e filtragem web. Tem versão gratuita e paga. Faz o papel do *Application Control* e *WebBlocker*.
- **Plugins.** Instalam-se pela interface: HAProxy (load balancer), Nginx, ACME/Let's Encrypt, CrowdSec, Zabbix agent, etc.
- **Autenticação.** Utilizadores locais, LDAP/Active Directory, RADIUS, e **MFA com TOTP** (Google Authenticator) para a interface web e para a VPN.
- **Alta disponibilidade.** **CARP** (IP virtual partilhado) + **pfsync** (sincroniza o estado das ligações) + sincronização da configuração (XMLRPC). Duas firewalls, uma ativa e outra de reserva.
- **Configuração.** Tudo fica num ficheiro **`config.xml`**. Fazer backup é guardar esse ficheiro. A interface tem histórico de versões da configuração.
- **Atualizações.** Duas versões grandes por ano (ex.: 25.1 em janeiro e 25.7 em julho), com atualizações pequenas a meio.
- **Logs e monitorização.** Logs ao vivo, gráficos de tráfego (Insight/NetFlow), envio para syslog remoto, e API REST para automatizar.

## OPNsense vs WatchGuard

| | **OPNsense** | **WatchGuard (Firebox)** |
| :--- | :--- | :--- |
| Licença | Código aberto, gratuito | Comercial; equipamento + subscrições anuais |
| Base | FreeBSD | Fireware (Linux, fechado) |
| Hardware | Qualquer PC/servidor ou VM; também equipamentos Deciso | Fireboxes físicas ou FireboxV/Cloud |
| Gestão | Interface web + API REST | Web UI, WSM/Policy Manager, WatchGuard Cloud |
| Gestão de muitas firewalls | Uma a uma (ou ferramentas externas) | Centralizada na WatchGuard Cloud |
| Regras | Por interface, tráfego que entra | Políticas de origem → destino, independentes da interface |
| IPS | Suricata (regras gratuitas ou pagas) | IPS incluído na subscrição |
| Filtro web / aplicações | Zenarmor (gratuito limitado, pago completo) | WebBlocker e Application Control |
| Antivírus / sandbox | Só com plugins ou serviços externos | Gateway AntiVirus e APT Blocker |
| VPN | WireGuard, IPsec, OpenVPN | IPsec (BOVPN), IKEv2, SSL/OpenVPN |
| MFA | TOTP incluído | AuthPoint (pago) |
| Alta disponibilidade | CARP + pfsync, gratuito | FireCluster |
| Suporte | Comunidade, ou pago à Deciso | Suporte do fabricante e parceiros |
| Relatórios para auditoria | Básicos; melhor com syslog/SIEM | Mais completos, prontos a usar |

Resumo em poucas palavras:
- **OPNsense**: barato, flexível, ótimo para laboratório e clientes pequenos. Exige mais trabalho e conhecimento.
- **WatchGuard**: pago, mas com serviços de segurança e gestão centralizada já prontos, e suporte do fabricante. Mais fácil de justificar numa auditoria.

Os conceitos são os mesmos (interfaces, aliases, regras, NAT, VPN). Quem aprende num percebe o outro depressa. Por isso o OPNsense é uma boa forma de **praticar** o que depois se usa na WatchGuard.

## Ligação ao estágio

- Tal como a WatchGuard, protege **a rede inteira**; a `firewalld` protege **cada nó**. Defesa em profundidade.
- O **HAProxy** do OPNsense pode fazer de load balancer, por exemplo para encaminhar SSH ou ligações ao PostgreSQL.
- Uma **VPN WireGuard com MFA** podia substituir o túnel SSH para o pgAdmin.
- Regra recomendada: a porta **5432** só aceita tráfego vindo da rede da aplicação e da VPN de administração; nunca da WAN.
- Logs enviados por syslog e backup do `config.xml` ajudam a cumprir a NIS2 (registos, continuidade, controlo de acessos).

## Próximos passos práticos

1. Ver se o OPNsense (ou o pfSense) já é usado na organização ou em laboratório.
2. Ler a documentação oficial (docs.opnsense.org): *Installation*, *Firewall rules*, *NAT*, *WireGuard*.
3. Laboratório numa VM da **VirtualBox** (é gratuito; serve para aprender sem mexer na firewall da empresa):
   - criar uma VM OPNsense com duas placas: WAN e LAN;
   - pôr uma VM com PostgreSQL atrás, na LAN;
   - criar um alias `Rede-Admin` e uma regra que só deixa passar 5432 dessa rede;
   - fazer um *port forward* de SSH, como o do load balancer;
   - configurar uma VPN WireGuard e ligar o pgAdmin por ela;
   - ativar o Suricata em modo IDS e ver os alertas;
   - **simular um IP bloqueado**: uma VM "servidor de backups" atrás do OPNsense, uma regra que só deixa entrar um IP (o do servidor remoto) e um bloqueio por país com o GeoIP; ver nos logs o que é bloqueado e porquê;
   - fazer backup do `config.xml`.
4. Repetir as mesmas regras na WatchGuard (se houver FireboxV de teste) e comparar como se faz em cada uma.
