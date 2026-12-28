# `forked/init` × `main`: divergências, decisão e interoperabilidade

Data: 2026-12-28. Repos: `camillanapoles/superpowers-antigravity` (este
fork), `roundpilot/superpowers-antigravity` (fork mantenedor),
`obra/superpowers` (original).

## Resposta curta

**`forked/init` e `main` são o mesmo commit — não há divergência entre
eles.** A divergência real do repositório é **`forked/01` (= `forked/02`)
× `main`**. Decisão: **seguir a árvore da `main`** (v7.1.0.1 + o
v7.1.0.2 desta branch) como base de conteúdo, **preservar `forked/01`
intacta** como âncora histórica e **não portar** sua árvore legada. É
essa combinação que garante interoperabilidade completa (justificativa
na §4).

## 1. Topologia (verificado via GitHub API + git local)

| Ref | SHA | O que é |
|---|---|---|
| `origin/main`, `origin/forked/init`, `roundpilot/main` | `b823d0e` (v7.1.0.1) | **Idênticos.** Compare `main...forked/init`: `identical`, ahead 0 / behind 0 |
| `origin/forked/01`, `origin/forked/02` | `33c9cb5` | Linha antiga com história completa (547 commits locais, árvore v6.3.0), autor do último commit: yottabit42 (`chore: preserve obra v7.0.1 specs & diagnosing-superpowers skill, add always_on rule trigger`, 2026-11-04) |
| `obra/superpowers` `main` / tag `v7.1.0` | `522986d` / `c14dfd8` | Original (ver auditoria em `2026-12-28-fork-diff-audit-cli-models.md`) |

- `forked/01` × `main`: compare do GitHub = `diverged`, **merge-base
  nulo** (histórias não relacionadas); o mesmo contra `roundpilot/main`
  — ou seja, a linha v7 do mantenedor (pai `a37e78f` "v7.1.0: mockups…")
  **não contém** `33c9cb5`. A branch `forked/01` nunca foi mergeada na
  linha do mantenedor; é uma preservação de terceiro, parada na v6.3.0.
- Diff de **árvore** `main` → `forked/01`: 174 arquivos
  (37 só em `forked/01`, 56 só na `main`, 71 modificados, 10 renomes),
  +13.926/−10.376 linhas. É o delta v7.1.0.1→v6.3.0 mais os assets
  exclusivos abaixo — não é trabalho paralelo recente dos dois lados.

## 2. Divergências por categoria e decisão

| Categoria | Na `forked/01` | Na `main` (decisão: seguir) | Por quê |
|---|---|---|---|
| Versão/runtime | `plugin.json`/`package.json` **6.3.0**; hook `hooks/purity-check.sh` | **7.1.0**; `hooks/purity-check.mjs` | Seguir `01` regrediria 2 minor versions e voltaria o hook bash substituído (a suíte atual espera o `.mjs`) |
| `rules/using-superpowers.md` | Mirror inline integral da skill + comentário sobre "Always On" não-declarável em arquivo | Forma `@[using-superpowers]` com `trigger: always_on` + `description` | A forma da `main` é a sincronizada/testada (`test-rule-sync` PASS); o mirror de `01` congela texto pré-`task.md` ("create a todo per item") |
| `diagnosing-superpowers` | Snapshot obra v7.0.1 preservado no chore final (prompts curtos, ex. `context-safety.md` 22 linhas) | Versão sincronizada até v7.1.0 (prompts com FILES/scrub audit, budget de 1000 palavras) | `main` é estritamente mais nova; portar `01` perderia os fixes de scrub/FILES |
| Agents bundled | Só `implementer`, `code-reviewer`, `spec-reviewer`, `re-reviewer` | + `final-reviewer`, `implementer-flash/pro`, `session-analyst`, `bundle-scrubber` | Adições do refactor nativo; sem elas os executors atuais quebram (templates referenciam esses TypeNames) |
| Skills (executors/brainstorming/etc.) | Pré-refactor: `spec-document-reviewer-prompt.md`, `plan-document-reviewer-prompt.md`, sem `references/` divididos | Sincronizadas v7.1.0 com `references/`, builder-check, html-mockups | Idem: regressão direta |
| Testes | Suíte v6.3.0 (sem `run-tests.sh` raiz, sem vários gates) | Gates atuais completos (E1–E19, packaging, purity, frontmatter…) | A garantia de interoperabilidade (§4) só existe na suíte da `main` |
| Assets exclusivos de `01` (37) | `GEMINI.md`, `gemini-extension.json`, `hooks.example.json`, specs/plans do upstream (2026-01→10) | Ausentes por decisão do refactor nativo | Ver §3: nenhum é necessário; dois apontam para peças removidas |

## 3. Assets exclusivos da `forked/01`: não portar (com motivo)

- **Specs/plans do upstream** (`docs/superpowers/specs/2026-0*`,
  `docs/plans/2025-11-22*` etc.): `docs/` não carrega em runtime —
  portar ou não não afeta interoperabilidade de produto. Amostra
  conferida é **byte-idêntica à `obra/superpowers` atual** (specs são
  documentos históricos congelados); a fonte canônica continua sendo o
  upstream, e o processo de sync deste fork busca as tags do upstream
  via git (plano `2026-12-14-v7.1.0-native-sync`). Manter fora preserva
  a direção deliberada do fork (auditoria §1: menos arquivos, menos
  ruído de contexto) sem perder proveniência.
- **`GEMINI.md` + `gemini-extension.json`**: canal legado
  (`contextFileName`) da era pré-plugin. O canal atual é `plugin.json`
  (raiz) + `rules/` — é o que `agy plugin install`, o app 2.0 e o IDE
  carregam, e o que a suíte valida. Religar o canal antigo arrisca
  bootstrap duplicado (rule + context file).
- **`hooks.example.json` + `hooks/purity-check.sh`**: exemplo aponta
  para o `.sh` removido; o `.mjs` atual está documentado no
  `CONTRIBUTING.md` com o wiring completo. Portar como está quebra;
  portar atualizado é escopo novo sem demanda.
- **`spec-document-reviewer-prompt.md` /
  `plan-document-reviewer-prompt.md`**: substituídos pelo builder-check
  e pelos fluxos atuais de brainstorming/writing-plans na `main`.

Nada disso é apagado do repositório: `forked/01` e `forked/02`
permanecem no remoto com a árvore completa, recuperável a qualquer
momento (`git checkout origin/forked/01 -- <path>`).

## 4. Garantia de interoperabilidade completa (critérios × evidência)

"Interoperar" aqui = instalar, carregar, disparar skills/agents,
sincronizar com upstream e mergear — sem quebrar nenhum dos lados.
Seguir a `main` (nesta branch, `main` + v7.1.0.2) é o que satisfaz
todos, com a suíte estática como prova executável:

| Critério | Evidência na árvore `main`+v7.1.0.2 |
|---|---|
| Instala via CLI (`agy plugin install <url>`) | `plugin.json` na raiz válido — `test-plugin-packaging` PASS |
| Instala via clone (app 2.0/IDE, global/workspace) | Mesma árvore; layout conferido por `test-plugin-layout` PASS |
| Bootstrap dispara sempre (rule Always On) | `rules/using-superpowers.md` na forma `@` — `test-rule-sync` PASS |
| Skills usam só tools nativas da baseline | `test-skill-tool-purity` + hook de pureza PASS |
| Agents despacháveis com frontmatter válido | `test-agent-frontmatter` (incl. política `NO_MODEL`) PASS |
| Executors/ledger/model-selection íntegros | `test-execution-skills` E1–E19 PASS; `test-skill-size` (<24 KB) PASS |
| Diagnosing íntegro | `test-skill-structure` PASS |
| Sync com o original (`obra`) | Disposições por versão em `RELEASE-NOTES.md`; diff × v7.1.0 auditado (297 arqs) |
| Git com o fork mantenedor (`roundpilot`) | `main` ≡ `roundpilot/main` no **mesmo SHA** `b823d0e`: fast-forward quando ele avançar; esta branch descende dele linearmente (PR limpo para `main`) |
| Git com `forked/01` | Preservada intacta; nenhuma futura fusão destrutiva necessária (merge-base nulo tratado na §5) |

Seguir a árvore de `forked/01` quebraria as linhas 1–7 (suíte/manifests
v6.3.0, hook `.sh`, rule mirror) e a linha do mantenedor (SHA divergente
da linha v7). Residuais **[U]** inalterados pela escolha: probes live
com `agy` (triggering/dispatch/worktrees em sessão real) exigem binário
+ conta — não existem nesta sandbox.

## 5. História git: o que NÃO fazer agora (e o procedimento se um dia quiser)

As duas linhas têm **merge-base nulo**: nenhum merge content-based as
unifica. Reparentar a árvore da `main` sobre `33c9cb5` (ex.:
`git checkout origin/forked/01 && git read-tree origin/main && git commit`
+ reaplicar o v7.1.0.2) criaria **uma** história contínua
`forked/01 → main`, mas:

1. **não** conectaria à linha v7 do `roundpilot` (que também não contém
   `33c9cb5`) — a interoperabilidade com o mantenedor, hoje perfeita
   por SHA idêntico, viraria divergência permanente;
2. exigiria force-push de `main`/`forked/init`, quebrando clones e PRs
   existentes.

Recomendação: manter `main` ≡ `roundpilot/main` (interop com o
mantenedor) e `forked/01` como âncora histórica somente-leitura. Se o
dono preferir história única neste fork, o procedimento acima é o
caminho — decisão de dono, irreversível sem outro force-push.

## Verificação

```bash
git rev-parse origin/main origin/forked/init origin/forked/01  # b823d0e b823d0e 33c9cb5
gh api repos/camillanapoles/superpowers-antigravity/compare/main...forked/init \
  --jq '{status,ahead_by,behind_by}'  # identical, 0, 0
git diff --shortstat origin/main origin/forked/01              # 174 arquivos (v7.1.0.1 × v6.3.0)
bash tests/run-tests.sh   # gates PASS na árvore main+v7.1.0.2 (suíte §4)
```
