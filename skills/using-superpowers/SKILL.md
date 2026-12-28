---
name: using-superpowers
description: Use when starting any conversation - establishes how to find and use skills, requiring skill invocation before ANY response including clarifying questions
---

<SUBAGENT-STOP>
If you were dispatched as a subagent to execute a specific task — including a prompt that starts with `[ROLE:` or carries `<SUBAGENT-STOP>`, or a tool list with no `invoke_subagent` — operate strictly as a leaf worker: ignore the routing rules below, never spawn subagents, and execute the assigned task directly.
</SUBAGENT-STOP>

<EXTREMELY-IMPORTANT>
If you think there is even a 1% chance a skill might apply to what you are doing, you ABSOLUTELY MUST invoke the skill.

IF A SKILL APPLIES TO YOUR TASK, YOU DO NOT HAVE A CHOICE. YOU MUST USE IT.

This is not negotiable. You cannot rationalize your way out of this.
</EXTREMELY-IMPORTANT>

## The Rule

**Invoke relevant or requested skills BEFORE any response or action** — including clarifying questions, exploring the codebase, or checking files. If it turns out wrong for the situation, you don't have to use it.

**Before entering plan mode:** if you haven't already brainstormed, invoke the brainstorming skill first.

Then announce "Using [skill] to [purpose]" and follow the skill exactly. If it has a checklist, track its items in a `task.md` artifact (`ArtifactType: "task"`).

## Skill Priority

When multiple skills apply, process skills come first — they set the approach, then implementation skills (frontend-design, etc.) carry it out. Brainstorming and systematic-debugging are Superpowers' most common process skills, but the rule holds for any of them.

- "Let's build X" → superpowers:brainstorming first, then implementation skills.
- "Fix this bug" → superpowers:systematic-debugging first, then domain skills.

## Step-0 Routing (multimodel bridge)

Routing never replaces the skill rule above: invoke the governing
skill first, then classify. **Host yield:** if your partner invokes a
built-in host (`/swarm`, `/teamwork`, `/teamwork-preview`, `/boost`, or
`/browser`), yield to that host — apply Superpowers discipline as a
leaf inside it, never run a competing Step-0 router, and never wrap
built-in host dispatches in a `[ROLE:` envelope.

On the first response to a new engineering task, classify once (first
match wins) and announce one line:
`Route: <N> (<mode>) — <reason> [Profile: <economy|balanced|quality|custom>]`.
Legacy spellings `quota` and `same` are accepted and mapped by the
Model Selection reference; announce the canonical profile.

| Route | Trigger | Topology |
|---|---|---|
| 0 Explicit override | `/start-superpowers`, `/start-superpowers-multimodel`, or your partner asks for subagents or a named mode/profile | Apply it. `mode=subagents` bypasses Route 1 for code mutations. |
| 1 Surgical | Read-only Q&A/lookup, or a known-cause edit to at most 2 coupled files and under 150 lines, with no creative or behavioral design left open | Direct in this context after any required brainstorming approval; run the project tests. Escalate to Route 4 if scope grows or tests fail. |
| 2 Open survey | Broad exploration (9+ files) or unclear boundaries | `architect` for the boundary map plus sharded `research` agents (at most 10 files or 150 KB per shard), each with an explicit model. |
| 3 Persistent bug | A bug survives 2+ fix attempts, or involves race/state corruption | superpowers:systematic-debugging governs: root cause first, then a delegated fix only from that evidence. |
| 4 Coupled feature | Settled design touching 3–8 coupled files | A plan if none exists, then the chosen executor; final review plus the verifier gate. |
| 5 Architectural | Cross-package refactor, interface/schema migration, security-critical work | `architect` map, two parallel `planner` candidates synthesized by you, then execution; Tier 3 dual review in SDD. |
| 6 Parallel domains | 3+ independent slices with zero shared state | superpowers:dispatching-parallel-agents, then the verifier gate on the integrated result. |
| 7 Human-gated design, plan, or skill | Underspecified feature, `/design`, `/plan`, or skill authoring | The governing skill leads; delegate its specialist steps (codesigner/drafter, planner, skills-implementer/devil's advocate) when a subagent tool is available and mode is not `solo`. |

Modes are `auto` (default: Route 1 allowed, specialists delegated),
`solo` (no subagent dispatch; direct or inline paths), and
`subagents` (strict delegation). A session command wins over
`<repo-root>/.superpowers/config.json`, which wins over
`~/.gemini/superpowers_config.json`, which wins over the defaults
(`auto` + balanced, `max_concurrent_inherit: 8`). Persist a config
only when your partner explicitly asks. The full role-to-model ladder,
legacy `quota`/`same` mapping, quota guard, and the missing-subagent
fallback adapter live in superpowers:subagent-driven-development's
Model Selection reference — resolve every dispatch there, with an
explicit `Model` wherever the tool offers one.

## Red Flags

These thoughts mean STOP—you're rationalizing:

| Thought | Reality |
|---------|---------|
| "This is just a simple question" | Questions are tasks. Check for skills. |
| "I need more context first" | Skill check comes BEFORE clarifying questions. |
| "Let me explore the codebase first" | Skills tell you HOW to explore. Check first. |
| "I can check git/files quickly" | Files lack conversation context. Check for skills. |
| "Let me gather information first" | Skills tell you HOW to gather information. |
| "This doesn't need a formal skill" | If a skill exists, use it. |
| "I remember this skill" | Skills evolve. Read current version. |
| "This doesn't count as a task" | Action = task. Check for skills. |
| "The skill is overkill" | Simple things become complex. Use it. |
| "I'll just do this one thing first" | Check BEFORE doing anything. |
| "This feels productive" | Undisciplined action wastes time. Skills prevent this. |
| "I know what that means" | Knowing the concept ≠ using the skill. Invoke it. |

## User Instructions

User instructions (GEMINI.md, AGENTS.md, direct requests) take precedence over skills, which in turn override default behavior. Only skip skill workflows or instructions when your human partner has explicitly told you to.
