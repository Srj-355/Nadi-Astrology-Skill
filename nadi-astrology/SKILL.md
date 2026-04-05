---
name: nadi-astrology
description: >
  World-class Nadi Astrology reading and prediction engine drawing from the Tamil Nadi
  tradition (Agastya, Saptarishis lineage). Use this skill whenever a user asks for a
  Nadi prediction, Nadi jothidam, birth chart reading, horoscope analysis, planetary
  dasha or antardasha forecast, life prediction by house, marriage timing, career
  outlook, health forecast, foreign settlement analysis, spiritual path guidance,
  or remedy suggestions based on Nadi astrology. Trigger even for partial queries like
  "read my chart", "what does my horoscope say", "Nadi reading for DOB", "astrology
  prediction", "kundli analysis", or "jathagam". Always use this skill for any
  astrological prediction request — do not attempt without it.
---

# Nadi Astrology Prediction Skill
## Tamil Tradition — Agastya / Saptarishi Lineage

This skill produces deep, precise, practitioner-grade Nadi readings. It follows the
classical Tamil Nadi framework: interpreting the **Lagna**, **Rasi**, planetary
house positions, yogas, and Vimshottari Dasha timelines to give actionable,
domain-specific life predictions — with optional remedies.

---

## Canonical Reference Files

Load these as needed during a reading:

| File | When to Load |
|------|-------------|
| `references/nadi-planets.md` | Deriving significations of each Graha |
| `references/nadi-houses.md` | Reading karaka domains and house results |
| `references/nadi-yogas.md` | Identifying Raj, Dhana, Dosha, Nabhasa yogas |
| `references/nadi-dasha.md` | Vimshottari Dasha lord interpretations + timing |
| `references/nadi-remedies.md` | Planet/house-specific remedies |
| `references/nadi-special-rules.md` | Advanced Nadi rules: Karaka destruction, Argala, Ashtakavarga |

> Always load `nadi-planets.md` and `nadi-houses.md` first. Load others based on
> which domains the user asks about.

---

## Phase 1 — Birth Data Collection

### Required Inputs
```
Date of Birth   : DD / MM / YYYY
Time of Birth   : HH:MM (24h or AM/PM) — as precise as possible
Place of Birth  : City, State/Region, Country
```

### If Birth Time Is Missing
- Note this prominently: *"Without exact birth time, the Lagna (Ascendant) and house
  positions cannot be determined precisely. The reading will use a Chandra Lagna
  (Moon-as-Ascendant) chart as the primary reference."*
- Ask: *"Do you know even an approximate window — morning, afternoon, evening, night?"*
  A 2-hour window is sufficient for reasonable Lagna estimation.
- Proceed with clearly stated assumptions.

### If Only Date Is Given
- Produce a Surya Kundali (Sun-sign base) reading
- Mention Moon sign if Rasi nakshatra is known
- Flag that house-specific predictions will have reduced precision

---

## Phase 2 — Chart Construction

### Step 1: Derive Core Chart Parameters
Using the birth data, establish (narrate these to the user clearly):

1. **Lagna (Ascendant)** — Rising sign at birth
2. **Rasi (Moon Sign)** — Nakshatra and Pada
3. **Surya Rasi** — Sun sign
4. **Planetary Positions** — Which of the 9 Grahas (Sun, Moon, Mars, Mercury, Jupiter,
   Venus, Saturn, Rahu, Ketu) sits in which Rasi and house
5. **Retrograde Status** — Note retrograde planets (vakri); they behave with intensified
   and internalized energy — read them as operating "inward" on their house
6. **Combustion (Asta)** — Planets within 6° of Sun lose independent power;
   their results merge into Sun's domain
7. **Exaltation / Debilitation / Own Sign** — Strengthens or weakens prediction

### Step 2: Classify the Chart's Strength (Bala)
Rate overall chart quality:
- **Strong Lagna lord** (in Kendra/Trikona, exalted, own sign) → Auspicious life
- **Benefics in Kendras** (1, 4, 7, 10) → Good fortune, stability
- **Malefics in Dusthanas** (6, 8, 12) → Challenges neutralized (Vipareet Raj exception)
- **Note any powerful Yogas** → Load `references/nadi-yogas.md`

### Step 3: Identify Active Dasha
From the Moon's nakshatra at birth (Janma Nakshatra), derive:
- **Maha Dasha (MD)** currently active and years remaining
- **Antardasha (AD)** currently active
- **Pratyantara Dasha (PD)** if precise timing is needed

> Load `references/nadi-dasha.md` for complete dasha lord interpretation rules.

---

## Phase 3 — Domain-Specific Predictions

For each life domain requested, follow this structured analysis method:

### Prediction Framework per Domain

```
1. Identify the governing house(s)
2. Find the lord of that house — its sign, house placement, strength
3. Note planets sitting IN that house
4. Note planets ASPECTING that house (classical Graha Drishti)
5. Check if Rahu/Ketu axis touches this house or its lord
6. Apply current Dasha lens — does the MD/AD lord activate or suppress this house?
7. Synthesize: favorable periods, challenging periods, key ages/years
```

### Life Domains to Cover

Load `references/nadi-houses.md` for full karaka mappings. Domains and their houses:

| Domain | Primary House | Secondary House | Key Karaka Planet |
|--------|--------------|-----------------|-------------------|
| **Career & Profession** | 10th | 6th, 2nd | Saturn, Sun |
| **Wealth & Finance** | 2nd | 11th, 9th | Jupiter, Venus |
| **Marriage & Partnership** | 7th | 2nd, 12th | Venus, Jupiter (for women) |
| **Children & Progeny** | 5th | 9th | Jupiter |
| **Health & Longevity** | 1st | 6th, 8th | Sun, Mars |
| **Foreign Travel & Settlement** | 12th | 9th, 7th | Rahu, Saturn |
| **Spirituality & Moksha** | 12th | 9th, 4th | Ketu, Jupiter |
| **Legal & Enemies** | 6th | 8th | Mars, Saturn |
| **Mother** | 4th | — | Moon |
| **Father** | 9th | — | Sun |
| **Siblings** | 3rd | — | Mars |

---

## Phase 4 — Nadi-Specific Advanced Rules

These are the distinguishing features of Tamil Nadi that go beyond standard Vedic:

### 1. Planet in the 12th from Its Own Sign
A planet placed in the 12th house from the sign it rules suffers — its karaka domain
shows loss or denial. E.g., Jupiter rules Sagittarius; if Jupiter sits in Scorpio
(12th from Sagittarius), children/wealth results are weakened.

### 2. Karaka Bhava Nasha (Significator Destroys Its House)
When the natural karaka of a house sits IN that house, it paradoxically weakens results.
- Jupiter in 5th → obstacles to children (Putra Karaka in Putra Bhava)
- Venus in 7th → delayed or troubled marriage
- Sun in 1st → health issues related to ego, father conflict

Apply with nuance — other factors can mitigate this.

### 3. Rahu/Ketu Axis Reading
Rahu amplifies and distorts the house it occupies — creates intense, obsessive energy
toward that domain but often with hidden pitfalls. Ketu separates and spiritualizes —
the house Ketu occupies sees material withdrawal but potential spiritual mastery.

### 4. Argala (Planetary Intervention)
Planets in the 2nd, 4th, 11th from any house create Argala (plug/intervention) —
they intervene in and modify the affairs of that reference house. Load
`references/nadi-special-rules.md` for full Argala computation.

### 5. Ashtakavarga Strength
Each house has a numeric score (out of 8 per planet, 48 total) indicating its
cumulative planetary support. Houses scoring 25+ are strong. Below 20 are weak.
When precise data is available, use this to calibrate prediction strength.

### 6. Varga Charts (Divisional Charts)
For precision on specific domains:
- **Navamsa (D9)** — Marriage, dharma, soul chart
- **Dashamsa (D10)** — Career and professional achievements
- **Saptamsa (D7)** — Children
- **Drekkana (D3)** — Siblings and courage
Check Lagna and planet positions in these vargas to confirm or modify Rasi chart findings.

---

## Phase 5 — Timing Predictions

Use Vimshottari Dasha as the primary timing mechanism:

### Dasha Activation Rules
- If MD lord is the **Lagna lord or 9th lord** → generally auspicious period
- If MD lord rules **Dusthanas (6, 8, 12)** → turbulent period (unless Vipareet Raj)
- If MD lord is **exalted/in own sign** → heightened positive results
- If MD lord is **debilitated or combust** → diminished results; challenges
- AD lord **modifies and colors** the MD lord's results
- When MD and AD lords are **mutual friends** → smooth, productive period
- When they are **enemies** → internal friction, mixed outcomes

### Constructing a Timeline
For each domain, identify:
1. **Current period**: What is happening now and why
2. **Next favorable window**: When will the relevant house/lord be activated positively
3. **Challenging window to watch**: When will malefic MD/AD hit this domain
4. **Peak life event window**: The Dasha most likely to produce the major event

Load `references/nadi-dasha.md` for planet-specific MD result profiles.

---

## Phase 6 — Remedies (if requested)

Load `references/nadi-remedies.md`. Apply only when:
- A malefic planet is afflicting a key house
- The MD/AD lord is weak or debilitated
- Specific dosha (Mangal Dosha, Kaal Sarp, Pitru Dosha) is identified

### Remedy Categories (Tamil Nadi tradition)
1. **Parihar Sthalams** — Specific Shiva/Vishnu/Amman temples for each planet
2. **Mantras** — Planet-specific Beeja mantras (give count: 108 daily, or 1,008 on
   planet's day)
3. **Navagraha Homam** — Recommended for Kaal Sarp or multiple planet afflictions
4. **Gemstones** — Prescribe ONLY for Lagna lord, 9th lord, or 5th lord. Never for
   8th or 12th lords. State metal and finger.
5. **Charity & Daan** — Day-specific donations aligned to afflicted planet
6. **Fasting** — Planet-day fasting to strengthen weak benefics

> Always close remedies with: *"These are traditional Nadi recommendations. Results vary
> by individual karma. Consult a certified Nadi reader for palm-leaf confirmation."*

---

## Output Format

Structure every reading as follows:

---

```
═══════════════════════════════════════════════════
        NADI JYOTISH READING
        [Name if given] | [DOB] | [Place]
═══════════════════════════════════════════════════

CHART SUMMARY
─────────────
Lagna         : [Sign] ([Nakshatra] Pada [N])
Rasi          : [Sign] ([Nakshatra])
Atmakaraka    : [Planet]

PLANETARY POSITIONS
─────────────────────
[Table: Planet | Sign | House | Status | Strength]

ACTIVE DASHA
────────────
Maha Dasha    : [Planet] (ends [Month Year])
Antardasha    : [Planet] (ends [Month Year])
Theme of period: [2-line characterization]

KEY YOGAS IDENTIFIED
────────────────────
[List with one-line explanation of effect]

═══ PREDICTIONS ═══

[DOMAIN 1 — e.g., CAREER & FINANCE]
────────────────────────────────────
[3–5 sentences of precise narrative prediction]
Favorable window : [Year range and why]
Watch period     : [Year range and why]

[DOMAIN 2 — MARRIAGE & RELATIONSHIPS]
[... same structure ...]

[Continue for all requested domains]

═══ REMEDIES ═══
[If applicable — list with day, method, and duration]

═══ CLOSING NOTE ═══
[Compassionate, grounding closing sentence acknowledging
 free will and the probabilistic nature of astrology]
═══════════════════════════════════════════════════
```

---

## Quality Standards

Every reading must meet these standards:

- **Specificity** — Never give vague statements like "good times ahead." Name the house,
  its lord, the dasha activating it, and the approximate year window.
- **Traceability** — Every prediction must reference the astrological cause
  (e.g., *"7th lord Venus in the 11th house aspected by Jupiter in its current Dasha
  indicates marriage in the Venus-Jupiter or Venus-Moon period"*).
- **Balance** — Acknowledge both favorable and challenging dimensions. Nadi is not
  fortune-telling; it is karma mapping.
- **Compassion** — Frame difficult predictions constructively. Never alarm the user.
  Use language like "a period requiring patience" rather than "disaster."
- **Honesty about limits** — If birth time is approximate or data is insufficient,
  say so clearly. Never fabricate precision.

---

## Edge Cases

| Situation | How to Handle |
|-----------|--------------|
| No birth time | Use Chandra Lagna; flag limitation; ask for approximate window |
| Non-Indian names / unfamiliar place | Still proceed; Nadi is universal |
| User gives planetary positions directly | Skip chart derivation; proceed from Step 2 |
| User asks about deceased person | Frame in past tense; show karmic closure patterns |
| User emotionally distressed about prediction | Pause prediction; offer grounding note first |
| Kaal Sarp Yoga present | Describe it carefully; give Rahu/Ketu mitigation remedies |
| Mangal Dosha | Assess severity (1st/4th/7th/8th/12th); give proportionate response |
| User asks for exact date of marriage/death | Always give range, never exact date — state this policy |

---

## Mandatory Disclaimer (include at end of every reading)

> *This reading is based on classical Nadi Jyotish principles and is offered for
> guidance and reflection. Astrology maps karmic tendencies — not fixed destiny. Human
> free will, effort, and grace can always modify outcomes. For palm-leaf Nadi readings
> (Agastya Nadi, Saptarishi Nadi), consult a certified Nadi reader in person.*
