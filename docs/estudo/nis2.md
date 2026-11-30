# NIS2

## O que é

A **NIS2** é a **Diretiva (UE) 2022/2555**. É uma lei europeia que obriga muitas empresas e organismos públicos a ter um nível mínimo de cibersegurança. Substitui a NIS1 (2016), que abrangia muito menos entidades.

Cada país tinha de a passar para a lei nacional até **17 de outubro de 2024**. Portugal fê-lo mais tarde:

- **Decreto-Lei n.º 125/2025, de 4 de dezembro**: aprova o novo **Regime Jurídico da Cibersegurança**. **Entrou em vigor a 3 de abril de 2026.**
- **Regulamento n.º 756/2026, de 22 de junho**: publicado pelo **CNCS** (Centro Nacional de Cibersegurança), executa o regime (medidas técnicas, notificações, registo).
- As entidades abrangidas têm **60 dias úteis** para se registarem e se identificarem na plataforma **MyCiber** do CNCS.

Uma mudança importante: a cibersegurança deixa de ser só um assunto técnico. Passa a ser uma **obrigação direta dos órgãos de gestão**, ou seja, também da direção da empresa.

> Estas notas são um resumo para estudo, não aconselhamento jurídico.

## Conceitos principais

- **Quem fica abrangido.** Depende do **setor** e do **tamanho**.
  - Setores de *alta criticidade*: energia, transportes, banca, saúde, água, **infraestrutura digital** (cloud, centros de dados, DNS), **gestão de serviços TIC entre empresas** (prestadores de serviços geridos, os *MSP*), administração pública, espaço.
  - *Outros setores críticos*: correios, resíduos, química, alimentar, indústria, fornecedores digitais, investigação.
  - Regra geral, só entram empresas **médias ou grandes** (50 ou mais trabalhadores, ou mais de 10 M€ de volume de negócios). Algumas entram sempre, seja qual for o tamanho (ex.: DNS, alguns serviços públicos).
- **Entidades essenciais e importantes.** Duas categorias. As *essenciais* têm supervisão mais apertada (inspeções sem aviso). As *importantes* são supervisionadas sobretudo depois de um incidente.
- **Medidas de gestão de risco (artigo 21.º da diretiva).** O mínimo que se exige:
  1. Políticas de análise de risco e de segurança dos sistemas.
  2. Gestão de incidentes.
  3. **Continuidade do negócio: backups, recuperação de desastre, gestão de crises.**
  4. Segurança da cadeia de abastecimento (fornecedores).
  5. Segurança na aquisição, desenvolvimento e manutenção dos sistemas, incluindo vulnerabilidades.
  6. Avaliar se as medidas funcionam (testes, auditorias).
  7. Higiene informática e formação.
  8. Criptografia e cifragem.
  9. Segurança dos recursos humanos, **controlo de acessos** e gestão de ativos.
  10. **MFA** e comunicações seguras.
- **Notificação de incidentes significativos.**
  - **24 horas**: alerta inicial.
  - **72 horas**: notificação com a primeira avaliação.
  - **1 mês**: relatório final.
- **Responsabilidade da gestão.** A administração tem de aprovar as medidas, acompanhar a sua aplicação e ter formação. Pode ser responsabilizada pessoalmente.
- **Coimas.** Na diretiva, até **10 M€ ou 2 %** do volume de negócios mundial (essenciais) e até **7 M€ ou 1,4 %** (importantes). Conta o valor mais alto.
- **Registo.** As entidades abrangidas têm de se registar junto do CNCS.

## Ligação ao estágio

Muito do que fizemos no PostgreSQL é exatamente o que a NIS2 pede:

| Exigência NIS2 | O que já temos ou está planeado |
| :--- | :--- |
| Backups e continuidade | pgBackRest: completo ao domingo, incremental de hora a hora, WAL contínuo |
| Recuperação de desastre testada | PITR testado; VM de restore; restore de teste uma vez por mês |
| Proteção de backups | Cópia num NAS + cópia comprimida em área **imutável** (proteção contra ransomware) |
| Meta de recuperação | Recuperação automatizada com meta de ~1 hora (é o nosso **RTO**) |
| Controlo de acessos | `pg_hba.conf` com `scram-sha-256` só para as redes internas; `firewalld` só com SSH e 5432 |
| Gestão de segredos | Passwords nunca no GitHub, wiki ou Teams |
| Avaliar se funciona | Testes de restore e, no futuro, testes de carga (HammerDB) |
| Comunicações seguras | Falta ver: TLS no PostgreSQL e no PgBouncer |
| MFA | Falta ver: MFA no acesso de administração (VPN ou bastião) |
| Registos (logs) | Falta ver: guardar logs do PostgreSQL e dos acessos, e por quanto tempo |

Também é importante:
- Uma empresa de serviços TIC pode estar abrangida diretamente (setor de serviços geridos), conforme o tamanho.
- Mesmo que não esteja, os **clientes** abrangidos (ex.: entidades públicas) vão exigir isto aos fornecedores, por causa da regra da cadeia de abastecimento.

## Próximos passos práticos

1. Ler o resumo do CNCS sobre o novo regime e a página do regulamento de junho de 2026.
2. Ler um resumo jurídico (ex.: PwC, Cuatrecasas, ECIJA; ver fontes abaixo).
3. Perceber se a organização onde se trabalha está abrangida (e registada), e se os clientes estão.
4. Fazer uma checklist com as 10 medidas do artigo 21.º e marcar, para a infraestrutura PostgreSQL, o que está feito, em curso ou em falta. A tabela acima é o ponto de partida.
5. Escrever um mini-procedimento de incidente para a BD: quem avisar, em quanto tempo, e que informação recolher (para cumprir as 24 h / 72 h).
6. Definir por escrito o **RPO** (quantos dados podemos perder; com WAL contínuo é perto de minutos) e o **RTO** (~1 hora).

## Fontes

- [PwC: Transposição da Diretiva NIS2 (DL 125/2025)](https://www.pwc.pt/pt/temas-actuais/dl-125-2025.html)
- [Cuatrecasas: Novo Regime Jurídico da Cibersegurança](https://www.cuatrecasas.com/pt/portugal/tecnologias-meios-digitais/art/novo-regime-juridico-ciberseguranca)
- [ECIJA: Novo Regime Jurídico da Cibersegurança entrou em vigor](https://www.ecija.com/adcecija/novo-regime-juridico-da-ciberseguranca-entrou-em-vigor-em-portugal/)
- [Cuatrecasas: CNCS publica o Regulamento n.º 756/2026](https://www.cuatrecasas.com/pt/portugal/art/regulamento-regime-juridico-ciberseguranca)
- [digital.gov.pt: novas obrigações entram em vigor (MyCiber)](https://digital.gov.pt/en/noticias/ciberseguranca-novas-obrigacoes-entram-em-vigor)
- [ECO: CNCS publica regulamento (22/06/2026)](https://eco.sapo.pt/2026/06/22/cncs-publica-regulamento-que-concretiza-regime-juridico-da-ciberseguranca/)
- [PLMJ: Transposição da Diretiva NIS 2 (PDF)](https://www.plmj.com/xms/files/Transposicao-Diretiva_NIS_2-Ciberseguranca.pdf)
