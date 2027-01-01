---
name: openspec-e13-inspect
description: Give a read-only, source-backed account of current behavior, constraints, or past decisions. Use when the user wants project facts or history without solution ideas or planning.
license: MIT
compatibility: Requires openspec CLI for OpenSpec context.
---

Answer the user's factual question. If the subject is unclear, ask what to inspect. Use only read-only operations. Never edit files, create artifacts, or start another workflow.

**Scope the evidence**

- Resolve the planning root with `openspec context --json` and use `root.path`. For a named store, resolve its ID with `openspec store list --json` and pass `--store <id>` to context and subsequent OpenSpec queries. The implementation may live separately. If a source is unavailable, state the gap and use only confirmed sources.
- Read only what bears on the question. Compare relevant code, tests, and docs with current requirements and scenarios (`openspec list --specs`, `openspec show "<id>" --type spec`). Treat active changes from `openspec list` as plans until corroborated.

**When history matters**

Under `<root.path>/openspec/changes/archive/`, locate `*/specs/<full-capability-path>/spec.md` and check which deltas touch the behavior. For renamed or missing paths, search by requirement text or distinctive terms. Read the matching change's proposal and design when available. Attribute rationale to its source and flag later revisions. A historical decision alone cannot establish a current constraint.

**Respond briefly**

Distinguish specified behavior, implementation evidence, and documented intent where they differ. Cite paths with line numbers or headings. Identify gaps or contradictions without inventing explanations. Stop there. Do not propose solutions, rank options, or suggest next steps.
