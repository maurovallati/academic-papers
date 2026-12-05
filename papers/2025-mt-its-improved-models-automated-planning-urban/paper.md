---
title: "Improved Models for Automated Planning-Based Urban Traffic Control"
authors: ["Sandra Castellanos-Paez", "Francesco Percassi", "Mauro Vallati"]
venue: "9th International Conference on Models and Technologies for Intelligent Transportation Systems, MT-ITS 2025, Luxembourg, September 8-10, 2025"
year: 2025
type: "conference"
doi: "10.1109/MT-ITS68460.2025.11223537"
url: "https://doi.org/10.1109/MT-ITS68460.2025.11223537"
pages: "1-6"
publisher: "IEEE"
keywords: ["Urban Traffic Control", "Traffic Signal Optimisation", "Artificial Intelligence"]
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:conf/mtits/Castellanos-Paez25"
abstract: "The increasing urbanisation and traffic congestion have driven interest in AI-based traffic signal optimisation, particularly through automated planning techniques that offer transparency and explainability. Existing automated planning models range from highly flexible, that assume minimal infrastructure constraints, to fully deployable ones that can accommodate constraints of existing legacy systems. In this work, we introduce , a novel knowledge model for planning-based traffic signal optimisation that bridges the gap between the two classes of models by enforcing practical constraints, such as cycle length limitations and consistency between consecutive cycles, while maintaining the benefits of flexible approaches. Empirical evaluation using real-world data from West Yorkshire, UK, shows that model allows to deliver comparable performance to fully flexible models while enhancing deployability, contributing to more practical and effective AI-driven traffic control solutions."
---

> **Author accepted manuscript.** Sandra Castellanos-Paez, Francesco Percassi, Mauro Vallati. Improved Models for Automated Planning-Based Urban Traffic Control. 9th International Conference on Models and Technologies for Intelligent Transportation Systems, MT-ITS 2025, Luxembourg, September 8-10, 2025, 2025.
> Published version: https://doi.org/10.1109/MT-ITS68460.2025.11223537

# Improved Models for Automated Planning-Based Urban Traffic Control

Sandra Castellanos-Paez, Francesco Percassi, Mauro Vallati

## Abstract

The increasing urbanisation and traffic congestion have driven interest in AI-based traffic signal optimisation, particularly through automated planning techniques that offer transparency and explainability. Existing automated planning models range from highly flexible, that assume minimal infrastructure constraints, to fully deployable ones that can accommodate constraints of existing legacy systems. In this work, we introduce , a novel knowledge model for planning-based traffic signal optimisation that bridges the gap between the two classes of models by enforcing practical constraints, such as cycle length limitations and consistency between consecutive cycles, while maintaining the benefits of flexible approaches. Empirical evaluation using real-world data from West Yorkshire, UK, shows that model allows to deliver comparable performance to fully flexible models while enhancing deployability, contributing to more practical and effective AI-driven traffic control solutions.

**Keywords:** Urban Traffic Control, Traffic Signal Optimisation, Artificial Intelligence.

# Introduction

There is a growing interest in the use of AI techniques for urban traffic control (Herath and Mittal 2022), also driven by the increasing population and by the urbanisation trend. This is particularly the case for traffic signal optimisation, where the use of model-based AI, and automated planning in particular, supports a goal-driven definition of the objectives to be achieved, and the explainability and transparency of the reasoning processes (Vallati and Chrpa 2023; Smith 2020). Automated planning approaches leverage on validated and verified knowledge models to encode movements of traffic and the expected impact of traffic signal modifications. The problem of traffic signal optimisation has been successfully tackled using the <span class="smallcaps">PDDL+</span> planning formalism (Vallati et al. 2016; McCluskey and Vallati 2017; El Kouaiti et al. 2024), that also provides an ideal ground to simulate expected traffic behaviours and to perform what-if analysis to assess and compare different potential scenarios (Bhatnagar, Guo, et al. 2022; Percassi and Vallati 2024). This line of research leads to approaches that are capable of efficiently generating good quality signal plans with significant benefits in terms of congestion and emissions reduction, as demonstrated both in simulation and real-world deployments.

Existing models for automated-planning based traffic signal control can be roughly divided into two classes, sitting at the opposite ends of the flexibility spectrum. On one side, the models proposed in the line of works of (McCluskey and Vallati 2017; Percassi et al. 2023) consider a traffic control infrastructure that allows extreme freedom to the signal controller, with limited constraints in terms of, for instance, length of cycles and consistency between subsequent cycles on a given junction. On the other end of the spectrum sit recently introduced approaches that guarantee the deployability of AI-based traffic signal control techniques also on legacy infrastructure, by forcing the AI approach to select the best configurations of traffic signals for the controlled junctions from a given pre-defined set (El Kouaiti et al. 2024). Of course, both classes have interesting properties and benefits; the extreme flexibility allows to shed some light into the potential gains to be achieved with investments in brand new infrastructure, while the deployable approaches ensure the immediate usability of tools to maximise short-term impact.

In this work, we are interested in exploring the middle ground between the two classes described above, with the aim of bridging the gap between the classes and fostering the investigation of the trade-off between flexibility and deployability of models. In particular, we build on top of the work by Percassi et al. (Percassi et al. 2023) to introduce an improved version of the existing knowledge model, dubbed $`\textsc{Trade}`$, that allows to enforce constraints in terms of the length of the cycle and of the maximum differences between two consecutive cycles of the same junction. The empirical analysis, performed using real-world data from a corridor in the West Yorkshire region of the United Kingdom, confirms that the $`\textsc{Trade}`$ allows to deliver traffic signal strategies that have performance comparable to those of the existing approach presented in (Percassi et al. 2023), while supporting additional constraints – making it more suitable to deployment.

The remainder of this paper is organised as follows. First, we provide the necessary background. Then, in Section III, we describe the introduced knowledge model for traffic signal optimisation by means of automated planning. Section IV presents the results of the empirical analysis and, finally, Section V gives the conclusions.

# Background

This section introduces the necessary background on automated planning, and describes the urban region under consideration.

## Automated Planning

Automated planning addresses the problem of finding a plan, i.e., a sequence of actions, that transforms the environment from an initial state to a desired goal state following a formal state-transition model that governs how the system evolves as a result of the agent’s actions (Ghallab et al. 2004).

The planning research community has developed several languages to describe different classes of planning problems. One of the most prominent is <span class="smallcaps">PDDL+</span>(Fox and Long 2006), which encompasses a wide range of expressive constructs, enabling the modelling of discrete and continuous changes.

A key feature of <span class="smallcaps">PDDL+</span> is its ability to model, separately, the changes induced by an agent’s actions and the exogenous changes that occur due to environmental conditions or the passage of time. This separation provides a clear distinction between agent-driven changes and environmental dynamics, making the resulting knowledge model useful not only for planning but also for simulation purposes. Further, the knowledge model itself can be verified and independently validated (Vallati and Chrpa 2023; Scala et al. 2022), hence supporting trustworthiness and transparency of the AI process.

A <span class="smallcaps">PDDL+</span> planning problem is formally defined as a tuple: $`\Pi =\ensuremath{\langle \ensuremath{\mathcal{F}},\ensuremath{\mathcal{X}},\ensuremath{\mathcal{I}},\ensuremath{\mathcal{G}},\ensuremath{\mathcal{A}},\ensuremath{\mathcal{E}} \rangle}`$ where:

- $`\ensuremath{\mathcal{F}}`$ and $`\ensuremath{\mathcal{X}}`$ are sets of Boolean and numeric variables, respectively. The domain of a Boolean variable is $`\ensuremath{\{\top,\bot\}}`$, representing true and false, while the domain of a numeric variable is the set of rational numbers.

- $`\ensuremath{\mathcal{I}}`$ is an assignment over all $`\ensuremath{\mathcal{F}}`$ and $`\ensuremath{\mathcal{X}}`$ variables, describing the initial state of the world.

- $`\ensuremath{\mathcal{G}}`$ is a propositional formula over $`\ensuremath{\mathcal{F}}`$ and $`\ensuremath{\mathcal{X}}`$ that defines the goal condition.

- $`\ensuremath{\mathcal{A}}`$ is a set of actions; each action $`a \in \ensuremath{\mathcal{A}}`$ is a pair $`a = \ensuremath{\langle \textit{pre}(a),\textit{eff}(a) \rangle}`$, where: $`\textit{pre}(a)`$ is the precondition, a propositional formula that must hold for the action to be executed; $`\textit{eff}(a)`$ is the effect, specifying how the world changes when $`a`$ is executed.

- $`\ensuremath{\mathcal{E}}`$ is a set of constructs that share the structure of actions but are used to define environmental dynamics, i.e., how the environment evolves either over time or instantaneously.

The key distinction between $`\ensuremath{\mathcal{A}}`$ and $`\ensuremath{\mathcal{E}}`$ is that the former prescribes changes resulting from the agent’s choices, whereas the latter governs changes occurring outside the agent’s control. A detailed discussion of <span class="smallcaps">PDDL+</span> actions and environment constructs is beyond the scope of this work; for further details, readers may refer to (Fox and Long 2006). A solution to a <span class="smallcaps">PDDL+</span> problem $`\Pi`$ is a sequence of timestamped actions whose execution transforms $`I`$ into a state that satisfies $`G`$, while accounting for both the changes induced by the actions and the changes prescribed by $`\ensuremath{\mathcal{E}}`$.

Traditionally, planning problems are solved using informed state-space searches. As complete assignments over $`\mathcal{F}`$ and $`\mathcal{X}`$ define all the possible states, this representation can be exploited to generate and explore a portion of the state space. The two main components of state-space search are the *search technique*, i.e., the strategy used to explore the reachable states, and a *heuristic*, a function that assigns each state an estimate of its distance from the goal, which can be used as a compass to navigate the state space efficiently and reach the goal.

## Considered Region and Infrastructure

<figure id="fig:region" data-latex-placement="t">
![](figures/maps.png)
<figcaption>A simplified overview of the modelled urban region, in terms of junctions, links, and boundaries (rectangles). For the sake of readability, the map is not correctly scaled.</figcaption>
</figure>

We focus on an urban region currently controlled via SCOOT system. The modelled region is situated in West Yorkshire, United Kingdom, specifically within the Kirklees council. It consists of a major corridor that links the Huddersfield ring road with the M1 highway and the southern part of the Kirklees council. It is heavily used by commuters and by delivery vans to get to the centre of Huddersfield town or to move between the M62 and the M1 highways. The corridor is approximately 1.3 kilometres long and consists of 6 junctions and 34 road links. Each junction has between 4 and 6 stages, and between 10 and 17 valid traffic movements. A simplified schema of the considered urban region is shown in Figure <a href="#fig:region" data-reference-type="ref" data-reference="fig:region">1</a>, in terms of links, junctions, and connections with the outside region.

SCOOT (Taale et al. 1998) is a demand-driven, traffic-responsive control aimed at handling cycle-to-cycle changes in demand. In response to changes in traffic flows, SCOOT would gradually adapt and adjust the traffic signal timings of a set of managed neighbouring junctions. SCOOT is dependent on its own local data sensors, usually inductive loops embedded in the road surface. Such loops can cover one or more lanes and are usually calibrated accordingly. SCOOT stores the data coming from its sensors, and its internal behaviour, into a dedicated database called ASTRID (Hounsell and McDonald 1990).

# An Improved Model for Traffic Signal Optimisation

In a nutshell, traffic signal optimisation (TSO) is the problem of optimising the duration of green lights for a network of interconnected junctions. The overall goal can be general, such as minimising average traffic delay for the region, or specific, such as alleviating extreme congestion for a specific subset of links of a region due, for instance, to major city events. The problem is subject to a number of constraints, including restrictions on the minimum and maximum green light duration, as well as minimum and maximum length of overall cycles for each junction.

In the envisaged use of planning-based traffic signal optimisation approaches, the planning approach is triggered and takes control of the area when some issues are identified in the controlled network. As soon as the issues are dealt with, the control is handed back to the existing traffic control infrastructure (SCOOT, in the region we are focusing on in this paper) for routine management. In practical implementations of automatically generated strategies, traffic authorities express the requirement that all the cycles of neighbouring junctions in a controlled area have the same length, since that allows to maintain the synchronisation between junctions to avoid disrupting the signal offsets (green wave) along a corridor of connected links. This also comes from the fact that the <span class="smallcaps">PDDL+</span> models leverage on the well-known ”Simplified Model” of traffic (Lin et al. 2012) – hence can not reliably represent and preserve green waves.

<div class="listing">

```PDDL
(:action tradeTime
 :parameters (?p1 ?p2 - stage ?j - junction ?g - granularity)
 :precondition (and
   (controllable ?j) (junctioninter ?j)
   (contains ?j ?p1) (contains ?j ?p2)
   (not (= ?p1 ?p2))
   (< (swapcounter ?j) (swaplimit))
   (> (stagenumber ?p1) (currentstage ?j))
   (> (stagenumber ?p2) (currentstage ?j))
   (> (defaultgreentime ?p1) (tradegranularity ?g)))
 :effect (and 
   (decrease (defaultgreentime ?p1) 
        (tradegranularity ?g))
   (increase (defaultgreentime ?p2) 
        (tradegranularity ?g))
   (increase (swapcounter ?j) 1))) 
```

</div>

## A Short History of <span class="smallcaps">PDDL+</span> Traffic Signal Optimisation Models

Previous planning knowledge models have explored different aspects of the TSO problem. McCluskey and Vallati (McCluskey and Vallati 2017) used an action (*switchStage*) to interrupt the current stage and switch to the next one, once a preset minimum duration for the stage was reached. While the model provided useful insights into the potential of the approach, it fails to effectively enforce constraints on the minimum and maximum cycle lengths, as required by traffic authorities. The subsequent <span class="smallcaps">ExRe</span> model (Percassi et al. 2023) introduced a version where cycles’ length constraints were modelled, and the planning system could operate by two actions (*extendStage* and *reduceStage*). Intuitively, these actions allow to increase or decrease the duration of a running stage of a junction given a granularity. However, this model did not address the restriction requiring all cycles to have the same duration, resulting in traffic signal plans that cannot be easily deployed in the real world. In fact, the model did not allow to enforce a fixed duration for a cycle, but only to specify minimum and maximum cycles’ length.

On the other hand of the flexibility spectrum, El Kouaiti et al. (El Kouaiti et al. 2024) have introduced three planning models, namely <span class="smallcaps">CbC</span>, <span class="smallcaps">FIRE</span>, and <span class="smallcaps">VARE</span>, that rely on the notion of cycle configurations. A cycle configuration refers to the specific assignment of duration to the stages within a traffic signal cycle at a junction. It defines how long each stage of the cycle will last. For example, if a junction has a cycle with three stages, a cycle configuration specifies the duration of each stage, such as 15 seconds for the first stage, 30 seconds for the second stage, and 45 seconds for the third stage. Then, the proposed models differ in how they handle cycle configurations. The <span class="smallcaps">CbC</span> model maximises the flexibility by allowing the configuration of a junction to be selected in every cycle transition. The <span class="smallcaps">FIRE</span> model enforces the retaining of the selected configuration for a minimum of a set number of cycles. Finally, the <span class="smallcaps">VARE</span> model allows decisions on how many times a selected configuration has to be repeated for a specific junction. Notice that the proposed models require additional work for the distillation of the set of cycle configurations and the duration of individual stages remain fixed once they have been set. With these models, the TSO problem is about selecting, for each junction, from the available pool of configurations, the configuration(s) to be used to achieve the stated goals as soon as possible.

This class of models maximises deployability at expenses of flexibility: the inability to dynamically modify stages may result in the suboptimal utilisation of green time for junctions, diminishing the overall performance of the network. Further, the configurations become a key parameter of the system, and their generation is still an open problem (El Kouaiti et al. 2024).

## The $`\textsc{Trade}`$ Formalisation

We are now in the best position to present the $`\textsc{Trade}`$ model for the <span class="smallcaps">TSO</span> problem. This enhanced model focuses on dynamically adjusting, during a cycle, the duration of stages by redistributing green time allocation within the cycle. This is achieved leveraging on the notion of "trading" green time between two stages. This trading notion also ensures that the total cycle length remains fixed to prevent disruptions to signal offsets, while imposing a constraint $`B`$ on the maximum number of time trades between stages at each cycle’s junction.

<div class="table*">

<table>
<tbody>
<tr>
<td rowspan="2" style="text-align: left;">Model</td>
<td colspan="6" style="text-align: center;">Scenario</td>
<td rowspan="2" style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="normal">Σ</mi><annotation encoding="application/x-tex">\Sigma</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="italic">26-𝑚𝑜𝑟𝑛</mtext><annotation encoding="application/x-tex">\textit{26-morn}</annotation></semantics></math></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="italic">26-𝑛𝑜𝑜𝑛</mtext><annotation encoding="application/x-tex">\textit{26-noon}</annotation></semantics></math></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="italic">26-𝑒𝑣𝑒</mtext><annotation encoding="application/x-tex">\textit{26-eve}</annotation></semantics></math></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="italic">30-𝑚𝑜𝑟𝑛</mtext><annotation encoding="application/x-tex">\textit{30-morn}</annotation></semantics></math></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="italic">30-𝑛𝑜𝑜𝑛</mtext><annotation encoding="application/x-tex">\textit{30-noon}</annotation></semantics></math></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="italic">30-𝑒𝑣𝑒</mtext><annotation encoding="application/x-tex">\textit{30-eve}</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}1,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;"><strong>4.93</strong></td>
<td style="text-align: center;"><strong>4.8</strong></td>
<td style="text-align: center;">4.6</td>
<td style="text-align: center;"><strong>4.8</strong></td>
<td style="text-align: center;"><strong>4.96</strong></td>
<td style="text-align: center;">4.8</td>
<td style="text-align: center;"><strong>28.91</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}1)$</span></td>
<td style="text-align: center;">4.87</td>
<td style="text-align: center;">4.77</td>
<td style="text-align: center;">4.57</td>
<td style="text-align: center;">4.78</td>
<td style="text-align: center;">4.94</td>
<td style="text-align: center;">4.81</td>
<td style="text-align: center;">28.73</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}1)$</span></td>
<td style="text-align: center;">4.8</td>
<td style="text-align: center;">4.65</td>
<td style="text-align: center;">4.44</td>
<td style="text-align: center;">4.67</td>
<td style="text-align: center;">4.9</td>
<td style="text-align: center;"><strong>4.83</strong></td>
<td style="text-align: center;">28.29</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;">4.79</td>
<td style="text-align: center;">4.65</td>
<td style="text-align: center;">4.43</td>
<td style="text-align: center;">4.67</td>
<td style="text-align: center;">4.9</td>
<td style="text-align: center;">4.82</td>
<td style="text-align: center;">28.26</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}1000)$</span></td>
<td style="text-align: center;">4.79</td>
<td style="text-align: center;">4.65</td>
<td style="text-align: center;">4.43</td>
<td style="text-align: center;">4.67</td>
<td style="text-align: center;">4.9</td>
<td style="text-align: center;">4.82</td>
<td style="text-align: center;">28.26</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;">4.65</td>
<td style="text-align: center;">4.64</td>
<td style="text-align: center;">4.66</td>
<td style="text-align: center;">4.72</td>
<td style="text-align: center;">4.77</td>
<td style="text-align: center;">4.58</td>
<td style="text-align: center;">28.02</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}1000)$</span></td>
<td style="text-align: center;">4.65</td>
<td style="text-align: center;">4.62</td>
<td style="text-align: center;"><strong>4.66</strong></td>
<td style="text-align: center;">4.73</td>
<td style="text-align: center;">4.77</td>
<td style="text-align: center;">4.53</td>
<td style="text-align: center;">27.95</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}1,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}1000)$</span></td>
<td style="text-align: center;">4.52</td>
<td style="text-align: center;">4.53</td>
<td style="text-align: center;">4.64</td>
<td style="text-align: center;">4.64</td>
<td style="text-align: center;">4.63</td>
<td style="text-align: center;">4.32</td>
<td style="text-align: center;">27.28</td>
</tr>
</tbody>
</table>

<span id="tab:modelComparisons" data-label="tab:modelComparisons"></span>

</div>

The $`\textsc{Trade}`$ model is centred around a single action, and is designed to handle the notion of future, past, and current stage based on the progression of the cycle. Figure <a href="#fig:tradeTime" data-reference-type="ref" data-reference="fig:tradeTime">[fig:tradeTime]</a> illustrates the action $`tradeTime(p_1,p_2,j,g)`$, which is the focus of the model, where $`p_1`$ and $`p_2`$ represent different stages within the cycle for a junction $`j`$, and $`g`$ is a granularity measure that denotes the amount of time subtracted from stage $`p_1`$ and added to stage $`p_2`$.[^1] The ”trade” is therefore a reallocation of green time from stage $`p_1`$ to $`p_2`$. The time adjustment between stages $`p_1`$ and $`p_2`$ can only occur during an intergreen interval of junction $`j`$ (predicate `(junctioninter ?j)`). The trade can be performed only if the resulting allocation of time still satisfies the constraints on minimum and maximum green time for all involved stages. Further, the involved stages must both be future stages with regards to the cycle in execution. A future stage refers to any stage that is scheduled to occur after the current stage/intergreen in the cycle, i.e., the stage number of $`p_1`$ (resp. $`p_2`$) (`stagenumber ?p1`) is greater than the number of the current stage (`currentstage ?j`). This characterisation of stages is needed to avoid trades between time already "spent" in past stages, in favour of future stages – that would be a way to extend the duration of a cycle beyond its stated limit.

Similarly to the <span class="smallcaps">ExRe</span> model, the intergreen period is managed using processes like `keepinter` and `trigger-inter`, ensuring smooth transitions between stages while respecting the timing limits. Additionally, an event `reset_counters` has been introduced to set to zero the counter of time adjustments per cycle and the number of the current stage when the system starts a new cycle.

The model also allows for the customisation of the granularity $`Gr`$ that represents the smallest time unit that can exchanged between stages, which ensures that time redistribution is performed in discrete, manageable increments. The value of $`Gr`$ can be adapted on the specific needs of the TSO problem, and is passed to the action by the granularity parameter $`g`$. Finally, the constraint $`B`$ that limits the number of time adjustments per cycle is represented by the $`swapcounter`$ function in the action, that measures the number of trades executed for the considered junction $`j`$. The counter is reset after the end of a cycle on the considered junction by a dedicated event.

# Experimental Analysis

<table id="tab:Results">
<caption> Performance obtained on the scenarios considered by implementing the plans generated by GBFS combined with <span class="math inline">$h_{\textsc{tso}}$</span> over different instantiations of the <span class="math inline">$\textsc{Trade}$</span> model. The results include historical performance obtained from SCOOT (<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="script">ℋ</mi><annotation encoding="application/x-tex">\mathcal{H}</annotation></semantics></math>) and those obtained on the <span class="math inline">$\textsc{ExRe}$</span> model. Metrics shown include the average occupancy rate of the corridor (<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>μ</mi><mi>Z</mi></msub><mo stretchy="false" form="prefix">(</mo><mi>o</mi><mi>c</mi><mi>c</mi><mo stretchy="false" form="postfix">)</mo></mrow><annotation encoding="application/x-tex">\mu_Z(occ)</annotation></semantics></math>), overall vehicles moved on the corridor (<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi><mi>o</mi><mi>u</mi><mi>n</mi><msub><mi>t</mi><mi mathvariant="script">𝒞</mi></msub></mrow><annotation encoding="application/x-tex">\ensuremath{count_\ensuremath{\mathcal{C}}}</annotation></semantics></math>), overall vehicles that entered, crossed the middle and left of the corridor (<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>i</mi><mi>n</mi></mrow><annotation encoding="application/x-tex">in</annotation></semantics></math>, <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>m</mi><mi>i</mi><mi>d</mi></mrow><annotation encoding="application/x-tex">mid</annotation></semantics></math>, <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>o</mi><mi>u</mi><mi>t</mi></mrow><annotation encoding="application/x-tex">out</annotation></semantics></math>). Best results are in bold. </caption>
<thead>
<tr>
<th style="text-align: left;">Scenario</th>
<th style="text-align: left;">Approach</th>
<th style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>μ</mi><mo stretchy="false" form="prefix">(</mo><mi>o</mi><mi>c</mi><mi>c</mi><mo stretchy="false" form="postfix">)</mo></mrow><annotation encoding="application/x-tex">\mu(occ)</annotation></semantics></math></th>
<th style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi><mi>o</mi><mi>u</mi><mi>n</mi><msub><mi>t</mi><mi mathvariant="script">𝒞</mi></msub></mrow><annotation encoding="application/x-tex">count_\mathcal{C}</annotation></semantics></math></th>
<th style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>i</mi><mi>n</mi></mrow><annotation encoding="application/x-tex">in</annotation></semantics></math></th>
<th style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>m</mi><mi>i</mi><mi>d</mi><mi>d</mi><mi>l</mi><mi>e</mi></mrow><annotation encoding="application/x-tex">middle</annotation></semantics></math></th>
<th style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>o</mi><mi>u</mi><mi>t</mi></mrow><annotation encoding="application/x-tex">out</annotation></semantics></math></th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="10" style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="italic">26-𝑚𝑜𝑟𝑛</mtext><annotation encoding="application/x-tex">\textit{26-morn}</annotation></semantics></math></td>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}1)$</span></td>
<td style="text-align: center;">0.13</td>
<td style="text-align: center;">1105.9</td>
<td style="text-align: center;">417.1</td>
<td style="text-align: center;">253.6</td>
<td style="text-align: center;">235.8</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}1)$</span></td>
<td style="text-align: center;">0.13</td>
<td style="text-align: center;">1105.9</td>
<td style="text-align: center;">417.1</td>
<td style="text-align: center;">253.6</td>
<td style="text-align: center;">235.8</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}1,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;">0.13</td>
<td style="text-align: center;">1107.6</td>
<td style="text-align: center;">417.1</td>
<td style="text-align: center;">253.6</td>
<td style="text-align: center;">235.8</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;">0.13</td>
<td style="text-align: center;">1105.9</td>
<td style="text-align: center;">417.1</td>
<td style="text-align: center;">253.6</td>
<td style="text-align: center;">235.8</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;">0.13</td>
<td style="text-align: center;">1105.9</td>
<td style="text-align: center;">417.1</td>
<td style="text-align: center;">253.6</td>
<td style="text-align: center;">235.8</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}1,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}\infty)$</span></td>
<td style="text-align: center;">0.13</td>
<td style="text-align: center;">1107.6</td>
<td style="text-align: center;">417.1</td>
<td style="text-align: center;">253.6</td>
<td style="text-align: center;">235.8</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}\infty)$</span></td>
<td style="text-align: center;">0.13</td>
<td style="text-align: center;">1105.9</td>
<td style="text-align: center;">417.1</td>
<td style="text-align: center;">253.6</td>
<td style="text-align: center;">235.8</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}\infty)$</span></td>
<td style="text-align: center;">0.13</td>
<td style="text-align: center;">1105.9</td>
<td style="text-align: center;">417.1</td>
<td style="text-align: center;">253.6</td>
<td style="text-align: center;">235.8</td>
</tr>
<tr>
<td style="text-align: left;"><span class="smallcaps">ExRe</span></td>
<td style="text-align: center;">0.13</td>
<td style="text-align: center;"><strong>1108.8</strong></td>
<td style="text-align: center;">417.1</td>
<td style="text-align: center;"><strong>263.6</strong></td>
<td style="text-align: center;">235.8</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="script">ℋ</mi><annotation encoding="application/x-tex">\mathcal{H}</annotation></semantics></math></td>
<td style="text-align: center;"><strong>0.12</strong></td>
<td style="text-align: center;">887.4</td>
<td style="text-align: center;"><strong>418.3</strong></td>
<td style="text-align: center;">229.3</td>
<td style="text-align: center;"><strong>239.8</strong></td>
</tr>
<tr>
<td rowspan="10" style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="italic">26-𝑛𝑜𝑜𝑛</mtext><annotation encoding="application/x-tex">\textit{26-noon}</annotation></semantics></math></td>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}1)$</span></td>
<td style="text-align: center;">0.20</td>
<td style="text-align: center;">1320.4</td>
<td style="text-align: center;">547.6</td>
<td style="text-align: center;">283.7</td>
<td style="text-align: center;">273.0</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}1)$</span></td>
<td style="text-align: center;">0.21</td>
<td style="text-align: center;">1270.9</td>
<td style="text-align: center;">547.6</td>
<td style="text-align: center;">264.0</td>
<td style="text-align: center;">261.5</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}1,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;">0.20</td>
<td style="text-align: center;"><strong>1326.0</strong></td>
<td style="text-align: center;">547.6</td>
<td style="text-align: center;">287.0</td>
<td style="text-align: center;"><strong>273.8</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;">0.15</td>
<td style="text-align: center;">1283.2</td>
<td style="text-align: center;">547.6</td>
<td style="text-align: center;">265.8</td>
<td style="text-align: center;">266.4</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;">0.21</td>
<td style="text-align: center;">1270.9</td>
<td style="text-align: center;">547.6</td>
<td style="text-align: center;">264.0</td>
<td style="text-align: center;">261.5</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}1,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}\infty)$</span></td>
<td style="text-align: center;"><strong>0.14</strong></td>
<td style="text-align: center;">1268.6</td>
<td style="text-align: center;">547.6</td>
<td style="text-align: center;">259.6</td>
<td style="text-align: center;">263.1</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}\infty)$</span></td>
<td style="text-align: center;">0.15</td>
<td style="text-align: center;">1280.4</td>
<td style="text-align: center;">547.6</td>
<td style="text-align: center;">264.2</td>
<td style="text-align: center;">265.6</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}\infty)$</span></td>
<td style="text-align: center;">0.21</td>
<td style="text-align: center;">1270.9</td>
<td style="text-align: center;">547.6</td>
<td style="text-align: center;">264.0</td>
<td style="text-align: center;">261.5</td>
</tr>
<tr>
<td style="text-align: left;"><span class="smallcaps">ExRe</span></td>
<td style="text-align: center;">0.16</td>
<td style="text-align: center;">1268.4</td>
<td style="text-align: center;">547.6</td>
<td style="text-align: center;">261.2</td>
<td style="text-align: center;">264.8</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="script">ℋ</mi><annotation encoding="application/x-tex">\mathcal{H}</annotation></semantics></math></td>
<td style="text-align: center;"><strong>0.14</strong></td>
<td style="text-align: center;">1317.9</td>
<td style="text-align: center;"><strong>614.7</strong></td>
<td style="text-align: center;"><strong>309.1</strong></td>
<td style="text-align: center;">271.9</td>
</tr>
<tr>
<td rowspan="10" style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="italic">26-𝑒𝑣𝑒</mtext><annotation encoding="application/x-tex">\textit{26-eve}</annotation></semantics></math></td>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}1)$</span></td>
<td style="text-align: center;">0.33</td>
<td style="text-align: center;">1355.6</td>
<td style="text-align: center;">599.9</td>
<td style="text-align: center;">283.6</td>
<td style="text-align: center;">277.1</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}1)$</span></td>
<td style="text-align: center;">0.33</td>
<td style="text-align: center;">1292.5</td>
<td style="text-align: center;">599.9</td>
<td style="text-align: center;">261.7</td>
<td style="text-align: center;">264.8</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}1,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;">0.33</td>
<td style="text-align: center;">1364.4</td>
<td style="text-align: center;">599.9</td>
<td style="text-align: center;">286.4</td>
<td style="text-align: center;">278.8</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;">0.25</td>
<td style="text-align: center;">1413.5</td>
<td style="text-align: center;">599.9</td>
<td style="text-align: center;">295.6</td>
<td style="text-align: center;">288.7</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;">0.33</td>
<td style="text-align: center;">1292.5</td>
<td style="text-align: center;">599.9</td>
<td style="text-align: center;">261.7</td>
<td style="text-align: center;">264.8</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}1,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}\infty)$</span></td>
<td style="text-align: center;">0.22</td>
<td style="text-align: center;">1423.5</td>
<td style="text-align: center;">599.9</td>
<td style="text-align: center;">296.9</td>
<td style="text-align: center;">291.1</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}\infty)$</span></td>
<td style="text-align: center;">0.24</td>
<td style="text-align: center;">1415.9</td>
<td style="text-align: center;">599.9</td>
<td style="text-align: center;">296.3</td>
<td style="text-align: center;">289.5</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}\infty)$</span></td>
<td style="text-align: center;">0.33</td>
<td style="text-align: center;">1292.5</td>
<td style="text-align: center;">599.9</td>
<td style="text-align: center;">261.7</td>
<td style="text-align: center;">264.8</td>
</tr>
<tr>
<td style="text-align: left;"><span class="smallcaps">ExRe</span></td>
<td style="text-align: center;"><strong>0.15</strong></td>
<td style="text-align: center;"><strong>1437.0</strong></td>
<td style="text-align: center;">599.9</td>
<td style="text-align: center;">298.8</td>
<td style="text-align: center;"><strong>292.8</strong></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="script">ℋ</mi><annotation encoding="application/x-tex">\mathcal{H}</annotation></semantics></math></td>
<td style="text-align: center;">0.40</td>
<td style="text-align: center;">1317.9</td>
<td style="text-align: center;"><strong>614.7</strong></td>
<td style="text-align: center;"><strong>309.1</strong></td>
<td style="text-align: center;">271.9</td>
</tr>
<tr>
<td rowspan="10" style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="italic">30-𝑚𝑜𝑟𝑛</mtext><annotation encoding="application/x-tex">\textit{30-morn}</annotation></semantics></math></td>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}1)$</span></td>
<td style="text-align: center;">0.23</td>
<td style="text-align: center;">1311.0</td>
<td style="text-align: center;">557.7</td>
<td style="text-align: center;">285.6</td>
<td style="text-align: center;"><strong>260.7</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}1)$</span></td>
<td style="text-align: center;">0.24</td>
<td style="text-align: center;">1268.3</td>
<td style="text-align: center;">557.7</td>
<td style="text-align: center;">264.0</td>
<td style="text-align: center;">242.6</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}1,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;">0.24</td>
<td style="text-align: center;">1315.5</td>
<td style="text-align: center;">557.7</td>
<td style="text-align: center;"><strong>287.1</strong></td>
<td style="text-align: center;">254.9</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;">0.18</td>
<td style="text-align: center;">1301.0</td>
<td style="text-align: center;">557.7</td>
<td style="text-align: center;">272.4</td>
<td style="text-align: center;">254.1</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;">0.24</td>
<td style="text-align: center;">1268.3</td>
<td style="text-align: center;">557.7</td>
<td style="text-align: center;">264.0</td>
<td style="text-align: center;">242.6</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}1,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}\infty)$</span></td>
<td style="text-align: center;"><strong>0.17</strong></td>
<td style="text-align: center;">1296.4</td>
<td style="text-align: center;">557.7</td>
<td style="text-align: center;">268.2</td>
<td style="text-align: center;">250.0</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}\infty)$</span></td>
<td style="text-align: center;"><strong>0.17</strong></td>
<td style="text-align: center;">1304.4</td>
<td style="text-align: center;">557.7</td>
<td style="text-align: center;">272.6</td>
<td style="text-align: center;">252.4</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}\infty)$</span></td>
<td style="text-align: center;">0.24</td>
<td style="text-align: center;">1268.3</td>
<td style="text-align: center;">557.7</td>
<td style="text-align: center;">264.0</td>
<td style="text-align: center;">242.6</td>
</tr>
<tr>
<td style="text-align: left;"><span class="smallcaps">ExRe</span></td>
<td style="text-align: center;"><strong>0.17</strong></td>
<td style="text-align: center;"><strong>1322.0</strong></td>
<td style="text-align: center;">557.7</td>
<td style="text-align: center;">279.4</td>
<td style="text-align: center;">249.6</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="script">ℋ</mi><annotation encoding="application/x-tex">\mathcal{H}</annotation></semantics></math></td>
<td style="text-align: center;">0.73</td>
<td style="text-align: center;">612.9</td>
<td style="text-align: center;"><strong>558.9</strong></td>
<td style="text-align: center;">148.1</td>
<td style="text-align: center;">74.9</td>
</tr>
<tr>
<td rowspan="10" style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="italic">30-𝑛𝑜𝑜𝑛</mtext><annotation encoding="application/x-tex">\textit{30-noon}</annotation></semantics></math></td>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}1)$</span></td>
<td style="text-align: center;"><strong>0.09</strong></td>
<td style="text-align: center;">941.5</td>
<td style="text-align: center;"><strong>353.4</strong></td>
<td style="text-align: center;">205.8</td>
<td style="text-align: center;">205.3</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}1)$</span></td>
<td style="text-align: center;">0.10</td>
<td style="text-align: center;">939.8</td>
<td style="text-align: center;"><strong>353.4</strong></td>
<td style="text-align: center;">205.8</td>
<td style="text-align: center;">205.3</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}1,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;"><strong>0.09</strong></td>
<td style="text-align: center;"><strong>945.8</strong></td>
<td style="text-align: center;"><strong>353.4</strong></td>
<td style="text-align: center;">207.3</td>
<td style="text-align: center;"><strong>207.0</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;"><strong>0.09</strong></td>
<td style="text-align: center;">941.5</td>
<td style="text-align: center;"><strong>353.4</strong></td>
<td style="text-align: center;">205.8</td>
<td style="text-align: center;">205.3</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;">0.10</td>
<td style="text-align: center;">939.8</td>
<td style="text-align: center;"><strong>353.4</strong></td>
<td style="text-align: center;">205.8</td>
<td style="text-align: center;">205.3</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}1,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}\infty)$</span></td>
<td style="text-align: center;"><strong>0.09</strong></td>
<td style="text-align: center;"><strong>945.8</strong></td>
<td style="text-align: center;"><strong>353.4</strong></td>
<td style="text-align: center;">207.3</td>
<td style="text-align: center;"><strong>207.0</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}\infty)$</span></td>
<td style="text-align: center;"><strong>0.09</strong></td>
<td style="text-align: center;">941.5</td>
<td style="text-align: center;"><strong>353.4</strong></td>
<td style="text-align: center;">205.8</td>
<td style="text-align: center;">205.3</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}\infty)$</span></td>
<td style="text-align: center;">0.10</td>
<td style="text-align: center;">939.8</td>
<td style="text-align: center;"><strong>353.4</strong></td>
<td style="text-align: center;">205.8</td>
<td style="text-align: center;">205.3</td>
</tr>
<tr>
<td style="text-align: left;"><span class="smallcaps">ExRe</span></td>
<td style="text-align: center;">0.16</td>
<td style="text-align: center;">943.9</td>
<td style="text-align: center;"><strong>353.4</strong></td>
<td style="text-align: center;">202.6</td>
<td style="text-align: center;">89.8</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="script">ℋ</mi><annotation encoding="application/x-tex">\mathcal{H}</annotation></semantics></math></td>
<td style="text-align: center;">0.48</td>
<td style="text-align: center;">806.3</td>
<td style="text-align: center;"><strong>353.4</strong></td>
<td style="text-align: center;">202.6</td>
<td style="text-align: center;">89.8</td>
</tr>
<tr>
<td rowspan="10" style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="italic">30-𝑒𝑣𝑒</mtext><annotation encoding="application/x-tex">\textit{30-eve}</annotation></semantics></math></td>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}1)$</span></td>
<td style="text-align: center;"><strong>0.02</strong></td>
<td style="text-align: center;">471.3</td>
<td style="text-align: center;"><strong>173.8</strong></td>
<td style="text-align: center;">106.6</td>
<td style="text-align: center;">99.6</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}1)$</span></td>
<td style="text-align: center;"><strong>0.02</strong></td>
<td style="text-align: center;">467.7</td>
<td style="text-align: center;"><strong>173.8</strong></td>
<td style="text-align: center;"><strong>108.6</strong></td>
<td style="text-align: center;">97.2</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}1,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;"><strong>0.02</strong></td>
<td style="text-align: center;"><strong>473.8</strong></td>
<td style="text-align: center;"><strong>173.8</strong></td>
<td style="text-align: center;">107.9</td>
<td style="text-align: center;"><strong>100.5</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;"><strong>0.02</strong></td>
<td style="text-align: center;">468.3</td>
<td style="text-align: center;"><strong>173.8</strong></td>
<td style="text-align: center;"><strong>108.6</strong></td>
<td style="text-align: center;">97.2</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}5)$</span></td>
<td style="text-align: center;"><strong>0.02</strong></td>
<td style="text-align: center;">467.7</td>
<td style="text-align: center;"><strong>173.8</strong></td>
<td style="text-align: center;"><strong>108.6</strong></td>
<td style="text-align: center;">97.2</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}1,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}\infty)$</span></td>
<td style="text-align: center;"><strong>0.02</strong></td>
<td style="text-align: center;">468.3</td>
<td style="text-align: center;"><strong>173.8</strong></td>
<td style="text-align: center;"><strong>108.6</strong></td>
<td style="text-align: center;">97.2</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}5,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}\infty)$</span></td>
<td style="text-align: center;"><strong>0.02</strong></td>
<td style="text-align: center;">468.3</td>
<td style="text-align: center;"><strong>173.8</strong></td>
<td style="text-align: center;"><strong>108.6</strong></td>
<td style="text-align: center;">97.2</td>
</tr>
<tr>
<td style="text-align: left;"><span class="math inline">$\textsc{\ensuremath{\textsc{Trade}}}(Gr\mathrel{\!}=\mathrel{\!}10,\mathrel{\!}B\mathrel{\!}=\mathrel{\!}\infty)$</span></td>
<td style="text-align: center;"><strong>0.02</strong></td>
<td style="text-align: center;">467.7</td>
<td style="text-align: center;"><strong>173.8</strong></td>
<td style="text-align: center;"><strong>108.6</strong></td>
<td style="text-align: center;">97.2</td>
</tr>
<tr>
<td style="text-align: left;"><span class="smallcaps">ExRe</span></td>
<td style="text-align: center;">0.04</td>
<td style="text-align: center;">468.3</td>
<td style="text-align: center;"><strong>173.8</strong></td>
<td style="text-align: center;">102.6</td>
<td style="text-align: center;">83.2</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="script">ℋ</mi><annotation encoding="application/x-tex">\mathcal{H}</annotation></semantics></math></td>
<td style="text-align: center;">0.07</td>
<td style="text-align: center;">417.8</td>
<td style="text-align: center;"><strong>173.8</strong></td>
<td style="text-align: center;">83.2</td>
<td style="text-align: center;">83.2</td>
</tr>
</tbody>
</table>

<span id="tab:Results" data-label="tab:Results"></span>

In this experimental analysis, we focus on two main objectives. First, since the $`\textsc{Trade}`$ model allows for customisation in terms of the maximum number of trades per cycle and the granularity of exchanged time, we explore which configurations yield the best results. Then, we evaluate how well this model performs when compared to the more flexible model introduced in (Percassi et al. 2023) (<span class="smallcaps">ExRe</span>) and with historical data from the target region.

We consider the same setting for our experimental evaluation as in (Percassi et al. 2023). Specifically, for the urban network, we use the one illustrated in Figure <a href="#fig:region" data-reference-type="ref" data-reference="fig:region">1</a>, which has been utilised in some previous studies (Bhatnagar, Guo, et al. 2022; Bhatnagar, Mund, et al. 2022). The network consists of 17 junctions and 35 road links. Among these, 6 junctions (represented as circles) are controllable, while the remaining 11 outer junctions (represented as squares) are not modelled as controllable but serve as boundary entry/exit points for the region. Each controllable junction operates with between 4 and 6 signal stages. The corridor of interest comprises the road links connecting pairs of controllable junctions, formally defined as $`\ensuremath{\mathcal{C}}= \ensuremath{\{
l_1 = \ensuremath{\langle J1, J2 \rangle},
l_2 = \ensuremath{\langle J2, J3 \rangle},
l_3 = \ensuremath{\langle J3, J4 \rangle},
l_4 = \ensuremath{\langle J4, J5 \rangle},
l_5 = \ensuremath{\langle J5, J6 \rangle}
\}} \subseteq \ensuremath{\mathcal{L}}`$.

In this network, we consider two different days: the 26th, Wednesday, and the 30th, Sunday, of January 2022. For each day we considered three different times: the morning peak hour at 8.30 am, 12.30 pm noon, and the evening peak hour at 4.30 pm, to test different traffic volumes and conditions. These scenarios were encoded as planning problems following the approach in (Percassi et al. 2023), with minimal adaptations to ensure compatibility with the $`\textsc{Trade}`$ model. Specifically, five planning problems were generated for each scenario, progressively increasing the number of corridor links considered in the goal. Each planning problem was defined by a goal condition involving the first $`i`$ links of the corridor, formally expressed as: $`\ensuremath{\mathcal{G}}= \bigwedge_{l \in \ensuremath{\{l_1,...,l_i\}}} \ensuremath{\langle counter_l \geq k_l \rangle}`$ where $`k_l`$ represents the required number of vehicles that must traverse each link $`l`$ to satisfy the goal condition. In other words, each goal requires the approach to ensure that a sufficient number of vehicles is moved through an increasing number of links in the corridor.

Since the $`\textsc{Trade}`$ and <span class="smallcaps">ExRe</span> models share a highly similar state space representation, particularly in terms of junction configurations and network occupancy, the $`h_{\textsc{tso}}`$ heuristic, originally designed for the <span class="smallcaps">ExRe</span> model, can be directly applied to solve problems formulated using $`\textsc{Trade}`$.

Therefore, all planning problems were solved using the same search scheme as in (Percassi et al. 2023), specifically Greedy Best-First Search (GBFS) combined with $`h_{\textsc{tso}}`$. This search scheme was implemented in a Java-based <span class="smallcaps">PDDL+</span> planning system, namely <span class="smallcaps">ENHSP</span>(Scala et al. 2020).

Both the signal plans generated using the $`\textsc{Trade}`$ model and the historical data from the SCOOT system were evaluated through simulation, leveraging the environment introduced in (Bhatnagar, Guo, et al. 2022). This framework enables the execution of accurate traffic simulations within the urban area of interest. The key metrics used to assess the quality of both the signal plans and the historical data are as follows:

- $`0 \leq \ensuremath{\mu_Z(occ_{\ensuremath{\mathcal{C}}})}\leq 1`$ represents the average occupancy, normalised with respect to the static capacity of the links in the west-to-east corridor. A value close to one indicates a high level of congestion.

- $`\ensuremath{count_\ensuremath{\mathcal{C}}}`$ denotes the number of vehicles that moved through the corridor during the simulation.

- $`in/mid/out`$ represent the total number of vehicles that entered the corridor from the western entry points, crossed its midpoint (between $`J3`$ and $`J4`$), and exited from the eastern exit points, respectively.

## Model Comparison

To identify a well-performing configuration for the $`\textsc{Trade}`$ model, we instantiated it by evaluating different parameter settings: $`Gr \in \ensuremath{\{1, 5, 10\}}`$ and $`B \in \ensuremath{\{1, 5, \infty\}}`$, excluding the variant with $`Gr = 1`$ and $`B = 1`$ – that would only allow a very minimal modification between cycles, effectively disabling the ability of the system to quickly adapt to changes in the traffic conditions. In this context, a higher value of $`B`$ increases the model’s flexibility, while different values of $`Gr`$ influence the extent to which the actions are disruptive for the current traffic light setting. Notably, the variant with $`B = \infty`$ does not impose an explicit upper limit on the number of trades per cycle.

We applied GBFS with the $`h_{\textsc{tso}}`$ heuristic to each model configuration across 30 planning problems. To evaluate the quality of the resulting signal plans, we focused on the metric $`\ensuremath{count_\ensuremath{\mathcal{C}}}`$, which measures the number of vehicles traversing the corridor within the considered time window of 900 seconds. This is used as a proxy to measure the ability of the generated traffic signal strategies in allowing vehicles to move through the corridor. Specifically, to evaluate the performance for a planning problem $`\Pi_M`$, where $`M`$ is an instantiation of the $`\textsc{Trade}`$ model, we used a counter-based score defined as $`score(\Pi_M) = Q / Q^\star`$, where $`Q`$ is the result of the current run, while $`Q^\star`$ is an absolute reference, representing the highest counter value obtained for the given scenario across all tested approaches. $`score(\Pi_M)`$ is a value ranging between 0 and 1, where 1 indicates that the considered approach has achieved the best performance.

Table <a href="#tab:modelComparisons" data-reference-type="ref" data-reference="tab:modelComparisons">[tab:modelComparisons]</a> presents the results in terms of counter scores, aggregating all instances for each scenario across the considered models.

The results indicate that the $`\ensuremath{\textsc{Trade}}(Gr \mathrel{\!}=\mathrel{\!}1, B\mathrel{\!}=\mathrel{\!}5)`$ configuration achieves the highest overall performance, suggesting that fine-grained time exchanges ($`Gr = 1`$) with moderate trade flexibility ($`B\mathrel{\!}=\mathrel{\!}5`$) lead to more effective signal plans. Higher values of $`B`$ do not always improve performance, and in some cases, excessive flexibility ($`B\mathrel{\!}=\mathrel{\!}1000`$) results in lower scores. On the one hand this behaviour may stem from the inadequate guidance of the heuristic, which was explicitly tailored for the <span class="smallcaps">ExRe</span> model and may not be well-suited for this model. On the other hand, it can actually be the case that a more limited number of allowed trades provides some implicit knowledge on the expected number of modifications needed, hence better supporting the strategy generation process.

It is also easy to notice that larger $`Gr`$ values tend to yield slightly worse results, indicating that the availability of actions that can suddenly change drastically the shape of a cycle do not necessarily enhance traffic flow. While at a first glance one might expect drastic changes to deliver better strategies, it is worth reminding that the starting point of the planning process are cycles in use at the moment by the SCOOT system, hence are likely to be of reasonable quality already. Log analysis reveals that as $`Gr`$ increases, the planning engine tends to produce plans with fewer trade actions, suggesting that the heuristic perceives disruptive actions as detrimental. Conversely, finer granularity allows for the generation of plans with more smaller trade actions, which the heuristic considers beneficial, ultimately leading to more effective signal plans. To better put this under perspective, considering a cycle of 90 seconds, a $`Gr`$ value of 10 means that a modification of 20 seconds (more than $`20\%`$ of the overall cycle duration) is performed with a single trade.

## Comparison with Historical Data and the <span class="smallcaps">ExRe</span> Model

In this second evaluation, we compare the quality of the signal plans obtained using different instantiations of the $`\ensuremath{\textsc{Trade}}`$ and the $`\textsc{ExRe}`$ model against the historical signal strategies generated by SCOOT in the corresponding scenarios. Table <a href="#tab:Results" data-reference-type="ref" data-reference="tab:Results">1</a> presents these results. Specifically, for each considered scenario, the table reports the metrics achieved by each evaluated approach. Regarding the $`\textsc{Trade}`$ and <span class="smallcaps">ExRe</span> models, the results include the outcome associated with the planning problem that maximised the metric $`count_\ensuremath{\mathcal{C}}`$.

As expected, the more flexible <span class="smallcaps">ExRe</span> model allows the generation of strategies that are, often, better than those achieved by using the $`\textsc{Trade}`$ model. This is due to the higher flexibility of the approach. However, it is interesting to note that: (i) the $`\textsc{Trade}`$ model delivers strategies that are consistently better than those of the SCOOT system operating in the target region. This is particularly true in the presence of higher volumes of traffic, as in 30-morn or 30-noon, where the $`\textsc{Trade}`$ model allows good throughput of the network (demonstrated by high values of the counters) while minimising average congestion (lower values of $`\ensuremath{\mu_Z(occ_{\ensuremath{\mathcal{C}}})}`$). (ii) in many cases the performance of $`\textsc{Trade}`$ and <span class="smallcaps">ExRe</span> are similar, despite minimal differences – this suggests that the $`\textsc{Trade}`$ provides a very good trade-off between deployability, as it is closer to the technical constraints of the existing infrastructure deployed in the target region, and flexibility to generate diverse traffic signal strategies.

Overall, the experimental analysis indicates that the $`\textsc{Trade}`$ model strikes a good balance between flexibility and deployability.

# Conclusion

In this paper we explored the balance between flexibility and deployability in automated-planning based traffic signal optimisation. We introduced $`\textsc{Trade}`$, a <span class="smallcaps">PDDL+</span> knowledge model bridging the gap between highly flexible and strictly deployable approaches. $`\textsc{Trade}`$ successfully incorporates constraints on cycle length and cycle variations into a previously unconstrained model, achieving comparable performance on real-world data while enhancing its suitability for deployment on existing infrastructure.

We see several avenues for future work. First, we are interested in designing dedicated heuristic functions, that can support scalability to larger traffic networks of the $`\textsc{Trade}`$ model. Second, we plan to investigate the importance of granularity and bounds parameters with regards to the characteristics of the network to be controlled. Finally, we are interested in extending the planning knowledge models so that different sets of constraints can be enforced on different junctions.

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-bhatnagar2022leveraging" class="csl-entry">

Bhatnagar, Saumya, Rongge Guo, Keith McCabe, Lee McCluskey, Enrico Scala, and Mauro Vallati. 2022. “Leveraging Artificial Intelligence for Simulating Traffic Signal Strategies.” *Proc. Of ITSC*.

</div>

<div id="ref-bhatnagar2022fly" class="csl-entry">

Bhatnagar, Saumya, Sumit Mund, Enrico Scala, Keith McCabe, Thomas Leo McCluskey, and Mauro Vallati. 2022. “On-the-Fly Knowledge Acquisition for Automated Planning Applications: Challenges and Lessons Learnt.” *Proc. Of ICAART*, 387–97.

</div>

<div id="ref-el2024pddl+" class="csl-entry">

El Kouaiti, Anas, Francesco Percassi, Alessandro Saetti, Thomas Leo McCluskey, and Mauro Vallati. 2024. “PDDL+ Models for Deployable yet Effective Traffic Signal Optimisation.” *Proceedings of the International Conference on Automated Planning and Scheduling* 34: 168–77.

</div>

<div id="ref-DBLP:journals/jair/FoxL06" class="csl-entry">

Fox, Maria, and Derek Long. 2006. “Modelling Mixed Discrete-Continuous Domains for Planning.” *J. Artif. Intell. Res.* 27: 235–97.

</div>

<div id="ref-ghallab2004automated" class="csl-entry">

Ghallab, Malik, Dana Nau, and Paolo Traverso. 2004. *Automated Planning: Theory and Practice*. Elsevier.

</div>

<div id="ref-herath2022adoption" class="csl-entry">

Herath, HMKKMB, and Mamta Mittal. 2022. “Adoption of Artificial Intelligence in Smart Cities: A Comprehensive Review.” *International Journal of Information Management Data Insights* 2 (1).

</div>

<div id="ref-soton75132" class="csl-entry">

Hounsell, N., and M. McDonald. 1990. *ASTRID: Automatic SCOOT Traffic Information Database*. Project Report. Transport Research Laboratory.

</div>

<div id="ref-lin2009simplified" class="csl-entry">

Lin, Shu, Bart De Schutter, Yugeng Xi, and J Hellendoorn. 2012. “Efficient Network-Wide Model-Based Predictive Control for Urban Traffic Networks.” *Transportation Research Part C* 24: 122–40.

</div>

<div id="ref-DBLP:conf/aips/McCluskeyV17" class="csl-entry">

McCluskey, Thomas Leo, and Mauro Vallati. 2017. “Embedding Automated Planning within Urban Traffic Management Operations.” *Proc. Of ICAPS*, 391–99.

</div>

<div id="ref-mtits2023" class="csl-entry">

Percassi, Francesco, Saumya Bhatnagar, Rongge Guo, Keith McCabe, Thomas Leo McCluskey, and Mauro Vallati. 2023. “<span class="nocase">An Efficient Heuristic for AI-based Urban Traffic Control</span>.” *Proc. Of MT-ITS*, 1–6.

</div>

<div id="ref-percassi2024leveraging" class="csl-entry">

Percassi, Francesco, and Mauro Vallati. 2024. “Leveraging AI Planning in a What-If Analysis Framework for Assessing Traffic Signal Strategies.” *27th IEEE International Conference on Intelligent Transportation Systems*, WeBT15–3.

</div>

<div id="ref-jairSUBgoal2020" class="csl-entry">

Scala, Enrico, Patrik Haslum, Sylvie Thiébaux, and Miquel Ramı́rez. 2020. “Subgoaling Techniques for Satisficing and Optimal Numeric Planning.” *J. Artif. Intell. Res.* 68: 691–752.

</div>

<div id="ref-DBLP:conf/aiia/ScalaMV22" class="csl-entry">

Scala, Enrico, Thomas L. McCluskey, and Mauro Vallati. 2022. “Verification of Numeric Planning Problems through Domain Dynamic Consistency.” *Proceedings of the XXIst International Conference of the Italian Association for Artificial Intelligence, AIxIA*, 171–83.

</div>

<div id="ref-DBLP:journals/aim/Smith20" class="csl-entry">

Smith, Stephen F. 2020. “Smart Infrastructure for Future Urban Mobility.” *AI Mag.* 41 (1): 5–18.

</div>

<div id="ref-SCOOT" class="csl-entry">

Taale, H, W. C. M Fransen, and J. Dibbits. 1998. “<span class="nocase">The second assessment of the SCOOT system in Nijmegen</span>.” *IEEE Road Transport Information and Control*.

</div>

<div id="ref-vallati2023defence" class="csl-entry">

Vallati, Mauro, and Lukáš Chrpa. 2023. “In Defence of Good Old-Fashioned Artificial Intelligence Approaches in Intelligent Transportation Systems.” *2023 IEEE 26th International Conference on Intelligent Transportation Systems (ITSC)*, 4913–18.

</div>

<div id="ref-aaai16" class="csl-entry">

Vallati, Mauro, Daniele Magazzeni, Bart De Schutter, Lukáš Chrpa, and Thomas L McCluskey. 2016. “Efficient Macroscopic Urban Traffic Models for Reducing Congestion: A PDDL+ Planning Approach.” *Proc. Of AAAI*, 3188–94.

</div>

</div>

[^1]: The complete model, and an example instance is available at https://github.com/smcastellanosp/TradeModel
