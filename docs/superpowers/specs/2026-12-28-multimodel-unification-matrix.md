# Unificação multimodel × main: impactos, conflitos e soluções

Data: 2026-12-28. Repos: este fork (`camillanapoles/superpowers-antigravity`,
branch `arena/9f5fc996-superpowers-antigravity`) e
`yottabit42/superpowers-agy-multimodel` (`multi/main` = `e9dbb27`).

## Resposta curta

**As duas funcionalidades estão unificadas numa árvore só:** a árvore
completa da `main` (v7.1.0 + hotfixes v7.1.0.1/v7.1.0.2, agora
v7.1.0.3) mais a camada de roteamento multimodel portada de forma
adaptada — nunca por merge. Resultado: 18 skills, 24 agentes
bundled, um único ladder de modelos (display names Neon → Hydrogen),
um único fallback adapter e todos os gates estáticos verdes.

## Método (por que não é merge)

- `multi/main` descende de `33c9cb5` (a linha `forked/01`, árvore
  v6.3.0); `main` descende do upstream v7.1.0. **Merge-base nulo** —
  um merge traria a árvore legada inteira de volta e quebraria os
  gates da linha v7. A decisão `forked/init` × `main` (seguir a
  `main`, preservar `forked/01`) continua valendo.
- Delta medido antes do port (`HEAD` × `multi/main`): 199 arquivos,
  +16.280/−10.960; 70 arquivos só da `main`, 68 só do multimodel,
  100 caminhos comuns dos quais 72 divergem. O port foi **funcional e
  adaptado**: cada peça multimodel (roteador Step-0, agentes
  especialistas, skills `start-*`, fallback adapter, Best-of-N,
  dual review, verifier) foi reescrita sobre os contratos atuais.

## Matriz de conflitos

| # | Conflito / impacto | Solução adotada | Evidência |
|---|--------------------|-----------------|-----------|
| C1 | Histórias não relacionadas; merge-base nulo | Port funcional adaptado sobre a árvore v7.1.0.2, sem tocar `forked/01` | Suíte completa verde (abaixo) |
| C2 | Multimodel nomeava modelos por tier (`flash`/`pro`); a `main` usa display names (Neon/Carbon/Helium/Hydrogen) e `pro` nunca é despachado | Ladder display-name é canônico; tiers multimodel mapeiam por papel (`quota`→economy, `same`→custom parity, twins `*-flash` só sem argumento `Model`) | model-selection §3/§4 (ambas as cópias byte-idênticas); E18/E19/E20 |
| C3 | Config legada multimodel (`default_mode`, `role_models`, `max_concurrent_inherit=8`) sem equivalente | Cascata comando → `.superpowers/config.json` → `~/.gemini/superpowers_config.json` → defaults; persistir só a pedido explícito, com `.gitignore` `*` | Step-0 em using-superpowers; skills `start-superpowers(-multimodel)`; rule-sync PASS |
| C4 | Agentes multimodel traziam `hidden: true`, propriedade ausente da tabela oficial de frontmatter | Removido de todos os agentes; twins `*-flash` despacháveis quando o produto os lista | Docs oficiais de subagents [S5]; **live check pendente** (ver §Pendências) |
| C5 | Bodies multimodel nomeavam ferramentas aposentadas (`send_message`, `schedule`) e `define_subagent` em prosa de executor | Removidas dos agentes portados; envelope `[ROLE:]`/`<SUBAGENT-STOP>` de folha; `define_subagent` só dentro do fallback adapter (model-selection §7), nunca como prosa de executor | E9 reescrito (permitido só em `references/model-selection.md`); purity PASS |
| C6 | Multimodel recomendava `Workspace: "share"` para shards disjuntos | `share` segue não-recomendado (como volta é não verificado); `branch` banido; shards que editam usam `implementer` com `inherit` | E8/E14 mantidos |
| C7 | Contratos atuais que um port ingênuo quebraria: `final-reviewer` RANGE INVALID, formato exato do `session-analyst`, regra FILES do `bundle-scrubber`, rounds 1–5 do fix-loop, `final-fixes` sem re-review | Primários atuais intocados nesses contratos; portados só ganham o envelope de folha; diagnosing continua o da `main` (o diff multimodel de 15 arquivos foi rejeitado como está) | Checks 7a–7f do frontmatter; E6/E7; estrutura de diagnosing PASS |
| C8 | Roster divergente: multimodel tinha 20 agentes com nomes/tiers próprios; `main` tinha 9 | 24 agentes: os 9 atuais + `architect`, `codesigner`, `planner`, `designdoc-drafter`, `verifier`, `research-flash`, `skills-implementer`, `skills-devils-advocate`, `superpowers-multimodel` (orquestrador `mainAgent`, nunca despachado) + 6 twins `*-flash` criados | `test-agent-frontmatter.sh` 7(f): tabela do README = stems de `agents/` com tier = `model:` ou inherit |
| C9 | Versões: multimodel em 7.0.0, `main` em 7.1.0; manifests devem espelhar badge e primeira nota | Manifests ficam 7.1.0; nova nota de hotfix v7.1.0.3 (padrão 4-part dos hotfixes anteriores) | Packaging checks 2 e 6 PASS (18 skills com uma linha cada no README) |
| C10 | Skills `executing-plans`/`subagent-driven-development` passaram de 24 KB (limite do `agy plugin validate`) | Detalhe de Tier 3 e do verifier movido para `references/`; SKILLs enxutas com ponteiros | skill-size PASS (23.888 B e 23.860 B) |
| C11 | Tokens de config (`max_concurrent_inherit` etc.) eram backticked desconhecidos no purity check 6 | Linhas `not-a-tool` em `known-tools.txt` no mesmo commit (Rule 1 do arquivo) | Purity check 6 PASS |
| C12 | Multimodel espelhava o bootstrap inline; a `main` usa `@-import` em `rules/using-superpowers.md` | Mantido o `@-import`; Step-0 vive dentro do SKILL.md referenciado | Rule-sync PASS |
| C13 | Sem `Model` no tool, multimodel despachava twins com tier no frontmatter | Twins só como fallback sem-argumento (um `Model` de dispatch seria ignorado neles); com `Model`, primário + ladder | §4 do model-selection; E19 |
| C14 | Pressão de quota/capacidade (429) sem regra no multimodel | Step-down de um rung (piso Low) ou para o twin sem-argumento, com `Ruling:` no ledger; nunca um worker paralelo novo para fugir da pressão | §4; fix-loop referencia a regra |

## O que a unificação liga (interoperabilidade interna)

- `using-superpowers` Step-0 (Routes 0–7, com yield para hosts
  `/swarm`, `/teamwork*`, `/boost`, `/browser`) decide modo
  auto/solo/subagents antes de qualquer skill de execução.
- Brainstorming: pesquisa fatiada (`research`/`architect` em
  paralelo) e rascunho delegado (`codesigner` → handoff →
  `designdoc-drafter`) antes do builder check.
- Writing-plans: delegação por tier — Tier 2 um `planner`; Tier 3
  `architect` + Best-of-N com dois `planner` em
  `.superpowers/planning/<slug>/`, sintetizado pelo controlador.
- Executores: Tier 3 roda dual review de código; todo plano termina
  no gate do `verifier` antes do Finish; os dois executors leem o
  mesmo model-selection e o mesmo fallback adapter (§7: registro
  declarado → retry `superpowers:` → `self` → caminho sem-tool do
  host, sem pular nenhum gate).
- Dispatch paralelo, requesting-code-review, writing-skills,
  verification-before-completion e diagnosing resolvem modelo pelo
  mesmo ladder; `max_concurrent_inherit=8` limita despachos
  resolvidos para `inherit` em ondas.

## Validação executada

`tests/run-tests.sh`: todos os gates PASS — purity, layout,
frontmatter (checks 1–7 incl. 7f), purity-hook, rule-sync,
packaging (checks 1–8), estrutura de diagnosing, execution-skills
(E1–E20), skill-size, layout de skills, release-notes bullets.
Único SKIP: `test-render-graphs.sh` (sem Graphviz no sandbox;
pré-existente, exit 77). `agy` não está instalado neste sandbox,
logo nenhum live check foi executado aqui.

## Pendências (live checks no `agy` do mantenedor)

1. **LC-1 `hidden:`** — confirmar que remover a chave não muda a
   listagem/despacho dos twins `*-flash`; a doc oficial [S5] não
   lista a propriedade, então a remoção é a leitura fiel.
2. **LC-2 twins sem `Model`** — despachar `spec-reviewer-flash` etc.
   num tool sem argumento `Model` e confirmar o tier efetivo.
3. **LC-3 `define_subagent`** — a grafia dos parâmetros varia por
   definição do tool; §7 manda copiar a grafia declarada, nunca
   adivinhar. Confirmar a forma do CLI atual antes de depender da
   Fase 1.
4. **LC-4 step-down sob 429** — exercitar a regra §4 uma vez com
   `agy usage --json` baixo e conferir o `Ruling:` no ledger.
