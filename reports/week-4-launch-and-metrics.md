# Week 4 — Plan Launch and Metrics

## Launch plan: Order Assurance Center

North Star metric, supporting metrics, A/B test design and a three-month roadmap.

## 1. North Star metric

**North Star: Share of submitted item-issue cases resolved within 24 hours.** Numerator: eligible item-issue cases that reach a final customer-visible outcome within 24 hours of submission. Denominator: all eligible item-issue cases submitted in the measurement cohort. Exclude only documented system-test and duplicate cases; report all other exclusions transparently.

Why this metric: the feature exists to turn an item-level complaint into a clear, timely outcome. Tracking only report volume would reward more complaints; tracking only refund speed could encourage premature decisions. Resolution-within-24-hours combines speed with closure, while quality guardrails ensure the outcome is fair.

## 2. Four supporting metrics

| Metric | Definition / why it matters |
| --- | --- |
| Issue report completion rate | Submitted issue reports ÷ starts of the report flow. Measures whether customers can complete the form without friction. |
| Time to first meaningful response | Median time from submission to a human or meaningful case-state update. Indicates whether customers are left waiting without information. |
| Repeat-contact rate | Share of cases that generate another support contact for the same issue within 7 days. Lower rates indicate clearer communication and fewer unresolved questions. |
| Post-resolution CSAT | Average customer rating after the case is resolved, reported with response rate. Checks whether speed is translating into a satisfactory outcome. |

### Guardrail metrics

- Wrongful-decline / reopened-case rate: watch for fast but incorrect decisions.
- Refund/replacement cost per resolved case: understand unit-economics impact without delaying valid claims.
- Evidence upload failure rate and case-creation error rate: detect technical friction.
- Agent workload per 100 cases: ensure the feature does not simply shift unmanageable work to support.

Targets must be set after a baseline read from internal case, support and payment data. The 24-hour North Star is a proposed goal, not an existing Zepto service commitment.

## 3. A/B test plan

| Element | Plan |
| --- | --- |
| Hypothesis | A structured item-level issue flow with evidence and a case status view will improve 24-hour resolution and reduce repeat customer effort versus the current help journey. |
| Control (A) | Existing order-help flow and current support handoff. |
| Treatment (B) | Order Assurance Center: item selection, guided issue reason, optional evidence, eligible refund/replacement request, case ID and status timeline. |
| Audience | Customers in one pilot service area (start with a selected Bengaluru catchment) who receive an eligible order and start an item-issue report. Exclude employee/test accounts. |
| Randomisation | Randomise at customer/account level to avoid the same customer switching experiences across repeat orders; stratify by issue category and order value. |
| Duration | Run for 14 days minimum and until the pre-calculated sample size is reached; extend only if traffic is insufficient and no safety guardrail is breached. |
| Primary outcome | Relative improvement in the share of cases resolved within 24 hours. |
| Success threshold | At least a 10% relative improvement over control, with a 95% confidence interval excluding zero, while all predefined guardrails remain within approved limits. |
| Stop / rollback | Stop for a material rise in wrongful declines, duplicate refunds, evidence/privacy incidents, payment errors or support backlog. |

### Measurement and analysis notes

- Pre-register the metric definitions, exclusions, randomisation unit and decision rule before launch.
- Use historical case volume and baseline resolution rate to calculate sample size and power; do not select a sample size by guesswork.
- Compare results by issue category, order value and new/returning customers, but treat subgroup findings as exploratory unless powered.
- Track both decision time and payment settlement time; customer-visible resolution and bank settlement are different events.

Decision rule: ship to a wider rollout only when the primary metric improves, the confidence interval supports a positive effect, guardrails are acceptable and Support/Operations can meet the case workload.

A/B test is a proposed design. Product analytics, privacy review, operations and finance should approve the cohort, sample size and guardrail thresholds before execution.

## 4. Three-month roadmap (six items)

| Timing | Roadmap item | Deliverable / exit condition |
| --- | --- | --- |
| Month 1 · Item 1 | Baseline and discovery | Instrument current issue volume, resolution time, repeat contacts and refund outcomes; interview customers and frontline agents. |
| Month 1 · Item 2 | Policy and service blueprint | Agree claim windows, eligibility rules, owner teams, SLA states, evidence retention and escalation paths. |
| Month 2 · Item 3 | Design and build MVP | Implement item selector, reason taxonomy, evidence upload, idempotent case creation and case ID. |
| Month 2 · Item 4 | Integrations and quality assurance | Connect case management and refund/replacement APIs; test permissions, edge cases, accessibility, failures and audit logs. |
| Month 3 · Item 5 | Controlled pilot and A/B test | Launch in a limited Bengaluru catchment; monitor metrics daily; use staffed escalation and rollback controls. |
| Month 3 · Item 6 | Evaluate and scale / iterate | Read experiment results, fix top failure modes, confirm operational capacity and expand service areas only after sign-off. |

## 5. Risks and mitigations

| Risk | Mitigation |
| --- | --- |
| False or inconsistent claim decisions | Policy rules, human review for disputed cases, audit trail and reopened-case monitoring. |
| Evidence misuse or privacy exposure | Minimise collection, obtain clear consent, encrypt files, restrict staff access and enforce retention/deletion. |
| Refund integration delay | Separate “case decision” from “payment settlement”; show accurate status and do not promise a bank credit date without provider confirmation. |
| Support backlog grows after launch | Pilot with staffing plan, clear queue ownership, prioritisation rules and a pause/rollback threshold. |

## Launch recommendation

Launch the MVP as a controlled pilot, not a nationwide release. First prove that customers can submit a correct item-level case and that operations can resolve it consistently. Expand only after the North Star metric improves without worsening fairness, privacy, support capacity or refund accuracy.

Underlying opportunity evidence: https://play.google.com/store/apps/details?id=com.zeptoconsumerapp&hl=en_IN

Roadmap is a proposed sequencing plan, not a statement of Zepto’s actual internal plans, resourcing or delivery dates.
