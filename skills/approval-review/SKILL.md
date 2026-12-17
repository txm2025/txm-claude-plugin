---
name: approval-review
description: "Goes through the invoices and purchase orders waiting for the user's approval in TXM and checks each one: amount against order and budget, supplier, warning signs, and which look fine. The approval itself happens in TXM. Use when someone asks \"what should I approve\", \"check my invoices\", \"anything unusual in the invoices\" or \"is this invoice right\"."
---

# Approval review

1. `laes__venter-paa-godkendelse`: the queue at the user's step, with the review (fine / warning sign + reason).
2. For an invoice the user asks about, or one with a warning: `laes__bilag-tjek` (lines against the order and
   price agreement) and `laes__projekt-budget` for the project.
3. Report a table: supplier, amount excl. VAT, project, verdict (looks fine / check) and the reason in a few words.

Approval is never done from Claude. If the user wants the ones that look fine approved, use
`txm_approvals_proposals` with exactly those ids: it saves one proposal, which the user approves in TXM (the bell or
TXM Chat). Say clearly that it is waiting, not done.

Amounts: give them as TXM does (DKK, excl. VAT unless stated). Never round a number you report as exact.
