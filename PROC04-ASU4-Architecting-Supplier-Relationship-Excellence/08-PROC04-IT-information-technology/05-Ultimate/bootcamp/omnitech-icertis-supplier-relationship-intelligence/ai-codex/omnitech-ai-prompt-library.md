# OmniTech AI prompt library (PROC04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OTS-01 Relationship Segment Recommender (Recommend)

Owner: Category Manager (OTS-R04). Suggests a relationship segment for each supplier from spend, risk and contract value, with the reason.

### PR-OTS-001 Explain

```
Role: you assist the Category Manager at OmniTech. Use case: Relationship Segment Recommender (AIU-OTS-01). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OTS-002 Draft

```
Role: you assist the Category Manager at OmniTech. Use case: Relationship Segment Recommender (AIU-OTS-01). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the contractor services framework. Mark anything you are unsure of.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OTS-003 Check

```
Role: you assist the Category Manager at OmniTech. Use case: Relationship Segment Recommender (AIU-OTS-01). Check the draft below against availability and security commitments as tracked obligations, rate cards enforced on invoices and allocation clauses for scarce parts. List each problem with the line it affects.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OTS-004 Explain a result

```
Role: you assist the Category Manager at OmniTech. Use case: Relationship Segment Recommender (AIU-OTS-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OTS-005 Escalate

```
Role: you assist the Category Manager at OmniTech. Use case: Relationship Segment Recommender (AIU-OTS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OTS-02 Obligation Extractor (Draft)

Owner: AI Obligation Extraction Owner (OTS-A01). Extracts obligations, dates and owners from signed contracts with the clause cited.

### PR-OTS-006 Explain

```
Role: you assist the AI Obligation Extraction Owner at OmniTech. Use case: Obligation Extractor (AIU-OTS-02). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OTS-007 Draft

```
Role: you assist the AI Obligation Extraction Owner at OmniTech. Use case: Obligation Extractor (AIU-OTS-02). Using only the approved inputs below, draft the output for software licences and developer tool categories for the hardware supply contract. Mark anything you are unsure of.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OTS-008 Check

```
Role: you assist the AI Obligation Extraction Owner at OmniTech. Use case: Obligation Extractor (AIU-OTS-02). Check the draft below against availability and security commitments as tracked obligations, rate cards enforced on invoices and allocation clauses for scarce parts. List each problem with the line it affects.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OTS-009 Explain a result

```
Role: you assist the AI Obligation Extraction Owner at OmniTech. Use case: Obligation Extractor (AIU-OTS-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OTS-010 Escalate

```
Role: you assist the AI Obligation Extraction Owner at OmniTech. Use case: Obligation Extractor (AIU-OTS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

## AIU-OTS-03 Obligation Due Alerter (Monitor)

Owner: Obligation Owner (OTS-R03). Warns owners before obligations fall due and flags missed ones.

### PR-OTS-011 Explain

```
Role: you assist the Obligation Owner at OmniTech. Use case: Obligation Due Alerter (AIU-OTS-03). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OTS-012 Draft

```
Role: you assist the Obligation Owner at OmniTech. Use case: Obligation Due Alerter (AIU-OTS-03). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the cloud services agreement. Mark anything you are unsure of.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OTS-013 Check

```
Role: you assist the Obligation Owner at OmniTech. Use case: Obligation Due Alerter (AIU-OTS-03). Check the draft below against availability and security commitments as tracked obligations, rate cards enforced on invoices and allocation clauses for scarce parts. List each problem with the line it affects.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OTS-014 Explain a result

```
Role: you assist the Obligation Owner at OmniTech. Use case: Obligation Due Alerter (AIU-OTS-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OTS-015 Escalate

```
Role: you assist the Obligation Owner at OmniTech. Use case: Obligation Due Alerter (AIU-OTS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

## AIU-OTS-04 Commitment Evidence Checker (Recommend)

Owner: Obligation Owner (OTS-R03). Checks uploaded certificates and proofs against the commitment and expiry date.

### PR-OTS-016 Explain

```
Role: you assist the Obligation Owner at OmniTech. Use case: Commitment Evidence Checker (AIU-OTS-04). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OTS-017 Draft

```
Role: you assist the Obligation Owner at OmniTech. Use case: Commitment Evidence Checker (AIU-OTS-04). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the contractor services framework. Mark anything you are unsure of.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OTS-018 Check

```
Role: you assist the Obligation Owner at OmniTech. Use case: Commitment Evidence Checker (AIU-OTS-04). Check the draft below against availability and security commitments as tracked obligations, rate cards enforced on invoices and allocation clauses for scarce parts. List each problem with the line it affects.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OTS-019 Explain a result

```
Role: you assist the Obligation Owner at OmniTech. Use case: Commitment Evidence Checker (AIU-OTS-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OTS-020 Escalate

```
Role: you assist the Obligation Owner at OmniTech. Use case: Commitment Evidence Checker (AIU-OTS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

## AIU-OTS-05 Contract Performance Scorer (Monitor)

Owner: Supplier Performance Analyst (OTS-R08). Compares SAP delivery and quality facts with contract service levels.

### PR-OTS-021 Explain

```
Role: you assist the Supplier Performance Analyst at OmniTech. Use case: Contract Performance Scorer (AIU-OTS-05). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OTS-022 Draft

```
Role: you assist the Supplier Performance Analyst at OmniTech. Use case: Contract Performance Scorer (AIU-OTS-05). Using only the approved inputs below, draft the output for software licences and developer tool categories for the hardware supply contract. Mark anything you are unsure of.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OTS-023 Check

```
Role: you assist the Supplier Performance Analyst at OmniTech. Use case: Contract Performance Scorer (AIU-OTS-05). Check the draft below against availability and security commitments as tracked obligations, rate cards enforced on invoices and allocation clauses for scarce parts. List each problem with the line it affects.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OTS-024 Explain a result

```
Role: you assist the Supplier Performance Analyst at OmniTech. Use case: Contract Performance Scorer (AIU-OTS-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OTS-025 Escalate

```
Role: you assist the Supplier Performance Analyst at OmniTech. Use case: Contract Performance Scorer (AIU-OTS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

## AIU-OTS-06 Price Leakage Detector (Monitor)

Owner: Accounts Payable Lead (OTS-R07). Flags invoice prices above contract prices or tiers, with the clause shown.

### PR-OTS-026 Explain

```
Role: you assist the Accounts Payable Lead at OmniTech. Use case: Price Leakage Detector (AIU-OTS-06). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OTS-027 Draft

```
Role: you assist the Accounts Payable Lead at OmniTech. Use case: Price Leakage Detector (AIU-OTS-06). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the cloud services agreement. Mark anything you are unsure of.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OTS-028 Check

```
Role: you assist the Accounts Payable Lead at OmniTech. Use case: Price Leakage Detector (AIU-OTS-06). Check the draft below against availability and security commitments as tracked obligations, rate cards enforced on invoices and allocation clauses for scarce parts. List each problem with the line it affects.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OTS-029 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniTech. Use case: Price Leakage Detector (AIU-OTS-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OTS-030 Escalate

```
Role: you assist the Accounts Payable Lead at OmniTech. Use case: Price Leakage Detector (AIU-OTS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OTS-07 Rebate Threshold Watcher (Monitor)

Owner: Category Manager (OTS-R04). Tracks volume against rebate thresholds and prompts a claim.

### PR-OTS-031 Explain

```
Role: you assist the Category Manager at OmniTech. Use case: Rebate Threshold Watcher (AIU-OTS-07). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OTS-032 Draft

```
Role: you assist the Category Manager at OmniTech. Use case: Rebate Threshold Watcher (AIU-OTS-07). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the contractor services framework. Mark anything you are unsure of.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OTS-033 Check

```
Role: you assist the Category Manager at OmniTech. Use case: Rebate Threshold Watcher (AIU-OTS-07). Check the draft below against availability and security commitments as tracked obligations, rate cards enforced on invoices and allocation clauses for scarce parts. List each problem with the line it affects.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OTS-034 Explain a result

```
Role: you assist the Category Manager at OmniTech. Use case: Rebate Threshold Watcher (AIU-OTS-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OTS-035 Escalate

```
Role: you assist the Category Manager at OmniTech. Use case: Rebate Threshold Watcher (AIU-OTS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

## AIU-OTS-08 Clause Deviation Scorer (Recommend)

Owner: AI Contract Risk Steward (OTS-A02). Scores clause deviations against the approved library and lists the risk.

### PR-OTS-036 Explain

```
Role: you assist the AI Contract Risk Steward at OmniTech. Use case: Clause Deviation Scorer (AIU-OTS-08). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OTS-037 Draft

```
Role: you assist the AI Contract Risk Steward at OmniTech. Use case: Clause Deviation Scorer (AIU-OTS-08). Using only the approved inputs below, draft the output for software licences and developer tool categories for the hardware supply contract. Mark anything you are unsure of.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OTS-038 Check

```
Role: you assist the AI Contract Risk Steward at OmniTech. Use case: Clause Deviation Scorer (AIU-OTS-08). Check the draft below against availability and security commitments as tracked obligations, rate cards enforced on invoices and allocation clauses for scarce parts. List each problem with the line it affects.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OTS-039 Explain a result

```
Role: you assist the AI Contract Risk Steward at OmniTech. Use case: Clause Deviation Scorer (AIU-OTS-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OTS-040 Escalate

```
Role: you assist the AI Contract Risk Steward at OmniTech. Use case: Clause Deviation Scorer (AIU-OTS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

## AIU-OTS-09 Amendment Impact Explainer (Draft)

Owner: Contract Manager (OTS-R02). Explains in plain words what an amendment changes in prices, obligations and SAP.

### PR-OTS-041 Explain

```
Role: you assist the Contract Manager at OmniTech. Use case: Amendment Impact Explainer (AIU-OTS-09). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OTS-042 Draft

```
Role: you assist the Contract Manager at OmniTech. Use case: Amendment Impact Explainer (AIU-OTS-09). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the cloud services agreement. Mark anything you are unsure of.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OTS-043 Check

```
Role: you assist the Contract Manager at OmniTech. Use case: Amendment Impact Explainer (AIU-OTS-09). Check the draft below against availability and security commitments as tracked obligations, rate cards enforced on invoices and allocation clauses for scarce parts. List each problem with the line it affects.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OTS-044 Explain a result

```
Role: you assist the Contract Manager at OmniTech. Use case: Amendment Impact Explainer (AIU-OTS-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OTS-045 Escalate

```
Role: you assist the Contract Manager at OmniTech. Use case: Amendment Impact Explainer (AIU-OTS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

## AIU-OTS-10 Contract Question Answerer (Draft)

Owner: AI Contract Answer Reviewer (OTS-A03). Answers questions about contract terms for buyers, citing the clause.

### PR-OTS-046 Explain

```
Role: you assist the AI Contract Answer Reviewer at OmniTech. Use case: Contract Question Answerer (AIU-OTS-10). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OTS-047 Draft

```
Role: you assist the AI Contract Answer Reviewer at OmniTech. Use case: Contract Question Answerer (AIU-OTS-10). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the contractor services framework. Mark anything you are unsure of.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OTS-048 Check

```
Role: you assist the AI Contract Answer Reviewer at OmniTech. Use case: Contract Question Answerer (AIU-OTS-10). Check the draft below against availability and security commitments as tracked obligations, rate cards enforced on invoices and allocation clauses for scarce parts. List each problem with the line it affects.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OTS-049 Explain a result

```
Role: you assist the AI Contract Answer Reviewer at OmniTech. Use case: Contract Question Answerer (AIU-OTS-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OTS-050 Escalate

```
Role: you assist the AI Contract Answer Reviewer at OmniTech. Use case: Contract Question Answerer (AIU-OTS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

## AIU-OTS-11 Renewal Pack Drafter (Draft)

Owner: Supplier Relationship Manager (OTS-R01). Drafts the renewal pack from obligations, performance, risk and leakage, labelling scenario and measured figures.

### PR-OTS-051 Explain

```
Role: you assist the Supplier Relationship Manager at OmniTech. Use case: Renewal Pack Drafter (AIU-OTS-11). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OTS-052 Draft

```
Role: you assist the Supplier Relationship Manager at OmniTech. Use case: Renewal Pack Drafter (AIU-OTS-11). Using only the approved inputs below, draft the output for software licences and developer tool categories for the hardware supply contract. Mark anything you are unsure of.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OTS-053 Check

```
Role: you assist the Supplier Relationship Manager at OmniTech. Use case: Renewal Pack Drafter (AIU-OTS-11). Check the draft below against availability and security commitments as tracked obligations, rate cards enforced on invoices and allocation clauses for scarce parts. List each problem with the line it affects.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OTS-054 Explain a result

```
Role: you assist the Supplier Relationship Manager at OmniTech. Use case: Renewal Pack Drafter (AIU-OTS-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OTS-055 Escalate

```
Role: you assist the Supplier Relationship Manager at OmniTech. Use case: Renewal Pack Drafter (AIU-OTS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

## AIU-OTS-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OTS-A04). Checks whether risk scores and alerts burden small suppliers more often.

### PR-OTS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Fairness Auditor (AIU-OTS-12). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Fairness Auditor (AIU-OTS-12). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the cloud services agreement. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Fairness Auditor (AIU-OTS-12). Check the draft below against availability and security commitments as tracked obligations, rate cards enforced on invoices and allocation clauses for scarce parts. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Fairness Auditor (AIU-OTS-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Fairness Auditor (AIU-OTS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
