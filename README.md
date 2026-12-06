# Juno PM - Decision Bottleneck Finder

> An evidence-first AI Associate Product Manager concept to help RocketShip Product Managers identify delivery decision bottlenecks faster while keeping decisions and approvals with humans.

**Tony Cotgrave · Product School AI Product Management Certification · December 2026**

## The problem

RocketShip is a fictional fast-growing B2B SaaS company experiencing **Signal Collapse**: customer requests, Jira issues, dependencies and escalations outstrip the time PMs have to identify where product decisions are blocking delivery. Juno PM is the broad AI Associate PM concept, covering signal synthesis, specification drafting and risk flagging. This project prototypes **one capability** within risk flagging: the **Decision Bottleneck Finder**.

## What has actually been built

**[Try the interactive Lovable prototype](https://juno-evidence-review.lovable.app)** - a dashboard using **five fictional Jira issues and predefined analysis rules**. It illustrates decision/technical/insufficient-information classification, supporting evidence, suggested next steps, a working reviewed-state interaction and a blocked roadmap-approval action. It **does not** connect to Jira or run a live autonomous AI agent.

A peer review identified improvements to the start interaction, 'Analyse again' guidance, evidence metadata, issue ordering, scalability and fit with existing communication tools. No productivity or business results have yet been measured.

## Design principles

- Evidence and source traceability before conclusions; no fabricated metrics, owners, approvals or impact.
- Distinguish confirmed evidence from interpretation and missing information.
- Product Managers retain decision-making accountability and review AI-generated recommendations.
- Proposed AI permissions: **read/draft allowed; write/send blocked** and technically enforced.
- Make partial retrievals visible: never present 15/20 analysed issues as complete.
- Assess **net value**, including human verification and correction time, rather than output volume alone.

## Module artifacts

| Module | Artifact | Contribution |
|---|---|---|
| M1 · Prompting | [Skill file](01-prompting/skill-file.md) | Juno's general feedback-analysis role, evidence discipline and human authority boundaries |
| M2 · Prototyping | [Prototype & debrief](02-prototype/prototype.md) | Focused risk-flagging workflow, working demonstration and peer findings |
| M3 · Harness / AI PRD | [AI PRD](03-harness-prd/prd.md) | Proposed context, tools, loop, memory, permissions and verification |
| M4 · Agentic workflows | [Agent control panel](04-agentic-workflows/agent-control-panel.md) | Proposed Level 2/ReAct design, stop conditions, structured tool output and human checkpoints |
| M5 · Evals & guardrails | [Human evaluation rubric](05-evals/human-rubric.md) | Accuracy, evidence, uncertainty, actionability, safety gates and reviewer calibration |
| M6 · Proving impact | [Impact metrics plan](06-impact/metrics-plan.md) | Goal, manual baseline, AI impact and health measures, pilot design and invest/fix/stop rules |
| Final | [Presentation](https://tonycotgrave.github.io/juno-pm/final-presentation.html) | Integrated narrative across the six modules |

## Impact hypothesis and evidence status

**Hypothesis:** Juno could reduce the time required for a Product Manager to produce an accurate, actionable triage of decision bottlenecks. The proposed primary measure is **median Time to Actionable Triage**, including evidence checking and correction. A **20% improvement** is an illustrative pilot target, **not** an observed result. A separate measure of how long decisions remain unresolved checks whether faster triage improves the larger business outcome.

**Current status:** UX prototype and design specifications completed; the AI-enabled implementation, technical safety testing, operational measurements, time-saving claims and financial return remain **unvalidated**.

**Recommended next step:** Controlled, read-only pilot with independently reviewed Jira scenarios, a manual baseline, M5 evaluation gates and explicit no-go conditions for invented evidence, restricted-data exposure, unauthorised actions or concealed missing issues.

## Submission

Repository: https://github.com/tonycotgrave/juno-pm  
Presentation: [final-presentation.html](final-presentation.html) (open the HTML or publish via GitHub Pages).

This is an individual final project for Product School's **AI Product Management Certification**.
