# PRD Quality Review — Bébito

## Overall verdict

The draft captures a coherent customer journey, owner decisions, and several unusually concrete failure paths. It is useful for discovery and preliminary architecture, but is not yet a reliable implementation or launch approval baseline: carrier partial failures, scope boundaries, and measurable readiness evidence remain insufficiently resolved.

## Decision-readiness — thin

Market, payment, notification channels, and owner responsibilities are explicit. The carrier documentation dependency and deferred performance limits are honestly visible, but key decisions about partial outcomes and readiness cannot yet be made consistently.

### Findings

- **[high]** Carrier create and manifest retrieval are treated as one success or failure (§ Administrator and delivery journey; FR-10) — a remote order may have been created when manifest retrieval or the response fails, so retrying Confirm could create a second carrier order. *Fix:* Define reconciliation, duplicate prevention and retry outcomes after reviewing the carrier contract, with a named owner and readiness blocker.
- **[high]** Edit replacement recovery is specified only for successful deletion followed by failed recreation (§ Administrator and delivery journey; FR-11) — failed or ambiguous deletion, recreation timeouts, and changed barcode/manifest outcomes remain unspecified. *Fix:* Define observable states and recovery for each partial outcome before integration work is finalized.
- **[medium]** Readiness owners and decisions are grouped into a generic open paragraph (§ Success and outstanding decisions) — owner, due trigger, impact and whether each item blocks architecture or launch are unclear. *Fix:* List open decisions individually with owner, revisit condition and gate.

## Substance over theater — adequate

The source-driven journeys, two-minute alert and concrete analytics definitions are substantive. Security and customer experience gates still rely on broad phrases without corresponding evidence standards.

### Findings

- **[medium]** Security and customer experience criteria are broad (§ Cross-cutting requirements and readiness gates) — “verify” and “smooth” do not identify required checks or acceptable outcomes. *Fix:* Specify representative acceptance outcomes and evidence owners while leaving implementation choices to downstream design.

## Strategic coherence — adequate

The product's thesis is to launch a usable Tunisia COD store, and release deferrals follow the owner's urgency. The four analytics measures describe activity, while the stated primary outcome, a smooth customer experience, lacks an agreed measure of success.

### Findings

- **[medium]** The success outcome cannot yet be assessed (§ Success and outstanding decisions) — throughput and activity counters alone do not show whether customers can complete the experience. *Fix:* Define a small set of owner-approved experience outcomes and counter-metrics with measurement and targets, or mark explicit decisions for the last readiness step.

## Done-ness clarity — thin

Checkout stock handling, coupon feedback, delivery notifications, and much of the sync-failed recovery are testable. Several requirements and the final performance gate still lack bounded criteria and the test method necessary to establish completion.

### Findings

- **[high]** Performance gate lacks acceptance limits and workload conditions (§ Performance readiness) — 2,000 concurrent shoppers and 200 orders/hour specify load, but not run duration, workload mix, percentiles, error limits or the agreed conditions for a pass. *Fix:* Keep the owner's last-step sequencing but designate these as required decisions and artifacts before the final load run and launch approval.
- **[high]** Collection notification audience and consent are unspecified (§ FR-14) — “publication of a new collection” does not define the recipient population, opt-out/consent treatment or delivery evidence; the source brief calls for every customer email address. *Fix:* Resolve the recipient rule and applicable permission requirements with the owner and document testable handling before launch.
- **[medium]** Analytics boundaries remain underspecified (§ Analytics discovery) — session creation at initial arrival, multiple tabs, active time when a hidden tab becomes visible, period boundaries and repeat order events are not defined. *Fix:* Define these cases and test known sessions and events against dashboard results.
- **[medium]** Outage alert timing is bounded but outage detection is not (§ Availability and outage response) — no health criteria, false-positive policy or independent delivery behavior are stated. *Fix:* Define which failures count as unavailability and verify detection and both alert deliveries within two minutes under those conditions.

## Scope honesty — thin

Deferrals for campaigns and policies are clearly stated. However, the launch scope refers to all “currently implemented catalog capabilities” without an enumerated baseline, and the customer-facing consequences and legal review of deferred policies are unresolved.

### Findings

- **[high]** Catalog scope is not reproducibly bounded (§ Catalog launch scope; FR-8) — “all currently implemented” changes as code changes and cannot independently identify launch obligations or incomplete/mock-backed behavior. *Fix:* Reference a dated inventory and classify each required capability and readiness evidence.
- **[medium]** Policy deferral lacks a launch disposition (§ Deferred to second release) — customer-facing delivery, returns and sizing information may still be necessary to purchase or operate safely, but responsibility and go/no-go conditions are not named. *Fix:* Have the owner obtain an applicable disclosure review and record the minimum release decision separately from deferred policy enhancements.
- **[medium]** Several FRs embed inferred outcomes without marking assumptions (§ FR-12, FR-14) — for example, email content on reconfirmation and behavior for a sync-failed order cancelled permanently need precise boundaries. *Fix:* Mark unresolved inferences, confirm with the owner, and maintain an assumption index.

## Downstream usability — thin

FR-1 through FR-17 are unique and contiguous and Mariem gives downstream teams useful context. Requirements often rely on “above” or entire sections rather than stable journey references; the existing technical inventory is not linked from the draft.

### Findings

- **[medium]** Requirements depend on unversioned narrative references (§ FR-2, FR-10–FR-12, FR-16) — extraction into architecture or stories can lose key conditions. *Fix:* Assign stable journey IDs and use explicit references or include decisive testable consequences alongside each FR.
- **[medium]** Terminology and source provenance are insufficient (§ Catalog launch scope; entire PRD) — visit/session, order/carrier order, confirmation and sync failure lack an explicit shared glossary, and the brief/addendum paths are missing. *Fix:* Add a focused glossary and direct links to dated source artifacts.

## Shape fit — adequate

A named customer journey and operational journey fit a consumer storefront with a single administrator. The draft appropriately scales to launch stakes, but its brownfield dependency needs the dated, capability-level baseline noted above.

### Findings

- **[low]** Administrator journey is role-based without a named protagonist (§ Administrator and delivery journey) — this slightly weakens the journey-led format. *Fix:* Name the administrator only if the owner can supply useful context; avoid inventing persona detail.

## Mechanical notes

- FR IDs are contiguous and unique; journey and success metric IDs are not present.
- No glossary, source links, assumption index, or PRD-local addendum is present.
- “Cancelled” versus “sync failed” is a meaningful distinction and should remain consistent through every state and stock rule.
