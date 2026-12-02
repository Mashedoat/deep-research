# Worked example: the planning phase

**Topic:** sodium-ion batteries for stationary storage
**Scope:** who is building capacity, and how far the cost is from LFP
**Date:** 2026-12-02. **Budget:** 9 queries.

This example stops where the skill says to stop: at the plan, before any step is written. The two pre-search queries were really run on the date above. The execution phase was not run for this example, so there is no report below, and nothing here should be read as a finding.

## Pre-search (2 of 9 queries)

The point of these two queries is to learn what can be found, not to answer the question. Only the search summaries were read; no page was opened.

**Query 1:** `sodium-ion battery stationary energy storage manufacturers capacity projects 2026`

What came back: trade press (pv magazine, Energy-Storage.News, Electrek, The Driven) reporting company announcements. Named players include CATL, HiNa Battery, BYD, HiTHIUM, CBAK Energy, Rept Battero, and in the US ESS Tech, Unigrid and Syntropic Power. Supply agreements are reported in the tens of GWh; shipped volume is reported at around 1 GWh for the one company that gave a figure.

What this tells the plan: announcements are plentiful and deliveries are scarce. Announced capacity and shipped product must be kept in separate columns, and the step that lists players has to go to filings, not to trade press, for anything it treats as fact.

**Query 2:** `sodium-ion cell cost per kWh versus LFP 2026`

What came back: figures that disagree by a factor of two. Some sources put sodium-ion cells below LFP, others well above. The sources are consultancies (Wood Mackenzie, CRU), a price reporter (Mysteel), a modelling study, and blogs. Several say the answer depends on the price of lithium carbonate, and that cell-level parity and system-level parity are years apart.

What this tells the plan: there is no single cost number to find. The cost step should not ask for one. It should line the figures up by what they measure (cell or system, China or export, which month) and by who published them, and state the lithium price at which the comparison flips.

## The plan after four passes

### Frame (pass 1)

**Kind of topic:** an emerging technology entering an existing market.

**Stage:** early commercial. First multi-GWh supply agreements exist; delivered volume is small. This decides the weighting: more on who has actually shipped, which chemistry routes are competing and what the cost depends on; less on market share, which does not meaningfully exist yet.

**Approach:** start from what the chemistry can and cannot do, since that fixes where it can compete. Then separate announcement from delivery. Then cost, as a comparison with conditions rather than a number. Then where it wins first, what limits scale-up, and what would have to be true by 2030.

**Why these steps:** the scope asks two questions, capacity and cost. Steps 3 and 4 answer them directly. Steps 1 and 2 are what make those answers interpretable; steps 5 to 7 are what make them useful. Comparison with LFP runs through every step rather than being a step of its own.

### Steps (passes 2 to 4)

| # | Step | Type | Depends on | Search | Deep |
|---|---|---|---|---|---|
| 1 | What sodium-ion offers stationary storage, and what it gives up | overview | none | no | no |
| 2 | Cathode routes and who has chosen which | comparison | 1 | 1 query | yes |
| 3 | Announced capacity against shipped product | reconciliation | 2 | 2 queries | no |
| 4 | Cost against LFP: cell, system, and the lithium price that flips it | quantified comparison | 2, 3 | 2 queries | yes |
| 5 | Where it wins first | use cases | 1, 4 | 1 query | no |
| 6 | What limits scale-up | value chain, bottleneck | 2, 3 | 1 query | no |
| 7 | What would have to be true by 2030 | outlook, risk | 3, 4, 5, 6 | no | yes |

Planned queries: 7. With the 2 already spent, that is the whole budget of 9. No reserve is left for a second attempt on a thin step, so if step 3 or step 4 comes back thin, step 5 gives up its query.

**1. What sodium-ion offers stationary storage, and what it gives up**
- Instruction: energy density, cycle life, cold-temperature behaviour, safety, and resource base, each against LFP and only as far as it matters for a container on the ground. Leave out vehicles. No electrochemistry beyond what explains the trade-offs.
- Quality test: good if each property is tied to a consequence for a storage project; ordinary if it is a list of advantages copied from company material.

**2. Cathode routes and who has chosen which**
- Instruction: layered oxide, polyanion, Prussian blue analogues. For each: what it trades off, and which named companies have committed to it for storage products. Judge which route fits long-life stationary use and why.
- Quality test: good if each company's route is taken from its own product documentation or filings; ordinary if routes are assigned by hearsay. A company whose route cannot be confirmed is listed as unconfirmed.
- Search: `<company> sodium-ion storage cell cathode polyanion layered oxide product specification`, run for the two or three largest players found in the pre-search.

**3. Announced capacity against shipped product**
- Instruction: one table, one row per company: announced capacity, signed supply agreements, product actually shipped, each with its date and source. Three separate columns, never added together. Verify the largest entries first.
- Quality test: good if every "shipped" figure comes from a filing, an audited report or a named customer's confirmation, and everything else is labelled as announced; ordinary if press-release capacity is reported as capacity.
- Search: `钠离子电池 储能 出货量 2026 公告 年报` and `sodium-ion battery plant environmental impact assessment capacity GWh 2026`.

**4. Cost against LFP**
- Instruction: collect cost and price figures and sort them by what they measure (cell or system; cost or price; China or export; which month) and by source rank. Do not average them. State the lithium carbonate price at which each source says the comparison flips. Then judge what can be said today.
- Quality test: good if the disagreement between sources is explained by basis and date; ordinary if one figure is picked and the others dropped. Writing "no reliable public figure at system level" is acceptable if that is what the sources show.
- Search: `钠离子电芯 价格 元/Wh 2026 磷酸铁锂 对比` and `sodium-ion BESS system cost LFP lithium carbonate price break-even 2026`.

**5. Where it wins first**
- Instruction: the applications where a property from step 1 outweighs the cost gap from step 4: cold regions, sites with strict safety limits, others if the evidence shows them. Only cases with an identified project or tender.
- Quality test: good if each use case is backed by a named project; ordinary if it is a list of plausible markets.
- Search: `sodium-ion energy storage project commissioned 2026 MWh cold climate tender`.

**6. What limits scale-up**
- Instruction: the materials and equipment that are specific to sodium-ion (hard-carbon anode, cathode precursors) and whether existing lithium-ion lines can be converted. Who supplies them and whether supply is a constraint.
- Quality test: good if a bottleneck is shown by a price, a lead time or a supplier count; ordinary if it is asserted.
- Search: `硬碳负极 产能 2026 钠离子 供应商 扩产 公告`.

**7. What would have to be true by 2030**
- Instruction: from steps 3 to 6, the conditions under which sodium-ion takes a durable share of stationary storage, and the two or three ways the mainstream expectation could be wrong. No market-size forecast.
- Quality test: good if each condition can be checked later against a public figure; ordinary if it is an outlook paragraph.
- Written without search, from the steps above. The step will say so.

## What happens next

The plan above is what the person sees. They might say: "drop step 6, I care more about who the customers are". Step 6 would be replaced, its query reassigned, and step 7's dependencies updated. Then execution starts at step 1.

## Sources returned by the pre-search

Search summaries only; pages were not opened at this stage. Listed so the two queries can be rerun and compared.

- pv magazine, 2026-11-13, "Sodium-ion batteries close gap with lithium-ion as utility-scale storage opportunities grow": https://www.pv-magazine.com/2026/11/13/sodium-ion-batteries-close-gap-with-lithium-ion-as-utility-scale-storage-opportunities-grow/
- The Driven, 2026-11-13, "Sodium-ion batteries gain ground with more than 70 GWh in supply deals": https://thedriven.io/2026/11/13/sodium-ion-batteries-gain-ground-with-more-than-70-gwh-in-supply-deals/
- Electrek, 2026-04-27, on a CATL sodium-ion supply agreement: https://electrek.co/2026/04/27/catl-sodium-ion-battery-60gwh-energy-storage-deal/
- pv magazine, 2026-09-08, on HiNa Battery's partnership in South Korea: https://www.pv-magazine.com/2026/09/08/hina-battery-scales-korean-sodium-ion-partnership-from-15-mwh-to-10-gwh/
- Battery Technology, on CBAK and HiTHIUM: https://www.batterytechonline.com/battery-news/sodium-ion-battery-production-scales-up-as-cbak-and-hithium-target-2027-commercial-deployment
- Energy-Storage.News, on CATL in Eastern Europe and ESS Tech in the US: https://www.energy-storage.news/sodium-ion-bess-catl-in-2gwh-eastern-europe-collaboration-ess-inc-signs-loi-for-500mwh-of-us-deployments/
- Wood Mackenzie press release, "Sodium-ion batteries establish a foothold as a lithium alternative": https://www.woodmac.com/press-releases/sodium-ion-batteries-establish-a-foothold-as-a-lithium-alternative/
- CRU, "Sodium ion battery technology gains traction in 2026": https://www.crugroup.com/en/communities/thought-leadership/2026/Sodium-ion-battery-technology-gains-traction-in-2026
- CRU, "Opportunities arise for Na-ion BESS in data centres": https://www.crugroup.com/en/communities/thought-leadership/2026/opportunities-arise-for-na-ion-bess-in-data-centres/
- Mysteel, "Sodium-ion battery cost analysis and scalability barriers": https://www.mysteel.net/analysis/5138261-sodium-ion-battery-cost-analysis-and-scalability-barriers
- CarNewsChina, 2026-06-09, on a cost-parity report: https://carnewschina.com/2026/06/09/sodium-ion-batteries-to-reach-cost-parity-with-lithium-by-late-2026-report-says/
