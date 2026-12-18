---
title: Try the Tools
description: "Hands-on guide to the SanityOps tools, Defect Inspector and Risk Scanner, with CLI install and quick-start instructions."
---

# Try the Tools

---

> The SanityOps governance **specification is fully open source**; the openness of the implementation tools varies by subset. The table below makes this distinction clear at a glance.

## Openness Overview

| Core Subset | Spec License | Tool License / Delivery                               | Audience                                |
| ----------- | ------------ | ----------------------------------------------------- | --------------------------------------- |
| **Inspect** | CC BY-SA 4.0 | **CC BY-SA 4.0** (`sanityops-inspector` skill) + **Apache 2.0** (Inspect CLI) + SaaS / self-hosted | Everyone                                |
| **Risk**    | CC BY-SA 4.0 | **Risk Explicit**: Apache 2.0 (open-source CLI); **Risk Implicit**: closed-source SaaS / self-hosted (code-reviewable) | Explicit: everyone; Implicit: paying enterprise customers (under NDA) |
| **Quality** | CC BY-SA 4.0 | Closed-source SaaS / self-hosted (code-reviewable)    | Paying enterprise customers (under NDA) |

> The specification is always open — anyone can inspect, study, and independently implement the methodology behind all three subsets. Tool openness differs: **Inspect** and **Risk Explicit** tooling is open source; **Risk Implicit** and **Quality** are offered as SaaS for trial, with enterprise customers granted code-review access under a self-hosted deployment.

---

## Inspect — Open-Source Tooling, Free for Everyone

Inspect ships as two open-source entry points that deliver the same inspection capability — Inspect (Prompt / Skill / Tool / Cross / Permission), Risk Explicit, and draft code-contract checks, plus an optional Relevance forward-mapping pass: an inspector skill executed by a host agent, and a CLI for command-line workflows. The CLI's only additional capability is extracting logic-artifact versions per your configuration and synchronizing them with the SanityOps Platform. Neither tool repairs artifacts or runs Risk Implicit or runtime Quality; those capabilities live on the Platform.

### `sanityops-inspector` skill (CC BY-SA 4.0)

A report-only inspection skill applied by your host model. It uses the same inspection capability as the CLI, applying a condensed rule set that is a subset of the full specification, covering Inspect (Prompt / Skill / Tool / Cross / Permission), Risk Explicit, and draft code-contract checks. It never repairs artifacts and does not run Risk Implicit or runtime Quality. After delivering `report.md`, it offers an optional Relevance pass (forward mapping only), which runs only on confirmation. Use the CLI below for a command-line workflow or optional Platform synchronization.

- **GitHub Repository**: [sanityops-inspector](https://github.com/sanityops-org/sanityops-inspector) — CC BY-SA 4.0

**How to use it**: in Claude Code, add the marketplace and install the plugin —
`/plugin marketplace add sanityops-org/sanityops-inspector` then `/plugin install sanityops-inspector@sanityops`.
For any other agent, `git clone` the repository and install the complete `plugins/sanityops-inspector/skills/sanityops-inspector/` folder — including its bundled `components/` directory — as a single skill. Do not install or invoke the components separately. Then point it at your artifacts and use the `inspector` trigger word; extraction and inspection run in one sequential pass and emit `report.md`, after which the optional Relevance pass is offered. A run emits `report.md` and an extraction intermediate (`{input_basename}.ir.md`); the optional Relevance pass writes `impact-report.md` only after you confirm.

### Inspect CLI (Apache 2.0)

The Inspect CLI is fully open source, allowing the community to freely use, audit, modify, and build upon it.

- **GitHub Repository**: [sanityops-cli](https://github.com/sanityops-org/sanityops-cli) — Apache 2.0

- **Use Case**: The same inspection capability as the inspector skill — Inspect (System Prompt / Skill / Tool Schema, their cross-artifact relationships, and Permission), **Risk Explicit**, and draft code-contract checks, plus an optional Relevance forward-mapping pass — suitable for local development or CI/CD integration.

- **Note**: The open-source CLI delivers the same capability as the inspector skill — Inspect (including Permission), Risk Explicit, draft code-contract checks, and the optional Relevance forward-mapping pass — report-only, no remediation. Its only additional capability is extracting logic-artifact versions per your configuration and synchronizing them with the SanityOps Platform. Risk Implicit, Quality evaluation, remediation, and the version-level evidence chain are delivered on the Platform.

#### What One Run Does

`sanityops-cli inspect` runs a staged pipeline. A deterministic lint pass comes first so that obvious code defects cost no model tokens; extraction then turns your configured files into inspectable artifacts; the inspection stages apply the rule subsets in dependency order.

| Stage | What happens | Uses an LLM? |
| --- | --- | --- |
| **QC lint** | The zero-token draft Code Contract check over code snippets embedded in the artifacts (syntax, fence integrity, imports, resource handling, snippet drift) | No |
| **Extraction** | Segments every configured document into Logic Artifacts, recording verbatim evidence, completeness, and each artifact's level (`AC-L` for a Prompt, `OR-L` for a Skill or Tool) | Yes |
| **Platform sync** | Optional. When a Platform API key is configured, the extracted artifacts are uploaded as a new project version | — |
| **Inspection · Stage A** | Single-artifact rules: Prompt (`QD-P`), Skill (`QD-S`), Tool (`QD-T`), and embedded code (`QC`) — only for the artifact types present | Yes |
| **Inspection · Stage B** | Cross-artifact contracts (`QD-PS`, `QD-PT`, `QD-ST`, `QD-SS`, `QD-TT`, `QD-CYC`) | Yes |
| **Inspection · Stage D** | Permission (`QD-PM`) | Yes |
| **Inspection · Stage E** | Risk Explicit (`EX`) | Yes |
| **Inspection · Stage F** | Impact outlook (the Relevance forward-mapping pass): maps the graded P0/P1/P2 Inspect findings from Stages A–E to candidate attack surfaces, impact dimensions, failure modes, and RAG metrics. It emits no structured findings of its own, so it cannot add to defect counts or trip the P0 gate | Yes |

The report keeps the historical stage letters A–G. Stage C (Gate-0 admission) is retired in the current rule package and is reported as *Not Executed*; Stage G is the exit-validation pass (rule-ID existence, definition match, severity/level consistency, duplicates) and loads no new rule asset. Every stage A–G must emit a section, and a missing or unstructured stage is what the `--strict` completeness gate checks.

A run writes a Markdown report to `results/inspect-<run-id>.md` next to the config file it used — by default `.sanityops/results/inspect-<run-id>.md` — plus per-document extraction IR files for audit under `results/ir/<run-id>/` (default `.sanityops/results/ir/<run-id>/`). The report body is assembled from the model's per-stage sections, with per-domain counts and an overall conclusion; definitive QC findings are folded into the summary counts, and the terminal output also lists them. Passing `--config` elsewhere moves the results and logs with it. If the inspection fails mid-run, a best-effort partial report is still saved and the command exits `2`.

Two limits apply before any model work starts: at most **50 configured files per run**, and at most **100 KB per configured source file** (each prompt or tool file, and each skill file discovered in a directory). An over-limit input is rejected as a configuration error — the CLI never truncates an artifact. A second limit applies after extraction: the assembled inspection payload must fit `model.context_window` (default `200000`) after reserves, or the run exits `2` with *Injection Budget Exceeded* before inspection. Raise `context_window` to your model's real input window, or split the config into smaller runs.

### Install

**Requirements**: an LLM API key of your own — extraction and inspection run on your credentials (see Step 2 below). Python ≥ 3.11 is required only for the PyPI and from-source installs; the install scripts ship a standalone binary with no Python requirement.

```bash
# macOS / Linux — install script
curl -fsSL https://downloads.sanityops.org/sanityops-cli/install.sh | bash

# Windows — PowerShell
irm https://downloads.sanityops.org/sanityops-cli/install.ps1 | iex

# Or via PyPI
pip install sanityops-cli

# Or from source
git clone https://github.com/sanityops-org/sanityops-cli.git
cd sanityops-cli
pip install -e .
```

The install scripts verify the downloaded binary against `checksums.txt` before installing. If you would rather read the PowerShell script before running it:

```powershell
irm https://downloads.sanityops.org/sanityops-cli/install.ps1 -OutFile install.ps1
Get-Content .\install.ps1
.\install.ps1
```

Confirm the install with `sanityops-cli --version`.

### Quick Start

**1. Create the configuration**

```bash
sanityops-cli init
```

This writes `.sanityops/inspect_config.yaml` into the current directory, together with a `.sanityops/.gitignore` containing `*`. The config file may hold your LLM API key, and the results directory holds scanned artifact content, so the generated ignore file keeps both out of version control — for that default location only. If you keep the config elsewhere and pass `--config`, its `results/` and `logs/` folders land beside it and are not covered by that ignore file. If a config already exists, `init` asks before backing it up and replacing it.

**2. Point it at your artifacts and model**

Edit the generated file — set the artifact paths and supply the LLM credentials that run the inspection:

```yaml
project:
  id: "00000000-0000-0000-0000-000000000000"   # placeholder; bound automatically on first upload
  name: ""

model:                                          # optional — omit to use LLM_* env vars instead
  provider: anthropic                           # anthropic, openai, or dashscope
  api_key: ""                                   # required here — prefer LLM_API_KEY in CI
  model_id: claude-sonnet-4-20250514
  base_url: ""                                  # optional: override the endpoint for that provider
  context_window: 200000                        # input limit per model request, locally estimated
  enable_thinking: true                         # optional; unset means no thinking override

# Pipeline settings (all optional)
impact_mapping: true                            # Stage F impact outlook; defaults to true
report_language: en
attribution: auto                               # auto | single | collection

prompts:
  - file: prompts/system_prompt.md              # one System Prompt per Agent

tools:
  - file: tools/search_tools.json               # structured schema — parsed directly
  - file: tools/file_ops.py                     # other plaintext — segmented by extraction

skills:
  - file: skills/code_review.md                 # a file ...
  - file: skills/                               # ... or a directory, scanned for SKILL.md files
```

A few things worth knowing when filling this in:

- **Entries are documents, not pre-classified artifacts.** The extraction stage segments each configured file, so one file may yield several artifacts (for example a `.py` file holding a prompt constant and two tool definitions).
- **Prompts.** SanityOps models one System Prompt per Agent, which is the baseline for the single-artifact, cross-artifact, and Permission checks. Configure a single `prompts:` entry.
- **Tools** accept any plaintext format (`.json`, `.yaml`, `.py`, `.ts`, …). Structured `.json`/`.yaml` schema files are parsed directly; other formats are segmented by the extraction stage.
- **Skills** accept either a file or a directory. A directory is scanned recursively for `SKILL.md` files and Markdown files carrying `name` and `description` front matter.
- **`attribution`** controls cross-artifact gating. `single` treats all configured artifacts as one agent set; `collection` maps to pending, so Stage B and Stage E's cross-object checks report *Not Executed* while the rest of Stage E still runs; `auto` lets extraction decide. When `auto` cannot confirm a single agent set, an interactive run asks whether to treat the artifacts as one agent set, and a non-interactive run degrades to collection.
- **`agent.timeout`** and **`agent.token_budget`** apply to both stages, while **`agent.max_loops`** tunes the inspection agent only (extraction keeps its built-in loop cap); **`qc_lint.declared_dependencies`** is an optional list of external modules that lets the QC-1.2 import check run.

To configure credentials through the environment instead of the file, remove the credential keys (`provider`, `api_key`, `model_id`) from the `model:` section and set `LLM_PROVIDER`, `LLM_API_KEY`, `LLM_MODEL_ID`, and `LLM_BASE_URL`. If any credential key is present, all three of `provider`, `api_key`, and `model_id` must be non-empty — blanking `api_key` alone is rejected as a configuration error (exit `2`). A `model:` section holding only `context_window` and/or `enable_thinking` is fine and still uses the `LLM_*` credentials.

**3. Run the inspection**

```bash
sanityops-cli inspect
```

The run prints progress, then the report path. Every run executes the complete inspection flow shared with the inspector skill across all configured artifacts — there is no CLI-only depth parameter to tune; the applicable rule subsets are selected from the artifacts that are present.

| Option | Effect |
| --- | --- |
| `--config <path>`, `-c` | Use a config file elsewhere (default: `.sanityops/inspect_config.yaml` in the current directory). Results and logs land beside that file |
| `--skip-extract` | Skip only the extraction stage, for re-inspection without re-extraction. Prompts and skills are injected verbatim as full-original artifacts; structured `.json`/`.yaml` tool registries expand into per-tool artifacts; other tool files (for example `.py`) are marked *not inspectable* and are not analyzed. The model inspection still runs — an LLM credential is still required — and levels are undetermined, so graded results may differ from a full run. Never uploads |
| `--skip-qc-lint` | Skip the deterministic Code Contract check (and its gate) and run model inspection only |
| `--strict`, `--fail-on-defect` | Exit `1` on a QC gate failure, Inspect P0 defects, or missing/unstructured report stages |
| `--timeout <seconds>` | Per-stage agent timeout (default `1800`) |
| `--token-budget <tokens>` | Cumulative token budget per agent (default `200000`; the extraction stage floors at `200000` and the inspect stage at `300000`) |
| `--verbose`, `-v` | Per-loop progress, tool calls, token usage, and timing |
| `--log` / `--no-log`, `--log-level <level>` | Execution logging (on by default; `DEBUG`, `INFO`, `WARNING`, `ERROR`) |

**4. Read the exit code**

| Code | Meaning |
| --- | --- |
| `0` | The run completed. Defects, if any, are in the report |
| `1` | `--strict` only: QC gate failure, Inspect P0 defects, or missing/unstructured report stages |
| `2` | Configuration or manifest error, an artifact over the size or count limit, extraction failure, missing LLM configuration, injection budget exceeded, inspection-stage failure, or an unparseable inspection summary |

Without `--strict`, a run exits `0` even when defects are found; the QC gate never stops it. CI pipelines should pass `--strict` or gate on the generated report.

Two nuances matter when wiring the gate:

- **The QC gate fails early.** Under `--strict`, a QC gate failure exits `1` straight after the zero-token QC lint — before extraction, upload, and inspection — so no report is written for that case. The Inspect-P0 and stage-completeness failures exit `1` after the report exists.
- **Only Inspect P0 gates.** `--strict` counts the Inspect bucket (`QD-P/S/T`, cross, permission, plus definitive QC P0). A *Risk Explicit* P0 is reported but does not by itself fail the step; gate on the report if explicit risks must block a release.

### Two Ways to Run the CLI

| Mode | What you need | What happens |
| --- | --- | --- |
| **Local only** | An LLM API key in `model.api_key` (or `LLM_*`) | The full inspection capability — Inspect (including Permission), Risk Explicit, draft code-contract checks, and the optional Relevance pass — runs entirely on your machine. No account and no upload required. |
| **As a Platform client** | An LLM API key in `model.api_key` (or `LLM_*`) + a Platform API key in `server.api_key` | Checks still run locally; after extraction, your Logic Artifacts are uploaded to a Platform project as a new version, where the remaining capabilities are delivered. |

Both modes require your own LLM API key — connecting to the Platform only adds artifact synchronization; the model is never run by the Platform. Artifact content is sent only to the LLM provider you configure, and nothing is uploaded to SanityOps unless a Platform API key is set.

To connect the CLI to the Platform, take an API key from **Personal → API Keys** and store it:

```bash
sanityops-cli config server.api_key        # masked prompt
sanityops-cli config --list                # verify
```

`config` writes to the global config (`~/.sanityops/config`) by default; add `--local` to write the project-level `.sanityops/inspect_config.yaml`. Values resolve in this order: environment variable (`SANITYOPS_API_KEY`, `SANITYOPS_BASE_URL`) → project-level config → global config → default. `config --list` shows the values stored in those two files with sensitive ones masked — it is not a view of the effective configuration, and it does not show defaults. A `config` write rewrites the YAML file, so comments in a hand-edited config are not preserved.

Upload happens once per run, after extraction and before model inspection, and only when an API key resolves. Because the key resolves from the environment, the project config, or the global `~/.sanityops/config`, a key stored with `sanityops-cli config server.api_key` (which writes globally by default) turns upload on for every later `inspect` run in every directory — there is no per-run disable flag. The default destination is the SanityOps SaaS endpoint (`https://api.sanityops.org` in the current release); `server.base_url` or `SANITYOPS_BASE_URL` points it elsewhere.

Uploaded content includes your artifact text, and a Skill is sent as `SKILL.md` plus its sibling metadata and any `references/`, `scripts/`, `assets/`, `resources/`, `templates/`, `examples/`, or `tools/` directories — check those for secrets before enabling upload. A project is created automatically on the first upload, and its id and name are written back into the config file used for that run; that write-back re-serializes the YAML and drops your comments, so expect a diff. Later runs push to the same project. Without a Platform API key, the upload step is skipped with a printed notice and the CLI stays fully local. `--skip-extract` never uploads, and an upload failure is logged without stopping the inspection.

### CI/CD Integration

1. **Keep credentials out of the config.** Remove the credential keys (`provider`, `api_key`, `model_id`) from the committed config — a `model:` section with only `context_window`/`enable_thinking` is valid — and supply the LLM settings as pipeline secrets through `LLM_PROVIDER`, `LLM_API_KEY`, `LLM_MODEL_ID`, and `LLM_BASE_URL`.
2. **Decide how the config reaches the runner.** `init` writes `.sanityops/.gitignore` containing `*`, so a config in the default location is deliberately not committed. Either force-add a credential-free config (`git add -f .sanityops/inspect_config.yaml`), or keep it elsewhere in the repository and pass it with `--config`.
3. **Declare attribution in the config.** If the repository holds exactly one Agent, set `attribution: single` so the cross-artifact stages always run. Otherwise a non-interactive run may degrade to `collection` and report those stages as *Not Executed*.
4. **Run with the gate enabled:**

```bash
sanityops-cli inspect --strict
```

5. **Publish the report as a build artifact.** With the default config location the report is `.sanityops/results/inspect-<run-id>.md`; with `--config path/to/config.yaml` it is `path/to/results/inspect-<run-id>.md`. Remember that a QC gate failure under `--strict` stops before any report is written, and that the first upload rewrites the config file — commit a credential-free config only if you can accept that diff on the runner.

With `--strict`, the step fails on a QC gate failure, any Inspect P0 defect, or a missing/unstructured report stage; without it, the step exits `0` and the report must be gated separately. A configuration, extraction, or inspection-stage failure exits `2` regardless of `--strict`.

---

## Risk & Quality — Try the Demo, or Deploy for Your Enterprise

The Risk Scanner's implicit-validation capability and the Quality Evaluator are delivered as SaaS and self-hosted deployments. Their methodology is fully open source; their tool implementation is not currently released as public source code. Risk Explicit is also available in the open-source CLI.

- **Live Demo**: https://demo.sanityops.org/
  - The demo platform is currently in an early access phase. Because core detection features rely on third-party LLM API calls, access is invite-only to keep service quality high and inference cost manageable.
  - **How to request access**: Open the demo and click **Register**. A code is required to complete registration — click **Get Code** on the registration form and the dialog shows the address to write to. Send your request from the email address you register with to `hello@sanityops.org`, describing your use case, and we will send you an invite code.
  - **Usage quota**: The CLI's local mode is unmetered — it runs on your own model credentials. For the hosted platform there is no fixed public per-day limit; quota is confirmed together with your invite code.
- **Enterprise Self-Hosted Deployment**:
  - Full-stack self-hosted deployment (detection engine, database, dashboards) within your enterprise VPC;
  - **Decoupled model layer**: bring your own LLM, including locally hosted models, with no dependency on external APIs;
  - **Code-reviewable access (under NDA)**: contracted enterprise customers may obtain source-code review access under NDA to independently verify how governance logic is implemented — consistent with the transparency principle behind open-sourcing our Framework: **governance tooling should be transparent, not a black box.**
- **Contact Sales**: `hello@sanityops.org`

---

## Why Are Inspect, Risk, and Quality Unified into the SanityOps Platform?

The Inspect ruleset and CLI are open source — you can use them independently for static defect, explicit-risk, and draft code-contract checking, plus Relevance forward mapping. Risk Implicit and Quality can likewise be adopted as standalone capabilities. The methodology behind all three is fully decoupled: **you can use just one, or combine them freely.**

Within the SanityOps Platform, however, we integrate all three into a unified system, for the following reasons:

- **Correlated Root-Cause Analysis**: Defects surfaced by Inspect are mapped against Risk's attack-surface findings and Quality's failure-mode patterns, enabling rapid root-cause localization behind output anomalies or risk incidents;
- **Logical Artifact Version Management**: Every artifact iteration (e.g., `Agent_RAG_v3.2.1 → v3.2.2`) has its defect inspection, risk audit, and quality evaluation results consolidated into a traceable, auditable evidence chain;
- **Analytics Dashboards & Reporting**: Searchable, exportable dashboards and compliance reports support cross-version trend comparisons of governance posture.

> In short: **the open-source tools give you point-in-time detection capability; the Platform gives you correlated root-cause analysis, version traceability, and a continuous governance loop.** Each subset works independently — the Platform's value lies in organizing them into a persistent and auditable governance system, rather than simply bundling features together.

---

## Quick Start

| What do you want to do?                                  | Recommended path                                                                                               |
| -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Run static defect checks and integrate it yourself       | Install the [Inspect CLI](https://github.com/sanityops-org/sanityops-cli)                                      |
| Connect your CLI runs to the Platform                    | Take an API key from **Personal → API Keys**, then `sanityops-cli config server.api_key`                        |
| Experience the full governance loop                      | Request an invite code and try the [live demo](https://demo.sanityops.org/)                                     |
| Deploy independently, with custom models and code review | Contact `hello@sanityops.org` to discuss self-hosted deployment                                                |
| Learn the methodology and implement it yourself          | Read the [open-source Framework specification](https://github.com/sanityops-org/sanityops-framework/tree/main) |
