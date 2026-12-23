---
name: cms-structure
description: Read a Contentful page's nested component tree + content (read-only)
---

# /cms-structure

Delegate to the **contentful-expert**: read what a page is *supposed* to be in
Contentful — the ordered, nested component tree and the content each component
should show — for a brand + url (or a page entry id) in a chosen environment.

Run the deterministic tool:

```bash
# bin/qavr-cms works from ANY directory (resolves PYTHONPATH + venv). No `cd`.
qa_agents/engine/bin/qavr-cms --brand <brand> --url <path> --env <master|stage|dev> --content
# or by entry id:
qa_agents/engine/bin/qavr-cms --entry <pageEntryId> --env <env> --content
```

Add `--mode json` for machine output. Present the tree (top-level sections +
nested children), the per-component content (text / CTAs / media / flags), and
the page SEO. This is the *expected truth* a later live audit is checked against.

Run with the caller's arguments via the launcher: `qa_agents/engine/bin/qavr-cms $ARGUMENTS`
