<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Shashi Deep. SRE, DevOps and AI infrastructure.">
</picture>

62 small projects on running AI systems and the infrastructure under them. Each one takes a single problem, reproduces it, and tests a fix. Every README has the real output and a section on limits. Test data is synthetic or public.

[LinkedIn](https://www.linkedin.com/in/shashideep/) &nbsp;·&nbsp; [Email](mailto:dshashideep@gmail.com)

## Selected work

<table>
<tr>
<td width="50%" valign="top">

**[MCP rug-pull guard](https://github.com/shashi-deep/mcp-rugpull-guard)**

An MCP server can change its tools after you approve them. This proxy shows the client only the approved copy.

`0 of 12 changes got through, against 7 of 12 for a common hash check`

</td>
<td width="50%" valign="top">

**[Prompt injection lab](https://github.com/shashi-deep/agent-security-lab/tree/main/01-prompt-injection-lab)**

Text in a document gives an AI agent orders. Six common defences, measured on a local model.

`Unrequested mail: 18 of 30 runs undefended, 12 with prompt marks, 0 with checks in code`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Retry storm](https://github.com/shashi-deep/sre-lab/tree/main/04-retry-storm)**

A database freezes for two seconds and the service stays down, because every layer is still retrying.

`1 request became 64. A 10% retry budget recovered in about a second`

</td>
<td width="50%" valign="top">

**[KV cache calculator](https://github.com/shashi-deep/llm-serving-lab/tree/main/06-kv-cache-calculator)**

Works out how much GPU memory each LLM request needs from the model's config.

`Matches 28 of 28 vLLM startup logs from public issues`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Zero-downtime rollout](https://github.com/shashi-deep/kubernetes-lab/tree/main/01-zero-downtime-rollout)**

A normal rolling update drops requests. This adds one fix at a time and counts again on a real cluster.

`528 of 843 requests failed before, 0 of 3,231 after`

</td>
<td width="50%" valign="top">

**[GitOps drift detector](https://github.com/shashi-deep/platform-engineering-lab/tree/main/06-gitops-drift-detector)**

Manual changes hide among the fields that a Kubernetes server adds.

`Found a hand-added variable that kubectl diff did not show`

</td>
</tr>
</table>

## All projects

| Topic | Projects | Covers | Tests |
| --- | --- | --- | --- |
| [**AI agent security**](https://github.com/shashi-deep/agent-security-lab) | 7 | Prompt injection, tool poisoning, egress, policy and audit logs | [![CI](https://github.com/shashi-deep/agent-security-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/shashi-deep/agent-security-lab/actions/workflows/ci.yml) |
| [**AI agents**](https://github.com/shashi-deep/agent-reliability-lab) | 7 | Loops, replay tests, checkpoints, handoffs and MCP servers | [![CI](https://github.com/shashi-deep/agent-reliability-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/shashi-deep/agent-reliability-lab/actions/workflows/ci.yml) |
| [**RAG**](https://github.com/shashi-deep/rag-engineering-lab) | 7 | Search quality, chunking, vector search, upgrades and tenant isolation | [![CI](https://github.com/shashi-deep/rag-engineering-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/shashi-deep/rag-engineering-lab/actions/workflows/ci.yml) |
| [**LLM serving**](https://github.com/shashi-deep/llm-serving-lab) | 6 | Load, batching, caching, routing and memory for vLLM-style servers | [![CI](https://github.com/shashi-deep/llm-serving-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/shashi-deep/llm-serving-lab/actions/workflows/ci.yml) |
| [**LLM evals and tracing**](https://github.com/shashi-deep/llm-evals-observability-lab) | 7 | Judges, sample size, regression gates, tracing and cost | [![CI](https://github.com/shashi-deep/llm-evals-observability-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/shashi-deep/llm-evals-observability-lab/actions/workflows/ci.yml) |
| [**SRE**](https://github.com/shashi-deep/sre-lab) | 7 | SLOs, error budgets, overload, canaries and incidents | [![CI](https://github.com/shashi-deep/sre-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/shashi-deep/sre-lab/actions/workflows/ci.yml) |
| [**Monitoring**](https://github.com/shashi-deep/monitoring-lab) | 6 | Prometheus, Grafana, OpenTelemetry and logs | [![CI](https://github.com/shashi-deep/monitoring-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/shashi-deep/monitoring-lab/actions/workflows/ci.yml) |
| [**Kubernetes**](https://github.com/shashi-deep/kubernetes-lab) | 7 | Rollouts, admission, network policy, RBAC, operators and autoscaling | [![CI](https://github.com/shashi-deep/kubernetes-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/shashi-deep/kubernetes-lab/actions/workflows/ci.yml) |
| [**DevOps and platform**](https://github.com/shashi-deep/platform-engineering-lab) | 6 | Terraform, CI, containers, supply chain and GitOps | [![CI](https://github.com/shashi-deep/platform-engineering-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/shashi-deep/platform-engineering-lab/actions/workflows/ci.yml) |

Open a topic to see its projects.

<details>
<summary><b>AI agent security</b></summary>

| Project | What it shows |
| --- | --- |
| [Prompt injection lab](https://github.com/shashi-deep/agent-security-lab/tree/main/01-prompt-injection-lab) | Six defences measured on a local model: checks in code held, notes in the prompt did not |
| [Tool poisoning scanner](https://github.com/shashi-deep/agent-security-lab/tree/main/02-tool-poisoning-scanner) | Finds 28 of 34 bad MCP tools in one set and only 7 of 24 in a harder one |
| [Agent egress proxy](https://github.com/shashi-deep/agent-security-lab/tree/main/03-agent-egress-proxy) | Lets an agent's tools reach only approved hosts, and handles redirects and DNS tricks |
| [Tool policy engine](https://github.com/shashi-deep/agent-security-lab/tree/main/04-tool-policy-engine) | Rules decide which tool calls may run; 0 of 23 bypass attempts got through |
| [Trace secret scanner](https://github.com/shashi-deep/agent-security-lab/tree/main/05-trace-secret-scanner) | Removes keys and personal data from LLM traces, and measures what it misses |
| [Memory poisoning demo](https://github.com/shashi-deep/agent-security-lab/tree/main/06-memory-poisoning-demo) | A planted fact misleads 7 of 10 later sessions, and 0 of 10 with trust checks in code |
| [Tamper-evident audit log](https://github.com/shashi-deep/agent-security-lab/tree/main/07-tamper-evident-audit-log) | Shows where an agent's log was edited, cut or reordered |

</details>

<details>
<summary><b>AI agents</b></summary>

| Project | What it shows |
| --- | --- |
| [Runaway agent guard](https://github.com/shashi-deep/agent-reliability-lab/tree/main/01-runaway-agent-guard) | A stuck LangGraph agent stops after 6 model calls instead of 5,003 |
| [Record and replay testing](https://github.com/shashi-deep/agent-reliability-lab/tree/main/02-record-replay-testing) | Notices 6 of 6 agent edits; tests with canned replies notice 1 |
| [Checkpoint growth](https://github.com/shashi-deep/agent-reliability-lab/tree/main/03-checkpoint-growth) | 0.09 MB of chat became a 30.83 MB database, and 0.17 MB after pruning |
| [Context compaction](https://github.com/shashi-deep/agent-reliability-lab/tree/main/04-context-compaction) | Simulated: rewriting the summary keeps 66% of facts; pinning facts and appending keeps 94% |
| [Multi-agent handoff](https://github.com/shashi-deep/agent-reliability-lab/tree/main/05-multi-agent-handoff) | A message delivered twice causes 1 refund, not 2 |
| [MCP session routing](https://github.com/shashi-deep/agent-reliability-lab/tree/main/06-mcp-session-routing) | Why MCP sessions break behind two server processes, and three ways to route them |
| [MCP server testkit](https://github.com/shashi-deep/agent-reliability-lab/tree/main/07-mcp-server-testkit) | Six checks for local MCP servers; finds all 13 planted faults |

</details>

<details>
<summary><b>RAG</b></summary>

| Project | What it shows |
| --- | --- |
| [Hybrid search](https://github.com/shashi-deep/rag-engineering-lab/tree/main/01-hybrid-search) | Rank fusion finds 65% of answers in the top 5, and a simple router 80% |
| [Chunking benchmark](https://github.com/shashi-deep/rag-engineering-lab/tree/main/02-chunking-benchmark) | At 500 tokens, whole sections find 72% of answers and 300-word windows 42% |
| [Filtered vector search](https://github.com/shashi-deep/rag-engineering-lab/tree/main/03-filtered-vector-search) | Why a filter returns 0.4 of 10 rows on pgvector 0.8.7, and what 1.0.0 changes |
| [Embedding upgrade gate](https://github.com/shashi-deep/rag-engineering-lab/tree/main/04-embedding-upgrade-gate) | Catches a model change that drops recall from 0.67 to 0.02 without an error |
| [RAG evaluation in CI](https://github.com/shashi-deep/rag-engineering-lab/tree/main/05-rag-eval-in-ci) | Fails the build when a small change makes answers worse |
| [Incremental ingestion](https://github.com/shashi-deep/rag-engineering-lab/tree/main/06-incremental-ingestion) | Edits and deletes leave no stale chunks, even after a crash |
| [Tenant isolation tests](https://github.com/shashi-deep/rag-engineering-lab/tree/main/07-tenant-isolation-tests) | Seven checks find 9 of 9 planted data leaks; the usual test finds 2 |

</details>

<details>
<summary><b>LLM serving</b></summary>

| Project | What it shows |
| --- | --- |
| [LLM load tester](https://github.com/shashi-deep/llm-serving-lab/tree/main/01-llm-load-tester) | Shows the queue a closed-loop test hides: p95 first token 117 ms or 3,074 ms |
| [Continuous batching simulator](https://github.com/shashi-deep/llm-serving-lab/tree/main/02-continuous-batching-simulator) | Simulated: a token budget cuts p99 pauses between tokens from 219 to 33 ms |
| [Prompt cache linter](https://github.com/shashi-deep/llm-serving-lab/tree/main/03-prompt-cache-linter) | Finds the character that stops prompt reuse |
| [Semantic cache risks](https://github.com/shashi-deep/llm-serving-lab/tree/main/04-semantic-cache-risks) | On a deliberately hard set, 76 of 142 cache hits were wrong answers |
| [Model gateway](https://github.com/shashi-deep/llm-serving-lab/tree/main/05-model-gateway) | A full outage costs 6 backend calls per 100 requests, not 300 |
| [KV cache calculator](https://github.com/shashi-deep/llm-serving-lab/tree/main/06-kv-cache-calculator) | Matches 28 of 28 vLLM startup logs from public issues |

</details>

<details>
<summary><b>LLM evals and tracing</b></summary>

| Project | What it shows |
| --- | --- |
| [LLM judge calibration](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/01-llm-judge-calibration) | The same judge agrees with the labels 10% or 60% of the time, depending on answer order |
| [Eval sample size](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/02-eval-sample-size) | Simulated: with 100 cases, an equal prompt looks better 46% of the time |
| [Golden set gate](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/03-golden-set-gate) | Separates real drops from noise, and lists the cases that flipped |
| [GenAI tracing](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/04-genai-tracing) | OpenTelemetry traces for an agent that keep customer text out |
| [LLM cost attribution](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/05-llm-cost-attribution) | Cost per tenant and feature, with cached tokens and retries counted correctly |
| [Structured output checker](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/06-structured-output-checker) | A repair loop made 15 extra calls and fixed none of 10 bad answers |
| [Prompt registry](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/07-prompt-registry) | Ties each trace to the exact prompt text, also after a rollback |

</details>

<details>
<summary><b>SRE</b></summary>

| Project | What it shows |
| --- | --- |
| [SLO burn-rate alerts](https://github.com/shashi-deep/sre-lab/tree/main/01-slo-burn-rate-alerts) | Simulated: 0.1 false pages a month instead of 14.2 |
| [Error budget gate](https://github.com/shashi-deep/sre-lab/tree/main/02-error-budget-gate) | Ship, slow down or freeze, with an override two people sign |
| [Chaos proxy](https://github.com/shashi-deep/sre-lab/tree/main/03-chaos-proxy) | Seven HTTP clients through nine bad network conditions |
| [Retry storm](https://github.com/shashi-deep/sre-lab/tree/main/04-retry-storm) | One request becomes 64. A 10% retry budget recovers in about a second |
| [Load shedding](https://github.com/shashi-deep/sre-lab/tree/main/05-load-shedding) | At twice capacity: about 200 useful answers a second instead of 0 |
| [Canary analysis](https://github.com/shashi-deep/sre-lab/tree/main/06-canary-analysis) | Simulated: 0.8% false alarms instead of 39% |
| [Incident timeline](https://github.com/shashi-deep/sre-lab/tree/main/07-incident-timeline) | Repairs wrong clocks, then drafts a blameless postmortem |

</details>

<details>
<summary><b>Monitoring</b></summary>

| Project | What it shows |
| --- | --- |
| [Alert rule tests](https://github.com/shashi-deep/monitoring-lab/tree/main/01-alert-rule-tests) | Five alert rules that pass the linter and can never fire |
| [Cardinality finder](https://github.com/shashi-deep/monitoring-lab/tree/main/02-cardinality-finder) | Finds the label that turned 147 series into 8,003 |
| [TLS expiry exporter](https://github.com/shashi-deep/monitoring-lab/tree/main/03-tls-expiry-exporter) | Still reports the date after the certificate has expired |
| [Tail sampling](https://github.com/shashi-deep/monitoring-lab/tree/main/04-otel-tail-sampling) | Keeps 300 of 300 error and slow traces; head sampling keeps 35 |
| [Dashboards as code](https://github.com/shashi-deep/monitoring-lab/tree/main/05-dashboards-as-code) | Tests every panel query, then loads the dashboard into Grafana |
| [Log pattern miner](https://github.com/shashi-deep/monitoring-lab/tree/main/06-log-pattern-miner) | Finds what is new in the logs since a deploy |

</details>

<details>
<summary><b>Kubernetes</b></summary>

| Project | What it shows |
| --- | --- |
| [Zero-downtime rollout](https://github.com/shashi-deep/kubernetes-lab/tree/main/01-zero-downtime-rollout) | 528 of 843 requests failed during an update; 0 of 3,231 with the full fix |
| [Admission policies](https://github.com/shashi-deep/kubernetes-lab/tree/main/02-admission-policies) | Refuses 7 of 7 bad manifests with a clear message and accepts 6 of 6 good ones |
| [Network policy tests](https://github.com/shashi-deep/kubernetes-lab/tree/main/03-network-policy-tests) | Tests 30 connections; one extra dash in the YAML reopens 3 of them |
| [RBAC auditor](https://github.com/shashi-deep/kubernetes-lab/tree/main/04-rbac-auditor) | Finds indirect paths to cluster-admin; agrees with the API server on 320 of 320 questions |
| [Tiny operator](https://github.com/shashi-deep/kubernetes-lab/tree/main/05-tiny-operator) | Recovers from a crash after each of its 6 writes |
| [Autoscaler behaviour](https://github.com/shashi-deep/kubernetes-lab/tree/main/06-hpa-behaviour-lab) | A simulator that matches the real autoscaler on 180 of 180 decisions |
| [Manifest linter](https://github.com/shashi-deep/kubernetes-lab/tree/main/07-manifest-linter) | Finds valid manifests that cause an outage later |

</details>

<details>
<summary><b>DevOps and platform</b></summary>

| Project | What it shows |
| --- | --- |
| [Terraform module tests](https://github.com/shashi-deep/platform-engineering-lab/tree/main/01-terraform-module-tests) | Catches 17 of 17 weakened copies of a module, without a cloud account |
| [Terraform plan gate](https://github.com/shashi-deep/platform-engineering-lab/tree/main/02-terraform-plan-gate) | Blocks risky changes that the plan summary hides |
| [Workflow security linter](https://github.com/shashi-deep/platform-engineering-lab/tree/main/03-actions-security-linter) | Compared with zizmor on 181 public workflows, including what it misses |
| [Container image diet](https://github.com/shashi-deep/platform-engineering-lab/tree/main/04-container-image-diet) | From 1,122.7 MB and 483 packages to 60.2 MB and 39 |
| [Supply chain evidence](https://github.com/shashi-deep/platform-engineering-lab/tree/main/05-supply-chain-evidence) | Signed SBOM, checked in a second job; 6 of 6 tampered copies rejected |
| [GitOps drift detector](https://github.com/shashi-deep/platform-engineering-lab/tree/main/06-gitops-drift-detector) | Reports a manual change that kubectl diff does not show |

</details>

<details>
<summary><b>Standalone</b></summary>

| Project | What it shows |
| --- | --- |
| [MCP rug-pull guard](https://github.com/shashi-deep/mcp-rugpull-guard) | Blocks an MCP server that changes its tools after you approved them |
| [One approval, two tickets](https://github.com/shashi-deep/langgraph-interrupt-double-execution) | Why LangGraph interrupt() can repeat side effects, and what stops it |

</details>

## Tools used here

Python, LangGraph, MCP, Prometheus, Grafana, OpenTelemetry, Kubernetes, Terraform, Docker, GitHub Actions, cosign
