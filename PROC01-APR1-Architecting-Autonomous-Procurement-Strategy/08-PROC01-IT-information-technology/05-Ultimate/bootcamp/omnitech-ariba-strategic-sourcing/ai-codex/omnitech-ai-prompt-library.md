# OmniTech AI prompt library (PROC01)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OTS-01 Spend Classifier (Recommend)

Owner: AI Spend Classification Owner (OTS-A01). Suggests a category for each spend line from approved rules and history, with a confidence level.

### PR-OTS-001 Explain

```
Role: you assist the AI Spend Classification Owner at OmniTech. Use case: Spend Classifier (AIU-OTS-01). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: change the spend record or budget. The spend analyst confirms low-confidence lines.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OTS-002 Draft

```
Role: you assist the AI Spend Classification Owner at OmniTech. Use case: Spend Classifier (AIU-OTS-01). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the three-year category strategy for contract engineering. Mark anything you are unsure of.
```

Guardrail: Never: change the spend record or budget. The spend analyst confirms low-confidence lines.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OTS-003 Check

```
Role: you assist the AI Spend Classification Owner at OmniTech. Use case: Spend Classifier (AIU-OTS-01). Check the draft below against security review for every new supplier, licence compliance checks and award sign-off by the technology and procurement leads. List each problem with the line it affects.
```

Guardrail: Never: change the spend record or budget. The spend analyst confirms low-confidence lines.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OTS-004 Explain a result

```
Role: you assist the AI Spend Classification Owner at OmniTech. Use case: Spend Classifier (AIU-OTS-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the spend record or budget. The spend analyst confirms low-confidence lines.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OTS-005 Escalate

```
Role: you assist the AI Spend Classification Owner at OmniTech. Use case: Spend Classifier (AIU-OTS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the spend record or budget. The spend analyst confirms low-confidence lines.

Human check: AI Spend Classification Owner reviews the output before any use.

## AIU-OTS-02 Category Strategy Drafter (Draft)

Owner: Category Manager (OTS-R02). Drafts a category strategy from the baseline, market notes and business goals, marking assumptions.

### PR-OTS-006 Explain

```
Role: you assist the Category Manager at OmniTech. Use case: Category Strategy Drafter (AIU-OTS-02). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: approve or publish a strategy. The category manager edits and owns the strategy.

Human check: Category Manager reviews the output before any use.

### PR-OTS-007 Draft

```
Role: you assist the Category Manager at OmniTech. Use case: Category Strategy Drafter (AIU-OTS-02). Using only the approved inputs below, draft the output for software licences and developer tool categories for the developer tools licence award. Mark anything you are unsure of.
```

Guardrail: Never: approve or publish a strategy. The category manager edits and owns the strategy.

Human check: Category Manager reviews the output before any use.

### PR-OTS-008 Check

```
Role: you assist the Category Manager at OmniTech. Use case: Category Strategy Drafter (AIU-OTS-02). Check the draft below against security review for every new supplier, licence compliance checks and award sign-off by the technology and procurement leads. List each problem with the line it affects.
```

Guardrail: Never: approve or publish a strategy. The category manager edits and owns the strategy.

Human check: Category Manager reviews the output before any use.

### PR-OTS-009 Explain a result

```
Role: you assist the Category Manager at OmniTech. Use case: Category Strategy Drafter (AIU-OTS-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve or publish a strategy. The category manager edits and owns the strategy.

Human check: Category Manager reviews the output before any use.

### PR-OTS-010 Escalate

```
Role: you assist the Category Manager at OmniTech. Use case: Category Strategy Drafter (AIU-OTS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve or publish a strategy. The category manager edits and owns the strategy.

Human check: Category Manager reviews the output before any use.

## AIU-OTS-03 Sourcing Request Triage (Recommend)

Owner: Strategic Sourcing Lead (OTS-R03). Suggests the sourcing approach for a request by value and risk, with the rule it applied.

### PR-OTS-011 Explain

```
Role: you assist the Strategic Sourcing Lead at OmniTech. Use case: Sourcing Request Triage (AIU-OTS-03). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: approve a sourcing plan. The sourcing lead decides the route.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OTS-012 Draft

```
Role: you assist the Strategic Sourcing Lead at OmniTech. Use case: Sourcing Request Triage (AIU-OTS-03). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the cloud capacity sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: approve a sourcing plan. The sourcing lead decides the route.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OTS-013 Check

```
Role: you assist the Strategic Sourcing Lead at OmniTech. Use case: Sourcing Request Triage (AIU-OTS-03). Check the draft below against security review for every new supplier, licence compliance checks and award sign-off by the technology and procurement leads. List each problem with the line it affects.
```

Guardrail: Never: approve a sourcing plan. The sourcing lead decides the route.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OTS-014 Explain a result

```
Role: you assist the Strategic Sourcing Lead at OmniTech. Use case: Sourcing Request Triage (AIU-OTS-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a sourcing plan. The sourcing lead decides the route.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OTS-015 Escalate

```
Role: you assist the Strategic Sourcing Lead at OmniTech. Use case: Sourcing Request Triage (AIU-OTS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a sourcing plan. The sourcing lead decides the route.

Human check: Strategic Sourcing Lead reviews the output before any use.

## AIU-OTS-04 Supplier Discovery Assistant (Recommend)

Owner: AI Supplier Discovery Reviewer (OTS-A03). Suggests qualified suppliers not yet invited, with the source of each suggestion.

### PR-OTS-016 Explain

```
Role: you assist the AI Supplier Discovery Reviewer at OmniTech. Use case: Supplier Discovery Assistant (AIU-OTS-04). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: invite a supplier. A person checks and decides each invitation.

Human check: AI Supplier Discovery Reviewer reviews the output before any use.

### PR-OTS-017 Draft

```
Role: you assist the AI Supplier Discovery Reviewer at OmniTech. Use case: Supplier Discovery Assistant (AIU-OTS-04). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the three-year category strategy for contract engineering. Mark anything you are unsure of.
```

Guardrail: Never: invite a supplier. A person checks and decides each invitation.

Human check: AI Supplier Discovery Reviewer reviews the output before any use.

### PR-OTS-018 Check

```
Role: you assist the AI Supplier Discovery Reviewer at OmniTech. Use case: Supplier Discovery Assistant (AIU-OTS-04). Check the draft below against security review for every new supplier, licence compliance checks and award sign-off by the technology and procurement leads. List each problem with the line it affects.
```

Guardrail: Never: invite a supplier. A person checks and decides each invitation.

Human check: AI Supplier Discovery Reviewer reviews the output before any use.

### PR-OTS-019 Explain a result

```
Role: you assist the AI Supplier Discovery Reviewer at OmniTech. Use case: Supplier Discovery Assistant (AIU-OTS-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: invite a supplier. A person checks and decides each invitation.

Human check: AI Supplier Discovery Reviewer reviews the output before any use.

### PR-OTS-020 Escalate

```
Role: you assist the AI Supplier Discovery Reviewer at OmniTech. Use case: Supplier Discovery Assistant (AIU-OTS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: invite a supplier. A person checks and decides each invitation.

Human check: AI Supplier Discovery Reviewer reviews the output before any use.

## AIU-OTS-05 RFx Drafter (Draft)

Owner: Strategic Sourcing Lead (OTS-R03). Drafts RFx sections from approved templates and the agreed specification.

### PR-OTS-021 Explain

```
Role: you assist the Strategic Sourcing Lead at OmniTech. Use case: RFx Drafter (AIU-OTS-05). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: publish an rfx. The business owner and sourcing lead sign off before publishing.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OTS-022 Draft

```
Role: you assist the Strategic Sourcing Lead at OmniTech. Use case: RFx Drafter (AIU-OTS-05). Using only the approved inputs below, draft the output for software licences and developer tool categories for the developer tools licence award. Mark anything you are unsure of.
```

Guardrail: Never: publish an rfx. The business owner and sourcing lead sign off before publishing.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OTS-023 Check

```
Role: you assist the Strategic Sourcing Lead at OmniTech. Use case: RFx Drafter (AIU-OTS-05). Check the draft below against security review for every new supplier, licence compliance checks and award sign-off by the technology and procurement leads. List each problem with the line it affects.
```

Guardrail: Never: publish an rfx. The business owner and sourcing lead sign off before publishing.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OTS-024 Explain a result

```
Role: you assist the Strategic Sourcing Lead at OmniTech. Use case: RFx Drafter (AIU-OTS-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish an rfx. The business owner and sourcing lead sign off before publishing.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OTS-025 Escalate

```
Role: you assist the Strategic Sourcing Lead at OmniTech. Use case: RFx Drafter (AIU-OTS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish an rfx. The business owner and sourcing lead sign off before publishing.

Human check: Strategic Sourcing Lead reviews the output before any use.

## AIU-OTS-06 Supplier Question Answer Drafter (Draft)

Owner: Strategic Sourcing Lead (OTS-R03). Drafts answers to bidder questions from the RFx and shares nothing beyond it.

### PR-OTS-026 Explain

```
Role: you assist the Strategic Sourcing Lead at OmniTech. Use case: Supplier Question Answer Drafter (AIU-OTS-06). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: send an answer to one bidder only. Answers go to all bidders after review.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OTS-027 Draft

```
Role: you assist the Strategic Sourcing Lead at OmniTech. Use case: Supplier Question Answer Drafter (AIU-OTS-06). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the cloud capacity sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: send an answer to one bidder only. Answers go to all bidders after review.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OTS-028 Check

```
Role: you assist the Strategic Sourcing Lead at OmniTech. Use case: Supplier Question Answer Drafter (AIU-OTS-06). Check the draft below against security review for every new supplier, licence compliance checks and award sign-off by the technology and procurement leads. List each problem with the line it affects.
```

Guardrail: Never: send an answer to one bidder only. Answers go to all bidders after review.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OTS-029 Explain a result

```
Role: you assist the Strategic Sourcing Lead at OmniTech. Use case: Supplier Question Answer Drafter (AIU-OTS-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send an answer to one bidder only. Answers go to all bidders after review.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OTS-030 Escalate

```
Role: you assist the Strategic Sourcing Lead at OmniTech. Use case: Supplier Question Answer Drafter (AIU-OTS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send an answer to one bidder only. Answers go to all bidders after review.

Human check: Strategic Sourcing Lead reviews the output before any use.

## AIU-OTS-07 Bid Comparison Summariser (Draft)

Owner: AI Bid Analysis Steward (OTS-A02). Summarises bids side by side, normalising units and terms, and lists gaps and exceptions.

### PR-OTS-031 Explain

```
Role: you assist the AI Bid Analysis Steward at OmniTech. Use case: Bid Comparison Summariser (AIU-OTS-07). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: score or rank bids. Scorers score; the summary is input only.

Human check: AI Bid Analysis Steward reviews the output before any use.

### PR-OTS-032 Draft

```
Role: you assist the AI Bid Analysis Steward at OmniTech. Use case: Bid Comparison Summariser (AIU-OTS-07). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the three-year category strategy for contract engineering. Mark anything you are unsure of.
```

Guardrail: Never: score or rank bids. Scorers score; the summary is input only.

Human check: AI Bid Analysis Steward reviews the output before any use.

### PR-OTS-033 Check

```
Role: you assist the AI Bid Analysis Steward at OmniTech. Use case: Bid Comparison Summariser (AIU-OTS-07). Check the draft below against security review for every new supplier, licence compliance checks and award sign-off by the technology and procurement leads. List each problem with the line it affects.
```

Guardrail: Never: score or rank bids. Scorers score; the summary is input only.

Human check: AI Bid Analysis Steward reviews the output before any use.

### PR-OTS-034 Explain a result

```
Role: you assist the AI Bid Analysis Steward at OmniTech. Use case: Bid Comparison Summariser (AIU-OTS-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: score or rank bids. Scorers score; the summary is input only.

Human check: AI Bid Analysis Steward reviews the output before any use.

### PR-OTS-035 Escalate

```
Role: you assist the AI Bid Analysis Steward at OmniTech. Use case: Bid Comparison Summariser (AIU-OTS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: score or rank bids. Scorers score; the summary is input only.

Human check: AI Bid Analysis Steward reviews the output before any use.

## AIU-OTS-08 Scoring Gap Detector (Monitor)

Owner: Technical Evaluator (OTS-R06). Flags large differences between scorers and missing comments before moderation.

### PR-OTS-036 Explain

```
Role: you assist the Technical Evaluator at OmniTech. Use case: Scoring Gap Detector (AIU-OTS-08). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: change a score. Flags only; scorers explain or adjust.

Human check: Technical Evaluator reviews the output before any use.

### PR-OTS-037 Draft

```
Role: you assist the Technical Evaluator at OmniTech. Use case: Scoring Gap Detector (AIU-OTS-08). Using only the approved inputs below, draft the output for software licences and developer tool categories for the developer tools licence award. Mark anything you are unsure of.
```

Guardrail: Never: change a score. Flags only; scorers explain or adjust.

Human check: Technical Evaluator reviews the output before any use.

### PR-OTS-038 Check

```
Role: you assist the Technical Evaluator at OmniTech. Use case: Scoring Gap Detector (AIU-OTS-08). Check the draft below against security review for every new supplier, licence compliance checks and award sign-off by the technology and procurement leads. List each problem with the line it affects.
```

Guardrail: Never: change a score. Flags only; scorers explain or adjust.

Human check: Technical Evaluator reviews the output before any use.

### PR-OTS-039 Explain a result

```
Role: you assist the Technical Evaluator at OmniTech. Use case: Scoring Gap Detector (AIU-OTS-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a score. Flags only; scorers explain or adjust.

Human check: Technical Evaluator reviews the output before any use.

### PR-OTS-040 Escalate

```
Role: you assist the Technical Evaluator at OmniTech. Use case: Scoring Gap Detector (AIU-OTS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a score. Flags only; scorers explain or adjust.

Human check: Technical Evaluator reviews the output before any use.

## AIU-OTS-09 Negotiation Brief Preparer (Draft)

Owner: Category Manager (OTS-R02). Prepares a negotiation brief with targets, walk-away points and bidder positions from the evaluation.

### PR-OTS-041 Explain

```
Role: you assist the Category Manager at OmniTech. Use case: Negotiation Brief Preparer (AIU-OTS-09). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: make an offer to a bidder. The negotiator decides every offer.

Human check: Category Manager reviews the output before any use.

### PR-OTS-042 Draft

```
Role: you assist the Category Manager at OmniTech. Use case: Negotiation Brief Preparer (AIU-OTS-09). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the cloud capacity sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: make an offer to a bidder. The negotiator decides every offer.

Human check: Category Manager reviews the output before any use.

### PR-OTS-043 Check

```
Role: you assist the Category Manager at OmniTech. Use case: Negotiation Brief Preparer (AIU-OTS-09). Check the draft below against security review for every new supplier, licence compliance checks and award sign-off by the technology and procurement leads. List each problem with the line it affects.
```

Guardrail: Never: make an offer to a bidder. The negotiator decides every offer.

Human check: Category Manager reviews the output before any use.

### PR-OTS-044 Explain a result

```
Role: you assist the Category Manager at OmniTech. Use case: Negotiation Brief Preparer (AIU-OTS-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: make an offer to a bidder. The negotiator decides every offer.

Human check: Category Manager reviews the output before any use.

### PR-OTS-045 Escalate

```
Role: you assist the Category Manager at OmniTech. Use case: Negotiation Brief Preparer (AIU-OTS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: make an offer to a bidder. The negotiator decides every offer.

Human check: Category Manager reviews the output before any use.

## AIU-OTS-10 Award Recommendation Drafter (Draft)

Owner: Strategic Sourcing Lead (OTS-R03). Drafts the award recommendation with scores, total cost, risks and the reason for the choice.

### PR-OTS-046 Explain

```
Role: you assist the Strategic Sourcing Lead at OmniTech. Use case: Award Recommendation Drafter (AIU-OTS-10). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: approve an award. The sourcing committee approves.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OTS-047 Draft

```
Role: you assist the Strategic Sourcing Lead at OmniTech. Use case: Award Recommendation Drafter (AIU-OTS-10). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the three-year category strategy for contract engineering. Mark anything you are unsure of.
```

Guardrail: Never: approve an award. The sourcing committee approves.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OTS-048 Check

```
Role: you assist the Strategic Sourcing Lead at OmniTech. Use case: Award Recommendation Drafter (AIU-OTS-10). Check the draft below against security review for every new supplier, licence compliance checks and award sign-off by the technology and procurement leads. List each problem with the line it affects.
```

Guardrail: Never: approve an award. The sourcing committee approves.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OTS-049 Explain a result

```
Role: you assist the Strategic Sourcing Lead at OmniTech. Use case: Award Recommendation Drafter (AIU-OTS-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an award. The sourcing committee approves.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OTS-050 Escalate

```
Role: you assist the Strategic Sourcing Lead at OmniTech. Use case: Award Recommendation Drafter (AIU-OTS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an award. The sourcing committee approves.

Human check: Strategic Sourcing Lead reviews the output before any use.

## AIU-OTS-11 Savings and Leakage Narrator (Draft)

Owner: Spend Analyst (OTS-R04). Drafts a short reading of savings and leakage, labelling scenario and measured figures.

### PR-OTS-051 Explain

```
Role: you assist the Spend Analyst at OmniTech. Use case: Savings and Leakage Narrator (AIU-OTS-11). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Spend Analyst reviews the output before any use.

### PR-OTS-052 Draft

```
Role: you assist the Spend Analyst at OmniTech. Use case: Savings and Leakage Narrator (AIU-OTS-11). Using only the approved inputs below, draft the output for software licences and developer tool categories for the developer tools licence award. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Spend Analyst reviews the output before any use.

### PR-OTS-053 Check

```
Role: you assist the Spend Analyst at OmniTech. Use case: Savings and Leakage Narrator (AIU-OTS-11). Check the draft below against security review for every new supplier, licence compliance checks and award sign-off by the technology and procurement leads. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Spend Analyst reviews the output before any use.

### PR-OTS-054 Explain a result

```
Role: you assist the Spend Analyst at OmniTech. Use case: Savings and Leakage Narrator (AIU-OTS-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Spend Analyst reviews the output before any use.

### PR-OTS-055 Escalate

```
Role: you assist the Spend Analyst at OmniTech. Use case: Savings and Leakage Narrator (AIU-OTS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Spend Analyst reviews the output before any use.

## AIU-OTS-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OTS-A04). Checks whether automated suggestions keep favouring incumbent or large suppliers and reports the pattern.

### PR-OTS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Fairness Auditor (AIU-OTS-12). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: change a rule or an invitation list. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Fairness Auditor (AIU-OTS-12). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the cloud capacity sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: change a rule or an invitation list. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Fairness Auditor (AIU-OTS-12). Check the draft below against security review for every new supplier, licence compliance checks and award sign-off by the technology and procurement leads. List each problem with the line it affects.
```

Guardrail: Never: change a rule or an invitation list. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Fairness Auditor (AIU-OTS-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule or an invitation list. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Fairness Auditor (AIU-OTS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule or an invitation list. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
