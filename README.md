# SATOSHI RUSH

A pseudonymous personal Bitcoin fundraising campaign. The total fundraising goal is **2.00000000 BTC**, with two **target allocations** of **1.00000000 BTC each**: 50% toward personal debt repayment and 50% toward a bakery launch.

These are goals for allocating funds, not amounts already received, allocated, or spent. The live page reads actual public blockchain data for the configured receiving address. It does not simulate donations, balances, or rankings. Blockchain activity verifies receipts to an address; it does not establish a person's identity or prove how funds were later used.

## Transparency and reporting

Publish periodic progress reports that distinguish confirmed on-chain receipts from the two target allocations and from any actual expenditures. Where appropriate, publish supporting receipts with sensitive personal details hidden. Never imply that funds were used unless supported by a real report and documentation.

The campaign is personal, not a charity, investment, or return-bearing product. Contributions are voluntary. No financial return, reward, or guaranteed outcome is promised. The campaign is presented under a pseudonym; do not publish private identity information.

## 30-day organic-first campaign plan

Start with organic posts and community participation. Follow each platform's rules, label the fundraiser clearly, link to the transparency page, and do not pressure people to contribute. Use the same verified facts across platforms. Paid promotion is not part of the initial plan.

| Days | Focus | X | TikTok | YouTube Shorts | Reddit | Telegram |
|---|---|---|---|---|---|---|
| 1–3 | Launch | Pin the 2 BTC goal, 50/50 target allocations, and link | Short introduction to the personal project | 20–30 second campaign introduction | One transparent introductory post only where promotion is allowed | Open an updates channel with scope and posting expectations |
| 4–7 | Explain the goals | Thread explaining each 1 BTC target and what is not claimed | Explain target allocations in plain language | “Target vs. received vs. spent” explainer | Answer questions honestly; respect subreddit rules | Post the FAQ and links to the public ledger |
| 8–14 | Build trust | Share a real progress snapshot with date and source | Weekly behind-the-scenes update about bakery planning | Show how to verify an address transaction | Participate helpfully in relevant discussions; no spam | Weekly progress summary and corrections if needed |
| 15–21 | Bakery planning | Share real research or planning milestones, clearly labeled | Short bakery concept or startup-planning update | A concise bakery plan update | Share a substantive update only in communities that permit it | Collect common questions and publish answers |
| 22–30 | Review and report | Publish a dated month-end report and next steps | Summarize the month using verified figures | Month-end transparency recap | Post a final report only where permitted | Archive the month-end report and continue periodic updates |

### Publishing rules

- Keep public figures tied to the live blockchain data and include an “as of” date for manual reports.
- Separate receipts, target allocations, and documented expenditures.
- Do not fabricate donations, supporters, rankings, endorsements, urgency, or outcomes.
- Do not promise returns, rewards, or guaranteed results.
- Follow each platform's self-promotion and fundraising rules; stop posting where a community prohibits it.
- Keep identifying information private and redact sensitive details from receipts.

## Technical notes

- `index.html` is the static site entry point.
- The live counter reads the configured public Bitcoin address through the Blockstream API and compares total received with **200,000,000 sats (2 BTC)**.
- No private keys, seed phrases, or wallet passwords belong in this repository.
- Confirm the public receiving address independently in the wallet before publishing.
