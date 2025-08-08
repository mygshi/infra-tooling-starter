# 🚀 SDS CI/CD Pipeline — Cloud-Based Release Workflow

A full CI/CD solution built from scratch to support a subsidiary team (SDS) with no existing infrastructure, enabling them to build and distribute their application independently through Azure storage.

---

## 🧩 Background

**SDS** is a subsidiary engineering team that needed their own release process and hosting pipeline. Prior to this, they had:
- No build automation
- No deployment infrastructure
- No access to core VPN-protected resources

---

## 🛠️ Solution Overview

I designed and implemented an end-to-end CI/CD pipeline that:
- Pulled code from a **Bitbucket Cloud** repository
- Used an existing Bamboo build agent to compile artifacts
- Uploaded results to a dedicated **Azure Storage Blob** container for consumption by their team

---

## 🔧 Technical Stack

| Layer        | Tool                      |
|--------------|---------------------------|
| CI           | Bamboo                    |
| Code Hosting | Bitbucket Cloud           |
| Storage      | Azure Blob Storage        |
| Deployment   | PowerShell + REST APIs    |

---

## 🔥 Key Challenges

**Cross-org networking limitations**  
- SDS did not have access to the corporate VPN  
- Could not use Bitbucket Server or internal deployment tools  
- Solution: moved to **Bitbucket Cloud**, routed builds through secure Bamboo agents, and **uploaded artifacts directly to Azure**

---

## 🧠 Impact

- Unblocked SDS team from manual builds and file transfers
- Provided a consistent, repeatable way to deliver their application
- Allowed fully automated releases to a secure, shareable cloud location
- Enabled integration with other Azure-hosted services downstream

---

## 🛣️ Future Improvements

- Add branching logic for staging vs production builds
- Integrate with Azure DevOps for downstream triggers
- Add artifact retention policies and access logging
