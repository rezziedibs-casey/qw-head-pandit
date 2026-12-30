# 03 — Jaimini Karakas, Arudhas, Dashas

All longitudes sidereal. Where a rule prints in two forms, both are given with `[UNCERTAIN]` — pin the school, and declare the school in output.

---

## 1. Jaimini karakas

### 1.1 Chara karakas (7)
- Rank Sun…Saturn (nodes excluded in most schools) by **degrees within the sign (0–30), descending**: 1st Atmakaraka (AK), 2nd Amatyakaraka (AmK), 3rd Bhratrikaraka (BK), 4th Matrikaraka (MK), 5th Putrakaraka (PK), 6th Gnatikaraka (GK), 7th Darakaraka (DK).
- `[UNCERTAIN]`: (a) nodes in/out; (b) rank by in-sign degrees vs absolute longitude (they disagree across signs; classical texts support in-sign).
- Example (illustrative): Saturn 29°, Jupiter 25°, Moon 20°, Mercury 15°, Sun 10°, Mars 5°, Venus 3° → AK Saturn, AmK Jupiter, BK Moon, MK Mercury, PK Sun, GK Mars, DK Venus.

### 1.2 Sthira karakas (8)
- Same roles by a fixed-reference rule (sign-degree/nakshatra-pada/navamsa-degree basis depending on commentary) rather than the in-sign ranking. `[UNCERTAIN]` — the exact fixed basis is not uniformly stated; pin the commentary.

### 1.3 Karakamsha
- `Karakamsha sign = navamsa sign of the AK` (apply the D9 rule to λ_AK). Jaimini lagna = navamsa-lagna counted from Karakamsha.
- Example: AK Saturn at 29° Cancer: n = ⌊29/3.3333⌋ = 8; Cancer (movable) → start Cancer + 8 = **Pisces**.

---

## 2. Arudhas (Jaimini padas)

### 2.1 The 12 arudha padas A1–A12
- Let the house's sign be S and its lord be in sign L; `n = (L − S) mod 12`; count n signs **from L** → P. (Counting from S instead returns L itself — a common transcription slip; the target is measured from the LORD.)
- **Exception:** if P = S (lord in own house case n=0... count lands back on S) or P = 7th from S → take the **10th from P** instead.
- Apply to each of the 12 houses: A1 (AL), A2 (Dhana pada), A3, …, A10 (Rajya pada), A11 (Labha pada), A12 (Upapada UL).
- Example: Lagna Aries (S=1), Mars in Leo (L=5): n=4 → count 4 from Leo = **Sagittarius** = AL. If Mars in Aries itself: n=0 → P = Aries = S → exception → 10th from Aries = **Capricorn**.
- `[UNCERTAIN]`: nodes-as-lords edge cases; whole-sign vs bhava-degree basis.

### 2.2 Upapada (UL)
- `Upapada = arudha of the 12th house` (with the exception rule). Marriage/spouse manifestation.
- Example: 12th = Pisces (S=12), lord Jupiter in Cancer (L=4): n = (4−12) mod 12 = 4; count 4 signs from the **lord** Cancer → P = **Scorpio**. Exception check on P: Scorpio ≠ Pisces (S) and Scorpio ≠ Virgo (the 7th from Pisces) → no exception → **UL = Scorpio**. (GrahaSutra live source verified the same counting method.)

---

## 3. Dasha systems — balance at birth (universal)

- Moon nakshatra `N`; fraction elapsed `e = (λ_Moon mod 13°20′)/13°20′`; **balance = (1 − e) × years(lord of N)**; standard year = 360 days (12 months = 360; 360 days).
- KAT: Moon 220° (Anuradha, Saturn lord 19y): e = 0.5 → **9y6m Saturn** ✓.
- Pattern test: Moon 78.45° (Ardra, Rahu lord 18y): e = 0.88375 → **2.09y Rahu** ✓ (any chart with that Moon yields the same).

### 3.1 Vimshottari (120y) — default
- Sequence: Ketu 7 · Venus 20 · Sun 6 · Moon 10 · Mars 7 · Rahu 18 · Jupiter 16 · Saturn 19 · Mercury 17. Σ = 120 ✓.
- Nakshatra lords repeat Ketu, Venus, Sun, Moon, Mars, Rahu, Jupiter, Saturn, Mercury ×3.
- Antardasha: `AD = (MD × lord_years)/120`; Pratyantardasha: `PD = (MD × AD × PD_lord)/120²`.
- Example: Saturn×Venus AD = 19×20/120 = **3y2m**; Saturn×Venus×Rahu PD = 19·20·18/14400 = **5m21d**.

### 3.2 Ashtottari (108y) — conditional
- Sun 6 · Moon 15 · Mars 8 · Mercury 17 · Saturn 10 · Jupiter 19 · Rahu 12 · Venus 21. Σ = 108 ✓. Ketu excluded.
- **Nakshatra blocks (JHora/Ardra-anchored grouping — use one consistent table):** Sun: Ardra/Punarvasu/Pushya/Ashlesha; Moon: Magha/P.Phalguni/U.Phalguni; Mars: Hasta/Chitra/Swati/Vishakha; Mercury: Anuradha/Jyeshtha/Mula; Saturn: P.Ashadha/U.Ashadha/Shravana; Jupiter: Dhanishta/Shatabhisha/P.Bhadrapada; Rahu: U.Bhadrapada/Revati/Ashwini/Bharani.
  - Alternative table in circulation (Krittika-anchored triads): Sun: Krittika/U.Phalguni/U.Ashadha; Moon: Rohini/Hasta/Shravana; Mars: Mrigashira/Chitra/Dhanishta; Mercury: Ardra/Swati/Shatabhisha; Saturn: Punarvasu/Vishakha/P.Bhadrapada; Jupiter: Pushya/Anuradha/U.Bhadrapada; Rahu: Ashlesha/Jyeshtha/Revati; Venus: Ashwini/Magha/Mula.
  - **The tables disagree on which dasha starts at birth — declare the table with every Ashtottari output.**
- Balance = prorated over the WHOLE block (3 nakshatras = 40°, 4 = 53°20′), not one nakshatra.
- Applicability: Rahu in kendra/trikona from lagna lord, or per paksha rules. `[UNCERTAIN]` on the day/night order rule.

### 3.3 Yogini (36y)
- Mangala 1 · Pingala 2 · Dhanya 3 · Bhramari 4 · Bhadrika 5 · Ulka 6 · Siddha 7 · Sankata 8. Σ = 36 ✓. Ketu none.
- Start: `(nakshatra_no + 3) mod 8`, remainder 0 → Sankata (AstroShruti). Balance = fraction of nakshatra × first yogini years. AD: `child = parent × yogini_years/36`.
- `[UNCERTAIN]` — some texts use longitude groups instead of nakshatra count; pin the canon.

### 3.4 Kalachakra
- Keyed to Moon's nakshatra **pada** (3°20′ slice); Savya (forward) / Apsavya (reverse) triads: Ashwini–Bharani–Krittika Savya; Rohini–Mrigashira–Ardra Apsavya; repeating.
- Sign lords' years: Sun 5 · Moon 21 · Mars 7 · Mercury 9 · Jupiter 10 · Venus 16 · Saturn 4. Cycle paramayus = 100/85/83/86 depending on wheel. Deha (first sign) / Jeeva (last sign) poles; Apsavya swaps them.
- `[UNCERTAIN]` — full wheel layouts differ between sources; paramayus is a cycle length, not a lifespan.

### 3.5 Chara (Jaimini)
- Anchor **Lagna rashi**; odd-footed → forward, even → reverse. Duration per sign = count from the sign to its lord (two counting schools: minus-one vs inclusive; lord in own sign → 12y; exalted +1y, debilitated −1y in one translation).
- Example (declared convention): Aries lagna, Mars in Leo → duration 4 (minus-one) or 5 (inclusive) years — **declare the school; software differs by 1y/sign.**
- `[UNCERTAIN]`: start sign (Lagna vs Karakamsa); dual-lord Scorpio/Aquarius resolution.

### 3.6 Narayana
- Anchor: stronger of Lagna / 7th-house rashi; duration = count to its lord; sequence per pada-krama (movable forward; fixed/dual irregular counts). `[UNCERTAIN]` — the pada-krama step rules vary between schools (Sanjay Rath vs others); declare the edition. Cycle commonly totals 144y.

### 3.7 Shoola (Ayur timing)
- BPHS 46.181: starts from the stronger of 2nd/8th from lagna; odd forward / even reverse; years = Sthira years (movable 7, fixed 8, dual 9). `[UNCERTAIN]` — modern algorithmic variants (anchor 8th-house rashi, count-to-lord) are contemporary choices, not the classical verse.

### 3.8 Trikona
- Starts from strongest of 1/5/9 trines to lagna; thereafter like Chara (odd forward/even reverse), years count-to-lord. (BPHS 46.183.)

### 3.9 Drigdasha
- Aspect-keyed (drishti) rather than sign-sequence. Sripati method: planets aspecting the lagna in 7 divisions, each 7 years. `[UNCERTAIN]` — lineages differ; verify against a named text before use.

### 3.10 Sthira dasha
- Fixed years 7/8/9 (movable/fixed/dual); cycle = 96y; starts from the Brahma-graha sign (BPHS 46.169).

### 3.11 Mudda (annual / Tajika) dasha
- Runs 12 sign periods within the Tajika year from the **Varsha Lagna**; sized by count-to-lord OR proportional N/12-of-year — **software differs**; state the convention. See 05.

Sources: Jaimini Upadesa Sutras (Sareen); BPHS ch. 46; Raman (Varshaphala/Dashas); JHora; AstroShruti (Ashtottari/Yogini specifics); Tempora (Chara/Shoola); Hindu Calculator (Kalachakra/Chara); VedicPupil (BPHS 46 verse reads).
