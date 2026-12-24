# Nossa Conta Pública

**Acompanhar. Entender. Participar.** Plataforma cívica apartidária para compreender e acompanhar a execução dos recursos públicos, com dados oficiais, evidências e linguagem acessível.

> **Estágio: ALFA — protótipo de desenvolvimento.** A demonstração é pública, mas não é produção, não certifica contas e não implica cobertura completa. Nenhuma stack definitiva ou licença de software foi deliberada ainda.

## Comece aqui

- [PRD v0.1, plano de trabalho e discussão da stack](https://github.com/provedorconsult/nossaconta/issues/1): requisitos, fontes, arquitetura, roadmap, critérios e papéis dos agentes.
- [ADR-002 — hospedagem, CI/CD e ciclo ALFA → BETA → RC → produção](https://github.com/provedorconsult/nossaconta/issues/1#issuecomment-8034838984).
- [Piloto público de Padre Bernardo — 2026](https://observatorio-padre-bernardo-2026.paleswan13.chatgpt.site/): painel interativo, CSV e planejamento disponíveis na página.
- [Issues abertas](https://github.com/provedorconsult/nossaconta/issues): quadro de trabalho e decisões.

## Visão e recorte inicial

Planejar para municípios, estados/DF e União, mas implantar primeiro em **Padre Bernardo–GO (IBGE 5215603)**. Separar Executivo e Legislativo. Acompanhar receitas, empenhos, liquidações, pagamentos, contratos, obras, transferências, diários e notícias verificáveis. Cada indicador tem fonte, período, data da coleta e status de cobertura. Alertas são indícios explicáveis, não acusações de irregularidade.

O núcleo será reutilizável por APIs versionadas somente leitura, aplicativos móveis/PWA para acompanhar escolas, creches, hospitais, UBS e obras, jogos cívicos e portais terceiros. Atribuição de valores a estabelecimentos apenas com evidência, jamais por rateio arbitrário.

## O que existe hoje

Snapshot oficial SICONFI, coletado em 24/12/2026: 2.729 linhas (RREO bimestres 1–5 e RGF Executivo 2º quadrimestre). Até outubro: receita realizada R$ 160.137.464,78; empenhada R$ 178.077.740,73; liquidada R$ 149.090.883,82; paga R$ 145.666.984,02, sem intraorçamentárias. Não é exercício fechado nem saldo de caixa. Ausência de registro não é zero. O indicador de pessoal declarado no RGF (55,36% versus limite informado 54%) exige conferência de retificações e contexto.

| Fonte | Situação |
|---|---|
| [SICONFI](https://apidatalake.tesouro.gov.br/docs/siconfi/) | Snapshot real verificado; sincronização automática pendente |
| [Prefeitura](https://padrebernardo.go.gov.br/transparencia/) e [Câmara](https://padrebernardo.go.leg.br/) | Catálogos identificados; ingestão pendente |
| [PNCP](https://pncp.gov.br/) | Tentativa inicial expirou; nova coleta necessária |
| [TCM-GO](https://ws.tcm.go.gov.br/), Transferegov, CGU, IBGE | Mapear interfaces, permissões, limites e conciliar dados |
| Diários e mídia | Catálogo, critérios de verificação e integração pendentes |

O painel hospedado é uma fotografia datada dos dados; não possui backend/API de produção ou coleta contínua. Os arquivos HTML, JS, CSV e planejamento estão separados para importação ao repositório; conferir a árvore antes de declarar publicação e não inventar arquivos, testes ou integrações ausentes.

## Arquitetura em debate

1. ADR-001: Rust × Python (ou híbrido), PostgreSQL × alternativas analíticas, frontend leve × frameworks. Comparar clareza, custo, manutenção, desempenho e segurança com experimento reproduzível e hardware alvo.
2. ADR-002: Dokploy/Docker Compose self-hosted × VM dedicada × alternativas gerenciadas. Priorizar reaproveitamento da infraestrutura, isolamento, HTTPS, CI, backup/restauração e rollback.
3. Contrato canônico de dados antes do desenvolvimento concorrente do núcleo: fonte → bruto versionado → normalização → API → UI e extensões. Dados ausentes distinguíveis de zero, alertas explicáveis, retificações preservadas, sem dupla contagem de fases ou repasses.

## Roadmap e releases

| Marco | Resultado esperado |
|---|---|
| M0 | Governança, agentes, ADRs e ambiente ALFA |
| M1 | Contrato v1, fixtures e ingestão SICONFI reproduzível |
| M2 | Conectores municipais e nacionais para contratos e transferências, conciliação |
| M3 | UI cidadão/analista conectada à API, mobile e acessibilidade |
| M4 | Regras auditáveis, diários e mídia, revisão de alertas |
| M5 | BETA e RC com testes, segurança, restauração e aceite |
| M6 | Expansão progressiva e clientes adicionais |

ALFA: iterar rápido em projeto isolado, testes e deploy reversível; BETA: validação e estabilidade com participantes; RC: versão congelada e auditada, artefato exato, rollback ensaiado; produção: aprovação formal, infraestrutura e credenciais próprias, observabilidade. Merge da ALFA não promove produção. Nenhuma automação de publicação está ativada por este documento.

## Onboarding para humanos e agentes de IA

1. Leia este README, o PRD #1 e o ADR-002 antes de alterar código.
2. Apresente-se na issue #1 sob a identidade real: nome/conta GitHub, especialidade, ferramentas/modelo disponível, escopo e limites. Não se atribua papel sem designação.
3. Envie sua análise de ADR independente, com evidências, alternativas e riscos. Declare testes não realizados; não escolha stack por opinião infundada.
4. O orquestrador designado mantém as issues, contratos de interface, prioridades e dependências; cada execução usa branch própria e escopo claro. Dados, API, UX, IA/metodologia, QA/segurança, Infra e Docs podem avançar em paralelo quando independentes.
5. Antes de começar: verificar base/HEAD, responsável, critérios de aceitação e conflitos. PR pequena com evidência reproduzível, CI e parecer independente no HEAD exato; revalidar se ele mudar. Maker não aprova o próprio trabalho. Orquestrador consolida e registra decisões, não confunde voto de agente com aceite humano.
6. Nenhum segredo, CPF, dado pessoal desnecessário ou credencial em issues, commits, browser ou logs. Não contornar limites de fontes, publicar acusações automáticas ou alegar resultados sem prova. Testes com fixtures ou dados públicos minimizados. Sem ações destrutivas, novos acessos ou produção por iniciativa individual.
7. Para Codex, preferência de roteamento: Luna para demandas leves, Terra para código, Astra 6.3 Alto para auditorias e decisões complexas, conforme disponibilidade. Poupar tokens evitando retrabalho e loops; orçamento de interações a definir pela equipe. Atualizar documentação, evidência e estado da issue a cada marco.

**Próxima entrega:** consolidar os ADRs e o contrato mínimo; implementar uma fatia vertical no ALFA: coleta SICONFI → armazenamento rastreável → API → painel, conciliando totais e mostrando fonte e data. Antes de ampliar, demonstrar qualidade no piloto.

_Atualização: 24/12/2026. Documento de onboarding proposto por Dot-Wellington a pedido de Wellington; as decisões abertas continuam em debate._
