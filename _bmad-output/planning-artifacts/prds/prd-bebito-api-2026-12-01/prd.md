---
title: Product Requirements Document - Bébito
status: draft
created: 2026-12-01
updated: 2026-12-03
---

# Product Requirements Document: Bébito

_Draft in discovery. Requirements and readiness criteria are being developed from the product brief, addendum, and owner input._

## First-release boundaries

The first release serves Tunisia, uses Tunisian dinars (TND), accepts cash on delivery, and requires English for the customer storefront and customer emails.

Bébito's launch goal is a smooth, secure shopping experience for real customers, supported by one administrator. The customer storefront, administrator dashboard, and shared API are in scope. Launch is gated by readiness evidence rather than a fixed date. Beyond catalog, coupons, orders, notifications, contact messages, and analytics, no additional administrator features are required for launch.

## Customer journey: Mariem

Mariem sees a Bébito advertisement on Instagram and selects “Buy now,” arriving at the storefront as a guest. She can create an account, browse products and packs in the shop, and filter them by category or size. On the Winning Deals page she discovers discounted products and packs and can filter those offers by size. The size filter offers 0–3 months, 3–6 months, 6–12 months, and 12–24 months.

She adds the product and pack variants she wants to her cart. At checkout, her information is prefilled if she is signed in. She sees the prices and total breakdown and can apply a coupon; when the coupon is valid, she sees the revised price and breakdown before placing her order.

If an item becomes unavailable, checkout highlights it and blocks order placement until Mariem removes it. A message beneath the coupon field tells her whether the coupon is valid. If it is invalid, no discount is applied and the order total stays the same.

After the order is created, Mariem receives an email. She receives further emails when the administrator confirms the order and when it is out for delivery. If she is a registered customer, she is also notified by email when a new collection is published.

As a guest, Mariem tracks her order through these email notifications. If she needs an update, she can contact Bébito through the contact form or social media and provide the order ID shown in the emails; the team responds to her.

If Mariem has a question, such as which size to buy, she can send a message from the Contact Us page. The administrator can respond by email or telephone.

## Administrator and delivery journey

When Mariem places her order, the administrator receives an in-app push notification and a WhatsApp message at the configured phone number. A customer signup triggers an administrator push notification only. The dashboard lists the newest orders and their statuses. The administrator checks the order and selects **Confirm**, which calls the delivery company's service to create the delivery order. When creation succeeds, the order becomes **confirmed** and Mariem receives her confirmation email. The administrator can download the manifest from the delivery company's app and manually mark the prepared order **ready for pickup**. If creation fails, the administrator sees a clear error and the order remains **new**; selecting **Confirm** again retries the carrier call.

Before pickup, if an order needs modification, the administrator is responsible for calling and informing the customer. The administrator can change the address and phone number, apply a coupon that replaces any existing coupon, remove products or packs, and add products. If the order already exists with the delivery company, its carrier order is deleted and recreated with the edited details; the local and remote orders are linked through a unique barcode. If deletion fails, the order returns to its original version. Mariem receives an email with the revised items and variants, shipping information, and total breakdown after successful synchronization.

If carrier deletion succeeds but recreation fails during an edit, the order moves to **sync failed**, the administrator sees a clear synchronization error, and the customer is not notified at that point. The order's stock remains reserved, and the dashboard makes these orders easy to find. The administrator can restore the order to **new**, then confirm it again; the customer receives an email when reconfirmation succeeds. Alternatively, the administrator can permanently cancel it, releasing its stock and sending the normal cancellation email. A successful edit synchronization sends the customer the revised-order email.

A scheduled process runs every three hours to update delivery status through **picked up**, **ready for delivery**, **delivery in progress**, **delivered**, or **returned**, as reported by the carrier. When synchronization changes an order to **delivery in progress**, the customer receives the out-for-delivery email.

The owner accepts the risk that the local status may lag a carrier pickup between scheduled checks; no additional real-time pickup check is specified at this stage.

The administrator can cancel an order while it is **new**, **confirmed**, or **ready for pickup**. Once it is **picked up** or has progressed beyond pickup, the administrator cannot cancel it from Bébito. If a carrier order exists, Bébito calls the delivery company's delete API; cancellation is blocked if the call fails, and the administrator must retry successfully. When cancellation succeeds, the customer receives a cancellation email and the ordered variant quantities become available again, accounting for the component variants of packs.

_Discovery note: The owner removed the brief's administrator new-order email and confirmed both push and WhatsApp for new orders. Carrier status mapping remains open._

## Catalog launch scope

All currently implemented catalog capabilities are included in the launch scope. The administrator baseline includes creating, viewing, updating, and deleting products, collections, categories, and coupons. The existing implementation and the brief's technical inventory are the starting point for defining the remaining capabilities; inclusion does not itself establish launch readiness. Catalog functionality, availability, stock integrity, and customer-facing discovery must be verified before launch.

## Deferred to second release

Development of delivery, returns, and sizing policies is deferred to the second release at the owner's direction, superseding the brief's open decision for the PRD. Whether existing customer-facing information is accurate and what disclosures are required at launch still require owner review.

## Performance readiness

APIs should avoid unnecessary database queries and repeated work, particularly in catalog and checkout flows. As the last readiness step before the launch decision, establish a production-like performance baseline, agree measurable response-time and other acceptance limits, and test against the brief's planning targets of 2,000 concurrent shoppers and 200 orders per hour. Specific thresholds and test duration remain to be agreed after measurement.

## Availability and outage response

When the storefront is unavailable, customers should see: “Hello, we will get back soon.” The administrator must be notified by email and push notification within two minutes of the storefront or checkout becoming unavailable. The owner is responsible for responding to these alerts and for the final launch decision. Delivery of the customer message and administrator alerts, including the two-minute target, must be tested before launch; detection criteria and recovery procedures remain to be defined.

## Analytics discovery

At launch, the admin dashboard must show visits, average active time per visit, successfully placed orders, and cart-start events, including those not followed by checkout. Reporting periods are **this month**, **last month**, **this year**, **last year**, and a **custom date range**. Every successfully placed order counts, including one later cancelled. Use sessions to distinguish visits: every visit increments the visit count, including repeat visits by the same person. The cart counter increments whenever a cart changes from empty to one item; adding further items to a non-empty cart does not increment it. If the cart is emptied and an item is added again, the counter increments again, even during the same visit. This is an event count, not a distinct-visitor count. Measurement validation remains to be agreed.

Active time continues for 0–29 seconds without interaction and pauses at 30 seconds of inactivity. It resumes when the visitor interacts again. It pauses immediately when the browser tab is hidden or the browser is closed. The dashboard reports the average active time per visit for the selected period.

Returning after 30 minutes of inactivity starts a new visit and increments the visit count. This visit boundary is separate from the 30-second active-time pause.

The implementation team will evaluate analytics options against these dashboard requirements and select an approach that can be validated before launch.

Meta and SMS campaign-source attribution and reporting of orders by campaign are deferred to the second release to support an earlier launch. This supersedes the brief's day-one attribution scope.

## Functional requirements

The journeys and measurement definitions above provide the detailed behavior for these stable requirements. Existing implementation is not evidence of readiness.

### Shopping and accounts

- **FR-1:** Customers can register, sign in and out, edit their profile, and view their order history.
- **FR-2:** Guests and signed-in customers can discover products and packs through the homepage, shop, and Winning Deals; search and filter as described in Mariem's journey.
- **FR-3:** Customers can add available product and pack variants to a cart and see the order's price and total breakdown at checkout. Signed-in customer details are prefilled.
- **FR-4:** Customers can apply a coupon and see its validity and resulting breakdown. Invalid coupons leave the total unchanged.
- **FR-5:** Unavailable items are highlighted at checkout and block order placement until removed. Accepted orders must not exceed available product or pack-component stock, including concurrent purchases.
- **FR-6:** A checkout retry after a delayed response or connection loss must not unintentionally create a duplicate order.
- **FR-7:** Customers can place a cash-on-delivery order and contact the store. Guest order updates are provided through email or customer-initiated contact using the emailed order ID.

### Administration and fulfillment

- **FR-8:** The administrator can securely authenticate and manage all currently implemented catalog capabilities and coupons. Packs contain at least two products and their available stock depends on component stock.
- **FR-9:** The dashboard displays recent orders and their statuses, contact messages, and orders requiring attention after synchronization failure.
- **FR-10:** The administrator can confirm and prepare orders; confirmation creates the carrier order. The administrator can obtain its manifest from the carrier app. Carrier creation failure leaves the order new and permits retry as described above.
- **FR-11:** Before pickup the administrator can change the address and phone, replace a coupon, remove products or packs, and add products. Where a carrier order exists, it is deleted and recreated; failed deletion restores the original order, and recreation failure and recovery follow the administrator journey above.
- **FR-12:** The administrator can cancel new, confirmed, ready-for-pickup, and sync-failed orders subject to the carrier deletion and stock rules above. Cancellation is unavailable after pickup.
- **FR-13:** The system updates carrier delivery statuses every three hours and links local and carrier orders by unique barcode.

### Notifications and analytics

- **FR-14:** Customers receive emails for account creation, order placement, confirmation, delivery in progress, cancellation, and successful order changes, subject to the sync-failure exception above. Registered customers receive a new-collection email when a collection is published. Recipient permissions must be reviewed before launch. Relevant order emails contain the order ID.
- **FR-15:** A new order triggers administrator push and WhatsApp notifications; signup triggers administrator push only. New-order administrator email is excluded.
- **FR-16:** The dashboard reports the four measures, definitions, and date ranges described in Analytics discovery.
- **FR-17:** Storefront or checkout outages trigger administrator email and push alerts within two minutes; the storefront provides the specified outage message.

## Cross-cutting requirements and readiness gates

- **Security:** Verify customer and administrator access controls, account isolation, and protection of customer and order data across all three surfaces. Required administrative functions must use real data; mock-backed behavior is not accepted as evidence of readiness.
- **Order integrity:** Demonstrate no duplicate orders on retry and no overselling in concurrent product and pack checkout. Verify cancellation, stock release, retained stock during sync failure, restoration, and carrier retry/replacement scenarios.
- **Integration and operations:** Exercise carrier creation, deletion, replacement, status synchronization and failure recovery, and the administrator's manifest access in the carrier app; verify each launch notification channel and the two-minute outage alert in a production-like configuration. Define the carrier status mapping and operational response for failures.
- **Customer experience:** Verify guest and signed-in shopping, filters, coupon and unavailable-item feedback, order emails, contact flow, and all in-scope catalog capabilities end to end. Review accuracy of customer-facing information and applicable launch disclosures.
- **Analytics:** Validate the four dashboard measures against known visits and events, including repeat cart starts, failed checkouts and cancelled orders. Confirm measurement behavior and data handling before launch. COD order value must not be labelled as collected revenue without evidence of collection.
- **Performance — last readiness step:** Establish the production-like baseline and agreed latency, error-rate, throughput, duration and usability limits; test 2,000 concurrent shoppers and the 200-orders-per-hour planning peak. The brief's roughly three-second product-page and checkout-confirmation goal is provisional pending measurement and agreement.

### Launch readiness checklist

The implementation team prepares evidence for each gate; the owner reviews it and makes the launch decision. A gate passes only when the listed evidence is available and the checks pass. Record unresolved failures and retest them before approval.

- [ ] **Customer journeys and catalog:** Demonstrate guest and signed-in shopping, account and order history, in-scope catalog administration, shop and deals filters, cart, coupons, checkout, and contact flow against the requirements. Evidence: completed end-to-end results and an inventory of tested capabilities, including any excluded or mock-backed screens.
- [ ] **Stock and orders:** Demonstrate checkout retry without duplicate orders, concurrent competition for product and pack-component stock without overselling, unavailable-item feedback, permitted edits and cancellations, stock release on normal cancellation, and retained stock plus recovery for sync-failed orders. Evidence: test results with starting and resulting order and stock states.
- [ ] **Carrier:** Demonstrate creation, retry, deletion, replacement, failure recovery, barcode linkage, three-hour status synchronization, and access to the manifest in the carrier app. Evidence: results against the documented carrier integration, including reconciliation of uncertain responses. Carrier documentation and status mapping remain prerequisites.
- [ ] **Notifications and outages:** Demonstrate each in-scope customer email and administrator notification in a production-like configuration, including the sync-failure exceptions. Demonstrate the outage message and delivery of both administrator alerts within two minutes. Evidence: event-to-delivery results and timestamps.
- [ ] **Security and customer information:** Verify access controls and customer/admin isolation, review customer-facing information and applicable disclosures, and review collection-email recipient permissions. Evidence: findings, their resolution, and owner review; unresolved issues are surfaced for the launch decision.
- [ ] **Analytics:** Compare dashboard figures for each reporting period with known visits, active-time intervals, cart-start events and placed orders, including repeat cart starts and later cancellations. Evidence: expected versus observed results and the chosen measurement approach.
- [ ] **Performance — complete last:** Measure a production-like baseline, agree acceptance limits and test duration with the owner, then test the stated shopper and order-load targets. Evidence: workload, environment, baseline, agreed limits, observed latency, errors, throughput and customer experience, and pass/fail against those limits.

## Success and outstanding decisions

The primary success outcome is a smooth customer experience. Launch evidence must demonstrate the readiness gates above; actual response-time and error-rate targets are still to be agreed. Counter-measures include duplicate orders, overselling, failed notifications, and checkout failures so throughput is not improved at the expense of customer outcomes.

Open decisions include carrier status mapping and partial failures, analytics option selection and measurement validation, and customer-facing disclosure review. In particular, a lost response after carrier order creation leaves the remote outcome uncertain; duplicate-safe reconciliation before retry must be resolved against the carrier API. The owner expects the delivery company's API documentation next week; review it before settling carrier mapping and integration behavior. These decisions require resolution before dependent implementation or launch decisions; no readiness claim is made by this draft.
