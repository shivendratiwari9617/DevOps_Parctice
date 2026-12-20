# Senior SRE / Platform / DevOps Local Lab: Master Plan

Target: Senior SRE, Platform and DevOps engineer roles (10+ years) at top product companies.
Runs fully on a laptop. No cloud account is needed.

---

## 1. Design principles

1. **Each module runs on its own.** Every tool can be started alone with one command.
2. **Modules can be combined.** All modules join a shared Docker network (`sre-lab-net`) and a shared kind/k3d cluster, so you can run any 2, 3 or all of them together.
3. **Two common tools for the same job.** Where two tools are widely used for the same purpose, both are included (for example, Loki vs ELK). Use either one, or both to compare them.
4. **Plan by RAM.** Every module states how much RAM it needs. Ready-made stacks (presets) are grouped by laptop size.
5. **Two independent tracks: Docker first, Kubernetes optional.**
   - **Docker track (default, complete on its own):** needs only Docker Desktop and Git. Every module, exercise, break-fix scenario, game day and depth level (L1–L5) can be done in Docker Compose. Nothing else needs installing; even scanners and load-testing tools run as containers.
   - **Kubernetes track (optional, when a cluster is available):** the same modules and exercises, plus Kubernetes-specific depth. Works with kind, k3d, minikube, Docker Desktop's built-in Kubernetes, or any cluster your `kubeconfig` points to.
   - `lab.ps1` checks. whether a Kubernetes cluster is reachable. With no cluster, the Kubernetes track is hidden and nothing breaks.
   - For Kubernetes-only tools (Argo CD, Kyverno, KEDA and others), the Docker track teaches the same skill with a **Docker-native equivalent**. It can also run the real tool inside a k3s **container** started by Compose; this needs no Kubernetes installation or setup. Section 15 maps each tool for both tracks.
6. **Every module has the same set of practice material:** setup → configure → exercises → break it → fix it → runbook → interview questions.
7. **IaC is a separate lab.** Terraform and Ansible live in `iac-lab/` (section 9).
8. **Free editions by default.** Every tool runs on its free edition with all free features set up. Paid tools stay in the plan, but no trial licence is ever turned on by the lab; you can turn one on yourself (section 12).
9. **Depth first.** The most commonly used SRE tools at top product companies are marked **Core**. Each gets a 5-level deep-dive curriculum (section 14). Other tools are **Extended**.
10. **Real applications.** Practise on real multi-service applications, not toy containers (section 13).
11. **More than tools.** Senior interviews also test system design, resilience patterns, Linux troubleshooting under time pressure, and leadership (sections 16–20).
12. **Out of scope:** coding and scripting rounds (separate plan), and real cloud accounts (cloud ideas are only covered through LocalStack in the IaC lab).

---

## 2. Folder structure

```
sre-lab/
├── lab.ps1                      # Single CLI to start/stop any module or stack
├── .env                         # Shared versions, ports, passwords (lab only)
├── modules/
│   └── <id>-<tool>/
│       ├── module.yaml          # name, category, tier (Core/Extended), RAM, ports, depends_on, alternative, licence
│       ├── docker/compose.yml   # Docker track (default; complete on its own)
│       ├── k8s/                 # Kubernetes track (used only when a cluster is available)
│       │   ├── values.yaml      #   Helm values (or kustomization.yaml)
│       │   └── manifests/       #   Extra manifests (Jobs, CronJobs, policies, dashboards)
│       ├── verify.ps1           # The same checks for whichever track is running
│       ├── config/              # Tool configuration (rules, dashboards, pipelines...)
│       ├── exercises/           # Graded tasks: L1 basic → L4 senior
│       ├── break-fix/           # Failure scenarios with hints and solutions
│       ├── runbook.md
│       └── interview.md
├── stacks/                      # Presets: lists of modules to start together
├── clusters/                    # kind / k3d cluster definitions
├── apps/                        # Real sample apps: otel-demo, online-boutique, payflow (section 13)
├── licenses/                    # Manual guides for optional paid upgrades only (no keys, nothing auto-enabled)
├── scenarios/                   # Exercises that span several modules
├── drills/                      # Timed Linux / network troubleshooting drills (section 18)
└── docs/                        # SLO templates, postmortems, on-call guide, design/ (16), behavioral/ (19), readiness.md (20)
```

**`lab.ps1` usage (planned):**

```powershell
.\lab.ps1 list                               # all modules with RAM and status
.\lab.ps1 up prometheus                      # one tool
.\lab.ps1 up prometheus grafana loki         # several tools together
.\lab.ps1 stack observability-lite           # preset stack
.\lab.ps1 up kafka                           # Docker track (default, no Kubernetes needed)
.\lab.ps1 up kafka -Mode k8s                 # Kubernetes track (only if a cluster is reachable)
.\lab.ps1 tracks                             # shows which tracks are available on this laptop
.\lab.ps1 verify kafka                       # checks for the running track
.\lab.ps1 status                             # running modules + RAM usage
.\lab.ps1 down grafana                       # stop one
.\lab.ps1 down -All -Purge                   # stop everything and delete data
.\lab.ps1 scenario kafka-consumer-lag        # start a multi-module scenario
```

Dependencies are resolved automatically. For example, `up grafana` asks whether to also start a data source.

---

## 3. Module catalog

RAM figures are approximate for a small lab setup.
D + K = complete on the Docker track (no Kubernetes needed); also runs on the Kubernetes track when a cluster is available (see section 15).

### 3.1 Foundation

| ID | Purpose | Tool A | Tool B (alternative) | Modes | RAM |
|---|---|---|---|---|---|
| F01 | Container runtime | Docker + Compose | Podman (optional) | Host | — |
| F02 | Local Kubernetes | **kind** (3 nodes) | **k3d** (minikube optional); **k3s in Compose** for Compose mode | D + K | 2–3 GB |
| F03 | Packaging | Helm | Kustomize | D + K | — |
| F04 | Ingress / Gateway API | **Traefik** | **Envoy Gateway** | D + K | 0.2 GB |
| F05 | Local Git server | **Gitea** | GitLab CE (heavy) | D + K | 0.3 / 4 GB |
| F06 | Container registry | Docker `registry:2` | **Harbor** | D + K | 0.1 / 2 GB |
| F07 | S3-compatible object storage | **SeaweedFS** (default) | MinIO (pinned community image) | D + K | 0.3 GB |
| F08 | Sample real applications | **OpenTelemetry Demo (Astronomy Shop)** | **Online Boutique** + **PayFlow** (built for this lab) | D + K | 1–6 GB (see section 13) |
| F09 | Kubernetes networking (CNI) | **Cilium + Hubble** | **Calico** | D + K | 0.5 GB |
| F10 | Linux and networking troubleshooting | strace, tcpdump, ss, perf, eBPF tools (bcc, bpftrace) | Wireshark, netshoot container | D + K | 0.2 GB |
| F11 | Data stores + high availability | **PostgreSQL** (+ PgBouncer, streaming replication, **Patroni** + etcd automatic failover) | **Valkey / Redis** (replication + **Sentinel** failover) | D + K | 0.5–1.5 GB |
| F12 | Developer portal (platform engineering) | **Backstage** | Port (free tier, optional) | D + K | 1 GB |
| F13 | Kubernetes cost visibility | **OpenCost** | Kubecost (free tier) | D + K | 0.3 GB |
| F14 | Load balancers / reverse proxies | **NGINX** (open source) | **HAProxy** (+ Keepalived virtual IP for failover) | D + K | 0.1 GB |

> Note: the community `ingress-nginx` controller was retired in March 2026, so this lab uses Gateway API controllers.

### 3.2 Monitoring and observability (SRE core)

| ID | Purpose | Tool A | Tool B | Modes | RAM |
|---|---|---|---|---|---|
| M01 | Metrics | **Prometheus** | **VictoriaMetrics** | D + K | 0.5–1 GB |
| M02 | Exporters | node-exporter, cAdvisor, kube-state-metrics, postgres/redis/kafka exporters | — | D + K | 0.3 GB |
| M03 | Dashboards | **Grafana** | — | D + K | 0.3 GB |
| M04 | Alerting | **Alertmanager** | **Grafana Alerting** | D + K | 0.1 GB |
| M05 | Alert receivers (lab) | Mailpit (email) | Webhook receiver (Slack-style) | D + K | 0.1 GB |
| M06 | Logs | **Loki + Grafana Alloy** | **ELK / EFK** (Elasticsearch, Kibana, Fluent Bit; Basic licence) + **OpenSearch** | D + K | 0.5 / 3–4 GB |
| M07 | Tracing | **Jaeger** | **Grafana Tempo** | D + K | 0.3–0.5 GB |
| M08 | Telemetry pipeline | **OpenTelemetry Collector** | Grafana Alloy | D + K | 0.2 GB |
| M09 | Long-term metrics / HA | **Thanos** | **Grafana Mimir** | D + K | 1–2 GB |
| M10 | Black-box / synthetic checks | **Blackbox Exporter** | **Uptime Kuma** | D + K | 0.1 GB |
| M11 | Continuous profiling | Grafana Pyroscope | Parca | D + K | 0.3 GB |
| M12 | SLO tooling | **Sloth** (generates SLO rules) | **Pyrra** | D + K | 0.1 GB |

### 3.3 SRE reliability practice

| ID | Purpose | Tool A | Tool B | Modes | RAM |
|---|---|---|---|---|---|
| S01 | Load and performance testing | **k6** | **Locust** (JMeter optional) | D + K | 0.3 GB |
| S02 | Chaos engineering | **Chaos Mesh** | **LitmusChaos** | D + K | 0.5–1 GB |
| S03 | Autoscaling | HPA + metrics-server | **KEDA** (scales on Kafka lag) | D + K | 0.2 GB |
| S04 | Backup / disaster recovery | **Velero** (+ object storage from F07) | etcd snapshot (manual) | D + K | 0.3 GB |
| S05 | Service mesh / resilience | **Linkerd** | **Istio** | D + K | 0.5 / 1.5 GB |
| S06 | Incident management | Alertmanager routing + runbook links + postmortem templates | Simulated on-call rotation | D + K | — |
| S07 | Capacity planning | Prometheus recording rules + `predict_linear` | Grafana capacity dashboards | D + K | — |

### 3.4 CI/CD and GitOps

| ID | Purpose | Tool A | Tool B | Modes | RAM |
|---|---|---|---|---|---|
| C01 | CI server | **Jenkins** (controller + Kubernetes agents) | **GitLab CI** (with F05 GitLab) or Gitea Actions | D + K | 1–2 GB |
| C02 | GitOps | **Argo CD** | **Flux** | D + K | 1 / 0.3 GB |
| C03 | Progressive delivery | **Argo Rollouts** (canary / blue-green) | Flagger | D + K | 0.2 GB |

### 3.5 Messaging

| ID | Purpose | Tool A | Tool B | Modes | RAM |
|---|---|---|---|---|---|
| K01 | Event streaming | **Kafka** (KRaft mode, 1 or 3 brokers) | **RabbitMQ** | D + K | 1–4 / 0.3 GB |
| K02 | Kafka on Kubernetes | **Strimzi Operator** | — | D + K | 0.5 GB + brokers |
| K03 | Kafka UI | **Kafka UI** (kafbat) | **AKHQ** | D + K | 0.3 GB |
| K04 | Kafka monitoring | JMX exporter + Kafka Exporter (consumer lag) | Burrow | D + K | 0.2 GB |
| K05 | Schemas and connectors | **Schema Registry + Kafka Connect** (Debezium change data capture from PostgreSQL) | Apicurio Registry | D + K | 1.5 GB |
| K06 | Confluent Platform | **Confluent Community components** (Schema Registry, REST Proxy, ksqlDB) | Control Center, RBAC, Tiered Storage (optional, needs a licence you turn on) | D + K | 3–4 GB |
| K07 | Cross-cluster replication | **MirrorMaker 2** | Confluent Cluster Linking | D + K | 0.5 GB |

### 3.6 Security and compliance (DevSecOps)

| ID | Purpose | Tool A | Tool B | Modes | RAM |
|---|---|---|---|---|---|
| X01 | Code quality / static analysis | **SonarQube** Community | Semgrep | D + K | 2–3 GB |
| X02 | Secret scanning | **Gitleaks** | **TruffleHog** | D + K | — |
| X03 | Image / filesystem scanning | **Trivy** | **Grype** | D + K | — |
| X04 | SBOM + image signing | **Syft + Cosign** | Trivy SBOM | D + K | — |
| X05 | Secrets management | **HashiCorp Vault** (Community) + External Secrets Operator | **Sealed Secrets** / OpenBao | D + K | 0.3 GB |
| X06 | Kubernetes admission policy | **Kyverno** | **OPA Gatekeeper** | D + K | 0.5 GB |
| X07 | Runtime threat detection | **Falco** | Tetragon | D + K | 0.3 GB |
| X08 | CIS / compliance scanning | **kube-bench** | **Kubescape** | D + K | — |
| X09 | Application security testing | **OWASP ZAP** | Nuclei | D + K | 0.5 GB |
| X10 | Certificates | **cert-manager** | — | D + K | 0.1 GB |

---

## 4. Ready-made stacks by RAM

| Stack | Modules | Approx. RAM | Laptop |
|---|---|---|---|
| `single-<tool>` | Any one module | 0.1–3 GB | 8 GB |
| `metrics-basic` | M01 + M02 + M03 + M04 + M05 | ~1.5 GB | 8 GB |
| `observability-lite` | metrics-basic + Loki + Tempo + OTel + PayFlow app | ~3 GB | 8–16 GB |
| `otel-demo` | OpenTelemetry Demo (Astronomy Shop) + its full observability stack | ~5–6 GB | 16 GB |
| `boutique-k8s` | kind + Cilium + Online Boutique + kube-prometheus-stack + Argo CD | ~7 GB | 16 GB |
| `observability-full` | observability-lite + ELK + Jaeger + Thanos + Pyroscope + Sloth | ~8 GB | 16–32 GB |
| `kafka-sre` | Kafka (3 brokers) + Kafka UI + exporters + Prometheus/Grafana + KEDA | ~6 GB | 16 GB |
| `cicd-core` | Gitea + Jenkins + registry + Trivy + Gitleaks | ~3 GB | 8–16 GB |
| `cicd-secure` | cicd-core + SonarQube + Syft/Cosign | ~6 GB | 16 GB |
| `gitops` | kind + Argo CD + Argo Rollouts + Gitea + registry | ~5 GB | 16 GB |
| `k8s-security` | kind + Kyverno + Falco + Vault + kube-bench + cert-manager | ~5 GB | 16 GB |
| `chaos-reliability` | kind + sample apps + observability-lite + Chaos Mesh + k6 | ~7 GB | 16 GB |
| `full-platform` | Everything above (pick one tool for each job) | ~18–22 GB | 32 GB |

---

## 5. Standard contents of each module

Each module includes the same items:

1. **`module.yaml`:** metadata, RAM needs, ports, dependencies, alternative tool.
2. **Quick start:** one command to start it and one to check it is working.
3. **Configuration:** working configuration files, with comments explaining production choices.
4. **Exercises:**
   - **L1 Basics:** install, open the UI, view first metrics or logs.
   - **L2 Operate:** configure, tune, back up, upgrade.
   - **L3 Integrate:** connect to two or more other modules.
   - **L4 Senior:** scale, high availability, design trade-offs, cost and capacity.
   - **L5 Internals and interview mastery** (Core tools only; see section 14).
5. **Break-fix scenarios:** 3–5 scripted failures, with hints and solutions.
6. **Runbook:** symptoms → diagnosis → fix → prevention.
7. **Interview questions:** common senior-level questions with model answers.
8. **Production gaps:** what still differs from a real production setup (high availability, authentication, storage, multi-tenancy).

---

## 6. Build plan (phases and steps)

Status key: `[ ]` todo, `[x]` done. Each phase finishes with a check that it works.

### Phase 0: Laptop setup (about 1 hour)

**Docker track (required):**
- [ ] 0.1 Turn on WSL2 and give it enough RAM (`.wslconfig`: memory, processors, swap)
- [ ] 0.2 Install Docker Desktop (WSL2 backend) and Git; nothing else is required
- [ ] 0.3 Pre-pull the containerised CLIs (trivy, grype, gitleaks, syft, cosign, k6, locust, netshoot) so no host installs are needed

**Kubernetes track (optional; skip if you have no cluster):**
- [ ] 0.4 Install kubectl, helm, k9s, plus one of kind / k3d / minikube, or turn on Docker Desktop's built-in Kubernetes
- [ ] 0.5 Point `kubeconfig` at the cluster

**Both:**
- [ ] 0.6 Run a pre-flight script that checks RAM, CPU, disk, Docker, and the optional Kubernetes cluster
- **Check:** `.\lab.ps1 doctor` passes the Docker track checks; Kubernetes track checks pass only if a cluster was set up

### Phase 1: Lab framework
- [ ] 1.1 `lab.ps1` CLI: list / up / down / status / stack / scenario / doctor
- [ ] 1.2 Shared `.env` with fixed (pinned) image versions
- [ ] 1.3 Shared Docker network and naming conventions
- [ ] 1.4 kind and k3d cluster configs (1 control-plane + 2 workers, local registry)
- [ ] 1.5 `module.yaml` format and dependency handling
- [ ] 1.6 Track detection: the Docker track is always on; the Kubernetes track turns on only if `kubectl` can reach a cluster
- [ ] 1.7 Optional k3s container started by Compose, for running Kubernetes-only tools on the Docker track (no Kubernetes setup needed)
- [ ] 1.8 `verify.ps1` runs the same checks on either track; `.\lab.ps1 verify <module>`
- **Check:** `up`, `down` and `verify` work on a dummy module with Docker only; also on Kubernetes if a cluster exists

### Phase 2: Foundation (F02–F08)
- [ ] 2.1 kind / k3d cluster + Gateway API (Traefik / Envoy Gateway)
- [ ] 2.2 Gitea (+ optional GitLab CE)
- [ ] 2.3 Registry (`registry:2` / Harbor)
- [ ] 2.4 Object storage (MinIO / SeaweedFS)
- [ ] 2.5 Sample real applications (section 13): OpenTelemetry Demo, Online Boutique, and the PayFlow app built for this lab, each with Docker Compose files, Helm charts and built-in fault switches
- [ ] 2.6 Cilium + Hubble (or Calico) as the Kubernetes network layer; PostgreSQL + PgBouncer and Valkey
- [ ] 2.7 Linux troubleshooting toolbox (netshoot container + eBPF tools)
- [ ] 2.8 NGINX and HAProxy load balancers in front of the apps (L4 and L7, health checks, timeouts, connection limits, Keepalived failover), exporters and dashboards
- [ ] 2.9 Database high availability: PostgreSQL primary + 2 replicas with Patroni + etcd; Valkey with Sentinel; replica-lag and failover alerts
- **Check:** the apps are reachable through the gateway and images are in the local registry

### Phase 3: Metrics, dashboards, alerting (M01–M05, M10)
- [ ] 3.1 Prometheus: scrape configs, relabeling, recording rules, retention
- [ ] 3.2 Exporters: node, cAdvisor, kube-state-metrics, PostgreSQL, Redis
- [ ] 3.3 VictoriaMetrics as the alternative (same scrape targets), with a comparison exercise
- [ ] 3.4 Grafana: data sources and dashboards set up from files, folders, variables
- [ ] 3.5 Dashboards: USE method (resources), RED method (requests), Golden Signals, Kubernetes, Kafka, Jenkins
- [ ] 3.6 Alertmanager: routing tree, grouping, inhibition, silences, Mailpit and webhook receivers
- [ ] 3.7 Grafana Alerting as the alternative
- [ ] 3.8 Blackbox exporter / Uptime Kuma: HTTP, TCP, TLS-expiry and DNS checks
- [ ] 3.9 Alert rules library: host, container, Kubernetes, app, database, certificate, monitoring-of-monitoring (`absent()`, scrape failures)
- **Check:** stopping a service causes a page in under 2 minutes, and the alert links to its runbook

### Phase 4: Logs, traces, profiling, telemetry pipeline (M06–M09, M11)
- [ ] 4.1 OpenTelemetry Collector: receivers, processors (batch, tail sampling), exporters
- [ ] 4.2 Loki + Alloy: labels, LogQL, log-based alerts, retention
- [ ] 4.3 ELK / EFK as the alternative: Fluent Bit, Elasticsearch index lifecycle (ILM), Kibana
- [ ] 4.4 Jaeger and Tempo: trace search, service graph, links between traces, logs and metrics (exemplars)
- [ ] 4.5 Thanos / Mimir: long-term storage, global query, deduplication of HA Prometheus pairs
- [ ] 4.6 Pyroscope: CPU and memory profiles of the sample apps
- **Check:** one request can be followed from metric → exemplar → trace → logs → profile in Grafana

### Phase 5: SRE practices (M12, S01–S07)
- [ ] 5.1 Define SLIs and SLOs for the sample apps (availability, latency, freshness)
- [ ] 5.2 Sloth / Pyrra: generate burn-rate alerts across several time windows; error budget dashboard
- [ ] 5.3 k6 / Locust: smoke, load, stress, spike and soak tests; thresholds tied to SLOs
- [ ] 5.4 HPA and KEDA autoscaling (CPU, custom metrics, Kafka lag)
- [ ] 5.5 Chaos Mesh / LitmusChaos: pod kill, network delay or packet loss, CPU/memory stress, DNS failure, clock skew
- [ ] 5.6 Velero backup and restore; recover a deleted namespace
- [ ] 5.7 Linkerd / Istio: mTLS, retries, timeouts, circuit breaking, traffic split
- [ ] 5.8 Incident process: severity levels, incident commander role, comms template, blameless postmortem, toil log
- [ ] 5.9 Capacity planning: `predict_linear`, saturation forecasts, right-sizing requests and limits
- **Check:** a game day where an injected fault consumes error budget, the alert fires, the runbook leads to the fix, and a postmortem is written

### Phase 6: Kafka (K01–K04)
- [ ] 6.1 Kafka in Docker (KRaft): 1 broker, then a 3-broker cluster
- [ ] 6.2 Strimzi on Kubernetes: Kafka, topic and user resources
- [ ] 6.3 RabbitMQ as the alternative, with an exercise comparing the two
- [ ] 6.4 Kafka UI / AKHQ
- [ ] 6.5 Monitoring: JMX exporter, Kafka Exporter (consumer lag), under-replicated partitions, ISR shrinks
- [ ] 6.6 Operations: partition reassignment, rolling restart, retention/compaction, rebalance storms, producer `acks` and idempotence
- **Check:** kill a broker and confirm no messages are lost, the lag alert fires, and KEDA scales the consumers

### Phase 7: CI/CD and GitOps (C01–C03)
- [ ] 7.1 Jenkins: Configuration as Code (JCasC), Kubernetes agents, shared library, multibranch pipelines, credentials from Vault
- [ ] 7.2 GitLab CI / Gitea Actions as the alternative pipeline
- [ ] 7.3 Argo CD (app-of-apps pattern, sync waves, health checks) / Flux
- [ ] 7.4 Argo Rollouts: canary release with Prometheus analysis and automatic rollback
- [ ] 7.5 Jenkins metrics in Prometheus, plus a DORA metrics dashboard (deployment frequency, lead time, change failure rate, time to restore)
- **Check:** a commit goes through the full pipeline (section 7) to a canary release that rolls back automatically on a bad version

### Phase 8: Security and compliance (X01–X10)
- [ ] 8.1 SonarQube quality gate in Jenkins (Semgrep as the alternative)
- [ ] 8.2 Gitleaks / TruffleHog pre-commit hook and CI step
- [ ] 8.3 Trivy / Grype image scanning with a severity threshold that fails the build
- [ ] 8.4 Syft SBOM + Cosign signing; Kyverno only allows signed images
- [ ] 8.5 Vault (Kubernetes authentication, dynamic database credentials) + External Secrets / Sealed Secrets
- [ ] 8.6 Kyverno / Gatekeeper rules: no root, no `latest` tag, require limits, required labels
- [ ] 8.7 Falco / Tetragon: detect a shell opened in a container, unexpected outbound connections
- [ ] 8.8 kube-bench / Kubescape compliance report and fixes
- [ ] 8.9 OWASP ZAP baseline scan as a pipeline step
- [ ] 8.10 cert-manager: internal certificate authority, automatic renewal, alert on certificate expiry
- **Check:** pushing an insecure image or manifest is blocked, and each blocked step is reported clearly

### Phase 9: Multi-module scenarios and interview pack
- [ ] 9.1 Scenario library (section 8)
- [ ] 9.2 System design case studies (section 16)
- [ ] 9.3 Interview question bank, grouped by area, with model answers
- [ ] 9.4 Resume-ready project write-up with an architecture diagram
- [ ] 9.5 Behavioural and leadership story bank (section 19)
- [ ] 9.6 Mock interview loops and final readiness check (section 20)

### Phase 10: Resilience patterns and Linux troubleshooting drills
- [ ] 10.1 Resilience pattern labs on PayFlow (section 17)
- [ ] 10.2 Timed Linux and network troubleshooting drills (section 18)
- **Check:** every resilience pattern is shown working under chaos, and every Linux drill is solved within its time target

---

## 7. Reference pipeline (full)

```
Developer commit (Gitea)
  → Gitleaks / TruffleHog       (secrets)
  → Build + unit tests
  → SonarQube / Semgrep         (quality gate)
  → Docker build
  → Trivy / Grype               (vulnerabilities)
  → Syft SBOM + Cosign sign
  → Push to registry / Harbor
  → Update GitOps repo
  → Argo CD / Flux sync
  → Kyverno / Gatekeeper        (admission policy + signature check)
  → Argo Rollouts canary        (Prometheus analysis on SLOs)
  → k6 smoke test
  → OWASP ZAP baseline
  → Promote or automatic rollback
  → DORA metrics → Grafana
```

---

## 8. Multi-module scenarios (incident practice)

| # | Scenario | Modules | Skills practised |
|---|---|---|---|
| 1 | High latency after deploy | apps, Prometheus, Tempo/Jaeger, Argo Rollouts | Root-cause analysis with traces, rollback |
| 2 | Kafka consumer lag spike | Kafka, Kafka Exporter, KEDA, Grafana | Lag alerting, autoscaling, partition limits |
| 3 | Error budget burn | Sloth, Alertmanager, Chaos Mesh | Burn-rate alerting across time windows, freezing deploys |
| 4 | Node failure | kind, Chaos Mesh, Prometheus | PodDisruptionBudgets, rescheduling, capacity |
| 5 | Memory leak / OOMKilled pods | apps, Pyroscope, cAdvisor | Profiling, limits, `predict_linear` |
| 6 | Certificate expiry | cert-manager, Blackbox exporter | Proactive alerting |
| 7 | Alert storm | Alertmanager | Grouping, inhibition, deduplication, reducing noise |
| 8 | Leaked secret | Gitleaks, Vault | Credential rotation, incident response |
| 9 | Vulnerable image reaches prod | Trivy, Kyverno, Cosign | Supply-chain controls |
| 10 | Prometheus itself is down | Prometheus HA, Thanos, `absent()` | Monitoring the monitoring system |
| 11 | Log volume explosion | Loki / ELK | Label cardinality, retention, cost |
| 12 | Disaster recovery drill | Velero, object storage | Recovery time (RTO) and data loss (RPO) checks |
| 13 | Database connection pool exhaustion | PostgreSQL exporter, traces | Saturation signals |
| 14 | Retry storm across services | Linkerd/Istio, Chaos Mesh | Timeouts, retry budgets, circuit breakers |
| 15 | Full game day | All | Incident commander role, communication, postmortem |
| 16 | Database primary failure | Patroni, PgBouncer, apps | Automatic failover, split-brain protection, connection recovery, data-loss (RPO) check |
| 17 | Load balancer backend flapping | NGINX / HAProxy, Blackbox exporter | Health-check tuning, retries vs duplicate requests, connection draining |
| 18 | Cache stampede | Valkey, apps, k6 | Request coalescing, TTL jitter, protecting the database |
| 19 | Kafka poison message | Kafka, PayFlow | Dead-letter queue, idempotent consumers, replay |

---

## 9. Separate lab: IaC (`iac-lab/`)

Kept separate from `sre-lab/` but able to target it.

| ID | Purpose | Tool A | Tool B | Notes |
|---|---|---|---|---|
| I01 | Provisioning | **Terraform** | **OpenTofu** | Docker, kind, Kubernetes, Helm providers |
| I02 | Cloud simulation | **LocalStack** | MinIO (S3 only) | Practise AWS (S3, IAM, SQS, DynamoDB, Lambda) without an account |
| I03 | State and backends | Local / S3 backend (LocalStack) with locking | Gitea-hosted state (HTTP) | Remote state, locking, workspaces |
| I04 | Quality | **tflint**, `terraform validate/fmt` | **Checkov** / Trivy config | Policy as code |
| I05 | Testing | **Terratest** | `terraform test` | Module tests |
| I06 | Configuration management | **Ansible** | — | Roles, collections, inventories, Vault |
| I07 | Ansible targets | SSH-enabled containers | **Vagrant / Multipass** VMs | Simulated fleet |
| I08 | Ansible testing | **Molecule** | ansible-lint | Role tests |
| I09 | IaC in CI | Jenkins pipelines | GitLab CI / Atlantis-style plan on pull request | Plan/apply approval flow |

**IaC phases:**
- [ ] I-1 Terraform basics: providers, resources, variables, outputs
- [ ] I-2 Modules, remote state on LocalStack S3 with DynamoDB locking
- [ ] I-3 Provision the `sre-lab` kind cluster and Helm releases with Terraform
- [ ] I-4 Drift detection, `import`, `moved` blocks, state surgery
- [ ] I-5 Ansible inventory, roles, handlers, templates, Ansible Vault
- [ ] I-6 Configure a simulated fleet: users, hardening, node-exporter, log shipping
- [ ] I-7 Molecule and Terratest
- [ ] I-8 Jenkins pipeline: plan → Checkov → approval → apply → Ansible configure

---

## 10. Recommended learning paths

**Track choice:**
- **No Kubernetes:** follow the Docker track for every phase. This covers all tools, scenarios and depth levels.
- **Kubernetes available:** repeat each phase on the Kubernetes track after the Docker track, or go straight to it.

| Laptop | Path |
|---|---|
| **8 GB** | Run one module at a time; use `metrics-basic`, `cicd-core`, and Kafka with 1 broker |
| **16 GB** | Use any preset stack except `full-platform`; pick one tool for each job |
| **32 GB+** | `full-platform`, all scenarios, and both alternatives side by side |

Suggested order: follow the week-by-week timeline in section 20, then the IaC lab.

---

## 11. Production gaps

This lab teaches production practices, but it is **not** a production deployment.
Each module's `interview.md` covers what would differ in production:
- High availability and multiple zones
- Single sign-on (SSO) and access control (RBAC)
- Durable storage and backups
- Multi-tenancy and cost controls
- Managed services (EKS/GKE, MSK, Grafana Cloud, Dynatrace and so on)

---

## 12. Tool editions and licences

Rules:
- No tool is removed from the plan.
- Every tool runs on its **free edition by default**, with all of its free features configured.
- **No trial licence is turned on by the lab.** Paid features are listed only as an optional manual upgrade for you to turn on yourself.
- Modules that support a paid upgrade include a commented-out setting, for example `# LICENSE_KEY=` or `# xpack.license.self_generated.type=trial`, plus a short guide. Nothing changes unless you edit it.
- All exercises work on the free edition. Exercises that need a paid feature are marked **(optional, needs a licence)** and are skipped by default.

| Tool | Lab default (free) | Paid-only features | Optional manual upgrade (you turn on) |
|---|---|---|---|
| Prometheus, Alertmanager, Thanos, Mimir, Loki, Tempo, Pyroscope, Alloy, OTel Collector, Jaeger | All features | None | — |
| Kubernetes, Helm, kind, k3d, Cilium, Calico, Istio, KEDA, Velero, cert-manager | All features | Vendor support only | — |
| Jenkins | All features + plugins | CloudBees CI | — |
| Argo CD, Argo Rollouts, Flux | All features | Akuity / Weave SaaS | — |
| Apache Kafka, Strimzi, Kafka UI, AKHQ, MirrorMaker 2 | All features | — | — |
| **Confluent Platform** | Community components (Schema Registry, REST Proxy, ksqlDB) | Control Center, RBAC, Tiered Storage, Cluster Linking | Developer licence (single broker) or trial |
| **Grafana** | OSS (all core features) | Enterprise: reporting, data source permissions, enterprise plugins | Enterprise image + trial licence |
| **Elasticsearch / Kibana** | Basic licence (security, ILM, alerting) | Machine-learning anomaly detection, SSO, alert connectors, searchable snapshots | `xpack.license.self_generated.type=trial` (30 days) |
| OpenSearch | All features (anomaly detection, alerting, security) | None | — |
| **SonarQube** | Community Build | Branch / pull request analysis, security reports, more languages | Developer/Enterprise trial licence, or community branch plugin |
| **HashiCorp Vault** | Community (full core features) | Namespaces, replication, Sentinel, HSM | Enterprise trial licence |
| OpenBao | All features | None | — |
| **GitLab** | Free tier | Premium / Ultimate | Ultimate self-managed trial |
| Harbor, Trivy, Grype, Syft, Cosign, Kyverno, Gatekeeper, Falco, kube-bench, Kubescape, Gitleaks, ZAP | All features | Vendor platforms only | — |
| Semgrep | Community Edition | Pro rules, cross-file analysis | Semgrep AppSec platform account |
| **k6** | OSS + k6 Operator (distributed tests) | Grafana Cloud k6 | Grafana Cloud free tier |
| Locust, JMeter, Chaos Mesh, LitmusChaos | All features | Harness Chaos | — |
| **Linkerd** | Edge releases (all features) | Buoyant Enterprise stable releases | — |
| **Kubecost** | Free tier | Enterprise | — (OpenCost is fully open) |
| Backstage | All features | — | — |
| MinIO / SeaweedFS | SeaweedFS (default); pinned MinIO community image | MinIO AIStor | — |
| Terraform / OpenTofu, Ansible (IaC lab) | All CLI features; AWX | HCP Terraform, Ansible Automation Platform | HCP Terraform free tier |

The `licenses/` folder will only contain **guides** for turning on each optional upgrade by hand. It contains no keys and changes nothing automatically.

---

## 13. Sample real applications

| App | What it is | Stack | Why it is used | RAM |
|---|---|---|---|---|
| **OpenTelemetry Demo (Astronomy Shop)** | Official CNCF e-commerce demo, about 15 microservices | Go, Java, .NET, Python, Node.js, Rust, C++, PHP, Ruby, Elixir, Kotlin; **Kafka**, PostgreSQL, Valkey, Envoy, flagd feature flags, built-in Locust load generator | Real polyglot system; feature flags for **built-in failures** (product catalog failure, Kafka queue problems, payment failure, memory leak, high CPU, cache failure, slow images, traffic flood) | 5–6 GB |
| **Online Boutique** (Google) | 11-service gRPC e-commerce application | Go, Java, C#, Python, Node.js; Redis/Valkey | Kubernetes-native; ideal for Argo CD, Istio/Linkerd, HPA, chaos testing, canary releases | 2 GB |
| **PayFlow** (built for this lab) | Payment-processing platform with the source code under your control | **Java Spring Boot** (payments-api), **Go** (orders-api), **Python** (fraud-worker), **Kafka** (events, retries, dead-letter queue), PostgreSQL + Debezium change data capture, Valkey cache | Full ownership for **CI/CD practice** (Jenkinsfile, Dockerfiles, Helm chart, SonarQube, Trivy, Cosign); built-in fault endpoints (latency, errors, memory leak, connection-pool exhaustion, poison messages); ready-made SLOs | 1–1.5 GB |
| Spring PetClinic Microservices (optional) | Classic Spring Cloud reference application | Java, Spring Cloud, config server, discovery service | Java/JVM tuning, garbage-collection troubleshooting, JVM metrics | 2–3 GB |
| DeathStarBench Hotel Reservation (optional) | Research-grade microservices benchmark | Go, gRPC, MongoDB, Memcached, Jaeger | Performance and tail-latency experiments | 2 GB |

Each application includes Docker Compose and Helm deployments, dashboards, SLO definitions, alert rules, runbooks, load-test scripts, and a list of fault switches with matching incident scenarios.

---

## 14. Deep-dive curriculum (Core tools)

**Core** tools are the ones used most at top product companies and asked about most in interviews. Each one goes through five levels:

- **L1 Foundations**
- **L2 Operate**
- **L3 Integrate**
- **L4 Scale and reliability**
- **L5 Internals and interview mastery**

| Core tool | Depth topics |
|---|---|
| **Linux and networking** | Processes and signals, cgroups v2, namespaces, file descriptors, `/proc`, memory (page cache, OOM killer), load vs CPU, I/O wait, TCP states, TIME_WAIT, connection tracking, DNS, TLS handshake; strace, tcpdump, ss, perf, eBPF (bcc, bpftrace); USE-method triage in 60 seconds |
| **Docker** | Image layers, BuildKit, multi-stage builds, distroless images, cache tuning, rootless mode, seccomp/AppArmor, resource limits, health checks, logging drivers, networking (bridge, overlay, DNS), storage drivers, debugging crashing containers, image size and security hardening |
| **Kubernetes** | Architecture (API server, etcd, scheduler, controllers), pod lifecycle, probes, QoS classes, requests/limits, scheduling (affinity, taints, topology spread), PDBs, HPA/VPA/KEDA, RBAC, NetworkPolicy (Cilium), Gateway API, storage (PV/PVC/CSI), etcd backup and restore, cluster upgrades, operators and custom resources, debugging (`kubectl debug`, events, ephemeral containers), multi-tenancy |
| **Helm** | Chart design, templating functions, values hierarchy, hooks, dependencies, library charts, `helm diff`, upgrade and rollback strategy, chart testing |
| **Prometheus** | Data model, cardinality control, TSDB internals (head block, WAL, compaction), service discovery and relabeling, advanced PromQL (rates, `histogram_quantile`, native histograms, subqueries, joins, `absent()`), recording rules, federation vs `remote_write`, HA pairs + Thanos/Mimir, performance tuning, alert design (symptom-based alerts, `for` durations) |
| **Grafana** | Dashboards as code (provisioning, Jsonnet/Grafonnet), variables, transformations, exemplars and trace links, unified alerting, RBAC, folders, teams, SLO dashboards, performance of large dashboards; *optional, needs a licence: Enterprise reporting* |
| **Alertmanager** | Routing tree, grouping, inhibition, silences, templates, HA cluster, deduplication, reducing alert fatigue, linking alerts to runbooks |
| **Logging (Loki / ELK / OpenSearch)** | Label design vs full-text indexing, LogQL / KQL / Lucene queries, parsing pipelines, retention and index lifecycle (ILM), sharding, hot/warm storage tiers, log-based alerts, machine-learning anomaly detection (OpenSearch, free), cost control |
| **OpenTelemetry + Jaeger/Tempo** | Auto vs manual instrumentation, context propagation, sampling (head vs tail), Collector pipelines, semantic conventions, span metrics, service graphs, correlating traces with logs and metrics |
| **SLOs and incident management** | Choosing SLIs, SLO targets, error budgets, burn-rate alerts across several time windows, error budget policy, incident command, communication, blameless postmortems, toil measurement, production readiness reviews |
| **Kafka** | KRaft, partitions and replication, in-sync replicas (ISR) and `min.insync.replicas`, producer `acks`, idempotence and transactions, consumer groups and rebalancing (cooperative), lag, retention and compaction, partition reassignment, rolling upgrades, schemas, Kafka Connect + Debezium, MirrorMaker 2 disaster recovery, tuning throughput vs latency; *optional, needs a licence: Confluent RBAC and tiered storage* |
| **Jenkins** | Configuration as Code (JCasC), declarative and scripted pipelines, shared libraries, Kubernetes agents, credential handling, parallel stages, pipeline performance, controller backup and high availability, plugin management, securing Jenkins, Prometheus metrics |
| **Argo CD / Argo Rollouts** | App-of-apps and ApplicationSets, sync waves and hooks, drift detection, RBAC/SSO, multi-cluster; canary and blue-green releases with Prometheus analysis, automatic rollback |
| **Vault** | Auth methods (Kubernetes, AppRole), secrets engines (KV, database, PKI, transit), policies, leases and rotation, sealing/unsealing, Raft high availability; *optional, needs a licence: Enterprise namespaces and replication* |
| **Security pipeline (SonarQube, Trivy, Gitleaks, Cosign, Kyverno)** | Quality gates, branch/pull-request analysis (free community branch plugin, or a SonarQube licence you add yourself), vulnerability triage and exceptions, SBOM, signing and verification, admission policies, supply-chain levels (SLSA) |
| **k6 / Chaos Mesh** | Workload models, thresholds tied to SLOs, distributed load tests (k6 Operator); chaos experiment design (hypothesis, blast radius, abort conditions), scheduled game days |

**Extended** tools (VictoriaMetrics, Thanos/Mimir, Pyroscope, Flux, GitLab CI, RabbitMQ, Istio/Linkerd, Falco, Harbor, Backstage, OpenCost and others) get L1–L3 exercises plus integration scenarios.

---

## 15. Docker track and Kubernetes track for each tool

- **Docker track:** every module works with **only Docker** and must pass `verify.ps1` this way.
- **Kubernetes track:** works when a cluster is available and passes the same checks.

Tools fall into three groups:

- **Group A: runs natively in both.** Normal Compose services on Docker, and a Helm chart or operator on Kubernetes.
- **Group B: Kubernetes-only tools.** The Docker track offers two options, both using only Docker:
  1. A **Docker-native equivalent** that teaches the same skill (for example, scaling on Prometheus metrics, GitOps for Compose stacks, policy checks with `conftest`).
  2. The **real tool inside a k3s container** started by Compose. This needs no Kubernetes installation, `kubectl` on the host, or cluster setup; everything is started and stopped with `docker compose up/down`.
- **Group C: command-line scanners and jobs.** On Docker they run as one-off containers or in server mode; on Kubernetes they run as Jobs, CronJobs or operators.

| Module | Docker track (no Kubernetes needed) | Kubernetes track | Group |
|---|---|---|---|
| Prometheus, Alertmanager, Grafana, exporters | Compose services + file-based configuration | kube-prometheus-stack (Prometheus Operator, ServiceMonitors, PrometheusRules) | A |
| VictoriaMetrics | single-node + vmagent + vmalert | VictoriaMetrics Operator / cluster chart | A |
| Thanos / Mimir | sidecar, store, querier, compactor (+ SeaweedFS) | Helm charts | A |
| Loki + Alloy | Loki + Alloy (reading Docker logs) | Loki chart + Alloy DaemonSet | A |
| ELK / EFK, OpenSearch | Elasticsearch/OpenSearch + Kibana/Dashboards + Fluent Bit | ECK operator / OpenSearch operator + Fluent Bit DaemonSet | A |
| Jaeger, Tempo, OTel Collector, Pyroscope | Compose services | Helm charts / OpenTelemetry Operator (auto-instrumentation) | A |
| Blackbox Exporter, Uptime Kuma, Mailpit, webhook receiver | Compose services | Helm / Deployments | A |
| Sloth / Pyrra | Sloth CLI generates rule files for Prometheus | Sloth / Pyrra controllers (SLO custom resources) | A |
| k6 / Locust / JMeter | One-off runner services | k6 Operator / Locust chart / Jobs | C |
| Chaos Mesh / LitmusChaos | **Docker-native:** **Pumba** (kill, pause, network delay/loss, CPU/memory stress) and **Toxiproxy** (latency, timeouts, connection resets); or Chaos Mesh in a k3s container | Helm charts | B |
| HPA, metrics-server, KEDA | **Docker-native:** a Prometheus-driven autoscaler container that runs `docker compose up --scale` (including scaling on Kafka lag); or the real HPA/KEDA in a k3s container | Helm charts | B |
| Velero / etcd snapshot | **Docker-native:** volume and database backup/restore to SeaweedFS (restic, `pg_dump` / WAL archiving), with recovery time (RTO) and data loss (RPO) drills; or Velero in a k3s container | Velero chart + SeaweedFS/MinIO | B |
| Linkerd / Istio | **Docker-native:** Envoy sidecar proxies as Compose services (mTLS, retries, timeouts, circuit breaking, traffic split); or Linkerd/Istio in a k3s container | Helm / CLI install | B |
| Traefik / Envoy Gateway | Traefik / Envoy as Compose reverse proxy | Gateway API controllers | A |
| Cilium + Hubble / Calico | **Docker-native:** Docker networking in depth (bridge, overlay, iptables/nftables, DNS) and eBPF network tracing; or Cilium/Calico in a k3s container with the built-in network layer turned off | kind with the default network layer turned off + Helm | B |
| OpenCost / Kubecost | **Docker-native:** per-container cost dashboard built from cAdvisor metrics and price-per-CPU/GB rules in Grafana; or OpenCost in a k3s container | Helm charts | B |
| Backstage | Compose (Backstage + PostgreSQL) | Helm chart | A |
| Gitea / GitLab CE | Compose services | Helm charts | A |
| registry:2 / Harbor | Compose (Harbor's official installer generates the Compose file) | Helm charts | A |
| SeaweedFS / MinIO | Compose services | Helm / operator | A |
| PostgreSQL + PgBouncer, Valkey | Compose services | CloudNativePG operator / Valkey chart | A |
| Linux troubleshooting toolbox | `netshoot` container with host PID/network access | `kubectl debug` + netshoot pod / DaemonSet | C |
| Jenkins | Controller + Docker-based agents (JCasC) | Jenkins chart + Kubernetes agents | A |
| GitLab CI / Gitea Actions | GitLab Runner / act_runner containers | Runner Helm charts | A |
| Argo CD / Flux / Argo Rollouts | **Docker-native:** GitOps for Compose stacks (Portainer CE Git-based stacks, or a Git-polling reconciler container) and canary releases through Traefik weighted routing with Prometheus analysis and automatic rollback; or the real Argo CD / Flux / Rollouts in a k3s container | Helm charts / `flux bootstrap` | B |
| Kafka (KRaft), Kafka UI, AKHQ, exporters | Compose: 1 or 3 brokers + UI + exporters | **Strimzi** (Kafka, topic and user resources) + UI/exporter charts | A |
| Strimzi | **Docker-native:** the same Kafka operations (topics, users, ACLs, rolling restarts, reassignments) on the Compose Kafka cluster; or Strimzi in a k3s container | Helm chart | B |
| Schema Registry, Kafka Connect, Debezium, MirrorMaker 2 | Compose services | Strimzi KafkaConnect / KafkaMirrorMaker2 resources + Apicurio | A |
| Confluent Community components | Compose (`cp-*` images) | Confluent for Kubernetes (CFK) operator | A |
| RabbitMQ | Compose service | RabbitMQ Cluster Operator | A |
| SonarQube / Semgrep | SonarQube + PostgreSQL; Semgrep one-off scanner | SonarQube chart; Semgrep Job | A / C |
| Gitleaks / TruffleHog | One-off scanner service / pre-commit | Jenkins pipeline step on Kubernetes agents + CronJob repo scans | C |
| Trivy / Grype | Trivy **server mode** + client; Grype one-off | **Trivy Operator** (continuous scanning, VulnerabilityReports) + Grype Job | C |
| Syft / Cosign | One-off services | Pipeline steps + Kyverno signature-check policies | C |
| Vault / OpenBao + External Secrets / Sealed Secrets | Vault (Raft storage) in Compose; Vault Agent sidecar container | Vault chart (high availability, Raft) + External Secrets Operator / Sealed Secrets controller | A |
| Kyverno / OPA Gatekeeper | **Docker-native:** OPA server + `conftest` and the Kyverno CLI as policy gates in the pipeline (Compose files, Dockerfiles, manifests); or Kyverno/Gatekeeper in a k3s container | Helm charts | B |
| Falco / Tetragon | Falco container (modern eBPF) watching Docker; Tetragon container | DaemonSets via Helm | A |
| kube-bench / Kubescape | **Docker-native:** Docker Bench for Security (CIS Docker benchmark) on the Docker host; or kube-bench/Kubescape against a k3s container | Jobs / Kubescape operator | B / C |
| OWASP ZAP / Nuclei | One-off scanner services against the apps | Jobs / CronJobs | C |
| cert-manager | **Docker-native:** `step-ca` internal certificate authority with automatic renewal (ACME) for Traefik and the services; or cert-manager in a k3s container | Helm chart | B |
| Sample apps (OTel Demo, Online Boutique, PayFlow) | Official/custom Compose files | Official/custom Helm charts | A |

**Resource note:** on the Docker track, Group B modules that use the real tool share one k3s container (about 1 GB of extra RAM). The Docker-native equivalents need no k3s at all.

---

## 16. Reliability system design

Senior interviews almost always include a design round. Each case study in `docs/design/` follows the same structure:

1. Requirements and scale estimates
2. SLOs
3. Architecture diagram
4. Failure modes
5. Monitoring and alerting
6. Capacity and cost
7. Trade-offs
8. Follow-up questions

Where possible, each case study links to the lab modules that **prove** the design works.

**Frameworks to master**
- Gathering requirements and SLOs
- Back-of-the-envelope estimates: requests per second, storage, bandwidth, number of Kafka partitions
- Failure-domain analysis
- The CAP theorem and the latency vs consistency trade-off (PACELC)
- Estimating how much redundancy is needed (N+1 / N+2)
- Planning how to roll out the design safely

**Case studies**

| # | Design problem | Lab proof |
|---|---|---|
| D1 | Monitoring platform for 10,000 hosts / 1 million active time series | Prometheus HA + Thanos/Mimir, cardinality limits, `remote_write` |
| D2 | Centralised logging for 5 TB/day | Loki vs ELK/OpenSearch, sampling, retention tiers, cost |
| D3 | Alerting and on-call system for 200 teams | Alertmanager routing, SLO burn-rate alerts, reducing noise |
| D4 | Highly available payment API (99.99%) | PayFlow + NGINX/HAProxy + Patroni + idempotency keys |
| D5 | Kafka event pipeline at 1 million messages/sec | Partitioning, replication factor, `acks`, consumer scaling, disaster recovery with MirrorMaker 2 |
| D6 | CI/CD platform for 1,000 engineers | Jenkins on Kubernetes agents / GitLab runners, caching, safe deployments, DORA metrics |
| D7 | Multi-region active-active vs active-passive service | Theory + Docker simulation (two "regions" as separate Compose projects, with latency added by Toxiproxy) |
| D8 | Rate limiter and API gateway | NGINX/Envoy rate limiting, token bucket, global vs local limits |
| D9 | Secrets platform | Vault HA, dynamic secrets, rotation |
| D10 | Internal developer platform (golden paths) | Backstage templates, GitOps, policy guardrails |
| D11 | Database migration with zero downtime | Expand/contract schema changes, Debezium, dual writes vs change data capture |
| D12 | Disaster recovery strategy with recovery time (RTO) and data loss (RPO) targets | Backup/restore drills, failover runbooks |

---

## 17. Resilience patterns

Each pattern is built into PayFlow (or applied through Envoy/NGINX), **turned on or off with a flag**, and tested under chaos with dashboards showing the before and after.

| Pattern | Lab exercise | Failure used to test it |
|---|---|---|
| Timeouts and deadline propagation | Per-hop timeouts, gRPC deadlines | Toxiproxy latency |
| Retries with exponential backoff + jitter, and retry budgets | Client libraries + Envoy retry policy | Retry storm (scenario 14) |
| Circuit breaker | Resilience4j (Java) / Envoy outlier detection | Downstream 50% errors |
| Bulkheads | Separate connection/thread pools per dependency | One slow dependency |
| Rate limiting | NGINX `limit_req`, Envoy local/global rate limiting, token bucket | k6 traffic spike |
| Load shedding and admission control | Reject based on queue depth or CPU, priority traffic | Overload test |
| Graceful degradation and fallbacks | Serve from cache, turn off non-critical features (flagd) | Recommendation service down |
| Backpressure | Kafka consumer pause, bounded queues | Producer flood |
| Idempotency | Idempotency keys, exactly-once Kafka processing | Duplicate deliveries after retry |
| Dead-letter queues and replay | Kafka DLQ topic + replay tool | Poison message (scenario 19) |
| Health checks (liveness vs readiness vs startup) | Correct and incorrect probe designs | Slow startup, dependency outage |
| Graceful shutdown and connection draining | SIGTERM handling, NGINX/HAProxy draining | Rolling deploy under load |
| Cache stampede protection | Request coalescing, TTL jitter, stale-while-revalidate | Cache flush (scenario 18) |
| Safe deployments | Canary, blue-green, feature flags, automatic rollback | Bad release |

---

## 18. Linux and network troubleshooting drills

Timed drills in the style of interview questions like "the server is slow, what do you do?". Each drill is a container with a planted fault, a time target, hints, a model diagnosis path and a write-up.

| # | Drill | Planted fault | Key tools | Target |
|---|---|---|---|---|
| L1 | High load, low CPU | Processes stuck waiting on I/O (D state) | `uptime`, `vmstat`, `iostat`, `pidstat`, `/proc` | 10 min |
| L2 | CPU at 100% | Busy loop / regex backtracking | `top`, `perf`, flame graphs | 10 min |
| L3 | Memory leak / OOM | Growing heap, OOM killer events | `free`, `smem`, `dmesg`, cgroup memory stats | 10 min |
| L4 | Disk full but `du` disagrees | Deleted files still held open | `df`, `du`, `lsof +L1` | 5 min |
| L5 | "Too many open files" | File descriptor leak | `ulimit`, `/proc/<pid>/fd`, `lsof` | 10 min |
| L6 | Intermittent DNS failures | Bad resolver config, `ndots` behaviour | `dig`, `/etc/resolv.conf`, `tcpdump port 53` | 15 min |
| L7 | Connection timeouts | Firewall drop vs reject, full connection-tracking table | `ss`, `iptables`/`nft`, `conntrack`, `tcpdump` | 15 min |
| L8 | Running out of local ports | TIME_WAIT build-up, port exhaustion | `ss -s`, `sysctl` network tuning | 10 min |
| L9 | Slow HTTPS | TLS handshake / expired certificate / MTU problems | `openssl s_client`, `curl -w`, `tracepath` | 15 min |
| L10 | Container slowed down by CPU limits | Low CFS quota | cgroup `cpu.stat`, throttling metrics | 10 min |
| L11 | Process hangs | Lock contention / blocked system call | `strace`, `gdb`/`py-spy`, thread dumps (`jstack`) | 15 min |
| L12 | Slow disk | I/O saturation | `iostat -x`, `iotop`, `biolatency` (eBPF) | 10 min |
| L13 | Packet loss between services | Network delay/loss injected with `tc netem` | `mtr`, `ping`, `tcpdump`, retransmit counters | 15 min |
| L14 | Zombie processes and PID exhaustion | Parent process not cleaning up children | `ps`, `pstree`, PID limits | 10 min |
| L15 | Mixed incident | 2–3 faults combined | USE method end to end | 30 min |

Practice method: run the **60-second check**, form a hypothesis, check it, fix it, explain the root cause, and propose a way to prevent it.

---

## 19. Behavioural and leadership (10+ years)

Kept in `docs/behavioral/`. Each story uses **STAR** (Situation, Task, Action, Result), with numbers in the result (for example "reduced pages by 60%" or "improved availability from 99.5% to 99.95%").

**Story bank: prepare 2 stories for each topic**

| Topic | What interviewers look for |
|---|---|
| Leading a major incident | Calm leadership, communication, prioritising mitigation over root cause |
| A postmortem that changed the organisation | Blameless culture, follow-through on action items |
| Introducing SLOs / error budgets | Influencing without authority, agreement with product teams |
| Reducing toil / automation at scale | Measuring toil, ROI, freeing up engineers |
| Pushing back on a risky launch | Data-driven risk decisions, production readiness review |
| Platform or migration project | Planning, phased rollout, stakeholder management |
| Disagreement with a senior engineer or manager | Handling conflict, commitment after disagreement |
| Failure you owned | Ownership, learning, what changed afterwards |
| Mentoring and growing engineers | Raising the team's skill level, on-call training |
| Cost reduction | Capacity planning, right-sizing, measurable savings |
| Reducing alert fatigue | Measuring alert noise, removing alerts, improving on-call |
| Building reliability culture | Game days, chaos testing, reliability reviews |

**Also covered:**
- Incident commander communication templates
- Writing for executives (incident summaries)
- Answers to common company-values-style questions
- "Why SRE / why this company" narratives

**Lab link:** every lab scenario and game day produces a postmortem you can turn into an interview story.

---

## 20. Timeline and readiness tracking

**Assumed pace:** about 10–12 hours per week, on the Docker track (the Kubernetes track adds about 4–6 weeks if done afterwards).

| Weeks | Focus | Phases / sections |
|---|---|---|
| 1 | Laptop setup, lab framework | Phase 0–1 |
| 2–3 | Foundation, real apps, load balancers, database HA, **Linux drills L1–L7** | Phase 2, section 18 |
| 4–6 | Metrics, dashboards, alerting (deep Prometheus/Grafana) | Phase 3 |
| 7–8 | Logs, traces, profiling, OpenTelemetry | Phase 4 |
| 9–10 | SLOs, load testing, chaos testing, incident process, **resilience patterns** | Phase 5, section 17 |
| 11–12 | Kafka in depth | Phase 6 |
| 13–14 | CI/CD, GitOps, progressive delivery | Phase 7 |
| 15–16 | Security and compliance | Phase 8 |
| 17 | **Linux drills L8–L15**, scenario library, game day | Phase 9–10 |
| 18–19 | **System design D1–D12** | Section 16 |
| 20 | **Behavioural stories**, mock interviews, readiness check | Sections 19–20 |
| 21–24 | IaC lab (Terraform/Ansible) | Section 9 |

**Readiness scorecard** (`docs/readiness.md`, scored weekly from 1 to 5)

| Area | Ready when |
|---|---|
| Linux and networking | All 15 drills solved within their time targets without hints |
| Docker / Kubernetes | Can explain internals and fix any of the break-fix scenarios |
| Prometheus / Grafana / Alertmanager | Can write PromQL for any SLI from memory; can design alert routing |
| Logs / traces | Can go from a metric to a trace to logs in under 5 minutes |
| SLOs and incident management | Can design SLOs + burn-rate alerts and lead a game day |
| Kafka | Can explain replication, rebalancing and lag; recover from a broker failure |
| CI/CD and GitOps | Can build the full secure pipeline from scratch |
| Security | Can explain and demonstrate supply-chain controls |
| Resilience patterns | Can show each pattern working under chaos |
| System design | Can present D1–D12 in 45 minutes each, covering failure modes |
| Behavioural | 24 STAR stories with numbers in the results |

**Mock interviews** (from week 17): one mock per week, rotating between Linux troubleshooting, a live incident (a random scenario chosen by `lab.ps1 scenario --random`), system design and behavioural.

**Interview-ready when:** every area scores at least 4, and two full mock loops in a row are passed.

---

## 16a. As-built notes (December 2026)

The lab was built in `sre-lab/` (see `sre-lab/README.md` and `sre-lab/PROGRESS.md`). Differences from the plan above:
- **Object storage:** MinIO community images are no longer published → SeaweedFS (default) + Garage.
- **Docker-track log shipping:** Vector (Docker API) instead of Fluent Bit, which needs the json-file log driver.
- **Jaeger** pinned to 2.20.0 (newer releases dropped the API Grafana uses).
- **Kubernetes-only tools on the Docker track** run in the `k3s` module; one `k8s/` definition serves both tracks via the `sre-lab/k8s-tools` installer image (Helm not needed on the laptop).
- **Corporate networks:** `.\lab.ps1 certs` exports the company root CA; images, k3s and pods (`lab-ca` secret) trust it.
- **Harbor** runs in k3s via its official Helm chart; **Backstage** uses the official demo image with a lab catalog (both added after the build-machine testing). Kubernetes track tested only for the `k8s-core` set (common tools + Istio).
- **Testing:** `.\lab.ps1 selftest` runs every module and writes a report.
