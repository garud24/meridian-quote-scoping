**Meridian Freight Systems — Week-1 Scoping Note**

To: Account Lead

Dana asked for instant, automatically sent prices. She needs approved quotes competitive with Delcourt’s nine minutes and a credible board result in six weeks. The win-rate gap supports testing speed, not assuming causation. Target under ten minutes for eligible requests, not all 2,300 daily requests.

One week-1 deliverable: a read-only quote-draft workbench for one service center’s straightforward contract-rate requests. Brokers select emails; the workbench extracts shipment details, retrieves Kestrel rates, and displays drafts with sources, effective dates, charges, and replica timestamps. The replica lags 15 minutes; uncertain freshness, missing details, or ambiguous matches require manual resolution. Prices come only from Kestrel, never the model.

Test on 30 recent requests with a broker; nothing reaches shippers. Compare coverage, corrections, and preparation/review time with the current workflow. Any later shipper send requires a named broker’s approval of the exact draft through the existing email workflow.

Defer portal scraping and spreadsheet integration. Exclude automatic sending (contractually binding) and Kestrel writes. Week 1 excludes spot and spreadsheet-dependent requests; a third of lane pricing is not necessarily a third of emails. Everything stays inside Meridian’s AWS VPC using approved services.

Priya’s calendar request: four engineer-hours across six weeks, one engineer per session, customer-local time:

- Week 1, Monday, 9–10 a.m.: confirm approved runtime/model access, VPC permissions, and secure sample-email access.
- Week 1, Tuesday, 9–11 a.m.: provision replica access; map rates, charges, validity, and refresh timestamps.
- Week 4, Tuesday, 2–3 p.m.: review access permissions and data-flow boundaries.

Unowned dependency: Ron maintains the spreadsheet, but authority over pricing conflicts is unconfirmed. Dana must name a pricing owner for source precedence and freshness rules, plus a validating broker. Without that authority or approved model access, narrow the same workbench to evidence display and manual drafting.
