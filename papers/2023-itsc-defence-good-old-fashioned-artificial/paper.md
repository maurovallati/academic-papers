---
title: "In Defence of Good Old-Fashioned Artificial Intelligence Approaches in Intelligent Transportation Systems"
authors: ["Mauro Vallati", "Lukás Chrpa"]
venue: "26th IEEE International Conference on Intelligent Transportation Systems, ITSC 2023, Bilbao, Spain, September 24-28, 2023"
year: 2023
type: "conference"
doi: "10.1109/ITSC57777.2023.10422348"
url: "https://doi.org/10.1109/ITSC57777.2023.10422348"
pages: "4913-4918"
publisher: "IEEE"
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:conf/itsc/VallatiC23"
abstract: "In recent years, Artificial Intelligence (AI) has been increasingly used in traffic management and control, particularly in the smart city context. However, the vast majority of recent AI-based approaches rely on data-driven black-box models that hinder the ability to understand the behaviour and dynamics that lead to a given output. On the contrary, Good Old-Fashioned Artificial Intelligence approaches that are based on symbolic models, such as automated planning, can provide the transparency and explainability needed in real-world applications. This paper focuses on the benefits of using automated planning techniques in Intelligent Transportation Systems (ITS), with a focus on explainability. A case study is presented to demonstrate how the components of an automated planning system can support explainability, the types of explanations that can be obtained, and the way in which such explanations can be generated."
---

> **Author accepted manuscript.** Mauro Vallati, Lukás Chrpa. In Defence of Good Old-Fashioned Artificial Intelligence Approaches in Intelligent Transportation Systems. 26th IEEE International Conference on Intelligent Transportation Systems, ITSC 2023, Bilbao, Spain, September 24-28, 2023, 2023.
> Published version: https://doi.org/10.1109/ITSC57777.2023.10422348

# In Defence of Good Old-Fashioned Artificial Intelligence Approaches in Intelligent Transportation Systems

Mauro Vallati, Lukás Chrpa

## Abstract

In recent years, Artificial Intelligence (AI) has been increasingly used in traffic management and control, particularly in the smart city context. However, the vast majority of recent AI-based approaches rely on data-driven black-box models that hinder the ability to understand the behaviour and dynamics that lead to a given output. On the contrary, Good Old-Fashioned Artificial Intelligence approaches that are based on symbolic models, such as automated planning, can provide the transparency and explainability needed in real-world applications. This paper focuses on the benefits of using automated planning techniques in Intelligent Transportation Systems (ITS), with a focus on explainability. A case study is presented to demonstrate how the components of an automated planning system can support explainability, the types of explanations that can be obtained, and the way in which such explanations can be generated.

# Introduction

Recent advances in Artificial Intelligence (AI) are leading to a growing number of AI-based approaches designed for tackling different aspects of traffic management and control, with particular attention given to the role that intelligent transportation systems can play in the smart cities concept (Ullah et al. 2020; Herath and Mittal 2022; Alsrehin et al. 2019). However, the vast majority of recent AI-based approaches are leveraging on the availability of data from sensors to exploit machine learning and data-driven techniques. This class of approaches are known as black-boxes, as they do not allow to understand the behaviour and the dynamics that lead to system to the given output. The leading approaches used to shed some light on the behaviour of black-box system is by post-hoc analysis or by the generation of different and easier to understand models that mimic the behaviour of the target one (Yampolskiy 2020; Wollenstein-Betech et al. 2020). The lack of transparency and the complexity of obtaining explanations for this class of approaches is slowing down the widespread adoption of AI-based techniques (Rjab et al. 2023).

Despite the recent trend in AI research focusing on data-driven approaches, the so-called Good Old-Fashioned AI (Haugeland 1989), more formally referred to as model-based or symbolic AI, can still play a crucial role in real-world applications. Model-based AI approaches are in fact well-positioned to fill the trustworthy gap and foster the adoption of AI techniques in intelligent transportation systems (ITS), to allow the wider society to reap the benefits of AI without compromising on transparency and explainability. As the name suggests, model-based approaches rely on models of knowledge to perform their duties. Such models provide an encoding of the problem to be tackled by means of a formal language, that can therefore support the validation and verification of the knowledge considered to take decisions, and of the reasoning process. The knowledge models also implicitly incorporates the notion of actionable AI, as valid course of actions are induced by the representation.

Within the model-based class of approaches, automated planning technologies have been showing promising results in ITS, for instance for generating traffic signal control strategies (see, e.g., (Antoniou et al. 2019; Vallati et al. 2016; Xie et al. 2012a)) and for performing real-time urban traffic routing (Vallati et al. 2021b).

In this paper we present and discuss the benefits of exploiting automated planning techniques in ITS, with a focus on the explainability of the resulting systems. We do so by considering a case study, and by leveraging on the general notions of explainable AI (Gunning et al. 2019; Angelov et al. 2021) and on the specific framework of explainable automated planning (Hoffmann and Magazzeni 2019; Fox et al. 2017; Eifler et al. 2019; Krarup et al. 2019). A tangible contribution of this work is a crisp overview of how the components of an automated planning system in ITS can support explainability, the types of explanations that can be obtained, and the way in which such explanations can potentially be generated. We also take the opportunity to contextualise in ITS the recent trend of neurosymbolic AI (Sarker et al. 2021), that may provide an interesting middle ground between data-driven and model-based AI.

This paper is organised as follows. First, we provide the necessary background on automated planning. Then, we review recent applications of automated planning to ITS. In Section IV we discuss the benefits of automated planning applications, and present the classes of explanations that can be generated. In Section V we contextualise the discussed benefits with regards to the recent trends in neurosymbolic AI, and finally in Section VI we give conclusions.

# Automated Planning

Automated planning deals with finding a (partially or totally ordered) sequence of actions transforming the environment from some initial state to a desired goal state (Ghallab et al. 2004). This is done on the basis of a knowledge model, that encodes all the knowledge needed by an automated reasoner to solve the corresponding task. This knowledge model contains predictive information about the actions that can be performed, and in particular how these actions modify the state of the environment when they are applied. Different formalisms have been proposed to express this knowledge. Perhaps the best known formalism is the Planning Domain Description Language (PDDL).

The simplest form of planning, as well as the most studied form of planning, is classical planning (Vallati et al. 2018). In classical planning, the environment is represented by *predicates* whose grounded instances are *atoms*. *States* are defined as sets of atoms (ground predicates). A *planning operator* $`o=(\text{\textit{name}}(o), \text{\textit{pre}}(o), \text{\textit{eff}}^-(o), \text{\textit{eff}}^+(o))`$ is specified such that $`\text{\textit{name}}(o) =
\text{\textit{op\_name}}(x_1,\dots,x_k)`$ ($`\text{\textit{op\_name}}`$ is a unique operator name and $`x_1,\dots x_k`$ are variable symbols (arguments) appearing in the operator), $`\text{\textit{pre}}(o)`$ is a set of predicates representing the operator’s preconditions, $`\text{\textit{eff}}^-(o)`$ and $`\text{\textit{eff}}^+(o)`$ are sets of predicates representing the operator’s negative and positive effects. *Actions* are ground instances of planning operators. An action $`a=(\text{\textit{pre}}(a),\text{\textit{eff}}^-(a),\text{\textit{eff}}^+(a))`$ is *applicable* in a state $`s`$ if and only if $`\text{\textit{pre}}(a)\subseteq s`$. Application of $`a`$ in $`s`$ (if possible) results in a state $`(s\setminus\text{\textit{eff}}^-(a))\cup \text{\textit{eff}}^+(a)`$.

This knowledge is made explicit in two components: a domain model and a problem instance, together forming the knowledge model. When using the dominant family of planning knowledge representation languages – the PDDL, the domain model and problem instance are provided to planners as two different files, and the same domain model is used for all the problems of the application. In the restricted worldview of classical planning, a domain model is specified via sets of predicates and planning operators. A *problem instance* is specified via specific objects, an initial state and set of goal atoms, that need to be achieved. A *solution plan* is a sequence of actions such that a consecutive application of the actions in the plan (starting in the initial state) results in a state that contains all the goal atoms.

The classical planning model can be extended, in order to handle a wider range of constraints and increase expressiveness. For instance, this is the case in Temporal Planning, where actions have a duration and can be applied concurrently (in this case PDDL 2.1 (Fox and Long 2003) can be used for encoding). A further extension is named PDDL+ (Fox and Long 2006), which contains constructs to define hybrid domains, including processes and events. On this matter, the interested reader is referred to (Ghallab et al. 2004) and (Geffner and Bonet 2013). Several classes of planning support uncertainty, for example, in the form of non-deterministic action effects or partially-observable states (Ghallab et al. 2016). Albeit being expressive, these classes of planning are computationally very demanding and can usually solve only very small problems.

# Automated Planning Applications to ITS

Planning and scheduling techniques have already been applied in ITS in the areas of *traffic signal control* and *traffic distribution and routing*. These techniques provide a holistic perspective of the situation and make decisions (e.g., adjusting traffic light cycles) that optimise a given objective function from the global perspective (e.g. an urban region).

Concerning traffic signal control, there are several systems that leverage planning and scheduling techniques. Gulic et al’s system (**Promet?**) involves integrating an AI planning engine into the well known SUMO simulator (López et al. 2018) via a monitoring and execution module called “Intelligent Autonomic System”. The planning model representation was done by PDDL 2.1 (Fox and Long 2003), with no explicit representation of vehicles in the planner. Instead, traffic concentrations on road links are represented by relative density descriptors, such as very-low, low, medium and high. Traffic light change actions are enumerated to cover all the ways that a particular configuration would effect the arrangements of road links. By abstracting away from explicit counts of vehicles, the system can deal with regions containing thousands of vehicles. Also, the close coupling with SUMO demonstrates the use of monitoring and replanning very effectively, and allows exhaustive testing of the system under sets of disturbances (vehicle influx, road closures). The work by Pozanco et al. (Pozanco et al. 2021) exploits a similar approach to those of Gulic et al, but extends it in a number of ways: the most remarkable being the ability to learn and continuously evolve the knowledge model to better adapt to the network behaviour. A different line of work (Vallati et al. 2016; McCluskey and Vallati 2017) exploits PDDL+ for encoding a flow model of vehicles through traffic-light controlled junctions. The length of traffic light phases are under the control of the planner, that can decide to prioritise some traffic flows, in order to reach specified goals (a phase determines which of the flows through that junction are on and have traffic flowing). Goals are specified in terms of numbers of vehicles that are desired on some critical road links. A recent work of Ivankovic et al. (Ivankovic et al. 2022) involves the use of planning techniques that can reason with global state constraints (Haslum et al. 2018). In the context of traffic signal control, global state constraints provide useful information about how a specific decision (e.g. shortening a green phase in some junction) influence the traffic flows in the controlled region. Preliminary results show that the approach, in some cases, outperforms the PDDL+ approaches. The SURTRAC approach utilises a distributed scheduling system which controls traffic signals in urban areas (Xie et al. 2012b; Hu and Smith 2019; Smith 2020). In SURTRAC, each junction is controlled by a scheduling agent that communicates with connected neighbours to predict future traffic demand, and to minimise predicted vehicles waiting time at the traffic signal. It is currently deployed in Pittsburgh, USA, with its distributed approach suggesting good scale-up but less goal flexibility than when utilising a centralised AI planning approach.

Concerning traffic distribution that involves routing of vehicles in controlled regions, AI planning techniques have also been used. Jimoh et al. (Jimoh et al. 2013) pioneered the idea of using AI planning in traffic management as a self-managing component of an autonomic system. Planning was used for re-routing vehicles in urban areas after accident occurrence. Chrpa et al. (Chrpa et al. 2016) leveraged AI planning for urban traffic control for (re)routing vehicles from urban areas to adhere air quality constraints. In particular, the controlled region was divided into zones that imposed constraints on how many vehicles can be present in the region such that the air quality constraints are met. More recent work leverages AI planning for routing individual vehicles in urban regions while aiming to reduce traffic intensity on the road segments within the network that, in consequence, mitigates the risk of traffic congestion in the area (Chrpa et al. 2019). That work uses a classical planning model that considers four different levels of traffic intensity in each road segment, i.e., low, medium, heavy and congested, that are determined by the number of vehicles routed to a particular road segment and the physical capacity of that segment. Navigating vehicles on segments with higher traffic intensity is penalised and hence the planning engine tries to distribute traffic such that the traffic intensity level on the road segments is as low as possible. A subsequent work involves numeric planning, in which the model is specified in PDDL 2.1 language (Vallati and Chrpa 2021). A more recent work in the area uses a PDDL+ model that captures the traffic situation more accurately (Vallati et al. 2021a). One of the most recent works introduces a framework that connects centralised traffic distribution approaches with the SUMO simulator (Švadlenka and Chrpa 2023). Another very recent work in the area leverages the DBSCAN algorithm (Ester et al. 1996) for generating several diverse routes connecting origin and destination locations for considered traffic flows (Švadlenka et al. 2023). The results indicate that the size of the state space the planner has to reason with considerably decreases and allows planners to effectively reason with larger (urban) road networks.

# Benefits of Automated Planning in ITS

It has been argued that explainability plays a crucial role towards the trustworthiness of software systems (Kästner et al. 2021). This is even more prominent in AI, as explainability allows to investigate and understand the reasons behind a given behaviour of an AI-enhanced system. For this reason, in the following we will focus on the explainability of automated planning systems.

On the basis of the presented notion of automated planning, the explainability-related benefits of using this model-based AI approach in the ITS domain can be summarised as follows:

- **Knowledge Models**. The knowledge of the considered problem to be solved is encoded in an abstract formal definition model, for the analysis, reasoning and manipulation by a planning engine in order to solve planning problems (McCluskey et al. 2017). For any well-formed knowledge model there must be a sound interpretation of the dynamics (McCluskey and Porteous 1997; Scala et al. 2023). In other words, the knowledge model must provide a sound, accurate, and valid representation of the reality that is encoded. Due to that, the solutions generated on the basis of the knowledge model can be automatically validated via dedicated tools such as VAL (Howey et al. 2004): there are therefore ways to ensure that solutions are correct with regards to the abstract model of the work. Further, the knowledge model can be used as a simulator. For instance, Bhatnagar et al. (Bhatnagar et al. 2022) presented how to use a knowledge model for simulating traffic movements in an urban region.

- **Generation of Strategies**. Planning engines, i.e. automated reasoners used to generate strategies for solving considered problems, are based on transparent algorithms involving heuristic search (Ghallab et al. 2004), as most of the solvers are designed to deal with combinatorial problems. For this reason, the choices made at each decision point are deterministic, repeatable, and based on a specific choice mechanism. In that, it is always possible to analyse the behaviour that leads to the generated strategy and understand the reasons behind each choice.

- **Traces**. Finally, the execution or validation of a generated strategy can provide execution traces, as a set of pairs (observation, action) which can be used to shed some light on the reasons behind the choices of actions, and also allow a more interactive exploration of what-if scenarios, where alternative options are assessed and compared.

The three above-mentioned aspects ensure that the knowledge on which decisions are taken can be verified and validated, also by non-AI experts provided appropriate tools are designed. The reasoning process can be investigated, and the strategies can be compared to explore alternative options. This provides an ideal ground to explain the behaviour of the AI-based system, and to investigate different relevant aspects of the involved technologies.

Following the existing literature on explainable automated planning (Fox et al. 2017), we now focus on how the components above can support a question-based framework, that is the reference framework for explainable planning. In particular, we consider questions introduced in (Fox et al. 2017) that are relevant to the ITS domain, and that can provide valuable information to traffic experts and traffic engineers interacting with automated planning-based control systems:

- Q1. *Why did you do that?*

- Q2. *Why can’t you do that?*

- Q3. *Why is what you propose to do more efficient than something else?*

To better exemplify how the questions can be exploited by interacting with a planning-based ITS application, let us consider as a case study the example proposed in (Scala et al. 2023), based on traffic light optimisation in PDDL+ (McCluskey and Vallati 2017). The knowledge model encodes the constraints and logic implemented by SCOOT systems to control a set of junctions, and a specific problem instance is provided by describing the initial network conditions (estimated or sensed) and the desired level of service. An excerpt of an initial state definition, goal description, and a generated strategy is provided in Figure <a href="#fig:problem" data-reference-type="ref" data-reference="fig:problem">1</a>. The Figure shows some elements of the PDDL+ knowledge model, in particular a single junction with 4 stages; the goal is to have at least 500 vehicles leaving the controlled region via link3. The generated strategy comes under the form of the list of timestamps when a stage switch has to be performed, and the expected goal achievement time (976.0 seconds after the start of the execution).

In the remainder of this section, we will use this example to illustrate how the three questions can be addressed in an ITS scenario where automated planning is in use to generate strategies.

<figure id="fig:problem" data-latex-placement="h!">
<pre><code>    (:init
      (active j1_stage1)
      (= (cycletime j1) 90)
      (= (maxcycletime j1) 120)
      (= (mincycletime j1) 50)
      (= (defaultgreentime j1_stage1) 45)
      (= (defaultgreentime j1_stage2) 14)
      (contains j1 j1_stage1)
      (contains j1 j1_stage2)
      (contains j1 j1_stage3)
      (contains j1 j1_stage4)
      (= (mingreentime j1_stage1) 10)
      (= (maxgreentime j1_stage1) 120)
      (= (mingreentime j1_stage2) 15)
      (= (maxgreentime j1_stage2) 120) 
      ...
    (:goal
      (&gt; (pculeft link3) 500)
      ...
    *** Generated Strategy
    15.0: (Switch j1_stage4 j1_stage1)
    ...
    60.0: (Switch j1_stage1 J1_stage2)
    976.0: END </code></pre>
<figcaption>Excerpt of a traffic signal optimisation problem, presenting some elements of a single junction with four stages. The block ‘’:init‘’ defines the initial state; ‘’:goal‘’ defines the goal conditions that must be achieved. The lower part of the Figure presents a snippet of a potential solution strategy.</figcaption>
</figure>

## Q1. Why did you do that?

In the example traffic light optimisation problem, and in many ITS problems as well, Q1 is very challenging to answer as it requires considering the interplay between the different automated planning components. A straightforward answer can come from the fact that the action in object is valid according to the knowledge model; the automated reasoner therefore included such action for this reason. It is worth noting that, while potentially trivial, this kind of answers can be useful in scenarios where the boundaries of the logic and behaviour of an encoded system are investigated. A more sophisticated answer can explore the provided traces while taking into account the algorithms implemented by the planning engine to generate the strategy. For instance, considering the heuristics for solving this problem recently proposed by Percassi et al. (Percassi et al. 2023), an answer to the question *Why did you switch from stage 4 to stage 1 after 15 seconds?* can be *The stage switch allows to maximise the flow of vehicles in the direction of the goal link, while respecting the constraints on minimum and maximum stages’ length*.

## Q2. Why can’t you do that?

Turning now our attention to question Q2, it is worth noting that in the interpretation of the question provided by Fox, Long and Magazzeni (Fox et al. 2017) the sense is to explain and justify why a problem can not be solved. In this regard, the knowledge models can be investigated to identify the reasons why a given goal is unachievable by leveraging the work done in the field of planning unsolvability (see for instance (Sreedharan et al. 2019)). Another dimension that this question can allow us to explore is the reason why one specific action can not be performed at a given time. For instance, *Why can not you switch from stage 4 to stage 2 after 10 seconds?*. According to the characteristics of the knowledge model and of the goal to be achieved, there can be different potential answers to the question. One, that is implied by the example provided in Figure <a href="#fig:problem" data-reference-type="ref" data-reference="fig:problem">1</a>, is that such action would be invalid with regards to the logic encoded in the model because after stage 4 only stage 1 can be executed. This kind of explanations could be provided by a validator on the traces, or by an analysis of the encoded knowledge. Under different circumstances, it could be possible to execute the action in object, but its execution would prevent reaching the goal, or would delay the time at which the goal is achieved. Again, these explanations can be obtained by using a validator, or by modifying the way in which the automated reasoner generates a plan to test a different course of actions.

## Q3. Why is what you propose to do more efficient than something else?

This is possibly the most interesting question for the ITS context. It translates into a comparison between different strategies, that can be performed by using the simulation capabilities of the knowledge models (Bhatnagar et al. 2022) or by leveraging on external simulators. In most of the existing applications of automated planning to ITS, this question is implicitly answered via empirical validation. For instance, Percassi et al. (Percassi et al. 2023) compared on historical data planning-generated strategies with the SCOOT strategies that were in operation, while McCluskey and Vallati (McCluskey and Vallati 2017) compared strategies by means of the AIMSUN simulator.

The mentioned approach based on simulation works on complete strategies, that can be fully simulated and can demonstrate the respective performance over time. There is also the more interactive case of requiring explanations for specific actions or decisions taken. In a sense, that case is mostly covered by Q1 above, where the analysis of the planning engine can help clarifying the decisions made. However, in can also be expanded by considering the case where questions like *Why did you switch from stage 4 to stage 1 after 15 seconds and not after 17 seconds?* If the proposed alternative is valid with regards to the encoded model of knowledge, answering this question requires either the comparison of two alternative complete strategies in simulation, or the clear identification of some suboptimalities that may result from the execution of one of the options. The latter is significantly more complicated than the former and, in many cases, it may not be feasible.

# Discussion on Neurosymbolic AI

The reader has probably noticed the stand taken in this paper, where we described the AI field as made by the two traditional classes of approaches, namely data-driven (machine learning) and model-based (symbolic), and focused on the symbolic branch to highlight benefits for the ITS domain. There is also a third option, that consists of hybrid approaches merging the two above-mentioned classes to exploit synergies and strengths. The wider area is termed as neurosymbolic AI (Sarker et al. 2021). However, there is currently a scarcity of approaches where neurosymbolic AI is exploited in an ITS context, and it is therefore challenging to understand the explainability limits of such methods. It is worth highlighting that neurosymbolic AI covers the wide spectrum of hybridisation between data-driven and model-based, from machine learning where symbolic AI is used for optimising the learning to model-based AI where machine learning is only used to clean data. The range of the potential approaches makes it even more complicated to draw a clear picture for the ITS domain.

A promising approach for combining the two “souls” of AI has been proposed in (Fabiano et al. 2023), where the authors introduce a framework for performing automated planning that replicates the way in which the human brain works, as described by Kahneman in *Thinking, fast and slow* (Kahneman 2011). In a nutshell, the underlying idea is to consider machine learning approaches as the fast component of the human way of thinking, and symbolic approaches as the slow element. In routine decisions for well-known and well-tested scenarios, machine learning can take the lead and provide quick results with limited need to explain the process. On more complicated or unusual cases, the model-based component is invoked to generate solutions and to support explainability. While not yet tested in any intelligent transportation system, this architecture holds the promises of exploiting the synergies of the two classes of approaches, without undermining the need for trustworthy interact with human experts.

It should be noted that the benefits of neurosymbolic AI approaches in terms of explainability and trustworthiness would still come from the model-based component, hence the analysis provided in this paper will remain relevant even if this class of hybrid methods would become the standard in the ITS domain.

# Conclusion

In this paper, we discussed the benefits of using Good Old-Fashioned Artificial Intelligence, with a focus on automated planning systems. In particular, we considered automated planning approaches in the Intelligent Transportation Systems domain, with a focus on the importance of explainability for building trust. We have identified three main explainability-related aspects of using automated planning in ITS that can be beneficial, namely knowledge models, generation of strategies, and traces, that allow for the verification and validation of decisions, investigation of the reasoning process, and exploration of alternative options. Furthermore, we have discussed how these components can support a question-based framework for explainable planning, with a particular focus on three questions relevant to the ITS domain: Q1. Why did you do that? Q2. Why can’t you do that? Q3. Why is what you propose to do more efficient than something else?

To illustrate how the above questions can be addressed in an ITS scenario, we have provided an example of traffic light optimisation in PDDL+, where a knowledge model encodes the constraints and logic implemented by SCOOT systems to control a set of junctions, and a specific problem instance is provided by describing the initial network conditions and a desired level of service. We have shown how the generated strategy can be explained by considering the interplay between the different components of the automated planning system, and how the three questions can be answered to provide valuable information to traffic experts and traffic engineers interacting with the system.

As the use of AI in ITS continues to grow, the need for explainable and transparent systems becomes increasingly important, and we believe that automated planning is a promising approach to achieve this goal. Future work will focus on the design of techniques for generating explanations, and on the empirical assessment of the usefulness of the explanations with traffic engineers.

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-8681028" class="csl-entry">

Alsrehin, Nawaf O., Ahmad F. Klaib, and Aws Magableh. 2019. “Intelligent Transportation and Control Systems Using Data Mining and Machine Learning Techniques: A Comprehensive Study.” *IEEE Access* 7: 49830–57.

</div>

<div id="ref-angelov2021explainable" class="csl-entry">

Angelov, Plamen P, Eduardo A Soares, Richard Jiang, Nicholas I Arnold, and Peter M Atkinson. 2021. “Explainable Artificial Intelligence: An Analytical Review.” *Wiley Interdisciplinary Reviews: Data Mining and Knowledge Discovery* 11 (5): e1424.

</div>

<div id="ref-ANTONIOU2019284" class="csl-entry">

Antoniou, Grigoris, Sotiris Batsakis, John Davies, et al. 2019. “Enabling the Use of a Planning Agent for Urban Traffic Management via Enriched and Integrated Urban Data.” *Transportation Research Part C: Emerging Technologies* 98: 284–97.

</div>

<div id="ref-DBLP:conf/itsc/BhatnagarGMMSV22" class="csl-entry">

Bhatnagar, Saumya, Rongge Guo, Keith McCabe, Thomas L. McCluskey, Enrico Scala, and Mauro Vallati. 2022. “Leveraging Artificial Intelligence for Simulating Traffic Signal Strategies.” *25th IEEE International Conference on Intelligent Transportation Systems, ITSC*, 607–12.

</div>

<div id="ref-DBLP:journals/ia/ChrpaMMMV16" class="csl-entry">

Chrpa, Lukás, Daniele Magazzeni, Keith McCabe, Thomas Leo McCluskey, and Mauro Vallati. 2016. “Automated Planning for Urban Traffic Control: Strategic Vehicle Routing to Respect Air Quality Limitations.” *Intelligenza Artificiale* 10 (2): 113–28.

</div>

<div id="ref-ChrpaVP19" class="csl-entry">

Chrpa, Lukás, Mauro Vallati, and Simon Parkinson. 2019. “Exploiting Automated Planning for Efficient Centralized Vehicle Routing and Mitigating Congestion in Urban Road Networks.” *Proceedings of SIGAPP*.

</div>

<div id="ref-strathprints77021" class="csl-entry">

Eifler, Rebecca, Michael Cashmore, Jörg Hoffmann, Daniele Magazzeni, and Marcel Steinmetz. 2019. “Explaining the Space of Plans through Plan-Property Dependencies.” *Proceedings of the 2nd Workshop on Explainable Planning (XAIP 2019)*, 61–68.

</div>

<div id="ref-Ester96adensity-based" class="csl-entry">

Ester, Martin, Hans-Peter Kriegel, Jörg Sander, and Xiaowei Xu. 1996. “A Density-Based Algorithm for Discovering Clusters in Large Spatial Databases with Noise.” *The Second International Conference on Knowledge Discovery and Data Mining*, 226–31.

</div>

<div id="ref-fabiano2023fast" class="csl-entry">

Fabiano, Francesco, Vishal Pallagani, Marianna Bergamaschi Ganapini, et al. 2023. “Fast and Slow Planning.” *arXiv Preprint arXiv:2303.04283*.

</div>

<div id="ref-FoxL03" class="csl-entry">

Fox, Maria, and Derek Long. 2003. “PDDL2.1: An Extension to PDDL for Expressing Temporal Planning Domains.” *J. Artif. Intell. Res.* 20: 61–124.

</div>

<div id="ref-FoxL06" class="csl-entry">

Fox, Maria, and Derek Long. 2006. “Modelling Mixed Discrete-Continuous Domains for Planning.” *J. Artif. Intell. Res.* 27: 235–97.

</div>

<div id="ref-fox2017explainable" class="csl-entry">

Fox, Maria, Derek Long, and Daniele Magazzeni. 2017. “Explainable Planning.” *arXiv Preprint arXiv:1709.10256*.

</div>

<div id="ref-planning2" class="csl-entry">

Geffner, Hector, and Blai Bonet. 2013. *A Concise Introduction to Models and Methods for Automated Planning*. Synthesis Lectures on Artificial Intelligence and Machine Learning. Morgan & Claypool Publishers.

</div>

<div id="ref-DBLP:books/cu/GNT2016" class="csl-entry">

Ghallab, Malik, Dana S. Nau, and Paolo Traverso. 2016. *Automated Planning and Acting*. Cambridge University Press.

</div>

<div id="ref-ghallab2004automated" class="csl-entry">

Ghallab, Malik, Dana Nau, and Paolo Traverso. 2004. *Automated Planning: Theory and Practice*. Elsevier.

</div>

<div id="ref-gunning2019xai" class="csl-entry">

Gunning, David, Mark Stefik, Jaesik Choi, Timothy Miller, Simone Stumpf, and Guang-Zhong Yang. 2019. “XAI—Explainable Artificial Intelligence.” *Science Robotics* 4 (37).

</div>

<div id="ref-DBLP:journals/jair/HaslumIR0TSN18" class="csl-entry">

Haslum, Patrik, Franc Ivankovic, Miquel Ramı́rez, et al. 2018. “Extending Classical Planning with State Constraints: Heuristics and Search for Optimal Planning.” *J. Artif. Intell. Res.* 62: 373–431.

</div>

<div id="ref-haugeland1989artificial" class="csl-entry">

Haugeland, John. 1989. *Artificial Intelligence: The Very Idea*. MIT press.

</div>

<div id="ref-herath2022adoption" class="csl-entry">

Herath, HMKKMB, and Mamta Mittal. 2022. “Adoption of Artificial Intelligence in Smart Cities: A Comprehensive Review.” *International Journal of Information Management Data Insights* 2 (1).

</div>

<div id="ref-hoffmann2019explainable" class="csl-entry">

Hoffmann, Jörg, and Daniele Magazzeni. 2019. “Explainable AI Planning (XAIP): Overview and the Case of Contrastive Explanation.” *Reasoning Web. Explainable Artificial Intelligence*, 277–82.

</div>

<div id="ref-howey2004val" class="csl-entry">

Howey, Richard, Derek Long, and Maria Fox. 2004. “VAL: Automatic Plan Validation, Continuous Effects and Mixed Initiative Planning Using PDDL.” *16th IEEE International Conference on Tools with Artificial Intelligence*, 294–301.

</div>

<div id="ref-DBLP:conf/aips/HuS19" class="csl-entry">

Hu, Hsu-Chieh, and Stephen F. Smith. 2019. “Using Bi-Directional Information Exchange to Improve Decentralized Schedule-Driven Traffic Control.” *Proceedings of the Twenty-Ninth International Conference on Automated Planning and Scheduling, ICAPS*, 200–208.

</div>

<div id="ref-DBLP:conf/socs/IvankovicVCR22" class="csl-entry">

Ivankovic, Franc, Mauro Vallati, Lukás Chrpa, and Marco Roveri. 2022. “Urban Traffic Control via Planning with Global State Constraints (Extended Abstract).” *Proceedings of the Fifteenth International Symposium on Combinatorial Search, SOCS 2022, Vienna, Austria, July 21-23, 2022*, 291–93.

</div>

<div id="ref-DBLP:conf/itsc/JimohCMS13" class="csl-entry">

Jimoh, Falilat, Lukás Chrpa, Thomas Leo McCluskey, and Shahin Shah. 2013. “Towards Application of Automated Planning in Urban Traffic Control.” *16th International IEEE Conference on Intelligent Transportation Systems, ITSC 2013, the Hague, the Netherlands, October 6-9, 2013*, 985–90.

</div>

<div id="ref-kahneman2011thinking" class="csl-entry">

Kahneman, Daniel. 2011. *Thinking, Fast and Slow*. Macmillan.

</div>

<div id="ref-9582305" class="csl-entry">

Kästner, Lena, Markus Langer, Veronika Lazar, Astrid Schomäcker, Timo Speith, and Sarah Sterz. 2021. “On the Relation of Trust and Explainability: Why to Engineer for Trustworthiness.” *2021 IEEE 29th International Requirements Engineering Conference Workshops (REW)*, 169–75.

</div>

<div id="ref-strathprints69957" class="csl-entry">

Krarup, Benjamin, Michael Cashmore, Daniele Magazzeni, and Tim Miller. 2019. “Model-Based Contrastive Explanations for Explainable Planning.” *ICAPS 2019 Workshop on Explainable AI Planning (XAIP)*.

</div>

<div id="ref-SUMO2018" class="csl-entry">

López, Pablo Álvarez, Michael Behrisch, Laura Bieker-Walz, et al. 2018. “Microscopic Traffic Simulation Using SUMO.” *21st International Conference on Intelligent Transportation Systems, ITSC*, 2575–82.

</div>

<div id="ref-DBLP:journals/ai/McCluskeyP97" class="csl-entry">

McCluskey, Thomas Leo, and J. M. Porteous. 1997. “Engineering and Compiling Planning Domain Models to Promote Validity and Efficiency.” *Artif. Intell.* 95 (1): 1–65.

</div>

<div id="ref-DBLP:conf/aips/McCluskeyV17" class="csl-entry">

McCluskey, Thomas Leo, and Mauro Vallati. 2017. “Embedding Automated Planning within Urban Traffic Management Operations.” *Proceedings of ICAPS*, 391–99.

</div>

<div id="ref-DBLP:conf/kcap/McCluskeyVV17" class="csl-entry">

McCluskey, Thomas Leo, Tiago Stegun Vaquero, and Mauro Vallati. 2017. “Engineering Knowledge for Automated Planning: Towards a Notion of Quality.” *Proceedings of the Knowledge Capture Conference, K-CAP*, 14:1–8.

</div>

<div id="ref-percassi2023efficient" class="csl-entry">

Percassi, Francesco, Saumya Bhatnagar, Rongge Guo, Keith McCabe, Lee McCluskey, and Mauro Vallati. 2023. “An Efficient Heuristic for AI-Based Urban Traffic Control.” *8th International Conference on Models and Technologies for Intelligent Transportation Systems (MT-ITS)*.

</div>

<div id="ref-pozanco2021line" class="csl-entry">

Pozanco, Alberto, Susana Fernández, and Daniel Borrajo. 2021. “On-Line Modelling and Planning for Urban Traffic Control.” *Expert Systems*.

</div>

<div id="ref-RJAB2023101814" class="csl-entry">

Rjab, Amal Ben, Sehl Mellouli, and Jacqueline Corbett. 2023. “Barriers to Artificial Intelligence Adoption in Smart Cities: A Systematic Literature Review and Research Agenda.” *Government Information Quarterly*, 101814.

</div>

<div id="ref-sarker2021neuro" class="csl-entry">

Sarker, Md Kamruzzaman, Lu Zhou, Aaron Eberhart, and Pascal Hitzler. 2021. “Neuro-Symbolic Artificial Intelligence.” *AI Communications* 34 (3): 197–209.

</div>

<div id="ref-10.1007/978-3-031-27181-6_12" class="csl-entry">

Scala, Enrico, Thomas L. McCluskey, and Mauro Vallati. 2023. “Verification of Numeric Planning Problems through Domain Dynamic Consistency.” *Proceedings of AIxIA 2022 – Advances in Artificial Intelligence*, 171–83.

</div>

<div id="ref-DBLP:journals/aim/Smith20" class="csl-entry">

Smith, Stephen F. 2020. “Smart Infrastructure for Future Urban Mobility.” *AI Mag.* 41 (1): 5–18.

</div>

<div id="ref-sreedharan2019can" class="csl-entry">

Sreedharan, Sarath, Siddharth Srivastava, David Smith, and Subbarao Kambhampati. 2019. “Why Can’t You Do That HAL? Explaining Unsolvability of Planning Tasks.” *International Joint Conference on Artificial Intelligence*.

</div>

<div id="ref-flairs23" class="csl-entry">

Švadlenka, Matyáš, and Lukáš Chrpa. 2023. “Towards a Framework for Intelligent Urban Traffic Routing.” *Proceedings of the Thirty-Sixth International Florida Artificial Intelligence Research Society Conference, FLAIRS 2023*.

</div>

<div id="ref-SvadlenkaCV23" class="csl-entry">

Švadlenka, Matyáš, Lukás Chrpa, and Mauro Vallati. 2023. “Improving the Scalability of Automated Planning-Based Vehicle Routing via Smart Routes Identification.” *8th International Conference on Models and Technologies for Intelligent Transportation Systems, MT-ITS*, to appear.

</div>

<div id="ref-ULLAH2020313" class="csl-entry">

Ullah, Zaib, Fadi Al-Turjman, Leonardo Mostarda, and Roberto Gagliardi. 2020. “Applications of Artificial Intelligence and Machine Learning in Smart Cities.” *Computer Communications* 154: 313–23.

</div>

<div id="ref-VallatiC21" class="csl-entry">

Vallati, Mauro, and Lukás Chrpa. 2021. “Effective Real-Time Urban Traffic Routing: An Automated Planning Approach.” *7th International Conference on Models and Technologies for Intelligent Transportation Systems, MT-ITS*, 1–6.

</div>

<div id="ref-DBLP:journals/ker/VallatiCM18" class="csl-entry">

Vallati, Mauro, Lukás Chrpa, and Thomas Leo McCluskey. 2018. “What You Always Wanted to Know about the Deterministic Part of the International Planning Competition (IPC) 2014 (but Were Too Afraid to Ask).” *Knowl. Eng. Rev.* 33: e3.

</div>

<div id="ref-DBLP:conf/aaai/VallatiMSCM16" class="csl-entry">

Vallati, Mauro, Daniele Magazzeni, Bart De Schutter, Lukás Chrpa, and Thomas Leo McCluskey. 2016. “Efficient Macroscopic Urban Traffic Models for Reducing Congestion: A PDDL+ Planning Approach.” *Proceedings of AAAI*, 3188–94.

</div>

<div id="ref-VallatiSC21" class="csl-entry">

Vallati, Mauro, Enrico Scala, and Lukás Chrpa. 2021a. “A Hybrid Automated Planning Approach for Urban Real-Time Routing of Connected Vehicles.” *24th IEEE International Intelligent Transportation Systems Conference, ITSC*, 3821–26.

</div>

<div id="ref-DBLP:conf/itsc/VallatiSC21" class="csl-entry">

Vallati, Mauro, Enrico Scala, and Lukás Chrpa. 2021b. “A Hybrid Automated Planning Approach for Urban Real-Time Routing of Connected Vehicles.” *Proceedings of ITSC*, 3821–26.

</div>

<div id="ref-9294213" class="csl-entry">

Wollenstein-Betech, Salomón, Christian Muise, Christos G. Cassandras, Ioannis Ch. Paschalidis, and Yasaman Khazaeni. 2020. “Explainability of Intelligent Transportation Systems Using Knowledge Compilation: A Traffic Light Controller Case.” *2020 IEEE 23rd International Conference on Intelligent Transportation Systems (ITSC)*, 1–6.

</div>

<div id="ref-xie2012schedule" class="csl-entry">

Xie, Xiao-Feng, Stephen Smith, and Gregory Barlow. 2012a. “Schedule-Driven Coordination for Real-Time Traffic Network Control.” *Proceedings of ICAPS*.

</div>

<div id="ref-Smith12" class="csl-entry">

Xie, Xiao-Feng, Stephen Smith, and Gregory Barlow. 2012b. “Schedule-Driven Coordination for Real-Time Trafﬁc Network Control.” *Proceedings of the 22nd International Conference on Automated Planning and Scheduling (ICAPS)*, 323–31.

</div>

<div id="ref-yampolskiy2020unexplainability" class="csl-entry">

Yampolskiy, Roman V. 2020. “Unexplainability and Incomprehensibility of AI.” *Journal of Artificial Intelligence and Consciousness* 7 (02): 277–91.

</div>

</div>

[^1]: $`^{1}`$Mauro Vallati is with the University of Huddersfield, Huddersfield, UK. Mauro Vallati was supported by a UKRI Future Leaders Fellowship \[grant number MR/T041196/1\]. `m.vallati@hud.ac.uk`

[^2]: $`^{2}`$Lukáš Chrpa is with the Czech Technical University in Prague, Prague, Czechia. Lukáš is supported by Czech Science Foundation project no. 23-05575S.
