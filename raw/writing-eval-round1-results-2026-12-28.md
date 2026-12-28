# Eval results — round 1 (2026-12-28)

5 tasks x 6 mechanism arms, same model, fresh session per arm, identical
fact sheets. 3 blind AI judges (exec / non-technical / skeptical product
leader personas), labels hidden, shuffled per task. NOT a leaderboard:
same model family writes and judges, judges agreed suspiciously often,
n=5 tasks, and every arm already got a rich fact sheet (so the
"supply the material" advantage was given to all arms equally).

## Mean rank (1 = would send first; 15 judge-task rankings)
- D voice samples only: 1.47 — 9 wins, top-2 in 14/15
- B one-line "sound human, be punchy": 1.67 — 5 wins, top-2 in 15/15
- F full stack (notes+structure+fidelity+self-check): 3.20 — 1 win
- C banned-words catalogue: 4.33 — 0 wins
- E structure-first BLUF: 4.73 — 0 wins
- A raw prompt: 5.60 — 0 wins, last or near-last everywhere

Winners by task: T1 B (F for judge 2), T2 B, T3 D, T4 D, T5 D.

## Fidelity axis
- E and F: cleanest, essentially no invented/inflated claims flagged.
- B and D: won on voice, paid in small inventions — "the fix is
  straightforward", "they just tap and pay", "you know my work firsthand",
  "that slot sets the date. We don't." Minor, but exactly the trade-off
  the research predicted: sounds-human vs says-what-I-meant.
- A: longest every task, plus the worst inflation ("scale of the losses
  we're preventing" — pilot result stated as guaranteed prevention).

## Reading
1. Raw prompt is reliably worst. Any instruction beats none.
2. Voice beats rules. Three samples of the writer's own sentences (D) and
   even "be punchy" (B) beat banned-word lists (C) and structure (E).
   C/E/F outputs were correct and clean but scored 2-3/5 on
   sounds-like-a-person: readable, nobody home.
3. Structure alone reads bureaucratic. BLUF put the ask first and still
   ranked 5th — point-first is necessary, not sufficient.
4. The stack (F) is the fidelity winner and mid-pack on sendability.
   Its self-check removed inventions and, apparently, some life.
5. Caveat that may explain D/B: the voice samples were Pranay's own
   punchy style, and judges are the same model family — they may reward
   the register they were trained to prefer. Human spot-check needed
   before claiming this in public.

## Next
- Pranay spot-check: read Task 3 D vs F and Task 1 B vs F, say which
  he would actually send.
- Round 2: named skills pinned by version + PM-spec task with a
  domain-skill arm (pending PM/domain research stream).
- Then article + repo scaffold from results.
