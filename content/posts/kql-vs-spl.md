---
title: "KQL vs SPL: One Query, Two Languages"
date: 2026-12-22
summary: "If you know KQL from Defender or Sentinel and need Splunk's SPL (or the other way round), here's the translation table, the gotchas, and a side-by-side Copilot usage query."
tags: [kql, splunk, spl, hunting, sentinel, defender-xdr, copilot]
levels: [L2, L3]
ai_assist: "Editor mode. AI drafted this from my private cheat sheet and checked the syntax against Microsoft Learn and Splunk documentation; I reviewed and edited it. The queries are syntax-checked but not yet lab-tested. I'll update this note once they are."
---

**TL;DR:** KQL (Kusto Query Language, used in Microsoft Defender XDR and Sentinel) and SPL (Splunk's Search Processing Language) do the same job with different words. `summarize` is `stats`, `extend` is `eval`, `project` is `table`. The table below covers most daily hunting.

**Who this is for:** analysts who know one language and need the other. **Prerequisites:** basic comfort with one of the two.

## Explain it simply

Both languages work like an assembly line. Data enters at the top, and each step (each `|` pipe) filters, reshapes or counts it before passing it on. Learn the line once, and switching languages is mostly vocabulary.

## The translation table

| You want to | KQL | SPL |
|---|---|---|
| Pick the data | `CloudAppEvents` | `index=<your index> sourcetype=o365:management:activity` |
| Time range | `where Timestamp > ago(24h)` | time picker, or `earliest=-24h` |
| Filter | `where ActionType == "X"` | `Operation=X` on the first line |
| Choose columns | `project a, b` | `\| table a b` |
| New column | `extend x = ...` | `\| eval x=...` |
| Group and count | `summarize count() by a` | `\| stats count BY a` |
| Distinct count | `dcount(x)` | `dc(x)` |
| List of values | `make_set(x)` | `values(x)` |
| Time buckets | `summarize count() by bin(Timestamp, 1h)` | `\| timechart span=1h count` |
| Sort | `sort by n desc` | `\| sort - n` |
| Top N by a value | `top 10 by n desc` | `\| sort - n \| head 10` |
| Just limit rows | `take 10` | `\| head 10` |
| Parse JSON | `parse_json(x)` | `\| spath` |
| Expand an array | `mv-expand` | `\| mvexpand` |
| Regex extract | `extract()` | `\| rex` |

One trap in that table: KQL's `take` returns *any* 10 rows, not the top 10. If you want the biggest values, use `top`.

## Gotchas that cost me time

- **SPL field names are case-sensitive:** `UserId` isn't `userid`.
- **Field names with dots or special characters need single quotes** inside SPL `eval` and `where`: `'CopilotEventData.AppHost'`. Double quotes make it a string.
- **Time zones differ:** KQL data is stored and filtered in UTC. Splunk displays times in your user profile's time zone. Check both before you compare results.
- **`stats` and `summarize` both drop** every field you didn't group by.
- **Your Splunk index name is local.** The add-on writes Microsoft 365 audit events with the sourcetype `o365:management:activity`, but the index is whatever your admin chose when setting up the input.

## Try it: Microsoft 365 Copilot usage by app

Both queries answer the same question: in the last 24 hours, which apps did people use Copilot in, how many interactions, and how many distinct users?

**1. Run the KQL version** in Defender XDR advanced hunting:

```kusto
CloudAppEvents
| where Timestamp > ago(24h) and ActionType == "CopilotInteraction"
| extend AppHost = tostring(RawEventData.CopilotEventData.AppHost)
| summarize interactions = count(), users = dcount(tostring(RawEventData.UserId)) by AppHost
| sort by interactions desc
```

*Verify:* `AppHost` shows values such as `Word`, `Teams`, `Outlook` or `BizChat`. If it's empty, open one row's `RawEventData` and check the field path in your tenant.

**2. Run the SPL version** in Splunk with the Microsoft 365 add-on:

```spl
index=<your index> sourcetype=o365:management:activity Operation=CopilotInteraction
| spath path=CopilotEventData.AppHost output=AppHost
| stats count AS interactions dc(UserId) AS users BY AppHost
| sort - interactions
```

*Verify:* the app list matches the KQL results for the same window. Small differences usually come from ingestion delay or the time zone gotcha above.

## Go deeper

- The Copilot audit record, including `AppHost` and its possible values, is documented in Microsoft Purview's audit documentation.
- Splunk's equivalent of a KQL `let` statement or saved function is a **search macro**.
- **Next:** which files and sites Copilot read, and for whom: an oversharing hunt in both languages.

**Sources:** [Audit logs for Copilot and AI applications (Microsoft Learn)](https://learn.microsoft.com/en-us/purview/audit-copilot) · [CloudAppEvents table (Microsoft Learn)](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-cloudappevents-table) · [spath command (Splunk)](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/10.0/search-commands/spath) · [Source types for the Splunk Add-on for Microsoft Office 365](https://splunk.github.io/splunk-add-on-for-microsoft-office-365/Sourcetypes/)
