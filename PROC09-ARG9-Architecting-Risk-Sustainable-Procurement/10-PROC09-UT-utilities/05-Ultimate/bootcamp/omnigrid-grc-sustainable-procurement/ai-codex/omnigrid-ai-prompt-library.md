# OmniGrid AI prompt library (PROC09)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OGU-01 Role Conflict Checker (Monitor)

Owner: Access Governance Analyst (OGU-R03). Checks access requests against conflict rules and lists conflicts.

### PR-OGU-001 Explain

```
Role: you assist the Access Governance Analyst at OmniGrid. Use case: Role Conflict Checker (AIU-OGU-01). Explain in plain words what this use case does for civil works, field services and storm-response categories, and list what it must never do.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OGU-002 Draft

```
Role: you assist the Access Governance Analyst at OmniGrid. Use case: Role Conflict Checker (AIU-OGU-01). Using only the approved inputs below, draft the output for meters, renewables and water treatment categories for the fuel supply. Mark anything you are unsure of.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OGU-003 Check

```
Role: you assist the Access Governance Analyst at OmniGrid. Use case: Role Conflict Checker (AIU-OGU-01). Check the draft below against regulated procurement rules, decarbonisation reporting and anti-bribery checks. List each problem with the line it affects.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OGU-004 Explain a result

```
Role: you assist the Access Governance Analyst at OmniGrid. Use case: Role Conflict Checker (AIU-OGU-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OGU-005 Escalate

```
Role: you assist the Access Governance Analyst at OmniGrid. Use case: Role Conflict Checker (AIU-OGU-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

## AIU-OGU-02 Split Order Detector (Monitor)

Owner: AI Control Monitoring Owner (OGU-A01). Flags orders that appear split to avoid approval limits.

### PR-OGU-006 Explain

```
Role: you assist the AI Control Monitoring Owner at OmniGrid. Use case: Split Order Detector (AIU-OGU-02). Explain in plain words what this use case does for transformers, cables and grid equipment categories, and list what it must never do.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OGU-007 Draft

```
Role: you assist the AI Control Monitoring Owner at OmniGrid. Use case: Split Order Detector (AIU-OGU-02). Using only the approved inputs below, draft the output for civil works, field services and storm-response categories for the field contractors. Mark anything you are unsure of.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OGU-008 Check

```
Role: you assist the AI Control Monitoring Owner at OmniGrid. Use case: Split Order Detector (AIU-OGU-02). Check the draft below against regulated procurement rules, decarbonisation reporting and anti-bribery checks. List each problem with the line it affects.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OGU-009 Explain a result

```
Role: you assist the AI Control Monitoring Owner at OmniGrid. Use case: Split Order Detector (AIU-OGU-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OGU-010 Escalate

```
Role: you assist the AI Control Monitoring Owner at OmniGrid. Use case: Split Order Detector (AIU-OGU-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

## AIU-OGU-03 Duplicate Supplier Detector (Monitor)

Owner: Control Owner (OGU-R02). Flags supplier records that share bank details, address or tax number.

### PR-OGU-011 Explain

```
Role: you assist the Control Owner at OmniGrid. Use case: Duplicate Supplier Detector (AIU-OGU-03). Explain in plain words what this use case does for meters, renewables and water treatment categories, and list what it must never do.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OGU-012 Draft

```
Role: you assist the Control Owner at OmniGrid. Use case: Duplicate Supplier Detector (AIU-OGU-03). Using only the approved inputs below, draft the output for transformers, cables and grid equipment categories for the grid equipment. Mark anything you are unsure of.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OGU-013 Check

```
Role: you assist the Control Owner at OmniGrid. Use case: Duplicate Supplier Detector (AIU-OGU-03). Check the draft below against regulated procurement rules, decarbonisation reporting and anti-bribery checks. List each problem with the line it affects.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OGU-014 Explain a result

```
Role: you assist the Control Owner at OmniGrid. Use case: Duplicate Supplier Detector (AIU-OGU-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OGU-015 Escalate

```
Role: you assist the Control Owner at OmniGrid. Use case: Duplicate Supplier Detector (AIU-OGU-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

## AIU-OGU-04 Policy Question Answerer (Draft)

Owner: AI Policy Answer Reviewer (OGU-A03). Answers buyer questions on policy and delegation of authority, citing the clause.

### PR-OGU-016 Explain

```
Role: you assist the AI Policy Answer Reviewer at OmniGrid. Use case: Policy Question Answerer (AIU-OGU-04). Explain in plain words what this use case does for civil works, field services and storm-response categories, and list what it must never do.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OGU-017 Draft

```
Role: you assist the AI Policy Answer Reviewer at OmniGrid. Use case: Policy Question Answerer (AIU-OGU-04). Using only the approved inputs below, draft the output for meters, renewables and water treatment categories for the fuel supply. Mark anything you are unsure of.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OGU-018 Check

```
Role: you assist the AI Policy Answer Reviewer at OmniGrid. Use case: Policy Question Answerer (AIU-OGU-04). Check the draft below against regulated procurement rules, decarbonisation reporting and anti-bribery checks. List each problem with the line it affects.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OGU-019 Explain a result

```
Role: you assist the AI Policy Answer Reviewer at OmniGrid. Use case: Policy Question Answerer (AIU-OGU-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OGU-020 Escalate

```
Role: you assist the AI Policy Answer Reviewer at OmniGrid. Use case: Policy Question Answerer (AIU-OGU-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

## AIU-OGU-05 Sustainability Answer Scorer (Recommend)

Owner: Category Manager (OGU-R08). Suggests scores for sustainability answers using the published method.

### PR-OGU-021 Explain

```
Role: you assist the Category Manager at OmniGrid. Use case: Sustainability Answer Scorer (AIU-OGU-05). Explain in plain words what this use case does for transformers, cables and grid equipment categories, and list what it must never do.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OGU-022 Draft

```
Role: you assist the Category Manager at OmniGrid. Use case: Sustainability Answer Scorer (AIU-OGU-05). Using only the approved inputs below, draft the output for civil works, field services and storm-response categories for the field contractors. Mark anything you are unsure of.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OGU-023 Check

```
Role: you assist the Category Manager at OmniGrid. Use case: Sustainability Answer Scorer (AIU-OGU-05). Check the draft below against regulated procurement rules, decarbonisation reporting and anti-bribery checks. List each problem with the line it affects.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OGU-024 Explain a result

```
Role: you assist the Category Manager at OmniGrid. Use case: Sustainability Answer Scorer (AIU-OGU-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OGU-025 Escalate

```
Role: you assist the Category Manager at OmniGrid. Use case: Sustainability Answer Scorer (AIU-OGU-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

## AIU-OGU-06 Supplier Report Extractor (Recommend)

Owner: AI Sustainability Data Steward (OGU-A02). Extracts emissions and certification data from supplier reports with the page cited.

### PR-OGU-026 Explain

```
Role: you assist the AI Sustainability Data Steward at OmniGrid. Use case: Supplier Report Extractor (AIU-OGU-06). Explain in plain words what this use case does for meters, renewables and water treatment categories, and list what it must never do.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OGU-027 Draft

```
Role: you assist the AI Sustainability Data Steward at OmniGrid. Use case: Supplier Report Extractor (AIU-OGU-06). Using only the approved inputs below, draft the output for transformers, cables and grid equipment categories for the grid equipment. Mark anything you are unsure of.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OGU-028 Check

```
Role: you assist the AI Sustainability Data Steward at OmniGrid. Use case: Supplier Report Extractor (AIU-OGU-06). Check the draft below against regulated procurement rules, decarbonisation reporting and anti-bribery checks. List each problem with the line it affects.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OGU-029 Explain a result

```
Role: you assist the AI Sustainability Data Steward at OmniGrid. Use case: Supplier Report Extractor (AIU-OGU-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OGU-030 Escalate

```
Role: you assist the AI Sustainability Data Steward at OmniGrid. Use case: Supplier Report Extractor (AIU-OGU-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

## AIU-OGU-07 Emissions Hotspot Finder (Recommend)

Owner: Sustainability Lead (OGU-R05). Ranks categories and suppliers by estimated emissions with data quality shown.

### PR-OGU-031 Explain

```
Role: you assist the Sustainability Lead at OmniGrid. Use case: Emissions Hotspot Finder (AIU-OGU-07). Explain in plain words what this use case does for civil works, field services and storm-response categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OGU-032 Draft

```
Role: you assist the Sustainability Lead at OmniGrid. Use case: Emissions Hotspot Finder (AIU-OGU-07). Using only the approved inputs below, draft the output for meters, renewables and water treatment categories for the fuel supply. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OGU-033 Check

```
Role: you assist the Sustainability Lead at OmniGrid. Use case: Emissions Hotspot Finder (AIU-OGU-07). Check the draft below against regulated procurement rules, decarbonisation reporting and anti-bribery checks. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OGU-034 Explain a result

```
Role: you assist the Sustainability Lead at OmniGrid. Use case: Emissions Hotspot Finder (AIU-OGU-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OGU-035 Escalate

```
Role: you assist the Sustainability Lead at OmniGrid. Use case: Emissions Hotspot Finder (AIU-OGU-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

## AIU-OGU-08 Bribery Red Flag Screener (Monitor)

Owner: Compliance Officer (OGU-R06). Flags payments with red-flag patterns such as round amounts to new intermediaries.

### PR-OGU-036 Explain

```
Role: you assist the Compliance Officer at OmniGrid. Use case: Bribery Red Flag Screener (AIU-OGU-08). Explain in plain words what this use case does for transformers, cables and grid equipment categories, and list what it must never do.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OGU-037 Draft

```
Role: you assist the Compliance Officer at OmniGrid. Use case: Bribery Red Flag Screener (AIU-OGU-08). Using only the approved inputs below, draft the output for civil works, field services and storm-response categories for the field contractors. Mark anything you are unsure of.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OGU-038 Check

```
Role: you assist the Compliance Officer at OmniGrid. Use case: Bribery Red Flag Screener (AIU-OGU-08). Check the draft below against regulated procurement rules, decarbonisation reporting and anti-bribery checks. List each problem with the line it affects.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OGU-039 Explain a result

```
Role: you assist the Compliance Officer at OmniGrid. Use case: Bribery Red Flag Screener (AIU-OGU-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OGU-040 Escalate

```
Role: you assist the Compliance Officer at OmniGrid. Use case: Bribery Red Flag Screener (AIU-OGU-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-OGU-09 Conflict Declaration Matcher (Monitor)

Owner: Compliance Officer (OGU-R06). Matches declared conflicts to suppliers and evaluations.

### PR-OGU-041 Explain

```
Role: you assist the Compliance Officer at OmniGrid. Use case: Conflict Declaration Matcher (AIU-OGU-09). Explain in plain words what this use case does for meters, renewables and water treatment categories, and list what it must never do.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OGU-042 Draft

```
Role: you assist the Compliance Officer at OmniGrid. Use case: Conflict Declaration Matcher (AIU-OGU-09). Using only the approved inputs below, draft the output for transformers, cables and grid equipment categories for the grid equipment. Mark anything you are unsure of.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OGU-043 Check

```
Role: you assist the Compliance Officer at OmniGrid. Use case: Conflict Declaration Matcher (AIU-OGU-09). Check the draft below against regulated procurement rules, decarbonisation reporting and anti-bribery checks. List each problem with the line it affects.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OGU-044 Explain a result

```
Role: you assist the Compliance Officer at OmniGrid. Use case: Conflict Declaration Matcher (AIU-OGU-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OGU-045 Escalate

```
Role: you assist the Compliance Officer at OmniGrid. Use case: Conflict Declaration Matcher (AIU-OGU-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-OGU-10 Control Test Sampler (Recommend)

Owner: Internal Audit Lead (OGU-R07). Draws risk-based samples for control testing and lists evidence needed.

### PR-OGU-046 Explain

```
Role: you assist the Internal Audit Lead at OmniGrid. Use case: Control Test Sampler (AIU-OGU-10). Explain in plain words what this use case does for civil works, field services and storm-response categories, and list what it must never do.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OGU-047 Draft

```
Role: you assist the Internal Audit Lead at OmniGrid. Use case: Control Test Sampler (AIU-OGU-10). Using only the approved inputs below, draft the output for meters, renewables and water treatment categories for the fuel supply. Mark anything you are unsure of.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OGU-048 Check

```
Role: you assist the Internal Audit Lead at OmniGrid. Use case: Control Test Sampler (AIU-OGU-10). Check the draft below against regulated procurement rules, decarbonisation reporting and anti-bribery checks. List each problem with the line it affects.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OGU-049 Explain a result

```
Role: you assist the Internal Audit Lead at OmniGrid. Use case: Control Test Sampler (AIU-OGU-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OGU-050 Escalate

```
Role: you assist the Internal Audit Lead at OmniGrid. Use case: Control Test Sampler (AIU-OGU-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

## AIU-OGU-11 Governance Report Drafter (Draft)

Owner: Procurement Risk and Control Lead (OGU-R01). Drafts the quarterly governance report, labelling scenario and measured figures.

### PR-OGU-051 Explain

```
Role: you assist the Procurement Risk and Control Lead at OmniGrid. Use case: Governance Report Drafter (AIU-OGU-11). Explain in plain words what this use case does for transformers, cables and grid equipment categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OGU-052 Draft

```
Role: you assist the Procurement Risk and Control Lead at OmniGrid. Use case: Governance Report Drafter (AIU-OGU-11). Using only the approved inputs below, draft the output for civil works, field services and storm-response categories for the field contractors. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OGU-053 Check

```
Role: you assist the Procurement Risk and Control Lead at OmniGrid. Use case: Governance Report Drafter (AIU-OGU-11). Check the draft below against regulated procurement rules, decarbonisation reporting and anti-bribery checks. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OGU-054 Explain a result

```
Role: you assist the Procurement Risk and Control Lead at OmniGrid. Use case: Governance Report Drafter (AIU-OGU-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OGU-055 Escalate

```
Role: you assist the Procurement Risk and Control Lead at OmniGrid. Use case: Governance Report Drafter (AIU-OGU-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

## AIU-OGU-12 Red Flag Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OGU-A04). Checks whether red-flag rules fall unfairly on suppliers by region or ownership.

### PR-OGU-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Red Flag Fairness Auditor (AIU-OGU-12). Explain in plain words what this use case does for meters, renewables and water treatment categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Red Flag Fairness Auditor (AIU-OGU-12). Using only the approved inputs below, draft the output for transformers, cables and grid equipment categories for the grid equipment. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Red Flag Fairness Auditor (AIU-OGU-12). Check the draft below against regulated procurement rules, decarbonisation reporting and anti-bribery checks. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Red Flag Fairness Auditor (AIU-OGU-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Red Flag Fairness Auditor (AIU-OGU-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
