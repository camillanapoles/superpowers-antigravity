---
name: start-superpowers-multimodel
description: Use when activating strict delegated multi-model orchestration for this session through the multimodel start command
---

# Start Superpowers Multi-Model (Strict Delegation)

Activate `mode=subagents` and legacy `profile=quota` (resolved to
economy by Model Selection), `max_concurrent_inherit=8`, as the active
session override. This is the strict form of
superpowers:start-superpowers.

## Actions

1. Bypass Route 1 for code mutations: delegate even a surgical edit
   to `implementer` at its ladder rung (its `*-flash` twin only when
   the dispatch tool has no `Model` argument). Read-only questions
   and lookups may still be answered directly.
2. Only if your human partner explicitly asks to persist the setting,
   write `{"default_mode": "subagents", "default_profile": "economy", "max_concurrent_inherit": 8}`
   to `<repo-root>/.superpowers/config.json`, with
   `<repo-root>/.superpowers/.gitignore` containing `*`.
3. Confirm in one line:
   `Superpowers Multi-Model active: mode=subagents, profile=economy (legacy quota, max_concurrent_inherit=8).`
   Then follow superpowers:using-superpowers.
