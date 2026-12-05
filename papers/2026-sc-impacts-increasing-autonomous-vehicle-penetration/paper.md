---
title: "Impacts of Increasing Autonomous Vehicle Penetration on Urban Traffic Performance: A Multi-City Simulation Study"
authors: ["C. Wellens-Miles", "S. Parkinson", "M. Vallati"]
venue: "Smart Cities"
year: 2026
type: "journal"
url: "https://www.mdpi.com/2624-6511/9/9/156"
version: "Author accepted manuscript"
bibtex: "paper.bib"
abstract: "Modern countries are in the early stages of testing autonomous vehicles (AVs) within road networks, with only limited deployment to-date. Regions like California are at the forefront of adoption, gradually introducing an increasing number of AV fleets that operate alongside human-driven vehicles (HDVs). As this mixed-traffic environment is expected to become common in major cities worldwide, it is essential to understand how incremental increases in AV penetration affect overall traffic performance. There are concerns that the initial introduction of AVs may have adverse effects due to the unpredictability of HDVs and their interactions with AVs, potentially reducing traffic efficiency. This raises the question of whether AVs–particularly those capable of communication-based rerouting–consistently produce positive or negative impacts on road networks. To address this, we conduct simulation-based experiments across three cities–Berlin (Europe), Chicago (USA), and Shanghai (China)–to evaluate key traffic performance metrics, including mean vehicle speed, waiting time, and total trip completion time over a two-hour simulation period. AV penetration is incrementally increased in 10% steps, resulting in 132 simulations overall. The experiments are implemented using the Eclipse MOSAIC framework, which integrates SUMO, SNS, and application-level simulations, with scenarios generated using the SUMO traffic data generator. Given that existing road networks were primarily designed for HDVs, this study examines how their performance evolves with the gradual inclusion of AVs. Results show that, despite structural bottlenecks, Shanghai experiences the most significant improvements, achieving a 365% increase in mean speed, a 95% reduction in waiting time, and an 80% decrease in trip completion time. These analytical techniques were used to determine the effect of autonomous vehicle (AV) penetration on each scenario. First, a one-way Analysis of Variance (ANOVA) was conducted to assess the extent to which AV penetration influenced variation in mean vehicle speed. The largest effect observed was ($ ^2=0.882$), indicating that 88.2% of the variance in vehicle speed could be explained by AV penetration. To reinforce this, Spearman's rank correlation coefficient was used to evaluate the monotonic relationship between mean vehicle speed and AV penetration. The analysis revealed strong positive relationships across all scenarios, with one city exhibiting a coefficient of $ =1.00$, indicating a perfect positive monotonic relationship whereby mean vehicle speed increased consistently with increasing AV penetration. These findings highlight the varying impact of AV adoption across different urban environments and underline the importance of network characteristics in determining their effectiveness."
---

> **Author accepted manuscript.** C. Wellens-Miles, S. Parkinson, M. Vallati. Impacts of Increasing Autonomous Vehicle Penetration on Urban Traffic Performance: A Multi-City Simulation Study. Smart Cities, 2026.

# Impacts of Increasing Autonomous Vehicle Penetration on Urban Traffic Performance: A Multi-City Simulation Study

C. Wellens-Miles, S. Parkinson, M. Vallati

## Abstract

Modern countries are in the early stages of testing autonomous vehicles (AVs) within road networks, with only limited deployment to-date. Regions like California are at the forefront of adoption, gradually introducing an increasing number of AV fleets that operate alongside human-driven vehicles (HDVs). As this mixed-traffic environment is expected to become common in major cities worldwide, it is essential to understand how incremental increases in AV penetration affect overall traffic performance. There are concerns that the initial introduction of AVs may have adverse effects due to the unpredictability of HDVs and their interactions with AVs, potentially reducing traffic efficiency. This raises the question of whether AVs–particularly those capable of communication-based rerouting–consistently produce positive or negative impacts on road networks. To address this, we conduct simulation-based experiments across three cities–Berlin (Europe), Chicago (USA), and Shanghai (China)–to evaluate key traffic performance metrics, including mean vehicle speed, waiting time, and total trip completion time over a two-hour simulation period. AV penetration is incrementally increased in 10% steps, resulting in 132 simulations overall. The experiments are implemented using the Eclipse MOSAIC framework, which integrates SUMO, SNS, and application-level simulations, with scenarios generated using the SUMO traffic data generator. Given that existing road networks were primarily designed for HDVs, this study examines how their performance evolves with the gradual inclusion of AVs. Results show that, despite structural bottlenecks, Shanghai experiences the most significant improvements, achieving a 365% increase in mean speed, a 95% reduction in waiting time, and an 80% decrease in trip completion time. These analytical techniques were used to determine the effect of autonomous vehicle (AV) penetration on each scenario. First, a one-way Analysis of Variance (ANOVA) was conducted to assess the extent to which AV penetration influenced variation in mean vehicle speed. The largest effect observed was ($ ^2=0.882$), indicating that 88.2% of the variance in vehicle speed could be explained by AV penetration. To reinforce this, Spearman's rank correlation coefficient was used to evaluate the monotonic relationship between mean vehicle speed and AV penetration. The analysis revealed strong positive relationships across all scenarios, with one city exhibiting a coefficient of $ =1.00$, indicating a perfect positive monotonic relationship whereby mean vehicle speed increased consistently with increasing AV penetration. These findings highlight the varying impact of AV adoption across different urban environments and underline the importance of network characteristics in determining their effectiveness.

# Introduction

Autonomous vehicles (AV) are currently being tested in major cities around the world, each with varying road networks that create unique challenges. The introduction of AVs is designed to increase traffic efficiency, reduce traffic accidents, and lower carbon emissions. To achieve this, modern vehicles are being equipped with state-of-the-art sensors and control systems to assist drivers by integrating features such as advanced driving assistance systems. However, all this functionality requires a computer powerful enough to execute over 100 million lines of code, which is nearly 90 million more than the Boeing 787 aircraft due to the complexities of driving on the road.

According to the Global status report of the World Health Organization[^1], there are approximately 1.19 million deaths per year from accidents, which means that it is reasonable to suggest that a significant number of accidents caused by vehicle crashes could be prevented mainly by introducing autonomous vehicles and eliminating the factor of human error in the vehicle. The market penetration of AVs will be gradual, as testing data is required, with roads containing 20-40% by 2050 and 40%-60% by the 2060s .

In this paper, we will discuss level 5 autonomy, which makes the vehicle fully autonomous with connectivity to traffic control infrastructure, adhering to SAE classification . Further to this classification, human driven vehicles (HDV) will be SAE level 0 with no smart features. In a similar way to the differences between human and fully autonomous vehicles, vehicles with partial automation are still under human control.

<figure id="fig:mixedEnvironment">

<figcaption>Autonomous vehicle within a mixed environment</figcaption>
</figure>

HDV in road networks have advantages as they allow communication between drivers to indicate their intentions, such as waving a hand to let the other vehicle go, which could be missing between HDVs and AVs. This may have an inverse effect on traffic, creating more chaotic and aggressive driving due to the unknown intentions of AVs . This paper identifies that the effect of AVs is still highly needed, mentioning areas for improvement like the ability to reroute vehicles using the best methods to do so. There is also an indication that there might be an increase in congestion due to humans interacting with AVs; however, to the best of our knowledge, there is an absence of research literature in this area . This led to our research question: What effect do AVs have in mixed environments, and whether different cities will yield varying results. Figure <a href="#fig:mixedEnvironment" data-reference-type="ref" data-reference="fig:mixedEnvironment">1</a> presents an AV within a mixed environment that, in the end, being constrained by HDV, was forced to be conservative due to their unpredictable movements.

Within vehicles, especially AVs, data flows across the various bus networks (control area network (CAN)) that connect and provide functionality to the vehicle, which would be rendered difficult to use, if not impossible, without the constant stream of data. The vehicle consists of thousands of electronic control units (ECU) linked by the CAN, local interconnect Network (LIN), etc., to provide functionality by connecting to parts like the tyre pressure monitoring system, engine sensors, ignition system, GPS, braking, stability, and many more. To transmit this data, such as the speed of a vehicle or the location of the GNSS, over the air (OTA), the vehicle uses an on-board unit (OBU) that transmits dedicated short-range communication (DSRC) and wireless access in vehicle environments (WAVE) .

With the introduction of AVs, the technology within the infrastructure of cities will have to be improved to accommodate smart vehicles and allow for features such as smart parking, platooning, and green wave technology, which allows traffic lights to be altered by command . Vehicles have evolved over 20 years: from 2000 to 2010, features such as blind spot detection and advanced safety features like lane departure warning and forward collision warning were implemented in vehicles, laying the foundation for greater use of vehicle data and enhanced capabilities . Throughout 2010 and 2016, Rear-view video systems allowed another avenue of data to be used in the creation of advanced features like rear automatic emergency braking and rear cross-traffic alert. Other features also improve assistance to the driver by introducing automatic emergency braking for vehicles and pedestrians, as well as lane centring assist. Now we have more modern vehicles with more sensors, such as ultrasonic radar and millimetre wave radar, being used to provide automation to the driver and enable features like lane-keeping assist, adaptive cruise control, traffic jam assist, and self-parking. The features produced within vehicles are limited to the data for that individual vehicle in most cases, with the next rational step being the introduction of coordination with city infrastructure.

To enable this, we will see these improvements in cities as AVs are supported by cities with an overarching urban traffic control (UTC) and an intelligent transport system (ITS) that uses available data around the city to ensure vehicles have the best route. These are called smart cities due to the implementation of sensors, road side units, traffic light systems, and infrastructure communication, using cellular and ad hoc networks such as infrastructure to infrastructure (I2I), vehicle to everything (V2X), etc. Communication is a vital area in this system with the transfer of data from the ITS to other entities. A recent paper by Gohar and Nencioni (2021) , mentions the use of DSRC which uses the 802.11p protocol for this communication. The data, such as vehicle class, length, speed, trajectory, etc, transmitted could be gathered by intrusive (e.g., cameras) and non intrusive (e.g., magnetic loops) .

In this paper, we conducted an experiment to explore this effect, examining different percentages of AV implementation on HDV traffic. This will allow for an in depth analysis at each percentile for comparison with one another to determine if there is a single road network that works best for AV. In order to conduct this experiment, simulations will be used to obtain the necessary data since it is currently not obtainable with real data, as we are not at that stage yet. For this, we will use Eclipse MOSAIC, which combines multiple simulations using its high level architecture format with different federates for seamless integration, combining the following: simulation of urban mobility (SUMO); Application Simulation; and simple network simulator (SNS) . For further information on simulation, the following survey paper examines different simulations used for traffic simulations .

The cities selected for this experiment will be in Europe, where the major cities are more chaotic, mainly consisting of urban and arterial roads . In America, some cities have the infamous grid format with a mix of highways and urban roads, which is quite unique. Finally, in China, the road network was developed with efficiency in mind and optimisation within major cities. Each of these cities will affect the AVs in terms of efficiency optimisation. From this experiment, we expect to see a slight increase in efficiency at the lower penetration, increasing in effect proportionally to the increase in market penetration.

To our knowledge, no work has explored the effect of different penetration rates of AVs in different cities. This work is vital to understanding if there is a type of city that would work best with AVs by examining the effect they will have on HDV. This paper contributes a unique perspective, examining the effect of AVs increasing penetration rates across 132 simulations, 44 per scenario. This data allows the paper to determine, considering multiple factors, which, within our simulations, have had the greatest impact from the introduction of AVs and to identify which road network and scenario allow for the greatest efficiency. Specifically, this is what the paper contributes:

- Exploring and comparing the effect of AVs across different cities around the world;

- Discovering what impact varying levels of AV penetration percentages have on a network; and

- Determining which scenario was impacted the most by the use of communication and altruistic re-routing.

The remainder of this paper is structured as follows: In Section <a href="#relatedwork" data-reference-type="ref" data-reference="relatedwork">2</a>, a discussion of related work is provided, highlighting the novelty of this paper compared to other papers conducting research in similar areas. Section <a href="#Method" data-reference-type="ref" data-reference="Method">3</a> provides a detailed overview of the experiments being conducted, what has been done in them, and any values worth discussing. In Section <a href="#subResult" data-reference-type="ref" data-reference="subResult">[subResult]</a>, the results of the 132 simulations are presented within a tidy table and the graphs seen in Table <a href="#tab:Average speed" data-reference-type="ref" data-reference="tab:Average speed">4</a> and Figure <a href="#fig:graph0" data-reference-type="ref" data-reference="fig:graph0">8</a> to <a href="#fig:stopgraph" data-reference-type="ref" data-reference="fig:stopgraph">22</a>, with a critical analysis conducted on each individual scenario, including comparisons between the scenarios and the key differences mentioned during Section <a href="#discussion" data-reference-type="ref" data-reference="discussion">5</a>. Finally, we conclude the findings of the articles with notable avenues for future work to further this topic in Section <a href="#Conclusion" data-reference-type="ref" data-reference="Conclusion">6</a>.

# Related work

To present a comprehensive overview, we will separate the work into different areas, these being: 1. Work undertaken on AVs; 2. Simulations comparing cities; and 3. AV market penetration. The work on AVs is a brief look into the research trends of AVs’ and how dynamic the effects are in traffic efficiencies at varying percentiles. The papers compared numerous scenarios in different experiments with other focuses. Finally, we look at the work done by others in this field of AV market penetration to highlight the steps made to further their work and use it in a unique way. All of the work mentioned in this section has been put in a table (Table <a href="#tab:related" data-reference-type="ref" data-reference="tab:related">1</a>) with these three headings: methods; key findings and; limitations.

### Work undertaken on AVs in simulations

This paper by Butilă et al., examines 51 articles that conduct research on AVs in mixed traffic scenarios. The most notable areas in this article cover research trends that are split between a collection of years, starting with the fundamental physics of traffic flow and the potential AVs have (2016-2018), and the difficulties in integrating these systems (2019-2021). The focus then shifted to shared vehicles on the road and car following behaviours (2022-2023), and finally to the current stage of tackling the complexity of interactions between HDVs and AVs (2024-2025) . From the analysis of these articles, this work outlines numerous overlapping areas between the studies, highlighting how the overall summary of AV market penetration to a point (mostly noted around 30%) could be ineffective if not completely negative, as seen in this paper . This further backed in this work by Pan et al., they state that 25% penetration will impact traffic and make it more efficient however at 20% it might not have a obvious impact on traffic but this introduction will significantly increase vehicle safety. Its also mentions the usage of Lagrangian coordinate system and six other performative metrics which found that there is an increase in stability between 5% and 50%. Pan et al., conducts a extensive review on the field with a focus on the impacts AVs will have. Ontop of this this survey mentions the developmental history of AVs and CAVs, highlighting milestones like 2040 will have 50% of market share in the vehicle market. This study by Matin and Dia, is provided for further reading on the subject of AV as they produce an extensive piece covering the relevant history of papers published, highlighting 11 papers was produced at 2017 to 144 in 2021. Research focus evolved from CAV communication and operational technologies (2016-2018), such as V2X/V2V communication, CACC, and microsimulation, to traffic optimization and intelligent traffic management (2020-2021), including capacity improvement, platooning, stability, lane changing, smart cities, and network control. This paper also identifies key papers with similar goals to this paper, discovering that 25% penetration will have a great impact on the safety of the overall traffic situation. The work from Chu et al., raises the question of how to make this possibility a reality with safe integration to facilitate a mixed environment that can be aided by the introduction of infrastructure. There are also methods to use emulators to allow users to interact with AVs’ without harming any of the hardware. Conducting an experiment using this, Rad et al. examines the interaction between HDV and AV with differing egos on a motorway with on- and off ramps. It is also mentioned that the increase in efficiency with the increase in AVs is due to the further implementation of smart features such as platooning and coordinated signal control, or the overarching system interjecting quickly and having a man managing type of effect on traffic, increasing congestion. Alternatively, the complete opposite could be the case if it does not activate until the system is already congested . Systems such as platooning are used by Papadoulis et al., to efficiently switch lanes on a highway to activate platooning for higher speeds and efficiency, thereby reducing conflicts. This paper by Aittoniemi , collects other papers which have conducted analysis on 13 simulations from 1999 to 2021 and analyses them finding that AV time gaps below 1.2s tend to lead to throughput increases. Safety is at the forefront of AVs but crashes will happen and when they do it needs to be studied, ensuring a uniform approach of identifying and cross referencing, Almaskati et al., identifies 14 categories for the 107 relevant papers analysed within the paper. This paper found that the crashes including AVs were in most cases due to others, acknowledging increase in rear ending with AVs.

### Simulations comparing cities

In this paper, Davis et al. examine four different US cities within SUMO to determine whether differing levels of altruism reduce carbon emissions or increase traffic efficiency. These simulations are used to calculate the optimal position of road units (RSUs) in each of these cities. conducted experiments using three different cities: Berlin, Manhattan, and Beijing.

### AV market penetration

There is research on the differing penetration of AVs, with a focus on the impact on traffic. This is similar to our work; however, we extend this to include and compare it with other works. The work of Lu et al. explores the effects on traffic with different penetrations in an 8x8 grid network and on a small section of a real network in Hungary. This is similar to the work by Wu et al., who also conducts experiments with differing penetrations with a much smaller scale from 0.1% to 1% and then this to 15% for AVs to measure the road congestion on a small section of road. This work by Bert et al., examines different penetration levels of cooperative adaptive cruise control in a simulation solely based on the highway where they have their individual lanes. This is also the focus of this paper by Talebpour et al. , which conducts the same experiment; however, it focuses on a road system in Chicago using real data to accurately simulate traffic. This paper by Yue et al., , uses a similar simulation scenario of a highway with 2 bottlenecks to examine the coordination of connected AV (CAV) and HDV under different penetration percentiles. It also uses the same simulation we will be using for our experiment, SUMO. This study by Guo et al., uses a mathematical model for AV penetration to examine effects similar to this paper, but it does so on a 5 node network and a 24 node network based on real networks. This paper explores the increase in performance with HDV and CAV, where the CAVs are controlled and sacrifice the best path to increase the overall efficiency of traffic, indicating that the increase in nodes in a network could have different definitions of what this sacrifice is. Behaviour is also a key component in AVs, as they are currently conservative and quite passive, encouraging HDV to be more aggressive, which led to this article by Almusawi et al., that assesses the behaviour of vehicles at various penetration rates. This work is done in VISSIM, which is a mesoscopic simulation , on an intersection scenario of 204 seconds. These simulations found that cautious AVs in high penetration increased queue time and CO2 emissions, while aggressive AVs found the greatest benefit at high penetration. This conservative behaviour in AVs is consistently seen to have an overall negative effect, being too conservative. This work by Huang et al. examines this effect using SUMO with two scenarios: a handmade grid network and a real life scenario based in Beijing. This work uses the open data set OpenACC and Waymo to calibrate their bespoke car following behaviour between different levels of AVs.

This paper by Tympakianaki et al., explores similar experiments with different cities; however, all of them are in Europe and do not include or mention ITS like this experiment, only implementing car following, lane changing, and gap acceptance using AIMSUN. Similarly to the previous paper, many works use simulations and do not include vehicle ad hoc networks (VANET) or ITS ; Sadid et al., focused on car following, lane change algorithms, and particle swarm optimisation in the city of Munich; Samaranayake et al., do something similar in a section of Sydney; and Bambad et al., present an in depth routing algorithm derived from a mathematical model for autonomous vehicles to follow in SUMO, comparing a random network with a real one.

<table id="tab:related">
<caption>Related papers summary</caption>
<thead>
<tr>
<th style="text-align: left;"><strong>Reference</strong></th>
<th style="text-align: left;"><strong>Methods</strong></th>
<th style="text-align: left;"><strong>Key findings</strong></th>
<th style="text-align: left;"><strong>Limitations</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><strong>Reference</strong></td>
<td style="text-align: left;"><strong>Methods</strong></td>
<td style="text-align: left;"><strong>Key findings</strong></td>
<td style="text-align: left;"><strong>Limitations</strong></td>
</tr>
<tr>
<td colspan="4" style="text-align: center;"><strong>Work on AVs</strong></td>
</tr>
<tr>
<td style="text-align: left;">Butila et al. <span class="citation" data-cites="Butil2026"></span></td>
<td style="text-align: left;">PRISMA review (51 papers)</td>
<td style="text-align: left;">AVs require coordinated control, shared use, and demand-aware behaviour; avoid empty trips; conservative in dense traffic</td>
<td style="text-align: left;">Limited to pilots; lacks long-term and cross-region analysis</td>
</tr>
<tr>
<td style="text-align: left;">Chu et al. <span class="citation" data-cites="Chu2024"></span></td>
<td style="text-align: left;">Review of AV–HDV integration</td>
<td style="text-align: left;">Key areas: coordination, interaction modelling, infrastructure adaptation</td>
<td style="text-align: left;">No real deployment evidence</td>
</tr>
<tr>
<td style="text-align: left;">Pan et al., <span class="citation" data-cites="pan2024impacts"></span></td>
<td style="text-align: left;">Comprehensive review containing 150 papers</td>
<td style="text-align: left;">Future research should focus on integrating machine learning, multimodal sensing, cybersecurity resilience, and real-world conditions to improve the safety</td>
<td style="text-align: left;">Limited conversation on the current state of AVs</td>
</tr>
<tr>
<td style="text-align: left;">Matin and Dia, <span class="citation" data-cites="matin2022impacts"></span></td>
<td style="text-align: left;">Survey paper consisting of 347 papers</td>
<td style="text-align: left;">This extensive piece of work key findings are numerous, mainly in these areas safety, efficiency, technology in modelling and digitalisation, and communication</td>
<td style="text-align: left;">N/A</td>
</tr>
<tr>
<td style="text-align: left;">Abdelghaffar et al. <span class="citation" data-cites="abdelghaffar2024influential"></span></td>
<td style="text-align: left;">Simulation (mixed traffic)</td>
<td style="text-align: left;">AVs increase delay at ramps; negative network impact</td>
<td style="text-align: left;">Limited scenarios and penetration rates</td>
</tr>
<tr>
<td style="text-align: left;">Papadoulis et al. <span class="citation" data-cites="papadoulis2024simulating"></span></td>
<td style="text-align: left;">VISSIM platooning simulation</td>
<td style="text-align: left;">Small platoons reduce conflicts (25%); large platoons better at high penetration</td>
<td style="text-align: left;">No real-world validation</td>
</tr>
<tr>
<td style="text-align: left;">Aittoniemi <span class="citation" data-cites="aittoniemi2022evidence"></span></td>
<td style="text-align: left;">Collected 13 papers conducting simulations</td>
<td style="text-align: left;">AV with time gaps below 1.2s tend to have throughput increases</td>
<td style="text-align: left;">The paper states that the study focuses only on situations inside the ODD of automation.</td>
</tr>
<tr>
<td colspan="4" style="text-align: center;"><strong>City simulations</strong></td>
</tr>
<tr>
<td style="text-align: left;">Davis et al. <span class="citation" data-cites="davis2021decentralized"></span></td>
<td style="text-align: left;">SUMO + EPOS</td>
<td style="text-align: left;">Altruism improves network efficiency; strongest at high demand</td>
<td style="text-align: left;">Only US grid networks</td>
</tr>
<tr>
<td style="text-align: left;">Leon et al. <span class="citation" data-cites="leon2024strategic"></span></td>
<td style="text-align: left;">SUMO + NS3</td>
<td style="text-align: left;">Optimal RSU placement improves communication performance</td>
<td style="text-align: left;">No real-world factors; limited scale</td>
</tr>
<tr>
<td style="text-align: left;">Colak et al. <span class="citation" data-cites="ccolak2016understanding"></span></td>
<td style="text-align: left;">Mobile data analysis</td>
<td style="text-align: left;">Congestion driven by density/capacity ratio; rerouting reduces delay</td>
<td style="text-align: left;">Limited to morning peak</td>
</tr>
<tr>
<td colspan="4" style="text-align: center;"><strong>AV market penetration</strong></td>
</tr>
<tr>
<td style="text-align: left;">Lu et al. <span class="citation" data-cites="lu2020impact"></span></td>
<td style="text-align: left;">SUMO simulation</td>
<td style="text-align: left;"> 16% efficiency gain; <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mo>&gt;</mo><annotation encoding="application/x-tex">&gt;</annotation></semantics></math>40% penetration needed</td>
<td style="text-align: left;">Small-scale / synthetic networks</td>
</tr>
<tr>
<td style="text-align: left;">Van et al. <span class="citation" data-cites="van2006impact"></span></td>
<td style="text-align: left;">MIXIC motorway model</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mo>&lt;</mo><annotation encoding="application/x-tex">&lt;</annotation></semantics></math>40% CACC reduces performance</td>
<td style="text-align: left;">Simplified congestion modelling</td>
</tr>
<tr>
<td style="text-align: left;">Talebpour et al. <span class="citation" data-cites="talebpour2017investigating"></span></td>
<td style="text-align: left;">Highway simulation</td>
<td style="text-align: left;">AV lanes effective at <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mo>≥</mo><annotation encoding="application/x-tex">\geq</annotation></semantics></math>30–50% penetration</td>
<td style="text-align: left;">Small-scale; unclear reproducibility</td>
</tr>
<tr>
<td style="text-align: left;">Wu et al., <span class="citation" data-cites="wu2024research"></span></td>
<td style="text-align: left;">VISSIM</td>
<td style="text-align: left;">Penetration below 1% has no impact while between 1% and 15% there is a negative correlation to each increase</td>
<td style="text-align: left;">They mention the main limitation is the inability to compare against real data.</td>
</tr>
<tr>
<td style="text-align: left;">Yue et al. <span class="citation" data-cites="yue2024navigating"></span></td>
<td style="text-align: left;">SUMO + AI</td>
<td style="text-align: left;">Altruistic routing (+20%) outperforms egoistic (-11%)</td>
<td style="text-align: left;">Single motorway scenario</td>
</tr>
<tr>
<td style="text-align: left;">Almusawi et al. <span class="citation" data-cites="almusawi2024integrating"></span></td>
<td style="text-align: left;">VISSIM intersection</td>
<td style="text-align: left;">Aggressive/platoon AVs reduce delay; cautious increases congestion</td>
<td style="text-align: left;">Single intersection</td>
</tr>
<tr>
<td style="text-align: left;">Huang et al. <span class="citation" data-cites="huang2023characterizing"></span></td>
<td style="text-align: left;">SUMO + datasets</td>
<td style="text-align: left;">Up to 19% capacity gain; AVs overly conservative</td>
<td style="text-align: left;">Limited scenarios/topologies</td>
</tr>
<tr>
<td style="text-align: left;">Tympakianaki et al. <span class="citation" data-cites="tympakianaki2022autonomous"></span></td>
<td style="text-align: left;">Aimsun (multi-city)</td>
<td style="text-align: left;">AVs stabilise flow; higher penetration improves capacity use</td>
<td style="text-align: left;">No grid topology; no infra comms</td>
</tr>
<tr>
<td style="text-align: left;">Sadid et al. <span class="citation" data-cites="sadid2024simulation"></span></td>
<td style="text-align: left;">Microscopic simulation</td>
<td style="text-align: left;">20–40% increases delay; little gain overall</td>
<td style="text-align: left;">Coarse intervals; single scenario</td>
</tr>
<tr>
<td style="text-align: left;">Samaranayake et al. <span class="citation" data-cites="samaranayake2024impact"></span></td>
<td style="text-align: left;">VISSIM</td>
<td style="text-align: left;">Travel time (-28%) and variability (-35%) improve at high penetration</td>
<td style="text-align: left;">Limited network realism</td>
</tr>
<tr>
<td style="text-align: left;">Mehrabani et al. <span class="citation" data-cites="bamdad2025multiclass"></span></td>
<td style="text-align: left;">SUMO (multi-scale)</td>
<td style="text-align: left;">CAVs reduce travel time; best with combined routing + behaviour</td>
<td style="text-align: left;">Limited real scenarios</td>
</tr>
</tbody>
</table>

# Methodology

| **Scenario** | **Number of vehicles** | **Number of nodes** | **number of edges** |  |
|:--:|:--:|:--:|:--:|:--:|
| Berlin | 38,000 | 27,238 | 68,973 |  |
| Chicago | 28,000 | 809 | 1845 |  |
| Shanghai | 28,000 | 2722 | 5929 |  |

Within the scenarios {#tab:WITHIN}

<figure id="fig:methodology" data-latex-placement="!ht">

<figcaption>Methodology for evaluating AV market penetration impacts on traffic using Eclipse MOSAIC. The study integrates ITS infrastructure and altruistic rerouting across Berlin, Chicago, and Shanghai for penetration levels from 0% to 100%.</figcaption>
</figure>

In this section, we present the methodology of this research. Figure <a href="#fig:methodology" data-reference-type="ref" data-reference="fig:methodology">2</a> is provided as a conceptual overview. To examine the effect of differing market penetration rates of AVs on traffic flow, experiments will be conducted on Eclipse MOSAIC, which contains the following intertwined simulations: SUMO, SNS, and application simulation. These simulations will be used with a bespoke application for vehicle agents to include smart features. The experiment will be conducted numerous times, with the mean result being used for analysis due to the randomness of the simulations. These simulations will be conducted during rush hour from 7am-9am (similar to these articles ) to examine the penetration rate of AVs (from 0% to 100%) during peak traffic in sections of major cities. In Berlin, Charlottenburg will be used due to the lack of resources to extensively simulate the entire city like Chicago and Shanghai, which have the number of nodes and edges seen in table <a href="#tab:WITHIN" data-reference-type="ref" data-reference="tab:WITHIN">2</a>. Other than Charlottenburg, which was a part of the BeST scenario, hence the large number of nodes, the OSM web wizard was used to create the Chicago and Shanghai nodes with connecting edges, both of similar size, with the tool also generating all travelling vehicles. The Charlottenberg simulation, as seen in Figure <a href="#fig:Charlottenberg" data-reference-type="ref" data-reference="fig:Charlottenberg">3</a>, will simulate 38,000 vehicles over 2 hours, while Chicago and Shanghai, as seen in Figure <a href="#fig:Chicago" data-reference-type="ref" data-reference="fig:Chicago">4</a> and Figure <a href="#fig:Shanghai" data-reference-type="ref" data-reference="fig:Shanghai">5</a>, respectively, will both simulate around 28,000 vehicles using the same throughput and number of vehicles. This will not affect the analysis of the results since we are comparing the impact varying penetration has on the road networks rather than directly comparing the simulations at each penetration. All simulations were conducted on this device: I5-12600KF CPU, 32GB RAM, 1TB SSD, RTX 3050. Each city–penetration configuration was repeated four times in order to reduce the influence of stochastic variation within the traffic generation, routing, and communication processes. The values reported throughout this paper represent the arithmetic mean of these repeated simulation runs, while the values shown in brackets in Table <a href="#tab:Average speed" data-reference-type="ref" data-reference="tab:Average speed">4</a> represent the standard deviation calculated across the repeated runs. In total, this resulted in 132 simulations (3 cities $`\times`$ 11 penetration levels $`\times`$ 4 repetitions). The use of repeated runs improves the robustness of the reported results and enables further statistical analysis of the observed trends.

<figure id="fig:scenarios" data-latex-placement="t">
<figure id="fig:Charlottenberg">
<span class="image placeholder" data-original-image-src="Images/Charlottenberg.png" data-original-image-title="" width="\linewidth"></span>
<figcaption>Berlin scenario</figcaption>
</figure>
<figure id="fig:Chicago">
<span class="image placeholder" data-original-image-src="Images/Chicago.png" data-original-image-title="" width="\linewidth"></span>
<figcaption>Chicago scenario</figcaption>
</figure>
<figure id="fig:Shanghai">
<span class="image placeholder" data-original-image-src="Images/shanghai.png" data-original-image-title="" width="\linewidth"></span>
<figcaption>Shanghai scenario</figcaption>
</figure>
<figcaption>Urban scenarios used in the evaluation</figcaption>
</figure>

The simulation will use Dijkstra’s algorithm when re-routing vehicles, which only occurs under certain circumstances, all revolving around congestion. The SNS will enable both cellular communication between the RSU and the ITS with an upload and download speed of 100 Gbps and a static delay of 100 milliseconds to communicate with the server. This is currently beyond the existing capabilities, but we predict that this will be used in the future when current capabilities improve, as WIFI 7 (current) is capable of 40 Gbps, which is 4 times greater than WIFI 6. We also use the Vehicle Ad Hoc Network (VANET) between the vehicles and the RSU.

## Vehicle agent

Each AV agent will contain these applications: the perception module, allowing the vehicle to use sensors to detect vehicles for re-routing if it can see that a route is congested; The communication module for the V2X packet sends data about the vehicle to the ITS and receives reroute requests and data updates from the central server. All of this is connected through a central vehicle class that controls all the events and messages received, as seen in Figure <a href="#structurefig" data-reference-type="ref" data-reference="structurefig">7</a>.

Based on the work of Mehrabani et al., we have used similar metrics for our AV and HDVs for continuity. These values can be seen in Table <a href="#tab:Vehicle comparison" data-reference-type="ref" data-reference="tab:Vehicle comparison">3</a>. Other articles used similar metrics with slight variations

The Length is the size of the vehicle horizontally; the minimum gap in metres is the distance between two vehicles when halted. The maximum speed is the limit for the vehicles within the simulation, with an arbitrary value chosen for all simulations. Acceleration and emergency deceleration are set again for better comparison. The sigma value indicates the level of imperfection of the vehicles to be between 0 and 1. The TAU is used to model the drivers desired minimum time headway (in seconds).

<figure id="structurefig">

<figcaption>How the data is flowed through the different agents in the application.</figcaption>
</figure>

| Paper | Type | Length | Min gap | Max speed | Accel | Decel | Sigma | TAU |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| Bamdad (2025) et al., | HDV | N/a | 2.5m | \>37.5km/h | 2.6m/s | 4.5m/s | 0.5 | 1.0 |
| \* | CAV | N/a | 1.5m | \>37.5km/h | 3.5m/s | 4.5m/s | 0 | 0.9 |
| Karbasi (2022) et al., | HDV | N/a | N/a | 50km/h | 3.5m/s | 4.5m/s | N/a | N/a |
| \* | CAV | N/a | N/a | 50km/h | 3.9m/s | 4.5m/s | N/a | N/a |
| Lu (2020) et al., | HDV | N/a | 1.5m | 50km/h | 3.5m/s | 4.5m/s | 0.5 | 0.9 |
| \* | AV | N/a | 0.5m | 50km/h | 3.8m/s | 4.5m/s | 0 | 0.6 |
| Dougan (2026) et al., | HDV | N/a | 1.5m | 120km/h | 3.5m/s | 4.5m/s | 0.5 | 0.9 |
| \* | AV | N/a | 0.5m | 120km/h-216km/h | 3.8m/s | 4.5m/s | 0 | 0.6 |
| Roy (2026) et al., | HDV | N/a | 2.0m | 40km/h | 1.8m/s | 1.1m/s | 0-2.0 | 0.1 - 2.40 |
| \* | AV | N/a | 1.0m | 17.30km/h | 1.15m/s | 0.77m/s | 0.5 | 0.1 |
| This paper | HDV | 5m | 2.5m | 60km/h | 2.5m/s | 4.5m/s | 0.5 | 1.0 |
| \* | AV | 5m | 1.5m | 60km/h | 3.5m/s | 4.5m/s | 0 | 0.9 |

Comparing values for each of the vehicle agents {#tab:Vehicle comparison}

## Infrastructure

Infrastructure is one of the key areas where this paper differs from others with a fully integrated UTC and a network of ITS within each scenario. This infrastructure backbone will contain smart features to collect information from vehicles, similar to this concept by Kieun Lee et al., and apply it within a simulation. This consists of lane, speed, direction, distance travelled, etc. This data is then used to determine whether to redirect vehicles on a path that the ITS will determine to be congested due to the data received. The main method to obtain this data is to receive packets of vehicle emitted data using the V2I connection to the RSU, which acts as a relay to the server that performs all the computing seen in Figure <a href="#structurefig" data-reference-type="ref" data-reference="structurefig">7</a>. This information is used by the ITS to create a vehicle map with complete knowledge of whether to reroute vehicles using an altruism control based method similar to Yue et al., , focusing on re-routing the AVs away from the congested paths even if it entails a longer distance overall. Re-routing vehicles will be conducted once the movement of a vehicle has stagnated, prompting the ITS to route any vehicle currently on the same route as the lane that is slow. This is usually set by an arbitrary value, which we selected to be 10 instances of the same vehicle emitting. After a certain amount of time that it has been stopped, the decentralised environmental notification messages (DENM) indicate to the system that it is not just stopping at the lights and that there is a fundamental problem.

Each city will have a single RSU for the transmission of data between the central server and the vehicles. We focus on the speed of vehicles averaged every second to provide us with a picture of how efficiently traffic is travelling within these scenarios.

# Results

<figure id="fig:graph100">
<figure id="fig:graph0">

<figcaption>Mean vehicle speed across 2 Hours</figcaption>
</figure>
<figure id="fig:graph10">

<figcaption>Mean vehicle speed across 2 Hours</figcaption>
</figure>
<figure id="fig:graph20">

<figcaption>Mean vehicle speed across 2 Hours</figcaption>
</figure>
<figure id="fig:graph30">

<figcaption>Mean vehicle speed across 2 Hours</figcaption>
</figure>
<figure id="fig:graph40">

<figcaption>Mean vehicle speed across 2 Hours</figcaption>
</figure>
<figure id="fig:graph50">

<figcaption>Mean vehicle speed across 2 Hours</figcaption>
</figure>
<figure id="fig:graph60">

<figcaption>Mean vehicle speed across 2 Hours</figcaption>
</figure>
<figure id="fig:graph70">

<figcaption>Mean vehicle speed across 2 Hours</figcaption>
</figure>
<figure id="fig:graph80">

<figcaption>Mean vehicle speed across 2 Hours</figcaption>
</figure>
<figure id="fig:graph90">

<figcaption>Mean vehicle speed across 2 Hours</figcaption>
</figure>
<figure id="fig:graph100">

<figcaption>Mean vehicle speed across 2 Hours</figcaption>
</figure>
<figcaption>Mean vehicle speed across 2 Hours</figcaption>
</figure>

<figure id="fig:stopgraph" data-latex-placement="t">
<figure id="fig:graphper">

<figcaption>Percentage of overall mean speed change between each of the varying penetration rates</figcaption>
</figure>
<figure id="fig:stopgraph">

<figcaption>Percentage of mean waiting time between each of the varying penetration rates</figcaption>
</figure>
<figcaption>Percentage of mean waiting time between each of the varying penetration rates</figcaption>
</figure>

<span id="subResult" data-label="subResult"></span> In this section, we examine the results of the simulations in each of the scenarios. Numerous simulations were conducted in each penetration percentile to obtain an average of results over 2 hours of simulation time, resulting in 132 simulations overall. This is done to eliminate any random variance and allow for critical comparison. The mean speeds, waiting time (WT), and time to complete (TTC) over 2 hours, with the standard deviation in brackets, can be seen in Table <a href="#tab:Average speed" data-reference-type="ref" data-reference="tab:Average speed">4</a>. We also examine the graphs for each iteration of AV penetration to determine trends for each scenario. In this section, we will discuss each of the scenarios individually, examine the data received from these simulations, and then discuss and compare each of these scenarios against one another in Section <a href="#discussion" data-reference-type="ref" data-reference="discussion">5</a>.

<table id="tab:Average speed">
<caption>Mean speed (m/s) with standard deviation in brackets, mean waiting time of vehicle (s), and mean time to complete journey (s) during 2 hours for each penetration. Results represent the mean of four repeated simulation runs per city–penetration configuration; standard deviations are calculated across repeated runs.</caption>
<thead>
<tr>
<th style="text-align: center;"></th>
<th colspan="3" style="text-align: center;">Berlin</th>
<th colspan="3" style="text-align: center;">Chicago</th>
<th colspan="3" style="text-align: center;">Shanghai</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;">Pen</td>
<td style="text-align: center;">Speed</td>
<td style="text-align: center;">WT</td>
<td style="text-align: center;">TTC</td>
<td style="text-align: center;">Speed</td>
<td style="text-align: center;">WT</td>
<td style="text-align: center;">TTC</td>
<td style="text-align: center;">Speed</td>
<td style="text-align: center;">WT</td>
<td style="text-align: center;">TTC</td>
</tr>
<tr>
<td style="text-align: center;">0%</td>
<td style="text-align: center;">8.50 (0.23)</td>
<td style="text-align: center;">43 (35)</td>
<td style="text-align: center;">249 (166)</td>
<td style="text-align: center;">13.15 (0.30)</td>
<td style="text-align: center;">44 (17)</td>
<td style="text-align: center;">215 (100)</td>
<td style="text-align: center;">3.71 (5.02)</td>
<td style="text-align: center;">1059 (1494)</td>
<td style="text-align: center;">1357 (1569)</td>
</tr>
<tr>
<td style="text-align: center;">10%</td>
<td style="text-align: center;">10.25 (0.74)</td>
<td style="text-align: center;">27 (31)</td>
<td style="text-align: center;">213 (150)</td>
<td style="text-align: center;">13.39 (0.29)</td>
<td style="text-align: center;">31 (17)</td>
<td style="text-align: center;">211 (101)</td>
<td style="text-align: center;">4.66 (2.43)</td>
<td style="text-align: center;">913 (1385)</td>
<td style="text-align: center;">1220 (1473)</td>
</tr>
<tr>
<td style="text-align: center;">20%</td>
<td style="text-align: center;">10.37 (0.43)</td>
<td style="text-align: center;">23 (28)</td>
<td style="text-align: center;">189 (141)</td>
<td style="text-align: center;">14.44 (0.31)</td>
<td style="text-align: center;">30 (17)</td>
<td style="text-align: center;">195 (97)</td>
<td style="text-align: center;">4.77 (2.40)</td>
<td style="text-align: center;">661 (1184)</td>
<td style="text-align: center;">978 (1283)</td>
</tr>
<tr>
<td style="text-align: center;">30%</td>
<td style="text-align: center;">10.19 (0.51)</td>
<td style="text-align: center;">28 (32)</td>
<td style="text-align: center;">212 (152)</td>
<td style="text-align: center;">14.65 (0.29)</td>
<td style="text-align: center;">29 (17)</td>
<td style="text-align: center;">193 (98)</td>
<td style="text-align: center;">6.01 (2.41)</td>
<td style="text-align: center;">464 (944)</td>
<td style="text-align: center;">788 (1068)</td>
</tr>
<tr>
<td style="text-align: center;">40%</td>
<td style="text-align: center;">9.68 (0.36)</td>
<td style="text-align: center;">31 (35)</td>
<td style="text-align: center;">227 (159)</td>
<td style="text-align: center;">14.87 (0.30)</td>
<td style="text-align: center;">28 (17)</td>
<td style="text-align: center;">189 (98)</td>
<td style="text-align: center;">7.20 (2.26)</td>
<td style="text-align: center;">359 (562)</td>
<td style="text-align: center;">683 (880)</td>
</tr>
<tr>
<td style="text-align: center;">50%</td>
<td style="text-align: center;">10.45 (0.54)</td>
<td style="text-align: center;">26 (31)</td>
<td style="text-align: center;">211 (150)</td>
<td style="text-align: center;">15.11 (0.30)</td>
<td style="text-align: center;">27 (17)</td>
<td style="text-align: center;">186 (99)</td>
<td style="text-align: center;">9.39 (1.90)</td>
<td style="text-align: center;">198 (321)</td>
<td style="text-align: center;">501 (471)</td>
</tr>
<tr>
<td style="text-align: center;">60%</td>
<td style="text-align: center;">10.80 (0.41)</td>
<td style="text-align: center;">26 (31)</td>
<td style="text-align: center;">209 (149)</td>
<td style="text-align: center;">15.38 (0.35)</td>
<td style="text-align: center;">27 (17)</td>
<td style="text-align: center;">183 (100)</td>
<td style="text-align: center;">11.93 (0.83)</td>
<td style="text-align: center;">119 (181)</td>
<td style="text-align: center;">385 (279)</td>
</tr>
<tr>
<td style="text-align: center;">70%</td>
<td style="text-align: center;">10.70 (0.47)</td>
<td style="text-align: center;">26 (30)</td>
<td style="text-align: center;">206 (149)</td>
<td style="text-align: center;">15.66 (0.40)</td>
<td style="text-align: center;">26 (17)</td>
<td style="text-align: center;">179 (100)</td>
<td style="text-align: center;">12.42 (2.01)</td>
<td style="text-align: center;">85 (115)</td>
<td style="text-align: center;">330 (215)</td>
</tr>
<tr>
<td style="text-align: center;">80%</td>
<td style="text-align: center;">10.82 (0.46)</td>
<td style="text-align: center;">29 (31)</td>
<td style="text-align: center;">205 (148)</td>
<td style="text-align: center;">15.96 (0.44)</td>
<td style="text-align: center;">25 (17)</td>
<td style="text-align: center;">176 (100)</td>
<td style="text-align: center;">14.60 (0.65)</td>
<td style="text-align: center;">75 (102)</td>
<td style="text-align: center;">313 (195)</td>
</tr>
<tr>
<td style="text-align: center;">90%</td>
<td style="text-align: center;">10.95 (0.44)</td>
<td style="text-align: center;">21 (30)</td>
<td style="text-align: center;">200 (147)</td>
<td style="text-align: center;">15.80 (0.36)</td>
<td style="text-align: center;">25 (17)</td>
<td style="text-align: center;">232 (102)</td>
<td style="text-align: center;">16.38 (0.75)</td>
<td style="text-align: center;">58 (80)</td>
<td style="text-align: center;">288 (167)</td>
</tr>
<tr>
<td style="text-align: center;">100%</td>
<td style="text-align: center;">12.60 (0.49)</td>
<td style="text-align: center;">30 (24)</td>
<td style="text-align: center;">167 (129)</td>
<td style="text-align: center;">16.47 (1.06)</td>
<td style="text-align: center;">26 (18)</td>
<td style="text-align: center;">169 (100)</td>
<td style="text-align: center;">17.25 (0.58)</td>
<td style="text-align: center;">50 (70)</td>
<td style="text-align: center;">266 (153)</td>
</tr>
</tbody>
</table>

## Berlin

This scenario has the lowest possible variation from 0% to 100% penetration (Pen) due to the increase in vehicles in 2 hours, despite having a larger area, as seen in Figure <a href="#fig:graphper" data-reference-type="ref" data-reference="fig:graphper">20</a>. In Table <a href="#tab:Average speed" data-reference-type="ref" data-reference="tab:Average speed">4</a>, we can observe that the speed is quite similar, with no real variation or correlation with the increase in AVs, as seen further in Figure <a href="#fig:graphper" data-reference-type="ref" data-reference="fig:graphper">20</a>, with a positive effect on the TTC at 20%, and no other real variations until 100%. This could be due to the HDV not being connected and thus acting as an inhibitor to the overall system. We can see this negative effect from the 40% penetration of AVs, which is worse than the initial 10%, with an increase in WT and TTC for the trip, affecting the overall speed. This is also apparent when looking at the TTC and WT, which increase by a few seconds. This could be caused by the ultimate randomness of these simulations, and we could see that if we averaged from numerous simulations, this could return to the trend of slight increases, as we can see with simulations at 50% penetration. This result returns to the trend having the largest increase, barring 10%, as seen in Figure <a href="#fig:graphper" data-reference-type="ref" data-reference="fig:graphper">20</a>. The graphs gradually become more sporadic compared to the simulation with 0% (see Figure <a href="#fig:graph0" data-reference-type="ref" data-reference="fig:graph0">8</a>) of AVs. We can see this trend more prominently in the simulations with 80% and 90% (see Figure <a href="#fig:graph80" data-reference-type="ref" data-reference="fig:graph80">16</a> and Figure <a href="#fig:graph90" data-reference-type="ref" data-reference="fig:graph90">17</a>), possibly due to the system in place that redirects traffic once there has been a buildup, managing those spikes down when it begins to build up and the spikes up when the ITS issues any vehicle on the route that is blocked or slow to be rerouted. We can also see that the percentiles less than 50 are relatively stable, similar to 0%, as shown in Figure <a href="#fig:graph20" data-reference-type="ref" data-reference="fig:graph20">10</a>, since there are fewer altering variables at 100% penetration. This scenario saw an overall increase of 48.23% in mean speed, with the largest increase coming from 0% to 10% (see Figure <a href="#tab:Average speed" data-reference-type="ref" data-reference="tab:Average speed">4</a>), leaving the remaining 10% increase from the 9 other penetration rates, showing a nominal effect of increasing penetration rates for this scenario. We can also see that the TTC is sporadic through the percentiles, with a downward trend and a significant decrease at 20%, similar to 100%, but with a larger standard deviation, increasing the TTC after this before continuing to improve incrementally. Berlin is consistent and shows its ability to stay relatively stable and not deviate too much from speeds once the simulation has settled, as the simulations usually differ by 0.5 m/s. We can observe that the waiting time initially decreases before increasing once again, all while the TTC is decreasing, indicating that the altruistic re-routing is effective. Increasing the penetration has only marginally decreased overall waiting time, with 100% AVs having one of the longest waiting times but a vastly lower TTC, influencing the percentage of waiting time for vehicles, as seen in Figure <a href="#fig:stopgraph" data-reference-type="ref" data-reference="fig:stopgraph">22</a>. From examining the standard deviation for speed, the simulation is consistent with the mean, with fluctuations occurring at the initial inclusion at 10%. Other than this, the values remain stable in the same Figure, indicating stability with speed. This is reaffirmed by the WT decreasing; however, the standard deviation is greater than the mean for some of the percentiles, displaying how some vehicles are almost double the mean time for waiting in traffic. This could be the disconnected HDVs which remain on a busy route or AVs that have alerted the ITS of the congestion yet remain in it. The TTC standard deviation indicates a stable completion for vehicles, with a clear ceiling reached within the simulation at 50%, with only nominal decreases past that until 100%, where the decrease is massive.

## Chicago

This scenario has a gradual increase in overall efficiency as more AVs are introduced within the simulation until it reaches 90% where the trend becomes negative. Despite both the speed and WT being vast improvements compared to the 0% scenario, we can see in Table <a href="#tab:Average speed" data-reference-type="ref" data-reference="tab:Average speed">4</a> that 90% has a greater TTC than a scenario with no AVs. This indicates that the method used to reroute the vehicles at such a high percentile could be significantly disrupted by the 10% HDV in the system, thus increasing the overall time due to incorrect ITS decisions, ultimately inhibiting the scenario. One reasonable explanation for this inverse effect of AVs could be caused directly by the way the re-routing is initiated, requiring vehicles to provide information to the ITS for it to process, which could ultimately lead vehicles onto a path that it deems faster but is, in hindsight, detrimental to the overall system. We know that since WT remains relatively static, we can assume it was simply due to the paths being prolonged at 90%, which leads to a decrease in mean speed, similar to what is presented in this paper . In general, this scenario had a 25.24% increase in mean speed from 0% to 100%, with the peak difference coming from 10% to 20% at a 7.84% increase, as seen in Table <a href="#tab:Average speed" data-reference-type="ref" data-reference="tab:Average speed">4</a>. Apart from the difference between 10% and 20%, there is a nominal increase in speed in each percentile up to 90%, with a small decrease in WT and TTC. With the WT and TTC being relatively stable, this indicates that the scenario was not at full capacity on the road networks, which were able to handle what was thrown at them. The standard deviation is relatively the same across all the simulations, barring the simulation with 100%, which has double the standard deviation for speed compared to the others, indicating that vehicles are interacting with one another and that traffic flow is not perfect but not unstable.

## Shanghai

This scenario is the most volatile, with vehicles having a catastrophic mean speed and 0% penetration, as seen in Figure <a href="#fig:graph0" data-reference-type="ref" data-reference="fig:graph0">8</a>, starting at 10 m/s and dwindling well below 4 m/s. This volatility can be seen in Figure <a href="#fig:graphper" data-reference-type="ref" data-reference="fig:graphper">20</a>, with a meteoric rise at 10% penetration, then immediately decreasing before rising again to 30% in speed, stabilising to around a 10% increase in speed with each iteration past 60% AV penetration. From the scenario, we can see that vehicles find it difficult to traverse with near-zero AV within the simulation (see Table <a href="#tab:Average speed" data-reference-type="ref" data-reference="tab:Average speed">4</a>), but they increase and surpass all other scenarios at full AV occupation, with a meteoric rise of 364.53% upon introducing AV to the scenario. We can also see that waiting time dramatically decreases with the introduction of AVs, supported by a TTC improvement of over 1000 seconds, as further shown by Figure <a href="#fig:stopgraph" data-reference-type="ref" data-reference="fig:stopgraph">22</a>. This could be explained by the layout of the scenario seen in Figure <a href="#fig:Shanghai" data-reference-type="ref" data-reference="fig:Shanghai">5</a>. We can see that there are potential bottlenecks between the western part of the scenario and the eastern parts, with 4 distinct bridges. This could be the cause of the initial results, with most vehicles stuck on singular bridges, while the increase in AVs allows for the versatility of re-routing completely across the other bridges to save time. A trend can be seen from 0% penetration to 50%, with the speed gradually decreasing as time goes on. This could be caused by the build-up on these bottlenecks, with HDV outweighing the AV in number, as seen in Figures <a href="#fig:graph0" data-reference-type="ref" data-reference="fig:graph0">8</a> to <a href="#fig:graph50" data-reference-type="ref" data-reference="fig:graph50">13</a>. AVs past this point outnumber HDV, and we can see in Figure <a href="#fig:graph80" data-reference-type="ref" data-reference="fig:graph80">16</a> that speed is somewhat stable after traffic has populated the vehicles, further indicated by the standard deviation being 0.65 m/s. We can also observe a similar trend to Berlin, with the speed being jagged, possibly due to traffic light changes or commands from ITS to re-route. The standard deviation is relatively stable past 50% penetration, which is expected under the circumstances of the scenario, as we see a more volatile standard deviation before this, indicating bottlenecks and high traffic congestion. The standard deviation for waiting time remains larger than the average for the entirety of the tests, indicating the volatility of vehicle stopping time, reaffirming the assumption that this is due to bottlenecks within the simulation. The TTC standard deviation actually decreases past the mean at 50% as seen in Table <a href="#tab:Average speed" data-reference-type="ref" data-reference="tab:Average speed">4</a>, indicating that the completion time of the vehicles is becoming more consistent with the simulation stabilising with increased penetration.

## Statistical analysis

In addition to descriptive statistics, a trend-based statistical analysis was conducted to evaluate the relationship between AV penetration and each performance metric. Since each city–penetration configuration was repeated four times, 95% confidence intervals can be estimated using the $`t`$-distribution with three degrees of freedom. Spearman rank correlation coefficients was also calculated to assess the monotonic relationship between AV penetration and each metric, while linear trend analysis was used to estimate the average change in performance associated with each 10% increase in AV penetration. We then applied a one way analysis of variance (ANOVA) to the raw data which produced the graphs in Figure <a href="#fig:graph0" data-reference-type="ref" data-reference="fig:graph0">8</a> to <a href="#fig:graph100" data-reference-type="ref" data-reference="fig:graph100">19</a>, determining if there is a significant difference between the varying penetration rates and its influence on the overall traffic. The objective of this analysis is not to infer causality but rather to quantify the strength and direction of the relationship between increasing AV penetration and network performance. Given the differing network structures, traffic demand levels, and spatial extents of the three scenarios, the analysis focuses on changes within each scenario rather than direct statistical comparison between cities.

| City     | Speed Change | Waiting Time Change | TTC Change |
|:---------|:------------:|:-------------------:|:----------:|
| Berlin   |   +48.24%    |       -30.23%       |  -32.93%   |
| Chicago  |   +25.25%    |       -40.91%       |  -21.40%   |
| Shanghai |   +364.96%   |       -95.28%       |  -80.40%   |

Overall change between 0% and 100% AV penetration. {#tab:effectsize}

The statistical trend analysis was conducted using the mean values reported in Table <a href="#tab:Average speed" data-reference-type="ref" data-reference="tab:Average speed">4</a>. Table <a href="#tab:effectsize" data-reference-type="ref" data-reference="tab:effectsize">5</a> summarises the overall effect of increasing AV penetration from 0% to 100%. The results demonstrate substantial variability between the three urban environments, with Shanghai exhibiting the largest relative improvements across all performance metrics. AV penetration was treated as an ordered variable ranging from 0% to 100%.

The one-way ANOVA results indicated a statistically significant effect of AV penetration level on mean vehicle speed across all three cities. For Berlin, the analysis revealed a significant effect of AV penetration on speed, $`F(10,1309)=673.37`$, $`p<.001`$, with a very large effect size, $`\eta^2=0.837`$. This indicates that approximately 83.7% of the variance in vehicle speed was explained by AV penetration level. Similarly, the results for Chicago showed a significant effect, $`F(10,1958)=1462.65`$, $`p<.001`$, with an extremely large effect size, $`\eta^2=0.882`$, indicating that 88.2% of the variance in speed was attributable to differences in AV penetration. Shanghai also exhibited a highly significant effect, $`F(10,1958)=1288.32`$, $`p<.001`$, with an effect size of $`\eta^2=0.868`$, suggesting that 86.8% of the variance in speed was explained by AV penetration. Comparing the effect sizes indicates that AV penetration had the strongest influence on traffic speed in Chicago, followed by Shanghai and Berlin.

To further examine the relationship between AV penetration and traffic performance, Spearman’s rank correlation coefficient was calculated using the mean speed values for each penetration scenario. The results demonstrated strong positive monotonic relationships between AV penetration and mean vehicle speed in all three cities. Berlin exhibited a Spearman correlation coefficient of $`\rho=0.91`$, Chicago $`\rho=0.99`$, and Shanghai $`\rho=1.00`$. These findings indicate that increases in AV penetration were consistently associated with increases in average vehicle speed, with the strongest monotonic relationship observed in Shanghai. Together, the ANOVA and Spearman correlation provide strong evidence that higher levels of AV adoption improve traffic flow performance across all three urban environments.

Similarly, waiting time and trip completion time generally decreased as penetration increased, with the strongest relationships observed in Shanghai. Linear trend analysis further revealed notable differences in sensitivity to AV adoption. Mean speed increased by approximately 0.24 m/s per 10% increase in penetration in Berlin, 0.30 m/s in Chicago, and 1.47 m/s in Shanghai. The substantially larger slope observed in Shanghai quantitatively demonstrates that the Shanghai scenario benefited most from the introduction of AVs and altruistic rerouting. The same pattern is visible in waiting time and trip completion time. Waiting time decreased by approximately 102 seconds per 10% increase in penetration in Shanghai, while trip completion time decreased by approximately 113 seconds per 10% increase. In contrast, Berlin and Chicago exhibited more gradual changes, which is consistent with their comparatively stable traffic performance throughout the experiments. Examining the overall effect between 0% and 100% penetration further highlights the differing responses of the scenarios. Mean speed increased by 48.24% in Berlin, 25.25% in Chicago, and 364.96% in Shanghai. Waiting time decreased by 30.23%, 40.91%, and 95.28%, respectively, while trip completion time decreased by 32.93%, 21.40%, and 80.40%. These results support the conclusion that the impact of AV penetration is strongly dependent on network topology and congestion characteristics. Although confidence intervals widen in scenarios exhibiting greater variability, particularly in Shanghai at lower penetration levels, the overall direction of the trends remains consistent across the repeated simulation runs. This suggests that the observed improvements are not solely the result of stochastic variation within the simulation environment.

# Discussion

In this section, we will incorporate all information explained in section <a href="#subResult" data-reference-type="ref" data-reference="subResult">[subResult]</a>,from examining all the graphs and the variation from the map of all 3 scenarios.

To begin, we will discuss the differences in each scenario regarding the number of vehicle agents, the overall map of the scenario, and how all this could have an impact. In Berlin, as seen in Figure <a href="#fig:Charlottenberg" data-reference-type="ref" data-reference="fig:Charlottenberg">3</a>, we observe a mesh of roads with some arterial roads connected to collectors. In comparison, we can see that both Chicago and Shanghai have a defined layout, with Chicago having a grid pattern with a central arterial road, while Shanghai contains numerous streets throughout the city for quick access to all parts. Shanghai and Berlin both contain a bottleneck, with Shanghai having the bridges across the river and Berlin having the roundabout separating the north and south of the network. This could cause instability, as we see in Shanghai, where vehicles with set routes are inefficient. We can further examine the differences by looking at Table <a href="#tab:WITHIN" data-reference-type="ref" data-reference="tab:WITHIN">2</a>, which shows the difference in nodes between Chicago and Shanghai, where Chicago has fewer nodes and edges but does not contain the bottlenecks present in Shanghai.

This can be seen best when the scenario only contains HDVs, shown in table <a href="#tab:Average speed" data-reference-type="ref" data-reference="tab:Average speed">4</a>, where Berlin and Shanghai have significantly different mean speeds and greater TTC compared to Chicago. Berlin and Shanghai both start with much lower penetration than 10%, increasing by more than 30%, which shows how altruistic re-routing can alleviate congestion, especially at the bottlenecks. With HDV only networks, we can see that Chicago is by far the most efficient road network with the highest average vehicle speed, being the only scenario to increase once the simulation has populated the roads, as seen in Figure <a href="#fig:graph0" data-reference-type="ref" data-reference="fig:graph0">8</a>. This is also visible with the TTC being barely affected by the introduction of AVs with the ability to reroute. The percentage of waiting time for vehicles in the scenario only nominally increases for Chicago, as seen in Figure <a href="#fig:stopgraph" data-reference-type="ref" data-reference="fig:stopgraph">22</a>, indicating that the scenario with 28,000 vehicles is below the threshold for causing significant impacts on congestion. This can also be seen in the Berlin scenario, with both remaining at around 10%-20% time stopped. We expected that the scenario with only HDV would perform the worst in most cities, with Chicago performing the worst with the TTC at the 90% penetration rate; other than this, the inability to connect to ITS and varying metrics according to Table <a href="#tab:Vehicle comparison" data-reference-type="ref" data-reference="tab:Vehicle comparison">3</a> had a noticeable effect.

As penetration increases, we can observe a pattern between both Shanghai and Berlin with a small change at 20% and a large increase at 50%. The decrease is interesting since you would expect the increase in AVs to enhance efficiency, similar to what it does in Chicago. The large increase is only apparent in Berlin and Shanghai, and we can determine that the increase in Berlin is due to the abnormal decrease of 40% seen in Figure <a href="#fig:graphper" data-reference-type="ref" data-reference="fig:graphper">20</a>. Looking further into this anomaly, four simulations were averaged to obtain a balanced result, and one of them followed the trend of slightly increasing while the others had major detrimental issues, highlighting the importance of running multiple simulations. The negative results in speed and other values for these scenarios are consistent with some other papers, like the work from Abdelghaffar et al., , but they note a decline with AVs’ after their introduction, which is different from most of these scenarios. We can assume this discrepancy is the product of VANET and the introduction of ITS micromanagement. Chicago follows this trend somewhat with a 1.8% increase in speed and a small decrease in TTC, which, although not negative, is a minor impact compared to the other scenarios.

The mean speeds of vehicles across all penetrations of AVs show a characterisation of the road network, with the Berlin line on the graphs being the straightest horizontally; Shanghai being regressive until 70%, and then has an unstable average speed, as best seen in Figure <a href="#fig:graph80" data-reference-type="ref" data-reference="fig:graph80">16</a>. It moves more neutrally with more AVs. Finally, Chicago is stable and becomes more sporadic in mean speed, similar to Berlin, while increasing the overall average with a steady climb, except for the final two introductions of AVs. After 50% penetration in Figure <a href="#fig:graphper" data-reference-type="ref" data-reference="fig:graphper">20</a>, Berlin shows consistent slight increases with more AVs, indicating a trend that the road network increase in efficiency is slowing. This is until the scenario becomes solely AVs, where we see the largest increase across all metrics, sacrificing WT for a much lower TTC.

In Chicago, this is not the case, with marginal increases from the introduction of more AVs eventually reaching peak efficiency at 80% pre full autonomy, surprisingly decreasing in efficiency, possibly due to the handling of the vehicle agents using the altruistic re-routing; however, this is an unexpected result. This ultimately indicates Chicago’s grid network to be reliable and stable with the introduction of AV’s.

Finally, Shanghai has a surprisingly low mean speed initially, with low penetration, and a rapid increase in efficiency with the proportional introduction of more AVs into the network, indicating that the Shanghai road network has the greatest potential with the introduction of AVs, as seen by the percentage of change in Figure <a href="#fig:graphper" data-reference-type="ref" data-reference="fig:graphper">20</a>. However, bottlenecks could have played a role in these low speeds, as indicated by the high standard deviation across the metrics displayed within the graphs, along with the steep decline in speed as the simulations populate.

All the scenarios share a trend that at full autonomy, the scenario improves greatly from 90% and for Berlin and Chicago, it is their largest increase. This indicates that until full autonomy is achieved, the scenario will always be prone to potential contamination in efficiency, as seen in the Chicago scenario at 90% penetration. This contamination might be unique to this scenario, with its implementation of ITS and mapping the scenario using communication, but other researchers like Huang et al., have noted that the conservative nature will have an inverse effect when mixed with HDV, as we can see the constant struggle with the Berlin scenario.

Standard deviation was used to display the spread of data in each of the metrics across all three scenarios in Table <a href="#tab:Average speed" data-reference-type="ref" data-reference="tab:Average speed">4</a>. In the speed metric, we can see that the Berlin and Chicago scenarios are both below 0.5m/s on average, indicating that the population on the roads had minimal conflicts and that speed was ultimately uniform across most of the vehicles. This is vastly different from the Shanghai scenario, where the variance in some cases is above the mean, indicating high volatility. This volatility is dominated by the 80% penetration, with the standard deviation being below 1 m/s.

With the WT, it was mostly static for Berlin and Chicago. We see the same trend, but with Shanghai consistently being greater than the mean, indicating high density. Berlin also had a lower standard deviation when it was at 100% indicating a more consistent simulation.

For the TTC, it trends similarly to the WT once again, with the full AV scenario for Berlin being much lower and a steady Chicago scenario. For Shanghai, this value is below the mean for most scenarios, indicating a more stable network with the introduction of AVs.

Ultimately, we can deduce from these values that Berlin and Chicago are very stable networks, with limited congestion affecting them, and Berlin is becoming more stable with full autonomy, which conveys the same message for Shanghai.

Overall, the percentage difference for the mean speed from only HDV to 100% AV was 48.24% for Berlin, 364.53% for Shanghai, and 25.24% for Chicago. For waiting time in Berlin, it decreases by 13 seconds, while the TTC is decreased by 82 seconds, with 36 seconds being from 0-10% and 46 seconds being impacted by the other percentiles.

In Chicago, we see a similar trend with waiting time not being impacted too much by the introduction of AVs, with a slight increase in speed and a decrease in TTC, the main selling point being the 13 seconds of WT saved. Shanghai had a long waiting time of 1059 seconds and decreased that by 1009 seconds with full autonomy, while seeing TTC decrease by similar values. In Figure <a href="#fig:graph100" data-reference-type="ref" data-reference="fig:graph100">19</a>, Shanghai has the highest mean speed, although it is the most jagged with sharp decreases and increases; it never dips below the other simulations at any time. Chicago was the only other contender for the highest mean speed, compensating by having a shorter TTC and waiting time.

Ultimately, the Shanghai scenario exhibited the largest response to increasing AV penetration, despite the presence of significant bottlenecks. The statistical trend analysis demonstrated that Shanghai had both the strongest positive relationship between penetration and mean speed and the strongest negative relationship between penetration and delay-based metrics. This suggests that the routing strategy was particularly effective at distributing traffic demand across alternative paths within this network. However, Chicago exhibited the largest ANOVA effect size ($`\eta^2=0.882`$), indicating that AV penetration explained the greatest proportion of variance in vehicle speed.

This is still the case despite having a larger TTC, with the mean distance travelled per vehicle being 4300 metres across all penetration, while Chicago and Berlin had 2570 and 2160 metres, respectively. With these values, we expected that Berlin would have the lowest TTC since it has the distance to travel, followed by Chicago as the next scenario with TTC and Shanghai last with a much larger distance to travel.

## Key findings

The key findings of this work can be summarised as follows.

- Berlin increases in efficiency massively with the introduction of AVs, but then experiences a constant yet minimal increase proportional to the number of AVs in the scenario

- Chicago, with its grid infrastructure, has the highest mean speed for a network with only HDVs, and the introduction of AVs consistently increases efficiency until 90%

- The magnitude of improvement observed in Shanghai suggests that networks containing pronounced bottlenecks may benefit particularly strongly from cooperative AV rerouting strategies.

- Shanghai has the greatest benefit from using AVs, Chicago had the greatest proportion of variance due to AVs in vehicle speed.

## Future work

This work was conducted on a small scale to examine a section of a major city, and the impact that the introduction of AVs would have. A similar experiment on larger simulations, possibly over a longer period of time, could examine the impact of AVs being introduced in more detail. Furthermore, advances in applications for a more authentic simulation of AVs, such as including the PHABMACs module , which is included with ECLIPSE Mosaic, or incorporatingting simulations such as CANoe or CARLA for a sub-microscopic simulation, are explained further in this paper, . In addition to simulations, smart features, such as platooning, could be introduced; however, this could be complicated with respect to the locations and times of the platoon convoys travelling, especially when mixed with HDV. Weather conditions, route choice, and AV behaviour could be included for a more complete simulation.

# Conclusion

From this research, we have discovered the effect that varying levels of AVs have on road networks in different cities around the world with unique road networks. These scenarios were simulated 44 times each in an exhaustive simulation that spanned 2 hours, with traffic mimicking rush hour. This revealed that Shanghai had the greatest impact from the introduction of AVs, increasing efficiency by 365% with a mean speed of all vehicles at 17.25 m/s. The city, renowned for its grid infrastructure, was seen to have a consistent increase in mean speed and, interestingly, reversed the effect when it reached 90% penetration, peaking at 16.47 m/s during full autonomy. Berlin is the most stable of the 3 scenarios, with mean speed being at a consistent rate but having the lowest impact of the 3 scenarios, with a nominal 49% increase in mean speed.

Chicago AV penetration explained the greatest proportion of variance in vehicle speed, whereas the Shanghai scenario experienced the greatest relative improvement from increasing AV penetration. These findings suggest that networks containing identifiable congestion bottlenecks may benefit particularly strongly from cooperative AV routing; however, the results should be interpreted within the context of the specific network extracts, traffic demand assumptions, and simulation parameters adopted in this study.

Despite our best efforts, the paper is limited by certain factors that were ultimately out of our control, but we remained vigilant in combating and creating the best possible experiment despite these limitations. These can be summarised as: Computational power for whole city simulation, Inaccurate traffic data for both Chicago and Shanghai, and the number of simulations limited due to time constraints. We would have preferred to conduct whole city simulations for a more accurate demonstration and comparison of cities, but we believe that using sections within these cities can provide a justifiable comparison nonetheless. Traffic data for the Berlin scenario are directly linked to empirical data; however, such data were unobtainable for the areas within the cities. We would have liked to increase the number of simulations conducted for each of the scenarios at each penetration (33 simulations overall), but this was not feasible.

[^1]: On road safety 2023 <https://www.who.int/publications/i/item/9789240086517>
