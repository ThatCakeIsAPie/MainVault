---
title: Investor Concentration Caps and Office Pool Floor
created: 2026-08-16
updated: 2027-01-02
type: principle
tags: [faleth, class-c, mca, investors, book-value, governance, capital]
confidence: medium
status: proposed
sources:
  - raw/transcripts/lyle-faleth-investor-concentration-and-office-floor-2026-08-16.md
---

# Investor Concentration Caps and Office Pool Floor

> Book-value pricing attracts more capital than the office can honestly deploy. No new money past 10% of the pool. Auto-trim starts past 15%. Keep the office at no less than 25%. Soft leverage is the thing being bought off.

> **Historical note (Dec 2026 canon):** Written during the Managed Capital Account (MCA) era; MCA was renamed **Class C shares** (non-voting, book-value participating; SEC path: internal → Reg D → continuous Form S-1 DPO) in Dec 2026. The concentration mechanics below remain historical proposed parameters for outside Class C capital.

This is a **proposed parameter fill**, not a ratified framework amendment. [[The Equity Framework]] already states the per-account cap as a principle and lists both its size and total MCA capital relative to the pool as still to be set. The 10% number lived in drafting conversation and did not land in the documents.

## Proposed parameters

| Rule | Number | What it actually rations |
|---|---|---|
| Subscription gate | 10% of the total unified pool | An account above 10% cannot add money |
| Auto-withdraw trigger | past 15% of the total unified pool | Organic inflation from other exits gets trimmed |
| Office floor | 25% of the total unified pool | Outside capital cannot become the economic landlord |
| Implied MCA ceiling | 75% of the total unified pool | Fills the open "total MCA capital relative to the pool" slot |
| Price | Current book value, both directions | No market-clearing by raising the price |

At a 10% individual gate and a 25% office floor, fully using the outside room requires at least eight MCA accounts. Seven accounts at the gate would be 70%, leaving 5% residual or an office share of 30%.

The Financial Framework's pedagogical example of one investor at 60% of a $5 million pool would be illegal under these numbers. If the parameters are later written into the frameworks, that example has to change.

## The 10 / 15 band

This is a hysteresis band, not a single hard cap.

- **At or above 10%:** no additional investment. The account can sit there if other people leaving pushed it over the gate.
- **Past 15%:** the office starts auto-withdrawing that account at current book value, off the liquid side, the same as a voluntary withdrawal.

Lyle stated the trigger, not the landing. The clean reset is **trim back to 10%**, so the five-point buffer exists again and the next small exit does not immediately re-trip the same account. Trimming only to 15% leaves the account sitting on the tripwire.

Forced trims raise everyone else's percentage. Process every account that is past 15% against the same post-event pool, then iterate until none remain past 15%. A single-pass trim can otherwise cascade.

Auto-withdraws still obey the liquid-side rule. If a large exit would force trims the cash reserve cannot fund, the originating withdrawal is the thing that has to wait. Do not sell an operating business to keep the band honest.

## Mechanism

Two complementary controls, not one:

1. **Price freeze.** Capital enters and exits at book value, not a market multiple. That is the "price control." The discrepancy versus a market price is the bait.
2. **Quantity ration.** Because the bait works, demand is expected to exceed the people and businesses that can produce the return. The 10% gate, the 15% trim, and the 25% office floor refuse surplus subscriptions and overweight positions instead of letting price or concentration clear the market.

The office floor is also a **raise throttle**. MCA capital cannot exceed three times office equity. The next investor dollar is declined until retained earnings, performance fees, or other office equity grow the denominator.

Governance is already withheld from MCA holders. These rules target the leftover problem: informal leverage from a large economic slice, and a destabilizing exit from a position that was allowed to get that large. That is already the stated purpose of the cap in [[The Equity Framework]] section 4.

## Incentive diagnosis

Lyle's current read of the system:

- Capital should not be the scarce input. Book-value entry is too attractive for that.
- The scarce inputs are good people and good businesses, arriving fast enough to produce the returns the discounted entry implies.
- Therefore do not loosen ownership rules to raise money. Tighten them so money cannot buy a voice or a pace the office cannot keep.

This is a How/Talent constraint, not a How/Treasure constraint. More capital without more operators and more honest book-value businesses produces disappointed investors, not durability.

## Boundary

These numbers do not create returns. They only keep disappointed capital from becoming a constituency. If operator and business throughput stay slow, the honest move is a closed or slow subscription book, not a looser cap.

Legal structure, hurdle rate, minimums, and reporting remain unset and still require counsel before any MCA is offered. See [[The Equity Framework]] section 6.

## Related

- [[raw/transcripts/lyle-faleth-investor-concentration-and-office-floor-2026-08-16]]
- [[offshoots/book-value-symmetry-and-anti-speculation]]
- [[offshoots/earned-equity-through-contribution]]
- [[offshoots/principles-permanent-parameters-adaptive]]
- [[Business/Faleth Capital/The Equity Framework]]
- [[Business/Faleth Capital/The Financial Framework]]
- [[Business/Faleth Capital/Faleth Capital Constitution]]
