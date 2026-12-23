<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Shashi Deep. SRE, DevOps and AI infrastructure.">
</picture>

These are my personal projects in site reliability, platform engineering and AI infrastructure. Each one starts from a failure that real systems run into, reproduces it, and works through a fix with tests.

[LinkedIn](https://www.linkedin.com/in/shashideep/) &nbsp;·&nbsp; [Email](mailto:dshashideep@gmail.com)

## Selected work

<table>
<tr>
<td width="50%" valign="top">

**[MCP rug-pull guard](https://github.com/shashi-deep/mcp-rugpull-guard)**

An MCP server can change its tools after they have been approved. This proxy keeps clients on the approved definitions and blocks calls to anything that changed.

</td>
<td width="50%" valign="top">

**[Prompt injection lab](https://github.com/shashi-deep/agent-security-lab/tree/main/01-prompt-injection-lab)**

Measures how well common defences stop instructions hidden in documents. Controls enforced in code held. Controls that only change the prompt did not.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Retry storm](https://github.com/shashi-deep/sre-lab/tree/main/04-retry-storm)**

Shows how retries at every layer keep a service down after a short database freeze, and how a retry budget lets it recover.

</td>
<td width="50%" valign="top">

**[KV cache calculator](https://github.com/shashi-deep/llm-serving-lab/tree/main/06-kv-cache-calculator)**

Works out how much GPU memory an LLM needs per request from its model config. Checked against vLLM startup logs from public issues.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Zero-downtime rollout](https://github.com/shashi-deep/kubernetes-lab/tree/main/01-zero-downtime-rollout)**

Finds where a rolling update drops requests and fixes each cause in turn, measured under load on a multi-node cluster.

</td>
<td width="50%" valign="top">

**[GitOps drift detector](https://github.com/shashi-deep/platform-engineering-lab/tree/main/06-gitops-drift-detector)**

Separates manual changes from the fields that a Kubernetes server adds, including changes that kubectl diff does not show.

</td>
</tr>
</table>

## Projects by area

| Area | Focus | Build |
| --- | --- | --- |
| [**AI agent security**](https://github.com/shashi-deep/agent-security-lab) | Prompt injection, tool poisoning, egress control, policy and audit | [![Build](https://github.com/shashi-deep/agent-security-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/shashi-deep/agent-security-lab/actions/workflows/ci.yml) |
| [**AI agent reliability**](https://github.com/shashi-deep/agent-reliability-lab) | Loops, replay testing, checkpoints, handoffs and MCP servers | [![Build](https://github.com/shashi-deep/agent-reliability-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/shashi-deep/agent-reliability-lab/actions/workflows/ci.yml) |
| [**Retrieval and RAG**](https://github.com/shashi-deep/rag-engineering-lab) | Search quality, chunking, vector search, upgrades and tenant isolation | [![Build](https://github.com/shashi-deep/rag-engineering-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/shashi-deep/rag-engineering-lab/actions/workflows/ci.yml) |
| [**LLM serving**](https://github.com/shashi-deep/llm-serving-lab) | Load testing, batching, caching, routing and GPU memory | [![Build](https://github.com/shashi-deep/llm-serving-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/shashi-deep/llm-serving-lab/actions/workflows/ci.yml) |
| [**LLM evaluation and tracing**](https://github.com/shashi-deep/llm-evals-observability-lab) | Judge bias, sample size, regression gates, tracing and cost | [![Build](https://github.com/shashi-deep/llm-evals-observability-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/shashi-deep/llm-evals-observability-lab/actions/workflows/ci.yml) |
| [**Site reliability**](https://github.com/shashi-deep/sre-lab) | SLOs, error budgets, overload, canaries and incidents | [![Build](https://github.com/shashi-deep/sre-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/shashi-deep/sre-lab/actions/workflows/ci.yml) |
| [**Monitoring and observability**](https://github.com/shashi-deep/monitoring-lab) | Prometheus, Grafana, OpenTelemetry and logs | [![Build](https://github.com/shashi-deep/monitoring-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/shashi-deep/monitoring-lab/actions/workflows/ci.yml) |
| [**Kubernetes**](https://github.com/shashi-deep/kubernetes-lab) | Rollouts, admission, network policy, RBAC, operators and autoscaling | [![Build](https://github.com/shashi-deep/kubernetes-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/shashi-deep/kubernetes-lab/actions/workflows/ci.yml) |
| [**DevOps and platform**](https://github.com/shashi-deep/platform-engineering-lab) | Terraform, CI security, containers, supply chain and GitOps | [![Build](https://github.com/shashi-deep/platform-engineering-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/shashi-deep/platform-engineering-lab/actions/workflows/ci.yml) |

<details>
<summary><b>AI agent security</b></summary>

| Project | Description |
| --- | --- |
| [Prompt injection lab](https://github.com/shashi-deep/agent-security-lab/tree/main/01-prompt-injection-lab) | Compares common defences against instructions hidden in documents |
| [Tool poisoning scanner](https://github.com/shashi-deep/agent-security-lab/tree/main/02-tool-poisoning-scanner) | Scans MCP tool definitions for hidden instructions |
| [Agent egress proxy](https://github.com/shashi-deep/agent-security-lab/tree/main/03-agent-egress-proxy) | Limits the hosts an agent's tools can reach, including through redirects and DNS |
| [Tool policy engine](https://github.com/shashi-deep/agent-security-lab/tree/main/04-tool-policy-engine) | Decides outside the model which tool calls may run |
| [Trace secret scanner](https://github.com/shashi-deep/agent-security-lab/tree/main/05-trace-secret-scanner) | Removes credentials and personal data from LLM traces before export |
| [Memory poisoning](https://github.com/shashi-deep/agent-security-lab/tree/main/06-memory-poisoning-demo) | Shows how one bad page affects later sessions, and how to enforce trust in code |
| [Tamper-evident audit log](https://github.com/shashi-deep/agent-security-lab/tree/main/07-tamper-evident-audit-log) | Signed, hash-chained log of agent actions that shows edits, cuts and reordering |

</details>

<details>
<summary><b>AI agent reliability</b></summary>

| Project | Description |
| --- | --- |
| [Runaway agent guard](https://github.com/shashi-deep/agent-reliability-lab/tree/main/01-runaway-agent-guard) | Stops LangGraph agents that loop without making progress |
| [Record and replay testing](https://github.com/shashi-deep/agent-reliability-lab/tree/main/02-record-replay-testing) | Regression tests for agents that notice a changed prompt, tool or model setting |
| [Checkpoint growth](https://github.com/shashi-deep/agent-reliability-lab/tree/main/03-checkpoint-growth) | Measures how LangGraph checkpoints grow, and prunes them safely |
| [Context compaction](https://github.com/shashi-deep/agent-reliability-lab/tree/main/04-context-compaction) | Compares ways to shorten a long conversation without losing key facts |
| [Multi-agent handoff](https://github.com/shashi-deep/agent-reliability-lab/tree/main/05-multi-agent-handoff) | Handoffs between agents that stay correct when a message arrives twice |
| [MCP session routing](https://github.com/shashi-deep/agent-reliability-lab/tree/main/06-mcp-session-routing) | Runs an MCP server on several processes without losing sessions |
| [MCP server testkit](https://github.com/shashi-deep/agent-reliability-lab/tree/main/07-mcp-server-testkit) | Conformance and robustness checks for MCP servers |

</details>

<details>
<summary><b>Retrieval and RAG</b></summary>

| Project | Description |
| --- | --- |
| [Hybrid search](https://github.com/shashi-deep/rag-engineering-lab/tree/main/01-hybrid-search) | Compares keyword search, vector search, rank fusion and routing |
| [Chunking benchmark](https://github.com/shashi-deep/rag-engineering-lab/tree/main/02-chunking-benchmark) | Compares chunking strategies at the same token budget |
| [Filtered vector search](https://github.com/shashi-deep/rag-engineering-lab/tree/main/03-filtered-vector-search) | Why filters return too few rows in pgvector, and how iterative scans help |
| [Embedding upgrade gate](https://github.com/shashi-deep/rag-engineering-lab/tree/main/04-embedding-upgrade-gate) | Detects a changed embedding model and checks an upgrade before it goes live |
| [RAG evaluation in CI](https://github.com/shashi-deep/rag-engineering-lab/tree/main/05-rag-eval-in-ci) | Fails the build when a change makes answers worse |
| [Incremental ingestion](https://github.com/shashi-deep/rag-engineering-lab/tree/main/06-incremental-ingestion) | Keeps the index in step with edits and deletes, also after a crash |
| [Tenant isolation tests](https://github.com/shashi-deep/rag-engineering-lab/tree/main/07-tenant-isolation-tests) | Tests that one tenant can never retrieve another tenant's data |

</details>

<details>
<summary><b>LLM serving</b></summary>

| Project | Description |
| --- | --- |
| [LLM load tester](https://github.com/shashi-deep/llm-serving-lab/tree/main/01-llm-load-tester) | Measures latency from the planned send time, so queueing is not hidden |
| [Continuous batching simulator](https://github.com/shashi-deep/llm-serving-lab/tree/main/02-continuous-batching-simulator) | Shows how batching and token budgets affect latency |
| [Prompt cache linter](https://github.com/shashi-deep/llm-serving-lab/tree/main/03-prompt-cache-linter) | Finds what stops prompts from reusing the prefix cache |
| [Semantic cache risks](https://github.com/shashi-deep/llm-serving-lab/tree/main/04-semantic-cache-risks) | Measures how often a semantic cache returns a wrong answer |
| [Model gateway](https://github.com/shashi-deep/llm-serving-lab/tree/main/05-model-gateway) | Failover, retry budgets and circuit breaking for LLM backends, including streams |
| [KV cache calculator](https://github.com/shashi-deep/llm-serving-lab/tree/main/06-kv-cache-calculator) | Works out GPU memory per request from a model's config |

</details>

<details>
<summary><b>LLM evaluation and tracing</b></summary>

| Project | Description |
| --- | --- |
| [LLM judge calibration](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/01-llm-judge-calibration) | Tests an LLM judge for position bias before its scores are trusted |
| [Evaluation sample size](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/02-eval-sample-size) | How many cases it takes to tell a better prompt from luck |
| [Golden set gate](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/03-golden-set-gate) | Separates real regressions from model noise in CI |
| [GenAI tracing](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/04-genai-tracing) | OpenTelemetry tracing for agents that keeps customer text out of spans |
| [LLM cost attribution](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/05-llm-cost-attribution) | Cost per tenant and feature, including cached tokens and retries |
| [Structured output checker](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/06-structured-output-checker) | Validates model JSON and measures whether repair loops help |
| [Prompt registry](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/07-prompt-registry) | Links each trace to the exact prompt text that produced it |

</details>

<details>
<summary><b>Site reliability</b></summary>

| Project | Description |
| --- | --- |
| [SLO burn-rate alerts](https://github.com/shashi-deep/sre-lab/tree/main/01-slo-burn-rate-alerts) | Multi-window alerts generated from an SLO file and tested against incidents |
| [Error budget gate](https://github.com/shashi-deep/sre-lab/tree/main/02-error-budget-gate) | A release policy based on the remaining error budget |
| [Chaos proxy](https://github.com/shashi-deep/sre-lab/tree/main/03-chaos-proxy) | Injects network faults to test HTTP client behaviour |
| [Retry storm](https://github.com/shashi-deep/sre-lab/tree/main/04-retry-storm) | How layered retries keep a service down, and how a retry budget helps |
| [Load shedding](https://github.com/shashi-deep/sre-lab/tree/main/05-load-shedding) | Keeps a service useful when traffic is above capacity |
| [Canary analysis](https://github.com/shashi-deep/sre-lab/tree/main/06-canary-analysis) | Statistical checks that reduce false alarms in canary releases |
| [Incident timeline](https://github.com/shashi-deep/sre-lab/tree/main/07-incident-timeline) | Builds one timeline from sources with clock errors, for the postmortem |

</details>

<details>
<summary><b>Monitoring and observability</b></summary>

| Project | Description |
| --- | --- |
| [Alert rule tests](https://github.com/shashi-deep/monitoring-lab/tree/main/01-alert-rule-tests) | Unit tests for alert rules that look valid but can never fire |
| [Cardinality finder](https://github.com/shashi-deep/monitoring-lab/tree/main/02-cardinality-finder) | Finds the labels that multiply Prometheus time series |
| [TLS expiry exporter](https://github.com/shashi-deep/monitoring-lab/tree/main/03-tls-expiry-exporter) | Reports certificate expiry, also when the certificate is already invalid |
| [Tail sampling](https://github.com/shashi-deep/monitoring-lab/tree/main/04-otel-tail-sampling) | Keeps error and slow traces with the OpenTelemetry Collector |
| [Dashboards as code](https://github.com/shashi-deep/monitoring-lab/tree/main/05-dashboards-as-code) | Generates Grafana dashboards and tests each panel query |
| [Log pattern miner](https://github.com/shashi-deep/monitoring-lab/tree/main/06-log-pattern-miner) | Groups log lines into patterns and shows what is new after a deploy |

</details>

<details>
<summary><b>Kubernetes</b></summary>

| Project | Description |
| --- | --- |
| [Zero-downtime rollout](https://github.com/shashi-deep/kubernetes-lab/tree/main/01-zero-downtime-rollout) | Finds and fixes each cause of dropped requests during an update |
| [Admission policies](https://github.com/shashi-deep/kubernetes-lab/tree/main/02-admission-policies) | ValidatingAdmissionPolicy rules with tests for accepted and refused manifests |
| [Network policy tests](https://github.com/shashi-deep/kubernetes-lab/tree/main/03-network-policy-tests) | Checks which connections are open in a cluster against the intended ones |
| [RBAC auditor](https://github.com/shashi-deep/kubernetes-lab/tree/main/04-rbac-auditor) | Finds indirect paths to cluster-admin |
| [Crash-safe operator](https://github.com/shashi-deep/kubernetes-lab/tree/main/05-tiny-operator) | A small operator that recovers from a crash at any step |
| [Autoscaler behaviour](https://github.com/shashi-deep/kubernetes-lab/tree/main/06-hpa-behaviour-lab) | Simulates HPA settings, checked against the real controller |
| [Manifest linter](https://github.com/shashi-deep/kubernetes-lab/tree/main/07-manifest-linter) | Finds valid manifests that can cause an outage |

</details>

<details>
<summary><b>DevOps and platform</b></summary>

| Project | Description |
| --- | --- |
| [Terraform module tests](https://github.com/shashi-deep/platform-engineering-lab/tree/main/01-terraform-module-tests) | Tests a module's security settings without a cloud account |
| [Terraform plan gate](https://github.com/shashi-deep/platform-engineering-lab/tree/main/02-terraform-plan-gate) | Blocks risky changes that are easy to miss in a plan |
| [Workflow security linter](https://github.com/shashi-deep/platform-engineering-lab/tree/main/03-actions-security-linter) | Finds unsafe patterns in GitHub Actions workflows |
| [Container image diet](https://github.com/shashi-deep/platform-engineering-lab/tree/main/04-container-image-diet) | Reduces image size and packages step by step, and checks the result in CI |
| [Supply chain evidence](https://github.com/shashi-deep/platform-engineering-lab/tree/main/05-supply-chain-evidence) | Signs an SBOM and provenance, and verifies them before release |
| [GitOps drift detector](https://github.com/shashi-deep/platform-engineering-lab/tree/main/06-gitops-drift-detector) | Finds manual changes in a cluster and ignores fields the server adds |

</details>

<details>
<summary><b>Other projects</b></summary>

| Project | Description |
| --- | --- |
| [MCP rug-pull guard](https://github.com/shashi-deep/mcp-rugpull-guard) | Keeps MCP clients on the tool definitions that were approved |
| [LangGraph interrupt and side effects](https://github.com/shashi-deep/langgraph-interrupt-double-execution) | Why one approval can run an action twice, and how to prevent it |

</details>

## Tools

Python, Kubernetes, Terraform, Docker, GitHub Actions, Prometheus, Grafana, OpenTelemetry, LangGraph, MCP, PostgreSQL with pgvector, cosign
