# Meridian Freight Systems: The Pilot That's Stalling README

**Assumptions:** the brief does not name Dana's board number, so I assume it is the assisted vs. manual win rate, the only outcome with a comparison group. The brief gives three weeks left and renewal in eight days, so I plan all three weeks but promise only containment and early evidence before renewal.

## Section A: Causal argument

My leading explanation is that coverage grew faster than reliable pricing, and that peak-hour limits made the assistant slower at the same time.

**The chain.** Requests rose 267%, and coverage rose 21 points to 87%. Over the same period, drafts citing spreadsheet rows older than 60 days rose 25 points to 29%, so much of the added coverage may be unusable. Brokers appear to have responded by doing the work themselves: unchanged approvals fell from 51% to 23%, and discards rose from 11% to 33%. More checking and correction could help explain the rise in broker time-to-send from 6.2 to 9.8 minutes and turnaround from 21 to 28 minutes. The win rate is the last link, falling from 26% to 19% while the manual group stayed near 19%.

**Causes.** I rank unreliable spreadsheet pricing first and rate-limited lookups second, with 1,830 rejected lookups a week, p95 latency up from 8 to 34 seconds, and 31 complaints about 9am across all sites. Fresno's accessorial complaint is a third, local cause, and it is an error type the pilot had before this decline.

**Symptoms.** Unchanged approvals, discards, time-to-send, turnaround and win rate are downstream. Coverage looks like an improvement, but I treat it as a warning sign until drafts prove usable.

**What the data cannot separate.**

- Ron's leave, 1,500 new contract lanes and a new shipper all arrived in week 3, while volume was growing.
- The table shows only weeks 1 and 4, so I cannot see which metric moved first.
- About 560 old-price drafts and about 640 discards are similar counts, but they may not be the same drafts.
- Rejected lookups may push the assistant toward spreadsheet rows, which would make my two causes one.
- The rise in old-price drafts could reflect rows crossing the cutoff, more use of already-old rows, or a changed request mix.
- The increase in draft latency does not establish what caused the seven-minute increase in median turnaround. Request-level timestamps are needed to separate lookup delays, broker work and waiting.
- The assisted and manual groups are not established as comparable, so week 1's 8-point lead may partly reflect an easier mix.

**What would confirm it.** A review of linked drafts shows that stale or inapplicable spreadsheet prices account for more pricing corrections and discards than current contract prices within comparable requests. Lookup failures preceding spreadsheet fallback would support the connection between overload and unreliable pricing.

**What would kill it.** Current contract-priced drafts show similar deterioration after accounting for service center and request mix, and reviewed spreadsheet drafts rarely contain pricing problems. That would move request mix or overload above spreadsheet pricing in my ranking.

## Section B: The check and the sentences for Dana

**What it samples and how often:** every draft from the previous business day, overall and by peak and non-peak hours, automatically each morning. Peak hours are 8–11 a.m. local time, a proposed window based on the 9am complaints. Each week, I also read 20 randomly selected drafts, including a check for retired lanes not yet identified by brokers. The coverage comparison runs weekly using completed reporting weeks; the other automated checks run each business morning.

**What it asserts, and the alert thresholds:**

| Assertion | Alert if |
|---|---|
| Brokers still accept drafts unchanged | Overall unchanged approval (approved with no edit ÷ all drafts approved, edited or discarded that day) is 10 or more points below the week 1 rate of 51% for 2 consecutive business days, with at least 30 decisions on each day |
| Prices rest on current rows | Any priced draft uses a spreadsheet row over 60 days old or with no reliable date |
| Lookups stay within the limit | More than 1% of lookups are rejected in any peak hour (week 1: 0) |
| More coverage does not mean worse drafts | Coverage rises while unchanged approval falls for 2 consecutive weeks |

These thresholds are my judgment, not derived from a validated baseline.

**Automated or human-judged:** the alerts are automated. The weekly read of 20 drafts is human-judged by me and may uncover problems the automated checks miss.

**Who receives the alert:** I receive it the same morning and own the first response. Priya also receives lookup alerts. If an alert lasts more than 2 business days, I tell Dana that week.

**Would it have fired in week 2?** Applied to the week 1 drafts, this check would have flagged the 4% citing stale rows, exposing an existing pricing risk by a week 2 review. The table cannot establish when the other alerts would first have fired.

**The sentence for Dana, on the plan:**

> "We are restricting unsupported pricing and addressing peak delays, accepting lower priced-draft coverage while testing whether the observed win-rate gap improves; I cannot promise recovery before the board meeting."

**The sentence for Dana, if it does not land in time:**

> "The recovery plan is not yet demonstrated, so please tell the board that assisted and manual win rates were both 19% in week 4, give any later observed figures, and say we are not claiming improvement."

## Section C: AI Usage Log

**Tools:** Claude and ChatGPT. Claude drafted this README from the final plan and the brief, for my review.

**Interaction 1: Diagnosis and first draft of the plan**

- **Asked:** Claude to summarize the challenge and draft File 1.
- **Got:** a ranked diagnosis and a plan, including an estimate that coverage would fall to about 62% and that refreshing 5,600 lanes overnight would take 93 minutes.
- **Kept, changed or rejected:** I kept the ranking and structure, then sought a second review from ChatGPT before finalizing.

**Interaction 2: Cross-checking the draft**

- **Asked:** ChatGPT to critique the plan, then Claude to assess that critique.
- **Got:** ChatGPT found that the 93 minutes assumed one lookup per lane, that "Manual pricing required" drafts might still count as coverage, and that reading only discarded drafts would miss errors brokers fixed or approved. Claude agreed, but Claude's plain-language latency line had also misstated p95, which ChatGPT caught next.
- **Kept, changed or rejected:** I removed the overnight estimate, made 62% conditional, and changed the day 1 sample to 20 approved, 20 edited and 20 discarded drafts. I also rejected reversing any change that made service worse, because a coverage drop could then justify bringing unsafe prices back.

**Interaction 3: Removing something the brief did not ask for**

- **Asked:** after a review added "service thresholds defined in the README" to File 1, I reread the challenge and asked Claude whether that reference was needed at all.
- **Got:** Claude confirmed the brief does not ask for it, and that it had overstated the need for the README to exist before File 1 could be submitted.
- **Kept, changed or rejected:** I removed the reference so File 1 stands alone, and used a specific reversal rule instead.
