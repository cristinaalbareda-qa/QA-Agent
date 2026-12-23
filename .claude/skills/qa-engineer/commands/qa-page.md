---
name: qa-page
description: QA a whole page — validate every CMS component on the live page, across environments
---

# /qa-page

Audit an entire page: read its CMS structure (contentful-expert) and validate
**every component the CMS lists** against the live render, repeated for each
environment requested.

```bash
# The bin/qavr launcher works from ANY directory — it resolves PYTHONPATH, the
# engine venv, and PLAYWRIGHT_BROWSERS_PATH for you. No `cd`, no env prefix.
qa_agents/engine/bin/qavr --page <url-path> --brand <store-id> --envs stage,prod --watch
```

- `--page` the url path (e.g. `/` or `/social-impacts`); `--brand` the store that owns it.
- `--envs` a comma list of surfaces to scan (`stage`, `prod`, `dev`), each auto-mapped
  to its Contentful env.
- `--watch` for the live execution view; `--mode json` for the machine contract.
- `--semantic` adds **Layer 2** (LLM) content-quality analysis (SM1/SM2/SM3) on top
  of the deterministic Layer 1 checks. In Claude Code/Cursor it delegates to **your**
  LLM via a review packet (`semantic-request-*.json`) — read it, judge SM1 content
  fidelity / SM2 language / SM3 well-formed with cited evidence, and present the
  **Layer 2** section (advisory, distinct from the deterministic pass/fail).
  Standalone uses OpenAI (`--semantic-provider openai`; set `OPENAI_API_KEY` in `qa_agents/.env`).

Run with the caller's arguments via the launcher: `qa_agents/engine/bin/qavr $ARGUMENTS`

Per component it reports presence (`H2`), images-have-alt (`H4`), and — for
component types with declared axes — structural checks; plus page-level broken
media (`H1`), console errors (`H3`), theme (`T1`), and composition (`C1`/`C2`).
When the rendered section count doesn't match the CMS component count (wrapper
nesting), verdicts **demote to advisory** — confirm with render-expert before
treating any advisory as a bug. Artifacts land in `reports/run-<ts>-page-<brand>/`.
