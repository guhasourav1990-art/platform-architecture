# Project roadmap

Planned repositories that apply the decisions in this repo to AI-assisted infrastructure and AI infrastructure. Everything here is **🎯 planned**; nothing is built yet. The status column changes to ✅ only when the repo exists with passing checks.

Ground rules for every project: built from scratch, runs locally first (kind, Ollama, mocked cloud), no secrets in code, no employer material, and a README that says what the project does **not** do.

## Order of work

| # | Repo | Question it answers | First milestone (about 1 week) | Builds on | State |
|---|---|---|---|---|---|
| 1 | `agent-context-pack` | What fixed brief should an AI agent get in every repo? | `AGENTS.md`, rules, architecture and tasks templates; applied to the four existing repos | All repos | 🎯 |
| 2 | `ai-orchestrator` | Can plain language become reviewed Terraform from a curated module library? | CLI that maps a request to modules in `terraform-modules`, runs checks, opens a pull request; refuses when no module fits | [Module-grounded generation](../03-multi-account-ai-platform-aws/layers/08-ai-orchestrator/adr/0002-module-grounded-generation-and-missing-module-escalation.md) | 🎯 |
| 3 | `llm-serving-on-k8s` | What does it take to serve a small model on Kubernetes, and what does a token cost? | vLLM (or Ollama) on kind with Helm; measure time to first token and tokens per second; write the cost model | [System design 03: LLM inference gateway](../system-design/README.md) | 🎯 |
| 4 | `ai-incident-copilot` | Can a model rank root-cause hypotheses from logs, metrics and traces? | RAG over sample logs; output ranked hypotheses with the evidence it used | [Symptom-based alerting](../03-multi-account-ai-platform-aws/layers/03-observability/adr/0003-symptom-based-alerting-and-paging.md) | 🎯 |
| 5 | `plan-risk-reviewer` | Can a model summarise the risk of a Terraform plan for a human reviewer? | Read plan JSON plus scanner output; produce a short risk summary on a pull request | [Gated apply pipeline](../03-multi-account-ai-platform-aws/layers/01-iac/adr/0003-gated-apply-pipeline.md) | 🎯 |
| 6 | `mcp-code-mode-gateway` | How do you give an agent many tools without burning its context? | Two-tool gateway (search, execute) over a sandbox; compare token use against loading every tool schema | [AI works only through the pull request path](../03-multi-account-ai-platform-aws/layers/08-ai-orchestrator/adr/0001-ai-operates-only-through-the-pull-request-path.md) | 🎯 |
| 7 | `kserve-gpu-autoscaling-lab` | How should model serving scale on shared GPUs, including to zero? | KServe plus KEDA on kind with a CPU stand-in; document the GPU changes | [Namespace per pull request](../03-multi-account-ai-platform-aws/layers/07-ephemeral-environments/adr/0001-namespace-per-pr-with-ttl.md) | 🎯 |
| 8 | `cost-advisor` | Can a model turn cost data into ranked savings ideas a human can verify? | Read sample cost exports; output recommendations with the numbers behind each | [Measure idle capacity, then consolidate](../03-multi-account-ai-platform-aws/layers/05-finops/adr/0002-measure-then-consolidate-capacity.md) | 🎯 |
| 9 | `finding-explainer` | Can a model explain scanner findings and propose a fix as a pull request? | Take checkov output, explain each finding, propose a minimal patch | [Security as code](../03-multi-account-ai-platform-aws/layers/04-security/adr/0003-security-as-code-prevent-check-detect.md) | 🎯 |
| 10 | `selfheal-controller` | What may an agent change in a cluster without a human? | Controller that proposes remediation for one failure type; a human approves every action | [AI works only through the pull request path](../03-multi-account-ai-platform-aws/layers/08-ai-orchestrator/adr/0001-ai-operates-only-through-the-pull-request-path.md) | 🎯 |
| 11 | `build-your-own-x-go` | Do I understand containers and Git well enough to rebuild a small version? | A minimal container runtime in Go (namespaces, cgroups) | n/a (Go practice) | 🎯 |

## Why this order

1. **Context pack first:** it is small, applies to every repo and shows how the work is meant to be run with AI.
2. **ai-orchestrator next:** it ties the module library to the AI story and is the flagship.
3. **Serving and observability projects follow:** they fill the AI-infrastructure gap with measurements, not claims.
4. **Review, cost and security helpers** reuse the same pull-request path.
5. **Self-healing last:** it carries the most risk, so it comes after the guardrails exist.

## What "done" means for a project

README with problem, diagram, run-in-ten-minutes steps and limits; tests; CI; one decision record for the main trade-off; honest status table.
