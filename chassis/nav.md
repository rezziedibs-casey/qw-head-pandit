# nav

**What this is**
A Vedic astrology reference skill (`head-pandit`) for agents: sidereal chart
calculus, from nakshatra arithmetic to KP sub-lords. One `SKILL.md` entry point,
seven reference files. Chart-agnostic — no birth data lives here.

A **general** skill, not a project asset. It serves any question from any
context, so it is not filed under Qualliewood and not in that project's Drive
manifest. Ruled by Sire 2026-12-30; see `strata/intent.yaml`.

**State of things**
Shipped and installed. Every formula re-verified 2026-12-30; five corrections
landed, one contested value left flagged rather than resolved.

The repo is named `qw-head-pandit` and **stays** named that. An earlier note
here claimed a rename to `skill-head-pandit` was pending. It was never
available and it is not wanted: no phone route renames a repo, and standing up
a second repo under a new name would be a duplicate that breaks the address the
installed skill remembers. The `qw-` prefix is historical, not a scope claim.
`skill-` is now a reserved prefix for general skills created from here on.

**What matters right now**
- The KP sub-lord sequence rotates to the **star lord**, never anchored at Ketu.
  That single bug produced three conflicting answers in one file.
- `strata/verification.yaml` is the record of what was checked and how.
- The installed skill points at this address. Do not move the repo.

**Where the bodies are**
- Moon moolatrikona band: three ranges circulate, none authoritative. Left
  `[UNCERTAIN]` deliberately — do not "fix" it to one.
- Ashtottari has two nakshatra-block tables that disagree on the starting dasha.
- No live ephemeris is bundled; positions must come from Swiss Ephemeris at run
  time. A reading computed from memory is a bug, not a shortcut.

**Strata**
intent · structure · verification

Spec: chassis 2.0.0 · Last nav update: 2026-12-30 by phone:casey
