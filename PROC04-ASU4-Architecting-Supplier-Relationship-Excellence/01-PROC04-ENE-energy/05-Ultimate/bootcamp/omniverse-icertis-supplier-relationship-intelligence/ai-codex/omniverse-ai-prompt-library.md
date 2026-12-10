# OmniVerse AI prompt library (PROC04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVE-01 Relationship Segment Recommender (Recommend)

Owner: Category Manager (OVE-R04). Suggests a relationship segment for each supplier from spend, risk and contract value, with the reason.

### PR-OVE-001 Explain

```
Role: you assist the Category Manager at OmniVerse. Use case: Relationship Segment Recommender (AIU-OVE-01). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-002 Draft

```
Role: you assist the Category Manager at OmniVerse. Use case: Relationship Segment Recommender (AIU-OVE-01). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the offshore logistics agreement. Mark anything you are unsure of.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-003 Check

```
Role: you assist the Category Manager at OmniVerse. Use case: Relationship Segment Recommender (AIU-OVE-01). Check the draft below against sanctions and safety clauses in every contract, joint-venture audit rights and service credits only where the contract allows. List each problem with the line it affects.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-004 Explain a result

```
Role: you assist the Category Manager at OmniVerse. Use case: Relationship Segment Recommender (AIU-OVE-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-005 Escalate

```
Role: you assist the Category Manager at OmniVerse. Use case: Relationship Segment Recommender (AIU-OVE-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OVE-02 Obligation Extractor (Draft)

Owner: AI Obligation Extraction Owner (OVE-A01). Extracts obligations, dates and owners from signed contracts with the clause cited.

### PR-OVE-006 Explain

```
Role: you assist the AI Obligation Extraction Owner at OmniVerse. Use case: Obligation Extractor (AIU-OVE-02). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OVE-007 Draft

```
Role: you assist the AI Obligation Extraction Owner at OmniVerse. Use case: Obligation Extractor (AIU-OVE-02). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the turnaround maintenance contract. Mark anything you are unsure of.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OVE-008 Check

```
Role: you assist the AI Obligation Extraction Owner at OmniVerse. Use case: Obligation Extractor (AIU-OVE-02). Check the draft below against sanctions and safety clauses in every contract, joint-venture audit rights and service credits only where the contract allows. List each problem with the line it affects.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OVE-009 Explain a result

```
Role: you assist the AI Obligation Extraction Owner at OmniVerse. Use case: Obligation Extractor (AIU-OVE-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OVE-010 Escalate

```
Role: you assist the AI Obligation Extraction Owner at OmniVerse. Use case: Obligation Extractor (AIU-OVE-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

## AIU-OVE-03 Obligation Due Alerter (Monitor)

Owner: Obligation Owner (OVE-R03). Warns owners before obligations fall due and flags missed ones.

### PR-OVE-011 Explain

```
Role: you assist the Obligation Owner at OmniVerse. Use case: Obligation Due Alerter (AIU-OVE-03). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OVE-012 Draft

```
Role: you assist the Obligation Owner at OmniVerse. Use case: Obligation Due Alerter (AIU-OVE-03). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the oilfield services master agreement. Mark anything you are unsure of.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OVE-013 Check

```
Role: you assist the Obligation Owner at OmniVerse. Use case: Obligation Due Alerter (AIU-OVE-03). Check the draft below against sanctions and safety clauses in every contract, joint-venture audit rights and service credits only where the contract allows. List each problem with the line it affects.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OVE-014 Explain a result

```
Role: you assist the Obligation Owner at OmniVerse. Use case: Obligation Due Alerter (AIU-OVE-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OVE-015 Escalate

```
Role: you assist the Obligation Owner at OmniVerse. Use case: Obligation Due Alerter (AIU-OVE-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

## AIU-OVE-04 Commitment Evidence Checker (Recommend)

Owner: Obligation Owner (OVE-R03). Checks uploaded certificates and proofs against the commitment and expiry date.

### PR-OVE-016 Explain

```
Role: you assist the Obligation Owner at OmniVerse. Use case: Commitment Evidence Checker (AIU-OVE-04). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OVE-017 Draft

```
Role: you assist the Obligation Owner at OmniVerse. Use case: Commitment Evidence Checker (AIU-OVE-04). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the offshore logistics agreement. Mark anything you are unsure of.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OVE-018 Check

```
Role: you assist the Obligation Owner at OmniVerse. Use case: Commitment Evidence Checker (AIU-OVE-04). Check the draft below against sanctions and safety clauses in every contract, joint-venture audit rights and service credits only where the contract allows. List each problem with the line it affects.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OVE-019 Explain a result

```
Role: you assist the Obligation Owner at OmniVerse. Use case: Commitment Evidence Checker (AIU-OVE-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OVE-020 Escalate

```
Role: you assist the Obligation Owner at OmniVerse. Use case: Commitment Evidence Checker (AIU-OVE-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

## AIU-OVE-05 Contract Performance Scorer (Monitor)

Owner: Supplier Performance Analyst (OVE-R08). Compares SAP delivery and quality facts with contract service levels.

### PR-OVE-021 Explain

```
Role: you assist the Supplier Performance Analyst at OmniVerse. Use case: Contract Performance Scorer (AIU-OVE-05). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OVE-022 Draft

```
Role: you assist the Supplier Performance Analyst at OmniVerse. Use case: Contract Performance Scorer (AIU-OVE-05). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the turnaround maintenance contract. Mark anything you are unsure of.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OVE-023 Check

```
Role: you assist the Supplier Performance Analyst at OmniVerse. Use case: Contract Performance Scorer (AIU-OVE-05). Check the draft below against sanctions and safety clauses in every contract, joint-venture audit rights and service credits only where the contract allows. List each problem with the line it affects.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OVE-024 Explain a result

```
Role: you assist the Supplier Performance Analyst at OmniVerse. Use case: Contract Performance Scorer (AIU-OVE-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OVE-025 Escalate

```
Role: you assist the Supplier Performance Analyst at OmniVerse. Use case: Contract Performance Scorer (AIU-OVE-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

## AIU-OVE-06 Price Leakage Detector (Monitor)

Owner: Accounts Payable Lead (OVE-R07). Flags invoice prices above contract prices or tiers, with the clause shown.

### PR-OVE-026 Explain

```
Role: you assist the Accounts Payable Lead at OmniVerse. Use case: Price Leakage Detector (AIU-OVE-06). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OVE-027 Draft

```
Role: you assist the Accounts Payable Lead at OmniVerse. Use case: Price Leakage Detector (AIU-OVE-06). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the oilfield services master agreement. Mark anything you are unsure of.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OVE-028 Check

```
Role: you assist the Accounts Payable Lead at OmniVerse. Use case: Price Leakage Detector (AIU-OVE-06). Check the draft below against sanctions and safety clauses in every contract, joint-venture audit rights and service credits only where the contract allows. List each problem with the line it affects.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OVE-029 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniVerse. Use case: Price Leakage Detector (AIU-OVE-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OVE-030 Escalate

```
Role: you assist the Accounts Payable Lead at OmniVerse. Use case: Price Leakage Detector (AIU-OVE-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OVE-07 Rebate Threshold Watcher (Monitor)

Owner: Category Manager (OVE-R04). Tracks volume against rebate thresholds and prompts a claim.

### PR-OVE-031 Explain

```
Role: you assist the Category Manager at OmniVerse. Use case: Rebate Threshold Watcher (AIU-OVE-07). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OVE-032 Draft

```
Role: you assist the Category Manager at OmniVerse. Use case: Rebate Threshold Watcher (AIU-OVE-07). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the offshore logistics agreement. Mark anything you are unsure of.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OVE-033 Check

```
Role: you assist the Category Manager at OmniVerse. Use case: Rebate Threshold Watcher (AIU-OVE-07). Check the draft below against sanctions and safety clauses in every contract, joint-venture audit rights and service credits only where the contract allows. List each problem with the line it affects.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OVE-034 Explain a result

```
Role: you assist the Category Manager at OmniVerse. Use case: Rebate Threshold Watcher (AIU-OVE-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OVE-035 Escalate

```
Role: you assist the Category Manager at OmniVerse. Use case: Rebate Threshold Watcher (AIU-OVE-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

## AIU-OVE-08 Clause Deviation Scorer (Recommend)

Owner: AI Contract Risk Steward (OVE-A02). Scores clause deviations against the approved library and lists the risk.

### PR-OVE-036 Explain

```
Role: you assist the AI Contract Risk Steward at OmniVerse. Use case: Clause Deviation Scorer (AIU-OVE-08). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OVE-037 Draft

```
Role: you assist the AI Contract Risk Steward at OmniVerse. Use case: Clause Deviation Scorer (AIU-OVE-08). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the turnaround maintenance contract. Mark anything you are unsure of.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OVE-038 Check

```
Role: you assist the AI Contract Risk Steward at OmniVerse. Use case: Clause Deviation Scorer (AIU-OVE-08). Check the draft below against sanctions and safety clauses in every contract, joint-venture audit rights and service credits only where the contract allows. List each problem with the line it affects.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OVE-039 Explain a result

```
Role: you assist the AI Contract Risk Steward at OmniVerse. Use case: Clause Deviation Scorer (AIU-OVE-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OVE-040 Escalate

```
Role: you assist the AI Contract Risk Steward at OmniVerse. Use case: Clause Deviation Scorer (AIU-OVE-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

## AIU-OVE-09 Amendment Impact Explainer (Draft)

Owner: Contract Manager (OVE-R02). Explains in plain words what an amendment changes in prices, obligations and SAP.

### PR-OVE-041 Explain

```
Role: you assist the Contract Manager at OmniVerse. Use case: Amendment Impact Explainer (AIU-OVE-09). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OVE-042 Draft

```
Role: you assist the Contract Manager at OmniVerse. Use case: Amendment Impact Explainer (AIU-OVE-09). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the oilfield services master agreement. Mark anything you are unsure of.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OVE-043 Check

```
Role: you assist the Contract Manager at OmniVerse. Use case: Amendment Impact Explainer (AIU-OVE-09). Check the draft below against sanctions and safety clauses in every contract, joint-venture audit rights and service credits only where the contract allows. List each problem with the line it affects.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OVE-044 Explain a result

```
Role: you assist the Contract Manager at OmniVerse. Use case: Amendment Impact Explainer (AIU-OVE-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OVE-045 Escalate

```
Role: you assist the Contract Manager at OmniVerse. Use case: Amendment Impact Explainer (AIU-OVE-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

## AIU-OVE-10 Contract Question Answerer (Draft)

Owner: AI Contract Answer Reviewer (OVE-A03). Answers questions about contract terms for buyers, citing the clause.

### PR-OVE-046 Explain

```
Role: you assist the AI Contract Answer Reviewer at OmniVerse. Use case: Contract Question Answerer (AIU-OVE-10). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OVE-047 Draft

```
Role: you assist the AI Contract Answer Reviewer at OmniVerse. Use case: Contract Question Answerer (AIU-OVE-10). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the offshore logistics agreement. Mark anything you are unsure of.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OVE-048 Check

```
Role: you assist the AI Contract Answer Reviewer at OmniVerse. Use case: Contract Question Answerer (AIU-OVE-10). Check the draft below against sanctions and safety clauses in every contract, joint-venture audit rights and service credits only where the contract allows. List each problem with the line it affects.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OVE-049 Explain a result

```
Role: you assist the AI Contract Answer Reviewer at OmniVerse. Use case: Contract Question Answerer (AIU-OVE-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OVE-050 Escalate

```
Role: you assist the AI Contract Answer Reviewer at OmniVerse. Use case: Contract Question Answerer (AIU-OVE-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

## AIU-OVE-11 Renewal Pack Drafter (Draft)

Owner: Supplier Relationship Manager (OVE-R01). Drafts the renewal pack from obligations, performance, risk and leakage, labelling scenario and measured figures.

### PR-OVE-051 Explain

```
Role: you assist the Supplier Relationship Manager at OmniVerse. Use case: Renewal Pack Drafter (AIU-OVE-11). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OVE-052 Draft

```
Role: you assist the Supplier Relationship Manager at OmniVerse. Use case: Renewal Pack Drafter (AIU-OVE-11). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the turnaround maintenance contract. Mark anything you are unsure of.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OVE-053 Check

```
Role: you assist the Supplier Relationship Manager at OmniVerse. Use case: Renewal Pack Drafter (AIU-OVE-11). Check the draft below against sanctions and safety clauses in every contract, joint-venture audit rights and service credits only where the contract allows. List each problem with the line it affects.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OVE-054 Explain a result

```
Role: you assist the Supplier Relationship Manager at OmniVerse. Use case: Renewal Pack Drafter (AIU-OVE-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OVE-055 Escalate

```
Role: you assist the Supplier Relationship Manager at OmniVerse. Use case: Renewal Pack Drafter (AIU-OVE-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

## AIU-OVE-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVE-A04). Checks whether risk scores and alerts burden small suppliers more often.

### PR-OVE-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Fairness Auditor (AIU-OVE-12). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Fairness Auditor (AIU-OVE-12). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the oilfield services master agreement. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Fairness Auditor (AIU-OVE-12). Check the draft below against sanctions and safety clauses in every contract, joint-venture audit rights and service credits only where the contract allows. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Fairness Auditor (AIU-OVE-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Fairness Auditor (AIU-OVE-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
