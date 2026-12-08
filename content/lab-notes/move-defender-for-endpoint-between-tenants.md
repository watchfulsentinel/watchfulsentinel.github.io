---
title: "Lab Notes: Moving Servers to a New Defender Tenant (and Turning On Defender for Identity)"
date: 2026-12-08
summary: "Offboarding two Azure VMs from one Defender for Endpoint tenant and onboarding them to another, then letting Defender for Identity activate itself on the domain controller."
tags: [defender-for-endpoint, defender-for-identity, onboarding, defend]
levels: [L2]
series: [Lab Notes]
last_verified: 2026-12-08
ai_assist: "Editor mode. AI drafted this from my lab notes and chat history; I ran every step in my own lab and checked the facts against Microsoft Learn."
---

**TL;DR:** Turn off whatever onboarded the servers first (Defender for Servers on the Azure subscription), then offboard, then onboard with the new tenant's package. Don't trust either portal to tell you where a device reports: check the **OrgId** in the registry. Defender for Identity can then switch itself on for a domain controller that is already in Defender for Endpoint.

**Who this is for:** admins consolidating labs or tenants. **Prerequisites:** Security Administrator in both tenants, Windows Server 2019 or later on the domain controller.

## Steps
1. **Stop the old tenant from re-onboarding.** If the VMs were onboarded through Defender for Cloud, turning off Defender for Servers on the subscription offboards eligible servers automatically ([Learn: offboard devices](https://learn.microsoft.com/defender-endpoint/offboard-machines)).
2. **Offboard** each VM with the old tenant's offboarding package if it's still reporting.
3. **Onboard** each VM with the new tenant's local script. Download it from inside the VM in a private browser window, and check the tenant name before you download.
4. **Test detection** with the test command from the new tenant's onboarding page.
5. **Defender for Identity:** in the Defender portal, open the identity **Advanced features** settings and turn on **Automatic sensor v3.x activation** ([Learn: activate the sensor](https://learn.microsoft.com/defender-for-identity/deploy/activate-sensor)). It activates on eligible servers already onboarded to Defender for Endpoint. For domain controllers, Learn doesn't mark it Preview; only non-DC servers (AD FS, AD CS, Entra Connect) are Preview as of December 2026.

## Verify
- `HKLM\SOFTWARE\Microsoft\Windows Advanced Threat Protection\Status`: **OnboardingState = 1**, **OrgId** matches the new tenant, **LastConnected** is recent.
- New tenant → Assets → Devices lists both VMs. In my lab this took about three hours.
- The Defender for Identity **Sensor management** page shows the DC as **Running**.

## What broke
- **"Not showing after five minutes."** Normal. Give it hours, and check the registry instead of refreshing the portal.
- **Still listed in the old tenant, offboarding download greyed out.** Also normal: an offboarded device turns *inactive* after seven days, and its profile can stay in inventory for up to 180 days.
- **The DC wasn't in Sensor management at first.** It only appears once Defender for Endpoint has identified it as a domain controller. Learn says the first activation can take up to an hour to show as Running. Mine took longer, so check back the next day before troubleshooting.
