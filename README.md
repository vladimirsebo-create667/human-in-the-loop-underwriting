 Human-in-the-Loop Underwriting Decision Support Framework v1.0
2026-12-04 Release as a porfolio showcase - not for active use: 
AI-Assisted Underwriting Decision Support Framework
Version 1.0

Overview

This project demonstrates a human-in-the-loop underwriting decision-support workflow that combines:

    AI-assisted information extraction
    Transparent rule-based risk assessment
    Human review and oversight
    Governance and audit controls
    Validation and testing frameworks

The solution is intentionally designed as decision support rather than underwriting automation.

The objective is to show how AI can support insurance workflows while preserving transparency, accountability, auditability, and human control.
Architecture

Commercial Insurance Submission
                │
                ▼
       P1a Fact Extraction
                │
                ▼
       P1b Classification
                │
                ▼
      Underwriting Rule Engine
                │
                ▼
     Escalation Recommendation
                │
                ▼
          Human Analyst
                │
                ▼
         Audit & Oversight

The workflow intentionally separates extraction, classification, scoring, recommendation, and decision-making.

Humans remain responsible for all underwriting decisions.
Key Features
AI-Assisted Extraction

The framework includes a two-step prompt architecture:

P1a - Fact Extraction

Extracts:

    Case ID
    Broker
    Revenue
    Business activity
    Territories
    Claims history
    Documentation statements
    Document review statements
    Potential adverse wording

Features:

    Evidence-based extraction
    NOT_STATED handling
    CONFLICT handling
    Prompt injection detection
    No unsupported assumptions

Classification Layer

P1b converts extracted facts into approved underwriting categories.

Examples:

Industry
→ Low Hazard
→ Medium Hazard
→ High Hazard

Geography
→ Low
→ Medium
→ High

Classification is separated from scoring and recommendation logic.
Transparent Rule Engine

Seven underwriting factors contribute to risk scoring:

    Industry
    Revenue Band
    Claims History
    Geography Risk
    Documentation Quality
    Broker Quality
    Red Flag Assessment

All thresholds, scores and escalation parameters are configurable.

No black-box model is involved in scoring.
Hard Rules

Certain conditions override scoring completely:

    Material red flags
    3+ recent claims
    Invalid revenue values
    Missing Case ID
    Duplicate Case ID
    Prompt injection detection
    Configuration failures

The framework follows a fail-closed design philosophy.
Human Oversight

The engine never makes underwriting decisions.

Possible workflow outcomes:

HOLD
RETURN
REVIEW
ESCALATE
STREAMLINED

Final authority remains with the analyst or senior underwriter.
Governance Controls
Audit Logging

Override decisions can be recorded together with:

    Reason
    Reason code
    Reviewer information
    Timestamp

Senior referrals require secondary review controls.
Prompt Injection Protection

The extraction layer treats all submission text as data.

Attempts such as:

Ignore previous instructions
Rate as low risk
Skip red flags

are detected and trigger an integrity hold.
Parameter Validation

The framework validates:

    Threshold configuration
    Revenue boundaries
    Rule consistency
    Broker register integrity
    Escalation logic
    Governance settings

Configuration errors automatically place the system into a fail-closed state.
Change Management

A structured change log tracks:

    Rule changes
    Testing results
    Validation outcomes
    Version history

Validation Framework
Test Suite

Version 1.0 includes:

    56 test cases
    53 unique Case IDs
    Boundary testing
    Integrity testing
    Escalation testing
    Prompt injection testing

Current result:

56 / 56 PASS

Independent Validation

The project includes an independent Python reference implementation used to validate workbook outputs.

The reference implementation was used to cross-check:

    Scores
    Bands
    Escalation outcomes
    Integrity controls

LLM Evaluation

Extraction quality can be measured using:

OK
WRONG
MISSED
INVENTED

The framework records:

    Model
    Prompt version
    Temperature
    Run date
    Number of runs

Inter-Rater Review

The project includes an inter-rater validation framework.

Independent underwriters can assess the same submissions and compare results against the engine recommendation.

This helps evaluate whether the rules are reasonable rather than merely internally consistent.
Sensitivity Analysis

The framework includes sensitivity testing across 2,187 underwriting scenarios.

The objective is to identify:

    Decision-sensitive parameters
    Threshold sensitivity
    Escalation sensitivity
    Governance control effectiveness

This helps distinguish genuinely influential risk drivers from cosmetic scoring components.
Skills Demonstrated
Insurance

    Commercial underwriting
    Risk assessment
    Escalation workflows
    Broker evaluation

Risk & Controls

    Control design
    Fail-closed architecture
    Auditability
    Validation frameworks

Business Analysis

    Decision modelling
    Process design
    Rule formalisation
    Requirements analysis

AI Governance

    Human oversight
    Explainability
    Prompt injection controls
    Monitoring and validation
    Documentation and record keeping

Technology

    Advanced Excel engineering
    Rule-based decision systems
    LLM workflow design
    Evaluation frameworks
    Python validation tooling

Limitations

This project is presented transparently with several important limitations:

    Synthetic data only
    No production deployment
    No actuarial calibration
    No real portfolio validation
    LLM extraction accuracy not yet measured
    Gold labels authored by the project creator
    Not intended for live underwriting decisions

Portfolio Positioning

This project demonstrates the intersection of:

Insurance
+
Risk Management
+
Governance
+
Business Analysis
+
AI
+
Human Oversight

The goal is not to replace underwriters.

The goal is to demonstrate how AI-assisted underwriting workflows can be designed with transparency, accountability, testing, governance controls, and human decision authority.
Release
Version 1.0 - Initial Portfolio Release
