---
title: "Part 1: Brand Your Microsoft 365 Tenant (and Verify It with PowerShell)"
date: 2026-12-04
summary: "Put your brand on the sign-in page, the Microsoft 365 top bar, the Copilot Chat footer and encrypted email, then prove it worked with PowerShell. Includes the five things that tripped me up."
tags: [m365, entra, purview, message-encryption, copilot, powershell, branding]
levels: [L1, L2]
series: [M365 Ground Zero]
last_verified: 2026-12-04
weight: 1
ai_assist: "Editor mode. AI drafted this from our working session and my lab-run notes; I configured and verified each step in my lab tenant."
next: { title: "Back to the roadmap", url: "/m365-ground-zero/" }
---

**TL;DR:** Branding a tenant takes about an hour and touches four places: the **Entra sign-in page**, the **Microsoft 365 top bar**, the **Copilot Chat footer**, and **Purview encrypted email**. It isn't decoration: a consistent brand helps users recognize real company sign-in pages and real secure messages, which makes phishing look wrong. Verify encrypted email with `Get-OMEConfiguration`, and always test with a *new* message.

**Who this is for:** new and practicing Microsoft 365 admins. **Prerequisites:** Global Administrator (or Organizational Branding Administrator for Entra), the Exchange Online PowerShell module, and your logo files.

## Explain it simply

Think of your tenant as a building. Branding is the sign on the door and the badge on the security guard. People trust what they recognize, and attackers count on users not noticing when a fake page looks slightly off. A consistent, familiar look on every sign-in page and secure message is a small, cheap trust signal.

**For an executive, in one line:** *"Our sign-in pages and encrypted emails now carry our brand, so staff and customers can spot fakes more easily, at no added cost."*

## What you need first: one logo, several shapes

Each surface wants a different size, so make a small kit once and reuse it:

| Surface | Shape | Size and limits |
|---|---|---|
| Entra sign-in: banner logo | Short and wide | 245 × 36 px PNG or JPG |
| Entra sign-in: square logo | Square (light and dark) | 240 × 240 px |
| Microsoft 365 top bar | Short and wide | SVG is resized to 24 px tall; PNG, JPG or GIF fit within 200 × 48 px; uploads under 10 KB |
| Copilot Chat footer | Small, light and dark versions | PNG, SVG, JPG or GIF, up to 10 KB |
| Encrypted email (Purview) | Small rectangle | Ideally 170 × 70 px and under 40 KB |

**Design tips that saved me rework:**

- **At very small sizes, split the name over two lines.** At 170 × 70, "Watchful" over "Sentinel.com" kept the letters about 16 px tall; on one line they would be about 11 px.
- **Drop small taglines at small sizes.** If a word ends up under about 9 px tall, nobody can read it.
- **Make light and dark versions.** A logo with white text disappears on a white preview, and navy text disappears on a dark theme.

## 1. Entra sign-in page

1. Sign in to the Microsoft Entra admin center as an Organizational Branding Administrator.
2. Go to **Entra ID → Custom branding → Company branding**, and edit the default sign-in experience.
3. Add the favicon, background image (or color), banner logo and square logos. Add sign-in page text if you want a short notice for users.
4. Save, then open a private browser window and start a sign-in to see it.

**Verify (optional, read-only):**

```powershell
Connect-MgGraph -Scopes "Organization.Read.All"
$org = Get-MgOrganization
Get-MgOrganizationBranding -OrganizationId $org.Id |
  Format-List BackgroundColor, SignInPageText, BannerLogoRelativeUrl, SquareLogoRelativeUrl
```

## 2. Microsoft 365 top bar (custom theme)

1. Microsoft 365 admin center → **Settings → Org Settings → Organization profile → Custom themes**. Open **Default Theme** (it applies to everyone).
2. **Logos tab:** the logo can be a URL or, for the default theme only, an uploaded file. A URL must use **HTTPS** and allow **anonymous access**. I host mine on this website, which works well. Set the **on-click link** to your website; otherwise the logo links to the Microsoft 365 home page.
3. **Colors tab:** navigation bar color, text and icon color, and an accent color used for links and buttons on white backgrounds.
4. Save, then check microsoft365.com in a private window.

My settings: bar `#0B1F3A` (navy), text and icons `#FFFFFF`, accent `#1F6FEB`.

> **Gotcha:** the Logos tab previews the logo on **white**. A white-text logo looks almost invisible there, even though it's perfect on a navy bar. My fix was a version with a navy badge behind it: it blends into the navy bar and still reads on white.

There's no PowerShell check for the theme that I rely on, so verify it visually.

## 3. Copilot Chat footer

In the same theme, the **Copilot Chat** tab adds your logo to the footer of the Copilot Chat home page, so users can confirm they're in their organization's managed Copilot.

- Upload a **light theme** and a **dark theme** logo (up to 10 KB each).
- **Destination URL:** your website or intranet.
- **Footer label:** *Approved by*, *Provided by*, *Managed by*, or no label. I chose **Managed by**: it says "IT-managed and trusted" in two words.

> **Gotcha:** set this on the **Default Theme**. A *group* theme only applies to the Microsoft 365 Groups assigned to it.

## 4. Purview encrypted email

Branding for Microsoft Purview Message Encryption is done in Exchange Online PowerShell. It controls the logo, background color and text in the encrypted email notice and the portal where recipients read the message.

```powershell
Connect-ExchangeOnline

# 1. See which templates exist
Get-OMEConfiguration | Select-Object Identity

# 2. Apply logo, color and text (one line avoids backtick copy-paste problems)
$logo = "C:\Users\<you>\Downloads\ome-logo-light-170x70.png"
Set-OMEConfiguration -Identity "OME Configuration" -Image ([System.IO.File]::ReadAllBytes($logo)) -BackgroundColor "#DCE6F2" -IntroductionText "has sent you a secure message." -ReadButtonText "Read the secure message" -EmailText "This message was encrypted to protect your information." -PortalText "Secure message portal" -DisclaimerText "This message and any attachments are intended only for the named recipient. If you received it in error, please delete it and notify the sender."

# 3. Verify what was saved
Get-OMEConfiguration -Identity "OME Configuration" |
  Format-List BackgroundColor, IntroductionText, ReadButtonText, EmailText, PortalText, DisclaimerText, @{n='LogoBytes';e={$_.Image.Length}}

# 4. Which template do your encryption rules use?
Get-TransportRule | Where-Object { $_.ApplyOME -or $_.ApplyRightsProtectionTemplate } |
  Format-Table Name, ApplyRightsProtectionCustomizationTemplate
```

**Choosing the background color:** you can't change the text color, so keep the background light. Microsoft's dark notice text and blue links need contrast. A pale tint of your brand color (I use `#DCE6F2`) frames the logo and tints the "Read" button without hurting readability.

**What you'll see:** the color fills the header band and the button; your text replaces Microsoft's defaults in the notice, button, disclaimer and portal.

## What broke, and how I fixed it

1. **"Could not find a part of the path."** I used an example folder that didn't exist. Find the real file with `Get-ChildItem $env:USERPROFILE -Recurse -Filter "*170x70*.png"`, or Shift + right-click it → **Copy as path**.
2. **Multi-line commands that half-run.** A space after a line-ending backtick breaks the line continuation, and only the first line runs. Use one long line, or a script.
3. **"My text didn't change."** `Get-OMEConfiguration` showed every value saved. Branding is cached and each message keeps the branding it was sent with. Wait, then send a **new** encrypted test.
4. **Logo invisible in the admin preview.** See the badge tip in section 2.
5. **Wrong theme.** I first configured the Copilot Chat footer in a *group* theme. Use the Default Theme for everyone.

## Run it

- **After any rebrand:** update all four surfaces together, then run the verification commands above.
- **Quarterly:** sign in from a private window and send yourself one encrypted test, so you'd notice if something reset.
- **New tenant?** Script it once and reapply in minutes. Saving the logo kit and commands is exactly what made this repeatable.

## Go deeper

- **Phishing resistance:** branding helps users spot fakes, but it isn't a control by itself. Pair it with phishing-resistant MFA (Phase 1 of this track).
- **Multiple brands:** with Advanced Message Encryption you can create several encryption templates and choose between them with mail flow rules, for example one per department.
- **Governance:** treat brand settings like configuration. Record them (colors, file names, text) so changes go through your normal change process.

**Sources:** [Microsoft Entra company branding](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-customize-branding) · [Customize the Microsoft 365 theme](https://learn.microsoft.com/en-us/microsoft-365/admin/setup/customize-your-organization-theme) · [Brand encrypted messages](https://learn.microsoft.com/en-us/purview/add-your-organization-brand-to-encrypted-messages) · [Set-OMEConfiguration](https://learn.microsoft.com/en-us/powershell/module/exchange/set-omeconfiguration)
