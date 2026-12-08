---
title: "Lab Notes: Cloud Sync and Group-Based Licensing Without the Exchange Schema"
date: 2026-12-08
summary: "Syncing two on-premises users into Entra with Cloud Sync, then licensing them with a dynamic group. Four things went wrong; here is each one and its fix."
tags: [entra, cloud-sync, licensing, dynamic-groups, identify]
levels: [L2]
series: [Lab Notes]
last_verified: 2026-12-08
ai_assist: "Editor mode. AI drafted this from my lab notes and chat history; I ran every step in my own lab and checked the facts against Microsoft Learn."
---

**TL;DR:** Installing the Cloud Sync agent is only half the job; you also create a configuration in Entra. Scope it to the **OU**, not a user. Provision on demand ignores your scope, so it can hide a scoping mistake. For licensing, a dynamic group on `companyName` works for both synced and cloud-only users, even on a domain controller without the Exchange schema.

**Who this is for:** admins connecting Active Directory to Entra for the first time. **Prerequisites:** a domain controller, Hybrid Identity Administrator in Entra, Entra ID P1 for dynamic groups.

## What I built
- The Entra provisioning agent on the DC, and a Cloud Sync configuration scoped to two lab OUs (users and workstations).
- A dynamic security group that grants a Microsoft 365 licence:
  ```
  (user.companyName -eq "<your value>") -and (user.userType -eq "Member") -and (user.accountEnabled -eq true)
  ```
  `companyName` and `userType` are both supported rule properties, and the `userType` clause is Microsoft's own way to keep guests out ([Learn: dynamic membership rules](https://learn.microsoft.com/entra/identity/users/groups-dynamic-membership)).

## Verify
- Entra → Cloud sync → your configuration shows **Healthy**.
- The synced users appear in Entra with the right sign-in name and **Company name**.
- The group's **Members** tab lists them, and each user's **Licenses** page shows the licence as *Inherited*.

## What broke and the fix
1. **"Agent installed, nothing in Entra."** The agent only registers the server. Create and enable a configuration in the Entra admin center.
2. **A full sync removed the user that provision on demand had just created.** My scoping filter held that user's own distinguished name instead of the OU. Microsoft says on-demand provisioning doesn't apply scoping filters, so it worked anyway and hid the mistake ([Learn: on-demand provisioning](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-on-demand-provision)). Fix: scope to `OU=Users,OU=Lab,DC=...`.
3. **No `extensionAttribute10` in ADUC.** Those attributes only exist after the Exchange schema extension, which a plain lab DC doesn't have. I switched the rule to `companyName`, which has a normal field in both ADUC and Entra and syncs by default.
4. **"Provisioning quarantined."** Cloud Sync quarantines a job when most calls keep failing. Fix the cause, then clear the quarantine or restart provisioning ([Learn: troubleshoot Cloud Sync](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/how-to-troubleshoot)). After that my users still took a while to show up: that was just propagation.

## Guardrails worth keeping
- Changing the attribute removes the licence. When moving someone between tiers, add the new group first, then remove the old.
- Whoever can edit the attribute hands out licences, so lock down write access to it.
- Dynamic groups need Entra ID P1 for each member.
