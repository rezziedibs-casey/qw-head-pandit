# Head Pandit — Reference Library Index

**Skill:** head-pandit · **All longitudes sidereal (nirayana)** unless explicitly marked tropical.
**Master rule:** every birth-chart calculation MUST be in verified sidereal structure (Lahiri ayanamsa default). Unverifiable = unusable. This library is chart-agnostic: no person's data ever appears.

---

## Files in this library

| File | Contents |
|---|---|
| `00-INDEX.md` | This file: conventions, uncertainty legend, known-answer tests, verification protocol, sources |
| `01-grahas-dignities-vargas.md` | 9 grahas: longitude, nakshatra+pada, dignity/exaltation/debilitation table, friendship table, retrograde, combustion thresholds, apparent speed, declination · all 16 vargas + vargottama |
| `02-bhavas-lagnas-upagrahas.md` | House systems (whole-sign/equal/Sripati/Placidus), house lords · Lagna + 7 special lagnas · all 11 upagrahas (both Gulika conventions, both Dhuma-family conventions) |
| `03-jaimini-dashas.md` | Jaimini: 7 chara karakas, 8 sthira karakas, A1–A12 arudhas, Upapada, Karakamsha · all dasha systems (Vimshottari, Ashtottari, Yogini, Kalachakra, Chara, Narayana, Shoola, Trikona, Drig, Mudda) |
| `04-panchanga-shadbala-ashtakavarga-yogas.md` | Panchanga (tithi, vara, nakshatra, yoga, karana, tara, chandrashtama) · Shadbala + Vimshopaka + Avasthas · Ashtakavarga incl. reductions · major yoga formations |
| `05-tajika-sahams-kp-astronomy-stars.md` | Tajika/Varshaphala annual chart, Muntha, Year Lord, 16 annual yogas, full 35-Saham table · KP sub-lords (canonical star-based) · astronomy constants (JD, GMST, ayanamsa values, sunrise, ascendant formula) · fixed-star protocol with verified J2000 table |
| `06-kp-sudarshana-sarvatobhadra.md` | KP system detail (sub-lord algorithm with worked example, sub-sub-lords, ruling planets, CSP) · Sudarshana Chakra (3-ring) + Sudarshana Chakra Dasha · Sarvatobhadra Chakra (81-square) + vedha |

---

## Conventions (apply everywhere)

1. `λ_sid = (λ_trop − Ayanamsa) mod 360` — the master transform. Ayanamsa default **Lahiri** (Chitrapaksha). Declare KP/Raman/etc. explicitly when used; never mix schools in one chart.
2. Nakshatra: 27 × 13°20′ from Ashwini (0° Aries). Pada = 3°20′ divisions. `N = ⌊λ/13°20′⌋ + 1`, `pada = ⌊(λ mod 13°20′)/3°20′⌋ + 1`, floor consistently at boundaries.
3. Degrees in sign vs absolute longitude: state which. Karaka ranking and arudha counting use in-sign degrees / whole signs respectively.
4. Date/time math: Julian Day per Meeus; dasha "year" = 360 days for balance calculations (standard Vedic convention; note when using 365.2425 d as in Jagannatha Hora).
5. **Uncertainty legend:**
   - `[UNCERTAIN]` = contested between schools/texts or implementation-dependent → resolve against a named source, pin the school, and SAY the school in output.
   - `[FLAG]` = known application pitfall (off-by-180° quadrant, table recension split, boundary floor).
   - Nothing is ever fabricated. If a formula cannot be verified (e.g., Pranapada), it is omitted and flagged, never invented.

---

## Known-Answer Tests (run before trusting any new computation path)

1. JD(2000-01-01 12:00 UT) = 2451545.0 ✓
2. Weekday(JD 2451544.5) = Saturday ✓
3. Lahiri ayanamsa: 2025 ≈ 24°12′; 1992-06-03 ≈ 23°44′ (values per IAE / Swiss Eph; check the ayanamsa for the chart's date against the 05 table before use)
4. Moon 220° → Anuradha, pada 3, balance = 9y6m Saturn (Vimshottari)
5. Moon Gemini 18°27′ (78.45°) → Ardra pada 4, balance = 2.09y Rahu — pattern test only; apply to whatever chart is being computed
6. Navamsa of Scorpio 10° = Libra; vargottama check: `sign(D9) == sign(D1)` for the planet
7. Vimshottari Σ = 120 · Ashtottari Σ = 108 · Yogini Σ = 36 · Ashtakavarga 7-planet = 337, with Lagna = 385
8. KP sub-lord: point at 46.4333° sidereal (Taurus 16°26′) → nakshatra Rohini (index 3), star lord Moon, sub-lord = **Saturn**, sub-sub = **Venus** (canonical star-based, sequence rotated to the star lord; see 06 §1.5). A Ketu-anchored sequence gives Rahu here — that is the bug this KAT catches.
9. Sun formula self-check: mean motion 360/365.25636 = 0.9856473°/day
10. Sarvatobhadra/Sudarshana: constructed from the same varga tables, verify against D1/D9/D12 rows directly

Any change to a formula → re-run KATs 1–10.

---

## Verification Protocol (mandated by the skill)

- Two independent sources before a formula enters output; if only one source exists, mark `[UNCERTAIN]` with the source named.
- Live ephemeris FIRST for any transit/current-sky question (Swiss Ephemeris / verified sidereal API). Never answer from memory or estimates. If unavailable → say so plainly, give the method, offer retry.
- Recompute every time. Never carry a position forward from an earlier reading without re-verification.
- If a new computation contradicts an earlier reading → state the correction explicitly and own it.
- Birth data (date/time/place) never leaves the private chart document; refer to it by name, never by repeating the data; never stored in long-term memory.

---

## SOURCES (canonical — cite by short name)

1. **BPHS** — Brhat Parashara Hora Shastra, tr. R. Santhanam, Ranjan, 1992 (dashas, vargas, upagrahas, strengths, yogas, arudha)
2. **Saravali** — Kalyana Varma, tr. R. Santhanam (nakshatra/tithi/yoga/karana, Mandi, prasna)
3. **Phaladeepika** — Mantreswara, tr. G.C. Sharma, Sagar (hora, yogas, bhavas)
4. **Jaimini Upadesa Sutras** — tr. S.S. Sareen, Sagar (karakas, arudha, upapada)
5. **Surya Siddhanta** — tr. E. Burgess, 1860 (mean motions, lagna-sputa)
6. **KP Readers** — K.S. Krishnamurti (Placidus cusps, sub-lords, ruling planets, KP ayanamsa)
7. **Meeus** — Jean Meeus, Astronomical Algorithms, 2nd ed., 1998 (JD, sidereal time, Sun/Moon/node series)
8. **IAE** — Indian Astronomical Ephemeris, Positional Astronomy Centre, Kolkata (Lahiri ayanamsa, planetary tables)
9. **Raman HPA** — B.V. Raman, Hindu Predictive Astrology (Raman ayanamsa, digbala)
10. **Raman Varshaphala** — B.V. Raman, Varshaphala or the Hindu Progressed Horoscope, 13th ed. (Tajika, sahams, muntha)
11. **Ashtakavarga** — B.V. Raman, Ashtakavarga System of Prediction (Trikona/Ekadhipatya shodhana)
12. **Lahiri** — N.C. Lahiri, Advance Ephemeris / Ayanamsa tables
13. **JHora** — P.V.R. Narasimha Rao, Jagannatha Hora (software de-facto varga/upagraha/dasha standard)
14. **Newcomb** — Tables of the Sun (precession constants)
15. **NOAA** — General Solar Position Calculations (sunrise/sunset)
16. **Drik Panchang** — live panchanga & Gulika-kala (verification target)
17. **Ernst Wilhelm** — Graha Sutras (Vimshottari methodology)
18. **Sanjay Rath** — Narayana dasha method and allied Jaimini works

Live verification (2026-09): AstroShruti (special lagnas rates, Ashtottari/Yogini, Dhuma chain), Sivayan (Dhuma +133°20′), VedAstro (sahams, Tajika, Dhuma), ShreeKundli & Dekhopanchang (Dhuma chain), Parasara Jyotish (Gulika method), GrahaSutra (Upapada), Jagannath Hora blog (Arudha).

Re-verification (2026-12-30): KP sub-lord rotation + Rohini boundaries and the 243-vs-249 distinction against JHora KP sub-lord reference tables; fixed-star J2000 longitudes recomputed from equatorial coordinates (11 of 12 confirmed, Rigel corrected); Upapada counting re-derived against the file's own arudha example; moolatrikona ranges flagged as recension-dependent.
