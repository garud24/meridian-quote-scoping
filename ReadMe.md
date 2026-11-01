# Meridian Freight Systems: Scoping README

## Section A: The risk I am most worried about

The risk is that the workbench works and the 47 minutes barely moves. Two unknowns drive this. First, nobody has shown where those minutes go. Forty-seven is an average, and if most of it is queue time or waiting on spot rates, faster drafting of contract quotes changes little. Second, contract requests may be a small share of the volume: 4,100 lanes in Kestrel says nothing about how many of the 2,300 daily emails match them. Dana would then have a working demo but no result to show the board.

The cheapest test needs no build. Using the approved sample-email access, I select 30 consecutive quote requests from one service center and tag their rate source: contract, spot, spreadsheet or unclear. Where matched replies are available, I measure request-to-response time. The validating broker then works through a small contract subset while timed, without seeing the original replies. This estimates preparation and review effort; it does not reconstruct historical queue time. I also ask the broker to identify delays the timestamps cannot explain.

Thirty requests from one service center are only indicative, but they support a decision. If few are contract-eligible, or estimated preparation effort is a small part of request-to-response time, I tell the account lead by Friday that the target needs resetting, before it reaches the board.

## Section B: The unblocking question

**Question for Dana and the validating broker: "On a typical quote that takes 47 minutes, where does the time go: waiting for someone to pick it up, finding the rate, or deciding the price, and is that different for contract-rate requests?"**

This is a question for the people doing the work. The Section A test then checks what the data can support. Any change below is a proposal to the account lead, not an added commitment.

| If the answer is... | What changes in my plan |
|---|---|
| **Finding the rate and typing the reply, including on contract requests** | The contract workbench stays, subject to the coverage findings. |
| **Waiting for someone to pick it up** | Drafting is not the main constraint, and broker-selected emails will not fix it. Automatic detection and prioritization would add mailbox access and routing work, so I propose that scope change to the account lead before committing to it. |
| **Checking Ron's spreadsheet** | Contract-only coverage may miss the delay. I propose replacing the contract-rate source with a read-only spreadsheet snapshot, but only once access, the pricing owner and freshness rules are agreed. |
| **Waiting for carrier spot rates** | Neither Kestrel nor a spreadsheet snapshot solves this. I tell the account lead the workbench will not move these requests and propose renegotiating the target. Portal scraping stays out of week 1 because it is the most fragile source. |
| **Nobody knows** | I pause implementation for the Section A check, then confirm or renegotiate the deliverable based on what it shows. |

## Section C: AI Usage Log

**Interaction 1: Understanding the challenge**

- **Asked:** Claude to explain what the challenge required.
- **Got:** a breakdown of the deliverables, the likely intent of the case and points that could set an answer apart, including a suggestion to start with contract rates.
- **Kept, changed or rejected:** I kept the framing that the goal is faster approved quotes rather than automatic sending. I used ChatGPT’s draft as a starting point, retained its proposed scope of one service center and 30 requests, and sought a second review before finalizing it.

**Interaction 2: Reviewing my first draft**

- **Asked:** Claude to check my draft against the brief.
- **Got:** four fixes with replacement wording. The main catch was that I had spent all four of Priya's engineer-hours in week 1. It also flagged that Ron's spreadsheet and the competitive and board pressures were missing, and that it was unclear whether anything reached a shipper.
- **Kept, changed or rejected:** I verified Claude’s critique against the brief myself, then re-verified it with ChatGPT. That check clarified that spending all four IT hours in week 1 was allowed but left no reserve, and that spreadsheet conflicts were already mentioned. I accepted the revised wording reserving an hour, avoiding assumptions about pilot expansion, clarifying historical-only testing, and distinguishing lane coverage from email volume.

**Interaction 3: Testing Claude's review against outside feedback**

- **Asked:** Claude to assess two wording changes from ChatGPT.
- **Got:** agreement with both, plus a further gap: the comparison "with the current workflow" has no preparation-time baseline.
- **Kept, changed or rejected:** I changed "unassigned" to "unconfirmed", because the brief only shows that no owner was identified. I changed "approval time" to "preparation/review time", because a replay cannot measure inbox-to-shipper time. Claude's earlier check had passed both phrases, so I did not treat its sign-off as final. I moved the baseline gap into Section A because the note had no room for it.

**Interaction 4: Drafting this README**

- **Asked:** Claude to draft this README from the final note and our earlier work.
- **Got:** a first draft of all three sections.
- **Kept, changed or rejected:** I verified the final note and this README myself, then asked ChatGPT to check them against the brief for anything I had missed. I accepted corrections distinguishing response time from pickup time and timed preparation from historical queue time. I also made scope changes conditional on agreement and separated spreadsheet delays from carrier spot-rate delays.
