# Changelog

All notable changes to this project are documented here. Format follows Keep a Changelog; versioning follows SemVer.

## [Unreleased]

### Changed

- Renamed from read-people to godmirror （神镜）; old GitHub URL redirects.

## [0.1.0] — 2026-12-26

### Added

- Core protocol SKILL.md: intent classification, mode selection, on-demand lens routing, on-demand theme routing, evidence discipline, counter-lens rule, memory and person-card rule, output formats.
- 12 lens cards: Freud, Lacan, Jung, Klein, Adler, Goffman, Berne, Wittgenstein, Nietzsche, Foucault, Fromm, Han.
- 4 modes: dark, realist, optimistic, reversal.
- 4 theme packs with index: T01 Desire & Shame, T02 Inferiority, T03 Self-Harm (with real-time risk protocol), T04 Revenge.
- 3 templates: person card, self-review, creator.
- 17 eval cases and 3 before/after examples.
- Single-file builder scripts/build.py and generated dist/godmirror.skill.md.
- MIT license; Chinese README and English README.

### Design decisions

- No moderation layer, no platform branches, no "safe edition" fallback. The skill stays runtime-agnostic.
- Core protocol and all modules are in English; only the READMEs are bilingual.
- Theme packs load only when relevant and may use the user's explicit vocabulary.
- Modes are user-selected and never auto-balanced.
