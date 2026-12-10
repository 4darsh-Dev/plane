# SolveEase workspace configuration

One workspace: **SolveEase**.

| Team | Projects |
|---|---|
| Engineering & Development | SolveEase Platform, Client Projects, Internal Automation |
| Marketing & Content | Social Media, Content Production, SEO & Website |
| Business Development & Sales | Lead Generation, Client Outreach, Sales Pipeline |
| Management | Weekly planning, Resource allocation, Deliverable reviews, Company reporting |
| Daily Reporting | One project (or pages) for daily updates |

## Workflow states (same in every project)
Backlog (not assigned) -> Todo (assigned, ready) -> In Progress -> In Review (awaiting manager) -> Done (approved). Add **Blocked** as an extra state in the *Started* group.

## Required fields per task
Title and instructions, one assignee, start and due dates, priority, estimate, expected deliverable, reviewer, completion evidence/links. Put the last four in a work-item template description.

## Daily update template
1. Yesterday's deliverables (links)
2. Today's planned work
3. Blockers
4. Deadline status: On track / At risk / Delayed
5. Support required

## Roles
Workspace Admin: CEO. Project Admin: team leads. Member: staff. Guest: external clients (read-only).

## Later
Reminders, overdue alerts, weekly report via n8n using Plane API keys and webhooks. Note `WEBHOOK_ALLOWED_HOSTS` / `WEBHOOK_ALLOWED_IPS` in `plane.env` must allow n8n if it is on a private address.
