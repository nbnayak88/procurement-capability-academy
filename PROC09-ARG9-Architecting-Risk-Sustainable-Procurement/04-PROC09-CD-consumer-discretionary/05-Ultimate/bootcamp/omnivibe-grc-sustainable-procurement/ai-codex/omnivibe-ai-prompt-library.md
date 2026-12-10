# OmniVibe AI prompt library (PROC09)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVC-01 Role Conflict Checker (Monitor)

Owner: Access Governance Analyst (OVC-R03). Checks access requests against conflict rules and lists conflicts.

### PR-OVC-001 Explain

```
Role: you assist the Access Governance Analyst at OmniVibe. Use case: Role Conflict Checker (AIU-OVC-01). Explain in plain words what this use case does for store fit-out, fixtures and facilities categories, and list what it must never do.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OVC-002 Draft

```
Role: you assist the Access Governance Analyst at OmniVibe. Use case: Role Conflict Checker (AIU-OVC-01). Using only the approved inputs below, draft the output for marketing, packaging and e-commerce logistics categories for the marketing services. Mark anything you are unsure of.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OVC-003 Check

```
Role: you assist the Access Governance Analyst at OmniVibe. Use case: Role Conflict Checker (AIU-OVC-01). Check the draft below against forced labour checks, recycled content evidence and substantiated environmental claims. List each problem with the line it affects.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OVC-004 Explain a result

```
Role: you assist the Access Governance Analyst at OmniVibe. Use case: Role Conflict Checker (AIU-OVC-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

### PR-OVC-005 Escalate

```
Role: you assist the Access Governance Analyst at OmniVibe. Use case: Role Conflict Checker (AIU-OVC-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: grant access. The analyst decides.

Human check: Access Governance Analyst reviews the output before any use.

## AIU-OVC-02 Split Order Detector (Monitor)

Owner: AI Control Monitoring Owner (OVC-A01). Flags orders that appear split to avoid approval limits.

### PR-OVC-006 Explain

```
Role: you assist the AI Control Monitoring Owner at OmniVibe. Use case: Split Order Detector (AIU-OVC-02). Explain in plain words what this use case does for apparel, footwear and private-label categories, and list what it must never do.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OVC-007 Draft

```
Role: you assist the AI Control Monitoring Owner at OmniVibe. Use case: Split Order Detector (AIU-OVC-02). Using only the approved inputs below, draft the output for store fit-out, fixtures and facilities categories for the packaging supply. Mark anything you are unsure of.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OVC-008 Check

```
Role: you assist the AI Control Monitoring Owner at OmniVibe. Use case: Split Order Detector (AIU-OVC-02). Check the draft below against forced labour checks, recycled content evidence and substantiated environmental claims. List each problem with the line it affects.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OVC-009 Explain a result

```
Role: you assist the AI Control Monitoring Owner at OmniVibe. Use case: Split Order Detector (AIU-OVC-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

### PR-OVC-010 Escalate

```
Role: you assist the AI Control Monitoring Owner at OmniVibe. Use case: Split Order Detector (AIU-OVC-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: cancel an order. The control owner reviews.

Human check: AI Control Monitoring Owner reviews the output before any use.

## AIU-OVC-03 Duplicate Supplier Detector (Monitor)

Owner: Control Owner (OVC-R02). Flags supplier records that share bank details, address or tax number.

### PR-OVC-011 Explain

```
Role: you assist the Control Owner at OmniVibe. Use case: Duplicate Supplier Detector (AIU-OVC-03). Explain in plain words what this use case does for marketing, packaging and e-commerce logistics categories, and list what it must never do.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OVC-012 Draft

```
Role: you assist the Control Owner at OmniVibe. Use case: Duplicate Supplier Detector (AIU-OVC-03). Using only the approved inputs below, draft the output for apparel, footwear and private-label categories for the apparel supply. Mark anything you are unsure of.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OVC-013 Check

```
Role: you assist the Control Owner at OmniVibe. Use case: Duplicate Supplier Detector (AIU-OVC-03). Check the draft below against forced labour checks, recycled content evidence and substantiated environmental claims. List each problem with the line it affects.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OVC-014 Explain a result

```
Role: you assist the Control Owner at OmniVibe. Use case: Duplicate Supplier Detector (AIU-OVC-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

### PR-OVC-015 Escalate

```
Role: you assist the Control Owner at OmniVibe. Use case: Duplicate Supplier Detector (AIU-OVC-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge or block suppliers. The control owner decides.

Human check: Control Owner reviews the output before any use.

## AIU-OVC-04 Policy Question Answerer (Draft)

Owner: AI Policy Answer Reviewer (OVC-A03). Answers buyer questions on policy and delegation of authority, citing the clause.

### PR-OVC-016 Explain

```
Role: you assist the AI Policy Answer Reviewer at OmniVibe. Use case: Policy Question Answerer (AIU-OVC-04). Explain in plain words what this use case does for store fit-out, fixtures and facilities categories, and list what it must never do.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OVC-017 Draft

```
Role: you assist the AI Policy Answer Reviewer at OmniVibe. Use case: Policy Question Answerer (AIU-OVC-04). Using only the approved inputs below, draft the output for marketing, packaging and e-commerce logistics categories for the marketing services. Mark anything you are unsure of.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OVC-018 Check

```
Role: you assist the AI Policy Answer Reviewer at OmniVibe. Use case: Policy Question Answerer (AIU-OVC-04). Check the draft below against forced labour checks, recycled content evidence and substantiated environmental claims. List each problem with the line it affects.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OVC-019 Explain a result

```
Role: you assist the AI Policy Answer Reviewer at OmniVibe. Use case: Policy Question Answerer (AIU-OVC-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

### PR-OVC-020 Escalate

```
Role: you assist the AI Policy Answer Reviewer at OmniVibe. Use case: Policy Question Answerer (AIU-OVC-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an exception. The policy owner decides.

Human check: AI Policy Answer Reviewer reviews the output before any use.

## AIU-OVC-05 Sustainability Answer Scorer (Recommend)

Owner: Category Manager (OVC-R08). Suggests scores for sustainability answers using the published method.

### PR-OVC-021 Explain

```
Role: you assist the Category Manager at OmniVibe. Use case: Sustainability Answer Scorer (AIU-OVC-05). Explain in plain words what this use case does for apparel, footwear and private-label categories, and list what it must never do.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OVC-022 Draft

```
Role: you assist the Category Manager at OmniVibe. Use case: Sustainability Answer Scorer (AIU-OVC-05). Using only the approved inputs below, draft the output for store fit-out, fixtures and facilities categories for the packaging supply. Mark anything you are unsure of.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OVC-023 Check

```
Role: you assist the Category Manager at OmniVibe. Use case: Sustainability Answer Scorer (AIU-OVC-05). Check the draft below against forced labour checks, recycled content evidence and substantiated environmental claims. List each problem with the line it affects.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OVC-024 Explain a result

```
Role: you assist the Category Manager at OmniVibe. Use case: Sustainability Answer Scorer (AIU-OVC-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OVC-025 Escalate

```
Role: you assist the Category Manager at OmniVibe. Use case: Sustainability Answer Scorer (AIU-OVC-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: award a contract. The evaluation panel decides.

Human check: Category Manager reviews the output before any use.

## AIU-OVC-06 Supplier Report Extractor (Recommend)

Owner: AI Sustainability Data Steward (OVC-A02). Extracts emissions and certification data from supplier reports with the page cited.

### PR-OVC-026 Explain

```
Role: you assist the AI Sustainability Data Steward at OmniVibe. Use case: Supplier Report Extractor (AIU-OVC-06). Explain in plain words what this use case does for marketing, packaging and e-commerce logistics categories, and list what it must never do.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OVC-027 Draft

```
Role: you assist the AI Sustainability Data Steward at OmniVibe. Use case: Supplier Report Extractor (AIU-OVC-06). Using only the approved inputs below, draft the output for apparel, footwear and private-label categories for the apparel supply. Mark anything you are unsure of.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OVC-028 Check

```
Role: you assist the AI Sustainability Data Steward at OmniVibe. Use case: Supplier Report Extractor (AIU-OVC-06). Check the draft below against forced labour checks, recycled content evidence and substantiated environmental claims. List each problem with the line it affects.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OVC-029 Explain a result

```
Role: you assist the AI Sustainability Data Steward at OmniVibe. Use case: Supplier Report Extractor (AIU-OVC-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

### PR-OVC-030 Escalate

```
Role: you assist the AI Sustainability Data Steward at OmniVibe. Use case: Supplier Report Extractor (AIU-OVC-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: mark data as verified. The sustainability lead checks.

Human check: AI Sustainability Data Steward reviews the output before any use.

## AIU-OVC-07 Emissions Hotspot Finder (Recommend)

Owner: Sustainability Lead (OVC-R05). Ranks categories and suppliers by estimated emissions with data quality shown.

### PR-OVC-031 Explain

```
Role: you assist the Sustainability Lead at OmniVibe. Use case: Emissions Hotspot Finder (AIU-OVC-07). Explain in plain words what this use case does for store fit-out, fixtures and facilities categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OVC-032 Draft

```
Role: you assist the Sustainability Lead at OmniVibe. Use case: Emissions Hotspot Finder (AIU-OVC-07). Using only the approved inputs below, draft the output for marketing, packaging and e-commerce logistics categories for the marketing services. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OVC-033 Check

```
Role: you assist the Sustainability Lead at OmniVibe. Use case: Emissions Hotspot Finder (AIU-OVC-07). Check the draft below against forced labour checks, recycled content evidence and substantiated environmental claims. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OVC-034 Explain a result

```
Role: you assist the Sustainability Lead at OmniVibe. Use case: Emissions Hotspot Finder (AIU-OVC-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

### PR-OVC-035 Escalate

```
Role: you assist the Sustainability Lead at OmniVibe. Use case: Emissions Hotspot Finder (AIU-OVC-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. The lead checks first.

Human check: Sustainability Lead reviews the output before any use.

## AIU-OVC-08 Bribery Red Flag Screener (Monitor)

Owner: Compliance Officer (OVC-R06). Flags payments with red-flag patterns such as round amounts to new intermediaries.

### PR-OVC-036 Explain

```
Role: you assist the Compliance Officer at OmniVibe. Use case: Bribery Red Flag Screener (AIU-OVC-08). Explain in plain words what this use case does for apparel, footwear and private-label categories, and list what it must never do.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OVC-037 Draft

```
Role: you assist the Compliance Officer at OmniVibe. Use case: Bribery Red Flag Screener (AIU-OVC-08). Using only the approved inputs below, draft the output for store fit-out, fixtures and facilities categories for the packaging supply. Mark anything you are unsure of.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OVC-038 Check

```
Role: you assist the Compliance Officer at OmniVibe. Use case: Bribery Red Flag Screener (AIU-OVC-08). Check the draft below against forced labour checks, recycled content evidence and substantiated environmental claims. List each problem with the line it affects.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OVC-039 Explain a result

```
Role: you assist the Compliance Officer at OmniVibe. Use case: Bribery Red Flag Screener (AIU-OVC-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OVC-040 Escalate

```
Role: you assist the Compliance Officer at OmniVibe. Use case: Bribery Red Flag Screener (AIU-OVC-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: start an investigation. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-OVC-09 Conflict Declaration Matcher (Monitor)

Owner: Compliance Officer (OVC-R06). Matches declared conflicts to suppliers and evaluations.

### PR-OVC-041 Explain

```
Role: you assist the Compliance Officer at OmniVibe. Use case: Conflict Declaration Matcher (AIU-OVC-09). Explain in plain words what this use case does for marketing, packaging and e-commerce logistics categories, and list what it must never do.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OVC-042 Draft

```
Role: you assist the Compliance Officer at OmniVibe. Use case: Conflict Declaration Matcher (AIU-OVC-09). Using only the approved inputs below, draft the output for apparel, footwear and private-label categories for the apparel supply. Mark anything you are unsure of.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OVC-043 Check

```
Role: you assist the Compliance Officer at OmniVibe. Use case: Conflict Declaration Matcher (AIU-OVC-09). Check the draft below against forced labour checks, recycled content evidence and substantiated environmental claims. List each problem with the line it affects.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OVC-044 Explain a result

```
Role: you assist the Compliance Officer at OmniVibe. Use case: Conflict Declaration Matcher (AIU-OVC-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

### PR-OVC-045 Escalate

```
Role: you assist the Compliance Officer at OmniVibe. Use case: Conflict Declaration Matcher (AIU-OVC-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove an evaluator. The compliance officer decides.

Human check: Compliance Officer reviews the output before any use.

## AIU-OVC-10 Control Test Sampler (Recommend)

Owner: Internal Audit Lead (OVC-R07). Draws risk-based samples for control testing and lists evidence needed.

### PR-OVC-046 Explain

```
Role: you assist the Internal Audit Lead at OmniVibe. Use case: Control Test Sampler (AIU-OVC-10). Explain in plain words what this use case does for store fit-out, fixtures and facilities categories, and list what it must never do.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OVC-047 Draft

```
Role: you assist the Internal Audit Lead at OmniVibe. Use case: Control Test Sampler (AIU-OVC-10). Using only the approved inputs below, draft the output for marketing, packaging and e-commerce logistics categories for the marketing services. Mark anything you are unsure of.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OVC-048 Check

```
Role: you assist the Internal Audit Lead at OmniVibe. Use case: Control Test Sampler (AIU-OVC-10). Check the draft below against forced labour checks, recycled content evidence and substantiated environmental claims. List each problem with the line it affects.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OVC-049 Explain a result

```
Role: you assist the Internal Audit Lead at OmniVibe. Use case: Control Test Sampler (AIU-OVC-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

### PR-OVC-050 Escalate

```
Role: you assist the Internal Audit Lead at OmniVibe. Use case: Control Test Sampler (AIU-OVC-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: conclude a test. The auditor concludes.

Human check: Internal Audit Lead reviews the output before any use.

## AIU-OVC-11 Governance Report Drafter (Draft)

Owner: Procurement Risk and Control Lead (OVC-R01). Drafts the quarterly governance report, labelling scenario and measured figures.

### PR-OVC-051 Explain

```
Role: you assist the Procurement Risk and Control Lead at OmniVibe. Use case: Governance Report Drafter (AIU-OVC-11). Explain in plain words what this use case does for apparel, footwear and private-label categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OVC-052 Draft

```
Role: you assist the Procurement Risk and Control Lead at OmniVibe. Use case: Governance Report Drafter (AIU-OVC-11). Using only the approved inputs below, draft the output for store fit-out, fixtures and facilities categories for the packaging supply. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OVC-053 Check

```
Role: you assist the Procurement Risk and Control Lead at OmniVibe. Use case: Governance Report Drafter (AIU-OVC-11). Check the draft below against forced labour checks, recycled content evidence and substantiated environmental claims. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OVC-054 Explain a result

```
Role: you assist the Procurement Risk and Control Lead at OmniVibe. Use case: Governance Report Drafter (AIU-OVC-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

### PR-OVC-055 Escalate

```
Role: you assist the Procurement Risk and Control Lead at OmniVibe. Use case: Governance Report Drafter (AIU-OVC-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: Procurement Risk and Control Lead reviews the output before any use.

## AIU-OVC-12 Red Flag Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVC-A04). Checks whether red-flag rules fall unfairly on suppliers by region or ownership.

### PR-OVC-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Red Flag Fairness Auditor (AIU-OVC-12). Explain in plain words what this use case does for marketing, packaging and e-commerce logistics categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Red Flag Fairness Auditor (AIU-OVC-12). Using only the approved inputs below, draft the output for apparel, footwear and private-label categories for the apparel supply. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Red Flag Fairness Auditor (AIU-OVC-12). Check the draft below against forced labour checks, recycled content evidence and substantiated environmental claims. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Red Flag Fairness Auditor (AIU-OVC-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Red Flag Fairness Auditor (AIU-OVC-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
