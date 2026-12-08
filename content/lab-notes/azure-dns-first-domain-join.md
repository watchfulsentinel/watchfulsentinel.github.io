---
title: "Lab Notes: Azure VNet DNS and Your First Domain Join"
date: 2026-12-08
summary: "My Windows client in Azure couldn't find the domain controller sitting in the same subnet. The cause was DNS, and the fix takes five minutes once you know where to look."
tags: [azure, active-directory, dns, identify]
levels: [L2]
series: [Lab Notes]
last_verified: 2026-12-08
ai_assist: "Editor mode. AI drafted this from my lab notes and chat history; I ran every step in my own lab and checked the facts against Microsoft Learn."
---

**TL;DR:** A domain controller (DC) in an Azure VNet does nothing for name resolution until you tell the VNet to use it. Set the VNet's DNS servers to the DC's private IP, renew the DHCP lease on each VM, and add `168.63.129.16` as a forwarder on the DC so the internet still resolves.

**Who this is for:** admins building a hybrid identity lab in Azure. **Prerequisites:** a DC VM and a Windows client VM in the same VNet.

## The symptom
The client and the DC sat in the same subnet. Joining the client to the domain failed with "can't find the domain". `nslookup` showed the reason: the client was asking Azure's own DNS (`168.63.129.16`), which returned a **public internet address** for my lab's domain name. I had picked a name I don't own, and someone else does.

## Why it happens
By default every VM in a VNet uses Azure-provided DNS. Azure DNS has never heard of your private Active Directory domain, so a domain join can't find a DC. Microsoft's design is the reverse: the DC answers for its own domain and forwards everything else to Azure through the virtual IP `168.63.129.16` ([Learn: name resolution in Azure VNets](https://learn.microsoft.com/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances)).

## The fix (GA)
1. **Give the DC a static private IP** (VM → Networking → network interface → IP configurations).
2. **VNet → DNS servers → Custom**, enter only the DC's IP, and **Save**.
3. **Renew the lease on each VM**: `ipconfig /renew`, or restart the VM from the Azure portal. Microsoft says to renew the DHCP lease after any DNS change, and not to edit DNS inside the VM's network adapter, because Azure can overwrite it.
4. **On the DC, DNS Manager → server → Properties → Forwarders → add `168.63.129.16`.** Microsoft also recommends raising the forwarding timeout above four seconds for Windows DNS servers.

## Verify
- `ipconfig /all` on the client shows the DC's IP under **DNS Servers**.
- `nslookup <your AD domain>` is answered by the DC and returns its private IP.
- Then join: Settings → System → About → Domain or workgroup.

## What broke
- **The lease still showed the old DNS.** I changed the VNet but hadn't renewed or restarted, so the client kept Azure DNS.
- **After the fix, a Linux VM in the same VNet couldn't reach the internet.** Same root cause: no forwarder on the DC yet.

**Lesson:** name your lab forest with a domain you own, or a reserved name. A real public domain hides mistakes like this one.
