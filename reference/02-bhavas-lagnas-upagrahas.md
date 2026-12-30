# 02 — Bhavas, Special Lagnas, Upagrahas

Sidereal longitudes; **ishta-kaala** = time from sunrise to birth in ghatikas (1 ghati = 24 minutes; 2.5 ghatikas/hour).

---

## 1. House systems (bhavas)

| System | Rule | Source / note |
|---|---|---|
| Whole-sign | bhava k = k-th sign from lagna; no cusp math | BPHS usage; the dominant Vedic convention |
| Equal house | `cusp_k = (ASC + (k−1)·30°) mod 360` | classical |
| Sripati | bhava k spans midpoints between adjacent cusps: `[(cusp_{k−1}+cusp_k)/2, (cusp_k+cusp_{k+1})/2)` | Ratnakosha, 11th c. |
| Placidus | iterative; cusp 11/12 at hour angle ⅓/⅔ of the semi-diurnal arc from RAMC; cusp 1 = ASC, 10 = MC | KP uses Placidus; `[UNCERTAIN]` on quadrant handling (off-by-180° trap) |

- Bhava lord = ruler of the sign containing the cusp (or whole sign). House meanings: 1 self, 2 wealth/family/speech, 3 siblings/courage, 4 home/mother, 5 children/romance, 6 enemies/disease, 7 partnership, 8 transformation, 9 dharma/fortune/father, 10 career, 11 gains, 12 expenses/foreign/liberation. Kendra 1/4/7/10 · Panaphara 2/5/8/11 · Apoklima 3/6/9/12.

---

## 2. The Lagna and 7 special lagnas

### 2.1 Lagna (ascendant)
- `λ_ASC = atan2(−cos RAMC, sin RAMC·cos ε + tan φ·sin ε) + 180°` (mod 360, quadrant-tested); RAMC = LMST in degrees. See 05 for GMST/LMST.
- `[FLAG]` off-by-180° is the most common bug; test per hemisphere.

### 2.2 Ishta-kaala
- `ishta ghatikas = (birth clock time − sunrise) hours × 2.5`.
- Example: birth 4 h after sunrise → 10 ghatikas.

### 2.3 Bhava / Hora / Ghati lagnas (one formula, three rates)
- `special_lagna = λ_Sun(at sunrise) + (ishta / ghatikas_per_sign) × 30°`, then mod 360.

| Lagna | Ghatikas per sign | Advance rate |
|---|---|---|
| Bhava Lagna | 5 | 1 sign / 2 h |
| Hora Lagna | 2.5 | 1 sign / 1 h |
| Ghati Lagna | 1 | 1 sign / 24 min |

- Example (ishta 10, sunrise Sun 20°): BL = 20 + 2×30 = **80°**; HL = 20 + 4×30 = **140°**; GL = 20 + 10×30 = **320°**.
- `[UNCERTAIN]` sunrise anchor (Sun's longitude vs rising sign) — pin the school. Verified against AstroShruti (matches rates exactly). (Note: some BPHS commentaries define these from the Sun's position at sunrise; others from the rising sign — say which.)

### 2.4 Sree Lagna
- `SL = GL + (Moon's nakshatra fraction) × 360°`, fraction = `(λ_Moon mod 13°20′)/13°20′`.
- Example: GL 320°, Moon 220° → fraction 0.5 → SL = 140°. `[UNCERTAIN]` on the anchor moment.

### 2.5 Indu Lagna (Dhana Lagna)
- `k = kala(9th lord from Lagna) + kala(9th lord from Moon)`; kala table: **Sun 30, Moon 16, Mars 6, Mercury 8, Jupiter 10, Venus 12, Saturn 1**.
- `Indu Lagna = the (k mod 12)-th sign counted from the Moon's sign, inclusive` (if k mod 12 = 0 → 12).
- Example: Lagna Libra, Moon Taurus → 9th from Libra = Gemini (Mercury, 8); 9th from Taurus = Capricorn (Saturn, 1); k = 9 → 9th from Taurus inclusive = **Capricorn**.
- `[UNCERTAIN]` count-from-Lagna vs count-from-Moon in some editions.

### 2.6 Varnada Lagna
- Count inclusively from **Hora Lagna to Lagna**; if HL is in an odd sign count forward, if even count backward; arrival = Varnada.
- `[UNCERTAIN]` — direction rules print in conflicting forms; verify against the school.

### 2.7 Pranapada
- **Not reproduced** — BPHS defines it via ishta in vighatis and the Sun's longitude, but published construals conflict and none verified authoritative. `[UNCERTAIN]`; flagged, not fabricated.

---

## 3. The 11 Upagrahas

### 3.1 The five Sun-derived (chaya) points — **two conventions, canonical first**

| Point | Canonical (BPHS main print; Sivayan, VedAstro, ShreeKundli, Dekhopanchang, AstroShruti) | Minority commentary recension |
|---|---|---|
| Dhuma | Sun + **133°20′** | Sun + 53°20′ |
| Vyatipata | 360° − Dhuma | 360° − Dhuma |
| Parivesha | Vyatipata + 180° | Vyatipata + 180° |
| Indrachapa | 360° − Parivesha | 360° − Parivesha |
| Upaketu | Indrachapa + 16°40′ | Indrachapa + 16°40′ (`[UNCERTAIN]` 30′–30° variants) |

- **This is a genuine recension split (133°20′ vs 53°20′).** The 133°20′ value is the verified canonical offset (all live software checked 2026-09 uses it); 53°20′ appears in a minority of BPHS commentaries. Never mix conventions in one chart. Name the convention in output.
- Example (illustrative): λ_Sun = 280° → Dhuma = 53°20′; Vyatipata = 306°40′; Parivesha = 126°40′; Indrachapa = 233°20′; Upaketu = 250°.

### 3.2 Gulika / Mandi (time-based) — **the most dangerous table in astrology software**

- Method: divide the day (sunrise→sunset, or night sunset→next sunrise) into **8 equal parts**; Gulika = the ascendant rising at the start of the segment selected by the weekday table. Position = `λ_ASC(moment segment begins)`.

**Day table (Saravali/BPHS print):**

| Weekday | Sun | Mon | Tue | Wed | Thu | Fri | Sat |
|---|---|---|---|---|---|---|---|
| Part of 8 | 7 | 1 | 6 | 5 | 4 | 3 | 2 |

**Second documented table (Bharat Ephemeris / some North-Indian software), cyclic with the others at +1…+4:**

| Weekday | Sun | Mon | Tue | Wed | Thu | Fri | Sat |
|---|---|---|---|---|---|---|---|
| Day segment (0-based) | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Night segment (0-based) | 2 | 1 | 0 | 6 | 5 | 4 | 3 |

- The two tables agree only on Sunday and diverge elsewhere. **Validate against a known-date panchanga before production** (Drik Panchang). `[UNCERTAIN]` — record both, quote the table source with every Gulika output.
- Gulika vs Mandi: conflated in some texts, distinct in others (Mandi sometimes = the 8th/unruled segment; Gulika = Saturn's). Name the school.

### 3.3 Kaala, Mrityu, Ardhaprahara, Yamaghanta
- Same 8-segment machinery, weekday-specific segments (Kaala from the weekday lord cycle; Mrityu sometimes the night counterpart of Kaala). `[UNCERTAIN]` — tables least uniformly printed; always quote the source table.

### 3.4 Reading the upagrahas
- Gulika as a strong malefic point; house and graha it touches carry "grinding" affliction. Dhuma — discontent/separation; Vyatipata — calamity reversals; Parivesha — confusion/illusion; Indrachapa — fluctuating fortune; Upaketu — upheaval/endings. Traditional symbolism only; present with the honesty note.

Sources: BPHS (Santhanam); Saravali; Parasara Jyotish live documentation (Gulika method); Sivayan, VedAstro, ShreeKundli, Dekhopanchang, AstroShruti (Dhuma chain, all +133°20′); AstroShruti (special lagna rates); GHora/JHora tables.
