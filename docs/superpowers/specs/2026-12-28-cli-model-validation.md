# Validação das afirmações de modelo contra a doc oficial e os repos oficiais

Data: 2026-12-28. Escopo: tudo que o v7.1.0.2 afirma sobre modelos/agentes
(`skills/subagent-driven-development/references/model-selection.md` e sua
cópia, `README.md` § Bundled agents/CLI terminal, §3.10 da referência de
plataforma, `agents/implementer-flash.md`/`implementer-pro.md`).

Legenda: **[D]** documentado na doc oficial ou release notes do repo
oficial · **[MO]** observado pelo mantenedor (sonda), sem respaldo na doc ·
**[POLÍTICA]** decisão deste fork, não afirmação sobre o produto ·
**[COMUNIDADE]** medido por usuário · **[U]** não verificado.

## Matriz de validação

### A. Modelos, planos e thinking levels

| # | Afirmação nossa | Fonte oficial | Veredito |
|---|---|---|---|
| A1 | Neon/Carbon só Pro pago (trials com dispositivo elegível), Ultra, Enterprise; nunca Free/Plus | Página Models, tabela "Reasoning model" + seção Neon [S1]; página Plans, tabela de planos [S2] | **[D] Confirmado** |
| A2 | Helium e Hydrogen em todos os planos; Helium é default em Free, Plus e trial Pro padrão | [S1] tabela + texto ("default model for Free, Google AI Plus, and standard Google AI Pro trial accounts"); [S2] "Free and Google AI Plus: Gemini Helium and Gemini Hydrogen" | **[D] Confirmado** |
| A3 | Neon e Helium default em High; Neon, Helium, Hydrogen têm nível Extra (`xhigh`); demais Low/Medium(default)/High; Carbon **sem** XHigh | [S1] "Select a model" (Neon/Helium default High + Extra com Hydrogen; "Most adjustable … Low, Medium (default), and High"); lista oficial de `agy models` sem `gemini-4-carbon-xhigh` [S4]; página Effort: `xhigh`/`max` só em modelos que publicam a variante [S6] | **[D] Confirmado** |
| A4 | Helium "built for … parallel subagent tasks" | [S1] seção Gemini Helium | **[D] Confirmado** (sustenta a escolha da ladder, não a impõe) |
| A5 | Argon, Gemini 3.x Flash e 3.1 Pro permanecem **só no catálogo Enterprise**; GPT-OSS-120b e Claude 4.6 sem linha na tabela | [S1] tabela oficial (linhas Enterprise ✅ para Argon/3.8/3.7/3.6 Flash/3.1 Pro; nenhuma linha GPT-OSS/Claude 4.6) | **[D] Confirmado — texto v7.1.0.2 inicial estava errado** ("aposentados para todos"); corrigido |
| A6 | Orchestrator: planner Neon por default (Carbon, Argon-Enterprise, Opus 5.5), executor Helium por default com fallback Hydrogen; é escolha de sessão principal | [S1] tabela Orchestrator + seção "Antigravity CLI" (`gemini-pro-orchestrator`, `/model` Planner/Executor, `--effort` não se aplica) | **[D] Confirmado**; "nunca subagente" é **[POLÍTICA]** (a doc o trata como par planner+executor da conversa principal) |
| A7 | Claude Opus 5.5 e Sonnet 5.5 existem como modelos de reasoning (não-trial Pro**, Ultra, Enterprise) em Low/Medium/High | Disponibilidade: [S1] tabela (linhas Claude 5.5 com nota `**` non-trial); esforços/slugs: saída real de `agy models` capturada por usuário (claude-opus-5-5-low/medium/high etc.) | **[D] disponibilidade; [MO] slugs/efforts** |

### B. Comandos, slugs e dispatch

| # | Afirmação nossa | Fonte oficial | Veredito |
|---|---|---|---|
| B1 | `agy models` lista slug + display name por identificador da conta | [S4] "Select a model, effort, or agent" (lista `gemini-4-neon-xhigh … Gemini Neon (XHigh)`, `gemini-pro-orchestrator-neon`/`gemini-pro-orchestrator`, Argon/Flash na lista); [S7] subcomando `agy models` | **[D] Confirmado**, inclusive os slugs que escrevemos |
| B2 | `agy --model <slug>` fixa o modelo; slug desconhecido **não** cai para outro modelo: exit 1 com `ERROR` | [S4] "doesn't silently fall back when `--model` names an unknown model. It exits non-zero"; exemplo `model does-not-exist-model is not recognized as a known model` | **[D] Confirmado** |
| B3 | Subagente pode rodar em qualquer modelo Gemini do picker (conta pessoal, pai Gemini), além dos tiers | Release notes oficiais do repo `google-antigravity/antigravity-cli`, tag **1.6.2**: "Added support for subagents to run on any Gemini model enabled in your model picker…" [S8] | **[D] Confirmado no repo oficial** (a doc de subagents ainda só documenta tiers no frontmatter) |
| B4 | O `Model` do dispatch aceita esses display names (`Gemini Neon (Low)`), "only if explicitly requested by the user" | Sonda do mantenedor, CLI 1.6.2 run 11 (§3.10); a doc/headless só mostra display names na **saída** de `agy models`, não como valor de dispatch | **[MO] Observado, não documentado** — a skill se protege mandando usar a grafia que a tool definition lista |
| B5 | Frontmatter `model` documentado = `inherit` (default), `flash`, `pro` | [S5] tabela de frontmatter: "`model` \| `inherit` \| Model tier used when invoked (`inherit`, `flash`, or `pro`)" | **[D] Confirmado** ⇒ remover `model: inherit` de analyst/scrubber mantém o default documentado |
| B6 | Dispatch `Model` só é honrado sem linha `model:` no agente (com `inherit` explícito, ele ignora) | Sondas CLI 1.5.1 (runs 1–4) e 1.6.2 run 11 (§3.10) | **[MO] Observado** |
| B7 | Mapa `flash`→Hydrogen High, `pro`→Helium XHigh no CLI 1.6.2 (pai Neon) | Sonda CLI 1.6.2 run 12 (§3.10); a doc oficial não publica o mapa (é server-supplied, mudou nos runs 5–12) | **[MO] Observado** — descrições dos agents dizem "CLI 1.6.2: …", sem atribuir à doc |
| B8 | CLI vigente em 2026-12-28 é 1.6.4; 1.6.3/1.6.4 não mudaram o picker | Tags/releases do repo oficial: 1.6.3 em 2026-12-23, 1.6.4 em 2026-12-24; corpo das notas sem mudança de lineup/picker [S8] | **[D] Confirmado** (ancorar em "1.6.2 or later" continua correto) |

### C. Quota da assinatura

| # | Afirmação nossa | Fonte oficial | Veredito |
|---|---|---|---|
| C1 | Dois grupos (Gemini; Claude/GPT), cada um com limite semanal + de 5h compartilhado no grupo | [S3] "The models in a group share a weekly limit and a five-hour limit" | **[D] Confirmado** |
| C2 | `agy usage --json` no shell; indisponível com sign-in por API key | [S3] "Checking usage from your shell"; "isn't available when you sign in with a Gemini API key" | **[D] Confirmado** |
| C3 | `agy usage` existe desde o CLI **1.5.22** | Release notes oficiais, tag 1.5.22: "Added the `agy usage` subcommand … with `--output-format` … and `--json`" [S8] | **[D] — corrigido**: escrevemos 1.5.26 (era a versão da observação [MO] dos campos JSON) |
| C4 | "Gasto proporcional ao custo do token" | [S2]: limites "correlate with the amount of work the agent performs per prompt" (sem fórmula proporcional); Opus = 2× Sonnet no mesmo prompt é medição [MO 1.5.27] | **Parcial — reescrito** para "drena com o trabalho do prompt; modelo mais caro drena mais (observado)" |
| C5 | Limiar de ⅕ do bucket para baixar effort | Nenhuma fonte (regra do Google não publica limiar) | **[POLÍTICA]** — a skill já rotula: "this plugin's heuristic, not a vendor rule" |

### D. Sessão quente × headless frio

| # | Afirmação nossa | Fonte oficial | Veredito |
|---|---|---|---|
| D1 | Processo novo começa com cache frio; na mesma sessão o turno 2 reaproveita cache | [S4] exemplo oficial em streaming: turno 1 `cache_read_tokens: 0`, turno 2 `30214` na mesma `conversation_id` | **[D] Mecanismo confirmado** |
| D2 | Multiplicador 2,5–7,2× de quota em `agy -p` isolado | Relato de usuário no fórum de desenvolvedores [S10], mesma conta/modelo, antes/depois no `/usage` | **[COMUNIDADE]** — citado só no doc de auditoria como medição de usuário, nunca como doc; skills/README não usam o número |

### E. Diff do fork e a ladder

| # | Afirmação nossa | Fonte | Veredito |
|---|---|---|---|
| E1 | Diff vs `obra/superpowers` v7.1.0: 297 arquivos, 79A/153D/63M/2R | Recomputado de `git diff v7.1.0 b823d0e` contra a tag v7.1.0 [S9] (última tag do upstream em 2026-12-28) | **[D] Confirmado** (número reproduzível) |
| E2 | Ladder papel→modelo (Hydrogen Low/Medium…, final Neon/Carbon High) e perfis economy/balanced/quality/custom | Nenhuma doc recomenda modelo por papel de skill; a doc só orienta qualitativamente [S1] "When to use Orchestrator" (Neon/Carbon = profundidade máxima; Helium/Hydrogen = tarefas rápidas do dia a dia) | **[POLÍTICA]** fundamentada em A3/A4 + B3; apresentada como regra do plugin, não como recomendação do Google |

## Correções aplicadas nesta validação

1. **Versão do `agy usage`**: 1.5.26 → **1.5.22** (`model-selection.md` ×2, README, auditoria, §3.10) [C3].
2. **Argon/Flash**: "aposentados" → **somente Enterprise** na tabela oficial; falha de slug vale para contas pessoais [A5].
3. **Quota proporcional** → redação alinhada à doc de planos + medição rotulada [C4].
4. **Multiplicador headless** rotulado como medição de comunidade; mecanismo ancorado no exemplo oficial de cache [D1/D2].
5. **B3 elevado de [MO] a [D]** com a citação do release notes 1.6.2 do repo oficial; B4/B6/B7 permanecem **[MO]** onde a doc não chega.

## O que continua [U]

- Display names como valor de dispatch no app 2.0/IDE (B4 é CLI 1.6.2).
- Mapa `flash`/`pro` em conta Ultra e com `GEMINI_API_KEY` (B7 é pai Neon/Pro).
- Se o pai Claude também aceita display names de Gemini via dispatch (a definição observada lista só tiers).
- Comportamento real na conta do usuário: confirmar com `agy models` + um dispatch de sonda (ver §6 do doc de auditoria).

## Fontes

- [S1] Models (tabela, thinking levels, Orchestrator, API key): https://antigravity.google/docs/models/
- [S2] Plans and AI credits (planos, quota por trabalho, overages): https://antigravity.google/docs/plans/
- [S3] Model quotas (`/usage`, `agy usage --json`, grupos): https://antigravity.google/docs/cli/commands/usage/
- [S4] Headless mode (`agy models`, `--model`, exit 1, cache em streaming): https://antigravity.google/docs/cli/headless/
- [S5] Custom subagents (frontmatter `model: inherit|flash|pro`, default `inherit`): https://antigravity.google/docs/subagents/
- [S6] Effort (`/effort`, `--effort`, níveis por modelo): https://antigravity.google/docs/cli/commands/effort/
- [S7] CLI reference (`agy models`, `--model`): https://antigravity.google/docs/cli/reference
- [S8] Repo oficial do CLI (releases 1.5.22, 1.6.2, 1.6.3, 1.6.4): https://github.com/google-antigravity/antigravity-cli/releases
- [S9] Upstream `obra/superpowers` v7.1.0: https://github.com/obra/superpowers/tree/v7.1.0
- [S10] Medição de quota headless × interativa (fórum, comunidade): https://discuss.ai.google.dev/t/headless-agy-p-quota-consumption-vs-interactive-cli-on-google-ai-ultra-krw-300-000-mo/198073
