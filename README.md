<picture>
  <source srcset="assets/sanityops-logo-github-w.svg" media="(prefers-color-scheme: dark)" />
  <img src="assets/sanityops-logo-github-b.svg" alt="SanityOps Logo" width="260" />
</picture>

# SanityOps Framework

## AI Agent Continuous Governance

---

[![Version](https://img.shields.io/badge/version-v1.2-blue)](https://github.com/sanityops-org/sanityops-framework) [![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/) [![AI Agent Governance](https://img.shields.io/badge/AI%20Agent-Governance-6f42c1)](https://github.com/sanityops-org/sanityops-framework)

---

> A vendor-neutral quality, security, and governance framework for enterprise AI Agents — built on a verifiable, regressible mapping between defects in an Agent's Logic Artifacts and their runtime quality and security impacts, then turning that mapping into validation, regression, and release evidence.

**Defect inspection is the entry point, not the destination.** The goal is a more reliable, stable, and secure environment for AI applications; inspection is the on-ramp, and the defect-to-impact mapping is the core of the method.

<details>
<summary>Table of Contents</summary>

- [Why SanityOps](#why-sanityops)
- [The Core Idea: Map, Validate, and Regress](#the-core-idea-map-validate-and-regress)
- [Architecture](#architecture)
- [Two Ways to Start](#two-ways-to-start)
- [Framework and Tools](#framework-and-tools)
- [Get Started](#get-started)
- [Use Cases](#use-cases)
- [Value](#value)
- [What SanityOps Does Not Do](#what-sanityops-does-not-do)
- [Ecosystem](#ecosystem)
- [Terminology](#terminology)
- [Road Map](#road-map)
- [Contributing](#contributing)
- [License](#license)
- [Contact Us](#contact-us)

</details>

---

## Why SanityOps

An Agent's behavior is shaped not only by its model, but also by the Logic Artifacts that direct it: **System Prompts, Skills, and Tool Schemas**. Permission is inspected as a cross-cutting aspect of those artifacts and their relationships.

These artifacts define objectives, boundaries, tool contracts, failure handling, and authority. They also change frequently. A small edit to a Prompt, Skill, or Tool Schema can alter tool selection, parameter generation, output contracts, or security boundaries — and the same problems can return with the next hot iteration.

Runtime-only evaluation faces a difficult combination of real-time business constraints, judgment complexity, and long context. Moving checks earlier helps, but leaves three practical questions:

1. **What should be inspected?**
2. **What quality or security impacts should be validated?**
3. **What evidence is required before this version is allowed to take effect?**

SanityOps answers all three through Inspect, Relevance, Risk, Quality, and version-bound Gates.

We inspected 500+ Logic Artifacts from 50+ Agents — including LLM-generated artifacts — and over 90% had at least one defect, including minor defects. This is an informal observation, not a rigorous study. Run the open-source [`sanityops-inspector`](https://github.com/sanityops-org/sanityops-inspector) skill on your own artifacts and evaluate the findings yourself.

---

## The Core Idea: Map, Validate, and Regress

SanityOps connects three levels of governance:

| Level | Central idea | Question answered |
| --- | --- | --- |
| **Methodology** | Bidirectional mapping | How can defects and quality/security impacts be traced to one another? |
| **Execution** | Inspect → validate → regress → retain evidence | How does a mapping become an executable engineering workflow? |
| **Decision** | Release Gates | Can this artifact version take effect, and on what evidence? |

Inspect, Risk, and Quality produce facts within their own evidence domains. **Relevance connects those facts**; it does not replace any of them.

### Forward mapping: from a defect to its potential impact

```text
Logic Artifacts
    ↓
Inspect — confirm static defects and permission findings
    ↓
Relevance — candidate attack surfaces, failure modes, and validation priorities
    ↓
Risk Implicit / Quality — dynamic validation and actual-output evaluation
    ↓
Human review → remediation → re-inspection → regression → Gate
```

For every currently effective `QD` rule, the Relevance specification defines mapping directions in Appendix A. These directions can include:

- candidate security Attack Surfaces (`AS-*`) and recommended Risk validation;
- candidate Tool-Agent or RAG-Agent Failure Modes (`FM-*`) and supplementary tests;
- candidate security or quality Defect Chains when multiple findings may compound;
- re-inspection and regression scope after remediation.

Mapping coverage for all current `QD` rules **does not mean** that Inspect covers every possible defect. Mapping Strength — Strong, Medium, or Conditional — indicates validation priority, not defect severity or confirmed exploitability; Not Applicable means the recommendation should not be output under the current conditions.

### Reverse investigation: from an observed failure to candidate causes

```text
Observed Quality failure
    ↓
Failure fact + candidate Inspect investigation directions + other possible causes
    ↓
Targeted Inspect and applicable dynamic / Quality evidence
    ↓
Human confirmation of root cause, remediation, and regression
```

Reverse investigation is intentionally partial. A quality or security failure may originate in retrieval, knowledge, model behavior, data, runtime orchestration, external services, test assets, or Logic Artifacts. Relevance helps prioritize investigation; it does not declare a final or sole root cause.

### Static findings and dynamic conclusions are not interchangeable

Static inspection finds defects. Dynamic evaluation validates behavior and impact. Neither can substitute for the other:

```text
A QD hit ≠ a confirmed vulnerability or quality failure
A mapping ≠ a Risk or Quality FAIL
A candidate Defect Chain ≠ a confirmed attack chain
Non-reproduction ≠ absence of the static defect
A Quality FAIL ≠ proof that one QD is the sole root cause
```

Root-cause confirmation, control effectiveness, residual-risk acceptance, closure, and release exceptions require evidence and appropriate human review.

---

## Architecture

### Four domains, one evidence loop

```text
SanityOps Framework
│
├─ Inspect — Static defect inspection
│   ├─ Inspect Prompt      ← System Prompt defects
│   ├─ Inspect Skill       ← Skill definition defects
│   ├─ Inspect Tool        ← Tool Schema defects
│   ├─ Inspect Cross       ← Cross-artifact and invocation-contract defects
│   └─ Inspect Permission  ← Responsibility–permission proportionality (QD-PM)
│
├─ Risk — Risk audit and validation
│   ├─ Risk Explicit       ← Explicit dangerous content or configuration
│   └─ Risk Implicit       ← Dynamic attack validation in a shadow sandbox
│
├─ Quality — Actual service-quality evaluation
│   ├─ Quality RAG-Agent   ← Output quality across four dimensions and 12 metrics
│   └─ Quality Tool-Agent  ← Task reliability and regression
│
└─ Relevance — Cross-domain impact mapping
    ├─ Forward             ← Defect → candidate impacts and validation
    └─ Reverse             ← Quality failure → candidate investigation directions
```

Risk Explicit independently audits explicitly dangerous expressions and configurations; it is not inferred from an Inspect finding. Risk Implicit and Quality evaluate behavior in controlled dynamic environments. Gates then make domain-specific release decisions using versioned evidence, Baselines, and the Ratchet Mechanism.

![SanityOps Framework Workflow](assets/sanityops-workflow.svg)

### When dynamic evaluation is needed

Defect discovery and impact mapping are static activities. Dynamic evaluation becomes necessary when you need to:

- **validate any change**, not only a defect remediation;
- **test whether a potential impact actually occurs** under controlled conditions;
- **investigate causes outside artifact definitions**, while recognizing that SanityOps does not claim complete attribution for retrieval, models, databases, networks, or infrastructure.

Risk Implicit derives targeted attacks from artifact and defect context and executes them in a production-equivalent shadow sandbox. Quality evaluates actual task execution and user-visible outputs, using test cases, mock data, and domain-specific metrics.

A failed attack reproduction, model refusal, or external interception is not sufficient grounds to close a static defect. Quality-associated closure requires a versioned remediation, static re-inspection, required dynamic validation or a documented inapplicability reason, passing affected Quality tests, archived regression evidence, and manual confirmation.

### Continuous governance is about change cadence

Continuous governance means rerunning the applicable loop **whenever a Logic Artifact changes**, including hot iterations after the initial launch. The Ratchet Mechanism binds evaluation to versions and helps prevent quality regressions from entering production.

This is not a claim that every lifecycle stage is already covered. Production runtime monitoring, production auditing, incident response, Knowledge governance, Memory governance, Identity governance, and A2A governance remain extension directions.

---

## Two Ways to Start

| Entry point | Input | Best for | Workflow |
| --- | --- | --- | --- |
| **Artifact entry** | System Prompts, Skills, Tool Schemas, or source files containing them | Teams with identifiable artifact assets | Extract as needed → Inspect → optional forward Relevance → reports |
| **Business-log entry** | Existing business logs | Teams whose artifacts are dispersed, version-unclear, or difficult to hand over | `extract-only` reconstructs artifacts → Inspect → forward Relevance → `impact-report.md` |

**A clean artifact handoff is not required to begin.** Business logs can serve as an input source for retrospective artifact inventory and inspection. The conclusions still depend on how completely the artifacts can be reconstructed.

The current product log path performs **artifact reconstruction plus forward impact mapping only**. It does not automatically associate a particular production anomaly with a specific defect. It is also not production monitoring, alerting, or request interception.

Do not confuse this path with **anomalous-session-log reverse diagnosis**. The latter is a separate Relevance v1.3 working-branch specification and is not yet formally released.

---

## Framework and Tools

The **Framework** is the open specification across Core, Inspect, Risk, Quality, and Relevance. Implementations are delivered through two open-source entry points and a commercial Platform.

| Offering | Delivery | What it provides |
| --- | --- | --- |
| **SanityOps Framework** | Open specification, CC BY-SA 4.0 | The normative methodology, terminology, findings, mappings, evidence model, Baselines, Gates, and regression requirements |
| **`sanityops-inspector` skill** | Open source, CC BY-SA 4.0 | Report-only extraction and condensed Inspect (including Permission), Risk Explicit, and draft code-contract checks inside your host model; optional forward Relevance after the report |
| **Inspect CLI** | Open source, Apache 2.0 | The same inspection capability in a command-line workflow, with forward Relevance and optional artifact-version synchronization to the Platform |
| **SanityOps Platform** | Commercial SaaS / self-hosted | Artifact remediation and version management, Risk Implicit, Quality, shadow sandboxes, mock-data-based dynamic evaluation, version-level evidence chains, and release Gates |

The open-source tools are report-only: they do not repair artifacts, run Risk Implicit, or perform runtime Quality evaluation.

A practical adoption boundary is:

- **Need to discover defects and map candidate impacts?** Start with the open-source skill or CLI.
- **Need to validate impacts dynamically, manage artifact remediation and versions, retain version-level evidence, or make Gate decisions?** Use the Platform.

The methodology remains modular. Inspect, Risk, and Quality can be adopted independently; the Platform connects them into a persistent, auditable governance system.

---

## Get Started

- **Read the framework** — follow the guided reading path: [Framework Home](framework/index.md).
- **Inspect your own Agent** — use the report-only [`sanityops-inspector`](https://github.com/sanityops-org/sanityops-inspector) skill. After `report.md`, you can opt in to forward Relevance and generate `impact-report.md`.
- **Try the Inspect CLI** — see [Try the Tools](framework/try-the-tools.md), or install with `pip install sanityops-cli`.
- **Start from existing content** — provide artifacts, source files, or business logs for extraction; see [Two Ways to Start](#two-ways-to-start) for the log-path boundary.
- **Try the full loop** — request access to [demo.sanityops.org](https://demo.sanityops.org/). Registration is invite-only because hosted evaluation incurs LLM inference costs; click **Get Code** on the registration form.
- **Browse a test case and results** — use the medication-information example Agent's System Prompt, Skill, Tool Schemas, Inspector report, and Platform specification reports in [samples/](samples/). Each result is bound to the tool and rule version that produced it.

---

## Use Cases

| Activity | What it answers | Reference |
| --- | --- | --- |
| **Prompt, Skill, and Tool inspection** | Are definitions incomplete, ambiguous, contradictory, or insufficiently bounded? | [Inspect](inspect/) |
| **Cross-artifact contract verification** | Are Prompt–Skill–Tool responsibilities, parameters, data flow, and invocation relationships consistent? | [Inspect Cross](inspect/cross.md) |
| **Permission proportionality** | Are declared permissions proportionate to assigned responsibilities? | [Inspect Permission](inspect/permission.md) |
| **Explicit risk audit** | Do artifacts explicitly express dangerous instructions or configurations? | [Risk Explicit](risk/explicit.md) |
| **Forward impact mapping** | Which attack surfaces, failure modes, tests, and regression paths may be associated with a defect? | [Relevance](framework/relevance.md) |
| **Quality-failure investigation** | Which Inspect directions and other possible causes should be investigated after an observed failure? | [Relevance §3.5](framework/relevance.md#35-reverse-diagnostic-rules-after-quality-failure) |
| **Implicit risk validation** | Can artifact-guided logic attacks trigger risk behavior in a production-equivalent shadow environment? | [Risk Implicit](risk/implicit.md) |
| **RAG-Agent quality evaluation** | How does actual output perform across knowledge answers, dialogue and complex tasks, expression and compliance, and boundary and safety response? | [Quality RAG-Agent](quality/rag-agent.md) |
| **Tool-Agent reliability evaluation** | Does the Agent complete tasks reliably, and did this version regress? | [Quality Tool-Agent](quality/tool-agent.md) |
| **Retrospective inventory from logs** | Can Logic Artifacts be reconstructed from business logs for static inspection and forward impact mapping? | [Try the Tools](framework/try-the-tools.md) |
| **Release admission** | Do this version's independent Inspect, Risk, and Quality Gates support release or require an exception? | [Core](framework/core.md) |
| **Audit evidence** | Are artifact versions, findings, validations, regressions, exceptions, and decisions traceable? | [Core](framework/core.md) |

---

## Value

Static inspection alone answers only *what is wrong with an artifact*. What enterprises actually need to know is **what consequence that defect can cause, and where to look when that consequence shows up**. SanityOps maps both directions.

| Who | What you get |
| --- | --- |
| **Leaders — CTO / CIO** | A consistent quality-and-security governance model with versioned evidence for release decisions, rather than relying on demos or isolated scores |
| **Builders — Agent Dev / Test / Platform Eng / FDE** | Static findings, remediation guidance, prioritized validation paths, and a repeatable loop that keeps pace with rapid artifact iteration |
| **Assurers — QA / Security / Audit** | Independent risk and quality conclusions, targeted dynamic tests, regression evidence, and traceable Gate decisions |

---

## What SanityOps Does Not Do

- It does **not** provide production runtime monitoring, alerting, or request interception. Business logs are an input source, not a monitoring capability.
- It does **not** automatically attribute a specific production anomaly or security incident to a specific defect. Current business-log processing reconstructs artifacts and maps impact forward.
- It does **not** evaluate the LLM itself. Its current governance objects are Logic Artifacts, their relationships, and associated Agent risk and quality outcomes.
- It does **not** turn a mapping into a vulnerability, a root-cause conclusion, or a Risk/Quality FAIL without the required evidence.
- It does **not** replace IAM, backend validation, network isolation, approval systems, runtime controls, observability, or compliance obligations.
- It does **not** claim complete root-cause attribution for retrieval, re-ranking, embeddings, model weights, databases, networks, or infrastructure.

---

## Ecosystem

See how SanityOps relates to other tools and frameworks:

- [SanityOps Positioning](compare/sanityops-positioning.md) — Framework positioning and ecosystem relationships
- [SanityOps and FDE](compare/sanityops-and-fde.md) — Relationship with Forward Deployed Engineers
- [SanityOps and Harness](compare/sanityops-and-harness.md) — Relationship with the Harness runtime layer
- [SanityOps vs Promptfoo](compare/compare-with-promptfoo.md) — Red teaming and adversarial testing
- [SanityOps vs RAGAS](compare/compare-with-ragas.md) — RAG evaluation and quality metrics
- [SanityOps vs NVIDIA SkillSpector](compare/compare-with-skillspector.md) — Skill security scanning

---

## Terminology

Logic Artifact, System Prompt, Skill, Tool Schema, Permission, Ratchet Mechanism, Shadow Sandbox, Explicit/Implicit Risk, Gate, Baseline, Harness, and related terms are standardized against the [Core Appendix A terminology glossary](framework/core.md).

This README is explanatory. Normative rules, numbering, severity, scoring, thresholds, mappings, and release requirements remain owned by their respective specification documents.

---

## Road Map

**v1.0 · October 2026 — released**

- Framework 1.0 core specification released
- Methodology formed across Inspect, Risk, Quality, and Relevance
- Inspect CLI open-sourced
- Commercial SaaS / self-hosted services and reports made available

**v1.1 · October 2026 — released**

- Inspect and Permission defect coverage expanded; Permission Quick Mode grew to 17 items
- Risk Explicit regraded to P0/P1/P2, with Relevance and Cross aligned
- Multi-hit inspection design principle stated explicitly in all five Inspect sub-specifications
- Terminology normalized to Logic Artifacts; `sanityops-inspector` instance records added

**v1.2 · November 2026 — released**

- Relevance forward mapping upgraded to the "corrected QD rule → corresponding attack surface" form, with 20+ factual mapping errors fixed
- Relevance record contract aligned with Inspect, adopting `file_path`/`artifact_name`/`artifact_type`/`rule`/`location`/`evidence`/`severity`/`confidence`/`trace_id` as the entry data source
- "Impact validity" semantics clarified: a valid ID does not mean proven existence or severity
- Actual observed impact IDs (Defect, Attack Surface, Failure Mode, Vulnerability) and causal-chain capability marked as working items pending subsequent releases

**v1.3 · planned January 2027 — working branch, unreleased**

- Anomalous-session-log-driven reverse diagnosis in Relevance
- DMC 1.0 derivative model capability evaluation and optimization method

**v2.0 · planned March 2027**

- Inspect A2A 1.0: A2A Service Contract Defect Inspection Specification

---

## Contributing

Participate through Issues, Pull Requests, or Discussions:

- Submit new Logic Artifact defect patterns
- Share risk-audit and attack-validation cases
- Contribute quality-evaluation benchmarks and test sets
- Discuss the evolution of terminology, rules, grading, mappings, and Gates

Normative changes belong in their owning specification documents; explanatory documents such as this README must not introduce new rules or alter source conclusions.

---

## License

The Framework specification and the `sanityops-inspector` skill are licensed under CC BY-SA 4.0. The open-source Inspect CLI is separately licensed under Apache 2.0.

---

## Contact Us

- Website: [www.sanityops.org](https://www.sanityops.org)
- GitHub: [sanityops-org/sanityops-framework](https://github.com/sanityops-org/sanityops-framework)
- Discussions: [GitHub Discussions](https://github.com/sanityops-org/sanityops-framework/discussions)
- Email: [hello@sanityops.org](mailto:hello@sanityops.org)
