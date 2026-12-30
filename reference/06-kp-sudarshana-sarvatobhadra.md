# 06 — KP System Detail, Sudarshana Chakra, Sarvatobhadra Chakra

All longitudes sidereal (Lahiri default unless a KP chart is being cast — then KP ayanamsa, see 05 §3.3). Sources cited inline; `[UNCERTAIN]` flags where schools differ.

---

## 1. KP system — detail

### 1.1 Inputs
- Sidereal planet/cusp longitudes **computed with the KP ayanamsa** (see 05 §3.3: original Krishnamurti 22°21′50″ @ J1900, or KP-New VP291 — declare which). The sub-lord table is ayanamsa-agnostic (it maps any longitude), but the longitudes fed in are KP-frame.

### 1.2 The three lords of a point
1. **Sign lord:** ruler of the 30° sign containing λ.
2. **Star lord:** ruler of the 13°20′ nakshatra containing λ (`n = ⌊λ/13.3333°⌋`, 0 = Ashwini … 26 = Revati).
3. **Sub-lord:** the nakshatra split into 9 unequal subs proportional to the Vimshottari years, walked in the Vimshottari cycle **Ketu → Venus → Sun → Moon → Mars → Rahu → Jupiter → Saturn → Mercury → (Ketu…)** but **rotated to begin at the star lord** (Σ = 120). Sub width of planet P: `w_P = 800′ × Y_P / 120`.

### 1.3 Sub-span widths (constant) and the rotation rule

Sub **widths** are identical in every nakshatra. The **order is not fixed** — it rotates to start from the star lord, then continues through the Vimshottari cycle. This table is a width reference, not a sequence.

| Lord | Years | Width | | Lord | Years | Width |
|---|---|---|---|---|---|---|
| Ketu | 7 | 0°46′40″ | | Rahu | 18 | 2°00′00″ |
| Venus | 20 | 2°13′20″ | | Jupiter | 16 | 1°46′40″ |
| Sun | 6 | 0°40′00″ | | Saturn | 19 | 2°06′40″ |
| Moon | 10 | 1°06′40″ | | Mercury | 17 | 1°53′20″ |
| Mars | 7 | 0°46′40″ | | | | |

*Arithmetic verified: every width = 800′·(Y/120); Σ = 13°20′ exactly.*

**Rotation:** start the sub sequence at the star lord and walk forward through the cycle. Ashwini / Magha / Mula (Ketu) begin at Ketu; Bharani / P.Phalguni / P.Ashadha (Venus) begin at Venus; Rohini / Hasta / Shravana (Moon) begin at **Moon**; and so on. Only a Ketu-ruled star gives a Ketu-first sequence.

**Algorithm (exact, no lookup needed):**
```
cycle = [Ketu, Venus, Sun, Moon, Mars, Rahu, Jupiter, Saturn, Mercury]
star_start = n × 13°20′
offset = λ − star_start
order = cycle rotated so it begins at lord(n)     # ← the step implementations skip
cum = 0
for P in order:
    cum += 800 × Y_P / 120        # arcminutes
    if offset×60 ≤ cum: sub_lord = P; break
```

### 1.4 Sub-sub-lords
- Same procedure applied recursively inside the sub, proportions from the sub-lord's own Vimshottari years; sequence starts from the **sub-lord** and rotates through the cycle exactly as §1.3 does at star level.
- The natal table has **243 sub-divisions** (9 × 27 nakshatras). **249 is a different scale** — the prashna horary numbers (1–249), which map a querent-chosen number to a zodiac position. The two are routinely conflated; they are not the same table and neither is derived from the other. `[FLAG]`

### 1.5 Worked example (arithmetic verified)
- Point: **λ = 46.4333°** (Taurus 16°26′ — illustrative value).
- Sign: Taurus → sign lord Venus.
- Nakshatra: 46.4333 / 13.3333 = 3.4825 → index 3 = **Rohini** (10°00′–23°20′ Taurus) → **star lord Moon**.
- Star start = 3 × 13°20′ = 40.0000°; offset = 46.4333 − 40 = 6.4333° = 386.0′.
- Subs from the **star lord** (Rohini is the Moon's star → sequence runs Moon, Mars, Rahu, Jupiter, Saturn, Mercury, Ketu, Venus, Sun): Moon 0–66.667′, Mars 66.667–113.333′, Rahu 113.333–233.333′, Jupiter 233.333–340.000′, Saturn 340.000–466.667′ → **sub-lord Saturn** (386 ∈ (340.000, 466.667]).
  Boundary check: Saturn's sub in Rohini = 15°40′00″–17°46′40″ Taurus; 16°26′ falls inside ✓ (agrees with the JHora Rohini boundary table).
- Sub-sub within Saturn's sub (width 126.667′), sequence starting from **Saturn**: Saturn 0–20.056′, Mercury 20.056–38.000′, Ketu 38.000–45.389′, Venus 45.389–66.500′. Offset into Saturn's sub = 386 − 340 = 46.0′ → **sub-sub-lord Venus** (46.0 ∈ (45.389, 66.500]).
- Cross-check: KAT 8 — 46.4333° → Rohini (index 3), star lord Moon, sub-lord Saturn, sub-sub Venus.
- `[FLAG]` This example formerly ran the sequence from Ketu and returned Rahu/Rahu. That is the most common KP implementation bug: the sub sequence is **rotated to the star lord**, never anchored at Ketu.

### 1.6 Ruling planets & CSP (prasna/selection)
- Query moment: day lord, ASC sign lord, ASC star lord, Moon sign lord, Moon star lord (some schools add ASC/Moon sub-lords). CSP: cusp degree → sub-lord → sub-sub-lord; significators = planets occupying the star of that sub-sub-lord + the sub-sub-lord itself; A/B/C classification per KP rules. `[UNCERTAIN]` variants; keep one ruleset.

Sources: KP Readers (K.S. Krishnamurti); JHora KP sub-lord boundary tables (star-based, 243 divisions — Rohini boundaries verified 2026-12-30); KP Astrology Pro & ModernAstro sub-lord tables; Swiss Ephemeris ayanamsa constants (`sweph.h`).

---

## 2. Sudarshana Chakra — three-ring chart

### 2.1 Source
BPHS ch. 74 (VedicPupil manuscript-based translation, cross-checked against AstroCentral's BPHS-74 lesson and vedicastrology.wikidot expositions).

### 2.2 Construction (BPHS 74.4–7)
1. Three concentric circles, each divided into 12 spokes/houses.
2. **Inner ring:** 12 houses from the **Ascendant rasi**; planets by natal rasi (74.5).
3. **Middle ring:** 12 houses from the **Moon's rasi** (74.5).
4. **Outer ring:** 12 houses from the **Sun's rasi** (74.6).
5. Each spoke holds three rasis (one per ring); house subjects identical in all three reckonings (74.7); the 10th keeps its usual subject.
6. Sun auspicious in the 1st house of a ring, malefic elsewhere; malefics in exaltation do not give evil results (74.7).

**Formula:** for reference point R ∈ {Lagna rasi, Moon rasi, Sun rasi}, `house_number(sign X) = ((X − R) mod 12) + 1`.

### 2.3 Use condition (BPHS 74.19–20)
Use only if Sun, Moon and Lagna are in **three distinct rasis**; if two or three share a rasi, judge from the birth chart alone.

### 2.4 Sudarshana Chakra Dasha (SCD)
- **Annual:** year 1 of life = 1st-house dasha, year 2 = 2nd, … year 12 = 12th; repeats (12-year cycle; birthday-to-birthday, 74.21).
- **Monthly:** within each year, month 1 = the year's dasha house, then next, … 12 months (1 solar month = 30° of Sun).
- **Pratyantara:** 2½ days per house segment, vidasha 12½ ghatikas (74.21).
- Corroborate with Ashtakavarga; the 8th-from-X house marks the "death/end" of X's subject (8th from lagna = death of body; 8th from 7th = end of marriage, etc.).

### 2.5 Worked example (any chart: Lagna Virgo, Sun Taurus, Moon Gemini — distinct, so chakra applies)
- Ring 1 (Virgo): bhava 1 = Virgo … bhava 12 = Leo.
- Ring 2 (Gemini): bhava 1 = Gemini … bhava 12 = Taurus.
- Ring 3 (Taurus): bhava 1 = Taurus … bhava 12 = Aries.
- A planet in Capricorn sits in house 5 (from Virgo), 8 (from Gemini), 9 (from Taurus) — judge per ring.

**Uncertainty:** `[UNCERTAIN]` on whether SCD runs from birth date/time or the first birthday; pin the school (BPHS text supports the year-1 = 1st-house; software differs on the anchor moment).

---

## 3. Sarvatobhadra Chakra — 81-square construction & vedha

### 3.1 Sources
Rajavijaya & Horaratna (vedha rules via Vedajyot); modern specs: Jagannatha Hora (chakras page), Drishya Ganit Panchang, ModernAstro.

### 3.2 The grid
- 9×9 = 81 squares.
  1. **16 vowels** in the corner squares from the **northeast corner**, four sets × four corners.
  2. **28 nakshatras begin with Krittika** (not Ashwini), filling the 28 outer vacant squares, 7 per side.
  3. **Tithi groups** — next inner row, 5 per side: Nanda, Bhadra, Jaya, Rikta, Purna (Nanda = tithis 1/6/11, Bhadra 2/7/12, Jaya 3/8/13, Rikta 4/9/14, Purna 5/10/15).
  4. **12 rasis** in the 12 inner squares, starting with **Vrishabha (Taurus)** from the east.
  5. **Weekday → tithi group:** Sunday+Tuesday → Nanda; Monday+Wednesday → Bhadra; Thursday → Jaya; Friday → Rikta; Saturday → Purna.
- Direction convention: east at top/left per school; grid is direction-bearing. `[UNCERTAIN]` on corner orientation/starting vowel (regional schools rotate); content sets are stable.

### 3.3 Vedha (obstruction) rules
- A planet in a nakshatra causes three vedhas: **left, front, right** (Jagannatha Hora: "one straight and two crossward").
- The struck square's content (star, vowel, rasi, tithi group) is "pierced"; the birth points watched: janma nakshatra, lagna rasi, name-initial syllable, janma tithi, janma weekday.
- **Benefic vedha:** Moon, Mercury, Jupiter, Venus. **Malefic vedha:** Sun, Mars, Saturn, Rahu, Ketu. Mercury is malefic with malefics; waning Moon weakened.
- Direction refinement (Drishya Ganit): retrograde → Right, atichari → Left, madhya → Front; Sun/Moon/Rahu/Ketu vedha all three directions.
- Example pairs (Vedajyot): planet in Krittika vedhas Bharani, vowels, Vrishabha, Tula, Shravana, Vishakha, Nanda; planet in Rohini vedhas Ashwini, vowels, Mithuna, consonants, Swati, Abhijit.

### 3.4 Algorithmic construction
```
grid = 9x9
place vowels in corner blocks (NE first, rotating)
place 28 nakshatras (Krittika..Revati + Abhijit) in outer ring, 7 per side, forward
place 5 tithi-groups per side in the next inner ring
place 12 rasis in inner squares (Vrishabha from east, then Mithuna, ..., Mesha)
weekday -> group: Sun/Tue->Nanda, Mon/Wed->Bhadra, Thu->Jaya, Fri->Rikta, Sat->Purna
```

---

## Unresolved uncertainties (one line each)
1. **Sarvatobhadra corner orientation** — starting vowel/NE rotation and east-top vs east-right vary by school; content sets stable.
2. **KP New vs KP Old ayanamsa** — modern tools default to KP-New (VP291); classic Readers use original Krishnamurti (22°21′50″ @ J1900). The sub-lord table itself is ayanamsa-agnostic.
3. **Fixed-star orbs** — no classical authority; 1°/2° modern convention.
4. **SCD pratyantara duration** — 2½ days/12½ ghatikas per BPHS 74.21 vs finer 12-division software variants.
5. **Sarvatobhadra weekday→group map** — attested by Vedajyot, not reproduced line-by-line in JHora public docs; single-source until a second implementation checks.
6. **KP sub-sub sequence start** — sub-lord-anchored is used here (§1.4), matching the star-anchored sub-lord rule; a sign-lord-anchored variant exists in some software. Declare the variant if a chart disagrees.
