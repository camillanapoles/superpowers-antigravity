# Auditoria do fork: diff contra o original e seleção de modelo/agente no CLI

Data: 2026-12-28. Fork auditado: `camillanapoles/superpowers-antigravity`
(= espelho do fork `roundpilot/superpowers-antigravity`), HEAD `b823d0e`
(v7.1.0.1, 2026-12-22). Original: `obra/superpowers` v7.1.0 (tag `c14dfd8`,
`main` em `522986d`). Nesta cópia local `main` == HEAD (commit único
grafted), então o diff real é contra o upstream `obra/superpowers`, não
contra a branch local. Atualização posterior, mesmo dia: a comparação
`forked/init` × `main` × `forked/01` e a decisão de base estão em
`2026-12-28-forked-init-vs-main-interop.md` (`forked/init` ≡ `main` ≡
`roundpilot/main` em `b823d0e`; a divergência real é a linha antiga
`forked/01`/`02`, preservada sem merge).

## 1. Qual é o diff (fork × original)

`git diff v7.1.0 HEAD`: **297 arquivos — 153 só no original (deletados no
fork), 79 só no fork, 63 modificados, 2 renomeados**
(+15.384 / −31.090 linhas). O upstream está na mesma versão base (v7.1.0);
não há drift de versão pendente além do hotfix v7.1.0.1 do fork.

| Direção do fork | Evidência |
|---|---|
| Sai a portabilidade: 9+ harnesses (manifestos `.claude-plugin`, `.codex-plugin`, `.cursor-plugin`, `.kimi-plugin`, `.muse-plugin`, `.hermes-plugin`, `.devin-plugin`, `.opencode`, `.pi`), bootstrap por sessão (`hooks/session-start`), scripts auxiliares de SDD (`sdd-workspace`, `task-brief`, `review-package`), servidor visual do brainstorming | 153 arquivos deletados; `README.md` (§ What's Different) |
| Entra Antigravity nativo: skills usam direto `view_file`, `run_command`, `invoke_subagent` etc., sem camada de tradução de tools (~500 tokens/sessão economizados, sem raciocínio de mapeamento) | `README.md` § What's Different, itens 1–3 |
| Agentes bundled read-only (o upstream despacha reviewer com toolset cheio) | `agents/`: `implementer`, `implementer-flash/pro`, `spec-reviewer`, `code-reviewer`, `re-reviewer`, `final-reviewer`, `session-analyst`, `bundle-scrubber` |
| Skills enxutas em `references/` (limite 24 KB do `agy plugin validate`), ledger em `.superpowers/sdd/<plano>/progress.md`, workspace mode por papel | `skills/subagent-driven-development/references/`, `tests/skill-size` |
| Capacidades novas: mockups HTML no brainstorming, skill `browser-testing`, skill `diagnosing-superpowers`, gate de pureza de tools (`hooks/purity-check.mjs`), coordenação async (`manage_task`, `send_message`, `schedule`) | `README.md` § Core Enhancements |
| Testes próprios de layout/pureza/frontmatter do plugin Antigravity | `tests/antigravity/` (17 scripts) + `tests/run-tests.sh` |

Resumo em uma frase: o fork troca multi-plataforma por **nativo
Antigravity (app 2.0, IDE e CLI `agy`) com menos tokens de contexto** —
e é essa direção que a auditoria de modelo precisa respeitar: nada de
reintroduzir a camada de mapeamento do upstream.

## 2. Auditoria de modelo/agente no estado `b823d0e` (v7.1.0.1)

O que já existia: `subagent-driven-development` (SDD) tinha a seção
Model Selection do upstream, com o patamar mais capaz nomeado —
Gemini Neon (High), senão Carbon (High), nunca `pro` — e os 4 prompts
de tarefa exigiam `Model: "<REQUIRED: per SKILL.md Model Selection>"`.
Os gaps estavam fora do SDD e na nomenclatura:

| # | Gap | Evidência (estado b823d0e) |
|---|---|---|
| G1 | Agentes paralelos sem modelo: herdam a sessão (tipicamente Neon, o mais caro) multiplicado pelo nº de agentes | `skills/dispatching-parallel-agents/SKILL.md`: dispatch `self` sem `Model` |
| G2 | Diagnosing proibia modelo por dispatch e os agentes travavam `model: inherit` (que **ignora** o `Model` do dispatch — CLI 1.6.2, run 11 da §3.10) | `references/session-discovery.md`: "Set no per-dispatch `Model`"; `agents/session-analyst.md`, `bundle-scrubber.md`: `model: inherit` |
| G3 | Code-review avulso sem modelo no template | `skills/requesting-code-review/code-reviewer.md`: dispatch sem `Model`; `final-reviewer` descrito como "your session's model" |
| G4 | Builder-check do brainstorming sem modelo | `skills/brainstorming/builder-check-prompt.md`: `self` sem `Model` |
| G5 | `flash`/`pro` viraram nomes enganosos: o mapa é server-supplied e mudou 3× (3.8 Flash → Hydrogen → Hydrogen High/Helium XHigh); nenhum modelo "Flash" está no picker pessoal (seguem só no catálogo Enterprise) | §3.10 da referência de plataforma, runs 5–12; `agents/implementer-flash.md`/`implementer-pro.md` sem essa ressalva |
| G6 | Sem dimensão de **effort** (Low/Medium/High/XHigh) nem perfis: "cheap/standard/most capable" era julgamento livre do agente — e a sonda mostrou que agente livre **não ranqueia** modelos (mandou final-review para `pro` até nomearem os modelos) | §3.10, "final-review model tests" de 2026-12-22 |
| G7 | Sem leitura de quota da assinatura: nenhum skill lia `agy usage --json` nem tentava preservar bucket | busca por `usage`/`quota` em `skills/`: zero ocorrências |
| G8 | Execução inline e diagnóstico rodam na sessão inteira, mas nada dizia para lançar a sessão no modelo certo (o único lever nesses caminhos) | `skills/executing-plans`: só a menção genérica a "mid-tier session model" |

## 3. Base atualizada — modelos do CLI em dezembro/2026

Sua leitura está correta **para planos pessoais**: a família Flash
saiu do picker pessoal (Gemini 4 Argon, Gemini 3.x Flash e Gemini 3.1
Pro permanecem **só no catálogo Enterprise** na tabela oficial;
GPT-OSS-120b e Claude 4.6 sumiram da tabela). A validação contra a
doc oficial está em `2026-12-28-cli-model-validation.md`. O lineup
atual, por plano (página oficial de modelos, checada 2026-12-28):

| Modelo | Slugs (`agy models` / `agy --model`) | Thinking | Planos |
|---|---|---|---|
| Gemini Neon | `gemini-4-neon-low/medium/high/xhigh` | Low–XHigh (default High) | Pro pago, Ultra, Enterprise — **não Free/Plus** |
| Gemini Carbon | `gemini-4-carbon-low/medium/high` | Low–High | Pro pago, Ultra, Enterprise |
| Gemini Helium | `gemini-helium-low/medium/high/xhigh` | Low–XHigh (default High) | Todos; default em Free/Plus/trial Pro |
| Gemini Hydrogen | `gemini-4-hydrogen-low/medium/high/xhigh` | Low–XHigh | Todos |
| Orchestrator | `gemini-pro-orchestrator` (+`-neon`) | planner+executor | Pro pago/Ultra/Ent; **só agente principal, nunca subagente** |
| Claude Opus/Sonnet 5.5 | `claude-opus-5-5-*`, `claude-sonnet-5-5-*` | Low–High | Grupo de quota separado (Claude/GPT) |

Fatos de CLI que mudam a seleção (referência de plataforma §3.10):

- **Dispatch ≠ launch**: o release notes oficial do CLI 1.6.2
  (repo `google-antigravity/antigravity-cli`) adicionou "support for
  subagents to run on any Gemini model enabled in your model picker …
  when the main conversation uses a Gemini model on a personal Google
  Account"; a grafia como *display name* da lista da tool (ex.:
  `Gemini Neon (Low)`, "only if explicitly requested by the user") é
  observação do mantenedor (run 11), enquanto `agy --model` usa o slug
  (doc oficial de headless). Um nome ao outro falha.
- **Tiers server-mapped [MO]**: `flash`/`pro` no frontmatter rodaram, sob
  pai Neon no 1.6.2, Hydrogen High e **Helium Extra High** — ou seja,
  `pro` já não é "um degrau acima", pode ser o effort mais caro. Sob
  pai Claude, a tool lista só os três tiers. A doc oficial só nomeia
  os tiers (`inherit`/`flash`/`pro`, default `inherit`).
- **Quota em dois grupos** (Gemini × Claude/GPT), cada um com bucket de
  5h + semanal; a doc de planos diz que os limites acompanham a
  quantidade de trabalho por prompt, e medição do mantenedor viu Opus
  a 2× o Sonnet no mesmo prompt. `agy usage --json` (adicionado na
  **1.5.22**, release notes oficial; exceto sign-in por API key) expõe
  fração restante e reset por bucket.
- **Headless frio gasta mais**: cada `agy -p` novo começa com cache
  frio (exemplo oficial em streaming: `cache_read_tokens` 0 no turno 1
  → 30.214 no turno 2 da mesma sessão); o multiplicador 2,5–7,2× é
  medição de usuário em fórum, não doc de produto. Sessão única e
  quente é o modo econômico para planos longos.

## 4. O que foi implementado neste branch (v7.1.0.2)

Seleção **agente + modelo** unificada, CLI-first, sem nova camada de
tradução: a skill lê os valores que a tool definition lista e resolve
para eles; o usuário pode fixar perfil ou modelo exato em português
natural na mensagem de lançamento.

| Arquivo | Mudança |
|---|---|
| `skills/subagent-driven-development/references/model-selection.md` (+ cópia idêntica em `executing-plans`, padrão do `branch-guard`) | Referência canônica: detecção via tool/`agy models`, perfis **economy/balanced/quality/custom** com ledger `Setup: model profile …`, tabela papel→modelo (inclui effort), fallbacks (só tiers; sem `Model` usa `implementer-flash/pro`), guard de quota via `agy usage --json`, e lançamento de sessão (`agy --model <slug>`) |
| `skills/subagent-driven-development/SKILL.md` | Model Selection enxuta apontando para a referência (mantém as frases fixadas pelo teste E18); libera o orçamento de 24 KB |
| `skills/executing-plans/SKILL.md` | Ponteiro para a referência + regra: sessão inline não troca o próprio modelo no meio — vira aviso de lançamento + ruling |
| `skills/dispatching-parallel-agents/SKILL.md` | `Model` explícito por agente (investigações Hydrogen Medium/Low; escrita pela completude do prompt) — fecha G1 |
| `skills/requesting-code-review/SKILL.md` + `code-reviewer.md` | `Model` obrigatório no template; final-review Neon/Carbon (High) — fecha G3 |
| `skills/diagnosing-superpowers/SKILL.md` + `references/session-discovery.md` | Analistas Hydrogen (Medium), scrubber Hydrogen (Low); removido "Set no per-dispatch Model" — fecha G2/G7 |
| `skills/brainstorming/SKILL.md` + `builder-check-prompt.md` | Builder-check com `Model` Hydrogen (Medium) — fecha G4 |
| `agents/session-analyst.md`, `agents/bundle-scrubber.md` | Sem linha `model:` (política `NO_MODEL` no teste): o `Model` do dispatch volta a valer no CLI 1.6.2 — hoje eram os únicos bundled travados em `inherit` |
| `agents/implementer-flash.md`, `implementer-pro.md`, `final-reviewer.md` | Descrições honestas: tiers legados server-mapped (Hydrogen High / Helium XHigh), só quando não há `Model` no dispatch — fecha G5 |
| `README.md` (§ Bundled agents + § Choosing models in the CLI terminal), `RELEASE-NOTES.md` (v7.1.0.2), referência de plataforma §3.10 | Documentação: tabela plano × modelo, comandos `agy models/usage/--model`, grupos de quota, catálogo Enterprise |
| `tests/antigravity/test-execution-skills.sh` (E19), `test-agent-frontmatter.sh` (`NO_MODEL`) | Gate: cópias idênticas da referência, todo dispatch site com `Model`, nenhum `model:` em agente escolhível |

## 5. Como usar no terminal

```bash
agy models                                # slugs que a SUA conta/plano tem
agy usage --json                          # quota Gemini × Claude (5h/semanal)
agy --model gemini-4-hydrogen-medium      # sessão balanced econômica p/ inline
agy --model gemini-4-neon-high            # só se o plano inclui Neon
```

Na mensagem de lançamento, sem editar nada:

- "execute o plano em **perfil econômico**" → economy (implementer
  Hydrogen Low/Medium, reviewers descem um effort, final Helium High)
- "execute com **qualidade**" → quality; nada pedido → balanced
- "final review em **Gemini Carbon (High)**" → custom por papel, vale
  do próximo dispatch e é ledgerizado como instrução sua

Dentro da sessão: `/model`, `/effort`, `/usage`, `/agents`. Atenção:
display name (`Gemini Neon (High)`) é para dispatch; slug
(`gemini-4-neon-high`) é para `agy --model`. Assinatura Free/Plus não
tem Neon/Carbon: o ledger cai para Helium/Hydrogen sozinho.

## 6. Verificação e limites

- Gates estáticos: `tests/run-tests.sh` (gate+unit) — **todos os gates
  PASS** (pureza, layout, frontmatter, hook, rule-sync, packaging,
  estrutura do diagnosing, execution-skills E1–E19, skill-size,
  skill-layout, release-notes) e unit PASS, exceto 1 SKIP pré-existente
  de ambiente (`test-render-graphs`: Graphviz não instalado aqui).
- **Não** executado live: esta sandbox não tem `agy` instalado nem
  conta Google; display names de `Model` no app 2.0/IDE seguem
  `[U]` (não testados), o mapa `flash/pro` em contas Ultra/API-key
  também, e os limiares do guard de quota (⅕ do bucket) são heurística
  deste fork, não regra do Google. O comportamento na sessão real do
  usuário deve ser confirmado com `agy models` + um dispatch de sonda.

## Fontes

- Modelos, níveis e planos: https://antigravity.google/docs/models/
- `agy usage --json`: https://antigravity.google/docs/cli/commands/usage/
- Slugs observados em `agy models` (dez/2026): https://github.com/JoseGalRe/openchamber-extension-antigravity/issues/4
- Quota headless frio × sessão quente: https://discuss.ai.google.dev/t/headless-agy-p-quota-consumption-vs-interactive-cli-on-google-ai-ultra-krw-300-000-mo/198073
- Referência de plataforma do próprio repo (§3.10, runs 1–12):
  `docs/superpowers/specs/2026-09-25-antigravity-platform-reference.md`
