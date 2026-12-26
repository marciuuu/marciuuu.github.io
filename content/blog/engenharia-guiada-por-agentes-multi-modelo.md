---
title: "Engenharia Guiada por Agentes de IA: Arquitetura em 3 Camadas, Menor Privilégio e Auditoria Multi-Modelo"
date: 2026-12-25T21:45:00-03:00
draft: false
series: ["Laboratório de Engenharia"]
tags:
  - engenharia-de-software
  - agentes-de-ia
  - arquitetura
  - appsec
  - tdd
  - multi-modelo
  - qualidade-de-software
summary: "Relato de laboratório sobre como estruturei e validei um ecossistema pessoal de engenharia assistida por agentes de IA em 3 camadas, com 6 subagentes de menor privilégio, auditoria cruzada multi-modelo e dados reais de consumo."
---

Usar modelos de linguagem em "modo chat" funciona bem para scripts descartáveis e protótipos curtos. Quando o projeto exige persistência transacional, autenticação endurecida, regras financeiras e suíte de testes de integração, esse fluxo quebra rápido por três razões concretas:

1. **Janela de contexto poluída:** conversas longas misturam decisões obsoletas com requisitos atuais e fazem o modelo ignorar restrições básicas já acordadas.
2. **Ausência de fronteira entre papéis:** a mesma sessão que desenha a arquitetura também escreve o código, cria os testes e declara que a entrega está pronta.
3. **Viés de autoaprovação:** pedir para o mesmo modelo revisar o próprio código tende a reproduzir os mesmos pontos cegos da implementação.

O objetivo deste laboratório foi responder a uma pergunta prática: **é possível estruturar um fluxo pessoal de desenvolvimento guiado por agentes com rigor de produção, controle de segurança e independência de fornecedor — sem depender de prompts gigantes nem gastar cota de forma desproporcional?**

A seguir estão a arquitetura que montei (`ai-engineering-kit`, mantido como kit pessoal privado), as regras operacionais que fizeram diferença, as evidências coletadas em laboratório e num MVP financeiro real, e os números de consumo medidos no processo.

---

## 1. Arquitetura em 3 Camadas

Em vez de despejar livros, guias de estilo e checklists inteiros no prompt de sistema, separei o conhecimento e a execução em três camadas com responsabilidades distintas.

![Arquitetura em 3 Camadas e Menor Privilégio](/images/agentes-multi-modelo/arquitetura-3-camadas.svg)

### Camada 1 — Biblioteca Bruta (Offline)
Reúne **26 livros e PDFs técnicos** organizados por disciplina: Arquitetura, Código Limpo, AppSec e QA. A regra aqui é absoluta: **os agentes nunca leem esses PDFs diretamente durante os projetos**.

O motivo é estritamente técnico: ingerir capítulos inteiros em tempo de execução infla a janela de contexto com prosa didática, exemplos desconectados do repositório e ruído semântico — degradando a atenção do modelo exatamente onde ele precisa seguir regras objetivas.

### Camada 2 — Playbooks Destilados (`standards/*.md`)
Todo o conhecimento operacional da biblioteca offline é destilado manualmente em arquivos Markdown curtos, imperativos e sem adjetivos vagos. Cada regra precisa passar no **Teste do Sim/Não**: ao olhar para um *diff*, um revisor consegue responder objetivamente se a regra foi cumprida ou violada?

- **Limite rígido de tamanho:** menos de **140 linhas** por arquivo (os 4 playbooks centrais — arquitetura, código limpo, segurança e QA — ficaram entre **91 e 94 linhas** cada).
- **Módulos sob demanda (`standards/stacks/`):** regras específicas de linguagem, framework ou banco de dados ficam fora do núcleo e só entram no contexto quando a tarefa realmente toca aquela stack.

### Camada 3 — Execução Multi-Ferramenta (Git como Fonte de Verdade)
Nenhuma decisão importante vive apenas no histórico de chat de uma IDE ou CLI. O estado do projeto fica versionado no próprio repositório em artefatos Markdown padronizados:

- `docs/SPEC.md` (especificação e contratos);
- `docs/TASKS.md` (quebra em fatias executáveis);
- `docs/DESIGN.md` (quando há camada visual/UI);
- `docs/REVIEW.md` (achados de auditoria);
- `docs/QA-REPORT.md` (evidências de validação e testes).

Com isso, o mesmo fluxo opera de forma nativa em **Claude Code** (`.claude/`), **OpenCode** (`.opencode/`), **Antigravity** (`.agent/`) e **Codex CLI** (`AGENTS.md`). Trocar de ferramenta ou de família de modelo no meio de uma entrega deixa de ser traumático porque o contexto está no Git, não preso na sessão de um único cliente.

---

## 2. Menor Privilégio: 6 Subagentes com Permissões Travadas

Em segurança da informação, o Princípio do Menor Privilégio limita cada componente ao mínimo estritamente necessário para cumprir sua função. Apliquei a mesma separação de deveres dividindo o ciclo de desenvolvimento em **6 subagentes**, cada um com fronteira explícita de leitura e escrita:

| Subagente | Escopo de Escrita Permitido | Restrições e Responsabilidade |
|---|---|---|
| `architect` | Apenas `docs/` (`SPEC.md`, ADRs) | Define contratos, fronteiras e decisões arquiteturais. Não escreve código de produção. |
| `planner` | Apenas `docs/` (`TASKS.md`) | Quebra a especificação em tarefas pequenas, verificáveis e ordenadas por dependência. |
| `ui-ux-designer` *(opcional)* | Apenas `docs/DESIGN.md` | Especifica fluxos, estados de erro e contratos de interface quando há front-end. |
| `developer` | Apenas código-fonte | Implementa uma tarefa por vez, ativando `standards/stacks/` sob demanda. **Proibido alterar arquitetura sem atualizar `SPEC.md`**. |
| `code-reviewer` | Apenas `docs/REVIEW.md` | **Somente leitura no código-fonte.** Executa auditoria independente de arquitetura e AppSec. |
| `qa-engineer` | Apenas `tests/` e `docs/QA-REPORT.md` | Escreve e executa testes automatizados, cenários de borda e regressão sem editar o código de produção. |

> **Nota de Engenharia:** Travar permissões de escrita elimina um modo de falha muito comum em agentes autônomos: durante uma revisão ou etapa de QA, o modelo "ajusta rapidamente" o código de produção para fazer um teste passar e mascara um defeito de especificação. Com `code-reviewer` em modo somente leitura e `qa-engineer` restrito a `tests/`, toda correção volta explicitamente para o `developer` com rastro auditável em `REVIEW.md`.

---

## 3. Regras Operacionais que Fizeram Diferença

A arquitetura de pastas e papéis sozinha não resolve o problema se o processo diário continuar frouxo. Três disciplinas operacionais se mostraram decisivas na prática:

### Descoberta "Grill-me" antes do `SPEC.md`
Antes de redigir uma única linha de `SPEC.md`, o `architect` é obrigado a conduzir uma rodada de **5 a 8 perguntas objetivas** sobre lacunas de domínio, casos de borda, garantias de consistência e **escopo negativo** (o que explicitamente *não* entra na entrega).

O efeito prático é imediato: ambiguidades que normalmente só apareceriam no meio da implementação — gerando retrabalho caro em código e migrations — são resolvidas antes da primeira linha de código existir.

### Context Hygiene (Sessão Limpa por Fase)
Cada transição de fase segue uma regra simples: **commitar `docs/` e abrir uma sessão limpa** para implementação, revisão e QA.

Manter a utilização da janela de contexto abaixo de **50–60%** evita a degradação silenciosa de aderência aos playbooks. Em vez de pedir ao agente que "lembre o que combinamos há 40 mensagens", ele lê apenas o `SPEC.md`, a tarefa atual em `TASKS.md` e os playbooks pertinentes.

### TDD Proporcional
Tratar todo código com o mesmo nível de cerimônia gera atrito desnecessário; abrir mão de TDD onde o risco é alto gera bugs silenciosos. A regra adotada foi proporcional ao risco:

- **TDD estrito (`Red → Green → Refactor`) obrigatório** em segurança, autenticação, autorização, validação de entrada e regras críticas de negócio (como cálculos financeiros e controle de idempotência).
- **Testes pós-implementação** em utilitários triviais, mapeadores simples e CRUD básico sem invariantes complexos.

---

## 4. Validação em Laboratório: Evidências Reais

Para não avaliar o fluxo apenas por impressão subjetiva, submeti o ecossistema a dois níveis de validação: um experimento controlado de segurança e um backend financeiro real.

### Experimento 1 — Teste do Erro Proposital (`sandbox-test`)
Montei um parser Python intencionalmente vulnerável (`parser_openvas_buggy.py`) com quatro defeitos clássicos de engenharia e AppSec, e submeti o arquivo à auditoria do `code-reviewer`.

O agente **bloqueou o código** detectando **4 de 4 falhas** sem dicas prévias:
1. Chave de API *hardcoded* no código-fonte;
2. Vulnerabilidade de *Command Injection* via invocação com `shell=True`;
3. Função monolítica sem tratamento de erros ou validação de entrada;
4. Ausência completa de testes automatizados.

Esse primeiro teste confirmou que os playbooks destilados (< 140 linhas) eram suficientes para disparar bloqueios objetivos pelo Teste do Sim/Não, sem depender de livros inteiros no contexto.

### Experimento 2 — Backend Financeiro Real (Java 21 + Spring Boot + PostgreSQL)
O teste decisivo veio no desenvolvimento de um **MVP financeiro de alto rigor** em **Java 21**, **Spring Boot**, **PostgreSQL** e **`JdbcClient`**, com requisitos reais de produção:

- Autenticação com **JWT** + **refresh token opaco com detecção de reuso**;
- *Rate limiting* em endpoints sensíveis;
- Precisão monetária com **`BigDecimal` em escala 4**;
- Erros padronizados em **RFC 7807** (*Problem Details*);
- **Idempotência transacional** validada contra PostgreSQL real com **Testcontainers**.

### O Achado Principal: Teste A/B de Auditoria Cruzada
Na implementação do mecanismo de idempotência, o código e os testes foram produzidos por um modelo (`developer` + `qa-engineer`). Em seguida, executei um **teste A/B de auditoria independente** usando duas famílias de modelos diferentes de quem escreveu o código:

- **O que o Codex CLI (`GPT-6 Luna`) pegou:**
  1. Na primeira rodada, identificou uma ***race condition* real** na liberação de reservas expiradas (`releaseInProgress`): uma requisição atrasada podia interferir na reserva recém-criada por outra requisição concorrente.
  2. Na segunda rodada, apontou um risco mais sutil: a **expiração de TTL enquanto uma operação ainda estava em `IN_PROGRESS`** permitia que uma segunda requisição entrasse e gerasse duplicata caso a primeira acordasse depois e concluísse a gravação.
  3. Esse diagnóstico levou à solução definitiva baseada no padrão clássico de **fencing token** (popularizado por Martin Kleppmann em sistemas distribuídos): a finalização da operação passou a exigir o identificador exato da reserva original (`id = :reservationId`) no `UPDATE` **dentro da mesma transação**. Se a reserva já expirou ou foi substituída, o banco rejeita a atualização e executa rollback real no PostgreSQL — provado em teste de integração verificando `COUNT(*) == 0` na tabela de destino.

- **O que o Claude Sonnet pegou de forma complementar:**
  1. Olhou para **resiliência operacional em falha abrupta**: apontou que, em caso de crash de processo, OOM ou `Error` não capturado, um registro em `IN_PROGRESS` poderia ficar preso por **24 horas** bloqueando novas tentativas legítimas.
  2. Identificou um risco estrutural de **fallback silencioso (`withoutTransaction()`)** que, se acionado fora de um contexto transacional, quebraria a atomicidade e abriria brecha para duplicatas.

> **Lição de Engenharia:** Modelos de famílias distintas não são apenas "mais fortes" ou "mais fracos" em uma escala linear — eles enxergam **classes diferentes de bugs**. Enquanto o Codex foi implacável na concorrência transacional e no protocolo de reserva, o Claude Sonnet destacou falhas de resiliência em crash e riscos estruturais de transação. A revisão independente com outra família de modelo elimina na prática o viés de autoaprovação.

---

## 5. Ecossistema Multi-Modelo e ROI Real

Usar o modelo mais caro para todas as etapas — ler arquivos, gerar boilerplate, rodar testes, corrigir lint e revisar — desperdiça cota e dinheiro sem ganho proporcional de qualidade. Com o estado no Git e `AGENTS.md` como cola agnóstica, cada modelo passou a operar no papel de maior retorno.

![Pipeline Multi-Modelo: Sessão Limpa, Auditoria Cruzada e Consumo Real](/images/agentes-multi-modelo/fluxo-multi-modelo-auditoria.svg)

Abaixo estão os números reais medidos em uma **tarefa complexa completa** do backend financeiro, encerrada com **276 testes passando** (incluindo suíte de integração com Testcontainers):

| Papel no Fluxo | Modelo / Ferramenta | Atividades Executadas | Consumo Real Medido |
|---|---|---|---|
| **Fábrica de Execução** | Gemini Neon Médio (Antigravity) | `/dev`, correções pós-review e `/qa` completo | **~2–3% da cota semanal** por tarefa |
| **Auditor Diário Independente** | Codex CLI (`GPT-6 Luna`) | 4 rodadas de auditoria estática + atualização de `REVIEW.md` | **~88K tokens** (~2% da cota mensal no plano gratuito; **~1%** em sessão limpa por tarefa) |
| **Arquiteto Cirúrgico** | Claude Sonnet | `SPEC.md` inicial, auditoria enxuta em tarefas críticas e fechamento de fase | **~5% da cota semanal** por auditoria enxuta (metade dos **~11%** de um review completo) |

Dois pontos saltam aos olhos nessa conta:

1. **Sessão limpa reduz custo pela metade:** no Codex CLI, isolar a auditoria em sessão limpa derrubou o consumo para ~1% por tarefa. No Claude Sonnet, restringir a atuação a auditorias enxutas de alto risco reduziu o gasto de ~11% para ~5% da cota semanal.
2. **Desacoplamento de ferramenta é proteção de orçamento:** como `SPEC.md`, `TASKS.md`, `REVIEW.md` e `AGENTS.md` vivem no repositório, o fluxo continua funcionando mesmo se uma cota acabar ou um provedor mudar de preço.

---

## 6. Limites, Trade-offs e Lições Aprendidas

Nenhum processo de engenharia é gratuito, e vale registrar o que exige disciplina contínua neste modelo:

- **Curadoria dos playbooks dá trabalho:** é tentador adicionar "só mais uma regra" a cada bug encontrado. Sem revisão periódica para manter os arquivos abaixo de 140 linhas, os playbooks viram o mesmo entulho de contexto que a Camada 1 evita.
- **O *Grill-me* cobra atenção humana:** responder a 5–8 perguntas difíceis antes de codar exige que o engenheiro realmente entenda o domínio e tome decisões explícitas. O processo não substitui o pensamento arquitetural — ele obriga esse pensamento a acontecer na hora certa.
- **Commitar entre fases parece burocrático no início:** abrir uma sessão nova para cada etapa quebra o hábito de "continuar no mesmo chat", mas é exatamente essa quebra que mantém o contexto limpo e o histórico auditável.

No saldo final, a descoberta mais útil deste laboratório não tem nada a ver com encontrar um "modelo definitivo". O ganho real veio de aplicar fundamentos clássicos de engenharia de software ao trabalho com agentes: **conhecimento destilado, menor privilégio, estado versionado no Git, testes reais contra banco de verdade e auditoria cruzada entre famílias distintas de modelos**.
