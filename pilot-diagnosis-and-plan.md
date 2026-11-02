# Meridian Pilot: Diagnosis and Three-Week Plan

To: Dana Whitfield, SVP Operations

**Bottom line:** the assistant lost its win-rate lead as it scaled. Assisted quotes went from 8 points ahead of the manual group (26% vs. 18%) to level (19% vs. 19%). My leading explanation is that expanded coverage exposed more unreliable pricing, while peak-hour limits made the assistant slower. I will test both explanations before attributing the win-rate decline to them. I will narrow what the assistant prices, so fewer requests will get a priced draft, and I cannot promise the lead returns before your board meeting.

I also own part of this. Unchanged approval was already only 51% in week 1, and I should have investigated it sooner.

## What is happening, ranked by likely contribution

| Rank | Cause | Evidence |
|---|---|---|
| 1 | **Unreliable spreadsheet pricing.** Ron has been on leave since week 3, and nothing has been updated. | Drafts citing rows over 60 days old rose from 4% to 29%, about 560 drafts in week 4. Discards rose to about 640. Kansas City: "it quotes lanes we don't run anymore" (17 mentions). |
| 2 | **Peak-hour overload.** Requests grew 267% against a fixed limit of 60 Kestrel lookups a minute. | 1,830 rejected lookups a week. 95% of drafts finished within 8 seconds in week 1, but only within 34 seconds in week 4. "At 9am it's slower than just doing it myself" (31 mentions, all sites). |
| 3 | **Wrong extra charges.** | "The accessorials are wrong" (Fresno, 22 mentions), from one site, and this error existed before the decline. |

**Likely symptoms, not causes:** fewer unchanged approvals, more discards, longer broker time-to-send (6.2 to 9.8 minutes), longer turnaround (21 to 28 minutes), and the lower win rate. When brokers stop trusting drafts, they check, fix or discard them, and quotes go out later.

**Do not read coverage as good news.** Coverage rose 21 points to 87%, while old-price drafts rose 25 points. Some of that gain may be drafts brokers cannot use.

**What I cannot yet separate:**

- Whether the old-price drafts and discards are the same drafts. The counts are close, but that is not proof, and a recent row can still cover a lane no longer served.
- Whether rejected lookups push the assistant toward spreadsheet rows, which would link causes 1 and 2. 34 seconds alone also does not explain a 7-minute rise in turnaround.
- How much comes from the week 3 changes, since 1,500 new contract lanes arrived as Ron left and volume grew.
- Whether the rise in old-price drafts reflects rows crossing the age cutoff, greater use of already-old rows, or a changed request mix.
- How much of the win-rate decline comes from the new shipper and changing lane mix. The assisted and manual groups are not established as comparable.

Priya’s spreadsheet warning warranted earlier action; peak-hour limits also need investigation.

## What I will do

I am the only engineer, I am planning for the three weeks left, and the renewal decision is in 8 days. Before renewal, I promise only containment and early operational evidence. The remaining two weeks are for validating outcomes and correcting the narrowed workflow; full recovery may take longer.

| When | Action | What it does to your number (I am assuming assisted vs. manual win rate) |
|---|---|---|
| **Day 1** | Inspect 60 drafts: 20 approved unchanged, 20 edited and 20 discarded, across all three centers and peak and non-peak hours. Compare source validity, extra charges and lookup failures where records allow. This is a diagnostic sample, not an error rate. | Nothing directly; it tells us whether this ranking is right. |
| **Days 1–2** | Withhold a price when a spreadsheet row is over 60 days old, has no reliable date, or covers a lane brokers have flagged as no longer run. Brokers see "Manual pricing required." | This reduces exposure to unsupported prices, but lowers coverage and does not guarantee a higher win rate. |
| **Days 3–5** | Pace the assistant's lookups through one shared queue within its share of the 60-a-minute limit. After a proposed starting limit of 10 seconds waiting, return the request for manual handling. | It reduces failed lookups at peak, which may help the win rate through faster quotes, but it does not make any price more accurate. |
| **Days 6–8** | If the sample confirms the Fresno issue, flag drafts where the email mentions liftgate, residential or inside delivery but the draft shows neither a charge nor a documented inclusion in the rate. | This exposes missing-charge discrepancies for broker review; its effect on margin and win rate remains unproven. |
| **Days 9–21** | Validate results, correct the narrowed workflow, and report assisted vs. manual outcomes each week. | It shows the observed gap for comparable quote groups with equal follow-up periods, showing group sizes and unresolved outcomes, but does not prove my changes caused it. |

**Before each release:** I replay known old-price and extra-charge failures, and confirm lookups stay within the limit. **After each release:** I review acceptance, discards, coverage and latency, and compare the percentage of lookups rejected and median peak-hour turnaround with the same hours on the preceding three business days. As a proposed rule, if either worsens for two consecutive business days, I reverse the performance change while retaining the pricing restrictions.

**Coverage:** under the current request mix, usable priced-draft coverage could fall to roughly 62% if every old-price draft is withheld without an alternative. Missing dates and valid contract replacements could change that estimate, and coverage may fall further as rows age.

**What I will not do:** add service centers, rebuild the spreadsheet, change the model, chase a second API key, or commit to an overnight copy of contract rates before checking the API.

## What I need from you

- **Today:** approve the narrower scope. Coverage will look worse before anything improves, and I would rather you hear that from me now.
- **By day 2:** ask Kansas City and the other sites to name the lanes they no longer run, and ask Priya to confirm the assistant's share of the 60-a-minute limit.

## For the board

You will have about one week of results by the renewal decision, and many of those quotes will not have win or loss outcomes yet. I would not present the 26%. The accurate message is: "The assistant's observed win-rate advantage has disappeared; we are restricting unsupported pricing and addressing peak delays, and will report the resulting coverage and broker outcomes without claiming recovery before the evidence supports it."
