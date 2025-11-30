# 360-Degree Feedback System Plan

This document outlines a lightweight path to build a 360-degree feedback system, inspired by the structure of https://github.com/o360/o360.github.io but adapted for a full-stack application.

## Goals
- Collect structured feedback from peers, managers, and reports.
- Provide anonymous aggregation with configurable visibility rules.
- Support recurring review cycles with reminders and progress tracking.
- Deliver dashboards and exports for HR/people leaders.

## Suggested Stack
- **Frontend:** React (or similar) SPA with component library (e.g., MUI), featuring authenticated dashboards and respondent flows.
- **Backend:** FastAPI (Python) for REST APIs and background tasks; Celery + Redis for email/reminder queues.
- **Database:** PostgreSQL with schema-managed migrations (Alembic).
- **Auth:** JWT-based sessions with role/permission model (admin, manager, participant); SSO (OAuth2/OIDC) optional.
- **Hosting:** Containerized via Docker; deploy with CI/CD (GitHub Actions) to a managed service (Fly.io/Render/Heroku).

## Core Data Model
- **User**: profile + role flags, SSO identity, org/team references.
- **ReviewCycle**: name, status (draft/active/closed), start/end dates, visibility rules, template linkage.
- **Template**: grouped questions (scale, text, multiple choice), optional sections per rater type.
- **Assignment**: links review cycle, subject, rater(s), due dates, anonymity toggle, reminder state.
- **Response**: per-question answers with timestamps and optional comments.
- **Report**: cached aggregates per subject with filters by rater type and question group.

## API Outline
- **Admin**
  - Create/update templates and review cycles
  - Upload participant lists and configure rater mappings
  - Trigger reminders, close cycles, export results (CSV/Excel)
- **Participant**
  - View assigned reviews and due dates
  - Submit responses with autosave and anonymity messaging
  - Track completion status
- **Reporting**
  - Fetch aggregated scores/comments by subject and rater type
  - Download exports; restrict visibility per policy

## Privacy & Anonymity
- Aggregate results only when thresholds (e.g., >=3 raters of a type) are met.
- Strip identifiers from free-text comments before display/export where needed.
- Signed URLs for exports with short expiry.

## Email & Notifications
- Templated emails for invites, reminders, and completion receipts.
- Daily scheduler to send reminders for upcoming/overdue assignments.
- Optional Slack/MS Teams webhook notifications.

## Metrics & Observability
- Collect app logs, API latency, task queue metrics; dashboard via Prometheus/Grafana or hosted equivalent.
- Audit trail for admin actions (cycle creation, exports, visibility changes).

## Next Steps
1. Scaffold FastAPI backend with Alembic migrations and JWT auth.
2. Model entities above; implement CRUD for templates and review cycles.
3. Build assignment creation flow (upload CSV or manual) and reminder tasks.
4. Implement response submission APIs with validation and autosave tokens.
5. Add reporting aggregation endpoints with anonymity thresholds and exports.
6. Ship a minimal React frontend for participants and admins.
