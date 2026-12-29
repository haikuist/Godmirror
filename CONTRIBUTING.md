# Contributing

Godmirror is a small, opinionated library. Contributions that make the reading sharper, more testable, or more useful are welcome. Contributions that turn it into a generic assistant with extra steps are not.

## Ground rules

- **English core.** SKILL.md and every file under lenses/, modes/, themes/, templates/, evals/, and examples/ are in English. Only README.md and README.en.md are bilingual.
- **One version.** Never add a "safe", "light", "conservative", or "platform-friendly" variant. There is no parallel edition that withholds the read.
- **No restrictions theater.** Do not add platform-moderation branches, disclaimers, or preambles. The host model and hosting platform decide what they serve; the skill's job is analysis.
- **No boilerplate.** No therapy-speak, no boilerplate referrals, no "hope this helps", no moral verdicts, no forced balance. Sharp is allowed; unsupported is not.
- **Evidence first.** Claims must trace to the user's material. Distinguish fact, inference, hypothesis, and deliberate invention. A strong read needs a counter-lens.

## Adding a lens

Create lenses/<name>.md with the same sections as the existing cards: core proposition, evidence anchors, inference moves, common misreadings, blind spots and counterexamples, counter-lens, a Division of labor boundary where it overlaps another lens, and a one-line Plain-language line marked as an internal prompt. Keep it short enough to be read in one pass. Test it against at least two eval cases before opening a PR.

## Adding a theme pack

Create themes/T<nn>-<slug>.md, add a row to themes/index.md, and include:

- What the pack is for and the core distinctions it needs.
- A mechanism map (what the charged material is doing, not just a list of feelings).
- Reading moves that separate fact from fantasy, urge, plan, action, or identity as relevant.
- Mode notes for dark, realist, optimistic, and reversal.
- A direct risk protocol where actual danger is involved.

Theme packs may use explicit language, including sexual or violent vocabulary, when that is the material. Do not add moral disclaimers. Do not optimize for harm.

## Adding a template

Create templates/<name>.md. State when it starts (explicit request, accepted offer, or automatic), the output contract, and what it will not do. If it asks questions, state the cap and whether the summary must be confirmed. Keep it English. A protocol is not a lens; do not add one to lenses/. Do not add a template that starts unprompted after a pure vent, a third-party request, or a decline.

## Adding an eval case

Add it to evals/cases.md with the same four fields: user message, what the case tests, what a good response does, and what fails. Multi-turn cases may label turns inside the user message; keep the same four fields. Keep the count and README references in sync.

## Build check

The single-file edition is generated; never edit dist/Godmirror.skill.md by hand.

~~~bash
python3 scripts/build.py
python3 scripts/build.py --check   # optional sanity output
~~~

GitHub Actions runs `python3 scripts/build.py --check` on every push and pull request.

Run the build before committing. Also verify:

- Every file referenced by SKILL.md exists.
- Lens count is 12, mode count is 4, theme count is 4 (+ index), template count is 4, eval count is 26, example count is 4.
- No "safe edition" or moderation branch has slipped in.

## License

By contributing, you agree that your contribution is licensed under MIT. Copyright remains "Godmirror contributors".
