# OmniDaily AI prompt library (PROC07)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-ODG-01 Risk Profile Suggester (Recommend)

Owner: Supplier Risk Manager (ODG-R01). Suggests a risk profile for a supplier from spend, location and data handled.

### PR-ODG-001 Explain

```
Role: you assist the Supplier Risk Manager at OmniDaily. Use case: Risk Profile Suggester (AIU-ODG-01). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-ODG-002 Draft

```
Role: you assist the Supplier Risk Manager at OmniDaily. Use case: Risk Profile Suggester (AIU-ODG-01). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the packaging suppliers. Mark anything you are unsure of.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-ODG-003 Check

```
Role: you assist the Supplier Risk Manager at OmniDaily. Use case: Risk Profile Suggester (AIU-ODG-01). Check the draft below against food-safety certification, allergen control and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-ODG-004 Explain a result

```
Role: you assist the Supplier Risk Manager at OmniDaily. Use case: Risk Profile Suggester (AIU-ODG-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-ODG-005 Escalate

```
Role: you assist the Supplier Risk Manager at OmniDaily. Use case: Risk Profile Suggester (AIU-ODG-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

## AIU-ODG-02 Adverse News Matcher (Monitor)

Owner: AI Adverse News Steward (ODG-A02). Matches news to suppliers with the source and a confidence score.

### PR-ODG-006 Explain

```
Role: you assist the AI Adverse News Steward at OmniDaily. Use case: Adverse News Matcher (AIU-ODG-02). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

### PR-ODG-007 Draft

```
Role: you assist the AI Adverse News Steward at OmniDaily. Use case: Adverse News Matcher (AIU-ODG-02). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the co-packers. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

### PR-ODG-008 Check

```
Role: you assist the AI Adverse News Steward at OmniDaily. Use case: Adverse News Matcher (AIU-ODG-02). Check the draft below against food-safety certification, allergen control and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

### PR-ODG-009 Explain a result

```
Role: you assist the AI Adverse News Steward at OmniDaily. Use case: Adverse News Matcher (AIU-ODG-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

### PR-ODG-010 Escalate

```
Role: you assist the AI Adverse News Steward at OmniDaily. Use case: Adverse News Matcher (AIU-ODG-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

## AIU-ODG-03 Questionnaire Answer Checker (Recommend)

Owner: Compliance Officer (ODG-R04). Flags incomplete or inconsistent due diligence answers.

### PR-ODG-011 Explain

```
Role: you assist the Compliance Officer at OmniDaily. Use case: Questionnaire Answer Checker (AIU-ODG-03). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-ODG-012 Draft

```
Role: you assist the Compliance Officer at OmniDaily. Use case: Questionnaire Answer Checker (AIU-ODG-03). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredient suppliers. Mark anything you are unsure of.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-ODG-013 Check

```
Role: you assist the Compliance Officer at OmniDaily. Use case: Questionnaire Answer Checker (AIU-ODG-03). Check the draft below against food-safety certification, allergen control and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-ODG-014 Explain a result

```
Role: you assist the Compliance Officer at OmniDaily. Use case: Questionnaire Answer Checker (AIU-ODG-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-ODG-015 Escalate

```
Role: you assist the Compliance Officer at OmniDaily. Use case: Questionnaire Answer Checker (AIU-ODG-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-ODG-04 Audit Plan Drafter (Draft)

Owner: Supplier Quality Engineer (ODG-R02). Drafts a risk-based audit plan with scope and dates.

### PR-ODG-016 Explain

```
Role: you assist the Supplier Quality Engineer at OmniDaily. Use case: Audit Plan Drafter (AIU-ODG-04). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-ODG-017 Draft

```
Role: you assist the Supplier Quality Engineer at OmniDaily. Use case: Audit Plan Drafter (AIU-ODG-04). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the packaging suppliers. Mark anything you are unsure of.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-ODG-018 Check

```
Role: you assist the Supplier Quality Engineer at OmniDaily. Use case: Audit Plan Drafter (AIU-ODG-04). Check the draft below against food-safety certification, allergen control and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-ODG-019 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniDaily. Use case: Audit Plan Drafter (AIU-ODG-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-ODG-020 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniDaily. Use case: Audit Plan Drafter (AIU-ODG-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-ODG-05 Scorecard Builder (Recommend)

Owner: Category Manager (ODG-R03). Builds supplier scorecards from delivery and quality data with the data shown.

### PR-ODG-021 Explain

```
Role: you assist the Category Manager at OmniDaily. Use case: Scorecard Builder (AIU-ODG-05). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-ODG-022 Draft

```
Role: you assist the Category Manager at OmniDaily. Use case: Scorecard Builder (AIU-ODG-05). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the co-packers. Mark anything you are unsure of.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-ODG-023 Check

```
Role: you assist the Category Manager at OmniDaily. Use case: Scorecard Builder (AIU-ODG-05). Check the draft below against food-safety certification, allergen control and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-ODG-024 Explain a result

```
Role: you assist the Category Manager at OmniDaily. Use case: Scorecard Builder (AIU-ODG-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-ODG-025 Escalate

```
Role: you assist the Category Manager at OmniDaily. Use case: Scorecard Builder (AIU-ODG-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

## AIU-ODG-06 Risk Threshold Alerter (Monitor)

Owner: AI Risk Signal Owner (ODG-A01). Alerts when a supplier's risk score crosses its threshold, with the drivers.

### PR-ODG-026 Explain

```
Role: you assist the AI Risk Signal Owner at OmniDaily. Use case: Risk Threshold Alerter (AIU-ODG-06). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

### PR-ODG-027 Draft

```
Role: you assist the AI Risk Signal Owner at OmniDaily. Use case: Risk Threshold Alerter (AIU-ODG-06). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredient suppliers. Mark anything you are unsure of.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

### PR-ODG-028 Check

```
Role: you assist the AI Risk Signal Owner at OmniDaily. Use case: Risk Threshold Alerter (AIU-ODG-06). Check the draft below against food-safety certification, allergen control and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

### PR-ODG-029 Explain a result

```
Role: you assist the AI Risk Signal Owner at OmniDaily. Use case: Risk Threshold Alerter (AIU-ODG-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

### PR-ODG-030 Escalate

```
Role: you assist the AI Risk Signal Owner at OmniDaily. Use case: Risk Threshold Alerter (AIU-ODG-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

## AIU-ODG-07 Exposure Linker (Recommend)

Owner: Supplier Risk Manager (ODG-R01). Lists contracts, orders and plants affected by a supplier alert.

### PR-ODG-031 Explain

```
Role: you assist the Supplier Risk Manager at OmniDaily. Use case: Exposure Linker (AIU-ODG-07). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-ODG-032 Draft

```
Role: you assist the Supplier Risk Manager at OmniDaily. Use case: Exposure Linker (AIU-ODG-07). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the packaging suppliers. Mark anything you are unsure of.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-ODG-033 Check

```
Role: you assist the Supplier Risk Manager at OmniDaily. Use case: Exposure Linker (AIU-ODG-07). Check the draft below against food-safety certification, allergen control and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-ODG-034 Explain a result

```
Role: you assist the Supplier Risk Manager at OmniDaily. Use case: Exposure Linker (AIU-ODG-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-ODG-035 Escalate

```
Role: you assist the Supplier Risk Manager at OmniDaily. Use case: Exposure Linker (AIU-ODG-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

## AIU-ODG-08 Root Cause Draft Reviewer (Draft)

Owner: AI Corrective Action Reviewer (ODG-A03). Checks a supplier's corrective action plan for a clear root cause and evidence.

### PR-ODG-036 Explain

```
Role: you assist the AI Corrective Action Reviewer at OmniDaily. Use case: Root Cause Draft Reviewer (AIU-ODG-08). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

### PR-ODG-037 Draft

```
Role: you assist the AI Corrective Action Reviewer at OmniDaily. Use case: Root Cause Draft Reviewer (AIU-ODG-08). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the co-packers. Mark anything you are unsure of.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

### PR-ODG-038 Check

```
Role: you assist the AI Corrective Action Reviewer at OmniDaily. Use case: Root Cause Draft Reviewer (AIU-ODG-08). Check the draft below against food-safety certification, allergen control and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

### PR-ODG-039 Explain a result

```
Role: you assist the AI Corrective Action Reviewer at OmniDaily. Use case: Root Cause Draft Reviewer (AIU-ODG-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

### PR-ODG-040 Escalate

```
Role: you assist the AI Corrective Action Reviewer at OmniDaily. Use case: Root Cause Draft Reviewer (AIU-ODG-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

## AIU-ODG-09 Repeat Issue Detector (Monitor)

Owner: Plant Quality Lead (ODG-R07). Flags suppliers with repeated issues of the same type.

### PR-ODG-041 Explain

```
Role: you assist the Plant Quality Lead at OmniDaily. Use case: Repeat Issue Detector (AIU-ODG-09). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

### PR-ODG-042 Draft

```
Role: you assist the Plant Quality Lead at OmniDaily. Use case: Repeat Issue Detector (AIU-ODG-09). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredient suppliers. Mark anything you are unsure of.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

### PR-ODG-043 Check

```
Role: you assist the Plant Quality Lead at OmniDaily. Use case: Repeat Issue Detector (AIU-ODG-09). Check the draft below against food-safety certification, allergen control and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

### PR-ODG-044 Explain a result

```
Role: you assist the Plant Quality Lead at OmniDaily. Use case: Repeat Issue Detector (AIU-ODG-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

### PR-ODG-045 Escalate

```
Role: you assist the Plant Quality Lead at OmniDaily. Use case: Repeat Issue Detector (AIU-ODG-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

## AIU-ODG-10 Risk Report Drafter (Draft)

Owner: Supplier Risk Manager (ODG-R01). Drafts the monthly risk report, labelling scenario and measured figures.

### PR-ODG-046 Explain

```
Role: you assist the Supplier Risk Manager at OmniDaily. Use case: Risk Report Drafter (AIU-ODG-10). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-ODG-047 Draft

```
Role: you assist the Supplier Risk Manager at OmniDaily. Use case: Risk Report Drafter (AIU-ODG-10). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the packaging suppliers. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-ODG-048 Check

```
Role: you assist the Supplier Risk Manager at OmniDaily. Use case: Risk Report Drafter (AIU-ODG-10). Check the draft below against food-safety certification, allergen control and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-ODG-049 Explain a result

```
Role: you assist the Supplier Risk Manager at OmniDaily. Use case: Risk Report Drafter (AIU-ODG-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-ODG-050 Escalate

```
Role: you assist the Supplier Risk Manager at OmniDaily. Use case: Risk Report Drafter (AIU-ODG-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

## AIU-ODG-11 Expired Acceptance Checker (Monitor)

Owner: Internal Audit Lead (ODG-R11). Lists risk acceptances that are expired or have no owner.

### PR-ODG-051 Explain

```
Role: you assist the Internal Audit Lead at OmniDaily. Use case: Expired Acceptance Checker (AIU-ODG-11). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

### PR-ODG-052 Draft

```
Role: you assist the Internal Audit Lead at OmniDaily. Use case: Expired Acceptance Checker (AIU-ODG-11). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the co-packers. Mark anything you are unsure of.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

### PR-ODG-053 Check

```
Role: you assist the Internal Audit Lead at OmniDaily. Use case: Expired Acceptance Checker (AIU-ODG-11). Check the draft below against food-safety certification, allergen control and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

### PR-ODG-054 Explain a result

```
Role: you assist the Internal Audit Lead at OmniDaily. Use case: Expired Acceptance Checker (AIU-ODG-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

### PR-ODG-055 Escalate

```
Role: you assist the Internal Audit Lead at OmniDaily. Use case: Expired Acceptance Checker (AIU-ODG-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

## AIU-ODG-12 Risk Score Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (ODG-A04). Checks whether scores differ by region, size or ownership without evidence.

### PR-ODG-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Risk Score Fairness Auditor (AIU-ODG-12). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Risk Score Fairness Auditor (AIU-ODG-12). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredient suppliers. Mark anything you are unsure of.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Risk Score Fairness Auditor (AIU-ODG-12). Check the draft below against food-safety certification, allergen control and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Risk Score Fairness Auditor (AIU-ODG-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Risk Score Fairness Auditor (AIU-ODG-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
