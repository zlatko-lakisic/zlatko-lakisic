---
title: "AI Enablement: Power, data, and proof"
description: "What New York's public power system reveals about the infrastructure behind enterprise AI."
---

<div class="whitepaper-toolbar" id="whitepaper-listen">
  <div class="whitepaper-toolbar__listen">
    <span class="whitepaper-toolbar__label">Listen</span>
    <audio class="whitepaper-audio" controls preload="metadata" src="../assets/white-papers/ai-enablement/ai-enablement-v0.3-narration.mp3">
      Your browser does not support audio playback.
    </audio>
    <span class="whitepaper-toolbar__status" data-listen-status></span>
  </div>
  <div class="whitepaper-toolbar__actions">
    <a class="whitepaper-download" href="https://github.com/zlatko-lakisic/white-papers-ai-enablement/raw/main/AI-ENABLEMENT_WhitePaper_v0.3.pdf" download="AI-ENABLEMENT_WhitePaper_v0.3.pdf">Download PDF (v0.3)</a>
    <a href="https://github.com/zlatko-lakisic/white-papers-ai-enablement">Public release repo</a>
  </div>
</div>

# AI Enablement: Power, data, and proof

<p class="whitepaper-skip-listen whitepaper-subtitle"><em>What New York's public power system reveals about the infrastructure behind enterprise AI</em></p>

<div id="whitepaper-content" markdown="1">

<figure class="whitepaper-cover">
<img src="../assets/white-papers/ai-enablement/hero.webp" alt="A hydro dam at dusk, with transmission lines and a fiber line running toward a city and a data center along the way" />
</figure>

## TABLE OF CONTENTS

1. [Executive summary](#executive-summary)
2. [1. Massena: a century of turning power into industry](#massena-a-century-of-turning-power-into-industry)
3. [2. Power: can you run it?](#power-can-you-run-it)
4. [3. Data: can you use it?](#data-can-you-use-it)
5. [4. Proof: can you show value?](#proof-can-you-show-value)
6. [5. What the evidence requires, and six lessons](#what-the-evidence-requires-and-six-lessons)
7. [6. The national dimension: reliable, accountable power for American AI](#the-national-dimension-reliable-accountable-power-for-american-ai)
8. [7. A framework and a roadmap](#a-framework-and-a-roadmap)
9. [8. Seven questions for the executive team](#seven-questions-for-the-executive-team)
10. [References](#references)
11. [Appendix A. Evidence and method](#appendix-a-evidence-and-method)
12. [Appendix B. Figure specifications](#appendix-b-figure-specifications)

## Executive summary {#executive-summary}

For more than a century, Massena, New York, has followed one rule: cheap, reliable power attracts the industries that use the most of it. Aluminum came first, in 1903. Bitcoin mining followed in 2018, in a closed smelter. In 2026, Alcoa agreed to sell part of that smelter site to a data center developer [1](#ref-1) [2](#ref-2) [3](#ref-3). The technology changed each time. The dependency did not.

That history is a useful lens on enterprise AI, because AI depends on three systems that most AI strategies treat separately:

- **Power: can you run it?** Electricity, transmission, data center space, cooling, and connectivity.
- **Data: can you use it?** Operational data that is connected, trusted, governed, and ready for models.
- **Proof: can you show value?** AI that is in production, measured against a baseline, and repeatable.

These are dependencies, not parallel workstreams. Capable models fail without usable data. Usable data goes nowhere without capacity to run on. And both stall without measured results.

The evidence shows strain on all three. Global spending across the AI ecosystem is forecast at about $2.67 trillion in 2026 [4](#ref-4), yet only 37 percent of organizations in McKinsey's 2026 survey report any enterprise-level EBIT impact from AI, and the share of high performers has stayed at about 6 percent [5](#ref-5). Physical limits are now visible. Texas received about 474 GW of requests to connect new loads, more than five times its record peak, and paused data center approvals in August 2026 for an audit [6](#ref-6). Some AI hardware already sits in warehouses waiting for power [7](#ref-7).

The New York Power Authority (NYPA) sits on both sides of this problem. It supplies the power AI consumes (infrastructure for AI) and applies analytics and AI to its own plants and lines (AI for infrastructure). Its public record offers six lessons for any enterprise:

1. **Secure the physical foundation.** Treat power, capacity, and cooling as AI dependencies with dates and contracts.
2. **Build the data architecture, not just the network.** Connectivity is necessary but is not data readiness.
3. **Buy proven, then prove the operating model.** A mature product still needs a baseline, an owner, and measured results.
4. **Design for the quantum era now.** Data and equipment bought today must stay secure for decades.
5. **Earn the social license.** Large computing loads now face public terms on cost, jobs, and resources.
6. **Govern your dependencies.** Sovereignty means control of what you depend on, not owning everything.

The paper closes with a four-capability framework, a maturity model, a two-track roadmap, and seven questions for the executive team.

## 1. Massena: a century of turning power into industry {#massena-a-century-of-turning-power-into-industry}

### Three eras on one river

Aluminum production began at Massena in 1903, drawn by a new power canal; Alcoa describes the plant as the oldest continuously operating aluminum smelter in the world [1](#ref-1). In 1958 the St. Lawrence-FDR power project entered service. Alcoa became its first industrial power customer, and Reynolds Metals built a second smelter nearby, later known as Alcoa East [8](#ref-8).

The second smelter, Massena East, closed in 2014 [3](#ref-3). In 2018, Coinmint began bitcoin mining in the former Massena East facility, on a site it described as 1,300 acres and 435 MW [2](#ref-2). In October 2026, Alcoa signed definitive agreements to sell portions of Massena East to an unnamed data center developer for up to $315 million [3](#ref-3). Closing is expected within six months, the initial payment depends on approved data center capacity, and the remaining payments are tied to commissioning over up to seven years [3](#ref-3) [9](#ref-9).

<figure class="whitepaper-figure">
<img src="../assets/white-papers/ai-enablement/fig01-massena-timeline.webp" alt="Three eras at Massena" />
<figcaption>Figure 1: Three eras of power-hungry industry at Massena. Aluminum (1903), bitcoin mining (2018), and a pending data center sale (2026), all drawn by St. Lawrence hydropower. The 2026 sale had not closed at the time of writing. Sources: <a href="#ref-1">1</a> <a href="#ref-8">8</a> <a href="#ref-2">2</a> <a href="#ref-3">3</a>.</figcaption>
</figure>

### Three assets, not one story

Public reporting often blends three separate assets. They have different owners, contracts, and status:

| Asset | What the public record shows | Status |
| --- | --- | --- |
| Alcoa's operating Massena smelter | 240 MW of NYPA hydropower through 2036 under a 2025 contract | Operating [10](#ref-10) |
| Former Massena East smelter, Coinmint site | Bitcoin mining since 2018 in the former facility | Operating; current load not public [2](#ref-2) [11](#ref-11) |
| Portions of Massena East under sale agreement | Up to $315 million; buyer not named; Bloomberg reported talks with New York Digital Investment Group in April 2026 | Pending closing [3](#ref-3) [9](#ref-9) |

Public sources do not say whether the proposed data center would serve AI, cloud computing, or mining, or whether it would receive NYPA hydropower allocations.

### Coinmint: what happens without terms

Coinmint is not an AI deployment and not a NYPA program. It is useful as a cautionary case: a large computing load that arrived on cheap power without published commitments on jobs, flexibility, or cost.

- **Few jobs.** A 2019 report counted about 80 workers at the site [12](#ref-12), compared with the roughly 500 jobs tied to Alcoa's 2025 power contract [10](#ref-10).
- **Load that can leave.** More than 110 MW of hosted mining was vacated at the end of 2024 as customers did not renew, according to a mining industry outlet [11](#ref-11).
- **Rate concerns.** Residents have linked crypto mining to higher electric rates; local officials say safeguards are in place [13](#ref-13).

Each of these problems maps to a lesson later in this paper. The point is not that large computing loads are bad. It is that a load arriving without terms creates risk for the host, the grid, and the community.

### Why NYPA: both sides of the AI equation

NYPA is the largest state public power organization in the United States and owns about one-third of New York's transmission backbone [14](#ref-14). Its public record shows it as a supplier of the power AI needs and as an adopter of analytics and AI in its own operations. The table separates what exists today from what is planned or mandated.

| What NYPA holds | Key figure | Status | Source |
| --- | --- | --- | --- |
| St. Lawrence-FDR hydro, Massena | 16 units, 820,800 kW (7,126.8 GWh in 2023); license to 2053 | In service | [15](#ref-15) [16](#ref-16) [17](#ref-17) |
| Preservation Power | 490 MW of St. Lawrence hydro reserved for North Country businesses | In service | [18](#ref-18) |
| Smart Path Connect | About 100 miles rebuilt to 345 kV; unlocks about 1,000 MW of upstate clean power | Completed 2026 | [19](#ref-19) [20](#ref-20) |
| Communications backbone | Fiber across about 1,400 circuit miles of transmission and to 16 generating facilities | Built; completion date not public | [21](#ref-21) [22](#ref-22) [23](#ref-23) |
| Champlain Hudson Power Express | 1,250 MW of Quebec hydro into NYPA's Astoria Annex substation in Queens | In service | [24](#ref-24) |
| Renewables and storage | About 5.5 GW in an approved strategic plan, with most storage in New York City and Westchester | Planned | [25](#ref-25) |
| Advanced nuclear | A mandate for at least 1 GW; 10 developer-integrators qualified in November 2026 | Mandated; no project selected | [26](#ref-26) [27](#ref-27) |
| Grid AI research | Collaborator on GridFM, a federal Genesis Mission grid model project | Research | [28](#ref-28) |

<figure class="whitepaper-figure">
<img src="../assets/white-papers/ai-enablement/fig02-nypa-assets.webp" alt="Existing assets and future plans" />
<figcaption>Figure 2: Existing assets and future plans, shown separately. Solid icons mark infrastructure in service; outlined icons mark planned or mandated capacity. A conceptual view, not a map. Sources as in the table above.</figcaption>
</figure>

### The thesis: power, data, proof

The Massena story and NYPA's record point to one argument. AI value depends on three linked systems:

| System | Question | What it covers |
| --- | --- | --- |
| Power | Can you run it? | Generation, transmission, interconnection, data center space, cooling, network capacity, hardware |
| Data | Can you use it? | Integration, quality, asset identity, metadata, governance, security, IT and OT boundaries |
| Proof | Can you show value? | Production use, baselines, measured outcomes, cost, human accountability, repeatability |

<figure class="whitepaper-figure">
<img src="../assets/white-papers/ai-enablement/fig03-power-data-proof.webp" alt="Power data and proof" />
<figcaption>Figure 3: Power, data, and proof are dependencies. Each layer limits the one above it. Author's framework.</figcaption>
</figure>

The rest of the paper takes each system in turn, then turns the evidence into requirements, lessons, a framework, and a roadmap.

## 2. Power: can you run it? {#power-can-you-run-it}

### Spending is rising faster than results

Gartner forecasts worldwide AI spending of about $1.79 trillion in 2025, $2.67 trillion in 2026, and $3.64 trillion in 2027 [4](#ref-4). These figures cover the whole AI ecosystem, including technology providers building infrastructure, not only enterprise AI budgets. More than half is infrastructure: servers, chips, networks, and the data centers that hold them [4](#ref-4). The forecast also moves quickly: in January 2026, Gartner put 2026 spending at about $2.5 trillion [29](#ref-29). These are forecasts, not realized spending.

<figure class="whitepaper-figure">
<img src="../assets/white-papers/ai-enablement/fig04-ai-spending.webp" alt="Forecast AI spending" />
<figcaption>Figure 4: Forecast AI spending is growing about 50 percent a year, led by infrastructure. Worldwide AI spending across the ecosystem and AI infrastructure spending, 2025 to 2027, in US dollars. Forecast values. Source: Gartner, September 2026 <a href="#ref-4">4</a>.</figcaption>
</figure>

### Demand is doubling

The IEA estimates data centers used about 415 TWh in 2024, roughly 1.5 percent of global electricity, and projects about 945 TWh by 2030 in its base case, with a 2035 range of 700 to 1,700 TWh [30](#ref-30). A 2026 update reports about 485 TWh in 2025 and about 950 TWh in 2030 [31](#ref-31). In the United States, Lawrence Berkeley National Laboratory (LBNL) estimated data centers used 4.4 percent of electricity in 2023 and could use 6.7 to 12 percent by 2028 [32](#ref-32), and 9.5 to 15.3 percent by 2030 in a 2025 update [33](#ref-33).

These figures cover all data centers, not only AI workloads. AI is a growing share of that demand, but not every new data center megawatt is an AI megawatt.

<figure class="whitepaper-figure">
<img src="../assets/white-papers/ai-enablement/fig05-dc-electricity.webp" alt="Data center electricity demand" />
<figcaption>Figure 5: Data center electricity demand roughly doubles this decade. Left: global data center use, 2024 estimate and 2030 base case, with the 2035 scenario range (IEA). Right: US data center share of electricity, 2023 estimate and 2028 and 2030 projected ranges (LBNL). All data centers, not AI alone. Sources: <a href="#ref-30">30</a> <a href="#ref-32">32</a> <a href="#ref-33">33</a>.</figcaption>
</figure>

### The constraint is already here

**Requests to connect far exceed what grids can serve.** On August 3, 2026, the Texas governor directed state regulators and ERCOT, the state grid operator, to audit every data center seeking a grid connection before any project moves forward. The directive said ERCOT was considering about 474 GW of connection requests, more than five times the state's record peak, and that about 90 percent came from data centers [6](#ref-6). ERCOT's record peak is 91,134 MW, set on July 22, 2026 [34](#ref-34). The queue grew from about 63 GW at the end of 2024 to about 226 GW in November 2025 [35](#ref-35). ERCOT postponed its first cluster study after the directive; before the pause, it expected the transmission plan for that cluster in late 2027 [36](#ref-36), and projects in later clusters may wait years for new transmission [37](#ref-37).

<figure class="whitepaper-figure">
<img src="../assets/white-papers/ai-enablement/fig06-texas-queue.webp" alt="Connection requests versus peak" />
<figcaption>Figure 6: Requests to connect are not demand. ERCOT large load connection requests at three dates, against the record Texas peak. Requests include speculative and duplicate filings; they show pressure on the grid, not a forecast of load. Sources: <a href="#ref-35">35</a> <a href="#ref-6">6</a> <a href="#ref-34">34</a>.</figcaption>
</figure>

Texas is not alone. In Northern Virginia, the local utility has seen lead times of three to five years to energize large new campuses [38](#ref-38). In Santa Clara, California, data centers totaling nearly 100 MW could sit empty for years waiting for power [39](#ref-39). Goldman Sachs expects only about half of the data center capacity scheduled for the next one to two years to come online on time [36](#ref-36).

**Chips arrive before power does.** Microsoft's chief executive said in late 2025 that the company may have "a bunch of chips sitting in inventory that I can't plug in" because it lacked powered buildings [40](#ref-40). In October 2026, Business Insider reported from internal emails that Amazon expected about $5 billion of Nvidia GB300 server racks in August under an early receipt process, with about $3 billion more each month, and that some racks were stored in warehouses because sites lacked power [7](#ref-7). Idle hardware carries its full cost and returns nothing.

### Available is not deliverable

A region can have ample generation and still be unable to serve a new load. The binding limits are often transmission, interconnection studies, substations, and equipment. That is why New York built Smart Path Connect to move about 1,000 MW of upstate clean power that the old lines could not carry [19](#ref-19), and why Texas's problem is a queue, not a lack of power plants alone.

### Flexibility is an asset

Not every AI workload must run at every moment. Model training, batch inference, and background processing can often shift in time or place; real-time and safety-critical inference cannot. A Duke University study estimated that the 22 largest US balancing authorities, serving 95 percent of load, could absorb about 76 GW of new load if it could be curtailed 0.25 percent of the time, and about 126 GW at 1 percent [41](#ref-41). ERCOT has considered faster connection for large loads that agree to reduce grid use during stressed conditions [42](#ref-42). Energy-aware workload scheduling turns flexibility into a faster path to power.

### Water is the second constraint

LBNL estimated that US data centers consumed about 17 billion gallons of water directly for cooling in 2023, and about 211 billion gallons indirectly through the electricity they used [43](#ref-43). Cooling design, climate, and power source change these numbers a great deal, so water belongs in site and vendor decisions alongside power.

### What this means for an enterprise

Most enterprises will never build a substation. The same constraints reach them through their providers. The author translates the utility's decisions into enterprise terms:

| A utility secures | An enterprise should secure |
| --- | --- |
| Generation and transmission | Cloud region or colocation capacity, with dates and power terms in the contract |
| Interconnection years ahead | Hardware delivery matched to powered, cooled space |
| A price for large loads | A cost per workload or per inference, including power pass-through |
| Curtailable load | Workloads classified by urgency, with training and batch jobs that can shift |
| Water rights and cooling | Provider disclosure of water use and cooling design |

## 3. Data: can you use it? {#data-can-you-use-it}

### NYPA built the network first

NYPA announced its Communications Backbone Program in 2017 to install fiber across its transmission lines and to all 16 generating facilities [21](#ref-21). Trustees approved $52 million for the final construction phase in 2020 [22](#ref-22), and the network later served as the middle mile for New York's first ConnectALL municipal broadband network [44](#ref-44). Over the same period, NYPA built enterprise-wide predictive monitoring of its plants and, later, its transmission assets [45](#ref-45) [46](#ref-46).

### Connectivity is not data readiness

A fiber network moves data. It does not make data usable. An organization can have excellent connectivity and still have fragmented data. Making data ready for AI requires:

- consistent asset identity across systems;
- data quality rules and ownership;
- integration and real-time ingestion;
- shared meaning (metadata and common data models);
- secure, governed access across IT and OT boundaries;
- datasets prepared for models, with lineage.

In a typical utility, operational data sits in control systems, historians, asset management, and geographic systems, each with different security and availability rules. A typical enterprise faces the same problem across ERP, CRM, document stores, operational systems, and external data.

### The missing layer

<figure class="whitepaper-figure">
<img src="../assets/white-papers/ai-enablement/fig07-data-architecture.webp" alt="The operational data layer" />
<figcaption>Figure 7: The operational data layer connects infrastructure to intelligence. Four layers: physical infrastructure, operational data, intelligence, and outcomes. Author's architecture.</figcaption>
</figure>

| Layer | Contents | Typical gap |
| --- | --- | --- |
| Physical infrastructure | Plants, lines, sensors, networks, fiber | Usually the most mature |
| Operational data | Integration, historians, streaming, asset identity, metadata, governance, security | Often the weakest link |
| Intelligence | Analytics, machine learning, optimization, forecasting, generative AI | Pilots without data stall |
| Outcomes | Reliability, efficiency, capacity, safety, cost | Rarely measured end to end |

The fiber spine solved the first layer. The second layer is where most enterprises, utility or not, still have work to do.

## 4. Proof: can you show value? {#proof-can-you-show-value}

### Use is up; value is flat

McKinsey's 2026 survey found that nearly nine in ten respondents use AI, 44 percent are scaling it across the enterprise (up from 38 percent a year earlier), and 37 percent report any enterprise-level EBIT impact [5](#ref-5). The share of AI high performers stayed at about 6 percent, unchanged from 2025 [5](#ref-5). In 2025, 39 percent reported EBIT impact [47](#ref-47). AI operating costs now constrain use for about one in five organizations [5](#ref-5). These are survey responses, not audited financial results.

<figure class="whitepaper-figure">
<img src="../assets/white-papers/ai-enablement/fig08-adoption-value.webp" alt="Scaling versus value" />
<figcaption>Figure 8: Scaling is rising; value is not. Share of respondents, McKinsey global surveys, 2025 and 2026. Self-reported measures from separate questions, not stages of one funnel. Sources: <a href="#ref-47">47</a> <a href="#ref-5">5</a>.</figcaption>
</figure>

For agentic AI, Gartner predicts that more than 40 percent of projects will be canceled by the end of 2027 because of rising costs, unclear business value, or weak risk controls, and estimates that only about 130 of the thousands of vendors claiming agentic AI are real [48](#ref-48).

### What NYPA's public record proves

Separating digital foundations from AI applications, and announcements from results, gives a clearer picture:

| Program | What it is | Public results | Evidence type |
| --- | --- | --- | --- |
| Integrated Smart Operations Center with GE (from 2016) | Predictive monitoring and maintenance analytics across plants, later extended to transmission | Up to $3 million saved in emergent maintenance costs on generation assets [46](#ref-46); about $7 million invested in the center, per NYPA's then chief executive [49](#ref-49), and more than $5 million in emergent maintenance costs saved by 2018 [50](#ref-50) | Company-reported |
| AI analysis of drone imagery with Buzz Solutions (2022) | Computer vision for transmission inspection | Proof of concept "significantly reduced" inspection and analysis time; no figures published [23](#ref-23) | Company-reported, qualitative |
| Dynamic line ratings (earlier federal demonstration) | Sensors and analytics to rate line capacity in real time | About 25 percent additional usable capacity in a DOE-funded demonstration [51](#ref-51) | Government-documented |
| LineVision sensors (2021) | Line monitoring in the North Country | Vendor cites potential capacity gains of up to 40 percent; no NYPA results published [52](#ref-52) | Announcement |
| GridFM (2026) | Federal research on an AI model of the grid | Project started; no results yet [28](#ref-28) | Research |

Two points stand out. First, NYPA's most documented returns come from predictive analytics that predate the current AI wave. AI often grows out of existing operational capability rather than starting fresh. Second, most of the record documents adoption, not measured outcomes. That is common across industries, and it is the gap the McKinsey data shows.

### Count the full cost

AI value has to be measured against its full cost, not only license fees:

| Cost component | What to include |
| --- | --- |
| Compute | Capacity, reservations, utilization |
| Power and cooling | Consumption, tariffs, demand charges, water |
| Network | Bandwidth, redundancy, latency |
| Data | Integration, storage, quality, governance |
| Software | Models, licenses, orchestration, monitoring |
| Operations | Engineering, support, security, maintenance |
| Risk | Downtime, vendor dependency, compliance |

A busy GPU cluster is not proof of value. A model that cuts a task's time by 80 percent returns little if the task does not matter.

### Decision support before control

In plants and grids, AI risk depends on what the AI is allowed to do. In December 2025, CISA, NSA, FBI, and partner agencies from six other countries published principles for integrating AI into operational technology, covering risk awareness, need and risk assessment, model governance, and operational fail-safes [53](#ref-53). This paper proposes that AI earn authority in steps:

| Level | AI role | Evidence needed to advance |
| --- | --- | --- |
| 1. Inform | Flags anomalies and trends | Accuracy against a baseline |
| 2. Recommend | Ranks maintenance or actions for people to approve | Measured outcomes; explainable reasons |
| 3. Act with approval | Prepares actions that a person confirms | Security review; tested fallback to manual procedures |
| 4. Act within bounds | Acts alone in narrow, defined cases | Independent validation; continuous monitoring |

The NYPA programs in the table above sit at levels 1 and 2. That is the right place to start.

## 5. What the evidence requires, and six lessons {#what-the-evidence-requires-and-six-lessons}

### Requirements

Read together, the evidence sets eight requirements any AI strategy has to meet:

| Requirement | Derived from |
| --- | --- |
| R1. Plan AI capacity against credible scenarios | Demand ranges and connection queues [30](#ref-30) [33](#ref-33) [6](#ref-6) |
| R2. Set and publish terms for AI loads that use scarce resources | Permit pauses and cost rules in New York and Texas [54](#ref-54) [55](#ref-55) |
| R3. Keep AI workloads flexible | Curtailment headroom and faster connection for flexible loads [41](#ref-41) [42](#ref-42) |
| R4. Make operational data usable, not only connected | NYPA's record: network built first, outcomes depend on data (section 3) |
| R5. Measure value against a baseline before scaling | Flat EBIT impact; agentic cancellations [5](#ref-5) [48](#ref-48) |
| R6. Keep people in authority over AI in operations | Federal AI in OT principles [53](#ref-53) |
| R7. Protect long-lived assets and data for the quantum era | Federal quantum readiness and OT guidance [56](#ref-56) [57](#ref-57) |
| R8. Know and govern critical dependencies | National AI infrastructure policy; sovereignty as control [58](#ref-58) [59](#ref-59) |

### Lesson 1: Secure the physical foundation

AI strategy often starts as a list of use cases. The evidence says it should start with capacity: where workloads will run, what power and cooling they need, and when that capacity is actually available. NYPA's version is generation, new transmission, and planning for new firm supply [19](#ref-19) [26](#ref-26). An enterprise's version is a contract with dates, power terms, and hardware delivery matched to powered space. Chips stored in warehouses show the cost of getting the order wrong [7](#ref-7).

### Lesson 2: Build the data architecture, not just the network

NYPA laid fiber to every plant years before generative AI [21](#ref-21). It paired that network with enterprise-wide monitoring [46](#ref-46). The lesson for enterprises is to fund the second layer as deliberately as the first: asset identity, data ownership, integration, metadata, and governed access across IT and OT.

### Lesson 3: Buy proven, then prove the operating model

Gartner expects AI to reach most enterprises through their incumbent software providers [29](#ref-29) and warns that most agentic AI vendors are not what they claim [48](#ref-48). NYPA's record shows the buy-not-build pattern: monitoring from GE, inspection AI from Buzz Solutions, line sensors from LineVision [45](#ref-45) [23](#ref-23) [52](#ref-52). Buying proven products is the first step, not the last. Before scaling, set a baseline, name an owner, integrate the product into real workflows, measure the result, and confirm it can be repeated at the next site.

### Lesson 4: Design for the quantum era now

The near-term quantum risk is to security, not a source of speed. Federal agencies warn that attackers may collect encrypted data now and decrypt it later with a quantum computer, which puts any data with a long secrecy life at risk [56](#ref-56). For AI, that includes proprietary training data, model weights, and the keys that protect AI hardware. Equipment also stays in service for decades: NYPA is replacing 1970s-era substation equipment at Massena through 2030 [60](#ref-60). CISA has published post-quantum guidance for operational technology [57](#ref-57), and a 2026 Senate bill would direct federal regulators to consider quantum risks to the grid [61](#ref-61). Write crypto-agility into purchase specifications today, and inventory which data and systems must stay protected for ten years or more.

### Lesson 5: Earn the social license

Large computing loads now arrive under public terms. New York's July 2026 executive order paused state environmental permits for data centers of 50 MW or more for up to one year, ordered a study of energy, water, and air effects, and called for guidance on community benefit agreements [54](#ref-54) [62](#ref-62). In June 2026, the Texas governor directed that data centers fully fund the electric infrastructure needed to serve them [55](#ref-55). NYPA's own tool is explicit: hydro allocations such as Preservation Power exist to support jobs in specific counties [18](#ref-18). Coinmint shows what happens when terms are missing (section 1).

For an enterprise, social license has two layers. The first is the supply chain: the data centers it rents carry these cost, water, and community questions, and the enterprise inherits them. The second is its own people and customers: what AI changes for workers, how decisions are explained, and what the program returns.

### Lesson 6: Govern your dependencies

Every AI program depends on power, compute, networks, models, and data that someone else may control. The goal is not to own all of them. It is to know which dependencies are under contract with trusted partners and which are simply assumed. The choice of where AI runs is a dependency decision:

| Deployment | Advantages | Trade-offs |
| --- | --- | --- |
| Public cloud | Elastic capacity, managed services, model choice | Provider capacity and location limits |
| Private infrastructure | Control, predictable placement | Capital, operations, utilization risk |
| Hybrid | Places each workload where it fits | Integration and governance effort |
| Sovereign or dedicated regions | Jurisdiction and contractual control | Cost and narrower ecosystems |

[Section 6](#the-national-dimension-reliable-accountable-power-for-american-ai) sets out the national version of this lesson.

## 6. The national dimension: reliable, accountable power for American AI {#the-national-dimension-reliable-accountable-power-for-american-ai}

### Power is now AI policy

America's AI Action Plan, released in July 2025, rests on three pillars: accelerating innovation, building American AI infrastructure, and leading in international diplomacy and security [58](#ref-58). The infrastructure pillar covers chips, data centers, power generation, and the grid, and calls for faster permits and more electricians and HVAC technicians [58](#ref-58) [63](#ref-63). The Department of Energy lists a $26.5 billion loan package to add more than 16 GW of dispatchable power in Georgia and Alabama, an initiative for at least 5 GW of uprates at existing nuclear plants, and $2.7 billion for domestic uranium enrichment [64](#ref-64).

Forecasts point the same way. The Atlantic Council cites an estimate that data centers will drive 46 to 55 percent of forecast US peak load growth from 2025 through 2030 [65](#ref-65). Anthropic, an AI developer, expects frontier model training to need data centers of about 5 GW by 2028 and argues that building that infrastructure in the United States is a national security and economic imperative [66](#ref-66). Carnegie Endowment research finds that time to power is a key driver of where companies site data centers [67](#ref-67). Deloitte predicts more than $100 billion will be committed to sovereign AI compute worldwide in 2026 [68](#ref-68).

The author's shorthand for this shift is "American power powers American AI." The rest of this section explains what that line can and cannot mean.

### Genesis: AI as shared infrastructure

The federal Genesis Mission, launched by Executive Order 14363 in November 2025, is building a national platform that joins supercomputers, AI models, and federal scientific data [69](#ref-69) [70](#ref-70). One year in, DOE reports 297 research projects across 369 institutions, $2.5 billion in partner computing resources, and its first Genesis supercomputer, Lux, at Oak Ridge [69](#ref-69). Brookhaven's $14.2 million GridFM project, with NYPA among its collaborators, aims to model how new loads can join the grid [28](#ref-28). HPCwire noted that the 2026 Genesis summit said little about the energy cost of the computing it plans [71](#ref-71). Energy suppliers are well placed to close that gap.

### Sovereignty means control, not isolation

A February 2026 Brookings report describes AI sovereignty as a range of strategies that strengthen a country's ability to make its own decisions about critical AI infrastructure, rather than literal autarky, and lists reliable, low-cost power as a physical input to AI [59](#ref-59).

Massena shows why that distinction matters. The Moses-Saunders dam is one structure shared with Canada: its 32 turbine-generators are split equally at the border, and NYPA and Ontario Power Generation each operate their own 16 [72](#ref-72). The facility is jointly owned and operated by the two utilities [73](#ref-73). New York City receives 1,250 MW of Quebec hydro over the Champlain Hudson line [24](#ref-24). For a public power authority, the sovereign factor is control: domestically licensed generation [17](#ref-17), public ownership [14](#ref-14), a mandate for new firm supply [26](#ref-26), and long-standing, rules-based arrangements with Canada [72](#ref-72) [73](#ref-73).

<figure class="whitepaper-figure">
<img src="../assets/white-papers/ai-enablement/fig09-sovereign-stack.webp" alt="The sovereign stack" />
<figcaption>Figure 9: Reliable, accountable power for American AI. A conceptual stack from generation through transmission, fiber, and compute to AI models and missions, with allied interconnections shown at the side. Author's framing.</figcaption>
</figure>

## 7. A framework and a roadmap {#a-framework-and-a-roadmap}

### Four capabilities

This paper proposes four capabilities on a shared foundation. Each maps to one part of the thesis, and each applies to a utility, a hospital, a bank, or a manufacturer.

<figure class="whitepaper-figure">
<img src="../assets/white-papers/ai-enablement/fig10-capabilities.webp" alt="Four capability columns" />
<figcaption>Figure 10: Four capabilities produce AI value. Infrastructure readiness, data readiness, intelligence and operations, and trust and resilience, on a foundation of architecture, partnerships, people, funding, governance, and measurement. Author's framework.</figcaption>
</figure>

| Capability | Thesis link | For a power authority | For any enterprise |
| --- | --- | --- | --- |
| Infrastructure readiness | Power | Firm supply, transmission, terms for large loads | Contracted compute, power, cooling, and network capacity |
| Data readiness | Data | Operational data layer across plants and lines | Integrated, governed data across ERP, CRM, operations |
| Intelligence and operations | Proof | Proven monitoring and inspection AI, measured at one site | Production AI with baselines, owners, and repeatable results |
| Trust and resilience | All three | Quantum-safe specifications, AI in OT governance, public terms | Security, dependency governance, social license |

### Maturity

| Capability | Initial | Established | Scaled |
| --- | --- | --- | --- |
| Infrastructure | Capacity assumed | Capacity assessed and contracted | Capacity planned with workload flexibility |
| Data | Fragmented | Integrated for priority uses | Governed and reusable |
| Intelligence | Isolated pilots | Production uses with baselines | Embedded in operations |
| Trust | Reactive controls | Defined governance and authority levels | Continuous assurance |

### How the framework meets the requirements

| Capability | Requirements met |
| --- | --- |
| Infrastructure readiness | R1 capacity scenarios; R3 flexibility |
| Data readiness | R4 usable data |
| Intelligence and operations | R5 measured value; R6 people in authority |
| Trust and resilience | R2 published terms; R7 quantum-era security; R8 dependency governance |

### Roadmap: two tracks

The enterprise track is a proposal. The NYPA track lists public milestones for context; they are not prerequisites for the enterprise phases.

<figure class="whitepaper-figure">
<img src="../assets/white-papers/ai-enablement/fig11-roadmap.webp" alt="Two tracks three gates" />
<figcaption>Figure 11: Two tracks, three gates. Top: proposed enterprise phases with readiness (2027), scale (2030), and optimization (2035) gates. Bottom: NYPA public milestones for context. Sources for milestones: <a href="#ref-20">20</a> <a href="#ref-27">27</a> <a href="#ref-60">60</a> <a href="#ref-74">74</a> <a href="#ref-10">10</a> <a href="#ref-17">17</a>.</figcaption>
</figure>

| Phase | Infrastructure | Data | Intelligence | Trust |
| --- | --- | --- | --- | --- |
| 2026 to 2027: ready | Capacity baseline and constraints | Data inventory and target architecture | One or two production uses with baselines | Governance, authority levels, security baseline |
| 2028 to 2030: scale | Contracted capacity; flexible workloads | Integrated operational data | Replicated across sites | Continuous assurance; crypto inventory complete |
| 2031 to 2035: optimize | Workload planning tied to energy | Interoperable, reusable data | AI embedded in core processes | Post-quantum migration of long-lived systems |

**Gates.** By 2027 (ready): requirements documented, data architecture approved, baselines set, at least one production use proven, controls in place. By 2030 (scale): multiple sites using validated AI, measured improvements, documented unit costs, a repeatable deployment pattern. By 2035 (optimize): AI in core processes, infrastructure and workload planning joined, continuous performance and risk assurance.

**NYPA public milestones.** Smart Path Connect completed in 2026 [20](#ref-20); nuclear developer-integrators qualified in November 2026 [27](#ref-27); Massena substation equipment replacement through 2030 [60](#ref-60); New York City peaker plants to be retired by the end of 2030 if conditions are met [74](#ref-74); Alcoa power contract through 2036 [10](#ref-10); St. Lawrence-FDR license through 2053 [17](#ref-17).

## 8. Seven questions for the executive team {#seven-questions-for-the-executive-team}

1. **Where will our AI run, and can that site get power, cooling, and capacity on our timeline?**
2. **Can our data reach our models, with ownership, quality, and security defined?**
3. **Which AI uses are in production, and what did each return against a baseline?**
4. **Are we buying proven products, and have we proven the operating model around them?**
5. **Which of our data and systems must stay protected for ten years or more, and are they crypto-agile?**
6. **What do our AI investments return to the workers and communities they affect?**
7. **Who controls the power, compute, and data we depend on, and which of those dependencies are contracted rather than assumed?**

### Conclusion

Massena has hosted three power-hungry industries in a century because it had what each one needed: power, connections, and a reason to stay. Enterprise AI is no different. Models are becoming easier to buy. Power, usable data, and proof of value are not. Organizations that secure all three, and govern the dependencies between them, will move from experiments to lasting results.

## References {#references}

1\. North Country Now, [Alcoa celebrates 120th anniversary in Massena.](https://www.northcountrynow.com/business/alcoa-celebrates-120th-anniversary-massena-0321923)
{: #ref-1}

2\. Coinmint, [World's largest digital currency data center commences operations,](https://prnewswire.com/news-releases/worlds-largest-digital-currency-data-center-commences-operations-300659812.html) PR Newswire, June 5, 2018.
{: #ref-2}

3\. DatacenterDynamics, [Alcoa sells New York aluminum smelter to data center developer for $315 million,](https://datacenterdynamics.com/en/news/alcoa-sells-new-york-aluminum-smelter-to-data-center-developer-for-315-million) October 2026.
{: #ref-3}

4\. Gartner, [Gartner forecasts worldwide AI spending to grow 49.5% in 2026,](https://gartner.com/en/newsroom/press-releases/2026-09-16-gartner-forecasts-worldwide-ai-spending-to-grow-49-point-5-percent-in-2026) September 16, 2026.
{: #ref-4}

5\. McKinsey, [The state of AI in 2026: On the road to ROI,](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai) August 25, 2026.
{: #ref-5}

6\. Office of the Texas Governor, [Governor Abbott directs comprehensive data center audit,](https://gov.texas.gov/news/post/governor-abbott-directs-comprehensive-data-center-audit) August 3, 2026.
{: #ref-6}

7\. Business Insider, report on AWS Early Rack Receipt and Nvidia GB300 racks, October 20, 2026 (Business Insider Japan edition). [Source](https://www.businessinsider.jp/article/2610-amazon-nvidia-gb300-dark-gpus-ai-hardware/)
{: #ref-7}

8\. US Bureau of Mines, Minerals Yearbook 1958 (aluminum), via University of Wisconsin. [Source](https://search.library.wisc.edu/digital/AVYO6CXNKWM6RL84/text/AMI6XX3372EGKD8R)
{: #ref-8}

9\. Manufacturing Dive, report on Alcoa's Massena East sale and third-quarter 2026 results, October 16, 2026. [Source](https://www.manufacturingdive.com/news/alcoa-sell-massena-east-assets-315-m-q3-2026-south32-progress/833226/)
{: #ref-9}

10\. Governor of New York, [Governor Hochul announces new Alcoa power contract supporting 500 jobs,](https://www.governor.ny.gov/news/governor-hochul-announces-new-alcoa-power-contract-supporting-500-jobs-and-long-term) October 2025.
{: #ref-10}

11\. TheEnergyMag, [Coinmint vacates 110 MW as NYDIG steps in?](https://theenergymag.com/news/2024-11-21/miner-weekly-coinmint-nydig-bitcoin/) November 21, 2024.
{: #ref-11}

12\. NPR via Connecticut Public, [Shuttered factories reborn as data centers,](https://www.ctpublic.org/2019-12-27/shuttered-factories-reborn-as-data-centers) December 27, 2019.
{: #ref-12}

13\. North Country Now, [Massena crypto miner positioned to be biggest in world.](https://www.northcountrynow.com/news/massena-crypto-miner-positioned-be-biggest-world-0320171)
{: #ref-13}

14\. NYPA, [Transmission overview.](https://nypa.gov/Power/Transmission/Transmission-Overview)
{: #ref-14}

15\. NYPA, [St. Lawrence-FDR Power Project.](https://www.nypa.gov/power/generation/st-lawrence-fdr-power-project)
{: #ref-15}

16\. NYPA 2023 operating data for St. Lawrence-FDR, reproduced in a NYS Canal Corporation compliance filing. [Source](https://hinckley.canals.ny.gov/about/compliance/Tfiles/NYPACanalFacilities-2023.pdf)
{: #ref-16}

17\. Hydropower Reform Coalition, St. Lawrence-FDR license summary. [Source](https://hydroreform.org/wp-content/uploads/2020/10/St.-Lawrence-River-St.-Lawrence-FDR-License-Summary.pdf)
{: #ref-17}

18\. NYPA, Preservation Power information sheet. [Source](https://edge.sitecorecloud.io/newyorkpowe85b6-nypad19c-prod795c-a32e/media/Feature/Services-site/Hydropower-Media/NYPA_InfoSheet-Preservation_042825.pdf)
{: #ref-18}

19\. NYPA, [Smart Path Connect.](https://www.nypa.gov/Power/Transmission/Transmission-Projects/Smart-Path-Connect)
{: #ref-19}

20\. Governor of New York, [Governor Hochul celebrates completion of 100-mile Smart Path Connect transmission project,](https://www.governor.ny.gov/news/governor-hochul-celebrates-completion-100-mile-smart-path-connect-transmission-project) 2026.
{: #ref-20}

21\. NYPA, Communications Backbone Program announcement, November 7, 2017. [Source](https://www.nypa.gov/news/press-releases/2017/20171107-upgrade)
{: #ref-21}

22\. NYPA, [Communications backbone will bolster reliability,](https://www.nypa.gov/news/press-releases/2020/20200121-infrastructure) January 21, 2020.
{: #ref-22}

23\. NYPA, [New York Power Authority deploys AI technology for drone-captured power grid safety analysis,](https://www.nypa.gov/news/press-releases/2022/20221122-drone) November 22, 2022.
{: #ref-23}

24\. American Public Power Association, Champlain Hudson Power Express completion. [Source](https://www.publicpower.org/node/30471)
{: #ref-24}

25\. NYPA, Renewables Updated Strategic Plan approval, December 9, 2025. [Source](https://www.nypa.gov/News/Press-Releases/2025/20251209-approves)
{: #ref-25}

26\. NYPA, [Nuclear.](https://www.nypa.gov/Nuclear)
{: #ref-26}

27\. NYSERDA and DPS, Master Plan for Responsible Advanced Nuclear Development in New York, November 2026. [Source](https://www.nyserda.ny.gov/-/media/Project/Nyserda/Files/Programs/Advanced-Nuclear/Publications/Advanced-Nuclear-Master-Plan.pdf)
{: #ref-27}

28\. Brookhaven National Laboratory, [Brookhaven Lab to lead $14M AI project for nation's electric grid,](https://www.bnl.gov/newsroom/news.php?a=223136) September 2026.
{: #ref-28}

29\. Gartner, [Gartner says worldwide AI spending will total $2.5 trillion in 2026,](https://www.gartner.com/en/newsroom/press-releases/2026-1-15-gartner-says-worldwide-ai-spending-will-total-2-point-5-trillion-dollars-in-2026) January 15, 2026.
{: #ref-29}

30\. International Energy Agency, [Energy and AI: Executive summary.](https://www.iea.org/reports/energy-and-ai/executive-summary)
{: #ref-30}

31\. International Energy Agency, [Key questions on energy and AI: Executive summary.](https://iea.org/reports/key-questions-on-energy-and-ai/executive-summary)
{: #ref-31}

32\. Lawrence Berkeley National Laboratory, 2024 United States Data Center Energy Usage Report, via DOE. [Source](https://www.energy.gov/articles/doe-releases-new-report-evaluating-increase-electricity-demand-data-centers)
{: #ref-32}

33\. Lawrence Berkeley National Laboratory, [United States Data Center Energy Usage Report: 2025 update.](https://eta-publications.lbl.gov/publications/united-states-data-center-energy-2025)
{: #ref-33}

34\. ERCOT, Monthly Operational Overview, July 2026, August 17, 2026. [Source](https://www.ercot.com/files/docs/2026/08/17/ERCOT-Monthly-Operational-Overview-July-2026.pdf)
{: #ref-34}

35\. Latitude Media, [ERCOT's large load queue has nearly quadrupled in a single year,](https://www.latitudemedia.com/news/ercots-large-load-queue-has-nearly-quadrupled-in-a-single-year/) December 2025.
{: #ref-35}

36\. Utility Dive, Brian Martucci, [Efforts to curb data center speculation gain ground across the US,](https://www.utilitydive.com/news/efforts-to-curb-data-center-speculation-gain-ground-across-the-us/) September 23, 2026.
{: #ref-36}

37\. E&E News by Politico, [Texas data center approval halt scrambles grid plans,](https://www.eenews.net/articles/texas-data-center-approval-halt-scrambles-grid-plans/) August 2026.
{: #ref-37}

38\. Yale Clean Energy Forum, [Data centers want power. Regulators say wait,](https://cleanenergyforum.yale.edu/2025/11/12/data-centers-want-power-regulators-say-wait) November 12, 2025.
{: #ref-38}

39\. Tom's Hardware, reporting Bloomberg, [Data centers in Nvidia's hometown sit idle as grid struggles to keep up,](https://www.tomshardware.com/tech-industry/data-centers-in-nvidias-hometown-sit-idle-as-grid-struggles-to-keep-up) November 2025.
{: #ref-39}

40\. Tom's Hardware, [Microsoft CEO says the company doesn't have enough electricity to install all the AI GPUs in its inventory,](https://www.tomshardware.com/tech-industry/artificial-intelligence/microsoft-ceo-says-the-company-doesnt-have-enough-electricity-to-install-all-the-ai-gpus-in-its-inventory-you-may-actually-have-a-bunch-of-chips-sitting-in-inventory-that-i-cant-plug-in) November 2025.
{: #ref-40}

41\. Norris, Profeta, and Patino-Echeverri, [Rethinking load growth: Assessing the potential for integration of large flexible loads in US power systems,](https://nicholasinstitute.duke.edu/publications/rethinking-load-growth) Nicholas Institute, Duke University, February 2025.
{: #ref-41}

42\. Texas Tribune, reporting on ERCOT large load requests and proposed faster connection for loads that agree to curtail, 2025. [Source](https://www.texastribune.org/?p=199195)
{: #ref-42}

43\. Information Technology and Innovation Foundation, 2026 report on data center water use (summarizing LBNL estimates). [Source](https://www2.itif.org/2026-data-centers-water.pdf)
{: #ref-43}

44\. Benton Institute, [New York Power Authority transmission system enables access to high-speed internet.](https://www.benton.org/headlines/new-york-power-authority-transmission-system-enables-access-high-speed-internet)
{: #ref-44}

45\. NYPA, GE asset performance management agreement, October 6, 2016. [Source](https://www.nypa.gov/news/press-releases/2016/20161006-ge-monitoring)
{: #ref-45}

46\. NYPA, [New York Power Authority implements grid asset performance management system from GE Power,](https://www.nypa.gov/news/press-releases/2018/20180709-ge) July 9, 2018.
{: #ref-46}

47\. McKinsey, [The state of AI in 2025: Agents, innovation, and transformation.](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai-2025)
{: #ref-47}

48\. Gartner, [Gartner predicts over 40% of agentic AI projects will be canceled by end of 2027,](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) June 25, 2025.
{: #ref-48}

49\. POWER, [NYPA's iSOC: The path to a digital utility,](https://www.powermag.com/nypas-isoc-the-path-to-a-digital-utility/) 2018.
{: #ref-49}

50\. T&D World, article on NYPA's digital utility program and iSOC, 2018. [Source](https://www.tdworld.com/smart-grid/future-digital-new-york-power-authority)
{: #ref-50}

51\. US Department of Energy, Smart Grid Demonstration Program, [Improving efficiency with dynamic line ratings: Successes from New York Power Authority's smart grid demonstration project.](https://smartgrid.gov/files/documents/NYPA_Improving-Efficiency-Dynamic-Line-Ratings.pdf)
{: #ref-51}

52\. NYPA, LineVision line monitoring in Franklin and Clinton counties, December 21, 2021. [Source](https://www.nypa.gov/News/Press-Releases/2021/20211221-LIDAR)
{: #ref-52}

53\. CISA, NSA, FBI, and partner agencies, [Principles for the secure integration of artificial intelligence in operational technology,](https://www.cyber.gov.au/sites/default/files/2025-12/principles-for-the-secure-integration-of-artificial-intelligence-in-operational-technology.pdf) December 3, 2025.
{: #ref-53}

54\. Governor of New York, [Governor Hochul launches first statewide moratorium on new hyperscale data centers,](https://www.governor.ny.gov/news/video-audio-photos-rush-transcript-governor-hochul-launches-first-statewide-moratorium-new) July 14, 2026.
{: #ref-54}

55\. DLA Piper, [Texas data center directive pauses ERCOT grid-connection progress pending audit,](https://www.dlapiper.com/en-us/insights/publications/2026/08/texas-data-center-directive) August 11, 2026.
{: #ref-55}

56\. CISA, NSA, and NIST, [Quantum-readiness: Migration to post-quantum cryptography,](https://www.cisa.gov/sites/default/files/2023-08/Quantum%20Readiness_Final_CLEAR_508c%20%283%29.pdf) August 2023.
{: #ref-56}

57\. CISA, [Post-quantum considerations for operational technology.](https://cisa.gov/resources-tools/resources/post-quantum-considerations-operational-technology)
{: #ref-57}

58\. The White House, [White House unveils America's AI Action Plan,](https://www.whitehouse.gov/briefings-statements/2025/07/white-house-unveils-americas-ai-action-plan/) July 23, 2025.
{: #ref-58}

59\. Brookings Institution, Tanner, Kerry, Wyckoff, Kyosovska, Renda, and Tabassi, [Is AI sovereignty possible? Balancing autonomy and interdependence,](https://www.brookings.edu/wp-content/uploads/2026/02/20260217_AI_sovereignty_final.pdf) February 2026.
{: #ref-59}

60\. NYPA Board of Trustees agenda, January 27, 2026 (Massena transmission life extension). [Source](https://edge.sitecorecloud.io/newyorkpowe85b6-nypad19c-prod795c-a32e/media/NYPA/Documents/Document-Library/Notices-and-Agendas/2026/Agenda---January-27-2026.pdf)
{: #ref-60}

61\. The Quantum Insider, [Bipartisan bill targets quantum cybersecurity risks to US electric grid,](https://thequantuminsider.com/2026/08/18/bipartisan-bill-quantum-cybersecurity-risks-electric-grid/) August 18, 2026.
{: #ref-61}

62\. Axios, [N.Y. Gov. Kathy Hochul signs data center moratorium executive order,](https://axios.com/2026/07/14/ny-gov-kathy-hochul-data-center-moratorium-executive-order) July 14, 2026.
{: #ref-62}

63\. Jones Day, [White House releases plan to build US AI infrastructure,](https://www.jonesday.com/en/insights/2025/08/white-house-releases-plan-to-build-us-ai-infrastructure) August 2025.
{: #ref-63}

64\. US Department of Energy, [Powering America's AI future: Data center resource hub.](https://www.energy.gov/powering-americas-ai-future-data-center-resource-hub)
{: #ref-64}

65\. Atlantic Council Global Energy Center, [Advancing electricity abundance for US AI leadership,](https://www.atlanticcouncil.org/?p=963362) December 2, 2026.
{: #ref-65}

66\. Anthropic, [Build AI in America,](https://www-cdn.anthropic.com/13e4cfd61ee168c0372256d7de83d57c9df7c6d1.pdf) July 21, 2025.
{: #ref-66}

67\. Carnegie Endowment for International Peace, [The compute coalition: How to build the future of AI in the free world,](https://carnegieendowment.org/research/2026/06/the-compute-coalition-how-to-build-the-future-of-ai-in-the-free-world) June 2026.
{: #ref-67}

68\. Deloitte, [TMT Predictions 2026: Tech sovereignty.](https://www.deloitte.com/global/en/insights/industry/technology/technology-media-and-telecom-predictions/2026/tech-sovereignty.html)
{: #ref-68}

69\. US Department of Energy, Genesis Mission one-year fact sheet, November 24, 2026. [Source](https://www.energy.gov/node/4861627)
{: #ref-69}

70\. Executive Order 14363, [Launching the Genesis Mission,](https://www.govinfo.gov/content/pkg/DCPD-202501145/html/DCPD-202501145.htm) November 24, 2025.
{: #ref-70}

71\. HPCwire, [Genesis Mission Summit 2026: Big ambitions and a familiar blind spot,](https://www.hpcwire.com/2026/07/24/genesis-mission-summit-2026-big-ambitions-and-a-familiar-blind-spot/) July 24, 2026.
{: #ref-71}

72\. NYPA, [St. Lawrence relicensing.](https://www.nypa.gov/power/generation/st-lawrence-fdr-power-project/st-lawrence-relicensing)
{: #ref-72}

73\. International Joint Commission, [Moses-Saunders Dam.](https://ijc.org/en/loslrb/who/regulation)
{: #ref-73}

74\. NYPA, [Small natural gas power plants.](https://www.nypa.gov/Small-Natural-Gas-Power-Plants)
{: #ref-74}

## Appendix A. Evidence and method {#appendix-a-evidence-and-method}

**Research cutoff.** Public sources available on December 5, 2026.

**Source types.** Primary sources (government, grid operator, company, and original research releases) are used for factual claims where available. Independent research (national laboratories, Brookings, McKinsey, Carnegie, Duke) supports analysis. News and trade reporting is used for recent developments and is named in the text where it carries a key claim.

**Actuals and forecasts.** Gartner spending, IEA and LBNL projections, and Duke curtailment estimates are forecasts or scenarios. ERCOT's record peak and NYPA's 2023 generation are reported actuals. Connection queue totals are requests, not forecasts of load.

**Company-reported results.** NYPA's iSOC savings and the Buzz Solutions proof of concept are reported by NYPA or its executives and have not been independently verified.

**Asset status.** "In service" means operating today. "Planned" means approved in a plan but not built. "Mandated" means required by law or policy with no project selected. "Pending" means agreed but not closed.

**Opinion.** Frameworks, tables that translate utility practice into enterprise terms, the authority levels, the roadmap phases, and the questions are the author's proposals.

**What the public record does not show.** NYPA's specific role in GridFM; the completion date and spare capacity of NYPA's fiber backbone; measured results of the Buzz Solutions and LineVision deployments; the buyer, planned load, and power source of the Massena East data center; and the current load at the Coinmint site. A 400 MW figure reported by a data center tracker for a new Massena facility is unconfirmed and excluded.

**Security.** This paper uses only public information and excludes network architecture, control system configurations, and vulnerabilities.

## Appendix B. Figure specifications {#appendix-b-figure-specifications}

All figures use the house style: navy 1B2A4A, amber E09A2B, white background, flat vector, geometric sans, sentence case labels, no em or en dashes. Data figures use only the values listed.

**Figure 0. Cover (16:9).** A river hydro dam at dusk on the left; transmission lines and a glowing fiber line running right toward a city skyline, with a modern data center midway. No logos, text, or company names.

**Figure 1. Massena timeline.** Horizontal timeline grouped into three eras. Aluminum: 1903 production begins; 1958 St. Lawrence-FDR enters service. Bitcoin mining: 2014 Massena East smelter closes; 2018 mining begins in the former smelter. Computing: 2026 agreement to sell part of the site for a data center (labeled "pending"). The 2025 hydro contract belongs to the operating aluminum smelter and is left off this timeline so it is not read as a computing event. Amber accent on 2026.

**Figure 2. NYPA assets.** Conceptual, left to right: hydro dam ("Hydro, in service"), transmission with parallel fiber ("Transmission and fiber, in service"), outlined reactor ("Nuclear, mandated"), outlined solar and battery icons ("Renewables and storage, planned"), city with incoming line ("Imported hydro, in service"). Solid navy for in service; outlined amber for planned or mandated. Legend for both.

**Figure 3. Power, data, proof.** Three stacked blocks, bottom to top: "Power: can you run it?", "Data: can you use it?", "Proof: can you show value?", topped by "AI value." Upward arrows between blocks.

**Figure 4. AI spending.** Grouped bars for 2025, 2026, 2027. Total (US$ billions): 1,787; 2,670; 3,637. Infrastructure: 982; 1,484; 1,978. Label "Forecast." Source line: Gartner, September 2026.

**Figure 5. Data center electricity.** Two panels. Left: global, 415 TWh (2024) and 945 TWh (2030 base case), with a 2035 range bar from 700 to 1,700 TWh. Right: US share, 4.4 percent (2023), 6.7 to 12 percent (2028), 9.5 to 15.3 percent (2030). Note: "All data centers, not AI alone." Source lines: IEA; LBNL.

**Figure 6. Texas queue.** Navy bars: "End of 2024" 63 GW; "November 2025" 226 GW; "August 2026" 474 GW, labeled "Requests to connect." Amber dashed line at 91.1 GW labeled "Record peak demand (actual)." One y-axis label only. Caption inside the chart: "Requests are not demand." Source line: Latitude Media; Office of the Texas Governor; ERCOT.

**Figure 7. Data architecture.** Four horizontal layers, bottom to top: "Physical infrastructure," "Operational data," "Intelligence," "Outcomes." The operational data layer in amber, labeled "Often the weakest link."

**Figure 8. Adoption and value.** Paired bars for 2025 and 2026: scaling across the enterprise 38 and 44 percent; any enterprise EBIT impact 39 and 37 percent; high performers 6 and 6 percent. Note: "Self-reported survey measures." Source line: McKinsey, 2025 and 2026.

**Figure 9. Sovereign stack.** Six layers, bottom to top: "Generation," "Transmission," "Fiber," "Compute," "AI models," "Missions." Dashed side connector at the bottom labeled "Allied interconnections (shared and imported hydro)." Title: "Reliable, accountable power for American AI."

**Figure 10. Four capabilities.** Roof: "AI value." Four columns: "Infrastructure readiness," "Data readiness," "Intelligence and operations," "Trust and resilience." Base: "Architecture, partnerships, people, funding, governance, measurement."

**Figure 11. Roadmap.** Two horizontal tracks. Top track "Enterprise (proposed)": three phases placed end to end in one row, not stacked, "Ready, 2026 to 2027," "Scale, 2028 to 2030," "Optimize, 2031 to 2035," with gate diamonds at 2027, 2030, 2035. Bottom track "NYPA public milestones": 2026 Smart Path Connect complete; 2026 nuclear developers qualified; 2030 Massena equipment replaced; 2030 city peakers retired (if conditions met); 2036 Alcoa contract term; 2053 St. Lawrence license.

</div>

---

<div class="whitepaper-meta whitepaper-skip-listen" markdown="1">
**White Paper, Version 0.3**

**License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)  
**Author:** Zlatko Lakisic  
**Portfolio:** [zlatko-lakisic.github.io](https://zlatko-lakisic.github.io/zlatko-lakisic/)  
**LinkedIn:** [linkedin.com/in/zlatko-lakisic](https://www.linkedin.com/in/zlatko-lakisic/)

Source release: [white-papers-ai-enablement](https://github.com/zlatko-lakisic/white-papers-ai-enablement) · [Download PDF](https://github.com/zlatko-lakisic/white-papers-ai-enablement/raw/main/AI-ENABLEMENT_WhitePaper_v0.3.pdf)
</div>
