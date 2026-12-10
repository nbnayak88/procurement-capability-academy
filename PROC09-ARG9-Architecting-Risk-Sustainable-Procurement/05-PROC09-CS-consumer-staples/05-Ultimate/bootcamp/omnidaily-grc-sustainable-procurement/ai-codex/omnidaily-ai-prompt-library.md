# OmniDaily AI prompt library (PROC09)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-ODG-01 Role Conflict Checker (Monitor)

Owner: Access Governance Analyst (ODG-R03). Checks access requests against conflict rules and lists conflicts.

### PR-ODG-001 Explain

```
Role: you assist the Access Governance Analyst at OmniDaily. Use case: Role Conflict Checker (AIU-ODG-01). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-ODG-002 Draft

```
Role: you assist the Access Governance Analyst at OmniDaily. Use case: Role Conflict Checker (AIU-ODG-01). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the logistics contracts. Mark anything you are unsure of.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-ODG-003 Check

```
Role: you assist the Access Governance Analyst at OmniDaily. Use case: Role Conflict Checker (AIU-ODG-01). Check the draft below against deforestation-free sourcing evidence, labour standards and packaging reporting. List each problem with the line it affects.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-ODG-004 Explain a result

```
Role: you assist the Access Governance Analyst at OmniDaily. Use case: Role Conflict Checker (AIU-ODG-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-ODG-005 Escalate

```
Role: you assist the Access Governance Analyst at OmniDaily. Use case: Role Conflict Checker (AIU-ODG-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

## AIU-ODG-02 Split Order Detector (Monitor)

Owner: AI Control Monitoring Owner (ODG-A01). Flags orders that appear split to avoid approval limits.

### PR-ODG-006 Explain

```
Role: you assist the AI Control Monitoring Owner at OmniDaily. Use case: Split Order Detector (AIU-ODG-02). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-ODG-007 Draft

```
Role: you assist the AI Control Monitoring Owner at OmniDaily. Use case: Split Order Detector (AIU-ODG-02). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the packaging supply. Mark anything you are unsure of.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-ODG-008 Check

```
Role: you assist the AI Control Monitoring Owner at OmniDaily. Use case: Split Order Detector (AIU-ODG-02). Check the draft below against deforestation-free sourcing evidence, labour standards and packaging reporting. List each problem with the line it affects.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-ODG-009 Explain a result

```
Role: you assist the AI Control Monitoring Owner at OmniDaily. Use case: Split Order Detector (AIU-ODG-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-ODG-010 Escalate

```
Role: you assist the AI Control Monitoring Owner at OmniDaily. Use case: Split Order Detector (AIU-ODG-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

## AIU-ODG-03 Duplicate Supplier Detector (Monitor)

Owner: Control Owner (ODG-R02). Flags supplier records that share bank details, address or tax number.

### PR-ODG-011 Explain

```
Role: you assist the Control Owner at OmniDaily. Use case: Duplicate Supplier Detector (AIU-ODG-03). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-ODG-012 Draft

```
Role: you assist the Control Owner at OmniDaily. Use case: Duplicate Supplier Detector (AIU-ODG-03). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the agricultural ingredients. Mark anything you are unsure of.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-ODG-013 Check

```
Role: you assist the Control Owner at OmniDaily. Use case: Duplicate Supplier Detector (AIU-ODG-03). Check the draft below against deforestation-free sourcing evidence, labour standards and packaging reporting. List each problem with the line it affects.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-ODG-014 Explain a result

```
Role: you assist the Control Owner at OmniDaily. Use case: Duplicate Supplier Detector (AIU-ODG-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-ODG-015 Escalate

```
Role: you assist the Control Owner at OmniDaily. Use case: Duplicate Supplier Detector (AIU-ODG-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

## AIU-ODG-04 Policy Question Answerer (Draft)

Owner: AI Policy Answer Reviewer (ODG-A03). Answers buyer questions on policy and delegation of authority, citing the clause.

### PR-ODG-016 Explain

```
Role: you assist the AI Policy Answer Reviewer at OmniDaily. Use case: Policy Question Answerer (AIU-ODG-04). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-ODG-017 Draft

```
Role: you assist the AI Policy Answer Reviewer at OmniDaily. Use case: Policy Question Answerer (AIU-ODG-04). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the logistics contracts. Mark anything you are unsure of.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-ODG-018 Check

```
Role: you assist the AI Policy Answer Reviewer at OmniDaily. Use case: Policy Question Answerer (AIU-ODG-04). Check the draft below against deforestation-free sourcing evidence, labour standards and packaging reporting. List each problem with the line it affects.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-ODG-019 Explain a result

```
Role: you assist the AI Policy Answer Reviewer at OmniDaily. Use case: Policy Question Answerer (AIU-ODG-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-ODG-020 Escalate

```
Role: you assist the AI Policy Answer Reviewer at OmniDaily. Use case: Policy Question Answerer (AIU-ODG-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

## AIU-ODG-05 Sustainability Answer Scorer (Recommend)

Owner: Category Manager (ODG-R08). Suggests scores for sustainability answers using the published method.

### PR-ODG-021 Explain

```
Role: you assist the Category Manager at OmniDaily. Use case: Sustainability Answer Scorer (AIU-ODG-05). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-ODG-022 Draft

```
Role: you assist the Category Manager at OmniDaily. Use case: Sustainability Answer Scorer (AIU-ODG-05). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the packaging supply. Mark anything you are unsure of.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-ODG-023 Check

```
Role: you assist the Category Manager at OmniDaily. Use case: Sustainability Answer Scorer (AIU-ODG-05). Check the draft below against deforestation-free sourcing evidence, labour standards and packaging reporting. List each problem with the line it affects.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-ODG-024 Explain a result

```
Role: you assist the Category Manager at OmniDaily. Use case: Sustainability Answer Scorer (AIU-ODG-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-ODG-025 Escalate

```
Role: you assist the Category Manager at OmniDaily. Use case: Sustainability Answer Scorer (AIU-ODG-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

## AIU-ODG-06 Supplier Report Extractor (Recommend)

Owner: AI Sustainability Data Steward (ODG-A02). Extracts emissions and certification data from supplier reports with the page cited.

### PR-ODG-026 Explain

```
Role: you assist the AI Sustainability Data Steward at OmniDaily. Use case: Supplier Report Extractor (AIU-ODG-06). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-ODG-027 Draft

```
Role: you assist the AI Sustainability Data Steward at OmniDaily. Use case: Supplier Report Extractor (AIU-ODG-06). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the agricultural ingredients. Mark anything you are unsure of.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-ODG-028 Check

```
Role: you assist the AI Sustainability Data Steward at OmniDaily. Use case: Supplier Report Extractor (AIU-ODG-06). Check the draft below against deforestation-free sourcing evidence, labour standards and packaging reporting. List each problem with the line it affects.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-ODG-029 Explain a result

```
Role: you assist the AI Sustainability Data Steward at OmniDaily. Use case: Supplier Report Extractor (AIU-ODG-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-ODG-030 Escalate

```
Role: you assist the AI Sustainability Data Steward at OmniDaily. Use case: Supplier Report Extractor (AIU-ODG-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

## AIU-ODG-07 Emissions Hotspot Finder (Recommend)

Owner: Sustainability Lead (ODG-R05). Ranks categories and suppliers by estimated emissions with data quality shown.

### PR-ODG-031 Explain

```
Role: you assist the Sustainability Lead at OmniDaily. Use case: Emissions Hotspot Finder (AIU-ODG-07). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-ODG-032 Draft

```
Role: you assist the Sustainability Lead at OmniDaily. Use case: Emissions Hotspot Finder (AIU-ODG-07). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the logistics contracts. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-ODG-033 Check

```
Role: you assist the Sustainability Lead at OmniDaily. Use case: Emissions Hotspot Finder (AIU-ODG-07). Check the draft below against deforestation-free sourcing evidence, labour standards and packaging reporting. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-ODG-034 Explain a result

```
Role: you assist the Sustainability Lead at OmniDaily. Use case: Emissions Hotspot Finder (AIU-ODG-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-ODG-035 Escalate

```
Role: you assist the Sustainability Lead at OmniDaily. Use case: Emissions Hotspot Finder (AIU-ODG-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

## AIU-ODG-08 Bribery Red Flag Screener (Monitor)

Owner: Compliance Officer (ODG-R06). Flags payments with red-flag patterns such as round amounts to new intermediaries.

### PR-ODG-036 Explain

```
Role: you assist the Compliance Officer at OmniDaily. Use case: Bribery Red Flag Screener (AIU-ODG-08). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-ODG-037 Draft

```
Role: you assist the Compliance Officer at OmniDaily. Use case: Bribery Red Flag Screener (AIU-ODG-08). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the packaging supply. Mark anything you are unsure of.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-ODG-038 Check

```
Role: you assist the Compliance Officer at OmniDaily. Use case: Bribery Red Flag Screener (AIU-ODG-08). Check the draft below against deforestation-free sourcing evidence, labour standards and packaging reporting. List each problem with the line it affects.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-ODG-039 Explain a result

```
Role: you assist the Compliance Officer at OmniDaily. Use case: Bribery Red Flag Screener (AIU-ODG-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-ODG-040 Escalate

```
Role: you assist the Compliance Officer at OmniDaily. Use case: Bribery Red Flag Screener (AIU-ODG-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-ODG-09 Conflict Declaration Matcher (Monitor)

Owner: Compliance Officer (ODG-R06). Matches declared conflicts to suppliers and evaluations.

### PR-ODG-041 Explain

```
Role: you assist the Compliance Officer at OmniDaily. Use case: Conflict Declaration Matcher (AIU-ODG-09). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-ODG-042 Draft

```
Role: you assist the Compliance Officer at OmniDaily. Use case: Conflict Declaration Matcher (AIU-ODG-09). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the agricultural ingredients. Mark anything you are unsure of.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-ODG-043 Check

```
Role: you assist the Compliance Officer at OmniDaily. Use case: Conflict Declaration Matcher (AIU-ODG-09). Check the draft below against deforestation-free sourcing evidence, labour standards and packaging reporting. List each problem with the line it affects.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-ODG-044 Explain a result

```
Role: you assist the Compliance Officer at OmniDaily. Use case: Conflict Declaration Matcher (AIU-ODG-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-ODG-045 Escalate

```
Role: you assist the Compliance Officer at OmniDaily. Use case: Conflict Declaration Matcher (AIU-ODG-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-ODG-10 Control Test Sampler (Recommend)

Owner: Internal Audit Lead (ODG-R07). Draws risk-based samples for control testing and lists evidence needed.

### PR-ODG-046 Explain

```
Role: you assist the Internal Audit Lead at OmniDaily. Use case: Control Test Sampler (AIU-ODG-10). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-ODG-047 Draft

```
Role: you assist the Internal Audit Lead at OmniDaily. Use case: Control Test Sampler (AIU-ODG-10). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the logistics contracts. Mark anything you are unsure of.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-ODG-048 Check

```
Role: you assist the Internal Audit Lead at OmniDaily. Use case: Control Test Sampler (AIU-ODG-10). Check the draft below against deforestation-free sourcing evidence, labour standards and packaging reporting. List each problem with the line it affects.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-ODG-049 Explain a result

```
Role: you assist the Internal Audit Lead at OmniDaily. Use case: Control Test Sampler (AIU-ODG-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-ODG-050 Escalate

```
Role: you assist the Internal Audit Lead at OmniDaily. Use case: Control Test Sampler (AIU-ODG-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

## AIU-ODG-11 Governance Report Drafter (Draft)

Owner: Procurement Risk and Control Lead (ODG-R01). Drafts the quarterly governance report, labelling scenario and measured figures.

### PR-ODG-051 Explain

```
Role: you assist the Procurement Risk and Control Lead at OmniDaily. Use case: Governance Report Drafter (AIU-ODG-11). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-ODG-052 Draft

```
Role: you assist the Procurement Risk and Control Lead at OmniDaily. Use case: Governance Report Drafter (AIU-ODG-11). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the packaging supply. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-ODG-053 Check

```
Role: you assist the Procurement Risk and Control Lead at OmniDaily. Use case: Governance Report Drafter (AIU-ODG-11). Check the draft below against deforestation-free sourcing evidence, labour standards and packaging reporting. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-ODG-054 Explain a result

```
Role: you assist the Procurement Risk and Control Lead at OmniDaily. Use case: Governance Report Drafter (AIU-ODG-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-ODG-055 Escalate

```
Role: you assist the Procurement Risk and Control Lead at OmniDaily. Use case: Governance Report Drafter (AIU-ODG-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

## AIU-ODG-12 Red Flag Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (ODG-A04). Checks whether red-flag rules fall unfairly on suppliers by region or ownership.

### PR-ODG-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Red Flag Fairness Auditor (AIU-ODG-12). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Red Flag Fairness Auditor (AIU-ODG-12). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the agricultural ingredients. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Red Flag Fairness Auditor (AIU-ODG-12). Check the draft below against deforestation-free sourcing evidence, labour standards and packaging reporting. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Red Flag Fairness Auditor (AIU-ODG-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Red Flag Fairness Auditor (AIU-ODG-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
