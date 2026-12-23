---
name: qa-regression
description: Run the MODELO deploy regression matrix (pre/post deploy) and emit a workbook-shaped report
---

# /qa-regression

Run the manual QA regression workbook (`MODELO Regression Fluidra - Deploy 0.0.0.xlsx`)
as an executable test plan, and return a report **shaped like the workbook grid**:
rows = the 58 validations grouped by page/section, columns = brand·device, cells =
the verdict. The plan is read from the **per-brand test cases**
(`qa_agents/test-cases/<store-id>.json` — each a denormalized workbook column with
per-device `validate`/`skip`/`manual` flags and per-brand paths). Driven by the
**regression-runner** sub-agent.

```bash
# bin/qavr works from ANY directory — resolves PYTHONPATH + venv +
# PLAYWRIGHT_BROWSERS_PATH for you. No `cd`, no env prefix.
qa_agents/engine/bin/qavr --regression \
  --phase post --brand zodiac-au --device desktop --surface prod --watch
```

- `--phase pre|post` — deploy phase label (pre-deploy is usually `--surface stage`,
  post-deploy `--surface prod`).
- `--surface stage|prod|dev` — selects the render host **and** the Contentful env to
  read structure from.
- `--brand` / `--device` repeatable; default brands = every brand with a test-case
  file (`test-cases/*.json`), default devices = `desktop`,`ios`.
- `--group <Name>` repeatable — scope to certain workbook groups / pages (e.g.
  `--group Home --group Sitemap`); default runs all 17.
- `--mode json` for the machine contract; `--mode html` for a spreadsheet-like grid
  (`--watch` for the live view). **All three** shapes always land in
  `reports/run-<ts>-regression-<phase>/regression-matrix.{md,json,html}`, alongside a
  full-page screenshot per brand·device·page (`shot_<brand>_<device>_<page>.jpg`,
  base64-**embedded** in the HTML so the report is self-contained).
  The HTML shows every field with a colored **`PASS`/`FAIL`/`SKIP`/`MANUAL`** flag per
  brand·device cell (`advisory`+`blocked` roll into `FAIL`; hover for the exact reason).

Run with the caller's arguments via the launcher: `qa_agents/engine/bin/qavr $ARGUMENTS`

## What the verdicts mean
`✓ pass` · `✗ fail` (a real defect) · `▲ advisory` (needs a human look) · `– skipped`
(the workbook marks this cell N/A for the brand/device) · `· manual` (**not yet
automated** — a human must still test it) · `⊘ blocked` (page/asset unreachable).
The summary reports **automated vs manual** coverage so the gap is explicit.

## Reasoning brief (opt-in — auto-completed by the agent)

Add `--reason` to get an LLM triage brief over the finished matrix.

```bash
qa_agents/engine/bin/qavr --regression --phase post --brand zodiac-au \
  --surface prod --reason --watch
```

The engine writes `<run-dir>/reasoning-request.json` and marks the brief
`status: delegated` when running inside Claude Code / Cursor.
**The QA Engineer agent must always complete the loop immediately after the run
returns — this is not optional:**

```
# Step 1 — get the run dir from stderr: [artifacts in <run-dir>/]
# Step 2 — read the packet
cat <run-dir>/reasoning-request.json   # contains "system" prompt + "packet"
# Step 3 — produce the brief JSON (you are the LLM; use the system prompt)
# Step 4 — inject and re-render
qa_agents/engine/bin/qavr --apply-reasoning <run-dir> --brief-file brief.json
```

A report whose reasoning section still says "Reasoning delegated…" is **incomplete** —
the agent must fill it before presenting results to the user.

## Coverage today (Tier A)
Automated: Home (content/colors/images/header/footer), Footer, the CMS template
pages (FAQ `/faq`, Blog `/pool-and-spa-guides`, Institutional
`/institutional/contact-us`, Warranty `/warranty`), Sitemap, and header
logo/menu/search presence. Everything else — interactive flows (Search, Forms,
Dealer Locator, Pump calculator) and commerce PLP/PDP — is reported `manual` until
later phases automate it. For any `fail`/`blocked` on a page row, drill the
page-audit artifact and confirm with **contentful-expert** (expected truth) +
**render-expert** (locate) before filing an `FW-` bug.
