# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is not a software project — it's a collection of text-based whodunit murder-mystery cases (`*.md` files) designed to be played interactively, with an AI acting as game master. Existing cases are written in German, but the format is not tied to any language — new cases may be authored in English or otherwise, following the same structure. There is no build, lint, or test tooling; all work here is content authoring and editing of case files.

- `Instructions Whodunnit.md` — the authoritative framework spec: game concept, win/loss conditions, core AI rules, mechanics (locations, people, items), the required file structure for a case, design principles, and a pre-completion checklist. **Read this file in full before creating or editing any case file.**

## Working on case files

Each case file is a single Markdown document combining a system instruction block and the case data, following this structure (see `Instructions Whodunnit.md` §5 for the full template — the section headers there are given in German, but the same skeleton applies regardless of the case's language):

```
# SYSTEM INSTRUCTION: MYSTERY GAME MASTER
## ROLE & TONE / RULES FOR THE AI / GAME START / MOVEMENT & NAVIGATION / SOLUTION CHECK
---
# CASE: [Title]
## Start (+ ### Win condition)
## LOCATIONS (### per location: description, people present, visible items, exits)
## PEOPLE (### per person: role, description, statements, reveal phases, alibi, secret, trigger)
## ITEMS (### per item: whereabouts, description, actions)
## SOLUTION (never shown to the player: culprit, motive, backstory, sequence of events, alibi structure, confession requirements, how clues are reached, red herrings)
```

Key constraints when authoring or editing a case (full detail in `Instructions Whodunnit.md`):

- All content must live in the case's own file — the game-master AI is not allowed to invent evidence, people, rooms, or items beyond what's written there.
- Reveal triggers must be precise and tied to concrete player actions (e.g. "when the player shows her the family photo"), never vague ("when pressured").
- Central clues must come from multi-step interrogation of a knowledgeable character, revealed in stages — not purely from physical evidence collection.
- Include at least two plausible red herrings (motive without means, means without follow-through, suspicious-but-unrelated secrets, forensic gaps).
- Dead ends are allowed and encouraged, but no essential clue may be locked behind one — always leave an alternative path.
- Maintain a consistent alibi matrix; no statement should accidentally clear the actual culprit.
- Descriptions are kept terse and investigative rather than literary, addressed directly to the player, with no emojis. Existing German cases follow §8 of `Instructions Whodunnit.md` (generic masculine, "du" address); a case in another language should adopt that language's natural equivalent rather than copying German-specific conventions verbatim.
- Before considering a new case finished, run through the checklist in `Instructions Whodunnit.md` §7 (roles assigned, confession requirements derivable and reachable via defined actions, precise reveal triggers, consistent alibis, dead ends non-blocking, no phantom references, dry-run solvability).

## Playing/testing a case

To act as game master for a case, treat the entire file's contents as the system prompt and follow its embedded `REGELN FÜR DIE KI` exactly — in particular, never break character, never invent content outside the file, and never volunteer the solution or a list of possible actions.
