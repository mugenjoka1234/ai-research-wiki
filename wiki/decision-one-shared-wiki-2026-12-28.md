---
type: decision
status: active
last-updated: 2026-12-28
quarter: 2026-Q4
okr: []
confidence: high
author: [Pranay]
decided-by: "Pranay"
superseded-by: ""
sources:
  - "[[source-frontend-design-research-2026-12-28]]"
related:
  - "[[source-frontend-design-research-2026-12-28]]"
external-ref: ""
tags: [wiki, frontend-design, ai-writing]
summary: "One shared context-wiki (ai-research-wiki) holds both the frontend-design and AI-writing anti-slop research, so cited articles and context persist without re-querying the web."
---
# 2026-12-28 — One shared wiki for design + writing research

## Bottom line
Both tracks — frontend design and AI writing — live in this single wiki, `ai-research-wiki`. Sources are kept in `raw/` with MANIFEST entries so future sessions query the wiki instead of re-running web research.

## Context
Two parallel research efforts started 2026-12-28: (a) modern design patterns so AI products don't look AI-generated, with a published repo (awesome-ai-frontend-design) and article planned; (b) preventing first-draft AI writing from reading like slop, with a comparison repo/evals planned. Pranay asked for a wiki so referred articles and their context stay available without querying the internet again, and specified one wiki for both. No AI-content wiki existed (registered: profile-wiki, interview-copilot-wiki).

## Options considered
- Separate wikis per track — rejected by Pranay; the tracks are the same question in two mediums and share sources (distributional convergence, skills, evals).
- Name `ai-not-slop` — proposed, rejected by Pranay.
- Name `ai-research-wiki` — chosen by Pranay.

## Decision
Scaffold `~/workspace/context-wiki/wikis/ai-research-wiki` (domain label ai-research), entity types pattern/framework/skill/source/decision/experiment, seeded with the frontend-design track; writing track ingests later from its own chat.

## Rationale
Shared mechanism and overlapping sources; one place to query; avoids duplicate source capture.

## Positions
- **Pranay**: one wiki for both sections; name is ai-research-wiki.

## Trade-offs accepted
Broader scope per wiki; track separation must be kept by tags/sections (writing findings must not be invented in design sessions and vice versa).

## Revisit when
Either track outgrows shared structure, or a public repo needs its own wiki.

## Supersedes
None.

## Open questions
- [ ] 2026-12-28 — Writing-track ingest: when its research lands, add raw sources + MANIFEST entries here.
