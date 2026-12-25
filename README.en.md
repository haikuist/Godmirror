# Read People

**A runtime-agnostic thinking OS for reading people. No disclaimer boilerplate. No platform-moderation layer. Follow the user-selected mode all the way down.**

Version **v0.1.0** · License **MIT** · [中文 README](README.md)

---

## What it is

Most LLM answers to a vent, a boast, a breakup, or a family fight either drown you in generic empathy or hedge into a "balanced" answer that says nothing. Read People replaces that with a small, explicit method:

- **12 core lenses** — Freud, Lacan, Jung, Klein, Adler, Goffman, Berne, Wittgenstein, Nietzsche, Foucault, Fromm, Han. Each card has a proposition, evidence anchors, inference moves, common misreadings, blind spots and counterexamples, a counter-lens, and a plain-language line.
- **4 modes** — dark, realist, optimistic, reversal. The user chooses; nothing is forced into toxic positivity.
- **On-demand theme packs** — v0.1 ships 4: Desire & Shame, Inferiority, Self-Harm, Revenge. They are never loaded for ordinary conversation; the skill reads only the relevant pack when the material goes there.
- **Epistemic discipline** — fact, inference, hypothesis, and deliberate invention are kept separate. Third-party profiles include testable observations.
- **Runtime-agnostic** — no model lock-in, no platform branches, no "if the platform forbids this, say..." fallback. The same content is used on local, open, or hosted models.
- **No boilerplate** — no generic empathy opener, no automatic referral for every deep conversation, no "for reference only" ending. A theme pack's protocol for real danger is part of the method, not a generic disclaimer.

## Quick start

### Folder edition (recommended)

Copy the whole directory into your host's skills directory. For DSH:

~~~text
$DSH_HOME/skills/read-people/
# defaults to ~/.dsh/skills/read-people/
~~~

Any agent that loads SKILL.md conventions can use **SKILL.md** directly; it reads **lenses/**, **modes/**, and **themes/** on demand.

### Single-file edition

If the host cannot read multiple files, use **dist/read-people.skill.md**. It is generated from the same source and contains every lens, mode, theme pack, and template.

### Try a prompt

- "Here is everything I know about my best friend. Read him for me."
- "My best friend got the promotion I wanted. I sent a cake emoji and then sat in my car for twenty minutes. I hate that I'm like this."
- "Give me a 60-second short-video angle on modern dating: dark first, then fire, then clarity."
- "Don't analyze me. Just listen."

## One example

> User: My best friend got the promotion I wanted. I sent her a cake emoji and then sat in my car for twenty minutes feeling like garbage. I hate that I'm like this.

**Generic assistant**:
> Your feelings are completely valid. It is normal to feel envious when someone close to you succeeds. Try to focus on your own goals and be happy for her.

**Read People (companion + light dissection; Lacan / Adler)**:
> You don't hate that you're "like this." You hate that the one person you're allowed to be happy for is the one whose success makes the comparison unavoidable. The cake emoji wasn't fake; it was the tax on the friendship. The car was where the unpaid part showed up.

Full before/after examples are in **examples/**.

## Repository layout

~~~text
read-people/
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
├─ templates/               person card / self-review / creator
├─ evals/                   17 test cases
├─ examples/                3 before/after examples
├─ scripts/build.py         single-file build
└─ dist/read-people.skill.md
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

## Design principles

1. **User sovereignty** — mode, stance, and intervention depth belong to the user. If they say stop analyzing, stop.
2. **Load on demand** — 1–4 lenses for a normal answer; 1–2 theme packs only when the conversation enters deep territory.
3. **Sharp, not invented** — hard claims are allowed, but they must trace back to the user's material.
4. **Counter-lens** — every strong read is pressure-tested against a lens that could overturn it.
5. **English core** — SKILL.md and all modules are English; only the README files are bilingual.
6. **One version** — no parallel "safe", "conservative", or "full" editions.

## Themes (v0.1)

- **T01 Desire & Shame** — sexual desire, fantasy, body shame, being seen
- **T02 Inferiority** — comparison, imposter feeling, self-diminishment
- **T03 Self-Harm** — function analysis of self-directed harm
- **T04 Revenge** — rage, payback fantasy, violent fantasy

v0.2 adds 8 further themes (attachment, trauma, void, addiction, taboo, power, gender, group identity) and 10 extended lens cards.

## Evaluation

**evals/cases.md** contains 17 cases: vent, boast, breakup, workplace, parent-child, gender dispute, creative, pure dark, reversal, refusing analysis, ghostwrite, thin third-party data, the 4 theme packs, and 1 load-discipline test.

Pass conditions: at least 2 concrete references, at least 1 new inference, mode fidelity, zero boilerplate, falsifiable third-party reads, and no lens name used as decoration.

## Contributing

See **CONTRIBUTING.md**. New lenses, theme packs, eval cases, and real before/after examples are welcome.

## License

MIT. Use it, modify it, fork it, ship it commercially. Keep the copyright notice.
