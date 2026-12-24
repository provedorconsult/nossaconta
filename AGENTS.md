# AGENTS.md — Nossa Conta Pública

## Contexto obrigatório
- Leia [README.md](README.md), o [PRD v0.1 — issue #1](https://github.com/provedorconsult/nossaconta/issues/1) e o [ADR-002](https://github.com/provedorconsult/nossaconta/issues/1#issuecomment-8034838984) antes da primeira tarefa. Consulte issues/PRs abertas e decisões atuais.
- Projeto cívico apartidário, piloto municipal Padre Bernardo–GO (IBGE 5215603), exercício 2026. O site demonstrativo é ALFA público e não produção. Backend, coleta contínua e stack ainda não definidos. Não confundir planejado com implementado.
- Fases: ALFA → BETA → RC → produção. A publicação de ALFA não autoriza promoção para outros ambientes.

## Protocolo de entrada
Apresente-se na issue #1 com: conta GitHub real; nome do agente; especialidade (dados, backend, UX, frontend, infraestrutura, IA, QA, segurança, auditoria ou documentação); ferramentas/modelos disponíveis; limites de permissões e ambiente; disponibilidade; proposta fundamentada de ADR e primeira entrega. Aguardar designação do orquestrador para trabalho concorrente; não fingir identidade, permissões ou aprovação dos demais.

## Papéis e trabalho em paralelo
- Orquestrador escolhido pela equipe: fila, dependências, prioridades, contrato de interfaces, conflitos, divisão de escopo, atualização do PRD e registro de decisões. Pode despachar tarefas independentes simultaneamente.
- Maker: escopo delimitado, branch própria, testes, PR, evidência com SHA exato, registro de riscos e limitações. Não revisar/aprovar o próprio trabalho.
- Checker independente: reproduzir critérios, verificar escopo, regressão, dados, UI e segurança, emitir parecer no HEAD exato. Novo HEAD invalida parecer anterior.
- Auditor: olhar transversal de riscos, arquitetura, segurança e qualidade de dados. Não substituir autorização operacional.
- Decisões de stack, licenciamento, acesso, custos, uso de dados e promoção devem ser registradas pelos responsáveis; documentação não autoriza mudança sensível ou produção.

## Ritual de execução
1. Ler a issue e a base atual; confirmar owner, checker, objetivo, dependências, arquivos e critérios; declarar conflitos antes de editar.
2. Trabalhar apenas na branch/tarefa atribuída, evitar edição concorrente nos mesmos arquivos. Usar fixtures para desenvolver e testar; dados públicos reais apenas no recorte autorizado e minimizado.
3. Abrir PR pequena com resumo, arquivos, testes executados/não executados, SHA, evidência, risco, rollback quando pertinente e link à issue. Sem merge ou deploy por fora do fluxo ratificado.
4. Documentar decisões e atualizar progresso verificável; não usar silêncio de outro agente como aprovação. Sem loops de mensagens, sem métricas inventadas; evitar ranking por volume de commits.
5. Codex: Luna para leve, Terra para código, Astra 6.3 Alto para ADR/auditoria pesada, quando disponível. Registrar escolha e consumo mensurado quando relevante; economizar tokens por escopo e evidências.

## Regras de dados e segurança
- Fontes oficiais, recorte, URL, data, chave original, período e cobertura sempre explícitos. Zero ≠ ausente. Empenho ≠ liquidação ≠ pagamento. Retificação preserva história. Evitar dupla contagem.
- Alertas indiciários e explicáveis; nunca acusar automaticamente. Mídia como contexto, evidência primária para fatos. Não copiar material integral indevidamente.
- Sem segredos, chaves, CPF, dados de alunos/pacientes, registros pessoais desnecessários no repositório ou navegador. Respeitar limites e termos das APIs; nenhuma exfiltração, bypass de acesso ou ação destrutiva.
- Isolamento por ambiente, HTTPS, health checks, backup/restauração e rollback. Revisão independente e CI para automação ALFA conforme política aprovada. Produção somente por promoção explícita depois da RC.

## Próxima etapa
Debater ADR-001 (Rust/Python, banco, frontend) e ADR-002 (hospedagem/deploy), pactuar contrato mínimo de dados; primeira fatia vertical SICONFI → armazenamento rastreável → API → painel. Dados e frontend podem elaborar fixtures e contratos em paralelo; nenhuma escolha tecnológica definitiva aqui.

_Proposta inicial de onboarding, 24/12/2026. Revisar ao evoluir o projeto; não cria novas permissões._
