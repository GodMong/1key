# Enterprise AI model pilot evaluation checklist

**English** · [简体中文](pilot-checklist.zh-CN.md)

> A starting point for discussion, not a list of 1Key product features, prices, or delivery commitments. Use sanitized examples only; never put credentials, customer data, or confidential information in a public repository.

## 1. Scope

- **Workload:** What task are you solving? What outcomes are acceptable or unacceptable?
- **Request profile:** Estimate daily/monthly volume, input and output lengths, peak traffic, and target regions.
- **Capabilities:** Which languages, modalities, context lengths, structured outputs, or tool calls are required?
- **Constraints:** Set budget and latency targets, data handling and retention requirements, security review, and supplier onboarding needs.
- **Baseline samples:** Select representative, sanitized requests that include routine, difficult, and edge cases.

## 2. Compare

| Dimension | What to record |
| --- | --- |
| Quality | Task success, human ratings, critical errors, and escalation/review accuracy |
| Performance | P50/P95 latency, throughput, timeouts, and error rate |
| Cost | Input/output tokens, retries, extra calls, and human review; effective cost per successful task |
| Operations | Observability, incident handling, fallback plans, and responsibilities |
| Compliance | Data flows, retention, access controls, and procurement approvals |

Compare candidates using the same samples and acceptance criteria agreed in advance. Do not rely on headline token prices or a single demo. Model coverage, integration, and availability must be confirmed during evaluation.

## 3. Decide

1. Summarize quality, latency, and unit cost; document failure cases and how they are handled.
2. Confirm supplier responsibilities, data requirements, commercial terms, and rollout/exit criteria.
3. Decide whether to proceed with a further pilot, with a reversible release and fallback path.

Bring your workload, estimated volume, target regions, and constraints to a conversation with [the 1Key team](https://1key.site/#contact). See the [website](https://1key.site/) and the [repository home page](../README.md) for more context.
