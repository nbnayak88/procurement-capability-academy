# OmniCapital AI prompt library (PROC09)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCF-01 Role Conflict Checker (Monitor)

Owner: Access Governance Analyst (OCF-R03). Checks access requests against conflict rules and lists conflicts.

### PR-OCF-001 Explain

```
Role: you assist the Access Governance Analyst at OmniCapital. Use case: Role Conflict Checker (AIU-OCF-01). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OCF-002 Draft

```
Role: you assist the Access Governance Analyst at OmniCapital. Use case: Role Conflict Checker (AIU-OCF-01). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the professional services. Mark anything you are unsure of.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OCF-003 Check

```
Role: you assist the Access Governance Analyst at OmniCapital. Use case: Role Conflict Checker (AIU-OCF-01). Check the draft below against outsourcing regulation, conflict-of-interest declarations and financed-emissions alignment. List each problem with the line it affects.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OCF-004 Explain a result

```
Role: you assist the Access Governance Analyst at OmniCapital. Use case: Role Conflict Checker (AIU-OCF-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OCF-005 Escalate

```
Role: you assist the Access Governance Analyst at OmniCapital. Use case: Role Conflict Checker (AIU-OCF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

## AIU-OCF-02 Split Order Detector (Monitor)

Owner: AI Control Monitoring Owner (OCF-A01). Flags orders that appear split to avoid approval limits.

### PR-OCF-006 Explain

```
Role: you assist the AI Control Monitoring Owner at OmniCapital. Use case: Split Order Detector (AIU-OCF-02). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OCF-007 Draft

```
Role: you assist the AI Control Monitoring Owner at OmniCapital. Use case: Split Order Detector (AIU-OCF-02). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the outsourcing contracts. Mark anything you are unsure of.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OCF-008 Check

```
Role: you assist the AI Control Monitoring Owner at OmniCapital. Use case: Split Order Detector (AIU-OCF-02). Check the draft below against outsourcing regulation, conflict-of-interest declarations and financed-emissions alignment. List each problem with the line it affects.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OCF-009 Explain a result

```
Role: you assist the AI Control Monitoring Owner at OmniCapital. Use case: Split Order Detector (AIU-OCF-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OCF-010 Escalate

```
Role: you assist the AI Control Monitoring Owner at OmniCapital. Use case: Split Order Detector (AIU-OCF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

## AIU-OCF-03 Duplicate Supplier Detector (Monitor)

Owner: Control Owner (OCF-R02). Flags supplier records that share bank details, address or tax number.

### PR-OCF-011 Explain

```
Role: you assist the Control Owner at OmniCapital. Use case: Duplicate Supplier Detector (AIU-OCF-03). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OCF-012 Draft

```
Role: you assist the Control Owner at OmniCapital. Use case: Duplicate Supplier Detector (AIU-OCF-03). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the technology services. Mark anything you are unsure of.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OCF-013 Check

```
Role: you assist the Control Owner at OmniCapital. Use case: Duplicate Supplier Detector (AIU-OCF-03). Check the draft below against outsourcing regulation, conflict-of-interest declarations and financed-emissions alignment. List each problem with the line it affects.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OCF-014 Explain a result

```
Role: you assist the Control Owner at OmniCapital. Use case: Duplicate Supplier Detector (AIU-OCF-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OCF-015 Escalate

```
Role: you assist the Control Owner at OmniCapital. Use case: Duplicate Supplier Detector (AIU-OCF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

## AIU-OCF-04 Policy Question Answerer (Draft)

Owner: AI Policy Answer Reviewer (OCF-A03). Answers buyer questions on policy and delegation of authority, citing the clause.

### PR-OCF-016 Explain

```
Role: you assist the AI Policy Answer Reviewer at OmniCapital. Use case: Policy Question Answerer (AIU-OCF-04). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OCF-017 Draft

```
Role: you assist the AI Policy Answer Reviewer at OmniCapital. Use case: Policy Question Answerer (AIU-OCF-04). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the professional services. Mark anything you are unsure of.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OCF-018 Check

```
Role: you assist the AI Policy Answer Reviewer at OmniCapital. Use case: Policy Question Answerer (AIU-OCF-04). Check the draft below against outsourcing regulation, conflict-of-interest declarations and financed-emissions alignment. List each problem with the line it affects.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OCF-019 Explain a result

```
Role: you assist the AI Policy Answer Reviewer at OmniCapital. Use case: Policy Question Answerer (AIU-OCF-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OCF-020 Escalate

```
Role: you assist the AI Policy Answer Reviewer at OmniCapital. Use case: Policy Question Answerer (AIU-OCF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

## AIU-OCF-05 Sustainability Answer Scorer (Recommend)

Owner: Category Manager (OCF-R08). Suggests scores for sustainability answers using the published method.

### PR-OCF-021 Explain

```
Role: you assist the Category Manager at OmniCapital. Use case: Sustainability Answer Scorer (AIU-OCF-05). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OCF-022 Draft

```
Role: you assist the Category Manager at OmniCapital. Use case: Sustainability Answer Scorer (AIU-OCF-05). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the outsourcing contracts. Mark anything you are unsure of.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OCF-023 Check

```
Role: you assist the Category Manager at OmniCapital. Use case: Sustainability Answer Scorer (AIU-OCF-05). Check the draft below against outsourcing regulation, conflict-of-interest declarations and financed-emissions alignment. List each problem with the line it affects.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OCF-024 Explain a result

```
Role: you assist the Category Manager at OmniCapital. Use case: Sustainability Answer Scorer (AIU-OCF-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OCF-025 Escalate

```
Role: you assist the Category Manager at OmniCapital. Use case: Sustainability Answer Scorer (AIU-OCF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

## AIU-OCF-06 Supplier Report Extractor (Recommend)

Owner: AI Sustainability Data Steward (OCF-A02). Extracts emissions and certification data from supplier reports with the page cited.

### PR-OCF-026 Explain

```
Role: you assist the AI Sustainability Data Steward at OmniCapital. Use case: Supplier Report Extractor (AIU-OCF-06). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OCF-027 Draft

```
Role: you assist the AI Sustainability Data Steward at OmniCapital. Use case: Supplier Report Extractor (AIU-OCF-06). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the technology services. Mark anything you are unsure of.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OCF-028 Check

```
Role: you assist the AI Sustainability Data Steward at OmniCapital. Use case: Supplier Report Extractor (AIU-OCF-06). Check the draft below against outsourcing regulation, conflict-of-interest declarations and financed-emissions alignment. List each problem with the line it affects.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OCF-029 Explain a result

```
Role: you assist the AI Sustainability Data Steward at OmniCapital. Use case: Supplier Report Extractor (AIU-OCF-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OCF-030 Escalate

```
Role: you assist the AI Sustainability Data Steward at OmniCapital. Use case: Supplier Report Extractor (AIU-OCF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

## AIU-OCF-07 Emissions Hotspot Finder (Recommend)

Owner: Sustainability Lead (OCF-R05). Ranks categories and suppliers by estimated emissions with data quality shown.

### PR-OCF-031 Explain

```
Role: you assist the Sustainability Lead at OmniCapital. Use case: Emissions Hotspot Finder (AIU-OCF-07). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OCF-032 Draft

```
Role: you assist the Sustainability Lead at OmniCapital. Use case: Emissions Hotspot Finder (AIU-OCF-07). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the professional services. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OCF-033 Check

```
Role: you assist the Sustainability Lead at OmniCapital. Use case: Emissions Hotspot Finder (AIU-OCF-07). Check the draft below against outsourcing regulation, conflict-of-interest declarations and financed-emissions alignment. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OCF-034 Explain a result

```
Role: you assist the Sustainability Lead at OmniCapital. Use case: Emissions Hotspot Finder (AIU-OCF-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OCF-035 Escalate

```
Role: you assist the Sustainability Lead at OmniCapital. Use case: Emissions Hotspot Finder (AIU-OCF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

## AIU-OCF-08 Bribery Red Flag Screener (Monitor)

Owner: Compliance Officer (OCF-R06). Flags payments with red-flag patterns such as round amounts to new intermediaries.

### PR-OCF-036 Explain

```
Role: you assist the Compliance Officer at OmniCapital. Use case: Bribery Red Flag Screener (AIU-OCF-08). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OCF-037 Draft

```
Role: you assist the Compliance Officer at OmniCapital. Use case: Bribery Red Flag Screener (AIU-OCF-08). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the outsourcing contracts. Mark anything you are unsure of.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OCF-038 Check

```
Role: you assist the Compliance Officer at OmniCapital. Use case: Bribery Red Flag Screener (AIU-OCF-08). Check the draft below against outsourcing regulation, conflict-of-interest declarations and financed-emissions alignment. List each problem with the line it affects.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OCF-039 Explain a result

```
Role: you assist the Compliance Officer at OmniCapital. Use case: Bribery Red Flag Screener (AIU-OCF-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OCF-040 Escalate

```
Role: you assist the Compliance Officer at OmniCapital. Use case: Bribery Red Flag Screener (AIU-OCF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-OCF-09 Conflict Declaration Matcher (Monitor)

Owner: Compliance Officer (OCF-R06). Matches declared conflicts to suppliers and evaluations.

### PR-OCF-041 Explain

```
Role: you assist the Compliance Officer at OmniCapital. Use case: Conflict Declaration Matcher (AIU-OCF-09). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OCF-042 Draft

```
Role: you assist the Compliance Officer at OmniCapital. Use case: Conflict Declaration Matcher (AIU-OCF-09). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the technology services. Mark anything you are unsure of.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OCF-043 Check

```
Role: you assist the Compliance Officer at OmniCapital. Use case: Conflict Declaration Matcher (AIU-OCF-09). Check the draft below against outsourcing regulation, conflict-of-interest declarations and financed-emissions alignment. List each problem with the line it affects.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OCF-044 Explain a result

```
Role: you assist the Compliance Officer at OmniCapital. Use case: Conflict Declaration Matcher (AIU-OCF-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OCF-045 Escalate

```
Role: you assist the Compliance Officer at OmniCapital. Use case: Conflict Declaration Matcher (AIU-OCF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-OCF-10 Control Test Sampler (Recommend)

Owner: Internal Audit Lead (OCF-R07). Draws risk-based samples for control testing and lists evidence needed.

### PR-OCF-046 Explain

```
Role: you assist the Internal Audit Lead at OmniCapital. Use case: Control Test Sampler (AIU-OCF-10). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OCF-047 Draft

```
Role: you assist the Internal Audit Lead at OmniCapital. Use case: Control Test Sampler (AIU-OCF-10). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the professional services. Mark anything you are unsure of.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OCF-048 Check

```
Role: you assist the Internal Audit Lead at OmniCapital. Use case: Control Test Sampler (AIU-OCF-10). Check the draft below against outsourcing regulation, conflict-of-interest declarations and financed-emissions alignment. List each problem with the line it affects.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OCF-049 Explain a result

```
Role: you assist the Internal Audit Lead at OmniCapital. Use case: Control Test Sampler (AIU-OCF-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OCF-050 Escalate

```
Role: you assist the Internal Audit Lead at OmniCapital. Use case: Control Test Sampler (AIU-OCF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

## AIU-OCF-11 Governance Report Drafter (Draft)

Owner: Procurement Risk and Control Lead (OCF-R01). Drafts the quarterly governance report, labelling scenario and measured figures.

### PR-OCF-051 Explain

```
Role: you assist the Procurement Risk and Control Lead at OmniCapital. Use case: Governance Report Drafter (AIU-OCF-11). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OCF-052 Draft

```
Role: you assist the Procurement Risk and Control Lead at OmniCapital. Use case: Governance Report Drafter (AIU-OCF-11). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the outsourcing contracts. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OCF-053 Check

```
Role: you assist the Procurement Risk and Control Lead at OmniCapital. Use case: Governance Report Drafter (AIU-OCF-11). Check the draft below against outsourcing regulation, conflict-of-interest declarations and financed-emissions alignment. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OCF-054 Explain a result

```
Role: you assist the Procurement Risk and Control Lead at OmniCapital. Use case: Governance Report Drafter (AIU-OCF-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OCF-055 Escalate

```
Role: you assist the Procurement Risk and Control Lead at OmniCapital. Use case: Governance Report Drafter (AIU-OCF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

## AIU-OCF-12 Red Flag Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCF-A04). Checks whether red-flag rules fall unfairly on suppliers by region or ownership.

### PR-OCF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Red Flag Fairness Auditor (AIU-OCF-12). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Red Flag Fairness Auditor (AIU-OCF-12). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the technology services. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Red Flag Fairness Auditor (AIU-OCF-12). Check the draft below against outsourcing regulation, conflict-of-interest declarations and financed-emissions alignment. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Red Flag Fairness Auditor (AIU-OCF-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Red Flag Fairness Auditor (AIU-OCF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
