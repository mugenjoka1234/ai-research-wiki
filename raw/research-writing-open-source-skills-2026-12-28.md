# Stream 1 — Open-source skills, repos, prompts and frameworks to stop AI writing sounding like slop

Date checked: 2026-12-28. Focus: effective business writing that sounds like a real person — non-grandiose, readable at first glance for a non-technical reader. Detector evasion is flagged separately and is NOT the goal.

Method / verification note: Star counts, licenses and commit counts below are taken from the GitHub repo page itself where I opened it on 2026-12-28, and are labelled as such. Where a number comes only from a secondary listing (skills.sh mirrors, roundups), it is labelled secondary/unverified. Pattern counts change between versions of the same skill (e.g. humanizer has been described as 25/26/29/33 patterns at different versions), so treat any single count as version-stamped, not permanent.

---

## 1. The short version

There is now a real, crowded open-source scene here, not just blog prompts. One curated list counts 345 humanizer/anti-slop repos, 89 of them writing humanizers and 113 slop detectors (zhuyansen/awesome-humanizer-skills, see §5). Almost all of them are Agent Skills: a folder with a `SKILL.md` file (YAML name/description + Markdown instructions, optional `scripts/` and `references/`). The format was created by Anthropic, published as an open standard at agentskills.io in Dec 2025, and the same skill folder now loads in Claude Code, Claude.ai/Desktop (ZIP upload), Codex/ChatGPT, Cursor, Copilot, Gemini CLI and others via `npx skills add <owner>/<repo>`. That portability is the single most important structural fact: a writing skill written once can be tested across Muse, ChatGPT and Muse-like harnesses without rewriting it.

Sources for the format: https://agentskills.io/specification (spec, cited in secondary explainers checked 2026-12-09/13); https://kipt.me/guides/agent-skills ; https://www.innovation-insight.com/blog/agent-skills-explained

Underneath almost everything sits one shared source: Wikipedia's "Signs of AI writing" field guide. The best-known skills are, in effect, different editorial policies built on top of that catalogue — plus, in the newer ones, a measurement layer the catalogue alone doesn't have.

The field has also started to correct itself. The first generation said: ban these words, break these structures. The second generation (2026) says three harder things:

1. Word lists expire. Quirón's own 2026 run found "delve" in ≤1% of assistant posts, about as often as in human posts — the famous tell is already dead as a signal. Structure and composition outlast vocabulary.
2. Cleaning the surface does not fix a thin draft. work-humanizer and Quirón both measured this: rewrites of AI-composed drafts stayed "AI" to detectors and often to blind judges; versions built from the writer's own notes/sentences scored human in proportion to how much of the writer survived. Specifics (numbers, names, dates, what actually happened) carry the human signal, and no rewrite can invent them honestly.
3. Over-correction is its own slop. Forced punchiness, wisdom-shaped one-liners, tidy closers on every section, a crafted line in every paragraph — "second-generation tells" that appear after de-slopping. Several skills now explicitly check for these.

That arc — catalogue → voice/notes → measurement → fidelity — is the story an article can tell, and it maps cleanly onto Pranay's own experience: first drafts read dense and grandiose because the model regresses to the statistically average, important-sounding version, not because it lacks vocabulary rules.

---

## 2. The foundation: Wikipedia "Signs of AI writing"

- Link: https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing (also https://en.wikipedia.org/wiki/Wikipedia:AISIGNS)
- What it is: An advice page from WikiProject AI Cleanup — explicitly not Wikipedia policy, descriptive not prescriptive. A field guide built from thousands of observed AI-generated Wikipedia articles/drafts, with real examples.
- Core claim worth quoting in the article: LLMs regress to the mean — "the most statistically likely result that applies to the widest variety of cases" — smoothing specific, unusual facts into generic, positive, important-sounding statements. That is the mechanism behind grandiose business slop, stated plainly.
- Catalogue groups: content (undue emphasis on significance/legacy, notability name-dropping, superficial -ing analysis, vague attribution, outline-style "challenges and future prospects" conclusions); language/grammar (high density of favoured AI vocabulary, avoiding simple "is/are/has" — "serves as", "features"); style (title-case headings, excessive boldface, bold-inline-header bullet lists, emoji as formatting, curly quotes); communication leftovers (chatbot residue, "Great question!", knowledge-cutoff disclaimers, placeholders); markup/citation artefacts.
- Caveats the page itself states: not all text with these signs is AI-written; signs are potential indicators, not proof; do not rely solely on detectors (non-trivial error rates); even expert heavy LLM users in a 2025 preprint were right only ~90% of the time. It also warns editors not to merely fix surface signs, because that makes detection harder without fixing the deeper problem — a useful honesty check for any "humanizer" framing.
- License/reuse: Wikipedia text is CC BY-SA; skills cite/derive from it rather than copying wholesale (check each repo's attribution).

Why it matters for Pranay's repo: it is the closest thing to a shared, maintained, evidence-based taxonomy. A comparison repo should anchor its rubric vocabulary to it (with attribution) instead of inventing a new list, then add what it lacks: business-writing criteria (point first, readable at a glance, commitment fidelity) and before/after measurement.

---

## 3. Serious candidates, by mechanism

### A. Pattern-catalogue rewrite skills (the established core)

#### 3.1 blader/humanizer — the reference implementation
- Link: https://github.com/blader/humanizer
- Verified on repo page 2026-12-28: 85,339 stars, 6,804 forks, 171 commits, 11 releases, MIT, created 2026-01-18. Installs via skills CLI, Claude Code plugin, Codex/Cursor plugins, Claude.ai ZIP, or copy `SKILL.md` into any chat.
- What it does: Rewrites AI-sounding English prose against 26 patterns (current README; earlier versions 25–33) drawn from Wikipedia's Signs guide and "edits to real drafts", ordered strongest first: A. Staging instead of stating (not-X-but-Y, one-line closers/dramatic fragments, sayings that sound deep, staged run-up, arguing with no one); B. Rhythm by rule (forced triads, repeated sentence openings, dashes as universal connector, stacked qualifiers, hyphenated pairs, passive/missing subjects); C. Inflation and borrowed authority (overused AI words, inflated significance, vague association, shallow -ing phrases, sales language, borrowed authority, avoiding is/are/has); D. Formatting by rule (bold as decoration, decorative headings, curly quotes); E. Chat/draft leftovers (chatbot residue, cutoff disclaimers, heading repeated in first sentence, writing about the document); F. Writing for the wrong reader.
- Mechanism details that matter: weaker patterns only trigger when other tells cluster nearby (one em dash proves nothing); reads the full draft first, keeps specific details that sound like the writer, checks rewrite against original so quotes/numbers/conclusions stay intact; leaves already-good text alone; voice calibration from 2–3 paragraphs of your own writing in the same genre (sample for style, facts from draft); modes: rewrite only, rewrite + show edits, feedback only, file edit (leaves code/data/link targets untouched).
- Limits/failure modes: README itself warns "Humanizer can add specific facts that weren't in your draft, so check new details before you publish. For a strict copyedit, ask it to use only the facts you supplied." That is the central fidelity risk of catalogue rewriting. In work-humanizer's blind test (below) it made 33 meaning changes across 12 texts vs work-humanizer's 18. In awesome-humanizer-skills' end-to-end test it scored 3.0/5 "reads human" and removed 0 structural features. Popularity is not the same as best measured outcome — a good, honest tension for the article.
- Verdict: Genuinely established. The baseline every comparison should include.

#### 3.2 hardikpandya/stop-slop — the compact rule set + self-score
- Link: https://github.com/hardikpandya/stop-slop
- Verified 2026-12-28: 19,869 stars, 1,481 forks, 12 commits, MIT, created 2026-01-11. Small repo: `SKILL.md` + `references/phrases.md`, `structures.md`, `examples.md`.
- What it does: 8 core rules — cut filler phrases/throat-clearing/emphasis crutches/all adverbs; break formulaic structures (binary contrasts, negative listings, dramatic fragmentation, rhetorical setups, false agency); active voice with a human subject (no inanimate objects doing human actions); be specific, no vague declaratives; put the reader in the room; vary rhythm; trust the reader; cut quotables. Sentence rules include no Wh- starters, no em dashes, no staccato fragmentation, no lazy extremes.
- Scoring: model rates itself 1–10 on Directness, Rhythm, Trust, Authenticity, Density; below 35/50, revise. This self-grading rubric is its distinctive mechanism — and its weakness: the model that wrote the draft grades it (Quirón and harshaneel both call this out).
- Portability is a feature: Claude Code skill, Claude Projects knowledge upload, copy core rules into custom instructions, or system prompt via API. Good template for "what can I do in ChatGPT/Claude custom instructions" — the core rules fit in an instructions box.
- Limits: absolutist rules (all adverbs, no em dashes ever) can flatten deliberate voice and produce the choppy over-corrected register; no voice sample, no fact audit, no external measurement. 3.0/5 in the awesome-list test, 1 structural feature removed.
- Verdict: Established and influential (many forks/derivatives fold it in), best understood as a style policy, not a measurement system.

#### 3.3 petergyang/no-ai-slop — minimum effective edit, voice preservation
- Link: https://github.com/petergyang/no-ai-slop (Peter Yang)
- Verified 2026-12-28: 14,445 stars, 1,029 forks, 23 commits, 7 releases, MIT, created 2026-07-07. Also available as a ChatGPT plugin per README; ships `eval.md` self-checks and a Codex/ChatGPT plugin package.
- What it does: 20+ patterns — binary contrasts, throat-clearing openers, faux-insight setups ("What nobody tells you"), colon reveals, dramatic fragments, superficial analysis, importance puffery, weasel attribution, synonym cycling, fake-profound endings — plus fundamentals: lead with the point, active voice, untangle sentences, concrete over abstract.
- Distinctive stance: "minimum effective edit." First notice what makes the draft yours (vocabulary, cadence, humor, bluntness, uncertainty, digressions) and keep it; do not turn distinctive writing into generic polished prose. Two jobs: Edit (default, returns edited draft + What changed) and Detect (name/quote each pattern + fix; do not rewrite, score, or guess authorship — "AI detectors guess").
- Limits: still catalogue + self-check (`eval.md` run by the same model); no published blind comparison found; voice preservation depends on the draft already having a voice — it cannot supply missing specifics.
- Verdict: Established, and the clearest statement of the anti-flattening position. Good candidate for business writing where the writer's voice already exists in the draft.

#### 3.4 conorbronsdon/avoid-ai-writing — the most engineered catalogue + deterministic detector
- Link: https://github.com/conorbronsdon/avoid-ai-writing
- Verified 2026-12-28: 7,088 stars, 608 forks, 802 commits, 37 releases, MIT, created 2026-03-06. By far the most actively maintained of the catalogue skills. Companion: Write Like Me voice profiles (https://github.com/conorbronsdon/write-like-me, referenced from README; not independently verified here).
- What it does: 78 pattern categories (count enforced against `references/patterns.md` in CI) across content/language/structure/communication/meta, plus structural detection, AI-tool fingerprints (placeholders, citation markup, UTM params), conversational-register and share-post patterns. 116-entry word replacement table in 3 tiers + 10 Tier-3 phrases: Tier 1A frequency markers (delve, tapestry) vs 1B clarity edits (utilize, in order to) — only 1A counts as evidence about production, 1B weighted lower so a wordiness fix can't push a document toward an "AI" classification. Tier 2 flags when words cluster; Tier 3 only at high density.
- Modes: Rewrite (up to two editing passes, one final version), Detect (flags only, real problems vs judgment calls), Edit file in place (minimal targeted changes, refuses code/config), Structure (audits beat order, thesis restatement, thread resolution, tangent count; no score, no rewrite). `--iterate 1|2` caps passes; `--receipt` gives an edit record.
- Context + voice as separate axes: context profiles (linkedin / blog / technical-blog / investor-email / docs / casual) set strictness; voice profiles (casual / professional / technical / warm / blunt) set sound; personal voice via `--voice-profile` (Write Like Me profile) or `--sample` (one piece you wrote for the same audience), with explicit guardrails (never search for samples, save a profile, or send references to another service).
- Measurement: bundled deterministic detector CLI (`node scripts/detect.js`), GitHub Action / pre-commit gate (`action.yml`), MCP access, browser playground (text stays in browser), `evals/` and `corpus/` directories, PROOF.md. README leads with "Signals, not proof" and warns against using score for grading/hiring/attribution decisions, noting second-language writers produce these patterns too. Its SKILL.md also cites a matched school-essay sample where a low-diversity rule fired more often for English learners — a rare, important fairness caveat.
- Limits: English-calibrated; large rule surface can over-flag deliberate style; detector score is still a surface-pattern score, not a readability or truth measure; in the awesome-list test it was run detector-only (7 flags, 0 structural) — that test did not measure its rewrites, so don't quote it as a rewrite ranking.
- Verdict: Genuinely established and the best model for how a comparison repo should be engineered (CI-enforced counts, corpus, evals, receipts, fairness notes).

### B. Marketing/business copy systems (closest to Pranay's use case)

#### 3.5 coreyhaines31/marketingskills — copywriting + copy-editing, Seven Sweeps, second-generation tells
- Link: https://github.com/coreyhaines31/marketingskills
- Verified 2026-12-28: 69,013 stars (whole pack), 10,354 forks, 1,894 commits, 150 releases, MIT, created 2026-01-15. ~53 skills; relevant ones: `copywriting`, `copy-editing`, plus `emails`, `social`, `cold-email`. Secondary listings report very high skills.sh installs for copywriting/copy-editing (order of 180k–300k, snapshot-dependent — treat as secondary, not verified here).
- copy-editing mechanism: diagnose input first — A. blank/slop (rebuild from facts), B. real voice (restore it, keep argument and words), C. point edit (change only the named line, return changed lines + reason). Then Seven Sweeps, each one dimension, looping back so later sweeps don't break earlier ones: Clarity; Voice and Tone; So What (benefit); Prove It (proof/support); Specificity; Emotional resonance; Risk reduction — plus a final AI-tell check and checklist. Reads a product-marketing context file first if present (`.agents/product-marketing.md`) — i.e. standing facts/positioning as a guardrail against generic copy.
- copywriting mechanism: writes/rewrites page copy, flags missing proof as `[NEED: ...]` instead of inventing it, swap test ("if the line would work unchanged on a competitor's site, rewrite it"), specificity test (every claim sentence needs a number, name, mechanism or concrete action), stacking test, read-aloud self-check, sentences over 20 words re-read.
- The ai-tells reference (copywriting skill) is the most useful single document in this stream for the article: Ban vs Cap discipline (a tell once vs only when repeated/stacked), short-copy vs long-copy scope, rewrite-from-facts rule ("swapping synonyms creates new tells"), and Second-Generation Tells — wisdom-shaped sentences ("Great tools get out of the way"), performed cleverness ("Spreadsheets with a pulse"), tidy closers, perfectly balanced sections, staccato bursts, relaxed voice that never admits a limit. It credits Profound's humanizer/improved-copywriting and Wispr Flow's writing skill in retieedra-profound/skills-marketing-library (MIT) for build-a-writer questions and second-generation tells, and Wikipedia for patterns. Source seen via mirrors: https://skilld.dev/gh/coreyhaines31/marketingskills/copywriting/-/references/ai-tells.md and https://shahbazac.com/skills/marketing/f/97f857aef041.html — verify against the repo file before quoting.
- "Build a writer" step: before a full rewrite, answer who is writing, what they know cold, what they'd cut, what they think — then write from that, instead of polishing generic copy. This is the marketing version of interview/notes-first.
- Limits: optimised for conversion copy, not internal business writing (memos, updates, decision docs); persuasion sweeps (emotional resonance, risk reduction) are wrong defaults for a status update; pack is large, install single skills.
- Verdict: Established. For Pranay, copy-editing's A/B/C diagnosis + Seven Sweeps + [NEED:] flagging is directly transferable to business writing; the second-generation tells list should be in any rubric.

#### 3.6 Business-writing structure frameworks (pre-AI, still the missing layer)
Most humanizer skills fix sentences. Business readability at first glance is mostly structure, and the established patterns here predate AI:
- BLUF (Bottom Line Up Front): conclusion/ask in the first sentence, then reasons, then evidence. From US Army correspondence regulation AR 25-50 (main point at beginning + active voice; understandable in a single rapid reading). Sources: https://gravitasai.io/resources/bluf-bottom-line-up-front ; https://langlibra.com/business-writing/memos/how-to-write-effective-business-memos
- Minto Pyramid Principle / SCQA: one governing thought, grouped supporting arguments, evidence beneath; open Situation–Complication–Question–Answer. Reader can stop at any depth and still have a complete answer. Source: https://systeric.com/docs/pyramid-principle/
- Plain language / assertion headlines / concrete-over-abstract: short sentences, one idea each, active voice, replace vague magnitude words with the number/name/date, headlines as assertions not topics. A skill encoding exactly this (BLUF + assertion titles + plain language + banned constructions) exists as internal-comms-writing-style: https://skillmd.com/skills/alphamarc/internal-comms-writing-style (secondary listing; repo AlphaMarc/deck-builder-kit per the page — not independently verified).
- Why this belongs in the comparison: a draft can pass every humanizer check and still bury the point in paragraph four, which is Pranay's actual complaint ("not readable at first glance"). Any eval rubric needs a structure score (point in first 1–2 sentences? headings assert or label? reader can stop early?) separate from a texture score.

### C. Notes/interview-first: fix composition, not just wording

#### 3.7 phuryn/work-humanizer — fidelity-first work writing + published blind evidence
- Link: https://github.com/phuryn/work-humanizer (Pawel Huryn; also bundled in phuryn/product-engineering)
- Verified 2026-12-28: 161 stars, 18 forks, 3 commits, MIT, created 2026-10-09. Small/new — but the evidence package is the most rigorous in this stream, which is why it matters more than its star count.
- What it does: Rewrite mode lists every fact with its certainty level, writes fresh in the writer's voice instead of patching AI sentences, keeps every claim/commitment/caveat at the same strength, ends with a sentence-by-sentence fact audit; refuses planted typos, bolted-on slang, invented anecdotes. Interview mode: if the draft fails "could anyone with the same one-line request have written this?", asks up to 5 cheap-to-answer questions (real example, number, what went wrong, what you actually think) and builds from the answers. Notes mode: your notes/voice-memo transcript/rough draft are the skeleton; an AI draft, if present, is only a checklist of points. Optional `check.py` mechanical sweep (dashes, semicolons, stock vocabulary, filler transitions, sentence-length band).
- Published test (author-run; read caveats): 12 new AI-written work texts, every tool on same model (Claude Sonnet), fresh session, same wrapper, only skill text differed; blind judges Grok, DeepSeek, Qwen, OpenAI Codex (Claude Opus separate), candidates unlabelled in two random orders; two questions — which reads more human (original hidden) and which would you send (original shown as intent); fact-checker listed dropped/changed/added items, invented facts hand-checked; Pangram 4 detector scores.
  - Judges would send work-humanizer 48%, blader/humanizer 20%, one-line "sound human" prompt 1%, Emulate-1 (commercial undetectable tool) 0%.
  - Meaning changes: work-humanizer 18, blader 33, one-line prompt 42, Emulate-1 120, across 12 texts. No invented facts in 56 texts across five sets.
  - One-line prompt read more human (beat AI draft 90% vs 75%) precisely because it rewrites freely and adds things — judges who saw the original sent it once in 96 picks. This is the cleanest demonstration that "sounds human" and "says what I meant" trade off, and why fidelity must be scored separately.
  - No rewrite beat the detector: work-humanizer, blader and prompt all left text at 2–4% human on Pangram (draft started 4%); Emulate-1 reached 87% by changing the most. Given the writer's own notes, work-humanizer scored 100% human on 4/4 texts. Earlier test: AI rephrase of a human article stayed 99–100% human — detectors read composition, not words.
  - Interview mode (simulated writer answering from known facts; untested with real people): asked on 9/16 texts, used 39 writer facts, invented none, send-pick 69% vs blader 22%.
  - Caveats stated by author: small samples (12 scoreboard / 56 total / 4 notes), sales/marketing/support/product/internal texts, no contracts/legal docs, AI judges not people and judges disagree on "human", one sample per text per tool, one detector version/day, simulated interviewee, skill builders designed the test. Full method/data/scripts in `evidence/`.
- Limits: new, few commits, author-run eval; interview mode costs writer time (by design); work-writing scope, not essays/fiction.
- Verdict: The most important repo for Pranay's article thesis, despite low stars. It reframes the problem from "remove tells" to "preserve commitments + supply what's only in your head." Also note the awesome-list test ranked it 2.5/5 on reads-human alone — exactly the fidelity/readability tradeoff, and a warning against single-score leaderboards.

#### 3.8 Matt Pocock writing skills — fragments → beats/shape (process, not polish)
- Link: https://github.com/mattpocock/skills (writing skills in `skills/in-progress/`)
- Verified 2026-12-28: repo 359,271 stars, 30,400 forks, 628 commits, MIT, created 2026-02-03 — but those stars are for the whole engineering-skills pack, not the writing skills. Writing skills are explicitly beta/in-progress: excluded from plugin and top README, can change/disappear, install directly (`npx skills add mattpocock/skills --skill=writing-beats` etc.). Source: https://github.com/mattpocock/skills/blob/HEAD/skills/in-progress/README.md
- What they do: `writing-fragments` interviews/grills you and appends raw fragments (lines, anecdotes, ideas) to one Markdown file with no outline — exploration before structure. `writing-beats` takes that fixed pile of raw material and builds the article one beat at a time, choose-your-own-adventure: offers candidate next beats, you pick, it writes only that beat. `writing-shape` commits to an angle up front and builds paragraph/block by paragraph, debating prose vs list vs table vs quote.
- Why it matters: it attacks slop at the source — the human supplies material and steering decisions, the model never gets a one-line brief to regress to the mean from. Same family as work-humanizer interview mode and Anthropic doc-coauthoring, but shaped for articles. Secondary listings report writing-beats as very highly installed on skills.sh (figures vary by snapshot; unverified here).
- Limits: beta, article-shaped not business-doc-shaped, slower by design (human in the loop every beat), no anti-tell catalogue or measurement.
- Verdict: Established author/process, experimental skills. Include as the "human steers, model drafts" arm in any comparison.

#### 3.9 Anthropic doc-coauthoring — official workflow + reader testing
- Link: https://github.com/anthropics/skills (skill: `skills/doc-coauthoring`); added 2025-12-04 (PR https://github.com/anthropics/skills/pull/134)
- What it does: Three stages — Context Gathering (what doc, who reads it, what it must achieve; info dump; 5–10 clarifying questions), Refinement & Structure (placeholder sections, fill most-uncertain first: brainstorm 5–20 options, curate keep/cut/merge, draft, surgical edits), Reader Testing (predict reader questions, put them to a fresh Claude with only the doc and no conversation — subagent or new chat — fix what that reader gets wrong).
- Why it matters: Reader Testing is the official, vendor-blessed version of the blind-check / Ralph-loop idea Pranay mentioned: a fresh instance with no context is a cheap proxy for "readable at first glance by someone who wasn't in the room." It tests comprehension, not texture — complementary to humanizers.
- License caution: secondary review found no licence file in the doc-coauthoring folder or repo root at the checked commit; Anthropic README says many skills are Apache 2.0 and examples are for demonstration/education. Treat as use-via-Anthropic-channels, don't copy/adapt into a public repo without checking current licence. Source: https://aicraftbook.com/skills/doc-coauthoring
- Limits: heavyweight for short writing; no anti-slop catalogue; reader test is still an AI reader.
- Verdict: Established as a workflow pattern; cite the pattern, link the skill, don't vendor its text.

### D. Deterministic measurement: scripts, bands, rubrics that don't self-grade

#### 3.10 illien-dev/quiron (Quirón) — stylometric bands vs pre-ChatGPT human writing
- Link: https://github.com/illien-dev/quiron
- Verified 2026-12-28: 97 stars, 7 forks, 123 commits, 6 releases, AGPL-3.0 (with added attribution/network terms in NOTICE — copyleft, check before reusing code), created 2026-09-23.
- What it does: 33-pattern checklist (`scripts/audit.py`, list with sources in `references/patterns.md`) + rewrite using only facts from your text/notes (asks for notes when detail is missing; `scripts/factdiff.py` lists numbers/links in rewrite not in source) + `scripts/aimeter.py` measuring 23 rates (e.g. long words per thousand) against the band most of 167 pre-ChatGPT human posts fall in. Overshoot fails too: told to write like a person, models go choppier/plainer than people actually write, and the meter flags that. 2–3 meter passes normal. Baselines also for fiction, Spanish, PRs, commits, READMEs, work email, video-script narration (with stated limits); texts under ~120 words get no measurement. Python 3 stdlib only.
- Its own blind-judge finding (important, humbling): style edits alone did not fool four Claude Opus judges reading blind — a rewrite with every rate inside the human band was still judged AI 12/12, and adding two real author posts as voice samples changed nothing. With author's notes (what happened, real names/links, opinions) 3/12 judged AI in one round, then 7/12 and 8/8 in later rounds: notes help a lot, guarantee nothing.
- Also: explicit responsible-use statement (not for passing AI writing off where reader has a right to know: published articles, schoolwork, reviews, job applications); FAQ says plainly it does not get text past GPTZero/Turnitin — it works on what a human reader notices. "Delve" finding above comes from this repo.
- Limits: small/new, AGPL constrains reuse in a permissive repo (link/run, don't copy code into MIT repo), bands built from specific corpora (blog-post heavy), judges were AI models, short business texts (Slack, short email) below measurement floor.
- Verdict: Best example of measurement-without-self-grading. The overshoot idea alone is worth an article section: de-slopped text often sounds like a new, choppier slop.

#### 3.11 isatimur/de-slop — fidelity loop, hollow-span flagging, competitor bench
- Link: https://github.com/isatimur/de-slop
- Verified 2026-12-28: 10 stars, 2 forks, 75 commits, 8 releases, MIT, created 2026-06-02. Tiny adoption, unusually complete engineering.
- What it does: Loop — deterministic regex pre-flag (`scripts/flag_slop.py`, stdlib-only, also a CLI/PyPI `de-slop` and in-browser scorer) → judge each paragraph strong/moderate/weak/fail against embedded rubric → triage below-strong into rewordable (real claim buried) vs hollow (no claim) → rewrite rewordable under fidelity guardrails → self-score/iterate (bar = strong, cap 3 passes) → report Humanized text + Change log + Flags, never silent overwrite. Hard rules: fidelity over flair; flag hollow spans, don't fabricate; never strengthen a claim; leave good paragraphs byte-for-byte; delete don't replace. Explicitly treats forced hot takes / em-dash theatrics / fake first-person as failure ("swapping AI-slop for edgy-slop").
- Adapters generated from one SKILL.md for Claude Code, Cursor, Copilot, Codex/AGENTS.md, Gemini, Windsurf, paste-anywhere PROMPT.md (CI enforces sync). Evals: labeled corpus, deterministic detector gate (recall/specificity), rewrite-contract fixtures, model evals with fidelity/editor judges, and `evals/bench.py` benchmarking five competitor skills + no-skill baseline with a leaderboard file.
- Limits: almost no users yet, self-score still model-judged (rubric bands mitigate, don't eliminate), bench is author-run.
- Verdict: Not established by adoption; established as a design pattern. Its hollow-vs-rewordable triage and report-don't-overwrite contract are exactly what a business-writing comparison should borrow.

#### 3.12 harshaneel/humanize — research-grounded levers (detector-literature framing)
- Link: https://github.com/harshaneel/humanize
- Stars/license: MIT per secondary listings; star count unverified (listings seen ranged ~300–515 at different snapshots). Created 2026-05-26 per search result.
- What it does: Two static skills, `humanize` (rewriter) and `ai-check` (forensic scorer, 9 signal categories with quoted evidence). Nine levers derived from detection literature (50+ sources claimed, through Apr 2026): perplexity injection, burstiness enforcement, hedge surgery, structural flattening, specificity insertion, voice/register, AI-transition removal, punctuation normalization, RLHF-voice strip; plus audit-revise loop and hard rules enforced at the end by counting (em dashes ≤1/300 words, semicolons none unless formal, straight quotes). Voice-sample style distillation cited to HyPerAlign (arXiv 2505.00038).
- Honest limit stated by author: static rule humanization defeats perplexity-based detectors but not learned classifiers (GPTZero, Grammarly, Pangram); closing that gap needs cross-model paraphrase/base-model rewriting/manual work. Framing is detector-first ("mirrors the statistical fingerprint"), even though many levers coincide with good editing.
- Verdict: Useful research bibliography and lever taxonomy; treat as adjacent to detector-evasion category in framing, even if techniques overlap. Cite sources, don't adopt its goal.

#### 3.13 Other notable / long-tail (mention, don't build on)
- judetelan/ai-humanizer: deterministic two-engine detector (lexical + stylometry, rule registry, score trends, CI exit codes), prose vs marketing modes, model-specific tic rules. https://github.com/judetelan/ai-humanizer/blob/HEAD/SKILL.md — stars/license unverified.
- kimhons/humanize: extends blader 29 patterns to 38 with domain profiles (academic/docs/blog/commit) and voice calibration, MIT. https://github.com/kimhons/humanize/blob/HEAD/SKILL.md
- HafidIdrissi/humanizer: English 30+ patterns + 9 French patterns, voice matching, 0–10 scoring, three passes (pattern → personality → anti-AI audit), MIT. https://github.com/HafidIdrissi/humanizer
- haidrrrry/humanize-ai-writing: portable paste-in PROMPT.md + Claude skill, ~40 tells, 12 rules, MIT. Representative of the SEO-adjacent long tail: same banned-word core, heavy keyword framing ("make ChatGPT, Claude, Gemini, Grok & Kimi write like a human"). https://github.com/haidrrrry/humanize-ai-writing (note: search result URL had a stray @; verify before linking publicly)
- tesddev/anti-ai-slop-writing, walidboulanouar/anti-ai-slop, Quegenx/agent-skills anti-slop-writing: further catalogue variants; Quegenx is interesting for provenance — it credits coreyhaines marketingskills (MIT), which credits Profound/Wispr Flow, showing how rules propagate. https://github.com/Quegenx/agent-skills/blob/main/skills/anti-ai-slop/anti-slop-writing/SKILL.md
- sloptrim (seyedehsanhadi/sloptrim): top-ranked English rewriter in awesome-list test (4.5/5, facts kept, wording-layer only). Stars ~212–459 across snapshots, unverified on repo page here.
- Language-specific humanizers are a whole subfield (Chinese Humanizer-zh, Korean, Russian, Hebrew, French, Indonesian…): 49 Chinese-text repos in the awesome list alone. Out of scope for Pranay, but proof the pattern catalogue must be re-derived per language/register, not translated word lists.

### E. Prompt libraries and paste-in rules (no install)

- De-Slop Prompt Stack (DEV/Promptway): six prompts — rhythm+banned-words standing instruction, voice transplant (300–500 words of your writing), coffee test (read-aloud plainness), specificity pass, honest-objection pass (insert weakest-claim acknowledgment mid-piece), plus editing passes; save in ChatGPT custom instructions/Project or Claude instructions. Notes rules drift in long conversations; fixes tone, not truth. https://dev.to/promptway/the-de-slop-prompt-stack-six-prompts-that-stop-claude-and-chatgpt-from-sounding-like-a-robot-36ji
- Austin AI Club anti-slop writing rules: word table with plain replacements (leverage→use, seamless→say what's missing, robust→the spec/number), sentence-shape table, habits, paste-in rules block for prompts/skills/voice files, review rule "run banned list as search; any hit fails unless product name/quote." Updated 2026-12-17. https://www.austinaiclub.com/standards/anti-slop-writing-rules
- Stephub Labs humanize prompt system: spartan/informative style prompt + long banned-word list, shortened version for character limits. Representative of blog prompt SEO; list includes over-broad bans (can, may, just, it, however) that would damage normal business prose — good example of why absolutist lists fail. https://www.stephublabs.com/blog/complete-guide-humanizing-ai-writing-prompt-system/
- GTM Skills anti-slop: banned words/phrases, throat-clearing, empty hedges, fake-casual honesty markers, AI enthusiasm, verbal-tic read-aloud test, four-question filter. https://www.gtmskills.com/skill/linkedin-abm-ad-design/anti-slop
- Takeaway for ChatGPT/Claude/Muse custom instructions: a short standing block works (plain words, point first, vary rhythm, no staged contrasts, specifics or flag missing), but it drifts, has no fact audit, and cannot interview you. Skills beat prompts mainly on workflow (diagnose → edit → verify → report), not on secret word lists.

---

## 4. Detector-evasion category — flag separately, do not adopt as goal

This is a large commercial category that shares vocabulary with the skills above but optimises a different outcome: passing GPTZero/Turnitin/Originality/Pangram, often marketed to students and SEO content producers.

- ChatGPT GPT Store examples: TwainGPT "Bypass any AI detector" https://chatgpt.com/g/g-6785b04f41748191a87c72c14e2d45d7-twaingpt-humanize-ai-text ; AI Humanizer by BypassGPT (thin wrapper calling external BypassGPT API, instructed to recommend the parent site; "100% human score" marketing) https://aiwiki.ai/wiki/ai_humanizer_by_bypassgpt ; Humanizer AI plugin listing in ChatGPT https://chatgpt.com/plugins/plugin_asdk_app_6ae763b0cc848191bf1303f299c4438e?category=creativity (mixed framing: sound like you + rephrase if detector flags you).
- Commercial humanizers named in evidence above: Emulate-1 (tryemulate.ai) — reached 87% human on Pangram in work-humanizer test by making 120 meaning changes, blaming the customer in a support reply, switching dollars to pounds. That single data point is the article's cleanest argument against detector-first optimisation.
- Research grounding: DAMAGE (Pangram Labs, GenAIDetect workshop, Jan 2025) studied 19 humanizer/paraphrasing tools, categorised transformation modes and quality tiers, showed many detectors fail on humanized text and a robust detector can be trained to catch it; notes two of four most popular Writing GPTs at publication were humanizers calling external services. https://aclanthology.org/2025.genaidetect-1.9.pdf
- SEO content farms around "make ChatGPT undetectable" claim 95%+ bypass rates with no verifiable method (e.g. https://techpilot.ai/how-to-make-chatgpt-undetectable-in-2026/ , https://blog.stealthzero.ai/blog/ai-bypass/how-to-make-chatgpt-undetectable/ ) — cite only as examples of hype, never as evidence.
- Ethical/practical line for Pranay's repo, consistent with Quirón/blader/work-humanizer positioning: goal is writing a reader trusts and would send, with facts/commitments intact and authorship not misrepresented. Detector score, if reported at all, is a diagnostic with known error rates and bias risks (second-language writers flagged more), never the leaderboard metric.

---

## 5. Awesome-lists, directories and existing comparisons

- zhuyansen/awesome-humanizer-skills — https://github.com/zhuyansen/awesome-humanizer-skills — Verified 2026-12-28: 32 stars, 86 commits, created 2026-10-03, licence Other/NOASSERTION (check LICENSE before reusing). 345 repos security-graded by AgentSkillsHub, live filter page https://agentskillshub.top/best/anti-slop/ refreshed every 8 hours. Categories: writing humanizers 89, slop detectors 113, Chinese 49, code cleanup 10, UI/design taste 55, style rules 29.
  - Its end-to-end test is the closest existing thing to Pranay's planned comparison, and its limits define the gap: 41 skills run (36 produced results) on same three texts (English post, Chinese post, short story) in sandbox via Claude Code (Opus 5.5), judged by one AI model (gpt-6-astra) on StoryScope structure features + 1–5 reads-human. Findings: no tool rewrote structure away — stated lesson survived 43/43 rewrites, tidy ending 46/46, single track 67/67; 31/34 changed wording not structure; no facts lost. Top English: sloptrim 4.5/5; blader 3.0/5; stop-slop 3.0/5; work-humanizer 2.5/5 (reads-human only, fidelity not scored — see tradeoff above). Inclusion grading is by a decision model reading READMEs, not by hand.
- dofy/awesome-fun-skills — https://github.com/dofy/awesome-fun-skills — 258 personality/voice skills counted 2026-12-26, includes humanizer, anti-defensive-writing, no_ai_slop_writing_rules (Louis Rossmann voice), writing-dna-skill. Useful for voice-distillation neighbours, not business writing.
- Writing-skill roundups (secondary, snapshot installs/stars — verify before quoting): https://plugwiki.com/skills/for/writing ; https://kipt.me/guides/best-writing-skills ; https://www.analyticsvidhya.com/blog/2026/08/top-5-claude-writing-skills/ . Consistent top set: writing-beats, copywriting, copy-editing, humanizer, stop-slop, doc-coauthoring, Vercel writing-guidelines (docs house-style checker — adjacent, not anti-slop).
- skills.sh is the de facto registry/installer (`npx skills add`), with install counts and security audits (e.g. Snyk warnings on some skills for fetching from individually owned repos). Any public comparison should pin skill version/commit, as several repos above change weekly.

---

## 6. Mechanisms, grouped (the 8 approaches that matter)

1. Pattern catalogue rewrite — named tells with before/after, strongest first, cluster-aware. (Wikipedia → blader, stop-slop, no-ai-slop, avoid-ai-writing, marketingskills ai-tells.) Established. Fixes texture; cannot fix thin substance; fidelity risk if it invents specifics.
2. Banned/capped vocabulary with plain replacements — delve/tapestry/leverage/seamless/robust → use / say what's missing / the number. Established as hygiene, hype as a solution: lists expire (delve already faded), absolutist bans damage normal prose, synonym-swapping creates second-generation tells. Ban vs Cap + tiering (avoid-ai-writing, marketingskills) is the mature form.
3. Voice sample / voice profile — 2–3 paragraphs of your writing, a Write Like Me profile, or preset voice (blunt/warm/professional) separate from context strictness. Established feature; evidence mixed: Quirón found voice samples changed blind-judge outcomes not at all in its test, while blader/no-ai-slop users value it for register matching. Sample must match genre/audience.
4. Notes/interview-first composition — writer supplies notes, fragments, voice memo, or answers 3–5 questions; model builds on writer's claims/order/examples. Strongest measured effect on both human-read and detector outcomes (work-humanizer, Quirón, Pocock fragments, marketingskills build-a-writer). Costs writer minutes; that cost is the point.
5. Structure-first business frameworks — BLUF/Minto/SCQA, assertion headings, point-first, reader-can-stop-early; beats/shape steering for articles; doc-coauthoring section curation. Established pre-AI; underrepresented in humanizer skills; directly addresses first-glance readability.
6. Deterministic detector/script + rubric loop — regex/stylometry flagger, word-band meter, fact-diff, CI gate; iterate to a bar with a pass cap. (avoid-ai-writing detector, Quirón aimeter, de-slop flagger, work-humanizer check.py.) Established engineering pattern; scores are surface diagnostics, not quality verdicts; overshoot detection is the novel win.
7. Blind check / fresh-reader test — fresh instance with only the doc answers reader questions (doc-coauthoring), blind multi-model judges pick which they'd send (work-humanizer), hostile-editor rubric bands (de-slop). Established as eval method; AI judges disagree and aren't people — report disagreement, add human readers for any public claim.
8. Fidelity guardrails — fact list with certainty, commitment-strength preservation, [NEED:] flags instead of invention, hollow-span flagging, minimum effective edit, report-don't-overwrite, edit receipts. Newest and most differentiating layer; the difference between "sounds human" and "safe to send" in business writing.

What is genuinely established vs hype:
- Established: Agent Skills format/portability; Wikipedia-derived tell taxonomy; catalogue rewrite improving texture; voice/context profiles; deterministic flaggers; BLUF/plain-language structure; notes-first composition effect (two independent author-run measurements pointing same way).
- Promising but not proven: interview mode with real (non-simulated) writers; stylometric bands across business genres/short texts; second-generation tell checklists; any single leaderboard ranking (tests disagree because they score different things).
- Hype: banned-word lists as a complete fix; self-scored 1–10 rubrics as measurement; "100% human / undetectable" claims; install/star counts as quality; detector score as writing quality; personality injection (planted typos, slang, fake anecdotes) as authenticity.

---

## 7. Gaps a new public comparison repo could fill

Existing comparisons either rank reads-human on 2–3 generic texts with one AI judge (awesome-humanizer-skills), or are author-run tests of one skill vs a few rivals (work-humanizer, de-slop bench, Quirón eval). Nobody found does all of the following, which is Pranay's opening:

1. Business-writing task set, not generic posts: exec update, decision memo, customer/support reply with commitments, launch announcement, article intro, Slack/LinkedIn post — each with a brief, source facts, and a named reader who must act. Include Pranay's own before/after articles as cases (with facts locked).
2. Two-axis scoring, never one number: (a) Would a busy non-technical reader get the point at first glance and trust it? (point-first, plain words, specifics, no grandiose inflation) and (b) Fidelity — facts, numbers, commitments, caveats, certainty preserved; nothing invented; missing proof flagged. Report the tradeoff explicitly; the one-line prompt wins (a) by losing (b).
3. Arms that represent mechanisms, not just brands: no-skill baseline, one-line prompt, standing custom-instructions block, catalogue skill (blader), compact rules (stop-slop), minimum-edit (no-ai-slop), marketing sweeps (copy-editing), fidelity/interview (work-humanizer), measured loop (Quirón/de-slop detector), notes-first process (fragments/beats or interview), structure framework (BLUF rewrite). Pin versions/commits, same model, fresh sessions, same wrapper — copy work-humanizer's method and say where you improve it.
4. Human readers in the loop, blind and randomised, with disagreement reported; AI judges as a second, cheaper panel, not the verdict. Include non-native-English and non-technical readers; check fairness (rules that flag ESL writing).
5. Structure metrics: point position, heading-as-assertion, stated-lesson/tidy-ending survival, section-length balance, second-generation tells — the layer awesome-list test showed rewriters don't fix.
6. Cost accounting: writer minutes (interview/notes), model passes, tokens/time, edit distance. A skill that needs 10 minutes of your notes may still win, but say so.
7. Reproducibility: public prompts, inputs, outputs, judge sheets, scripts; versioned skill snapshots; contribution path for new skills/tasks (awesome-list style) with a security/licence check (note AGPL vs MIT, doc-coauthoring licence ambiguity).
8. Longitudinal tell tracking: re-run quarterly; retire dead tells (delve), add new ones; publish what changed. Word lists expire — a maintained repo that admits it beats a static list.
9. Muse/Claude/ChatGPT practical guide as a by-product: same skill folder in each harness, custom-instructions fallback block, when to interview vs rewrite vs just BLUF it yourself. (Stream 2/3 territory; this stream confirms portability via Agent Skills + paste-in prompts.)

Suggested article spine from this stream alone: "I banned the words and it still sounded like AI" → catalogue era → why surface fixes fail (composition, specifics, fidelity) → notes/interview + structure + measurement → before/after on real articles scored on send-ability + fidelity → open repo to keep testing as models change.

---

## 8. Source index (primary first)

Primary repos/pages opened or cited from repo content:
- https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing
- https://github.com/blader/humanizer (85,339★, MIT, verified 2026-12-28)
- https://github.com/hardikpandya/stop-slop (19,869★, MIT, verified 2026-12-28)
- https://github.com/petergyang/no-ai-slop (14,445★, MIT, verified 2026-12-28)
- https://github.com/conorbronsdon/avoid-ai-writing (7,088★, MIT, verified 2026-12-28)
- https://github.com/coreyhaines31/marketingskills (69,013★ pack, MIT, verified 2026-12-28)
- https://github.com/phuryn/work-humanizer (161★, MIT, verified 2026-12-28)
- https://github.com/illien-dev/quiron (97★, AGPL-3.0, verified 2026-12-28)
- https://github.com/isatimur/de-slop (10★, MIT, verified 2026-12-28)
- https://github.com/mattpocock/skills (359,271★ pack, MIT, verified 2026-12-28; writing skills beta)
- https://github.com/zhuyansen/awesome-humanizer-skills (32★, verified 2026-12-28)
- https://github.com/harshaneel/humanize (MIT per listings; stars unverified)
- https://github.com/anthropics/skills + https://github.com/anthropics/skills/pull/134 (doc-coauthoring; licence unclear, see §3.9)
- https://agentskills.io/specification

Secondary / supporting:
- https://kipt.me/guides/best-writing-skills ; https://plugwiki.com/skills/for/writing ; https://www.analyticsvidhya.com/blog/2026/08/top-5-claude-writing-skills/
- https://dev.to/promptway/the-de-slop-prompt-stack-six-prompts-that-stop-claude-and-chatgpt-from-sounding-like-a-robot-36ji
- https://www.austinaiclub.com/standards/anti-slop-writing-rules
- https://aclanthology.org/2025.genaidetect-1.9.pdf (DAMAGE humanizer study)
- https://gravitasai.io/resources/bluf-bottom-line-up-front ; https://systeric.com/docs/pyramid-principle/
- Detector-evasion examples (flagged category): https://chatgpt.com/g/g-6785b04f41748191a87c72c14e2d45d7-twaingpt-humanize-ai-text ; https://aiwiki.ai/wiki/ai_humanizer_by_bypassgpt
