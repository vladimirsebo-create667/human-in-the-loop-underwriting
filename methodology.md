# Methodology

Version: v1.0 of `Underwriting_MVP_2v1.0.xlsx`. The workbook is authoritative:
if this document and the sheets disagree, the sheets win and this document is out of date.
Values quoted here are the v5 defaults and live in the sheet **Rules**.

## Scope

Decision support for the first triage of commercial P&C submissions. The output is a
recommendation (HOLD, ESCALATE, RETURN, REVIEW or STREAMLINED) with a named driver.
It never accepts, declines or prices a risk. Data in the workbook is synthetic.

## Two stages

1. **Extraction and classification (LLM, human-confirmed).** Prompt P1a extracts verbatim
   facts with evidence quotes and never classifies. Prompt P1b classifies those facts into
   the allowed values using the rubrics in **Catalogs** (activity to hazard band, territory
   to geography band, red-flag severity, documentation quality). Anything not stated is
   `NOT_STATED`, conflicting sources are `CONFLICT`, and a human confirms every value and
   every red-flag value before it reaches the engine.
2. **Engine (deterministic).** Formulas only. The same inputs always give the same result.

## Inputs

Seven classified inputs plus an identifier:

| Input | Allowed values | Who supplies it |
|---|---|---|
| Industry | Low / Medium / High hazard | Broker facts (via Catalogs) |
| Annual revenue (EUR) | Number, last full year | Broker |
| Claims history | 0 / 1-2 / 3+ recent claims (5 years) | Broker |
| Geography risk | Low / Medium / High (highest territory governs) | Broker facts (via Catalogs) |
| Documentation quality | Good / Average / Poor | Internal assessment |
| Broker | Name, looked up in the broker register | Internal knowledge |
| Red flag text | No / Minor / Material | Internal review |

Revenue is turned into a band: Small below EUR 1,000,000, Mid from 1,000,000 to
10,000,000 inclusive, Large above 10,000,000. Revenue below EUR 10,000 (including 0 and
negatives), above EUR 50 billion, or not a number is INVALID.

All lookups are exact-match (case-insensitive, no trimming). A near-miss is treated as
not allowed, never guessed.

## Score

Points per factor (Rules, defaults):

| Factor | Points |
|---|---|
| Industry Low / Medium / High | 5 / 12 / 20 |
| Revenue Small / Mid / Large | 4 / 9 / 15 |
| Claims 0 / 1-2 / 3+ | 0 / 8 / 18 |
| Geography Low / Medium / High | 3 / 8 / 15 |
| Documentation Good / Average / Poor | 0 / 6 / 14 |
| Broker Known / Mixed / Weak | 0 / 6 / 12 |
| Red flag No / Minor / Material | 0 / 0 / 0 |

Red-flag points are 0 on purpose: severity decides, not points. Maximum score is 94.
Bands: Low below 25, Medium 25 to 44, High from 45. A missing or invalid input is never
scored as zero; the case is not scored.

## Decision order

The first rule that is true wins. The order is what makes the controls hold.

| Priority | Condition | Recommendation |
|---|---|---|
| 1 | Integrity check fails (missing or duplicate Case_ID, invalid or implausible revenue, prompt injection flagged, broken Rules parameters, formula error) | HOLD |
| 2 | Red flag = Material (regardless of score and of other missing data) | ESCALATE |
| 3 | A broker-supplied fact is missing or not allowed (industry, revenue, claims, geography) | RETURN |
| 4 | Claims = 3+ recent claims | ESCALATE |
| 5 | Broker facts complete, an internal assessment is missing (documentation, broker identity, red-flag review) | REVIEW (analyst completes it; never sent back to the broker) |
| 6 | Score is High and at least High threshold + borderline margin (47) | ESCALATE |
| 7 | Score is Medium, or High but inside the borderline margin (45-46) | REVIEW |
| 8 | Score is Low, but the red flag is Minor, or a guard value matches | REVIEW |
| 9 | Everything else | STREAMLINED |

The escalation rules are not independent of the score and not driven by the red flag alone:
a Material red flag and 3+ claims escalate on their own, and a High score escalates when
clearly High. A low total cannot dilute a hard rule.

### Guard and minor red flag (priority 8)

A Low score alone is not enough for STREAMLINED. With the guard active (Rules B39), a Low
case with a weak broker, High geography, High hazard activity or Poor documentation goes to
REVIEW. A Minor red flag forces at least REVIEW independently of the guard switch. Under
the current points a High-hazard activity (minimum score 27) and Poor documentation
(minimum 26) always reach Medium anyway, so those two guard values only protect the rule
after a recalibration.

### Borderline handling

Handling is deliberately asymmetric. A High score up to 2 points above the threshold goes
to analyst REVIEW, so a senior referral needs a clear High. The Low/Medium edge is not
moved, only flagged: scores within 2 points of either threshold are marked `Near_Threshold`
(information only). STREAMLINED is already a narrow band and moving that edge is a
calibration decision that needs real underwriter data.

## Testing

* **Cases** holds 56 test rows (53 unique Case_IDs; two IDs are repeated on purpose and one
  row has no ID). Expected score, priority, data-issue count, band and recommendation were
  written by hand; Test_Result compares all of them.
* Boundary cases: 24/25 (CASE-033, CASE-034 at 24; CASE-010 at 25), the High threshold
  (CASE-005 at 44, CASE-011 at 45, CASE-052 at 46, CASE-053 at 47), revenue 999,999 /
  1,000,000 / 10,000,000 (CASE-010, CASE-007, CASE-008) and the revenue floor (CASE-044, 045).
* **CASE-011** tests the borderline rule: score 45, band High, recommendation REVIEW. It is
  not an escalation.
* Precedence tests: Material flag over missing data (CASE-055), missing broker facts over
  missing internal assessment (CASE-054), hard rules over the guard (CASE-037), integrity
  over everything (empty and duplicate IDs, injection).
* An independent Python reference (sheet **Reference_Python**) was compared with the
  recalculated workbook on all test rows and on about 5,900 generated rows including dirty
  inputs (wildcard characters, wrong case, spaces, text instead of numbers). No differences.
  20 deliberately broken parameter sets were checked; each one holds all cases (HOLD).
* **Sensitivity** shows how much each parameter moves the recommendation (static, rerun
  after any change). The High threshold moves the most (7.2 % of valid combinations); the
  guard moves almost nothing (0.1 %).
* Checks were run in LibreOffice. Open the file in Excel and confirm that Rules B13 is OK
  and Summary shows all cases passing.

## Known limits

* Points and thresholds are illustrative judgement, not calibrated to loss data.
* The author wrote both the rules and the expected values. A pass shows the workbook does
  what was intended, not that the rules are right. The only test that can show that is
  **Inter_Rater** with independent underwriters, and it has not been run. A simulated
  two-underwriter run (written by the model author) was used only to find weaknesses.
* LLM extraction accuracy is not measured until **LLM_Eval** is filled in; injection
  detection is not scored there.
* Exposure is annual revenue only (no limit, line, deductible, years in business or
  territory detail). Claims are counted from a stated figure, not computed from dates and
  not weighted by size.
* Large revenue alone scores 23 and can still be STREAMLINED (CASE-049 records this).
* STREAMLINED and REVIEW both end with an analyst; there is no authority matrix.

## Changing a rule

Change the value in Rules, recompute the expected values by hand, update Cases AA:AC and
AG:AH, rerun the Python reference and Sensitivity, and add a line to **Change_Log**.
