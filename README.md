# 🚀 DevOps Engineer Roadmap for 2026

![Roadmap](https://img.shields.io/badge/steps-12-blue) ![Focus](https://img.shields.io/badge/focus-AI%20Infrastructure-6E56CF) ![Level](https://img.shields.io/badge/level-intermediate--advanced-orange) ![Status](https://img.shields.io/badge/status-actively%20maintained-brightgreen)

A practical, 12-step learning path from core DevOps skills to shipping production AI systems.

## 📑 Table of Contents

- [Why This Shift Is Happening](#why-this-shift-is-happening)
- [How to Use This Roadmap](#how-to-use-this-roadmap)
- [Suggested Timeline](#suggested-timeline)
- [The 12-Step Roadmap](#the-12-step-roadmap)
- [📚 Learning Resources](#-learning-resources)
- [Quick-Reference Skill Map](#quick-reference-skill-map)
- [How to Prioritize If You're Short on Time](#how-to-prioritize-if-youre-short-on-time)
- [Signals This Work Is Landing](#signals-this-work-is-landing)
- [Final Note](#final-note)

## Why This Shift Is Happening

Traditional DevOps grew up around a fairly stable workload shape: stateless web services, databases, and predictable request/response traffic. AI workloads break several of those assumptions at once — they're GPU-bound instead of CPU-bound, their "correctness" has to be evaluated rather than just tested, their cost per request is high enough to matter on its own, and increasingly they act autonomously through agents rather than simply responding to requests.

This doesn't replace classic DevOps skills — it sits on top of them. Someone who understands Kubernetes, Terraform, and monitoring but has never scheduled a GPU workload or built an eval-gated pipeline is now missing a real, employer-visible chunk of the job.

## How to Use This Roadmap

This roadmap breaks the shift into 12 concrete skill areas, roughly ordered from foundational to advanced. Each one includes:

- Why it matters
- The underlying concepts (not just a tool list)
- What specifically to learn
- Common mistakes people make
- Where to actually learn it
- A hands-on project to prove you've learned it

Work through them in order if you're starting fresh; jump to specific sections if you already have DevOps fundamentals and just need the AI-specific pieces.

> **Note:** The projects matter more than the reading. A list of tools you've read about doesn't demonstrate anything to an employer — a small number of real, deployed, documented systems does. Steps 9 and 11 exist specifically to force that consolidation.

## Suggested Timeline

| Weeks | Focus | Steps |
|---|---|---|
| 1–4 | Core infrastructure — Docker, Kubernetes, Terraform, ArgoCD, monitoring | 5–7 |
| 5–8 | AI-specific infrastructure — GPU orchestration, model serving, AI CI/CD | 1–3 |
| 9–11 | Agentic systems & cost/security — MCP servers, inference optimization, compliance | 4, 8, 10 |
| 12–16 | Build, ship, and apply — production projects, GitHub portfolio, job applications | 9, 11, 12 |

If you already have solid classic DevOps experience (Docker, Kubernetes, Terraform, monitoring), you can likely compress weeks 1–4 significantly and move straight into the AI-specific material — steps 1–4, 8, and 10 are the ones least likely to already be covered by traditional infrastructure experience.

---

## The 12-Step Roadmap

### 1. GPU Orchestration & KEDA Autoscaling (~1–2 weeks)

**Why it matters:** GPUs are often the single most expensive line item in an AI infrastructure budget — 10–50x the cost of equivalent CPU compute. Understanding GPU orchestration is usually the clearest differentiator between a "DevOps engineer" and an "ML/AI infrastructure engineer."

**The core idea:** Kubernetes needs a device plugin to schedule GPUs, and GPUs generally can't be subdivided like CPU cores. KEDA extends the Horizontal Pod Autoscaler with "scalers" that watch external signals (queue depth, Prometheus metrics, latency) instead of just CPU/memory — important because raw GPU utilization is a poor autoscaling signal.

**What to learn:**
- Kubernetes GPU device plugins (start with the NVIDIA GPU Operator)
- Node pools, taints, and tolerations
- KEDA ScaledObjects and custom/external metric scaling
- Scale-to-zero patterns and the cold-start trade-off
- Cluster autoscaler / Karpenter for on-demand GPU node provisioning

**Key tools:** NVIDIA GPU Operator, Kubernetes, KEDA, Karpenter

**Common mistakes:**
- Using GPU utilization % as the primary autoscaling signal
- Ignoring cold-start time when scaling to zero
- Forgetting taints/tolerations, letting CPU pods land on GPU nodes

**Where to learn it:** NVIDIA GPU Operator docs, KEDA.sh "Scalers" reference, Kubernetes docs on scheduling GPUs and taints/tolerations

**Practice project:** Deploy a GPU-backed inference service that autoscales from zero based on queue depth, then load-test it and measure the cold-start penalty.

---

### 2. Model Serving (~2–3 weeks)

**Why it matters:** Training and serving a model are different disciplines. A model that works in a notebook can fall over under real concurrent load. Purpose-built serving frameworks exist because naively wrapping a model in a Flask endpoint doesn't scale.

**The core idea:** Continuous batching groups incoming requests on the fly for high throughput without punishing single-request latency. PagedAttention (vLLM) manages GPU memory for attention KV pairs like an OS manages virtual memory. vLLM optimizes for LLM throughput, TGI has tighter Hugging Face integration, and Ray Serve is general-purpose for multi-step pipelines.

**What to learn:**
- Continuous batching and paged attention (conceptually)
- Deploying with vLLM, including its OpenAI-compatible API
- TGI as an alternative serving stack
- Ray Serve for composing multi-step pipelines
- Streaming vs. batch responses and their infra implications

**Key tools:** vLLM, TGI (Hugging Face), Ray Serve

**Common mistakes:**
- Benchmarking with a single sequential request instead of concurrent load
- Ignoring GPU memory headroom for the KV cache
- Serving directly from a training-oriented framework in production

**Where to learn it:** vLLM docs and "Performance and Tuning" guide, TGI docs, Ray Serve "Model Composition" docs

**Practice project:** Stand up an OpenAI-compatible endpoint with vLLM, load-test it, and record throughput/latency at several concurrency levels.

---

### 3. AI CI/CD Pipelines (~2 weeks)

**Why it matters:** Traditional CI/CD asks "does the code compile and pass tests?" AI CI/CD has to ask "did this change make the model worse?" Evaluation has to be a first-class pipeline gate, not an afterthought.

**The core idea:** An eval suite is a fixed set of test inputs run automatically on every change, producing a quality score comparable to a baseline. Canary/blue-green deployments route a slice of traffic to a new model version and compare live metrics before full promotion. Rollback triggers need to include quality signals, not just error rates.

**What to learn:**
- Designing an evaluation suite: golden sets, LLM-as-judge scoring, rule-based checks
- Wiring an eval suite in as a required promotion gate
- Canary and blue-green deployment mechanics for model versions
- Rollback strategies triggered by live quality/latency metrics
- Building this on AWS: CodePipeline/CodeBuild or GitHub Actions into ECS/EKS/Lambda

**Key tools:** AWS CodePipeline/CodeBuild, GitHub Actions, Argo Rollouts

**Common mistakes:**
- Trusting a small aggregate eval-score drop as automatically safe
- Skipping a versioned, held-out eval set
- Full cutover deployments instead of canaries with real rollback triggers

**Where to learn it:** AWS CodePipeline/CodeBuild docs, Argo Rollouts docs (canary/analysis steps), open-source LLM evaluation frameworks

**Practice project:** Build a pipeline that runs an eval suite on every model update, only promotes above a threshold, and auto-rolls-back on regression.

---

### 4. MCP Servers & Agentic Infrastructure (~1–2 weeks)

**Why it matters:** The shift from "AI that answers questions" to "AI that takes actions" is one of the biggest changes happening right now. Model Context Protocol (MCP) is the leading open standard for connecting agents to tools and data.

**The core idea:** MCP defines a client-server relationship — a server exposes tools and resources through a standard protocol so any compatible client can use them without custom integration code. Agentic workloads need retries, session state across tool calls, and tight security boundaries.

**What to learn:**
- MCP architecture fundamentals: servers, clients, tools, resources
- Building a simple MCP server with the official Python or TypeScript SDK
- Hosting/networking: API gateways, authentication for tool access
- State, retries, and timeouts for agentic workloads
- Security boundaries: scoping tool permissions, rate-limiting, audit logging

**Key tools:** MCP SDKs (Python/TypeScript), Docker, API gateways

**Common mistakes:**
- Giving agents overly broad tool permissions "just in case"
- No audit logging of tool calls
- Treating an MCP server as stateless when the workflow needs session tracking

**Where to learn it:** The official MCP specification and SDK docs (modelcontextprotocol.io), reference server implementations from Anthropic and the community

**Practice project:** Build and deploy an MCP server exposing one real, scoped tool (e.g. a read-only DB query or ticket-creation action) with logging on every invocation.

---

### 5. Deploying AI Apps with Docker + Kubernetes (~2 weeks)

**Why it matters:** This is the load-bearing foundation everything else sits on. AI workloads introduce wrinkles (large images, GPU scheduling, model artifacts), but the underlying skills are the same ones that have anchored DevOps roles for a decade.

**The core idea:** AI/ML images are often unusually large due to CUDA libraries and model weights, making build speed and image size real operational concerns. Kubernetes' core primitives don't change, but readiness checks and storage need to account for slow model-loading and large artifacts.

**What to learn:**
- Efficient Dockerfiles: multi-stage builds, layer caching, image size
- Kubernetes fundamentals: pods, deployments, services, ingress
- Persistent storage for model weights vs. baking weights into images
- Health checks/readiness probes tuned for slow-loading AI containers
- Helm for templating and packaging manifests

**Key tools:** Docker, Kubernetes, Helm

**Common mistakes:**
- Baking multi-gigabyte model weights directly into container images
- Using default probe timings meant for lightweight web services
- Skipping resource requests/limits, letting one pod starve others

**Where to learn it:** Kubernetes docs ("Concepts" → "Workloads"), Docker's "Build best practices" guide, Helm docs and Chart Template Guide

**Practice project:** Containerize an AI app end-to-end and deploy it to Kubernetes with correctly tuned health checks and externalized model storage.

---

### 6. Infrastructure as Code (~1–2 weeks)

**Why it matters:** Clicking through a cloud console doesn't scale, isn't reviewable, and isn't reproducible. IaC turns infrastructure changes into something versioned, reviewed, and rollback-able — a baseline expectation for any serious DevOps role.

**The core idea:** Terraform computes the diff between desired and actual state and applies only necessary changes. GitOps (via ArgoCD) continuously reconciles live cluster state to match what's declared in Git, making Git the single source of truth. Progressive delivery (ArgoCD Rollouts) builds on this same foundation.

**What to learn:**
- Terraform fundamentals: providers, resources, variables, outputs
- Writing reusable Terraform modules
- State management: remote backends (S3 + DynamoDB locking)
- GitOps workflows and how ArgoCD syncs from a Git repo
- Progressive delivery via ArgoCD Rollouts

**Key tools:** Terraform, ArgoCD

**Common mistakes:**
- Storing Terraform state locally or unencrypted
- One giant monolithic Terraform config instead of composable modules
- Manually patching a cluster with kubectl, causing drift from Git

**Where to learn it:** Terraform docs ("Modules," "State"), ArgoCD docs ("Core Concepts," "GitOps"), HashiCorp Learn tutorials

**Practice project:** Define a Kubernetes cluster and its supporting cloud resources entirely in Terraform, then manage deployments via ArgoCD instead of manual kubectl.

---

### 7. Monitoring & Cost Tracking (~1–2 weeks)

**Why it matters:** AI infrastructure fails and overspends quietly if unmonitored. Monitoring turns "it's probably fine" into a verifiable answer; cost visibility keeps an AI feature from silently becoming unprofitable.

**The core idea:** Prometheus pulls/scrapes metrics on a schedule and stores them as time series, queried with PromQL. Grafana turns those into dashboards and alerts. Cost attribution for AI workloads is trickier because GPU spend is often shared across models/tenants — tools like Kubecost break that down per workload.

**What to learn:**
- Prometheus metrics collection: exporters, scrape configs, basic PromQL
- Grafana dashboards showing latency percentiles, throughput, error rate, GPU utilization
- Cost attribution per model/service
- Alerting thresholds for both health and budget overruns

**Key tools:** Prometheus, Grafana, Kubecost

**Common mistakes:**
- Tracking only averages instead of percentiles (p99 matters)
- Dashboards with no alerts
- Treating GPU cost as one lump line item instead of attributing per model/team

**Where to learn it:** Prometheus docs and PromQL guide, Grafana docs and dashboard tutorials, Kubecost docs

**Practice project:** Build a Grafana dashboard showing latency percentiles, GPU utilization, and estimated hourly cost, with at least one real alert.

---

### 8. Inference Cost Optimization (~2 weeks)

**Why it matters:** For most AI products, inference cost — not training cost — is the largest recurring expense, since it happens on every request, forever. Cutting it delivers direct, measurable, ongoing value.

**The core idea:** Quantization reduces numerical precision (16-bit → 8-bit/4-bit) to shrink memory and boost throughput, at a measured accuracy cost. Caching strategies (KV-cache reuse, semantic caching) exploit shared request structure. Spot/preemptible GPUs trade reliability for lower cost when interruption is tolerable.

**What to learn:**
- Quantization (int8/int4) and measuring its accuracy trade-off
- Batching and caching strategies: KV-cache reuse, semantic caching
- Right-sizing instance types and using spot/preemptible GPU capacity
- Model selection trade-offs: smaller/distilled models vs. largest available

**Key tools:** vLLM, TensorRT-LLM, bitsandbytes

**Common mistakes:**
- Quantizing without re-running the eval suite
- Defaulting to the largest model when a smaller one would clear the bar
- Using spot GPUs for latency-critical, non-redundant services

**Where to learn it:** vLLM/TensorRT-LLM quantization docs, bitsandbytes docs, cloud provider spot/preemptible pricing docs

**Practice project:** Cut a deployed model's per-request cost by at least 30% (quantization, caching, or right-sizing) without a measurable quality drop, and document the trade-offs.

---

### 9. Build & Deploy Production AI Systems (~4–6 weeks)

**Why it matters:** Tutorials and notebook demos don't demonstrate what employers need to see — that you can take a system from idea to something running reliably end to end. This step combines and tests every earlier skill, and is usually the biggest driver of interview callbacks.

**The core idea:** A "production" system is defined less by complexity and more by whether it handles failure gracefully, has been load-tested, and is reachable by someone other than you. Designing for failure means assuming dependencies will occasionally be slow or unavailable.

**What to learn:**
- Picking a real, narrow problem instead of a toy dataset
- Designing for failure: retries with backoff, timeouts, graceful degradation
- Load testing with realistic concurrency before calling anything "production-ready"
- Writing a basic runbook

**Key tools:** Everything from steps 1–8, combined

**Common mistakes:**
- Calling a project "production" when it's only ever run locally
- Building five shallow projects instead of two or three fully-finished ones
- Skipping failure-mode design and only building the happy path

**Where to learn it:** Well-known open-source production AI system repos (RAG pipelines, agent frameworks) as architecture references, load-testing tools like k6 or Locust

**Practice project:** Ship 3–5 small but real AI systems (a RAG search tool, an agent with scoped tool access, a classification API) that are deployed, load-tested, and documented.

---

### 10. Security & Compliance for AI (~1–2 weeks)

**Why it matters:** AI systems introduce attack surfaces that don't exist in traditional web infrastructure — prompt injection, agents tricked into misusing tool access. This is increasingly a hard requirement for shipping AI features.

**The core idea:** Prompt injection is the AI-specific analogue of injection attacks — untrusted input can try to override system instructions, and mitigations need to happen at both the model and infrastructure layers. Supply chain risk extends to model weights themselves, where provenance matters.

**What to learn:**
- Prompt injection and infrastructure-layer mitigations (filtering, scoped permissions, human-in-the-loop)
- Secrets management for API keys and model credentials
- Data residency and privacy basics
- Supply chain security for model weights and dependencies

**Key tools:** Vault or AWS Secrets Manager, OPA/Gatekeeper, SBOM tools

**Common mistakes:**
- Assuming prompt injection is "solved" by a single filter
- Hardcoding API keys or model credentials in source or images
- Downloading model weights from unverified sources

**Where to learn it:** OWASP's LLM-specific vulnerability guidance, HashiCorp Vault or AWS Secrets Manager docs, OPA/Gatekeeper docs

**Practice project:** Add authentication, rate limiting, and proper secrets management to a step-9 project, and document one prompt-injection mitigation you implemented.

---

### 11. Ship Projects to GitHub (~Ongoing)

**Why it matters:** An unshown project doesn't count toward anything. A public, well-documented GitHub portfolio is usually the primary artifact employers evaluate before an interview even happens.

**The core idea:** A README is a pitch — the goal is for a busy reviewer to understand the problem, architecture, and trade-offs within about two minutes. Depth beats breadth: three polished, deployed projects communicate more than ten half-finished ones.

**What to learn:**
- Writing READMEs that explain the problem, architecture, and trade-offs — not just a tech list
- Including architecture diagrams for infrastructure-heavy projects
- Adding CI badges and basic automated tests
- Pinning your 3–5 strongest projects

**Key tools:** GitHub, GitHub Actions, diagramming tools

**Common mistakes:**
- A README that only lists a tech stack with no explanation
- Leaving your best work buried instead of pinning it
- No CI or tests at all

**Where to learn it:** makeareadme.com and similar guides, GitHub docs on pinning repos and Actions for CI badges

**Practice project:** Polish and publish your step-9 systems with clear READMEs, an architecture diagram each, and a short demo video or GIF.

---

### 12. Apply Before the Market Saturates (~Ongoing, in parallel with step 11)

**Why it matters:** Momentum matters more than most candidates assume. AI infrastructure skills are in high demand right now, and that window narrows every month as more people build the same skills.

**The core idea:** Waiting for a "fully ready" moment before applying is usually a mistake — interviews are themselves a source of calibration. Interviewers weight a candidate's ability to walk through real trade-offs on a real project far more heavily than a polished but generic resume.

**What to learn:**
- Tailoring your resume to foreground AI infrastructure work
- Being ready to walk through your GitHub projects in real detail
- Practicing system design questions blending classic DevOps and AI-serving concerns
- Applying broadly rather than waiting only for "perfect fit" postings

**Key tools:** LinkedIn, AngelList/Wellfound, direct company applications, your GitHub portfolio

**Common mistakes:**
- Waiting until every roadmap item feels "complete" before applying
- Submitting a generic resume that buries the AI infrastructure projects
- Only applying to roles with "AI" explicitly in the title

**Where to learn it:** AI/ML-focused job boards, mock system-design interview practice for AI infrastructure scenarios

**Practice project:** Apply to at least 5–10 relevant roles per week once steps 9–11 are underway, and track which resume framing and project highlights get the most responses.

---

## 📚 Learning Resources

A curated, categorized list of official docs, guides, and tools mapped to each stage of the roadmap. Bookmark this section — it's the one you'll come back to.

### 🧱 Foundations — Containers, Orchestration & IaC (Steps 5–6)

| Resource | Type | Link |
|---|---|---|
| Kubernetes Official Docs | Docs | https://kubernetes.io/docs/home/ |
| Kubernetes "Scheduling GPUs" | Docs | https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/ |
| Docker Build Best Practices | Guide | https://docs.docker.com/build/building/best-practices/ |
| Helm Docs & Chart Template Guide | Docs | https://helm.sh/docs/ |
| Terraform Docs (Modules & State) | Docs | https://developer.hashicorp.com/terraform/docs |
| HashiCorp Learn — Terraform Tutorials | Tutorials | https://developer.hashicorp.com/terraform/tutorials |
| ArgoCD Docs (Core Concepts, GitOps) | Docs | https://argo-cd.readthedocs.io/ |
| Argo Rollouts Docs | Docs | https://argo-rollouts.readthedocs.io/ |

### ⚡ AI-Specific Infrastructure — GPU, Serving & CI/CD (Steps 1–3)

| Resource | Type | Link |
|---|---|---|
| NVIDIA GPU Operator Docs | Docs | https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html |
| KEDA Docs — Scalers Reference | Docs | https://keda.sh/docs/latest/scalers/ |
| Karpenter Docs | Docs | https://karpenter.sh/docs/ |
| vLLM Docs — Performance & Tuning | Docs | https://docs.vllm.ai/ |
| Hugging Face TGI Docs | Docs | https://huggingface.co/docs/text-generation-inference |
| Ray Serve Docs — Model Composition | Docs | https://docs.ray.io/en/latest/serve/index.html |
| AWS CodePipeline Docs | Docs | https://docs.aws.amazon.com/codepipeline/ |
| AWS CodeBuild Docs | Docs | https://docs.aws.amazon.com/codebuild/ |
| GitHub Actions Docs | Docs | https://docs.github.com/en/actions |

### 🤖 Agentic Systems — MCP & Tool Infrastructure (Step 4)

| Resource | Type | Link |
|---|---|---|
| Model Context Protocol — Spec & SDKs | Docs | https://modelcontextprotocol.io/ |
| MCP Reference Server Implementations | Code examples | https://github.com/modelcontextprotocol/servers |

### 📊 Monitoring & Cost (Step 7)

| Resource | Type | Link |
|---|---|---|
| Prometheus Docs — PromQL Guide | Docs | https://prometheus.io/docs/prometheus/latest/querying/basics/ |
| Grafana Docs & Dashboard Tutorials | Docs | https://grafana.com/docs/grafana/latest/ |
| Kubecost Docs (GPU/K8s Cost Allocation) | Docs | https://docs.kubecost.com/ |

### 💰 Inference Cost Optimization (Step 8)

| Resource | Type | Link |
|---|---|---|
| vLLM Quantization Support | Docs | https://docs.vllm.ai/en/latest/quantization/ |
| NVIDIA TensorRT-LLM | Repo/Docs | https://github.com/NVIDIA/TensorRT-LLM |
| bitsandbytes (int8/int4 quantization) | Repo/Docs | https://github.com/bitsandbytes-foundation/bitsandbytes |

### 🏗️ Production Systems & Load Testing (Step 9)

| Resource | Type | Link |
|---|---|---|
| k6 Load Testing Docs | Docs | https://k6.io/docs/ |
| Locust Docs | Docs | https://locust.io/ |

### 🔒 Security & Compliance (Step 10)

| Resource | Type | Link |
|---|---|---|
| OWASP Top 10 for LLM Applications | Guide | https://owasp.org/www-project-top-10-for-large-language-model-applications/ |
| HashiCorp Vault Docs | Docs | https://developer.hashicorp.com/vault/docs |
| AWS Secrets Manager Docs | Docs | https://docs.aws.amazon.com/secretsmanager/ |
| Open Policy Agent (OPA) / Gatekeeper Docs | Docs | https://www.openpolicyagent.org/docs/latest/ |

### 📦 Portfolio & Career (Steps 11–12)

| Resource | Type | Link |
|---|---|---|
| Make a README | Guide | https://www.makeareadme.com/ |
| GitHub Docs — Pinning Repositories | Docs | https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/pinning-items-to-your-profile |
| GitHub Actions — Adding a Status Badge | Docs | https://docs.github.com/en/actions/monitoring-and-troubleshooting-workflows/adding-a-workflow-status-badge |

> 💡 **Tip:** Don't try to read everything before building. Skim a doc's "Getting Started" section, start the practice project for that step, and come back to the deeper reference pages when you hit a specific problem. That's how the concepts actually stick.

---

## Quick-Reference Skill Map

| Layer | Skills | Core Tools |
|---|---|---|
| Foundations | Containers, orchestration, IaC, monitoring | Docker, Kubernetes, Terraform, ArgoCD, Prometheus, Grafana |
| AI-Specific Infra | GPU scheduling, model serving, AI CI/CD | NVIDIA GPU Operator, KEDA, vLLM, TGI, Ray Serve |
| Agentic Systems | MCP servers, agent infra | MCP SDKs, API gateways |
| Optimization | Cost tracking, inference optimization | Kubecost, TensorRT-LLM, quantization libraries |
| Governance | Security & compliance | Vault, OPA/Gatekeeper, SBOM tools |
| Portfolio | Shipping & applying | GitHub, GitHub Actions, job boards |

## How to Prioritize If You're Short on Time

1. **Steps 5–7** — nothing else is credible without solid container/orchestration/monitoring fundamentals
2. **Steps 1–2** — the two AI-specific skills employers most consistently ask about
3. **Step 9** — a single well-built, well-documented production system demonstrates more than partial progress on everything else combined
4. **Step 11** — an undocumented project provides almost no signal to a reviewer

Steps 3, 4, 8, and 10 add real depth but are easier to pick up once you're already in a role.

## Signals This Work Is Landing

- You can explain a design trade-off in your project (e.g. why quantization over a smaller model, or canary over blue-green) without reciting a definition
- Your deployed systems have been load-tested and have at least one documented failure mode you handled deliberately
- A reviewer can understand what you built and why within two minutes of reading your README
- You can walk through your own cost/latency numbers for a deployed model, not just describe the concept of cost optimization

## Final Note

This roadmap prioritizes breadth-with-depth: enough of each area to be genuinely useful, backed by real deployed projects rather than tutorials alone. The market rewards people who can show working systems and explain the decisions behind them — not just a list of tools they've read about. Treat the practice project in each section as the actual deliverable, and the reading as just what gets you there.
