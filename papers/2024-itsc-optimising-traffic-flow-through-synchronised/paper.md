---
title: "Optimising Traffic Flow Through Synchronised Signal Configurations Along Urban Corridors"
authors: ["Rongge Guo", "Francesco Percassi", "Mauro Vallati"]
venue: "27th IEEE International Conference on Intelligent Transportation Systems, ITSC 2024, Edmonton, AB, Canada, September 24-27, 2024"
year: 2024
type: "conference"
doi: "10.1109/ITSC58415.2024.10920265"
url: "https://doi.org/10.1109/ITSC58415.2024.10920265"
pages: "338-343"
publisher: "IEEE"
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:conf/itsc/GuoPV24"
abstract: "Traffic signal optimisation is crucial for reducing congestion and improving traffic flow, and a large body of work is being devoted to designing and developing corresponding techniques. However, there are significant challenges to be faced when deploying generated traffic signal plans, as they must align with the constraints and features of the specific real-world infrastructures where they will be implemented. To tackle this, this work introduces a configuration optimisation methodology that can meet the specific requirements of the urban traffic control (UTC) architecture widely used in the United Kingdom. A mathematical model is designed to maximise total throughput along the corridor by dynamically adjusting configurations of each junction to deal with expected traffic conditions. A Rolling Horizon (RH) approach combined with an adaptive large neighbourhood search (ALNS) method is employed to solve the model, which enables efficient traffic signal management at each planning step. The proposed approach has been tested in simulation on historical data from a major corridor in the Kirklees region, UK, to demonstrate its computational efficiency and performance; the results show that it can effectively deal with a wide range of traffic conditions."
---

> **Author accepted manuscript.** Rongge Guo, Francesco Percassi, Mauro Vallati. Optimising Traffic Flow Through Synchronised Signal Configurations Along Urban Corridors. 27th IEEE International Conference on Intelligent Transportation Systems, ITSC 2024, Edmonton, AB, Canada, September 24-27, 2024, 2024.
> Published version: https://doi.org/10.1109/ITSC58415.2024.10920265

# Optimising Traffic Flow Through Synchronised Signal Configurations Along Urban Corridors

Rongge Guo, Francesco Percassi, Mauro Vallati

## Abstract

Traffic signal optimisation is crucial for reducing congestion and improving traffic flow, and a large body of work is being devoted to designing and developing corresponding techniques. However, there are significant challenges to be faced when deploying generated traffic signal plans, as they must align with the constraints and features of the specific real-world infrastructures where they will be implemented. To tackle this, this work introduces a configuration optimisation methodology that can meet the specific requirements of the urban traffic control (UTC) architecture widely used in the United Kingdom. A mathematical model is designed to maximise total throughput along the corridor by dynamically adjusting configurations of each junction to deal with expected traffic conditions. A Rolling Horizon (RH) approach combined with an adaptive large neighbourhood search (ALNS) method is employed to solve the model, which enables efficient traffic signal management at each planning step. The proposed approach has been tested in simulation on historical data from a major corridor in the Kirklees region, UK, to demonstrate its computational efficiency and performance; the results show that it can effectively deal with a wide range of traffic conditions.

# Introduction

Efficient traffic signal control is essential for managing congestion along urban corridors, aiming to enhance traffic flow, reduce fuel consumption and potential accidents by maximising throughput (i.e., increasing the number of vehicles that can pass through each junction per unit of time), or minimising travel time and delays of vehicles (Sarvi and Kuwahara 2008; Emami et al. 2021). Existing studies pay attention to the traffic signal synchronisation (Qadri et al. 2020). It is a promising strategy to optimise the traffic flow and reduce vehicle waiting times at junctions along the corridor, which is a computationally challenging task even in a small-scale network (Adacher and Tiriolo 2020). The traffic signal synchronisation problem focuses on optimising the offset, green time and cycle length at each junction of the corridor, while maintaining a corridor-wide overview (Cantarella et al. 2015).

Various strategies have been used to address this problem, including centralised, hierarchical and decentralised approaches (Chow et al. 2020). Centralised control offers multiple benefits in this context: it enables comprehensive, coordinated management across the network, optimising signal timings based on overall traffic conditions. Additionally, centralised systems can respond quickly to traffic pattern changes, increasing both adaptability and effectiveness (Li and Ban 2020). An example of such a centralised framework is well-established SCOOT (Robertson and Bretherton 1991), which is specifically designed to dynamically adjust traffic signal plans based on real-time data, thus optimising the flow of vehicles and reducing congestion along these critical urban arteries (Bhatnagar et al. 2022).

Thanks to recent advancements in data availability and computational approaches, there is now a wide range of techniques that can be used to generate centralised traffic signal strategies for a region of interest (Qadri et al. 2020). However, deploying traffic signal optimisation strategies in the real world presents significant challenges due to the highly specific technical limitations and requirements of different traffic control infrastructures. In the face of these challenges, there is a need for tailored approaches that can be effectively adapted to the specific characteristics and limitations of existing traffic control systems (El Kouaiti et al. 2024).

In this work, we introduce a centralised approach to perform traffic signal optimisation for urban corridors, while taking into account the specific constraints of the underlying legacy Urban Traffic Control architecture of the target region. Our focus is on a major corridor in the Kirklees area of the United Kingdom, where the SCOOT system is routinely in operation. When deploying strategies in this corridor, two main constraints must be taken into account: (i) for each junction, the cycle configurations can only be chosen from a predefined set, as they need to be uploaded into the UTC system at least a day in advance; (ii) traffic engineers require that all cycles maintain a uniform duration to ensure synchronisation between junctions, which is necessary to ensure an easy transition to/from SCOOT. To deal with the aforementioned constraints, we introduce a mathematical model designed to identify the optimal configurations for each junction, considering the synchronisation of junctions, to maximise total throughput along the corridor. To efficiently solve this problem, we implement a Rolling Horizon (RH) approach, enhanced by an adaptive large neighbourhood search (ALNS) method, to optimise the traffic signals at each time step throughout the planning horizon.

To validate our approach, we rely on historical real-world data from the considered corridor, and on accurate simulations of the generated strategies. The results show that our method generates traffic signal plans that can improve traffic conditions in the corridor, particularly during peak conditions. Further, the proposed methodology is extremely quick, and can unlock the possibility to generate multiple plans in a matters of seconds.

The remainder of this work is organised as follows. First, we provide the problem description and formulation. Second, we describe the proposed solution approach. Then, we present our experimental analysis, and give conclusions.

# Problem Description and Formulation

The goal of traffic signal optimisation and synchronisation is to ensure seamless vehicle progression through multiple adjacent junctions along the corridor. Given the constraints of the deployment architecture, this work focuses on optimising the selection of configurations, provided in advance, to the junctions of the target region over a defined period. Specifically, it seeks to determine the most effective configuration for each junction to enhance traffic flow, thereby facilitating smoother travel along the corridor.

<figure id="fig:enter-label" data-latex-placement="t">
<embed src="figures/Network.png" style="width:3.5in" />
<figcaption>Coordination of multiple junctions.</figcaption>
</figure>

<span id="fig1" data-label="fig1"></span>

## Problem description

Consider a two-way arterial corridor with $`V`$ signalised junctions and $`V+1`$ main road segments. The set of controlled junctions is denoted by $`\mathcal{V}=\{1,2,...,V\}`$. Besides, a set of dummy not controllable junctions is denoted as $`D`$, to represent the boundary of the studied area. Vehicles enter or exit the network through uncontrolled junctions $`(i\in D)`$ that connect to the external area. For each controlled junction $`i(i\in \mathcal{V})`$, we define a stage sequence $`E_{i}=<e_1^{i}, e_2^{i}, ..., e_n^{i}>`$, and we assume a set of predefined configurations for the stages, that is $`C_{(i)} (c\in C_{(i)})`$, where each configuration $`c`$ contains the corresponding duration of each fixed stage, represented as $`d_{c}=<d_{1}^{c},d_{2}^{c},..., d_{n}^{c}>`$. In each configuration, the green time of the stage $`e`$ in configuration $`c`$ for the junction $`i`$ is $`g_{i}^{e,c}`$. As the requirement of the traffic engineers operating in the target region, the cycle length of each configuration is the same, denoted as $`l`$.

To determine the selection of configurations of each junction, we discretise the time into $`T`$ intervals, each denoted as $`\Delta t`$, aligning with the cycle length $`l`$. The set of time points is defined as $`\mathcal{T}=\{0,1,...,t,..., T\}`$. We need to highlight the limitation of this work: the model considered for simplifying the complexity of the problem assumes that all signals along the corridor operate synchronously, meaning that the start and end times of the cycles for all junctions are identical. Although the synchronised traffic signals assumed here can streamline traffic flow, and enhance safety across the network, the effectiveness and feasibility of this strategy depend on specific corridor characteristics, such as traffic density, distance between junctions, and pedestrian traffic patterns.

Each link in the network is characterised by two key parameters: a capacity, indicating the upper limit on the number of vehicles allowed on the segment simultaneously, and a current occupancy at each $`t`$, representing the present count of vehicles in the link. Figure <a href="#fig1" data-reference-type="ref" data-reference="fig1">[fig1]</a> gives the schematics of a hypothetical network and related configurations of each junction. To capture the movements of the traffic flows, we define two types of cells for each junction $`i (i\in \mathcal{V})`$, similar to the work of (Islam et al. 2020):

**Source cells.** They ($`j\in S_{i}`$) track the number of vehicles that are released from the upstream links and travel towards the downstream junction, which can be seen as the input flow.

**Movement cells.** Movement cells ($`j\in M_{i}`$) correspond to specific movements (e.g., left turn, straight, right turn) within the junction. They receive vehicles from source cells based on intended directions and the signal configuration. Here, we define the turn rate probability $`tr_{ikj} (k\in S_{i}, j\in M_{i})`$ which dictates the proportion of vehicles in the source cells, intending to drive in different directions. Thus, the vehicles aiming at different movements $`p_{i,j}^{t}`$ from source cells is calculated as $`p_{i,k}^{t}=q_{i,k}^{t}\cdot tr_{i,k,j}`$.

The notation used in this paper is given in Table 1.

<div class="center">

<table id="tab2">
<caption>Model notations.</caption>
<thead>
<tr>
<th style="text-align: left;">Symbol</th>
<th style="text-align: left;">Definition</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" style="text-align: left;"><strong>Sets and indices</strong></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="script">𝒱</mi><annotation encoding="application/x-tex">\mathcal{V}</annotation></semantics></math></td>
<td style="text-align: left;">Set of junctions, <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>i</mi><mo>∈</mo><mi mathvariant="script">𝒱</mi></mrow><annotation encoding="application/x-tex">i\in \mathcal{V}</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>C</mi><mrow><mo stretchy="false" form="prefix">(</mo><mi>i</mi><mo stretchy="false" form="postfix">)</mo></mrow></msub><annotation encoding="application/x-tex">C_{(i)}</annotation></semantics></math></td>
<td style="text-align: left;">Set of available configurations of junction <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>i</mi><annotation encoding="application/x-tex">i</annotation></semantics></math>, <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi><mo>∈</mo><msub><mi>C</mi><mrow><mo stretchy="false" form="prefix">(</mo><mi>i</mi><mo stretchy="false" form="postfix">)</mo></mrow></msub></mrow><annotation encoding="application/x-tex">c\in C_{(i)}</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>S</mi><mrow><mo stretchy="false" form="prefix">(</mo><mi>i</mi><mo stretchy="false" form="postfix">)</mo></mrow></msub><annotation encoding="application/x-tex">S_{(i)}</annotation></semantics></math></td>
<td style="text-align: left;">Set of source cells of junction <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>i</mi><annotation encoding="application/x-tex">i</annotation></semantics></math>, <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>j</mi><mo>∈</mo><msub><mi>S</mi><mrow><mo stretchy="false" form="prefix">(</mo><mi>i</mi><mo stretchy="false" form="postfix">)</mo></mrow></msub></mrow><annotation encoding="application/x-tex">j\in S_{(i)}</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>M</mi><mrow><mo stretchy="false" form="prefix">(</mo><mi>i</mi><mo stretchy="false" form="postfix">)</mo></mrow></msub><annotation encoding="application/x-tex">M_{(i)}</annotation></semantics></math></td>
<td style="text-align: left;">Set of movement cells of junction <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>i</mi><annotation encoding="application/x-tex">i</annotation></semantics></math>, <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>j</mi><mo>∈</mo><msub><mi>M</mi><mrow><mo stretchy="false" form="prefix">(</mo><mi>i</mi><mo stretchy="false" form="postfix">)</mo></mrow></msub></mrow><annotation encoding="application/x-tex">j\in M_{(i)}</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>E</mi><mrow><mo stretchy="false" form="prefix">(</mo><mi>i</mi><mo>,</mo><mi>j</mi><mo stretchy="false" form="postfix">)</mo></mrow></msub><annotation encoding="application/x-tex">E_{(i,j)}</annotation></semantics></math></td>
<td style="text-align: left;">Set of the stages allowing the passing of movement cell <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>j</mi><annotation encoding="application/x-tex">j</annotation></semantics></math> of junction <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>i</mi><annotation encoding="application/x-tex">i</annotation></semantics></math>, <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>e</mi><mo>∈</mo><msub><mi>E</mi><mrow><mo stretchy="false" form="prefix">(</mo><mi>i</mi><mo>,</mo><mi>j</mi><mo stretchy="false" form="postfix">)</mo></mrow></msub></mrow><annotation encoding="application/x-tex">e\in E_{(i,j)}</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>R</mi><mrow><mo stretchy="false" form="prefix">(</mo><mi>i</mi><mo stretchy="false" form="postfix">)</mo></mrow></msub><annotation encoding="application/x-tex">R_{(i)}</annotation></semantics></math></td>
<td style="text-align: left;">Set of movement cells of junction <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>i</mi><annotation encoding="application/x-tex">i</annotation></semantics></math> sending vehicle to downstream source cell <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>j</mi><annotation encoding="application/x-tex">j</annotation></semantics></math> of downstream junction <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msup><mi>i</mi><mo>′</mo></msup><annotation encoding="application/x-tex">i&#39;</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="script">𝒯</mi><annotation encoding="application/x-tex">\mathcal{T}</annotation></semantics></math></td>
<td style="text-align: left;">Set of time points, <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>t</mi><mo>∈</mo><mi mathvariant="script">𝒯</mi></mrow><annotation encoding="application/x-tex">t\in \mathcal{T}</annotation></semantics></math></td>
</tr>
<tr>
<td colspan="2" style="text-align: left;"><strong>Parameters</strong></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msubsup><mi>g</mi><mi>i</mi><mrow><mi>e</mi><mo>,</mo><mi>c</mi></mrow></msubsup><annotation encoding="application/x-tex">g_{i}^{e,c}</annotation></semantics></math></td>
<td style="text-align: left;">Green time of stage <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>e</mi><annotation encoding="application/x-tex">e</annotation></semantics></math> of configuration <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi><mo stretchy="false" form="prefix">(</mo><mi>c</mi><mo>∈</mo><msub><mi>C</mi><mrow><mo stretchy="false" form="prefix">(</mo><mi>i</mi><mo stretchy="false" form="postfix">)</mo></mrow></msub><mo stretchy="false" form="postfix">)</mo></mrow><annotation encoding="application/x-tex">c (c\in C_{(i)})</annotation></semantics></math> of junction <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>i</mi><annotation encoding="application/x-tex">i</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>t</mi><msub><mi>r</mi><mrow><mi>i</mi><mo>,</mo><mi>k</mi><mo>,</mo><mi>j</mi></mrow></msub></mrow><annotation encoding="application/x-tex">tr_{i,k,j}</annotation></semantics></math></td>
<td style="text-align: left;">Turn rate proportion of the vehicles travel from source cell <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>k</mi><annotation encoding="application/x-tex">k</annotation></semantics></math> to movement cell <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>j</mi><annotation encoding="application/x-tex">j</annotation></semantics></math> of junction <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>i</mi><annotation encoding="application/x-tex">i</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mover><mi>f</mi><mo accent="true">‾</mo></mover><annotation encoding="application/x-tex">\bar{f}</annotation></semantics></math></td>
<td style="text-align: left;">Average flow rate of vehicles in movement cells</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msubsup><mi>p</mi><mrow><mi>i</mi><mo>,</mo><mi>j</mi></mrow><mi>t</mi></msubsup><annotation encoding="application/x-tex">p_{i,j}^{t}</annotation></semantics></math></td>
<td style="text-align: left;">Intended vehicles passing from source cell to movement cell <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>j</mi><annotation encoding="application/x-tex">j</annotation></semantics></math> of junction <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>i</mi><annotation encoding="application/x-tex">i</annotation></semantics></math> at time point <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>t</mi><annotation encoding="application/x-tex">t</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>λ</mi><annotation encoding="application/x-tex">\lambda</annotation></semantics></math></td>
<td style="text-align: left;">Minimum number of configurations maintained</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi><mi>a</mi><msub><mi>p</mi><mi>i</mi></msub></mrow><annotation encoding="application/x-tex">cap_{i}</annotation></semantics></math></td>
<td style="text-align: left;">Maximum number of vehicles that can pass through the upstream link related to junction <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>i</mi><annotation encoding="application/x-tex">i</annotation></semantics></math> per cycle</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi><mi>a</mi><msub><mi>p</mi><mrow><mi>i</mi><mo>,</mo><mi>j</mi></mrow></msub></mrow><annotation encoding="application/x-tex">cap_{i,j}</annotation></semantics></math></td>
<td style="text-align: left;">Maximum number of vehicles that can be served by movement cell <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>j</mi><annotation encoding="application/x-tex">j</annotation></semantics></math> of junction <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>i</mi><annotation encoding="application/x-tex">i</annotation></semantics></math> during one cycle</td>
</tr>
<tr>
<td colspan="2" style="text-align: left;"><strong>State variables</strong></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msubsup><mi>q</mi><mrow><mi>i</mi><mo>,</mo><mi>j</mi></mrow><mi>t</mi></msubsup><annotation encoding="application/x-tex">q_{i,j}^{t}</annotation></semantics></math></td>
<td style="text-align: left;">Number of vehicles in cell <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>j</mi><mo stretchy="false" form="prefix">(</mo><mi>j</mi><mo>∈</mo><msub><mi>S</mi><mrow><mo stretchy="false" form="prefix">(</mo><mi>i</mi><mo stretchy="false" form="postfix">)</mo></mrow></msub><mo>∪</mo><msub><mi>M</mi><mrow><mo stretchy="false" form="prefix">(</mo><mi>i</mi><mo stretchy="false" form="postfix">)</mo></mrow></msub><mo stretchy="false" form="postfix">)</mo></mrow><annotation encoding="application/x-tex">j (j\in S_{(i)}\cup M_{(i)})</annotation></semantics></math> of junction <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>i</mi><annotation encoding="application/x-tex">i</annotation></semantics></math> at time point <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>t</mi><annotation encoding="application/x-tex">t</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msubsup><mi>n</mi><mrow><mi>i</mi><mo>,</mo><mi>j</mi></mrow><mi>t</mi></msubsup><annotation encoding="application/x-tex">n_{i,j}^{t}</annotation></semantics></math></td>
<td style="text-align: left;">Number of vehicles passing from movement cell <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>j</mi><mo stretchy="false" form="prefix">(</mo><mi>j</mi><mo>∈</mo><msub><mi>M</mi><mrow><mo stretchy="false" form="prefix">(</mo><mi>i</mi><mo stretchy="false" form="postfix">)</mo></mrow></msub><mo stretchy="false" form="postfix">)</mo></mrow><annotation encoding="application/x-tex">j (j\in M_{(i)})</annotation></semantics></math> of junction <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>i</mi><annotation encoding="application/x-tex">i</annotation></semantics></math> at time point <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>t</mi><annotation encoding="application/x-tex">t</annotation></semantics></math></td>
</tr>
<tr>
<td colspan="2" style="text-align: left;"><strong>Decision variables</strong></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msubsup><mi>x</mi><mrow><mi>i</mi><mo>,</mo><mi>c</mi></mrow><mi>t</mi></msubsup><annotation encoding="application/x-tex">x_{i,c}^{t}</annotation></semantics></math></td>
<td style="text-align: left;">Binary variable, <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo>=</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">=1</annotation></semantics></math>, then the configuration <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi><mo>∈</mo><msub><mi>C</mi><mrow><mo stretchy="false" form="prefix">(</mo><mi>i</mi><mo stretchy="false" form="postfix">)</mo></mrow></msub></mrow><annotation encoding="application/x-tex">c\in C_{(i)}</annotation></semantics></math> is selected for junction <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>i</mi><annotation encoding="application/x-tex">i</annotation></semantics></math> at time point <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>t</mi><annotation encoding="application/x-tex">t</annotation></semantics></math>; <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo>=</mo><mn>0</mn></mrow><annotation encoding="application/x-tex">=0</annotation></semantics></math> otherwise</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msubsup><mi>y</mi><mrow><mi>i</mi><mo>,</mo><mi>c</mi></mrow><mi>t</mi></msubsup><annotation encoding="application/x-tex">y_{i,c}^{t}</annotation></semantics></math></td>
<td style="text-align: left;">Binary variable, <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo>=</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">=1</annotation></semantics></math>, then the configuration of junction <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>i</mi><annotation encoding="application/x-tex">i</annotation></semantics></math> is changed to <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>c</mi><annotation encoding="application/x-tex">c</annotation></semantics></math> at time point <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>t</mi><annotation encoding="application/x-tex">t</annotation></semantics></math>; =0 otherwise</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msubsup><mi>z</mi><mrow><mi>i</mi><mo>,</mo><mi>c</mi></mrow><mi>t</mi></msubsup><annotation encoding="application/x-tex">z_{i,c}^{t}</annotation></semantics></math></td>
<td style="text-align: left;">Number of configuration <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>c</mi><annotation encoding="application/x-tex">c</annotation></semantics></math> has retained for junction <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>i</mi><annotation encoding="application/x-tex">i</annotation></semantics></math> at time point <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>t</mi><annotation encoding="application/x-tex">t</annotation></semantics></math></td>
</tr>
</tbody>
</table>

</div>

## Problem Formulation

Decision variables:

- $`x_{i,c}^{t}\in \{0,1\}`$, if $`x_{i,c}^{t}=1`$, then the configuration $`c\in C_{(i)}`$ is selected for junction $`i`$ at time $`t`$, $`=0`$ otherwise.

- $`y_{i,c}^{t}\in \{0,1\}`$, if $`y_{i,c}=1`$, then the configuration of junction $`i`$ is changed to $`c`$ at time $`t`$, $`=0`$ otherwise.

- $`z_{i,c}^{t}\in \mathrm{R}^{+}`$, specifying the number of configuration $`c`$ is retained for junction $`i`$ at $`t`$.

State variables:

- $`q_{i,j}^{t}\in \mathrm{R}^{+}`$, indicating the number of vehicles in cell $`j (j\in S_{(i)}\cup M_{(i)})`$ of junction $`i`$ at $`t`$.

- $`n_{i,j}^{t}\in \mathrm{R}^{+}`$, indicating the number of vehicles passing from movement cell $`j (j\in M_{(i)})`$ of junction $`i`$ at $`t`$.

**Objective.** The studied problem aims to maximise the throughput of the corridor during the planning horizon.
``` math
\begin{equation}
    max \sum_{t\in T}\sum_{i\in \mathcal{V}}\sum_{j\in M_{(i)}}n_{i,j}^{t}
\end{equation}
```

**Configuration selection constraints.** Eq. (2) ensures that the assigned configuration belongs to the set of predefined configurations of this junction.
``` math
\begin{equation}
    \sum_{c\in C_{(i)}}x_{i,c}^{t}=1, \forall i\in \mathcal{V}, t\in \mathcal{T}
\end{equation}
```

**Configuration change constraints.** Constraints (3)-(4) captures the change from one configuration to another over consecutive time points.
``` math
\begin{equation}
    y_{i,c}^{t}\le x_{i,c}^{t}, \forall i\in \mathcal{V}, c\in C_{(i)}, t\in \mathcal{T}
\end{equation}
```
``` math
\begin{equation}
     y_{i,c}^{t}=x_{i,c}^{t}-x_{i,c}^{t-1}, \forall i\in \mathcal{V}, c\in C_{(i)}, t\in \mathcal{T}
\end{equation}
```

**Configuration repetition constraints.** Constraints (5) calculate the number of repetitions of each configuration. Constraints (6) indicate that the selected configurations of each junction must be retained for a predefined minimum number of configurations maintained before allowing changes.
``` math
\begin{equation*}
    z_{i,c}^{t}=\begin{cases}
        z_{i,c}^{t-1}+x_{i,c}^{t-1} & \text{if } x_{i,c}^{t-1}=1\\
        0 & \text{if } x_{i,c}^{t-1}=0
    \end{cases}
\end{equation*}
```
``` math
\begin{equation}
        \forall i\in \mathcal{V}, c\in C_{(i)}, t\in \mathcal{T}
\end{equation}
```
``` math
\begin{equation}
   z_{i,c}^{t}\ge \lambda y_{i,c'}^{t}, \forall i\in \mathcal{V}, c,c'\in C_{(i)}:c\neq c', t\in \mathcal{T}
\end{equation}
```

**Flow transaction constraints.** Eq. (7) implies the transactions of vehicles in each movement cell over time. Eq. (8) ensures that the actual vehicles leaving the junction do not exceed the minimum of two factors: the sum of current vehicles in the movement cell and the vehicles from source cells, and the maximum number of vehicles that can be served by a specific movement during one signal cycle. Eqs. (9)-(10) calculate the movement capacity and intended vehicles for different movements. Eq. (11) ensures that the number of vehicles left for each movement is not greater than the movement cell capacity.
``` math
\begin{equation}
    q_{i,j}^{t}=q_{i,j}^{t-1}+p_{i,j}^{t-1}-n_{i,j}^{t-1}, \forall i\in \mathcal{V}, j\in M_{(j)}, t\in \mathcal{T}
\end{equation}
```
``` math
\begin{equation}
    n_{i,j}^{t}\le \text{min}\{q_{i,j}^{t}+p_{i,j}^{t}, cap_{i,j}\}, \forall i\in \mathcal{V}, j\in M_{(i)}, t\in \mathcal{T}
\end{equation}
```
``` math
\begin{equation*}
    cap_{i,j}=\sum_{e\in E_{(i,j)}}g_{i}^{e,c}\cdot f,
\end{equation*}
```
``` math
\begin{equation}
     \forall i\in \mathcal{V}, j\in M_{(i)}, c\in C_{(i)}, t\in \mathcal{T}
\end{equation}
```
``` math
\begin{equation}
    p_{i,j}^{t}=q_{i,k}^{t}\cdot tr_{i,k,j}, \forall i\in \mathcal{V},k\in S_{(i)}, j\in M_{(i)}, t\in \mathcal{T}
\end{equation}
```
``` math
\begin{equation}
    q_{i,j}^{t}\le cap_{i,j},  \forall i\in \mathcal{V}, j\in M_{(i)}, t\in \mathcal{T}
\end{equation}
```

**Link capacity constraints.** Eqs. (12)-(13) calculate the number of vehicles of source cell $`j`$ of junction $`i`$, and ensure it does not exceed the maximum throughput capacity of the link related to the junction $`i`$.
``` math
\begin{equation}
    q_{i,j}^{t}=\sum_{j'\in R_{(i')}}n_{i',j'}^{t},  \forall i,i'\in \mathcal{V}, j\in S_{(i)}, t\in \mathcal{T}
\end{equation}
```
``` math
\begin{equation}
   \sum_{j\in S_{(i)}\cup M_{(i)}}q_{i,j}^{t}\le cap_{i}, \forall i\in \mathcal{V},  t\in \mathcal{T}
\end{equation}
```

# Solution Approach

To determine the near-optimal signal configuration of each junction along the studied corridor throughout the planning horizon, a tailored Rolling Horizon approach that dynamically adjusts to traffic demand fluctuations (Emami et al. 2021; Yao et al. 2023). At each time point $`t`$, this method aggregates data on incoming vehicles at each uncontrolled junction, subsequently determining the optimal configuration for each junction to maximise the objective, which is decided on both the newly arrived and the pre-existing vehicles within the network. These optimal configurations are then implemented for the next time interval. To decide the configuration of junctions at each time point, here, we apply the ALNS approach, due to its robust capability to efficiently navigate and optimise within the complex configuration selection problem. ALNS’s iterative destruction and remediation mechanisms are particularly well suited to accommodate dynamic traffic patterns, ensuring that the solution remains responsive to traffic changes and focused on the goal of optimising network throughput (Zhou et al. 2024). The proposed algorithm is given as below.

<div class="algorithm">

set $`t=1`$;\

</div>

## Initial State

The initial state provides a comprehensive snapshot of the network at the beginning of the planning horizon, i.e., $`t=0`$. This snapshot establishes the baseline from which the optimisation process starts. The initial state encompasses the following key elements:

- Occupancy of links. This metric is considered as the number of vehicles across all movements, to estimate $`q_{i,j}^{t} (j\in M_{(i)}, i\in \mathcal{V})`$ at current time point $`t`$, the turn rate probability $`tr_{i,k,j}`$ is used to determine the number of vehicles in each movement cell.

- Junction configurations. The current configuration of each junction constitutes the initial solution $`\bold{x(t)}`$ at $`t`$, and the number of configurations retained at current time point $`t`$ is the initial solution $`\bold{z(t)}`$. While the value of $`\bold{y(t)}`$ is zero for all junctions, indicating no configuration changes at the start.

- Incoming vehicles from uncontrolled junctions. These figures are considered as the demands of source cells for each junction $`q_{i,j}^{t}(i\in S_{(i)})`$.

## Destroy and Repair Operators

In this work, we employ Random and Worst-performance destroy operators, as well as Greedy and Network-based repair strategies. Before performing destroy operators, it is crucial to ensure that the current configuration has met the minimum retention requirement $`\lambda`$. In addition, when performing repair operators, it is necessary to re-evaluate inflows and outflows at downstream junctions due to changes in the current junction. These operators are defined as follows:

- *Random destroy*. Randomly selects a junction and removes its current configuration.

- *Worst-performance destroy*. Identifies and removes the configuration of the junction with the lowest throughput.

- *Greedy repair*. This operator selects configurations that are expected to maximise the throughput of the destroyed junctions.

- *Network-based repair*. This operator evaluates potential configurations by considering both the immediate throughput at the junction $`i`$ being repaired and the configuration’s impact on all downstream junctions $`V'_{(i)}`$. The assessment uses the throughput levels $`\bar{n}_{i,j}^{t}`$ before any configurations are destroyed, as a baseline for comparison. This strategy aims to achieve more globally optimal solutions by balancing local benefits with broader network impacts.

``` math
\begin{equation}
    \text{max} \sum_{j\in M_{(i)}}n_{i,j}^{t}+\sum_{i\in V'_{(i)}}\sum_{j\in M_{(i)}}(n_{i,j}^{t}-\bar{n}_{i,j}^{t})
\end{equation}
```

# Experimental Analysis

In this section, we present the results of the performed empirical analysis, that aimed at demonstrating the effectiveness of the proposed traffic signal optimisation approach.

## Network and Data

We utilise real-world historical traffic data from an urban area managed by the SCOOT system. This area is located within the Kirklees council in West Yorkshire, United Kingdom, and it includes a major corridor that connects the local town (Huddersfield) ring road to the M1 highway and extends to the southern regions of Kirklees. The modelled corridor is approximately 1.3 kilometres long, and is heavily used by both daily commuters and delivery vehicles travelling to Huddersfield town centre or navigating between the M62 and M1 highways. It features 6 junctions and 34 road links, with each junction involving 4 to 6 stages and supporting 10 to 17 traffic movements. A diagrammatic representation of the area is provided in Figure <a href="#fig:enter-label" data-reference-type="ref" data-reference="fig:enter-label">2</a>, where external connections –i.e. non-controllable junctions for our approach– are depicted as rectangles.

<figure id="fig:enter-label" data-latex-placement="b">
<embed src="figures/maps.png" style="width:3.4in" />
<figcaption>A schematic representation of the network considered in the empirical analysis. The ring road is connected to the western side of the corridor, while the eastern side is used to get to the M1 motorway.</figcaption>
</figure>

We use historical traffic data from January 2022, a period following the lifting of COVID-19 movement restrictions in the United Kingdom. To better assess the performance of the proposed approach, we focus on typical weekday/weekend traffic patterns, with no significant disruptions, special events, or SCOOT system malfunctions, to minimise the impact of anomalies on the evaluation. Based on these criteria, Wednesday, January 26th, and Saturday, January 30th, are chosen for detailed simulation. From these 2 days, six scenarios are generated, considering three different times of the day: the morning peak hour at 8.30 am, 12.30 pm, and the evening peak hour at 4.30 pm. The notation adopted for the scenarios is ’day-hour’. Besides these scenarios, we also consider the scenario of $`\mathrm{Concert}`$, which instead focuses on exceptional circumstances: a concert organised at the local John Smith Stadium on June 20, 2023. The peculiarity of this concert is that it attracted approximately 30,000 attendees, and it was held on a Tuesday early evening, hence leading to a clash between commuters and attendees. The time considered is 4:00 pm, which is before the start of the concert. This timing is challenging for the considered corridor because there is a clash between commuters leaving the town and spectators arriving at the concert, creating two opposed traffic demands.

All the traffic signal strategies are generated by our Rolling Horizon approach with Matlab 2019b on a computer with a 3.4 GHz CPU and 16 GB of RAM. Strategies are generated by our approach in approximately 3 CPU-time seconds, hence their generation is extremely fast, unlocking the potential to generate a large number of signal optimisation strategies to be assessed for a range of scenarios. We compare the traffic signal optimisation strategies obtained by RH with those implemented by the SCOOT system that was in operation when the data was collected. The strategy actually implemented by SCOOT over these scenarios was extracted from historical data, and it is used as a baseline. Both the newly generated strategies and the SCOOT strategies are assessed in simulation, leveraging the simulation environment introduced in (Bhatnagar et al. 2022), which allows using an AI-based framework to run accurate simulations of traffic in an urban area of interest. The signal strategies generated by the Rolling Horizon approach are adapted into traces compatible with the model used in (Bhatnagar et al. 2022). It should also be noted that while the approach proposed in this work assumes that all junctions’ cycles start and end exactly at the same time, this is usually not the case in the real world, and the simulation considers the actual conditions of the network at the considered time.

For each scenario we consider a fixed time window of 15 minutes; this provides a good tradeoff between the need to plan ahead traffic signal optimisations and the flexibility to respond to sudden traffic flow changes. The 15-minute interval has also been shown to allow the simulation system to provide accurate and realistic results (Bhatnagar et al. 2022).

The configurations provided to the Rolling Horizon (RH) approach are generated following a methodology similar in principle to the one presented in (El Kouaiti et al. 2024). For each junction, configurations are generated by considering those exploited by SCOOT in the region in historical data over the past two years, selecting the 5 or 6 (according to the number of stages for the junction) with maximum difference. For each junction, this set is also extended with synthetic configurations where the green time of one stage at a time is maximised, at the expense of all the others. To assess the performance of the traffic signal strategies, the following metrics are calculated:

- $`0 \leq \mathrm{counter}_\mathcal{C} \leq 1`$ is the average occupation, normalised with regard to the static capacity of the links from the west to the east corridor; a value close to one indicates a high level of congestion;

- $`\mathrm{counter}_\mathcal{C}`$ is the total amount of vehicles, expressed in passenger car units (PCUs) that have navigated through the corridor over the simulation;

- $`\mathrm{in}`$/$`\mathrm{middle}`$/$`\mathrm{out}`$ are the total amount of PCUs that have entered at the start of the corridor, from the western entry points, that crossed the middle of the corridor (between $`J3`$ and $`J4`$) and that left the corridor from the eastern exit points, respectively.

## Experimental Results

Table <a href="#tab:results" data-reference-type="ref" data-reference="tab:results">2</a> provides the aggregate results for all considered scenarios. Here, the first line of each scenario refers to the results generated by the Rolling Horizon approach leveraging on the available configurations for each junction. “$`\mathrm{rand}`$” refers to a baseline in which the configurations are randomly picked. The last row of each scenario provides the SCOOT results, denoted by $`\mathcal{H}`$ (which stands for historical data). For the Concert scenario, the SCOOT results are not available because the strategy implemented in the real world on that occasion was generated by leveraging an optimisation produced by an AI-based traffic control approach (Percassi et al. 2023) and then manually modified by traffic engineers, according to their knowledge. This is denoted as $`\mathcal{H}^+`$, and should be regarded as the best possible performance achievable by merging human experience and AI capabilities – it should, however, be noted that the generation of such a strategy required a significant amount of both human and CPU time, hence can not be easily repeated for routine or unforeseen circumstances.

<table id="tab:results">
<caption> Comparison, in terms of the considered metrics, among RH, baseline (<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">r</mi><mi mathvariant="normal">a</mi><mi mathvariant="normal">n</mi><mi mathvariant="normal">d</mi></mrow><annotation encoding="application/x-tex">\mathrm{rand}</annotation></semantics></math>) and historical data (<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="script">ℋ</mi><annotation encoding="application/x-tex">\mathcal{H}</annotation></semantics></math> and <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msup><mi mathvariant="script">ℋ</mi><mo>+</mo></msup><annotation encoding="application/x-tex">\mathcal{H}^+</annotation></semantics></math>) </caption>
<thead>
<tr>
<th style="text-align: center;">Scenario</th>
<th style="text-align: left;">Approach</th>
<th style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>μ</mi><mi mathvariant="script">𝒞</mi></msub><annotation encoding="application/x-tex">\mu_{\mathcal{C}}</annotation></semantics></math></th>
<th style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mrow><mi mathvariant="normal">c</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">u</mi><mi mathvariant="normal">n</mi><mi mathvariant="normal">t</mi><mi mathvariant="normal">e</mi><mi mathvariant="normal">r</mi></mrow><mi mathvariant="script">𝒞</mi></msub><annotation encoding="application/x-tex">\mathrm{counter}_\mathcal{C}</annotation></semantics></math></th>
<th style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">i</mi><mi mathvariant="normal">n</mi></mrow><annotation encoding="application/x-tex">\mathrm{in}</annotation></semantics></math></th>
<th style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">m</mi><mi mathvariant="normal">i</mi><mi mathvariant="normal">d</mi><mi mathvariant="normal">d</mi><mi mathvariant="normal">l</mi><mi mathvariant="normal">e</mi></mrow><annotation encoding="application/x-tex">\mathrm{middle}</annotation></semantics></math></th>
<th style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">o</mi><mi mathvariant="normal">u</mi><mi mathvariant="normal">t</mi></mrow><annotation encoding="application/x-tex">\mathrm{out}</annotation></semantics></math></th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="3" style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn mathvariant="normal">26</mn><mtext mathvariant="normal">-</mtext><mi mathvariant="normal">m</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">r</mi><mi mathvariant="normal">n</mi></mrow><annotation encoding="application/x-tex">\mathrm{26\text{-}morn}</annotation></semantics></math></td>
<td style="text-align: left;">RH</td>
<td style="text-align: center;"><strong>0.25</strong></td>
<td style="text-align: center;"><strong>936.9</strong></td>
<td style="text-align: center;"><strong>417.1</strong></td>
<td style="text-align: center;">195.0</td>
<td style="text-align: center;"><strong>187.6</strong></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">r</mi><mi mathvariant="normal">a</mi><mi mathvariant="normal">n</mi><mi mathvariant="normal">d</mi></mrow><annotation encoding="application/x-tex">\mathrm{rand}</annotation></semantics></math></td>
<td style="text-align: center;">0.33</td>
<td style="text-align: center;">735.4</td>
<td style="text-align: center;"><strong>417.1</strong></td>
<td style="text-align: center;">154.5</td>
<td style="text-align: center;">147.8</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="script">ℋ</mi><annotation encoding="application/x-tex">\mathcal{H}</annotation></semantics></math></td>
<td style="text-align: center;">0.28</td>
<td style="text-align: center;">887.4</td>
<td style="text-align: center;"><strong>417.1</strong></td>
<td style="text-align: center;"><strong>221.0</strong></td>
<td style="text-align: center;">181.7</td>
</tr>
<tr>
<td rowspan="3" style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn mathvariant="normal">26</mn><mtext mathvariant="normal">-</mtext><mi mathvariant="normal">n</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">n</mi></mrow><annotation encoding="application/x-tex">\mathrm{26\text{-}noon}</annotation></semantics></math></td>
<td style="text-align: left;">RH</td>
<td style="text-align: center;">0.36</td>
<td style="text-align: center;">1009.0</td>
<td style="text-align: center;"><strong>551.5</strong></td>
<td style="text-align: center;">196.2</td>
<td style="text-align: center;">213.1</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">r</mi><mi mathvariant="normal">a</mi><mi mathvariant="normal">n</mi><mi mathvariant="normal">d</mi></mrow><annotation encoding="application/x-tex">\mathrm{rand}</annotation></semantics></math></td>
<td style="text-align: center;">0.37</td>
<td style="text-align: center;">776.5</td>
<td style="text-align: center;">489.8</td>
<td style="text-align: center;">148.4</td>
<td style="text-align: center;">171.5</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="script">ℋ</mi><annotation encoding="application/x-tex">\mathcal{H}</annotation></semantics></math></td>
<td style="text-align: center;"><strong>0.35</strong></td>
<td style="text-align: center;"><strong>1138.3</strong></td>
<td style="text-align: center;"><strong>551.5</strong></td>
<td style="text-align: center;"><strong>270.9</strong></td>
<td style="text-align: center;"><strong>227.3</strong></td>
</tr>
<tr>
<td rowspan="3" style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn mathvariant="normal">26</mn><mtext mathvariant="normal">-</mtext><mi mathvariant="normal">e</mi><mi mathvariant="normal">v</mi><mi mathvariant="normal">e</mi></mrow><annotation encoding="application/x-tex">\mathrm{26\text{-}eve}</annotation></semantics></math></td>
<td style="text-align: left;">RH</td>
<td style="text-align: center;"><strong>0.38</strong></td>
<td style="text-align: center;">1006.3</td>
<td style="text-align: center;">595.1</td>
<td style="text-align: center;">196.2</td>
<td style="text-align: center;">223.8</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">r</mi><mi mathvariant="normal">a</mi><mi mathvariant="normal">n</mi><mi mathvariant="normal">d</mi></mrow><annotation encoding="application/x-tex">\mathrm{rand}</annotation></semantics></math></td>
<td style="text-align: center;">0.41</td>
<td style="text-align: center;">805.8</td>
<td style="text-align: center;">570.2</td>
<td style="text-align: center;">150.9</td>
<td style="text-align: center;">187.0</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="script">ℋ</mi><annotation encoding="application/x-tex">\mathcal{H}</annotation></semantics></math></td>
<td style="text-align: center;">0.4</td>
<td style="text-align: center;"><strong>1317.9</strong></td>
<td style="text-align: center;"><strong>614.7</strong></td>
<td style="text-align: center;"><strong>309.1</strong></td>
<td style="text-align: center;"><strong>271.9</strong></td>
</tr>
<tr>
<td rowspan="3" style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn mathvariant="normal">30</mn><mtext mathvariant="normal">-</mtext><mi mathvariant="normal">m</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">r</mi><mi mathvariant="normal">n</mi></mrow><annotation encoding="application/x-tex">\mathrm{30\text{-}morn}</annotation></semantics></math></td>
<td style="text-align: left;">RH</td>
<td style="text-align: center;"><strong>0.02</strong></td>
<td style="text-align: center;"><strong>468.6</strong></td>
<td style="text-align: center;"><strong>173.8</strong></td>
<td style="text-align: center;"><strong>105.0</strong></td>
<td style="text-align: center;"><strong>96.5</strong></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">r</mi><mi mathvariant="normal">a</mi><mi mathvariant="normal">n</mi><mi mathvariant="normal">d</mi></mrow><annotation encoding="application/x-tex">\mathrm{rand}</annotation></semantics></math></td>
<td style="text-align: center;">0.04</td>
<td style="text-align: center;">434.8</td>
<td style="text-align: center;"><strong>173.8</strong></td>
<td style="text-align: center;">97.8</td>
<td style="text-align: center;">89.9</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="script">ℋ</mi><annotation encoding="application/x-tex">\mathcal{H}</annotation></semantics></math></td>
<td style="text-align: center;">0.07</td>
<td style="text-align: center;">417.8</td>
<td style="text-align: center;"><strong>173.8</strong></td>
<td style="text-align: center;">102.6</td>
<td style="text-align: center;">83.2</td>
</tr>
<tr>
<td rowspan="3" style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn mathvariant="normal">30</mn><mtext mathvariant="normal">-</mtext><mi mathvariant="normal">n</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">n</mi></mrow><annotation encoding="application/x-tex">\mathrm{30\text{-}noon}</annotation></semantics></math></td>
<td style="text-align: left;">RH</td>
<td style="text-align: center;"><strong>0.37</strong></td>
<td style="text-align: center;"><strong>1012.7</strong></td>
<td style="text-align: center;">549.2</td>
<td style="text-align: center;"><strong>196.2</strong></td>
<td style="text-align: center;"><strong>212.3</strong></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">r</mi><mi mathvariant="normal">a</mi><mi mathvariant="normal">n</mi><mi mathvariant="normal">d</mi></mrow><annotation encoding="application/x-tex">\mathrm{rand}</annotation></semantics></math></td>
<td style="text-align: center;">0.43</td>
<td style="text-align: center;">828.2</td>
<td style="text-align: center;">537.0</td>
<td style="text-align: center;">167.3</td>
<td style="text-align: center;">182.4</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="script">ℋ</mi><annotation encoding="application/x-tex">\mathcal{H}</annotation></semantics></math></td>
<td style="text-align: center;">0.73</td>
<td style="text-align: center;">612.9</td>
<td style="text-align: center;"><strong>558.9</strong></td>
<td style="text-align: center;">146.1</td>
<td style="text-align: center;">74.9</td>
</tr>
<tr>
<td rowspan="3" style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn mathvariant="normal">30</mn><mtext mathvariant="normal">-</mtext><mi mathvariant="normal">e</mi><mi mathvariant="normal">v</mi><mi mathvariant="normal">e</mi></mrow><annotation encoding="application/x-tex">\mathrm{30\text{-}eve}</annotation></semantics></math></td>
<td style="text-align: left;">RH</td>
<td style="text-align: center;"><strong>0.18</strong></td>
<td style="text-align: center;"><strong>912.8</strong></td>
<td style="text-align: center;"><strong>353.4</strong></td>
<td style="text-align: center;"><strong>191.9</strong></td>
<td style="text-align: center;"><strong>191.8</strong></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">r</mi><mi mathvariant="normal">a</mi><mi mathvariant="normal">n</mi><mi mathvariant="normal">d</mi></mrow><annotation encoding="application/x-tex">\mathrm{rand}</annotation></semantics></math></td>
<td style="text-align: center;">0.25</td>
<td style="text-align: center;">759.3</td>
<td style="text-align: center;"><strong>353.4</strong></td>
<td style="text-align: center;">155.7</td>
<td style="text-align: center;">157.1</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="script">ℋ</mi><annotation encoding="application/x-tex">\mathcal{H}</annotation></semantics></math></td>
<td style="text-align: center;">0.48</td>
<td style="text-align: center;">606.3</td>
<td style="text-align: center;"><strong>353.4</strong></td>
<td style="text-align: center;">166.6</td>
<td style="text-align: center;">89.8</td>
</tr>
<tr>
<td rowspan="3" style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">C</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">n</mi><mi mathvariant="normal">c</mi><mi mathvariant="normal">e</mi><mi mathvariant="normal">r</mi><mi mathvariant="normal">t</mi></mrow><annotation encoding="application/x-tex">\mathrm{Concert}</annotation></semantics></math></td>
<td style="text-align: left;">RH</td>
<td style="text-align: center;">0.5</td>
<td style="text-align: center;">1242.9</td>
<td style="text-align: center;"><strong>612.8</strong></td>
<td style="text-align: center;">189.3</td>
<td style="text-align: center;">368.6</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">r</mi><mi mathvariant="normal">a</mi><mi mathvariant="normal">n</mi><mi mathvariant="normal">d</mi></mrow><annotation encoding="application/x-tex">\mathrm{rand}</annotation></semantics></math></td>
<td style="text-align: center;">0.51</td>
<td style="text-align: center;">981.8</td>
<td style="text-align: center;"><strong>612.8</strong></td>
<td style="text-align: center;">150.7</td>
<td style="text-align: center;">308.5</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msup><mi mathvariant="script">ℋ</mi><mo>+</mo></msup><annotation encoding="application/x-tex">\mathcal{H}^+</annotation></semantics></math></td>
<td style="text-align: center;"><strong>0.45</strong></td>
<td style="text-align: center;"><strong>1628.2</strong></td>
<td style="text-align: center;"><strong>612.8</strong></td>
<td style="text-align: center;"><strong>308.7</strong></td>
<td style="text-align: center;"><strong>409.7</strong></td>
</tr>
</tbody>
</table>

<span id="tab:results" data-label="tab:results"></span>

Observing the results shown in the table, it is evident that the Rolling Horizon (RH) method can effectively optimise traffic signals in the considered corridor. The main advantage of the RH method is its ability to optimally adjust the traffic signal configurations to reduce the average occupancy ($`\mu_c`$) in several key scenarios and to increase the total throughput ($`\mathrm{counter}_{\mathcal{C}}`$), while quickly generating strategies. First, it is easy to notice that the random baseline is always the worst among the considered approaches and that RH is consistently and significantly improving the performance of the network with regards to such a baseline. This is an indication of the capabilities of the proposed approach, and confirmation that in order to optimise traffic there is the need for intelligent approaches. Second, results in the table indicate that RH performs better during high-traffic hours such as midday and evening on the 30th, where it significantly reduces congestion and increases throughput even when compared to SCOOT. For example, at noon on the 30th, the average occupancy of RH is 0.37, while the average occupancy of SCOOT is 0.73, which indicates that congestion is drastically reduced. In addition, RH throughput reached 1012.7 PCUs, far greater than the 612.9 PCUs managed by SCOOT, indicating the effectiveness of RH in controlling a whole corridor under challenging circumstances. Figure <a href="#fig:hybridBehave" data-reference-type="ref" data-reference="fig:hybridBehave">3</a> shows the evolution of the values of $`\mathrm{counter}_{\mathcal{C}}`$ over time for the compared techniques on $`\mathrm{30\text{-}noon}`$ and $`\mathrm{26\text{-}noon}`$. It is easy to notice that RH delivers consistent and solid performance, and $`\mathrm{rand}`$ is instead showing very poor management capabilities. In situations with minimal traffic and low congestion, the performance of the RH approach is comparable to that of the operational SCOOT system. Finally, in the $`\mathrm{Concert}`$ scenario, the $`\mathcal{H}^+`$ technique, which represents the best possible achievable by merging human expertise and specialised AI-based traffic control strategy, outperformed both RH and the random baseline ($`\mathrm{rand}`$) significantly. This indicates the potential of specialised, scenario-focused algorithms in managing traffic effectively during atypical conditions or large events.

Overall, the results of the empirical analysis highlight that: (i) RH is capable of effectively managing traffic dynamics through optimised configuration selections, as confirmed by the improvements over the $`\mathrm{rand}`$ baseline; (ii) RH delivers the best performance in the presence of heavy traffic conditions, making it suitable to address peak times and planned or unplanned events, and (iii) RH is capable of generating solutions in approximately 3 CPU-time seconds. This efficiency makes it particularly attractive for real-time traffic management where rapid response is crucial, or for exploring a range of different strategies. It is also worth noting that the quality of the strategies generated by RH strongly depends on the set of available configurations. Given the observed results, it is likely that contextually appropriate configuration settings could further boost performance. These configurations should be carefully adapted to the variations of traffic scenarios to realise the full potential of the introduced approach.

<figure id="fig:hybridBehave" data-latex-placement="b">

<figcaption><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mrow><mi mathvariant="normal">c</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">u</mi><mi mathvariant="normal">n</mi><mi mathvariant="normal">t</mi><mi mathvariant="normal">e</mi><mi mathvariant="normal">r</mi></mrow><mi mathvariant="script">𝒞</mi></msub><annotation encoding="application/x-tex">\mathrm{counter}_\mathcal{C}</annotation></semantics></math> over time for <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn mathvariant="normal">26</mn><mtext mathvariant="normal">-</mtext><mrow><mi mathvariant="normal">n</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">n</mi></mrow></mrow><annotation encoding="application/x-tex">\mathrm{26}\text{-}\mathrm{noon}</annotation></semantics></math> and <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn mathvariant="normal">30</mn><mtext mathvariant="normal">-</mtext><mrow><mi mathvariant="normal">n</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">n</mi></mrow></mrow><annotation encoding="application/x-tex">\mathrm{30}\text{-}\mathrm{noon}</annotation></semantics></math> across the considered approaches. <span id="fig:hybridBehave" data-label="fig:hybridBehave"></span></figcaption>
</figure>

# Conclusion

We presented an efficient traffic signal optimisation approach tailored to address traffic control challenges posed by specific constraints of the UTC architecture on which it will be deployed. By introducing a mathematical model and employing a Rolling Horizon approach, our solution aims to maximise the total throughput of a corridor, to reduce congestion and journey times. To enhance solution efficiency, the RH method is combined with the ALNS algorithm, integrating tailored repair and destroy operators. The proposed approach has been tested in simulation using historical real-world data from a major corridor located in the UK. The key findings highlight the effectiveness of the proposed methodology in managing traffic dynamics through optimised configurations, particularly under heavy traffic conditions. Additionally, the approach demonstrates notable computational efficiency, making it advantageous for rapid response scenarios and the exploration of a wide portfolio of diverse strategies.

Future work will refine traffic signal configurations to enhance RH strategies and enable dynamic adjustments based on real-time traffic conditions. Additionally, the scalability of the method to other traffic controllers and its applicability in different regions will be explored.

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-adacher2020performance" class="csl-entry">

Adacher, Ludovica, and Marco Tiriolo. 2020. “Performance Analysis of Decentralized Vs Centralized Control for the Traffic Signal Synchronization Problem.” *Journal of Advanced Transportation* 2020: 1–19.

</div>

<div id="ref-bhatnagar2022leveraging" class="csl-entry">

Bhatnagar, Saumya, Rongge Guo, Keith McCabe, Thomas L. McCluskey, Enrico Scala, and Mauro Vallati. 2022. “<span class="nocase">Leveraging Artificial Intelligence for Simulating Traffic Signal Strategies</span>.” *Proc. Of ITSC*, 607–12.

</div>

<div id="ref-cantarella2015network" class="csl-entry">

Cantarella, Giulio E, Stefano De Luca, Roberta Di Pace, and Silvio Memoli. 2015. “<span class="nocase">Network Signal Setting Design: meta-heuristic optimisation methods</span>.” *Transportation Research Part C: Emerging Technologies*, 24–45.

</div>

<div id="ref-chow2020centralised" class="csl-entry">

Chow, Andy HF, Rui Sha, and Shuai Li. 2020. “Centralised and Decentralised Signal Timing Optimisation Approaches for Network Traffic Control.” *TRC: Emerging Technologies* 113: 108–23.

</div>

<div id="ref-el2024pddl+" class="csl-entry">

El Kouaiti, Anas, Francesco Percassi, Alessandro Saetti, Thomas Leo McCluskey, and Mauro Vallati. 2024. “<span class="nocase">PDDL+ Models for Deployable yet Effective Traffic Signal Optimisation</span>.” *Proc. Of ICAPS*.

</div>

<div id="ref-emami2021network" class="csl-entry">

Emami, Azadeh, Majid Sarvi, and Saeed Asadi Bagloee. 2021. “Network-Wide Traffic State Estimation and Rolling Horizon-Based Signal Control Optimization in a Connected Vehicle Environment.” *IEEE Transactions on ITS* 23 (6): 5840–58.

</div>

<div id="ref-ISLAM2020102830" class="csl-entry">

Islam, S. M. A. Bin Al, Ali Hajbabaie, and H. M. Abdul Aziz. 2020. “A Real-Time Network-Level Traffic Signal Control Methodology with Partial Connected Vehicle Information.” *Transportation Research Part C: Emerging Technologies* 121: 102830.

</div>

<div id="ref-li2020connected" class="csl-entry">

Li, Wan, and Xuegang Ban. 2020. “Connected Vehicle-Based Traffic Signal Coordination.” *Engineering* 6 (12): 1463–72.

</div>

<div id="ref-10241690" class="csl-entry">

Percassi, Francesco, Saumya Bhatnagar, Rongge Guo, Keith Mccabe, Thomas L. Mccluskey, and Mauro Vallati. 2023. “<span class="nocase">An Efficient Heuristic for AI-based Urban Traffic Control</span>.” *Proc. Of MT-ITS*, 1–6. <https://doi.org/10.1109/MT-ITS56129.2023.10241690>.

</div>

<div id="ref-qadri2020state" class="csl-entry">

Qadri, Syed Shah Sultan Mohiuddin, Mahmut Ali Gökçe, and Erdinç Öner. 2020. “<span class="nocase">State-of-art review of traffic signal control methods: challenges and opportunities</span>.” *European Transport Research Review* 12: 1–23.

</div>

<div id="ref-robertson1991optimizing" class="csl-entry">

Robertson, Dennis I, and R David Bretherton. 1991. “<span class="nocase">Optimizing networks of traffic signals in real time-the SCOOT method</span>.” *IEEE Transactions on Vehicular Technology* 40 (1): 11–15.

</div>

<div id="ref-sarvi2008using" class="csl-entry">

Sarvi, Majid, and Masao Kuwahara. 2008. “<span class="nocase">Using ITS to improve the capacity of freeway merging sections by transferring freight vehicles</span>.” *IEEE Transactions on ITS* 9 (4): 580–88.

</div>

<div id="ref-yao2023rolling" class="csl-entry">

Yao, Yifan, Yang Zhou, Jingxin Xia, Xin Wang, Xiaotian Li, and Bin Ran. 2023. “Rolling-Horizon–Based Strategy of Fully Cooperative Traffic under Signalized Intersections.” *Computer-Aided Civil and Infrastructure Engineering* 38 (4): 454–69.

</div>

<div id="ref-zhou2024alns" class="csl-entry">

Zhou, Jibiao, Minjie Zhang, and Hongliang Ding. 2024. “An ALNS-Based Approach for the Traffic-Police-Routine-Patrol-Vehicle Assignment Problem in Resource Allocation Analysis of Traffic Crashes.” *Traffic Injury Prevention*, 1–10.

</div>

</div>

[^1]: Rongge Guo, Francesco Percassi and Mauro Vallati are with the University of Huddersfield, Huddersfield, United Kingdom. Rongge Guo, Francesco Percassi and Mauro Vallati were supported by a UKRI Future Leaders Fellowship \[grant number MR/T041196/1\]. `r.guo@hud.ac.uk`
