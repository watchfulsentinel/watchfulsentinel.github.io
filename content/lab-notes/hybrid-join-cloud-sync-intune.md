---
title: "Lab Notes: Hybrid Join with Cloud Sync, Then Intune Auto-Enrolment"
date: 2026-12-08
summary: "Getting a domain-joined Windows PC hybrid joined through Entra Cloud Sync and enrolled in Intune by Group Policy, including the JoinNotFound result and the 0xcaa10001 enrolment error."
tags: [entra, intune, hybrid-join, cloud-sync, conditional-access, identify]
levels: [L3]
series: [Lab Notes]
last_verified: 2026-12-08
ai_assist: "Editor mode. AI drafted this from my lab notes and chat history; I ran every step in my own lab and checked the facts against Microsoft Learn."
---

**TL;DR:** Hybrid join with Cloud Sync is three moves: point the forest at your tenant with an SCP, turn on device sync, and let the PC register itself. `dsregcmd /status` is the source of truth, not ADUC. Group Policy auto-enrolment then runs silently in the background, so a Conditional Access policy that wants MFA will break it with `0xcaa10001`.

**Who this is for:** engineers who already sync users and now want devices managed. **Prerequisites:** Cloud Sync for users working, provisioning agent 1.1.1107 or later, Enterprise Admin for the SCP step, Intune licences for the users.

## Part 1: hybrid join (device sync is Preview)
1. **SCP:** run Microsoft's SCP configuration on the DC with your tenant's primary `onmicrosoft.com` domain (unless federated) and tenant ID. Replace every placeholder, angle brackets included: PowerShell treats `<` as a reserved operator.
2. **Device sync:** in your Cloud Sync configuration, add the workstations OU and turn on device sync ([Learn: device sync with Cloud Sync, Preview](https://learn.microsoft.com/entra/identity/hybrid/cloud-sync/device-sync)).
3. **The PC registers itself:** restart it or run the **Automatic-Device-Join** task (Task Scheduler → Microsoft → Windows → Workplace Join).

**Verify:** `dsregcmd /status` shows `AzureAdJoined : YES`, `DomainJoined : YES`, your tenant ID and `DeviceAuthStatus : SUCCESS`. Signed in as a synced user, `AzureAdPrt : YES` ([Learn: dsregcmd](https://learn.microsoft.com/entra/identity/devices/troubleshoot-device-dsregcmd)).

## Part 2: Intune auto-enrolment (GA)
1. In Intune, set the MDM user scope to include your test users, and keep MAM user scope at **None**.
2. GPO on the PC's OU: Computer Configuration → Policies → Administrative Templates → Windows Components → MDM → **Enable automatic MDM enrollment using default Microsoft Entra credentials**, set to **User Credential**.
3. `gpupdate /force`, sign in as the user, wait. The scheduled task retries every five minutes for a day.

**Verify:** Event Viewer → DeviceManagement-Enterprise-Diagnostics-Provider → Admin shows **event 75** (*Auto MDM Enroll: Succeeded*), and the PC appears in Intune ([Learn: troubleshoot auto-enrolment](https://learn.microsoft.com/troubleshoot/mem/intune/device-enrollment/troubleshoot-windows-auto-enrollment)).

## What broke and the fix
| Symptom | What it meant | Fix |
|---|---|---|
| Provision on demand for the device: `ResourceNotFound` | Wrong DN, or I used the User tab | Copy the DN from ADUC (Advanced Features on) and use the **Device** tab |
| Provision on demand: `SkipReason: JoinNotFound` | The PC hadn't finished its side of the join yet | Run Automatic-Device-Join, wait, check `dsregcmd` |
| `userCertificate` still empty in ADUC | A stale view | Trust `dsregcmd /status` |
| Azure Bastion won't accept `DOMAIN\user` | Bastion wants a UPN | Sign in with the UPN; add the user to Remote Desktop Users |
| **Event 76**, `0xcaa10001` | The silent token request needed user interaction. The user's sign-in log showed three Conditional Access policies requiring MFA, and the user had no MFA method. A fourth policy blocked registering security info from that PC, so the user couldn't fix it alone *(my diagnosis; Learn doesn't document this code)* | Temporarily exclude the test group from those four policies, let enrolment run (event 75), register Microsoft Authenticator for the user, then remove the exclusions |

**Lesson for production:** any CA policy that forces MFA or a compliant device on *all cloud apps* can block background enrolment, and a policy that limits where users register MFA can stop them fixing it. Plan the order: register MFA, enrol, then enforce compliance. If you need an exclusion, keep it short and write down every policy you touched so you can put it back.
