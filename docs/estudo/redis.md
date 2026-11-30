# Redis

## O que é

O **Redis** é uma **base de dados em memória** do tipo **chave-valor**. Como guarda tudo na RAM, é muito rápido (respostas em menos de um milissegundo). Por isso usa-se sobretudo como **cache**: guarda dados que se pedem muitas vezes, para não ir sempre à base de dados principal.

É comum uma infraestrutura já ter um Redis e precisar de **outro**, para ter mais cache.

## Conceitos principais

- **Chave-valor.** Cada dado tem um nome (chave) e um valor. Ex.: `sessao:abc123` → dados da sessão do utilizador.
- **Tipos de dados.** Strings, listas, conjuntos (*sets*), *hashes* (como uma linha de tabela), conjuntos ordenados, *streams*.
- **TTL (tempo de vida).** Uma chave pode expirar sozinha ao fim de X segundos. Ideal para **sessões** e cache.
- **Usos típicos:**
  - cache de consultas ou de páginas;
  - **sessões das aplicações** (quem está ligado);
  - filas de tarefas;
  - contadores e limites (ex.: tentativas de login).
- **Limite de memória e despejo (eviction).** `maxmemory` define quanta RAM pode usar. Quando enche, `maxmemory-policy` decide o que apagar. Para cache usa-se normalmente `allkeys-lru` (apaga o que foi usado há mais tempo).
- **Persistência (opcional).** Por defeito pode perder dados se reiniciar. Há duas formas de guardar em disco:
  - **RDB**: fotografia periódica da memória (parecido com um backup completo);
  - **AOF**: regista cada escrita (parecido com o WAL do PostgreSQL).
  Para uma cache pura, a persistência pode ficar desligada. Para sessões, convém pelo menos RDB.
- **Replicação.** Um **primário** e uma ou mais **réplicas** que copiam os dados. Parecido com a replicação que vamos fazer no PostgreSQL.
- **Alta disponibilidade:**
  - **Redis Sentinel**: vigia o primário e, se cair, promove uma réplica (failover automático). Precisa de pelo menos **3 Sentinels** para votar.
  - **Redis Cluster**: divide os dados por vários nós (*sharding*) e tem failover. Só faz sentido para muitos dados.
- **Segurança.**
  - Nunca expor a porta **6379** à internet.
  - `bind` só nos IPs internos, `protected-mode yes`.
  - Password (`requirepass`) ou, melhor, **ACL** com utilizadores.
  - TLS se o tráfego passar por redes não confiáveis.
- **Licença e Valkey.** Em 2024 o Redis mudou para uma licença não totalmente aberta. A Linux Foundation criou o **Valkey**, uma cópia aberta e compatível. Em 2025 o Redis 8 voltou a ter uma opção aberta (AGPL). Vale a pena saber qual dos dois a empresa usa.

## Ligação ao estágio

- Os conceitos são os mesmos que já aprendemos no PostgreSQL: **réplica, failover, backup (RDB ≈ backup completo, AOF ≈ WAL), firewall, controlo de acessos**.
- Se o Redis guarda **sessões**, quando cai os utilizadores perdem a sessão. Por isso o segundo Redis pode ser a oportunidade para pensar em **replicação e alta disponibilidade** (primário + réplica + Sentinel), e não só em "mais cache".
- O Redis também tira carga ao PostgreSQL: menos consultas repetidas. Um teste com o **HammerDB** antes e depois não mede isto diretamente (o HammerDB não usa Redis), mas os números do PostgreSQL ajudam a perceber se a BD é o gargalo.
- Para a NIS2: controlo de acessos, firewall e continuidade também se aplicam ao Redis.

## Próximos passos práticos

1. Perceber, na infraestrutura onde se trabalha:
   - para que serve o Redis atual (sessões? cache de quê?) e que aplicações o usam;
   - se é Redis ou Valkey, e que versão;
   - se o novo é para **mais memória** ou para **alta disponibilidade**;
   - se tem persistência ligada e se entra nos backups.
2. Ler a documentação oficial: *Get started*, *Persistence*, *Replication*, *Sentinel*.
3. Laboratório numa VM de teste (nunca em produção sem autorização):
   ```bash
   dnf install -y redis          # ou valkey (EPEL)
   systemctl enable --now redis
   redis-cli ping                # deve responder PONG
   redis-cli SET teste "ola" EX 60
   redis-cli GET teste
   redis-cli TTL teste
   redis-cli INFO memory
   ```
4. Montar 1 primário + 1 réplica + 3 Sentinels (podem ser 3 VMs pequenas), desligar o primário e ver o failover.
5. Fazer uma tabela "PostgreSQL vs Redis" com as peças equivalentes (WAL ↔ AOF, pg_basebackup ↔ RDB, Patroni/Pgpool ↔ Sentinel).
