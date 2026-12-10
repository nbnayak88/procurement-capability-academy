# OmniVerse AI prompt library (PROC07)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVE-01 Risk Profile Suggester (Recommend)

Owner: Supplier Risk Manager (OVE-R01). Suggests a risk profile for a supplier from spend, location and data handled.

### PR-OVE-001 Explain

```
Role: you assist the Supplier Risk Manager at OmniVerse. Use case: Risk Profile Suggester (AIU-OVE-01). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OVE-002 Draft

```
Role: you assist the Supplier Risk Manager at OmniVerse. Use case: Risk Profile Suggester (AIU-OVE-01). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the chemicals suppliers. Mark anything you are unsure of.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OVE-003 Check

```
Role: you assist the Supplier Risk Manager at OmniVerse. Use case: Risk Profile Suggester (AIU-OVE-01). Check the draft below against sanctions screening, contractor safety records and joint-venture partner reporting. List each problem with the line it affects.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OVE-004 Explain a result

```
Role: you assist the Supplier Risk Manager at OmniVerse. Use case: Risk Profile Suggester (AIU-OVE-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OVE-005 Escalate

```
Role: you assist the Supplier Risk Manager at OmniVerse. Use case: Risk Profile Suggester (AIU-OVE-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

## AIU-OVE-02 Adverse News Matcher (Monitor)

Owner: AI Adverse News Steward (OVE-A02). Matches news to suppliers with the source and a confidence score.

### PR-OVE-006 Explain

```
Role: you assist the AI Adverse News Steward at OmniVerse. Use case: Adverse News Matcher (AIU-OVE-02). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

### PR-OVE-007 Draft

```
Role: you assist the AI Adverse News Steward at OmniVerse. Use case: Adverse News Matcher (AIU-OVE-02). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the offshore contractors. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

### PR-OVE-008 Check

```
Role: you assist the AI Adverse News Steward at OmniVerse. Use case: Adverse News Matcher (AIU-OVE-02). Check the draft below against sanctions screening, contractor safety records and joint-venture partner reporting. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

### PR-OVE-009 Explain a result

```
Role: you assist the AI Adverse News Steward at OmniVerse. Use case: Adverse News Matcher (AIU-OVE-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

### PR-OVE-010 Escalate

```
Role: you assist the AI Adverse News Steward at OmniVerse. Use case: Adverse News Matcher (AIU-OVE-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

## AIU-OVE-03 Questionnaire Answer Checker (Recommend)

Owner: Compliance Officer (OVE-R04). Flags incomplete or inconsistent due diligence answers.

### PR-OVE-011 Explain

```
Role: you assist the Compliance Officer at OmniVerse. Use case: Questionnaire Answer Checker (AIU-OVE-03). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OVE-012 Draft

```
Role: you assist the Compliance Officer at OmniVerse. Use case: Questionnaire Answer Checker (AIU-OVE-03). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the critical equipment suppliers. Mark anything you are unsure of.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OVE-013 Check

```
Role: you assist the Compliance Officer at OmniVerse. Use case: Questionnaire Answer Checker (AIU-OVE-03). Check the draft below against sanctions screening, contractor safety records and joint-venture partner reporting. List each problem with the line it affects.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OVE-014 Explain a result

```
Role: you assist the Compliance Officer at OmniVerse. Use case: Questionnaire Answer Checker (AIU-OVE-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OVE-015 Escalate

```
Role: you assist the Compliance Officer at OmniVerse. Use case: Questionnaire Answer Checker (AIU-OVE-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-OVE-04 Audit Plan Drafter (Draft)

Owner: Supplier Quality Engineer (OVE-R02). Drafts a risk-based audit plan with scope and dates.

### PR-OVE-016 Explain

```
Role: you assist the Supplier Quality Engineer at OmniVerse. Use case: Audit Plan Drafter (AIU-OVE-04). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVE-017 Draft

```
Role: you assist the Supplier Quality Engineer at OmniVerse. Use case: Audit Plan Drafter (AIU-OVE-04). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the chemicals suppliers. Mark anything you are unsure of.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVE-018 Check

```
Role: you assist the Supplier Quality Engineer at OmniVerse. Use case: Audit Plan Drafter (AIU-OVE-04). Check the draft below against sanctions screening, contractor safety records and joint-venture partner reporting. List each problem with the line it affects.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVE-019 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniVerse. Use case: Audit Plan Drafter (AIU-OVE-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVE-020 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniVerse. Use case: Audit Plan Drafter (AIU-OVE-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OVE-05 Scorecard Builder (Recommend)

Owner: Category Manager (OVE-R03). Builds supplier scorecards from delivery and quality data with the data shown.

### PR-OVE-021 Explain

```
Role: you assist the Category Manager at OmniVerse. Use case: Scorecard Builder (AIU-OVE-05). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OVE-022 Draft

```
Role: you assist the Category Manager at OmniVerse. Use case: Scorecard Builder (AIU-OVE-05). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the offshore contractors. Mark anything you are unsure of.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OVE-023 Check

```
Role: you assist the Category Manager at OmniVerse. Use case: Scorecard Builder (AIU-OVE-05). Check the draft below against sanctions screening, contractor safety records and joint-venture partner reporting. List each problem with the line it affects.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OVE-024 Explain a result

```
Role: you assist the Category Manager at OmniVerse. Use case: Scorecard Builder (AIU-OVE-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OVE-025 Escalate

```
Role: you assist the Category Manager at OmniVerse. Use case: Scorecard Builder (AIU-OVE-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

## AIU-OVE-06 Risk Threshold Alerter (Monitor)

Owner: AI Risk Signal Owner (OVE-A01). Alerts when a supplier's risk score crosses its threshold, with the drivers.

### PR-OVE-026 Explain

```
Role: you assist the AI Risk Signal Owner at OmniVerse. Use case: Risk Threshold Alerter (AIU-OVE-06). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

### PR-OVE-027 Draft

```
Role: you assist the AI Risk Signal Owner at OmniVerse. Use case: Risk Threshold Alerter (AIU-OVE-06). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the critical equipment suppliers. Mark anything you are unsure of.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

### PR-OVE-028 Check

```
Role: you assist the AI Risk Signal Owner at OmniVerse. Use case: Risk Threshold Alerter (AIU-OVE-06). Check the draft below against sanctions screening, contractor safety records and joint-venture partner reporting. List each problem with the line it affects.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

### PR-OVE-029 Explain a result

```
Role: you assist the AI Risk Signal Owner at OmniVerse. Use case: Risk Threshold Alerter (AIU-OVE-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

### PR-OVE-030 Escalate

```
Role: you assist the AI Risk Signal Owner at OmniVerse. Use case: Risk Threshold Alerter (AIU-OVE-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

## AIU-OVE-07 Exposure Linker (Recommend)

Owner: Supplier Risk Manager (OVE-R01). Lists contracts, orders and plants affected by a supplier alert.

### PR-OVE-031 Explain

```
Role: you assist the Supplier Risk Manager at OmniVerse. Use case: Exposure Linker (AIU-OVE-07). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OVE-032 Draft

```
Role: you assist the Supplier Risk Manager at OmniVerse. Use case: Exposure Linker (AIU-OVE-07). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the chemicals suppliers. Mark anything you are unsure of.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OVE-033 Check

```
Role: you assist the Supplier Risk Manager at OmniVerse. Use case: Exposure Linker (AIU-OVE-07). Check the draft below against sanctions screening, contractor safety records and joint-venture partner reporting. List each problem with the line it affects.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OVE-034 Explain a result

```
Role: you assist the Supplier Risk Manager at OmniVerse. Use case: Exposure Linker (AIU-OVE-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OVE-035 Escalate

```
Role: you assist the Supplier Risk Manager at OmniVerse. Use case: Exposure Linker (AIU-OVE-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

## AIU-OVE-08 Root Cause Draft Reviewer (Draft)

Owner: AI Corrective Action Reviewer (OVE-A03). Checks a supplier's corrective action plan for a clear root cause and evidence.

### PR-OVE-036 Explain

```
Role: you assist the AI Corrective Action Reviewer at OmniVerse. Use case: Root Cause Draft Reviewer (AIU-OVE-08). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

### PR-OVE-037 Draft

```
Role: you assist the AI Corrective Action Reviewer at OmniVerse. Use case: Root Cause Draft Reviewer (AIU-OVE-08). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the offshore contractors. Mark anything you are unsure of.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

### PR-OVE-038 Check

```
Role: you assist the AI Corrective Action Reviewer at OmniVerse. Use case: Root Cause Draft Reviewer (AIU-OVE-08). Check the draft below against sanctions screening, contractor safety records and joint-venture partner reporting. List each problem with the line it affects.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

### PR-OVE-039 Explain a result

```
Role: you assist the AI Corrective Action Reviewer at OmniVerse. Use case: Root Cause Draft Reviewer (AIU-OVE-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

### PR-OVE-040 Escalate

```
Role: you assist the AI Corrective Action Reviewer at OmniVerse. Use case: Root Cause Draft Reviewer (AIU-OVE-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

## AIU-OVE-09 Repeat Issue Detector (Monitor)

Owner: Plant Quality Lead (OVE-R07). Flags suppliers with repeated issues of the same type.

### PR-OVE-041 Explain

```
Role: you assist the Plant Quality Lead at OmniVerse. Use case: Repeat Issue Detector (AIU-OVE-09). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

### PR-OVE-042 Draft

```
Role: you assist the Plant Quality Lead at OmniVerse. Use case: Repeat Issue Detector (AIU-OVE-09). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the critical equipment suppliers. Mark anything you are unsure of.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

### PR-OVE-043 Check

```
Role: you assist the Plant Quality Lead at OmniVerse. Use case: Repeat Issue Detector (AIU-OVE-09). Check the draft below against sanctions screening, contractor safety records and joint-venture partner reporting. List each problem with the line it affects.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

### PR-OVE-044 Explain a result

```
Role: you assist the Plant Quality Lead at OmniVerse. Use case: Repeat Issue Detector (AIU-OVE-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

### PR-OVE-045 Escalate

```
Role: you assist the Plant Quality Lead at OmniVerse. Use case: Repeat Issue Detector (AIU-OVE-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

## AIU-OVE-10 Risk Report Drafter (Draft)

Owner: Supplier Risk Manager (OVE-R01). Drafts the monthly risk report, labelling scenario and measured figures.

### PR-OVE-046 Explain

```
Role: you assist the Supplier Risk Manager at OmniVerse. Use case: Risk Report Drafter (AIU-OVE-10). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OVE-047 Draft

```
Role: you assist the Supplier Risk Manager at OmniVerse. Use case: Risk Report Drafter (AIU-OVE-10). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the chemicals suppliers. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OVE-048 Check

```
Role: you assist the Supplier Risk Manager at OmniVerse. Use case: Risk Report Drafter (AIU-OVE-10). Check the draft below against sanctions screening, contractor safety records and joint-venture partner reporting. List each problem with the line it affects.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OVE-049 Explain a result

```
Role: you assist the Supplier Risk Manager at OmniVerse. Use case: Risk Report Drafter (AIU-OVE-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OVE-050 Escalate

```
Role: you assist the Supplier Risk Manager at OmniVerse. Use case: Risk Report Drafter (AIU-OVE-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

## AIU-OVE-11 Expired Acceptance Checker (Monitor)

Owner: Internal Audit Lead (OVE-R11). Lists risk acceptances that are expired or have no owner.

### PR-OVE-051 Explain

```
Role: you assist the Internal Audit Lead at OmniVerse. Use case: Expired Acceptance Checker (AIU-OVE-11). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OVE-052 Draft

```
Role: you assist the Internal Audit Lead at OmniVerse. Use case: Expired Acceptance Checker (AIU-OVE-11). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the offshore contractors. Mark anything you are unsure of.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OVE-053 Check

```
Role: you assist the Internal Audit Lead at OmniVerse. Use case: Expired Acceptance Checker (AIU-OVE-11). Check the draft below against sanctions screening, contractor safety records and joint-venture partner reporting. List each problem with the line it affects.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OVE-054 Explain a result

```
Role: you assist the Internal Audit Lead at OmniVerse. Use case: Expired Acceptance Checker (AIU-OVE-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OVE-055 Escalate

```
Role: you assist the Internal Audit Lead at OmniVerse. Use case: Expired Acceptance Checker (AIU-OVE-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

## AIU-OVE-12 Risk Score Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVE-A04). Checks whether scores differ by region, size or ownership without evidence.

### PR-OVE-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Risk Score Fairness Auditor (AIU-OVE-12). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Risk Score Fairness Auditor (AIU-OVE-12). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the critical equipment suppliers. Mark anything you are unsure of.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Risk Score Fairness Auditor (AIU-OVE-12). Check the draft below against sanctions screening, contractor safety records and joint-venture partner reporting. List each problem with the line it affects.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Risk Score Fairness Auditor (AIU-OVE-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Risk Score Fairness Auditor (AIU-OVE-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
