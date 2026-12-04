# Governance

Version: v1.0 of `Underwriting_MVP_2v1.0.xlsx`. This is a decision-support
prototype on synthetic data. It is not approved for production use, and nothing here
replaces underwriting authority, a model approval process or legal advice. Owner, approver
and review date are not assigned yet.

## Principles and where they are implemented

| Principle | Control in the workbook | Gap |
|---|---|---|
| Data quality | Exact-match lookups; invalid, implausible or missing inputs are never scored as zero; integrity check holds the case; Data_Dictionary defines every field | Extraction accuracy not yet measured (LLM_Eval empty) |
| Transparency | All points, thresholds and triggers in Rules; Catalogs holds the classification rubrics; Escalation lists the nine decision rules | Points are not calibrated to loss data |
| Explainability | Every result has a named driver; score is a sum of visible factor points; P1a/P1b return evidence quotes | Evidence quotes are not shown in Cases |
| Human oversight | LLM output is human-confirmed before the engine; every recommendation ends with an analyst; Audit_Log records overrides | No authority matrix; override review is manual |
| Escalation control | Material red flag and 3+ claims escalate regardless of score; Minor red flag, weak spots and borderline High go to REVIEW; a clear High escalates | Severity (Minor vs Material) is a human judgement |
| Testing | 56 test rows with hand-written expected values; independent Python reference; generated and dirty inputs; sabotage of Rules parameters; Sensitivity | Author wrote rules and labels; Inter_Rater not run; checked in LibreOffice, not Excel |
| Error monitoring | Summary: pass rate, integrity holds, override rate, near-threshold and metadata counters; LLM_Eval classifies extraction errors (WRONG, MISSED, INVENTED) | No production monitoring exists |
| Record keeping | Audit_Log (reason, reason code, second reviewer, timestamp, brief reviewer); Change_Log; LLM_Eval run metadata (model, prompt version, temperature, date, runs) | Logs are in the workbook; no tamper protection beyond sheet protection without a password |
| Fairness | No personal data is used | Not tested. Territory and broker could act as proxies and have not been assessed |

## Key controls

1. **Material red flag escalates, always.** It cannot be diluted by a low score or by other
   missing data. A missed red flag is treated as more severe than a wrong band. Red-flag
   values come from a human-confirmed rubric: Material, Minor, or No. `No` is only allowed
   when the documents were actually reviewed and that is stated; otherwise the value is
   NOT_STATED and the case goes to internal review.
2. **Fail closed.** Missing or duplicate Case_ID, invalid or implausible revenue, a flagged
   prompt injection, or any broken Rules parameter holds the case (HOLD). Summary names the
   first failing parameter check.
3. **No silent zeros.** Missing facts return the case to the broker (RETURN) only when the
   broker must supply them; missing internal assessments go to an analyst (REVIEW).
4. **LLM is not the decision maker.** Extraction (P1a) and classification (P1b) are
   separated, outputs carry evidence, untrusted submission text is treated as data, and
   injection attempts hold the case.
5. **Decisions are recorded.** Overrides need a reason and a reason code; ESCALATE cases need
   a second reviewer who is not the analyst; every decision needs a timestamp.

## Risk register

There is no separate Model_Risk_Register sheet. The register is this table.

| ID | Risk | Control | Residual risk |
|---|---|---|---|
| R1 | A material red flag is missed by the LLM or the reviewer | Rubric, NOT_STATED rule, human confirmation, LLM_Eval MISSED category | Medium until LLM_Eval has real results |
| R2 | Thresholds or points are wrong for the portfolio | Sensitivity, Change_Log, Inter_Rater | High: nothing is calibrated |
| R3 | Rules and expected values are consistent with each other but wrong | Inter_Rater with independent underwriters | High until run |
| R4 | Cliff effects at thresholds flip the action for one point | Borderline margin above High; Near_Threshold flag | Medium: Low/Medium edge unchanged on purpose |
| R5 | Weak broker or high-risk territory hidden by a low total | Streamlined guard | Low; guard rarely changes a result |
| R6 | Prompt injection in a submission | P1a detection, HOLD on any flag | Medium: detection not scored in LLM_Eval |
| R7 | Parameter edit silently disables a rule | Parameter diagnostics, exact-match checks, all cases HOLD on failure | Low |
| R8 | Formula overwritten by mistake | Sheet protection (no password), Change_Log | Medium: protection is advisory |
| R9 | Large revenue alone stays STREAMLINED; exposure data is thin | Documented in CASE-049 and Known limits | Medium: no limit, line or years in business |
| R10 | Unfair outcomes through territory or broker | None implemented | Unknown: not tested |
| R11 | Results differ between Excel and LibreOffice | Open in Excel and confirm Rules B13 and Summary | Low once checked |

## Open actions

* Run Inter_Rater with 2-3 independent underwriters and review every disagreement.
* Fill LLM_Eval with real runs (record model, prompt version, temperature, date, runs).
* Decide appetite (conservative or pragmatic), then calibrate the Low/Medium edge.
* Add a fairness review of territory and broker as factors.
* Assign owner, approver, review cycle and an authority matrix.
* Confirm the workbook in Excel.
