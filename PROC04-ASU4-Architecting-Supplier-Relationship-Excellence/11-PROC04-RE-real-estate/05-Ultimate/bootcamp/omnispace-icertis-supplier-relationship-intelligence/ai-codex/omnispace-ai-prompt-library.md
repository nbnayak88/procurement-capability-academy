# OmniSpace AI prompt library (PROC04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OSP-01 Relationship Segment Recommender (Recommend)

Owner: Category Manager (OSP-R04). Suggests a relationship segment for each supplier from spend, risk and contract value, with the reason.

### PR-OSP-001 Explain

```
Role: you assist the Category Manager at OmniSpace. Use case: Relationship Segment Recommender (AIU-OSP-01). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-002 Draft

```
Role: you assist the Category Manager at OmniSpace. Use case: Relationship Segment Recommender (AIU-OSP-01). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the fit-out services agreement. Mark anything you are unsure of.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-003 Check

```
Role: you assist the Category Manager at OmniSpace. Use case: Relationship Segment Recommender (AIU-OSP-01). Check the draft below against certified progress before payment, service levels by property and variations recorded as amendments. List each problem with the line it affects.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-004 Explain a result

```
Role: you assist the Category Manager at OmniSpace. Use case: Relationship Segment Recommender (AIU-OSP-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-005 Escalate

```
Role: you assist the Category Manager at OmniSpace. Use case: Relationship Segment Recommender (AIU-OSP-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OSP-02 Obligation Extractor (Draft)

Owner: AI Obligation Extraction Owner (OSP-A01). Extracts obligations, dates and owners from signed contracts with the clause cited.

### PR-OSP-006 Explain

```
Role: you assist the AI Obligation Extraction Owner at OmniSpace. Use case: Obligation Extractor (AIU-OSP-02). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OSP-007 Draft

```
Role: you assist the AI Obligation Extraction Owner at OmniSpace. Use case: Obligation Extractor (AIU-OSP-02). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities management contract. Mark anything you are unsure of.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OSP-008 Check

```
Role: you assist the AI Obligation Extraction Owner at OmniSpace. Use case: Obligation Extractor (AIU-OSP-02). Check the draft below against certified progress before payment, service levels by property and variations recorded as amendments. List each problem with the line it affects.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OSP-009 Explain a result

```
Role: you assist the AI Obligation Extraction Owner at OmniSpace. Use case: Obligation Extractor (AIU-OSP-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OSP-010 Escalate

```
Role: you assist the AI Obligation Extraction Owner at OmniSpace. Use case: Obligation Extractor (AIU-OSP-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

## AIU-OSP-03 Obligation Due Alerter (Monitor)

Owner: Obligation Owner (OSP-R03). Warns owners before obligations fall due and flags missed ones.

### PR-OSP-011 Explain

```
Role: you assist the Obligation Owner at OmniSpace. Use case: Obligation Due Alerter (AIU-OSP-03). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OSP-012 Draft

```
Role: you assist the Obligation Owner at OmniSpace. Use case: Obligation Due Alerter (AIU-OSP-03). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction framework agreement. Mark anything you are unsure of.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OSP-013 Check

```
Role: you assist the Obligation Owner at OmniSpace. Use case: Obligation Due Alerter (AIU-OSP-03). Check the draft below against certified progress before payment, service levels by property and variations recorded as amendments. List each problem with the line it affects.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OSP-014 Explain a result

```
Role: you assist the Obligation Owner at OmniSpace. Use case: Obligation Due Alerter (AIU-OSP-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OSP-015 Escalate

```
Role: you assist the Obligation Owner at OmniSpace. Use case: Obligation Due Alerter (AIU-OSP-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

## AIU-OSP-04 Commitment Evidence Checker (Recommend)

Owner: Obligation Owner (OSP-R03). Checks uploaded certificates and proofs against the commitment and expiry date.

### PR-OSP-016 Explain

```
Role: you assist the Obligation Owner at OmniSpace. Use case: Commitment Evidence Checker (AIU-OSP-04). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OSP-017 Draft

```
Role: you assist the Obligation Owner at OmniSpace. Use case: Commitment Evidence Checker (AIU-OSP-04). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the fit-out services agreement. Mark anything you are unsure of.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OSP-018 Check

```
Role: you assist the Obligation Owner at OmniSpace. Use case: Commitment Evidence Checker (AIU-OSP-04). Check the draft below against certified progress before payment, service levels by property and variations recorded as amendments. List each problem with the line it affects.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OSP-019 Explain a result

```
Role: you assist the Obligation Owner at OmniSpace. Use case: Commitment Evidence Checker (AIU-OSP-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OSP-020 Escalate

```
Role: you assist the Obligation Owner at OmniSpace. Use case: Commitment Evidence Checker (AIU-OSP-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

## AIU-OSP-05 Contract Performance Scorer (Monitor)

Owner: Supplier Performance Analyst (OSP-R08). Compares SAP delivery and quality facts with contract service levels.

### PR-OSP-021 Explain

```
Role: you assist the Supplier Performance Analyst at OmniSpace. Use case: Contract Performance Scorer (AIU-OSP-05). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OSP-022 Draft

```
Role: you assist the Supplier Performance Analyst at OmniSpace. Use case: Contract Performance Scorer (AIU-OSP-05). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities management contract. Mark anything you are unsure of.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OSP-023 Check

```
Role: you assist the Supplier Performance Analyst at OmniSpace. Use case: Contract Performance Scorer (AIU-OSP-05). Check the draft below against certified progress before payment, service levels by property and variations recorded as amendments. List each problem with the line it affects.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OSP-024 Explain a result

```
Role: you assist the Supplier Performance Analyst at OmniSpace. Use case: Contract Performance Scorer (AIU-OSP-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OSP-025 Escalate

```
Role: you assist the Supplier Performance Analyst at OmniSpace. Use case: Contract Performance Scorer (AIU-OSP-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

## AIU-OSP-06 Price Leakage Detector (Monitor)

Owner: Accounts Payable Lead (OSP-R07). Flags invoice prices above contract prices or tiers, with the clause shown.

### PR-OSP-026 Explain

```
Role: you assist the Accounts Payable Lead at OmniSpace. Use case: Price Leakage Detector (AIU-OSP-06). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OSP-027 Draft

```
Role: you assist the Accounts Payable Lead at OmniSpace. Use case: Price Leakage Detector (AIU-OSP-06). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction framework agreement. Mark anything you are unsure of.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OSP-028 Check

```
Role: you assist the Accounts Payable Lead at OmniSpace. Use case: Price Leakage Detector (AIU-OSP-06). Check the draft below against certified progress before payment, service levels by property and variations recorded as amendments. List each problem with the line it affects.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OSP-029 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniSpace. Use case: Price Leakage Detector (AIU-OSP-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OSP-030 Escalate

```
Role: you assist the Accounts Payable Lead at OmniSpace. Use case: Price Leakage Detector (AIU-OSP-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OSP-07 Rebate Threshold Watcher (Monitor)

Owner: Category Manager (OSP-R04). Tracks volume against rebate thresholds and prompts a claim.

### PR-OSP-031 Explain

```
Role: you assist the Category Manager at OmniSpace. Use case: Rebate Threshold Watcher (AIU-OSP-07). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OSP-032 Draft

```
Role: you assist the Category Manager at OmniSpace. Use case: Rebate Threshold Watcher (AIU-OSP-07). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the fit-out services agreement. Mark anything you are unsure of.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OSP-033 Check

```
Role: you assist the Category Manager at OmniSpace. Use case: Rebate Threshold Watcher (AIU-OSP-07). Check the draft below against certified progress before payment, service levels by property and variations recorded as amendments. List each problem with the line it affects.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OSP-034 Explain a result

```
Role: you assist the Category Manager at OmniSpace. Use case: Rebate Threshold Watcher (AIU-OSP-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OSP-035 Escalate

```
Role: you assist the Category Manager at OmniSpace. Use case: Rebate Threshold Watcher (AIU-OSP-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

## AIU-OSP-08 Clause Deviation Scorer (Recommend)

Owner: AI Contract Risk Steward (OSP-A02). Scores clause deviations against the approved library and lists the risk.

### PR-OSP-036 Explain

```
Role: you assist the AI Contract Risk Steward at OmniSpace. Use case: Clause Deviation Scorer (AIU-OSP-08). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OSP-037 Draft

```
Role: you assist the AI Contract Risk Steward at OmniSpace. Use case: Clause Deviation Scorer (AIU-OSP-08). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities management contract. Mark anything you are unsure of.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OSP-038 Check

```
Role: you assist the AI Contract Risk Steward at OmniSpace. Use case: Clause Deviation Scorer (AIU-OSP-08). Check the draft below against certified progress before payment, service levels by property and variations recorded as amendments. List each problem with the line it affects.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OSP-039 Explain a result

```
Role: you assist the AI Contract Risk Steward at OmniSpace. Use case: Clause Deviation Scorer (AIU-OSP-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OSP-040 Escalate

```
Role: you assist the AI Contract Risk Steward at OmniSpace. Use case: Clause Deviation Scorer (AIU-OSP-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

## AIU-OSP-09 Amendment Impact Explainer (Draft)

Owner: Contract Manager (OSP-R02). Explains in plain words what an amendment changes in prices, obligations and SAP.

### PR-OSP-041 Explain

```
Role: you assist the Contract Manager at OmniSpace. Use case: Amendment Impact Explainer (AIU-OSP-09). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OSP-042 Draft

```
Role: you assist the Contract Manager at OmniSpace. Use case: Amendment Impact Explainer (AIU-OSP-09). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction framework agreement. Mark anything you are unsure of.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OSP-043 Check

```
Role: you assist the Contract Manager at OmniSpace. Use case: Amendment Impact Explainer (AIU-OSP-09). Check the draft below against certified progress before payment, service levels by property and variations recorded as amendments. List each problem with the line it affects.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OSP-044 Explain a result

```
Role: you assist the Contract Manager at OmniSpace. Use case: Amendment Impact Explainer (AIU-OSP-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OSP-045 Escalate

```
Role: you assist the Contract Manager at OmniSpace. Use case: Amendment Impact Explainer (AIU-OSP-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

## AIU-OSP-10 Contract Question Answerer (Draft)

Owner: AI Contract Answer Reviewer (OSP-A03). Answers questions about contract terms for buyers, citing the clause.

### PR-OSP-046 Explain

```
Role: you assist the AI Contract Answer Reviewer at OmniSpace. Use case: Contract Question Answerer (AIU-OSP-10). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OSP-047 Draft

```
Role: you assist the AI Contract Answer Reviewer at OmniSpace. Use case: Contract Question Answerer (AIU-OSP-10). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the fit-out services agreement. Mark anything you are unsure of.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OSP-048 Check

```
Role: you assist the AI Contract Answer Reviewer at OmniSpace. Use case: Contract Question Answerer (AIU-OSP-10). Check the draft below against certified progress before payment, service levels by property and variations recorded as amendments. List each problem with the line it affects.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OSP-049 Explain a result

```
Role: you assist the AI Contract Answer Reviewer at OmniSpace. Use case: Contract Question Answerer (AIU-OSP-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OSP-050 Escalate

```
Role: you assist the AI Contract Answer Reviewer at OmniSpace. Use case: Contract Question Answerer (AIU-OSP-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

## AIU-OSP-11 Renewal Pack Drafter (Draft)

Owner: Supplier Relationship Manager (OSP-R01). Drafts the renewal pack from obligations, performance, risk and leakage, labelling scenario and measured figures.

### PR-OSP-051 Explain

```
Role: you assist the Supplier Relationship Manager at OmniSpace. Use case: Renewal Pack Drafter (AIU-OSP-11). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OSP-052 Draft

```
Role: you assist the Supplier Relationship Manager at OmniSpace. Use case: Renewal Pack Drafter (AIU-OSP-11). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities management contract. Mark anything you are unsure of.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OSP-053 Check

```
Role: you assist the Supplier Relationship Manager at OmniSpace. Use case: Renewal Pack Drafter (AIU-OSP-11). Check the draft below against certified progress before payment, service levels by property and variations recorded as amendments. List each problem with the line it affects.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OSP-054 Explain a result

```
Role: you assist the Supplier Relationship Manager at OmniSpace. Use case: Renewal Pack Drafter (AIU-OSP-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OSP-055 Escalate

```
Role: you assist the Supplier Relationship Manager at OmniSpace. Use case: Renewal Pack Drafter (AIU-OSP-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

## AIU-OSP-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OSP-A04). Checks whether risk scores and alerts burden small suppliers more often.

### PR-OSP-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Fairness Auditor (AIU-OSP-12). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Fairness Auditor (AIU-OSP-12). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction framework agreement. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Fairness Auditor (AIU-OSP-12). Check the draft below against certified progress before payment, service levels by property and variations recorded as amendments. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Fairness Auditor (AIU-OSP-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Fairness Auditor (AIU-OSP-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
