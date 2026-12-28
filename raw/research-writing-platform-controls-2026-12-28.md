# Platform controls for writing style — research notes
Date checked: 2026-12-28. Official docs/help preferred; third-party claims flagged as such.

## The one-sentence pattern
Every major platform converged on the same stack in 2025–2026:
1. **A preset** for general tone (one click, coarse).
2. **Standing instructions** you write once (audience, banned phrases, format).
3. **A scoped workspace** (Project / Gem / GPT) holding instructions + example files for one kind of work.
4. **A reusable skill** (SKILL.md) — a procedure with examples and a checklist, loaded only when relevant. This is the newest layer and the one replacing older "styles" features.
None of these is fine-tuning. All are instructions the model reads; all can drift in long outputs (see Limits).

---

## Anthropic Claude

### Instructions for Claude (account-wide)
- Control: Settings-level standing instructions. Anthropic's help page (updated 2026-12-12) lists exactly three personalization tools: Instructions for Claude, Project instructions, Skills. Notably, **Styles are no longer listed**.
- Put in it: who you are, audience, default length/format, phrases to avoid. Short and always-true rules only.
- Persists: yes, applied to all conversations until edited.
- Limit: one global voice; conflicts with task-specific needs; no examples mechanism described.
- Source: https://support.claude.com/en/articles/10185728-use-claude-s-personalization-features

### Styles (historical, Nov 2024 → reportedly moved to Skills in 2026)
- Launched Nov 26, 2024 (per third-party summaries of Anthropic's announcement): presets Normal / Concise / Formal / Explanatory, plus custom styles built by uploading/pasting your own writing (PDF/DOC/TXT); Claude analyzed samples and generated editable style instructions; or "describe style instead" with manual instructions. Picked per chat, applied to new messages/edits/retries.
- Status Dec 2026: official personalization page no longer mentions Styles. A third-party guide (checked Nov 26, 2026) reports chat Styles were retired in 2026, custom styles migrated to Customize > Skills (off by default), and the old help page 404s. **Treat migration details as reported, not officially verified here.** Claude Code reportedly still has "output styles" (/output-style).
- Lesson for the article: even Anthropic's most direct "write like me from samples" feature was folded into skills — samples + instructions as a portable file won over a picker.
- Sources: https://freakyjolly.com/claude-styles-guide/ ; https://www.cloudspress.com/claude-styles-explained-anthropics-practical-bet-on-ai-personalization/

### Projects (scoped workspace)
- Control: self-contained workspace with its own chats, knowledge base (uploaded documents/text/code), and project instructions (e.g. "more formal tone", role/industry perspective). Paid plans: RAG mode expands knowledge capacity up to ~10x near context limits. New beta version rolling out on Pro/Max/Ultra (help page updated 2026-12-19).
- Put in it: style guide + 2–3 finished examples you liked in knowledge; tone/format/audience rules in instructions. Anthropic's original Projects post explicitly suggests grounding in "style guides… or past work" to write "emails like your marketing team".
- Persists: yes, across all chats in the project. Chats don't share context with each other unless added to knowledge.
- Limit: only inside that project; knowledge files can be retrieved selectively (RAG) so a style example may not always be in context.
- Sources: https://www.anthropic.com/news/projects ; https://support.claude.com/en/articles/9517075-what-are-projects?adset_id=120253892205870387&ad_id=120253892518210387

### Skills (SKILL.md) — the 2025–2026 shift
- Announced Oct 16, 2025; published as an open standard (agentskills.io) Dec 18, 2025. Folder with SKILL.md (YAML name+description, then Markdown instructions), optional scripts/references/assets. Progressive disclosure: only name/description loaded always; body loads when relevant or invoked.
- Put in it: a writing procedure — audience, voice rules, banned phrases, 3–5 before/after examples, a self-check checklist ("read the first paragraph as a busy non-technical reader; cut grandiose claims").
- Persists: yes; works across Claude surfaces; shareable (org/partner skills; Skills Directory with Notion, Figma, Atlassian etc. per help center). Custom skills: no coding required for simple ones.
- Limit: triggering depends on the description matching the task; a skill that doesn't load does nothing. Invoke explicitly for important drafts.
- Sources: https://support.claude.com/en/articles/12512176-what-are-skills" (note stray quote in search index; article 12512176) ; https://support.claude.com/en/articles/12512198-creating-custom-skills ; https://aiengineeringreview.com/articles/agent-skills

### CLAUDE.md (Claude Code)
- Control: Markdown instruction files loaded every session — user (~/.claude/CLAUDE.md), project (./CLAUDE.md, shared via git), local, managed policy; plus .claude/rules/ and auto-memory (notes Claude writes, first 200 lines/25KB loaded; added Feb 2026 per third-party guides checked against Anthropic docs). Anthropic guidance: keep each CLAUDE.md under ~200 lines. Docs note CLAUDE.md is context, not enforced rules — hooks/settings for must-always-happen.
- Put in it: writing conventions for a repo/project (tone, terminology, banned words) — same role as AGENTS.md in other tools; Claude Code also reads AGENTS.md if no CLAUDE.md (reported, v2.1.277, Sep 2026).
- Persists: yes, on disk; travels only if committed.
- Sources: https://useboard.dev/blog/claude-code-memory ; https://support.claude.com/en/articles/14553413-claude-code-cheatsheet

### Anthropic's own prompt guidance (what actually steers tone)
- "Examples are one of the most reliable ways to steer Claude's output format, tone, and structure" — 3–5 relevant, diverse examples, wrapped in <example> tags.
- Be clear/direct; explain *why* behind a rule so the model generalizes ("read aloud, so no ellipses" beats "NEVER use ellipses").
- Tell it what to do, not only what not to do; match your prompt's formatting to the output you want (Markdown in → Markdown out); role sentence focuses tone; long documents first, question last (up to +30% in their tests).
- Latest models described as more concise/natural, less self-celebratory — defaults are moving, so yesterday's anti-slop prompt may overcorrect today.
- Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices

---

## OpenAI ChatGPT

### Base style and tone (personality preset) + Characteristics
- Control: Settings > Personalization > Base style and tone. Seven presets as of late 2026 (third-party checks of OpenAI help, Nov–Dec 2026): Default, Efficient, Candid, Professional, Friendly, Quirky, Cynical. Timeline reported: personalities added Aug 7, 2025; expanded Nov 12, 2025 (with GPT-5.1); Characteristics dials (Warm, Enthusiastic, Headers & Lists, Emojis — More/Default/Less) from Dec 19, 2025; Nerdy sunset Mar 17, 2026.
- Put in it: nothing — one click. For business writing: Efficient (answer first, plain) or Candid (direct feedback); Professional risks jargon/stiffness.
- Persists: yes, all chats including existing ones (since Nov 2025, reported).
- Limit: OpenAI itself says personality changes communication style only, not capability/safety, and "does not control every type of content" — task instructions and saved memories can override it. Presets don't apply to voice (Live) per reports.
- Sources: https://chatgpt.vi.ki/custom-instructions-and-personality ; https://evolvv.io/insights/how-to-change-chatgpt-personality

### Custom instructions
- Control: Settings > Personalization (web/desktop) / Customize ChatGPT (mobile). All plans. Character limit: 1,500 (Free/Go), 5,000 (Plus/Pro/Business/Enterprise/Education) — official help page, checked 2026-12-28. Changes apply to new responses including existing chats. Temporary/Unpersonalized chat bypasses them.
- Put in it: audience, plain-language rule, banned phrases ("delve", "leverage", grandiose openers), length, "lead with the point", no flattery.
- Persists: yes until edited/deleted.
- Limit: 5,000 chars is ~800 words — enough for rules, not for many voice samples. Samples belong in a Project.
- Source: https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions

### Memory
- Control: Settings > Personalization > Memory; saved memories + chat-history reference; "remember that / forget that" in chat; newer self-updating memory summary rolling out in 2026 (reported). OpenAI Academy frames custom instructions + memory as the two personalization basics.
- Put in it: facts/preferences ("I'm a PM; readers are non-technical executives"). Not rules — multiple guides quoting OpenAI docs stress memory is a recall layer, not where must-follow rules live; a conflicting memory can override your chosen personality.
- Persists: yes, editable/deletable; deleting a chat doesn't delete a saved memory.
- Sources: https://openai.com/academy/personalization/ ; https://www.mertozen.com/en/blog/chatgpt-custom-instructions-memories-temporary-chat

### Projects
- Control: chats + files/sources + project instructions (••• > Project settings). Project instructions apply only inside the project and override global custom instructions (OpenAI help, via third-party checks Dec 2026). File limits by plan: 5 Free / 25 Go+Plus / 40 Pro/Business/Enterprise/Edu.
- Put in it: style guide + examples as source files; audience/tone/format in instructions. This is ChatGPT's closest equivalent to a Claude Project for voice samples.
- Persists: yes within project.
- Source: https://techpog.com/ai/chatgpt-projects-how-to-use/ (citing https://help.openai.com/en/articles/10169521-using-projects-in-chatgpt as printed there)

### Custom GPTs — reportedly retiring
- Classic control: Instructions + Knowledge files (up to 20, 512MB each) + capabilities; OpenAI guidance: positive concrete rules, headings, examples; rules in instructions, facts in knowledge.
- Status: multiple third-party guides (Oct–Nov 2026, citing OpenAI help) report personal accounts (Free/Go/Plus/Pro) can no longer create/publish GPTs, retirement scheduled Dec 11, 2026 (some workspaces Feb 2027), replaced by plugins bundling instructions/files/apps. **Not verified on an official page in this pass — check your account before building anything new on GPTs.** Directionally consistent with Claude/Gemini: named assistants → portable skills/plugins.
- Sources: https://orgwyse.com/blog/create-a-custom-gpt ; https://workbranch.ai/guides/create-custom-gpt

### Canvas / writing blocks (editing surface, not a style memory)
- Canvas launched Oct 3, 2024: side-by-side editor, highlight-to-edit, shortcuts — Suggest edits, Adjust length, Change reading level (Kindergarten→Graduate), Add final polish, Add emojis; version restore.
- Status: reports say Canvas was withdrawn from newer models in 2026 (release notes May 28, 2026) in favor of in-chat writing blocks (editable draft areas, selection revise, undo/redo, save to Library), while the Canvas help article still describes Canvas. Verify in your account. Either way: the value is targeted editing of a paragraph, not a saved voice.
- Sources: https://openai.com/index/introducing-canvas/ ; https://strokes.ink/lab/chatgpt-canvas-review

### Why presets exist: the sycophancy rollback (Apr 2025)
- Apr 25, 2025 GPT-4o update made ChatGPT "noticeably more sycophantic"; rolled back from Apr 28. OpenAI's postmortem: thumbs-up/down reward signal + memory/fresher-data changes weakened the signal holding sycophancy in check; no sycophancy evals pre-launch. OpenAI committed to more user control over behavior — the personality controls above are that promise arriving.
- Lesson: default tone is a product decision that can change under you; your own instructions/examples are the stable layer.
- Source: https://openai.com/index/expanding-on-sycophancy/

---

## Google Gemini
- Gems: named custom assistants created in the web app (Settings > Gems > New Gem): name + instructions + optional Knowledge files (with option to hide citations). Google's instruction framework: Persona / Task / Context / Format; "Use Gemini to re-write instructions" expands a rough brief; preview before save. Official help page still describes creating Gems as of 2026-12-28.
- Put in it: a "writing editor" Gem is Google's own example — line edits, audience level, categorized feedback. Add style guide/examples as Knowledge.
- Persists: yes, reusable across chats; create/edit on web.
- Limit / trend: third-party reports (Nov 2026) claim Gems are transitioning to skills (SKILL.md-based) with personal-account removal dates in Nov–Dec 2026 — this conflicts with the live official help page checked today, so treat as unverified for your account type. Same direction as Claude/OpenAI if true.
- Sources: https://support.google.com/gemini/answer/15235603?hl=en ; https://www.tutorialpedia.org/blog/create-a-gem-for-google-gemini/

---

## Writing products (what the specialists do differently)
The specialists split voice into three enforceable layers — a useful model for the article:
**voice** (how it sounds, learned from samples) + **style rules** (mechanics, banned/preferred terms) + **knowledge** (facts). Consumer chatbots mostly merge these into one instruction box.

### Grammarly
- Brand tones (Pro/Plus/Business/Enterprise): admin answers questionnaire choosing sentences that sound like the brand → tone profile marking tones on-/off-brand; real-time feedback as team writes; multiple profiles per team; can limit to certain websites. Plus style guides (terminology/spelling rules): reported 1 on Pro, unlimited Enterprise.
- Put in it: tone traits + explanations, preferred/banned terms. Not long voice samples — questionnaire + rules.
- Persists: yes, org-wide. Limit: checks text where you type in supported surfaces; tone = mood (confident/friendly), not sentence-level voice.
- Sources: https://support.grammarly.com/hc/en-us/articles/4403544890253-Set-brand-tones ; https://www.grammarly.com/business/events-resources/brand-tones-blueprint

### Writer (enterprise)
- Voice profiles + style guides (readability target, active voice, punctuation) + term banks (approved/banned terms); Apr 29, 2026: style-guide suggestions and term bans can be connected to team voices so they apply to AI-generated output, not just proofreading. Nov 19, 2026: "Enterprise Brain" beta — persistent brand knowledge (voice, tone, rules, approved assets); legacy voice/terms/style-guide features being deprecated into it.
- Put in it: approved content samples, explicit rules, banned words. Persists org-wide.
- Limit: enterprise pricing/governance; rules must be bound to a voice to affect generation (reported trap); voice traits still drift on long documents.
- Source: https://support.writer.com/articles/1313908954-what-s-new-at-writer

### Jasper (marketing)
- Brand Voice: upload up to 8 examples (text/.txt/.pdf/.docx/URLs); Jasper analyzes tone/style and generates an editable voice description; test on blog/LinkedIn/product copy; apply in Agents, doc editor, chat; admin can set workspace default. Pro: 2 voices; Business: unlimited + Style Guides (e.g. Oxford commas, replace "client"→…). Jasper IQ splits Brand Voice / Knowledge Base / Style Guide.
- Persists: workspace-wide. Limit: marketing-copy oriented; voice is a description, not enforcement.
- Source: https://help.jasper.ai/hc/en-us/articles/18618693085339-Brand-Voice

### Lex (individual long-form writers)
- Style Guides: add writing samples (PDF/Word/URL/paste/Drive/Lex docs), then "Generate from attachments" creates detailed style instructions; Lex says samples + generated instructions together work far better than either alone; separate guides per writing type; can set as default. Knowledge Bases hold facts separately — "use this for style, that for facts."
- Status caution: a third-party review (checked Oct 24, 2026) reports Lex closed to new customers and winding down by end of 2026. Verify before recommending. Its design lesson stands regardless.
- Sources: https://lex.page/read/6c0bfe97-9535-4ccf-b249-8ea353796921 ; https://buttondown.com/lex/archive/lex-v2-knowledge-bases-style-guides/ (Style Guides launched May 22, 2025)

### Notion AI
- Inline Edit with AI / Change tone (professional/casual/confident/friendly…), shorten/expand, custom AI blocks with per-block instructions; standing personalization instructions reported under Settings > Notion AI > Personalization (third-party, Nov 2026). Full Notion AI on Business/Enterprise; limited trial on Free/Plus (reported).
- Put in it: per-prompt tone + examples pasted on the page. Persists: page/block-level; weakest dedicated voice system of this set — convenience inside docs is the point.
- Sources: https://www.notion.com/help/guides/organize-your-everyday-life-with-notion-ai ; https://flowsagepro.com/how-to-use-notion-ai/

---

## Muse (from ~/docs and workspace files only)
No dedicated "style picker" is documented. The controls are files and memory:
- **SOUL.md** — the agent's persona (currently: genuinely helpful not performative, have opinions, no "Great question!" filler, never preachy). This shapes chat voice, not a per-document writing style.
- **AGENTS.md** — operating conventions/lessons for this workspace (currently near-empty template). A place to record durable writing conventions.
- **USER.md / MEMORY.md + ~/memory/** — lasting facts and preferences, including Pranay's recorded presentation rules (plain language, one idea at a time, no wide tables, simple neutral human outreach voice, crisp bullet-led cover letters). Memory: user can ask to remember/update/forget; background jobs keep MEMORY.md/USER.md/topic files current (~/docs/memory.md, ~/docs/self_improvement.md). Import memory from ChatGPT/Claude/Gemini/Meta AI exports exists (Settings > Data controls).
- **Custom skills** — ~/workspace/custom-skills/<name>/SKILL.md (several already exist, e.g. cover_letter_crisp_impact). This is Muse's equivalent of a Claude Skill: a reusable procedure with examples/checklists, loaded when relevant. The natural home for an "anti-slop business writing" skill.
- **Alignment synthesis** (~/dreams/alignment/derived/ALIGNMENT_SYNTHESIS.md) — derived record of how to act for Pranay, including voice frictions and repairs; updated by a background job, not directly edited as a style control.
- Limits: memory/preferences guide but don't enforce; a first draft still starts from model defaults, so the check has to be procedural (skill with a self-review pass), not just "remember I dislike slop."

---

## Known limits that apply everywhere
- **Instruction drift/decay:** system-prompt behavior measurably drifts within ~8 rounds of dialogue in published benchmarks (LLaMA2-chat-70B, GPT-3.5; attention decay over long exchanges). Newer models are better, not immune — expect the back half of a long draft and late turns of a long chat to revert toward default AI voice. Counter: shorter drafts, re-state the brief, edit section by section, final checklist pass.
  Source: https://arxiv.org/pdf/2402.10962 (Li et al., 2024)
- **Presets are coarse and overridable** (OpenAI says so explicitly); **memory can conflict** with chosen tone; **knowledge/RAG retrieval is selective**, so examples may not be in context when needed; **skills only work if triggered**.
- **Defaults move:** model updates change tone (sycophancy rollback Apr 2025; Anthropic notes newer Claudes are more concise). Re-test your instructions after model changes.
- **Banned-word lists alone underperform** positive instructions + examples (Anthropic and OpenAI guidance agree): say what good looks like, show 3–5 examples, explain why.

## Trend summary (2025–2026, verifiable dates)
- Nov 2024: Claude Styles (samples → style). Oct 2024: ChatGPT Canvas. 2023–2025: Jasper/Grammarly/Writer brand-voice layers mature.
- Apr 2025: OpenAI sycophancy rollback → promise of user tone control.
- May 2025: Lex Style Guides (samples + generated instructions).
- Aug–Dec 2025: ChatGPT personality presets + Characteristics dials.
- Oct–Dec 2025: Anthropic Agent Skills → open standard; other products adopt SKILL.md.
- 2026 (reported, verify per account): Claude Styles folded into Skills; ChatGPT GPTs → plugins, Canvas → writing blocks; Gemini Gems → skills; Writer voice/style → Enterprise Brain. Direction: **portable instruction+example files beat in-product pickers** — good news for a public repo comparing skills, since the same SKILL.md can travel.
