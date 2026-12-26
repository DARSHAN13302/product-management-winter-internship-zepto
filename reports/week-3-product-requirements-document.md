# Week 3 — Write the PRD

## PRD: Order Assurance Center — Item-level issue reporting

A focused product requirements document for missing, incorrect, damaged or expired items.

## 1. Feature summary

Feature: Order Assurance Center (MVP). From an order’s detail page, a customer can select an affected item, choose a reason, optionally attach photo/video evidence, request a refund or replacement where eligible, submit the report and receive a case reference. A simple status view shows acknowledgement, review state, next update expectation and final outcome.

## 2. Goal and non-goals

| Goal | Out of scope for MVP |
| --- | --- |
| Reduce customer effort for reporting item-level fulfilment defects. | Automated computer-vision decisions or automatic fraud scoring. |
| Capture structured order, item, issue and evidence data in one flow. | Changing warehouse inventory, picker operations or rider routing. |
| Make case ownership and resolution progress visible to customers. | Redesigning the full customer-support platform or all return policies. |
| Support eligible refund/replacement choices with an auditable case record. | Guaranteeing every claim is approved or promising instant refunds. |

## 3. Primary user stories

- As a customer, I want to select the exact item in my delivered order so that I do not need to explain which product is affected.
- As a customer, I want to choose a clear issue reason and add evidence so that the operations team can investigate the issue consistently.
- As a customer, I want to choose an eligible resolution and track the case so that I know what will happen next.
- As a support agent, I want structured issue details linked to the order so that I can review a case without asking for the same information again.

## 4. Functional requirements

| ID | Requirement | Acceptance expectation |
| --- | --- | --- |
| FR-01 | Entry point | Order details shows “Report an item issue” for eligible delivered orders during the configured claim window. |
| FR-02 | Item selection | Customer can select one or more ordered line items; quantity is bounded by purchased quantity. |
| FR-03 | Issue reason | Required reason: missing, wrong item/quantity, damaged/spilled, expired/poor quality or other. |
| FR-04 | Evidence | Optional photo/video attachment; show file type/size limits, upload progress and retry state. |
| FR-05 | Resolution preference | Show refund/replacement only when policy and inventory rules permit; otherwise show the available path. |
| FR-06 | Case creation | On successful submission, create a unique case ID and prevent duplicate submissions for the same request. |
| FR-07 | Status visibility | Show received, under review, action required, resolved or declined, with last-updated time and next step. |
| FR-08 | Escalation | Provide a human-support route for disputed, urgent or stuck cases; pass order and case context securely. |

Policy, claim window, refund eligibility, attachment retention and SLA values require confirmation by Zepto Legal, Operations, Finance and Support before release.

## 5. Three screen sketches (low-fidelity wireframes)

These original wireframes show the proposed information hierarchy and key interactions. They are not screenshots of the current Zepto app and should be validated with design and customer research.

| Screen 1: Select affected item | Screen 2: Choose issue and evidence | Screen 3: Track resolution |
| --- | --- | --- |
| ![Screen 1](../wireframes/screen-1-select-item.svg) | ![Screen 2](../wireframes/screen-2-issue-evidence.svg) | ![Screen 3](../wireframes/screen-3-track-resolution.svg) |

## 6. Interaction and content rules

- Start from the correct order; do not ask the customer to type the order ID or product name manually.
- Use plain-language issue labels and show a short helper sentence for each reason.
- Evidence is optional unless an explicitly approved policy requires it; explain why before making it mandatory.
- Do not show a refund amount or completion date until the policy engine/payment provider confirms the applicable outcome.
- Keep a visible way to reach a human for urgent, repeated or disputed problems.

Wireframes created for this PRD; they are illustrative artefacts, not production screens. Times and statuses shown are placeholders, not service commitments.

## 7. Five edge cases the team must handle

| # | Edge case | Expected behaviour |
| --- | --- | --- |
| 1 | Order is not delivered or is marked delivered incorrectly. | Route to an order-not-received flow; do not classify as a single-item claim. Offer secure delivery verification and human review. |
| 2 | Customer reports more quantity than purchased. | Validate against line-item quantity; show a clear correction without losing entered evidence. |
| 3 | Evidence upload fails or network drops mid-submission. | Preserve the draft locally for the active session; allow retry; do not create duplicate cases on repeated taps. |
| 4 | Item is out of stock or refund method is unavailable. | Explain unavailable resolution and show only policy-permitted alternatives; never imply a replacement is confirmed before inventory reservation. |
| 5 | Duplicate, suspicious or late claim. | Check for an existing case and the configured claim window; show status of the existing case or a policy-based decline with appeal/escalation path. |

## 8. Non-functional and operational requirements

- **Privacy:** encrypt evidence in transit and at rest; use restricted access, retention limits and deletion rules approved by Legal.
- **Reliability:** idempotent submission; resilient uploads; observable case creation and notification failures.
- **Accessibility:** readable contrast, screen-reader labels, large tap targets and clear error messages.
- **Auditability:** immutable event history for case creation, evidence access, decisions, refund and replacement status.
- **Operational ownership:** define queue ownership, working-hour coverage, escalation policy and customer-facing SLA before pilot.

## 9. Open questions / decisions required

- What is the permitted reporting window by category (perishable, non-perishable, electronics, pharmacy)?
- Which claim types can be automatically refunded, and what is the fraud/abuse review threshold?
- What are the accepted file formats, limits, retention period and consent copy for evidence?
- Which team owns each status transition and what SLA can be promised without over-committing?
- How are refunds displayed when bank/payment-provider settlement takes longer than Zepto’s decision?

MVP release gate: do not launch until policy eligibility, case-state ownership, evidence privacy and refund status integration are signed off. Run an internal dogfood test and a limited service-area pilot first.

Problem evidence reference (Zepto Google Play listing/reviews): https://play.google.com/store/apps/details?id=com.zeptoconsumerapp&hl=en_IN
