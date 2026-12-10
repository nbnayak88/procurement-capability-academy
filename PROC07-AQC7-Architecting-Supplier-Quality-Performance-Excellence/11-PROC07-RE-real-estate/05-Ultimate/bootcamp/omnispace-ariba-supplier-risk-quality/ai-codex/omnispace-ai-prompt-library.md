# OmniSpace AI prompt library (PROC07)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OSP-01 Risk Profile Suggester (Recommend)

Owner: Supplier Risk Manager (OSP-R01). Suggests a risk profile for a supplier from spend, location and data handled.

### PR-OSP-001 Explain

```
Role: you assist the Supplier Risk Manager at OmniSpace. Use case: Risk Profile Suggester (AIU-OSP-01). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OSP-002 Draft

```
Role: you assist the Supplier Risk Manager at OmniSpace. Use case: Risk Profile Suggester (AIU-OSP-01). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the materials suppliers. Mark anything you are unsure of.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OSP-003 Check

```
Role: you assist the Supplier Risk Manager at OmniSpace. Use case: Risk Profile Suggester (AIU-OSP-01). Check the draft below against contractor financial checks, building safety certification and materials certificates. List each problem with the line it affects.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OSP-004 Explain a result

```
Role: you assist the Supplier Risk Manager at OmniSpace. Use case: Risk Profile Suggester (AIU-OSP-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OSP-005 Escalate

```
Role: you assist the Supplier Risk Manager at OmniSpace. Use case: Risk Profile Suggester (AIU-OSP-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

## AIU-OSP-02 Adverse News Matcher (Monitor)

Owner: AI Adverse News Steward (OSP-A02). Matches news to suppliers with the source and a confidence score.

### PR-OSP-006 Explain

```
Role: you assist the AI Adverse News Steward at OmniSpace. Use case: Adverse News Matcher (AIU-OSP-02). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

### PR-OSP-007 Draft

```
Role: you assist the AI Adverse News Steward at OmniSpace. Use case: Adverse News Matcher (AIU-OSP-02). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities providers. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

### PR-OSP-008 Check

```
Role: you assist the AI Adverse News Steward at OmniSpace. Use case: Adverse News Matcher (AIU-OSP-02). Check the draft below against contractor financial checks, building safety certification and materials certificates. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

### PR-OSP-009 Explain a result

```
Role: you assist the AI Adverse News Steward at OmniSpace. Use case: Adverse News Matcher (AIU-OSP-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

### PR-OSP-010 Escalate

```
Role: you assist the AI Adverse News Steward at OmniSpace. Use case: Adverse News Matcher (AIU-OSP-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

## AIU-OSP-03 Questionnaire Answer Checker (Recommend)

Owner: Compliance Officer (OSP-R04). Flags incomplete or inconsistent due diligence answers.

### PR-OSP-011 Explain

```
Role: you assist the Compliance Officer at OmniSpace. Use case: Questionnaire Answer Checker (AIU-OSP-03). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OSP-012 Draft

```
Role: you assist the Compliance Officer at OmniSpace. Use case: Questionnaire Answer Checker (AIU-OSP-03). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction contractors. Mark anything you are unsure of.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OSP-013 Check

```
Role: you assist the Compliance Officer at OmniSpace. Use case: Questionnaire Answer Checker (AIU-OSP-03). Check the draft below against contractor financial checks, building safety certification and materials certificates. List each problem with the line it affects.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OSP-014 Explain a result

```
Role: you assist the Compliance Officer at OmniSpace. Use case: Questionnaire Answer Checker (AIU-OSP-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OSP-015 Escalate

```
Role: you assist the Compliance Officer at OmniSpace. Use case: Questionnaire Answer Checker (AIU-OSP-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-OSP-04 Audit Plan Drafter (Draft)

Owner: Supplier Quality Engineer (OSP-R02). Drafts a risk-based audit plan with scope and dates.

### PR-OSP-016 Explain

```
Role: you assist the Supplier Quality Engineer at OmniSpace. Use case: Audit Plan Drafter (AIU-OSP-04). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OSP-017 Draft

```
Role: you assist the Supplier Quality Engineer at OmniSpace. Use case: Audit Plan Drafter (AIU-OSP-04). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the materials suppliers. Mark anything you are unsure of.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OSP-018 Check

```
Role: you assist the Supplier Quality Engineer at OmniSpace. Use case: Audit Plan Drafter (AIU-OSP-04). Check the draft below against contractor financial checks, building safety certification and materials certificates. List each problem with the line it affects.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OSP-019 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniSpace. Use case: Audit Plan Drafter (AIU-OSP-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OSP-020 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniSpace. Use case: Audit Plan Drafter (AIU-OSP-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OSP-05 Scorecard Builder (Recommend)

Owner: Category Manager (OSP-R03). Builds supplier scorecards from delivery and quality data with the data shown.

### PR-OSP-021 Explain

```
Role: you assist the Category Manager at OmniSpace. Use case: Scorecard Builder (AIU-OSP-05). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OSP-022 Draft

```
Role: you assist the Category Manager at OmniSpace. Use case: Scorecard Builder (AIU-OSP-05). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities providers. Mark anything you are unsure of.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OSP-023 Check

```
Role: you assist the Category Manager at OmniSpace. Use case: Scorecard Builder (AIU-OSP-05). Check the draft below against contractor financial checks, building safety certification and materials certificates. List each problem with the line it affects.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OSP-024 Explain a result

```
Role: you assist the Category Manager at OmniSpace. Use case: Scorecard Builder (AIU-OSP-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OSP-025 Escalate

```
Role: you assist the Category Manager at OmniSpace. Use case: Scorecard Builder (AIU-OSP-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

## AIU-OSP-06 Risk Threshold Alerter (Monitor)

Owner: AI Risk Signal Owner (OSP-A01). Alerts when a supplier's risk score crosses its threshold, with the drivers.

### PR-OSP-026 Explain

```
Role: you assist the AI Risk Signal Owner at OmniSpace. Use case: Risk Threshold Alerter (AIU-OSP-06). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

### PR-OSP-027 Draft

```
Role: you assist the AI Risk Signal Owner at OmniSpace. Use case: Risk Threshold Alerter (AIU-OSP-06). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction contractors. Mark anything you are unsure of.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

### PR-OSP-028 Check

```
Role: you assist the AI Risk Signal Owner at OmniSpace. Use case: Risk Threshold Alerter (AIU-OSP-06). Check the draft below against contractor financial checks, building safety certification and materials certificates. List each problem with the line it affects.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

### PR-OSP-029 Explain a result

```
Role: you assist the AI Risk Signal Owner at OmniSpace. Use case: Risk Threshold Alerter (AIU-OSP-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

### PR-OSP-030 Escalate

```
Role: you assist the AI Risk Signal Owner at OmniSpace. Use case: Risk Threshold Alerter (AIU-OSP-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

## AIU-OSP-07 Exposure Linker (Recommend)

Owner: Supplier Risk Manager (OSP-R01). Lists contracts, orders and plants affected by a supplier alert.

### PR-OSP-031 Explain

```
Role: you assist the Supplier Risk Manager at OmniSpace. Use case: Exposure Linker (AIU-OSP-07). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OSP-032 Draft

```
Role: you assist the Supplier Risk Manager at OmniSpace. Use case: Exposure Linker (AIU-OSP-07). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the materials suppliers. Mark anything you are unsure of.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OSP-033 Check

```
Role: you assist the Supplier Risk Manager at OmniSpace. Use case: Exposure Linker (AIU-OSP-07). Check the draft below against contractor financial checks, building safety certification and materials certificates. List each problem with the line it affects.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OSP-034 Explain a result

```
Role: you assist the Supplier Risk Manager at OmniSpace. Use case: Exposure Linker (AIU-OSP-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OSP-035 Escalate

```
Role: you assist the Supplier Risk Manager at OmniSpace. Use case: Exposure Linker (AIU-OSP-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

## AIU-OSP-08 Root Cause Draft Reviewer (Draft)

Owner: AI Corrective Action Reviewer (OSP-A03). Checks a supplier's corrective action plan for a clear root cause and evidence.

### PR-OSP-036 Explain

```
Role: you assist the AI Corrective Action Reviewer at OmniSpace. Use case: Root Cause Draft Reviewer (AIU-OSP-08). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

### PR-OSP-037 Draft

```
Role: you assist the AI Corrective Action Reviewer at OmniSpace. Use case: Root Cause Draft Reviewer (AIU-OSP-08). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities providers. Mark anything you are unsure of.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

### PR-OSP-038 Check

```
Role: you assist the AI Corrective Action Reviewer at OmniSpace. Use case: Root Cause Draft Reviewer (AIU-OSP-08). Check the draft below against contractor financial checks, building safety certification and materials certificates. List each problem with the line it affects.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

### PR-OSP-039 Explain a result

```
Role: you assist the AI Corrective Action Reviewer at OmniSpace. Use case: Root Cause Draft Reviewer (AIU-OSP-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

### PR-OSP-040 Escalate

```
Role: you assist the AI Corrective Action Reviewer at OmniSpace. Use case: Root Cause Draft Reviewer (AIU-OSP-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

## AIU-OSP-09 Repeat Issue Detector (Monitor)

Owner: Plant Quality Lead (OSP-R07). Flags suppliers with repeated issues of the same type.

### PR-OSP-041 Explain

```
Role: you assist the Plant Quality Lead at OmniSpace. Use case: Repeat Issue Detector (AIU-OSP-09). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

### PR-OSP-042 Draft

```
Role: you assist the Plant Quality Lead at OmniSpace. Use case: Repeat Issue Detector (AIU-OSP-09). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction contractors. Mark anything you are unsure of.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

### PR-OSP-043 Check

```
Role: you assist the Plant Quality Lead at OmniSpace. Use case: Repeat Issue Detector (AIU-OSP-09). Check the draft below against contractor financial checks, building safety certification and materials certificates. List each problem with the line it affects.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

### PR-OSP-044 Explain a result

```
Role: you assist the Plant Quality Lead at OmniSpace. Use case: Repeat Issue Detector (AIU-OSP-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

### PR-OSP-045 Escalate

```
Role: you assist the Plant Quality Lead at OmniSpace. Use case: Repeat Issue Detector (AIU-OSP-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

## AIU-OSP-10 Risk Report Drafter (Draft)

Owner: Supplier Risk Manager (OSP-R01). Drafts the monthly risk report, labelling scenario and measured figures.

### PR-OSP-046 Explain

```
Role: you assist the Supplier Risk Manager at OmniSpace. Use case: Risk Report Drafter (AIU-OSP-10). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OSP-047 Draft

```
Role: you assist the Supplier Risk Manager at OmniSpace. Use case: Risk Report Drafter (AIU-OSP-10). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the materials suppliers. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OSP-048 Check

```
Role: you assist the Supplier Risk Manager at OmniSpace. Use case: Risk Report Drafter (AIU-OSP-10). Check the draft below against contractor financial checks, building safety certification and materials certificates. List each problem with the line it affects.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OSP-049 Explain a result

```
Role: you assist the Supplier Risk Manager at OmniSpace. Use case: Risk Report Drafter (AIU-OSP-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OSP-050 Escalate

```
Role: you assist the Supplier Risk Manager at OmniSpace. Use case: Risk Report Drafter (AIU-OSP-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

## AIU-OSP-11 Expired Acceptance Checker (Monitor)

Owner: Internal Audit Lead (OSP-R11). Lists risk acceptances that are expired or have no owner.

### PR-OSP-051 Explain

```
Role: you assist the Internal Audit Lead at OmniSpace. Use case: Expired Acceptance Checker (AIU-OSP-11). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OSP-052 Draft

```
Role: you assist the Internal Audit Lead at OmniSpace. Use case: Expired Acceptance Checker (AIU-OSP-11). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities providers. Mark anything you are unsure of.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OSP-053 Check

```
Role: you assist the Internal Audit Lead at OmniSpace. Use case: Expired Acceptance Checker (AIU-OSP-11). Check the draft below against contractor financial checks, building safety certification and materials certificates. List each problem with the line it affects.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OSP-054 Explain a result

```
Role: you assist the Internal Audit Lead at OmniSpace. Use case: Expired Acceptance Checker (AIU-OSP-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OSP-055 Escalate

```
Role: you assist the Internal Audit Lead at OmniSpace. Use case: Expired Acceptance Checker (AIU-OSP-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

## AIU-OSP-12 Risk Score Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OSP-A04). Checks whether scores differ by region, size or ownership without evidence.

### PR-OSP-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Risk Score Fairness Auditor (AIU-OSP-12). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Risk Score Fairness Auditor (AIU-OSP-12). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction contractors. Mark anything you are unsure of.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Risk Score Fairness Auditor (AIU-OSP-12). Check the draft below against contractor financial checks, building safety certification and materials certificates. List each problem with the line it affects.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Risk Score Fairness Auditor (AIU-OSP-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Risk Score Fairness Auditor (AIU-OSP-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
