![AI-Powered Support & Workflow Automation Suite by Mohammed Rayyan T — Claude AI, Salesforce and EHR support](assets/header.svg)

I built **two Claude Skills covering four support workflows**. Support Sidekick handles live troubleshooting, in-depth research and follow-up preparation. Case Documentation turns a pasted call transcript into structured notes for review.

[Read the two-page demonstration guide (PDF)](Support-Sidekick-Demonstration-Guide.pdf)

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

A caller says three tasks disappeared from a shared board. Other users can still see them. I want a quick check that leaves the underlying records untouched.

> **Suggested question** — “Can you switch from My Tasks to All Tasks and tell me whether the three tasks reappear?”

The caller confirms they can see all three. That answers the immediate question, but the caller still wants to know why the board opened in the narrower view.

### 2. Case Deep Dive

I use this workflow to distinguish a confirmed observation from a possible explanation. When evidence conflicts, I flag the disagreement and identify what would resolve it.

| Finding | Assessment |
| --- | --- |
| All three tasks appear in All Tasks | The tasks are still visible in the wider view. |
| The board opened in My Tasks | A saved preference could explain this. The cause remains unconfirmed. |
| The caller has yet to reopen the board | Ask which view appears on reopening before recommending a permanent change. |

### 3. Follow-up Assistance

I check the latest customer response before reviewing the draft. If the caller has already answered the question, I investigate that update instead of repeating the request.

> **Sample draft** — Thanks for checking the board with me. When you reopen it, do all three tasks still appear? If the list changes again, please tell me which view is selected so we can narrow down the cause.

## Case Documentation

**Workflow 4 · Separate Claude Skill**

I paste the call transcript into Case Documentation. The skill drafts a record of the issue, troubleshooting and resolution steps. I check the draft against the transcript before saving it.

```mermaid
flowchart LR
 A[Paste transcript] --> B[Draft call notes] --> C[Check against transcript] --> D[Reviewed record]
```

### Fictional call transcript

> **Caller** — I lost three tasks in My Tasks.  
> **Analyst** — Can you switch to All Tasks?  
> **Caller** — They are back.  
> **Analyst** — Please reopen the board and check again.  
> **Caller** — I will try that after my meeting.

### Draft call notes

| Field | Summary |
| --- | --- |
| Issue | Three tasks were missing from the current board view. |
| Troubleshooting | Switched from My Tasks to All Tasks and checked visibility. |
| Resolution steps | Use All Tasks to see all three tasks. The caller confirmed they reappeared. |
| Pending verification | Confirm whether the same view persists after reopening the board. |

---

## Individual Support Performance Analytics

**Separate scheduled Salesforce report for one user**

I built a scheduled report to compare my monthly performance with my financial year to date. Each user sees their own figures. The report excludes team totals and colleague rankings.

```mermaid
flowchart LR
  N0["My Salesforce metrics"] --> N1["Scheduled summary"] --> N2["Month and financial YTD"] --> N3["My review"]
```

![Fictional individual performance dashboard. Monthly and financial year-to-date results respectively are 74% and 72.8% FCR, 120 and 920 closed cases, 98.5% and 98.9% QMS, 9 and 63 cases closed without an article attached, and 9.6 and 9.5 out of 10 CSAT.](assets/individual-report.svg)

### How I would interpret this example

My monthly first contact resolution (FCR) is **1.2 percentage points above** my year-to-date rate. Of 120 closed cases, nine had no article attached. I would check those nine cases to see whether a relevant article existed and whether attaching it would have helped the customer.

The scheduled task gathers the figures. I use the results to decide what deserves a closer look.
