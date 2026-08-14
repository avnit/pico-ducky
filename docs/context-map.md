# Context Map — `pico-ducky`

> Auto-generated architecture & deployment context map. Summarizes the core application, container/cloud footprint, and database connections. Regenerate after significant structural changes.

**Repo:** `avnit/pico-ducky` · **Fork** · Public · Primary language: Python · Default branch: `main` · Files: 3582

**Description:** Create a USB Rubber Ducky like device using a Raspberry PI Pico

## 1. Core application

<h1 align="center">pico-ducky</h1>

- **Frameworks / runtime:** FastAPI + Uvicorn, Express / Node, Next.js
- **Entry points:** `gemini skills/devops-github-actions-generator/assets/templates/action/javascript/index.js`, `skills/devops-github-actions-generator/assets/templates/action/javascript/index.js`
- **Listens on port(s):** 80, 443, 3000, 3306, 5432, 8000

## 2. Containers & cloud applications

**Containers:**
- `gemini skills/devops-dockerfile-generator/examples/golang-distroless.Dockerfile`
- `gemini skills/devops-dockerfile-generator/examples/java-springboot.Dockerfile`
- `gemini skills/devops-dockerfile-generator/examples/nextjs-production.Dockerfile`
- `gemini skills/devops-dockerfile-generator/examples/nodejs-multistage.Dockerfile`
- `gemini skills/devops-dockerfile-generator/examples/python-fastapi.Dockerfile`
- `gemini skills/devops-dockerfile-validator/examples/bad-example.Dockerfile`
- `gemini skills/devops-dockerfile-validator/examples/golang-distroless.Dockerfile`
- `gemini skills/devops-dockerfile-validator/examples/good-example.Dockerfile`
- `gemini skills/devops-dockerfile-validator/examples/python-optimized.Dockerfile`
- `gemini skills/devops-dockerfile-validator/examples/security-issues.Dockerfile`
- `gemini skills/devops-dockerfile-validator/scripts/dockerfile-validate.sh`
- `gemini skills/devops-dockerfile-validator/tests/fixtures/copy-before-yarn-lock-read.Dockerfile`

**Kubernetes / Helm:**
- `gemini skills/devops-helm-generator/examples/webapp/Chart.yaml`
- `gemini skills/devops-helm-generator/examples/webapp/values.yaml`
- `gemini skills/devops-helm-validator/test/test-crd-chart/Chart.yaml`
- `gemini skills/devops-helm-validator/test/test-crd-chart/values.yaml`
- `gemini skills/devops-helm-validator/test/test-workload-chart/Chart.yaml`
- `gemini skills/devops-helm-validator/test/test-workload-chart/values-pinned-tag.yaml`
- `gemini skills/devops-helm-validator/test/test-workload-chart/values.yaml`
- `skills/devops-helm-generator/examples/webapp/Chart.yaml`
- `skills/devops-helm-generator/examples/webapp/values.yaml`
- `skills/devops-helm-validator/test/test-crd-chart/Chart.yaml`

**Cloud deploy / serverless manifests:**
- `gemini skills/devops-helm-generator/examples/webapp/templates/service.yaml`
- `skills/devops-helm-generator/examples/webapp/templates/service.yaml`

**Infrastructure as Code:**
- `gemini skills/devops-ansible-generator/assets/templates/playbook/basic_playbook.yml`
- `gemini skills/devops-ansible-generator/assets/templates/project/ansible.cfg`
- `gemini skills/devops-ansible-generator/test/playbooks/nginx-tls-playbook.yml`
- `gemini skills/devops-ansible-validator/test/playbooks/bad-playbook.yml`
- `gemini skills/devops-ansible-validator/test/playbooks/good-playbook.yml`
- `gemini skills/devops-ansible-validator/test/playbooks/regression-inline-fqcn.yml`
- `gemini skills/devops-ansible-validator/test/playbooks/regression-mixed-import.yml`
- `gemini skills/devops-terraform-generator/assets/minimal-project/main.tf`
- `gemini skills/devops-terraform-generator/assets/minimal-project/outputs.tf`
- `gemini skills/devops-terraform-generator/assets/minimal-project/variables.tf`

**Detected cloud platforms / services:** Vertex AI / Gemini (GCP), GKE / Kubernetes, AWS, Azure, Terraform, Ansible

## 3. Database connections

**Datastores in use:** PostgreSQL / AlloyDB, MySQL / MariaDB, MongoDB, Redis, Elasticsearch, InfluxDB

**Referenced in:**
- `gemini skills/devops-ansible-validator/scripts/scan_secrets.sh`
- `gemini skills/devops-azure-pipelines-validator/scripts/check_security.py`
- `gemini skills/devops-fluentbit-generator/scripts/generate_config.py`
- `gemini skills/devops-fluentbit-generator/scripts/test_generate_config.py`
- `gemini skills/devops-fluentbit-validator/scripts/validate_config.py`
- `gemini skills/devops-fluentbit-validator/tests/test_validate_config.py`
- `gemini skills/devops-github-actions-generator/examples/workflows/monorepo-ci.yml`
- `gemini skills/devops-gitlab-ci-generator/assets/templates/basic-pipeline.yml`
- `gemini skills/devops-gitlab-ci-validator/examples/.gitlab-ci-local/expanded-gitlab-ci.yml`
- `gemini skills/devops-gitlab-ci-validator/examples/complex-workflow.gitlab-ci.yml`

## 4. Architecture diagram

```mermaid
flowchart TD
  User([User / Client])
  UI["Frontend:80/443/3000<br/>Next.js"]
  App["pico-ducky<br/><small>index.js</small><br/>FastAPI + Uvicorn / Express / Node"]
  AI["Vertex AI / Gemini<br/>(LLM / Agent Engine)"]
  DB0[("PostgreSQL / AlloyDB")]
  DB1[("MySQL / MariaDB")]
  DB2[("MongoDB")]
  DB3[("Redis")]
  SVC0["AWS"]
  SVC1["Azure"]
  Img["Container image<br/>(Docker)"]
  TF["Terraform<br/>(infra)"]
  Deploy["GKE / Kubernetes"]
  User --> UI
  UI --> App
  App --> AI
  App --> DB0
  App --> DB1
  App --> DB2
  App --> DB3
  App --> SVC0
  App --> SVC1
  App -.deploy.-> Img
  Img -.deploy.-> TF
  TF -.deploy.-> Deploy
```

## 5. Security posture

- **Static scan findings:** 42 critical, 101 high, 34 medium, 10 low

| Severity | Rule | File:Line |
|---|---|---|
| critical | aws-access-key-id | `gemini skills/devops-ansible-validator/references/security_checklist.md:29` |
| critical | db-url-with-password | `gemini skills/devops-github-actions-generator/examples/workflows/monorepo-ci.yml:223` |
| critical | db-url-with-password | `gemini skills/devops-github-actions-generator/references/modern-features.md:218` |
| critical | db-url-with-password | `gemini skills/devops-github-actions-generator/references/modern-features.md:344` |
| critical | db-url-with-password | `gemini skills/devops-github-actions-validator/references/modern_features.md:307` |
| critical | db-url-with-password | `gemini skills/devops-gitlab-ci-generator/assets/templates/basic-pipeline.yml:152` |
| critical | db-url-with-password | `gemini skills/devops-gitlab-ci-generator/references/common-patterns.md:421` |
| critical | aws-access-key-id | `gemini skills/devops-gitlab-ci-validator/docs/best-practices.md:196` |

---
_Generated by repo context-mapping pass on 2026-08-13._