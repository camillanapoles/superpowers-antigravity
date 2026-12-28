# Roteamento multimodel unificado: mecânica, consulta de modelos e handoff

Data: 2026-12-28. Base: commit `681f036f` (v7.1.0.3) na branch
`arena/9f5fc996-superpowers-antigravity`. Docs irmãs:
`2026-12-28-multimodel-unification-matrix.md` (conflitos C1–C14),
`2026-12-28-cli-model-validation.md` (claims × fontes),
`2026-12-28-forked-init-vs-main-interop.md` (decisão main × forked/01).

## 1. Objetivo final (repassar sempre, não renegociar)

Unir **a funcionalidade completa da `main`** (v7.1.0 + hotfixes) com o
**roteamento multimodel** do fork yottabit42, garantindo
interoperabilidade total entre os dois lados e com o `agy` atual —
seleção explícita de agente **e** de modelo em todo dispatch, para
otimizar quota/assinatura, **sem** adaptação determinística a nomes
de modelo: a rota consulta o que o tool oferece **no momento do
dispatch**, então um update do `agy` não quebra o escopo.

## 2. Como o roteamento é realizado (mecânica atual)

Ordem obrigatória: **skill governante primeiro, Step-0 depois**
(`skills/using-superpowers/SKILL.md`). Roteamento nunca substitui a
regra de invocar a skill aplicável.

1. **Host yield:** se o parceiro invoca host embutido (`/swarm`,
   `/teamwork`, `/teamwork-preview`, `/boost`, `/browser`), o
   Superpowers cede: atua como folha dentro do host, sem router
   concorrente e sem envelope `[ROLE:]` nos dispatches do host.
2. **Classificação única** na primeira resposta à tarefa (first
   match wins), anunciada em uma linha:
   `Route: <N> (<mode>) — <reason> [Profile: ...]`
   - Route 0: override explícito (`/start-superpowers*`, pedido de
     subagentes/modo/perfil). `mode=subagents` ignora a Route 1
     para mutações de código.
   - Route 1: cirúrgico/leitura (≤2 arquivos acoplados, <150
     linhas, sem design aberto) → direto no contexto; escala para
     Route 4 se crescer ou o teste falhar.
   - Route 2: survey aberto (9+ arquivos) → `architect` + shards
     `research` fatiados (≤10 arquivos ou 150 KB/shard).
   - Route 3: bug persistente (2+ tentativas) → systematic-debugging
     governa; fix delegado só a partir da causa-raiz.
   - Route 4: feature acoplada (3–8 arquivos) → plano + executor
     escolhido; final review + verifier.
   - Route 5: arquitetural (cross-package, migração, segurança) →
     mapa `architect`, Best-of-N de planners sintetizado pelo
     controlador, dual review Tier 3 no SDD.
   - Route 6: 3+ fatias independentes → dispatching-parallel-agents
     + verifier no resultado integrado.
   - Route 7: design/plano/skill subespecificado → skill governante
     lidera; especialistas delegados quando houver tool e modo ≠ solo.
3. **Modos:** `auto` (default: Route 1 permitida, especialistas
   delegados), `solo` (nunca despacha), `subagents` (delegação
   estrita). **Cascata de config:** comando da sessão →
   `<repo>/.superpowers/config.json` → `~/.gemini/superpowers_config.json`
   → defaults (`auto` + balanced, `max_concurrent_inherit: 8`).
   Persistir só a pedido explícito (com `.gitignore` `*`).
4. **Folhas herméticas:** todo specialist prompt abre com
   `[ROLE: <role>]` + `<SUBAGENT-STOP>` + envelope
   GOAL/TASK/SCOPE/CONTEXT/CONSTRAINTS/VERIFICATION. Quem recebe
   nunca relê roteamento nem despacha (contrato nos agentes).

## 3. Agentes: função × modelo (24 agentes, 18 skills)

Sim — **todo agente tem função definida e regra de modelo**, mas a
regra não é "um modelo grudado no agente": é o **ladder por papel**
(model-selection §3), resolvido a cada dispatch. O frontmatter só
fixa modelo nos fallbacks sem-argumento.

| Grupo | Agentes | Modelo (regra) |
|---|---|---|
| Executor (primários, sem `model:` → dispatch decide) | `implementer`, `spec-reviewer`, `code-reviewer`, `re-reviewer`, `final-reviewer`, `verifier` | Ladder §3 por papel: implementer Hydrogen Low/Medium ou Helium High (escalação); reviewers idem; final Neon High senão Carbon High, nunca `pro` |
| Twins sem-argumento (`model: flash`) | `spec/code/re-reviewer-flash`, `verifier-flash`, `planner-flash`, `designdoc-drafter-flash`, `research-flash`, `implementer-flash` (`pro` idem) | Só quando o tool **não tem** argumento `Model`; com `Model`, usar o primário (um dispatch `Model` seria ignorado no twin) |
| Especialistas de processo (sem `model:`) | `architect`, `codesigner` (Neon/Carbon High), `planner` (Hydrogen Medium Tier 2; Helium High Tier 3), `designdoc-drafter` (Hydrogen Medium), `verifier` (Hydrogen Medium) | Ladder §3 |
| Skills (sem `model:`) | `skills-implementer` (Helium Medium/High), `skills-devils-advocate` (Helium High) | Ladder §3; só via writing-skills |
| Diagnosing (sem `model:`) | `session-analyst` (Hydrogen Medium), `bundle-scrubber` (Hydrogen Low) | Dispatch escolhe; omitir rodaria tudo no modelo da sessão |
| Orquestrador | `superpowers-multimodel` (`mainAgent: true`, `subagent: false`) | Nunca despachado como subagente; é o ponto de entrada multimodel estrito |
| Embutidos do produto | `research`, `browser`, `image-generator`, `self` | `self` honra o `Model` do dispatch campo a campo (fallback §7) |

Perfis `economy`/`balanced`(default)/`quality`/`custom` deslocam a
ladder uma etapa de effort (piso Low; Extra High nunca é default de
perfil). Legados: `quota`→economy, `same`→custom paridade de sessão
(`Model: "inherit"` explícito e ledgerado, nunca omissão silenciosa).

## 4. Momentos determinísticos de consulta/convocação de modelo

Não há consulta "em tempo de release": há **pontos fixos de
decisão** dentro de cada sessão/tarefa:

| Momento | O que se consulta | Onde |
|---|---|---|
| M0 — abertura | Rota (0–7), modo e perfil em vigor (comando > config repo > config global > defaults) | Step-0; `start-superpowers(-multimodel)` |
| M1 — Setup do executor | Perfil concreto ledgerado (`Setup: model profile ...` com os valores resolvidos); quota guard: `agy usage --json` **uma vez** antes de plano longo, quando disponível | model-selection §2/§5 |
| M2 — **cada dispatch** | Rung do papel (§3) **soletrado como a definição do tool lista**; twin somente se não houver argumento `Model` | Todo site de dispatch (E19) |
| M3 — falha de dispatch | `Model` desconhecido → retry **uma vez** com `inherit` + ledger; 429/capacidade → step-down de um rung (piso Low) ou twin sem-argumento + `Ruling:`; no piso, parar e reportar o reset | §4; fix-loop |
| M4 — execução inline | A sessão nunca troca o próprio modelo: divergência vira linha de Setup com o slug de relançamento ao parceiro | executing-plans; §6 |
| M5 — update do `agy` | Re-detectar o que o tool oferece (§1), remapear por força relativa se um nome sumir (§4), rodar os gates e os LCs | §1/§4 + §8 abaixo |

## 5. Por que o escopo sobrevive a um update do agy

Princípio: **nome de modelo nunca é constante do plugin; é dado de
runtime.** Três travas:

1. A definição do `invoke_subagent` é a fonte da verdade dos
   valores de `Model` (model-selection §1): "escolha dos valores
   que ela lista, soletrados como ela soleta; nunca invente nome".
2. `flash`/`pro` são **labels servidor-side** mutáveis sem release
   do plugin (observado: mudaram 3× entre nov/2026 e CLI 1.6.2) —
   por isso o ladder usa display names e `pro` é proibido no final
   review; twins são fallback, não caminho principal.
3. Falha tem semântica fechada (M3): desconhecido→`inherit` 1×,
   429→step-down 1 rung. Um modelo renomeado vira no máximo um
   retry ledgerado, nunca um erro fatal nem uma sessão muda.

Onde mexer quando o `agy` mudar (um lugar por sintoma):

| Sintoma no update | Arquivo único a tocar |
|---|---|
| Modelo novo entra/sai do picker | §1 do model-selection (contexto) — a ladder §3 só muda se o **papel** ideal mudar de família |
| Tool para de listar nomes Gemini | §4 já manda mapear por força relativa; nada a mudar estrutural |
| Tier `flash`/`pro` remapeado no servidor | Nada: twins são fallback sem-argumento; registrar a observação no platform-reference §3.10 |
| Propriedade nova de frontmatter | Docs oficiais de subagents primeiro; depois agentes + 7(f) |
| Nome de tool muda | `known-tools.txt` (Rule 1/2) + purity-patterns juntos, com evidência LC |

## 6. Diferenças verificadas main × multimodel e como foram resolvidas

Medido antes do port: 199 arquivos, +16.280/−10.960; 70 só-main,
68 só-multi, 72 caminhos comuns divergentes; merge-base **nulo**.
Matriz completa (C1–C14) em
`2026-12-28-multimodel-unification-matrix.md`. Resumo do que foi
feito e por quê:

- **Port funcional adaptado, nunca merge** — merge traria a árvore
  v6.3.0 de volta e quebraria os gates v7 (C1).
- **Ladder display-name canônico**; tiers multimodel viraram mapa
  de compatibilidade (§2), não segunda ladder (C2).
- **Roster unificado em 24 agentes** com envelope de folha nos
  primários e `send_message`/`schedule` removidos dos portados;
  `*-flash` twins criados só como fallback sem-argumento (C5/C8/C13).
- **`hidden:` removido** — fora da tabela oficial de frontmatter (C4).
- **`share` continua não-recomendado** e `branch` banido (C6).
- **Diagnosing da `main` preservado** (formato exato do analyst é a
  segurança); o mapping `verifier` do multimodel só vale via
  fallback adapter, com o formato do papel respeitado (C7).
- **Versões:** manifests 7.1.0 + nota v7.1.0.3 (C9); **tamanho:**
  detalhe em `references/` (C10); **tokens de config** em
  `known-tools.txt` (C11); **`@-import` mantido** (C12).

## 7. Estado atual (evidência)

Commit `681f036f` (v7.1.0.3), 51 arquivos +1.408/−42, pushed.
`tests/run-tests.sh`: **todos os gates PASS** — purity, layout,
frontmatter 1–7(f), purity-hook, rule-sync, packaging 1–8,
diagnosing-structure, execution E1–E20, skill-size, release-notes.
Cópias do model-selection byte-idênticas (`cmp`). Único SKIP:
render-graphs (sem Graphviz no sandbox, pré-existente).

## 8. Pendências e débitos

**Pendências (exigem `agy` real; sandbox não tem):**

- LC-1: confirmar que remover `hidden:` não altera listagem/despacho
  dos twins (doc oficial não lista a propriedade).
- LC-2: despachar `*-flash` num tool sem argumento `Model` e
  confirmar o tier efetivo servidor-side.
- LC-3: grafia dos parâmetros do `define_subagent` no CLI atual
  (§7 manda copiar a grafia declarada, nunca adivinhar).
- LC-4: exercitar o step-down sob 429 com `agy usage --json` baixo
  e conferir o `Ruling:` no ledger.

**Débitos técnicos assumidos:**

- Margem fina de tamanho: SDD 23.888 B e executing-plans 23.860 B
  (limite 24.000). **Qualquer adição nessas duas SKILLs exige tirar
  detalhe para `references/` antes** — o gate reprova na hora.
- Platform-reference §3.10 é `[MO]` (observação do mantenedor em
  runs CLI 1.5.1/1.6.2), não doc oficial: revalidar a cada release
  do `agy`; o que é oficial está em `2026-12-28-cli-model-validation.md`.
- README diz "77 fewer files (as of v7.1.0 on both sides)": escopado
  à v7.1.0, segue verdadeiro como afirmação histórica, mas deve ser
  recontado se um dia virar claim sobre a árvore atual.
- `forked/01` segue divergente **por decisão registrada**, não por
  esquecimento: nada dela volta sem passar por esta matriz.

## 9. Instruções de continuidade (handoff operacional)

Para a próxima sessão/agente, nesta ordem:

1. **Leia antes de tocar:** este doc → matriz C1–C14 → validation
   matrix → interop (`forked/init` × `main`). Reafirme o objetivo
   da §1; ele não muda com updates.
2. **Nunca** faça merge wholesale de `multi/main` ou `forked/01`
   (merge-base nulo; árvore legada v6.3.0). Port é funcional e
   adaptado, peça por peça, com gate.
3. Branch de trabalho é a única do Arena; commit + push só nela.
   Padrão de versão: manifests parados, nota `v7.1.0.x` no topo do
   RELEASE-NOTES (bullets ≤15 palavras, sem negrito — gate próprio).
4. Ao adicionar agente: frontmatter válido (1–6), linha na tabela
   do README com tier certo (7f), nome em `known-tools.txt` se for
   token backticked novo (Rule 1). Ao adicionar skill: linha única
   `| **<folder>** |` no README (packaging check 6) + contagem
   "18 skills" revisada.
5. Model-selection existe em **duas cópias byte-idênticas**:
   edite a do SDD, `cp` para executing-plans, confira com `cmp`.
   E19/E20 e o size gate vigiam isso.
6. Skills grandes: conteúdo novo vai para `references/`; SKILL.md
   guarda só o gatilho e o ponteiro (margens da §8).
7. Modelo/versão do `agy` mudou? Siga M5 (§4): re-detecte (§1),
   remapee por força relativa se faltar nome, rode a suíte inteira
   e os LCs pendentes que o update tocar. Não "conserte" a ladder
   com slugs novos decorados no texto.
8. Gates obrigatórios antes de qualquer commit:
   `bash tests/run-tests.sh` inteiro verde (SKIP de Graphviz é o
   único aceitável, e só sem Graphviz instalado).
9. Docs de spec em PT-BR, com data e refs; claims sobre o `agy`
   sempre com fonte oficial e rótulo `[MO]`/`[LC]` quando não for.
10. Ao fechar o turno: reporte (a) o que foi verificado, (b) o que
    foi resolvido e por quê, (c) pendências/débitos restantes,
    (d) este handoff atualizado — e repita o objetivo final (§1).

## 10. Objetivo final (copiar para o próximo handoff)

Unificar `main` completa + multimodel com interoperabilidade
garantida entre os lados e com o `agy` vigente; todo dispatch com
agente e modelo explícitos pelo ladder display-name, consultados
nos momentos determinísticos M0–M4; updates do `agy` absorvidos em
M5 sem reescrever rotas; matriz de impactos/conflitos/soluções
mapeada, testada pelos gates e resolvida — como registrado em
`2026-12-28-multimodel-unification-matrix.md` e neste handoff.
