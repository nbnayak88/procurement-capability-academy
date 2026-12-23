# Urgent Purchase, Missing Acceptance Record

**Procurement Thursday · Week 5 · 2027-01-28 · PROC05 Origin Story · Autonomous Procure-to-Pay**

![Urgent Purchase, Missing Acceptance Record](week-05-PROC05-origin-story.png)

## 1. The Story
- A turnaround team asked for a maintenance service after the work had already started.
- Requisition, PO, service acceptance and invoice each carried a different reference.
- The supplier wanted immediate payment, and nobody could show what was delivered.

## 2. Who Is in the Room
- OmniVerse Energy: Wei Zhang, Chief Supply Chain and Procurement Officer, leads.
- Michael Reed, Group Chief Financial Officer, is the counterpart.
- Wei asks what was authorised and delivered. Michael asks what evidence backs the liability.

## 3. The Decision
- Link request, order, acceptance and invoice to one business reference.
- Route after-the-fact requests through a recorded exception, never a quiet backdate.
- Use the right receipt or service acceptance gate; payment release stays with Finance.

## 4. The Smallest Useful Architecture
Request service → Approve spend → Place order → Accept delivery → Validate invoice → Hand off payable

A PO or a timesheet does not prove the service was accepted.

## 5. Keep These Distinct
| Idea | Meaning |
|---|---|
| Buying authority | Who may commit spend, and how much |
| Purchase order | The commitment sent to the supplier |
| Service entry | Confirms the work was done, accepted |
| Exception | A recorded route for late requests |

## 6. Who Owns What
| Owner | Responsibility |
|---|---|
| Procurement | Buying commitment and the PO |
| Receiving owner | Confirm delivery or service |
| AP team | Validate invoice to evidence |
| Treasury | Approve the bank release |

## Works in Any System. SAP as the Example
| Capability | Any platform | SAP example |
|---|---|---|
| Guided requisition | Request approved by spending authority | SAP Ariba Buying: guided buying requisition |
| Service acceptance | Receipt or service entry before invoice | SAP S/4HANA: service entry sheet |
| Invoice matching | Match invoice to order and acceptance | SAP Ariba Invoicing: invoice exceptions |

## 7. Three Tabletop Tests
| Test | What happens | Expected result |
|---|---|---|
| T01 | Invoice arrives but service acceptance is missing | Acceptance held; authorised service owner identified before payment |
| T02 | Invoice amount exceeds the approved scope | Variance shown; authorised change or exception sought, no silent pass |
| T03 | Supplier resends the same invoice or PO | Linked to the existing reference; no duplicate obligation created |

## 8. Key Takeaways
| Idea | Why it matters |
|---|---|
| One reference | Trace from need to payable |
| Evidence gate | Pay only for accepted work |
| Open exceptions | Late requests stay visible |

**Remember:** Fast documents are not proof. Pay only for what was authorised and accepted, under one reference. Ask: Who accepted this service, and where is that evidence recorded?

**Interview tip:** If asked, "How do you handle retrospective POs?", say you route them through a recorded exception and still require service acceptance before payment.

## LinkedIn post

```
The work had started. The PO came later. The supplier wanted paying today.

• Carry one business reference from request to invoice
• Require receipt or service acceptance before the invoice clears
• Treat after-the-fact requests as recorded exceptions

SAP is my worked example here. The pattern works in any platform.

How does your team handle POs raised after the work has already started?

Stream hub link in the first comment. Fictional OmniVerse case, not tenant-tested.
```

Scope of the SAP example: SAP Ariba Buying and Invoicing with SAP S/4HANA (service entry, invoices)

Fictional OmniVerse Energy case. Illustrative, not tenant-tested. SAP is one example; the pattern is vendor neutral.
