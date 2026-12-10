# OmniWorks AI prompt library (PROC08)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OW-01 Supplier Name Normaliser (Recommend)

Owner: Procurement Data Steward (OW-R05). Suggests parent and site matches for supplier names with confidence.

### PR-OW-001 Explain

```
Role: you assist the Procurement Data Steward at OmniWorks. Use case: Supplier Name Normaliser (AIU-OW-01). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OW-002 Draft

```
Role: you assist the Procurement Data Steward at OmniWorks. Use case: Supplier Name Normaliser (AIU-OW-01). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the subcontract spend. Mark anything you are unsure of.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OW-003 Check

```
Role: you assist the Procurement Data Steward at OmniWorks. Use case: Supplier Name Normaliser (AIU-OW-01). Check the draft below against currency-neutral baselines, volume-adjusted savings and plant-level reporting. List each problem with the line it affects.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OW-004 Explain a result

```
Role: you assist the Procurement Data Steward at OmniWorks. Use case: Supplier Name Normaliser (AIU-OW-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OW-005 Escalate

```
Role: you assist the Procurement Data Steward at OmniWorks. Use case: Supplier Name Normaliser (AIU-OW-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

## AIU-OW-02 Spend Line Classifier (Recommend)

Owner: AI Spend Classification Owner (OW-A01). Classifies spend lines to the category tree with confidence for each line.

### PR-OW-006 Explain

```
Role: you assist the AI Spend Classification Owner at OmniWorks. Use case: Spend Line Classifier (AIU-OW-02). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OW-007 Draft

```
Role: you assist the AI Spend Classification Owner at OmniWorks. Use case: Spend Line Classifier (AIU-OW-02). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the MRO spend. Mark anything you are unsure of.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OW-008 Check

```
Role: you assist the AI Spend Classification Owner at OmniWorks. Use case: Spend Line Classifier (AIU-OW-02). Check the draft below against currency-neutral baselines, volume-adjusted savings and plant-level reporting. List each problem with the line it affects.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OW-009 Explain a result

```
Role: you assist the AI Spend Classification Owner at OmniWorks. Use case: Spend Line Classifier (AIU-OW-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OW-010 Escalate

```
Role: you assist the AI Spend Classification Owner at OmniWorks. Use case: Spend Line Classifier (AIU-OW-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

## AIU-OW-03 Duplicate Spend Detector (Monitor)

Owner: Data Engineer (OW-R08). Flags spend lines that appear in more than one source.

### PR-OW-011 Explain

```
Role: you assist the Data Engineer at OmniWorks. Use case: Duplicate Spend Detector (AIU-OW-03). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OW-012 Draft

```
Role: you assist the Data Engineer at OmniWorks. Use case: Duplicate Spend Detector (AIU-OW-03). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the direct materials spend. Mark anything you are unsure of.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OW-013 Check

```
Role: you assist the Data Engineer at OmniWorks. Use case: Duplicate Spend Detector (AIU-OW-03). Check the draft below against currency-neutral baselines, volume-adjusted savings and plant-level reporting. List each problem with the line it affects.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OW-014 Explain a result

```
Role: you assist the Data Engineer at OmniWorks. Use case: Duplicate Spend Detector (AIU-OW-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OW-015 Escalate

```
Role: you assist the Data Engineer at OmniWorks. Use case: Duplicate Spend Detector (AIU-OW-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

## AIU-OW-04 Consolidation Opportunity Finder (Recommend)

Owner: AI Opportunity Finder Steward (OW-A02). Finds categories with many suppliers for the same need and estimates value with assumptions.

### PR-OW-016 Explain

```
Role: you assist the AI Opportunity Finder Steward at OmniWorks. Use case: Consolidation Opportunity Finder (AIU-OW-04). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OW-017 Draft

```
Role: you assist the AI Opportunity Finder Steward at OmniWorks. Use case: Consolidation Opportunity Finder (AIU-OW-04). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the subcontract spend. Mark anything you are unsure of.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OW-018 Check

```
Role: you assist the AI Opportunity Finder Steward at OmniWorks. Use case: Consolidation Opportunity Finder (AIU-OW-04). Check the draft below against currency-neutral baselines, volume-adjusted savings and plant-level reporting. List each problem with the line it affects.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OW-019 Explain a result

```
Role: you assist the AI Opportunity Finder Steward at OmniWorks. Use case: Consolidation Opportunity Finder (AIU-OW-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OW-020 Escalate

```
Role: you assist the AI Opportunity Finder Steward at OmniWorks. Use case: Consolidation Opportunity Finder (AIU-OW-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

## AIU-OW-05 Price Variance Finder (Recommend)

Owner: Category Manager (OW-R02). Finds the same item bought at different prices across units.

### PR-OW-021 Explain

```
Role: you assist the Category Manager at OmniWorks. Use case: Price Variance Finder (AIU-OW-05). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OW-022 Draft

```
Role: you assist the Category Manager at OmniWorks. Use case: Price Variance Finder (AIU-OW-05). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the MRO spend. Mark anything you are unsure of.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OW-023 Check

```
Role: you assist the Category Manager at OmniWorks. Use case: Price Variance Finder (AIU-OW-05). Check the draft below against currency-neutral baselines, volume-adjusted savings and plant-level reporting. List each problem with the line it affects.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OW-024 Explain a result

```
Role: you assist the Category Manager at OmniWorks. Use case: Price Variance Finder (AIU-OW-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OW-025 Escalate

```
Role: you assist the Category Manager at OmniWorks. Use case: Price Variance Finder (AIU-OW-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OW-06 Savings Validator Assistant (Draft)

Owner: Finance Business Partner (OW-R03). Drafts a savings validation from actual prices against the agreed baseline.

### PR-OW-026 Explain

```
Role: you assist the Finance Business Partner at OmniWorks. Use case: Savings Validator Assistant (AIU-OW-06). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OW-027 Draft

```
Role: you assist the Finance Business Partner at OmniWorks. Use case: Savings Validator Assistant (AIU-OW-06). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the direct materials spend. Mark anything you are unsure of.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OW-028 Check

```
Role: you assist the Finance Business Partner at OmniWorks. Use case: Savings Validator Assistant (AIU-OW-06). Check the draft below against currency-neutral baselines, volume-adjusted savings and plant-level reporting. List each problem with the line it affects.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OW-029 Explain a result

```
Role: you assist the Finance Business Partner at OmniWorks. Use case: Savings Validator Assistant (AIU-OW-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OW-030 Escalate

```
Role: you assist the Finance Business Partner at OmniWorks. Use case: Savings Validator Assistant (AIU-OW-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

## AIU-OW-07 Contract Leakage Detector (Monitor)

Owner: Contract Manager (OW-R06). Flags invoices above contract price with the difference and supplier.

### PR-OW-031 Explain

```
Role: you assist the Contract Manager at OmniWorks. Use case: Contract Leakage Detector (AIU-OW-07). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OW-032 Draft

```
Role: you assist the Contract Manager at OmniWorks. Use case: Contract Leakage Detector (AIU-OW-07). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the subcontract spend. Mark anything you are unsure of.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OW-033 Check

```
Role: you assist the Contract Manager at OmniWorks. Use case: Contract Leakage Detector (AIU-OW-07). Check the draft below against currency-neutral baselines, volume-adjusted savings and plant-level reporting. List each problem with the line it affects.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OW-034 Explain a result

```
Role: you assist the Contract Manager at OmniWorks. Use case: Contract Leakage Detector (AIU-OW-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OW-035 Escalate

```
Role: you assist the Contract Manager at OmniWorks. Use case: Contract Leakage Detector (AIU-OW-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

## AIU-OW-08 Tail Spend Grouper (Recommend)

Owner: Spend Analytics Lead (OW-R01). Groups tail spend and suggests the channel to manage it.

### PR-OW-036 Explain

```
Role: you assist the Spend Analytics Lead at OmniWorks. Use case: Tail Spend Grouper (AIU-OW-08). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OW-037 Draft

```
Role: you assist the Spend Analytics Lead at OmniWorks. Use case: Tail Spend Grouper (AIU-OW-08). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the MRO spend. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OW-038 Check

```
Role: you assist the Spend Analytics Lead at OmniWorks. Use case: Tail Spend Grouper (AIU-OW-08). Check the draft below against currency-neutral baselines, volume-adjusted savings and plant-level reporting. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OW-039 Explain a result

```
Role: you assist the Spend Analytics Lead at OmniWorks. Use case: Tail Spend Grouper (AIU-OW-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OW-040 Escalate

```
Role: you assist the Spend Analytics Lead at OmniWorks. Use case: Tail Spend Grouper (AIU-OW-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

## AIU-OW-09 Budget Overrun Alerter (Monitor)

Owner: Budget Owner (OW-R04). Alerts when committed plus actual spend nears the budget.

### PR-OW-041 Explain

```
Role: you assist the Budget Owner at OmniWorks. Use case: Budget Overrun Alerter (AIU-OW-09). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OW-042 Draft

```
Role: you assist the Budget Owner at OmniWorks. Use case: Budget Overrun Alerter (AIU-OW-09). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the direct materials spend. Mark anything you are unsure of.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OW-043 Check

```
Role: you assist the Budget Owner at OmniWorks. Use case: Budget Overrun Alerter (AIU-OW-09). Check the draft below against currency-neutral baselines, volume-adjusted savings and plant-level reporting. List each problem with the line it affects.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OW-044 Explain a result

```
Role: you assist the Budget Owner at OmniWorks. Use case: Budget Overrun Alerter (AIU-OW-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OW-045 Escalate

```
Role: you assist the Budget Owner at OmniWorks. Use case: Budget Overrun Alerter (AIU-OW-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

## AIU-OW-10 Spend Story Drafter (Draft)

Owner: AI Spend Narrative Reviewer (OW-A03). Drafts the spend story for leaders, labelling scenario and measured figures.

### PR-OW-046 Explain

```
Role: you assist the AI Spend Narrative Reviewer at OmniWorks. Use case: Spend Story Drafter (AIU-OW-10). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OW-047 Draft

```
Role: you assist the AI Spend Narrative Reviewer at OmniWorks. Use case: Spend Story Drafter (AIU-OW-10). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the subcontract spend. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OW-048 Check

```
Role: you assist the AI Spend Narrative Reviewer at OmniWorks. Use case: Spend Story Drafter (AIU-OW-10). Check the draft below against currency-neutral baselines, volume-adjusted savings and plant-level reporting. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OW-049 Explain a result

```
Role: you assist the AI Spend Narrative Reviewer at OmniWorks. Use case: Spend Story Drafter (AIU-OW-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OW-050 Escalate

```
Role: you assist the AI Spend Narrative Reviewer at OmniWorks. Use case: Spend Story Drafter (AIU-OW-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

## AIU-OW-11 Price Data Access Checker (Monitor)

Owner: Data Protection Officer (OW-R11). Lists users with access to supplier prices outside their role.

### PR-OW-051 Explain

```
Role: you assist the Data Protection Officer at OmniWorks. Use case: Price Data Access Checker (AIU-OW-11). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OW-052 Draft

```
Role: you assist the Data Protection Officer at OmniWorks. Use case: Price Data Access Checker (AIU-OW-11). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the MRO spend. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OW-053 Check

```
Role: you assist the Data Protection Officer at OmniWorks. Use case: Price Data Access Checker (AIU-OW-11). Check the draft below against currency-neutral baselines, volume-adjusted savings and plant-level reporting. List each problem with the line it affects.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OW-054 Explain a result

```
Role: you assist the Data Protection Officer at OmniWorks. Use case: Price Data Access Checker (AIU-OW-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OW-055 Escalate

```
Role: you assist the Data Protection Officer at OmniWorks. Use case: Price Data Access Checker (AIU-OW-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

## AIU-OW-12 Supplier Targeting Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OW-A04). Checks whether consolidation suggestions fall unfairly on small or diverse suppliers.

### PR-OW-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Targeting Fairness Auditor (AIU-OW-12). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Targeting Fairness Auditor (AIU-OW-12). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the direct materials spend. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Targeting Fairness Auditor (AIU-OW-12). Check the draft below against currency-neutral baselines, volume-adjusted savings and plant-level reporting. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Targeting Fairness Auditor (AIU-OW-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Targeting Fairness Auditor (AIU-OW-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
