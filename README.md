<picture>
  <source srcset="assets/sanityops-logo-github-w.svg" media="(prefers-color-scheme: dark)" />
  <img src="assets/sanityops-logo-github-b.svg" alt="SanityOps Logo" width="260" />
</picture>

# SanityOps Framework

## AI Agent Continuous Governance

---

[![Version](https://img.shields.io/badge/version-v1.2-blue)](https://github.com/sanityops-org/sanityops-framework) [![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/) [![AI Agent Governance](https://img.shields.io/badge/AI%20Agent-Governance-6f42c1)](https://github.com/sanityops-org/sanityops-framework)

---

> A vendor-neutral, enterprise-grade quality and safety governance framework covering the full lifecycle of AI Agents.

<details>
<summary>Table of Contents</summary>

- [Background](#background)
- [Introduction](#introduction)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Value](#value)
- [Get Started](#get-started)
- [Use Cases](#use-cases)
- [Ecosystem](#ecosystem)
- [Terminology](#terminology)
- [Road Map](#road-map)
- [Contributing](#contributing)
- [License](#license)
- [Contact Us](#contact-us)

</details>

---

## Background

Runtime evaluation of an Agent's output quality and detection of sophisticated logical attacks fall into an "impossible triangle" — business real-time requirements, judgment complexity, and long context — which is a fundamental constraint that cannot be solved through engineering alone. As a result, the industry consensus is to shift checks left into CI/CD. But once shifted left, what exactly should be checked, what criteria should be checked against, and what standard should be used to grant release? The high-frequency, hot-iteration nature unique to Agents causes the same class of problems to recur every time a Prompt, Skill, or Tool Schema is modified. SanityOps is designed precisely to answer these three questions.

---

## Introduction

The output quality and logical vulnerabilities of an Agent are closely tied to the rigor of each logical artifact (Prompt, Skill, Tool Schema, Permission), manifesting as a wide variety of defects as well as permission requests disproportionate to the assigned responsibilities.

We inspected 500+ logical artifacts from 50+ agents — including LLM-generated artifacts — and over 90% had at least one defect (minor defects included). This is an informal observation, not a rigorous study — run the open-source sanityops-inspector skill on your own artifacts and see for yourself.

Therefore, we start from the inspection and remediation of defects and permissions in logical artifacts, and extend to evaluating Agent output quality and detecting logical risks.

Through near-real-time synchronization with Git and shadow sandboxes that mirror production, SanityOps weaves defect inspection, permission checks, explicit/implicit risk audits, and quality evaluation into a continuous governance loop that runs in lockstep with rapid iteration.

---

### Framework and Platform

SanityOps has two parts:

1. **Framework (the specification)** — the complete methodology across Inspect, Risk, Quality, Relevance, and Core, published as open specification documents (CC BY-SA 4.0).

2. **Platform (the tooling)** — the set of tools that implement the specifications above:

   - 🟢 **Open source** — a report-only inspection skill (`sanityops-inspector`, CC BY-SA 4.0) that runs Inspect (including Permission), Risk Explicit, and draft code-contract checks inside your host model, with an optional Relevance forward-mapping pass after the report.

   - 🟢 **Open source** — the Inspect CLI (Apache 2.0): the same inspection capability as the skill — Inspect (including Permission), Risk Explicit, and draft code-contract checks, plus an optional Relevance forward-mapping pass — exposed through a command-line workflow, report-only, with the added ability to extract logic-artifact versions per your configuration and synchronize them with the SanityOps Platform.

   - 🔵 **Commercial** — the full feature suite (Defect Inspector, Risk Scanner, Quality Evaluator), offered as **SaaS / self-hosted**.

---

## Key Features

- Like a "compiler" for AI logic, it establishes a complete inspection framework targeting defects in logical artifacts (→ [Inspect](inspect/)).
- Establishes mapping relationships among defects, permissions, quality, and risk, aiding problem localization and remediation (→ [Relevance](framework/relevance.md) / [Inspect Permission](inspect/permission.md)).
- Establishes methods for generating test cases and mock data based on logical artifacts, making Red Team exercises more targeted and effective (→ [Risk Implicit](risk/implicit.md) / [Quality](quality/)).
- Establishes dedicated quality evaluation dimensions and metric systems tailored to the distinct service forms of RAG-Agents and Tool-Agents respectively (→ [Quality RAG-Agent](quality/rag-agent.md) / [Quality Tool-Agent](quality/tool-agent.md)).
- Performs dynamic verification in a shadow environment equivalent to production, more closely reflecting real operating conditions than traditional sandboxes (→ [Risk Implicit](risk/implicit.md)).
- A ratchet mechanism synchronized with logical artifact versions provides a simple yet effective production-line admission method for hot iterations (→ [Quality](quality/) / [Core](framework/core.md): Baseline & Gate).

---

## Architecture

### Division of Labor Among Subsets

```
SanityOps Framework
│
├─ Inspect (Defect Inspection)
│   ├─ Inspect Prompt ← System prompt defect inspection
│   ├─ Inspect Skill ← Skill defect inspection
│   ├─ Inspect Tool ← Tool schema defect inspection
│   ├─ Inspect Cross ← Cross-artifact defect inspection
│   └─ Inspect Permission ← Permission-responsibility proportionality inspection (QD-PM)
│
├─ Risk (Risk Scanning)
│   ├─ Risk Explicit ← Explicit logic artifact risk detection
│   └─ Risk Implicit ← Implicit agent runtime vulnerability scanning
│
├─ Quality (Service Quality)
│   ├─ Quality RAG-Agent ← RAG-agent service quality assessment
│   └─ Quality Tool-Agent ← Tool-agent service quality assessment
│
└─ Relevance (Impact Mapping)
    └─ Relevance ← defect → risk/quality diagnostic mapping
```

### Framework Workflow

Inspect performs static defect and permission checks on logical artifacts; Risk Explicit audits explicit risks in artifacts; Relevance maps discovered defects to Risk attack surfaces and Quality failure modes; Risk Implicit and Quality complete dynamic verification and evaluation in the shadow sandbox; finally, Gate makes the release decision based on the baseline and ratchet mechanism. This closed loop automatically reruns with every logical artifact version change.

![SanityOps Framework Workflow](assets/sanityops-workflow.svg)

---

## Value

| Who                                              | What you get                                                                                                                               |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Leaders** (CTO/CIO)                            | A standardized, quantified quality-and-safety scaffold for enterprise Agent programs — decisions backed by scores and evidence, not demos  |
| **Builders** (Agent Dev/Test, Platform Eng, FDE) | Catch logic defects before they ship, get guided fixes, and wire the governance loop into CI/CD for hot iteration                          |
| **Assurers** (QA, Security Audit)                | Version-synced quality evaluation and explicit/implicit risk baselines, with ratchet gates that block regressions on every artifact change |

---

## Get Started

The framework specification is fully open, along with two open-source tools — a report-only inspection skill (CC BY-SA 4.0) and the Inspect CLI (Apache 2.0); Risk Implicit and Quality are offered as **SaaS / self-hosted**.

- **Read the framework** — a guided reading path: [Framework Home](framework/index.md)
- **Check an artifact in your own agent** — a report-only inspection skill ([`sanityops-inspector`](https://github.com/sanityops-org/sanityops-inspector)) that runs Inspect (including Permission), Risk Explicit, and draft code-contract checks on a Prompt, Skill, or Tool Schema inside your host model, with optional Relevance impact mapping after the report.
- **Try the Inspect CLI** — the same inspection capability as the skill, with a command-line workflow and the added ability to extract artifact versions and sync them with the Platform: [Try the Tools](framework/try-the-tools.md) · `pip install sanityops-cli`
- **Try the live demo** — the full Inspect + Risk + Quality loop: [demo.sanityops.org](https://demo.sanityops.org/). Sign-up is invite-only (LLM inference costs) — click **Get Code** on the registration form.
- **Browse the test case** — the System Prompt, Skill, and Tool Schemas for a medication-information example agent, ready to feed to the inspection skill or the CLI: [samples/](samples/)
- **Review inspection results** — the Inspector Skill report and the platform's specification PDFs for the sample agent, each bound to the tool and rule version that produced it: [samples/](samples/)

---

## Use Cases

| Activity           | What it answers                                                                                                                                 | Docs                                |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| **Inspect**        | Does my Prompt / Skill / Tool Schema / cross-artifact contract contain logic defects? Are granted permissions proportional to responsibilities? | [Inspect](inspect/)                 |
| **Risk**           | What explicit risks are in the artifacts, and what implicit vulnerabilities surface at runtime in a production-equivalent shadow environment?   | [Risk](risk/)                       |
| **Quality & Gate** | Is user-visible quality (RAG-Agent / Tool-Agent) good enough, and did this version regress?                                                     | [Quality](quality/)                 |
| **Relevance**      | Which risks and quality failures may this defect be associated with — and what should be re-verified as a priority after the fix?                | [Relevance](framework/relevance.md) |

<details>
<summary>Full scenario list (with tool mapping)</summary>

| Scenario                                    | Typical Example                                                                                                                          | Reference Document                                             | Tool                 |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- | -------------------- |
| **Prompt quality self-check**               | Before submitting a new System Prompt, check for contradictions, unclear boundaries, missing permissions, and other defects              | [Inspect Prompt](inspect/prompt.md)                            | 🟢 Defect Inspector  |
| **Skill definition audit**                  | Check whether the Skill's trigger conditions, permission declarations, and failure strategy contain logical flaws                        | [Inspect Skill](inspect/skill.md)                              | 🟢 Defect Inspector  |
| **Tool Schema compliance check**            | Verify whether Tool Schema parameter constraints and side-effect declarations comply with specifications                                 | [Inspect Tool](inspect/tool.md)                                | 🟢 Defect Inspector  |
| **Cross-artifact consistency verification** | Verify whether authorization, parameters, and contracts among Prompt–Skill–Tool are consistent                                           | [Inspect Cross](inspect/cross.md)                              | 🟢 Defect Inspector  |
| **Permission proportionality check**        | Check whether permissions granted to an Agent exceed its responsibility boundaries, evaluating permission-responsibility proportionality | [Inspect Permission](inspect/permission.md)                    | 🟢 Defect Inspector  |
| **Explicit risk audit**                     | Audit and quantitatively grade dangerous expressions, scripts, and dangerous authorizations in logical artifacts                         | [Risk Explicit](risk/explicit.md)                              | 🟢 Risk Explicit / 🔵 Risk Scanner      |
| **Implicit risk attack verification**       | Simulate sophisticated logical attacks in the shadow environment to detect runtime vulnerabilities                                       | [Risk Implicit](risk/implicit.md)                              | 🔵 Risk Scanner      |
| **Tool-Agent reliability evaluation**       | Evaluate the task success rate of tool-based Agents, establishing risk-driven testing rigor                                              | [Quality Tool-Agent](quality/tool-agent.md)                    | 🔵 Quality Evaluator |
| **RAG-Agent quality evaluation**            | Evaluate knowledge-based Agents' accuracy, completeness, relevance, traceability, and timeliness through four dimensions and 12 metrics  | [Quality RAG-Agent](quality/rag-agent.md)                      | 🔵 Quality Evaluator |
| **Enterprise Agent go-live admission**      | Before an enterprise's Agent goes live, pass three Gates — Inspect + Risk + Quality — and generate a release report                      | [Core](framework/core.md), [Relevance](framework/relevance.md) | 🔵 Full tool suite   |
| **Defect→Risk/Quality diagnosis**           | Link defects found by Inspect to Risk attack surfaces and Quality failure modes to locate root causes                                    | [Relevance](framework/relevance.md)                            | 🔵 Full tool suite   |
| **Quality regression**                      | After a logical artifact is modified, regression testing reveals quality degradation, forming the basis for release decisions            | [Quality RAG-Agent](quality/rag-agent.md)                      | 🔵 Quality Evaluator |
| **Compliance audit evidence generation**    | Provide auditors with traceable version records, evaluation reports, and Gate decision evidence                                          | [Core](framework/core.md)                                      | 🔵 Full tool suite   |

</details>

---

## Ecosystem

See how SanityOps relates to other tools and frameworks:

- [SanityOps Positioning](compare/sanityops-positioning.md) — Framework positioning and ecosystem relationships
- [SanityOps and FDE](compare/sanityops-and-fde.md) — Relationship with Forward Deployed Engineers
- [SanityOps and Harness](compare/sanityops-and-harness.md) — Relationship with Harness runtime layer
- [SanityOps vs Promptfoo](compare/compare-with-promptfoo.md) — Red teaming and adversarial testing
- [SanityOps vs RAGAS](compare/compare-with-ragas.md) — RAG evaluation and quality metrics
- [SanityOps vs NVIDIA SkillSpector](compare/compare-with-skillspector.md) — Skill security scanning

---

## Terminology

Terms appearing in this document such as logical artifact, Prompt / Skill / Tool Schema / Permission, ratchet mechanism, shadow sandbox, explicit/implicit risk, Gate, Baseline, and Harness are all standardized against the Core Appendix A terminology glossary as the baseline.

---

## Road Map

**v1.0 · October 2026**

- ✅ Framework 1.0 core specification released
- ✅ A complete methodology system for Inspect, Risk, Quality, and Relevance has been formed
- ✅ Inspect CLI fully open-sourced, with a free CLI provided
- ✅ Commercial **SaaS / self-hosted** services and reports available

**v1.1 · October 2026**

- ✅ Inspect and Permission defect coverage expanded; Permission Quick Mode grown to 17 items
- ✅ Risk Explicit regraded to P0/P1/P2, with Relevance and Cross aligned
- ✅ Multi-hit inspection design principle stated explicitly in all five Inspect sub-specifications
- ✅ Terminology normalized to "Logic Artifacts"; `sanityops-inspector` instance records added

**v1.2 · November 2026**

- ✅ Relevance mapping specification corrections (two normative fixes and record-contract alignment)

**v1.3 · January 2027**

- 🔜 Anomalous session log driven reverse diagnosis (Relevance)
- 🔜 DMC 1.0 derivative model capability evaluation and optimization method

**v2.0 · March 2027**

- 🔜 Inspect A2A 1.0, A2A Service Contract Defect Inspection Specification

---

## Contributing

You are welcome to participate in improvements via Issues, Pull Requests, or Discussions:

- Submit new logical artifact defect patterns
- Share risk audit and attack verification cases
- Contribute quality evaluation benchmarks and test sets
- Discuss the evolution of terminology, rules, grading, and Gate

---

## License

The Framework specification and the `sanityops-inspector` skill are licensed under CC BY-SA 4.0; the open-source Inspect CLI is separately licensed under Apache 2.0.

---

## Contact Us

- Website: [www.sanityops.org](https://www.sanityops.org)
- GitHub: [sanityops-org/sanityops-framework](https://github.com/sanityops-org/sanityops-framework)
- Discussions: [GitHub Discussions](https://github.com/sanityops-org/sanityops-framework/discussions)
- Email: [hello@sanityops.org](mailto:hello@sanityops.org)
