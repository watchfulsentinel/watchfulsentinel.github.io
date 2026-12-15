---
title: "Lab Notes: A Two-Family Sensitivity Label Taxonomy, Piloted Without Breaking What Exists"
date: 2026-12-08
summary: "Building an Uncontrolled / Controlled (CUI) label taxonomy next to a tenant's existing labels, and publishing it to a pilot group only."
tags: [purview, sensitivity-labels, cui, copilot, govern-ai]
levels: [L2]
series: [Lab Notes]
last_verified: 2026-12-14
ai_assist: "Editor mode. AI drafted this from my lab notes and chat history; I built the labels and policy in my own lab and checked the facts against Microsoft Learn."
---

**TL;DR:** Don't delete labels that are already in use. Build the new taxonomy alongside them, publish it to a pilot group only, exclude that group from the old label policies, and and check which policy sits lowest in the order, because that's the one whose settings win. Labels are the foundation for Copilot data controls later, so get the taxonomy right first.

**Who this is for:** Purview admins and anyone preparing data for Microsoft 365 Copilot. **Prerequisites:** Compliance Administrator or Information Protection Administrator.

## The taxonomy
Two parent labels, seven labels people actually pick. The parent says *what kind of data*; the sub-label says *who can open it*.

| Family | Label | Intent |
|---|---|---|
| Uncontrolled | General | Business data, no encryption |
| | Secured (Any) | Encrypted, any authenticated recipient |
| | Secured (Internal Only) | Encrypted, organization only |
| | Recipients Only | Encrypted, only the people it was sent to |
| Controlled (CUI) | CUI | Controlled Unclassified Information, marked |
| | CUI – Secured (Internal Only) | CUI, encrypted, organization only |
| | CUI – Recipients Only | CUI, encrypted, named recipients only |

I left out S/MIME and caveat labels on purpose: a short list gets used; a long one gets ignored.

## Steps (GA)
1. **Keep the existing labels.** Content is already labelled with them, and a deleted label can't come back. Prefix the new ones so they are easy to tell apart in admin views.
2. **Create the two parents and seven sub-labels** in Purview → Information Protection → Labels, with the encryption and markings above.
3. **Create a pilot group, and make it mail-enabled.** Label policies can be published to Microsoft 365 groups, distribution groups, and mail-enabled or non-mail-enabled security groups ([Learn: create and publish labels](https://learn.microsoft.com/purview/create-sensitivity-labels)). But for labels that apply encryption, Azure Rights Management doesn't support non-mail-enabled security groups, so the publishing scope doesn't decide who can open protected content. A mail-enabled security group works for both jobs.
4. **Publish** the new labels in their own label policy, scoped to the pilot group.
5. **Exclude the pilot group from the existing label policies only**, not from every Purview policy. An exclusion wins over an inclusion, so overlapping memberships don't matter.
6. **Check the label policy order.** When a user is in more than one label policy, the settings from the policy at the **bottom** of the list (the highest order number) win ([Learn: label policy priority](https://learn.microsoft.com/purview/sensitivity-labels#label-policy-priority-order-matters)). Because the pilot group is excluded from the old policies, there's no conflict here. If memberships ever overlap, place the policy whose default label and settings should win lower in the list.

## Verify
- The policy's review page lists both parents and all seven sub-labels, scoped to the pilot group.
- After the policy replicates, a pilot user sees the new labels in Word and Outlook; a non-pilot user still sees the old ones.

## Why this matters for AI
Copilot respects the permissions that labels apply. A clear, small taxonomy is what later lets you exclude CUI from Copilot processing with a DLP policy and report on it in DSPM for AI. That is my next lab in this series.

*Corrected December 14, 2026: step 6 originally said to move the pilot policy to the top of the list. The policy with the highest order number (at the bottom) wins. Step 3 now explains why the pilot group should be mail-enabled.*
