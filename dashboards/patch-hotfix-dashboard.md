# 📊 Patch & Hotfix Dashboard — Release Visibility Tool

A PowerBI dashboard designed to centralize visibility into the patching process across engineering and QA teams, replacing ad-hoc ticket checking and scattered communication.

---

## 🔍 Problem Statement

Before this dashboard, stakeholders had no centralized way to view:
- What patches were queued, in progress, or completed
- Which modules were affected
- When releases occurred
- Whether hotfixes had finished deploying

Instead, they relied on:
- Manually checking tickets
- Parsing scattered messages in team channels
- Clicking into individual items from a generic dashboard

This slowed down coordination and introduced human error into release communication.

---

## 🛠️ Technical Stack

| Component   | Tech                |
|-------------|---------------------|
| Scripting   | PowerShell          |
| Backend     | Microsoft SQL Server |
| Visualization | PowerBI           |
| Data Source | Custom SQL tables + views populated from patching application |

To support this dashboard, I:
- Designed and created new **SQL tables, stored procedures, and functions**
- Extracted structured data from our patching application
- Configured PowerBI to use **Direct Import** so the dashboard stays up to date in near real-time

---

## 📊 Dashboard Layout

The dashboard consists of four main tables:

1. **Queued Patches**
   - Shows pending patch jobs
   - Includes ticket ID, modules, created timestamps

2. **Running Patches**
   - Shows currently executing patch workflows

3. **Completed Patches**
   - Finalized patch jobs, including timestamps and affected modules

4. **Completed Hotfixes**
   - Tracks hotfix deployments that have passed all internal checks

> Filtering and search are not yet implemented — WIP feature.

---

## 👥 Intended Users

- Build & Release Team
- QA Engineers (QE)
- Software Engineers (SE)
- Stakeholders managing release timelines

The dashboard is expected to become a **heavily referenced tool** during releases and triage.

---

## 🧠 Lessons Learned

- Designing schema to fit existing application data flow is non-trivial — you need to think in terms of both business events and query efficiency.
- Real-time visibility drastically reduces the need for human check-ins or Slack messages.
- SQL + PowerShell + PowerBI is a powerful, lightweight combo for internal tooling.

---

## 🛣️ Future Work

- Add filtering (by status, module, ticket, time)
- Add search capability
- Add alerting or notification hooks for high-priority tickets
