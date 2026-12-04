# Formatting and hooks

Run `mise install` to install the tools and hooks. The pre-push hook runs
`mise run gate`, which prepares the pinned sidecars for native tests.

Use `pnpm format` to format files covered by `.oxfmtrc.json` and
`swift format format --in-place` for changed native Swift files. Run
`pnpm format:check` to check formatting.
