# Making AI products NOT look AI-generated: design patterns, generative-UI frameworks, and getting beautiful front-ends with AI tools

**Research date:** 28 December 2026. **Audience:** product managers, builders, design-minded engineers. **Use:** personal learning, blog/article with demo concepts, LinkedIn.
**Evidence key:** **[Fact]** = stated in primary docs/repos or corroborated; **[Vendor]** = vendor claim, not independently benchmarked; **[Opinion]** = practitioner/essay judgment. Sources were read via the web index on 2026-12-28 (not live-browser verified); pricing/star counts are dated snapshots — re-check before publishing. This field moved unusually fast in 2026: several mission assumptions are already out of date (see Summary).

## Summary

1. **The "AI look" is real, named, and now documented by the model makers themselves.** Anthropic calls the cause *distributional convergence* — without direction, a model samples the statistical centre of web design: "Inter fonts, purple gradients on white backgrounds, and minimal animations" **[Fact, Anthropic, 12 Nov 2025]**. OpenAI's frontend guidance says the same in reverse: avoid default font stacks, "no purple bias or dark mode bias" **[Fact, OpenAI docs]**. The fix both prescribe is identical: decide the design system first (type, palette with named roles, layout), give references not adjectives, ban defaults explicitly, and let the agent screenshot/critique its own work.
2. **Admired AI products avoid chat-box-everywhere.** They use canvases/artifacts for work that persists, inline/direct manipulation where the work already lives, structured cards instead of paragraphs, citations next to claims, approval surfaces before side effects, streaming that shows *state* (searching → reading → writing) not just tokens, and ambient capture (Granola) or keyboard-first command surfaces (Linear/Raycast) where chat would be friction.
3. **Generative UI consolidated in 2026 into three patterns** (CopilotKit's framing, now widely reused): **Controlled** (agent picks from your pre-built components — AG-UI tool rendering, Vercel AI SDK tool parts, assistant-ui), **Declarative** (agent describes UI as data against a host-approved catalog — **A2UI**, json-render, Thesys C1), and **Open-ended** (a full mini-app in a sandboxed iframe — **MCP Apps**, which OpenAI's Apps SDK now implements). AG-UI is the *runtime pipe* under all three, not a UI format.
4. **Status changes since the requester's prototype:** A2UI reached **1.0 (first stable) on 11 Nov 2026**; AG-UI reached **1.0 on 17 Sep 2026**; MCP Apps became the **first official MCP extension on 26 Jan 2026** and ChatGPT/Claude/VS Code implement it; **Tambo Cloud shut down 31 Oct 2026** (repo archived, self-host only); Vercel **paused AI SDK RSC/`streamUI`** and recommends tool-part rendering; Vercel Labs shipped **json-render** (Jan 2026), a catalog framework very close in spirit to A2UI but JS-only; ChatGPT Canvas was reportedly phased out in May 2026 in favour of writing blocks/Pages **[secondary source — verify]**.
5. **For build-time beauty, the stack converged too:** shadcn/ui copy-in components (now Base UI by default, Jul 2026) + Tailwind tokens + a registry/MCP so agents install real components + a design skill (Anthropic `frontend-design`, Impeccable, Taste Skill, UI/UX Pro Max — all >130k-star repos by Dec 2026) + a `DESIGN.md` contract + reference screenshots + screenshot critique loops. App builders (Lovable/Bolt/v0/Replit, all ~$20–30/mo entry) export real code but default to the same shadcn look unless directed.

---

## 1. The AI look: recognizable tells

### Why it happens (mechanism, not taste failure)
- **Distributional convergence [Fact]:** Anthropic's Applied AI team: safe choices dominate training data; undirected, Claude "samples from this high-probability center" — Inter, purple gradients on white, minimal animation. Even banning Inter/Roboto just moves convergence to the next common choice (Space Grotesk) (https://llmdesignarena.com/guides/why-ai-websites-look-the-same, summarising Anthropic; original: "Improving frontend design through Skills", 12 Nov 2025, https://claude.com/blog/improving-frontend-design-through-skills — URL as cited in secondary source).
- **Tailwind indigo [Fact/anecdote]:** Tailwind creator Adam Wathan apologised (Aug 2025) for making every Tailwind UI button `bg-indigo-500` five years earlier, "leading to every AI generated UI on earth also being indigo" (#6366f1 / violet #8b5cf6) (https://promptplay.io/guides/ai-slop-website, 6 Dec 2026).
- **Rater bias [Opinion]:** the "LLM UI Smells" gist argues human preference raters skimming outputs reward flashy/decorated screens over quiet functional ones, so RLHF amplifies decoration (https://www.developersdigest.tech/blog/llm-ui-smells-avoid-ai-slop-2026, 7 Dec 2026).
- **Context leakage [Opinion, widely corroborated]:** implementation details bleed into user copy — headers mentioning the framework, helper text describing the prompt, fake "SYSTEM STATUS: OPTIMAL" telemetry.
- **Counter-evidence worth citing [Fact]:** HTTP Archive's 2025 Web Almanac found indigo/"AI colours" on only ~2% of Tailwind root pages with "no noticeable surge" (CSS-variable method, root pages only) — the purple stereotype is strongest in *demos and vibe-coded landing pages*, not the whole web. One Dec 2026 test of 18 undirected Claude Code pages found Inter on 5/18 and purple gradients on 0/18 — the default is already shifting (same llmdesignarena guide). Adrian Krebs' audit of Show HN pages (via secondary reports): ~22–28% gradients, ~20% matching icon-card grids. **Lesson for publication: the tells rotate; the mechanism (undirected = average) is the durable claim.**

### The tell catalogue (cluster, not single item)
Best current sources: Taylor Finley/birep, "LLM UI Smells and How to Avoid Them" (gist, Oct–Dec 2026; #1 on Hacker News, spotlighted by Simon Willison 7 Dec 2026); Michael Damoah, "How to Spot AI Slop in Design" (Oct 2026, https://mikol.design/blog/how-to-spot-ai-slop-in-design/); PromptPlay guide (above); aipatternbook "Design Slop" (13–19 Dec 2026, https://www.aipatternbook.com/design-slop.md); OIM3690 "Generic AI Look" 23-tell catalogue citing killaislop.com (https://oim3690.github.io/guides/ai-slop/).

| Category | Tells |
|---|---|
| Colour | Indigo/violet primary button with no brand reason; diagonal purple-blue-pink gradients on buttons, text, backgrounds at once; blurred glow orbs/aurora washes; dark mode by default with purple-tinted near-black; low-contrast grey-on-dark; accent used everywhere so nothing is highlighted; default semantic palette (blue info/amber tip/green success straight from framework) |
| Typography | One sans (Inter-like) for headline, body, buttons, labels, footer; gradient-filled headline words; one serif-italic accented word; everything centred; weak hierarchy (size does all the work, no weight/spacing contrast) |
| Layout | Predictable template: announcement pill → centred hero → filled+ghost buttons → greyed logo row → 3 identical feature cards → testimonials → pricing with highlighted middle → gradient CTA → 4-col footer; cards-in-cards (borders substituting for hierarchy); one radius (12/16px) for everything; glassmorphism over nothing; bento grid as decoration |
| Chrome/furniture | Monospace all-caps eyebrow above *every* heading (`01 // OVERVIEW`); numbered markers on non-steps; pulsing green dot / fake telemetry on static screens; badges/pills that mark no exceptional state |
| Iconography/imagery | Emoji as icons (🚀 speed, ✨ smart, 🔒 security) in identical rounded-square tiles; sparkle icon for every AI feature; stock 3D blobs; no real product screenshot |
| Copy | Vacuous verbs (Elevate, Supercharge, Unleash, Empower your journey); "It's not just X — it's Y"; highlighted keywords scattered in colour; copy about the tech stack; invented stats/logos/testimonials; generic title/favicon/OG image left from the builder |
| Interaction/motion | Chat box bolted onto a product that needs a form/table; sparkle-button-everywhere; every section fade-slides on scroll; every card hover-animates; typewriter effect as personality; motion that communicates no state |
| The over-correction (2026's second wave) | Fleeing purple into the "indie kit": warm cream/oatmeal (#FBF9F5), editorial serif, terracotta/sage accent, monospace captions. Anthropic's own skill now lists this as a cliché. **The smell is the default, not the style.** |

**The one-rule antidote [Opinion, Finley]:** the "motivated move" — every flourish must orient the user, communicate real state, or reduce friction; otherwise delete it. NN/g adds the trust angle: "Handmade Designs: The New Trust Signal" — AI-fatigued users read human-made irregularity as credibility (https://www.nngroup.com/articles/?page=11 — index listing; find article on nngroup.com).

**Who writes credibly:** Anthropic Applied AI (mechanism + skill), OpenAI frontend guides (hard rules), Finley gist + Willison amplification, Damoah, Paul Bakaus (Impeccable README tell-list), Tanya Donska (Built In essay, quoted in aipatternbook: "The baseline for acceptable design has quietly shifted to whatever AI produces"), NN/g research stream. Treat SEO "AI slop checker" content farms cautiously — several Dec 2026 guides are themselves model-written; prefer ones showing method/counts.

---

## 2. Design patterns that avoid it

| Pattern | What it is | Exemplars (verified state Dec 2026) | Design specifics to steal |
|---|---|---|---|
| Canvas / artifact | Output gets its own editable surface beside chat; chat holds intent, canvas holds work | Claude Artifacts (docs, code, SVG, interactive React, shareable); Gemini Canvas (exports to Workspace); ChatGPT Canvas → reportedly replaced May 2026 by writing blocks + Pages in Space **[secondary: https://softwired.com.au/post/ai-artefacts-canvases-pages-explained, checked 31 Oct 2026]**; Copilot Pages | Version per AI edit with restore/compare; compact card in chat referencing the artifact + change made; title/version/status chrome on canvas; export/share as first-class actions (https://designify.design/blog/ai-canvas-ux) |
| Inline / in-context AI | AI appears inside the existing editor/field, not a separate chat | Notion AI (slash menu, selection toolbar, in-page drafting/Q&A); Cursor Cmd+K inline edit with in-buffer diff; Dia/Arc-style browser side panel (verify current Dia state before citing) | Selection-scoped actions; preview before apply; ghost text accepted with Tab (Cursor Tab next-edit prediction) |
| Structured cards vs chat | Lists/comparisons/entities rendered as scannable components, not paragraphs | Perplexity answer+source cards; Linear AI; MCP Apps/A2UI cards generally | Answer first, evidence second, exploration third; card = one entity with actions, not decoration |
| Progressive disclosure | Summary first, detail on expand; reasoning/tool calls collapsible | Claude/ChatGPT tool-call blocks; Cursor file-edit lists; NN/g: long answers need disclosure, prompt suggestions must be contextual/clickable | Collapsed by default, expandable in place; never walls of text (NN/g chatbot guidelines, 24 Apr 2026, via https://www.nngroup.com/articles/?page=11) |
| Human-in-the-loop approval | Agent pauses before side effects; human approves/edits/rejects with full context | LangGraph `interrupt()`; OpenAI Agents SDK `needs_approval`; Vercel AI SDK tool-approval states; assistant-ui approval cards; CopilotKit HITL | Show what + why + what could go wrong + reversibility; edit-before-execute, not just yes/no; risk-tiered friction (typed confirmation only for irreversible); durable pause/resume across sessions; beware approval fatigue — experienced users auto-approve more (Anthropic Feb 2026 data via https://aitanyan.com/wiki/concepts/human-in-the-loop/) |
| Streaming as design material | Stream *state and structure*, not only tokens | Perplexity "Searching → Reading → Writing" phases; AG-UI typed events; A2UI/json-render progressive spec rendering; assistant-ui streaming charts | Skeleton components that fill in; stop/regenerate always available; keep scroll anchored at response start (NN/g); status announced to assistive tech without stealing focus (WCAG 4.1.3) |
| Confidence / provenance | Claims carry their evidence | Perplexity inline numbered citations + persistent sources panel (https://www.925studios.co/blog/perplexity-design-breakdown); Cursor Blame AI-attribution (changelog, https://cursor.com/changelog/page/13) | Citation adjacent to claim; favicon/domain/snippet on hover; citations as hedge instead of fake confidence %; show which tools ran with what inputs |
| Editable outputs / direct manipulation | User edits the thing, not re-prompts the whole thing | ChatGPT Canvas markup/inline suggestions (historical); Granola editable enhanced notes; Tambo "interactable components" (persist/update by ID); A2UI forms/sliders/pickers | Partial edits; undo/versioning non-destructive; regenerate-as-alternative, not overwrite |
| Ambient / background agents | Capture/work happens without a chat or bot | Granola: device-audio transcription, no meeting bot, notepad-first, notes enhanced after, private by default (https://www.granola.ai/ai-note-taker **[Vendor]** + reviews) | Familiar surface first (notepad), AI invisible until value moment; templates/recipes (slash commands) for structure; consent signalling (in-chat notification/watermark) |
| Command palette | Keyboard-first action registry; AI as one command among many | Linear Cmd+K (context-aware, teaches shortcuts), Raycast (aliases/extensions), Notion `/` menu | Fuzzy match + frecency, <200ms response, shortcuts shown in results/tooltips, empty-state = recent/contextual actions (https://www.setproduct.com/blog/command-palette-ui-design-guide, Sep 2026 teardowns) |
| Empty states & onboarding | Blank prompt box transfers articulation work to user — solve it | NN/g prompt-suggestion research; Perplexity follow-up questions; Granola templates | Contextual, clickable, *working* starter prompts; state capabilities and limits up front (HAX G1–G2); one chat entry point, not competing bots |
| Memory with edit controls | User sees/edits what system remembers | ChatGPT memory list; Claude project context | Editable list, not hidden profile; provenance for remembered facts |

**Cross-cutting craft layer:** the Linear/Vercel design-engineering school (Rauno Freiberg, Emil Kowalski, Paco Coursey) — animations ≤200–300ms, transform/opacity only, ease-out, speed over delight, unseen details compound (https://learn-ui.com/chapters/people). This is what makes non-AI products feel designed; AI products that skip it read as generated even with good patterns.

---

## 3. Agent-to-UI / generative-UI frameworks (core comparison)

**Plain-language map.** *Generative UI* = parts of the interface are generated/selected by an agent at runtime. Three control models: **Controlled** — developer pre-builds components, agent chooses + fills props. **Declarative** — agent emits a data description (JSON/DSL) constrained to a host-approved *catalog* (the list of components/functions it may use); host renders natively. **Open-ended** — agent/server ships a whole mini-app (HTML/JS) that runs sandboxed in an iframe. CopilotKit's repo is the clearest taxonomy (https://github.com/copilotkit/copilotkit; examples: https://github.com/CopilotKit/generative-ui — note index returned a malformed `@github.com` URL; verify path).

### 3.1 Google A2UI (Agent-to-User Interface)
- **One sentence:** an open protocol where the agent streams declarative JSON messages naming components from a catalog the host app registered, and the host renders them with its own native widgets — no code crosses the wire.
- **Status [Fact]:** announced 15 Dec 2025 at v0.8; v0.9 Apr 2026; **v1.0 first stable 11 Nov 2026** (Google Developers Blog, https://developers.googleblog.com/a2ui-10-build-delightful-fast-reliable-agentic-experiences). Apache 2.0, github.com/a2ui-project/a2ui (URL via secondary sources). Still a Google project (CLA required; no foundation handoff found).
- **Model:** surfaces (`createSurface`/`updateComponents`/`updateDataModel`/`deleteSurface` + 1.0 bidirectional function calls `callRendererFunction`/`callAgentFunction`); flat component list with IDs + `root`; data model separate from layout (cheap live updates, server-side binding so sensitive values needn't reach the model); Basic Catalog = 18 components + 14 functions; Material catalog in Gemini Enterprise (https://docs.cloud.google.com/gemini/enterprise/docs/a2ui-agents/a2ui-component-gallery-reference). Transports: A2A, AG-UI, MCP, any JSON carrier; MIME `application/a2ui+json`.
- **Control/safety/brand:** host catalog is the trust boundary — agent cannot invent components or run scripts; worst case is composing approved components badly. Full brand control (host maps catalog → design system). Function guards: `allowedCallers`, `requiresUserActivation`.
- **Streaming/latency:** incremental messages; flat list lets model emit/patch out of order. No independent latency/reliability benchmarks found **[gap]**.
- **Accessibility:** 1.0 adds accessibility support **[Vendor]**; actual quality depends on host component implementations — an advantage over iframe/code-gen if your components are already accessible.
- **Lock-in/maturity risk:** open spec + renderers for React/Angular/Lit, Flutter, SwiftUI; **Jetpack Compose still v0.9.1** at 1.0 launch; Gemini itself on 0.9.1 per secondary reports; SDK package versions lag protocol number. Named adopters: Atlassian, Alation, Bloomberg, ByteDance **[Vendor]**. Risk: catalog design is real product work; basic catalog alone will look generic — distinctiveness comes from your custom catalog.
- **Best fit:** cross-platform agent surfaces inside *your* product (or third-party agents inside your host) where brand, trust, and native feel matter; approval forms, pickers, dashboards composed per-request.

### 3.2 AG-UI protocol + CopilotKit
- **One sentence:** AG-UI is an open event protocol (typed JSON over HTTP/SSE) connecting any agent backend to any frontend; CopilotKit is the open-source frontend stack (chat, generative UI, shared state, HITL) built on it.
- **Status [Fact]:** AG-UI **1.0 released 17 Sep 2026**, MIT, created by CopilotKit; adoption claimed by Google/Microsoft/AWS/LangChain/Mastra/PydanticAI **[Vendor/secondary]** (https://www.copilotkit.ai/blog/ag-ui-protocol-bridging-agents-to-any-front-end; review https://andrew.ooo/posts/ag-ui-review-agent-user-interaction-protocol/, verified 21 Nov 2026). CopilotKit MIT; React/Angular/Vue/React Native/Slack/Teams.
- **Model:** client POSTs `RunAgentInput` (messages, frontend tools, shared state, context); agent streams ~31 event types in 1.0 (text, tool calls, `STATE_DELTA` patches, reasoning, HITL pauses). **Not a UI format** — it carries A2UI/MCP Apps/Open-JSON-UI payloads plus everything else.
- **Control/safety/brand:** Controlled pattern by default (`useFrontendTool`: you own layout/styling, agent picks component + data); can also render declarative (A2UI 1.0) and open-ended (MCP Apps). Safety = your components + approval gates.
- **Streaming:** first-class; shared state diffs keep UI and agent in sync; resumable streams.
- **A11y/lock-in:** your components, your a11y. Protocol open, but ecosystem still leans on CopilotKit the company **[Opinion, reviewer]**; commercial "Intelligence" layer on top.
- **Best fit:** putting an existing agent (LangGraph/CrewAI/Mastra/PydanticAI/ADK…) in front of users inside your app, fast, with HITL. The pragmatic default transport even if you choose A2UI for payloads.

### 3.3 Vercel AI SDK generative UI
- **One sentence:** a TypeScript toolkit where generative UI = connecting tool-call results to your React components (tool parts in `useChat` messages).
- **Status [Fact]:** AI SDK 5 (31 Jul 2025), 6 (22 Dec 2025), **7 current in late 2026** (secondary: 7.0 Jun 2026); Apache-2.0; huge adoption (~124M npm downloads/month for `ai`, Oct 2026, secondary). **AI SDK RSC/`streamUI` is paused/experimental — "We recommend using AI SDK UI for production"** (https://vercel.com/new/heam/templates/next.js/rsc-genui; migration rationale: flicker/remount, suspense crashes, quadratic transfer).
- **Model:** controlled pattern; typed tool parts with states (`input-streaming` → `output-available`, plus approval states in v6+); client switch renders component. AI Elements = shadcn-style AI components.
- **Control/safety/brand/a11y:** total (your React). **Lock-in:** low (provider-agnostic), but React/Next-centric; no cross-platform/native story; no catalog portability — UI logic lives in your codebase, agent can't describe new layouts.
- **Best fit:** React product teams wanting production chat + tool cards today; the pattern most developers learn first. Lesson: mainstream retreated from streaming components to "model picks, app renders."

### 3.4 OpenAI Apps SDK (ChatGPT apps) — now MCP Apps
- **One sentence:** build an MCP server whose tools return data plus an optional widget (HTML/JS/React in a sandboxed iframe) rendered inside ChatGPT.
- **Status [Fact]:** ChatGPT now **implements the open MCP Apps standard**; docs tell new builders to use `_meta.ui.resourceUri` + `ui/*` JSON-RPC bridge, keeping `window.openai` only for extras (checkout, file upload, modals, widget state) (https://developers.openai.com/plugins/build/chatgpt-ui). Optional `@openai/apps-sdk-ui` matches ChatGPT container styling.
- **Control/safety/brand:** you control widget internals fully; host controls container, display modes (inline/fullscreen/pip), consent. Three data channels: `structuredContent` (model+widget), `content` (model narration), `_meta` (widget-only, keep secrets from model).
- **Lock-in:** distribution lock-in (ChatGPT audience, review/discovery) mitigated by MCP Apps portability; host-specific APIs erode it if overused. **A11y:** your widget's responsibility inside iframe constraints.
- **Best fit:** consumer reach inside ChatGPT; commerce/booking/lookup widgets. Not for embedding agents in *your* product.

### 3.5 Anthropic / MCP Apps (+ MCP-UI)
- **One sentence:** the official MCP extension (SEP-1865) letting any MCP server ship an interactive HTML interface (`ui://` resource) that compatible hosts render in a sandboxed iframe with a JSON-RPC bridge.
- **Status [Fact]:** proposed 21 Nov 2025 by Anthropic + OpenAI + MCP-UI creators (https://blog.modelcontextprotocol.io/posts/2025-11-21-mcp-apps/); **stable spec 2026-01-26, first official MCP extension** (`io.modelcontextprotocol/ui`). Hosts listed Dec 2026: Claude, ChatGPT, VS Code Copilot, Microsoft 365 Copilot, Cursor, Goose, Postman, MCPJam et al. (secondary compilations). Launch partners named by Anthropic: Amplitude, Asana, Box, Canva, Clay, Figma, Hex, monday.com, Slack, Salesforce **[Vendor]**.
- **Control/safety/brand:** open-ended model; deny-by-default CSP (`default-src 'none'` if undeclared), pre-declared templates hosts can review, auditable JSON-RPC, user consent for UI-initiated tool calls, declared permissions (camera/mic/clipboard…). Full visual freedom inside iframe; host theme context passed in.
- **Streaming:** tool-result driven, not token-streamed UI; widget can call tools back. **A11y:** entirely widget author's burden — biggest weakness vs catalog approaches.
- **Lock-in:** lowest of the iframe options (write once, many hosts) *if* you avoid host extras. **MCP-UI** (community origin) is now an implementation of the standard, not a competitor; `@mcp-ui/client` recommended for hosts.
- **Best fit:** your product as a tool inside other people's assistants; rich bespoke widgets (charts, maps, configurators) where catalogs are too limiting.

### 3.6 Thesys C1
- **One sentence:** a hosted Generative UI API (OpenAI-compatible endpoint) whose model returns a UI DSL that their React SDK renders as interactive components, with custom-component registration via Zod schemas.
- **Status:** docs live but under `/legacy/` paths (updated Sep 2026) — signal to verify current product direction before committing (https://docs.thesys.dev/legacy/guides/rendering-ui). Also behind openui/open-intelligent-ui open-source efforts (per awesome lists).
- **Control/safety/brand:** declarative-ish; themeable via ThemeProvider/design tokens, custom components for domain UI; default font Inter (tell risk). **Lock-in: high** — proprietary model/API + DSL + renderer; pricing not verified. **A11y:** depends on their primitives; not verified.
- **Best fit:** fastest demo of "chat that answers with UI" without building catalog/agent plumbing; risky as a platform bet until status clarified.

### 3.7 Tambo
- **One sentence:** open-source React generative-UI toolkit — register components with Zod schemas, agent picks and streams props; "interactable" components persist and update.
- **Status [Fact]:** **Tambo Cloud shut down 31 Oct 2026, repo archived** (https://github.com/tambo-ai/tambo); MIT, ~11.2k stars (Nov 2026), self-hostable. **Maturity risk: realised.** Useful as reference implementation/patterns (generative vs interactable), not a new-build dependency without owning the backend.

### 3.8 assistant-ui
- **One sentence:** MIT TypeScript/React library of composable chat primitives + runtimes (AI SDK, LangGraph, AG-UI, A2A, ADK…) with generative UI (tool/JSON → components), approval cards, elicitation forms.
- **Status:** active; ~14k stars (secondary, late 2026); YC-backed; styled components copied into your project via shadcn registry (you own pixels) (https://github.com/assistant-ui/assistant-ui, https://www.assistant-ui.com/components).
- **Control/brand/a11y:** high — primitives handle streaming/autoscroll/keyboard/a11y behaviour, you style. **Lock-in:** low; React-only. **Best fit:** production chat surface where chat *is* the product surface and you want ChatGPT-grade UX without building it.

### 3.9 LangChain / LangGraph generative UI
- **One sentence:** frontend SDKs (`@langchain/react` 2.0, `useStream`) exposing agent state, tool lifecycle, interrupts and checkpoints to React, plus colocated UI components bundled by LangSmith and loaded in shadow DOM.
- **Status [Fact]:** docs updated Dec 2026 (https://docs.langchain.com/oss/python/langchain/frontend/overview; https://docs.langchain.com/langsmith/generative-ui-react). Vue/Svelte/Angular packages no longer maintained.
- **Control/safety/brand:** controlled + component-colocation; style isolation via shadow DOM; interrupts = first-class HITL. **Lock-in:** meaningful if you use LangSmith bundling/deployment; less if self-hosting graph + own components. **Best fit:** workflow/pipeline agents where UI should mirror graph structure (node cards, state regions, time-travel) — "control plane for long-running agent work," not consumer chat.

### 3.10 json-render (Vercel Labs) and other 2026 entrants
- **json-render [Fact]:** created 14 Jan 2026; Apache-2.0; ~17.5k stars by Sep 2026 (secondary); catalog (`defineCatalog`, Zod) → model emits flat JSON spec (`root` + `elements`) → registry renders natively; SpecStream JSONL patches for progressive rendering; renderers React/Vue/Svelte/Solid/React Native + PDF/email/video; MCP Apps package to reuse catalogs inside Claude/ChatGPT (https://github.com/vercel-labs/json-render/blob/main/apps/web/content/docs/index.mdx). Doesn't call a model itself. **vs A2UI:** same declarative idea, but a JS framework (prompt-generated from catalog) rather than a cross-platform wire protocol with surfaces/data-model/function calls. Pre-1.0 (0.x) — breaking-change risk, but blast radius is an npm update.
- **OpenUI / Open-JSON-UI** (Thesys/CopilotKit orbit): open standard + streaming UI language, runtimes for React/Vue/Svelte/Angular (per awesome-generative-ui). **Skybridge:** full-stack TS framework for MCP Apps with emulator/hot reload. **AGenUI:** native A2UI renderer iOS/Android/HarmonyOS. **CopilotKit OpenIntelligentUI:** open-ended generative UI reference. All early; verify before citing specifics. Landscape list: https://awesome.ecosyste.ms/lists/donfungible%2Fawesome-generative-ui.

### Comparison table
| Option | Pattern | Who controls layout/components | Trust boundary | Brand control | Streaming | A11y | Lock-in | Maturity (Dec 2026) |
|---|---|---|---|---|---|---|---|---|
| A2UI | Declarative catalog | Host catalog; agent composes | Catalog; no code on wire | Full (native) | Message stream, patchable | Host components (+1.0 support) | Low (open spec); Google-led | 1.0 stable Nov 2026; Android lagging |
| AG-UI + CopilotKit | Runtime pipe + controlled (also carries A2UI/MCP) | You (components) | Your code + approvals | Full | Typed events, state deltas | Your components | Low protocol / medium ecosystem | AG-UI 1.0 Sep 2026 |
| Vercel AI SDK | Controlled tool parts | You (React) | Your code | Full | Token + tool-part states | Your components | Low; React-centric | Mature; RSC paused |
| OpenAI Apps SDK | Open-ended iframe in ChatGPT | You inside widget; host container | Iframe sandbox + CSP + review | High in widget, host chrome | Tool-result driven | Your burden | Distribution (ChatGPT) | Converged onto MCP Apps |
| MCP Apps | Open-ended iframe, many hosts | You inside widget | Deny-by-default CSP, auditable RPC | High in widget | Tool-result driven | Your burden | Low if standards-only | Stable Jan 2026; widest host support |
| Thesys C1 | Hosted declarative DSL | Their primitives + your custom comps | Their API/renderer | Theme tokens | Progressive DSL render | Unverified | **High** (proprietary API) | Docs under /legacy — verify |
| Tambo | Controlled/interactable React | You | Your code | Full | Streamed props | Your components | Self-host only now | **Cloud shut Oct 2026; archived** |
| assistant-ui | Chat primitives + controlled | You | Your code | Full | Streaming, resumable | Built-in behaviours | Low; React | Active, MIT |
| LangGraph UI | Controlled + colocated comps | You; graph-shaped UI | Interrupts/checkpoints | Full (shadow DOM) | State/tool/interrupt stream | Your components | Medium (LangSmith) | Active; React focus |
| json-render | Declarative catalog (JS) | Your catalog/registry | Catalog; no code exec | Full (native) | SpecStream patches | Your components | Low; pre-1.0 | Fast-growing 0.x |

### PM decision guide
- **By surface:** *Chat in your product* → assistant-ui or CopilotKit (+AG-UI), tool-card rendering. *Dashboard/workflow tool* → controlled components + shared state (CopilotKit/LangGraph) or declarative catalog (A2UI/json-render) when layout must vary per request. *Inside someone else's assistant* → MCP Apps (add ChatGPT extras only behind feature detection). *Consumer app, agent composes screens* → A2UI if cross-platform/native/brand matter; json-render if JS-only and speed of iteration matters. *Demo/prototype* → Thesys C1 or app builders; don't confuse demo speed with platform safety.
- **By trust:** untrusted/third-party agents or regulated actions → catalog (A2UI) or controlled components + approval gates; never model-generated code in your origin. Trusted first-party agent + bespoke visualisation → MCP Apps iframe. Anything side-effecting → HITL approval surface regardless of framework; framework choice doesn't substitute for policy.
- **By team:** React team, ship now → AI SDK + assistant-ui/shadcn. Agent already on LangGraph → LangGraph frontend or AG-UI. Multi-platform (web+mobile) or partner agents → A2UI. No frontend team → CopilotKit batteries-included, or MCP Apps if distribution is the point. Avoid new bets on Tambo Cloud (gone), AI SDK RSC (paused), or any /legacy-docs API without a vendor conversation.
- **Distinctiveness warning:** every option defaults to generic if your catalog/components are generic. The framework decides *who can compose*; your catalog, tokens, type, and copy decide whether it looks designed.

---

## 4. Getting beautiful front-ends with AI tools (build-time)

### AI app builders (prompt → app)
Pricing snapshots Nov–Dec 2026 from comparisons of vendor pages — re-check (https://aibotradar.com/guides/ai-coding/lovable-vs-bolt-vs-v0-vs-replit/, read 30 Nov 2026; https://techpost.ai/best-no-code-ai-app-builders/, verified 19 Dec 2026).
| Tool | Good at | Generic-output risk | Code/ownership | Cost model (entry) |
|---|---|---|---|---|
| Lovable | Full-stack React+Supabase (Lovable Cloud), least setup | Default shadcn/Tailwind look; can't import existing repo (export/sync only) | Own code; GitHub/GitLab/Bitbucket two-way sync all plans; edit/download paid | Free 5 credits/day; Pro $25/mo 100 credits; Business $50/mo |
| Bolt.new | Flexible stacks, web+mobile (Expo) | Token burn grows with project size (re-sync) | Export code, choose DB | Free 1M tokens/mo; Pro $25/mo 10M tokens; Teams $30/seat |
| v0 (Vercel) | Clean Next.js+shadcn code a dev can take over; Design Mode | Most "shadcn-default" of all — by design | GitHub sync incl. free; deploy Vercel | Free 7 msgs/day; Plus $30/user/mo dollar-credits; Business $100 |
| Replit Agent | Real IDE + hosting, any language, background jobs; Agent 4 self-tests in browser (Mar 2026) | Less design-led; effort billing surprises | Full workspace files + Git | No new free plan (Nov 2026); Core $20/mo, Pro $100/mo, effort-based |
| Figma Make | Prompt→running prototype inside Figma, uses your library | Sober/default if library is default | Code-backed prototype in Figma; publish | Figma seat: Full $16/mo annual, AI credits per seat |
| Google Stitch | Fast visual exploration, many variants, DESIGN.md, sketch/screenshot→UI | Material-flavoured generic SaaS | HTML/code export, paste to Figma (mode-dependent), AI Studio/Antigravity handoff | Free (Labs beta, daily credits) — no SLA |
| Claude Artifacts / design skills | One-off interactive React/docs; skill-guided art direction in Claude Code | Cream/serif/terracotta over-correction | Code you copy out | Claude subscription (not verified here) |
| Cursor/Windsurf + rules | Working in real codebase; rules/skills enforce system | Whatever your codebase already looks like | Your repo | Editor subscriptions (not verified here) |

Stitch vs Make framing (checked 5 Dec 2026, https://www.inspireca.design/blog/google-stitch-vs-figma-make-which-is-better): Stitch answers "what could it look like?", Make answers "how would it work?"

### Component/design-system foundations
- **shadcn/ui:** copy-in source (not a dependency) on Radix→**Base UI default since Jul 2026**, Tailwind v4 OKLCH tokens, registry protocol (700+ registries indexed Dec 2026), official MCP server + skill so agents browse/install real components (https://vibecode.fun/learn/shadcn-ui-for-ai-builders). Why AI loves it: source is in-repo, readable, recombinable. Risk: it *is* the default look — theme tokens, type, radius, density must be deliberately changed.
- **Radix / Base UI / React Aria:** headless accessible primitives — the a11y floor. **Tailwind:** token utility layer; its palette defaults are the purple source — define semantic tokens, forbid raw palette classes in agent rules.
- **Magic UI** (MIT free/Pro $199): animated landing sections (bento, marquee). **Aceternity UI** (own licence, free/paid): cinematic hero effects — one or two sections max. **Origin UI → coss ui** (MIT): primitive variants filling shadcn gaps. **Untitled UI React** (MIT free/Pro from $349): Figma-matched, React Aria. **21st.dev:** community registry/marketplace (12k+ components claimed) + MCP; per-author licences, check terms. All install via shadcn CLI/registries and expose llms.txt/MCP (checked 23 Nov 2026, https://facetui.dev/alternatives). **Rule:** mix registries only if they share your tokens + one animation engine (Motion).
- **Motion** (formerly Framer Motion, MIT, ~37.5k stars 27 Dec 2026): layout/exit/gesture/spring animation; the engine under Magic/Aceternity.

### Reference/inspiration sources designers actually use
Mobbin (real app screens/flows — onboarding, empty states, paywalls; paid), Godly→Recent (visual/motion direction), Land-book/Lapa Ninja (landing structure), SiteInspire/Minimal Gallery (typography/whitespace), Refero (SaaS patterns), Awwwards (execution ceiling), Typewolf (type), Savee (mood/print). Workflow that works: Mobbin for pattern truth, Godly for direction, annotate each saved reference with *why* (https://ansaribilal.com/blog/design-inspiration-godly-mobbin-10x-alternatives-2025/, Aug 2025; https://deshomea.com/guides/web-design-galleries-worth-bookmarking/).

### How a non-designer PM gets a distinctive result (synthesis of Anthropic + OpenAI guidance)
1. **Design plan before code:** 4–6 named hex colours with roles, display+body type pair with weights, layout concept (ASCII wireframe), 3 principles specific to the brief; review plan against cliché list, revise, *then* build (Anthropic skill two-pass).
2. **Reference-driven prompting:** screenshots/moodboard/links beat adjectives ("modern, clean"); ask for 2–3 divergent directions, pick, then converge (Stitch is built for this).
3. **Tokens as contract:** `DESIGN.md`/`AGENTS.md` with semantic colour roles, type roles, radius/elevation, spacing, ban list (no purple gradient, no sparkles, no emoji icons, no centred-hero-plus-3-cards unless content demands). Google open-sourced DESIGN.md format Apr 2026 (secondary).
4. **Component catalog, not free generation:** shadcn registry + MCP; agent installs/composes approved components — build-time analogue of A2UI catalog.
5. **Typography/motion choices:** distinctive display face + quiet body; dominant colour + sharp accent; 2–3 intentional motions (one orchestrated load, one scroll, micro-interactions ≤300ms), reduced-motion respected.
6. **Critique loops:** agent screenshots at multiple viewports (Playwright/browser tool — OpenAI: "significantly improves" polish), audits against DESIGN.md + tell checklist (Impeccable detector), human picks between variants. Taste = curation of attempts, not first output (Lenny/Codex episode, §6).
7. **Real content early:** real copy, data, names, prices — placeholder content produces placeholder structure and invented stats.

---

## 5. Open source (stars/activity as reported late Dec 2026; verify before publishing)

| Repo | What it does | Licence | Signal (date) |
|---|---|---|---|
| anthropics/skills (`frontend-design`) https://github.com/anthropics/skills/tree/HEAD/skills/frontend-design | Anthropic art-direction skill; two-pass plan/review, cliché calibration | Apache-2.0 (subdir LICENSE) | ~212.8k stars repo, 1.3M installs, pushed 22 Dec 2026 |
| nextlevelbuilder/ui-ux-pro-max-skill | Searchable styles/palettes/font pairings/UX rules DB | MIT | ~173.9k stars, 28 Dec 2026 |
| Leonxlnx/taste-skill | Art direction + reference images + browser check | MIT | ~134.3k stars, 28 Dec 2026 |
| pbakaus/impeccable | 24 design commands + 62 detector rules for AI tells | Apache-2.0 | ~131.7k stars, 28 Dec 2026 |
| emilkowalski/skills | Design-engineering/animation taste skills (incl. Pick UI) | MIT (reported) | ~67.3k stars, 22 Dec 2026 |
| google-labs-code/design.md | DESIGN.md format/tooling from Google Labs | Apache-2.0 (reported) | ~30.2k stars, 22 Dec 2026 |
| LinklyAI/awesome-ai-design-skills https://github.com/LinklyAI/awesome-ai-design-skills | Curated design-skills index with installs | CC0-1.0 | 115 stars, updated 28 Dec 2026 (new; useful index, not authority) |
| a2ui-project/a2ui | A2UI spec, renderers, SDKs | Apache-2.0 | 1.0 Nov 2026 (stars not verified) |
| ag-ui-protocol/ag-ui | AG-UI spec/SDKs | MIT | ~23.6k stars (awesome-ag-ui catalog, Dec 2026) |
| CopilotKit/CopilotKit https://github.com/copilotkit/copilotkit | Agent frontend stack | MIT | ~39.4k stars (catalog, Dec 2026) |
| vercel-labs/json-render | Catalog generative UI (JS) | Apache-2.0 | ~17.5k stars Sep 2026 |
| assistant-ui/assistant-ui https://github.com/assistant-ui/assistant-ui | Chat primitives/runtimes | MIT | ~14k stars (secondary) |
| tambo-ai/tambo https://github.com/tambo-ai/tambo | Generative UI toolkit — **archived** | MIT | ~11.2k stars; cloud shut 31 Oct 2026 |
| shadcn-ui/ui (+ registries/MCP/skill) | Copy-in components, registry protocol | MIT | 713 registries indexed, 61 unavailable (27 Dec 2026 study https://github.com/gtkatakura/takashi/issues/58) |
| Figma MCP (official, hosted https://mcp.figma.com/mcp) | Read design context/variables/Code Connect; write to canvas (paid) | Proprietary service | Help docs https://help.figma.com/hc/en-us/articles/39888612464151-Claude-and-Figma-Set-up-the-MCP-server; seat-based rate limits |
| motiondivision/motion | Animation library | MIT | ~37.5k stars, v15.0.3, 27 Dec 2026 |
| donfungible/awesome-generative-ui; pnutmath/awesome-generative-ui | Generative-UI landscape lists | Varies | Active Dec 2026; unofficial |
| raunofreiberg/interfaces; Web Interface Guidelines | Interface craft rules | — (not verified) | Canonical design-engineering reference |

**Hype/abandoned flags:** Tambo (cloud dead), AI SDK RSC (paused), Thesys docs under /legacy, Visily reportedly shut Oct 2026 (secondary), star counts in skills ecosystem are inflated/fast-moving (one reviewer warns counters "move fast and some are inflated") — installs + recent commits are better signals; always read a skill's SKILL.md/scripts before running it.

---

## 6. Canonical reading (title — author/source, date — takeaway)

1. **Improving frontend design through Skills** — Anthropic Applied AI, 12 Nov 2025 — distributional convergence named; ~400 tokens of direction beats a new model. https://claude.com/blog/improving-frontend-design-through-skills (via secondary citation)
2. **Designing delightful frontends with GPT-5.4** — OpenAI Developers, Mar 2026 (secondary summaries) — design system first, references, hard rules (no purple/dark bias, no cards by default, hero budget), screenshot self-verification. https://developers.openai.com/api/docs/guides/latest-model?model=gpt-5.3-codex (related frontend rules)
3. **LLM UI Smells and How to Avoid Them** — Taylor Finley/birep gist, Oct–Dec 2026; Simon Willison, 7 Dec 2026 — 8 smells, 3 causes, motivated-move rulebook. https://www.developersdigest.tech/blog/llm-ui-smells-avoid-ai-slop-2026
4. **How to Spot AI Slop in Design** — Michael Damoah, Oct 2026 — visual tell catalogue with mockup. https://mikol.design/blog/how-to-spot-ai-slop-in-design/
5. **Why AI-generated websites look the same** — LLM Design Arena, Nov–Dec 2026 — counts, Web Almanac counter-evidence, ban-list limits. https://llmdesignarena.com/guides/why-ai-websites-look-the-same
6. **10 Guidelines for Designing Your Site's AI Chatbots; Less Chat, More Answer; Handmade Designs: The New Trust Signal** — NN/g, 2026 — capability signalling, contextual prompts, scannable answers, human-made as trust. https://www.nngroup.com/articles/?page=11
7. **Guidelines for Human-AI Interaction (18)** — Amershi et al., Microsoft, CHI 2019 + HAX Toolkit — still the most-cited AI UX canon. (via https://ux.detroit3d.com/platforms/ai-interfaces.html)
8. **People + AI Guidebook** — Google PAIR, 2019/2021 + genAI update — mental models, trust, feedback/control, graceful failure.
9. **A2UI 1.0 announcement** — Google, 11 Nov 2026 — catalog model, renderers, adopters. https://developers.googleblog.com/a2ui-10-build-delightful-fast-reliable-agentic-experiences
10. **MCP Apps proposal** — MCP blog (Anthropic/OpenAI/MCP-UI), 21 Nov 2025 — iframe standard rationale + security model. https://blog.modelcontextprotocol.io/posts/2025-11-21-mcp-apps/
11. **AG-UI Protocol: Bridging Agents to Any Front End** — CopilotKit — event model + protocol stack (MCP tools / A2A agents / AG-UI users). https://www.copilotkit.ai/blog/ag-ui-protocol-bridging-agents-to-any-front-end
12. **How Generative AI Is Remaking UI/UX Design** — a16z — design process vs design-to-code vs code-gen; ideation over pixel-pushing. https://a16z.com/how-generative-ai-is-remaking-ui-ux-design/
13. **OpenAI Codex lead on the new shape of product work (Andrew Ambrosino)** — Lenny's Podcast, 28 Jun 2026 — implementation abundant, taste/curation scarce; four tastes (aesthetic/systems/strategic/medium). https://www.lennysnewsletter.com/p/how-i-ai-opus-56-and-sonnet-56-review (related How I AI taste episode, 21 Dec 2026: references > greenfield)
14. **Invisible Details of Interaction Design; Devouring Details** — Rauno Freiberg — craft floor. **Great Animations / Developing Taste** — Emil Kowalski — motion restraint, taste is trained. (via https://learn-ui.com/chapters/people)
15. **Perplexity design breakdown** — 925 Studios, 2026 — citations as trust architecture. https://www.925studios.co/blog/perplexity-design-breakdown
16. **Artifacts and Canvas UX** — Designify, 2026 — split-surface pattern, versioning. https://designify.design/blog/ai-canvas-ux
17. **Command Palette UI Design** — Setproduct, Sep 2026 — anatomy + 10 teardowns. https://www.setproduct.com/blog/command-palette-ui-design-guide

---

## 7. Synthesis for publication

### (a) Evaluation framework: "Composed or Converged?" (original proposal)
Score each dimension 0 (generic/default) / 1 (directed) / 2 (distinctive + justified). Two halves: **Look** (does it read AI-generated?) and **Fit** (does the generative approach match surface/trust?).

**Look dimensions:** 1) Type voice (pairing + hierarchy vs one-sans-everything) 2) Colour conviction (defensible accent, token roles vs indigo/gradient/cream defaults) 3) Layout authorship (content decides structure vs template) 4) Chrome honesty (every badge/eyebrow/pulse communicates state — motivated-move test) 5) Copy specificity (real nouns/numbers vs vacuous verbs; no context leakage) 6) Icon/imagery system (one set, real product visuals vs emoji/sparkles) 7) Motion intent (≤3 purposeful motions, reduced-motion) 8) Craft floor (focus states, keyboard, contrast, empty/loading/error states designed).
**Fit dimensions:** 9) Surface match (chat vs canvas vs inline vs ambient vs palette — is chat earning its place?) 10) Control model (controlled/declarative/open-ended vs trust level) 11) Provenance (citations/tool transparency adjacent to claims) 12) Editability & recovery (partial edit, undo/version, approve/edit/reject, graceful wrongness) 13) Streaming legibility (state phases, stop/regenerate, scroll behaviour) 14) Brand portability (would it survive a different host/theme? catalog quality).
**Blind comparison protocol:** same brief + same data for all variants; strip logos/names; randomise order; 5–8 raters from target audience score Look dimensions from screenshots (5-second + full-page), then task-based Fit scoring on live builds (complete 3 tasks, one error recovery); report median + disagreement, not just mean; include one human-designed control and one undirected-AI control; publish prompts/catalogs/tokens so readers can replicate. Pre-register tell checklist to avoid moving goalposts as defaults rotate.

### (b) Demo concepts — same use case, five approaches
**Use case:** "Plan a 3-day Lisbon trip under €900: flights, hotel, day plan; approve booking." (Rich data, comparison, form, approval, map/chart — exercises every pattern.)
1. **Fixed UI + chat sidebar** (React/shadcn, hand-built screens, AI fills fields) — proves baseline quality ceiling + build cost. Effort: 1–2 days.
2. **A2UI catalog** (custom catalog: FlightCard, HotelCard, DayPlan, BudgetMeter, ApprovalForm; scripted + live agent streams; message inspector visible) — proves brand/trust/portability; show same payload rendered in two themes/hosts. Effort: 1–2 days given existing prototype.
3. **AG-UI/CopilotKit controlled** (frontend tools render same components; shared state budget slider updates agent) — proves state sync + HITL pause. Effort: 1 day.
4. **MCP Apps widget** (iframe app inside a mock host + note it runs in Claude/ChatGPT) — proves bespoke freedom vs a11y/host-chrome cost. Effort: 1 day.
5. **Model-generated code** (Claude Artifact / app-builder output, undirected vs DESIGN.md-directed pair) — proves convergence + direction effect; screenshot both. Effort: hours.
6. **json-render** (same catalog idea, JS) — proves framework-vs-protocol tradeoff vs A2UI. Effort: half day.
Each demo: same data, same tasks, scored with §7a rubric, publish payloads/prompts. The inspector/payload view is your differentiator — readers see *what the agent actually sent*.

### (c) Article / LinkedIn angles
1. **"Your AI product looks AI-generated because nobody made a decision"** — distributional convergence + motivated-move audit, with before/after.
2. **"Chat is a surface, not a strategy"** — canvas/inline/ambient/palette pattern map with exemplars; when chat earns its place.
3. **"The catalog is the new design system"** — A2UI/json-render/controlled components: design teams now design what agents may compose.
4. **"Three ways agents build UI, one decision guide"** — controlled vs declarative vs iframe, by trust/surface/team (demo-backed).
5. **"Taste is curation"** — references + DESIGN.md + critique loops; why first output is never the product (Lenny/Codex + Anthropic/OpenAI guidance).

---

## Could not verify / open questions
- No independent benchmarks for A2UI/AG-UI latency, reliability, or model success rates; adopter lists are vendor claims.
- Thesys C1 current status/pricing (docs under /legacy); Dia browser current state; Claude subscription/design-skill pricing; Cursor/Windsurf pricing — not verified.
- ChatGPT Canvas phase-out (May 2026) from one secondary source — verify with OpenAI before publishing.
- Star counts/pricing are dated secondary snapshots (Nov–Dec 2026) in a fast-moving market; skills-ecosystem stars may be inflated.
- A2UI Android (Jetpack Compose) 1.0 timing and Gemini renderer version lag per secondary reports.
- Accessibility quality of iframe widgets (MCP Apps/Apps SDK) and Thesys primitives — no audits found.
- Field velocity warning: protocol versions, builder pricing, and the tell catalogue itself rotate quarterly; date every claim in publication.

## Sources (selected; full URLs inline above)
Primary: Google Developers Blog A2UI 1.0 (2026-11-11); Google Cloud A2UI component gallery; MCP blog MCP Apps proposal (2025-11-21); OpenAI developers Apps/MCP UI docs; CopilotKit blog + GitHub; Thesys docs; Tambo GitHub; assistant-ui GitHub/docs; json-render GitHub/docs; LangChain frontend docs; Figma help (MCP); Granola site; Cursor changelog.
Secondary/essay: Anthropic skills blog (via citations); LLM Design Arena; PromptPlay; Damoah; Developers Digest (Finley gist); aipatternbook; NN/g index; Designify; 925 Studios; Setproduct; a16z; Lenny's Newsletter; builder/pricing comparisons (aibotradar 2026-11-30, techpost 2026-12-19); skills star trackers (2026-12-22–28). All read via web index 2026-12-28.
