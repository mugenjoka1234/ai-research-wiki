# Eval plan — both tracks (Pranay chose both, 2026-12-28)

## Track A: before/after on Pranay's own articles
Source: Dec 21 exec-readability pass (articles-exec-pass/jordan.md + synthesis).
Best candidates, because the before/after pairs are already documented line by line:
1. PM Demand Shift — jargon tax in the middle (substrate, serialized, verifier, pass-bars).
2. Heavy-User / Cap / Model — finance argument slipping into model-builder language.
3. Frozen Hire — the control case: already human, light touch only. Shows the goal is not "make everything plain," it is "remove the decode work, keep the voice."

Use in article: 4-6 short before/after pairs with one-line why. Not a table.

## Track B: 5 fresh topics, same facts, every approach
Each task gives every system the identical source facts and audience. Facts are fictional and labelled as such in the repo, so results are reproducible and nobody's real business is in the test.

1. Exec update with bad news — a launch slips 3 weeks; reader is a VP who needs the new date, the reason, and what is being cut to protect it.
2. Product announcement — a payments feature for small merchants; reader is a busy shop owner, not a PM.
3. Technical tradeoff explained plainly — why the team chose slower, safer onboarding checks; reader is a non-technical founder.
4. Referral ask — short message to a former colleague; must not presume help, must make saying no easy.
5. Article opener from raw notes — messy bullet notes in, 150-word opening out; reader already knows the field.

## Approaches to compare (final list after research lands)
- Raw prompt ("write X about Y")
- Banned-words / humanizer skill
- Voice samples only (3-5 examples of the writer's own work)
- Structure-first (answer first, then evidence; audience + decision stated in brief)
- Samples + instructions + self-check checklist (the stack the platforms converged on)
- Blind critic loop (separate pass/model that has not seen the draft's reasoning; revise once)

## Scoring — blind, human first
Raters see outputs shuffled, no labels. Per output:
1. Would you send/publish this as-is? (yes / small edits / rewrite)
2. Can you restate the point in one sentence after one read?
3. Does it sound like a specific person, or like anyone/no one?
4. Did it invent or inflate anything not in the source facts? (hard fail)
5. Minutes of editing you would still need.
Detector scores are recorded only to show they do not track the above — never as the target.

## Repo shape (mirror awesome-ai-frontend-design, local first)
README (story first) · docs/research.md · docs/rubric.md · docs/platforms.md
evals/tasks/ (5 briefs + source facts) · evals/results/ (raw outputs, scores)
examples/before-after.md · article-draft.md · CONTRIBUTING.md
Publish only on Pranay's explicit go-ahead, name his call.

## Update after research (2026-12-28)
Arms should represent mechanisms, pinned versions, same model, fresh sessions:
baseline raw prompt · one-line "sound human" prompt · custom-instructions block ·
pattern catalogue (blader/humanizer) · compact rules (stop-slop) ·
marketing sweeps (Corey Haines copy-editing) · fidelity/interview (work-humanizer) ·
notes-first composition · BLUF structure-first · measured loop with deterministic flagger.
Score two axes separately, never one number: send-ability at first glance, and fidelity
(meaning changes / invented facts). Research shows they trade off — a one-line prompt
read more human precisely because it invented things.
Gap nobody fills: business-writing tasks with locked facts + named reader, blind human
readers incl. non-technical, cost in writer minutes, reproducible inputs/outputs.
