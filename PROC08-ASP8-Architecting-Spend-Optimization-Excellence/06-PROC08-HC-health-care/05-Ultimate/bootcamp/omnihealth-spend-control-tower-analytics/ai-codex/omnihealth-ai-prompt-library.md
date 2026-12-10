# OmniHealth AI prompt library (PROC08)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OHS-01 Supplier Name Normaliser (Recommend)

Owner: Procurement Data Steward (OHS-R05). Suggests parent and site matches for supplier names with confidence.

### PR-OHS-001 Explain

```
Role: you assist the Procurement Data Steward at OmniHealth. Use case: Supplier Name Normaliser (AIU-OHS-01). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OHS-002 Draft

```
Role: you assist the Procurement Data Steward at OmniHealth. Use case: Supplier Name Normaliser (AIU-OHS-01). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the equipment spend. Mark anything you are unsure of.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OHS-003 Check

```
Role: you assist the Procurement Data Steward at OmniHealth. Use case: Supplier Name Normaliser (AIU-OHS-01). Check the draft below against group contract price checks, clinical department allocation and patient-level cost rules. List each problem with the line it affects.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OHS-004 Explain a result

```
Role: you assist the Procurement Data Steward at OmniHealth. Use case: Supplier Name Normaliser (AIU-OHS-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OHS-005 Escalate

```
Role: you assist the Procurement Data Steward at OmniHealth. Use case: Supplier Name Normaliser (AIU-OHS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

## AIU-OHS-02 Spend Line Classifier (Recommend)

Owner: AI Spend Classification Owner (OHS-A01). Classifies spend lines to the category tree with confidence for each line.

### PR-OHS-006 Explain

```
Role: you assist the AI Spend Classification Owner at OmniHealth. Use case: Spend Line Classifier (AIU-OHS-02). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OHS-007 Draft

```
Role: you assist the AI Spend Classification Owner at OmniHealth. Use case: Spend Line Classifier (AIU-OHS-02). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the pharmaceutical spend. Mark anything you are unsure of.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OHS-008 Check

```
Role: you assist the AI Spend Classification Owner at OmniHealth. Use case: Spend Line Classifier (AIU-OHS-02). Check the draft below against group contract price checks, clinical department allocation and patient-level cost rules. List each problem with the line it affects.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OHS-009 Explain a result

```
Role: you assist the AI Spend Classification Owner at OmniHealth. Use case: Spend Line Classifier (AIU-OHS-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OHS-010 Escalate

```
Role: you assist the AI Spend Classification Owner at OmniHealth. Use case: Spend Line Classifier (AIU-OHS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

## AIU-OHS-03 Duplicate Spend Detector (Monitor)

Owner: Data Engineer (OHS-R08). Flags spend lines that appear in more than one source.

### PR-OHS-011 Explain

```
Role: you assist the Data Engineer at OmniHealth. Use case: Duplicate Spend Detector (AIU-OHS-03). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OHS-012 Draft

```
Role: you assist the Data Engineer at OmniHealth. Use case: Duplicate Spend Detector (AIU-OHS-03). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the clinical consumables spend. Mark anything you are unsure of.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OHS-013 Check

```
Role: you assist the Data Engineer at OmniHealth. Use case: Duplicate Spend Detector (AIU-OHS-03). Check the draft below against group contract price checks, clinical department allocation and patient-level cost rules. List each problem with the line it affects.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OHS-014 Explain a result

```
Role: you assist the Data Engineer at OmniHealth. Use case: Duplicate Spend Detector (AIU-OHS-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OHS-015 Escalate

```
Role: you assist the Data Engineer at OmniHealth. Use case: Duplicate Spend Detector (AIU-OHS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

## AIU-OHS-04 Consolidation Opportunity Finder (Recommend)

Owner: AI Opportunity Finder Steward (OHS-A02). Finds categories with many suppliers for the same need and estimates value with assumptions.

### PR-OHS-016 Explain

```
Role: you assist the AI Opportunity Finder Steward at OmniHealth. Use case: Consolidation Opportunity Finder (AIU-OHS-04). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OHS-017 Draft

```
Role: you assist the AI Opportunity Finder Steward at OmniHealth. Use case: Consolidation Opportunity Finder (AIU-OHS-04). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the equipment spend. Mark anything you are unsure of.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OHS-018 Check

```
Role: you assist the AI Opportunity Finder Steward at OmniHealth. Use case: Consolidation Opportunity Finder (AIU-OHS-04). Check the draft below against group contract price checks, clinical department allocation and patient-level cost rules. List each problem with the line it affects.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OHS-019 Explain a result

```
Role: you assist the AI Opportunity Finder Steward at OmniHealth. Use case: Consolidation Opportunity Finder (AIU-OHS-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OHS-020 Escalate

```
Role: you assist the AI Opportunity Finder Steward at OmniHealth. Use case: Consolidation Opportunity Finder (AIU-OHS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

## AIU-OHS-05 Price Variance Finder (Recommend)

Owner: Category Manager (OHS-R02). Finds the same item bought at different prices across units.

### PR-OHS-021 Explain

```
Role: you assist the Category Manager at OmniHealth. Use case: Price Variance Finder (AIU-OHS-05). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OHS-022 Draft

```
Role: you assist the Category Manager at OmniHealth. Use case: Price Variance Finder (AIU-OHS-05). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the pharmaceutical spend. Mark anything you are unsure of.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OHS-023 Check

```
Role: you assist the Category Manager at OmniHealth. Use case: Price Variance Finder (AIU-OHS-05). Check the draft below against group contract price checks, clinical department allocation and patient-level cost rules. List each problem with the line it affects.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OHS-024 Explain a result

```
Role: you assist the Category Manager at OmniHealth. Use case: Price Variance Finder (AIU-OHS-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OHS-025 Escalate

```
Role: you assist the Category Manager at OmniHealth. Use case: Price Variance Finder (AIU-OHS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OHS-06 Savings Validator Assistant (Draft)

Owner: Finance Business Partner (OHS-R03). Drafts a savings validation from actual prices against the agreed baseline.

### PR-OHS-026 Explain

```
Role: you assist the Finance Business Partner at OmniHealth. Use case: Savings Validator Assistant (AIU-OHS-06). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OHS-027 Draft

```
Role: you assist the Finance Business Partner at OmniHealth. Use case: Savings Validator Assistant (AIU-OHS-06). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the clinical consumables spend. Mark anything you are unsure of.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OHS-028 Check

```
Role: you assist the Finance Business Partner at OmniHealth. Use case: Savings Validator Assistant (AIU-OHS-06). Check the draft below against group contract price checks, clinical department allocation and patient-level cost rules. List each problem with the line it affects.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OHS-029 Explain a result

```
Role: you assist the Finance Business Partner at OmniHealth. Use case: Savings Validator Assistant (AIU-OHS-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OHS-030 Escalate

```
Role: you assist the Finance Business Partner at OmniHealth. Use case: Savings Validator Assistant (AIU-OHS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

## AIU-OHS-07 Contract Leakage Detector (Monitor)

Owner: Contract Manager (OHS-R06). Flags invoices above contract price with the difference and supplier.

### PR-OHS-031 Explain

```
Role: you assist the Contract Manager at OmniHealth. Use case: Contract Leakage Detector (AIU-OHS-07). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OHS-032 Draft

```
Role: you assist the Contract Manager at OmniHealth. Use case: Contract Leakage Detector (AIU-OHS-07). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the equipment spend. Mark anything you are unsure of.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OHS-033 Check

```
Role: you assist the Contract Manager at OmniHealth. Use case: Contract Leakage Detector (AIU-OHS-07). Check the draft below against group contract price checks, clinical department allocation and patient-level cost rules. List each problem with the line it affects.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OHS-034 Explain a result

```
Role: you assist the Contract Manager at OmniHealth. Use case: Contract Leakage Detector (AIU-OHS-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OHS-035 Escalate

```
Role: you assist the Contract Manager at OmniHealth. Use case: Contract Leakage Detector (AIU-OHS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

## AIU-OHS-08 Tail Spend Grouper (Recommend)

Owner: Spend Analytics Lead (OHS-R01). Groups tail spend and suggests the channel to manage it.

### PR-OHS-036 Explain

```
Role: you assist the Spend Analytics Lead at OmniHealth. Use case: Tail Spend Grouper (AIU-OHS-08). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OHS-037 Draft

```
Role: you assist the Spend Analytics Lead at OmniHealth. Use case: Tail Spend Grouper (AIU-OHS-08). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the pharmaceutical spend. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OHS-038 Check

```
Role: you assist the Spend Analytics Lead at OmniHealth. Use case: Tail Spend Grouper (AIU-OHS-08). Check the draft below against group contract price checks, clinical department allocation and patient-level cost rules. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OHS-039 Explain a result

```
Role: you assist the Spend Analytics Lead at OmniHealth. Use case: Tail Spend Grouper (AIU-OHS-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OHS-040 Escalate

```
Role: you assist the Spend Analytics Lead at OmniHealth. Use case: Tail Spend Grouper (AIU-OHS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

## AIU-OHS-09 Budget Overrun Alerter (Monitor)

Owner: Budget Owner (OHS-R04). Alerts when committed plus actual spend nears the budget.

### PR-OHS-041 Explain

```
Role: you assist the Budget Owner at OmniHealth. Use case: Budget Overrun Alerter (AIU-OHS-09). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OHS-042 Draft

```
Role: you assist the Budget Owner at OmniHealth. Use case: Budget Overrun Alerter (AIU-OHS-09). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the clinical consumables spend. Mark anything you are unsure of.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OHS-043 Check

```
Role: you assist the Budget Owner at OmniHealth. Use case: Budget Overrun Alerter (AIU-OHS-09). Check the draft below against group contract price checks, clinical department allocation and patient-level cost rules. List each problem with the line it affects.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OHS-044 Explain a result

```
Role: you assist the Budget Owner at OmniHealth. Use case: Budget Overrun Alerter (AIU-OHS-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OHS-045 Escalate

```
Role: you assist the Budget Owner at OmniHealth. Use case: Budget Overrun Alerter (AIU-OHS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

## AIU-OHS-10 Spend Story Drafter (Draft)

Owner: AI Spend Narrative Reviewer (OHS-A03). Drafts the spend story for leaders, labelling scenario and measured figures.

### PR-OHS-046 Explain

```
Role: you assist the AI Spend Narrative Reviewer at OmniHealth. Use case: Spend Story Drafter (AIU-OHS-10). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OHS-047 Draft

```
Role: you assist the AI Spend Narrative Reviewer at OmniHealth. Use case: Spend Story Drafter (AIU-OHS-10). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the equipment spend. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OHS-048 Check

```
Role: you assist the AI Spend Narrative Reviewer at OmniHealth. Use case: Spend Story Drafter (AIU-OHS-10). Check the draft below against group contract price checks, clinical department allocation and patient-level cost rules. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OHS-049 Explain a result

```
Role: you assist the AI Spend Narrative Reviewer at OmniHealth. Use case: Spend Story Drafter (AIU-OHS-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OHS-050 Escalate

```
Role: you assist the AI Spend Narrative Reviewer at OmniHealth. Use case: Spend Story Drafter (AIU-OHS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

## AIU-OHS-11 Price Data Access Checker (Monitor)

Owner: Data Protection Officer (OHS-R11). Lists users with access to supplier prices outside their role.

### PR-OHS-051 Explain

```
Role: you assist the Data Protection Officer at OmniHealth. Use case: Price Data Access Checker (AIU-OHS-11). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OHS-052 Draft

```
Role: you assist the Data Protection Officer at OmniHealth. Use case: Price Data Access Checker (AIU-OHS-11). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the pharmaceutical spend. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OHS-053 Check

```
Role: you assist the Data Protection Officer at OmniHealth. Use case: Price Data Access Checker (AIU-OHS-11). Check the draft below against group contract price checks, clinical department allocation and patient-level cost rules. List each problem with the line it affects.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OHS-054 Explain a result

```
Role: you assist the Data Protection Officer at OmniHealth. Use case: Price Data Access Checker (AIU-OHS-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OHS-055 Escalate

```
Role: you assist the Data Protection Officer at OmniHealth. Use case: Price Data Access Checker (AIU-OHS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

## AIU-OHS-12 Supplier Targeting Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OHS-A04). Checks whether consolidation suggestions fall unfairly on small or diverse suppliers.

### PR-OHS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Targeting Fairness Auditor (AIU-OHS-12). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Targeting Fairness Auditor (AIU-OHS-12). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the clinical consumables spend. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Targeting Fairness Auditor (AIU-OHS-12). Check the draft below against group contract price checks, clinical department allocation and patient-level cost rules. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Targeting Fairness Auditor (AIU-OHS-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Targeting Fairness Auditor (AIU-OHS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
