# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

## Before exploring, read these

- **`GLOSSARY.md`** at the repo root, or
- **`CONTEXT-MAP.md`** at the repo root if it exists — it points at one `GLOSSARY.md` per context. Read each one relevant to the topic.
- **`docs/adr/`** — read ADRs that touch the area you're about to work in. In multi-context repos, also check `src/<context>/docs/adr/` for context-scoped decisions.

If any of these files don't exist, **proceed silently**. Don't flag their absence; don't suggest creating them upfront. The producer skill (`/grill-with-docs`) creates them lazily when terms or decisions actually get resolved.

## File structure

This is a single-context repo:

```
/
├── GLOSSARY.md
├── docs/adr/
│   ├── 0001-history-represents-generated-outputs.md
│   ├── 0002-cli-gui-shared-service-layer.md
│   ├── 0003-content-security-policy.md
│   └── 0004-network-trust-boundary.md
└── src/
```

New native **Engines**, **Engine Runtimes**, **Model Packs**, and configurations
are registered in `native/Sources/OpenLoopEngines/Catalog.swift`, consumed directly
by GUI and CLI. The native catalog and model-files.json manifest are authoritative; the Rust/React registry is retired. Do not hard-code a new family in commands, the
CLI router, or Settings when listing or switching.

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in `GLOSSARY.md`. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal — either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/grill-with-docs`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0003 (content-security-policy) — but worth reopening because…_
