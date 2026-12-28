---
type: synthesis
status: active
last-updated: 2026-12-28
as-of: 2026-12-28
quarter: 2026-Q4
okr: []
confidence: high
sources: []
related: []
external-ref: ""
tags: []
---
# AI Research Wiki — Current State

## As of
Seeded 2026-12-28 with the frontend-design track, then the AI-writing track the same day. Both tracks' research is in `raw/` with MANIFEST entries; entity-page ingest is still pending for both.

## Two tracks, one wiki
- **Frontend design** — making AI products not look AI-generated; beautiful front ends with AI tools; A2UI vs peer generative-UI frameworks. Seeded: `raw/research-frontend-design-2026-12-28.md` plus the published repo docs (https://github.com/mugenjoka1234/awesome-ai-frontend-design).
- **AI writing** — stopping first-draft AI writing reading like slop; effective business writing that sounds like a real person. Seeded: three research files in `raw/` (open-source skills, platform controls, why-slop-and-evals) plus `raw/writing-eval-plan-2026-12-28.md`. Pranay chose both eval tracks: before/after on his own articles (Dec 21 exec pass is the documented source) plus 5 fresh topics across skills/systems. Article and public comparison repo not yet built/published.

Story spine (Pranay): he made his site, a friend said it looks AI-generated, reworking the design made him curious how to think about design in this age. Reader is assumed to know established patterns; the arc is pre-AI design history → how AI is impacted.

## What changed this quarter
- 2026-12-28: frontend-design research docket completed and delivered as a story-first page; repo `awesome-ai-frontend-design` published (public, initial commit 3d5485a).
- 2026-12-28: this shared wiki created at Pranay's direction, named by him `ai-research-wiki` (he rejected `ai-not-slop`).
- 2026-12-28: AI-writing track research completed (open-source skills, platform controls, why-slop/evals) and seeded into `raw/`; eval plan set (both tracks). Article + comparison repo next, unpublished.

## Top entities to know
- [[decision-one-shared-wiki-2026-12-28]]
- [[source-frontend-design-research-2026-12-28]]

## Open strategic questions
- Which same-use-case demos to build first (fixed UI vs A2UI vs CopilotKit vs MCP Apps vs generated code vs json-render), and does the "Composed or Converged?" rubric survive blind scoring?
- How fast do the tells rotate — when does the cream/serif/terracotta over-correction become the new default to ban?
- Writing track: which skills/systems actually move first drafts, measured how (before/after on Pranay's articles + fresh topics)?

## Current theses
1. **Distributional convergence is the mechanism.** Undirected, models sample the statistical centre of training data (Anthropic: Inter, purple gradients, minimal animation; OpenAI guidance mirrors it: no purple/dark bias). The fix is deciding the design system first, references not adjectives, explicit ban lists, screenshot critique loops.
2. **Humans converged first.** Flat (2013) → design systems (Material 2014) → the SaaS look (Stripe gradient; Linear/Vercel near-black, hairline borders, bento) produced a default look before models averaged it. The tells rotate (purple → cream/serif/terracotta); the mechanism is the durable claim.
3. **Generative UI has three control models.** Controlled (agent picks your components: Vercel AI SDK tool parts, CopilotKit, assistant-ui), declarative (agent describes UI as data against a host catalog: A2UI, json-render), open-ended (mini-app in sandboxed iframe: MCP Apps, implemented by OpenAI Apps SDK). AG-UI is the runtime event pipe under all three, not a UI format. Choose by surface, trust and team — a product decision, not framework fashion.
4. **The catalog is the trust boundary.** In declarative UI, what the agent may compose (and what stays fixed host-owned UI) is the safety/brand decision; a generic catalog produces generic UI through any protocol.
5. **Motivated move.** Every flourish must orient the user, communicate real state, or reduce friction (Finley), else delete it. Admired products avoid chat-box-everywhere: canvas/artifact, inline AI, structured cards, citations next to claims, approval surfaces, streaming state, editable output, ambient capture, command palettes.
6. **Builders are part of the answer, not the answer.** Lovable/Bolt/v0/Replit export real code but default to the same shadcn look unless directed; distinctive output comes from DESIGN.md tokens, component catalogs/registries, type/motion choices, reference-driven prompting and critique loops.
7. **Writing slop is the same mechanism in prose.** Models regress to the average, important-sounding version (Wikipedia "Signs of AI writing"); preference training rewards looking thorough (length, structure, confidence) over being useful, and alignment measurably narrows output diversity. Banned-word lists treat a symptom — tells expire ("delve" back near human rate by 2026) and synonyms substitute.
8. **Notes-first beats rewrite-first.** Strongest measured lever: supply the material (bottom line, facts, one concrete example, trade-off, reader, hard length limit) or compose from the writer's own notes/fragments. Voice samples alone showed no blind-judge effect in one careful test; samples + written instructions beat either alone (Lex). Structure-first (BLUF/Minto, point in sentence one) fixes "not readable at first glance," which humanizer skills largely ignore.
9. **Send-ability and fidelity trade off; score both, never one number.** A one-line "sound human" prompt read more human partly by inventing things (work-humanizer blind test: would-send 48% fidelity-first vs 20% catalogue vs 1% one-line; meaning changes 18 vs 33 vs 42). Detector score is a diagnostic at most, never the target. Revision loops help only with an outside check (fact list, reader task, deterministic flagger), not same-model self-critique.
10. **Skills are the portable unit.** Platforms converged on instruction-plus-example files (Agent Skills, open standard Dec 2025) over in-product style pickers, so one writing skill can be compared across Claude/ChatGPT/Codex/Cursor. Gap a public repo can fill: business-writing tasks with locked facts + named reader, blind human raters incl. non-technical, fidelity axis, cost in writer minutes, reproducible inputs/outputs.

11. **Domain skills fight slop upstream, humanizers downstream.** PM/consulting/RFC skills control what enters the draft (questions first, decisions named, evidence standards, undecided flagged); their failure mode is templates manufacturing complete-looking docs from thin input. Almost none measure output quality (pmprompt evals are the exception). Eval round 1 (2026-12-28, blind AI judges, caveats apply): voice samples and one-line punchy beat catalogue/structure/stack on sendability; structure/stack won fidelity. Construct hypothesis: domain gate → structure → fidelity → light humanizer, in that order; round 2 adds a PRD task + pinned domain-skill arm.

## Status facts (dated Dec 2026 — re-check before citing)
- A2UI 1.0 (first stable) 11 Nov 2026; renderers React/Angular/Lit/Flutter/SwiftUI, Jetpack Compose lagging.
- AG-UI 1.0 released 17 Sep 2026 (MIT, CopilotKit).
- MCP Apps: first official MCP extension, stable spec 2026-01-26; OpenAI Apps SDK implements it.
- Tambo Cloud shut down 31 Oct 2026, repo archived (self-host only).
- Vercel paused AI SDK RSC/streamUI; production path is tool-part rendering. json-render (Vercel Labs, Jan 2026) is the JS catalog analogue to A2UI.
- Caveats: pricing and star counts in the raw report are Nov–Dec 2026 snapshots; Thesys C1 status and the reported ChatGPT Canvas phase-out are unverified; no independent latency/reliability benchmarks for the protocols.

## Key decisions
- [[decision-one-shared-wiki-2026-12-28]] — one wiki for both tracks, named ai-research-wiki.
