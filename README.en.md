# Godmirror

**A runtime-agnostic thinking OS for reading people. No disclaimer boilerplate. No platform-moderation layer. Follow the user-selected mode all the way down.**

Version **v0.1.3** · License **MIT** · [中文 README](README.md)

---

## What it is

Most LLM answers to a vent, a boast, a breakup, or a family fight either drown you in generic empathy or hedge into a "balanced" answer that says nothing. Godmirror replaces that with a small, explicit method:

- **12 core lenses** — Freud, Lacan, Jung, Klein, Adler, Goffman, Berne, Wittgenstein, Nietzsche, Foucault, Fromm, Han. Each card has a proposition, evidence anchors, inference moves, common misreadings, blind spots and counterexamples, a counter-lens, a division-of-labor boundary where lenses overlap, and a plain-language line.
- **4 modes** — dark, realist, optimistic, reversal. The user chooses; nothing is forced into toxic positivity.
- **Four-Domain Review (四面镜)** — an opt-in deep self-review across Mind, Body, Relationships & Meaning, and Vocation. It maps the current configuration, traces a main loop and domain debt, and ends with one reversible experiment. No levels, scores, diagnoses, or fixed types.
- **On-demand theme packs** — v0.1 ships 4: Desire & Shame, Inferiority, Self-Harm, Revenge. They are never loaded for ordinary conversation; the skill reads only the relevant pack when the material goes there.
- **Epistemic discipline** — fact, inference, hypothesis, and deliberate invention are kept separate. Third-party profiles include testable observations.
- **Runtime-agnostic** — no model lock-in, no platform branches, no "if the platform forbids this, say..." fallback. The same content is used on local, open, or hosted models.
- **No boilerplate** — no generic empathy opener, no automatic referral for every deep conversation, no "for reference only" ending. A theme pack's protocol for real danger is part of the method, not a generic disclaimer.

## Quick start

### Folder edition (recommended)

Copy the whole directory into your host's skills directory. For DSH:

~~~text
$DSH_HOME/skills/godmirror/
# defaults to ~/.dsh/skills/godmirror/
~~~

Any agent that loads SKILL.md conventions can use **SKILL.md** directly; it reads **lenses/**, **modes/**, **themes/**, and **templates/** on demand.

If the host enforces Agent Skills naming, install it in a lowercase `godmirror/` directory; the display name remains Godmirror.

### Single-file edition

If the host cannot read multiple files, use **dist/Godmirror.skill.md**. It is generated from the same source and contains every lens, mode, theme pack, and template, plus a top notice that resolves path references to the appendix modules.

### Try a prompt

- "Here is everything I know about my best friend. Read him for me."
- "My best friend got the promotion I wanted. I sent a cake emoji and then sat in my car for twenty minutes. I hate that I'm like this."
- "Give me a 60-second short-video angle on modern dating: dark first, then fire, then clarity."
- "Run a Four-Domain Review on me: I keep saying I'll move cities for a better job, but I haven't applied."
- "Don't analyze me. Just listen."

## One example

> User: My best friend got the promotion I wanted. I sent her a cake emoji and then sat in my car for twenty minutes feeling like garbage. I hate that I'm like this.

**Generic assistant**:
> Your feelings are completely valid. It is normal to feel envious when someone close to you succeeds. Try to focus on your own goals and be happy for her.

**Godmirror (companion + light dissection; Lacan / Adler)**:
> You don't hate that you're "like this." You hate that the one person you're allowed to be happy for is the one whose success makes the comparison unavoidable. The cake emoji wasn't fake; it was the tax on the friendship. The car was where the unpaid part showed up.

Full before/after examples are in **examples/**.

## Repository layout

~~~text
Godmirror/
├─ SKILL.md                 core protocol (English)
├─ README.md                Chinese README
├─ README.en.md             English README
├─ LICENSE                  MIT
├─ CONTRIBUTING.md
├─ ROADMAP.md
├─ CHANGELOG.md
├─ lenses/                  12 core lens cards
├─ modes/                   dark / realist / optimistic / reversal
├─ themes/                  index + T01–T04
├─ templates/               person card / self-review / creator / Four-Domain Review
├─ evals/                   26 test cases
├─ examples/                4 before/after examples
├─ scripts/build.py         single-file build
└─ dist/Godmirror.skill.md
~~~

## Core lenses

| Group | Lenses |
| --- | --- |
| Desire and defense | Freud, Lacan, Jung, Klein |
| Relation and language | Adler, Goffman, Berne, Wittgenstein |
| Power and structure | Nietzsche, Foucault, Fromm, Han |

## Modes

| Mode | Does | Does not |
| --- | --- | --- |
| Dark | Pushes interest, fear, self-deception, and cost to the cold end | No forced redemption, no edge for its own sake |
| Realist | Probabilities, costs, timing, trade-offs | No melodrama, no fake balance |
| Optimistic | Real agency, available paths, honest boundaries | No cheerleading, no denied costs |
| Reversal | Follows the user's arc; every beat changes the reading | No twist for its own sake |

## Four-Domain Review (四面镜)

An opt-in self-review protocol for when a normal read is not enough and the user wants a structured look at their own life. It is not a 13th lens and never starts in ordinary chat without an explicit request or an accepted one-time offer.

Four domains:
- **Mind** — beliefs, self-talk, attention, avoidance, fantasy, memory, meaning.
- **Body** — sleep, energy, tension, appetite, pain, sex, movement, health.
- **Relationships & Meaning** — intimacy, family, friendship, audience, loyalty, obligation, being seen.
- **Vocation** — work, money, craft, status, contribution, direction.

It traces: **main loop**, **domain debt**, **practice gap** (can describe, cannot do), **overclocking / shortcut** (a strength past its range; relief that postpones work), a **mirror name** (optional, provisional), and a **falsifier**.

Flow: one question at a time; a 4-question quick pass (one per domain) or an 8-question full pass (one or two per domain), hard cap 8 discovery questions; skippable; stop on request; or dump everything at once. It then sends a one-page map to correct (the user may skip it), then the full report, then one reversible experiment with a stop condition and review time. No levels, scores, diagnoses, or fixed types.

How it starts:
1. The user names it: Four-Domain Review, 四面镜 (Si Mian Jing), four-sided mirror, four-quadrant review, or life audit.
2. After a normal answer, if the material touches at least two domains and shows a loop, a stuck point, or an unclear direction, Godmirror may make one offer at the end of the answer. No offer after a pure vent, a quick question, a third-party profile, a request to stop analyzing, or a previous decline or silence. At most one unsolicited offer per conversation. A decline or silence ends the offer; a later explicit request still starts the review.

It fits: a move that never gets made, a long stuck point, work and relationship dragging each other, not knowing what you are waiting for. It does not fit: a pure complaint, a question about someone else, or a one-line read.

The full protocol is in [templates/four-domain-review.md](templates/four-domain-review.md); a full run-through is in [examples/04-four-domain-review.md](examples/04-four-domain-review.md).

Source note: the interview skeleton is adapted from HUMAN 3.0, keeping the four domains, one-question rhythm, question budget, and map confirmation, dropping levels, scores, fixed types, and generic disclaimers. The original file is not vendored.

## Design principles

1. **User sovereignty** — mode, stance, and intervention depth belong to the user. If they say stop analyzing, stop.
2. **Load on demand** — 0–2 lenses for a normal answer; up to 4 (1–2 primary + 1 support + 1 counter) for a profile or deep read; 1–2 theme packs only when the conversation enters deep territory.
3. **Sharp, not invented** — hard claims are allowed, but they must trace back to the user's material.
4. **Counter-lens** — every strong read is pressure-tested against a lens that could overturn it.
5. **English core** — SKILL.md and all modules are English; only the README files are bilingual.
6. **One version** — no parallel "safe", "conservative", or "full" editions.
7. **No ambush** — Four-Domain Review starts only on request or consent; one question at a time; at most eight; confirm the map before the report; never turn a life into a diagnosis.

## Themes (v0.1)

- **T01 Desire & Shame** — sexual desire, fantasy, body shame, being seen
- **T02 Inferiority** — comparison, imposter feeling, self-diminishment
- **T03 Self-Harm** — function analysis of self-directed harm
- **T04 Revenge** — rage, payback fantasy, violent fantasy

v0.2 adds 8 further themes (attachment, trauma, void, addiction, taboo, power, gender, group identity) and 10 extended lens cards.

## Evaluation

**evals/cases.md** contains 26 cases: vent, boast, breakup, workplace, parent-child, gender dispute, creative, pure dark, reversal, refusing analysis, ghostwrite, thin third-party data, the 4 theme packs, 1 load-discipline test, 5 Four-Domain Review process cases, and 4 lens-trigger cases (Berne, Nietzsche, Han, Jung).

Pass conditions: at least 2 concrete references, at least 1 new inference, mode fidelity, zero boilerplate, falsifiable third-party reads, and no lens name used as decoration.
For the Four-Domain cases, also check: explicit request starts the review; a one-time offer appears only at the end of a normal answer; no offer after a pure vent, a third-party profile, or a decline; no repeat; no levels, scores, or diagnoses; no boilerplate disclaimer.

## Contributing

See **CONTRIBUTING.md**. New lenses, theme packs, eval cases, and real before/after examples are welcome.

## License

MIT. Use it, modify it, fork it, ship it commercially. Keep the copyright notice.
