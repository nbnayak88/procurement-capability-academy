# OmniVerse AI prompt library (PROC08)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVE-01 Supplier Name Normaliser (Recommend)

Owner: Procurement Data Steward (OVE-R05). Suggests parent and site matches for supplier names with confidence.

### PR-OVE-001 Explain

```
Role: you assist the Procurement Data Steward at OmniVerse. Use case: Supplier Name Normaliser (AIU-OVE-01). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OVE-002 Draft

```
Role: you assist the Procurement Data Steward at OmniVerse. Use case: Supplier Name Normaliser (AIU-OVE-01). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the logistics spend. Mark anything you are unsure of.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OVE-003 Check

```
Role: you assist the Procurement Data Steward at OmniVerse. Use case: Supplier Name Normaliser (AIU-OVE-01). Check the draft below against joint-venture cost allocation, savings validated by finance and sanctions-screened supplier data. List each problem with the line it affects.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OVE-004 Explain a result

```
Role: you assist the Procurement Data Steward at OmniVerse. Use case: Supplier Name Normaliser (AIU-OVE-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OVE-005 Escalate

```
Role: you assist the Procurement Data Steward at OmniVerse. Use case: Supplier Name Normaliser (AIU-OVE-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

## AIU-OVE-02 Spend Line Classifier (Recommend)

Owner: AI Spend Classification Owner (OVE-A01). Classifies spend lines to the category tree with confidence for each line.

### PR-OVE-006 Explain

```
Role: you assist the AI Spend Classification Owner at OmniVerse. Use case: Spend Line Classifier (AIU-OVE-02). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OVE-007 Draft

```
Role: you assist the AI Spend Classification Owner at OmniVerse. Use case: Spend Line Classifier (AIU-OVE-02). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the maintenance spend. Mark anything you are unsure of.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OVE-008 Check

```
Role: you assist the AI Spend Classification Owner at OmniVerse. Use case: Spend Line Classifier (AIU-OVE-02). Check the draft below against joint-venture cost allocation, savings validated by finance and sanctions-screened supplier data. List each problem with the line it affects.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OVE-009 Explain a result

```
Role: you assist the AI Spend Classification Owner at OmniVerse. Use case: Spend Line Classifier (AIU-OVE-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OVE-010 Escalate

```
Role: you assist the AI Spend Classification Owner at OmniVerse. Use case: Spend Line Classifier (AIU-OVE-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

## AIU-OVE-03 Duplicate Spend Detector (Monitor)

Owner: Data Engineer (OVE-R08). Flags spend lines that appear in more than one source.

### PR-OVE-011 Explain

```
Role: you assist the Data Engineer at OmniVerse. Use case: Duplicate Spend Detector (AIU-OVE-03). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OVE-012 Draft

```
Role: you assist the Data Engineer at OmniVerse. Use case: Duplicate Spend Detector (AIU-OVE-03). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the oilfield services spend. Mark anything you are unsure of.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OVE-013 Check

```
Role: you assist the Data Engineer at OmniVerse. Use case: Duplicate Spend Detector (AIU-OVE-03). Check the draft below against joint-venture cost allocation, savings validated by finance and sanctions-screened supplier data. List each problem with the line it affects.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OVE-014 Explain a result

```
Role: you assist the Data Engineer at OmniVerse. Use case: Duplicate Spend Detector (AIU-OVE-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OVE-015 Escalate

```
Role: you assist the Data Engineer at OmniVerse. Use case: Duplicate Spend Detector (AIU-OVE-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

## AIU-OVE-04 Consolidation Opportunity Finder (Recommend)

Owner: AI Opportunity Finder Steward (OVE-A02). Finds categories with many suppliers for the same need and estimates value with assumptions.

### PR-OVE-016 Explain

```
Role: you assist the AI Opportunity Finder Steward at OmniVerse. Use case: Consolidation Opportunity Finder (AIU-OVE-04). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OVE-017 Draft

```
Role: you assist the AI Opportunity Finder Steward at OmniVerse. Use case: Consolidation Opportunity Finder (AIU-OVE-04). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the logistics spend. Mark anything you are unsure of.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OVE-018 Check

```
Role: you assist the AI Opportunity Finder Steward at OmniVerse. Use case: Consolidation Opportunity Finder (AIU-OVE-04). Check the draft below against joint-venture cost allocation, savings validated by finance and sanctions-screened supplier data. List each problem with the line it affects.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OVE-019 Explain a result

```
Role: you assist the AI Opportunity Finder Steward at OmniVerse. Use case: Consolidation Opportunity Finder (AIU-OVE-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OVE-020 Escalate

```
Role: you assist the AI Opportunity Finder Steward at OmniVerse. Use case: Consolidation Opportunity Finder (AIU-OVE-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

## AIU-OVE-05 Price Variance Finder (Recommend)

Owner: Category Manager (OVE-R02). Finds the same item bought at different prices across units.

### PR-OVE-021 Explain

```
Role: you assist the Category Manager at OmniVerse. Use case: Price Variance Finder (AIU-OVE-05). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-022 Draft

```
Role: you assist the Category Manager at OmniVerse. Use case: Price Variance Finder (AIU-OVE-05). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the maintenance spend. Mark anything you are unsure of.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-023 Check

```
Role: you assist the Category Manager at OmniVerse. Use case: Price Variance Finder (AIU-OVE-05). Check the draft below against joint-venture cost allocation, savings validated by finance and sanctions-screened supplier data. List each problem with the line it affects.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-024 Explain a result

```
Role: you assist the Category Manager at OmniVerse. Use case: Price Variance Finder (AIU-OVE-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-025 Escalate

```
Role: you assist the Category Manager at OmniVerse. Use case: Price Variance Finder (AIU-OVE-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OVE-06 Savings Validator Assistant (Draft)

Owner: Finance Business Partner (OVE-R03). Drafts a savings validation from actual prices against the agreed baseline.

### PR-OVE-026 Explain

```
Role: you assist the Finance Business Partner at OmniVerse. Use case: Savings Validator Assistant (AIU-OVE-06). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OVE-027 Draft

```
Role: you assist the Finance Business Partner at OmniVerse. Use case: Savings Validator Assistant (AIU-OVE-06). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the oilfield services spend. Mark anything you are unsure of.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OVE-028 Check

```
Role: you assist the Finance Business Partner at OmniVerse. Use case: Savings Validator Assistant (AIU-OVE-06). Check the draft below against joint-venture cost allocation, savings validated by finance and sanctions-screened supplier data. List each problem with the line it affects.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OVE-029 Explain a result

```
Role: you assist the Finance Business Partner at OmniVerse. Use case: Savings Validator Assistant (AIU-OVE-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OVE-030 Escalate

```
Role: you assist the Finance Business Partner at OmniVerse. Use case: Savings Validator Assistant (AIU-OVE-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

## AIU-OVE-07 Contract Leakage Detector (Monitor)

Owner: Contract Manager (OVE-R06). Flags invoices above contract price with the difference and supplier.

### PR-OVE-031 Explain

```
Role: you assist the Contract Manager at OmniVerse. Use case: Contract Leakage Detector (AIU-OVE-07). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OVE-032 Draft

```
Role: you assist the Contract Manager at OmniVerse. Use case: Contract Leakage Detector (AIU-OVE-07). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the logistics spend. Mark anything you are unsure of.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OVE-033 Check

```
Role: you assist the Contract Manager at OmniVerse. Use case: Contract Leakage Detector (AIU-OVE-07). Check the draft below against joint-venture cost allocation, savings validated by finance and sanctions-screened supplier data. List each problem with the line it affects.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OVE-034 Explain a result

```
Role: you assist the Contract Manager at OmniVerse. Use case: Contract Leakage Detector (AIU-OVE-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OVE-035 Escalate

```
Role: you assist the Contract Manager at OmniVerse. Use case: Contract Leakage Detector (AIU-OVE-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

## AIU-OVE-08 Tail Spend Grouper (Recommend)

Owner: Spend Analytics Lead (OVE-R01). Groups tail spend and suggests the channel to manage it.

### PR-OVE-036 Explain

```
Role: you assist the Spend Analytics Lead at OmniVerse. Use case: Tail Spend Grouper (AIU-OVE-08). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OVE-037 Draft

```
Role: you assist the Spend Analytics Lead at OmniVerse. Use case: Tail Spend Grouper (AIU-OVE-08). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the maintenance spend. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OVE-038 Check

```
Role: you assist the Spend Analytics Lead at OmniVerse. Use case: Tail Spend Grouper (AIU-OVE-08). Check the draft below against joint-venture cost allocation, savings validated by finance and sanctions-screened supplier data. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OVE-039 Explain a result

```
Role: you assist the Spend Analytics Lead at OmniVerse. Use case: Tail Spend Grouper (AIU-OVE-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OVE-040 Escalate

```
Role: you assist the Spend Analytics Lead at OmniVerse. Use case: Tail Spend Grouper (AIU-OVE-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

## AIU-OVE-09 Budget Overrun Alerter (Monitor)

Owner: Budget Owner (OVE-R04). Alerts when committed plus actual spend nears the budget.

### PR-OVE-041 Explain

```
Role: you assist the Budget Owner at OmniVerse. Use case: Budget Overrun Alerter (AIU-OVE-09). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OVE-042 Draft

```
Role: you assist the Budget Owner at OmniVerse. Use case: Budget Overrun Alerter (AIU-OVE-09). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the oilfield services spend. Mark anything you are unsure of.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OVE-043 Check

```
Role: you assist the Budget Owner at OmniVerse. Use case: Budget Overrun Alerter (AIU-OVE-09). Check the draft below against joint-venture cost allocation, savings validated by finance and sanctions-screened supplier data. List each problem with the line it affects.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OVE-044 Explain a result

```
Role: you assist the Budget Owner at OmniVerse. Use case: Budget Overrun Alerter (AIU-OVE-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OVE-045 Escalate

```
Role: you assist the Budget Owner at OmniVerse. Use case: Budget Overrun Alerter (AIU-OVE-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

## AIU-OVE-10 Spend Story Drafter (Draft)

Owner: AI Spend Narrative Reviewer (OVE-A03). Drafts the spend story for leaders, labelling scenario and measured figures.

### PR-OVE-046 Explain

```
Role: you assist the AI Spend Narrative Reviewer at OmniVerse. Use case: Spend Story Drafter (AIU-OVE-10). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OVE-047 Draft

```
Role: you assist the AI Spend Narrative Reviewer at OmniVerse. Use case: Spend Story Drafter (AIU-OVE-10). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the logistics spend. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OVE-048 Check

```
Role: you assist the AI Spend Narrative Reviewer at OmniVerse. Use case: Spend Story Drafter (AIU-OVE-10). Check the draft below against joint-venture cost allocation, savings validated by finance and sanctions-screened supplier data. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OVE-049 Explain a result

```
Role: you assist the AI Spend Narrative Reviewer at OmniVerse. Use case: Spend Story Drafter (AIU-OVE-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OVE-050 Escalate

```
Role: you assist the AI Spend Narrative Reviewer at OmniVerse. Use case: Spend Story Drafter (AIU-OVE-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

## AIU-OVE-11 Price Data Access Checker (Monitor)

Owner: Data Protection Officer (OVE-R11). Lists users with access to supplier prices outside their role.

### PR-OVE-051 Explain

```
Role: you assist the Data Protection Officer at OmniVerse. Use case: Price Data Access Checker (AIU-OVE-11). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OVE-052 Draft

```
Role: you assist the Data Protection Officer at OmniVerse. Use case: Price Data Access Checker (AIU-OVE-11). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the maintenance spend. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OVE-053 Check

```
Role: you assist the Data Protection Officer at OmniVerse. Use case: Price Data Access Checker (AIU-OVE-11). Check the draft below against joint-venture cost allocation, savings validated by finance and sanctions-screened supplier data. List each problem with the line it affects.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OVE-054 Explain a result

```
Role: you assist the Data Protection Officer at OmniVerse. Use case: Price Data Access Checker (AIU-OVE-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OVE-055 Escalate

```
Role: you assist the Data Protection Officer at OmniVerse. Use case: Price Data Access Checker (AIU-OVE-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

## AIU-OVE-12 Supplier Targeting Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVE-A04). Checks whether consolidation suggestions fall unfairly on small or diverse suppliers.

### PR-OVE-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Targeting Fairness Auditor (AIU-OVE-12). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Targeting Fairness Auditor (AIU-OVE-12). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the oilfield services spend. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Targeting Fairness Auditor (AIU-OVE-12). Check the draft below against joint-venture cost allocation, savings validated by finance and sanctions-screened supplier data. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Targeting Fairness Auditor (AIU-OVE-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Targeting Fairness Auditor (AIU-OVE-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
