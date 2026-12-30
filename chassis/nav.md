# nav

**What this is**
A Vedic astrology reference skill (`head-pandit`) for agents: sidereal chart
calculus, from nakshatra arithmetic to KP sub-lords. One `SKILL.md` entry point,
seven reference files. Chart-agnostic — no birth data lives here.

**State of things**
Shipped and installed. Every formula re-verified 2026-12-30; five corrections
landed, one contested value left flagged rather than resolved.

**What matters right now**
- The KP sub-lord sequence rotates to the **star lord**, never anchored at Ketu.
  That single bug produced three conflicting answers in one file.
- `strata/verification.yaml` is the record of what was checked and how.

**Where the bodies are**
- Moon moolatrikona band: three ranges circulate, none authoritative. Left
  `[UNCERTAIN]` deliberately — do not "fix" it to one.
- Ashtottari has two nakshatra-block tables that disagree on the starting dasha.
- No live ephemeris is bundled; positions must come from Swiss Ephemeris at run
  time. A reading computed from memory is a bug, not a shortcut.

**Strata**
intent · structure · verification

Spec: chassis 2.0.0 · Last nav update: 2026-12-30 by phone:casey
