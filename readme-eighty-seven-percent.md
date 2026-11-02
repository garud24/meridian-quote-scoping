# Meridian Freight Systems: Eighty-Seven Percent README

Companion to the Note to Dana. This is a proposed scope and measurement policy, not a claim that the controls have been implemented or validated.

## Section A: Scope and non-goals

By the end of the six-week pilot, I will deliver a broker-reviewed quote-drafting assistant for requests supported by an applicable contract lane or spreadsheet row. Each draft shows the shipment details, proposed price, supporting record, and spreadsheet price date where relevant. The assistant withholds a send-ready price when the source cannot be verified as applicable, or the spreadsheet price cannot be confirmed as no more than 60 days old. A named broker checks extra services, weight, freight class, and price before approving and sending through the existing workflow. Source checks do not guarantee that extracted details are correct. The assistant remains beside Kestrel, with read-only access, inside Meridian’s approved environment.

**Non-goals**

- Automatic sending, booking, or writing to Kestrel.
- Carrier-portal scraping or complete coverage of unsupported requests.
- A guarantee of error-free quotes, faster responses, higher win rates, or financial savings.
- New event instrumentation during this pilot.

**One external dependency:** Meridian’s pricing owner must provide authoritative evidence of source applicability and spreadsheet price freshness. This week I will ask Dana to name that owner and arrange a working session with Ron to verify how row-level dates and pricing terms are maintained. A file modification date is insufficient. If evidence is unavailable, affected requests require manual pricing; I will not silently assume the rate is current.

## Section B: The number I commit to

**Weekly measure: approval without edits among reviewed drafts.** I will report the percentage of drafts receiving their first broker decision during the reporting week that were approved without edits.

**Calculation:** 100 × A ÷ (A + E)

| Item | Exact definition |
|---|---|
| Reporting window | Monday 00:00 inclusive to the following Monday 00:00 exclusive, UTC. Report after the window closes. |
| A | Distinct drafts whose first recorded broker decision in that window is “broker approved with no edit.” |
| E | Distinct drafts whose first recorded broker decision in that window is “broker edited or discarded.” |
| Draft eligibility | A corresponding “draft produced” event must exist. The draft may have been produced in an earlier week. This is a decision-week measure, not a creation-week measure. |
| Repeated events | Count each draft once, using its earliest broker-decision timestamp across the pilot. Ignore subsequent approvals after an edit. If conflicting decision types share the earliest timestamp, classify the draft as edited or discarded. |
| Pending drafts | Exclude drafts without a decision. Include them in the week when their first decision occurs. |
| Manual-pricing drafts | Include on the same basis as all other drafts. The three events cannot identify them, so they cannot be excluded. |
| No decisions | Report “not calculable: no broker decisions,” never 0% or 100%. |
| Report format | “Approval without edits: 72% (72 of 100 reviewed drafts).” The counts explain the single measure; they are not separate targets. |

This definition uses only the three existing event types. It assumes their records have timestamps and a stable draft reference linking production and decisions. I will inspect an event export before the first report. If those fields are absent, the measure cannot be computed reliably, and I will tell Dana it is not yet reportable rather than invent the linkage.

**Threshold: below 70%, I will tell Dana the pilot is not working.** For example, 69 unchanged approvals among 100 reviewed drafts is below the bar; 70 is not.

I chose 70% as a provisional planning threshold: at least seven in ten reviewed drafts should be accepted unchanged. If brokers identified and edited every error at the historical 13% rate, those errors alone would require intervention on 13% of drafts. I allow another 17 percentage points for harder requests, wording changes, and commercial adjustments. That allowance is a judgment call, not a measured estimate; the historical test does not establish broker acceptance. Below 70%, more than three in ten drafts are edited or discarded, so the pilot is falling short of its intended usefulness. This is not a financial break-even. I would agree it with Dana before reporting and keep it fixed during evaluation.

With fewer than 30 decisions, I will still report the result, but label the evidence limited and avoid a confident expansion recommendation. Thirty is a practical caution, not proof of statistical reliability.

**Limitations**

- This measures broker acceptance, not checked accuracy. Brokers can approve an incorrect price.
- A high unchanged-approval rate does not prove accuracy or careful review. It may reflect useful drafts, easier requests, selective review, or brokers approving without checking.
- Pending difficult drafts can make the percentage look better.
- It does not show that an approved quote was sent, won, profitable, or returned within ten minutes.

**What the broker sees when evidence is insufficient**

I will not display a model-generated confidence percentage. “Not confident” means required pricing evidence could not be verified. The draft displays:

> **Manual pricing required: no send-ready price provided.**
>
> Reason: [No applicable pricing source found / Spreadsheet price is more than 60 days old / Price date cannot be verified / Source applicability cannot be verified]
>
> Action: Confirm the shipment details and obtain a valid price before approving or sending.

The broker sees the original email beside the extracted shipment details, plus the candidate source and pricing terms where available. For spreadsheet evidence, the draft shows the row’s price date and age, or “Date unverified.”

The price field stays blank and unchanged approval is unavailable. The broker must supply a verified price through an edit, or discard the draft and use the manual workflow. Both use the existing edited-or-discarded event, so no new event is required.

Every draft, including one with a proposed price, reminds the named broker to check liftgate, residential and inside-delivery requirements, weight, and freight class against the email, because the assistant may omit or misread details without noticing.

## Section C: AI Usage Log

**Tools:** ChatGPT and Claude.

**Interaction 1: Understanding the task and drafting the note**

- **Asked:** ChatGPT to explain the challenge and create a rough draft of File 1. I made changes to that draft, then asked Claude to review it.
- **Got:** a requirements summary from each tool, and a rough draft covering the historical result, financial consequences, human approval, and an approval-without-edits measure.
- **Kept, changed or rejected:** I kept the distinction between drafting and automatic sending, and between broker acceptance and verified accuracy. I sought a second review before finalizing.

**Interaction 2: Cross-checking Claude's critique of the note**

- **Asked:** Claude to critique the note. I verified its critique myself, then re-verified it with ChatGPT.
- **Got:** Claude advised narrowing unsupported checking promises, explaining the business motivation, using “about one in eight,” and making the board message direct. ChatGPT qualified Claude's claim that only two error types could be caught, and explained that a citation alone does not establish that a source applies.
- **Kept, changed or rejected:** I accepted the narrowed commitment to source and age checks, with brokers checking extra services and freight details. I kept the measurement limitation in the note instead of moving it to this README, because the README will not travel with a note forwarded to the CFO.

**Interaction 3: Catching an error in the review**

- **Asked:** ChatGPT to check the revised note and Claude's reading of the results.
- **Got:** a correction from “under 60 days” to “no more than 60 days,” and a challenge to Claude's claim that the 10 stale or no-source cases would lower the weekly number by about three points.
- **Kept, changed or rejected:** I accepted both. Ten of 300 is a historical observation, not a forecast, so I did not adjust my threshold for it. ChatGPT's reworded win-rate sentence would have taken the note over 400 words, so I kept “observed” in a shorter version.
