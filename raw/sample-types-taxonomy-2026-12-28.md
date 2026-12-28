# Which front ends are we even comparing? — sample types

"Front-end design" is not one thing, and a comparison built on one kind of
page quietly over-claims. A dashboard that looks generic and a product page
that looks generic are failing at different jobs, for different reasons, and
the fix is not the same. So before rendering anything in six eras, name the
types — and pick samples that between them cover the argument.

## The five types worth comparing

### 1. Decision dashboard / report
A working surface: numbers, state, exceptions, and one decision that matters
(a morning briefing, an ops console, a finance report).

- **What "good" means:** the verdict is findable in five seconds, risk sits
  next to the action it motivates, numbers carry provenance and freshness,
  and recovery (undo, edit) is obvious. Beauty here is mostly *hierarchy and
  restraint* — density that stays calm.
- **What the AI default does to it:** dresses a stock problem like a
  marketing page. Gradient hero, sparkle "smart insight", three identical
  cards, emoji icons. Real numbers start to feel invented because the chrome
  around them is.
- **Measure:** time-to-verdict, task completion (find, decide, recover),
  trust calibration — does the viewer believe the numbers, and should they?

### 2. Product story / marketing page
A persuasion surface: one product, a scroll of claims, desire built section
by section (Apple's product pages are the reference most people carry in
their heads — for structure and motion discipline, not to copy brand, copy
or imagery).

- **What "good" means:** one idea per screen, the product itself is the
  visual, type does the talking, motion explains rather than decorates, and
  the buy decision is never more than a scroll away. Beauty here is
  *conviction* — big type, real product visuals, white space spent on
  purpose.
- **What the AI default does to it:** this is the default's home turf, which
  is exactly the problem. Pill badge, centred hero, gradient headline word,
  three feature cards, logo row, pricing with the middle tier lit. It looks
  like every launch page of the last three years, so it persuades like one:
  not at all.
- **Measure:** five-second recall (what is it, what does it cost, why this
  one), scroll depth to the decision, whether any single section is
  memorable a day later, configure/buy completion.

### 3. Transactional / commerce flow
Checkout, booking, onboarding, settings — forms with consequences.

- **What "good" means:** the next step is obvious, errors are recoverable
  and specific, totals never surprise, and trust signals are real (actual
  policies, actual prices) rather than badges.
- **What the AI default does to it:** cards inside cards, chat where a form
  belonged, invented reassurance copy, and happy-path-only states — the
  error and empty states are where generated flows fall apart.
- **Measure:** completion rate, error recovery, time on task, abandonment
  points. Look matters less here than the craft floor.

### 4. Editorial / content
Articles, docs, changelogs, a personal site. Reading is the job.

- **What "good" means:** a type system with a voice, measure and leading
  that respect long reads, hierarchy that survives skimming, and a look that
  could only belong to this author or publication.
- **What the AI default does to it:** one sans doing every job, mono
  eyebrows over every heading, numbered markers on things that aren't steps —
  or the over-correction, cream and serif and terracotta, which is the same
  default wearing different clothes.
- **Measure:** reading completion, skim accuracy (can a scanner state the
  argument), recall of voice — would a reader recognise the next piece?

### 5. Conversational / agent surface
Chat, canvases, approval surfaces, generative UI — where an agent composes
some or all of what you see.

- **What "good" means:** chat earns its place or isn't there; state is
  visible (searching → reading → writing, not just tokens); approvals show
  what, why and how to undo; output is editable where it lives.
- **What the AI default does to it:** a chat box bolted onto a product that
  needed a table, sparkle icons marking nothing, and a generic component
  catalog producing generic UI through any protocol.
- **Measure:** the Fit dimensions of the [rubric](rubric.md) — surface match,
  control model, provenance, editability, streaming legibility.

## The two-sample core

This repo compares with two locked samples, not one:

- **Dashboard** — [era gallery](../examples/era-gallery/SAMPLE-STATEMENT.md):
  Devon's morning briefing, one approve/edit/reject decision.
- **Product story** — [product story](../examples/product-story/SAMPLE-STATEMENT.md):
  a fictional pair of earbuds, three features with real numbers, one
  configure-and-buy decision.

Why these two: the dashboard tests **fit, trust and state** — can a person
act correctly under time pressure? The product story tests **look, desire
and motion** — can a page make someone want a specific thing? The AI default
fails them in opposite directions: it over-decorates the dashboard and
under-differentiates the product page. A claim that survives both samples
("undirected generation converges; direction is the fix") is a claim about
the mechanism. A claim from one sample alone is a claim about that page.

The other three types are deliberately not core samples yet. Transactional
flows and editorial pages are where the craft-floor and type-voice dimensions
bite hardest, and the conversational surface is Axis B (control models)
rather than Axis A (eras) — see the two-axis note in the dashboard statement.
They join when a claim needs them, not to make the matrix look complete.

## A note on the Apple reference

Apple.com is the right reference for *how a product story is structured* —
one claim per viewport, product as hero visual, motion tied to scroll
position, specs demoted to a table at the end. It is not a template to
clone: brand, copy, photography and trade dress stay Apple's. Our product
story uses an invented product, invented numbers and CSS-drawn visuals, so
what's being compared is structure and design language, not production
budget. That asymmetry is itself worth stating in the article: part of why
Apple pages look the way they do is photography and hardware renders no
prompt can conjure, and pretending otherwise would be its own kind of slop.
