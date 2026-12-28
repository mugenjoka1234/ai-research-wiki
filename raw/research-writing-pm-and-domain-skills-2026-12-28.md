# Stream 4 — PM and domain-specific skill repos/workflows (2026-12-28)

Question: beyond generic writing/humanizer skills, what are PM-specific and
other professional skill repositories doing for product documentation, spec
writing, consulting memos and similar artifacts — and what in their design
fights slop vs causes it?

Method note: popularity/maintenance figures are only stated where seen on a
repo page or a dated secondary snapshot, and labelled as such. Star counts
are Dec 2026 snapshots; re-check before quoting publicly. Nothing was
installed.

## The headline

Domain skills attack a different layer than humanizers. A humanizer edits
texture after a draft exists. A PM/consulting/engineering skill mostly
controls what goes into the draft: which questions get asked first, which
decisions must be named, what counts as evidence, what the artifact must
contain, and what gets flagged as undecided instead of smoothed over. That
is upstream of slop. Their weakness is the mirror image: templates and
frameworks can manufacture confident, complete-looking documents from thin
input — strategy language, invented personas/metrics, every section filled
because the section exists. The best-designed ones have explicit defences
against exactly that (gate-zero, lean-by-default, unknowns sections,
fact/inference labels, red-team passes, evals). The average one does not.

---

## 1. PM-specific repositories

### 1.1 phuryn/pm-skills — the big one
- Link: https://github.com/phuryn/pm-skills (Paweł Huryn, Product Compass)
- Signals: ~29k stars / 69 skills / 42 chained workflows / 9 plugins in
  secondary snapshots (whathetech, skillcritic, Dec 2026); primary releases
  page shows v2.3.0 on 2026-11-08, v2.2.0 on 2026-10-10, MIT.
  https://github.com/phuryn/pm-skills/releases
- How it works: three layers. Skills = framework knowledge blocks
  (discovery, strategy, execution, analytics, GTM, growth). Commands chain
  skills (`/discover` = ideate → assumptions → prioritize → experiments;
  `/write-prd`; `/red-team-prd`; `/pre-mortem`). Plugins group skills by
  domain for install. Frameworks are attributed (Torres OST, Cagan, Savoia,
  Olsen, Martin, Maurya, Ulwick JTBD, Wodtke OKRs).
- The PRD skill (`create-prd`) is the instructive part. Per the v2.2.0
  release notes, it was redesigned after feedback that it "fought itself,
  asking for a comprehensive document and for brevity at the same time":
  - Lean by default: first PRD is 1–2 pages; fuller spec only on request.
  - "Complete" redefined: no gap that blocks a decision about v1.
  - Section questions are a checklist to pick from, not a form to fill.
  - Market Segments + Value Propositions always included; value prop uses a
    6-part JTBD template (Who / Why / What before / How / What after /
    Alternatives), max 2–3 segments, and is the spine: Solution delivers
    its How, Key Results measure its What-after.
  - Unknowns go to Assumptions/open questions instead of being invented.
  - Asks up to 3 questions when problem, users, or success metric missing.
  - Researches market/competitors with citations, but a finding enters the
    PRD only if it changes a decision.
  - Ends by naming what it left out.
  - Includes a checklist for reviewing an existing PRD.
- Anti-slop design: length discipline, unknowns-not-invented, decision-
  relevance filter on research, named omissions, assumption stress-testing
  as a separate command (`/red-team-prd` ranks riskiest assumptions by
  impact × likelihood wrong × cheapest test).
- Slop risk: framework density. 69 skills of named frameworks can produce
  documents that perform PM rigour (canvases filled, matrices scored) with
  invented inputs underneath. RICE scores, TAM/SAM/SOM and persona sections
  are classic places where a model manufactures numbers that look analysed.
  The lean-PRD redesign is evidence the author hit this failure mode and
  engineered against it; not every skill in the set has had that pass.
- Quality measurement: repo has a test suite, but it validates plugin
  spec/docs consistency (counts vs disk, version sync), not output quality.
  No published blind/fidelity eval of PRD outputs found. (Same author as
  work-humanizer, which does publish blind evidence — see stream 1 — so
  the absence here is a choice/scope thing, not ignorance.)

### 1.2 deanpeters/Product-Manager-Skills — the pedagogic one
- Link: https://github.com/deanpeters/Product-Manager-Skills
- Signals: raw README at v0.83 (2026-07-17) lists 70 skills + 6 commands;
  secondary snapshots show v0.87 (2026-12-10) at 97 skills and ~8.4k stars
  (claudemarketplaces). Licence CC BY-NC-SA 4.0 — non-commercial, share-
  alike; matters if Pranay's repo ever adapts material rather than linking.
- Stated problem, verbatim in spirit: generic AI output is a PM's worst
  enemy; "write a PRD" without shared context gives a document no
  stakeholder trusts and no engineer can act on. Dual goal: functional +
  pedagogic — skills teach the human the reasoning, not just produce output.
- How it works: three tiers. Workflow skills (end-to-end processes,
  days–weeks: discovery cycle, PRD development, strategy session),
  Interactive skills (guided: ask 3–5 context questions, then numbered
  recommendations with "use this when" rationale — the "Adaptive Decision
  Ladder"), Component skills (templates for one deliverable: user story,
  positioning statement). Every SKILL.md has the same anatomy: Purpose,
  Input, Key Concepts (incl. anti-patterns), Application steps, Examples
  (good and bad), Common Pitfalls (named failure modes + corrections),
  References.
- Writing-relevant skills: prd-development (problem → personas → solution →
  metrics → stories), press-release (Amazon Working Backwards before any
  spec), user-story (Cohn + Gherkin + anti-patterns), stakeholder-
  engagement-advisor (per-stakeholder message framing/medium/cadence/next
  action), problem-framing-canvas (MITRE Look Inward/Outward/Reframe).
- Anti-slop design: interview before recommendation; anti-patterns and
  pitfalls named inside every skill; good/bad examples; stakeholder skills
  force audience specificity (who, what medium, what next action) instead
  of one generic update.
- Slop risk: breadth. ~97 frameworks is a lot of surface; a skill for
  everything invites framework tourism, and the pedagogic layer can leak
  into output as explanation nobody asked for. CC licence also limits reuse.
- Quality measurement: none found for output quality/fidelity.

### 1.3 pmprompt/claude-plugin-product-management — small, but has evals
- Link: https://github.com/pmprompt/claude-plugin-product-management
- Signals (primary page, 2026-12-28): 61 stars, 17 forks, MIT, created
  2026-01-30, 49 commits, 6 releases, 39 skills. Small audience, serious
  engineering.
- How it works: 39 skills + 12 workflow commands + a `red-team` agent.
  Flagship flow is `review-spec`: given a brief/ticket/prototype, it flags
  gaps and conflicts that could change what engineering builds, cites both
  sources when they conflict (their example: ticket says admins-only
  invites, prototype shows Invite to everyone → flags the permission
  decision, says which agreed work can start), and returns a
  Ready/Blocked verdict. `prd-writer` separates requirements, evidence and
  open decisions. `stakeholder-update-generator` distinguishes facts,
  inferences, decisions and commitments. `agent-spec-generator` interviews
  first, then writes scope/tools/permissions/autonomy/stop rules/escalation/
  evals. Connectors optional (Linear/Jira/Notion/Figma/analytics via MCP)
  so skills can read real tracker/docs context; confirmation rule before
  any proposed write.
- Anti-slop design: this is the clearest "fidelity" design in the PM set.
  Source-cited conflicts, facts vs inferences vs commitments kept apart,
  verdicts instead of vibes, red-team agent that reviews a finished
  artifact for unsupported claims, contradictions, scope drift, buried
  risks and missing decisions (CLEAR / REVISE / ESCALATE).
- Quality measurement — the standout: `evals/product-management/` has a
  human-review eval set, 79 cases across 39 skills (≥1 per skill), a
  scoring rubric, harness-neutral cases, plus native Claude Code evals
  comparing plugin vs no-plugin baseline, with published results in
  docs/eval-results.md. This is the only PM repo found that measures its
  own output against a baseline. Still author-run and rubric-based, not
  blind human send-ability — but it is a real eval loop.
- Slop risk: framework skills adapted from another collection (20 of 39,
  credited) — template-fill risk remains in strategy canvases; connectors
  mean output quality depends on the messiness of the connected workspace.

### 1.4 Anthropic knowledge-work-plugins — official PM plugin
- Link: https://github.com/anthropics/knowledge-work-plugins
- Signals: official Anthropic repo, 11 role plugins (product-management,
  sales, customer-support, legal, marketing, finance, etc.); ~30k stars in
  an Oct 2026 secondary snapshot. Apache-2.0 per secondary sources.
- PM plugin: write specs, plan roadmaps, synthesize user research,
  stakeholder updates, competitive landscape; commands like /write-spec,
  /roadmap-update, /stakeholder-update, /synthesize-research. Distinctive
  feature vs community repos: connectors are first-class (Slack, Linear,
  Jira, Notion, Figma, Amplitude, Pendo, Intercom, Fireflies) — the spec
  is written from the team's actual tickets/docs/metrics, not from a
  one-line prompt.
- Anti-slop design: grounding in real workspace context is the mechanism;
  role-specialist framing with named commands.
- Slop risk: official-template completeness (a spec with every section,
  whether or not the inputs support it); connector access is also the
  sensitive surface. No output-quality eval found; README positions these
  as reference plugins to fork/customize.

### 1.5 mgiovani/ai-arsenal `product-prd` — best anti-slop design, tiny repo
- Link: https://www.agskills.dev/mgiovani/ai-arsenal/product-prd
  (repo mgiovani/ai-arsenal, 9 stars per that listing)
- How it works: gate-checked, size-and-intent-tiered PRD authoring.
  - Gate-zero: is a written doc even needed, or is a 3-line ticket /
    prototype enough? Willing to talk the user out of a document.
  - Tiers: brief (ticket-shaped, ~2–3 reqs) / one-pager (≤2pp, mandatory
    non-goals) / big-validation (PR/FAQ + top-3 failures) / big-execution
    (numbered PRD). Graduating guard: if a one-pager grows past ~5–7
    requirements, restart in the bigger template instead of bloating.
  - Phases: Discover → Decide → authorization gate → Author → Validate.
    Alignment summary (~1 page) must be approved before authoring.
  - Every finding tagged CONFIRMED / INFERRED / UNKNOWN; research rows are
    finding | source URL | date | confidence | implication; decision log
    keeps facts, assumptions, recommendations separate — a recommendation
    never hardens into a requirement without an approved decision.
  - Requirements: unique IDs, one behaviour each, 3-field evidence block
    (finding / evidence path / confidence), Given/When/Then acceptance.
    Non-goals mandatory and stated positively (where excluded work lives /
    when revisited). Gaps tagged [NEEDS CLARIFICATION: ...], greppable.
  - Validate step runs scripts: validate.py (gate: 0 critical/major —
    duplicate IDs, ACs without Given/When/Then, missing non-goals,
    unresolved clarifications, placeholders) + hygiene.py (INVEST/EARS
    lints), then a self-grade: does every requirement trace to a goal?
  - AI-agent-consumer mode: when the reader is a coding agent, headings +
    lists over prose, positive non-goals, independently testable ACs,
    Always/Ask-First/Never boundary list.
- Why it matters: nearly every anti-slop mechanism from streams 1–3 in one
  skill — right-size the artifact, interview/decide before drafting,
  evidence tags, unknowns flagged not filled, deterministic validation,
  traceability. Popularity is near zero; design quality is the highest
  found. Good article tension: best-designed ≠ most-starred.
- Slop risk: process weight. Four phases + gates + scripts is right for a
  consequential spec, absurd for a small feature — gate-zero exists
  precisely to route those away, but only if the user lets it.

### 1.6 rjs/shaping-skills (Ryan Singer) — notation as anti-slop
- Source: https://github.com/rjs/shaping-skills (via secondary listings)
- How it works: Shape Up adapted for LLMs. Requirements (R0, R1…) and
  solution Shapes (A, B, C…) iterated separately; a fit-check matrix
  (shapes × requirements) is the single decision table; breadboarding maps
  UI affordances, code affordances and wiring in tables; slicing into
  vertical, demo-able increments. A post-edit hook prompts ripple checks
  across the document hierarchy when a shaping doc changes.
- Anti-slop design: compact notation forces specificity — a requirement is
  a numbered, checkable statement, not a paragraph of intent; fit check
  makes unsolved requirements visible instead of narrated away. Tables as
  source of truth, diagrams render them.
- Slop risk: notation can become its own priesthood; unreadable to a
  non-technical stakeholder without translation. Artifact is for the team
  building, not the exec deciding.

### 1.7 Also seen, not padded into the main set
- guhcostan/product-superpowers (1 star, MIT): 18 skills, hard-gated
  pipeline discovery → PRD (Amazon PR/FAQ) → INVEST/Gherkin stories →
  launch; human approval gates between stages. Mechanism is sound,
  adoption unproven.
- github/awesome-copilot `prd` skill (repo ~42k stars, secondary):
  interview-first ("interrogate the user before writing a single line"),
  then a strict PRD schema; quality standard is concrete measurable
  requirements (200ms for 10k records) vs vague ones. Risk: "comprehensive,
  production-grade" framing pushes toward maximal documents.
- qa-aman/claude-skills (34 stars): 187 role skills incl. PM and
  Consultant; each grounded in a named book/method. Breadth-first
  collection; per-skill depth unverified.
- julianoczkowski/product-manager: Pragmatic Framework copilot, router +
  17 stage skills, artifact (md/docx) at every stage. Artifact-per-stage
  is the pattern; "client-ready document each step" is also the slop risk.

---

## 2. Management-consulting flows

### 2.1 paulmil11/strategyu-skills — consulting structure + writing rules fused
- Link: https://github.com/paulmil11/strategyu-skills
- Signals (primary page): 15 stars, 24 commits, created 2026-04-03.
  Small; design is the point. Repo contains an `evals/` directory
  (contents not inspected in this pass — flag as unverified).
- How it works: five skills forming a pipeline. Frame (messy situation →
  SCQA, hypotheses, issue trees) → Structure (notes/data → MECE argument,
  Label-Sort-Insight, pyramid) → Storyline (argument → email/memo/exec
  summary/deck; storyline first: main point, order, titles that state the
  point; deck feedback reads titles as a story first, then names the
  three changes that matter most). Writing (cuts AI patterns/vague claims)
  is built into every skill, not bolted on. Coach = all-in-one file.
- Writing rules in every skill: 30 AI patterns incl. 2025–26 tells
  (same-length sentences, vague connectors, over-formatting), 30+ banned
  words, forced-metaphor detection, significance-inflation and
  false-urgency elimination, nominalization checks, read-aloud test.
- Anti-slop design: the only consulting set found that treats structure
  and surface as one system — Pyramid/SCQA for the argument, humanizer
  rules for the sentences, assertion titles as a scannability test.
- Slop risk: consulting voice itself. MECE + pyramid + action titles can
  produce board-ready-sounding emptiness; banned-word layer can make it
  clean emptiness. Hypothesis-first framing can also anchor on an invented
  answer if data is thin.

### 2.2 DogInfantry/claude-skill-management-consultant-B1 — the library approach
- Link: https://github.com/DogInfantry/claude-skill-management-consultant-B1
- Signals: Apache-2.0; README claims 142 reference files, 111 practice
  cases, 29 estimates; five modes (Solve / Interview me / Drill /
  Critique / Deliver). Star count not verified in this pass.
- How it works: a router SKILL.md picks a mode and opens only the 1–3
  reference files needed (progressive disclosure). Deliver mode writes
  memo/deck outline/one-pager for a named reader and decision. Critique
  mode: biggest problem first, numbers checked, better version. Practice
  cases have fixed shape (prompt, data held back, structure, numbers,
  insight, trap) with illustrative figures labelled as such; a repo script
  recomputes every practice calculation and checks links/routing/counts
  on PRs.
- Anti-slop design: answer-first governing thought, named reader+decision
  for deliverables, numbers actually worked and script-checked, traps
  named (e.g. counting hours saved as money saved). Progressive disclosure
  keeps irrelevant framework bulk out of context.
- Slop risk: sheer library size invites framework name-dropping; MBB
  framing ("board-ready") is grandiose by default; case-interview content
  is a large share, so real-work transfer is assumed, not shown. Script
  checks arithmetic, not whether assumptions are sensible (README admits
  this). No writing-quality/fidelity eval found.

### 2.3 gcamilo/management-consulting — evidence labelling
- Source: secondary listings (mcpfield, claudemarket) describing the skill
  at github.com/gcamilo/management-consulting; primary repo not opened.
- How it works: mode selection by request (Quick Structure / Full Case /
  Client Deliverable); workflow clarify → MECE structure → hypothesize →
  analyze → synthesize (Pyramid). Each hypothesis gets a kill test (single
  data point that would disprove it) and 80/20 priority; counterargument
  stated explicitly; every claim labelled fact (sourced) / inference /
  assumption; mandatory synthesis sections (bottom line, ≤3 supporting
  arguments, risks, next steps).
- Anti-slop design: fact/inference/assumption labels + kill tests +
  counterargument are fidelity mechanisms generic humanizers lack.
- Slop risk: mandatory sections "no exceptions" can force padding on
  small questions; diagram templates (2x2s, profit trees) can decorate
  thin analysis.

### 2.4 Single-framework skills (SCQA / Minto)
- mantonov/Claude-Skills `scqa-framework`: clarify audience, format and
  length via three structured questions before drafting; SCQA rules
  (situation factual 1–3 sentences, complication quantified, answer leads
  and doesn't hedge); compression test at the end.
  https://github.com/mantonov/claude-skills/blob/HEAD/scqa-framework/skills/scqa-framework/SKILL.md
- millwright-labs/minto-pyramid-skill: five named operations (restructure,
  buried-lede test, reason audit, so-what pass, email version); checked
  against primary Minto sources, explicitly rejects the viral "exactly
  three reasons" simplification. Small, careful.
- Pattern: interview-for-audience first is the consulting world's version
  of notes-first; the framework is one page, the questions do the work.

---

## 3. Other professional domains — strongest verified examples

### 3.1 Engineering RFC / design-doc skills
- reddygopalkrishna/developer-agent-skills `design-docs` (8 stars, MIT,
  via agentlefs listing): goals/non-goals, real alternatives, risks,
  security, rollout/rollback, observability. Rules include: follow local
  repo conventions first; gather context (code, ADRs, incidents, metrics)
  before writing; "if you cannot state the problem in three sentences with
  evidence, stop and ask"; lead with the decision, show rejected
  alternatives and why, make every claim checkable by a reviewer; hand the
  draft to the user, don't post/share/request reviewers unasked.
- pproenca/dot-skills `dev-rfc` (236 stars, via agskills): mode picker
  (RFC vs architecture doc vs one-pager ~20 lines); abstract must let a
  reader decide whether to read on; approaches compared fairly, no
  strawmanning; live authoring/review UI with explicit human approval.
- Anti-slop: alternatives-considered and non-goals are structural honesty;
  size tiering (one-pager for <1 week) mirrors product-prd gate-zero.
- Slop risk: template sections (SLAs, observability, security) filled
  boilerplate-style for changes that don't need them.

### 3.2 Finance — Anthropic financial-services (official)
- Link: https://github.com/anthropics/financial-services
- Signals: official Anthropic reference repo (created 2026-02-23 per
  listing); named agents (Pitch Agent, Earnings Reviewer, Model Builder,
  GL Reconciler…), vertical plugins (IB/ER/PE/wealth/fund admin), MCP data
  connectors (FactSet, PitchBook, Morningstar, Daloopa…). Star counts in
  secondary snapshots vary widely (12k–40k) — do not quote without
  re-checking.
- How it works: skills/commands like /ic-memo, /cim, /comps, /dcf,
  /earnings produce analyst work product (memos, decks, models) from
  connected data sources; explicit boundary: drafts for qualified human
  review, staged for sign-off, no recommendations/transactions.
- Anti-slop: grounding in source data via connectors; human sign-off gate
  as a designed step; artifact formats (IC memo, CIM) with professional
  conventions. Slop risk: polished deck/memo formatting can lend false
  authority to model-built numbers; template completeness again.
- Related small example: a PE due-diligence skill (noahnan-max) built
  around an evidence matrix — claim → evidence → source → status → gap →
  deal implication — plus red-flag register and "every major issue must
  land on a transaction action" (continue/pause/reprice/conditions/walk).
  That matrix is a borrowable fidelity device.

### 3.3 Sales/marketing — Corey Haines marketingskills
- Link: https://github.com/coreyhaines31/marketingskills (69k-star pack
  per stream 1; MIT)
- Relevant beyond copy-editing (stream 1): shared context file pattern —
  a `product-marketing` skill writes one context doc (product, audience,
  positioning, proof) that copywriting, cold-email, sales-enablement,
  revops etc. all read first. Cold-email skill: peer-to-peer, built on a
  real observation about the prospect, one low-friction ask, proof points
  must be approved/verified, checks draft against AI tells, follow-ups
  each add a new angle.
- Anti-slop: write-once context = the domain version of voice samples +
  facts; "personalization must connect to the problem" fights fake
  personalization; proof-point discipline.
- Slop risk: outbound at scale is slop's natural habitat; a good skill
  makes each email less templated while enabling more of them.

### 3.4 Customer support — promise discipline
- nightly-labs/openbot `support-reply` (via verified-skill listing):
  restate issue in customer's words; split confirmed facts (with source)
  from suspected causes; route by rubric (answer / answer+escalate /
  escalate now); internal note lists sources, suspicions, what was not
  checked; "remove any promise without a policy source"; date given only
  if policy/owner provides it; sends only on explicit request; no refunds/
  plan changes without user yes.
- ericrisco/rsc-harness `customer-support`: triage → priority/SLA →
  macro-skeleton reply with ≥1 genuinely personalized sentence (verbatim
  templates read as scripted) → tone check → escalate with handoff packet.
- Anti-slop: confirmed-vs-suspected split and no-unsourced-promise rule
  are fidelity mechanisms; macro-as-skeleton-not-script is the support
  version of minimum-effective-edit.
- Slop risk: empathy-template openers; SLA/priority theatre.

### 3.5 Legal — playbook-deviation pattern
- Anthropic knowledge-work-plugins `legal` (contract review, NDA triage,
  compliance, templated responses) and a separate official claude-for-
  legal marketplace (commercial-legal: vendor/MSA review against a
  playbook, deviation flagging; product-legal: launch/marketing-claims
  review) per secondary listing.
- Anti-slop: the playbook is the ground truth; output is deviations from
  it, not freeform legal prose. Same shape as review-spec and design-doc
  local-conventions-first: compare against a stated standard, flag deltas.
- Slop risk: confident risk summaries without jurisdiction/source;
  professional-review gate is essential and stated.

---

## 4. Mechanism comparison across domains

What domain skills do that generic humanizers don't:
1. **Decide whether/what artifact** — gate-zero, tiering by size/intent,
   mode pickers. Humanizers assume the document should exist.
2. **Interview before drafting** — 3–5 context questions, adaptive ladders,
   audience/format/length clarification. Supplies the material whose
   absence causes slop (stream 3, root cause 5).
3. **Name the decision and reader** — governing thought, Ready/Blocked
   verdict, named reader+decision, ask/owner/date. Humanizers optimize
   sentences; these optimize decidability.
4. **Separate epistemic categories** — facts/inferences/assumptions/
   commitments; CONFIRMED/INFERRED/UNKNOWN; confirmed vs suspected;
   requirements vs evidence vs open decisions. This is fidelity machinery.
5. **Force the negative space** — non-goals (positive), alternatives
   considered fairly, counterargument, kill tests, top-3 failures,
   pre-mortem/red-team. Slop is all upside; these mandate downside.
6. **Ground in workspace/data** — connectors to tracker/docs/metrics/
   market data; local conventions first; shared context files.
7. **Deterministic validation** — validate.py gates, script-recomputed
   numbers, ID/AC linting. Checks structure mechanically, not by vibe.
8. **Human gates** — alignment approval before authoring, discovery/PRD
   approval before stories, staged sign-off in finance, send-only-on-yes
   in support.

What humanizers do that domain skills mostly don't:
1. Sentence-level texture: banned tells, rhythm, register, voice matching.
   Most PM/consulting skills never mention prose quality (StrategyU is the
   exception that fuses both).
2. Minimum-effective-edit / voice preservation. Domain skills happily
   regenerate whole documents in house style.
3. Overshoot awareness (de-slopped text going choppier than humans write).
   Domain skills have no equivalent "too framework-y" detector — though
   phuryn's lean-PRD redesign is a manual version of it.

Shared slop risks in domain skills:
- Template completeness: every section filled because it exists.
- Framework performance: canvases/matrices/scores with invented inputs.
- Grandiose strategy/consulting register as default voice.
- Persona/metric invention (segments, TAM, RICE inputs, OKR targets).
- Artifact inflation: docx/deck polish lending authority to thin content.
- Length as thoroughness (the RLHF bias from stream 3, now with headings).

## 5. Does anyone measure output quality or fidelity?

Mostly no. Found, in descending order of rigour:
- pmprompt: human-review eval cases (79) + rubric + plugin-vs-baseline
  native evals + published results. Only PM repo with an eval loop.
- ai-arsenal product-prd: deterministic validate/hygiene scripts + self-
  grade. Measures structural compliance, not reader outcome.
- DogInfantry consultant: scripts recompute practice-case arithmetic and
  check links/routing. Measures internal consistency, not memo quality.
- phuryn/pm-skills: tests validate packaging/docs consistency. (Author's
  work-humanizer, a different repo, does blind send-ability + meaning-
  change measurement — stream 1.)
- StrategyU: an `evals/` directory exists; contents not verified here.
- Everyone else: stars, installs, testimonials. No blind human rating, no
  fidelity/invented-fact counting, no send-ability measurement found in
  any PM/consulting/domain repo in this pass.

Gap statement: domain skills have the best upstream design (gates,
interviews, evidence labels) and almost no downstream measurement.
Humanizers have measurement (work-humanizer, Quirón) but only of texture
and fidelity on short texts. Nobody measures whether a PRD/memo/spec
produced by a domain skill lets a reader decide faster or invents fewer
commitments than a raw prompt. That is a clean extension of Pranay's eval.

## 6. What Pranay's construct should borrow

1. Gate-zero + tiering: before writing, decide if a doc is needed and how
   big (3-line ticket / one-pager / full). Right-sizing is anti-slop.
2. Interview-first with a cap: ≤3–5 questions, only what blocks the
   decision (problem, reader, success metric, ask).
3. Epistemic labels in the artifact: facts / inferences / assumptions /
   commitments / open decisions, kept visibly separate.
4. Negative space mandatory: non-goals, alternatives, counterargument,
   what was left out.
5. Verdicts and kill tests: Ready/Blocked, riskiest assumption + cheapest
   test, instead of confidence prose.
6. Deterministic checks where possible: length, required sections, ID/AC
   presence, invented-number scan against the fact sheet.
7. Shared context file: one writer/product context doc every skill reads
   (marketingskills pattern) = voice + facts + proof, written once.
8. Fuse structure + surface: StrategyU is the model — Pyramid/BLUF for
   argument, humanizer rules for sentences, in the same skill.

## 7. Eval implication

Yes — add a PM-spec task and a domain-skill arm, as a round-2 extension so
the current 5-topic/6-arm run stays comparable:
- Task 6: one-pager PRD/spec from messy notes with locked facts, one
  undecided decision, and a tempting invented metric. Reader: eng lead +
  VP who must decide build/defer.
- Arms to add: (G) domain skill — phuryn create-prd or pmprompt
  prd-writer+review-spec, pinned version; (H) consulting storyline
  (StrategyU su-storyline) applied to the existing exec-update task.
- Extra scoring for Task 6: undecided flagged vs smoothed over, non-goals
  present and positive, acceptance criteria testable, invented metrics
  counted, reader can state decision/owner/date after one read, length.
- Hypothesis to test, not assume: domain arm wins on decidability and
  fidelity, loses or ties on texture/length; full-stack arm (F) is the
  reverse. If true, the article's construct is domain-gate + structure +
  fidelity + light humanizer, in that order.

## Sources
- https://github.com/phuryn/pm-skills/releases
- https://github.com/deanpeters/Product-Manager-Skills (raw README v0.83)
- https://github.com/pmprompt/claude-plugin-product-management
- https://github.com/anthropics/knowledge-work-plugins
- https://www.agskills.dev/mgiovani/ai-arsenal/product-prd
- https://github.com/guhcostan/product-superpowers
- https://github.com/paulmil11/strategyu-skills
- https://github.com/DogInfantry/claude-skill-management-consultant-B1
- https://github.com/mantonov/claude-skills/blob/HEAD/scqa-framework/skills/scqa-framework/SKILL.md
- https://github.com/anthropics/financial-services
- https://github.com/coreyhaines31/marketingskills (via skillhub listing)
- https://github.com/ericrisco/rsc-harness/blob/HEAD/skills/customer-support/SKILL.md
- Secondary snapshots (stars/counts, labelled in text): whathetech,
  skillcritic, claudemarketplaces, agentlefs, agskills, mcpfield,
  verified-skill, lobehub/skillsdirectory (shaping).
