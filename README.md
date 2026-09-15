# Kang — Kang Open-Source AI System

English | [简体中文](README.zh-CN.md)

I build evidence-driven systems for enterprise AI transformation, agent collaboration, and AI-native product delivery.

## The question behind the work

> How do we turn ambiguous business work into AI systems that are verifiable, governable, recoverable, and actually usable?

The model is rarely the hard part. The hard part is deciding who owns a piece of state, what counts as
proof that a task is finished, what happens when a handoff is interrupted, and which decisions a human
still has to make. Ambiguous work has to become an explicit contract before anyone can trust automation
with it.

Everything below is how I work on that question in pieces: diagnosing the business, defining the
contract, building and coordinating the agents, auditing what came out. Each project is a separate
repository with its own README, its own scope, and its own limitations.

## The system at a glance

```text
Enterprise Problem
        ↓
Enterprise AI Diagnostic
        ↓
Product Architecture
Process Governance
        ↓
Agent Workforce
Agent Collab
Frontend Standard
        ↓
B2B UX Audit
Product Acceptance Audit
        ↓
README / PPT / Reports
```

> This is an ecosystem map, not a strict runtime pipeline. The stages describe where each project sits
> in the work, not a mandatory execution order.

## 1. Enterprise AI Transformation

Understanding how the business actually works before automating any part of it.

| Project | What it does |
| --- | --- |
| [enterprise-ai-diagnostic-skills](https://github.com/KanG-ciyuan/enterprise-ai-diagnostic-skills) | Evidence-gated Skill chain for enterprise AI process diagnosis — from management interviews and workflow mapping to material analysis and shadow pilots. |
| [kang-product-architect](https://github.com/KanG-ciyuan/kang-product-architect) | Defines entry points, roles, permissions, module boundaries, state ownership, handoffs and completion criteria before implementation starts. |
| [kang-enterprise-process-reviewer](https://github.com/KanG-ciyuan/kang-enterprise-process-reviewer) | Reviews responsibility, evidence, handoffs, exceptions, authorization and human decision gates across a business process. |
| [crm-project-review-assistant](https://github.com/KanG-ciyuan/crm-project-review-assistant) | Browser-based review assistant that turns raw CRM project Excel exports into auditable issue lists and operations review reports, parsed entirely client-side. |

## 2. Agent Engineering Infrastructure

The machinery the rest of the work runs on: role coordination, the handoff contract between agents, and
the Skill lifecycle.

| Project | What it does |
| --- | --- |
| [kang-agent-workforce](https://github.com/KanG-ciyuan/kang-agent-workforce) | Orchestration Skill coordinating four specialist product-development Skills with explicit role delegation, handoff contracts and review gates. |
| [kang-agent-collab](https://github.com/KanG-ciyuan/kang-agent-collab) | Lightweight, agent-agnostic handoff protocol for AI coding agents, built on Git and shared project memory. |
| [kang-meta-skill](https://github.com/KanG-ciyuan/kang-meta-skill) | Researches, creates, evaluates and publishes reusable Agent Skills through a governed skill-engineering workflow. |

**Flagship Infrastructure Project:** `kang-agent-collab`. The label describes its position in the
architecture — it owns the state-transfer contract that the rest of the system hands work through — not
its popularity. It is a file-based protocol and a Skill, deliberately not an orchestrator or a service.

## 3. AI Product Delivery & Quality

Standards and independent audits that decide whether something already built is actually deliverable.

| Project | What it does |
| --- | --- |
| [kang-frontend-standard](https://github.com/KanG-ciyuan/kang-frontend-standard) | A general frontend design and delivery standard for AI coding agents. |
| [kang-b2b-ux-auditor](https://github.com/KanG-ciyuan/kang-b2b-ux-auditor) | B2B and SaaS UX audit Skill — task comprehension, role navigation, state feedback and recovery. |
| [kang-product-acceptance-auditor](https://github.com/KanG-ciyuan/kang-product-acceptance-auditor) | Independent product acceptance Skill — verifies tasks, permissions, handoffs, recovery and release blockers from approved real user scenarios. |
| [kang-ppt-skill](https://github.com/KanG-ciyuan/kang-ppt-skill) | Presentation quality standard for AI agents — narrative and visual direction before a PPTX is generated. |
| [kang-github-readme](https://github.com/KanG-ciyuan/kang-github-readme) | Creates, audits and selectively improves repository-specific GitHub READMEs with preview-first, evidence-aware scope control. |

## 4. Earlier Work & Methodology

Earlier experiments and methodologies that helped shape the current system.

| Project | What it does |
| --- | --- |
| [ai-agent-rules](https://github.com/KanG-ciyuan/ai-agent-rules) | Execution discipline for AI agents built around a five-stage confirmation pipeline, aimed at reducing misunderstanding and rework. |
| [workflow-five-steps](https://github.com/KanG-ciyuan/workflow-five-steps) | A five-step methodology for designing AI workflows on platforms such as Coze, n8n and Dify. |
| [renovation-agent](https://github.com/KanG-ciyuan/renovation-agent) | A zero-dependency Node.js demo that turns a free-text renovation-consultation message into a structured sales lead, with optional Coze and Feishu webhook integration. |

## What this page is

This is the account's profile repository. It contains this `README.md`, its Simplified Chinese
counterpart `README.zh-CN.md`, and nothing else — no source code, no build, no test suite, no CI, no
version. The software lives in the 15 project repositories above; follow a link to run, read or audit
any of it.

## Evidence & limitations

- `VERIFIED` — All 15 project links on this page resolve to public repositories. Each was checked
  individually with `gh repo view KanG-ciyuan/<repo> --json name,visibility` and confirmed with
  `gh api repos/KanG-ciyuan/<repo>`.
- `VERIFIED` — All 15 projects listed above are MIT-licensed. This profile repository is not: it has no
  `LICENSE` file, and no license is claimed for it.
- `HISTORICAL` — `ai-agent-rules` and `workflow-five-steps` are the two oldest projects in the account
  (last pushed 2026-06-23 and 2026-06-26, against 2026-09-14 for the current Skills). They are kept as
  part of how the methodology evolved rather than as actively developed products.
- `TO_VERIFY` — The descriptions above summarise what each project states about its own scope.
  Behavioural claims, test results and limitations live in that project's own repository and evidence
  section, and this page does not re-verify them.
- `TO_VERIFY` — `renovation-agent` is a local demo, not a deployment: it has no authentication and no
  test suite, its Coze reply path is wired but has never been demonstrated, and its Feishu webhook push
  has not been observed succeeding.
- This page makes no adoption, usage, popularity or community claim. Projects are listed by the role
  they play in the work, which is an editorial placement and not a measured ranking — including the
  flagship label in section 2.
- No website, contact address or location is published here.

## License

This profile repository has no `LICENSE` file, so no license is claimed for it. Each project listed
above is licensed individually, and all 15 of them are MIT.

---

> I care less about making agents look autonomous, and more about making their work **recoverable, verifiable, and useful**.
