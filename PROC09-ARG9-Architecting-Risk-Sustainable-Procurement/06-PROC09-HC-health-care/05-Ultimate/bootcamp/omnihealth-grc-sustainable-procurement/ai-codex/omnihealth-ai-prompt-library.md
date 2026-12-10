# OmniHealth AI prompt library (PROC09)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OHS-01 Role Conflict Checker (Monitor)

Owner: Access Governance Analyst (OHS-R03). Checks access requests against conflict rules and lists conflicts.

### PR-OHS-001 Explain

```
Role: you assist the Access Governance Analyst at OmniHealth. Use case: Role Conflict Checker (AIU-OHS-01). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OHS-002 Draft

```
Role: you assist the Access Governance Analyst at OmniHealth. Use case: Role Conflict Checker (AIU-OHS-01). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the clinical services. Mark anything you are unsure of.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OHS-003 Check

```
Role: you assist the Access Governance Analyst at OmniHealth. Use case: Role Conflict Checker (AIU-OHS-01). Check the draft below against supplier payment transparency, anti-inducement rules and healthcare emissions reporting. List each problem with the line it affects.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OHS-004 Explain a result

```
Role: you assist the Access Governance Analyst at OmniHealth. Use case: Role Conflict Checker (AIU-OHS-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OHS-005 Escalate

```
Role: you assist the Access Governance Analyst at OmniHealth. Use case: Role Conflict Checker (AIU-OHS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

## AIU-OHS-02 Split Order Detector (Monitor)

Owner: AI Control Monitoring Owner (OHS-A01). Flags orders that appear split to avoid approval limits.

### PR-OHS-006 Explain

```
Role: you assist the AI Control Monitoring Owner at OmniHealth. Use case: Split Order Detector (AIU-OHS-02). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OHS-007 Draft

```
Role: you assist the AI Control Monitoring Owner at OmniHealth. Use case: Split Order Detector (AIU-OHS-02). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the medical devices. Mark anything you are unsure of.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OHS-008 Check

```
Role: you assist the AI Control Monitoring Owner at OmniHealth. Use case: Split Order Detector (AIU-OHS-02). Check the draft below against supplier payment transparency, anti-inducement rules and healthcare emissions reporting. List each problem with the line it affects.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OHS-009 Explain a result

```
Role: you assist the AI Control Monitoring Owner at OmniHealth. Use case: Split Order Detector (AIU-OHS-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OHS-010 Escalate

```
Role: you assist the AI Control Monitoring Owner at OmniHealth. Use case: Split Order Detector (AIU-OHS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

## AIU-OHS-03 Duplicate Supplier Detector (Monitor)

Owner: Control Owner (OHS-R02). Flags supplier records that share bank details, address or tax number.

### PR-OHS-011 Explain

```
Role: you assist the Control Owner at OmniHealth. Use case: Duplicate Supplier Detector (AIU-OHS-03). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OHS-012 Draft

```
Role: you assist the Control Owner at OmniHealth. Use case: Duplicate Supplier Detector (AIU-OHS-03). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the pharmaceutical supply. Mark anything you are unsure of.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OHS-013 Check

```
Role: you assist the Control Owner at OmniHealth. Use case: Duplicate Supplier Detector (AIU-OHS-03). Check the draft below against supplier payment transparency, anti-inducement rules and healthcare emissions reporting. List each problem with the line it affects.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OHS-014 Explain a result

```
Role: you assist the Control Owner at OmniHealth. Use case: Duplicate Supplier Detector (AIU-OHS-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OHS-015 Escalate

```
Role: you assist the Control Owner at OmniHealth. Use case: Duplicate Supplier Detector (AIU-OHS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

## AIU-OHS-04 Policy Question Answerer (Draft)

Owner: AI Policy Answer Reviewer (OHS-A03). Answers buyer questions on policy and delegation of authority, citing the clause.

### PR-OHS-016 Explain

```
Role: you assist the AI Policy Answer Reviewer at OmniHealth. Use case: Policy Question Answerer (AIU-OHS-04). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OHS-017 Draft

```
Role: you assist the AI Policy Answer Reviewer at OmniHealth. Use case: Policy Question Answerer (AIU-OHS-04). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the clinical services. Mark anything you are unsure of.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OHS-018 Check

```
Role: you assist the AI Policy Answer Reviewer at OmniHealth. Use case: Policy Question Answerer (AIU-OHS-04). Check the draft below against supplier payment transparency, anti-inducement rules and healthcare emissions reporting. List each problem with the line it affects.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OHS-019 Explain a result

```
Role: you assist the AI Policy Answer Reviewer at OmniHealth. Use case: Policy Question Answerer (AIU-OHS-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OHS-020 Escalate

```
Role: you assist the AI Policy Answer Reviewer at OmniHealth. Use case: Policy Question Answerer (AIU-OHS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

## AIU-OHS-05 Sustainability Answer Scorer (Recommend)

Owner: Category Manager (OHS-R08). Suggests scores for sustainability answers using the published method.

### PR-OHS-021 Explain

```
Role: you assist the Category Manager at OmniHealth. Use case: Sustainability Answer Scorer (AIU-OHS-05). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OHS-022 Draft

```
Role: you assist the Category Manager at OmniHealth. Use case: Sustainability Answer Scorer (AIU-OHS-05). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the medical devices. Mark anything you are unsure of.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OHS-023 Check

```
Role: you assist the Category Manager at OmniHealth. Use case: Sustainability Answer Scorer (AIU-OHS-05). Check the draft below against supplier payment transparency, anti-inducement rules and healthcare emissions reporting. List each problem with the line it affects.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OHS-024 Explain a result

```
Role: you assist the Category Manager at OmniHealth. Use case: Sustainability Answer Scorer (AIU-OHS-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OHS-025 Escalate

```
Role: you assist the Category Manager at OmniHealth. Use case: Sustainability Answer Scorer (AIU-OHS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

## AIU-OHS-06 Supplier Report Extractor (Recommend)

Owner: AI Sustainability Data Steward (OHS-A02). Extracts emissions and certification data from supplier reports with the page cited.

### PR-OHS-026 Explain

```
Role: you assist the AI Sustainability Data Steward at OmniHealth. Use case: Supplier Report Extractor (AIU-OHS-06). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OHS-027 Draft

```
Role: you assist the AI Sustainability Data Steward at OmniHealth. Use case: Supplier Report Extractor (AIU-OHS-06). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the pharmaceutical supply. Mark anything you are unsure of.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OHS-028 Check

```
Role: you assist the AI Sustainability Data Steward at OmniHealth. Use case: Supplier Report Extractor (AIU-OHS-06). Check the draft below against supplier payment transparency, anti-inducement rules and healthcare emissions reporting. List each problem with the line it affects.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OHS-029 Explain a result

```
Role: you assist the AI Sustainability Data Steward at OmniHealth. Use case: Supplier Report Extractor (AIU-OHS-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OHS-030 Escalate

```
Role: you assist the AI Sustainability Data Steward at OmniHealth. Use case: Supplier Report Extractor (AIU-OHS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

## AIU-OHS-07 Emissions Hotspot Finder (Recommend)

Owner: Sustainability Lead (OHS-R05). Ranks categories and suppliers by estimated emissions with data quality shown.

### PR-OHS-031 Explain

```
Role: you assist the Sustainability Lead at OmniHealth. Use case: Emissions Hotspot Finder (AIU-OHS-07). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OHS-032 Draft

```
Role: you assist the Sustainability Lead at OmniHealth. Use case: Emissions Hotspot Finder (AIU-OHS-07). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the clinical services. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OHS-033 Check

```
Role: you assist the Sustainability Lead at OmniHealth. Use case: Emissions Hotspot Finder (AIU-OHS-07). Check the draft below against supplier payment transparency, anti-inducement rules and healthcare emissions reporting. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OHS-034 Explain a result

```
Role: you assist the Sustainability Lead at OmniHealth. Use case: Emissions Hotspot Finder (AIU-OHS-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OHS-035 Escalate

```
Role: you assist the Sustainability Lead at OmniHealth. Use case: Emissions Hotspot Finder (AIU-OHS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

## AIU-OHS-08 Bribery Red Flag Screener (Monitor)

Owner: Compliance Officer (OHS-R06). Flags payments with red-flag patterns such as round amounts to new intermediaries.

### PR-OHS-036 Explain

```
Role: you assist the Compliance Officer at OmniHealth. Use case: Bribery Red Flag Screener (AIU-OHS-08). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OHS-037 Draft

```
Role: you assist the Compliance Officer at OmniHealth. Use case: Bribery Red Flag Screener (AIU-OHS-08). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the medical devices. Mark anything you are unsure of.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OHS-038 Check

```
Role: you assist the Compliance Officer at OmniHealth. Use case: Bribery Red Flag Screener (AIU-OHS-08). Check the draft below against supplier payment transparency, anti-inducement rules and healthcare emissions reporting. List each problem with the line it affects.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OHS-039 Explain a result

```
Role: you assist the Compliance Officer at OmniHealth. Use case: Bribery Red Flag Screener (AIU-OHS-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OHS-040 Escalate

```
Role: you assist the Compliance Officer at OmniHealth. Use case: Bribery Red Flag Screener (AIU-OHS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-OHS-09 Conflict Declaration Matcher (Monitor)

Owner: Compliance Officer (OHS-R06). Matches declared conflicts to suppliers and evaluations.

### PR-OHS-041 Explain

```
Role: you assist the Compliance Officer at OmniHealth. Use case: Conflict Declaration Matcher (AIU-OHS-09). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OHS-042 Draft

```
Role: you assist the Compliance Officer at OmniHealth. Use case: Conflict Declaration Matcher (AIU-OHS-09). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the pharmaceutical supply. Mark anything you are unsure of.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OHS-043 Check

```
Role: you assist the Compliance Officer at OmniHealth. Use case: Conflict Declaration Matcher (AIU-OHS-09). Check the draft below against supplier payment transparency, anti-inducement rules and healthcare emissions reporting. List each problem with the line it affects.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OHS-044 Explain a result

```
Role: you assist the Compliance Officer at OmniHealth. Use case: Conflict Declaration Matcher (AIU-OHS-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OHS-045 Escalate

```
Role: you assist the Compliance Officer at OmniHealth. Use case: Conflict Declaration Matcher (AIU-OHS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-OHS-10 Control Test Sampler (Recommend)

Owner: Internal Audit Lead (OHS-R07). Draws risk-based samples for control testing and lists evidence needed.

### PR-OHS-046 Explain

```
Role: you assist the Internal Audit Lead at OmniHealth. Use case: Control Test Sampler (AIU-OHS-10). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OHS-047 Draft

```
Role: you assist the Internal Audit Lead at OmniHealth. Use case: Control Test Sampler (AIU-OHS-10). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the clinical services. Mark anything you are unsure of.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OHS-048 Check

```
Role: you assist the Internal Audit Lead at OmniHealth. Use case: Control Test Sampler (AIU-OHS-10). Check the draft below against supplier payment transparency, anti-inducement rules and healthcare emissions reporting. List each problem with the line it affects.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OHS-049 Explain a result

```
Role: you assist the Internal Audit Lead at OmniHealth. Use case: Control Test Sampler (AIU-OHS-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OHS-050 Escalate

```
Role: you assist the Internal Audit Lead at OmniHealth. Use case: Control Test Sampler (AIU-OHS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

## AIU-OHS-11 Governance Report Drafter (Draft)

Owner: Procurement Risk and Control Lead (OHS-R01). Drafts the quarterly governance report, labelling scenario and measured figures.

### PR-OHS-051 Explain

```
Role: you assist the Procurement Risk and Control Lead at OmniHealth. Use case: Governance Report Drafter (AIU-OHS-11). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OHS-052 Draft

```
Role: you assist the Procurement Risk and Control Lead at OmniHealth. Use case: Governance Report Drafter (AIU-OHS-11). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the medical devices. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OHS-053 Check

```
Role: you assist the Procurement Risk and Control Lead at OmniHealth. Use case: Governance Report Drafter (AIU-OHS-11). Check the draft below against supplier payment transparency, anti-inducement rules and healthcare emissions reporting. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OHS-054 Explain a result

```
Role: you assist the Procurement Risk and Control Lead at OmniHealth. Use case: Governance Report Drafter (AIU-OHS-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OHS-055 Escalate

```
Role: you assist the Procurement Risk and Control Lead at OmniHealth. Use case: Governance Report Drafter (AIU-OHS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

## AIU-OHS-12 Red Flag Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OHS-A04). Checks whether red-flag rules fall unfairly on suppliers by region or ownership.

### PR-OHS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Red Flag Fairness Auditor (AIU-OHS-12). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Red Flag Fairness Auditor (AIU-OHS-12). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the pharmaceutical supply. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Red Flag Fairness Auditor (AIU-OHS-12). Check the draft below against supplier payment transparency, anti-inducement rules and healthcare emissions reporting. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Red Flag Fairness Auditor (AIU-OHS-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Red Flag Fairness Auditor (AIU-OHS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
