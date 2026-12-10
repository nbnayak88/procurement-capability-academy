# OmniConnect AI prompt library (PROC09)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCN-01 Role Conflict Checker (Monitor)

Owner: Access Governance Analyst (OCN-R03). Checks access requests against conflict rules and lists conflicts.

### PR-OCN-001 Explain

```
Role: you assist the Access Governance Analyst at OmniConnect. Use case: Role Conflict Checker (AIU-OCN-01). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OCN-002 Draft

```
Role: you assist the Access Governance Analyst at OmniConnect. Use case: Role Conflict Checker (AIU-OCN-01). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the field services. Mark anything you are unsure of.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OCN-003 Check

```
Role: you assist the Access Governance Analyst at OmniConnect. Use case: Role Conflict Checker (AIU-OCN-01). Check the draft below against network security restrictions, device take-back obligations and contractor safety rules. List each problem with the line it affects.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OCN-004 Explain a result

```
Role: you assist the Access Governance Analyst at OmniConnect. Use case: Role Conflict Checker (AIU-OCN-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OCN-005 Escalate

```
Role: you assist the Access Governance Analyst at OmniConnect. Use case: Role Conflict Checker (AIU-OCN-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

## AIU-OCN-02 Split Order Detector (Monitor)

Owner: AI Control Monitoring Owner (OCN-A01). Flags orders that appear split to avoid approval limits.

### PR-OCN-006 Explain

```
Role: you assist the AI Control Monitoring Owner at OmniConnect. Use case: Split Order Detector (AIU-OCN-02). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OCN-007 Draft

```
Role: you assist the AI Control Monitoring Owner at OmniConnect. Use case: Split Order Detector (AIU-OCN-02). Using only the approved inputs below, draft the output for content, media rights and production categories for the device supply. Mark anything you are unsure of.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OCN-008 Check

```
Role: you assist the AI Control Monitoring Owner at OmniConnect. Use case: Split Order Detector (AIU-OCN-02). Check the draft below against network security restrictions, device take-back obligations and contractor safety rules. List each problem with the line it affects.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OCN-009 Explain a result

```
Role: you assist the AI Control Monitoring Owner at OmniConnect. Use case: Split Order Detector (AIU-OCN-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OCN-010 Escalate

```
Role: you assist the AI Control Monitoring Owner at OmniConnect. Use case: Split Order Detector (AIU-OCN-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

## AIU-OCN-03 Duplicate Supplier Detector (Monitor)

Owner: Control Owner (OCN-R02). Flags supplier records that share bank details, address or tax number.

### PR-OCN-011 Explain

```
Role: you assist the Control Owner at OmniConnect. Use case: Duplicate Supplier Detector (AIU-OCN-03). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OCN-012 Draft

```
Role: you assist the Control Owner at OmniConnect. Use case: Duplicate Supplier Detector (AIU-OCN-03). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network equipment. Mark anything you are unsure of.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OCN-013 Check

```
Role: you assist the Control Owner at OmniConnect. Use case: Duplicate Supplier Detector (AIU-OCN-03). Check the draft below against network security restrictions, device take-back obligations and contractor safety rules. List each problem with the line it affects.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OCN-014 Explain a result

```
Role: you assist the Control Owner at OmniConnect. Use case: Duplicate Supplier Detector (AIU-OCN-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OCN-015 Escalate

```
Role: you assist the Control Owner at OmniConnect. Use case: Duplicate Supplier Detector (AIU-OCN-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

## AIU-OCN-04 Policy Question Answerer (Draft)

Owner: AI Policy Answer Reviewer (OCN-A03). Answers buyer questions on policy and delegation of authority, citing the clause.

### PR-OCN-016 Explain

```
Role: you assist the AI Policy Answer Reviewer at OmniConnect. Use case: Policy Question Answerer (AIU-OCN-04). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OCN-017 Draft

```
Role: you assist the AI Policy Answer Reviewer at OmniConnect. Use case: Policy Question Answerer (AIU-OCN-04). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the field services. Mark anything you are unsure of.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OCN-018 Check

```
Role: you assist the AI Policy Answer Reviewer at OmniConnect. Use case: Policy Question Answerer (AIU-OCN-04). Check the draft below against network security restrictions, device take-back obligations and contractor safety rules. List each problem with the line it affects.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OCN-019 Explain a result

```
Role: you assist the AI Policy Answer Reviewer at OmniConnect. Use case: Policy Question Answerer (AIU-OCN-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OCN-020 Escalate

```
Role: you assist the AI Policy Answer Reviewer at OmniConnect. Use case: Policy Question Answerer (AIU-OCN-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

## AIU-OCN-05 Sustainability Answer Scorer (Recommend)

Owner: Category Manager (OCN-R08). Suggests scores for sustainability answers using the published method.

### PR-OCN-021 Explain

```
Role: you assist the Category Manager at OmniConnect. Use case: Sustainability Answer Scorer (AIU-OCN-05). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OCN-022 Draft

```
Role: you assist the Category Manager at OmniConnect. Use case: Sustainability Answer Scorer (AIU-OCN-05). Using only the approved inputs below, draft the output for content, media rights and production categories for the device supply. Mark anything you are unsure of.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OCN-023 Check

```
Role: you assist the Category Manager at OmniConnect. Use case: Sustainability Answer Scorer (AIU-OCN-05). Check the draft below against network security restrictions, device take-back obligations and contractor safety rules. List each problem with the line it affects.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OCN-024 Explain a result

```
Role: you assist the Category Manager at OmniConnect. Use case: Sustainability Answer Scorer (AIU-OCN-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OCN-025 Escalate

```
Role: you assist the Category Manager at OmniConnect. Use case: Sustainability Answer Scorer (AIU-OCN-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

## AIU-OCN-06 Supplier Report Extractor (Recommend)

Owner: AI Sustainability Data Steward (OCN-A02). Extracts emissions and certification data from supplier reports with the page cited.

### PR-OCN-026 Explain

```
Role: you assist the AI Sustainability Data Steward at OmniConnect. Use case: Supplier Report Extractor (AIU-OCN-06). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OCN-027 Draft

```
Role: you assist the AI Sustainability Data Steward at OmniConnect. Use case: Supplier Report Extractor (AIU-OCN-06). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network equipment. Mark anything you are unsure of.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OCN-028 Check

```
Role: you assist the AI Sustainability Data Steward at OmniConnect. Use case: Supplier Report Extractor (AIU-OCN-06). Check the draft below against network security restrictions, device take-back obligations and contractor safety rules. List each problem with the line it affects.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OCN-029 Explain a result

```
Role: you assist the AI Sustainability Data Steward at OmniConnect. Use case: Supplier Report Extractor (AIU-OCN-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OCN-030 Escalate

```
Role: you assist the AI Sustainability Data Steward at OmniConnect. Use case: Supplier Report Extractor (AIU-OCN-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

## AIU-OCN-07 Emissions Hotspot Finder (Recommend)

Owner: Sustainability Lead (OCN-R05). Ranks categories and suppliers by estimated emissions with data quality shown.

### PR-OCN-031 Explain

```
Role: you assist the Sustainability Lead at OmniConnect. Use case: Emissions Hotspot Finder (AIU-OCN-07). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OCN-032 Draft

```
Role: you assist the Sustainability Lead at OmniConnect. Use case: Emissions Hotspot Finder (AIU-OCN-07). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the field services. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OCN-033 Check

```
Role: you assist the Sustainability Lead at OmniConnect. Use case: Emissions Hotspot Finder (AIU-OCN-07). Check the draft below against network security restrictions, device take-back obligations and contractor safety rules. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OCN-034 Explain a result

```
Role: you assist the Sustainability Lead at OmniConnect. Use case: Emissions Hotspot Finder (AIU-OCN-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OCN-035 Escalate

```
Role: you assist the Sustainability Lead at OmniConnect. Use case: Emissions Hotspot Finder (AIU-OCN-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

## AIU-OCN-08 Bribery Red Flag Screener (Monitor)

Owner: Compliance Officer (OCN-R06). Flags payments with red-flag patterns such as round amounts to new intermediaries.

### PR-OCN-036 Explain

```
Role: you assist the Compliance Officer at OmniConnect. Use case: Bribery Red Flag Screener (AIU-OCN-08). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OCN-037 Draft

```
Role: you assist the Compliance Officer at OmniConnect. Use case: Bribery Red Flag Screener (AIU-OCN-08). Using only the approved inputs below, draft the output for content, media rights and production categories for the device supply. Mark anything you are unsure of.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OCN-038 Check

```
Role: you assist the Compliance Officer at OmniConnect. Use case: Bribery Red Flag Screener (AIU-OCN-08). Check the draft below against network security restrictions, device take-back obligations and contractor safety rules. List each problem with the line it affects.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OCN-039 Explain a result

```
Role: you assist the Compliance Officer at OmniConnect. Use case: Bribery Red Flag Screener (AIU-OCN-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OCN-040 Escalate

```
Role: you assist the Compliance Officer at OmniConnect. Use case: Bribery Red Flag Screener (AIU-OCN-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-OCN-09 Conflict Declaration Matcher (Monitor)

Owner: Compliance Officer (OCN-R06). Matches declared conflicts to suppliers and evaluations.

### PR-OCN-041 Explain

```
Role: you assist the Compliance Officer at OmniConnect. Use case: Conflict Declaration Matcher (AIU-OCN-09). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OCN-042 Draft

```
Role: you assist the Compliance Officer at OmniConnect. Use case: Conflict Declaration Matcher (AIU-OCN-09). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network equipment. Mark anything you are unsure of.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OCN-043 Check

```
Role: you assist the Compliance Officer at OmniConnect. Use case: Conflict Declaration Matcher (AIU-OCN-09). Check the draft below against network security restrictions, device take-back obligations and contractor safety rules. List each problem with the line it affects.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OCN-044 Explain a result

```
Role: you assist the Compliance Officer at OmniConnect. Use case: Conflict Declaration Matcher (AIU-OCN-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OCN-045 Escalate

```
Role: you assist the Compliance Officer at OmniConnect. Use case: Conflict Declaration Matcher (AIU-OCN-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-OCN-10 Control Test Sampler (Recommend)

Owner: Internal Audit Lead (OCN-R07). Draws risk-based samples for control testing and lists evidence needed.

### PR-OCN-046 Explain

```
Role: you assist the Internal Audit Lead at OmniConnect. Use case: Control Test Sampler (AIU-OCN-10). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OCN-047 Draft

```
Role: you assist the Internal Audit Lead at OmniConnect. Use case: Control Test Sampler (AIU-OCN-10). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the field services. Mark anything you are unsure of.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OCN-048 Check

```
Role: you assist the Internal Audit Lead at OmniConnect. Use case: Control Test Sampler (AIU-OCN-10). Check the draft below against network security restrictions, device take-back obligations and contractor safety rules. List each problem with the line it affects.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OCN-049 Explain a result

```
Role: you assist the Internal Audit Lead at OmniConnect. Use case: Control Test Sampler (AIU-OCN-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OCN-050 Escalate

```
Role: you assist the Internal Audit Lead at OmniConnect. Use case: Control Test Sampler (AIU-OCN-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

## AIU-OCN-11 Governance Report Drafter (Draft)

Owner: Procurement Risk and Control Lead (OCN-R01). Drafts the quarterly governance report, labelling scenario and measured figures.

### PR-OCN-051 Explain

```
Role: you assist the Procurement Risk and Control Lead at OmniConnect. Use case: Governance Report Drafter (AIU-OCN-11). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OCN-052 Draft

```
Role: you assist the Procurement Risk and Control Lead at OmniConnect. Use case: Governance Report Drafter (AIU-OCN-11). Using only the approved inputs below, draft the output for content, media rights and production categories for the device supply. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OCN-053 Check

```
Role: you assist the Procurement Risk and Control Lead at OmniConnect. Use case: Governance Report Drafter (AIU-OCN-11). Check the draft below against network security restrictions, device take-back obligations and contractor safety rules. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OCN-054 Explain a result

```
Role: you assist the Procurement Risk and Control Lead at OmniConnect. Use case: Governance Report Drafter (AIU-OCN-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OCN-055 Escalate

```
Role: you assist the Procurement Risk and Control Lead at OmniConnect. Use case: Governance Report Drafter (AIU-OCN-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

## AIU-OCN-12 Red Flag Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCN-A04). Checks whether red-flag rules fall unfairly on suppliers by region or ownership.

### PR-OCN-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Red Flag Fairness Auditor (AIU-OCN-12). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Red Flag Fairness Auditor (AIU-OCN-12). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network equipment. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Red Flag Fairness Auditor (AIU-OCN-12). Check the draft below against network security restrictions, device take-back obligations and contractor safety rules. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Red Flag Fairness Auditor (AIU-OCN-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Red Flag Fairness Auditor (AIU-OCN-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
