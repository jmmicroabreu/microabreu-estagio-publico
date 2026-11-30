# Notas de estudo: segurança de rede, NIS2 e desempenho

Notas de estudo feitas durante um estágio sobre uma infraestrutura PostgreSQL (backups, pooling, alta disponibilidade, firewall). O conteúdo é genérico.

Cada nota tem: o que é, conceitos principais, ligação a uma infraestrutura PostgreSQL e próximos passos práticos.

| Tema | Nota | O que é | Para que serve |
| :--- | :--- | :--- | :--- |
| NIS2 | [nis2.md](nis2.md) | Diretiva europeia de cibersegurança. Em Portugal: DL 125/2025, em vigor desde 3/4/2026. | É o "chapéu" de tudo: pede backups testados, cópias imutáveis, firewall, controlo de acessos e recuperação de desastre. |
| WatchGuard | [watchguard.md](watchguard.md) | Firewall comercial (Firebox): regras, NAT, VPN, filtro por país. | Proteger a rede inteira; perceber regras e geolocalização (ex.: porque é que um IP é bloqueado). |
| OPNsense | [opnsense.md](opnsense.md) | Firewall open source (FreeBSD) com interface web. Tem a comparação com a WatchGuard. | Aprender firewalls numa VM da VirtualBox. Alternativa mais barata. |
| HammerDB | [hammerdb.md](hammerdb.md) | Testes de carga para bases de dados. | Medir o que um servidor PostgreSQL aguenta: com e sem PgBouncer, antes e depois da replicação. |
| OpenNAC | [opennac.md](opennac.md) | Controlo de acesso à rede (802.1X, RADIUS, VLANs). | Barrar equipamentos desconhecidos e separar tipos de utilizadores por VLAN. |
| Redis | [redis.md](redis.md) | Base de dados em memória, usada como cache (ex.: sessões). | Tirar carga à base de dados; pensar também em replicação e alta disponibilidade. |

## Atenção: PgBouncer

O PgBouncer só faz **pooling de ligações**. Não faz failover nem balanceamento entre o primário e as réplicas. Para alta disponibilidade é preciso outra peça (ex.: PgBouncer + Pgpool-II, ou o Patroni). Ver as páginas [PgBouncer](https://github.com/jmmicroabreu/microabreu-estagio-publico/wiki/PgBouncer) e [Comparação e Recomendação](https://github.com/jmmicroabreu/microabreu-estagio-publico/wiki/Compara%C3%A7%C3%A3o-e-Recomenda%C3%A7%C3%A3o) da wiki.

## Ordem de estudo sugerida

1. **NIS2** (1 a 2 horas, para perceber o enquadramento).
2. **WatchGuard e OPNsense**: conceitos de firewall, com um OPNsense na VirtualBox.
3. **PgBouncer**: ver a página da wiki.
4. **HammerDB**: medir o desempenho com e sem PgBouncer.
5. **OpenNAC e Redis**, por último.

> Regra de sempre: nada disto se testa em produção.
