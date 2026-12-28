# Schema Decisions — ai-research Wiki

Append-only ADR log for this wiki's schema evolution. Initial entries document the scaffold choices on 2026-12-28; append new entries as the schema changes.

## Format

    ## YYYY-MM-DD — <short headline>

    **Context:** <one paragraph>
    **Decision:** <what was chosen>
    **Rationale:** <why>
    **Trade-off:** <what was accepted>
    **Status:** active | superseded | reversed

---

## 2026-12-28 — Wiki scaffolded via context-wiki plugin

**Context:** New ai-research wiki initialized.
**Decision:** Use the context-wiki plugin's default scaffold (10 entity templates, deterministic lint.py, Dataview-driven index).
**Rationale:** Consistent starting point across wikis; plugin updates don't propagate automatically so drift is per-wiki.
**Trade-off:** Per-wiki drift accepted — user controls when to adopt plugin updates.
**Status:** active
