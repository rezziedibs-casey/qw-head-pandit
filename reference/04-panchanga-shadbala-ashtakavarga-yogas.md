# 04 — Panchanga, Shadbala, Ashtakavarga, Yogas

Sidereal longitudes; Sun = S, Moon = M.

---

## 1. Panchanga (five limbs)

### 1.1 Tithi
- `tithi = ⌊(M − S) mod 360 / 12°⌋ + 1`; 1–15 Shukla (Purnima at 15), 16–30 Krishna (Amavasya at 30).

### 1.2 Vara (weekday)
- `W = (⌊JD + 0.5⌋ + 1) mod 7`, 0 = Sunday … 6 = Saturday. KAT: JD 2451544.5 → Saturday ✓.

### 1.3 Nakshatra
- `N = ⌊M / 13°20′⌋ + 1`; pada = 4 × 3°20′. (28th Abhijit used in muhurta only.)

### 1.4 Yoga (27)
- `Y = ⌊(S + M) / 13°20′⌋ + 1` (sum, not difference). List: Vishkambha, Priti, Ayushman, Saubhagya, Shobhana, Atiganda, Sukarma, Dhriti, Shula, Ganda, Vriddhi, Dhruva, Vyaghata, Harshana, Vajra, Siddhi, Vyatipata, Variyan, Parigha, Shiva, Siddha, Sadhya, Shubha, Shukla, Brahma, Indra, Vaidhriti.
- `[UNCERTAIN]` — some editions spell/double-count Vyatipata/Vaidhriti; re-verify against a printed panchanga.

### 1.5 Karana
- `k = ⌊(M − S) mod 360 / 6°⌋`; 0–55 moveable cycle Bava/Balava/Kaulava/Taitila/Gara/Vanija/Vishti (7 × 8 = 56); 56–59 fixed Shakuni/Chatushpada/Naga/Kimstughna. 60 total.
- Example: E=170° → k=28 → Bava.

### 1.6 Tara bala (9 taras)
- `t = (day_nakshatra − birth_nakshatra) mod 27`; `tara = (t mod 9) + 1`: 1 Janma, 2 Sampat, 3 Vipat, 4 Kshema, 5 Pratyari, 6 Sadhaka, 7 Naidhana/Vadha, 8 Mitra, 9 Parama-Mitra. Favourable: Sampat/Kshema/Sadhaka/Mitra/Parama-Mitra; unfavourable: Vipat/Pratyari/Naidhana; Janma neutral.
- `[UNCERTAIN]` on Janma's classification and some names (Sampat/Saṁpāt) by region.

### 1.7 Chandrashtama
- Transit Moon in the **8th sign from natal Moon** = Chandrashtama day (inauspicious); some schools add 4th & 12th from Moon. `[UNCERTAIN]` on the set.

---

## 2. Shadbala (six-fold strength)

`Shadbala = Sthana + Dig + Kala + Cheshta + Naisargika + Drik` (shashtiamsas; 1 sign = 60).

### 2.1 Sthana Bala (positional)
- **Uchcha:** 60 at exaltation → linear to 20 at debilitation: `20 + 40×(d/180°)`, d = elongation from debilitation point (0–180).
- **Saptavargaja:** sum over chosen vargas: exalted/own/moolatrikona 30, friendly 22.5, neutral 15, inimical 7.5; cap 60. `[UNCERTAIN]` on varga set.
- **Ojayugma:** 15 (or 7.5 partial) for odd/even sign+navamsa gender configurations. `[UNCERTAIN]`.
- **Kendra:** 60 in 1/4/7/10; 30/15/7.5 gradations by house class per school. `[UNCERTAIN]`.
- **Drekkana:** 15/7.5 by drekkana-kendra placement. `[UNCERTAIN]`.

### 2.2 Dig Bala (directional)
- Directional houses: Sun/Mars → 10th; Jupiter/Mercury → 1st; Saturn → 7th; Moon/Venus → 4th.
- `Digbala = 60 × (1 − |Δ|/180°)`, Δ = separation from the directional point.

### 2.3 Kala Bala (temporal)
- **Nathonnatha:** Sun 60 at mid-day → 0 at midnight (hour-angle linear); Moon mirror.
- **Paksha:** benefics 60 at Purnima → 0 at Amavasya; malefics reverse; Moon per its own arc.
- **Tribhaga/Varsha/Masa/Dina/Hora:** table-driven small awards. `[UNCERTAIN]` — not closed-form; use BPHS tables.

### 2.4 Cheshta Bala
- From apparent speed ratio and vakr/ati-vakra state; max 60 at full retrograde speed. `[UNCERTAIN]` on the normalization.

### 2.5 Naisargika Bala
- Fixed ratio 7:6:5:4:3:2:1 × 60/7: **Sun 60.00, Moon 51.43, Venus 42.86, Jupiter 34.29, Mercury 25.71, Mars 17.14, Saturn 8.57** (Σ = 240 ✓).

### 2.6 Drik Bala
- Rashi drishti (full 7th; ¾ 5th/9th; ½ 4th/8th/12th) of the 7 grahas on houses/planets; benefics add, malefics subtract. `[UNCERTAIN]` weights by school.

### 2.7 Vimshopaka
- `Vimshopaka = (Sthana×5 + Dig×2 + Kala×3 + Cheshta×4 + Naisargika×1 + Drik×2)/Σ`; scaled to 20 points; ≥12–20 strong. `[UNCERTAIN]` on the Kala weight (3 vs 1 in some editions).

### 2.8 Avasthas (states)
- Jagradadi (3): from relative shadbala. Baladi (10): from degrees traversed in sign. Lajjitadi (12): bodily states. Dipadi (12): by nakshatra-pada position. All `[UNCERTAIN]` at exact degree cuts — tables, not closed forms.

### 2.9 Ishta / Phalita
- Benefic/malefic residues of the strength total; Ishta > Phalita favourable for a matter. `[UNCERTAIN]` on exact residual math.

---

## 3. Ashtakavarga

### 3.1 Bhinnashtakavarga & Sarvashtakavarga
- Each of 8 sources (7 grahas + Lagna) contributes bindus per the classical contribution tables.
- Totals: **Sun 48, Moon 49, Mars 39, Mercury 54, Jupiter 56, Venus 52, Saturn 39, Lagna 48**; 7-planet SAV = **337**; with Lagna = **385** ✓ (Σ check: 48+49+39+54+56+52+39 = 337).
- `[UNCERTAIN]` per-sign table variants; keep one edition.

### 3.2 Kakshyas
- Each sign → 12 kakshyas of 2°30′; lords run Vimshottari order starting from the sign's lord. Transit timing granularity.

### 3.3 Trikona Shodhana (I reduction)
- Work each trinal group (1/5/9, 2/6/10, 3/7/11, 4/8/12):
  - (a) unequal → subtract smallest from all three;
  - (b) one zero → no reduction;
  - (c) two zeros → eliminate all three;
  - (d) all equal → eliminate the group.
- Example: (5,4,5) → (1,0,1); (3,4,0) → unchanged; (5,0,0) → (0,0,0); (3,3,3) → (0,0,0). (Raman, Ashtakavarga System.)

### 3.4 Ekadhipatya Shodhana (II reduction)
- For the 10 dual-owned signs, O = occupied sign, U = other sign of the same lord:
  - No reduction if planets in both, or either sign has 0 bindus.
  - One occupied: O > U → eliminate U; O < U → set U = O; O = U → eliminate U.
  - Both unoccupied: equal → eliminate both; unequal → larger = smaller.
- Example: Mars owns Aries+Scorpio; Aries occupied 5, Scorpio 8 → set Scorpio = 5.

### 3.5 Bhava Ashtakavarga (BAV)
- Derived from SAV by summing sign bindus per house counting; transit judgement per house. `[UNCERTAIN]` — the mapping is procedural in Raman; reproduce from his tables.

### 3.6 Red/black dot convention
- Red dots = bindus received (benefic strength); black = subtractive/malefic counts. A transit is strong through high-dot signs, weak through low-dot. Bookkeeping convention — keep consistent within one printed system. `[UNCERTAIN]`.

---

## 4. Major yoga formations (natal)

- **Panchamahapurusha:** own/exalted planet in kendra from Lagna — Mars→Ruchaka, Mercury→Bhadra, Jupiter→Hamsa, Venus→Malavya, Saturn→Sasa.
- **Nabhasa (32):** Asraya (4: all planets in movable/fixed/dual), Dala (2: odd/even), Akriti (20: shapes — Gada, Sakata, Vihaga, Shringataka, Hala…), Sankhya (6: sign counts — Gola, Shakata…). `[UNCERTAIN]` — Akriti list is table-driven in BPHS; use a named table.
- **Raja:** kendra-lord + trikona-lord (esp. 9th) in kendra/trikona conjunction/exchange/aspect; 5th lord in kendra; dharma-karmadhipati (9th+10th lords together).
- **Dhana:** 2nd & 11th lords associated; 5th & 9th; 2nd in 11th; 11th lord in kendra; 5th lord in 2nd.
- **Kemadruma:** Moon with nothing in 2nd/12th from it, not conjunct (Sun excluded by some) → poverty/misery; cancelled by kendra Moon or Jupiter/Venus/Mercury aspect. `[UNCERTAIN]` rescue rules.
- **Vipareeta Raja:** dusthana lords (6/8/12) in own/exaltation, in kendra, or exchanged → benefic results from bad places. `[UNCERTAIN]` orb.
- **Parivartana:** mutual exchange of sign lords; strong in kendra/trikona pairs.
- **Gajakesari:** Jupiter in kendra (1/4/7/10) from Moon (or Lagna).
- **Budhaditya:** Sun + Mercury conjunct (Mercury not combust in classical reading).
- **Chandra-Mangala:** Moon + Mars conjunct or mutual aspect.
- **Sunapha/Anapha/Durudhara:** planets in 2nd from Moon (Sunapha), 12th (Anapha), both (Durudhara); Sun and nodes excluded in most schools.
- **Lakshmi:** Lagna-lord + 5th-lord + 9th-lord connected in kendra/trikona. `[UNCERTAIN]` — multiple modern definitions; cite yours.
- **Saraswati:** Jupiter + Venus + Mercury in kendra/trikona from Lagna or Moon.
- **Adhi:** benefics (Ju/Ve/Me) in 6/7/8 from Moon.
- **Amala:** benefic in 10th from Lagna or Moon.
- **Neecha Bhanga:** debilitated planet cancelled when: dispositor exalted/own/moolatrikona; dispositor in kendra from Lagna/Moon; planet in kendra from Lagna; planet in own navamsa; or sign exchange with dispositor. Add 1 point per condition; treat as OR with school weightings.

### Yoga orb conventions
Same-sign vs degree orbs `[UNCERTAIN]`; state the convention with every automated verdict.

Sources: BPHS; Saravali; Phaladeepika; Raman (Ashtakavarga System); JHora tables; VedAstro (panchanga/Tajika); AstroShruti (tara/panchanga notes).
