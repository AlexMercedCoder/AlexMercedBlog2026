---
title: "AI and Water: What the Numbers Say, What They Hide, and Where the Real Risks Live"
description: "Viral AI water numbers differ a thousandfold. A data engineer separates withdrawal from consumption, national totals from local strain, and hype from risk."
date: 2026-12-08T09:00:00Z
tags: ["AI Infrastructure", "Data Centers", "Sustainability", "Water Use", "Data Engineering"]
canonical: https://datalakehousehub.com/blog/ai-and-water-use/
---

> **Cross-posted.** This article's canonical home is [Data Lakehouse Hub](https://datalakehousehub.com/blog/ai-and-water-use/).

Ask ten people how much water AI uses and you will get answers that differ by a factor of a thousand. One person has read that every chatbot conversation drinks a bottle of water. Another has read that a prompt uses five drops. A third has heard that a single data center in Chile needed more water than a whole city, and a fourth has heard that golf courses use more water than every data center in America combined.

Some of those claims are close to right. Some are wrong. Most are right about one thing and silent about another, and that silence is where the arguments start.

I work in data infrastructure. I spend my days on query engines, table formats, and the AI systems that sit on top of them. So I care about this question for two reasons. The first is that the industry I work in depends on public trust, and trust built on bad numbers in either direction does not last. The second is that I think the data on this topic is genuinely interesting once you stop treating it as a culture war prop.

This article tries to give every reader something useful. If you think AI is an environmental disaster, you will find places where the evidence supports you and places where the popular version of your argument falls apart. If you think the water concern is invented, you will find the same thing. I lay out the definitions, the history, the local stories, the efficiency trends, the case for and against AI's long-term benefits, and a scorecard of which claims hold up.

A quick note on my position: I lead developer relations at Dremio, which is part of SAP. Dremio does not build data centers or sell chips, and nothing here depends on my employer's products.

## Start With Three Definitions, or Every Number Will Mislead You

Almost every fight about AI and water comes down to people using the same word for different things. Three distinctions settle most of them.

### Withdrawal versus consumption

**Water withdrawal** is water taken from a river, lake, aquifer, or utility. **Water consumption** is the portion of that withdrawal that does not come back, usually because it evaporated or got built into a product. A power plant with once-through cooling withdraws enormous volumes but returns most of it to the river, warmer. A cooling tower withdraws less but evaporates much of what it takes.

Consumption is usually the number that matters for scarcity, because evaporated water leaves the local system. Withdrawal still matters for infrastructure, since pipes and treatment plants have to be sized for what flows through them. When a headline gives you a giant number, check which one it is. Many of the largest figures in circulation are withdrawals.

### On-site versus off-site

The research community borrows the "scope" language from carbon accounting:

- **Scope 1 (on-site):** water a data center uses directly, mostly for cooling.
- **Scope 2 (off-site):** water consumed at power plants to generate the electricity the data center buys.
- **Scope 3 (supply chain):** water used to make the chips, servers, and buildings.

The gap between these scopes is enormous. Lawrence Berkeley National Laboratory (LBNL), in its 2024 report to Congress, estimated that U.S. data centers directly consumed about 66 billion liters of water in 2023. It estimated that generating their electricity consumed nearly 800 billion liters, about 211 billion gallons. The indirect number is roughly twelve times the direct one. A Congressional Research Service analysis reached the same shape of answer: indirect consumption through electricity made up more than 80 percent of the total.

That gap explains most of the disagreement over per-prompt figures. A researcher who counts power plant water gets a number many times larger than a company that counts only its own cooling towers. Neither is lying. They are measuring different boundaries.

Some experts argue that scope 2 does not belong in a data center's footprint at all. Jonathan Koomey, a longtime researcher on computing energy use, has pointed out that we rarely charge other industries for the water their electricity suppliers consume. Others reply that the electricity exists only because the data center ordered it, so the water belongs on its bill. Both positions are defensible. What is not defensible is comparing a scope 1 number from one source against a scope 1 plus 2 number from another and calling one of them a lie.

### Potable versus non-potable, and stressed versus unstressed

A gallon of treated drinking water in Phoenix in July is not the same resource as a gallon of reclaimed wastewater in Georgia or a gallon of brackish groundwater nobody drinks. Many data centers use municipal drinking water. Amazon, Meta, and Apple have increasingly moved toward treated wastewater for cooling at some sites. Google cools at least one Georgia campus with treated sewage water.

The same goes for location. A liter evaporated from a basin with abundant rainfall has a different consequence than a liter pulled from a depleting aquifer in a drought. National totals erase this distinction. Local stories are mostly about it.

Keep these three axes in mind. Every claim in the rest of this article sits somewhere on them.

## How Data Centers Have Used Water, and How That Has Changed

Data centers convert electricity into heat. Every watt that powers a processor ends up as warmth that has to leave the building, or the hardware fails. Water enters the picture because it is the cheapest way to move a lot of heat.

### The cooling toolbox

Operators choose from a handful of approaches, and each trades water against electricity:

- **Evaporative cooling (cooling towers or adiabatic systems):** warm water or air passes over a wet surface, some water evaporates, and evaporation carries heat away. This uses the least electricity and the most water.
- **Air-cooled chillers and dry coolers:** fans and refrigeration cycles reject heat to the air without evaporation. Water use drops close to zero, and electricity use rises, sharply so on hot days.
- **Free cooling with outside air:** in cool climates, operators pull in outside air for much of the year. Low energy and low water, but only where the weather cooperates.
- **Direct-to-chip liquid cooling:** coolant flows through cold plates mounted on the processors themselves. The coolant loop is closed, so it does not consume water by itself. What happens to the heat after it leaves the loop decides the facility's water use.

The trade-off is real and it is not small. Google says water cooling cuts energy use by about 10 percent compared with air cooling at many sites. A recent study of public water systems, led by researchers at UC Riverside and Caltech, cites a Louisiana project where evaporative cooling reduces electricity demand by 25 to 35 percent at exactly the moment the grid hits its summer peak. Since the grid itself consumes water and emits carbon, a "zero water" design is not automatically the greener choice. It moves the burden upstream.

### The efficiency era, 2007 to 2018

The industry's first big efficiency push was about electricity, and water came along for the ride. The common metric is **Power Usage Effectiveness (PUE)**: total facility power divided by the power that reaches IT equipment. A PUE of 2.0 means a facility spends one watt on overhead, mostly cooling, for every watt of computing.

The Uptime Institute has surveyed operators every year since 2007. Its average PUE started at 2.50 in 2007, fell to 1.98 by 2011, and reached 1.58 by 2018. Most of that came from better airflow, warmer allowed operating temperatures, and the shift from small corporate server rooms to large cloud facilities. Then progress stalled. The survey average has held between roughly 1.54 and 1.59 since 2020, and the 2026 survey put it at 1.52.

That flat average hides a split. The newest large facilities run far better than the old ones, and the average drags because the installed base turns over slowly. Hyperscale sites report PUE figures around 1.1.

The parallel water metric is **Water Usage Effectiveness (WUE)**: liters of on-site water per kilowatt-hour of IT energy. Microsoft says it improved its WUE by nearly 90 percent from its first-generation facilities in the early 2000s. Few operators were even measuring water for most of this period. As recently as 2024, Uptime found that only 41 percent of operators tracked water use for sustainability purposes.

### The AI era, 2019 to now

Then the curve bent. LBNL estimates that U.S. data center electricity use nearly tripled between 2016 and 2023, reaching about 4.4 percent of national consumption. Direct water consumption followed: from about 21.2 billion liters in 2014 to about 66 billion liters in 2023, roughly a tripling. Hyperscale and colocation facilities accounted for 84 percent of the 2023 figure.

The forecasts get steeper from there. LBNL projects that hyperscale data centers alone will consume between 16 and 33 billion gallons of water a year by 2028, and that data centers will use between 6.7 and 12 percent of U.S. electricity that year. Its 2025 update puts 2030 U.S. data center electricity at 649 terawatt-hours (TWh) in the reference case, with scenarios from 521 to 843 TWh. Globally, the International Energy Agency (IEA) estimated data centers used about 415 TWh in 2024, roughly 1.5 percent of world electricity, and projects about 945 TWh by 2030.

Corporate disclosures show the same direction. Google reported that its water consumption rose 28 percent in 2024 to about 8.1 billion gallons. In 2025 it rose another 34 percent, to 10.9 billion gallons, while the company's electricity use grew 37 percent.

AI changed the physical design too. Modern AI accelerators pack so much heat into a rack that air alone struggles to remove it. That pushed the industry toward direct-to-chip liquid cooling, which is the main reason the efficiency story in the next sections has some genuine good news in it.

So the honest summary of the history is this. Water use per unit of computing fell for fifteen years. Total water use rose anyway, and AI sharply accelerated the rise after 2020. Both statements are true at the same time.

## Reading a Per-Prompt Number Without Getting Fooled

Per-prompt figures get the most attention, so it helps to know how they are built. Here are the main public ones:

- **Google (August 2025):** the median Gemini Apps text prompt uses 0.24 watt-hours (Wh) of energy and 0.26 milliliters of water, about five drops. Google also reported that the energy per median prompt fell 33-fold over the prior twelve months. The water figure counts on-site cooling only and applies Google's 2024 fleetwide average WUE.
- **OpenAI (June 2025):** Sam Altman wrote that an average ChatGPT query uses about 0.34 Wh and 0.000085 gallons of water, roughly one-fifteenth of a teaspoon. He did not publish a methodology or define "average."
- **UC Riverside (2023 to 2026):** Shaolei Ren's group produced the early estimates that fed the "bottle of water" headlines. Their newer estimate, reported by The Atlantic in 2026, puts a GPT-4 prompt at about 15 milliliters, with about 5 milliliters of that inside the data center. The rest is power plant water.

These figures look contradictory. They mostly are not. You can reproduce the whole spread with one small model and four inputs. Here is a sketch in Python:

```python
from dataclasses import dataclass

@dataclass
class Site:
    name: str
    pue: float       # total facility energy / IT energy
    wue_site: float  # liters evaporated on site per kWh of IT energy
    ewif: float      # liters consumed at power plants per kWh delivered

def water_per_prompt_ml(energy_wh: float, site: Site) -> dict:
    facility_kwh = energy_wh / 1000           # energy billed to the prompt
    it_kwh = facility_kwh / site.pue          # share that reached the chips
    onsite_ml = it_kwh * site.wue_site * 1000
    offsite_ml = facility_kwh * site.ewif * 1000
    return {
        "site": site.name,
        "onsite_ml": round(onsite_ml, 2),
        "offsite_ml": round(offsite_ml, 2),
        "total_ml": round(onsite_ml + offsite_ml, 2),
    }

sites = [
    Site("closed loop, dry heat rejection", pue=1.25, wue_site=0.0, ewif=4.52),
    Site("mixed cooling, mild climate",      pue=1.30, wue_site=0.5, ewif=4.52),
    Site("evaporative, hot dry summer",      pue=1.15, wue_site=2.0, ewif=4.52),
]

for prompt_wh in (0.3, 3.0):   # a short chat reply vs. a long reasoning task
    for s in sites:
        print(prompt_wh, water_per_prompt_ml(prompt_wh, s))
```

Walk through what each piece does.

The `Site` class holds the three facts that decide a facility's water profile. `pue` converts the energy billed to a prompt into the energy that reached the chips, since WUE is defined against IT energy. `wue_site` is on-site evaporation per IT kilowatt-hour. `ewif` is the electricity water intensity factor: how many liters the grid evaporates to deliver one kilowatt-hour. I used 4.52 liters per kWh because that is the 2023 national average LBNL applied in its indirect estimate.

The function does two multiplications. On-site water is IT energy times WUE. Off-site water is total facility energy times the grid factor. The loop runs a short chat reply at 0.3 Wh, close to the Google and OpenAI figures, and a heavier request at 3 Wh, the kind of long reasoning or agentic task that burns through many more tokens.

The site values are illustrative, not measurements of any specific facility. For a sanity check, LBNL's totals imply a U.S. average of roughly 0.4 liters of on-site water per kilowatt-hour of total facility energy in 2023 (66 billion liters over about 176 TWh).

Here is what it prints:

| Scenario | Prompt energy | On-site (mL) | Off-site (mL) | Total (mL) |
|---|---|---|---|---|
| Closed loop, dry heat rejection | 0.3 Wh | 0.00 | 1.36 | 1.36 |
| Mixed cooling, mild climate | 0.3 Wh | 0.12 | 1.36 | 1.47 |
| Evaporative, hot dry summer | 0.3 Wh | 0.52 | 1.36 | 1.88 |
| Closed loop, dry heat rejection | 3.0 Wh | 0.00 | 13.56 | 13.56 |
| Mixed cooling, mild climate | 3.0 Wh | 1.15 | 13.56 | 14.71 |
| Evaporative, hot dry summer | 3.0 Wh | 5.22 | 13.56 | 18.78 |

Three lessons fall out of this toy model.

First, scope dominates. For a short prompt, on-site water lands between zero and half a milliliter, right around Google's five drops. Add the grid and the total roughly triples or more. The "drops versus bottle" fight is mostly a scope fight.

Second, prompt size matters more than cooling design. A tenfold jump in energy per request produces a tenfold jump in water. The heavy-request row lands within a few milliliters of UC Riverside's 15 mL estimate. As reasoning models and agents generate longer outputs, the per-request figure rises even while per-token efficiency improves.

Third, a "zero water" facility is not zero water. The closed-loop rows still carry the grid's water. In real life, dry heat rejection also raises PUE on hot days, which pushes the off-site number up further. This model holds energy constant to keep the arithmetic readable, which flatters the dry-cooled case.

The grid factor varies enormously too. A grid dominated by wind and solar evaporates almost nothing. A grid leaning on hydropower carries large reservoir evaporation losses. A gas or nuclear plant with cooling towers sits in between. Moving a data center from one grid to another changes its true footprint more than any cooling upgrade does.

## Why Data Centers Are Not Equal Neighbors

National averages answer a national question. Water is not a national resource in any practical sense. It is managed by watershed, by aquifer, and by utility. That makes a data center's local impact depend on a set of factors that national figures cannot capture.

### The factors that decide local impact

**Cooling design and climate.** An evaporative facility in a hot desert evaporates far more water per kilowatt-hour than a free-cooled facility in a cool, wet climate. Summer demand runs higher than winter demand everywhere.

**Source water.** A site cooled with reclaimed wastewater competes with almost nobody. A site drawing potable water from a small municipal system competes with households. A site pumping from a stressed aquifer competes with every well owner nearby.

**Utility size.** A facility using one million gallons a day is a rounding error for a big-city utility and a dominant customer for a small-town one. Scale is relative.

**Peak demand, not just average demand.** This is the most underrated factor in the whole debate. The UC Riverside and Caltech study of public water systems measured "peaking factors," the ratio of maximum daily water use to average daily use. Data centers often hit 6 and sometimes exceed 10, while other large water users usually stay well below that. One AI-dedicated facility in Wisconsin requested 0.7 million gallons per day of capacity while averaging about 23,000 gallons per day, a peaking factor above 30. Utilities must build for the peak. A modest annual total can still demand very expensive pipes, wells, and treatment capacity.

The same study estimated that if 2024 water intensity holds, U.S. data centers will need 697 to 1,451 million gallons per day of new water capacity by 2030. For comparison, New York City supplies about 1,000 million gallons per day. The authors value that new capacity at about $10 billion in the baseline, ranging up to $58 billion in a high-growth case. If water intensity falls 10 percent a year, the need drops to 227 to 604 million gallons per day.

**Who pays.** If a company funds the upgrades its demand creates, residents are insulated. If the utility spreads those costs across everyone's rates, residents subsidize the data center. The study notes cases on both sides, including a company that paid $25 million for water and wastewater improvements in Leesburg, Virginia, and a Wisconsin town where a 1.2 million gallon per day request reportedly triggered upgrades costing more than $100 million.

### Four places, four different stories

**The Dalles, Oregon.** Google built its first data center here in 2006. In 2012 it used 12 percent of the city's water. By 2024, Google's three local sites took about a third. The city spent months in 2021 and 2022 fighting The Oregonian in court to keep Google's water use secret as a trade secret, then dropped the case and released the data. The city now plans to draw more water from the Mount Hood National Forest. City officials say the expansion serves general growth, and critics say Google is the obvious driver. This is the clearest U.S. case of a data center becoming the dominant water customer of a small city, and the secrecy did lasting damage to trust.

**Newton County, Georgia.** The New York Times reported in July 2025 that Meta's data center there uses about 10 percent of the county's water, that the county is on track for a water deficit by 2030, and that other developers have requested up to 6 million gallons a day. A nearby couple's well failed after construction began. The nuance matters here. The well complaints center on construction effects and sediment, not on the facility's cooling draw, and Meta commissioned a well study that called a groundwater link unlikely. In September 2026, several families sued Meta, alleging the construction contaminated their water. The case is unresolved. The county-level supply pressure is documented. The cause of the individual well failures is contested.

**Maricopa County, Arizona.** Here the numbers point the other way. Andy Masley, a writer who has spent the past two years checking AI water claims, estimated that data centers in the county used about 905 million gallons in 2025, roughly 0.12 percent of county water use. Golf courses used about 29 billion gallons, about 3.8 percent. He also estimated that data centers generate about 50 times more tax revenue per unit of water than golf courses. Arizona has real water scarcity, but data centers are a small slice of its current demand. The state's large semiconductor fabs are a bigger industrial water story. TSMC's Phoenix campus uses about 4.75 million gallons a day and recycles about 65 percent of its intake.

**Cerrillos, Chile.** Google proposed a data center near Santiago in a region approaching its fifteenth straight year of drought. Local opposition and a court order to reconsider climate impacts on the aquifer stopped the project. The case became famous for a different reason, which I cover in the section on exaggerations. The short version: even after a major correction, the project's permitted maximum water draw was in the same range as the residential water use of a city of about 88,000 people, in a basin under long-term drought stress. Opposition there was rational.

### Texas as a statewide preview

Texas shows what happens when many facilities land in one state at once. The Houston Advanced Research Center (HARC) estimated that Texas data centers consumed about 25 billion gallons in 2025, counting both cooling and power generation. That is about 0.4 percent of statewide water use. HARC projects 29 to 161 billion gallons by 2030, up to 2.7 percent of state use. The Texas Water Development Board cited limited data when it left detailed data center projections out of its state water plan, even as the plan projects supplies falling 10 percent between 2030 and 2080. A few percent of state demand sounds small. Concentrated in a few fast-growing counties with stressed supplies, it is not.

## Overstated or Understated: Both, Depending on the Map

The question of whether AI's water impact is overstated or understated has a defensible answer with two halves, and people on each side of the debate tend to quote only one of them.

### Nationally, the popular version is overstated

At the national level, the numbers are modest. The Information Technology and Innovation Foundation (ITIF) calculated that even after adding the 211 billion gallons of indirect power plant water to direct use, data centers account for less than 1 percent of total U.S. water consumption. Google, which has an obvious interest in the point but cites EPA figures, says U.S. data centers use less than 1 percent of the water Americans put on their lawns each year.

The golf comparison deserves care, because it is both popular and slippery. The Golf Course Superintendents Association of America estimates U.S. courses use about 2.08 billion gallons a day for irrigation. One careful tally of the comparison shows how much the framing matters. Compared against direct data center water only, golf is roughly 24 times larger. Compared against data centers including power plant water, the gap shrinks to roughly two times. Compared against only the AI share of data centers, direct water only, the gap widens past 100 times. The honest version: golf uses more water than data centers today under every accounting, and the margin depends heavily on which scope you choose.

And agriculture dwarfs all of it. Producing a single burger takes more than 400 gallons of water. A cotton T-shirt takes more than 700. On a national ledger, AI's water footprint is a small line item.

### Locally and on infrastructure, it is often understated

Three things keep the local picture from being as calm as the national one.

The first is concentration. The IEA notes that nearly half of U.S. data center capacity sits in five regional clusters. A national share under 1 percent becomes a double-digit share of a small utility's demand in The Dalles or Newton County.

The second is the peaking problem from the previous section. Annual totals understate the strain on pipes, wells, and treatment plants that must be sized for the hottest week of the year.

The third is the trend. Most of the reassuring national comparisons use 2023 data. Direct use tripled in the decade before that. Google's consumption grew 28 percent in 2024 and 34 percent in 2025. Texas projects up to a sixfold increase by 2030. A small number growing fast in specific places is a planning problem, even when it is not a national crisis.

Cornell engineering professor Fengqi You summed up the near term well in an interview with Undark: no nationwide crisis now, but a serious problem in water-stressed places where the buildout concentrates. Koomey's position from the same reporting is the right operating rule: you cannot wave water use away, and each facility needs evaluation in its own context.

### The understatement nobody talks about: disclosure

The single most understated problem is how little data exists. Before 2024, only a minority of operators tracked water at all. Google's site-level reporting in the U.S. came after the fight in The Dalles. Altman's per-query number came without a methodology. Researchers outside the companies have to reverse-engineer water use from permits, utility records, and sustainability reports. A Fortune investigation in 2026 described a Georgia utility discovering two industrial-scale hookups feeding a data center campus after residents complained about low water pressure, and Iowa officials finding 40 unpermitted wells at a data center site in Cedar Rapids in 2025.

When the data is thin, both alarmists and dismissers fill the gap with assumptions. Better disclosure helps every honest side of this argument.

## How to Actually Measure It

This is the part of the topic where my day job becomes relevant. The water question is, at bottom, a data question. Operators already collect meter readings for power and water. The problem is that the readings live in building management systems, utility bills, and spreadsheets that never get joined.

If you run facilities, or you are a regulator or researcher receiving operator data, the analysis is not complicated once the data sits in one queryable place. A good pattern is to land daily meter readings in an Apache Iceberg table, an open table format that any major query engine can read, so the same data serves the operator's dashboard and the regulator's audit without copies. Here is a sketch of the core metrics in standard SQL:

```sql
-- Daily readings per site: energy, water in, water out, source type
-- Table: ops.facility_meter_daily (Apache Iceberg)
-- Columns: site_id, reading_date, it_kwh, facility_kwh,
--          water_withdrawn_l, water_discharged_l, water_source

WITH daily AS (
  SELECT
    site_id,
    reading_date,
    it_kwh,
    facility_kwh,
    water_withdrawn_l,
    water_withdrawn_l - water_discharged_l AS water_consumed_l,
    water_source
  FROM ops.facility_meter_daily
  WHERE reading_date >= DATE '2026-01-01'
),
site_year AS (
  SELECT
    site_id,
    SUM(facility_kwh) / NULLIF(SUM(it_kwh), 0)          AS pue,
    SUM(water_consumed_l) / NULLIF(SUM(it_kwh), 0)      AS wue_l_per_kwh,
    MAX(water_withdrawn_l) / NULLIF(AVG(water_withdrawn_l), 0)
                                                         AS peaking_factor,
    SUM(CASE WHEN water_source = 'potable'
             THEN water_withdrawn_l ELSE 0 END)
      / NULLIF(SUM(water_withdrawn_l), 0)                AS potable_share
  FROM daily
  GROUP BY site_id
)
SELECT
  site_id,
  ROUND(pue, 2)             AS pue,
  ROUND(wue_l_per_kwh, 2)   AS wue,
  ROUND(peaking_factor, 1)  AS peaking_factor,
  ROUND(potable_share, 2)   AS potable_share
FROM site_year
ORDER BY peaking_factor DESC;
```

Here is what each part does and why it matters.

The `daily` common table expression computes consumption as withdrawal minus discharge. That single subtraction is the withdrawal-versus-consumption distinction from the start of this article, made concrete. A site that withdraws a lot but discharges most of it back looks very different from one that evaporates nearly everything.

In `site_year`, the PUE line divides total facility energy by IT energy, the standard definition. The WUE line divides consumed water by IT energy, which matches how the industry defines the metric. `NULLIF` guards against division by zero on days when a meter fails to report.

The peaking factor line is the one most dashboards leave out. It divides the highest single-day withdrawal by the average day. As covered earlier, this is the number a utility engineer cares about, because it decides how large the pipes and treatment plants have to be.

The potable share line answers the first thing residents want to know: how much of this water comes out of the drinking supply. A site running on 90 percent reclaimed water tells a very different story than one running on 90 percent drinking water.

The final `SELECT` sorts by peaking factor, so the sites most likely to strain local infrastructure rise to the top. Add the grid water factor for each site's utility region and you have scope 2 as well.

None of this needs exotic tooling. Any engine that reads Iceberg tables runs it. The hard part is organizational: getting operators to collect these readings consistently and publish them. Several states are now forcing that, which I cover near the end.

## Efficiency: Real Reasons for Optimism, and Their Limits

Chips, models, and facilities are all getting more efficient, and that gives real grounds for optimism. There is also a well-understood reason that efficiency alone has never cut total resource use for a fast-growing technology. Both belong in the answer.

### Better chips and better models

Per-unit efficiency is improving faster in AI than in almost any other field. Google's 33-fold drop in energy per median Gemini prompt over twelve months is the most striking disclosed example. It came from a mix of model architecture changes, better serving software, and newer chips.

Hardware vendors report large gains too, though their figures deserve some skepticism. Nvidia claims its GB300 NVL72 systems deliver about 50 times more tokens per megawatt than its prior Hopper generation. Independent benchmarking from SemiAnalysis, which Nvidia cites, shows smaller but still large gains of 10 to 25 times in performance per watt on specific open models. Even the conservative figure means the same water and energy produce an order of magnitude more output.

Model design matters as much as silicon. Mixture-of-experts models activate only part of their parameters per token. Smaller distilled models handle routine work that once required frontier models. Caching avoids recomputing repeated context. Every one of these cuts energy per useful answer, and since water tracks energy, it cuts water too.

### Better cooling

The cooling story has its clearest wins. Direct-to-chip liquid cooling lets facilities run warmer coolant, which reduces or eliminates the need for evaporation. Microsoft says its design introduced in August 2024 uses zero water for cooling during operation by recirculating water through a closed loop. The company says each such data center avoids more than 125 million liters a year. Pilot sites start in 2026, with broader deployment starting in late 2027. Nvidia projects PUE around 1.1 for its next-generation Vera Rubin rack systems.

Siting choices help as well. Google now describes running watershed health assessments to choose cooling types and limit water use in high-stress locations. It chose air cooling for its data center in Mesa, Arizona. Reclaimed water use is spreading across the industry.

### Better grids

Because most of a data center's water footprint sits at the power plant, the grid's mix is the biggest lever of all. Wind and solar consume almost no water to generate electricity. Every shift from thermal generation with cooling towers toward wind and solar shrinks scope 2 water. That gives the water debate a direct stake in the energy debate.

### The limit: Jevons paradox

In 1865 the economist William Stanley Jevons observed that more efficient steam engines did not reduce Britain's coal use. They increased it, because cheaper power made coal worth using everywhere. Researchers Sasha Luccioni, Emma Strubell, and Kate Crawford applied the same idea to AI in a 2025 paper: efficiency gains lower costs, lower costs expand demand, and total consumption rises.

The data so far supports them. Google cut energy per prompt 33-fold in a year and still saw its total water consumption rise 34 percent and its electricity rise 37 percent in 2025. The IEA projects global data center electricity more than doubling by 2030 even with efficiency gains built into its base case. Per-request improvements are real, and they are being outrun by volume, by longer reasoning outputs, and by agents that issue many requests per task.

There is also an energy-water trade-off inside the efficiency story. A dry-cooled facility saves water on site and draws more power on hot days. If that power comes from a thermal plant, some of the saved water reappears at the power plant, along with extra emissions. A zero-water design in a water-scarce, wind-rich region is a clear win. The same design on a gas-heavy grid in a wet region is a closer call.

And efficient chips have their own footprint. Semiconductor fabs need ultrapure water, and each advanced process node needs more of it. S&P Global found that TSMC's water use per unit rose more than 35 percent after it moved to 16-nanometer processes. A large fab can use up to 10 million gallons of ultrapure water a day. Fabs increasingly recycle, but scope 3 water rises as chip complexity rises.

So the honest verdict on efficiency is this. Per-unit improvement is real, fast, and worth celebrating. It makes each answer cheaper in water and energy. It does not, by itself, bend total demand down. What bends total demand toward sustainability is the combination of efficient hardware, low-water cooling in stressed places, and cleaner grids. Efficiency buys time and headroom. Policy and siting decide how that headroom gets used.

## The Long-Term Case: Environment, Health, and Learning

The strongest pro-AI argument does not deny the footprint. It claims the footprint buys something worth more. That claim deserves a fair hearing, and so does the rebuttal.

### The case for long-term benefit

**Energy and emissions.** The IEA, which is not an industry booster, estimated that wide adoption of existing AI applications in end-use sectors cuts about 1,400 million tonnes of carbon dioxide emissions in 2035. For scale, the agency puts data centers' current indirect emissions at about 180 million tonnes, and projects data center emissions staying under 1.5 percent of energy sector emissions through 2035 in its base case. The applications it lists are practical: finding methane leaks in oil and gas infrastructure, tuning industrial processes, and operating power grids more efficiently. Under wide adoption, the IEA also estimates AI applications in the electricity sector alone save up to $110 billion a year and free up 175 gigawatts of transmission capacity.

**Water itself.** This is the comparison I find most striking. U.S. water systems lose an estimated 6 billion gallons of treated drinking water every day to leaks and main breaks, about 2 trillion gallons a year. Direct U.S. data center consumption in 2023 was about 17 billion gallons for the entire year. Daily leakage from American pipes exceeds annual data center cooling consumption by a wide margin. AI-assisted leak detection, pressure management, and pipe-failure prediction target exactly that loss. Google's flood forecasting now covers more than two billion people in about 150 countries.

**Health.** The MASAI trial in Sweden, a randomized controlled trial with more than 100,000 women published in The Lancet, found AI-supported mammography screening detected 29 percent more cancers without raising false positives, reduced radiologist reading workload by 44 percent, and cut interval cancers (cancers found between screenings, which tend to be more aggressive) by 12 percent. That is a gold-standard result, not a vendor demo. AlphaFold's protein structure predictions earned a share of the 2024 Nobel Prize in Chemistry and now sit underneath a large amount of biology research.

**Education.** A World Bank randomized trial in Edo State, Nigeria, used a GPT-4-based tutor in a six-week after-school program. Students gained 0.31 standard deviations on an assessment covering English, AI knowledge, and digital skills, and 0.23 standard deviations in English specifically. The authors estimated that equals 1.5 to 2 years of typical schooling, which places it among the most cost-effective education interventions they know of.

**Productivity in ordinary work.** On a personal level, I manage my own websites with AI assistance, doing work that previously needed a team of specialists: web developers, copyeditors, and graphic designers. Multiply that kind of change across millions of small operators and the economic value per gallon of water is high. Masley's estimate that Maricopa data centers produce about 50 times more tax revenue per unit of water than golf courses points the same way.

### The case against

The rebuttal is just as serious.

**Potential benefits are not delivered benefits.** The IEA's 1,400-million-tonne figure describes what happens if applications are widely adopted. The data center emissions are happening now. MIT Technology Review compared this pattern to carbon offsets: accept real pollution today in exchange for promised reductions later. Nothing guarantees the promise gets kept, and Jevons effects apply to the applications too. An AI that makes oil extraction cheaper raises emissions.

**AI is not always the best tool.** An Oak Ridge National Laboratory study of leak detection in Atlanta found conventional acoustic detection produced $2.4 million in net benefits, about 50 percent more than an AI-assisted satellite approach over the study period. Water utilities need investment and maintenance more than they need any particular algorithm.

**The education evidence is mixed.** The Nigeria trial was designed with teacher support and structured prompts. A field experiment with about 1,000 high school students in Turkey found that students practicing math with an unrestricted GPT-4 chatbot did worse on the exam than students without AI, and a version prompted to give hints showed no detectable exam advantage. AI helps learning when it is designed to teach and hurts it when it does the work for the student.

**Medical results do not transfer automatically.** The MASAI authors note their trial ran in one country, with one type of mammography machine and one AI system. Those results need replication elsewhere.

**Speed is producing real harm in some places.** The worst current environmental example in AI is about air, not water. Elon Musk's xAI powered its Colossus data center in Memphis with dozens of gas turbines before obtaining air permits, then did the same at a site in Southaven, Mississippi, for its second facility. Mississippi regulators permitted 41 turbines generating 1.2 gigawatts in March 2026, and the NAACP and environmental groups have sued over the unpermitted operation. Reuters reported the turbine fleet is concentrated near Black neighborhoods already burdened by industrial pollution. When the race to build outruns environmental rules, the people nearby pay first.

**Benefits and costs land on different people.** The value of an AI model spreads across the world. The water draw, the turbines, and the rate increases land on specific towns. A global net benefit does not cancel a local harm, and it gives no comfort to a family whose well failed.

My read: the long-term benefit case is strong in specific, measurable domains like screening, forecasting, and grid management, and weak when it becomes a blanket justification for any buildout anywhere. The benefits are an argument for building AI well, not for building it carelessly.

## What Is Exaggerated and What Is Not

With definitions, history, and local context in hand, here is a scorecard of the most common claims.

| Claim | Verdict | Why |
|---|---|---|
| "Every chatbot conversation uses a bottle of water" | Overstated for typical use | A short prompt lands around 1 to 2 mL counting grid water. Long reasoning or agent tasks land in the 10 to 20 mL range. A 500 mL bottle needs dozens of heavy requests. |
| "A prompt uses five drops of water" | Accurate but narrow | True for Google's median short text prompt, on-site water only. It excludes power plant water and heavier requests. |
| "A Chilean data center needed 1,000 times a city's water" | False | A unit error in a government document. Corrected by the author in December 2025. |
| "Golf courses use more water than data centers" | True, margin varies | About 24 times more on direct water. About 2 times more when power plant water counts. |
| "AI water use is a hoax" | Overstated | National share is small. Local strain, peak capacity costs, and secrecy are documented. |
| "Data centers are draining towns dry" | Overstated as a general claim | The Dalles and Newton County show real pressure. Most U.S. facilities are a small share of local supply. |
| "Zero-water data centers solve it" | Partly true | They remove on-site evaporation. Grid water remains, and dry cooling raises power draw on hot days. |
| "Efficiency will fix it" | Incomplete | Per-prompt energy fell 33-fold at Google in a year while its total water use kept climbing. |

### The most famous error

The Cerrillos case deserves its own paragraph because it shows how water errors happen. In her 2025 bestseller *Empire of AI*, journalist Karen Hao wrote that Google's proposed Chilean data center needed more than 1,000 times the water of the town's entire population. Masley traced the figure to a government document that reported residential water use in liters when the numbers were in cubic meters, an error of exactly 1,000. Hao publicly acknowledged the mistake in November 2025 and issued corrections in December, including a second fix to a paragraph about AI's projected global water use that blurred withdrawal and consumption.

Her corrected text says the data center, at Google's permitted maximum of 169 liters per second, uses slightly more water in a year than Cerrillos residents. Masley, working from different assumptions about actual rather than permitted use, puts it closer to a fifth of the city's use and about 3 percent of the municipal system. Both versions describe a large industrial user in a drought-stricken basin. Neither resembles 1,000 times a city.

Two lessons come out of it. Water figures are easy to get wrong by orders of magnitude, because units like liters, cubic meters, and acre-feet differ by large factors and documents mislabel them. And the correction did not make the underlying concern vanish. It made the concern the right size.

### Exaggerations in the other direction

Dismissive claims have their own problems. Calling the issue a "hoax" ignores the peak capacity costs utilities face, which the UC Riverside and Caltech study values in the billions. Quoting only scope 1 per-prompt figures hides the grid water that makes up most of the footprint. Pointing at national averages ignores that facilities cluster. And per-prompt figures from companies without published methods, like the one-fifteenth of a teaspoon figure, deserve the same skepticism as any unsourced activist number.

The pattern is the same on both sides. Each camp picks the scope, the geography, and the year that flatter its conclusion. The fix is the same too: state the scope, the place, and the date with every number.

## Where This Is Heading

The policy response is arriving at the state level. The National Conference of State Legislatures counted roughly 100 bills and resolutions in 39 states in 2026 addressing data center water use, most of them focused on reporting and disclosure. The federal Environmental Protection Agency said in June 2026 that it will not set national standards for data centers, which leaves states in charge.

California moved furthest. In September 2026, Governor Gavin Newsom signed seven bills covering data center water, energy, and land use. AB 2619 ties water use reporting to business licensing, and the package requires proposed data centers to give local governments and water suppliers information on water use, supply, efficiency, and drought planning, with the data center paying for any needed supply upgrades. Utah's HB 76 took effect July 1, 2026. It requires large new data centers that intend to draw 75 acre-feet or more per year to notify the state before construction and report water use annually.

Companies are moving too, partly in response to public pressure. Gallup survey data shows more than 70 percent of Americans oppose data center construction near them, with environmental resource impacts driving the opposition for half of those respondents. Google committed in June 2026 to replenish 120 percent of the water it consumes at its data center sites by 2030, backed by 165 projects across 97 watersheds that replenished about 7.7 billion gallons in 2025. Replenishment is worth watching closely. Restoring a wetland in one part of a watershed does not refill a specific aquifer that a specific town depends on, so the location of each project matters as much as the total.

The technical direction is clear: liquid cooling, warmer operating temperatures, reclaimed water, and siting based on watershed stress. The open question is whether disclosure and planning keep pace with construction. If they do, AI's water footprint stays a manageable industrial planning issue. If they do not, more towns will learn what their data center uses only after their utility runs short.

## Conclusion

Here is the shortest fair summary I can give.

Data centers used water long before AI, and they got much more efficient per unit of computing between 2007 and 2018. AI reversed the total trend. U.S. direct use roughly tripled from 2014 to 2023, and the large operators are still growing their water consumption by double-digit percentages each year.

Nationally, the footprint is small, well under 1 percent of U.S. water consumption even with power plant water counted. Viral claims of bottles per chat and cities drained dry are mostly exaggerations, and at least one famous figure was off by a factor of 1,000.

Locally, the picture is more serious than national averages suggest. Clustering, high peaking factors, small utilities, stressed aquifers, and corporate secrecy have produced real conflicts. The right unit of analysis is the watershed and the utility, not the country.

Efficiency gains are real and fast, and they have not reduced total demand. They make each answer cheaper, which grows the number of answers. Low-water cooling, cleaner grids, and smart siting are what turn efficiency into actual relief.

AI's long-term benefits are measurable in some domains, from cancer screening to tutoring to grid management, and speculative in others. They justify building AI carefully. They do not excuse building it carelessly.

If you take one habit from this article, make it this: whenever you see a water number about AI, ask which scope it counts, which place it describes, and which year it comes from. Those three questions will protect you from the hype on both sides.

## Keep Going

If this piece was useful, I have written a lot more about AI and its effect on the world beyond the data center. My book on AI and labor economics, available at [https://a.co/d/06SeOKw8](https://a.co/d/06SeOKw8), covers what AI means for jobs and the economics of work. You can find every book I have written, across lakehouse architecture, Apache Iceberg, Apache Polaris, and AI, at [books.alexmerced.com](https://books.alexmerced.com).
