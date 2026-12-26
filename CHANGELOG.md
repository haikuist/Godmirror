# Changelog

All notable changes to this project are documented here. Format follows Keep a Changelog; versioning follows SemVer.

## [0.1.2] — 2026-12-27

### Added

- GitHub Actions workflow running `python3 scripts/build.py --check` on push and pull request.
- Four-Domain process check for map confirmation.

### Fixed

- Four-Domain Review map confirmation now proceeds to the full report when the user says the map is good or needs no changes; only an explicit request to end stops it.
- Intent labels and output recipes now match across the protocol: companion, dissect, profile, self-review, create, ghostwrite, answer.
- Eval rubric marks Counter-check N/A for companion, answer, and ghostwrite instead of scoring them 0.
- Single-file edition opens with an explicit module-resolution notice; path references no longer ask for files that do not exist.
- Self-review routing separated into light (2 lenses) and deep (4 lenses); README lens-count wording aligned with SKILL.md.
- Agent Skills `name` lowercased to `godmirror`; install paths updated. Public display name and repo remain Godmirror.

## [0.1.1] — 2026-12-26

### Added

- Four-Domain Review: an opt-in, single-session self-review across Mind, Body, Relationships & Meaning, and Vocation (templates/four-domain-review.md).
- SKILL.md routing for explicit Four-Domain requests, a one-time post-answer offer, a hard cap of 8 discovery questions, and the clarifying-question exception.
- 5 Four-Domain Review eval cases (18–22) and process checks.
- examples/04-four-domain-review.md.

### Changed

- Renamed from read-people to Godmirror; old GitHub URL redirects.
- Updated README, ROADMAP, CONTRIBUTING, and build counts: 4 templates, 22 eval cases, 4 examples.
- SKILL.md routes to templates/four-domain-review.md; the self-review template links to the opt-in protocol.

### Design decisions

- Four-Domain Review is a template/protocol, not a 13th lens. It is self-only and opt-in.
- The interview skeleton is adapted from HUMAN 3.0; the raw source file is not vendored. Levels, scores, fixed types, and generic disclaimer sections are not part of the protocol.
- No platform-moderation layer; the host model and platform decide what they serve.

## [0.1.0] — 2026-12-26

### Added

- Core protocol SKILL.md: intent classification, mode selection, on-demand lens routing, on-demand theme routing, evidence discipline, counter-lens rule, memory and person-card rule, output formats.
- 12 lens cards: Freud, Lacan, Jung, Klein, Adler, Goffman, Berne, Wittgenstein, Nietzsche, Foucault, Fromm, Han.
- 4 modes: dark, realist, optimistic, reversal.
- 4 theme packs with index: T01 Desire & Shame, T02 Inferiority, T03 Self-Harm (with real-time risk protocol), T04 Revenge.
- 3 templates: person card, self-review, creator.
- 17 eval cases and 3 before/after examples.
- Single-file builder scripts/build.py and generated dist/Godmirror.skill.md.
- MIT license; Chinese README and English README.

### Design decisions

- No platform-moderation layer, no platform branches, no "safe edition" fallback. The skill stays runtime-agnostic.
- Core protocol and all modules are in English; only the READMEs are bilingual.
- Theme packs load only when relevant and may use the user's explicit vocabulary.
- Modes are user-selected and never auto-balanced.
