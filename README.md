# head-pandit

A Vedic astrology skill for agents. Sidereal (nirayana) chart calculus, Lahiri
ayanamsa by default, with every contested value flagged rather than smoothed over.

Install address: `github.com/rezziedibs-casey/qw-head-pandit`

## What is here

```
SKILL.md                      entry point: calculation protocol, ten court functions
reference/00-INDEX.md         conventions, [UNCERTAIN]/[FLAG] legend, 10 known-answer tests
reference/01-grahas-*.md      grahas, dignities, the 16 vargas
reference/02-bhavas-*.md      house systems, 7 special lagnas, 11 upagrahas
reference/03-jaimini-*.md     karakas, arudhas, every dasha system
reference/04-panchanga-*.md   panchanga, shadbala, ashtakavarga, yogas
reference/05-tajika-*.md      Tajika, 35 sahams, KP, astronomy constants, fixed stars
reference/06-kp-*.md          KP sub-lords, Sudarshana, Sarvatobhadra
chassis/                      project memory: nav, manifest, strata, events
```

## The design rule that matters

Nothing here is invented to fill a gap. A formula that prints in two forms carries
both with `[UNCERTAIN]` and names the sources, so an agent declares the school it
used instead of silently mixing two. A rule that cannot be verified is omitted and
said to be omitted.

The skill is chart-agnostic: no person's birth data appears anywhere in it.

## Verification

Re-checked 2026-12-30 against JHora KP sub-lord tables, Swiss Ephemeris constants,
and fixed-star coordinates recomputed from RA/Dec. Five corrections landed, one
contested value deliberately left open, and two of the reviewer's own findings were
rejected as wrong. Full record: `chassis/strata/verification.yaml`.

## Astrology is not validated science

Planetary positions here are computed astronomy. Dashas, yogas, sahams and fixed-star
meanings are traditional symbolic frameworks. The skill requires an honesty note at
the end of every reading, and forbids fear-based framing.
