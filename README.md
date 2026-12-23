<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Shashi Deep. SRE, DevOps and AI infrastructure.">
</picture>

### Site reliability

**[SLOs and incidents](https://github.com/shashi-deep/sre-lab)**: alerting, overload, releases, backups

- [Retry storm](https://github.com/shashi-deep/sre-lab/tree/main/04-retry-storm): how retries keep a service down after the first fault is gone
- [SLO burn-rate alerts](https://github.com/shashi-deep/sre-lab/tree/main/01-slo-burn-rate-alerts): Prometheus rules generated from an SLO file
- [Backup restore drill](https://github.com/shashi-deep/sre-lab/tree/main/08-backup-restore-drill): finds backups that report success but cannot be used
- Also: [Load shedding](https://github.com/shashi-deep/sre-lab/tree/main/05-load-shedding), [Error budget gate](https://github.com/shashi-deep/sre-lab/tree/main/02-error-budget-gate), [Canary analysis](https://github.com/shashi-deep/sre-lab/tree/main/06-canary-analysis), [Chaos proxy](https://github.com/shashi-deep/sre-lab/tree/main/03-chaos-proxy), [Incident timeline](https://github.com/shashi-deep/sre-lab/tree/main/07-incident-timeline)

**[Monitoring](https://github.com/shashi-deep/monitoring-lab)**: Prometheus, Grafana, OpenTelemetry, logs

- [Tail sampling](https://github.com/shashi-deep/monitoring-lab/tree/main/04-otel-tail-sampling): keeping the error and slow traces in the OpenTelemetry Collector
- [Alert rule tests](https://github.com/shashi-deep/monitoring-lab/tree/main/01-alert-rule-tests): finding alert rules that can never fire
- Also: [Cardinality finder](https://github.com/shashi-deep/monitoring-lab/tree/main/02-cardinality-finder), [TLS expiry exporter](https://github.com/shashi-deep/monitoring-lab/tree/main/03-tls-expiry-exporter), [Dashboards as code](https://github.com/shashi-deep/monitoring-lab/tree/main/05-dashboards-as-code), [Log pattern miner](https://github.com/shashi-deep/monitoring-lab/tree/main/06-log-pattern-miner)

### DevOps and platform

**[Kubernetes](https://github.com/shashi-deep/kubernetes-lab)**: rollouts, access, scheduling, controllers

- [Zero-downtime rollout](https://github.com/shashi-deep/kubernetes-lab/tree/main/01-zero-downtime-rollout): rolling updates that do not drop requests
- [RBAC auditor](https://github.com/shashi-deep/kubernetes-lab/tree/main/04-rbac-auditor): indirect ways to reach cluster-admin
- [GPU gang scheduling](https://github.com/shashi-deep/kubernetes-lab/tree/main/08-gpu-gang-scheduling): training jobs that block each other by holding part of the GPUs
- Also: [Operator crash recovery](https://github.com/shashi-deep/kubernetes-lab/tree/main/05-tiny-operator), [Admission policies](https://github.com/shashi-deep/kubernetes-lab/tree/main/02-admission-policies), [Network policy tests](https://github.com/shashi-deep/kubernetes-lab/tree/main/03-network-policy-tests), [HPA simulator](https://github.com/shashi-deep/kubernetes-lab/tree/main/06-hpa-behaviour-lab), [Manifest linter](https://github.com/shashi-deep/kubernetes-lab/tree/main/07-manifest-linter)

**[Platform engineering](https://github.com/shashi-deep/platform-engineering-lab)**: Terraform, CI, images, GitOps, databases

- [Terraform plan gate](https://github.com/shashi-deep/platform-engineering-lab/tree/main/02-terraform-plan-gate): stops risky changes before they are applied
- [Schema migration locks](https://github.com/shashi-deep/platform-engineering-lab/tree/main/07-schema-migration-locks): changing a PostgreSQL table without stopping its queries
- [Supply chain evidence](https://github.com/shashi-deep/platform-engineering-lab/tree/main/05-supply-chain-evidence): signed SBOMs, verified before a build is used
- Also: [Terraform module tests](https://github.com/shashi-deep/platform-engineering-lab/tree/main/01-terraform-module-tests), [GitHub Actions security linter](https://github.com/shashi-deep/platform-engineering-lab/tree/main/03-actions-security-linter), [Container image diet](https://github.com/shashi-deep/platform-engineering-lab/tree/main/04-container-image-diet), [GitOps drift detector](https://github.com/shashi-deep/platform-engineering-lab/tree/main/06-gitops-drift-detector)

### AI infrastructure

**[LLM serving](https://github.com/shashi-deep/llm-serving-lab)**: load, batching, caching, GPU memory

- [KV cache calculator](https://github.com/shashi-deep/llm-serving-lab/tree/main/06-kv-cache-calculator): GPU memory per request, from a model's config
- [LLM load tester](https://github.com/shashi-deep/llm-serving-lab/tree/main/01-llm-load-tester): latency tests that do not hide the queue
- [Model gateway](https://github.com/shashi-deep/llm-serving-lab/tree/main/05-model-gateway): retries and fallback for streamed answers
- Also: [Batching simulator](https://github.com/shashi-deep/llm-serving-lab/tree/main/02-continuous-batching-simulator), [Prompt cache linter](https://github.com/shashi-deep/llm-serving-lab/tree/main/03-prompt-cache-linter), [Semantic cache risks](https://github.com/shashi-deep/llm-serving-lab/tree/main/04-semantic-cache-risks)

**[Retrieval and RAG](https://github.com/shashi-deep/rag-engineering-lab)**: search quality, index changes, isolation

- [Filtered vector search](https://github.com/shashi-deep/rag-engineering-lab/tree/main/03-filtered-vector-search): why a filter returns too few rows in pgvector
- [Embedding upgrade gate](https://github.com/shashi-deep/rag-engineering-lab/tree/main/04-embedding-upgrade-gate): changing the embedding model without losing search quality
- Also: [Hybrid search](https://github.com/shashi-deep/rag-engineering-lab/tree/main/01-hybrid-search), [Chunking benchmark](https://github.com/shashi-deep/rag-engineering-lab/tree/main/02-chunking-benchmark), [RAG evaluation in CI](https://github.com/shashi-deep/rag-engineering-lab/tree/main/05-rag-eval-in-ci), [Incremental ingestion](https://github.com/shashi-deep/rag-engineering-lab/tree/main/06-incremental-ingestion), [Tenant isolation tests](https://github.com/shashi-deep/rag-engineering-lab/tree/main/07-tenant-isolation-tests)

**[Agent reliability](https://github.com/shashi-deep/agent-reliability-lab)**: loops, state, handoffs, MCP servers

- [LangGraph interrupt](https://github.com/shashi-deep/langgraph-interrupt-double-execution): why one approval can run an action twice
- [Record and replay testing](https://github.com/shashi-deep/agent-reliability-lab/tree/main/02-record-replay-testing): tests that notice when an agent's requests change
- [MCP session routing](https://github.com/shashi-deep/agent-reliability-lab/tree/main/06-mcp-session-routing): keeping sessions when a server runs as several processes
- Also: [Runaway agent guard](https://github.com/shashi-deep/agent-reliability-lab/tree/main/01-runaway-agent-guard), [Checkpoint growth](https://github.com/shashi-deep/agent-reliability-lab/tree/main/03-checkpoint-growth), [Context compaction](https://github.com/shashi-deep/agent-reliability-lab/tree/main/04-context-compaction), [Multi-agent handoff](https://github.com/shashi-deep/agent-reliability-lab/tree/main/05-multi-agent-handoff), [MCP server testkit](https://github.com/shashi-deep/agent-reliability-lab/tree/main/07-mcp-server-testkit)

**[Agent security](https://github.com/shashi-deep/agent-security-lab)**: injection, tool policy, network access

- [MCP rug-pull guard](https://github.com/shashi-deep/mcp-rugpull-guard): keeps clients on the tool definitions that were approved
- [Prompt injection](https://github.com/shashi-deep/agent-security-lab/tree/main/01-prompt-injection-lab): prompt-only defences compared with checks in code
- [Agent egress proxy](https://github.com/shashi-deep/agent-security-lab/tree/main/03-agent-egress-proxy): limits which hosts an agent's tools can reach
- Also: [Tool policy engine](https://github.com/shashi-deep/agent-security-lab/tree/main/04-tool-policy-engine), [Tool poisoning scanner](https://github.com/shashi-deep/agent-security-lab/tree/main/02-tool-poisoning-scanner), [Trace secret scanner](https://github.com/shashi-deep/agent-security-lab/tree/main/05-trace-secret-scanner), [Memory poisoning](https://github.com/shashi-deep/agent-security-lab/tree/main/06-memory-poisoning-demo), [Tamper-evident audit log](https://github.com/shashi-deep/agent-security-lab/tree/main/07-tamper-evident-audit-log)

**[Evaluation and tracing](https://github.com/shashi-deep/llm-evals-observability-lab)**: judges, regression gates, cost

- [LLM judge calibration](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/01-llm-judge-calibration): position bias in a model that grades answers
- [GenAI tracing](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/04-genai-tracing): traces that leave out customer text
- Also: [Eval sample size](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/02-eval-sample-size), [Golden set gate](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/03-golden-set-gate), [LLM cost attribution](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/05-llm-cost-attribution), [Structured output checker](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/06-structured-output-checker), [Prompt registry](https://github.com/shashi-deep/llm-evals-observability-lab/tree/main/07-prompt-registry)

[LinkedIn](https://www.linkedin.com/in/shashideep/) &nbsp;·&nbsp; [Email](mailto:dshashideep@gmail.com)
