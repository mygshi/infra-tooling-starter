# 🛠️ Docker-Based CI/CD Pipeline Using Bamboo, Artifactory, and Octopus Deploy

This pipeline demonstrates how to build, version, and deploy containerized C-based applications using Bamboo for CI, Artifactory for image storage, and Octopus Deploy for multi-environment rollout.

---

## 🚦 Overview

- **Language:** C
- **Application Type:** Video recognition services
- **Source Control:** Bitbucket
- **CI/CD Tools:** Bamboo (CI), Artifactory (Docker registry), Octopus Deploy (release automation)
- **Runtime:** Linux VMs running Docker
- **Environments:** Dev → Test (Staging) → Prod
- **Versioning Scheme:** `<Major>.<Month>.<Day>.<Build#>` (e.g. `2.08.07.187`)

---

## 🧱 CI Pipeline (Bamboo)

### 🧩 Structure

**1. `Get Version` Step:**

- Generates a version string using:
  - Application major version (from a version file or param)
  - Current date
  - Bamboo build number
- Injects the version into subsequent pipeline steps via environment variable

**2. `Build Job`:**

- Executes the Docker build using provided `Dockerfile`
- Pushes image to internal Artifactory Docker registry using the version as the tag
- Never uses `latest` to prevent ambiguity
- Cleans up local Docker artifacts post-push

**3. `Create Release Job`:**

- Initiates Octopus Deploy releases for Dev, Test, and Prod
- Each release references the image tag corresponding to the version
- Manual vs. automatic Dev deploy is configurable (WIP improvement)

---

## 🚀 CD Pipeline (Octopus Deploy)

### 📦 Release Workflow

**Environment Target:** Dedicated Linux VMs

**Deployment Steps:**

1. **Pull Image**

   - Fetch Docker image from Artifactory using parameterized version tag

2. **Stop Existing Container**

   - Gracefully stop the existing service container

3. **Start New Container**

   - Launch container with env-specific Docker flags and variables
   - Parameters passed using Octopus variable sets

4. **Health Check**

   - Check Docker logs for startup success
   - Validate ports are open and listening as expected

5. **Cleanup**
   - `docker system prune` to remove unused images, volumes, networks

### 🔁 Rollback Strategy

- Each release is versioned, so rollback = re-deploy previous release in Octopus
- Rolling deployments allow for safe fallback with minimized downtime

---

## 🔍 Observability

- **Startup validated via Docker logs + port checks**
- **Health check failures block promotion to next stage**
- **Test mirrors Prod closely for early validation**
- Manual alerting and logs are monitored during deploys (future work: alerting automation)

---

## 🧠 Lessons Learned

- Strict versioning with dates + build numbers avoids ambiguity and supports reproducible releases
- Not using `latest` helps isolate builds during debugging and rollback
- Automating `DEV` deploys is a worthwhile next step for developer velocity
- Centralizing Docker cleanup via `prune` prevents node bloat over time
- Even simple health checks catch 90%+ of deploy-time issues early

---

## 📌 Future Improvements

- Automate Dev environment deployment post-build
- Add Prometheus/Grafana monitoring hooks
- Add semantic validation of Docker image before promotion
