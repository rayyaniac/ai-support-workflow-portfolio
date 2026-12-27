![AI-Powered Support & Workflow Automation Suite by Mohammed Rayyan T — Claude AI, Salesforce and EHR support](assets/header.svg)

I built **two Claude Skills covering four support workflows**. Support Sidekick handles live troubleshooting, in-depth research and follow-up preparation. Case Documentation turns a pasted call transcript into structured notes for review.

[Read the eight-page guide · The missing appointment (PDF)](Support-Sidekick-Demonstration-Guide.pdf)

[Support Sidekick](#support-sidekick) · [Case Documentation](#case-documentation) · [Separate analytics report](#individual-support-performance-analytics)

## Results from my own support work

**10 teammates adopted my AI-assisted workflows.** The timings below are my own estimates for each task. They measure the work described in each row, excluding the rest of the call or case lifecycle.

![Before and after task times in minutes. The table below gives the full ranges.](assets/timing.svg)

| Task | Before | With AI assistance |
| --- | ---: | ---: |
| Deep case research | 30 min | 3–4 min |
| Case documentation | 3–4 min | Within 1 min |
| Live troubleshooting assistance | 3 min | Within 1 min |
| Follow-up preparation | 4 min | Within 1 min |

> **About the examples** · All case details, AI responses and dashboard figures below are fictional. I keep the original prompts, configurations, customer records and internal documentation private.

## Support Sidekick

I choose one of three workflows based on what the caller needs. Each gives me a draft or a suggested next step. I verify the evidence and decide what to communicate.

```mermaid
flowchart TD
 A[Support Sidekick] --> B[Live Call Quick Fix]
 A --> C[Case Deep Dive]
 A --> D[Follow-up Assistance]
 B --> E[Immediate check]
 C --> F[Evidence and open questions]
 D --> G[Draft customer message]
```

### 1. Live Call Quick Fix

A receptionist using the fictional CareDesk EHR cannot find tomorrow’s appointment and worries that someone deleted it. The date is correct, but the calendar shows only one provider.

> **Suggested question** — “Could you open the Provider filter, choose All Providers and check the same time slot again?”

The receptionist sees the booking again. The filter changes what appears on screen without changing the booking. The receptionist then asks why the same thing happens every morning.

### 2. Case Deep Dive

I compare the call history, help articles, similar cases and available incident reports. The key question is whether the saved default differs from the filter selected during the call.

| Evidence | How I use it |
| --- | --- |
| All Providers restored visibility | The appointment is still available. I avoid suggesting a duplicate booking. |
| An earlier case points to a saved preference | I ask the receptionist to check the current setting before changing it. |
| An older tip and the current product guide disagree about what persists | I verify the applicable version and test the result after a fresh sign-in. |
| Available reports show no cluster, but one discussion source is unavailable | I mark that source as unchecked. Similar reports across locations would prompt an incident review. |

**Proposed fix** · The receptionist prefers email. I check the instructions against the product version before sending this draft.

> Open Settings → User Preferences → Calendar Preferences. If Default Provider View shows one provider, choose All Providers and save. Sign out and back in. Does the calendar now open with All Providers selected? If that was already the default, leave it unchanged and tell me what appears.

### 3. Follow-up Assistance

I check for a reply by email, phone or chat. No response has arrived, so I review the first reminder and its timing.

> **Draft reminder** — Were you able to sign back in and see the appointment without changing the filter? If the view changed again, please tell me which provider setting appeared. There’s no need to include patient details.

If a reply arrives before I send the reminder, I review it first. A partial answer calls for a narrower question. A new symptom sends the case back to investigation. In this example, the receptionist calls back after the reminder.

## Case Documentation

**Workflow 4 · Separate Claude Skill**

I paste the call transcript into Case Documentation. The skill drafts a record of the issue, troubleshooting and resolution steps. I check the draft against the transcript before saving it.

```mermaid
flowchart LR
 A[Paste transcript] --> B[Draft call notes] --> C[Check against transcript] --> D[Reviewed record]
```

### Fictional confirmation call

> **Receptionist** — Switching to All Providers brought the appointment back, but I had to do that every morning.  
> **Analyst** — What did you find in Calendar Preferences?  
> **Receptionist** — Default Provider View was set to one provider. I changed it to All Providers and saved it.  
> **Analyst** — What happened when you signed back in?  
> **Receptionist** — It opened with All Providers selected. I can see the appointment without changing anything. That fixes it.

### Draft call notes

| Field | Summary |
| --- | --- |
| Issue | The receptionist had to change the provider filter each morning to see the appointment. |
| Troubleshooting | All Providers restored visibility. The saved default showed one provider. |
| Resolution steps | Changed Default Provider View to All Providers, saved, signed out and signed back in. |
| Verification | The calendar reopened with All Providers selected and the booking visible. |
| Outcome | Customer confirmed resolution. The analyst reviews the note before recording final status. |

---

## Individual Support Performance Analytics

**Separate scheduled Salesforce report for one user**

I built a scheduled report to compare my monthly performance with my financial year to date. Each user sees their own figures. The report excludes team totals and colleague rankings.

```mermaid
flowchart LR
  N0["My Salesforce metrics"] --> N1["Scheduled summary"] --> N2["Month and financial YTD"] --> N3["My review"]
```

### Dashboard demonstration

[View the full-size preview](assets/Dashboard-Preview.png) · [Open the HTML file on GitHub](Individual-Support-Performance.html)

To explore the responsive layout, download the HTML file and open it in a browser. This standalone report uses fictional data for one analyst from April through June 2026. It has no live Salesforce connection.

[![Individual dashboard showing case productivity, article coverage, first contact resolution, quality monitoring, customer surveys and four exceptions for review.](assets/Dashboard-Preview.png)](assets/Dashboard-Preview.png)

### How I would interpret this example

- **Resolution trends** — Of 260 closed cases, 26 were child cases. The analyst resolved 177 of the 234 eligible cases on first contact (75.6%). June’s rate rose 1.1 percentage points from May.
- **Quality and customer feedback** — The average quality score was 99.7 out of 100 across 18 scorecards. Customers returned 20 surveys with an average rating of 9.4 out of 10.
- **Four items to review** — I would check whether a relevant article existed for each of the three cases closed without one. I would also review the feedback on the one scorecard below 100.

The scheduled task consolidates the figures. I decide which cases need follow-up.
