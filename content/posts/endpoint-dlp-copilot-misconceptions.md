---
title: "Endpoint DLP and Copilot: 2 Misconceptions I Keep Seeing"
date: 2026-12-08
summary: "There's no separate Purview agent, and Endpoint DLP isn't what keeps Copilot away from labeled files. Here's what each control actually does."
tags: [purview, dlp, endpoint-dlp, copilot, sensitivity-labels, sc-401]
levels: [L2]
series: [Cert Journal]
last_verified: 2026-12-08
ai_assist: "Editor mode. AI drafted this from my notes and checked each claim against Microsoft Learn; I reviewed and edited it."
---

**TL;DR:** Three controls get mixed up when organizations prepare for Microsoft 365 Copilot. **Endpoint DLP** watches what people do with sensitive data on their devices. **Sensitivity labels with encryption** decide what Copilot can open for a user. A **DLP policy for the Microsoft 365 Copilot location** keeps Copilot from processing labeled content. You usually want all three, but each one solves a different problem.

**Who this is for:** admins and architects planning data protection for Copilot. **Prerequisites:** basic familiarity with Microsoft Purview sensitivity labels and DLP.

## Explain it simply

Think of a secure office. Badges (labels with encryption) decide which rooms a person, and their AI assistant, can enter. A rule for the assistant (the Copilot DLP policy) says "even in rooms you can enter, don't read anything stamped Confidential." The guard at the exit (Endpoint DLP) checks what people carry out: to a USB stick, a printer, or a website.

## Misconception 1: "Endpoint DLP needs a separate Purview agent"

There's no separate Purview agent to roll out. Devices are onboarded with a configuration package, and if you've already deployed Microsoft Defender for Endpoint, those devices are already there.

**How onboarding actually works:**

1. In the Microsoft Purview portal, go to **Settings → Device onboarding → Devices** and select **Turn on device onboarding**. The other options stay unavailable until you do.
2. Devices already onboarded to Defender for Endpoint appear in the device list. There's no need to onboard them again.
3. For other devices, download the onboarding package and deploy it with Intune, Group Policy, Configuration Manager, or the local script (meant for testing on a few machines). There's also a package option for VDI.
4. **Windows servers:** Endpoint DLP isn't enabled for servers by default, even after onboarding. Turn on Endpoint DLP support for onboarded servers separately.

**Supported devices** include Windows 10 (1809 and later), Windows 11, Windows Server 2019 and later, and the three latest macOS versions. Domain controllers and Server Core installations aren't supported.

## Misconception 2: "You need Endpoint DLP to stop Copilot from using labeled content"

You don't. Endpoint DLP protects data leaving a device; it doesn't govern what Copilot reads. Two other controls do:

| Situation | What controls Copilot |
|---|---|
| The label **applies encryption** | Copilot checks the user's usage rights. The user needs both **View** and **Extract** rights for Copilot to summarize the content. Without Extract, Copilot can only point to the item. |
| The label **doesn't encrypt** | Copilot can use any content the user can access. To exclude it, create a **DLP policy scoped to the Microsoft 365 Copilot location** with the condition *Content contains → Sensitivity labels* and the action that prevents Copilot from processing the content. |

Two details worth knowing about the Copilot DLP policy:

- An excluded item isn't processed or summarized, but **it can still appear as a citation** in the response.
- Blocking **prompts** that contain sensitive information types is still in **preview** as of December 2026.

## What I'd recommend

1. **Start Endpoint DLP in audit mode** on a pilot group. Review a few weeks of activity in Activity Explorer before you block anything.
2. **Decide which labels should encrypt**, and review their usage rights before rolling out Copilot. Labels without Extract limit what Copilot can do.
3. **Add a Copilot DLP policy** for your most sensitive labels.
4. **Government clouds:** feature availability and licensing can differ from commercial. Check your cloud before you plan around any of these.

## Go deeper

- Pair this with an oversharing review of SharePoint and OneDrive. Copilot only shows what users can already access, so fixing access is the foundation.
- This is core material for the **SC-401** exam (Information Security Administrator).

**Sources (Microsoft Learn):** [Learn about Endpoint DLP](https://learn.microsoft.com/en-us/purview/endpoint-dlp-learn-about) · [Onboard devices](https://learn.microsoft.com/en-us/purview/device-onboarding-overview) · [DLP for the Microsoft 365 Copilot location](https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about) · [Information protection considerations for Microsoft 365 Copilot](https://learn.microsoft.com/en-us/purview/ai-m365-copilot-considerations) · [How Copilot works with sensitivity labels and encryption](https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-architecture-data-protection-auditing)
