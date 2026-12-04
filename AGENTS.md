# OpenLoop

Native macOS app for local AI music generation, with Swift runtime and a scriptable CLI.

- Package manager for JS tooling: **pnpm**; repository requires Node >=24.
- Hooks use hk via mise; run `mise install` to install them. Run `mise run gate` before every push (`hk.pkl` enforces on `pre-push`): never push with `--no-verify` or set `HK=0`.
- Keep this single root `AGENTS.md`; never add `CLAUDE.md`, `GEMINI.md`, `.cursorrules`, `.windsurfrules`, or `.clinerules`.
- Standards baseline: `thedavidweng/home` (`docs/standards.md`).
- Swift source and CLI live under `native/`; `pnpm release:check` verifies release-specific Swift and documentation gates.
- Read only the relevant policy:
  - [Formatting and hooks](docs/agents/formatting.md).
  - [TypeScript safety](docs/agents/typescript.md) for frontend/tooling edits.
  - [Documentation and releases](docs/agents/delivery.md).
  - [Issue workflow](docs/agents/issue-tracker.md), [triage](docs/agents/triage-labels.md), [domain and ADRs](docs/agents/domain.md).
