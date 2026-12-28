---
name: start-superpowers
description: Use when switching Superpowers orchestration mode or model-routing profile for this session or a persisted workspace config
---

# Start Superpowers Mode & Profile Switch

Parse optional `[auto|solo|subagents]` and
`[quota|same|economy|balanced|quality|custom]` tokens, in either
order, from your human partner's command:

- Default `mode`: `auto` (Route 1 surgical work stays direct; larger
  work delegates per Step-0 in superpowers:using-superpowers).
- Default profile: `balanced`. Legacy multimodel spellings map in
  Model Selection: `quota` → economy, `same` → custom session parity.

## Actions

1. Apply the selected `mode` and profile as the highest-precedence
   session override; ledger the resolved canonical values at the next
   Setup or ledger line. If there is no subagent tool, say that
   `subagents` mode cannot delegate here and continue on the `solo`
   paths instead of pretending to dispatch.
2. Only if your human partner explicitly asks to persist it, write
   `<repo-root>/.superpowers/config.json` with `default_mode`,
   `default_profile` (canonical name), and
   `max_concurrent_inherit: 8`, plus `role_models` only when exact
   per-role models were given. Ensure `<repo-root>/.superpowers/.gitignore`
   contains `*` first. Write `~/.gemini/superpowers_config.json` only
   when your partner explicitly asks for the global copy.
3. Confirm in one line, naming any legacy spelling that was mapped:
   `Superpowers active: mode=<mode>, profile=<canonical> (max_concurrent_inherit=8).`
   Then follow superpowers:using-superpowers.
