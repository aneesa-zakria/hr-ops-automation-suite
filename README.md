# HR Ops Automation Suite

Three independent n8n automations covering people operations end to end: screening incoming applicants, onboarding new hires, and monitoring student attendance. Each is triggered by a Google Sheet and built with free tools except OpenAI.

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-412991?logo=openai&logoColor=white)
![Status](https://img.shields.io/badge/status-working-brightgreen)

---

## Table of Contents

- [Overview](#overview)
- [Shared Pattern](#shared-pattern)
- [1. Hiring Funnel](#1-hiring-funnel)
- [2. Employee Onboarding](#2-employee-onboarding)
- [3. Attendance Alerts](#3-attendance-alerts)
- [Repo Structure](#repo-structure)
- [Setup Notes](#setup-notes)

---

## Overview

| Automation | Trigger | Core action | Output |
|---|---|---|---|
| [Hiring Funnel](#1-hiring-funnel) | New row: application sheet | AI scores the candidate's resume | Interview auto-booked for qualified candidates |
| [Employee Onboarding](#2-employee-onboarding) | New row: new-hire sheet | Creates onboarding record and announcement | Notion page, team chat post, welcome email, calendar invite |
| [Attendance Alerts](#3-attendance-alerts) | New row: attendance log | Calculates running attendance percentage | Warning email if below threshold |

All three follow the same underlying shape — a Google Sheet acts as the system of record, n8n reacts to new rows, and the workflow enriches, decides, and notifies without anyone touching a spreadsheet by hand.

## Shared Pattern

```
New Sheet row
      │
      ▼
Enrich / fetch related data
      │
      ▼
Decide (AI scoring, calculation, or straight pass-through)
      │
      ▼
Notify (Email / Chat / Calendar / Notion)
```

Each automation implements this pattern differently depending on the domain — the sections below cover what's specific to each.

---

## 1. Hiring Funnel

**Problem:** Manually reading every incoming resume against a job description is slow and inconsistent — two reviewers can reach different conclusions on the same candidate, and strong applicants can sit unread for days during a busy hiring push.

**What it does:** The moment a candidate's application row appears, the workflow downloads their resume from Google Drive, extracts the text, and asks an AI model to score their fit against the role from 0–100 with a short written rationale. Candidates scoring 80 or above are automatically booked for an interview — a calendar event is created and an invitation email goes out — with no reviewer needing to touch the process for a clear match.

![Hiring Funnel workflow canvas](hiring-funnel/screenshots/workflow-canvas.png)

### Node breakdown

| # | Node | Type | What it does |
|---|---|---|---|
| 1 | Google Sheets Trigger | Trigger | Polls the applications sheet for new rows |
| 2 | Download file | Google Drive | Downloads the candidate's resume from a Drive link in the row |
| 3 | Extract from File | File extraction | Pulls plain text out of the PDF resume |
| 4 | Message a model | AI (OpenAI) | Scores the resume 0–100 against the role, returns structured JSON: `score`, `summary`, `is_qualified` |
| 5 | If | Conditional | Branches only candidates with `is_qualified: true` (score ≥ 80) |
| 6 | Create an event | Google Calendar | Books an interview slot |
| 7 | Send a message | Gmail | Sends the interview invitation |

### Data model

The trigger sheet needs, at minimum: `Your Name`, `Email`, and `Resume/CV` (a Google Drive share link — the workflow extracts the file ID directly from the URL).

The AI is instructed to return strict JSON:
```json
{
  "score": 0-100,
  "summary": "2-3 sentence evaluation",
  "is_qualified": true/false
}
```

---

## 2. Employee Onboarding

**Problem:** A new hire's first day involves a scattered checklist — someone has to remember to set up their workspace notes, tell the team, send a welcome email, and get a kickoff meeting on the calendar. Missing any one of these makes a new hire's first impression worse, and the more people a company hires, the more likely something gets forgotten.

**What it does:** The moment HR adds a new hire's row to the onboarding sheet, the workflow creates a structured onboarding page in Notion (department, role, Slack username, start date), posts a welcome announcement to the team's Google Chat space, emails the new hire directly, and books a calendar event with them as an attendee.

![Employee Onboarding workflow canvas](employee-onboarding/screenshots/workflow-canvas.png)

### Node breakdown

| # | Node | Type | What it does |
|---|---|---|---|
| 1 | Google Sheets Trigger | Trigger | Polls the onboarding sheet for new rows |
| 2 | Create a page | Notion | Creates an onboarding record with department, position, Slack username, and start date |
| 3 | Create a message | Google Chat | Posts a team welcome announcement |
| 4 | Send a message | Gmail | Emails the new hire a welcome note |
| 5 | Create an event | Google Calendar | Books a kickoff meeting with the new hire as attendee |

### Data model

The trigger sheet needs: `Full Name`, `Email Address`, `Department`, `Position`, `Slack Username`, `Start Date`.

---

## 3. Attendance Alerts

**Problem:** Attendance thresholds (commonly 75% in academic settings) matter for eligibility, but tracking each student's running percentage across every class session by hand doesn't scale past a handful of students, and issues are usually caught too late to act on.

**What it does:** Every time a new attendance record is logged, the workflow pulls every historical record for that specific student, calculates their attendance percentage across all sessions, and — only if they've fallen below 75% — sends them a direct warning email with their actual current percentage. Students in good standing receive nothing, so the alert stays meaningful rather than becoming routine noise.

![Attendance Alerts workflow canvas](attendance-alerts/screenshots/workflow-canvas.png)

### Node breakdown

| # | Node | Type | What it does |
|---|---|---|---|
| 1 | Google Sheets Trigger | Trigger | Polls the attendance log for new rows |
| 2 | Get row(s) in sheet | Google Sheets | Fetches every historical record for that student ID |
| 3 | Code in JavaScript | Code | Calculates `presentCount / totalClasses` as a percentage |
| 4 | If | Conditional | Branches only students below the 75% threshold |
| 5 | Send a message | Gmail | Sends the attendance warning with their actual percentage |

### Data model

The attendance log sheet needs: `Student ID`, `Student Name`, `Email`, `Status` (marked `Present` or absent per session row — one row per class per student).

---

## Repo Structure

```
hr-ops-automation-suite/
├── README.md
├── hiring-funnel/
│   ├── workflow.json
│   └── screenshots/
│       └── workflow-canvas.png
├── employee-onboarding/
│   ├── workflow.json
│   └── screenshots/
│       └── workflow-canvas.png
└── attendance-alerts/
    ├── workflow.json
    └── screenshots/
        └── workflow-canvas.png
```

## Setup Notes

- Each `workflow.json` can be imported into n8n independently — they don't depend on each other.
- Credentials are never included in the exports; reconnect each node's Google Sheets, Google Drive, Google Calendar, Google Chat, Notion, Gmail, and OpenAI credentials to your own accounts after import.
- The Hiring Funnel and Employee Onboarding workflows both reference a shared Google Calendar resource; point the Calendar node at your own calendar before activating.
- Match each trigger sheet's column headers exactly to the Data Model sections above — the workflows reference columns by name (e.g. `{{ $json['Full Name'] }}`), so a mismatched header will cause the corresponding field to come through empty.

---

Built as part of an AI automation internship project, using n8n, Google Sheets, Google Drive, Google Calendar, Google Chat, Notion, Gmail, and OpenAI.
