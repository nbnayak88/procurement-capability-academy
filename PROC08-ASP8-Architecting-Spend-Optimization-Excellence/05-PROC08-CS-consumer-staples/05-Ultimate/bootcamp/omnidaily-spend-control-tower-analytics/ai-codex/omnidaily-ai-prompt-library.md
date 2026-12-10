# OmniDaily AI prompt library (PROC08)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-ODG-01 Supplier Name Normaliser (Recommend)

Owner: Procurement Data Steward (ODG-R05). Suggests parent and site matches for supplier names with confidence.

### PR-ODG-001 Explain

```
Role: you assist the Procurement Data Steward at OmniDaily. Use case: Supplier Name Normaliser (AIU-ODG-01). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-ODG-002 Draft

```
Role: you assist the Procurement Data Steward at OmniDaily. Use case: Supplier Name Normaliser (AIU-ODG-01). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the logistics spend. Mark anything you are unsure of.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-ODG-003 Check

```
Role: you assist the Procurement Data Steward at OmniDaily. Use case: Supplier Name Normaliser (AIU-ODG-01). Check the draft below against commodity-adjusted baselines, promotion cost allocation and surcharge tracking. List each problem with the line it affects.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-ODG-004 Explain a result

```
Role: you assist the Procurement Data Steward at OmniDaily. Use case: Supplier Name Normaliser (AIU-ODG-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-ODG-005 Escalate

```
Role: you assist the Procurement Data Steward at OmniDaily. Use case: Supplier Name Normaliser (AIU-ODG-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

## AIU-ODG-02 Spend Line Classifier (Recommend)

Owner: AI Spend Classification Owner (ODG-A01). Classifies spend lines to the category tree with confidence for each line.

### PR-ODG-006 Explain

```
Role: you assist the AI Spend Classification Owner at OmniDaily. Use case: Spend Line Classifier (AIU-ODG-02). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-ODG-007 Draft

```
Role: you assist the AI Spend Classification Owner at OmniDaily. Use case: Spend Line Classifier (AIU-ODG-02). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the packaging spend. Mark anything you are unsure of.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-ODG-008 Check

```
Role: you assist the AI Spend Classification Owner at OmniDaily. Use case: Spend Line Classifier (AIU-ODG-02). Check the draft below against commodity-adjusted baselines, promotion cost allocation and surcharge tracking. List each problem with the line it affects.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-ODG-009 Explain a result

```
Role: you assist the AI Spend Classification Owner at OmniDaily. Use case: Spend Line Classifier (AIU-ODG-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-ODG-010 Escalate

```
Role: you assist the AI Spend Classification Owner at OmniDaily. Use case: Spend Line Classifier (AIU-ODG-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

## AIU-ODG-03 Duplicate Spend Detector (Monitor)

Owner: Data Engineer (ODG-R08). Flags spend lines that appear in more than one source.

### PR-ODG-011 Explain

```
Role: you assist the Data Engineer at OmniDaily. Use case: Duplicate Spend Detector (AIU-ODG-03). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-ODG-012 Draft

```
Role: you assist the Data Engineer at OmniDaily. Use case: Duplicate Spend Detector (AIU-ODG-03). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredients spend. Mark anything you are unsure of.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-ODG-013 Check

```
Role: you assist the Data Engineer at OmniDaily. Use case: Duplicate Spend Detector (AIU-ODG-03). Check the draft below against commodity-adjusted baselines, promotion cost allocation and surcharge tracking. List each problem with the line it affects.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-ODG-014 Explain a result

```
Role: you assist the Data Engineer at OmniDaily. Use case: Duplicate Spend Detector (AIU-ODG-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-ODG-015 Escalate

```
Role: you assist the Data Engineer at OmniDaily. Use case: Duplicate Spend Detector (AIU-ODG-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

## AIU-ODG-04 Consolidation Opportunity Finder (Recommend)

Owner: AI Opportunity Finder Steward (ODG-A02). Finds categories with many suppliers for the same need and estimates value with assumptions.

### PR-ODG-016 Explain

```
Role: you assist the AI Opportunity Finder Steward at OmniDaily. Use case: Consolidation Opportunity Finder (AIU-ODG-04). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-ODG-017 Draft

```
Role: you assist the AI Opportunity Finder Steward at OmniDaily. Use case: Consolidation Opportunity Finder (AIU-ODG-04). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the logistics spend. Mark anything you are unsure of.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-ODG-018 Check

```
Role: you assist the AI Opportunity Finder Steward at OmniDaily. Use case: Consolidation Opportunity Finder (AIU-ODG-04). Check the draft below against commodity-adjusted baselines, promotion cost allocation and surcharge tracking. List each problem with the line it affects.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-ODG-019 Explain a result

```
Role: you assist the AI Opportunity Finder Steward at OmniDaily. Use case: Consolidation Opportunity Finder (AIU-ODG-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-ODG-020 Escalate

```
Role: you assist the AI Opportunity Finder Steward at OmniDaily. Use case: Consolidation Opportunity Finder (AIU-ODG-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

## AIU-ODG-05 Price Variance Finder (Recommend)

Owner: Category Manager (ODG-R02). Finds the same item bought at different prices across units.

### PR-ODG-021 Explain

```
Role: you assist the Category Manager at OmniDaily. Use case: Price Variance Finder (AIU-ODG-05). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-ODG-022 Draft

```
Role: you assist the Category Manager at OmniDaily. Use case: Price Variance Finder (AIU-ODG-05). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the packaging spend. Mark anything you are unsure of.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-ODG-023 Check

```
Role: you assist the Category Manager at OmniDaily. Use case: Price Variance Finder (AIU-ODG-05). Check the draft below against commodity-adjusted baselines, promotion cost allocation and surcharge tracking. List each problem with the line it affects.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-ODG-024 Explain a result

```
Role: you assist the Category Manager at OmniDaily. Use case: Price Variance Finder (AIU-ODG-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-ODG-025 Escalate

```
Role: you assist the Category Manager at OmniDaily. Use case: Price Variance Finder (AIU-ODG-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-ODG-06 Savings Validator Assistant (Draft)

Owner: Finance Business Partner (ODG-R03). Drafts a savings validation from actual prices against the agreed baseline.

### PR-ODG-026 Explain

```
Role: you assist the Finance Business Partner at OmniDaily. Use case: Savings Validator Assistant (AIU-ODG-06). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-ODG-027 Draft

```
Role: you assist the Finance Business Partner at OmniDaily. Use case: Savings Validator Assistant (AIU-ODG-06). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredients spend. Mark anything you are unsure of.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-ODG-028 Check

```
Role: you assist the Finance Business Partner at OmniDaily. Use case: Savings Validator Assistant (AIU-ODG-06). Check the draft below against commodity-adjusted baselines, promotion cost allocation and surcharge tracking. List each problem with the line it affects.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-ODG-029 Explain a result

```
Role: you assist the Finance Business Partner at OmniDaily. Use case: Savings Validator Assistant (AIU-ODG-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-ODG-030 Escalate

```
Role: you assist the Finance Business Partner at OmniDaily. Use case: Savings Validator Assistant (AIU-ODG-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

## AIU-ODG-07 Contract Leakage Detector (Monitor)

Owner: Contract Manager (ODG-R06). Flags invoices above contract price with the difference and supplier.

### PR-ODG-031 Explain

```
Role: you assist the Contract Manager at OmniDaily. Use case: Contract Leakage Detector (AIU-ODG-07). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-ODG-032 Draft

```
Role: you assist the Contract Manager at OmniDaily. Use case: Contract Leakage Detector (AIU-ODG-07). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the logistics spend. Mark anything you are unsure of.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-ODG-033 Check

```
Role: you assist the Contract Manager at OmniDaily. Use case: Contract Leakage Detector (AIU-ODG-07). Check the draft below against commodity-adjusted baselines, promotion cost allocation and surcharge tracking. List each problem with the line it affects.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-ODG-034 Explain a result

```
Role: you assist the Contract Manager at OmniDaily. Use case: Contract Leakage Detector (AIU-ODG-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-ODG-035 Escalate

```
Role: you assist the Contract Manager at OmniDaily. Use case: Contract Leakage Detector (AIU-ODG-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

## AIU-ODG-08 Tail Spend Grouper (Recommend)

Owner: Spend Analytics Lead (ODG-R01). Groups tail spend and suggests the channel to manage it.

### PR-ODG-036 Explain

```
Role: you assist the Spend Analytics Lead at OmniDaily. Use case: Tail Spend Grouper (AIU-ODG-08). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-ODG-037 Draft

```
Role: you assist the Spend Analytics Lead at OmniDaily. Use case: Tail Spend Grouper (AIU-ODG-08). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the packaging spend. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-ODG-038 Check

```
Role: you assist the Spend Analytics Lead at OmniDaily. Use case: Tail Spend Grouper (AIU-ODG-08). Check the draft below against commodity-adjusted baselines, promotion cost allocation and surcharge tracking. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-ODG-039 Explain a result

```
Role: you assist the Spend Analytics Lead at OmniDaily. Use case: Tail Spend Grouper (AIU-ODG-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-ODG-040 Escalate

```
Role: you assist the Spend Analytics Lead at OmniDaily. Use case: Tail Spend Grouper (AIU-ODG-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

## AIU-ODG-09 Budget Overrun Alerter (Monitor)

Owner: Budget Owner (ODG-R04). Alerts when committed plus actual spend nears the budget.

### PR-ODG-041 Explain

```
Role: you assist the Budget Owner at OmniDaily. Use case: Budget Overrun Alerter (AIU-ODG-09). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-ODG-042 Draft

```
Role: you assist the Budget Owner at OmniDaily. Use case: Budget Overrun Alerter (AIU-ODG-09). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredients spend. Mark anything you are unsure of.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-ODG-043 Check

```
Role: you assist the Budget Owner at OmniDaily. Use case: Budget Overrun Alerter (AIU-ODG-09). Check the draft below against commodity-adjusted baselines, promotion cost allocation and surcharge tracking. List each problem with the line it affects.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-ODG-044 Explain a result

```
Role: you assist the Budget Owner at OmniDaily. Use case: Budget Overrun Alerter (AIU-ODG-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-ODG-045 Escalate

```
Role: you assist the Budget Owner at OmniDaily. Use case: Budget Overrun Alerter (AIU-ODG-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

## AIU-ODG-10 Spend Story Drafter (Draft)

Owner: AI Spend Narrative Reviewer (ODG-A03). Drafts the spend story for leaders, labelling scenario and measured figures.

### PR-ODG-046 Explain

```
Role: you assist the AI Spend Narrative Reviewer at OmniDaily. Use case: Spend Story Drafter (AIU-ODG-10). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-ODG-047 Draft

```
Role: you assist the AI Spend Narrative Reviewer at OmniDaily. Use case: Spend Story Drafter (AIU-ODG-10). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the logistics spend. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-ODG-048 Check

```
Role: you assist the AI Spend Narrative Reviewer at OmniDaily. Use case: Spend Story Drafter (AIU-ODG-10). Check the draft below against commodity-adjusted baselines, promotion cost allocation and surcharge tracking. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-ODG-049 Explain a result

```
Role: you assist the AI Spend Narrative Reviewer at OmniDaily. Use case: Spend Story Drafter (AIU-ODG-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-ODG-050 Escalate

```
Role: you assist the AI Spend Narrative Reviewer at OmniDaily. Use case: Spend Story Drafter (AIU-ODG-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

## AIU-ODG-11 Price Data Access Checker (Monitor)

Owner: Data Protection Officer (ODG-R11). Lists users with access to supplier prices outside their role.

### PR-ODG-051 Explain

```
Role: you assist the Data Protection Officer at OmniDaily. Use case: Price Data Access Checker (AIU-ODG-11). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-ODG-052 Draft

```
Role: you assist the Data Protection Officer at OmniDaily. Use case: Price Data Access Checker (AIU-ODG-11). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the packaging spend. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-ODG-053 Check

```
Role: you assist the Data Protection Officer at OmniDaily. Use case: Price Data Access Checker (AIU-ODG-11). Check the draft below against commodity-adjusted baselines, promotion cost allocation and surcharge tracking. List each problem with the line it affects.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-ODG-054 Explain a result

```
Role: you assist the Data Protection Officer at OmniDaily. Use case: Price Data Access Checker (AIU-ODG-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-ODG-055 Escalate

```
Role: you assist the Data Protection Officer at OmniDaily. Use case: Price Data Access Checker (AIU-ODG-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

## AIU-ODG-12 Supplier Targeting Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (ODG-A04). Checks whether consolidation suggestions fall unfairly on small or diverse suppliers.

### PR-ODG-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Targeting Fairness Auditor (AIU-ODG-12). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Targeting Fairness Auditor (AIU-ODG-12). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredients spend. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Targeting Fairness Auditor (AIU-ODG-12). Check the draft below against commodity-adjusted baselines, promotion cost allocation and surcharge tracking. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Targeting Fairness Auditor (AIU-ODG-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Targeting Fairness Auditor (AIU-ODG-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
