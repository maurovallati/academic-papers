---
title: "A General Approach for Configuring PDDL Problem Models"
authors: ["Mauro Vallati", "Ivan Serina"]
venue: "Proceedings of the Twenty-Eighth International Conference on Automated Planning and Scheduling, ICAPS 2018, Delft, The Netherlands, June 24-29, 2018"
year: 2018
type: "conference"
url: "https://aaai.org/ocs/index.php/ICAPS/ICAPS18/paper/view/17624"
pages: "431-436"
publisher: "AAAI Press"
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:conf/aips/VallatiS18"
abstract: "The development of a large number of domain-independent planners is leading to the use of planning engines in a wide range of applications. This is despite the complexity issues inherent in plan generation, which are exacerbated by the separation of planner logic from domain knowledge. However, this separation supports the use of reformulation and configuration techniques, which transform the model representation in order to improve the planner's performance. In this paper, we investigate how the performance of domain-independent planners can be improved by problem model configuration. We introduce a fully automated method for this configuration task, that considers problem-specific aspects extracted by exploiting a problem- and domain-independent representation of the instance. Our extensive experimental analysis shows that this reformulation technique can have a significant impact on planners' performance."
---

> **Author accepted manuscript.** Mauro Vallati, Ivan Serina. A General Approach for Configuring PDDL Problem Models. Proceedings of the Twenty-Eighth International Conference on Automated Planning and Scheduling, ICAPS 2018, Delft, The Netherlands, June 24-29, 2018, 2018.

# A General Approach for Configuring PDDL Problem Models

Mauro Vallati, Ivan Serina

## Abstract

The development of a large number of domain-independent planners is leading to the use of planning engines in a wide range of applications. This is despite the complexity issues inherent in plan generation, which are exacerbated by the separation of planner logic from domain knowledge. However, this separation supports the use of reformulation and configuration techniques, which transform the model representation in order to improve the planner's performance. In this paper, we investigate how the performance of domain-independent planners can be improved by problem model configuration. We introduce a fully automated method for this configuration task, that considers problem-specific aspects extracted by exploiting a problem- and domain-independent representation of the instance. Our extensive experimental analysis shows that this reformulation technique can have a significant impact on planners' performance.

# Introduction

Domain-independent planning engines can now be exploited as embedded components within a larger framework. Since they accept the domain and problem description in a standardized interface language (often PDDL) and return plans using the same syntax, they can be interchanged without modifying the rest of the system.

This modular approach also supports the use of reformulation and configuration techniques which can automatically re-formulate or re-represent the domain model and/or problem description in order to increase the efficiency of a planner and increase the number of solved problems. Types of reformulation include macro-learning (Botea et al. 2005; Newton et al. 2007), action schema splitting (Areces et al. 2014) and entanglements (Chrpa and McCluskey 2012): here the model is transformed to a more efficient form that is fed into the planner.

Among the other reformulation approaches, ordering in planning models has also shown to have considerable impact on the planning process (Howe and Dahlman 2002). Recently, Vallati et al. (2015) ((2015)) developed an approach that automatically configures domain models by re-ordering their elements. The underlying idea is that the way in which operators are encoded in PDDL carries some knowledge about the expected use of the corresponding actions. Such knowledge can therefore be exploited for providing a more suitable ordering of operators, for improving the performance of the planner that will be used for solving the given problem.

In this context, we propose an approach for performing the automatic configuration of PDDL *problem models*, in terms of ordering of propositional facts in the initial and goal states. Notably, this reformulation task is very different from domain model configuration (Vallati et al. 2015), as it requires to reason with both domain- and problem-related knowledge in order to be efficient and effective. Intuitively, it is not worth to design a problem-specific configuration technique, as performance improvement will be outweighed by the configuration overhead. Instead, a domain-specific configuration must be identified, and applied on problem models on the basis of the objects and predicates involved. In order to deal with the mentioned configuration challenges, we rely on the Planning Encoding Graph representation (Serina 2010) of problems, that provides a domain- and problem-independent, yet extremely informative, ground for performing the configuration. Through comprehensive experiments using five planners on seven planning domains, we demonstrate that problem model configuration has a remarkable impact on performance, and we show how it relates with the existing domain model configuration. Next to making a significant contribution to planning speed-up, this work provides some guidelines to encode problem models in order to maximise expected planners’ performance.

# Problem Model Configuration

In this section, we first describe the degrees of freedom in problem models. After that, we briefly introduce the Planning Encoding Graph, and we show how it has been exploited for the automated configuration of problem models.

## Degrees of Freedom in Problem Models

The problem model describes, according to a corresponding domain model, an actual instance to solve. The main components of a problem models are the descriptions of the initial and goal states, that come under the form of lists of propositional facts. Currently, those lists are not ordered following a principled approach. Orders may derive from the way in which generators have been engineered, alphabetical order, or following the intuitions of knowledge engineers.

Here we focus on the following question: *given the facts of the initial and goal states of a problem model, in which order should they be listed so as to maximise the performance of a given domain-independent planner?*

As it is apparent, differently from the configuration of a domain model, the configuration of a problem model should be problem-specific, but should work for all the problems sharing the same domain model. In other words, the configuration process should be able to identify a domain-wise general configuration, that is then exploited to configure a problem model according to the specific problem facts and structure. This is because it would be extremely costly, and pointless, to design a configuration approach that needs to be tailored for every single problem model, as the time spent in learning the configuration would significantly overcome any performance boost.

A structure that is able to support the depicted configuration process, i.e. to combine together domain-specific aspects and problem-specific features is the Planning Encoding Graph (PEG) (Serina 2010). We used the PEG for extracting information to be used in the configuration process.

## The Planning Encoding Graph

The underlying idea of the PEG is to provide a description of the “topology” of a planning problem without making assumptions on the domain structure or regarding the importance of specific problem features for the encoding.

The PEG of a planning problem $`\Pi`$ is the union of the directed labelled graphs encoding the initial and goal facts. The *Initial Fact Encoding Graph* of a propositional initial fact $`{p}=(\rho ~~ o_1\dots o_n)`$ – where $`\rho`$ is the predicate symbol of $`p`$ and $`o_1, \ldots, o_n`$ are the corresponding problem objects – is a directed graph where the first node is a predicate node $`I_{\rho}`$, which is connected with $`o_1`$ by an arc with label $`\{I_{\rho}^{0,1}\}`$. The object node $`o_i`$ is labelled with the type of the object $`o_i`$ and it is connected with all the remaining nodes $`o_j`$ by an arc with label $`\{I_{\rho}^{i,j}\}`$. Differently from other data structures, the PEG is compact, extremely quick to generate and analyse since the time required for building it is directly proportional to the number of initial and goal facts of the problem considered, and yet it gives useful information about the structure of the problem as confirmed by its usefulness in case-based planning (Bonisoli et al. 2015; Vallati et al. 2016).

For example, considering the initial fact $`\tt (on \; C \; A)`$ of our running example of Figure <a href="#fig:exPEG" data-reference-type="ref" data-reference="fig:exPEG">1</a>, it determines an Initial Fact Encoding Graph that connects the $`I_{on}`$ predicate node to the $`\tt C`$ node (the label of this arc is $`\{I_{on}^{0,1}\}`$), which is connected with the node $`{\tt A}`$ by an arc with label $`\{I_{on}^{1,2}\}`$. The object nodes $`\tt A`$ and $`\tt C`$ are labelled by the corresponding object type $`{\tt (block)}`$. Similarly, it is possible to define the *Goal Fact Encoding Graph* of a propositional goal $`p`$ using the token $`G_{\rho}`$ instead of token $`I_{\rho}`$.

<figure id="fig:exPEG" data-latex-placement="tbp">
<embed src="figures/matching-graph.png" style="width:44.0%" />
<figcaption> <span id="fig:exPEG" data-label="fig:exPEG"></span> Planning Encoding Graph for a planning problem in the BlocksWorld domain. </figcaption>
</figure>

Using this representation and the instantiable actions associated to a specific planning problem, we can extract a large amount of information that allows to define a set of features that characterize it. In particular, we can derive for each propositional fact $`p`$ of our planning problem: the number of actions of which it is (*i*) precondition, (*ii*) additive effect, (*iii*) delete effect, the sum of the (*iv*) input and (*v*) output degree sequences of the object nodes of $`p`$ considering only arcs derived by initial facts, the sum of the (*vi*) input and (*vii*) output degree sequences of the object nodes of $`p`$ considering only arcs derived by goal facts, the (*viii*) degree sequence of the predicate node related to $`p`$ derived by initial facts, the (*ix*) degree sequence of the predicate node related to $`p`$ derived by goal facts, the total (*x*) number of arcs that connect two object nodes of $`p`$, the total (*xi*) number of arcs that connect a predicate node related to $`p`$ to an object node of $`p`$, the (*xii*) total number of arcs of the PEG associated to $`p`$ and finally (*xiii*) if $`p`$ is/not an inertial fact[^1].

## Configuration of Problem Models

In this work we use the state-of-the-art SMAC (Hutter et al. 2011) configuration approach for identifying a domain-wise configuration of problem models that improves the runtime performance of a given domain-independent planner. Runtime performance are measured by considering the Penalised Average Runtime (PAR10). It is the average runtime where unsolved instances count as 10\*cutoff time. PAR10 is a metric usually exploited in machine learning and algorithm configuration techniques, as it allows to consider coverage and runtime at the same time.

SMAC uses predictive models of performance (Frank Hutter et al. 2014) to guide its search for good configurations. More precisely, it uses previously observed $`\langle{}`$configuration, performance$`\rangle{}`$ pairs $`\langle{}c, f(c)\rangle{}`$ and supervised machine learning (random forests (Breiman 2001)) to learn a function $`\hat{f}:\mathcal{C} \rightarrow \mathds{R}`$ that predicts the performance of arbitrary parameter configurations.

There are different ways for encoding the degrees of freedom in problem models as parameters, mainly because orders are not natively supported by general configuration techniques. Here we generate 12 continuous parameters, which corresponds to the aforementioned features extracted from the PEG and from the instantiable actions of the given problem. These 12 parameters can be used for ordering either the initial state or the goal state, which leads to 24 parameters in total. Two additional categorical selectors are included: one which allows to decide if the order used for listing initial state facts must be the same used for ordering the goal state or not, and the other allows to decide if inertial facts have to be listed on top (bottom) of the list or not.

Each continuous parameter has associated a real value in the interval $`[-1.0, +1.0]`$ which represents (in absolute value) the weight given to the corresponding feature when exploited as an ordering criterion. Thus, the configuration space is $`\Sigma = [-1.0,+1.0]^{24} \times 3 \times 2`$, where 3 are the possible values of the parameter on the importance of inertial facts, and 2 are the possible values of the categorical parameter describing whether the goal facts should be listed according to the order used for the initial state ones or not. A configuration $`\sigma`$ instantiates each of the 26 parameters, and can be used on any problem model of the considered domain. Given a problem model and a configuration $`\sigma`$, the corresponding problem configuration is obtained as follows. For each propositional fact in the initial state, an ordering score $`o(p)`$ is defined as:

``` math
\begin{equation}
\label{eq:ordering}o(p) =  \sum_{c \in C} (value(p,c) \times weight(c)) + inertial(p)
\end{equation}
```

where $`c`$ is a continuous ordering criterion in the set $`C`$ of the 24 available continuous parameters, $`value(p,c)`$ is the numerical value of the corresponding aspect for the propositional fact $`p`$, and $`weight(c)`$ is the weight assigned to the corresponding continuous parameter by the configuration technique. $`inertial(p)`$ is an offset that, according to the value of the corresponding parameter, can prioritise (deprioritise) inertial facts. It should be noted that $`value(p,c)`$ takes into account all the components of $`p`$ in the PEG, i.e. the predicate and object(s) nodes. If the 26th parameter is set to force the order of goal facts to be the same of the order of initial state facts, then propositional facts in the goal state are ordered using the same $`weight(c)`$ values used for the initial facts. Otherwise, the $`weight(c)`$ values provided via the 12 goal-specific parameters are considered instead.

Propositional facts are then listed according to their $`o(p)`$, following a descending order. Ties are broken following the order in the “original” problem model. Notably, the weight assigned to an ordering criterion can be negative: this allows the configurator to “push” propositional facts with an high value of the corresponding aspect later in the list.

For instance, let us consider the initial state of the problem presented in Figure <a href="#fig:exPEG" data-reference-type="ref" data-reference="fig:exPEG">1</a>. Suppose that we are interested in listing propositional facts according to the total number of arcs they are involved in the PEG (feature *xii* in the previous section). This can be done by leaving all the parameters to the default value $`0.0`$, but the one controlling feature *xii* to $`1.0`$. Propositional facts in the initial state would then be listed as follows:

Original:  
`(on-table A), (on-table B), (on C A), (clear C), (clear B), (handempty)`

Configured:  
`(on C A), (on-table B), (on-table A), (clear B), (clear C), (handempty)`

Considering only feature *xii*, the fact `(on C A)` has a $`o(p)`$ score of $`(3 + 4 + 4) \times 1.0 = 11`$: `on` is involved in 3 arcs (two from the goal state, and one from the initial state) and `C` and `A` are involved in $`4`$ arcs each; while considering the fact `(on-table A)`, it has a score of $`(2 + 4 ) \times 1.0 = 6`$.

# Experimental Analysis

We selected 5 planners, based on their performance in the Agile track of IPC 2014 and/or the use of different planning approaches: Lama (Richter and Westphal 2010), Lpg (Gerevini et al. 2003), Madagascar (Mp) (Rintanen 2014), Probe (Lipovetzky et al. 2014), and Yahsp3 (Vidal 2014). No portfolio-based planners were included, but by improving the best basic planners the performance of portfolios based on them can also be expected to improve.

<div class="center">

<table id="tab:exp1">
<caption>Results in terms of PAR10, percentage of solved problems and IPC score, of planners running on original problem models (O) and configured models (C). Bold indicates statistically different PAR10 performance. IPC score was calculated separately for each planner, considering only the performance of its two domain model configurations. Therefore, IPC scores cannot be compared across planners. </caption>
<tbody>
<tr>
<td style="text-align: left;"></td>
<td colspan="2" style="text-align: center;">PAR10</td>
<td colspan="2" style="text-align: center;">Solved</td>
<td colspan="2" style="text-align: center;">IPC score</td>
</tr>
<tr>
<td style="text-align: left;">Planner</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">O</td>
</tr>
<tr>
<td colspan="7" style="text-align: center;"><strong>BlocksWorld</strong></td>
</tr>
<tr>
<td style="text-align: left;">Lama</td>
<td style="text-align: center;">7.3</td>
<td style="text-align: center;">7.6</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">53.0</td>
<td style="text-align: center;">51.3</td>
</tr>
<tr>
<td style="text-align: left;">Lpg</td>
<td style="text-align: center;"><strong>6.5</strong></td>
<td style="text-align: center;">8.7</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">51.8</td>
<td style="text-align: center;">46.2</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">555.3</td>
<td style="text-align: center;">556.3</td>
<td style="text-align: center;">82.0</td>
<td style="text-align: center;">82.0</td>
<td style="text-align: center;">40.7</td>
<td style="text-align: center;">39.6</td>
</tr>
<tr>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;"><strong>12.2</strong></td>
<td style="text-align: center;">15.8</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">54.8</td>
<td style="text-align: center;">49.7</td>
</tr>
<tr>
<td style="text-align: left;">Yahsp3</td>
<td style="text-align: center;"><strong>6.6</strong></td>
<td style="text-align: center;">7.9</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">50.0</td>
<td style="text-align: center;">42.1</td>
</tr>
<tr>
<td colspan="7" style="text-align: center;"><strong>Depots</strong></td>
</tr>
<tr>
<td style="text-align: left;">Lama</td>
<td style="text-align: center;">2241.2</td>
<td style="text-align: center;">2303.3</td>
<td style="text-align: center;">26.0</td>
<td style="text-align: center;">24.0</td>
<td style="text-align: center;">12.7</td>
<td style="text-align: center;">11.1</td>
</tr>
<tr>
<td style="text-align: left;">Lpg</td>
<td style="text-align: center;"><strong>1.4</strong></td>
<td style="text-align: center;">13.7</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">48.4</td>
<td style="text-align: center;">35.6</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;"><strong>1.6</strong></td>
<td style="text-align: center;">62.8</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">98.0</td>
<td style="text-align: center;">50.0</td>
<td style="text-align: center;">40.9</td>
</tr>
<tr>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;"><strong>5.4</strong></td>
<td style="text-align: center;">7.9</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">50.0</td>
<td style="text-align: center;">43.8</td>
</tr>
<tr>
<td style="text-align: left;">Yahsp3</td>
<td style="text-align: center;">427.4</td>
<td style="text-align: center;">481.5</td>
<td style="text-align: center;">86.0</td>
<td style="text-align: center;">84.0</td>
<td style="text-align: center;">37.9</td>
<td style="text-align: center;">37.9</td>
</tr>
<tr>
<td colspan="7" style="text-align: center;"><strong>Matching-Bw</strong></td>
</tr>
<tr>
<td style="text-align: left;">Lama</td>
<td style="text-align: center;">362.6</td>
<td style="text-align: center;">422.3</td>
<td style="text-align: center;">88.0</td>
<td style="text-align: center;">86.0</td>
<td style="text-align: center;">41.9</td>
<td style="text-align: center;">41.4</td>
</tr>
<tr>
<td style="text-align: left;">Lpg</td>
<td style="text-align: center;"><strong>1446.3</strong></td>
<td style="text-align: center;">1685.0</td>
<td style="text-align: center;">52.0</td>
<td style="text-align: center;">44.0</td>
<td style="text-align: center;">22.2</td>
<td style="text-align: center;">20.6</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">3000.0</td>
<td style="text-align: center;">3000.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">1397.9</td>
<td style="text-align: center;">1456.7</td>
<td style="text-align: center;">54.0</td>
<td style="text-align: center;">52.0</td>
<td style="text-align: center;">26.3</td>
<td style="text-align: center;">23.0</td>
</tr>
<tr>
<td style="text-align: left;">Yahsp3</td>
<td style="text-align: center;"><strong>184.1</strong></td>
<td style="text-align: center;">307.9</td>
<td style="text-align: center;">94.0</td>
<td style="text-align: center;">90.0</td>
<td style="text-align: center;">43.4</td>
<td style="text-align: center;">33.9</td>
</tr>
<tr>
<td colspan="7" style="text-align: center;"><strong>Parking</strong></td>
</tr>
<tr>
<td style="text-align: left;">Lama</td>
<td style="text-align: center;">783.5</td>
<td style="text-align: center;">895.2</td>
<td style="text-align: center;">75.0</td>
<td style="text-align: center;">71.4</td>
<td style="text-align: center;">39.6</td>
<td style="text-align: center;">37.0</td>
</tr>
<tr>
<td style="text-align: left;">Lpg</td>
<td style="text-align: center;">2683.8</td>
<td style="text-align: center;">2845.4</td>
<td style="text-align: center;">10.7</td>
<td style="text-align: center;">5.4</td>
<td style="text-align: center;">5.8</td>
<td style="text-align: center;">2.3</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;"><strong>1241.7</strong></td>
<td style="text-align: center;">1670.1</td>
<td style="text-align: center;">58.9</td>
<td style="text-align: center;">44.6</td>
<td style="text-align: center;">32.9</td>
<td style="text-align: center;">20.2</td>
</tr>
<tr>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">1156.3</td>
<td style="text-align: center;">1263.9</td>
<td style="text-align: center;">62.5</td>
<td style="text-align: center;">58.9</td>
<td style="text-align: center;">32.1</td>
<td style="text-align: center;">29.0</td>
</tr>
<tr>
<td style="text-align: left;">Yahsp3</td>
<td style="text-align: center;">1840.2</td>
<td style="text-align: center;">1844.5</td>
<td style="text-align: center;">39.3</td>
<td style="text-align: center;">39.3</td>
<td style="text-align: center;">21.4</td>
<td style="text-align: center;">20.5</td>
</tr>
<tr>
<td colspan="7" style="text-align: center;"><strong>Rovers</strong></td>
</tr>
<tr>
<td style="text-align: left;">Lama</td>
<td style="text-align: center;">69.0</td>
<td style="text-align: center;">67.8</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">59.3</td>
<td style="text-align: center;">59.7</td>
</tr>
<tr>
<td style="text-align: left;">Lpg</td>
<td style="text-align: center;">19.8</td>
<td style="text-align: center;">19.4</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">57.0</td>
<td style="text-align: center;">57.6</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">3000.0</td>
<td style="text-align: center;">3000.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">3000.0</td>
<td style="text-align: center;">3000.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">Yahsp3</td>
<td style="text-align: center;">5.4</td>
<td style="text-align: center;">5.3</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">59.3</td>
<td style="text-align: center;">59.3</td>
</tr>
<tr>
<td colspan="7" style="text-align: center;"><strong>Tetris</strong></td>
</tr>
<tr>
<td style="text-align: left;">Lama</td>
<td style="text-align: center;">1249.3</td>
<td style="text-align: center;">1304.3</td>
<td style="text-align: center;">59.3</td>
<td style="text-align: center;">57.4</td>
<td style="text-align: center;">31.2</td>
<td style="text-align: center;">29.0</td>
</tr>
<tr>
<td style="text-align: left;">Lpg</td>
<td style="text-align: center;">2562.0</td>
<td style="text-align: center;">2670.1</td>
<td style="text-align: center;">14.8</td>
<td style="text-align: center;">11.1</td>
<td style="text-align: center;">7.9</td>
<td style="text-align: center;">4.9</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">2234.9</td>
<td style="text-align: center;">2234.9</td>
<td style="text-align: center;">25.9</td>
<td style="text-align: center;">25.9</td>
<td style="text-align: center;">14.0</td>
<td style="text-align: center;">13.7</td>
</tr>
<tr>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">810.0</td>
<td style="text-align: center;">866.7</td>
<td style="text-align: center;">74.1</td>
<td style="text-align: center;">72.2</td>
<td style="text-align: center;">38.7</td>
<td style="text-align: center;">35.6</td>
</tr>
<tr>
<td style="text-align: left;">Yahsp3</td>
<td style="text-align: center;">2670.8</td>
<td style="text-align: center;">2668.7</td>
<td style="text-align: center;">11.1</td>
<td style="text-align: center;">11.1</td>
<td style="text-align: center;">5.2</td>
<td style="text-align: center;">5.3</td>
</tr>
<tr>
<td colspan="7" style="text-align: center;"><strong>ZenoTravel</strong></td>
</tr>
<tr>
<td style="text-align: left;">Lama</td>
<td style="text-align: center;"><strong>54.3</strong></td>
<td style="text-align: center;">59.2</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">47.7</td>
<td style="text-align: center;">46.4</td>
</tr>
<tr>
<td style="text-align: left;">Lpg</td>
<td style="text-align: center;">36.2</td>
<td style="text-align: center;">35.7</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">46.4</td>
<td style="text-align: center;">47.4</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">8.7</td>
<td style="text-align: center;">8.8</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">48.6</td>
<td style="text-align: center;">48.5</td>
</tr>
<tr>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">61.9</td>
<td style="text-align: center;">121.4</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">98.0</td>
<td style="text-align: center;">48.6</td>
<td style="text-align: center;">47.4</td>
</tr>
<tr>
<td style="text-align: left;">Yahsp3</td>
<td style="text-align: center;">1.8</td>
<td style="text-align: center;">1.8</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">47.3</td>
<td style="text-align: center;">47.1</td>
</tr>
</tbody>
</table>

</div>

We focused our study on domains that have been used in IPCs and for which a randomised problem generator is available. The models we chose had some variety in terms of the number of objects involved in the problems and of predicates: Blocksworld (4 ops version), Depots, Matching-Bw, Parking, Rovers, Tetris, and ZenoTravel. For our experiments we created approximately 550 random instances per domain, and split them randomly into roughly 500 training and 50 test instances.[^2]

Configuration of domain models was done using SMAC 2.08, and OAKplan 2.1[^3] has been used for extracting PEGs. In order to automatically re-order a PDDL problem model according to the specified configuration, we developed a wrapper in Python. On the benchmarks considered in our experimental analysis, the re-ordering takes less than 0.5 CPU-time second.

Experiments were performed on a Intel Xeon E5-2620 2.00GHz. Each configuration run was limited to a single core, and was given an overall runtime and memory limits of 5 days and 8GB, respectively. As in the Agile track of the IPC 2014, the cutoff time for each instance, both for training and testing purposes, was 300 seconds.

Table <a href="#tab:exp1" data-reference-type="ref" data-reference="tab:exp1">1</a> compares the performance, in terms of PAR10, coverage, and IPC score, achieved by planners run using the original (O) and the automatically-configured (C) problem model. The original configuration is the one provided by generators, and we may therefore reasonably assume that planners have been developed and tested (implicitly “tuned”) on it when dealing with the existing benchmarks. In fat, on a preliminary set of experiments, we observed that randomly picked configurations usually lead planners to worse performance than those achieved on the original. Also, the original configuration is the initial configuration considered by SMAC during the training process. In other words, it is the baseline used by SMAC during the configuration for evaluating the expected performance improvement. Providing SMAC with different initial configurations may lead to different final configurations, according to the quality of the initial models.

Results in Table <a href="#tab:exp1" data-reference-type="ref" data-reference="tab:exp1">1</a> indicate that the configuration of the problem model has a significant impact on the planners’ performance. Many of the differences (highlighted in bold in the table) are statistically significant, according to the Wilcoxon signed rank test ($`p=0.05`$). Even in cases where differences are not statistically significant, improvements in terms of coverage can usually be observed. Remarkably, it can be noted that in two domains (BlocksWorld and Depots) the configuration of the problem model changes the best performing planner (according to PAR10 score).

Our intuition about the observed substantial performance variations is that different ordering of the propositional facts in the initial state can influence the internal representation of search states. Propositional facts to be satisfied in order to achieve the goals, as well as landmarks, may then be considered in a different order, resulting in a different exploration of the search space. Intuitively, the way in which goal facts are ordered can affect the order in which goals are tackled.

Table <a href="#tab:exp1" data-reference-type="ref" data-reference="tab:exp1">1</a> also seems to indicate that, for some of the considered planners, the configuration of problem models does not lead to conspicuous performance improvements in Rovers and ZenoTravel. According to our observations, this is due to the fact that in both domains, very few different predicates are considered in the PDDL model, and initial states are described as long sequences of instances of the same predicate(s). This is the case of the `visible`, and `can_traverse` predicates in Rovers, and `at` predicate in ZenoTravel. Under these circumstances, also all the objects of the problem are very similar to each other, thus few knowledge can be extracted by analysing the structure of the problem.

In the light of the work done by Vallati et al. (2015) ((2015)), it is important to assess how the automated configurations of domain and problem models relate. We selected two planners due to their performance in the previous experiments, Lpg and Probe, and run them on all of our benchmarks with three different combinations of models: original domain and configured problem models, configured domain and original problem models, and on both configured models. As configured domain models, we used those generated by Vallati et al. (2015) ((2015)) in their work. Results of this comparison are presented in Table <a href="#tab:exp2" data-reference-type="ref" data-reference="tab:exp2">2</a>. Lpg seems to be able to exploit synergies in the configured models, and achieves best performance when both the models are configured. On the contrary, Probe delivers best performance when only the problem model is configured. Considered domains are usually similarly affected, we did not notice significant outliers. While observed behaviours may be due to the fact that the models (domain and problem) are separately configured, i.e. domain (problem) is configured while keeping the other model fixed, results seem to suggest that planners react differently to the configuration process; therefore, it is important to select the “right” configuration to maximise planner’s performance.

<div class="center">

<table id="tab:exp2">
<caption>Results in terms of PAR10, percentage of solved problems and IPC score, of planners running on original domain model and configured problem models (oD+cP), configured domain model and original problem models (cD+oP), and configured models only (cD+cP). Bold indicates best performance. </caption>
<tbody>
<tr>
<td style="text-align: left;"></td>
<td colspan="3" style="text-align: center;"><strong>Lpg</strong></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: center;">PAR10</td>
<td style="text-align: center;">Solved</td>
<td style="text-align: center;">IPC score</td>
</tr>
<tr>
<td style="text-align: left;">oD+cP</td>
<td style="text-align: center;">974.2</td>
<td style="text-align: center;">67.7</td>
<td style="text-align: center;">221.2</td>
</tr>
<tr>
<td style="text-align: left;">cD+oP</td>
<td style="text-align: center;">1008.5</td>
<td style="text-align: center;">66.6</td>
<td style="text-align: center;">212.9</td>
</tr>
<tr>
<td style="text-align: left;">cD+cP</td>
<td style="text-align: center;"><strong>950.6</strong></td>
<td style="text-align: center;"><strong>68.5</strong></td>
<td style="text-align: center;"><strong>239.0</strong></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td colspan="3" style="text-align: center;"><strong>Probe</strong></td>
</tr>
<tr>
<td style="text-align: left;">oD+cP</td>
<td style="text-align: center;"><strong>966.8</strong></td>
<td style="text-align: center;"><strong>68.5</strong></td>
<td style="text-align: center;"><strong>245.8</strong></td>
</tr>
<tr>
<td style="text-align: left;">cD+oP</td>
<td style="text-align: center;">973.8</td>
<td style="text-align: center;">68.2</td>
<td style="text-align: center;">238.1</td>
</tr>
<tr>
<td style="text-align: left;">cD+cP</td>
<td style="text-align: center;">976.1</td>
<td style="text-align: center;">68.2</td>
<td style="text-align: center;">237.2</td>
</tr>
</tbody>
</table>

</div>

In order to understand the influence of the considered configurable aspects of problem models, thus providing some guidelines for the effective formulation of models, we used the fAnova tool (F. Hutter et al. 2014) to assess parameters’ importance in two domains, BlocksWorld and Depots. In these domains, general performance improvements, when using the configured problem models, can be observed among all the considered planners. First, we noticed that in order to maximise performance, initial and goal facts’ ordering should be aligned. Second, propositional facts that are frequently in actions’ preconditions should be listed earlier, followed by propositional facts that are often positive effects of grounded actions. This is possibly because their ordering can direct the search into promising areas of the search space. Finally, the order of propositional facts should follow their degree of connectivity in the PEG: propositional facts whose elements are highly connected are likely to be important, and should be listed earlier.

# Conclusion

In this paper we proposed a general, i.e. domain- and problem-independent, approach for automatically configuring PDDL problem models by exploiting information extracted by the PEG. We considered as configurable the ordering of propositional facts as goals, and in the initial state.

The performed analysis, aimed at investigating how the configuration of problem models affects the performance of domain-independent planners: (i) demonstrates that configuration has a statistically significant impact on planners’ performance; (ii) provides useful information to engineer more efficient models; and (iii) gives insights into possible synergies between domain and problem models configuration.

Future work includes the analysis of the impact of configuration on plans’ quality, and the configuration of models encoded using different languages. We plan to test our techniques on planners that serialize goals (Lipovetzky and Geffner 2012) since in these planners the effect of goals’ ordering could be significant. Finally, we would like to investigate the concurrent configuration of PDDL knowledge models and planning engines.

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-hoffmann14" class="csl-entry">

Areces, C., F. Bustos, M. Dominguez, and J. Hoffmann. 2014. “Optimizing Planning Domains by Automatic Action Schema Splitting.” *Proceedings of the Twenty-Fourth International Conference on Automated Planning and Scheduling, (ICAPS)*.

</div>

<div id="ref-BonisoliGSS15" class="csl-entry">

Bonisoli, Andrea, Alfonso Emilio Gerevini, Alessandro Saetti, and Ivan Serina. 2015. “Effective Plan Retrieval in Case-Based Planning for Metric-Temporal Problems.” *J. Exp. Theor. Artif. Intell.* 27 (5): 603–47. <https://doi.org/10.1080/0952813X.2014.993506>.

</div>

<div id="ref-macroff" class="csl-entry">

Botea, A., M. Enzenberger, M. Müller, and J. Schaeffer. 2005. “Macro-FF: Improving AI Planning with Automatically Learned Macro-Operators.” *Journal of Artificial Intelligence Research (JAIR)* 24: 581–621.

</div>

<div id="ref-breiman2001random" class="csl-entry">

Breiman, Leo. 2001. “Random Forests.” *Machine Learning* 45 (1): 5–32.

</div>

<div id="ref-entanglements" class="csl-entry">

Chrpa, L., and T. L. McCluskey. 2012. “On Exploiting Structures of Classical Planning Problems: Generalizing Entanglements.” *Proceedings of the European Conference on Artificial Intelligence (ECAI)*, 240–45.

</div>

<div id="ref-lpg" class="csl-entry">

Gerevini, Alfonso, Alessandro Saetti, and Ivan Serina. 2003. “Planning through Stochastic Local Search and Temporal Action Graphs.” *Journal of Artificial Intelligence Research (JAIR)* 20: 239–90.

</div>

<div id="ref-DBLP:journals/jair/HoweD02" class="csl-entry">

Howe, Adele E., and Eric Dahlman. 2002. “A Critical Assessment of Benchmark Comparison in Planning.” *J. Artif. Intell. Res. (JAIR)* 17: 1–33.

</div>

<div id="ref-smac" class="csl-entry">

Hutter, F., H. H. Hoos, and K. Leyton-Brown. 2011. “Sequential Model-Based Optimization for General Algorithm Configuration.” *Proceedings of the 5th Learning and Intelligent OptimizatioN Conference (LION)*, 507–23.

</div>

<div id="ref-hutter2014efficient" class="csl-entry">

Hutter, F., H. H. Hoos, and K. Leyton-Brown. 2014. “An Efficient Approach for Assessing Hyperparameter Importance.” *Proceedings of the 31st International Conference on Machine Learning*, 754–62.

</div>

<div id="ref-epms" class="csl-entry">

Hutter, Frank, Lin Xu, Holger H Hoos, and Kevin Leyton-Brown. 2014. “Algorithm Runtime Prediction: Methods & Evaluation.” *Artificial Intelligence* 206: 79–111.

</div>

<div id="ref-LipovetzkyG12" class="csl-entry">

Lipovetzky, Nir, and Hector Geffner. 2012. “Width and Serialization of Classical Planning Problems.” *Proceedings of the European Conference on Artificial Intelligence (ECAI)*, 540–45.

</div>

<div id="ref-probe" class="csl-entry">

Lipovetzky, N., M. Ramirez, C. Muise, and H. Geffner. 2014. “Width and Inference Based Planners: SIW, BFS(f), and PROBE.” *Proceedings of the 8th International Planning Competition (IPC-2014)*.

</div>

<div id="ref-ma" class="csl-entry">

Newton, M. A. H., J. Levine, M. Fox, and D. Long. 2007. “Learning Macro-Actions for Arbitrary Planners and Domains.” *Proceedings of the International Conference on Automated Planning and Scheduling, ICAPS*, 256–63.

</div>

<div id="ref-lama" class="csl-entry">

Richter, S., and M. Westphal. 2010. “The LAMA Planner: Guiding Cost-Based Anytime Planning with Landmarks.” *Journal Artificial Intelligence Research (JAIR)* 39: 127–77.

</div>

<div id="ref-madagascar" class="csl-entry">

Rintanen, J. 2014. “Madagascar: Scalable Planning with SAT.” *Proceedings of the 8th International Planning Competition (IPC-2014)*.

</div>

<div id="ref-oakplan" class="csl-entry">

Serina, Ivan. 2010. “Kernel Functions for Case-Based Planning.” *Artif. Intell.* 174 (16-17): 1369–406.

</div>

<div id="ref-vallati15" class="csl-entry">

Vallati, Mauro, Frank Hutter, Lukáš Chrpa, and Thomas L McCluskey. 2015. “On the Effective Configuration of Planning Domain Models.” *Proceedings of the 24th International Joint Conference on Artificial Intelligence (IJCAI)*.

</div>

<div id="ref-VallatiSSG16" class="csl-entry">

Vallati, Mauro, Ivan Serina, Alessandro Saetti, and Alfonso Emilio Gerevini. 2016. “Identifying and Exploiting Features for Effective Plan Retrieval in Case-Based Planning.” *Fundam. Inform.* 149 (1-2): 209–40. <https://doi.org/10.3233/FI-2016-1447>.

</div>

<div id="ref-yahsp3" class="csl-entry">

Vidal, V. 2014. “YAHSP3 and YAHSP3-MT in the 8th International Planning Competition.” *Proceedings of the 8th International Planning Competition (IPC-2014)*.

</div>

</div>

[^1]: Inertial facts correspond to facts that are neither in the delete nor in the additive effects of any action of the planning problem; obviously their true value can influence heavily the planning process since they can be in the preconditions of the applicable actions.

[^2]: Benchmarks and wrappers can be found at http://helios.hud.ac.uk/scommv/storage/VallatiSerina.zip

[^3]: http://eracle.ing.unibs.it/OAKplan/
