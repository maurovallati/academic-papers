---
title: "Leveraging Artificial Intelligence for Simulating Traffic Signal Strategies"
authors: ["Saumya Bhatnagar", "Rongge Guo", "Keith McCabe", "Thomas L. McCluskey", "Enrico Scala", "Mauro Vallati"]
venue: "25th IEEE International Conference on Intelligent Transportation Systems, ITSC 2022, Macau, China, October 8-12, 2022"
year: 2022
type: "conference"
doi: "10.1109/ITSC55140.2022.9922231"
url: "https://doi.org/10.1109/ITSC55140.2022.9922231"
pages: "607-612"
publisher: "IEEE"
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:conf/itsc/BhatnagarGMMSV22"
abstract: "To support traffic authorities in the assessment of traffic signal strategies via simulation, we propose an approach that leverages on the strengths of automated planning knowledge models to generate accurate traffic simulators. By exploiting the sensors' readings of adaptive traffic control systems in operation in a region of interest, and the conciseness of planning knowledge models, the proposed approach can effectively simulate the impact that traffic signal strategies will have on the considered urban region. Our experimental analysis, performed using real-world historical data, shows that the accuracy of our simulated traffic conditions is within $10%$ of what was actually recorded by deployed sensors."
---

> **Author accepted manuscript.** Saumya Bhatnagar, Rongge Guo, Keith McCabe, Thomas L. McCluskey, Enrico Scala, Mauro Vallati. Leveraging Artificial Intelligence for Simulating Traffic Signal Strategies. 25th IEEE International Conference on Intelligent Transportation Systems, ITSC 2022, Macau, China, October 8-12, 2022, 2022.
> Published version: https://doi.org/10.1109/ITSC55140.2022.9922231

# Leveraging Artificial Intelligence for Simulating Traffic Signal Strategies

Saumya Bhatnagar, Rongge Guo, Keith McCabe, Thomas L. McCluskey, Enrico Scala, Mauro Vallati

## Abstract

To support traffic authorities in the assessment of traffic signal strategies via simulation, we propose an approach that leverages on the strengths of automated planning knowledge models to generate accurate traffic simulators. By exploiting the sensors' readings of adaptive traffic control systems in operation in a region of interest, and the conciseness of planning knowledge models, the proposed approach can effectively simulate the impact that traffic signal strategies will have on the considered urban region. Our experimental analysis, performed using real-world historical data, shows that the accuracy of our simulated traffic conditions is within $10%$ of what was actually recorded by deployed sensors.

# INTRODUCTION

Given the current urbanisation growth trend, and the limited possibility of extending existing traffic networks, traffic authorities are increasingly turning their attention to smart Artificial Intelligence- (AI) based approaches to address issues related to pollution, traffic congestion, and quality of life (Allam and Dhunny 2019). However, particularly for innovative AI-based approaches, it can be unclear what impact their use will have on traffic conditions of an urban region of interest. In this context, it becomes pivotal to thoroughly test and validate approaches before deployment. This step is usually performed in simulation, using well-known commercially available simulators such as AIMSUN, or VISSIM. Unfortunately, the generation of reliable and accurate traffic simulation models is expensive, time consuming, and error-prone; many traffic authorities do not have the means to create models for the region that they are in charge of, or to keep them up-to-date. This poses a serious challenge for the exploitation of AI-based smart traffic control approaches, and to the widespread use of such technologies.

To support traffic authorities in overcoming the aforementioned challenge, in this paper we propose to leverage AI knowledge models to create accurate and easy to replicate traffic simulators. The main idea lies in using the available infrastructure of adaptive traffic control systems, in operation in the considered region, to provide information to AI-enhanced simulators. AI-enhanced simulators can then rely on verifiable accurate knowledge models, encoding how traffic moves in the controlled region, to simulate the likely traffic evolution over a considered period of time. On this regards, Automated Planning lends itself well thanks to its concise and declarative symbolic representation of the dynamics to model, achieved via the standard PDDL+ language (Fox and Long 2006), and to the modularity of the domain-independent planning paradigm, that allows to swap automated reasoning engines and knowledge models without affecting the overall technical infrastructure. The mentioned benefits also lead to the use of automated planning techniques for generating traffic signal control strategies (see, e.g., (Antoniou et al. 2019; Vallati et al. 2016; Pozanco et al., n.d.; Xie et al. 2012)) and for performing real-time urban traffic routing (Vallati et al. 2021).

In this work, we present a solution to use automated planning to simulate the impact of traffic signal strategies in a urban region where SCOOT is in operation. We describe how relevant information can be extracted from SCOOT, and we present the knowledge model that has been designed to support the simulation task. We demonstrate, using real-world data, that simulated traffic conditions are very close to what is actually recorded by sensors on the ground.

# SCOOT

SCOOT (Taale et al. 1998) is a demand driven, traffic responsive control aimed at handling cycle-to-cycle changes in demand. In response to changes in traffic flows, SCOOT would gradually adapt and adjust the traffic signal timings of a set of managed neighbouring junctions.

SCOOT is dependent on its own local data sensors, usually inductive loops embedded in the road surface. Such loops can cover one or more lanes, and are usually calibrated accordingly. SCOOT stores the data coming from its sensors, and its internal behaviour, into a dedicated database called ASTRID (Hounsell and McDonald 1990). The data stored into ASTRID become a valuable source of knowledge that can be used to extract information about the structure of the controlled region, and its recorded conditions. ASTRID can be used to access historical data, as data stored is made accessible only a few minutes after its generation from the SCOOT system.

ASTRID is capable of providing 94 types of report, corresponding to what sensed and put in operation by SCOOT. For the sake of this work, we are interested in two of them, namely the M20 and the M37 message reports. A few lines excerpt of the messages is shown in Figure <a href="#fig:m20-37" data-reference-type="ref" data-reference="fig:m20-37">1</a>. The M37 messages describe, for each junction controlled by SCOOT, the completed stages’ length. The example provided in the top part of Figure <a href="#fig:m20-37" data-reference-type="ref" data-reference="fig:m20-37">1</a> indicates that at 17:05:15 of the considered day, `J1` ended stage `1` that run for 39 seconds after a 6 seconds intergreen. The last column provides the total length of the stage and intergreen. The subsequent row of the message indicates that after stage `1`, `J1` moved to stage `2` where it remained in total for 20 seconds (4 intergreen plus 16 green time).

<figure id="fig:m20-37">
<pre><code>
20211206 17:05:15 M37  J1 (WR)  1  6  39  45
20211206 17:05:35 M37  J1 (WR)  2  4  16  20
*******
20211206 17:05:08 M20  J1:X (WR) 37 0  0 294 61 13
20211206 17:05:08 M20  J1:Y (WR) 61 0 31 487 61 14</code></pre>
<figcaption>Excerpt of ASTRID M37 message report (top) and M20 message report (bottom).</figcaption>
</figure>

The M20 messages are reporting the saturation level and the recorded flows for links where SCOOT sensors are positioned. The first of the rows shown in Figure <a href="#fig:m20-37" data-reference-type="ref" data-reference="fig:m20-37">1</a> describes the recorded conditions of the link X connected to junction `J1`, at the indicated day and time. In particular, the saturation of the link is 37%, the link maximum saturation value is 0%, the standing queue (in LPUs) is 0, the inflow value is of 294 LPUs, the green length that allows to discharge the link is of 61 seconds, and the saturation occupancy is 13. Let us now better describe the above mentioned parameters and measures. SCOOT represents demand using LPU (link profile units) that are a hybrid of flow and occupancy – they can however be converted to PCUs, a more widely-used measure of Passenger Car Units. The link maximum saturation value is a target maximum value for the link, that is used by SCOOT for defining an acceptable saturation range for the link. Finally, saturation occupancy is defined as the discharge rate of a queue of vehicles leaving a stop line when the signals turn to green.

Summarising, the M20 and M37 messages can provide a clear overview of the status of the network in terms of lengths of the stages on all the controlled junctions, and of conditions of the monitored links. In the remainder of this paper we will leverage on these 2 reports to simulate the behaviour of a signal strategy in a considered traffic network.

# Automated Planning

Automated (AI) planning is a fundamental branch of AI that has to do with the problem of computing plans given a description of the system and its dynamics, an initial state and a goal to be achieved (Ghallab et al. 2004). Over the course of the past 30 years or so, the languages to represent planning problems have become very rich in expressiveness, to the point to be able to represent formally very complex models of the world encompassing a mix of discrete and continuous state variables, together with state changes that can be also continuing over time, or discrete. The most popular language in the planning community to express such problems, is PDDL+ (Fox and Long 2006). Informally speaking, a PDDL+ planning problem includes the specification of the dynamics of the system given in terms of actions, processes and events, and the specification of an initial state of the system and a goal. Actions are the choices of the agents, processes and events describe how the system evolves. The initial state describes what is true at the beginning, while the goal specifies what is required in order for a problem to be solved. A PDDL+ planning problem is about finding a timed course of actions, i.e., a plan, that leads a world state (behaving accordingly to given processes and events) to reach a particular goal requirement.

From a formal point of view, PDDL+ problems are described using notions from first order logic, and mathematics. Formally, a PDDL+ is a tuple $`\langle X, A,E,P,I,G \rangle`$ where:

- $`X`$ is a set of state variables. We have both numeric and Boolean state variables

- $`A`$, $`E`$, $`P`$ are sets of actions, events and processes, respectively. Each element in such sets is of the form $`\langle n,p,e \rangle`$ with $`n`$ being the name of the action/event/process, $`p`$ its precondition, and $`e`$ its effects

- $`I`$ is an assignment to all variables in $`X`$

- $`G`$ is a formula over variables in $`X`$

PDDL+ problems build on the notion of a state, which is an assignment to all variables in $`X`$. $`I`$ is one such states. As a goal, preconditions are formulae over variables from $`X`$; We say that a state satisfies a formula if such a state is a model of the formula, following standard conventions from logic. Effects, in the case of actions and events, are assignments to some variable from $`X`$. In the case of processes, effects are used to represent the time derivative of some numeric variables in $`X`$. Intuitively, processes describe how the world evolve as time goes by. For instance the process may feature an effect of the form $`\dot{x} = v`$, which imposes that the position $`x`$ is continuously changing according to the velocity $`v`$.

A plan is a sequence of timed actions plus a horizon; for instance $`\langle \langle (t_1,a_1),\ldots, (t_n,a_n) \rangle, T\rangle`$ is a plan of $`n`$ actions such that each action $`a_i`$ starts at time $`t_i`$. $`T`$ represents the end of the plan. Starting from a state, for instance the initial state, a plan and the set of processes and events induce a continuous trajectory of states, called the simulation of the plan. A plan is valid whenever each action has its precondition satisfied over such a trajectory, and the goal is satisfied at time $`T`$ when it is executed. Following (Percassi et al. 2021), we interpret such a trajectory over a discrete timeline for some $`\delta_t`$. Such a trajectory contains a finite number of states, precisely $`\frac{T}{\delta_t}`$. Let $`\pi`$ be a plan, and $`P`$ be a PDDL+ planning problem, we call such a trajectory, the discrete simulation of $`\pi`$ over $`P`$, namely $`sim(\pi,P)`$. Note that such a simulation is well defined only when each action of the plan is scheduled at one of the possible discretised times. For instance if we have a discretisation $`\delta_t=1`$, actions can only appear at times $`0`$, $`1`$, $`2`$ and so forth.

# ARCHITECTURE

<figure id="fig:architecture" data-latex-placement="t">
![](figures/DiagramScoot.png)
<figcaption>An overview of the proposed architecture.</figcaption>
</figure>

The architecture we designed to support traffic simulation in a urban region by means of automated planning is presented in Figure <a href="#fig:architecture" data-reference-type="ref" data-reference="fig:architecture">2</a>, and consists of 2 main modules. SCOOT2Plan is in charge of processing the messages generated by ASTRID to generate a snapshot of the network conditions at a give time and date (Network initial state) and to provide the strategy of intervention implemented by SCOOT over a considered period of time (Historical SCOOT strategy). These two outputs of SCOOT2Plan can be used by the AI Planning System, together with a dedicated AI Planning Domain Model, to simulate the evolution of traffic conditions on the considered urban network. We assume that the topology of the network is encoded as part of the AI Planning System – since it is static and will not change over time. The AI Planning System can provide as output the second-by-second simulated snapshot occupancy of the links of the network. Snapshot occupancy is an indication of the number of vehicles that are estimated to be on a given link at a given time. A similar measure can be provided also by the SCOOT2Plan module, and outcomes can be compared for validation purposes, via a visualiser.

Notably, the proposed architecture can also be used to simulate new traffic signal strategy plans that were not in operation when historical data was collected. That is possibly the most interesting aspect of the proposed approach, and can be done by providing to the AI Planning System a plan that is not the one generated by SCOOT2Plan.

In the remainder of this Section, we detail the internal behaviour of the AI Planning System and SCOOT2Plan.

## The Automated Planning System

A cornerstone of the architecture shown in Figure <a href="#fig:architecture" data-reference-type="ref" data-reference="fig:architecture">2</a> is the planning domain model, that encodes in the PDDL+ language the dynamics of urban traffic control that we are aiming at simulate. Building on top of (McCluskey and Vallati 2017), which proposed an approach based on PDDL+ to generate traffic signal strategies to reduce the impact of traffic accidents on a controlled urban region, here we describe the model that has been designed to accurately simulate the traffic conditions of a urban network.

The traffic model encoded in PDDL+ is similar in principle to the Cell Transmission Model used in the field of Transport Engineering[^4]. Essentially, flows are modelled only across junctions (not through links), and at any second in time a snapshot occupancy is recorded in each link. This occupancy then changes each second as traffic flows out of the downstream junction (if on green), and into the link from other links feeding into it from upstream. A good analogy for this is to imagine taking a snapshot of a link each second, and counting the amount of traffic within the link from the picture. The “trace" of a run of this traffic model for a period of time (T1,T2) is then for each second in (T1,T2), a record of the amount of traffic in each link.

More formally, a urban network is represented as a directed graph, where edges stand for road links and vertices stand for junctions. One vertex is used for representing the outside of the modelled region. Each link is characterised by its *static capacity*, i.e. the theoretical maximum number of PCUs that can be at a single time in the link, and by the *snapshot occupancy* that indicates the number of vehicles currently estimated to be in the link.

Junctions are described in terms of the corresponding traffic signal stages. For each stage, the *next* valid stages are defined, and for each possible next stage, it is also defined the length of the corresponding *intergreen*. This representation allows to model junctions where one or more stages are on-demand only, and/or can be skipped. For each stage, the corresponding active phases are described in terms of the active traffic movements. The status of a junction is defined by the stage (or intergreen) currently active, and by the time spent in the current stage (or intergreen). Traffic movements are represented as *turn rates*. A turn rate represents the expected traffic flow between two links connected to a considered junction, when a corresponding traffic signal phase is active. Flow rates are expressed in PCUs per time unit that, on average, move from the incoming link to the outgoing link of the junction. Flow rates can vary over time, and depends also on the signal stage. In other words, the expected flow between two links can be different depending on which stage is currently active. Flow rates can also be associated with intergreen stages, to model for instance the fact that a specific phase is activated before the others.

The boundaries of the controlled region are encoded using links that are connected to a shared vertex representing the *outside*. Outgoing (incoming) links are continuously discharging (receiving) vehicles via dedicated turn rates representing the average amount of vehicles that can leave (enter) the region over time.

PDDL+ processes are used for modelling the flows of vehicles described by turn rates, that are activated when a corresponding traffic signal phase is on green. Dedicated processes are also used to measure the time spent on green by the traffic signal stages (or intergreens) on the considered junctions. PDDL+ events are used to stop flows of vehicles when the receiving link is completely full or the discharging link is empty. Finally, a dedicated action *SwitchStage* is used to model the fact that one stage is stopped and the junction is transitioning, after the intergreen, to a new stage.

With the above-mentioned constructs, it is possible to fully describe the initial status of a network and, given a plan representing a traffic signal strategy for a specified period of time, simulating the evolution of the network conditions over time.

Figure <a href="#fig:example" data-reference-type="ref" data-reference="fig:example">3</a> shows an excerpt of an initial PDDL+ state, and a plan including a traffic signal strategy. The example shows (top) that on junction `J1` a stage `stage2` is now active and has been on for 9 seconds, the intergreen times to move between stages, the snapshot occupancy and static capacity of a link `J1:linkX`, and an example of turn rate that is active during `stage2` from `J1:linkW` to `J1:linkX`. The bottom part of the figure shows how a plan strategy looks like, as a sequence of timed stage switches for each junction.

<figure id="fig:example" data-latex-placement="t">
<pre><code>...
(active J1_stage2)
(= (greentime J1) 9)
(= (intergreen J1_stage1 J1_stage2) 5)
(= (intergreen J1_stage2 J1_stage3) 6)
(= (snapshot_occupancy J1:linkX) 35)
(= (static_capacity J1:linkX) 90)
(= (turnrate J1_stage2 J1:linkW J1:linkX) 0.33)
******
15.0:(SwitchStage J1_stage2 J1_stage3)
21.0:(SwitchStage J2_stage1 J2_stage4)
34.0:(SwitchStage J1_stage3 J1_stage1)</code></pre>
<figcaption>Excerpt of PDDL+ initial network state, and of a plan encoding a traffic signal strategy.</figcaption>
</figure>

## The SCOOT2Plan System

Automatically extracting most of the knowledge required to construct a dynamic traffic model from SCOOT is straightforward: SCOOT’s ASTRID contains the topology of the system and the rules for the operation of the traffic signals at each junction in the SCOOT region. Complementing that, SCOOT’s messages (examples shown in Figure <a href="#fig:m20-37" data-reference-type="ref" data-reference="fig:m20-37">1</a>) record the history of the changing traffic signal stages, and the counts of traffic flowing past sensors. Take for example the “demands" on a region: SCOOT records the traffic entering a region via the traffic counts shown in M20 messages within boundary links, and these records can be used to give the actual flows into the region in validation mode (refer to (a) below), to be used to calculate the likely flows of some future time period. Likewise generating an historical SCOOT plan, to be used in an external simulator, is a question of extracting traffic signal changes from the M37 message.

The $`SCOOT2Plan`$ system generates the network conditions for a particular time and duration from SCOOT data. In this section we outline those aspects which require novel extraction procedures. It is important to emphasise that the state information extracted from SCOOT can be used in one of two modes: (a) for use with the AI Planner (PDDL+) simulation of a SCOOT plan (extracted from the M37 messages). This mode is used to validate the simulation, as it can be compared to a traffic distribution generated only the SCOOT sensor values. (b) for use with the AI Planner (PDDL+) simulation of a newly generated traffic strategy, to test out the effectiveness of that strategy before being implemented. The information that the PDDL+ simulator requires that is not so easy to extract, is detailed below.

### Link Exit Flows

We need to estimate the amount of traffic exiting the end of a link `LinkY` through a junction `Ji` during greentime. We can base this value on the pre-defined SCOOT saturation occupancy parameter introduced in the section on SCOOT above. This is an estimate of the average flow out of traffic during greentime. We need to moderate this, however, in two ways:

- if a link has a snapshot occupancy of X, then a portion of X may be queueing in front of a junction, and a portion will be in free flow along the link. Given the average flow past the sensor on a link (derived from M20), we can use the length of a link, and the likely traffic speed to estimate the amount of traffic in free flow, and hence use this to limit the amount of traffic that can escape from that link. In fact, the snapshot occupancy must exceed this minimum value for the model to allow a quantity of traffic to escape the link;

- if a proportion of traffic is destined to reach a link `LinkW` via junction `Ji`, then the snapshot occupancy of `LinkW` must not exceed the maximum value for traffic to enter, namely the static capacity as defined in previous sections.

### Turn Rate Probability (TRP)

The proportion of traffic leaving link `LinkY` that chooses to exit `Ji` via an *exit link* `LinkW` determines the “turn rate probability" or `TRP(LinkY,LinkW)`, of a vehicle approaching the `Ji` on `LinkY`. Here we define `LinkY` as a *feeder* link for `LinkW`. Finding a full set of accurate TRPs for each link, over a specified duration of time of the day, and day of the week, is essential to underpin an accurate simulation. There exists different ways to estimate TRPs, including the use of Origin-Destination matrices, but they all rely on full sets of data which very often are not available. Rather, we use the SCOOT data which does exist in any SCOOT region, and we combine it with considering the following constraints.

``` math
\begin{equation}
     \sum_{i \in exit-link(l)} TRP(l,i) = 1,\,\forall l \in Links
\end{equation}
```

``` math
\begin{equation}
     c(l) = \sum_{i \in feeder(l)} (c(i) \times TRP(i,l)),\,\forall l \in Links
\end{equation}
```

The first constraint encodes that traffic must choose exactly one link for exiting a junction, the second represents the fact that over a similar period of time, the number of vehicles (*c(l)* entering a link is equal to the amount of vehicles received by all the feeder links.

Here we use the historical SCOOT counts and these constraints to estimate the TRP. Our current algorithm fixes the first constraint, and uses the second constraint over the whole region to give a fitness estimate of a set of TRPs. It then uses a simple hill climbing algorithm to tune the TRPs to the considered time period.

### Snapshot Occupancy

The snapshot occupancy is needed to form part of the PDDL+ state description. However, the SCOOT system’s sensor records flows (traffic per second) from physical loop sensors, and hence it has no explicit understanding of the amount of vehicles within a whole link. As well as extracting this information from SCOOT to form part of the initial state, we can also use the same method to derive a simulation “trace" based wholly on the SCOOT sensor counts and the traffic signal positions recorded in the M20 and M37 messages. In other words, we use the latter as the basis of the “estimated snapshot occupancy" as shown in the architecture diagram.

To achieve this, we need to convert the flow values over each sensor into an equivalent snapshot occupancy $`S(L)`$ for the link $`L`$, at every time point $`T`$ of the model’s simulation. $`S(L)`$ depends on whether T is within the green time of the link’s downstream traffic signals, or not. We use Figure <a href="#fig:scoot2snap" data-reference-type="ref" data-reference="fig:scoot2snap">4</a> to explain how the value of $`S(L)`$ is calculated.

<figure id="fig:scoot2snap">
<img src="figures/scoot2.png" />
<figcaption>SCOOT2Snap Calculation of snapshot occupancy.</figcaption>
</figure>

The diagram covers the traffic signal cycle with regards to link: TA represents the end of green time of that link, and TB is the end of the last green time. In the diagram four SCOOT parameters are used: **P3**: The Standing Queue at a junction; **P4**: The amount of traffic flowing into a link over a cycle; **P5**: The amount of green time recorded during the last cycle, and **P6**: The estimated average flow rate out of the end of the link during greentime.

We make the assumption that P4, the amount of traffic, comes into the link smoothly, at an average value, over the cycle-time. This value is defined as $`avgF`$, P4 divided by the cycle-time. Assuming the link is not saturated, then from the average assumption, and from a book approximation of how much length of a link a traffic unit uses, we can derive an amount of traffic per unit length $`avgTL`$ which is in flow over a given length of link, and hence estimate the vehicles in free flow as $`LC/avgTL`$, where LC is the link’s static capacity minus any length taken up by standing traffic.

In the case where T is not-green (the top bar in Figure <a href="#fig:scoot2snap" data-reference-type="ref" data-reference="fig:scoot2snap">4</a>), then we calculate $`S(L)`$ as the addition of the average flow rate multiplied by the time in red, plus the standing queue before the cycle, plus the estimated amount of traffic in free flow. The total amount of traffic in the link at the end of non-green time, $`ng(L)`$, is used as part of the calculation of the snapshot occupancy of the link at times *when it is in green time*. The following equation describes how $`S(L)`$ is calculated according to the status of T:

``` math
\begin{equation}
   S(L)= \begin{cases} 
     (T-TB)* avgF + P3 + LC/avgTL,  \\ \textit{if T is non-green}\\
    ng(L) - (P5 - (TA-T)) * (P6 - avgF), \\ \textit{if T on green}
   \end{cases}
\end{equation}
```

In conclusion, $`S`$ can be estimated for all links which have SCOOT sensors from the M20/M37 message values.

# CASE STUDY

To empirically assess the capabilities of the proposed AI planning-based simulation architecture, here we consider real-world historical data collected from a region controlled via SCOOT system. The modelled region is situated in West Yorkshire, United Kingdom, specifically within the Kirklees council. It consists of a major corridor that links the Huddersfield ring road with the M1 highway and the southern part of the Kirklees council. It is heavily used by commuters and by delivery vans to get to the centre of the Huddersfield town, or to move between the M62 and the M1 highways. The corridor is approximately 1.3 kilometres long, and consists of 6 junctions and 34 road links. Each junction has between 4 and 6 stages, and between 10 and 17 valid traffic movements. A simplified schema of the considered urban region is shown in Figure <a href="#fig:region" data-reference-type="ref" data-reference="fig:region">5</a>, in terms of links, junctions, and connections with the outside region.

<figure id="fig:region" data-latex-placement="t">
![](figures/maps.png)
<figcaption>A simplified overview of the modelled corridor, in terms of junctions, links, and connection with the outside region (rectangles). The corridor is not correctly scaled.</figcaption>
</figure>

We considered historical data collected in January 2022, as COVID-related movement restrictions were lifted in the United Kingdom. We identified a week day and a weekend day where no major disruptions were recorded for the considered region, no major event happened, and no faults were recorded on the SCOOT infrastructure – to reduce the probability of noisy sensors readings. According to the aforementioned criteria, we selected Wednesday the 26th of January and Saturday 30th. We run a 15-minutes simulation of the modelled region during the morning peak hour, at lunch time, and at evening peak hour for the weekday, and at noon for the Saturday scenario.

Figure <a href="#fig:link_comp" data-reference-type="ref" data-reference="fig:link_comp">6</a> compares the snapshot occupancy estimated from SCOOT (blue) and simulated by the AI planning system (red) on a major link of the corridor, linking J4 and J5, during the morning peak (top) and over the week end (bottom). The presented behaviour is quite similar to what observed for other links of the region: the simulation is very accurate during rush hours, and tend to be less accurate when there is limited traffic over the week end. This is likely due to the fact that with limited traffic, it is necessary to predict the behaviour of each vehicle correctly, while in the presence of a significant amount of traffic behaviours become more predictable and fluctuations are more stable. Overall, on a link-by-link basis, the proposed approach can generally accurately simulate traffic movements.

<figure id="fig:link_comp">
<p>![](figures/26-comp-good.png) ![](figures/30comp-bad.png)</p>
<figcaption>The snapshot occupancy estimated from SCOOT (blue) and simulated by the AI planning system (red) on a major link of the corridor, linking J4 and J5, during the morning peak (top) and over the week end (bottom).</figcaption>
</figure>

Finally, Figure <a href="#fig:link_comp_all" data-reference-type="ref" data-reference="fig:link_comp_all">7</a> shows the accuracy of the simulation on the whole traffic network by reporting the average normalised difference between the estimated SCOOT snapshot occupancy and the predicted snapshot occupancy on 15 minutes of the evening peak hour. Overall, the simulated behaviour is accurately reproducing what measured by the SCOOT sensors, and the average difference is generally around 10%. Unsurprisingly, accuracy performance tend to slightly deteriorate over time, as the traffic in the region gets more and more driven by incoming demand.

<figure id="fig:link_comp_all">
<img src="figures/26N.PNG" />
<figcaption>The average normalised difference between the estimated SCOOT snapshot occupancy and the predicted snapshot occupancy on 15 minutes of the evening peak hour.</figcaption>
</figure>

# CONCLUSIONS

In this paper we presented an approach that allows to leverage on the strengths of AI, in particular automated planning, to craft urban traffic simulators that can help to assess the impact of traffic signal strategies. As the generation of traffic simulation models for traditional tools such as VISSIM or AIMSUN is expensive and time-consuming, our approach is designed to support the generation of accurate and modular AI-enabled traffic simulators for urban regions.

The proposed approach relies on two main modules: (i) SCOOT2Plan that is in charge of extracting and processing symbolic knowledge about the network to model, as well as traffic data, from a deployed SCOOT system, and (ii) the AI Planning module that simulates the traffic evolution on the considered region according to the domain knowledge model encoded in PDDL+. The PDDL+ language supports a verifiable, concise, and declarative symbolic representation of the dynamics to model, and is therefore the ideal cornerstone for designing and maintaining complex models. We tested the proposed approach on real-world data from a major corridor of a town of the United Kingdom, simulating the evolution of traffic at different days and times. Our experimental analysis demonstrated that the simulator is capable of accurately represent the traffic evolution on the considered region. Further, the proposed architecture can be transferred to different urban regions where SCOOT is in operation with minimal changes.

Future work will focus on extending the capabilities of the simulator by considering a wider range of actions that can be simulated, for instance the impact of variable signal messaging or variable speed limits, and in testing the proposed approaches on different urban regions.

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-ALLAM201980" class="csl-entry">

Allam, Zaheer, and Zaynah A. Dhunny. 2019. “On Big Data, Artificial Intelligence and Smart Cities.” *Cities* 89: 80–91.

</div>

<div id="ref-ANTONIOU2019284" class="csl-entry">

Antoniou, Grigoris, Sotiris Batsakis, John Davies, et al. 2019. “Enabling the Use of a Planning Agent for Urban Traffic Management via Enriched and Integrated Urban Data.” *Transportation Research Part C: Emerging Technologies* 98: 284–97.

</div>

<div id="ref-DBLP:journals/jair/FoxL06" class="csl-entry">

Fox, Maria, and Derek Long. 2006. “Modelling Mixed Discrete-Continuous Domains for Planning.” *J. Artif. Intell. Res.* 27: 235–97.

</div>

<div id="ref-ghallab2004automated" class="csl-entry">

Ghallab, Malik, Dana Nau, and Paolo Traverso. 2004. *Automated Planning: Theory and Practice*. Elsevier.

</div>

<div id="ref-soton75132" class="csl-entry">

Hounsell, N., and M. McDonald. 1990. *ASTRID: Automatic SCOOT Traffic Information Database*. Project Report. Transport Research Laboratory.

</div>

<div id="ref-DBLP:conf/aips/McCluskeyV17" class="csl-entry">

McCluskey, Thomas Leo, and Mauro Vallati. 2017. “Embedding Automated Planning within Urban Traffic Management Operations.” *Proceedings of ICAPS*, 391–99.

</div>

<div id="ref-DBLP:conf/aips/PercassiSV21" class="csl-entry">

Percassi, Francesco, Enrico Scala, and Mauro Vallati. 2021. “Translations from Discretised PDDL+ to Numeric Planning.” *Proceedings of ICAPS*, 252–61.

</div>

<div id="ref-pozancoline" class="csl-entry">

Pozanco, Alberto, Susana Fernández, and Daniel Borrajo. n.d. “On-Line Modelling and Planning for Urban Traffic Control.” *Expert Systems*.

</div>

<div id="ref-SCOOT" class="csl-entry">

Taale, H, W. C. M Fransen, and J. Dibbits. 1998. “<span class="nocase">The second assessment of the SCOOT system in Nijmegen</span>.” *IEEE Road Transport Information and Control*.

</div>

<div id="ref-DBLP:conf/aaai/VallatiMSCM16" class="csl-entry">

Vallati, Mauro, Daniele Magazzeni, Bart De Schutter, Lukás Chrpa, and Thomas Leo McCluskey. 2016. “Efficient Macroscopic Urban Traffic Models for Reducing Congestion: A PDDL+ Planning Approach.” *Proceedings of AAAI*, 3188–94.

</div>

<div id="ref-DBLP:conf/itsc/VallatiSC21" class="csl-entry">

Vallati, Mauro, Enrico Scala, and Lukás Chrpa. 2021. “A Hybrid Automated Planning Approach for Urban Real-Time Routing of Connected Vehicles.” *Proceedings of ITSC*, 3821–26.

</div>

<div id="ref-xie2012schedule" class="csl-entry">

Xie, Xiao-Feng, Stephen Smith, and Gregory Barlow. 2012. “Schedule-Driven Coordination for Real-Time Traffic Network Control.” *Proceedings of ICAPS*.

</div>

</div>

[^1]: $`^{1}`$Saumya Bhatnagar and Rongge Guo and Thomas L. McCluskey and Mauro Vallati are with the University of Huddersfield, Huddersfield, United Kingdom. Rongge Guo and Mauro Vallati were supported by a UKRI Future Leaders Fellowship \[grant number MR/T041196/1\]. `m.vallati@hud.ac.uk`

[^2]: $`^{2}`$Keith McCabe is with Simplifai Systems Ltd., Huddersfield, United Kingdom.

[^3]: $`^{3}`$Enrico Scala is with the University of Brescia, Brescia, Italy.

[^4]: https://www.civil.iitb.ac.in/tvm/nptel/542_CellTrans/web/web.html
