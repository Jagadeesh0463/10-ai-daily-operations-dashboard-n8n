# 10A — AI Daily Operations Dashboard

> **Problem #10:** People are switching between too many tools and losing context.
> Automation to build: Email + Calendar + Tasks → one daily action dashboard.

---

## The Problem

Knowledge workers switch between email, calendar, and task tools hundreds of times per day.
Every context switch costs focus. By the time you've checked three tools,
you've lost track of what actually matters today.

This workflow eliminates the morning context-gathering routine entirely.

---

## The Solution

Every weekday at **8:00 AM**, this workflow:

1. Pulls unread emails from Gmail (last 24h, noise filtered)
2. Fetches today's calendar events from Google Calendar
3. Reads open tasks from Google Sheets
4. Merges and transforms all data in a Code Node (math done here, not in AI)
5. Sends the structured payload to **Groq llama-3.1-8b-instant** for prioritization
6. Delivers one **HTML executive briefing** to your inbox
7. Logs every run to a **Dashboard Log** sheet for historical tracking

---

## Workflow Architecture

```
Schedule Trigger (8 AM Mon–Fri)
        │
        ▼
Gmail - Get Emails
(unread, last 24h, promotions filtered)
        │
        ▼
Google Calendar - Today
(today's events, API-level time filter)
        │
        ▼
Google Sheets - Open Tasks
(Task Name, Status, Priority, Due Date)
        │
        ▼
Code - Build Dashboard Payload
(merge + overdue_days + tier tagging + active task filter)
        │
        ▼
Groq - Prioritize Dashboard
(llama-3.1-8b-instant, structured prioritization)
        │
        ▼
Gmail - Send Dashboard
(HTML email with color-coded sections)
        │
        ▼
Append row in sheet
(Dashboard Log — date, counts, briefing snapshot)
```

**Total nodes: 8**

---

## AI Output Format

The AI returns a structured executive briefing every morning:

```
## Executive Summary
2–3 concise executive sentences.

## Top 3 Priorities
Exactly 3 bullets ranked by impact.

## Critical Emails
Only actionable emails — security, auth, payment, GitHub.

## Meetings Requiring Preparation
Only meetings needing prep. Informational ones ignored.

## Operational Risks
Flags: urgent tasks due today, 3+ high tasks, security emails,
payment reminders, pending production releases.

## Recommended Schedule
Deep Work Block / Admin Block / Meeting Block

## Safe To Defer
Exactly one task that can safely wait.
```

---

## Key Design Decisions

### Why computation in Code Node, not AI
`overdue_days` is arithmetic. The AI is judgment.
Doing math in the prompt wastes tokens and adds output variance.
All numeric derivations happen in the Code Node before the AI sees the data.

### Why Groq over OpenAI
`llama-3.1-8b-instant` is free tier, responds in under 2 seconds,
and produces consistent structured markdown output.
Cost-conscious design matters in production systems.

### Why sequential chain over parallel branches
All three data sources run sequentially so the Code Node
can reference all previous node outputs by name without a Merge node.
Simpler canvas, fewer nodes, same result.

### Why Gmail filter excludes promotions and social
Transaction notifications and newsletters are not operational items.
Filtering at source reduces AI prompt size and improves output quality.
The AI never sees noise it would have to ignore anyway.

### Why Dashboard Log exists
Every run appends one row: Date, Email count, Meeting count, Task count, Briefing snapshot.
This creates week-over-week workload trend data.
The workflow is not just a tool — it builds a data trail.

---

## Stack

| Component | Tool |
|---|---|
| Automation platform | n8n 2.17.7 (self-hosted) |
| AI model | Groq llama-3.1-8b-instant |
| Email | Gmail OAuth2 |
| Calendar | Google Calendar OAuth2 |
| Tasks | Google Sheets OAuth2 |
| Output | HTML email + Google Sheets log |

---

## Google Sheets Setup

### Tab 1 — Tasks

| Task Name | Status | Priority | Due Date |
|---|---|---|---|
| Fix Login Bug | In Progress | Urgent | 2026-06-08 |
| Deploy Production Release | Todo | Urgent | 2026-06-09 |
| Write API Documentation | Todo | Medium | 2026-06-10 |

**Status values:** `Todo` / `In Progress` / `Done`
**Priority values:** `Urgent` / `High` / `Medium` / `Low`
**Due Date format:** `YYYY-MM-DD`

### Tab 2 — Dashboard Log

| Date | Emails | Meetings | Tasks | Briefing |
|---|---|---|---|---|
| 08 Jun 2026 | 13 | 2 | 15 | ## Executive Summary... |

Created automatically on first run. Headers must be added manually before first execution.

---

## Credentials Required

| Credential | Type | Used In |
|---|---|---|
| Gmail OAuth2 | OAuth2 | Gmail - Get Emails, Gmail - Send Dashboard |
| Google Calendar OAuth2 | OAuth2 | Google Calendar - Today |
| Google Sheets OAuth2 | OAuth2 | Google Sheets - Open Tasks, Append row in sheet |
| Groq Bearer Auth | Header Auth | Groq - Prioritize Dashboard |

### Setting up Groq credential in n8n
1. Go to Settings → Credentials → New
2. Select **Header Auth**
3. Name: `Authorization`
4. Value: `Bearer YOUR_GROQ_API_KEY`
5. Get a free API key at [console.groq.com](https://console.groq.com)

---

## Setup Instructions

### Step 1 — Import workflow
n8n canvas → top-right menu → **Import from file** → select `10A_AI_Daily_Operations_Dashboard.json`

### Step 2 — Replace all placeholders

Search for these strings in the imported workflow and replace:

| Placeholder | Replace With |
|---|---|
| `REPLACE_WITH_GMAIL_CREDENTIAL_ID` | Your Gmail credential ID |
| `REPLACE_WITH_GCAL_CREDENTIAL_ID` | Your Google Calendar credential ID |
| `REPLACE_WITH_SHEETS_CREDENTIAL_ID` | Your Google Sheets credential ID |
| `REPLACE_WITH_GROQ_AUTH_CREDENTIAL_ID` | Your Groq Header Auth credential ID |
| `REPLACE_WITH_YOUR_SPREADSHEET_ID` | Your Google Sheet ID (from URL) |
| `YOUR_EMAIL@gmail.com` | Your actual Gmail address |

### Step 3 — Google Sheets setup
1. Create a Google Sheet named `AI Operations Dashboard`
2. Tab 1: rename to `Tasks`, add columns: `Task Name | Status | Priority | Due Date`
3. Tab 2: create new tab `Dashboard Log`, add columns: `Date | Emails | Meetings | Tasks | Briefing`
4. Add your tasks to Tab 1

### Step 4 — Connect credentials in each node
Open each node, select the correct credential from the dropdown.

### Step 5 — Test before activating
Click **Execute Workflow** manually.
Check: Code Node output → Groq output → Email in inbox → Dashboard Log row appended.

### Step 6 — Activate
Toggle workflow to **Active**. It will run automatically at 8 AM Mon–Fri.

---

## Code Node — Full Source

```javascript
// ── SAFE FETCH ────────────────────────────────────────────
const emailItems = $('Gmail - Get Emails').all() || [];
const calItems = $('Google Calendar - Today').all() || [];
const sheetItems = $('Google Sheets - Open Tasks').all() || [];

if (emailItems.length === 0 && sheetItems.length === 0) {
  return [{
    json: {
      generated_at: new Date().toISOString(),
      error: 'No data retrieved. Check credentials.',
      email_count: 0, meeting_count: 0, task_count: 0,
      emails: [], meetings: [], tasks: []
    }
  }];
}

// ── EMAILS ────────────────────────────────────────────────
const emails = emailItems.map(item => ({
  subject: item.json.Subject || item.json.subject || '(No Subject)',
  from: item.json.From || item.json.from || '',
  snippet: item.json.snippet || '',
  tier: (item.json.labels || []).some(l => l.name === 'STARRED') ? 'high' : 'normal'
}));

// ── MEETINGS ──────────────────────────────────────────────
const meetings = calItems.map(item => ({
  title: item.json.summary || 'Untitled',
  start: item.json.start?.dateTime || '',
  end: item.json.end?.dateTime || '',
  attendee_count: (item.json.attendees || []).length,
  has_external: (item.json.attendees || []).some(
    a => a.email && !a.email.includes('YOUR_EMAIL@gmail.com')
  )
}));

// ── TASKS ─────────────────────────────────────────────────
const today = new Date();
today.setHours(0, 0, 0, 0);

const tasks = sheetItems
  .filter(item => item.json['Task Name'])
  .map(item => {
    const due = item.json['Due Date'] || null;
    const overdue_days = due
      ? Math.max(0, Math.floor((today - new Date(due)) / 86400000))
      : 0;
    return {
      task_name: item.json['Task Name'],
      status: item.json.Status || 'Todo',
      priority: item.json.Priority || 'Medium',
      due_date: due,
      overdue_days
    };
  });

const activeTasks = tasks.filter(
  task =>
    (task.status || '').toLowerCase() !== 'done' &&
    (task.status || '').toLowerCase() !== 'completed'
);

// ── RETURN ────────────────────────────────────────────────
return [{
  json: {
    generated_at: new Date().toISOString(),
    email_count: emails.length,
    meeting_count: meetings.length,
    task_count: activeTasks.length,
    emails,
    meetings,
    tasks: activeTasks
  }
}];
```

---

## AI Prioritization Rules

The system prompt enforces these exact rules:

**Priority order:**
1. Urgent tasks due today
2. High priority tasks due today
3. Security issues
4. Authentication issues
5. Payment or billing actions
6. Production releases
7. Deployments
8. Critical bugs

**Email rules:**
- Actionable: security alerts, auth requests, GitHub verification, payment reminders
- Ignored: promotions, newsletters, bank marketing, loan offers, shopping

**Risk flags:**
- Any Urgent task due today
- 3+ High/Urgent tasks due today
- Security-related email exists
- Payment reminder exists
- Production release pending

---

## Business Value

| Benefit | Detail |
|---|---|
| Reduces context switching | One email replaces checking Gmail + Calendar + Sheets |
| Surfaces urgent work | AI prioritizes by impact, not recency |
| Risk detection | Flags overdue + high-priority combinations automatically |
| Historical tracking | Dashboard Log enables workload trend analysis |
| Zero manual effort | Fully automated, runs while you sleep |

---

## Screenshots

| Screenshot | Description |
|---|---|
| `screenshots/01-canvas.png` | Full workflow canvas — all 8 nodes |
| `screenshots/02-code-output.png` | Code Node output — merged JSON payload |
| `screenshots/03-email-inbox.png` | Actual dashboard email received |
| `screenshots/04-dashboard-log.png` | Google Sheets Dashboard Log with appended row |

---

## Repository Structure

```
10a-ai-daily-operations-dashboard/
├── 10A_AI_Daily_Operations_Dashboard.json   ← import this into n8n
├── README.md
└── screenshots/
    ├── 01-canvas.png
    ├── 02-code-output.png
    ├── 03-email-inbox.png
    └── 04-dashboard-log.png
```

---

## Assignment Context

**Problem:** #10 — People switching between too many tools and losing context

**Source:** Asana's "work about work" finding + Reddit productivity threads

**Requirement coverage:**

| Requirement | Implementation |
|---|---|
| Pull flagged emails | Gmail - Get Emails (unread + starred) |
| Pull calendar events | Google Calendar - Today (API time filter) |
| Pull open tasks | Google Sheets - Open Tasks |
| AI condensed priorities | Groq llama-3.1-8b-instant |
| Morning digest delivery | Gmail - Send Dashboard (HTML) |
| Reduce context switching | Single email replaces 3 tools |

**Beyond the requirement:**
- Overdue days computation
- Email tier classification (high/normal)
- External attendee detection
- Active task filtering
- Executive-grade AI prompt with defined risk rules
- Historical run logging

---

*Built with n8n 2.17.7 · Groq API · Gmail · Google Calendar · Google Sheets*
