---
title: "AI-Enabled Connected Autonomous Vehicles Sustainable Routing in Urban Areas"
authors: ["Salvatore Fiorentino", "Carmine Dodaro", "Marco Maratea", "Mauro Vallati"]
venue: "28th IEEE International Conference on Intelligent Transportation Systems, ITSC 2025, Gold Coast, Australia, November 18-21, 2025"
year: 2025
type: "conference"
doi: "10.1109/ITSC60802.2025.11423435"
url: "https://doi.org/10.1109/ITSC60802.2025.11423435"
pages: "1819-1824"
publisher: "IEEE"
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:conf/itsc/FiorentinoDMV25"
abstract: "Rapid urbanisation exacerbates traffic congestion, posing significant challenges to economic productivity, environmental quality, and quality of life. Connected and Autonomous Vehicles (CAVs) can support traffic authorities in addressing congestion issues by directly affecting traffic movements by communicating paths and routes to vehicles navigating the controlled region. While AI-enabled CAV routing has demonstrated potential in reducing congestion, the sustainability aspects of these strategies are usually overlooked, and require dedicated approaches. This paper extends a state-of-the-art AI-enabled routing framework to explicitly incorporate sustainability aspects, under the form of explicit emissions reduction. We evaluate the extended framework on real-world historical data for two urban networks, one in the UK and one in Italy. The results confirm the ability of the designed optimisation approaches in reducing emissions."
---

> **Author accepted manuscript.** Salvatore Fiorentino, Carmine Dodaro, Marco Maratea, Mauro Vallati. AI-Enabled Connected Autonomous Vehicles Sustainable Routing in Urban Areas. 28th IEEE International Conference on Intelligent Transportation Systems, ITSC 2025, Gold Coast, Australia, November 18-21, 2025, 2025.
> Published version: https://doi.org/10.1109/ITSC60802.2025.11423435

# AI-Enabled Connected Autonomous Vehicles Sustainable Routing in Urban Areas

Salvatore Fiorentino, Carmine Dodaro, Marco Maratea, Mauro Vallati

## Abstract

Rapid urbanisation exacerbates traffic congestion, posing significant challenges to economic productivity, environmental quality, and quality of life. Connected and Autonomous Vehicles (CAVs) can support traffic authorities in addressing congestion issues by directly affecting traffic movements by communicating paths and routes to vehicles navigating the controlled region. While AI-enabled CAV routing has demonstrated potential in reducing congestion, the sustainability aspects of these strategies are usually overlooked, and require dedicated approaches. This paper extends a state-of-the-art AI-enabled routing framework to explicitly incorporate sustainability aspects, under the form of explicit emissions reduction. We evaluate the extended framework on real-world historical data for two urban networks, one in the UK and one in Italy. The results confirm the ability of the designed optimisation approaches in reducing emissions.

# Introduction

The rapid pace of urbanisation worldwide is leading to increasingly severe traffic congestion in urban areas, posing significant challenges to economic productivity, environmental quality, and overall quality of life (Buchanan and Gunn 2015).

Connected Autonomous Vehicles (CAVs) can transform urban mobility and traffic management (Shladover 2018; Nikitas et al. 2019). By integrating connectivity and autonomous driving, CAVs hold the potential to deliver substantial benefits, including enhanced safety, reduced carbon emissions, and improved travel times (Campisi et al. 2021; Vallati and Chrpa 2018; Kopelias et al. 2020; Nikitas et al. 2021). A key enabler is the ability of CAVs to communicate via Vehicular Ad Hoc Networks (VANETs). Specifically, Vehicle-to-Infrastructure (V2I) communication allows traffic controllers to interact with individual vehicles, hence actively manage traffic flow by directing vehicles along optimised routes to their destinations (Vallati et al. 2021; Cardellini et al. 2023).

While the advantages of CAVs routing are well-investigated (Vallati et al. 2021; Jiang et al. 2024), a crucial and increasingly important consideration is the environmental impact and sustainability of these routing strategies. In this context, AI approaches can support the explicit incorporation of sustainability aspects, such as emissions reductions, into the optimisation processes (Guo et al. 2023). This is a crucial aspect that is often overlooked by centralised and decentralised routing approaches, in favour of maximised delay reduction (Li et al. 2023).

In this paper, we build on top of state-of-the-art research in the field of AI-enabled centralised routing in urban areas (Cardellini et al. 2023) to ensure that sustainability aspects are taken into account in the routing process. The framework proposed in (Cardellini et al. 2023) allowed to achieve good performance in terms of congestion reduction in urban areas, but does lack the ability to consider emissions and to appropriately optimise the movement of vehicles with different emission profiles, such as HGVs or electric vehicles.

The contribution of this paper can be summarised as follows:

1.  We extend the framework in (Cardellini et al. 2023) by considering sustainability issues, in particular related to emission reduction;

2.  Specifically, we enhance the modules involving preprocessing and optimisation by taking into account the risk of improving emissions, added as an additional input to the modules. The optimisation module is making use of Answer Set Programming (ASP) (Brewka et al. 2011; Calimeri et al. 2020), a declarative knowledge representation and reasoning language that proved efficient in solving tasks involving combinatorial optimisation in a range of transport-related applications, including (Cardellini et al. 2023; Eiter et al. 2020; Abels et al. 2019).

3.  We empirically asses the extended framework on two urban areas: Bologna, Italy and Milton Keynes, United Kingdom. Results show that ASP is a suitable tool to support the sustainable routing of CAVs.

The paper is structured as follows. Section <a href="#sec:fram" data-reference-type="ref" data-reference="sec:fram">2</a> reviews the reference framework. Section <a href="#sec:prep" data-reference-type="ref" data-reference="sec:prep">3</a> and <a href="#sec:opt" data-reference-type="ref" data-reference="sec:opt">4</a> describe the two modules of the framework that were significantly extended. The evaluation of the extended framework then takes place in Section <a href="#sec:exp" data-reference-type="ref" data-reference="sec:exp">5</a>. The paper ends in Section <a href="#sec:conc" data-reference-type="ref" data-reference="sec:conc">6</a> with final remarks and possible topics for future research.

# The Reference Framework

In this section we review the framework proposed in (Cardellini et al. 2023), that our work is based on.

The framework is presented in Figure <a href="#fig:region" data-reference-type="ref" data-reference="fig:region">1</a> and is made of four phases connected mainly in sequence: $`(i)`$ Preprocessing, $`(ii)`$ Search, $`(iii)`$ Optimisation, and $`(iv)`$ Monitoring and Execution. The input of the first module is the problem, while the output of the last, which corresponds to the output of the framework, is the quality we aim to measure. In other words, the problem is the description of traffic conditions, and a set of CAVs to be routed. The final outcome is the implementation (in simulation, in this case) of the generated route(s), and the metrics evaluation. There may be a feedback loop from the last to the first modules if something goes wrong at the time of execution. Additionally, most of the modules may take, as a further input, a Risk or an Optimisation Metrics (in terms of e.g., a function to be optimised) to be considered and evaluated.

In the rest of the section we briefly describe the modules that remain basically unchanged, in two separate subsections. Then, the following two sections instead present the remaining modules and their updates to deal with congestion issues – which represent a main contribution of this work.

<figure id="fig:region" data-latex-placement="t">
<embed src="figures/RiskFramework.eps" />
<figcaption>The framework leveraged on to deal with traffic distribution and emissions reduction.</figcaption>
</figure>

## Search

Given a simplified representation of the network (provided by the *Preprocessing* that will be presented in the next section) and the current traffic conditions, this phase aims at identifying suitable routes for every vehicle and computing range of times in which the vehicles will enter or exit each link of the considered path.

The origin and destination of each vehicle approaching the network is known when it enters the region; this is because it can be communicated via a VANET, and it is the goal of the framework to generate a route for each vehicle. In our approach, for all the incoming vehicles, the search phases computes all the possible (acyclic) paths in the graph network which connect source and target streets. This results in a a very large (possibly exponential) number of routes, particularly critical in the case of large urban networks. To reduce this number, the *Search* phase takes an additional step by grouping together similar routes, and then taking a subset from each group (according to a heuristic, which considers how to order each solution and how many solutions have to be brought to the next phase). This will allow the *Optimisation* phase, presented in Section <a href="#sec:opt" data-reference-type="ref" data-reference="sec:opt">4</a>, to consider a diversified set of routes to better distribute the traffic.

The identification of routes also involves the assessment of corresponding time windows, which define the expected time at which vehicles will enter and exit a given link on the path. While an accurate computation is expensive, an approximate time window can be calculated via a relaxation procedure. To give an intuition, the minimum time in which a vehicle enters and exits a street in a route can be computed as if in free flow conditions, meaning the vehicle is not slowed down and the streets are navigated at maximum speed. Instead, a maximum exit time can be computed by analysing how many vehicles would be expected at the street at its minimum entry time, and then reduce the expected vehicle’s speed accordingly. This lead to computations of time windows with is, of course, not precise; however, it can still provide useful information on the expected time in which a vehicle will reach a link, hence supporting the simulation of traffic evolution in the network.

It is worth reminding that this phase does not select the best route to assign to a considered vehicle, but instead provides a list of promising routes to the Optimisation phase in Section <a href="#sec:opt" data-reference-type="ref" data-reference="sec:opt">4</a>, that will then be in charge of performing the selection for the best route.

## Monitoring and Execution

This phase is in charge of implementing the route(s) selected by the optimisation module, and monitoring the traffic conditions of the controlled network. To test and assess the framework and the proposed implementation, we rely on <span class="smallcaps">sumo</span> (López et al. 2018), which is a state-of-the-art Urban Mobility Simulator.

This module is a crucial element of the architecture, as the routes have been selected using a high-level abstraction of the considered network, thus it is needed in order to check that the high-level routes computed can be applied in practice. Among other aspects, we leave to this component the job of simulating the flow of traffic light at intersections, following the switching phases of traffic lights. The overtakes among vehicles, the use of lanes, and the order in which vehicles are queued in traffic are other aspects that were overlooked in the previous phases and can lead to discrepancies between expected and actual traffic conditions: These correspond to possible instantiation of the feedback loop mentioned above, given they are provided as feedback to the search module, that takes them into account to define the current state of the network. Further, there may be significant disruptions that are affecting the availability of part of the network. As another example, a car accident can happen (they can be simulated in SUMO by modifying the behaviour of drivers): this kind of events can reduce the capacity of roads, or completely block portions of the network, according to severity. This information is then fed back to the Preprocessing module, that needs to update its internal representation of the network and of the links.

Overall, this module simulates the more traditional roles of traffic authorities, enhanced with the ability to communicate with CAVs navigating the region.

# Preprocessing

This section describes the preprocessing step of the framework. First, we outline the general approach of this phase. Then, we detail the novel components introduced to address sustainability-related risks.

## Abstracting the network

The Preprocessing phase is designed to reduce the complexity of the problem by simplifying the road network under consideration. This step is essential to ensure tractability and scalability of the search space in the subsequent phases of the framework, as already discussed in (Cardellini et al. 2023).

In more details, the preprocessing step takes as input the structure of the network, the list of newly arriving vehicles to be routed, and the current position of vehicles that already have an assigned route. The output is a simplified logical representation of the network, which models the search space for viable and effective routing solutions.

The core functionality of this phase remains consistent with previous work, as some of the risk-related filtering mechanisms, initially introduced to minimise accident probability and congestion, also contribute indirectly to emission reduction. By avoiding high-risk routes that are prone to accidents or gridlocks, the framework promotes smoother traffic flow, thereby limiting vehicle idling and frequent acceleration or braking, which are known contributors to elevated emissions.

Specifically, the preprocessing phase filters out:

- Paths composed of very short links separated by traffic lights or junctions. These segments, while supporting minor traffic flows, can become problematic when exposed to high volumes of vehicles, increasing both the likelihood of accidents and the risk of stop-and-go traffic, both of which contribute to excess emissions.

- Routes that traverse narrow streets with high pedestrian activity or on-street parking dynamics. These environments are prone to unpredictable interruptions, which may severely disrupt the continuity of traffic and lead to inefficient driving behaviour.

Thus, although originally designed with safety and congestion in mind, these exclusions serve a dual purpose by facilitating more energy-efficient and environmentally sustainable traffic patterns.

## Extracting information

An additional key objective of the preprocessing phase is the extraction of relevant information from the map to support downstream decision-making. In the context of risk-aware routing, this involves identifying critical segments of the network where specific risks, such as environmental impact, are significantly higher than in other areas.

In this work, with a focus on sustainability, we introduce a methodology for extracting the risk of $`\text{CO}_2`$ emissions across the network. This results in the generation of a pollution risk index, which quantifies the environmental cost associated with traversing specific road segments. This index is then integrated into the optimisation process, guiding the search toward routes that minimise overall emissions.

To support this goal, we propose a novel model that formalises the concept of pollution risk. For a given vehicle $`v`$ assigned to a route $`r`$, the associated emission risk is computed as the aggregated pollution risk of all segments along the path. This is denoted by $`risk(v, r)`$ and serves as a critical factor in evaluating and comparing candidate routes during optimisation. More formally, the pollution risk associated with assigning vehicle $`v`$ to route $`r`$ is defined as:
``` math
\begin{align*}
    risk(v, r) = \sum_{(s_1,s_2) \in R} risk_s(s_1, s_2, e, c)
\end{align*}
```
where $`(s_1, s_2)`$ represents a segment of the route $`r`$, $`e`$ is the emission class of vehicle $`v`$, and $`c`$ denotes the estimated congestion level on the segment.

The segment-level pollution risk, $`risk_s(s_1, s_2, e, c)`$, is computed using:
``` math
\begin{align*}
    risk_s(s_1, s_2, e, c) = \sum_{t \in \{1 \ldots  T\}} emissions(s_1, s_2, e, c, t) \cdot \ln(t)
\end{align*}
```
where $`emissions(s_1, s_2, e, c, t)`$ is the emission value obtained through simulation (e.g., using SUMO) at time step $`t`$ for the specified segment, emission class, and congestion condition. The logarithmic weighting factor $`\ln(t)`$ emphasises later stages of the simulation, capturing the cumulative effect of emissions over time, up to a total simulation horizon $`T`$. The rationale behind this formulation is as follows. The simulation is local, meaning it considers only the segment between streets $`s_1`$ and $`s_2`$, along with their directly connected incoming and outgoing links. However, the actual traffic flow during real-world execution may differ from the simulated one, potentially resulting in discrepancies in estimated $`\text{CO}_2`$ emissions. For example, the optimiser might erroneously favour a shorter but highly congested route over a longer but smoother one, leading to suboptimal environmental outcomes. To mitigate this issue, we introduce time as a weighting factor in the risk computation. By biasing the emission estimates with the logarithm of the traversal time, the model penalises segments that are likely to induce delays due to congestion. In this way, a longer traversal time between $`s_1`$ and $`s_2`$ acts as an indicator of potential congestion, increasing the estimated risk and encouraging the selection of routes with more consistent and fluid traffic conditions during the actual deployment of the routing strategy.

At the end of the process, the risk values are normalised to a scale between 0 and 100. The normalised value $`n(x)`$ for a given raw risk score $`x`$ is computed as $`n(x) = \frac{x}{x_{\text{max}}}`$, where $`x_{\text{max}}`$ is the max risk value observed across all segments. To avoid distortion caused by outliers (i.e., segments with very high pollution risk values that could skew the normalisation and compress the remaining values towards zero) a logarithmic transformation is applied prior to normalisation.

# Optimisation

Given the set of candidate routes produced by the search step, the Optimisation module is responsible for selecting the most suitable route to assign to each vehicle. In principle, this step can adopt one of two approaches: it may focus on individual route optimisation, tailoring the route to the needs of a specific vehicle or group of vehicles; alternatively, it may adopt a network-level perspective, aiming to optimise the overall traffic flow across the system. In this work, we adopt the latter approach as our goal is to minimise global traffic congestion by explicitly incorporating risk factors, such as pollution hotspots, into the optimisation process.

After the Search phase identifies a diverse set of viable shortest routes, the next step is to determine the optimal global solution, i.e., the one that minimises overall emissions and improve the environmental efficiency of the road network. Rather than optimising each vehicle’s route in complete isolation, our approach performs sequential route optimisation, where each vehicle is optimised individually, while taking into account the routes already assigned to previously scheduled vehicles. This allows the system to progressively build a globally coherent traffic configuration that reduces congestion and exposure to high-emission segments.

As in (Cardellini et al. 2023), we adopt ASP (Calimeri et al. 2020) as the underlying approach for the optimisation phase. ASP is a well-established declarative programming paradigm that enables the modelling and solving of complex combinatorial problems through logical rules and constraints. For a comprehensive overview of ASP, we refer the reader to (Brewka et al. 2011). In the following, we introduce only the concepts needed to understand the encoding designed for our emission-aware traffic routing problem.

Solving problems with ASP usually requires four steps:

1.  **Domain Modelling.** The first step involves expressing the problem domain in ASP syntax, including both input and output data. ASP uses a relational notation, often mapping directly to database-like structures. For instance, a vehicle can be represented as:
    ``` math
    \texttt{vehicle(ID,Type)}
    ```
    where `ID` identifies the vehicle and `Type` denotes its category (e.g., based on emission class).

    Similarly, the possible routes available to a vehicle are encoded as:
    ``` math
    \texttt{possibleRouteOfVehicle(VID,RID)}
    ```
    indicating that a specific route `RID` is a viable option for a given vehicle `VID`.

    The pollution risk associated with a segment, previously defined as the function $`risk_s(s_1, s_2, e, c)`$ in Section <a href="#subsec:prep-extracting" data-reference-type="ref" data-reference="subsec:prep-extracting">3.2</a>, is represented as:
    ``` math
    \texttt{risk(S1,S2,EC,CL,RV)}
    ```
    where `S1` and `S2` are consecutive streets, `EC` identifies the emission class of the vehicle, `CL` reflects the local traffic condition, and `RV` quantifies the pollution risk.

2.  **Candidate Generation.** This phase defines the search space by generating candidate solutions. For example, the ASP rule `{solutionRoute(V, R) : possibleRouteOfVehicle(V, R)} = 1 :- vehicle(V, Type).` selects exactly one route for each vehicle.

3.  **Constraint Checking.** In this step, constraints are introduced to eliminate invalid solutions. For example, the rule `:- enter(V, S, T), vehicle(V, Type), capacity(S, Max), nVehicleOnStreet(S, T, N), N > Max.` ensures that no road segment exceeds its capacity at any time `T`. If more vehicles than allowed are found on street `S` at time `T`, the candidate solution is rejected.

4.  **Objective Optimisation.** Finally, the best solution is selected based on a defined objective function. In our case, the goal is to minimise the total pollution risk associated with the selected routes. This is encoded using a weak constraint: `:`$`\sim`$` vehicle(V,1), solutionRoute(V,R), emissionClass(V,EC), indexStreetOnRoute(S1,R,I), indexStreetOnRoute(S2,R,I+1), enter(V,S1,T), congestion(S1,T,CL), risk(S1,S2,EC,CL,RV). [RV@1]`

    This rule penalises the selection of routes with high pollution risk, where `RV` is a numeric value measuring the pollution risk (as seen before). The optimiser will favour solutions that minimise the sum of these weights across all vehicles.

A full description of the ASP encoding out of the scope of this paper. Hence, we provide the repository[^3] where all the material used for this work can be found.

# Empirical Evaluation

To evaluate the effectiveness of our proposed approach, we employed the <span class="smallcaps">sumo</span> traffic simulator and examined two distinct urban environments: Bologna and Milton Keynes. The Bologna scenario, a commonly used case study (Bieker et al. 2014), represents the traffic network around the “Andrea Costa" road, home to the football stadium in Bologna, Italy’s seventh most populous city (approximately $`400,000`$ residents). As illustrated in Fig. <a href="#fig:region1" data-reference-type="ref" data-reference="fig:region1">2</a> (top), this network comprises over $`110`$ intersections and more than $`170`$ road segments, totalling over 33 kilometres in length. The simulation incorporated traffic demand during Bologna’s peak morning hour (8:00 to 9:00 AM), involving $`8,620`$ vehicles.

<figure id="fig:region1" data-latex-placement="t">
<img src="figures/Bologna.png" />
<embed src="figures/MiltonKeynes.eps" />
<figcaption>The considered urban areas: Andrea Acosta in Bologna, Italy (top) and central Milton Keynes, United Kingdom (bottom).</figcaption>
</figure>

The second scenario considers Milton Keynes, representing the most populous town in Buckinghamshire, UK (approximately $`230,000`$ inhabitants). The considered network, shown in Fig. <a href="#fig:region1" data-reference-type="ref" data-reference="fig:region1">2</a> (bottom), covers about $`2.9`$ square kilometres and includes over 25 junctions and 50 links, with a total length exceeding $`45`$ kilometres. This model simulates the morning rush hour using historical traffic data (8.00-9.00 AM on non-holiday weekdays) provided by the Milton Keynes Council, collected via regional sensors between December 2015 and December 2016. Traffic signal information was also supplied by the Council, and the model was calibrated and validated. During the morning peak, around $`1,900`$ vehicles enter the simulation, with primary traffic flows from North to South-East and West to East, reflecting the location of major residential zones in the North and West of the modelled area.

Within the considered areas, to assess the ability of reducing emissions, in our scenarios we designed a 50-50 split between electric and internal combustion engine (ICE) vehicles. This allows to effectively understand the ability of the approach in handling multiple classes of vehicles, with different emissions figures. While the framework can handle multiple types of vehicles, the focus on this two classes aims at neatly highlighting the reasoning and capabilities of the approach.

To interface with the <span class="smallcaps">sumo</span> simulation environment, our methodology leverages the TraCI interface[^4] (Wegener et al. 2008). TraCI allows real-time acquisition of network conditions, communication with approaching vehicles, and supports the dissemination of updated routing information to vehicles. All the experiments were run on a MacBook Air with a 2.5 GHz Apple M3 quad-core, with 24 GB of RAM.

<table id="tab:empirical-results-Bologna">
<caption>Performance observed when the proposed approach is used (V2), or it is not, differentiating between the state-of-art approach (V1) or real-world historical traffic data (Original) from the Bologna’s urban area.</caption>
<thead>
<tr>
<th style="text-align: left;"><span>2-4</span></th>
<th colspan="3" style="text-align: center;">Bologna</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><strong></strong></td>
<td style="text-align: center;">Original</td>
<td style="text-align: center;">V1</td>
<td style="text-align: center;">V2</td>
</tr>
<tr>
<td style="text-align: left;"><strong>ICE</strong></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">Avg. <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mtext mathvariant="normal">CO</mtext><mn>2</mn></msub><annotation encoding="application/x-tex">\text{CO}_2</annotation></semantics></math>[g]</td>
<td style="text-align: center;">2,098</td>
<td style="text-align: center;">4,878</td>
<td style="text-align: center;">2,925</td>
</tr>
<tr>
<td style="text-align: left;">Avg. Waiting[s]</td>
<td style="text-align: center;">806</td>
<td style="text-align: center;">1,517</td>
<td style="text-align: center;">833</td>
</tr>
<tr>
<td style="text-align: left;">Avg. Route[m]</td>
<td style="text-align: center;">1,638</td>
<td style="text-align: center;">1,421</td>
<td style="text-align: center;">1,433</td>
</tr>
<tr>
<td style="text-align: left;"><strong>Electric</strong></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">Avg. Waiting[s]</td>
<td style="text-align: center;">768</td>
<td style="text-align: center;">1,515</td>
<td style="text-align: center;">843</td>
</tr>
<tr>
<td style="text-align: left;">Avg. Route[m]</td>
<td style="text-align: center;">1,633</td>
<td style="text-align: center;">1,457</td>
<td style="text-align: center;">1,464</td>
</tr>
<tr>
<td style="text-align: left;"><strong>Total</strong></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">Avg. <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mtext mathvariant="normal">CO</mtext><mn>2</mn></msub><annotation encoding="application/x-tex">\text{CO}_2</annotation></semantics></math>[g]</td>
<td style="text-align: center;">1,465</td>
<td style="text-align: center;">2,430</td>
<td style="text-align: center;">1,482</td>
</tr>
<tr>
<td style="text-align: left;">Avg. Waiting[s]</td>
<td style="text-align: center;">787</td>
<td style="text-align: center;">1,516</td>
<td style="text-align: center;">838</td>
</tr>
<tr>
<td style="text-align: left;">Avg. Route[m]</td>
<td style="text-align: center;">1,636</td>
<td style="text-align: center;">1,439</td>
<td style="text-align: center;">1,448</td>
</tr>
</tbody>
</table>

Let us start by taking a closer look at the Bologna scenario. Detailed results comparing the historical traffic data (original), the state-of-the art approach to distribute traffic ignoring emissions (V1), and the proposed approach where emissions are taken into account (V2) are presented in Table <a href="#tab:empirical-results-Bologna" data-reference-type="ref" data-reference="tab:empirical-results-Bologna">1</a>. Results are presented in terms of average $`\text{CO}_2`$ emissions per vehicle, average waiting time, and average route length. At a first glance, it is easy to notice that in this scenario, it is crucial to explicitly consider emissions. The comparison between V1 and V2 highlights that the newly introduced approach is very effective in limiting emissions of ICE while leveraging on the availability of electric vehicles. This results in very significant emission reduction, as well as improved level of service for the overall network in terms of waiting times – at the cost of a slightly increased average route length. When compared to the historical traffic data, however, results are less marked. There is an improvement in terms of average routes length, but this is not reflected in a very significative difference in terms of waiting times and emissions. This is likely due to the constrained nature of the Bologna network, that consists of few main roads and a large number of one-lane roads in residential areas: there is limited possibility to effectively distribute traffic in this kind of map.

<table id="tab:empirical-results-mk">
<caption>Performance observed when the proposed approach is used (V2), or it is not, differentiating between the state-of-art approach (V1) or real-world historical traffic data (Original) from the Milton Keynes urban area.</caption>
<thead>
<tr>
<th style="text-align: left;"><span>2-4</span></th>
<th colspan="3" style="text-align: center;">Milton Keynes</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><strong></strong></td>
<td style="text-align: center;">Original</td>
<td style="text-align: center;">V1</td>
<td style="text-align: center;">V2</td>
</tr>
<tr>
<td style="text-align: left;"><strong>ICE</strong></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">Avg. <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mtext mathvariant="normal">CO</mtext><mn>2</mn></msub><annotation encoding="application/x-tex">\text{CO}_2</annotation></semantics></math>[g]</td>
<td style="text-align: center;">6,433</td>
<td style="text-align: center;">1,792</td>
<td style="text-align: center;">1,766</td>
</tr>
<tr>
<td style="text-align: left;">Avg. Waiting[s]</td>
<td style="text-align: center;">2,071</td>
<td style="text-align: center;">430</td>
<td style="text-align: center;">423</td>
</tr>
<tr>
<td style="text-align: left;">Avg. Route[m]</td>
<td style="text-align: center;">2,465</td>
<td style="text-align: center;">2,141</td>
<td style="text-align: center;">2,033</td>
</tr>
<tr>
<td style="text-align: left;"><strong>Electric</strong></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">Avg. Waiting[s]</td>
<td style="text-align: center;">1,811</td>
<td style="text-align: center;">420</td>
<td style="text-align: center;">426</td>
</tr>
<tr>
<td style="text-align: left;">Avg. Route[m]</td>
<td style="text-align: center;">2,505</td>
<td style="text-align: center;">2,103</td>
<td style="text-align: center;">2,064</td>
</tr>
<tr>
<td style="text-align: left;"><strong>Total</strong></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">Avg. <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mtext mathvariant="normal">CO</mtext><mn>2</mn></msub><annotation encoding="application/x-tex">\text{CO}_2</annotation></semantics></math>[g]</td>
<td style="text-align: center;">3,331</td>
<td style="text-align: center;">928</td>
<td style="text-align: center;">914</td>
</tr>
<tr>
<td style="text-align: left;">Avg. Waiting[s]</td>
<td style="text-align: center;">1,946</td>
<td style="text-align: center;">426</td>
<td style="text-align: center;">425</td>
</tr>
<tr>
<td style="text-align: left;">Avg. Route[m]</td>
<td style="text-align: center;">2,484</td>
<td style="text-align: center;">2,122</td>
<td style="text-align: center;">2,048</td>
</tr>
</tbody>
</table>

<figure id="fig:co2_plot" data-latex-placement="t">
<embed src="figures/co2_cumulative_plot-2.png" style="width:40.0%" />
<figcaption>Cumulative <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mtext mathvariant="normal">CO</mtext><mn>2</mn></msub><annotation encoding="application/x-tex">\text{CO}_2</annotation></semantics></math> emissions over time for Milton Keynes map.</figcaption>
</figure>

A very different behaviour is shown in the Milton Keynes scenario, and presented in Table <a href="#tab:empirical-results-mk" data-reference-type="ref" data-reference="tab:empirical-results-mk">2</a>. Here, the network is a typical *Manhattan Grid*: vehicles entering the network have several alternative routes, which are of comparable length, giving the possibility to better spread the traffic through the whole map. This is confirmed by the huge gap between V1, V2 and the historical traffic data. V1 shows a dramatic improvement over Original in all considered metrics, due to the abundance of routes that allows a high degree of traffic distribution while minimising congestion. Despite this, V2 is still able to further improve metrics by reducing emissions, and improving the overall waiting time for vehicles. This is achieved by balancing the distribution of ICE (that gets prioritised to minimised pollution) and electric vehicles – which are instead facing a slightly increase in waiting times as they are more suited to enter slightly more congested areas. To shed some light into the capabilities of the approaches, Figure <a href="#fig:co2_plot" data-reference-type="ref" data-reference="fig:co2_plot">3</a> shows the evolution of the cumulative $`\text{CO}_2`$ emissions. The proposed approach (V2) is capable of reducing emissions, despite the wide available of decongested routes for moving vehicles around – as testified by the performance of the state-of-the-art approach V1.

Overall, the results indicate that the proposed approach is able to reduce emissions despite the characteristics of the networks, while at the same time distributing traffic effectively.

# Conclusion

Connected Autonomous Vehicles (CAVs), coupled with AI-enabled Intelligent Transportation Systems, provide a unique opportunity to extend traffic control with crucial sustainability features, such as emission reduction or risk minimisation. Within this context, this paper addressed the critical challenge of integrating sustainability, specifically emission reduction, into AI-enabled routing strategies for CAVs. More specifically, our contribution extends an existing state-of-the-art centralised framework by incorporating emission-related data and leveraging Answer Set Programming (ASP) to generate routes that simultaneously alleviate congestion and minimise environmental impact, by taking into account the characteristics of different classes of vehicles. Future work will focus on exploring different classes of vehicles, and different ratios of ICE-electric vehicles, and to model cases where vehicles do not follow to provided instructions – hence increasing the robustness of the overall framework on this regard.

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-abels2019train" class="csl-entry">

Abels, Dirk, Julian Jordi, Max Ostrowski, Torsten Schaub, Ambra Toletti, and Philipp Wanko. 2019. “Train Scheduling with Hybrid ASP.” *International Conference on Logic Programming and Nonmonotonic Reasoning*, 3–17.

</div>

<div id="ref-dlr89354" class="csl-entry">

Bieker, Laura, Daniel Krajzewicz, Antonio Pio Morra, Carlo Michelacci, and Fabio Cartolano. 2014. “Traffic Simulation for All: A Real World Traffic Scenario from the City of Bologna.” *SUMO 2014*.

</div>

<div id="ref-10.1145/2043174.2043195" class="csl-entry">

Brewka, Gerhard, Thomas Eiter, and Mirosław Truszczyński. 2011. “Answer Set Programming at a Glance.” *Communications of the ACM* 54 (12): 92–103.

</div>

<div id="ref-buchanan2015traffic" class="csl-entry">

Buchanan, Colin, and Simon Gunn. 2015. *Traffic in Towns: A Study of the Long Term Problems of Traffic in Urban Areas*. Routledge.

</div>

<div id="ref-DBLP:journals/tplp/CalimeriFGIKKLM20" class="csl-entry">

Calimeri, Francesco, Wolfgang Faber, Martin Gebser, et al. 2020. “ASP-Core-2 Input Language Format.” *Theory and Practice of Logic Programming* 20 (2): 294–309.

</div>

<div id="ref-campisi2021development" class="csl-entry">

Campisi, Tiziana, Alessandro Severino, Muhammad Ahmad Al-Rashid, and Giovanni Pau. 2021. “The Development of the Smart Cities in the Connected and Autonomous Vehicles (CAVs) Era: From Mobility Patterns to Scaling in Cities.” *Infrastructures* 6 (7): 100.

</div>

<div id="ref-cardellini2023framework" class="csl-entry">

Cardellini, Matteo, Carmine Dodaro, Marco Maratea, and Mauro Vallati. 2023. “A Framework for Risk-Aware Routing of Connected Vehicles via Artificial Intelligence.” *2023 IEEE 26th International Conference on Intelligent Transportation Systems (ITSC)*, 5008–13.

</div>

<div id="ref-eiter2020asp" class="csl-entry">

Eiter, Thomas, Andreas Falkner, Patrik Schneider, and Peter Schüller. 2020. “Asp-Based Signal Plan Adjustments for Traffic Flow Optimization.” In *ECAI 2020*.

</div>

<div id="ref-guo2023sustainability" class="csl-entry">

Guo, Rongge, Mauro Vallati, Yutong Wang, Hui Zhang, Yuanyuan Chen, and Fei-Yue Wang. 2023. “Sustainability Opportunities and Ethical Challenges of AI-Enabled Connected Autonomous Vehicles Routing in Urban Areas.” *IEEE Transactions on Intelligent Vehicles* 9 (1): 55–58.

</div>

<div id="ref-jiang2024evaluation" class="csl-entry">

Jiang, Zhuo, Yin Wang, Jianwei Wang, and Xin Fu. 2024. “Evaluation of Connected and Autonomous Vehicles for Congestion Mitigation: An Approach Based on the Congestion Patterns of Road Networks.” *Journal of Transportation Engineering, Part A: Systems* 150 (4): 04024007.

</div>

<div id="ref-kopelias2020connected" class="csl-entry">

Kopelias, Pantelis, Elissavet Demiridi, Konstantinos Vogiatzis, Alexandros Skabardonis, and Vassiliki Zafiropoulou. 2020. “Connected & Autonomous Vehicles–Environmental Impacts–a Review.” *Science of the Total Environment* 712.

</div>

<div id="ref-LI2023104258" class="csl-entry">

Li, Jinjue, Chunhui Yu, Zilin Shen, Zicheng Su, and Wanjing Ma. 2023. “A Survey on Urban Traffic Control under Mixed Traffic Environment with Connected Automated Vehicles.” *Transportation Research Part C: Emerging Technologies* 154: 104258.

</div>

<div id="ref-SUMO2018" class="csl-entry">

López, Pablo Álvarez, Michael Behrisch, Laura Bieker-Walz, et al. 2018. “Microscopic Traffic Simulation Using SUMO.” *21st International Conference on Intelligent Transportation Systems, ITSC*, 2575–82.

</div>

<div id="ref-nikitas2019examining" class="csl-entry">

Nikitas, Alexandros, Eric Tchouamou Njoya, and Samir Dani. 2019. “Examining the Myths of Connected and Autonomous Vehicles: Analysing the Pathway to a Driverless Mobility Paradigm.” *International Journal of Automotive Technology and Management* 19 (1-2): 10–30.

</div>

<div id="ref-nikitas2021environmental" class="csl-entry">

Nikitas, Alexandros, Nikolas Thomopoulos, and Dimitris Milakis. 2021. “The Environmental and Resource Dimensions of Automated Transport: A Nexus for Enabling Vehicle Automation to Support Sustainable Urban Mobility.” *Annual Review of Environment and Resources* 46: 167–92.

</div>

<div id="ref-doi:10.1080/15472450.2017.1336053" class="csl-entry">

Shladover, Steven E. 2018. “Connected and Automated Vehicle Systems: Introduction and Overview.” *Journal of Intelligent Transportation Systems* 22 (3): 190–200.

</div>

<div id="ref-DBLP:conf/itsc/VallatiC18" class="csl-entry">

Vallati, Mauro, and Lukás Chrpa. 2018. “A Principled Analysis of the Interrelation between Vehicular Communication and Reasoning Capabilities of Autonomous Vehicles.” *Proceedings of ITSC*, 3761–66.

</div>

<div id="ref-DBLP:conf/itsc/VallatiSC21" class="csl-entry">

Vallati, Mauro, Enrico Scala, and Lukás Chrpa. 2021. “A Hybrid Automated Planning Approach for Urban Real-Time Routing of Connected Vehicles.” *Proceedings of ITSC*, 3821–26.

</div>

<div id="ref-wegener2008traci" class="csl-entry">

Wegener, Axel, Michał Piórkowski, Maxim Raya, Horst Hellbrück, Stefan Fischer, and Jean-Pierre Hubaux. 2008. “TraCI: An Interface for Coupling Road Traffic and Network Simulators.” *Proceedings of the 11th Communications and Networking Simulation Symposium*, 155–63.

</div>

</div>

[^1]: $`^{1}`$Salvatore Fiorentino, Carmine Dodaro, and Marco Maratea are with the University of Calabria, Rende, Italy. Carmine Dodaro and Marco Maratea were supported by Italian Ministry of Research (MUR) under PNRR projects FAIR “Future AI Research”, CUP H23C22000860006, and Tech4You “Technologies for climate change adaptation and quality of life improvement”, CUP H23C22000370006. `{name.surname}@unical.it`

[^2]: $`^{2}`$Mauro Vallati is with the University of Huddersfield, Huddersfield, UK. Mauro Vallati was supported by a UKRI Future Leaders Fellowship \[grant number MR/T041196/1\]. `m.vallati@hud.ac.uk`

[^3]: <https://github.com/instafiore/ITSC-25.git>

[^4]: <https://sumo.dlr.de/docs/TraCI.html>
