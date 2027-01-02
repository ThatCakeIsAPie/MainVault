---
title: One Billion Homes — DFW build cost model and Lyle's home-construction path
created: 2026-11-23
updated: 2027-01-02
type: summary
tags: [business, finance, strategy, operations, framework]
sources: [raw/conversations/spar-2026-11-23-dfw-build-cost-explorer-home-construction.md, raw/conversations/spar-2026-11-23-one-billion-homes-compensation-drip.md, raw/conversations/spar-2026-11-23-one-billion-homes-how-it-starts.md, raw/conversations/spar-2026-11-23-habitat-for-humanity-contacts.md, raw/conversations/spar-2026-11-23-time-per-home-compounding-math.md, raw/documents/dfw-build-cost-explorer-2026-11-23.html, Business/Faleth Capital/One Billion Homes/One Billion Homes.md]
confidence: medium
---

# One Billion Homes — DFW build cost model

**Open the interactive explorer:** [[raw/documents/dfw-build-cost-explorer-2026-11-23.html|DFW Build Cost Explorer]] (the original HTML, unchanged). That interactive page is the one Lyle uses; this page is only a map of it.

> **Caveat (from the explorer itself):** The NAHB survey figures are published. Many unit prices are the model's own estimates. Replace them with supplier quotes before relying on them.

## What it is
- Claude built it for Lyle on 2026-11-23 so he could see what it costs to build a house.
- It is the detailed cost breakdown behind the reference model in [[One Billion Homes]]: same NAHB 2024 average home, $665,298 sale price, $91,057 lot.
- Drill-down: sale price, then construction cost, then 8 stages, then each line, then quantity times unit price, with a source and a confidence level on every row.
- Underneath is a bottom-up model of one reference home in Dallas-Fort Worth, priced November 2026.
- Tabs: **Breakdown**, **Opportunities** (lines that are large, labor-heavy, or priced far above their materials), **Model notes** (home spec, labor rates, limits, sources).

## The sale price (NAHB 2024, published)

| Piece | Amount |
| --- | --- |
| Construction cost | $428,215 |
| Finished lot | $91,057 |
| Profit (before taxes) | $72,971 |
| Overhead and general expenses | $38,248 |
| Sales commission | $18,955 |
| Financing | $10,220 |
| Marketing | $5,633 |
| **Sale price** | **$665,298** |

## Construction cost by stage (NAHB 2024, published)

| Stage | Amount | Explorer's note |
| --- | --- | --- |
| 1. Site work | $32,719 | Three of five lines are government and utility fees that pass straight through. |
| 2. Foundations | $44,748 | Post-tensioned slab, the DFW standard; the model lands inside the local range. |
| 3. Framing | $70,982 | Widest gap in the house: the line costs more than six times its lumber. |
| 4. Exterior finishes | $57,510 | Brick, siding, roof, windows, doors; close to NAHB. |
| 5. Major systems rough-ins | $82,319 | Plumbing and electrical are mostly labor; HVAC is mostly equipment. |
| 6. Interior finishes | $103,391 | Eleven lines, mostly manufactured goods. |
| 7. Final steps | $27,710 | Landscaping, fence, driveway, cleanup. |
| 8. Other | $8,835 | Modeled as the builder's own job costs the other lines leave out. |

## The reference home (model)
- 2,650 sq ft, two stories, 4 bedrooms, 3.5 baths, attached 2-car garage.
- Post-tensioned slab, 2×4 framing, hip roof with architectural shingles.
- Brick on the first floor, fiber-cement siding upstairs.
- Lot about 55 × 125 ft.

## Why it matters for One Billion Homes
- [[One Billion Homes]] says every trade brought in-house moves money from cost of goods into the crew's pool. The explorer shows where that money sits, line by line.
- Framing is the clearest example: most of the line is labor and markup, not lumber.
- **Dec 2026 canon updates (`One Billion Homes.md` v1.1):** Added **Organs of Cells** (§3), **`Faleth Supply Chain`** targeting a 20%–30% hard-material cost reduction (§7), the **3-Track Financing Engine** (bank mortgage, in-house flexible mortgage, standard lease with 6-year loyalty credits vesting into a 20% down payment) with dynamic rate-undercut throttle, evergreen buyback, and `Faleth Lending` RMLO compliance (§10), plus multi-family sequencing and [[offshoots/radial-tower-complex]] Option B (§11).
- Related housing-cost background: [[Housing Cost Deep Research — Discussion Seed]].

## Lyle's take and plan (2026-11-23, his words via Spar)
- VXE is in a slow season. His daily work fell from about 4 hours to about 30 minutes thanks to the automations. He wants to use the time.
- Procurement deals are falling out of favor: tight margins, "tons of middlemen" in the same slice.
- An automation-consulting offshoot is off the table, short and long term. See [[faleth/bridge-strategy/automation-services-2026]].
- Faleth Capital is where he wants to go. Good VXE income helps fund it. He has no equity in VXE: his LLC is a contractor paid by commission. If VXE made $1M+ instead of $100k+, he sees that as genuinely useful long term.
- **The first subsidiary he wants is home construction under One Billion Homes.** It replaces the electronics contract manufacturer named on 2026-11-11 ([[faleth/heroes-faleth-first-subsidiary-and-model-case-2026-11-11]]).
- He is open to raising money but doesn't think they need to.
- This season: reconnect with Habitat for Humanity contacts and get on job sites. He is also weighing a project manager role at another builder for a contract or season, to get paid to learn and "feel the pain more."
- Constraint: no car until his first VXE paycheck, after the warehouse move.

## Lyle's compensation ideas (2026-11-23, hypothetical)
He called these numbers a hypothetical example, not settled parameters. ^[raw/conversations/spar-2026-11-23-one-billion-homes-compensation-drip.md]

**What the explorer showed him**
- Leaving out land and fees, there is about a $400k gap between materials and the sale price. Labor is only about 39% of it.
- Even that labor figure is high next to what workers actually make per hour.
- He wants to find out what the slice the model can't explain really is.

**The stack**
- All work in-house.
- A floor for everyone, maybe non-credited at first.
- Work above the bare minimum earns well above the floor.
- Profit share on top. A project manager he knows says nobody he knows offers it, so it would attract and keep talent.
- Company trucks and tools.

**The drip (new idea)**
- About half of what someone earns on a finished home is paid monthly over a year, as long as there are no callbacks. A callback stops it.
- This is bigger than the current quality holdback in [[One Billion Homes]] §2, which holds back "a small share" and releases it at the one-year walkthrough.
- Who loses it: the crew whose stage failed loses that home's drip. If other departments could have caught a deeper problem, everyone loses it.
- Example: an apprentice electrician earns $4,000 on a home. $2,000 is paid in Layer 2; $2,000 drips at about $167 a month for a year. At 4 to 5 homes a month the drips stack, and they fade if the person stops working.
- Purpose, in his words: first quality. Second, it "silently gets people hooked on recurring income," which leads toward Class B dividends, then to building income-producing systems and family wealth.
- He is not married to the 40-hour weekly cap on Layer 2.

**Drip to Class B**
- Everyone gets gain share and chooses to take it or mint it. Most start by taking. Around people who mint, they see they could build equity, and they switch.
- Touches [[The Equity Framework]] §2 and [[The Contribution Framework]].

## How it starts (2026-11-23, his words via Spar)
^[raw/conversations/spar-2026-11-23-one-billion-homes-how-it-starts.md]
- **One cell first**, not a whole home.
- **One Billion Homes replaces the electronics manufacturer** he had planned with about $100-200k. He doesn't want to keep jumping between intermediary businesses.
- His frame: "what has to happen from here to there."
- Likely path: start as a **subcontractor** for a general contractor. Then use VXE resources and experience in the bottleneck to become the **general contractor**.

**His role, as he concluded it**
- He doesn't have to build the whole business himself. His job is to gather the team, secure the funding, and set the compensation plan.
- So the highest-leverage work may be networking: finding people, possible subs, and companies that could help raise money. Someone may know where the first tasks can start.
- One option: hire or partner with an experienced project manager who shares his vision.

**Habitat for Humanity** ^[raw/conversations/spar-2026-11-23-habitat-for-humanity-contacts.md]
- Reconnecting with Habitat doubles as people-finding: the people he talks to there can get him contacts.
- Background: he knows them from attending their networking events regularly for his old repair business. He once asked if they were hiring (they weren't then). It's been a couple of years, but his contacts are still there.
- Same goal, different method, in his words:
  - Habitat lowers the price of each house it sells, and uses a contract to keep the profit if the owner resells soon after.
  - He keeps the profit up front, sells or rents like a normal general contractor, and builds so many homes that supply pushes housing prices down.
- This matches [[One Billion Homes]] §1 (sell at market; prices fall through supply). §7 already names Habitat affiliates as buyers from the Component Plant.
- **His ask to them:** he's starting a home construction company and building the team that will build the homes. Do they know people in the industry worth sitting down with?
- **Funding line:** VXE money can be his own down payment against any capital he raises.
- **What he'd stress:** the goal is cutting time per home, using the compounding math below.

## Time per home compounds (Lyle's example, 2026-11-23)
^[raw/conversations/spar-2026-11-23-time-per-home-compounding-math.md]
An illustration, not a forecast. It puts numbers on the speed principle in [[One Billion Homes]] §6.

In his words: "If you put in $500k and get out $600k, and it takes you 12 months, that is 20% APR. If you can do the same, but in 1 month, that is the same math, but in 1 month instead, and compounds 12 times in the same time span as prior."

$500k, 20% per build, everything reinvested:

| Builds per year | After one year |
| --- | --- |
| 1 | $600k |
| 2 | $720k |
| 4 | about $1.04M |
| 12 | about $4.46M |

Same margin, same price. Only the time per home changes.

## Open questions
- Lyle's own: he worries that hands-on industry "experience" could teach him the wrong lesson, the "industry standard" habits he wants to improve on. He isn't sure that's a valid concern.
- Does a leader need to know how to do the work, or at least understand it? He lacks the experience and doesn't want to lead without it, but questions how much it matters.
- Networking and team-gathering vs getting hands-on himself. He leaned toward networking but didn't close it.
- Unit prices need supplier quotes before the model is trusted.
- What the unexplained slice of the roughly $400k cost gap actually is.
