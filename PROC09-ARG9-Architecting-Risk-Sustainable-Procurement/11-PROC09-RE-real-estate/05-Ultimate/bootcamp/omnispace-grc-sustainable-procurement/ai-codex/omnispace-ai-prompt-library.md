# OmniSpace AI prompt library (PROC09)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OSP-01 Role Conflict Checker (Monitor)

Owner: Access Governance Analyst (OSP-R03). Checks access requests against conflict rules and lists conflicts.

### PR-OSP-001 Explain

```
Role: you assist the Access Governance Analyst at OmniSpace. Use case: Role Conflict Checker (AIU-OSP-01). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OSP-002 Draft

```
Role: you assist the Access Governance Analyst at OmniSpace. Use case: Role Conflict Checker (AIU-OSP-01). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the facilities services. Mark anything you are unsure of.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OSP-003 Check

```
Role: you assist the Access Governance Analyst at OmniSpace. Use case: Role Conflict Checker (AIU-OSP-01). Check the draft below against embodied carbon reporting, building safety compliance and anti-kickback controls. List each problem with the line it affects.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OSP-004 Explain a result

```
Role: you assist the Access Governance Analyst at OmniSpace. Use case: Role Conflict Checker (AIU-OSP-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OSP-005 Escalate

```
Role: you assist the Access Governance Analyst at OmniSpace. Use case: Role Conflict Checker (AIU-OSP-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

## AIU-OSP-02 Split Order Detector (Monitor)

Owner: AI Control Monitoring Owner (OSP-A01). Flags orders that appear split to avoid approval limits.

### PR-OSP-006 Explain

```
Role: you assist the AI Control Monitoring Owner at OmniSpace. Use case: Split Order Detector (AIU-OSP-02). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OSP-007 Draft

```
Role: you assist the AI Control Monitoring Owner at OmniSpace. Use case: Split Order Detector (AIU-OSP-02). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the materials supply. Mark anything you are unsure of.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OSP-008 Check

```
Role: you assist the AI Control Monitoring Owner at OmniSpace. Use case: Split Order Detector (AIU-OSP-02). Check the draft below against embodied carbon reporting, building safety compliance and anti-kickback controls. List each problem with the line it affects.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OSP-009 Explain a result

```
Role: you assist the AI Control Monitoring Owner at OmniSpace. Use case: Split Order Detector (AIU-OSP-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OSP-010 Escalate

```
Role: you assist the AI Control Monitoring Owner at OmniSpace. Use case: Split Order Detector (AIU-OSP-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

## AIU-OSP-03 Duplicate Supplier Detector (Monitor)

Owner: Control Owner (OSP-R02). Flags supplier records that share bank details, address or tax number.

### PR-OSP-011 Explain

```
Role: you assist the Control Owner at OmniSpace. Use case: Duplicate Supplier Detector (AIU-OSP-03). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OSP-012 Draft

```
Role: you assist the Control Owner at OmniSpace. Use case: Duplicate Supplier Detector (AIU-OSP-03). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction contracts. Mark anything you are unsure of.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OSP-013 Check

```
Role: you assist the Control Owner at OmniSpace. Use case: Duplicate Supplier Detector (AIU-OSP-03). Check the draft below against embodied carbon reporting, building safety compliance and anti-kickback controls. List each problem with the line it affects.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OSP-014 Explain a result

```
Role: you assist the Control Owner at OmniSpace. Use case: Duplicate Supplier Detector (AIU-OSP-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OSP-015 Escalate

```
Role: you assist the Control Owner at OmniSpace. Use case: Duplicate Supplier Detector (AIU-OSP-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

## AIU-OSP-04 Policy Question Answerer (Draft)

Owner: AI Policy Answer Reviewer (OSP-A03). Answers buyer questions on policy and delegation of authority, citing the clause.

### PR-OSP-016 Explain

```
Role: you assist the AI Policy Answer Reviewer at OmniSpace. Use case: Policy Question Answerer (AIU-OSP-04). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OSP-017 Draft

```
Role: you assist the AI Policy Answer Reviewer at OmniSpace. Use case: Policy Question Answerer (AIU-OSP-04). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the facilities services. Mark anything you are unsure of.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OSP-018 Check

```
Role: you assist the AI Policy Answer Reviewer at OmniSpace. Use case: Policy Question Answerer (AIU-OSP-04). Check the draft below against embodied carbon reporting, building safety compliance and anti-kickback controls. List each problem with the line it affects.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OSP-019 Explain a result

```
Role: you assist the AI Policy Answer Reviewer at OmniSpace. Use case: Policy Question Answerer (AIU-OSP-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OSP-020 Escalate

```
Role: you assist the AI Policy Answer Reviewer at OmniSpace. Use case: Policy Question Answerer (AIU-OSP-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

## AIU-OSP-05 Sustainability Answer Scorer (Recommend)

Owner: Category Manager (OSP-R08). Suggests scores for sustainability answers using the published method.

### PR-OSP-021 Explain

```
Role: you assist the Category Manager at OmniSpace. Use case: Sustainability Answer Scorer (AIU-OSP-05). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-022 Draft

```
Role: you assist the Category Manager at OmniSpace. Use case: Sustainability Answer Scorer (AIU-OSP-05). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the materials supply. Mark anything you are unsure of.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-023 Check

```
Role: you assist the Category Manager at OmniSpace. Use case: Sustainability Answer Scorer (AIU-OSP-05). Check the draft below against embodied carbon reporting, building safety compliance and anti-kickback controls. List each problem with the line it affects.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-024 Explain a result

```
Role: you assist the Category Manager at OmniSpace. Use case: Sustainability Answer Scorer (AIU-OSP-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-025 Escalate

```
Role: you assist the Category Manager at OmniSpace. Use case: Sustainability Answer Scorer (AIU-OSP-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

## AIU-OSP-06 Supplier Report Extractor (Recommend)

Owner: AI Sustainability Data Steward (OSP-A02). Extracts emissions and certification data from supplier reports with the page cited.

### PR-OSP-026 Explain

```
Role: you assist the AI Sustainability Data Steward at OmniSpace. Use case: Supplier Report Extractor (AIU-OSP-06). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OSP-027 Draft

```
Role: you assist the AI Sustainability Data Steward at OmniSpace. Use case: Supplier Report Extractor (AIU-OSP-06). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction contracts. Mark anything you are unsure of.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OSP-028 Check

```
Role: you assist the AI Sustainability Data Steward at OmniSpace. Use case: Supplier Report Extractor (AIU-OSP-06). Check the draft below against embodied carbon reporting, building safety compliance and anti-kickback controls. List each problem with the line it affects.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OSP-029 Explain a result

```
Role: you assist the AI Sustainability Data Steward at OmniSpace. Use case: Supplier Report Extractor (AIU-OSP-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OSP-030 Escalate

```
Role: you assist the AI Sustainability Data Steward at OmniSpace. Use case: Supplier Report Extractor (AIU-OSP-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

## AIU-OSP-07 Emissions Hotspot Finder (Recommend)

Owner: Sustainability Lead (OSP-R05). Ranks categories and suppliers by estimated emissions with data quality shown.

### PR-OSP-031 Explain

```
Role: you assist the Sustainability Lead at OmniSpace. Use case: Emissions Hotspot Finder (AIU-OSP-07). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OSP-032 Draft

```
Role: you assist the Sustainability Lead at OmniSpace. Use case: Emissions Hotspot Finder (AIU-OSP-07). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the facilities services. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OSP-033 Check

```
Role: you assist the Sustainability Lead at OmniSpace. Use case: Emissions Hotspot Finder (AIU-OSP-07). Check the draft below against embodied carbon reporting, building safety compliance and anti-kickback controls. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OSP-034 Explain a result

```
Role: you assist the Sustainability Lead at OmniSpace. Use case: Emissions Hotspot Finder (AIU-OSP-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OSP-035 Escalate

```
Role: you assist the Sustainability Lead at OmniSpace. Use case: Emissions Hotspot Finder (AIU-OSP-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

## AIU-OSP-08 Bribery Red Flag Screener (Monitor)

Owner: Compliance Officer (OSP-R06). Flags payments with red-flag patterns such as round amounts to new intermediaries.

### PR-OSP-036 Explain

```
Role: you assist the Compliance Officer at OmniSpace. Use case: Bribery Red Flag Screener (AIU-OSP-08). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OSP-037 Draft

```
Role: you assist the Compliance Officer at OmniSpace. Use case: Bribery Red Flag Screener (AIU-OSP-08). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the materials supply. Mark anything you are unsure of.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OSP-038 Check

```
Role: you assist the Compliance Officer at OmniSpace. Use case: Bribery Red Flag Screener (AIU-OSP-08). Check the draft below against embodied carbon reporting, building safety compliance and anti-kickback controls. List each problem with the line it affects.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OSP-039 Explain a result

```
Role: you assist the Compliance Officer at OmniSpace. Use case: Bribery Red Flag Screener (AIU-OSP-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OSP-040 Escalate

```
Role: you assist the Compliance Officer at OmniSpace. Use case: Bribery Red Flag Screener (AIU-OSP-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-OSP-09 Conflict Declaration Matcher (Monitor)

Owner: Compliance Officer (OSP-R06). Matches declared conflicts to suppliers and evaluations.

### PR-OSP-041 Explain

```
Role: you assist the Compliance Officer at OmniSpace. Use case: Conflict Declaration Matcher (AIU-OSP-09). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OSP-042 Draft

```
Role: you assist the Compliance Officer at OmniSpace. Use case: Conflict Declaration Matcher (AIU-OSP-09). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction contracts. Mark anything you are unsure of.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OSP-043 Check

```
Role: you assist the Compliance Officer at OmniSpace. Use case: Conflict Declaration Matcher (AIU-OSP-09). Check the draft below against embodied carbon reporting, building safety compliance and anti-kickback controls. List each problem with the line it affects.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OSP-044 Explain a result

```
Role: you assist the Compliance Officer at OmniSpace. Use case: Conflict Declaration Matcher (AIU-OSP-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OSP-045 Escalate

```
Role: you assist the Compliance Officer at OmniSpace. Use case: Conflict Declaration Matcher (AIU-OSP-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-OSP-10 Control Test Sampler (Recommend)

Owner: Internal Audit Lead (OSP-R07). Draws risk-based samples for control testing and lists evidence needed.

### PR-OSP-046 Explain

```
Role: you assist the Internal Audit Lead at OmniSpace. Use case: Control Test Sampler (AIU-OSP-10). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OSP-047 Draft

```
Role: you assist the Internal Audit Lead at OmniSpace. Use case: Control Test Sampler (AIU-OSP-10). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the facilities services. Mark anything you are unsure of.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OSP-048 Check

```
Role: you assist the Internal Audit Lead at OmniSpace. Use case: Control Test Sampler (AIU-OSP-10). Check the draft below against embodied carbon reporting, building safety compliance and anti-kickback controls. List each problem with the line it affects.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OSP-049 Explain a result

```
Role: you assist the Internal Audit Lead at OmniSpace. Use case: Control Test Sampler (AIU-OSP-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OSP-050 Escalate

```
Role: you assist the Internal Audit Lead at OmniSpace. Use case: Control Test Sampler (AIU-OSP-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

## AIU-OSP-11 Governance Report Drafter (Draft)

Owner: Procurement Risk and Control Lead (OSP-R01). Drafts the quarterly governance report, labelling scenario and measured figures.

### PR-OSP-051 Explain

```
Role: you assist the Procurement Risk and Control Lead at OmniSpace. Use case: Governance Report Drafter (AIU-OSP-11). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OSP-052 Draft

```
Role: you assist the Procurement Risk and Control Lead at OmniSpace. Use case: Governance Report Drafter (AIU-OSP-11). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the materials supply. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OSP-053 Check

```
Role: you assist the Procurement Risk and Control Lead at OmniSpace. Use case: Governance Report Drafter (AIU-OSP-11). Check the draft below against embodied carbon reporting, building safety compliance and anti-kickback controls. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OSP-054 Explain a result

```
Role: you assist the Procurement Risk and Control Lead at OmniSpace. Use case: Governance Report Drafter (AIU-OSP-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OSP-055 Escalate

```
Role: you assist the Procurement Risk and Control Lead at OmniSpace. Use case: Governance Report Drafter (AIU-OSP-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

## AIU-OSP-12 Red Flag Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OSP-A04). Checks whether red-flag rules fall unfairly on suppliers by region or ownership.

### PR-OSP-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Red Flag Fairness Auditor (AIU-OSP-12). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Red Flag Fairness Auditor (AIU-OSP-12). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction contracts. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Red Flag Fairness Auditor (AIU-OSP-12). Check the draft below against embodied carbon reporting, building safety compliance and anti-kickback controls. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Red Flag Fairness Auditor (AIU-OSP-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Red Flag Fairness Auditor (AIU-OSP-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
