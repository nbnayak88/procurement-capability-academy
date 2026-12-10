# OmniVerse AI prompt library (PROC09)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVE-01 Role Conflict Checker (Monitor)

Owner: Access Governance Analyst (OVE-R03). Checks access requests against conflict rules and lists conflicts.

### PR-OVE-001 Explain

```
Role: you assist the Access Governance Analyst at OmniVerse. Use case: Role Conflict Checker (AIU-OVE-01). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OVE-002 Draft

```
Role: you assist the Access Governance Analyst at OmniVerse. Use case: Role Conflict Checker (AIU-OVE-01). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the logistics contracts. Mark anything you are unsure of.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OVE-003 Check

```
Role: you assist the Access Governance Analyst at OmniVerse. Use case: Role Conflict Checker (AIU-OVE-01). Check the draft below against anti-corruption checks on intermediaries, methane and emissions disclosure and joint-venture approval rules. List each problem with the line it affects.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OVE-004 Explain a result

```
Role: you assist the Access Governance Analyst at OmniVerse. Use case: Role Conflict Checker (AIU-OVE-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OVE-005 Escalate

```
Role: you assist the Access Governance Analyst at OmniVerse. Use case: Role Conflict Checker (AIU-OVE-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

## AIU-OVE-02 Split Order Detector (Monitor)

Owner: AI Control Monitoring Owner (OVE-A01). Flags orders that appear split to avoid approval limits.

### PR-OVE-006 Explain

```
Role: you assist the AI Control Monitoring Owner at OmniVerse. Use case: Split Order Detector (AIU-OVE-02). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OVE-007 Draft

```
Role: you assist the AI Control Monitoring Owner at OmniVerse. Use case: Split Order Detector (AIU-OVE-02). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the chemicals supply. Mark anything you are unsure of.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OVE-008 Check

```
Role: you assist the AI Control Monitoring Owner at OmniVerse. Use case: Split Order Detector (AIU-OVE-02). Check the draft below against anti-corruption checks on intermediaries, methane and emissions disclosure and joint-venture approval rules. List each problem with the line it affects.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OVE-009 Explain a result

```
Role: you assist the AI Control Monitoring Owner at OmniVerse. Use case: Split Order Detector (AIU-OVE-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OVE-010 Escalate

```
Role: you assist the AI Control Monitoring Owner at OmniVerse. Use case: Split Order Detector (AIU-OVE-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

## AIU-OVE-03 Duplicate Supplier Detector (Monitor)

Owner: Control Owner (OVE-R02). Flags supplier records that share bank details, address or tax number.

### PR-OVE-011 Explain

```
Role: you assist the Control Owner at OmniVerse. Use case: Duplicate Supplier Detector (AIU-OVE-03). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OVE-012 Draft

```
Role: you assist the Control Owner at OmniVerse. Use case: Duplicate Supplier Detector (AIU-OVE-03). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the drilling services awards. Mark anything you are unsure of.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OVE-013 Check

```
Role: you assist the Control Owner at OmniVerse. Use case: Duplicate Supplier Detector (AIU-OVE-03). Check the draft below against anti-corruption checks on intermediaries, methane and emissions disclosure and joint-venture approval rules. List each problem with the line it affects.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OVE-014 Explain a result

```
Role: you assist the Control Owner at OmniVerse. Use case: Duplicate Supplier Detector (AIU-OVE-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OVE-015 Escalate

```
Role: you assist the Control Owner at OmniVerse. Use case: Duplicate Supplier Detector (AIU-OVE-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

## AIU-OVE-04 Policy Question Answerer (Draft)

Owner: AI Policy Answer Reviewer (OVE-A03). Answers buyer questions on policy and delegation of authority, citing the clause.

### PR-OVE-016 Explain

```
Role: you assist the AI Policy Answer Reviewer at OmniVerse. Use case: Policy Question Answerer (AIU-OVE-04). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OVE-017 Draft

```
Role: you assist the AI Policy Answer Reviewer at OmniVerse. Use case: Policy Question Answerer (AIU-OVE-04). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the logistics contracts. Mark anything you are unsure of.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OVE-018 Check

```
Role: you assist the AI Policy Answer Reviewer at OmniVerse. Use case: Policy Question Answerer (AIU-OVE-04). Check the draft below against anti-corruption checks on intermediaries, methane and emissions disclosure and joint-venture approval rules. List each problem with the line it affects.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OVE-019 Explain a result

```
Role: you assist the AI Policy Answer Reviewer at OmniVerse. Use case: Policy Question Answerer (AIU-OVE-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OVE-020 Escalate

```
Role: you assist the AI Policy Answer Reviewer at OmniVerse. Use case: Policy Question Answerer (AIU-OVE-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

## AIU-OVE-05 Sustainability Answer Scorer (Recommend)

Owner: Category Manager (OVE-R08). Suggests scores for sustainability answers using the published method.

### PR-OVE-021 Explain

```
Role: you assist the Category Manager at OmniVerse. Use case: Sustainability Answer Scorer (AIU-OVE-05). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-022 Draft

```
Role: you assist the Category Manager at OmniVerse. Use case: Sustainability Answer Scorer (AIU-OVE-05). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the chemicals supply. Mark anything you are unsure of.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-023 Check

```
Role: you assist the Category Manager at OmniVerse. Use case: Sustainability Answer Scorer (AIU-OVE-05). Check the draft below against anti-corruption checks on intermediaries, methane and emissions disclosure and joint-venture approval rules. List each problem with the line it affects.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-024 Explain a result

```
Role: you assist the Category Manager at OmniVerse. Use case: Sustainability Answer Scorer (AIU-OVE-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-025 Escalate

```
Role: you assist the Category Manager at OmniVerse. Use case: Sustainability Answer Scorer (AIU-OVE-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

## AIU-OVE-06 Supplier Report Extractor (Recommend)

Owner: AI Sustainability Data Steward (OVE-A02). Extracts emissions and certification data from supplier reports with the page cited.

### PR-OVE-026 Explain

```
Role: you assist the AI Sustainability Data Steward at OmniVerse. Use case: Supplier Report Extractor (AIU-OVE-06). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OVE-027 Draft

```
Role: you assist the AI Sustainability Data Steward at OmniVerse. Use case: Supplier Report Extractor (AIU-OVE-06). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the drilling services awards. Mark anything you are unsure of.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OVE-028 Check

```
Role: you assist the AI Sustainability Data Steward at OmniVerse. Use case: Supplier Report Extractor (AIU-OVE-06). Check the draft below against anti-corruption checks on intermediaries, methane and emissions disclosure and joint-venture approval rules. List each problem with the line it affects.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OVE-029 Explain a result

```
Role: you assist the AI Sustainability Data Steward at OmniVerse. Use case: Supplier Report Extractor (AIU-OVE-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OVE-030 Escalate

```
Role: you assist the AI Sustainability Data Steward at OmniVerse. Use case: Supplier Report Extractor (AIU-OVE-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

## AIU-OVE-07 Emissions Hotspot Finder (Recommend)

Owner: Sustainability Lead (OVE-R05). Ranks categories and suppliers by estimated emissions with data quality shown.

### PR-OVE-031 Explain

```
Role: you assist the Sustainability Lead at OmniVerse. Use case: Emissions Hotspot Finder (AIU-OVE-07). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OVE-032 Draft

```
Role: you assist the Sustainability Lead at OmniVerse. Use case: Emissions Hotspot Finder (AIU-OVE-07). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the logistics contracts. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OVE-033 Check

```
Role: you assist the Sustainability Lead at OmniVerse. Use case: Emissions Hotspot Finder (AIU-OVE-07). Check the draft below against anti-corruption checks on intermediaries, methane and emissions disclosure and joint-venture approval rules. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OVE-034 Explain a result

```
Role: you assist the Sustainability Lead at OmniVerse. Use case: Emissions Hotspot Finder (AIU-OVE-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OVE-035 Escalate

```
Role: you assist the Sustainability Lead at OmniVerse. Use case: Emissions Hotspot Finder (AIU-OVE-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

## AIU-OVE-08 Bribery Red Flag Screener (Monitor)

Owner: Compliance Officer (OVE-R06). Flags payments with red-flag patterns such as round amounts to new intermediaries.

### PR-OVE-036 Explain

```
Role: you assist the Compliance Officer at OmniVerse. Use case: Bribery Red Flag Screener (AIU-OVE-08). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OVE-037 Draft

```
Role: you assist the Compliance Officer at OmniVerse. Use case: Bribery Red Flag Screener (AIU-OVE-08). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the chemicals supply. Mark anything you are unsure of.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OVE-038 Check

```
Role: you assist the Compliance Officer at OmniVerse. Use case: Bribery Red Flag Screener (AIU-OVE-08). Check the draft below against anti-corruption checks on intermediaries, methane and emissions disclosure and joint-venture approval rules. List each problem with the line it affects.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OVE-039 Explain a result

```
Role: you assist the Compliance Officer at OmniVerse. Use case: Bribery Red Flag Screener (AIU-OVE-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OVE-040 Escalate

```
Role: you assist the Compliance Officer at OmniVerse. Use case: Bribery Red Flag Screener (AIU-OVE-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-OVE-09 Conflict Declaration Matcher (Monitor)

Owner: Compliance Officer (OVE-R06). Matches declared conflicts to suppliers and evaluations.

### PR-OVE-041 Explain

```
Role: you assist the Compliance Officer at OmniVerse. Use case: Conflict Declaration Matcher (AIU-OVE-09). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OVE-042 Draft

```
Role: you assist the Compliance Officer at OmniVerse. Use case: Conflict Declaration Matcher (AIU-OVE-09). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the drilling services awards. Mark anything you are unsure of.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OVE-043 Check

```
Role: you assist the Compliance Officer at OmniVerse. Use case: Conflict Declaration Matcher (AIU-OVE-09). Check the draft below against anti-corruption checks on intermediaries, methane and emissions disclosure and joint-venture approval rules. List each problem with the line it affects.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OVE-044 Explain a result

```
Role: you assist the Compliance Officer at OmniVerse. Use case: Conflict Declaration Matcher (AIU-OVE-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OVE-045 Escalate

```
Role: you assist the Compliance Officer at OmniVerse. Use case: Conflict Declaration Matcher (AIU-OVE-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-OVE-10 Control Test Sampler (Recommend)

Owner: Internal Audit Lead (OVE-R07). Draws risk-based samples for control testing and lists evidence needed.

### PR-OVE-046 Explain

```
Role: you assist the Internal Audit Lead at OmniVerse. Use case: Control Test Sampler (AIU-OVE-10). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OVE-047 Draft

```
Role: you assist the Internal Audit Lead at OmniVerse. Use case: Control Test Sampler (AIU-OVE-10). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the logistics contracts. Mark anything you are unsure of.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OVE-048 Check

```
Role: you assist the Internal Audit Lead at OmniVerse. Use case: Control Test Sampler (AIU-OVE-10). Check the draft below against anti-corruption checks on intermediaries, methane and emissions disclosure and joint-venture approval rules. List each problem with the line it affects.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OVE-049 Explain a result

```
Role: you assist the Internal Audit Lead at OmniVerse. Use case: Control Test Sampler (AIU-OVE-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OVE-050 Escalate

```
Role: you assist the Internal Audit Lead at OmniVerse. Use case: Control Test Sampler (AIU-OVE-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

## AIU-OVE-11 Governance Report Drafter (Draft)

Owner: Procurement Risk and Control Lead (OVE-R01). Drafts the quarterly governance report, labelling scenario and measured figures.

### PR-OVE-051 Explain

```
Role: you assist the Procurement Risk and Control Lead at OmniVerse. Use case: Governance Report Drafter (AIU-OVE-11). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OVE-052 Draft

```
Role: you assist the Procurement Risk and Control Lead at OmniVerse. Use case: Governance Report Drafter (AIU-OVE-11). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the chemicals supply. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OVE-053 Check

```
Role: you assist the Procurement Risk and Control Lead at OmniVerse. Use case: Governance Report Drafter (AIU-OVE-11). Check the draft below against anti-corruption checks on intermediaries, methane and emissions disclosure and joint-venture approval rules. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OVE-054 Explain a result

```
Role: you assist the Procurement Risk and Control Lead at OmniVerse. Use case: Governance Report Drafter (AIU-OVE-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OVE-055 Escalate

```
Role: you assist the Procurement Risk and Control Lead at OmniVerse. Use case: Governance Report Drafter (AIU-OVE-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

## AIU-OVE-12 Red Flag Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVE-A04). Checks whether red-flag rules fall unfairly on suppliers by region or ownership.

### PR-OVE-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Red Flag Fairness Auditor (AIU-OVE-12). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Red Flag Fairness Auditor (AIU-OVE-12). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the drilling services awards. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Red Flag Fairness Auditor (AIU-OVE-12). Check the draft below against anti-corruption checks on intermediaries, methane and emissions disclosure and joint-venture approval rules. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Red Flag Fairness Auditor (AIU-OVE-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Red Flag Fairness Auditor (AIU-OVE-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
