# 🧪 PRVMs (Pull Request Virtual Machines)

An internal automation pipeline that provisions disposable VMs tied to pull requests, enabling developers and QA engineers to test changes in a real environment **without merging to develop** or triggering the full CI/CD process.

---

## 🔍 Problem Statement

Before PRVMs, frontend engineers and QEs had limited ways to test unmerged code in a clean environment. This led to:
- Risky merges into `develop` just to validate behavior
- Increased CI/CD load and cluttered commit history
- Delayed feedback loops for frontend or integration issues

---

## 🛠️ Technical Design

| Layer         | Tooling                           |
|---------------|-----------------------------------|
| CI Trigger    | Bamboo                            |
| Provisioning  | vSphere + PowerShell (Firebolt API) |
| Build         | dotnet + custom PowerShell scripts |
| Storage       | Artifactory                       |
| Deployment    | Robocopy + remote scripts         |
| Lifecycle     | SQL database + expiry logic       |

---

## ⚙️ How It Works

1. **Trigger**
   - A PR in a specific repo causes Bamboo to create a branch for tracking.
   - A team member manually triggers the PRVM workflow.

2. **Provisioning**
   - PowerShell scripts interface with vSphere (via Firebolt API).
   - A clean Windows VM is cloned from a DEV web server template.
   - Base specs are minimal for efficiency.

3. **Build**
   - PowerShell logic uses PR metadata to determine:
     - Whether to merge into `develop`, a release branch, or not at all.
   - The project is built with `dotnet`, zipped, and uploaded to Artifactory.

4. **Deployment**
   - A separate Bamboo stage downloads the build package.
   - Uses `robocopy` to push the build to the provisioned VM.
   - Builder logic checks an internal DB for existing VMs and reuses if available.

5. **Access**
   - Users can connect via:
     - Direct IP address
     - Fully Qualified Domain Name (FQDN)
     - Remote Desktop Protocol (RDP)

6. **Expiry**
   - PRVMs are automatically **destroyed after 7 days** to save resources.

---

## 🔁 Lifecycle and Scaling

- Separated CI stages allow for **parallel deployment across multiple build agents**
- Provisioning logic ensures **existing PRVMs are reused** if possible
- Cleanup is enforced by expiry policy and tracked in SQL DB

---

## 👥 Impact

- Reduced merge-related bugs and improved release safety
- Allowed engineers to **test complete application stacks** without polluting develop
- Became a critical dev/QA workflow tool — consistently praised and relied upon

> “If PRVMs break, I hear about it immediately — that’s how I know they matter.”  

---

## 🛣️ Future Improvements

- Add Slack or email notifications when PRVM is ready
- Allow self-service PRVM requests from devs (GitHub Actions trigger or Slack command)
- Add auto-tagging logic to group PRVMs by team or component

---

## ✅ Instructions

To deploy a PRVM:
1. Create a PR against a supported repo
2. Trigger the PRVM Bamboo plan manually
3. Access your isolated test environment via FQDN, IP, or RDP
4. Let it expire naturally, or request early destruction if needed
