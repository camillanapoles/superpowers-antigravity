# Verifier Dispatch Template

This role ships as the bundled `verifier` agent (`agents/verifier.md`) —
no registration needed. Fill the template below and dispatch:
`invoke_subagent(Subagents: [{TypeName: "verifier", Role: "<role for this verification>", Prompt: <filled template>, Workspace: "inherit", Model: "<REQUIRED: per SKILL.md Model Selection>"}])`

For a tool with no `Model` argument, dispatch `verifier-flash` instead
and drop the `Model` argument.

## Dynamic Prompt Template

```
[ROLE: verifier]
<SUBAGENT-STOP>
GOAL: Independently verify the completed work over the range below.
TASK: Run the verification commands in VERIFICATION yourself, in this
checkout, and report what actually happened — never trust a prior
report's test claims.
SCOPE: <BASE_SHA>..<HEAD_SHA> in <working directory>; read-only.
CONTEXT: <plan/spec paths and any ledger rulings the checks depend on>
CONSTRAINTS: Workspace=inherit; leaf worker only (never invoke
subagents); never modify, format, stage, or commit files; linters in
check-only mode.
VERIFICATION: <exact project test/lint commands> and
`git status --porcelain`.
SKILLS: superpowers:verification-before-completion

Return STATUS: VERIFIED | FAILED | BLOCKED, the exact commands run
with exit codes and pass/fail counts, the git status output, and
file:line evidence for every failure.
```
