# OmniTech AI prompt library (PROC07)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OTS-01 Risk Profile Suggester (Recommend)

Owner: Supplier Risk Manager (OTS-R01). Suggests a risk profile for a supplier from spend, location and data handled.

### PR-OTS-001 Explain

```
Role: you assist the Supplier Risk Manager at OmniTech. Use case: Risk Profile Suggester (AIU-OTS-01). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OTS-002 Draft

```
Role: you assist the Supplier Risk Manager at OmniTech. Use case: Risk Profile Suggester (AIU-OTS-01). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the contractor firms. Mark anything you are unsure of.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OTS-003 Check

```
Role: you assist the Supplier Risk Manager at OmniTech. Use case: Risk Profile Suggester (AIU-OTS-01). Check the draft below against security assessments, software bill of materials checks and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OTS-004 Explain a result

```
Role: you assist the Supplier Risk Manager at OmniTech. Use case: Risk Profile Suggester (AIU-OTS-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OTS-005 Escalate

```
Role: you assist the Supplier Risk Manager at OmniTech. Use case: Risk Profile Suggester (AIU-OTS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: set a profile. The risk manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

## AIU-OTS-02 Adverse News Matcher (Monitor)

Owner: AI Adverse News Steward (OTS-A02). Matches news to suppliers with the source and a confidence score.

### PR-OTS-006 Explain

```
Role: you assist the AI Adverse News Steward at OmniTech. Use case: Adverse News Matcher (AIU-OTS-02). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

### PR-OTS-007 Draft

```
Role: you assist the AI Adverse News Steward at OmniTech. Use case: Adverse News Matcher (AIU-OTS-02). Using only the approved inputs below, draft the output for software licences and developer tool categories for the hardware suppliers. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

### PR-OTS-008 Check

```
Role: you assist the AI Adverse News Steward at OmniTech. Use case: Adverse News Matcher (AIU-OTS-02). Check the draft below against security assessments, software bill of materials checks and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

### PR-OTS-009 Explain a result

```
Role: you assist the AI Adverse News Steward at OmniTech. Use case: Adverse News Matcher (AIU-OTS-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

### PR-OTS-010 Escalate

```
Role: you assist the AI Adverse News Steward at OmniTech. Use case: Adverse News Matcher (AIU-OTS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The compliance officer reviews.

Human check: AI Adverse News Steward reviews the output before any use.

## AIU-OTS-03 Questionnaire Answer Checker (Recommend)

Owner: Compliance Officer (OTS-R04). Flags incomplete or inconsistent due diligence answers.

### PR-OTS-011 Explain

```
Role: you assist the Compliance Officer at OmniTech. Use case: Questionnaire Answer Checker (AIU-OTS-03). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OTS-012 Draft

```
Role: you assist the Compliance Officer at OmniTech. Use case: Questionnaire Answer Checker (AIU-OTS-03). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the software suppliers. Mark anything you are unsure of.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OTS-013 Check

```
Role: you assist the Compliance Officer at OmniTech. Use case: Questionnaire Answer Checker (AIU-OTS-03). Check the draft below against security assessments, software bill of materials checks and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OTS-014 Explain a result

```
Role: you assist the Compliance Officer at OmniTech. Use case: Questionnaire Answer Checker (AIU-OTS-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OTS-015 Escalate

```
Role: you assist the Compliance Officer at OmniTech. Use case: Questionnaire Answer Checker (AIU-OTS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a supplier. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-OTS-04 Audit Plan Drafter (Draft)

Owner: Supplier Quality Engineer (OTS-R02). Drafts a risk-based audit plan with scope and dates.

### PR-OTS-016 Explain

```
Role: you assist the Supplier Quality Engineer at OmniTech. Use case: Audit Plan Drafter (AIU-OTS-04). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OTS-017 Draft

```
Role: you assist the Supplier Quality Engineer at OmniTech. Use case: Audit Plan Drafter (AIU-OTS-04). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the contractor firms. Mark anything you are unsure of.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OTS-018 Check

```
Role: you assist the Supplier Quality Engineer at OmniTech. Use case: Audit Plan Drafter (AIU-OTS-04). Check the draft below against security assessments, software bill of materials checks and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OTS-019 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniTech. Use case: Audit Plan Drafter (AIU-OTS-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OTS-020 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniTech. Use case: Audit Plan Drafter (AIU-OTS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve the plan. The quality engineer decides.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OTS-05 Scorecard Builder (Recommend)

Owner: Category Manager (OTS-R03). Builds supplier scorecards from delivery and quality data with the data shown.

### PR-OTS-021 Explain

```
Role: you assist the Category Manager at OmniTech. Use case: Scorecard Builder (AIU-OTS-05). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OTS-022 Draft

```
Role: you assist the Category Manager at OmniTech. Use case: Scorecard Builder (AIU-OTS-05). Using only the approved inputs below, draft the output for software licences and developer tool categories for the hardware suppliers. Mark anything you are unsure of.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OTS-023 Check

```
Role: you assist the Category Manager at OmniTech. Use case: Scorecard Builder (AIU-OTS-05). Check the draft below against security assessments, software bill of materials checks and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OTS-024 Explain a result

```
Role: you assist the Category Manager at OmniTech. Use case: Scorecard Builder (AIU-OTS-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OTS-025 Escalate

```
Role: you assist the Category Manager at OmniTech. Use case: Scorecard Builder (AIU-OTS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a scorecard without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

## AIU-OTS-06 Risk Threshold Alerter (Monitor)

Owner: AI Risk Signal Owner (OTS-A01). Alerts when a supplier's risk score crosses its threshold, with the drivers.

### PR-OTS-026 Explain

```
Role: you assist the AI Risk Signal Owner at OmniTech. Use case: Risk Threshold Alerter (AIU-OTS-06). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

### PR-OTS-027 Draft

```
Role: you assist the AI Risk Signal Owner at OmniTech. Use case: Risk Threshold Alerter (AIU-OTS-06). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the software suppliers. Mark anything you are unsure of.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

### PR-OTS-028 Check

```
Role: you assist the AI Risk Signal Owner at OmniTech. Use case: Risk Threshold Alerter (AIU-OTS-06). Check the draft below against security assessments, software bill of materials checks and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

### PR-OTS-029 Explain a result

```
Role: you assist the AI Risk Signal Owner at OmniTech. Use case: Risk Threshold Alerter (AIU-OTS-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

### PR-OTS-030 Escalate

```
Role: you assist the AI Risk Signal Owner at OmniTech. Use case: Risk Threshold Alerter (AIU-OTS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change orders. The supplier owner reviews.

Human check: AI Risk Signal Owner reviews the output before any use.

## AIU-OTS-07 Exposure Linker (Recommend)

Owner: Supplier Risk Manager (OTS-R01). Lists contracts, orders and plants affected by a supplier alert.

### PR-OTS-031 Explain

```
Role: you assist the Supplier Risk Manager at OmniTech. Use case: Exposure Linker (AIU-OTS-07). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OTS-032 Draft

```
Role: you assist the Supplier Risk Manager at OmniTech. Use case: Exposure Linker (AIU-OTS-07). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the contractor firms. Mark anything you are unsure of.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OTS-033 Check

```
Role: you assist the Supplier Risk Manager at OmniTech. Use case: Exposure Linker (AIU-OTS-07). Check the draft below against security assessments, software bill of materials checks and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OTS-034 Explain a result

```
Role: you assist the Supplier Risk Manager at OmniTech. Use case: Exposure Linker (AIU-OTS-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OTS-035 Escalate

```
Role: you assist the Supplier Risk Manager at OmniTech. Use case: Exposure Linker (AIU-OTS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: Supplier Risk Manager reviews the output before any use.

## AIU-OTS-08 Root Cause Draft Reviewer (Draft)

Owner: AI Corrective Action Reviewer (OTS-A03). Checks a supplier's corrective action plan for a clear root cause and evidence.

### PR-OTS-036 Explain

```
Role: you assist the AI Corrective Action Reviewer at OmniTech. Use case: Root Cause Draft Reviewer (AIU-OTS-08). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

### PR-OTS-037 Draft

```
Role: you assist the AI Corrective Action Reviewer at OmniTech. Use case: Root Cause Draft Reviewer (AIU-OTS-08). Using only the approved inputs below, draft the output for software licences and developer tool categories for the hardware suppliers. Mark anything you are unsure of.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

### PR-OTS-038 Check

```
Role: you assist the AI Corrective Action Reviewer at OmniTech. Use case: Root Cause Draft Reviewer (AIU-OTS-08). Check the draft below against security assessments, software bill of materials checks and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

### PR-OTS-039 Explain a result

```
Role: you assist the AI Corrective Action Reviewer at OmniTech. Use case: Root Cause Draft Reviewer (AIU-OTS-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

### PR-OTS-040 Escalate

```
Role: you assist the AI Corrective Action Reviewer at OmniTech. Use case: Root Cause Draft Reviewer (AIU-OTS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an issue. The quality engineer verifies.

Human check: AI Corrective Action Reviewer reviews the output before any use.

## AIU-OTS-09 Repeat Issue Detector (Monitor)

Owner: Plant Quality Lead (OTS-R07). Flags suppliers with repeated issues of the same type.

### PR-OTS-041 Explain

```
Role: you assist the Plant Quality Lead at OmniTech. Use case: Repeat Issue Detector (AIU-OTS-09). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

### PR-OTS-042 Draft

```
Role: you assist the Plant Quality Lead at OmniTech. Use case: Repeat Issue Detector (AIU-OTS-09). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the software suppliers. Mark anything you are unsure of.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

### PR-OTS-043 Check

```
Role: you assist the Plant Quality Lead at OmniTech. Use case: Repeat Issue Detector (AIU-OTS-09). Check the draft below against security assessments, software bill of materials checks and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

### PR-OTS-044 Explain a result

```
Role: you assist the Plant Quality Lead at OmniTech. Use case: Repeat Issue Detector (AIU-OTS-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

### PR-OTS-045 Escalate

```
Role: you assist the Plant Quality Lead at OmniTech. Use case: Repeat Issue Detector (AIU-OTS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: escalate automatically. The plant lead decides.

Human check: Plant Quality Lead reviews the output before any use.

## AIU-OTS-10 Risk Report Drafter (Draft)

Owner: Supplier Risk Manager (OTS-R01). Drafts the monthly risk report, labelling scenario and measured figures.

### PR-OTS-046 Explain

```
Role: you assist the Supplier Risk Manager at OmniTech. Use case: Risk Report Drafter (AIU-OTS-10). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OTS-047 Draft

```
Role: you assist the Supplier Risk Manager at OmniTech. Use case: Risk Report Drafter (AIU-OTS-10). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the contractor firms. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OTS-048 Check

```
Role: you assist the Supplier Risk Manager at OmniTech. Use case: Risk Report Drafter (AIU-OTS-10). Check the draft below against security assessments, software bill of materials checks and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OTS-049 Explain a result

```
Role: you assist the Supplier Risk Manager at OmniTech. Use case: Risk Report Drafter (AIU-OTS-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

### PR-OTS-050 Escalate

```
Role: you assist the Supplier Risk Manager at OmniTech. Use case: Risk Report Drafter (AIU-OTS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The manager checks first.

Human check: Supplier Risk Manager reviews the output before any use.

## AIU-OTS-11 Expired Acceptance Checker (Monitor)

Owner: Internal Audit Lead (OTS-R11). Lists risk acceptances that are expired or have no owner.

### PR-OTS-051 Explain

```
Role: you assist the Internal Audit Lead at OmniTech. Use case: Expired Acceptance Checker (AIU-OTS-11). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OTS-052 Draft

```
Role: you assist the Internal Audit Lead at OmniTech. Use case: Expired Acceptance Checker (AIU-OTS-11). Using only the approved inputs below, draft the output for software licences and developer tool categories for the hardware suppliers. Mark anything you are unsure of.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OTS-053 Check

```
Role: you assist the Internal Audit Lead at OmniTech. Use case: Expired Acceptance Checker (AIU-OTS-11). Check the draft below against security assessments, software bill of materials checks and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OTS-054 Explain a result

```
Role: you assist the Internal Audit Lead at OmniTech. Use case: Expired Acceptance Checker (AIU-OTS-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OTS-055 Escalate

```
Role: you assist the Internal Audit Lead at OmniTech. Use case: Expired Acceptance Checker (AIU-OTS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a risk. Audit escalates.

Human check: Internal Audit Lead reviews the output before any use.

## AIU-OTS-12 Risk Score Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OTS-A04). Checks whether scores differ by region, size or ownership without evidence.

### PR-OTS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Risk Score Fairness Auditor (AIU-OTS-12). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Risk Score Fairness Auditor (AIU-OTS-12). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the software suppliers. Mark anything you are unsure of.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Risk Score Fairness Auditor (AIU-OTS-12). Check the draft below against security assessments, software bill of materials checks and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Risk Score Fairness Auditor (AIU-OTS-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Risk Score Fairness Auditor (AIU-OTS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
