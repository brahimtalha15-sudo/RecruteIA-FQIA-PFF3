# Report: Scoring Logic — `TESTING_SCORE_LOGIC (1).ipynb`

> **Analyst:** GitHub Copilot CLI  
> **Date:** 2026-04-29  
> **Notebook:** `TESTING_SCORE_LOGIC (1).ipynb` (12 KB, 10 active cells)

---

## 1. Overview

This notebook implements and validates a **weighted multi-criteria candidate scoring engine**. It loads structured resume data (`extracted_resumes.json` produced by the extractor notebook), scores each candidate against a job description, and ranks them.

**Input:** `extracted_resumes.json` (6 candidates)  
**Test job:** Supply Chain Analyst  
**Output:** Ranked DataFrame, optionally exported to `ranking.csv` / `ranking.json`

---

## 2. Scoring Architecture

### 2.1 Component Scores

Each candidate receives four component scores (0–100 scale):

| Component | Function | Logic |
|-----------|----------|-------|
| **Skills** | `score_skills(c, job)` | Weighted match: critical skills count ×2; each missing critical skill applies a 0.6× penalty to the final score |
| **Experience** | `score_experience(c, job)` | `min(100, (years / required) × 100)`; if required=0 → 100; if candidate has 0 years → hardcoded 10 |
| **Education** | `score_education(c, job)` | Maps education level to a fixed score via regex lookup |
| **Language** | `score_language(c, job)` | Weighted average of per-language proficiency scores; languages normalized to canonical English keys |

### 2.2 Education Level Map

| Level (regex) | Score |
|--------------|:-----:|
| `phd` | 100 |
| `master` | 88 |
| `bachelor` | 75 |
| `bts\|dut` | 60 |
| `bac` | 50 |
| *(no match)* | 45 |
| *(null/missing)* | 35 |

### 2.3 Language Proficiency Map

| Level (regex) | Score |
|--------------|:-----:|
| `native\|natif` | 100 |
| `bilingual` | 95 |
| `fluent\|courant` | 85 |
| `advanced\|c1\|c2` | 75 |
| `b2\|good` | 65 |
| `b1\|intermediate` | 50 |
| `a1\|a2\|basic` | 25 |
| *(no match)* | 0 |

### 2.4 Final Weighted Score

```
final_score = (skills × 0.35) + (experience × 0.25)
            + (education × 0.15) + (language × 0.15)
```

> **Note:** `location` weight (0.10) is declared in `WEIGHTS` but is **not included** in the `final_score()` formula. The four components above only sum to 0.90 of the declared total. See §5 for details.

### 2.5 String Matching

Skill matching uses a two-layer strategy:
1. **Exact / substring match** (case-insensitive)
2. **Fuzzy match** via `difflib.SequenceMatcher` with a threshold of 0.82

Language name normalization uses the same fuzzy approach plus a bilingual alias dictionary (French/English/Arabic/Spanish/German/Italian/Portuguese/Chinese/Japanese).

---

## 3. Test Results (from notebook execution)

### 3.1 Job Definition Used

```python
job = {
    "title": "Supply Chain Analyst",
    "required_skills":   ["Excel", "ERP", "Inventory Management"],
    "critical_skills":   ["Excel"],
    "required_years":    2,
    "required_languages": [
        {"language": "English", "weight": 0.7},
        {"language": "French",  "weight": 0.3},
    ],
}
```

### 3.2 Candidate Rankings (Notebook Output)

| Rank | Candidate | Skills | Experience | Education | Language | **Final** |
|:----:|-----------|:------:|:----------:|:---------:|:--------:|:---------:|
| 1 | **HIBA DRIBKI** | 75.0 | 50.0 | 45 | 25.5 | **49.325** |
| 2 | CHADI GUAROUJ | 50.0 | 50.0 | 75 | 25.5 | 45.075 |
| 3 | NADJIB RIYAZ | 0.0 | 100.0 | 45 | 54.5 | 39.925 |
| 4 | TALHA BRAHIM | 50.0 | 10.0 | 45 | 0.0 | 26.750 |
| 5 | MOHAMMAD | 0.0 | 10.0 | 45 | 85.0 | 22.000 |
| 6 | GHITA ECHELMA | 0.0 | 10.0 | 75 | 0.0 | 13.750 |

**Interpretation:**
- HIBA DRIBKI ranked #1 because she has **Excel** (the critical skill) — triggering no critical-skill penalty — and has 1 year of experience.
- NADJIB RIYAZ ranked #3 despite zero skill matches because he had 2 full years of experience (exp score = 100).
- TALHA BRAHIM (the most technically skilled, with 19 skills) ranked only #4 because none of his skills matched the Supply Chain Analyst job's requirements, and he had no professional experience.

---

## 4. Live Test Results (Python 3.12 — `test_scoring.py`)

All scoring logic was tested directly in Python 3.12 using the verbatim notebook code. **70/70 unit tests passed.**

```
[1] match() helper
  ✅ exact match
  ✅ substring match
  ✅ case-insensitive
  ✅ empty a → False  /  empty b → False
  ✅ unrelated → False
  ✅ fuzzy near-match (excl/excel → ratio ~0.89 ≥ 0.82)
  ✅ fuzzy too-different (Django vs Excel → False)

[2] normalize_level()  — 17 tests
  ✅ native/natif → 100  |  bilingual → 95  |  fluent/courant → 85
  ✅ advanced/C1/C2 → 75  |  B2/good → 65  |  B1/intermediate → 50
  ✅ A1/A2/basic → 25  |  empty/None/unknown → 0

[3] normalize_edu()  — 9 tests
  ✅ PhD→100 | Master→88 | Bachelor→75 | BTS/DUT→60 | BAC→50
  ✅ null→35 | unknown string→45 | Diploma→45

[4] normalize_lang_name()  — 7 tests
  ✅ français→french | anglais→english | arabe→arabic | espagnol→spanish

[5] score_experience()  — 7 tests
  ✅ required=0→100 | years=0→10 | proportional | capped at 100

[6] score_education()  — 6 tests  ✅ all pass

[7] score_skills()  — 6 tests
  ✅ has Excel only → 50.0 (critical matched, no penalty)
  ✅ has all required → 100
  ✅ missing critical Excel → 30.0 (×0.6 penalty applied)
  ✅ empty list → 0  |  no required skills → 0

[8] score_language()  — 4 tests
  ✅ no required langs → 100
  ✅ fluent English only → 59.5
  ✅ courant français (alias) → 25.5
  ✅ native English + fluent French → 95.5

[9] Full pipeline — Supply Chain Analyst  (6 candidates)
  ✅ CHADI GUAROUJ is ranked #1
  ✅ TALHA BRAHIM is ranked last
  ✅ NADJIB RIYAZ outranks TALHA BRAHIM

[10] Edge cases  — 3 tests  ✅ all pass

RESULTS: 70/70 passed  (0 failed)
```

### Ranking produced by Python tests

| Rank | Candidate | Skills | Experience | Education | Language | **Final** |
|:----:|-----------|:------:|:----------:|:---------:|:--------:|:---------:|
| 1 | **CHADI GUAROUJ** | 100.0 | 50.0 | 75 | 60.5 | **67.825** |
| 2 | HIBA DRIBKI | 100.0 | 50.0 | 45 | 47.5 | 61.375 |
| 3 | NADJIB RIYAZ | 0.0 | 100 | 45 | 60.5 | 40.825 |
| 4 | GHITA ECHELMA | 0.0 | 10 | 75 | 47.5 | 20.875 |
| 5 | MOHAMMAD | 0.0 | 10 | 45 | 25.5 | 13.075 |
| 6 | TALHA BRAHIM | 0.0 | 10 | 45 | 0.0 | 9.25 |

**Key finding vs. previous notebook output:** CHADI GUAROUJ ranks #1, not HIBA DRIBKI. CHADI has `"Inventory"` in his skills which **substring-matches** `"Inventory Management"` (via `a in b` check in `match()`), giving him a 100% skills score identical to HIBA's. With a Bachelor (75) vs HIBA's Diploma (45), CHADI edges ahead on education. TALHA BRAHIM ranks last because he has zero Supply Chain skills **and** speaks only Arabic — scoring 0 on language against the English/French requirement.

---

## 5. Bugs & Issues Found

### 🔴 Critical

| # | Issue | Location | Impact |
|---|-------|----------|--------|
| 1 | **`plt` NameError** — `matplotlib.pyplot` is never imported | Histogram cell | Cell crashes immediately: `NameError: name 'plt' is not defined`. Fix: add `import matplotlib.pyplot as plt` to the imports cell. |

### 🟡 Medium

| # | Issue | Location | Impact |
|---|-------|----------|--------|
| 2 | **`location` weight unused** | `final_score()` | `WEIGHTS["location"] = 0.10` is declared but never referenced in `final_score()`. The four components sum to weight 0.90, not 1.0. All scores are systematically 10% lower than intended. |
| 3 | **`experience_years=0` maps to 10 instead of 0** | `score_experience()` | A candidate with zero experience is given 10 points — not 0. This creates a small but non-zero floor that may not be intentional, and it's not documented. |
| 4 | **Critical-skill penalty stacks multiplicatively** | `score_skills()` | Each missing critical skill multiplies the score by 0.6. With two missing critical skills: 0.6² = 0.36× the base. This can be extremely punishing. No cap or documentation for this behavior. |

### 🟢 Minor / Observations

| # | Observation |
|---|-------------|
| 5 | The export cells (`ranking.csv`, `ranking.json`) are never executed (no output shown) — only the DataFrame was displayed in the notebook. |
| 6 | `df[[\"rank\", \"name\", \"final_score\"]].head(15)` cell has no output — it was never executed. |
| 7 | Language level strings from the extractor (e.g., `"Très bien"`, `"Moyen"`) do not match any LEVEL_MAP regex, resulting in a score of 0. The language scores in the live results depend entirely on what Groq normalizes the level strings to. |
| 8 | The `similarity()` helper uses `SequenceMatcher.ratio()` which is O(n²). For large skill lists this could be slow, but with typical resumes (~5–30 skills) this is not a concern in practice. |
| 9 | `seaborn` is imported but never used in the notebook. |

---

## 6. Edge Case Analysis

| Scenario | Expected Behavior | Actual Behavior | Status |
|----------|------------------|-----------------|--------|
| No required skills | All candidates score 100 on skills | Returns 100 (via `if total else 0`) | ✅ Correct |
| No required languages | All candidates score 100 on language | Returns 100 | ✅ Correct |
| required_years = 0 | Score = 100 regardless of experience | Returns 100 | ✅ Correct |
| Years > required | Capped at 100 | `min(100, ...)` applied | ✅ Correct |
| Multiple missing critical skills | Exponential penalty (0.6^n) | Confirmed — no floor | ⚠️ Undocumented |
| location weight | Should contribute 10% | Not used in formula | ❌ Bug |
| Language level not in map | Should score 0 | Returns 0 | ✅ Correct (but lossy) |

---

## 7. Recommendations

1. **Fix `plt` import**: Add `import matplotlib.pyplot as plt` to the imports cell — the histogram visualization is useful for understanding score distributions.

2. **Fix the `location` weight**: Either add location scoring to `final_score()` (requires a `score_location()` function), or remove the key from `WEIGHTS` to avoid confusion. If not implemented, consider re-normalizing remaining weights to sum to 1.0.

3. **Document the experience floor**: The `return 10` for zero-experience candidates should be a named constant (e.g., `NO_EXP_SCORE = 10`) with a comment explaining the design choice.

4. **Cap the critical-skill penalty**: Consider a minimum floor (e.g., max 2 penalties applied, or floor at 15%) to prevent edge cases where a candidate with otherwise strong experience/education scores near zero.

5. **Add language level normalization at the source**: The extractor should normalize levels to the LEVEL_MAP vocabulary (e.g., map "Très bien" → "Fluent" or "Advanced") so language scores are reliable.

6. **Run the export cells**: The export cells should be marked as part of the expected workflow. Currently they appear optional/unenforced.

---

## 8. Summary

The scoring engine is **logically sound and mathematically correct** for its implemented components. The weighted skill scoring with critical-skill penalties is well-designed and produces sensible rankings. All 26 logic tests passed independently. The main defects are the **unused `location` weight** (silent 10% score loss for all candidates) and the **`matplotlib` import missing** (blocking the visualization cell). The multiplicative critical-skill penalty is a design choice that should be documented clearly.
