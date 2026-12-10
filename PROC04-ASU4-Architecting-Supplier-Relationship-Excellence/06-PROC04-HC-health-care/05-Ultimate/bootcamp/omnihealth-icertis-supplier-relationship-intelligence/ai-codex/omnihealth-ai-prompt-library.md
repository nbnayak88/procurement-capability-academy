# OmniHealth AI prompt library (PROC04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OHS-01 Relationship Segment Recommender (Recommend)

Owner: Category Manager (OHS-R04). Suggests a relationship segment for each supplier from spend, risk and contract value, with the reason.

### PR-OHS-001 Explain

```
Role: you assist the Category Manager at OmniHealth. Use case: Relationship Segment Recommender (AIU-OHS-01). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OHS-002 Draft

```
Role: you assist the Category Manager at OmniHealth. Use case: Relationship Segment Recommender (AIU-OHS-01). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the pharmaceutical supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OHS-003 Check

```
Role: you assist the Category Manager at OmniHealth. Use case: Relationship Segment Recommender (AIU-OHS-01). Check the draft below against supply-assurance and recall obligations, cold-chain evidence clauses and pricing under group purchasing terms. List each problem with the line it affects.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OHS-004 Explain a result

```
Role: you assist the Category Manager at OmniHealth. Use case: Relationship Segment Recommender (AIU-OHS-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OHS-005 Escalate

```
Role: you assist the Category Manager at OmniHealth. Use case: Relationship Segment Recommender (AIU-OHS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OHS-02 Obligation Extractor (Draft)

Owner: AI Obligation Extraction Owner (OHS-A01). Extracts obligations, dates and owners from signed contracts with the clause cited.

### PR-OHS-006 Explain

```
Role: you assist the AI Obligation Extraction Owner at OmniHealth. Use case: Obligation Extractor (AIU-OHS-02). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OHS-007 Draft

```
Role: you assist the AI Obligation Extraction Owner at OmniHealth. Use case: Obligation Extractor (AIU-OHS-02). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the implant consignment contract. Mark anything you are unsure of.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OHS-008 Check

```
Role: you assist the AI Obligation Extraction Owner at OmniHealth. Use case: Obligation Extractor (AIU-OHS-02). Check the draft below against supply-assurance and recall obligations, cold-chain evidence clauses and pricing under group purchasing terms. List each problem with the line it affects.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OHS-009 Explain a result

```
Role: you assist the AI Obligation Extraction Owner at OmniHealth. Use case: Obligation Extractor (AIU-OHS-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OHS-010 Escalate

```
Role: you assist the AI Obligation Extraction Owner at OmniHealth. Use case: Obligation Extractor (AIU-OHS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

## AIU-OHS-03 Obligation Due Alerter (Monitor)

Owner: Obligation Owner (OHS-R03). Warns owners before obligations fall due and flags missed ones.

### PR-OHS-011 Explain

```
Role: you assist the Obligation Owner at OmniHealth. Use case: Obligation Due Alerter (AIU-OHS-03). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OHS-012 Draft

```
Role: you assist the Obligation Owner at OmniHealth. Use case: Obligation Due Alerter (AIU-OHS-03). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the clinical consumables agreement. Mark anything you are unsure of.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OHS-013 Check

```
Role: you assist the Obligation Owner at OmniHealth. Use case: Obligation Due Alerter (AIU-OHS-03). Check the draft below against supply-assurance and recall obligations, cold-chain evidence clauses and pricing under group purchasing terms. List each problem with the line it affects.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OHS-014 Explain a result

```
Role: you assist the Obligation Owner at OmniHealth. Use case: Obligation Due Alerter (AIU-OHS-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OHS-015 Escalate

```
Role: you assist the Obligation Owner at OmniHealth. Use case: Obligation Due Alerter (AIU-OHS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

## AIU-OHS-04 Commitment Evidence Checker (Recommend)

Owner: Obligation Owner (OHS-R03). Checks uploaded certificates and proofs against the commitment and expiry date.

### PR-OHS-016 Explain

```
Role: you assist the Obligation Owner at OmniHealth. Use case: Commitment Evidence Checker (AIU-OHS-04). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OHS-017 Draft

```
Role: you assist the Obligation Owner at OmniHealth. Use case: Commitment Evidence Checker (AIU-OHS-04). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the pharmaceutical supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OHS-018 Check

```
Role: you assist the Obligation Owner at OmniHealth. Use case: Commitment Evidence Checker (AIU-OHS-04). Check the draft below against supply-assurance and recall obligations, cold-chain evidence clauses and pricing under group purchasing terms. List each problem with the line it affects.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OHS-019 Explain a result

```
Role: you assist the Obligation Owner at OmniHealth. Use case: Commitment Evidence Checker (AIU-OHS-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OHS-020 Escalate

```
Role: you assist the Obligation Owner at OmniHealth. Use case: Commitment Evidence Checker (AIU-OHS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

## AIU-OHS-05 Contract Performance Scorer (Monitor)

Owner: Supplier Performance Analyst (OHS-R08). Compares SAP delivery and quality facts with contract service levels.

### PR-OHS-021 Explain

```
Role: you assist the Supplier Performance Analyst at OmniHealth. Use case: Contract Performance Scorer (AIU-OHS-05). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OHS-022 Draft

```
Role: you assist the Supplier Performance Analyst at OmniHealth. Use case: Contract Performance Scorer (AIU-OHS-05). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the implant consignment contract. Mark anything you are unsure of.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OHS-023 Check

```
Role: you assist the Supplier Performance Analyst at OmniHealth. Use case: Contract Performance Scorer (AIU-OHS-05). Check the draft below against supply-assurance and recall obligations, cold-chain evidence clauses and pricing under group purchasing terms. List each problem with the line it affects.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OHS-024 Explain a result

```
Role: you assist the Supplier Performance Analyst at OmniHealth. Use case: Contract Performance Scorer (AIU-OHS-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OHS-025 Escalate

```
Role: you assist the Supplier Performance Analyst at OmniHealth. Use case: Contract Performance Scorer (AIU-OHS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

## AIU-OHS-06 Price Leakage Detector (Monitor)

Owner: Accounts Payable Lead (OHS-R07). Flags invoice prices above contract prices or tiers, with the clause shown.

### PR-OHS-026 Explain

```
Role: you assist the Accounts Payable Lead at OmniHealth. Use case: Price Leakage Detector (AIU-OHS-06). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OHS-027 Draft

```
Role: you assist the Accounts Payable Lead at OmniHealth. Use case: Price Leakage Detector (AIU-OHS-06). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the clinical consumables agreement. Mark anything you are unsure of.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OHS-028 Check

```
Role: you assist the Accounts Payable Lead at OmniHealth. Use case: Price Leakage Detector (AIU-OHS-06). Check the draft below against supply-assurance and recall obligations, cold-chain evidence clauses and pricing under group purchasing terms. List each problem with the line it affects.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OHS-029 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniHealth. Use case: Price Leakage Detector (AIU-OHS-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OHS-030 Escalate

```
Role: you assist the Accounts Payable Lead at OmniHealth. Use case: Price Leakage Detector (AIU-OHS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OHS-07 Rebate Threshold Watcher (Monitor)

Owner: Category Manager (OHS-R04). Tracks volume against rebate thresholds and prompts a claim.

### PR-OHS-031 Explain

```
Role: you assist the Category Manager at OmniHealth. Use case: Rebate Threshold Watcher (AIU-OHS-07). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OHS-032 Draft

```
Role: you assist the Category Manager at OmniHealth. Use case: Rebate Threshold Watcher (AIU-OHS-07). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the pharmaceutical supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OHS-033 Check

```
Role: you assist the Category Manager at OmniHealth. Use case: Rebate Threshold Watcher (AIU-OHS-07). Check the draft below against supply-assurance and recall obligations, cold-chain evidence clauses and pricing under group purchasing terms. List each problem with the line it affects.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OHS-034 Explain a result

```
Role: you assist the Category Manager at OmniHealth. Use case: Rebate Threshold Watcher (AIU-OHS-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OHS-035 Escalate

```
Role: you assist the Category Manager at OmniHealth. Use case: Rebate Threshold Watcher (AIU-OHS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

## AIU-OHS-08 Clause Deviation Scorer (Recommend)

Owner: AI Contract Risk Steward (OHS-A02). Scores clause deviations against the approved library and lists the risk.

### PR-OHS-036 Explain

```
Role: you assist the AI Contract Risk Steward at OmniHealth. Use case: Clause Deviation Scorer (AIU-OHS-08). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OHS-037 Draft

```
Role: you assist the AI Contract Risk Steward at OmniHealth. Use case: Clause Deviation Scorer (AIU-OHS-08). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the implant consignment contract. Mark anything you are unsure of.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OHS-038 Check

```
Role: you assist the AI Contract Risk Steward at OmniHealth. Use case: Clause Deviation Scorer (AIU-OHS-08). Check the draft below against supply-assurance and recall obligations, cold-chain evidence clauses and pricing under group purchasing terms. List each problem with the line it affects.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OHS-039 Explain a result

```
Role: you assist the AI Contract Risk Steward at OmniHealth. Use case: Clause Deviation Scorer (AIU-OHS-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OHS-040 Escalate

```
Role: you assist the AI Contract Risk Steward at OmniHealth. Use case: Clause Deviation Scorer (AIU-OHS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

## AIU-OHS-09 Amendment Impact Explainer (Draft)

Owner: Contract Manager (OHS-R02). Explains in plain words what an amendment changes in prices, obligations and SAP.

### PR-OHS-041 Explain

```
Role: you assist the Contract Manager at OmniHealth. Use case: Amendment Impact Explainer (AIU-OHS-09). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OHS-042 Draft

```
Role: you assist the Contract Manager at OmniHealth. Use case: Amendment Impact Explainer (AIU-OHS-09). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the clinical consumables agreement. Mark anything you are unsure of.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OHS-043 Check

```
Role: you assist the Contract Manager at OmniHealth. Use case: Amendment Impact Explainer (AIU-OHS-09). Check the draft below against supply-assurance and recall obligations, cold-chain evidence clauses and pricing under group purchasing terms. List each problem with the line it affects.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OHS-044 Explain a result

```
Role: you assist the Contract Manager at OmniHealth. Use case: Amendment Impact Explainer (AIU-OHS-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OHS-045 Escalate

```
Role: you assist the Contract Manager at OmniHealth. Use case: Amendment Impact Explainer (AIU-OHS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

## AIU-OHS-10 Contract Question Answerer (Draft)

Owner: AI Contract Answer Reviewer (OHS-A03). Answers questions about contract terms for buyers, citing the clause.

### PR-OHS-046 Explain

```
Role: you assist the AI Contract Answer Reviewer at OmniHealth. Use case: Contract Question Answerer (AIU-OHS-10). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OHS-047 Draft

```
Role: you assist the AI Contract Answer Reviewer at OmniHealth. Use case: Contract Question Answerer (AIU-OHS-10). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the pharmaceutical supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OHS-048 Check

```
Role: you assist the AI Contract Answer Reviewer at OmniHealth. Use case: Contract Question Answerer (AIU-OHS-10). Check the draft below against supply-assurance and recall obligations, cold-chain evidence clauses and pricing under group purchasing terms. List each problem with the line it affects.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OHS-049 Explain a result

```
Role: you assist the AI Contract Answer Reviewer at OmniHealth. Use case: Contract Question Answerer (AIU-OHS-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OHS-050 Escalate

```
Role: you assist the AI Contract Answer Reviewer at OmniHealth. Use case: Contract Question Answerer (AIU-OHS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

## AIU-OHS-11 Renewal Pack Drafter (Draft)

Owner: Supplier Relationship Manager (OHS-R01). Drafts the renewal pack from obligations, performance, risk and leakage, labelling scenario and measured figures.

### PR-OHS-051 Explain

```
Role: you assist the Supplier Relationship Manager at OmniHealth. Use case: Renewal Pack Drafter (AIU-OHS-11). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OHS-052 Draft

```
Role: you assist the Supplier Relationship Manager at OmniHealth. Use case: Renewal Pack Drafter (AIU-OHS-11). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the implant consignment contract. Mark anything you are unsure of.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OHS-053 Check

```
Role: you assist the Supplier Relationship Manager at OmniHealth. Use case: Renewal Pack Drafter (AIU-OHS-11). Check the draft below against supply-assurance and recall obligations, cold-chain evidence clauses and pricing under group purchasing terms. List each problem with the line it affects.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OHS-054 Explain a result

```
Role: you assist the Supplier Relationship Manager at OmniHealth. Use case: Renewal Pack Drafter (AIU-OHS-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OHS-055 Escalate

```
Role: you assist the Supplier Relationship Manager at OmniHealth. Use case: Renewal Pack Drafter (AIU-OHS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

## AIU-OHS-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OHS-A04). Checks whether risk scores and alerts burden small suppliers more often.

### PR-OHS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Fairness Auditor (AIU-OHS-12). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Fairness Auditor (AIU-OHS-12). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the clinical consumables agreement. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Fairness Auditor (AIU-OHS-12). Check the draft below against supply-assurance and recall obligations, cold-chain evidence clauses and pricing under group purchasing terms. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Fairness Auditor (AIU-OHS-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Fairness Auditor (AIU-OHS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
