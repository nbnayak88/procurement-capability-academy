# OmniWorks AI prompt library (PROC07)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OW-01 Risk Profile Suggester (Recommend)

Owner: Supplier Risk Manager (OW-R01). Suggests a risk profile for a supplier from spend, location and data handled.

### PR-OW-001 Explain

```
Role: you assist the Supplier Risk Manager at OmniWorks. Use case: Risk Profile Suggester (AIU-OW-01). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OW-002 Draft

```
Role: you assist the Supplier Risk Manager at OmniWorks. Use case: Risk Profile Suggester (AIU-OW-01). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the subcontract machining suppliers. Mark anything you are unsure of.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OW-003 Check

```
Role: you assist the Supplier Risk Manager at OmniWorks. Use case: Risk Profile Suggester (AIU-OW-01). Check the draft below against production part approval, first-article inspection and export control checks. List each problem with the line it affects.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OW-004 Explain a result

```
Role: you assist the Supplier Risk Manager at OmniWorks. Use case: Risk Profile Suggester (AIU-OW-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OW-005 Escalate

```
Role: you assist the Supplier Risk Manager at OmniWorks. Use case: Risk Profile Suggester (AIU-OW-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

## AIU-OW-02 Adverse News Matcher (Monitor)

Owner: AI Adverse News Steward (OW-A02). Matches news to suppliers with the source and a confidence score.

### PR-OW-006 Explain

```
Role: you assist the AI Adverse News Steward at OmniWorks. Use case: Adverse News Matcher (AIU-OW-02). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

### PR-OW-007 Draft

```
Role: you assist the AI Adverse News Steward at OmniWorks. Use case: Adverse News Matcher (AIU-OW-02). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the casting suppliers. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

### PR-OW-008 Check

```
Role: you assist the AI Adverse News Steward at OmniWorks. Use case: Adverse News Matcher (AIU-OW-02). Check the draft below against production part approval, first-article inspection and export control checks. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

### PR-OW-009 Explain a result

```
Role: you assist the AI Adverse News Steward at OmniWorks. Use case: Adverse News Matcher (AIU-OW-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

### PR-OW-010 Escalate

```
Role: you assist the AI Adverse News Steward at OmniWorks. Use case: Adverse News Matcher (AIU-OW-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

## AIU-OW-03 Questionnaire Answer Checker (Recommend)

Owner: Compliance Officer (OW-R04). Flags incomplete or inconsistent due diligence answers.

### PR-OW-011 Explain

```
Role: you assist the Compliance Officer at OmniWorks. Use case: Questionnaire Answer Checker (AIU-OW-03). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OW-012 Draft

```
Role: you assist the Compliance Officer at OmniWorks. Use case: Questionnaire Answer Checker (AIU-OW-03). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the component suppliers. Mark anything you are unsure of.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OW-013 Check

```
Role: you assist the Compliance Officer at OmniWorks. Use case: Questionnaire Answer Checker (AIU-OW-03). Check the draft below against production part approval, first-article inspection and export control checks. List each problem with the line it affects.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OW-014 Explain a result

```
Role: you assist the Compliance Officer at OmniWorks. Use case: Questionnaire Answer Checker (AIU-OW-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OW-015 Escalate

```
Role: you assist the Compliance Officer at OmniWorks. Use case: Questionnaire Answer Checker (AIU-OW-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-OW-04 Audit Plan Drafter (Draft)

Owner: Supplier Quality Engineer (OW-R02). Drafts a risk-based audit plan with scope and dates.

### PR-OW-016 Explain

```
Role: you assist the Supplier Quality Engineer at OmniWorks. Use case: Audit Plan Drafter (AIU-OW-04). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OW-017 Draft

```
Role: you assist the Supplier Quality Engineer at OmniWorks. Use case: Audit Plan Drafter (AIU-OW-04). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the subcontract machining suppliers. Mark anything you are unsure of.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OW-018 Check

```
Role: you assist the Supplier Quality Engineer at OmniWorks. Use case: Audit Plan Drafter (AIU-OW-04). Check the draft below against production part approval, first-article inspection and export control checks. List each problem with the line it affects.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OW-019 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniWorks. Use case: Audit Plan Drafter (AIU-OW-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OW-020 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniWorks. Use case: Audit Plan Drafter (AIU-OW-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OW-05 Scorecard Builder (Recommend)

Owner: Category Manager (OW-R03). Builds supplier scorecards from delivery and quality data with the data shown.

### PR-OW-021 Explain

```
Role: you assist the Category Manager at OmniWorks. Use case: Scorecard Builder (AIU-OW-05). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OW-022 Draft

```
Role: you assist the Category Manager at OmniWorks. Use case: Scorecard Builder (AIU-OW-05). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the casting suppliers. Mark anything you are unsure of.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OW-023 Check

```
Role: you assist the Category Manager at OmniWorks. Use case: Scorecard Builder (AIU-OW-05). Check the draft below against production part approval, first-article inspection and export control checks. List each problem with the line it affects.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OW-024 Explain a result

```
Role: you assist the Category Manager at OmniWorks. Use case: Scorecard Builder (AIU-OW-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OW-025 Escalate

```
Role: you assist the Category Manager at OmniWorks. Use case: Scorecard Builder (AIU-OW-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

## AIU-OW-06 Risk Threshold Alerter (Monitor)

Owner: AI Risk Signal Owner (OW-A01). Alerts when a supplier's risk score crosses its threshold, with the drivers.

### PR-OW-026 Explain

```
Role: you assist the AI Risk Signal Owner at OmniWorks. Use case: Risk Threshold Alerter (AIU-OW-06). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

### PR-OW-027 Draft

```
Role: you assist the AI Risk Signal Owner at OmniWorks. Use case: Risk Threshold Alerter (AIU-OW-06). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the component suppliers. Mark anything you are unsure of.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

### PR-OW-028 Check

```
Role: you assist the AI Risk Signal Owner at OmniWorks. Use case: Risk Threshold Alerter (AIU-OW-06). Check the draft below against production part approval, first-article inspection and export control checks. List each problem with the line it affects.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

### PR-OW-029 Explain a result

```
Role: you assist the AI Risk Signal Owner at OmniWorks. Use case: Risk Threshold Alerter (AIU-OW-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

### PR-OW-030 Escalate

```
Role: you assist the AI Risk Signal Owner at OmniWorks. Use case: Risk Threshold Alerter (AIU-OW-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

## AIU-OW-07 Exposure Linker (Recommend)

Owner: Supplier Risk Manager (OW-R01). Lists contracts, orders and plants affected by a supplier alert.

### PR-OW-031 Explain

```
Role: you assist the Supplier Risk Manager at OmniWorks. Use case: Exposure Linker (AIU-OW-07). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OW-032 Draft

```
Role: you assist the Supplier Risk Manager at OmniWorks. Use case: Exposure Linker (AIU-OW-07). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the subcontract machining suppliers. Mark anything you are unsure of.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OW-033 Check

```
Role: you assist the Supplier Risk Manager at OmniWorks. Use case: Exposure Linker (AIU-OW-07). Check the draft below against production part approval, first-article inspection and export control checks. List each problem with the line it affects.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OW-034 Explain a result

```
Role: you assist the Supplier Risk Manager at OmniWorks. Use case: Exposure Linker (AIU-OW-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OW-035 Escalate

```
Role: you assist the Supplier Risk Manager at OmniWorks. Use case: Exposure Linker (AIU-OW-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

## AIU-OW-08 Root Cause Draft Reviewer (Draft)

Owner: AI Corrective Action Reviewer (OW-A03). Checks a supplier's corrective action plan for a clear root cause and evidence.

### PR-OW-036 Explain

```
Role: you assist the AI Corrective Action Reviewer at OmniWorks. Use case: Root Cause Draft Reviewer (AIU-OW-08). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

### PR-OW-037 Draft

```
Role: you assist the AI Corrective Action Reviewer at OmniWorks. Use case: Root Cause Draft Reviewer (AIU-OW-08). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the casting suppliers. Mark anything you are unsure of.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

### PR-OW-038 Check

```
Role: you assist the AI Corrective Action Reviewer at OmniWorks. Use case: Root Cause Draft Reviewer (AIU-OW-08). Check the draft below against production part approval, first-article inspection and export control checks. List each problem with the line it affects.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

### PR-OW-039 Explain a result

```
Role: you assist the AI Corrective Action Reviewer at OmniWorks. Use case: Root Cause Draft Reviewer (AIU-OW-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

### PR-OW-040 Escalate

```
Role: you assist the AI Corrective Action Reviewer at OmniWorks. Use case: Root Cause Draft Reviewer (AIU-OW-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

## AIU-OW-09 Repeat Issue Detector (Monitor)

Owner: Plant Quality Lead (OW-R07). Flags suppliers with repeated issues of the same type.

### PR-OW-041 Explain

```
Role: you assist the Plant Quality Lead at OmniWorks. Use case: Repeat Issue Detector (AIU-OW-09). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

### PR-OW-042 Draft

```
Role: you assist the Plant Quality Lead at OmniWorks. Use case: Repeat Issue Detector (AIU-OW-09). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the component suppliers. Mark anything you are unsure of.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

### PR-OW-043 Check

```
Role: you assist the Plant Quality Lead at OmniWorks. Use case: Repeat Issue Detector (AIU-OW-09). Check the draft below against production part approval, first-article inspection and export control checks. List each problem with the line it affects.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

### PR-OW-044 Explain a result

```
Role: you assist the Plant Quality Lead at OmniWorks. Use case: Repeat Issue Detector (AIU-OW-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

### PR-OW-045 Escalate

```
Role: you assist the Plant Quality Lead at OmniWorks. Use case: Repeat Issue Detector (AIU-OW-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

## AIU-OW-10 Risk Report Drafter (Draft)

Owner: Supplier Risk Manager (OW-R01). Drafts the monthly risk report, labelling scenario and measured figures.

### PR-OW-046 Explain

```
Role: you assist the Supplier Risk Manager at OmniWorks. Use case: Risk Report Drafter (AIU-OW-10). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OW-047 Draft

```
Role: you assist the Supplier Risk Manager at OmniWorks. Use case: Risk Report Drafter (AIU-OW-10). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the subcontract machining suppliers. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OW-048 Check

```
Role: you assist the Supplier Risk Manager at OmniWorks. Use case: Risk Report Drafter (AIU-OW-10). Check the draft below against production part approval, first-article inspection and export control checks. List each problem with the line it affects.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OW-049 Explain a result

```
Role: you assist the Supplier Risk Manager at OmniWorks. Use case: Risk Report Drafter (AIU-OW-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OW-050 Escalate

```
Role: you assist the Supplier Risk Manager at OmniWorks. Use case: Risk Report Drafter (AIU-OW-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

## AIU-OW-11 Expired Acceptance Checker (Monitor)

Owner: Internal Audit Lead (OW-R11). Lists risk acceptances that are expired or have no owner.

### PR-OW-051 Explain

```
Role: you assist the Internal Audit Lead at OmniWorks. Use case: Expired Acceptance Checker (AIU-OW-11). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OW-052 Draft

```
Role: you assist the Internal Audit Lead at OmniWorks. Use case: Expired Acceptance Checker (AIU-OW-11). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the casting suppliers. Mark anything you are unsure of.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OW-053 Check

```
Role: you assist the Internal Audit Lead at OmniWorks. Use case: Expired Acceptance Checker (AIU-OW-11). Check the draft below against production part approval, first-article inspection and export control checks. List each problem with the line it affects.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OW-054 Explain a result

```
Role: you assist the Internal Audit Lead at OmniWorks. Use case: Expired Acceptance Checker (AIU-OW-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OW-055 Escalate

```
Role: you assist the Internal Audit Lead at OmniWorks. Use case: Expired Acceptance Checker (AIU-OW-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

## AIU-OW-12 Risk Score Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OW-A04). Checks whether scores differ by region, size or ownership without evidence.

### PR-OW-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Risk Score Fairness Auditor (AIU-OW-12). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Risk Score Fairness Auditor (AIU-OW-12). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the component suppliers. Mark anything you are unsure of.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Risk Score Fairness Auditor (AIU-OW-12). Check the draft below against production part approval, first-article inspection and export control checks. List each problem with the line it affects.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Risk Score Fairness Auditor (AIU-OW-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Risk Score Fairness Auditor (AIU-OW-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
