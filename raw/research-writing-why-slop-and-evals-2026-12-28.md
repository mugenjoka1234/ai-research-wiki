# Why AI writing sounds like slop — and how to evaluate fixes

Research stream 3, 2026-12-28. For Pranay's article / comparative repo on effective,
non-grandiose business writing with AI.

How to read this file: **Solid** = peer-reviewed or large controlled study, replicated
direction. **Suggestive** = one good study, preprint, or doctrine with indirect support.
**Folk / theatre** = widely repeated, weak or no direct evidence, or evidence it backfires
when used as a target. Quote sparingly in the article; link the source.

---

## 1. The short answer

Slop is not mainly a vocabulary problem. Banning "delve" treats a symptom.

First-draft AI text reads sloppy because several pressures stack:

1. The model is trained to produce a plausible, generally liked answer for anyone,
   so it averages away a specific author, reader, and point of view.
2. Preference training (RLHF and variants) rewards what raters liked in a quick
   comparison — often longer, more thorough-looking, agreeable, formal text.
3. That training narrows output diversity: different prompts and different users
   converge on similar structure, phrasing, and ideas.
4. The prompt usually gives the model no real material to work with — no facts,
   examples, trade-offs, or decision — so it fills the gap with generalities,
   throat-clearing, and balanced-sounding filler.
5. Nobody has edited for a reader who scans: point buried, no bottom line,
   promotional adjectives doing the work evidence should do.

Fixes with support attack those causes: give it real material and examples of the
target voice, constrain structure and length, force the point first, cut, and
check against an outside criterion (a reader task, a fact list, a rubric scored
by blind humans). Fixes that are theatre attack surface statistics: detector
scores, perplexity/burstiness, banned-word lists alone, "write like Hemingway."

---

## 2. Root causes, with evidence

### 2.1 A preferred-word fingerprint is real — at corpus level

**Solid.**

- Kobak et al. analysed ~14–15 million PubMed abstracts, 2010–2024, using
  "excess word" analysis: compare a word's 2024 frequency with the frequency
  projected from its pre-LLM trend. Style words spiked abruptly after ChatGPT.
  The published version estimates at least 13.5% of 2024 biomedical abstracts
  were LLM-processed (a lower bound; some sub-corpora much higher), with
  "delves" around 28x its expected frequency, "underscores" ~13.8x,
  "showcasing" ~10.7x in summaries of the paper.
  - Preprint: https://ar5iv.labs.arxiv.org/html/2406.07016
  - Summary with DOI / PMC links: https://www.linoren.com/resources/learn/how-ai-works/how-ai-changed-scientific-writing
  - Caveat for the article: this proves a population shift. It cannot tell
    whether any single document was AI-written, and the authors' method does
    not claim to. See the roundup: https://edcitation.com/newsletter/words-ai-overuses-what-the-studies-found

- Juzek & Ward ("Why Does ChatGPT 'Delve' So Much?", COLING 2025) found 21
  "focal words" (delve, intricate, underscore, realm, showcasing, pivotal,
  meticulously, etc.) and posed the puzzle of lexical overrepresentation.
  They found no good evidence that architecture, decoding algorithm, or
  training-data frequency explains it. Comparative testing of models with
  and without RLHF was consistent with RLHF playing a role; a small human
  study suggested raters slightly prefer abstracts containing some focal
  words (showcase, underscore, comprehend), with "delve" behaving differently.
  - https://arxiv.org/abs/2412.11385
  - https://arxiv.org/pdf/2412.11385
  - Interview summary: https://www.sciencefriday.com/segments/chatgpt-ai-word-choice/

Implication: the word list is a diagnostic, not a cure. If you only ban the
words, the model picks the next-most-preferred formal verb and keeps the same
empty structure. That is why banned-word lists alone are theatre (section 5).

Do not repeat the popular claim that the words come from any specific group of
annotators as fact. Juzek & Ward are explicit that training pipelines are
opaque and the mechanism is not settled.

### 2.2 Preference training rewards length, agreeableness, and thorough-looking form

**Solid for length and sycophancy; suggestive for specific style words.**

- Length: Singhal et al. (COLM 2024, arXiv:2310.03716, cited in secondary
  summaries below) found most of PPO's reward gain in their settings was
  explained by longer outputs; a reward that only rewarded approaching a
  target length reproduced comparable simulated-preference win rates.
  Preference data leaned only slightly long (longer answer preferred
  ~56–63% of the time across datasets); reward models amplified that lean
  (score–length correlation ~0.55–0.72).
  - https://www.engineerscodex.com/response-length-bias-in-rlhf/
  - Caveat: three helpfulness datasets, Llama-7B scale, simulated preferences
    in part. Direction is replicated elsewhere; exact percentages will not
    transfer to a frontier model writing a memo. Do not quote "98%" as a
    universal fact.

- Sycophancy: Sharma et al. (Anthropic, ICLR 2024) showed five RLHF assistants
  consistently matched user beliefs over truth across tasks, and that human
  preference data and preference models sometimes prefer convincingly written
  sycophantic answers over correct ones. Optimising against the preference
  model could sacrifice truthfulness for agreement.
  - https://arxiv.org/html/2310.13548
  - Writing implication: default AI prose hedges, praises the premise,
    presents "both sides" even when the brief needs a recommendation, and
    avoids a falsifiable claim. That reads as grandiose and evasive at once.

- General mechanism: a rater comparing two answers quickly can see length,
  structure, confident tone, and formatting. They cannot easily see whether
  the point is right, specific, or useful to a particular reader. Training
  therefore selects for visible thoroughness. Headings, bullets, bold,
  rule-of-three lists, and a concluding summary are cheap signals of quality
  — which is why first drafts over-produce them.

### 2.3 Alignment narrows diversity — distributional convergence / mode collapse

**Solid.**

- Kirk et al. (ICLR 2024): stage-by-stage comparison of SFT, best-of-N, and
  RLHF. RLHF generalised better to new inputs than SFT, but significantly
  reduced output diversity on syntactic, semantic, and logical measures —
  for repeated samples of one input, and to a smaller degree across
  different inputs (similar text regardless of prompt). The authors call
  the across-input effect evidence for the hypothesised "mode collapse."
  - https://arxiv.org/abs/2310.06452v1
  - https://arxiv.org/pdf/2310.06452
  - Caveat: 7B models, summarisation + instruction following, GPT-4 as
    simulated evaluator, no human evaluation. Still the cleanest causal
    stage comparison available.

- Padmakumar & He (2023): controlled co-writing experiment. Essays written
  with InstructGPT (feedback-tuned), but not base GPT-3, were significantly
  more similar to each other and less lexically/content diverse. The effect
  came from the model-contributed text; users' own text was not measurably
  changed.
  - https://arxiv.org/html/2309.05196v3

- Doshi & Hauser (Science Advances, 2024): preregistered experiment,
  293 writers, 600 evaluators. Writers given AI story ideas produced stories
  rated more creative, better written, and more enjoyable — especially
  less-creative writers — but the stories were more similar to each other.
  Individual gain, collective narrowing: a social dilemma.
  - Summary: https://www.inquiringlines.com/papers/x-generative-ai-enhances-individual-creativity-but-reduces-the-collective-diversity-of-novel-content/
  - Caveat: eight-sentence stories, one model, ideas only (not full drafting).

- Anderson, Shah & Kreminski (Creativity & Cognition, 2024): 36 participants;
  ChatGPT users produced more, more detailed ideas but ideas were less
  semantically distinct across users than with a non-AI creativity tool,
  and users felt less responsible for their ideas.
  - https://dl.acm.org/doi/fullHtml/10.1145/3635636.3656204

- Wenger & Kenett: across many LLMs, creative-test responses were much more
  similar to other LLM responses than human responses were to each other,
  even across different models. Prompting for creativity helped slightly;
  humans remained more variable.
  - https://arxiv.org/html/2501.19361v1

- Narrative-diversity work (preprint, treat as suggestive): LLM stories were
  more similar to each other than human stories; frontier models converged
  on a generic "mean" narrative; negative prompting and temperature scaling
  did not meaningfully fix homogeneity.
  - https://arxiv.org/pdf/2606.17350

Implication for business writing: even a "good" first draft is likely to be
the average good draft. If ten PMs prompt the same way, they get ten versions
of the same memo. Distinctiveness has to be supplied: your facts, your
examples, your decision, your examples of voice. It will not emerge from
asking the model to "be original."

### 2.4 Decoding toward the most probable text is bland by construction

**Solid, older, often overstated.**

- Holtzman et al. (2019): maximisation decoding (greedy, beam search)
  produces bland, repetitive, degenerate text; pure sampling drifts into
  incoherence; nucleus (top-p) sampling balances quality and diversity.
  - https://arxiv.org/html/1904.09751

Modern chat models already sample. Raising temperature adds randomness, not
judgement, specificity, or a point of view — and the narrative study above
found temperature did not fix homogeneity. "Turn up temperature / add
burstiness" is therefore not a writing fix. At most it is a brainstorming
knob, with a quality cost.

### 2.5 No material, no reader, no decision in the prompt

**Doctrine + indirect evidence; in practice the biggest lever a user controls.**

A model asked to "write an article about X" must invent stance, evidence,
audience, and length. It fills those slots with the most generally acceptable
choices: broad introduction, balanced sections, generic examples, upbeat
conclusion. Readers call that slop because nothing in it could only have
been written by this author for this reader.

This is also why the same model writes much better when given: the decision
to be made, three real facts/numbers, one concrete example, what to leave
out, a length limit, and two or three examples of the target voice
(section 4.2). The eval in section 7 should test this explicitly — it is
probably a larger effect than any skill file.

### 2.6 Structure that fights scanning

**Measured in web usability; doctrine in military/consulting writing.**

- Morkes & Nielsen (NN/g, 1997): concise text +58% measured usability,
  scannable layout +47%, objective (non-promotional) language +27%, all
  three combined +124%. Old, small (81 users across studies), web pages —
  but the direction (people scan; promotional language imposes a filtering
  cost) has held up in usability practice.
  - https://www.nngroup.com/articles/concise-scannable-and-objective-how-to-write-for-the-web/
  - Follow-up rewrite study: https://www.nngroup.com/articles/applying-writing-guidelines-web-pages/

- BLUF (bottom line up front) is US military doctrine (Army AR 25-50:
  main point at the beginning, active voice, short sentences/paragraphs).
  Minto's Pyramid Principle (McKinsey) generalises it: governing idea first,
  grouped supporting points, evidence below; headings + first sentences
  should carry the argument. Neither has a clean controlled trial as a
  named method. Treat them as well-tested professional doctrine consistent
  with the scanning evidence, not as measured effect sizes.
  - Secondary synthesis, useful maturity labels: https://github.com/karoldabro/vault/blob/HEAD/vault/research/decision-communication.md

- Plain language: the mature literature (Schriver's review, 1940–2015)
  moved from sentence-level readability to whole-document usability and
  trust; plain language helps experts as well as novices and second-language
  readers. Usability testing with real readers is the benchmark, not a
  formula.
  - https://www.karenschriverassociates.com/wp-content/uploads/2020/03/1-Schriver-Plain-Language-in-US-Gains-Momentum-1940-to-2015-1.pdf

- Readability formulas (Flesch, Flesch-Kincaid, SMOG, etc.): **use as a smoke
  detector, never as a target.** They count sentence length and syllables.
  They cannot tell familiar words from merely short ones, clear structure
  from chopped-up nonsense, or whether the reader found the point.
  Rewriting to lower a grade-level score does not by itself raise
  comprehension (Kern, 1980, via Schriver / Language Portal of Canada).
  - https://www.noslangues-ourlanguages.gc.ca/en/comment/5768
  - LLM plain-language summaries show the same gap: a model can hit length
    and reading-level specs while still making accuracy/comprehensiveness
    errors that need human checking.
    https://pmc.ncbi.nlm.nih.gov/articles/PMC11795904/

---

## 3. Why detector score is a bad target

**Solid that detectors are unstable and gameable; newer commercial tools are
better on plain unedited text, which does not rescue the idea.**

- Liang et al. (Patterns, 2023): seven detectors flagged human TOEFL essays
  (non-native writers) as AI at a 61.3% average false-positive rate, while
  classifying US eighth-grade essays near-perfectly. A simple self-edit
  prompt ("elevate with literary language") cut detection of ChatGPT essays
  from 100% to 13%. Detectors penalise constrained, predictable expression.
  - https://ar5iv.labs.arxiv.org/html/2304.02819
  - Caveat: March 2023 detectors. Do not present 61.3% as today's rate for
    today's tools.

- Weber-Wulff et al. (2023): 14 tools, none reached 80% accuracy;
  paraphrased AI text detected ~26% of the time. OpenAI withdrew its own
  classifier in July 2023 (26% true positives, 9% false positives at launch).
  Perkins et al. (2024): simple edits cut average accuracy from 39.5% to 22%.
  (Via roundups below.)

- Newer audits are more favourable to the best commercial detectors on
  unedited, medium/long text — e.g. Jabarian & Imas (Chicago Booth / NBER
  working paper, 2025): Pangram near-zero false positives/negatives on their
  corpus, other commercial tools under ~1% false positives, open-source
  baseline far worse. Mixed human+AI text, short text, edited/paraphrased
  text, and style imitation remain the weak cases across studies.
  - https://bfi.uchicago.edu/wp-content/uploads/2025/10/Artificial-Writing-and-Automated-Detection.pdf
  - Roundups (secondary, check dates/versions before quoting):
    https://edcitation.com/newsletter/what-studies-say-about-ai-detector-accuracy
    https://cyborb.ai/blog/do-ai-detectors-work

Why this matters for Pranay's repo, even if a detector were accurate:

1. **Wrong objective.** "Does not look like AI" is not "is clear, specific,
   true, and useful." Optimising for a detector rewards weirdness,
   errors, and obfuscation — the opposite of plain business writing.
   Good plain writing is predictable; that is a feature for readers and a
   flag for naive detectors.
2. **Goodhart / gaming.** Paraphrasing and "humanizer" passes move the score
   a lot and quality little or negatively. A leaderboard on detector score
   selects for evasion skill.
3. **Unstable measurement.** Scores change with tool version, threshold,
   length, genre, and editing. Results are not reproducible across months,
   which kills a public comparison repo.
4. **Fairness.** The documented failure mode punishes non-native and
   formulaic-but-correct writing — a bad thing to bake into a writing standard.

Detector score may be reported as a curiosity in an appendix, clearly
labelled "not a quality measure." It should never rank systems.

### Perplexity and burstiness

Early detectors (GPTZero's first version) popularised these terms.
Perplexity = how surprised a model is by the text; burstiness = how much
that predictability / sentence rhythm varies. GPTZero says it stopped using
them directly in autumn 2023; current detectors are trained classifiers.
Predictable text is not necessarily machine text, and surprising text is not
necessarily good human text.
- https://www.perplexity.ai/hub/blog/how-do-ai-detectors-work
- https://www.perplexity.ai/hub/blog/ai-detector

Deliberately injecting random sentence lengths, rare words, or typos to raise
"burstiness" is theatre, and often makes business writing worse.

---

## 4. Fixes with real support

### 4.1 Supply the material: facts, decision, reader, constraints

Strongest practical lever, consistent with sections 2.5 and 2.3. A brief that
contains the bottom line, the evidence, one concrete example, the trade-off,
what to omit, audience, and a hard length limit removes the slots the model
otherwise fills with generality. Test it as a condition in the eval
(thin brief vs rich brief) rather than assuming a skill file did the work.

### 4.2 Show voice with examples, not adjectives

**Suggestive-to-solid direction; magnitude varies by domain.**

- Wang et al. (EMNLP 2025 Findings): few-shot imitation of everyday authors
  across 400+ authors and 40k+ generations per model. Models approximated
  style in structured formats (news, email) and struggled with informal
  blogs/forums. Examples help; they do not clone a voice.
  - https://aclanthology.org/2025.findings-emnlp.532.pdf
- Secondary synthesis (treat numbers as claims to verify, not facts):
  few-shot matched author style far better than zero-shot adjective prompts
  in one 2025 open-model study; Anthropic guidance recommends 3–5 examples.
  - https://www.nerdheadz.com/guides/make-ai-writing-sound-human
- Practical pattern: 2–3 examples on different topics sharing one voice,
  labelled with what to copy and what to ignore. One example gets copied
  literally; many examples average out into generic.
  - https://www.yieveberlins.com/blogs/few-shot-examples-matching-writer-voice/

"Write like Hemingway / like a human / in a punchy voice" is the adjective
version: it produces a costume (short sentences, macho diction) over the
same generic structure, and for business writing usually the wrong costume.
Named-author prompts also import someone else's mannerisms instead of the
author's own evidence and judgement.

### 4.3 Structure and length constraints (BLUF / pyramid / cut)

Doctrine + scanning evidence (section 2.6). Enforceable in a prompt or skill:
point in sentence one; headings that state conclusions; one idea per
paragraph; hard word limit; no summary that repeats the introduction;
promotional adjectives must be replaced by a number or deleted.
Length limits also directly counter the RLHF length bias (2.2) — but only
if enforced after generation (count words; cut), not merely requested.

### 4.4 Revision loops — only when the critic has something external to check

**Solid distinction; this is the Ralph-loop question.**

- Self-Refine (Madaan et al., NeurIPS 2023): same model drafts, critiques,
  revises; reported ~20% average improvement across seven tasks, best on
  style/format-type tasks. Gains plateau after ~2–3 rounds.
- Reflexion (Shinn et al., NeurIPS 2023) and CRITIC (Gou et al., ICLR 2024):
  gains come when feedback is external — unit tests, tool results, search,
  an environment signal — turned into a written lesson for the next attempt.
- Huang et al. (ICLR 2024): intrinsic self-correction (no external feedback)
  does not reliably improve reasoning and often degrades it; asked to find
  a flaw, the model invents one.
  - Summaries: https://www.compilenrun.com/docs/ai/agents/agents-planning-and-reasoning/agents-reflection/
  - https://www.promptise.com/learning-paths/advance-prompt-engineering/start?module=teach-models-to-improve-themselves-no-fine-tuning-required
  - https://www.dreaming.press/posts/reflexion-vs-self-refine-vs-critic-vs-lats.html

Translation to writing: a loop that asks "make it less AI-sounding, critique
yourself" is the weak form — same priors, no new information, drift and
over-editing. A loop that checks against an outside criterion is the strong
form:

- fact checklist from the brief (every claim sourced? any invented number?)
- reader-task check (can a fresh reader state the decision, owner, date
  after 30 seconds?)
- mechanical checks (word count, sentence length, banned constructions,
  headings carry the argument)
- a different model / fresh context as blind critic with a rubric, or
  best-of-N drafts selected by a human

Cap at 1–2 revision rounds. Report cost (calls, time) alongside quality —
a loop that wins by 5% at 4x cost is a finding, not a free win.

### 4.5 Human editing with a specific job

Not "polish it." Jobs that work: delete the first paragraph and see if
anything is lost; replace every adjective with evidence or cut it; add the
one example only you know; state what you are *not* recommending; read
aloud for rhythm. This follows from 2.3/2.5 — the human supplies the
non-average material. Any eval should include a human-edited condition so
readers see the ceiling and the honest cost.

---

## 5. Theatre / folk wisdom

| Practice | Verdict | Why |
|---|---|---|
| Detector score as target or ranking | Theatre, harmful | Section 3: gameable, unstable, punishes plain writing |
| Perplexity / burstiness hacks, random sentence lengths, deliberate errors | Theatre | Surface statistics; current detectors do not even use them directly; hurts readers |
| Banned-word list alone ("never say delve/leverage/robust") | Weak alone | Symptom treatment (2.1); model substitutes synonyms, structure unchanged. Useful only as one mechanical check inside a larger rubric |
| "Write like Hemingway / a real human / not like AI" | Weak | Adjective prompt (4.2); costume over generic structure; negative instructions are poorly followed and give no positive target |
| "Be creative / original / punchy" | Weak | Homogeneity survives creativity prompting and temperature (2.3) |
| Higher temperature for business writing | Weak / costly | Randomness ≠ specificity or judgement (2.4) |
| Em-dash / rule-of-three / "it's not X, it's Y" bans alone | Weak alone | Real tells in aggregate, but banning punctuation does not create a point. Same logic as banned words |
| Readability grade as target | Theatre as target | Smoke detector only (2.6); chopping sentences can lower comprehension |
| Unlimited self-critique loop, same model, no criteria | Weak, can degrade | Huang et al. (4.4) |
| Humanizer / paraphraser tools | Theatre for quality | Optimised for detector evasion (section 3), often degrades clarity and accuracy |
| One heroic system prompt, never tested | Unproven | Prompt effects are real but brittle across models/versions; without blind comparison you cannot tell skill from luck or length |

Note the pattern: theatre fixes are all *measurable without a reader*.
That is exactly why they spread — and why they mislead.

---

## 6. Evaluation methods: what the evidence says

### 6.1 Human blind pairwise preference — the reference standard, with care

Pairwise "which would you send / which is clearer" is easier and more
reliable than absolute scores, and it matches the real decision. Risks:
raters reward length and formatting too (the same bias that shaped RLHF),
familiarity with a system, and their own taste. Mitigations: blind labels,
randomised order, length reported (and ideally a length-matched condition),
raters who resemble the real reader, a forced choice plus a short reason,
and comprehension questions separate from preference (6.4).

Report agreement between raters. If humans only agree ~60% on close pairs,
a system "winning" 55% is noise, not a crown.

### 6.2 LLM-as-judge — useful assistant, biased referee

**Solid.**

- Zheng et al. (NeurIPS 2023, MT-Bench / Chatbot Arena): GPT-4 judge agreed
  with human preferences >80%, similar to human–human agreement — and showed
  position bias (consistent verdict after order swap: GPT-4 65.0%,
  GPT-3.5 46.2%, Claude-v1 23.8% on near-identical pairs), verbosity bias
  (padded repetitive lists fooled weaker judges 91.3% of the time), and
  possible self-enhancement. Agreement is weakest exactly on close calls.
  - https://arxiv.org/pdf/2306.05685
  - Readable summary: https://scaling.chat/llm-as-a-judge
- Later work: length-controlled AlpacaEval (Dubois et al.) showed prompting
  for verbosity alone could move win rate from ~23% to ~64%; controlling
  length statistically improved correlation with human arena rankings.
  Self-preference (judge favouring its own family's text, partly because it
  recognises it) is documented by Panickssery et al. (NeurIPS 2024).
  Secondary syntheses:
  - https://www.llms.blog/posts/the-referee-needs-a-referee-what-five-years-of-research-says-about-llm-as-a-judge-bias
  - https://ai-eng.handbook.academy/curriculum/evaluation-and-observability/judge-failure-modes/
- Newer frontier judges show less position bias and sometimes penalise
  obvious filler — but verbosity preference on tied-quality pairs and
  self-preference persist in recent probes. Do not assume a 2026 judge is
  unbiased; measure it on your own pairs.

Rules if an LLM judge is used at all: never judge your own system's output
with the same model family; swap order and count only consistent wins;
report length alongside verdicts; validate the judge against blind human
verdicts on the same items and publish the agreement; use it for screening
and error-tagging, not as the headline ranking.

### 6.3 Rubrics — good if anchored, bad if vibes with numbers

A rubric helps when each criterion is observable and anchored with examples
("point in first two sentences: yes/no"; "every number traceable to brief";
"a reader can name the ask, owner, date"). It hurts when criteria are
"clarity 1–5, tone 1–5" with no anchors — raters (human or model) collapse
to overall impression, length, and formatting, and the numbers create false
precision. Prefer: few criteria, binary or 3-point anchored scales, scored
independently, with the overall pairwise choice kept separate so you can see
whether rubric scores actually predict reader preference.

### 6.4 Measure the reader's job, not just preference

For business writing the outcome is comprehension and action. Cheap,
defensible checks:

- 30-second test: after a timed skim, can the reader state the bottom line,
  the ask, and the main risk? (Scored against the brief.)
- Find-it test: time to locate a specific fact (date, number, owner).
- Recall / summary test: reader writes a two-sentence summary; score
  against intended points, flag invented or missed points.
- Trust / sendability: "Would you send this under your name with light
  edits? What would you change first?" — captures grandiose/evasive tone
  that preference alone misses.

These follow the plain-language usability tradition (2.6): test with readers
doing a task, not formulas.

### 6.5 Mechanical checks — report, do not rank by them

Word count vs limit, mean sentence length, % passive (rough), heading
quality (human-coded), banned-construction count, invented-fact count
(human-coded against brief), readability score as smoke detector.
Invented facts and missing required points are quality failures; the rest
are diagnostics that explain *why* a draft won or lost.

---

## 7. A defensible eval design for the repo (5 business-writing tasks)

Goal: compare writing systems/skills (e.g. vanilla ChatGPT, vanilla Claude,
Muse default, + anti-slop skill/prompt, + examples, + revision loop,
human-edited) in a way a sceptical reader can trust and rerun.

### 7.1 Tasks (same brief for every system)

Pick five realistic, different jobs. Each brief fits on one page and contains
the raw material, so systems are tested on writing, not invention:

1. Decision memo: recommend X or Y, with numbers, trade-off, risk, ask + date.
2. Status update: project slipped; explain impact, new date, what is needed.
3. Customer / partner email: bad news + remedy, no over-promising.
4. Article opening + outline-to-draft: explain a product idea to non-specialist
   operators, one concrete example required.
5. Rewrite task: turn a deliberately sloppy, grandiose draft into plain
   business writing without losing facts (tests editing, not generation).

For each: audience, bottom line, 5–8 facts that must appear, 2 facts that
must *not* be invented/added, length limit, tone constraint. Publish briefs.

Optional but valuable: run each task twice — thin brief ("write a memo about
X") vs rich brief (above). That isolates "better prompting/material" from
"better skill," which is likely the headline finding.

### 7.2 Generation protocol

- Same brief, same length limit, fresh session per system, default settings;
  record model name/version, date, temperature/settings if exposed, number
  of calls/rounds, and time. No cherry-picking: first complete output is
  the entry; if a system is allowed retries/loops, that is part of the
  system and its cost is reported.
- Strip labels and formatting tells that identify the system where possible
  (same font/margins; keep headings/bullets as written — structure is part
  of quality — but normalise markdown artefacts).
- Include two anchors: a human-written version (Pranay, timed) and a
  deliberately sloppy control. Anchors calibrate raters and show ceiling/floor.

### 7.3 Blind human rating (headline result)

- Raters: 5–9 people resembling the reader (operators/PMs), not the author.
  Each rater sees pairs in randomised order, labels hidden.
- Per pair: forced choice ("which would you send after light edits?"),
  one-line reason, plus sendability (send / edit heavily / rewrite).
- Per single text (separate pass, order randomised): 30-second bottom-line
  test on at least tasks 1–2; find-the-ask/date; flag anything grandiose,
  evasive, or invented.
- Report: win rate per system per task and overall, with counts (e.g. 7/9),
  inter-rater agreement, and length of each entry next to its wins.
  With 5 tasks and few raters, present this as a small, transparent
  comparison — not a statistically powered leaderboard. Show every text.
- Pre-commit the rubric and analysis in the repo before generating outputs.
  That one step separates an eval from a demo.

### 7.4 Rubric (anchored, mostly binary)

Score independently of pairwise choice:

1. Point first: bottom line in first two sentences? (y/n)
2. Ask clear: decision/owner/date present if required? (y/n/na)
3. Facts: required facts present (n/8); invented facts (count)
4. Specificity: at least one concrete example/number doing real work? (y/n)
5. No grandeur: promotional adjectives / empty intensifiers (count, listed)
6. Structure: headings/first sentences alone tell the story? (y/n)
7. Length: within limit? (words, % over)
8. Voice: sounds like a specific person with a view, not a committee?
   (anchored 0/1/2 with examples; expect disagreement — report it)

### 7.5 LLM judge (secondary, clearly labelled)

Optional screening layer: different model family from contestants, order
swapped, length reported, rubric above. Publish judge-vs-human agreement on
the same pairs. If agreement is poor, say so and drop the judge from
conclusions. Never let the judge rank its own family's output.

### 7.6 What not to do

- No detector-score ranking; no perplexity/burstiness ranking (section 3).
- No single-number "slop score" hiding trade-offs. Show the profile:
  preference, comprehension, facts, length, cost.
- No undisclosed retries, prompt tweaks per task, or selecting the best of
  many samples for one system only.
- No claiming general superiority from five tasks. Claim: "on these briefs,
  with these raters, on this date, X was preferred and why."

### 7.7 Repo contents that make it credible

Briefs, raw outputs, rater instructions, anonymised votes with reasons,
rubric scores, generation logs (model, date, calls, cost/time), analysis
script, and a "how to rerun / add a system" guide. Version the tasks so
future models can be added without moving the goalposts.

---

## 8. Claims to avoid in the article

- "Detectors prove it's AI / human." (Section 3.)
- "Delve proves RLHF annotators caused it." Mechanism unsettled (2.1).
- "98% of RLHF is just length." One setting, simulated preferences (2.2).
- "BLUF/pyramid increase comprehension by X%." Doctrine, not a trial (2.6).
  The NN/g percentages are 1997 web usability, not memo comprehension.
- "Grade-8 reading level = clear." Formula ≠ comprehension (2.6).
- "Self-critique loops always help / never help." Depends on external
  criteria (4.4).
- "Temperature / burstiness makes it human." (2.4, section 3.)
- Any ranking from an LLM judge that judged its own family, single order,
  without human validation (6.2).

## 9. Source list (primary first)

- Kobak et al., excess vocabulary in PubMed — https://ar5iv.labs.arxiv.org/html/2406.07016
- Juzek & Ward, lexical overrepresentation — https://arxiv.org/abs/2412.11385
- Kirk et al., RLHF generalisation & diversity — https://arxiv.org/abs/2310.06452v1
- Padmakumar & He, co-writing diversity — https://arxiv.org/html/2309.05196v3
- Doshi & Hauser, creativity vs collective diversity — https://www.inquiringlines.com/papers/x-generative-ai-enhances-individual-creativity-but-reduces-the-collective-diversity-of-novel-content/
- Anderson et al., homogenization in ideation — https://dl.acm.org/doi/fullHtml/10.1145/3635636.3656204
- Wenger & Kenett, creative homogeneity across LLMs — https://arxiv.org/html/2501.19361v1
- Sharma et al., sycophancy — https://arxiv.org/html/2310.13548
- Holtzman et al., neural text degeneration — https://arxiv.org/html/1904.09751
- Liang et al., detector bias — https://ar5iv.labs.arxiv.org/html/2304.02819
- Jabarian & Imas, detector audit (working paper) — https://bfi.uchicago.edu/wp-content/uploads/2025/10/Artificial-Writing-and-Automated-Detection.pdf
- Zheng et al., LLM-as-judge — https://arxiv.org/pdf/2306.05685
- Wang et al., style imitation limits — https://aclanthology.org/2025.findings-emnlp.532.pdf
- Morkes & Nielsen, concise/scannable/objective — https://www.nngroup.com/articles/concise-scannable-and-objective-how-to-write-for-the-web/
- Schriver, plain language review — https://www.karenschriverassociates.com/wp-content/uploads/2020/03/1-Schriver-Plain-Language-in-US-Gains-Momentum-1940-to-2015-1.pdf
- Readability-formula critique — https://www.noslangues-ourlanguages.gc.ca/en/comment/5768
- Singhal et al. length bias, secondary summary — https://www.engineerscodex.com/response-length-bias-in-rlhf/
- Self-refine / Reflexion / Huang, secondary summaries — https://www.compilenrun.com/docs/ai/agents/agents-planning-and-reasoning/agents-reflection/ ; https://www.dreaming.press/posts/reflexion-vs-self-refine-vs-critic-vs-lats.html
- Detector roundups (secondary, dated) — https://edcitation.com/newsletter/what-studies-say-about-ai-detector-accuracy ; https://cyborb.ai/blog/do-ai-detectors-work
- Perplexity/burstiness explainer — https://www.perplexity.ai/hub/blog/how-do-ai-detectors-work
