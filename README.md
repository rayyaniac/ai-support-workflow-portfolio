![AI-Powered Support & Workflow Automation Suite by Mohammed Rayyan T — Claude AI, Salesforce and EHR support](assets/header.svg)

I built these workflows around four questions that come up in application support. What caused the issue? What should go in the record? What should I ask the caller next? How am I doing over time?

[L1 Support Sidekick](#l1-support-sidekick) · [Case Documentation](#case-documentation) · [Live Call Assist](#live-call-assist) · [Individual Support Performance Analytics](#individual-support-performance-analytics)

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

## L1 Support Sidekick

**Claude Skill for investigation and follow-up**

When an issue affects one location, the most useful first step is to narrow the scope. I designed Sidekick to separate what the customer observed from what I still need to verify.

```mermaid
flowchart LR
  N0["Issue summary"] --> N1["AI research brief"] --> N2["I verify findings"] --> N3["Follow-up draft"]
```

### Example investigation

A scheduler can see open appointments at one location but none at another after a calendar change.

| Evidence | What I would do next |
| --- | --- |
| Only one location appears affected | Compare the same date and service at both locations. |
| A calendar change preceded the issue | Check whether the active availability rule changed. The timing alone does not establish the cause. |
| Clearing a saved filter reveals the missing slots | Reapply the filter to reproduce the issue and ask the scheduler to confirm the result. |

**Sample follow-up after verification**

> We found that a saved filter was hiding open slots at the second location. Clearing it restored them in our test. Can you confirm that the expected appointments now appear on your calendar?

I check the evidence and approve the wording before sending a reply.

## Case Documentation

**Claude Skill for structured case notes**

I built this skill to help the next analyst see what happened and what still needs attention. A key review step is checking that the draft leaves unresolved cases open.

```mermaid
flowchart LR
  N0["Interaction notes"] --> N1["AI drafts case record"] --> N2["I check accuracy"] --> N3["Reviewed notes"]
```

**Example input**

> The date filter changed but the report stayed the same. I reproduced it, checked the date range and refreshed the view. The caller will check the figures after lunch.

**Sample documentation draft**

| Field | Case note |
| --- | --- |
| Issue | Report continued to show previous results after a date change. |
| Actions taken | Reproduced the issue, checked the selected range and refreshed the view. |
| Status | Awaiting customer verification. |
| Next step | Confirm whether the refreshed figures match the selected dates before closing. |

## Live Call Assist

**AI guidance during a customer conversation**

I use this workflow when I need one focused question quickly. I choose which suggestion fits the conversation and decide when to move to a deeper investigation.

```mermaid
flowchart LR
  N0["Caller describes issue"] --> N1["AI suggests a question"] --> N2["I check with caller"] --> N3["Choose next step"]
```

**Caller** — “The task I was working on yesterday has disappeared.”

**Suggested question** — “Can you see it in All Tasks if you switch from My Tasks?”

| Caller’s answer | My next step |
| --- | --- |
| “Yes, it’s there.” | Check the current assignee and saved view before suggesting any change. |
| “No, it’s missing there too.” | Confirm the workspace and task status, then investigate further without assuming deletion. |

## Individual Support Performance Analytics

**Scheduled Salesforce reporting for one user**

I built a scheduled report to compare my monthly performance with my financial year to date. Each user sees their own figures. The report excludes team totals and colleague rankings.

```mermaid
flowchart LR
  N0["My Salesforce metrics"] --> N1["Scheduled summary"] --> N2["Month and financial YTD"] --> N3["My review"]
```

![Fictional individual performance dashboard. Monthly and financial year-to-date results respectively are 74% and 72.8% FCR, 120 and 920 closed cases, 98.5% and 98.9% QMS, 9 and 63 cases closed without an article attached, and 9.6 and 9.5 out of 10 CSAT.](assets/individual-report.svg)

### How I would interpret this example

My monthly first contact resolution (FCR) is **1.2 percentage points above** my year-to-date rate. Of 120 closed cases, nine had no article attached. I would check those nine cases to see whether a relevant article existed and whether attaching it would have helped the customer.

The scheduled task gathers the figures. I use the results to decide what deserves a closer look.
