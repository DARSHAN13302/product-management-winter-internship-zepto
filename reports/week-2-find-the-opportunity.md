# Week 2 — Find the Opportunity

## From fulfilment complaints to an Order Assurance Center

Problem statement, competitor evidence, six feature opportunities and RICE prioritisation.

## 1. Selected complaint theme

Selected theme: product and fulfilment accuracy/quality. In the 20-review sample, 9 reviews (45%) were assigned this as their primary issue. Customers described missing items, incomplete quantities, damaged or defective products, poor freshness and weak evidence handling. The sample is small and self-selected; 45% is a share of this reviewed sample, not an estimate of all Zepto orders or customers.

## 2. Problem statement

When a Zepto customer receives an order with a missing, incorrect, damaged or expired item, they need a quick, item-specific way to report the problem, attach evidence and see what happens next. Today, the customer may have to search for help, explain the issue repeatedly and wait without a clear status or resolution expectation. This creates avoidable effort, distrust and repeat support contacts.

### Who is affected, and how often?

- **Affected users:** customers with a discrepancy in a delivered order, especially multi-item baskets and urgent purchases.
- **Observed frequency:** 9 of 20 reviewed entries (45%) had a product/fulfilment issue as the primary complaint; further reviews mentioned missing/damaged items as secondary issues.
- **Likely moments:** after delivery, while unpacking the order, or when an urgent item is needed but is missing/unusable.

### Why it matters

A failed item-level experience can erase the value of fast delivery. The business must handle the original fulfilment defect and the recovery experience together: correct evidence, clear ownership, fair refund/replacement decisions and fewer repeated contacts. The opportunity is a service-recovery feature, not a claim that the app can prevent every warehouse or rider error.

### Working hypothesis

A single “Report an item issue” action on the order details page—followed by guided reason selection, optional evidence, a clear resolution choice and a trackable case timeline—will reduce customer effort and increase the share of reported issues resolved within 24 hours.

Frequency statement is based only on the 20-review convenience sample documented in Week 1. Validate with internal order-level issue and contact data before estimating population incidence.

## 3. Competitor comparison: how the public experience is positioned

The comparison uses official Google Play listing content and its screenshot galleries, not signed-in in-app account sessions. Store-gallery visuals show public marketing/product positioning and should not be mistaken for a test of every in-app support screen.

| Competitor | Publicly documented handling | Strength / gap relative to the opportunity |
| --- | --- | --- |
| Blinkit | Its Google Play description advertises live order tracking from payment confirmation to delivery and says users can tap and chat with customer-support executives. | Strength: explicit in-app chat plus tracking. Opportunity for Zepto: make item-level evidence, status and resolution outcome more structured rather than relying only on conversation. |
| Swiggy Instamart | Its Google Play listing documents a broad assortment and several payment methods. In visible public review responses, the developer asks customers to email the order ID and issue details for investigation. | Strength: established order-level support response path. Opportunity for Zepto: keep issue reporting inside the order context, show a case ID/timeline, and avoid making customers repeat order details. |

### Official screenshot references

- [Blinkit on Google Play — open the listing and screenshot gallery](https://play.google.com/store/apps/details?id=com.grofers.customerapp)
- [Swiggy Instamart on Google Play — open the listing and screenshot gallery](https://play.google.com/store/apps/details?id=in.swiggy.android.instamart)

### Competitive takeaway

Public evidence suggests competitors position customer assistance as part of the order journey: Blinkit explicitly promotes in-app chat and tracking, while Instamart’s visible responses request the order ID and route cases to email. A Zepto opportunity is to make the first report structured and self-serve, while preserving a clear human-escalation path for disputed or higher-risk cases. The proposed design should be benchmarked against current app versions and real test orders before launch.

Blinkit Google Play listing (features and review responses): https://play.google.com/store/apps/details?id=com.grofers.customerapp

Instamart Google Play listing (features and developer responses): https://play.google.com/store/apps/details?id=in.swiggy.android.instamart

## 4. Six feature ideas and RICE prioritisation

RICE = Reach × Impact × Confidence ÷ Effort. Reach is an estimated number of potentially exposed users per quarter for a planning exercise; Impact uses a 0.5–3 relative scale; Confidence is a decimal; Effort is person-weeks. These are explicit assumptions for ranking only, not Zepto internal analytics or a delivery commitment.

| # | Feature idea | Reach / qtr | Impact | Conf. | Effort (pw) | RICE | Priority |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| 1 | Item-level issue reporting with guided reason + optional photo/video | 3,500 | 3.0 | 0.80 | 3 | 2,800 | P1 |
| 2 | Case status timeline with next-update expectation | 4,000 | 2.0 | 0.85 | 3 | 2,267 | P2 |
| 3 | Self-serve refund or replacement choice for eligible items | 3,000 | 3.0 | 0.70 | 5 | 1,260 | P3 |
| 4 | Human-support escalation for disputed / urgent cases | 2,000 | 2.5 | 0.80 | 4 | 1,000 | P4 |
| 5 | Packing verification through item scan / weight anomaly checks | 2,500 | 3.0 | 0.65 | 8 | 609 | P5 |
| 6 | Delivery handoff proof using order-linked OTP / recipient confirmation | 1,500 | 2.0 | 0.70 | 4 | 525 | P6 |

## 5. Recommended first release

Prioritise the item-level issue report as the first feature. It directly maps to the largest primary complaint theme in the review sample, has a bounded front-end and workflow scope, and creates clean structured data for later automation. Pair it with a minimal status timeline in the same release if the case-management service already exposes reliable states; otherwise ship the report intake first and add the timeline in the next iteration.

### Initial success checks

- Customers can open the correct order and select the exact item without re-entering order details.
- The form accepts an issue category and optional evidence, then returns a unique case reference.
- Every submitted case has an owner, next update expectation and auditable resolution outcome.

Zepto product and review evidence: https://play.google.com/store/apps/details?id=com.zeptoconsumerapp&hl=en_IN

The RICE score supports relative prioritisation. Recalculate Reach and Effort with product analytics, service operations and engineering estimates before roadmap approval.
