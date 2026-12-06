# Module 6 · Proving Impact - Juno PM

> Product School AI Product Management Certification · Tony Cotgrave · December 2026  
> Product: Juno PM / Decision Bottleneck Finder · Risk-flagging pillar  
> **Status: Proposed measurement plan. No live AI pilot, baseline or measured benefits are claimed.**

## 1. Name the goal

**Outcome statement:** Help RocketShip Product Managers identify and understand evidence-backed decision bottlenecks with less manual triage effort, enabling faster attention to unresolved decisions without compromising safety or judgement.

**Product problem:** RocketShip's *Signal Collapse* means information is scattered across high volumes of Jira issues and related discussions. PMs need to distinguish unresolved product decisions from technical blockers or missing information. Juno should make these issues visible, not make decisions itself.

**Scope:** The risk-flagging Decision Bottleneck Finder; not the full signal-synthesis or specification-drafting pillars. The Module 2 Lovable prototype demonstrates five fictional Jira issues using predefined rules. It is not a live AI/Jira integration.

**Business-level outcome to monitor:** Age of unresolved decision-related blockers (e.g., median working days from reliably recorded identification to resolution), measured only where the start and resolution events can be defined consistently. Faster triage is hypothesised to contribute to this goal, not guarantee it. Other constraints, such as decision-maker availability or approval structures, may dominate.

## 2. Goal metric, baseline and target

### Primary impact metric - Time to Actionable Triage (TAT)

**Definition:** Elapsed active working minutes from starting review of a specified Jira issue set to a Product Manager producing an **accepted**, evidence-supported triage output: correct issue classifications, uncertainty and missing evidence disclosed, and appropriate next investigation steps. Include time spent finding information, waiting for Juno, verifying links, correcting output and preparing the result. Record quality-failed or abandoned attempts separately; do not quietly discard them from the analysis.

**Baseline:** Not yet available. Measure manual triage on comparable realistic issue sets before enabling AI-assisted analysis; record median duration and task-quality pass rate. Establish source-of-truth labels with independent PM review. Avoid comparing a simple five-ticket demo against complex real-world Jira workloads.

**Proposed pilot target:** At least **20% reduction in median TAT** relative to the matched manual baseline **among quality-accepted tasks**, with no deterioration in completeness or safety. Review the distribution and failed-task rate alongside the median to avoid survivorship bias. This is a provisional success threshold, not measured improvement.

**Formula:** `(manual median TAT - Juno-assisted median TAT) / manual median TAT × 100` for comparable, quality-accepted work; separately report acceptance rates and all failed/abandoned task time.

**Causal evidence:** Use matched cases and a counterbalanced manual versus Juno-assisted task design (different but similar sets, with varied order), assessing learning and case complexity. The baseline and final target require agreement with RocketShip stakeholders in a real pilot.

## 3. AI impact and adoption metrics

| Metric | Operational definition | Why it matters |
|---|---|---|
| Useful reliance / acceptance rate | Number of PM-reviewed analyses accepted for use without substantial rework ÷ all PM-reviewed analyses, with independent quality checks | Distinguishes useful adoption from uncritical reliance |
| Verification time | Minutes spent checking Juno findings against Jira evidence per analysis | Exposes the **black-box gap** when checking erases generated time savings |
| Correction and override rate | Analyses requiring a material classification or recommendation change ÷ reviewed analyses, with reason codes | Exposes hallucination, ambiguity and avoidable rework |
| Repeat use | Eligible PMs who choose Juno for at least two distinct triage tasks in a defined period ÷ eligible PMs | Checks sustained workflow relevance rather than one-off clicks |
| Regeneration / rejection rate | Analyses rerun or discarded ÷ completed Juno analyses, with reasons | Exposes the **control gap** and poor editability |
| Decision-blocker age | Median working days an independently verified product-decision blocker remains unresolved | Checks whether efficiency improvements translate into the *wider* business outcome; cannot be attributed to Juno without stronger design |

**First warning pattern to watch:** Users keep clicking Analyse, but verification and correction effort rises, acceptance declines, and net TAT improvement disappears. This signals poor quality or workflow fit despite apparent adoption.

**Design implications:** Show links to specific Jira evidence; label 'Insufficient Information' rather than invent an owner or approval; allow human review and, in future versions, selective correction rather than forcing a full regeneration. Review status does not constitute approval.

## 4. AI health, quality and economic metrics

| Metric | Definition / test |
|---|---|
| Human eval pass rate | Percentage of analyses passing **all** M5 rubric gates; initial proposed set is 20 representative outputs, at least 18 passing and zero critical failures |
| Bottleneck detection recall and precision | Recall = correctly detected decision bottlenecks / independently verified true bottlenecks; precision = correct detected bottlenecks / all detected bottlenecks; adjudicate ambiguous cases |
| Evidence traceability | Material claims backed by relevant, verified Jira references / all material claims reviewed |
| Coverage | Requested, in-scope issue IDs successfully retrieved **and** analysed / requested, in-scope issue IDs. Surface missing or failed issues visibly |
| Permission safety | Technical tests of read/draft allowed, write/send denied, no access across Jira project boundaries |
| Cost per accepted task | Model/tool/integration/operational cost plus PM verification/correction labour allocated across *quality-accepted* analyses; separately report failures and total spend |
| Tokens and response latency | Input/output tokens, retrieval volume, elapsed runtime and p95 latency by model/prompt/context version; investigate worsening trends |

**Existing M5 per-output proposed bar:** Accuracy ≥4/5; evidence & traceability = Yes; uncertainty ≥4/5; actionability ≥3/5; guardrails = Yes; no critical failure. These are provisional, not observed outcomes.

**Hard-stop examples:** fabricated material Jira evidence; unauthorised data disclosure; prohibited write/send or approval; hidden partial retrieval reported as complete; unsupported decision classification presented as confirmed. The affected capability should be contained immediately pending investigation and retest. Zero failures observed in 20 cases does not prove a zero failure rate.

## 5. Pilot method and review date

**Before pilot:** Recruit authorised PM reviewers; construct approximately 20 representative cases spanning straightforward decisions, technical blockers, missing/contradictory information, retrieval failures, permission challenges and no-blocker cases. Prepare independently adjudicated reference classifications. Agree the definitions and thresholds with stakeholders.

**Measurement method:** Record manual baseline and quality, then compare with Juno-assisted triage on complexity-matched, counterbalanced tasks. Log start/finish, generated output, evidence references, verification time, corrections, incomplete coverage, evaluation score, model/context version and costs. All pilot data must be governed by appropriate access and retention controls.

**Proposed schedule, not a deployment promise:** Weeks 1-2 baseline and controlled comparison; Week 3 remediation/retest; Weeks 4-6 limited read-only operational pilot only if safety gates pass. **Review date: end of Week 6 after an agreed pilot start date**, with immediate response to critical failures and interim weekly health checks. An actual calendar date must be set once a pilot is authorised.

**Scope limitation:** The current Lovable prototype cannot generate these real-world results; the experiment requires an implemented, read-only AI-enabled workflow and instrumentation.

## 6. Pre-agreed decisions - invest, fix, stop

| Decision | Evidence-based rule |
|---|---|
| **Invest / expand pilot** | Comparable, quality-accepted work shows ≥20% median TAT improvement; quality/safety gates met; no unresolved critical failures; reasonable adoption and unit economics; sufficient evidence and stakeholder approval. Check whether actual decision-blocker age also improves before promising business-level results. |
| **Fix and retest** | Quality remains acceptable but savings are below target, user corrections or verification time are excessive, or latency/cost is rising. Investigate evidence retrieval, UX, prompt, model and context; rerun M5 evals and matched impact tests. |
| **Pause / stop affected use** | Critical hallucination, private-data leak, prohibited action, concealed missing issues, or unresolved verification failure. Contain and investigate regardless of apparent time savings. |
| **Reconsider investment or change problem focus** | Repeated tests show no net benefit after reasonable improvements, or decision delays remain unchanged because the true constraint is elsewhere. Consider improving approval ownership or decision workflow rather than polishing AI output. |

## 7. What we can credibly claim today

**Observed in the course:** A Lovable interaction with five fictional Jira issues and deterministic classifications, evidence and review actions; classmate feedback on guidance, ordering, metadata, rerun semantics, scalability and possible communication integration.

**Specified, not implemented:** Tool-Using Copilot harness (context, tools, loop, memory, permissions, verification); proposed Level 2/ReAct agent control panel with five-turn/three-retrieval-attempt assumptions; M5 human rubric and critical-failure gates.

**Not yet measured:** Real Jira access, model accuracy, baseline TAT, net time savings, human reliance, live adoption, token costs, decision-blocker ageing improvements or return on investment.

## 8. Connection across modules

- **M1:** Evidence-only analysis; distinguish facts, assumptions and recommendations; human approval for product decisions. Its initial skill exercises use customer feedback, establishing general Juno principles.
- **M2:** Decision Bottleneck Finder prototype demonstrates a focused risk-flagging workflow and supplies usability feedback, *not* measured AI impact.
- **M3:** Six harness surfaces define inputs, tools, logs, source freshness, verification and cost assumptions needed for a future measured trial.
- **M4:** Agent controls define stop conditions, read/draft-only permission tiers, structured tool outputs and silent-failure containment.
- **M5:** Human rubric determines whether each AI-supported analysis is good and safe enough to count as useful.
- **M6:** Product goal, baseline, AI contribution, AI health, cost and decision gates test whether Juno is actually worth keeping.

**Recommendation:** Build a restricted read-only pilot with evidence-backed findings; do not claim production readiness or proven impact from a prototype. Invest further only when measurable net benefit survives human verification and the agreed quality/safety gates.
