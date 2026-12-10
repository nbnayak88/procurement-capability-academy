# OmniCapital AI prompt library (PROC08)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCF-01 Supplier Name Normaliser (Recommend)

Owner: Procurement Data Steward (OCF-R05). Suggests parent and site matches for supplier names with confidence.

### PR-OCF-001 Explain

```
Role: you assist the Procurement Data Steward at OmniCapital. Use case: Supplier Name Normaliser (AIU-OCF-01). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OCF-002 Draft

```
Role: you assist the Procurement Data Steward at OmniCapital. Use case: Supplier Name Normaliser (AIU-OCF-01). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the facilities spend. Mark anything you are unsure of.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OCF-003 Check

```
Role: you assist the Procurement Data Steward at OmniCapital. Use case: Supplier Name Normaliser (AIU-OCF-01). Check the draft below against cost centre allocation, statement-of-work tracking and regulator-ready reporting. List each problem with the line it affects.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OCF-004 Explain a result

```
Role: you assist the Procurement Data Steward at OmniCapital. Use case: Supplier Name Normaliser (AIU-OCF-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OCF-005 Escalate

```
Role: you assist the Procurement Data Steward at OmniCapital. Use case: Supplier Name Normaliser (AIU-OCF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

## AIU-OCF-02 Spend Line Classifier (Recommend)

Owner: AI Spend Classification Owner (OCF-A01). Classifies spend lines to the category tree with confidence for each line.

### PR-OCF-006 Explain

```
Role: you assist the AI Spend Classification Owner at OmniCapital. Use case: Spend Line Classifier (AIU-OCF-02). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OCF-007 Draft

```
Role: you assist the AI Spend Classification Owner at OmniCapital. Use case: Spend Line Classifier (AIU-OCF-02). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the professional services spend. Mark anything you are unsure of.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OCF-008 Check

```
Role: you assist the AI Spend Classification Owner at OmniCapital. Use case: Spend Line Classifier (AIU-OCF-02). Check the draft below against cost centre allocation, statement-of-work tracking and regulator-ready reporting. List each problem with the line it affects.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OCF-009 Explain a result

```
Role: you assist the AI Spend Classification Owner at OmniCapital. Use case: Spend Line Classifier (AIU-OCF-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OCF-010 Escalate

```
Role: you assist the AI Spend Classification Owner at OmniCapital. Use case: Spend Line Classifier (AIU-OCF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

## AIU-OCF-03 Duplicate Spend Detector (Monitor)

Owner: Data Engineer (OCF-R08). Flags spend lines that appear in more than one source.

### PR-OCF-011 Explain

```
Role: you assist the Data Engineer at OmniCapital. Use case: Duplicate Spend Detector (AIU-OCF-03). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OCF-012 Draft

```
Role: you assist the Data Engineer at OmniCapital. Use case: Duplicate Spend Detector (AIU-OCF-03). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the technology spend. Mark anything you are unsure of.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OCF-013 Check

```
Role: you assist the Data Engineer at OmniCapital. Use case: Duplicate Spend Detector (AIU-OCF-03). Check the draft below against cost centre allocation, statement-of-work tracking and regulator-ready reporting. List each problem with the line it affects.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OCF-014 Explain a result

```
Role: you assist the Data Engineer at OmniCapital. Use case: Duplicate Spend Detector (AIU-OCF-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OCF-015 Escalate

```
Role: you assist the Data Engineer at OmniCapital. Use case: Duplicate Spend Detector (AIU-OCF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

## AIU-OCF-04 Consolidation Opportunity Finder (Recommend)

Owner: AI Opportunity Finder Steward (OCF-A02). Finds categories with many suppliers for the same need and estimates value with assumptions.

### PR-OCF-016 Explain

```
Role: you assist the AI Opportunity Finder Steward at OmniCapital. Use case: Consolidation Opportunity Finder (AIU-OCF-04). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OCF-017 Draft

```
Role: you assist the AI Opportunity Finder Steward at OmniCapital. Use case: Consolidation Opportunity Finder (AIU-OCF-04). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the facilities spend. Mark anything you are unsure of.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OCF-018 Check

```
Role: you assist the AI Opportunity Finder Steward at OmniCapital. Use case: Consolidation Opportunity Finder (AIU-OCF-04). Check the draft below against cost centre allocation, statement-of-work tracking and regulator-ready reporting. List each problem with the line it affects.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OCF-019 Explain a result

```
Role: you assist the AI Opportunity Finder Steward at OmniCapital. Use case: Consolidation Opportunity Finder (AIU-OCF-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OCF-020 Escalate

```
Role: you assist the AI Opportunity Finder Steward at OmniCapital. Use case: Consolidation Opportunity Finder (AIU-OCF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

## AIU-OCF-05 Price Variance Finder (Recommend)

Owner: Category Manager (OCF-R02). Finds the same item bought at different prices across units.

### PR-OCF-021 Explain

```
Role: you assist the Category Manager at OmniCapital. Use case: Price Variance Finder (AIU-OCF-05). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OCF-022 Draft

```
Role: you assist the Category Manager at OmniCapital. Use case: Price Variance Finder (AIU-OCF-05). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the professional services spend. Mark anything you are unsure of.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OCF-023 Check

```
Role: you assist the Category Manager at OmniCapital. Use case: Price Variance Finder (AIU-OCF-05). Check the draft below against cost centre allocation, statement-of-work tracking and regulator-ready reporting. List each problem with the line it affects.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OCF-024 Explain a result

```
Role: you assist the Category Manager at OmniCapital. Use case: Price Variance Finder (AIU-OCF-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OCF-025 Escalate

```
Role: you assist the Category Manager at OmniCapital. Use case: Price Variance Finder (AIU-OCF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OCF-06 Savings Validator Assistant (Draft)

Owner: Finance Business Partner (OCF-R03). Drafts a savings validation from actual prices against the agreed baseline.

### PR-OCF-026 Explain

```
Role: you assist the Finance Business Partner at OmniCapital. Use case: Savings Validator Assistant (AIU-OCF-06). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OCF-027 Draft

```
Role: you assist the Finance Business Partner at OmniCapital. Use case: Savings Validator Assistant (AIU-OCF-06). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the technology spend. Mark anything you are unsure of.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OCF-028 Check

```
Role: you assist the Finance Business Partner at OmniCapital. Use case: Savings Validator Assistant (AIU-OCF-06). Check the draft below against cost centre allocation, statement-of-work tracking and regulator-ready reporting. List each problem with the line it affects.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OCF-029 Explain a result

```
Role: you assist the Finance Business Partner at OmniCapital. Use case: Savings Validator Assistant (AIU-OCF-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OCF-030 Escalate

```
Role: you assist the Finance Business Partner at OmniCapital. Use case: Savings Validator Assistant (AIU-OCF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

## AIU-OCF-07 Contract Leakage Detector (Monitor)

Owner: Contract Manager (OCF-R06). Flags invoices above contract price with the difference and supplier.

### PR-OCF-031 Explain

```
Role: you assist the Contract Manager at OmniCapital. Use case: Contract Leakage Detector (AIU-OCF-07). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OCF-032 Draft

```
Role: you assist the Contract Manager at OmniCapital. Use case: Contract Leakage Detector (AIU-OCF-07). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the facilities spend. Mark anything you are unsure of.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OCF-033 Check

```
Role: you assist the Contract Manager at OmniCapital. Use case: Contract Leakage Detector (AIU-OCF-07). Check the draft below against cost centre allocation, statement-of-work tracking and regulator-ready reporting. List each problem with the line it affects.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OCF-034 Explain a result

```
Role: you assist the Contract Manager at OmniCapital. Use case: Contract Leakage Detector (AIU-OCF-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OCF-035 Escalate

```
Role: you assist the Contract Manager at OmniCapital. Use case: Contract Leakage Detector (AIU-OCF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

## AIU-OCF-08 Tail Spend Grouper (Recommend)

Owner: Spend Analytics Lead (OCF-R01). Groups tail spend and suggests the channel to manage it.

### PR-OCF-036 Explain

```
Role: you assist the Spend Analytics Lead at OmniCapital. Use case: Tail Spend Grouper (AIU-OCF-08). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OCF-037 Draft

```
Role: you assist the Spend Analytics Lead at OmniCapital. Use case: Tail Spend Grouper (AIU-OCF-08). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the professional services spend. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OCF-038 Check

```
Role: you assist the Spend Analytics Lead at OmniCapital. Use case: Tail Spend Grouper (AIU-OCF-08). Check the draft below against cost centre allocation, statement-of-work tracking and regulator-ready reporting. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OCF-039 Explain a result

```
Role: you assist the Spend Analytics Lead at OmniCapital. Use case: Tail Spend Grouper (AIU-OCF-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OCF-040 Escalate

```
Role: you assist the Spend Analytics Lead at OmniCapital. Use case: Tail Spend Grouper (AIU-OCF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

## AIU-OCF-09 Budget Overrun Alerter (Monitor)

Owner: Budget Owner (OCF-R04). Alerts when committed plus actual spend nears the budget.

### PR-OCF-041 Explain

```
Role: you assist the Budget Owner at OmniCapital. Use case: Budget Overrun Alerter (AIU-OCF-09). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OCF-042 Draft

```
Role: you assist the Budget Owner at OmniCapital. Use case: Budget Overrun Alerter (AIU-OCF-09). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the technology spend. Mark anything you are unsure of.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OCF-043 Check

```
Role: you assist the Budget Owner at OmniCapital. Use case: Budget Overrun Alerter (AIU-OCF-09). Check the draft below against cost centre allocation, statement-of-work tracking and regulator-ready reporting. List each problem with the line it affects.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OCF-044 Explain a result

```
Role: you assist the Budget Owner at OmniCapital. Use case: Budget Overrun Alerter (AIU-OCF-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OCF-045 Escalate

```
Role: you assist the Budget Owner at OmniCapital. Use case: Budget Overrun Alerter (AIU-OCF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

## AIU-OCF-10 Spend Story Drafter (Draft)

Owner: AI Spend Narrative Reviewer (OCF-A03). Drafts the spend story for leaders, labelling scenario and measured figures.

### PR-OCF-046 Explain

```
Role: you assist the AI Spend Narrative Reviewer at OmniCapital. Use case: Spend Story Drafter (AIU-OCF-10). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OCF-047 Draft

```
Role: you assist the AI Spend Narrative Reviewer at OmniCapital. Use case: Spend Story Drafter (AIU-OCF-10). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the facilities spend. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OCF-048 Check

```
Role: you assist the AI Spend Narrative Reviewer at OmniCapital. Use case: Spend Story Drafter (AIU-OCF-10). Check the draft below against cost centre allocation, statement-of-work tracking and regulator-ready reporting. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OCF-049 Explain a result

```
Role: you assist the AI Spend Narrative Reviewer at OmniCapital. Use case: Spend Story Drafter (AIU-OCF-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OCF-050 Escalate

```
Role: you assist the AI Spend Narrative Reviewer at OmniCapital. Use case: Spend Story Drafter (AIU-OCF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

## AIU-OCF-11 Price Data Access Checker (Monitor)

Owner: Data Protection Officer (OCF-R11). Lists users with access to supplier prices outside their role.

### PR-OCF-051 Explain

```
Role: you assist the Data Protection Officer at OmniCapital. Use case: Price Data Access Checker (AIU-OCF-11). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OCF-052 Draft

```
Role: you assist the Data Protection Officer at OmniCapital. Use case: Price Data Access Checker (AIU-OCF-11). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the professional services spend. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OCF-053 Check

```
Role: you assist the Data Protection Officer at OmniCapital. Use case: Price Data Access Checker (AIU-OCF-11). Check the draft below against cost centre allocation, statement-of-work tracking and regulator-ready reporting. List each problem with the line it affects.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OCF-054 Explain a result

```
Role: you assist the Data Protection Officer at OmniCapital. Use case: Price Data Access Checker (AIU-OCF-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OCF-055 Escalate

```
Role: you assist the Data Protection Officer at OmniCapital. Use case: Price Data Access Checker (AIU-OCF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

## AIU-OCF-12 Supplier Targeting Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCF-A04). Checks whether consolidation suggestions fall unfairly on small or diverse suppliers.

### PR-OCF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Targeting Fairness Auditor (AIU-OCF-12). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Targeting Fairness Auditor (AIU-OCF-12). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the technology spend. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Targeting Fairness Auditor (AIU-OCF-12). Check the draft below against cost centre allocation, statement-of-work tracking and regulator-ready reporting. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Targeting Fairness Auditor (AIU-OCF-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Targeting Fairness Auditor (AIU-OCF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
