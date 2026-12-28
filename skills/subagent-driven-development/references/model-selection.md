# Model Selection

Read this at Setup, before the first dispatch. It is the ladder every
dispatch in this plugin chooses from: subagent-driven development,
inline execution's final review, parallel investigations, code-review
dispatches, the builder check, and the diagnosing analysts and scrubber.

## 1. Detect what your tool actually offers

The definition of your `invoke_subagent` tool is the source of truth for
dispatch `Model` values: choose from the values it lists, spelled as it
spells them. Never invent a name, and never assume the session model's
family is the only family listed.

In the CLI terminal the partner can also see the session slugs their
account can use with `agy models`, and each model group's remaining
quota with `agy usage --json` (that command needs CLI 1.5.22 or later
and is unavailable on API-key sign-in). The two spellings differ: a
dispatch `Model` is a display name as the tool lists it (for example
Gemini Hydrogen (Medium)), while `agy --model` at launch takes a slug
from `agy models` (for example gemini-4-hydrogen-medium). Never pass a
display name to `agy --model`, and never pass a slug to a dispatch whose
tool definition spells display names.

The families the CLI picker offered in December 2026, each at Low,
Medium, High and Extra High thinking unless noted: Gemini Neon, Gemini
Carbon (no Extra High), Gemini Helium and Gemini Hydrogen, plus Claude
Opus 5.5 and Claude Sonnet 5.5 at Low, Medium and High. By plan: Neon
and Carbon are on paid Pro, Ultra and Enterprise only, never Free or
Plus; Helium and Hydrogen are on every plan, and Helium is the default
on Free, Plus and standard Pro-trial accounts. Orchestrator is a
main-agent planner-plus-executor choice, not a subagent tier: never
dispatch a subagent to it.

Names absent from personal-plan pickers are not personal models,
whatever an old session stored: Gemini 4 Argon, the Gemini 3.x Flash
models and Gemini 3.1 Pro remain only in the Enterprise catalog, so a
personal account's slug for them fails as unknown, while an Enterprise
tool list may still spell them. GPT-OSS-120b and the Claude 4.6 models
no longer appear in the official model table at all.
The tier words `flash` and `pro` are not model names either: they are a
server-supplied map stored beside the tool definition, and it changes
without a plugin release (observed: both tiers ran Gemini 3.8 Flash in
early November 2026, then Hydrogen at High and Extra High, then on CLI
1.6.2 Hydrogen at High and Helium at Extra High under a Neon parent).

## 2. Pick a profile at Setup and ledger it

Your partner chooses in the launching message, in plain words: an
economy profile ("rode economico", "cheap run"), a quality profile, or
exact models per role ("final review on Gemini Carbon (High)"). With no
instruction the profile is balanced. An exact partner-named model for a
role always beats every table below, from the next dispatch on; ledger
it as a partner instruction and never claim it ran earlier.

Ledger one line at Setup with the concrete values you resolved:

`Setup: model profile <economy|balanced|quality|custom> (implementer <Model>, reviewers <Model>, final <Model>)`

The profiles shift the ladder in section 3 by one effort step: economy
steps implementers and per-task reviewers down (floor Low) and accepts
Gemini Helium (High) for the final review; balanced is the table as
written; quality steps standard implementers and reviewers up and
keeps the final review at the most capable model. Extra High thinking
is never a profile default: it happens only when your partner asks for
it, or a ruling ledgers why this diff earns it.

Legacy multimodel spellings map onto these profiles; they never form a
second ladder beside them. `/start-superpowers [auto|solo|subagents]
[quota|same]` and `/start-superpowers-multimodel` set the Step-0 mode
and profile from `skills/using-superpowers/SKILL.md`. Precedence is:
session command, then `<repo-root>/.superpowers/config.json`, then
`~/.gemini/superpowers_config.json`, then the defaults (`auto`,
balanced). Persist a config file only when your partner explicitly
asks, and create `<repo-root>/.superpowers/.gitignore` containing `*`
before writing the workspace copy. `quota` resolves to economy;
`same` resolves to custom session parity (an explicit dispatch
`Model: "inherit"` wherever the argument exists — a ledgered partner
choice, never a silent omission). A config `role_models` entry is an
exact partner override for that TypeName when its value is listed by
the tool. `max_concurrent_inherit` (default 8) caps concurrent
dispatches resolved to `inherit`; batch the rest into waves. Append
the legacy spelling to the Setup ledger line when one was used, for
example `(legacy quota→economy, mode=subagents, max_concurrent_inherit=8)`.

## 3. The role ladder (balanced, Gemini values present)

| Role | Dispatch `Model` |
|---|---|
| Implementer, transcription (plan text contains the complete code) or single-file mechanical fix | Gemini Hydrogen (Low) |
| Implementer, standard multi-file or integration work | Gemini Hydrogen (Medium) |
| Implementer, design judgment, escalation, fix rounds 4-5 | Gemini Helium (High) |
| Spec reviewer | Gemini Hydrogen (Medium); a small mechanical diff takes (Low) |
| Code reviewer | Gemini Helium (Medium); a subtle, concurrency, security or whole-range change takes Gemini Neon (High), else Gemini Carbon (High) |
| Re-reviewer, scoped fix diff | Gemini Hydrogen (Low) for a small fix, (Medium) for a multi-file fix |
| Final whole-branch reviewer | Gemini Neon (High), else Gemini Carbon (High), not `pro` |
| Architect / codesigner (boundary and design judgment) | Gemini Neon (High), else Gemini Carbon (High); economy takes Gemini Helium (High) |
| Planner, Tier 2 coupled plan | Gemini Hydrogen (Medium) |
| Planner, Tier 3 candidate plan | Gemini Helium (High); quality takes Gemini Neon (High), else Gemini Carbon (High) |
| Designdoc drafter (from a grounded handoff) | Gemini Hydrogen (Medium); economy takes (Low) |
| Research shard (`research`, read-only) | Gemini Hydrogen (Medium); a simple lookup takes (Low) |
| Verifier (independent suite and git-hygiene gate) | Gemini Hydrogen (Medium); economy takes (Low) |
| Skills implementer | Gemini Helium (Medium) for a mechanical edit, (High) for a new or discipline skill |
| Skills devil's advocate (adversarial audit) | Gemini Helium (High); economy takes Gemini Helium (Medium) |
| Tier 3 lead code reviewer | Gemini Neon (High), else Gemini Carbon (High) |
| Tier 3 secondary code reviewer | Gemini Hydrogen (Medium); a subtle slice takes Gemini Helium (Medium) |
| Builder check (brainstorming, `self`) | Gemini Hydrogen (Medium) |
| Parallel investigation agent (`research`, read-only) | Gemini Hydrogen (Medium); a simple lookup takes (Low) |
| Session analyst (diagnosing, one per dimension) | Gemini Hydrogen (Medium) |
| Bundle scrubber (diagnosing, mechanical rewrite) | Gemini Hydrogen (Low) |

A Tier 3 plan runs Best-of-N at planning time: two `planner`
candidates in parallel at the Tier 3 rung (into separate destinations
under `.superpowers/planning/<slug>/`), synthesized by the controller
into one plan — never pasted wholesale. Tier 2 takes one planner.

Turn count beats token price: the cheapest tier only earns its place
when the task text contains the complete code or the fix is single-file
mechanical. Prose-described multi-step work takes the mid-tier floor
above, because the cheapest models routinely take 2-3 times the turns.
When your tool list offers no Gemini names, map the same roles onto
whatever families it lists by relative strength and effort (cheapest
tier for transcription, mid tier for standard work and reviews, the
strongest listed name for the final review); never mix in an assumed
brand the list does not spell.

## 4. Fallbacks when the tool list is narrower

- Only the tiers `flash`, `pro` and `inherit` are listed (observed
  under a Claude parent on CLI 1.6.2): mechanical work takes `flash`,
  escalation and the final review take `pro`, and every other role
  takes the standard tier or `inherit` by the ladder's judgment. Treat
  `pro` as costly until observed otherwise: under a Neon parent it ran
  the Extra High effort tier.
- No `Model` argument at all: dispatch `implementer-flash` for
  transcription and `implementer-pro` for escalation; for the other
  economy roles dispatch their `*-flash` twin (`spec-reviewer-flash`,
  `code-reviewer-flash`, `re-reviewer-flash`, `verifier-flash`,
  `planner-flash`, `designdoc-drafter-flash`, or `research-flash` for a
  read-only shard), and every judgment role runs on your session's
  model. Those agents set their tier in frontmatter, so a dispatch
  `Model` would be ignored on them; that is why they are only the
  no-argument fallback. Say in the report that parallel dispatches
  then multiply the session model's cost.
- A `Model` value is rejected as unknown: retry that dispatch once
  with `inherit`, ledger `Setup: model fallback inherit (<role>)` at
  the next ledger line, and keep going. Never retry by inventing a
  variant spelling.
- A dispatch fails with quota or capacity pressure (for example a
  `429 RESOURCE_EXHAUSTED`): step that role down one ladder rung or
  effort step (floor Low), or to its `*-flash` twin when there is no
  `Model` argument, ledger `Ruling: <role> stepped down after quota/capacity — <risk>`,
  and retry that one dispatch. Never answer pressure by dispatching a
  fresh parallel worker on the same task, and never loop: at the floor,
  stop and tell your partner which reset the usage reading names.

## 5. Quota guard (the subscription, not an invoice)

Quota drains with the work a prompt does, and costlier models drain
more on the same prompt (observed: Claude Opus at twice Claude
Sonnet's rate). It is shared inside two groups:
the Gemini group (Neon, Carbon, Helium, Hydrogen, Orchestrator) and
the Claude and GPT group. Each group has a five-hour bucket and a
weekly bucket. Before a long plan, when a terminal is available, read
`agy usage --json` once and ledger the group's lowest remaining bucket
in words (`Setup: quota Gemini group low (<bucket>)`); a failed or
unavailable reading is ledgered as unchecked and never blocks the run.

These thresholds are this plugin's heuristic, not a vendor rule: when
the Gemini group's lowest bucket is under a fifth remaining, step
implementer and reviewer dispatches down one effort step (floor Low)
as a ledgered ruling; when it is nearly gone, stop dispatching into
that group, ledger the ruling, and tell your partner in the next
message that the session model or the dispatch values must come from
the other group, or wait for the reset the usage reading names. A
controller cannot change its own session model mid-plan, so this never
becomes a silent stall and never a retry loop.

## 6. The session model is a dispatch too (CLI launch)

Inline execution, diagnosing, and every no-subagent path run entirely
on the session model, so their choice happens at launch, before any
skill starts. In the terminal that is `agy --model <slug>` with the
exact slug `agy models` printed for this account, or `/model` and
`/effort` inside a session. Balanced inline work launches mid-tier
(for example gemini-4-hydrogen-medium where listed); design-heavy or
quality work launches a Helium or Neon slug only where the
subscription includes it. A slug the subscription does not include
fails at launch, so Free and Plus accounts stay on Helium or Hydrogen
slugs. One long
session also beats many cold headless launches for quota: each fresh
`agy -p` process repays its full setup context uncached, while a warm
session reuses it across turns.

Say this once, as a notice with the other Setup notices, when the
profile and the session model disagree (for example an economy profile
requested inside a Neon Extra High session). It is not a stop: record
the ruling and start Task 1.

## 7. Missing-subagent fallback adapter

Use this adapter when a dispatch is rejected as an unknown or
not-allowed `TypeName`. It is the canonical form of the multimodel
fork's standalone fallback adapter; keep the phases, change only the
model resolution to sections 1–4 above.

**Phase 1 — declared registration tool.** Only if your tool list
declares `define_subagent`: read `agents/<role>.md`, take its
`description` and the body below the closing frontmatter delimiter,
and call `define_subagent` with the exact parameter names your tool
definition spells (PascalCase and snake_case shapes both exist in the
field; copy yours, never guess). Keep `EnableSubagentTools: false`
(or `enable_subagent_tools: false`) and MCP tools off, so a leaf
worker can never spawn a nested dispatch. Set write tools on only
for roles that write or run suites (`implementer`, `planner`,
`codesigner`, `designdoc-drafter`, `skills-implementer`,
`bundle-scrubber`); keep them off for read-only roles (`architect`,
`research-flash`, `verifier`, reviewers, `skills-devils-advocate`).
Then retry the original dispatch once.

**Phase 2 — prefixed retry, then `self`.** Retry the bare TypeName
once as `superpowers:<name>`. If that is also rejected, dispatch the
built-in `self` subagent with the agent file's body pasted ahead of
the prompt and ledger the fallback (SDD uses its pinned
`Setup: self subagent for <name> (bundled agent unavailable)` line).
Begin every specialist prompt with the hermetic envelope — `[ROLE:
<role>]`, `<SUBAGENT-STOP>`, then `GOAL:`, `TASK:`, `SCOPE:`,
`CONTEXT:`, `CONSTRAINTS:`, `VERIFICATION:`, and optional `SKILLS:` —
so a leaf worker never reloads orchestrator routing.

**Phase 3 — the host skill's no-tool path.** If `self` is rejected or
there is no subagent tool, do not silently become the worker inside
the same skill where that skill forbids it: subagent-driven
development asks once whether to continue inline with
superpowers:executing-plans or stop; executing-plans performs its
final review itself; a read-only specialist step may be executed
inline by the controller under the same return format, ledgered as
`Ruling: <role> executed inline via fallback adapter — <what failed>`.
No phase skips a review or verification gate.
