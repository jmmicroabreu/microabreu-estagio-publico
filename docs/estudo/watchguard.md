# WatchGuard

## O que é

A WatchGuard é uma empresa que faz firewalls. Os equipamentos chamam-se **Firebox**. Uma Firebox é um **UTM** (Unified Threat Management): uma firewall que também faz antivírus, filtragem web, IPS e VPN, tudo na mesma caixa.

Há Fireboxes físicas (séries T e M) e virtuais (**FireboxV** para VMware/Hyper-V/KVM e **Firebox Cloud** para AWS/Azure). O sistema operativo chama-se **Fireware**.

## Conceitos principais

- **Interfaces e zonas.** Cada porta da Firebox tem um tipo:
  - *External*: ligação à internet.
  - *Trusted*: rede interna de confiança.
  - *Optional*: redes intermédias, como uma DMZ.
  - *Custom*: zonas definidas por nós.
- **Aliases.** Nomes para grupos de IPs ou redes (ex.: `Rede-BD`). As regras ficam mais fáceis de ler.
- **Políticas (policies).** São as regras da firewall. Cada política diz: tráfego **de** onde, **para** onde, **que serviço** (porta), e se é *Allowed* ou *Denied*. São lidas de cima para baixo; a primeira que bate é a que conta.
- **Packet filter vs proxy.** Um *packet filter* olha só para IPs e portas. Um *proxy* (HTTP, HTTPS, SMTP, DNS…) abre o tráfego e analisa o conteúdo.
- **NAT.**
  - *Dynamic NAT*: as máquinas internas saem para a internet com o IP público da Firebox.
  - *SNAT / port forwarding*: um pedido que chega ao IP público é enviado para um servidor interno. É parecido com o que um load balancer faz ao encaminhar SSH para servidores internos.
- **Serviços de segurança (subscrições):**
  - *Gateway AntiVirus*: antivírus no tráfego.
  - *IPS*: bloqueia ataques conhecidos.
  - *APT Blocker*: analisa ficheiros suspeitos numa sandbox.
  - *WebBlocker*: filtra sites por categoria.
  - *Application Control*: bloqueia aplicações (ex.: torrents).
  - *Reputation Enabled Defense*: bloqueia sites com má reputação.
- **VPN.**
  - *Branch Office VPN (BOVPN)*: liga duas sedes (site-to-site, IPsec).
  - *Mobile VPN*: ligação de utilizadores remotos (IKEv2, SSL/OpenVPN, IPsec).
- **Autenticação.** Ligação a Active Directory, LDAP ou RADIUS para criar regras por utilizador ou grupo. Suporta MFA com o **AuthPoint**.
- **Gestão:**
  - *Fireware Web UI*: interface web, normalmente em `https://<ip>:8080`.
  - *WatchGuard System Manager (WSM)* e *Policy Manager*: aplicação Windows.
  - *WatchGuard Cloud*: gestão e relatórios na cloud.
  - CLI por SSH na porta 4118.
- **Logs e relatórios.** *Dimension* (antigo) ou *WatchGuard Cloud* (atual). Importante para auditoria e para a NIS2.
- **Alta disponibilidade.** *FireCluster*: duas Fireboxes em ativo/passivo ou ativo/ativo.

## Ligação ao estágio

- **Caso típico: um IP bloqueado.** Um servidor remoto (ex.: na cloud) não consegue chegar a um serviço atrás da Firebox (ex.: um NAS de backups). Para perceber o problema, ver:
  - se existe uma política que deixa entrar o IP público do servidor remoto (e só esse) nesse serviço;
  - se o **filtro por geolocalização** (*Geolocation*) está a bloquear o país ou a zona de onde sai esse IP;
  - se o IP está na lista de **Blocked Sites** (a Firebox bloqueia automaticamente IPs que considera ataques);
  - os **logs de tráfego** da Firebox: procurar o IP remoto e ler a razão do bloqueio.
  A solução normal é uma regra explícita para esse IP, de preferência com exceção na geolocalização, e não desligar o filtro todo.
- A firewall dos nós (`firewalld`) protege **cada servidor**. Uma Firebox protege **a rede inteira**. São camadas diferentes e complementam-se (defesa em profundidade).
- O PostgreSQL (porta 5432) e o SSH **nunca** devem estar abertos para a internet. Numa Firebox isso seria uma política *Denied* por defeito e só *Allowed* a partir de redes conhecidas ou da VPN.
- O acesso por túnel SSH ao pgAdmin podia ser trocado por uma **Mobile VPN**, com MFA.
- Os backups para um NAS e a futura cópia imutável passam pela rede. Convém uma regra própria só para esse tráfego, entre IPs conhecidos.
- Os logs da firewall são prova útil numa auditoria NIS2.

## Próximos passos práticos

1. Se houver acesso a uma Firebox real, ver (só ver) as políticas e os logs.
2. Fazer os cursos gratuitos da WatchGuard (**WatchGuard Training**, no portal de parceiros/learning center). O primeiro a fazer é o de *Fireware Essentials*.
3. Ler a ajuda do Fireware (secções *Policies*, *NAT* e *Mobile VPN*).
4. Simular o caso do IP bloqueado num **OPNsense** na VirtualBox (ver [opnsense.md](opnsense.md)): uma regra que só deixa entrar um IP, e um bloqueio por país.
5. Se houver licença de teste: montar uma **FireboxV** numa VM de laboratório e criar:
   - uma política que deixa passar 5432 só de uma rede de teste;
   - uma Mobile VPN com IKEv2;
   - e ver nos logs o tráfego negado.
6. Desenhar num papel a rede atual (servidores na cloud → internet → Firebox → NAS no escritório) e marcar onde está a Firebox e que tráfego tem de passar.
