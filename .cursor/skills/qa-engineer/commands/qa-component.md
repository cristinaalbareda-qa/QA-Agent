---
name: qa-component
description: Test a component's structural variations on the live storefront + run Checks
---

# /qa-component

Derive a component's real structural variation space from Contentful, select a
frequency-ranked + enum-covering test-set, render each selected variation live,
and run the deterministic Checks (Structural S, Health H, Theme T).

```bash
# The bin/qavr launcher works from ANY directory — resolves PYTHONPATH + venv +
# PLAYWRIGHT_BROWSERS_PATH for you. No `cd`, no env prefix.
# Plan only (deterministic, no browser): enumerate + select the test-set
qa_agents/engine/bin/qavr <contentTypeId> --policy ranked

# Live: render each selected variation + run Checks (needs Playwright)
qa_agents/engine/bin/qavr <contentTypeId> --brand <store-id> --live --surface prod --watch
```

- `--policy ranked` (default) samples per enum value + common combos; `--policy
  exhaustive` renders every real variation.
- `--limit N` caps renders for demos; `--device desktop|ios`; `--mode json` for the contract.

Delegate to **variation-expert** for ambiguous axes and to **render-expert** for
low-confidence locates. Never claim a blanket pass — report named Checks +
coverage. Artifacts land in `reports/run-<ts>-<component>/`.

Run with the caller's arguments via the launcher: `qa_agents/engine/bin/qavr $ARGUMENTS`
