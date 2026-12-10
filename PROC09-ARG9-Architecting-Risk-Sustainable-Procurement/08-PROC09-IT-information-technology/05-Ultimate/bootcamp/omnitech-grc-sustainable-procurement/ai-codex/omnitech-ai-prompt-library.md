# OmniTech AI prompt library (PROC09)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OTS-01 Role Conflict Checker (Monitor)

Owner: Access Governance Analyst (OTS-R03). Checks access requests against conflict rules and lists conflicts.

### PR-OTS-001 Explain

```
Role: you assist the Access Governance Analyst at OmniTech. Use case: Role Conflict Checker (AIU-OTS-01). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OTS-002 Draft

```
Role: you assist the Access Governance Analyst at OmniTech. Use case: Role Conflict Checker (AIU-OTS-01). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the contractor services. Mark anything you are unsure of.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OTS-003 Check

```
Role: you assist the Access Governance Analyst at OmniTech. Use case: Role Conflict Checker (AIU-OTS-01). Check the draft below against e-waste and take-back obligations, data centre energy reporting and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OTS-004 Explain a result

```
Role: you assist the Access Governance Analyst at OmniTech. Use case: Role Conflict Checker (AIU-OTS-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OTS-005 Escalate

```
Role: you assist the Access Governance Analyst at OmniTech. Use case: Role Conflict Checker (AIU-OTS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

## AIU-OTS-02 Split Order Detector (Monitor)

Owner: AI Control Monitoring Owner (OTS-A01). Flags orders that appear split to avoid approval limits.

### PR-OTS-006 Explain

```
Role: you assist the AI Control Monitoring Owner at OmniTech. Use case: Split Order Detector (AIU-OTS-02). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OTS-007 Draft

```
Role: you assist the AI Control Monitoring Owner at OmniTech. Use case: Split Order Detector (AIU-OTS-02). Using only the approved inputs below, draft the output for software licences and developer tool categories for the cloud services. Mark anything you are unsure of.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OTS-008 Check

```
Role: you assist the AI Control Monitoring Owner at OmniTech. Use case: Split Order Detector (AIU-OTS-02). Check the draft below against e-waste and take-back obligations, data centre energy reporting and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OTS-009 Explain a result

```
Role: you assist the AI Control Monitoring Owner at OmniTech. Use case: Split Order Detector (AIU-OTS-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OTS-010 Escalate

```
Role: you assist the AI Control Monitoring Owner at OmniTech. Use case: Split Order Detector (AIU-OTS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

## AIU-OTS-03 Duplicate Supplier Detector (Monitor)

Owner: Control Owner (OTS-R02). Flags supplier records that share bank details, address or tax number.

### PR-OTS-011 Explain

```
Role: you assist the Control Owner at OmniTech. Use case: Duplicate Supplier Detector (AIU-OTS-03). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OTS-012 Draft

```
Role: you assist the Control Owner at OmniTech. Use case: Duplicate Supplier Detector (AIU-OTS-03). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the hardware supply. Mark anything you are unsure of.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OTS-013 Check

```
Role: you assist the Control Owner at OmniTech. Use case: Duplicate Supplier Detector (AIU-OTS-03). Check the draft below against e-waste and take-back obligations, data centre energy reporting and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OTS-014 Explain a result

```
Role: you assist the Control Owner at OmniTech. Use case: Duplicate Supplier Detector (AIU-OTS-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OTS-015 Escalate

```
Role: you assist the Control Owner at OmniTech. Use case: Duplicate Supplier Detector (AIU-OTS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

## AIU-OTS-04 Policy Question Answerer (Draft)

Owner: AI Policy Answer Reviewer (OTS-A03). Answers buyer questions on policy and delegation of authority, citing the clause.

### PR-OTS-016 Explain

```
Role: you assist the AI Policy Answer Reviewer at OmniTech. Use case: Policy Question Answerer (AIU-OTS-04). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OTS-017 Draft

```
Role: you assist the AI Policy Answer Reviewer at OmniTech. Use case: Policy Question Answerer (AIU-OTS-04). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the contractor services. Mark anything you are unsure of.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OTS-018 Check

```
Role: you assist the AI Policy Answer Reviewer at OmniTech. Use case: Policy Question Answerer (AIU-OTS-04). Check the draft below against e-waste and take-back obligations, data centre energy reporting and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OTS-019 Explain a result

```
Role: you assist the AI Policy Answer Reviewer at OmniTech. Use case: Policy Question Answerer (AIU-OTS-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OTS-020 Escalate

```
Role: you assist the AI Policy Answer Reviewer at OmniTech. Use case: Policy Question Answerer (AIU-OTS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

## AIU-OTS-05 Sustainability Answer Scorer (Recommend)

Owner: Category Manager (OTS-R08). Suggests scores for sustainability answers using the published method.

### PR-OTS-021 Explain

```
Role: you assist the Category Manager at OmniTech. Use case: Sustainability Answer Scorer (AIU-OTS-05). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OTS-022 Draft

```
Role: you assist the Category Manager at OmniTech. Use case: Sustainability Answer Scorer (AIU-OTS-05). Using only the approved inputs below, draft the output for software licences and developer tool categories for the cloud services. Mark anything you are unsure of.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OTS-023 Check

```
Role: you assist the Category Manager at OmniTech. Use case: Sustainability Answer Scorer (AIU-OTS-05). Check the draft below against e-waste and take-back obligations, data centre energy reporting and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OTS-024 Explain a result

```
Role: you assist the Category Manager at OmniTech. Use case: Sustainability Answer Scorer (AIU-OTS-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OTS-025 Escalate

```
Role: you assist the Category Manager at OmniTech. Use case: Sustainability Answer Scorer (AIU-OTS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

## AIU-OTS-06 Supplier Report Extractor (Recommend)

Owner: AI Sustainability Data Steward (OTS-A02). Extracts emissions and certification data from supplier reports with the page cited.

### PR-OTS-026 Explain

```
Role: you assist the AI Sustainability Data Steward at OmniTech. Use case: Supplier Report Extractor (AIU-OTS-06). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OTS-027 Draft

```
Role: you assist the AI Sustainability Data Steward at OmniTech. Use case: Supplier Report Extractor (AIU-OTS-06). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the hardware supply. Mark anything you are unsure of.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OTS-028 Check

```
Role: you assist the AI Sustainability Data Steward at OmniTech. Use case: Supplier Report Extractor (AIU-OTS-06). Check the draft below against e-waste and take-back obligations, data centre energy reporting and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OTS-029 Explain a result

```
Role: you assist the AI Sustainability Data Steward at OmniTech. Use case: Supplier Report Extractor (AIU-OTS-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OTS-030 Escalate

```
Role: you assist the AI Sustainability Data Steward at OmniTech. Use case: Supplier Report Extractor (AIU-OTS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

## AIU-OTS-07 Emissions Hotspot Finder (Recommend)

Owner: Sustainability Lead (OTS-R05). Ranks categories and suppliers by estimated emissions with data quality shown.

### PR-OTS-031 Explain

```
Role: you assist the Sustainability Lead at OmniTech. Use case: Emissions Hotspot Finder (AIU-OTS-07). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OTS-032 Draft

```
Role: you assist the Sustainability Lead at OmniTech. Use case: Emissions Hotspot Finder (AIU-OTS-07). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the contractor services. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OTS-033 Check

```
Role: you assist the Sustainability Lead at OmniTech. Use case: Emissions Hotspot Finder (AIU-OTS-07). Check the draft below against e-waste and take-back obligations, data centre energy reporting and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OTS-034 Explain a result

```
Role: you assist the Sustainability Lead at OmniTech. Use case: Emissions Hotspot Finder (AIU-OTS-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OTS-035 Escalate

```
Role: you assist the Sustainability Lead at OmniTech. Use case: Emissions Hotspot Finder (AIU-OTS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

## AIU-OTS-08 Bribery Red Flag Screener (Monitor)

Owner: Compliance Officer (OTS-R06). Flags payments with red-flag patterns such as round amounts to new intermediaries.

### PR-OTS-036 Explain

```
Role: you assist the Compliance Officer at OmniTech. Use case: Bribery Red Flag Screener (AIU-OTS-08). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OTS-037 Draft

```
Role: you assist the Compliance Officer at OmniTech. Use case: Bribery Red Flag Screener (AIU-OTS-08). Using only the approved inputs below, draft the output for software licences and developer tool categories for the cloud services. Mark anything you are unsure of.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OTS-038 Check

```
Role: you assist the Compliance Officer at OmniTech. Use case: Bribery Red Flag Screener (AIU-OTS-08). Check the draft below against e-waste and take-back obligations, data centre energy reporting and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OTS-039 Explain a result

```
Role: you assist the Compliance Officer at OmniTech. Use case: Bribery Red Flag Screener (AIU-OTS-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OTS-040 Escalate

```
Role: you assist the Compliance Officer at OmniTech. Use case: Bribery Red Flag Screener (AIU-OTS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-OTS-09 Conflict Declaration Matcher (Monitor)

Owner: Compliance Officer (OTS-R06). Matches declared conflicts to suppliers and evaluations.

### PR-OTS-041 Explain

```
Role: you assist the Compliance Officer at OmniTech. Use case: Conflict Declaration Matcher (AIU-OTS-09). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OTS-042 Draft

```
Role: you assist the Compliance Officer at OmniTech. Use case: Conflict Declaration Matcher (AIU-OTS-09). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the hardware supply. Mark anything you are unsure of.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OTS-043 Check

```
Role: you assist the Compliance Officer at OmniTech. Use case: Conflict Declaration Matcher (AIU-OTS-09). Check the draft below against e-waste and take-back obligations, data centre energy reporting and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OTS-044 Explain a result

```
Role: you assist the Compliance Officer at OmniTech. Use case: Conflict Declaration Matcher (AIU-OTS-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OTS-045 Escalate

```
Role: you assist the Compliance Officer at OmniTech. Use case: Conflict Declaration Matcher (AIU-OTS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-OTS-10 Control Test Sampler (Recommend)

Owner: Internal Audit Lead (OTS-R07). Draws risk-based samples for control testing and lists evidence needed.

### PR-OTS-046 Explain

```
Role: you assist the Internal Audit Lead at OmniTech. Use case: Control Test Sampler (AIU-OTS-10). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OTS-047 Draft

```
Role: you assist the Internal Audit Lead at OmniTech. Use case: Control Test Sampler (AIU-OTS-10). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the contractor services. Mark anything you are unsure of.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OTS-048 Check

```
Role: you assist the Internal Audit Lead at OmniTech. Use case: Control Test Sampler (AIU-OTS-10). Check the draft below against e-waste and take-back obligations, data centre energy reporting and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OTS-049 Explain a result

```
Role: you assist the Internal Audit Lead at OmniTech. Use case: Control Test Sampler (AIU-OTS-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OTS-050 Escalate

```
Role: you assist the Internal Audit Lead at OmniTech. Use case: Control Test Sampler (AIU-OTS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

## AIU-OTS-11 Governance Report Drafter (Draft)

Owner: Procurement Risk and Control Lead (OTS-R01). Drafts the quarterly governance report, labelling scenario and measured figures.

### PR-OTS-051 Explain

```
Role: you assist the Procurement Risk and Control Lead at OmniTech. Use case: Governance Report Drafter (AIU-OTS-11). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OTS-052 Draft

```
Role: you assist the Procurement Risk and Control Lead at OmniTech. Use case: Governance Report Drafter (AIU-OTS-11). Using only the approved inputs below, draft the output for software licences and developer tool categories for the cloud services. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OTS-053 Check

```
Role: you assist the Procurement Risk and Control Lead at OmniTech. Use case: Governance Report Drafter (AIU-OTS-11). Check the draft below against e-waste and take-back obligations, data centre energy reporting and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OTS-054 Explain a result

```
Role: you assist the Procurement Risk and Control Lead at OmniTech. Use case: Governance Report Drafter (AIU-OTS-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OTS-055 Escalate

```
Role: you assist the Procurement Risk and Control Lead at OmniTech. Use case: Governance Report Drafter (AIU-OTS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

## AIU-OTS-12 Red Flag Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OTS-A04). Checks whether red-flag rules fall unfairly on suppliers by region or ownership.

### PR-OTS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Red Flag Fairness Auditor (AIU-OTS-12). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Red Flag Fairness Auditor (AIU-OTS-12). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the hardware supply. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Red Flag Fairness Auditor (AIU-OTS-12). Check the draft below against e-waste and take-back obligations, data centre energy reporting and contractor access controls. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Red Flag Fairness Auditor (AIU-OTS-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Red Flag Fairness Auditor (AIU-OTS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
