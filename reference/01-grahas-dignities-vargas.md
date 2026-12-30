# 01 — Grahas, Dignities, Vargas

Sidereal (nirayana) longitudes throughout. Default ayanamsa **Lahiri**; see 05 for ayanamsa values and the sidereal transform.

---

## 1. The Nine Grahas — core calculations

### 1.1 Sidereal longitude → sign, degree, nakshatra, pada
- `rashi = ⌊λ_sid / 30°⌋ + 1` (1 = Aries … 12 = Pisces); degree in sign = `λ_sid mod 30°`.
- `N = ⌊λ_sid / 13°20′⌋ + 1` (1 = Ashwini … 27 = Revati); `pada = ⌊(λ_sid mod 13°20′) / 3°20′⌋ + 1`.
- Boundaries: use floor consistently; at exact multiples of 13°20′ the nakshatra is the NEXT one by floor convention — pin it per school.
- Sun, Moon, Mercury, Venus, Mars, Jupiter, Saturn = 7 grahas; Rahu (mean node) & Ketu (opposite point) = shadow planets, always retrograde.

### 1.2 Exaltation / debilitation / moolatrikona / own signs (canonical table)

| Graha | Exalted at | Debilitated at | Moolatrikona | Own signs |
|---|---|---|---|---|
| Sun | 10° Aries | 10° Libra | Leo 0°–20° | Leo |
| Moon | 3° Taurus | 3° Scorpio | Taurus — genuinely contested: 3°–30°, 4°–30° and 3°–20° all circulate (the last aligns the band with Rohini pada 1–3). `[UNCERTAIN]` pin the edition; do not treat any one as canonical. | Cancer |
| Mars | 28° Capricorn | 28° Cancer | Aries 0°–12° | Aries, Scorpio |
| Mercury | 15° Virgo | 15° Pisces | Virgo 15°–20° *(var: 16° start)* | Gemini, Virgo |
| Jupiter | 5° Cancer | 5° Capricorn | Sagittarius 0°–10° | Sagittarius, Pisces |
| Venus | 27° Pisces | 27° Virgo | Libra 0°–15° | Taurus, Libra |
| Saturn | 20° Libra | 20° Aries | Aquarius 0°–20° | Capricorn, Aquarius |

- Dignity ranking (high → low): exalted > moolatrikona > own > friendly > neutral > enemy > debilitated.
- Neecha Bhanga (cancellation of debilitation) — see yogas file §4.

### 1.3 Friendship table (natural, BPHS)

| Graha | Friends | Enemies | Neutral |
|---|---|---|---|
| Sun | Moon, Mars, Jupiter | Venus, Saturn | Mercury |
| Moon | Sun, Mercury | — | Mars, Jupiter, Venus, Saturn |
| Mars | Sun, Moon, Jupiter | Mercury | Venus, Saturn |
| Mercury | Sun, Venus | Moon | Mars, Jupiter, Saturn |
| Jupiter | Sun, Moon, Mars | Mercury, Venus | Saturn |
| Venus | Mercury, Saturn | Sun, Moon | Mars, Jupiter |
| Saturn | Mercury, Venus | Sun, Moon, Mars | Jupiter |

### 1.4 Retrograde (vakri)
- Apparent geocentric longitude λ(t): retrograde when `λ(t+1d) − λ(t) < 0` (mod 360). Rahu/Ketu always retrograde. Sun/Moon never.
- Never infer retrograde from memory — compute from the ephemeris.

### 1.5 Combustion thresholds (from Sun; BPHS; `[UNCERTAIN]` on Moon/secondary sets)

| Planet | Combust within | Note |
|---|---|---|
| Moon | (never per BPHS) | at new moon it is amavasya, not combust |
| Mars | 17° | |
| Mercury | 12° (8° if retrograde) | some texts: full combustion 3° |
| Jupiter | 11° | |
| Venus | 10° (8° if retrograde) | some texts: full combustion 4° |
| Saturn | 15° | |

- Separation is the short-way arc from the Sun, mod 360.

### 1.6 Apparent speed & declination
- Apparent speed: `ω = λ_true(t+1d) − λ_true(t)` °/day (signed). Typical: Moon +11.8…+15.2, Sun +0.95…+1.02, Mercury −1.5…+2.4, Venus −1.2…+1.2, Mars −0.8…+0.8, Jupiter −0.21…+0.22, Saturn −0.13…+0.14, node −0.0529829.
- Mean daily motions: Sun 0.9856473 · Moon 13.1763599 · Mars 0.5240334 · Mercury 4.0923388 · Jupiter 0.0830911 · Venus 1.6021302 · Saturn 0.0334979.
- Declination: `δ = arcsin(sin λ_trop × sin ε)`, ε = 23.4392911° − 0.0130042°·T. **Use tropical longitude** (λ_sid + A) — declination is physical, not zodiacal.

---

## 2. The 16 Vargas (divisional charts)

General: part size = 30°/n. The D9-family start-sign rules use: **movable → same sign, fixed → 9th from it, dual → 5th from it**, then `sign = (start + ⌊λ_in_sign/part⌋) mod 12`. `[UNCERTAIN]` where schools differ — see each line.

| Varga | Name | Part | Rule (start + count) | Flag |
|---|---|---|---|---|
| D1 | Rashi | 30° | — | — |
| D2 | Hora | 15° | Odd sign: 0–15° Leo / 15–30° Cancer; even: 0–15° Cancer / 15–30° Leo | — |
| D3 | Drekkana | 10° | parts → same, 5th, 9th from the sign | — |
| D4 | Chaturthamsa | 7°30′ | parts → same, 4th, 7th, 10th | — |
| D7 | Saptamsa | 4°17′09″ | odd → same sign; even → 7th from it | — |
| D9 | Navamsa | 3°20′ | movable same / fixed 9th / dual 5th | — |
| D10 | Dasamsa | 3° | movable same / fixed 9th / dual 7th | `[UNCERTAIN]` fixed/dual rule least consistent |
| D12 | Dwadasamsa | 2°30′ | navamsa pattern | `[UNCERTAIN]` start variants |
| D16 | Shodasamsa | 1°52′30″ | navamsa pattern | `[UNCERTAIN]` start variants |
| D20 | Vimsamsa | 1°30′ | navamsa pattern | `[UNCERTAIN]` |
| D24 | Chaturvimsamsa | 1°15′ | navamsa pattern | `[UNCERTAIN]` |
| D27 | Bhamsa | 1°06′40″ | 27 parts map to the 27 nakshatras from the sign's own nakshatra; target sign = the nakshatra's sign | — |
| D30 | Trimsamsa | 1° | per-planet table (e.g. Mercury odd signs: 0–5 Mars, 5–10 Saturn, 10–18 Jupiter, 18–25 Venus, 25–30 Mercury; even signs reverse) | `[UNCERTAIN]` table ordering |
| D40 | Khavedamsa | 0°45′ | navamsa pattern | `[UNCERTAIN]` |
| D45 | Akshavedamsa | 0°40′ | navamsa pattern | `[UNCERTAIN]` |
| D60 | Shashtiamsa | 0°30′ | 60 parts, parity-based start | `[UNCERTAIN]` two printed forms |
| D5 (opt) | Panchamsa | 6° | odd from same, even from 9th | `[UNCERTAIN]` |
| D6 (opt) | Shashthamsa | 5° | from 7th from the sign (some odd same/even 7th) | `[UNCERTAIN]` |
| D8 (opt) | Ashtamsa | 3°45′ | — | `[UNCERTAIN]` |

- **Vargottama**: `sign(D9) == sign(D1)` for a planet — strengthened dignity.
- Note: the classical "16 vargas" use D7 (Saptamsa); D6 (Shashthamsa) is a separate division sometimes combined in software sets. State the set used.

### Worked examples
- D9: λ = 220° (Scorpio 10°): n = ⌊10/3.3333⌋ = 3; Scorpio fixed → start = Cancer; Cancer + 3 = **Libra** ✓ (KAT 6).
- D10: λ = 15°30′ Gemini: n = ⌊15.5/3⌋ = 5; Gemini dual → start = Sagittarius; 9 + 5 = 14 mod 12 = **Taurus**.
- D7: λ = 20° Taurus (even): n = ⌊20/4.2857⌋ = 4; start = 7th from Taurus = Scorpio; 8 + 4 = 12 → **Pisces**.
- D2: λ = 10° Aries (odd) → **Leo**.

---

## 3. Practical dignity read (applied to any chart)

For each graha report: sign + degree, nakshatra + pada + lord, dignity (exalted/moolatrikona/own/friendly/neutral/enemy/debilitated), retrograde?, combust?, vargottama in D9, and varga presence (class of the 16 vargas occupied). Keep the same structure for lagna, special lagnas and upagrahas.

Sources: BPHS; Saravali; Phaladeepika; JHora tables (de-facto software standard). Flag differences accordingly.
