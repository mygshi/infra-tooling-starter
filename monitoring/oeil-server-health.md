# 👁️ Oeil — Invisible Infrastructure Monitoring

_Oeil_ ("eye" in French) is an automated server health and stability system designed to monitor and self-heal critical build infrastructure — specifically Bamboo agents and supporting VMs.

---

## 🔍 Problem Statement

We needed a lightweight, reliable way to:
- Detect when Bamboo build agents or builder VMs were degraded or unreachable
- Automatically remediate common issues (e.g. disk space, service crashes)
- Alert on persistent problems like network failures

Previously, the team had to manually investigate build issues or discover problems too late, slowing down CI/CD throughput.

---

## 🛠️ Technical Stack

| Component     | Technology             |
|---------------|------------------------|
| Scripting     | PowerShell             |
| Scheduler     | Windows Task Scheduler |
| Data Logging  | Microsoft SQL Server   |
| Notifications | SMTP (Email alerts)    |

---

## ⚙️ How It Works

- A scheduled PowerShell job runs on a fixed interval.
- It checks for:
  - Bamboo agent service status
  - Disk space thresholds
  - Network availability and latency
  - Other essential services required for build success

If a service is **down**, the script:
1. Attempts to restart it
2. Logs the attempt in SQL
3. Caps the number of restarts within a set window to avoid loops

If a **network issue** is detected:
- The system sends an **email alert** with server details and diagnostic info

---

## 🧠 Self-Healing Design

| Type            | Action                            |
|------------------|-------------------------------------|
| Agent offline    | Attempt auto-restart                |
| Disk full        | Trigger auto-clean script (e.g. prune) |
| Network degraded | Send email alert                    |
| Multiple failures | Suppress retries, escalate via alert |

This hybrid model keeps noisy alerts low while ensuring human attention when it’s truly needed.

---

## 👤 Usage

- Built and maintained by: me (Build & Release team)
- Runs quietly in the background — no UI
- Can be triggered manually, but not the default mode
- Alert recipients are minimal (just me currently)

---

## 📈 Impact

- Improved Bamboo agent stability and CI/CD reliability
- Eliminated repetitive manual disk cleanup (previous pain point)
- Reduced downtime caused by minor service failures
- Established a self-correcting baseline for all build nodes

---

## 🛣️ Future Improvements

- Add webhook or Slack alerts for faster visibility
- Expand service checks to cover more teams
- Allow status dashboard for summary visibility

---
