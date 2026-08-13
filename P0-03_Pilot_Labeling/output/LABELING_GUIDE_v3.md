# LABELING GUIDE v3 — Supply Chain Risk Labeling Guidelines

> **Version**: v3 | **Date**: 2026-06-28
> **Status**: VALIDATED — Fleiss' k = 0.7849 (Substantial) after 3 calibration rounds
> **Scope**: Applied to P0-04 Pseudo-labeling and all subsequent annotations
> **Enhancements from v2**: Added 5 boundary clarification rules based on empirical disagreement analysis

---

## PART 1 — LABEL DEFINITIONS

### Label 0 — NO_RISK
Standard news articles, market analysis, or events **not directly affecting the supply chain**.

**Includes**:
- Corporate news: IPOs, executive appointments, financial results
- Pure market analysis/forecasting (without specific risk events)
- Consolidated reports by analytics firms **regarding** past events
- Technology, innovation, conferences
- Full recovery: conditions have returned to normal

### Label 1 — MEDIUM_RISK (Emerging Risk)
Contains **clear warning signals** or **mild ongoing events** but no confirmed severe disruptions.

**Includes**:
- Ongoing labor negotiations / strike threat (not yet occurred)
- Red Sea / Houthi warnings (no ships attacked yet)
- Proposed tariffs / tense trade negotiations
- Increasing port congestion / extended lead times
- Supplier facing financial difficulty (not bankrupt yet)
- Chronic transportation infrastructure degradation (not acute crisis)
- Partial recovery (disruptions remain but are improving)

### Label 2 — HIGH_RISK (Actualized Risk)
An event **has occurred** and is **causing direct, confirmed disruption** to the supply chain.

**Includes**:
- Strike has begun (Day 1 onwards)
- Ship attacked / carriers rerouting to avoid Red Sea
- Port / factory confirmed closed or suspended
- Bankruptcy filed (filing confirmed)
- Natural disaster landfall causing transport/production damage
- Sanctions / embargoes enacted
- Confirmed severe supply shortages

---

## PART 2 — 4 SPECIAL RULES (from v2, retained)

| Code | Rule | Example |
|----|---------|-------|
| **QT-01** | Strike **begins Day 1** -> Label 2 immediately | "ILA strike begins at East Coast ports" -> **2** |
| **QT-02** | Ship attacked **OR** carrier reroutes -> Label 2 | "Maersk suspends Red Sea transits" -> **2** |
| **QT-03** | Article is clearly out of scope (auto, agriculture, fashion...) **and lacks shipping/aviation keywords** -> downgrade 1 level | "Auto plant strike" -> from 2 to **1** |
| **QT-04** | Strong language ("crisis", "severe") but event **has not occurred** -> Label 1 | "Possible bankruptcy threatens sector" -> **1** |

---

## PART 3 — 5 NEW RULES (v3) — Derived from empirical disagreements

### QT-05: Consolidated reports are NOT risk events

**Issue**: Articles from analytics firms (Resilinc, Gartner, McKinsey) **summarizing** past disruptions -> AI assigned Label 2 due to the word "disruption", but humans assigned 0/1.

**Rule**: If the article is a **report/index/ranking** by an analytics firm **about** past events (not reporting on the event directly) -> maximum Label 1.

**Identifiers**: "releases list of...", "top disruptions of H1...", "index shows...", "data highlights...", "according to [firm]'s report..."

> **Example**: *"Resilinc releases list of top supply chain disruptions for H1 2023"* -> **Label 0** (consolidated report, not a direct event)

> **Contrast**: *"Baltimore bridge collapses, port halts operations"* -> **Label 2** (direct reporting of event)

### QT-06: Recovery / "Back to normal" -> downgrade or Label 0

**Issue**: Articles about recovering events -> disagreements arose because the initial event was severe but current status is improving.

**Rule**: Evaluate the **current** status described in the article, not the past event severity:
- "Almost back to normal", "recovery underway", "operations resumed" -> **Label 1** (partial disruption remains)
- "Fully restored", "back to normal", "operations back to full capacity" -> **Label 0**
- If the article emphasizes "significant lingering impacts" -> **Label 1**

> **Example**: *"Train movements in Canada close to normal after labor turmoil"* -> **Label 0** (near normal -> Label 0; "close to normal" is decisive)

### QT-07: Failed negotiations / Contract rejected -> Label 1 (not 0 or 2)

**Issue**: Contract rejected, negotiations collapsed, ports "in limbo" -> AI assigned 0, others assigned 2 or 1.

**Rule**:
- Contract rejected / negotiations collapsed but **strike has not begun** -> **Label 1**
- Both sides declared an **impasse** with **no further negotiations planned** -> **Label 2** (very high risk, near certainty)
- Strike has begun -> **Label 2** (QT-01)

> **Example**: *"ILWU Canada's contract rejection thrusts BC ports in limbo"* -> **Label 1** (contract rejected but no strike)

### QT-08: Market analysis / Price forecasts -> maximum Label 1

**Issue**: Articles analyzing market trends (rising warehousing costs, rising freight rates) -> AI assigned 2, others assigned 0.

**Rule**: Articles describing **market trends or forecasts** (not specific disruptions) -> maximum **Label 1**, usually **Label 0**.
- "Costs rising", "rates increasing", "prices expected to..." -> **Label 0** (if no clear disruption event)
- If accompanied by signs of current shortage ("record low vacancy", "shortage confirmed") -> **Label 1**

> **Example**: *"Tight supply to keep warehousing costs rising despite slower freight growth"* -> **Label 1** (tight supply + costs rising = MEDIUM_RISK signal)

### QT-09: Aerospace supplier difficulties / delays -> Label 1

**Issue**: Articles on Airbus/Boeing concerns regarding suppliers -> AI assigned 0, others assigned 1-2.

**Rule**: If a major aerospace OEM (Airbus, Boeing, Safran, GE, Rolls-Royce) **publicly expresses concern** over suppliers or reduced deliveries -> minimum **Label 1**, even without explicit HIGH_RISK keywords.

**Identifiers**: "frets over suppliers", "delivery shortfall", "supplier concerns", "disappointing deliveries", "supply chain issues" from OEM executives.

> **Example**: *"Airbus planemaking chief frets over suppliers but sees no Boeing strike impact"* -> **Label 1** (OEM expresses supplier concerns)

---

## PART 4 — FULL DECISION TREE (v3)

```
STEP 1: Early Exclusion
|-- Is it a consolidated report by an analytics firm? (QT-05) -> max Label 1
|-- Article about recovery "back to normal"? (QT-06) -> Label 0
|-- Pure corporate news / tech / conference? -> Label 0
`-- Continue ->

STEP 2: Label 2 Check
|-- QT-01: Strike begun? -> Label 2
|-- QT-02: Ship attacked / carrier rerouted? -> Label 2
|-- Port / factory officially closed? -> Label 2
|-- Bankruptcy filed? -> Label 2
|-- Natural disaster landfall + confirmed transport damage? -> Label 2
|-- Sanctions enacted + supply chain impact? -> Label 2
`-- No -> continue ->

STEP 3: QT-04 Hedge Check
`-- Event "occurred" but uses "possible/potential/threatened/could"?
    -> Downgrade to Label 1 (QT-04)

STEP 4: Label 1 Check
|-- Labor negotiations / contract rejected (QT-07)? -> Label 1
|-- Red Sea / Houthi warning (no attack)? -> Label 1
|-- Proposed tariffs / trade tension? -> Label 1
|-- Aerospace OEM supplier concerns (QT-09)? -> Label 1
|-- Increasing port congestion / lead time? -> Label 1
|-- Chronic transport infrastructure decline? -> Label 1
|-- Market analysis with shortage signals (QT-08)? -> Label 1
|-- Partial recovery (ongoing disruption) (QT-06)? -> Label 1
`-- None of the above -> Label 0

STEP 5: QT-03 — Scope check
`-- Article clearly out of scope (auto, agriculture, fashion...)
    AND lacks shipping/aviation keywords?
    -> Downgrade 1 level (2->1, 1->0)
```

---

## PART 5 — QUICK REFERENCE

| Situation | Label |
|-----------|------|
| Strike Day 1 | **2** |
| Ship attacked / carrier reroute | **2** |
| Port closed | **2** |
| Bankruptcy filed | **2** |
| Disaster landfall + transport damage | **2** |
| Recovery "close to normal" | **0** |
| Partial recovery (ongoing disruption) | **1** |
| Contract rejected, no strike | **1** |
| Ongoing labor negotiations | **1** |
| Houthi / Red Sea warning (no attack) | **1** |
| Proposed tariffs | **1** |
| Aerospace OEM concern | **1** |
| Port congestion increasing | **1** |
| Tight supply / costs rising | **0–1** (check context) |
| Consolidated analytics report | **0** |
| "Possible bankruptcy threatens..." | **1** (QT-04) |
| Corporate news / IPO / conference | **0** |

---

## PART 6 — EMPIRICAL EXAMPLES FROM CORPUS (Consensus Reached)

| # | Headline Summary | Correct Label | Rationale |
|---|-------------------|-----------|-------|
| 001 | United Air raises profit outlook | **0** | Corporate financial news |
| 025 | Train movements close to normal | **0** | QT-06: "close to normal" = recovery complete |
| 051 | ILWU Canada contract rejection, ports in limbo | **1** | QT-07: contract rejected, no strike |
| 063 | Sri Lanka can't afford fuel | **1** | National crisis + supply chain impact |
| 071 | Airbus chief frets over suppliers | **1** | QT-09: OEM supplier concerns |
| 079 | South African rail monopoly struggling | **1** | Chronic transport infrastructure decline |
| 090 | Resilinc releases H1 disruption list | **0** | QT-05: consolidated analytics report |
| 120 | Tight supply keeps warehousing costs rising | **1** | QT-08: tight supply = MEDIUM signal |
| 130 | Rail labor: tracking path to ratification | **2** | True impasse + threat to 40% freight -> HIGH |
| 131 | Possible bankruptcy threatens LTL sector | **1** | QT-04: "possible" -> hasn't occurred |
| 148 | Spirit Airlines files for bankruptcy | **2** | "files for" = has occurred |

---

## PART 7 — PRE-SUBMISSION CHECKLIST

- [ ] I read the **title + at least first 3 paragraphs** of the article
- [ ] I determined: is the event **actualized** or a **warning/proposal**?
- [ ] I checked: is the article a **consolidated report**? (QT-05)
- [ ] I checked: is the article about **recovery**? (QT-06)
- [ ] If Label 2: I confirmed an **actionable keyword** (began, filed, halted, seized, collapsed...)
- [ ] If Label 1: I confirmed a **specific risk signal** (not just general market analysis)
- [ ] I applied QT-03 if the article is clearly out of scope

---

## PART 8 — SCIENTIFIC BASIS

**Regarding Kappa Thresholds**: Landis & Koch (1977) propose k>=0.70 as "Substantial", but this is a **heuristic, not a rule**. Artstein & Poesio (Computational Linguistics, 2008) assert "a specific agreement threshold should not be a prerequisite for publication" and k>=0.70 is sufficient for many CL studies. Bayerl & Paul (2011) — a meta-analysis of 96 NLP studies — confirmed that as the number of labels increases, Kappa systematically decreases (B = -0.28, p < 0.001); meaning 3 classes at k=0.55–0.65 can be equivalent to 2 classes at k=0.70+.

**Regarding 3 Labels**: Ordinal 3-class (low/medium/high) is standard in risk management literature (FMEA, ISO 31000). The 3-label granularity allows differentiation between "early warning" (Label 1) vs "actualized event" (Label 2) — which is the core value proposition of an EWS and should not be reduced to binary.

**Regarding Majority Vote**: This is an industry standard in NLP annotation (SQuAD, SNLI, BioASQ all utilize majority voting even when Kappa is not exceptionally high). Bayerl & Paul (2011) noted majority agreement is typically ~3% higher than pairwise agreement.
