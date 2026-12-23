---
title: "Improving Domain-Independent Heuristic State-Space Planning via plan cost predictions"
authors: ["Francesco Percassi", "Alfonso Emilio Gerevini", "Enrico Scala", "Ivan Serina", "Mauro Vallati"]
venue: "J. Exp. Theor. Artif. Intell."
year: 2023
type: "journal"
doi: "10.1080/0952813X.2021.1970239"
url: "https://doi.org/10.1080/0952813X.2021.1970239"
volume: "35"
issue: "6"
pages: "849-875"
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:journals/jetai/PercassiGSSV23"
abstract: "Automated planning is a prominent Artificial Intelligence (AI) challenge that has been extensively studied for decades, which has led to the development of powerful domain-independent planning systems. The performance of domain-independent planning systems are strongly affected by the structure of the search space, that is dependent on the application domain and on its encoding. This paper proposes and investigates a novel way of combining machine learning and heuristic search to improve domain-independent planning. On the learning side, we use learning to predict the plan cost of a good solution for a given instance. On the planning side, we propose a bound-sensitive heuristic function that exploits such a prediction in a state-space planner. Our function combines the input prediction (derived inductively) with some pieces of information gathered during search (derived deductively). As the prediction can sometimes be grossly inaccurate, the function also provides means to recognise when the provided information is actually misguiding the search. Our experimental analysis demonstrates the usefulness of the proposed approach in a standard heuristic best-first search schema."
---

> **Author accepted manuscript.** Francesco Percassi, Alfonso Emilio Gerevini, Enrico Scala, Ivan Serina, Mauro Vallati. Improving Domain-Independent Heuristic State-Space Planning via plan cost predictions. J. Exp. Theor. Artif. Intell., 2023.
> Published version: https://doi.org/10.1080/0952813X.2021.1970239

# Improving Domain-Independent Heuristic State-Space Planning via plan cost predictions

Francesco Percassi, Alfonso Emilio Gerevini, Enrico Scala, Ivan Serina, Mauro Vallati

## Abstract

Automated planning is a prominent Artificial Intelligence (AI) challenge that has been extensively studied for decades, which has led to the development of powerful domain-independent planning systems. The performance of domain-independent planning systems are strongly affected by the structure of the search space, that is dependent on the application domain and on its encoding. This paper proposes and investigates a novel way of combining machine learning and heuristic search to improve domain-independent planning. On the learning side, we use learning to predict the plan cost of a good solution for a given instance. On the planning side, we propose a bound-sensitive heuristic function that exploits such a prediction in a state-space planner. Our function combines the input prediction (derived inductively) with some pieces of information gathered during search (derived deductively). As the prediction can sometimes be grossly inaccurate, the function also provides means to recognise when the provided information is actually misguiding the search. Our experimental analysis demonstrates the usefulness of the proposed approach in a standard heuristic best-first search schema.

**Keywords:** Automated Planning; Plan Cost Prediction; Heuristic Search; Classical Planning.

# Introduction

Automated planning is one of the most prominent AI challenges; it has been studied extensively for several decades and has led to a large number of real-world applications. In recent years, there has been considerable progress in developing powerful domain-independent planners, in no small part spurred on by the International Planning Competitions.

The performance of current planning systems are affected by the structure of the search space, which depends on the application domain and its encoding. In many cases, the planning performance can be improved by deriving and exploiting knowledge about the structure of the problem and its potential solutions that is not explicitly given in the input formalisation, and that can be used for optimising the planner performance. Well-known examples include portfolio configuration (Howe et al. 1999; <span class="nocase">Roberts et al.</span> 2008; Seipp et al. 2015; Gerevini et al. 2014), reformulation approaches such as macro-operators (Korf 1985; Botea et al. 2005; Scala 2014; Scala and Torasso 2015; Chrpa and Vallati 2019; Vallati et al. 2020), entanglements (Chrpa et al. 2019), action schema splitting (Areces, Bustos, Dominguez, et al. 2014), model configuration (Vallati and Serina 2018; Vallati et al. 2015), case-based planning (Bonisoli et al. 2015; Borrajo et al. 2014; Serina 2010), and state constraints (Gerevini and Schubert 2000). For an extensive overview of the field, the interested reader is referred to the work of (Celorrio et al. 2012).

Another kind of knowledge that could be derived by analysing a planning problem is the expected (predicted) cost of its solutions, and in particular of an optimal or good quality solution. Taking inspiration from the significant amount of work devoted at handling solution quality bounds (see, for instance, (Stern et al. 2014; Thayer and Ruml 2011)), the question that we address in this paper is the following: *How can we exploit a prediction of the plan cost of a (good) solution to improve search performance?* Predictions on the plan costs can come from different sources: they can be made by human experts, or computed automatically through, e.g., inductive methods based on machine learning approaches. The use of such a prediction during the planning search poses a number of interesting challenges about how to fruitfully exploit it to improve planning performance. This is because predicted values can sometimes be grossly inaccurate and either under- or over-estimating the cost of the optimal plan, or of the best-quality plan that can be found by the considered planning approach within a certain time limit. Due to this, such predictions can not be straightforwardly used as bounds, but there is a need for appropriately designed approaches.

To address the above question, and building on our preliminary results (Percassi et al. 2020), in this paper we first introduce a domain-independent approach for predicting the plan cost of a “good” solution of a planning instance; then, to exploit the knowledge provided by these predictions, we introduce a set of best-first search that can choose the nodes to visit considering the predicted plan cost combined with pieces of information collected during search (heuristic costs to reach the goal, current cost from the root, number of expanded nodes). In particular, we define and introduce *unidirectional* and *bidirectional* heuristics function. The former is guiding the search towards the provided prediction, aiming at not exceeding it. The latter approach works on both sides of the predicted plan cost value, affecting the search space exploration accordingly. The heuristics can mitigate the impact of the prediction when the search recognises that such a prediction is actually misguiding the search because too inaccurate.

To evaluate the proposed approaches we perform an extensive experimental analysis using well-known benchmarks from the International Planning Competitions. This analysis shows that our techniques for exploiting the learned knowledge can be highly beneficial in the context of a best-first search approach to domain-independent planning.

The rest of this paper is organised as follows. Section <a href="#sec:back" data-reference-type="ref" data-reference="sec:back">2</a> provides the necessary background and describes existing planning features. Section <a href="#sec:bound" data-reference-type="ref" data-reference="sec:bound">3</a> introduces our domain-independent approach to predicting plan cost of good quality solutions. Section <a href="#sec:heur" data-reference-type="ref" data-reference="sec:heur">4</a> describes the designed best-first search. Section <a href="#sec:exp" data-reference-type="ref" data-reference="sec:exp">5</a> provides the results of our experimental analysis. Section <a href="#sec:related" data-reference-type="ref" data-reference="sec:related">6</a> discusses related work. Finally, Section <a href="#sec:conclusion" data-reference-type="ref" data-reference="sec:conclusion">7</a> gives the conclusions.

# Essential Background

This section is devoted to introduce the required background in terms of representation, heuristic search, and predictive models for classical planning. Classical planning is concerned with finding a (partially or totally ordered) sequence of actions transforming the static, deterministic and fully observable environment from the given initial state to a desired goal state (Ghallab et al. 2004).

## Representation

We focus on (propositional) classical planning, also called STRIPS (Fikes and Nilsson 1971) with cost. A STRIPS planning task is defined by the tuple $`\Pi = \langle F, A, I, G \rangle`$ where:

- $`F`$ is a finite set of propositional facts;

- $`A`$ is a finite set of actions; each $`a \in A`$ is a triple $`\langle \mathit{Pre}(a), \mathit{Eff}^{-}(a), \mathit{Eff}^{+}(a)\rangle`$ where $`\mathit{Pre}(a) \subseteq F`$ is a set of preconditions, $`\mathit{Eff}^{-}(a) \subseteq F`$ is a set of delete effects and $`\mathit{Eff}^{+}(a)`$ is a set of positive effects; each action $`a \in A`$ is associated to a non-negative cost, i.e $`\mathit{cost}(a) \in \mathbb{N}`$;

- $`I \subseteq F`$ is the initial state;

- $`G \subseteq F`$ is the goal specification.

Facts in $`F`$ can be interpreted as the Boolean state variables of our problem. A state $`s`$ in STRIPS is a subset of $`F`$; any fact $`f \in F`$ that belongs to $`s`$ is true in $`s`$, or, equivalently, it is assigned the value of $`\top`$; by closed-world assumption, if a fact $`f \in F`$ does not belong to $`s`$, $`f`$ is said to be false in $`s`$, or equivalently $`f`$ is assigned to value of $`\bot`$. An action $`a`$ is said to be applicable in a state $`s`$ iff $`\mathit{Pre}(a) \subseteq s`$. The application of $`a`$ in $`s`$ generates a new state $`s[a] = (s \setminus \mathit{Eff}^{-}(a)) \cup \mathit{Eff}^{+}(a)`$.

A plan $`\pi`$ is a sequence of actions $`\langle a_0, a_1, \cdots, a_{n-1} \rangle`$. Let $`\langle s_0 = I, s_1,\cdots, s_n \rangle`$ be the sequence of states generated by iteratively applying actions from $`I`$, i.e., for all $`0< i \leq n`$, $`s_i = s_{i-1}[a_{i-1}]`$, a plan is said to be applicable in $`I`$ iff all actions are executable across the generated sequence of states, i.e. $`\mathit{Pre}(a_0) \subseteq I`$ and for all $`0\leq i < n`$, $`\mathit{Pre}(a_i) \subseteq s_i`$. A plan is said to be a solution plan for a given planning problem iff it is applicable in $`I`$ and the generated sequence of states ends in a state $`s_n`$ such that $`G \subseteq s_n`$. The cost of a plan $`\pi`$ is the sum of the cost of each action in $`\pi`$, i.e., $`\sum_{a \in \pi} \mathit{cost}(a)`$. A plan is said to be optimal if there is no solution with inferior plan cost.

## Heuristic Search

A well established approach to solving planning tasks is forward heuristic search over a transition system induced by the grounding of $`\Pi`$.[^1] That is, start from the initial state, and navigate the state space by the domain actions applied using a best-first search policy until a goal state is found. Best-first search usually organises the exploration by expanding from a frontier the node $`n`$ that minimises a given function $`f(n)`$. Let $`g(n)`$ be the length or the plan cost of the prefix leading to node $`n`$, $`h(n)`$ a heuristic function predicting the remaining cost to get to the goal, and $`w`$ a constant weight. With $`f(n) = g(n) + w \cdot h(n)`$ the best-first search becomes the well known weighted A\* algorithm (Pohl 1970). A critical aspect in such a setting is to devise a heuristic that well balances the precision of the $`h(n)`$ estimating the actual distance to the goal ($`h^*`$) and its computational cost. A popular way to devise a suitable heuristic function for a STRIPS problem is by exploiting its delete-free relaxation. The delete-free relaxation of a STRIPS Problem $`\Pi`$ is a new STRIPS problem $`\Pi^+`$ which is identical to $`\Pi`$ except that all the actions have empty negative effects. This relaxation has been proved effective to devise heuristics with a good trade-off between precision and computational cost. Several delete-free relaxation heuristics have been defined in the literature (e.g., (Hoffmann and Nebel 2001; Bonet and Geffner 2001; Domshlak et al. 2015)), but for the scope of this work it is only important to discern when such heuristics are admissible and when they are not. A heuristic is said to be *admissible* if it does not overestimate the actual solution cost, *inadmissible* otherwise. Admissible heuristics with $`w=1`$ can be used to make A\* always produce an optimal solution; inadmissible heuristics trade this admissibility for more information of the relaxed problem, and some of them are quite convenient approximations from a practical standpoint, especially when optimality is not a major concern. In this work, we will use three heuristics, all exploiting the delete-free relaxation principle: $`h^{\text{max}}`$(Bonet and Geffner 2001), $`h^{\text{FF}}`$ (Hoffmann and Nebel 2001) and $`h^{\text{LM}}`$(Richter and Westphal 2010). $`h^{\text{max}}`$ is admissible, while both $`h^{\text{FF}}`$ and $`h^{\text{LM}}`$ only provide inadmissible estimates.

## Predictive Models

Predictive models in classical planning have been traditionally designed to predict the performance of a given planning engine on a previously unseen planning task. Predictions are possible by exploiting Empirical Performance Models (EPMs) which are built by: (i) observing performance of solvers on a large set of training tasks; (ii) extracting task-specific features from each training problem; and (iii) learning a predictive model that maps features’ value with observed performance (Hutter et al. 2014a).

Each feature is either a number or a categorical value that represents a property of the domain or problem model (e.g., the number of objects). In a sense, a feature summarises a potentially important property of the considered task. The whole set of features can be seen as the “fingerprint” of the planning instance at hand.

In the past decade, there has been a significant amount of work dedicated to identify large and informative set of features for classical planning. Given the good results achieved by Fawcett et al. (2014) in predicting planners’ performance, in this work we decided to consider the set of features they exploited. They considered a large set of features, that included features proposed by (<span class="nocase">Roberts et al.</span> 2008) and (Cenamor et al. 2012, 2013). The final set contains 311 instance features, classified into seven groups. Below, we provide a short description for each class, pointing out the type and number of features.

PDDL.  
By considering the PDDL domain and problem files, 49 features are extracted. These features include information about the use and number of object types, the language requirements, the number of operators, etc.

Fast Downward.  
This class includes 87 features that are extracted by exploiting the translation and preprocessing tools of Fast Downward (Helmert 2006). The features are gathered by analysing the translation process (such as the number of removed operators and propositions and number of implied preconditions added), the finite domain representation created (such as the number of variables, number of mutex groups, and statistics over operator effects), the output of the preprocessing process (such as the percentage of variables, mutex groups and operators deemed necessary); a number of additional features about causal and domain-transition graphs are extracted by analysing the finite domain representation generated by Fast Downward.

LAMA probing.  
The LAMA (version 2011) planner (Richter and Westphal 2010) is run for 1 CPU second in order to extract some features from the resulting planning trajectory, such as the number of reasonable orders removed, landmark discovery and composition, and the number of graph edges. In total, 16 features belong to this class.

LPG preprocessing.  
6 features are extracted by running the pre-processing phase of LPG (Gerevini et al. 2003, 2008, 2011a). This includes features such as the number of facts, the number of “significant” instantiated operators and facts, and the number of mutual exclusions between facts.

Torchlight.  
Torchlight (Hoffmann 2011) is a tool for analysing local search topology under $`h^+`$. From its analysis it is possible to extract 10 features by considering success (sample state proved not to be a local minimum) and dead-end percentages, and statistics over exit distance bounds and preprocessing results.

SAT representation.  
A planning task can be translated into a propositional logic formula in CNF (Conjunctive Normal Form), to support the use of SAT solvers. The Madagascar-p (Rintanen 2012) system is used to perform such a translation into a CNF formula with a planning horizon of 10 time steps. From the CNF formula, up to 115 features can be extracted leveraging the SATZilla framework (Xu et al. 2008). The interested reader is referred to (Hutter et al. 2014b) for a detailed description of these features.

Success and timing.  
For each of the aforementioned six extraction procedures, the CPU time required for extraction is recorded, as well as the success (or failure) of the process and of the involved subcomponents. In total, 28 features belong to this class.

# Predicting Plan Cost

This section is devoted to describe the approach that we use to predict the cost of a plan solving a given planning task. Our aim is to provide a domain-independent predictor, i.e., a predictor that can be used for any (unseen) planning task that is represented using the PDDL language.

## Training Instances

Designing a model that predicts the cost of a solution plan raises the question of what a good cost to be predicted is. We decided to train the predictive model to predict the cost of the best known solution of a training planning instance. For each planning instance, we considered the best known quality (lowest cost) of a plan, when available, by looking at the data stored in “Planning.Domains".[^2] Otherwise, we considered the best solution generated by a set of selected state-of-the-art planners using $`1800`$ CPU-time seconds for each run. Such planners are: LAMA (Richter and Westphal 2010), Fast Downward (Helmert 2006), LPG (Gerevini et al. 2006, 2011b), Madagascar (Rintanen 2012), FF (Hoffmann and Nebel 2001), Arvand (Nakhost et al. 2011), Probe (Lipovetzky and Geffner 2011). They were chosen because they exploit very different planning techniques, and can therefore potentially provide solution plans of significantly different quality – increasing the possibility of obtaining good quality plans on the considered instances.

The data used to train the predictive model come from a large set of planning domains. Indeed, we collected as many PDDL classical planning instances as possible with the only restriction being that they were supported (but not necessarily solved) by at least one of the planning engines used for training purposes. We included instances from the following sources: (i) International Planning Competition (IPC)-98 and IPC-00; (ii) IPC deterministic tracks from 2002 to 2011; (iii) learning tracks of IPC-08 and IPC-11; (iv) FF benchmark library; (v) Fast Downward benchmark library; (vi) UCPOP Strict benchmarks; and (vii) Sodor and Stek domains used by <span class="nocase">Roberts et al.</span> (2008) ((2008)). From the above-mentioned benchmark sets, we removed the instances of domains used in the testing set, that includes the IPC-14 and IPC-18 deterministic track benchmarks. In total, more than $`7,000`$ planning instances were used to derive the training data set.

## Planning Features

| **Class**          | **Avg. CPU-time** | **Std. Dev** |
|:-------------------|:-----------------:|:------------:|
| PDDL               |        0.2        |     1.0      |
| Fast Downward      |       10.0        |     30.1     |
| LAMA probing       |        1.5        |     0.5      |
| LPG preprocessing  |        1.2        |     4.7      |
| Torchlight         |        1.3        |     17.0     |
| SAT representation |       286.8       |    623.6     |

<span id="tab:feat1" data-label="tab:feat1"></span>

Table <a href="#tab:feat1" data-reference-type="ref" data-reference="tab:feat1">1</a> shows the average CPU time and standard deviation that was needed to extract the features from the corresponding class on the training instances. For instance, all the features from the PDDL class are extracted usually in $`0.2`$ CPU-time seconds. It is easy to observe that the SAT features require a significant amount of CPU time (as well as memory resources, not shown in the table) to be extracted. Further, in a large number of cases the extraction process failed for this class of features. Therefore, we decided to remove this class of features, and the corresponding features from the *Success and timing* set, from the rest of our analysis. Thus, the final set we consider consists of 182 features that can be extracted on average in a matter of few CPU-time seconds.

In order to understand the informativeness of features, and to highlight relevant features for the task of predicting the cost of a solution plan, we used the RELIEF algorithm (Robnik-Sikonja and Kononenko 1997) provided as part of the well-known WEKA tool (Hall et al. 2009). RELIEF uses a filter-based method approach to rank features according to their informativeness with regards to the predictive task considered. The approach highlighted that features from the PDDL and the *Fast Downward* sets are among the most informative. In particular, for the PDDL set, the number of goals and the number of objects are deemed to be very relevant. For the *Fast Downward* set, the maximum and mean SAS+ variable domain size, and the total mutex groups size play an important role, according to the RELIEF analysis.

## Building the Predictor

For generating the predictive model, we used the WEKA tool. We used the Auto-WEKA tool (Kotthoff et al. 2017) for selecting the best technique and the best configuration of the corresponding parameters on the training data. Auto-WEKA is an approach that, given a training set and a predictive task, explores all the classifiers provided by WEKA, and their parametrisation, in order to identify the configuration that leads to the best performance. Auto-WEKA was run for 2 CPU-time days in a 10-fold cross-validation on all the considered training instances, with the goal of identifying the best predictor that minimises the root mean squared error. The resulting predictive model that we obtained uses additive regression models based on random forests, and showed better performance (on the training instances) than those of the manually assessed predictive models. We therefore decided to use it for the rest of our analysis. The specific configuration identified by Auto-WEKA is shown in Figure <a href="#fig:classy" data-reference-type="ref" data-reference="fig:classy">1</a>, and can be straightforwardly exploited in WEKA.

<figure id="fig:classy">
<pre><code>best classifier: weka.classifiers.meta.AdditiveRegression
arguments: [-S, 1, -I, 6, -W, 
    weka.classifiers.trees.RandomForest, --, -I, 22, -K, 0, -depth, 11]
metric: rootMeanSquaredError  </code></pre>
<figcaption>The classifier configuration identified by Auto-WEKA for predicting the quality of plans, on the considered training instances. </figcaption>
</figure>

The resulting predictor, assessed on the training instances using 10-fold cross validation, had a correlation coefficient of $`0.921`$, a mean absolute error of $`20.5`$, and a root mean squared error of $`167.8`$. The results on the testing set, that is used also to assess the usefulness of the proposed adaptive heuristics, will be discussed in Section <a href="#sec:exp" data-reference-type="ref" data-reference="sec:exp">5</a>.

Regarding the CPU time needed by the identified model for generating a prediction, we observe that it is negligible. In our experiments it has never taken more than 0.1 CPU-time seconds to provide a prediction, given the extracted features.

# Exploiting Potentially Inaccurate Predictions

Consider a planning task $`\Pi`$ for which we know, thanks for instance to the predictor previously described, an approximation of the cost (or the length) of a solution plan solving $`\Pi`$. The question is: how can we make the search for a plan in a planning engine capable of exploiting such an estimate? At same time though, how can we take into account that such an estimate can potentially mislead the search for a solution?

We approach these questions through the lens of heuristic forward search, and study ways to make a A\* search sensitive to an estimate $`B`$ approximating the cost of a plan.

Similarly to the standard functioning of A\*, we collect the cost $`g(n)`$ to the node $`n`$ as the cost of the plan to go from the search tree root to $`n`$. Then we collect two heuristic estimates of the cost from $`n`$ to the goal, namely $`h_{\delta}(n)`$ and $`h_{s}(n)`$, respectively. Both $`h_{\delta}(n)`$ and $`h_{s}(n)`$ are functions that return an estimate of the actual cost, but do so with different purposes.

- $`h_{\delta}(n)`$ is used for assessing whether the prefix under exploration has trespassed the estimate $`B`$ given as an input. We call this heuristic the *anchor estimate*.

- $`h_{s}(n)`$ is used to effectively guide the search. We call this heuristic the *guiding estimate*.

As we will see in the following, $`h_{\delta}(n)`$ is used (in combination with $`g(n)`$) as a means to approximate when the plan prefix will likely exceed B, and for this reason, we use an estimate that computes a lower bound of the the cost to reach a goal for a given state, i.e., we adopt an admissible heuristic. Instead, for $`h_{s}(n)`$, we admit an estimate that is not guaranteed to be admissible, but potentially more informed, i.e., we adopt an inadmissible heuristic.

We use these elements in a weighted A\* setting (Pohl 1970), and, much as it happens in any best-first search, organise the search for a solution by expanding the node $`n`$ in the frontier that minimises the cost function $`f(n)= g(n) + w \cdot  h^{Bound}(n)`$. As a difference w.r.t. traditional use of heuristics in search, our function $`h^{Bound}(n)`$ is not a proper heuristic function in that it is not aimed at predicting the distance to the goal, but it is devoted at *steering the search in a way that is dependent on the input bound B whilst taking into account the distance to the goal*. We call this function the *adaptive heuristic*. This section discusses four variants of the aforementioned adaptive heuristic: two of these act on the guiding estimate in an additive way; the third and the fourth variants act by modifying the guiding estimate in a more profound manner. These can indeed act both by amplifying or decreasing the contribution of the guiding estimate. Because of this, we classify our variants into unidirectional and bidirectional adaptive heuristics.

## Unidirectional $`h^{Bound}(n)`$ 

The main idea at the basis of the unidirectional $`h^{Bound}(n)`$ variants is that of modifying the value of the guiding heuristic by adding a positive amount when the search seems to go towards a direction that does not satisfy the input bound. Both variants make use of the anchor estimate $`h_{\delta}(n)`$ to weigh this modification differently. This is summarised in what we call $`\ensuremath{\Delta}(n)`$.

More precisely, let $`n`$ be a node in the search, $`\ensuremath{\Delta}(n)`$ measures the discrepancy between the evaluation of the search node $`n`$ against the input bound $`B`$, i.e., the difference between $`B`$ and the sum $`g(n) + h_{\delta}(n)`$ of the cost $`g(n)`$ accumulated so far, and the expected cost $`h_{\delta}(n)`$ to the goal.

``` math
\begin{equation}
\ensuremath{\Delta}(n) = B - (g(n) + h_{\delta}(n))
\end{equation}
```

The first adaptive heuristic that we present is called $`\ensuremath{h_{B}}^{penalty}(n)`$, it is formulated as follows:
``` math
\begin{equation}
\ensuremath{h_{B}}^{penalty}(n) = h_{s}(n)+\begin{cases}
|\ensuremath{\Delta}(n)|  & \text{if } B <(g(n) + h_{\delta}(n)) \\
0 & \text{otherwise}
\end{cases}
\end{equation}
```

Heuristic $`\ensuremath{h_{B}}^{penalty}(n)`$ aims at favouring exploration of all those search nodes that can lead to a solution which is better than the given bound. Intuitively, this heuristic is assuming that the provided bound is an overestimation of the cost of a good quality solution plan. To obtain the described behaviour, for whatever is beyond the expected bound, $`\ensuremath{h_{B}}^{penalty}(n)`$ sums the $`\ensuremath{\Delta}(n)`$ value to the heuristic. As this search will discourage the explorations of nodes beyond a given threshold, we expect that this will steer the search on shallower solutions. Note that, this measures will not endanger the quality of the plan if the estimate is not good enough. At worst, it will do more search if the predicted bound is too small.

The second adaptive heuristic that we propose is called $`\ensuremath{h_{B}}^{delta}(n)`$:
``` math
\begin{equation}
\ensuremath{h_{B}}^{delta}(n) = h_{s}(n) + |\ensuremath{\Delta}(n)|\times \max\left(1-\frac{g(n)}{B},0\right)
\end{equation}
```
The main objective of $`\ensuremath{h_{B}}^{delta}`$ is to focus the search towards those nodes whose distance to the initial state is close to the bound. It does so by discouraging with a higher penalty those nodes with lower g-values. Once the distance from the initial state saturates the bound, the discrepancy is basically de-activated. This policy is more reactive than $`\ensuremath{h_{B}}^{penalty}(n)`$ in the sense that the value of the heuristic can be modified for a larger number of situations. This may result in a more profound impact on the performance of the system. If the bound is a large overestimation of the actual solution quality, then it is likely that more expensive solutions are returned.

## Bidirectional $`\ensuremath{h_{B}}^{discount}(n)`$

Our third adaptive heuristic proceeds along another dimension since it considers a multiplicative in place of an additive factor, and it has effect on both sides of the bound. As the other adaptive heuristics, this variant also keeps a handle on the anchor estimate, but uses it to discount the weight of the heuristic in ranking nodes in the frontier. This adaptive heuristic comes in a basic and extended version; the extended version makes use of a smoothing parameter. This parameter aims at attenuating the role of the adaptive heuristic when the performed exploration of the search space seems to indicate that the input bound is too tight.

More formally, the new adaptive heuristic is defined as follows:

``` math
\begin{equation}
\label{eq:1}
\ensuremath{h_{B}}^{discount}(n)= {h_{\text{s}}(n) \cdot \left( \frac{B}{g(n) + h_{\delta}(n) } \right)}
\end{equation}
```

The work done by $`\ensuremath{h_{B}}^{discount}(n)`$ is more disruptive than the work of the other proposed heuristics, because it can also nullify the heuristic value. From an abstract standpoint, it accelerates the search towards the nodes that are close to $`B`$ (the provided predicted cost), and from that point on-wards, it promotes an exploration that is more sensible to the g-values (the heuristic contribution is diminished in the minimisation). In other words, $`\ensuremath{h_{B}}^{discount}(n)`$ *discounts the cost of all plan prefixes of cost less than the input bound* $`B`$. This is obtained by amplifying the contribution of the heuristic for all those search nodes $`n`$ with $`g(n) + h_{\delta}(n) < B`$, and diminishing the heuristic value of those nodes $`n`$ with $`g(n) + h_{\delta}(n) > B`$. Note that, since $`h_{\delta}(n)`$ is an admissible function, $`g(n) + h_{\delta}(n)`$ plays the role of an optimistic predictor for the cost of the solution plan that the search would obtain through the candidate node $`n`$.

It is easy to see that the overall behaviour of the search heavily depends on how bound $`B`$ relates to the solutions space of the problem. When $`B`$ is much lower than the optimal cost, the second factor in (<a href="#eq:1" data-reference-type="ref" data-reference="eq:1">[eq:1]</a>) gets very small, and therefore we expect the search to expand more nodes; most of the search will be indeed done favouring nodes with lower g-values. That can have a very negative impact on runtime performance. Instead, when $`B`$ is too large (much larger than the optimal cost), the second factor of (<a href="#eq:1" data-reference-type="ref" data-reference="eq:1">[eq:1]</a>) makes the search greedier, because it favours the indication provided by our guiding heuristic. In general this can reduce the number of expanded nodes, but it can also compromise the quality of the obtained solution. Nevertheless, we experimentally observed that having $`B`$ over-estimating the optimal cost does not worsen solution quality significantly, especially when $`B`$ is only slightly larger than the cost of an optimal plan.

To overcome the issue related to using a too tight bound $`B`$, we devise a further exponential modifier in the definition of $`\ensuremath{h_{B}}^{discount}(n)`$, namely $`p_{rate}`$. The aim of this modifier is to alleviate the effect of the bound on the heuristic by taking advantage of the information acquired whilst searching. More precisely, $`p_{rate}`$ is defined as the fraction of expanded nodes that have a value for $`g(n)+h_{\delta}(n)`$, where $`h_{\delta}`$ is admissible, that exceeds bound $`B`$:
``` math
p_{rate} = \frac{\#{\{n\in \{expanded\; nodes\;\} \mid \; g(n) + h_{\delta}(n) > B\}}}{\#\{expanded\; nodes\}}
```
This way, the more expanded nodes exceeded $`B`$, the closer the second factor of (<a href="#eq:1" data-reference-type="ref" data-reference="eq:1">[eq:1]</a>) gets to one. This leads to the following variant:
``` math
\begin{equation}
\label{eq:2}
\ensuremath{h_{B}}^{discount\text{-}pr}(n)= {h_{\text{s}}(n) \cdot \left( \frac{B}{g(n) + h_{\delta}(n) } \right)}^{(1 - p_{rate})}
\end{equation}
```

We observe that when $`p_{rate}`$ increases, the exponent of the second factor tends to zero, and the second factor itself becomes irrelevant (i.e., close to $`1`$).

The described adaptive heuristic functions exploiting B can inform the search in a way that is in contrast with the heuristic evaluation of the original function $`h_{s}`$. For instance, consider $`B=7`$, $`w=1`$ and suppose that there are two nodes on the search frontier $`n1`$ and $`n2`$ such that $`h_s(n1) = 5`$, $`h_{\delta}(n1) = 3`$, $`g(n1) = 1`$, $`h_{s}(n2) = 9`$, $`h_{\delta}(n2) = 7`$, and $`g(n2) = 1`$. Algorithm wA\* using $`h_{s}`$ prefers $`n1`$ to $`n2`$, while wA\* with $`\ensuremath{h_{B}}^{discount}(n)`$ prefers $`n2`$ because $`\ensuremath{h_{B}}^{discount}(n) (n1) = 5 \cdot \frac{7}{3+1}=8.75`$ and $`\ensuremath{h_{B}}^{discount}(n) (n2) = 9 \cdot \frac{7}{7+1}=7.875`$. A situation like this could happen, for instance, in a logistic problem where we are at a location where we can reach the target via two paths; one of such paths appears to be better according to $`h_{s}`$, but it is actually not viable to the end because, along this path and differently from the other longer path, there is no refuel station, and the target location can be reached only if at least one refuel is done before a maximum number of moves. The predicted cost B could alter the $`h_{s}`$-values towards the longer but safer path.

# Experimental Analysis

The aim of our experimental analysis is to assess the usefulness of the proposed adaptive heuristics in a state-of-the-art classical planning system. In what follows we introduce the experimental setting and the evaluation metrics, and then report on our experimental findings.

## Experimental Settings

We implemented the adaptive heuristic described in the previous section within the Fast Downward (FD) planning system (Helmert 2006). We focus on the setting of FD where the search is carried on using $`w`$A\* with $`w=5`$, and up to two heuristics are used in alternation. This is an approach commonly exploited within classical planners; it is also exploited as one of the search episodes of the LAMA planning system (Richter and Westphal 2010).

As our anchor heuristic, we use the admissible heuristic $`h_\delta = h^{\text{max}}`$. As a guiding heuristic, we use one of the following inadmissible heuristics: $`\{ h^{\text{FF}},h^{\text{LM}}\}`$ (Hoffmann and Nebel 2001; Richter and Westphal 2010). In our experiments we compare the effect of using any combination of the aforementioned inadmissible heuristics by comparing the performance obtained with the same search without the adaption enabled. Figure <a href="#fig:baselines" data-reference-type="ref" data-reference="fig:baselines">2</a> details the exact configuration of the FD system with the different inadmissible heuristics. For the configuration with more inadmissible heuristics, we run experiments using the adaptive heuristic to either one of them, or both of them. A first set of experiments is devoted to investigate the best set of heuristics to use, and the best heuristic to be modified using the provided prediction $`B`$. Then we focus our analysis on the best heuristic and report on a domain by domain evaluation.

<figure id="fig:baselines">
<pre><code>lazy_wastar([hff],preferred=[hff],w=5)          # Single heuristic baseline
lazy_wastar([hlm],preferred=[hlm],w=5)          # Single heuristic baseline
lazy_wastar([hff,hlm],preferred=[hff,hlm],w=5)  # Pair heuristics baseline</code></pre>
<figcaption>Fast Downward code for the three considered baselines.</figcaption>
</figure>

Our benchmarks involve 26 domains from the satisficing track of the 2014 and 2018 International Planning Competitions (IPC). For each considered domain, we have 20 instances giving us a total of $`520`$ instances. For each instance of the considered benchmarks (that are different from the problems used to train the predictor), our predictor is provided with features extracted from the problem, and it returns an estimate of a the cost of a valid solution solving such an instance.[^3]. This predicted cost plays the role of $`B`$ in our adaptive heuristics. However, the plan cost prediction made on a given planning instance can at times be grossly wrong, and this can harm the search substantially. To overcome this problem, our system employs a simple preprocessing step that tests whether the predicted value $`B`$ is lower than the value of the admissible heuristic $`h^{\text{LM-Cut}}`$ (Helmert and Domshlak 2009) computed in the initial state. If $`B`$ is lower, the prediction underestimates even the cost of a lower bound for an optimal solution of the considered problem, and so we do not use any adaptive heuristic(meaning we are in the baseline case). While if $`B`$ is higher or equal to the value of $`h^{\text{LM-Cut}}`$, then an adaptive heuristic is used.

All experiments were run on an Intel Xeon Gold 6140M CPUs with 2.30 GHz. For each instance we set a cutoff time of $`1800`$ seconds, and the memory was limited to 8 GB. To account for disturbance and randomness, every run has been repeated five times and the median result has been reported.

## Evaluation Metrics

Our experimental analysis considers a range of different metrics to assess the impact of the presented approaches. In particular, we consider:

PAR10.  
The Penalised Average Runtime is a metric usually exploited in algorithm configuration techniques, where average runtime is calculated by assigning to the runs that did not find a plan ten times the cutoff time (Hutter et al. 2009). Intuitively, PAR10 provides a good tradeoff information between runtime and coverage.

score-T.  
This is the *IPC runtime score*, as defined in the 2014 edition of the International Planning Competition (Vallati et al. 2018). It is calculated as follows: for a planner $`\cal C`$ and a problem $`p`$, *Score*$`({\cal C},p)`$ is 0 if $`p`$ is unsolved, and $`1/(1 + \log_{10}(T_{p}({\cal C})/T^*_{p}))`$ otherwise (where $`T^*_{p}`$ is the minimum time required by the compared systems to solve the problem). The IPC runtime score of a planner is given by the sum of the scores achieved on each considered instance.

score-Q.  
The *IPC quality score* of a planner $`\cal C`$ and a problem $`p`$ is calculated as: *Score*$`({\cal C},p)`$ is 0 if $`p`$ is unsolved, and $`Q^*_{p}/Q_{p}({\cal C})`$ otherwise (where $`Q^*_{p}`$ is the quality of the best solution found by the compared systems to solve the problem, and $`Q_{p}({\cal C})`$ is the quality of the solution found by the $`\cal C`$ planner). The IPC quality score of a planner is given by the sum of the scores achieved on each considered instance.

Coverage.  
This reports the number of problem instances solved within the given cutoff time.

avg-T.  
The average runtime needed by the planner to solve the benchmark instances. The average is calculated considering instances solved by all the compared approaches.

avg-C.  
The average plan cost of generated solutions. The average is calculated considering instances solved by all the compared approaches.

The IPC score of a given planner is relative to the performance of the other considered planners; instead, PAR10 is an absolute metric value and it does not take the performance of other competitors into account.

In order to understand the impact of the proposed approaches, in domain-by-domain comparisons, the following metrics are also considered:

- **$`\delta`$**. This is an indicative measure of how close/distant the predicted value is with regards to the found solution. It is calculated as $`(B-S')/S'`$, where $`S'`$ is the quality of the solution found by the baseline system. This metric indicates the accuracy of the provided predictions, with regards to the solution that the approach would have found. Closer to $`0.0`$, more accurate the predictions are.

- **$`\frac{\text{exp(X)}}{\text{exp(Y)}}`$**. The expanded note ratio between a system $`X`$ and a system $`Y`$. This gives an indication of the impact of the considered techniques on the exploration of the search space.

It is hard to define what the *perfect* prediction should be. One may argue that the cost of the optimal plan is a perfect prediction, but it depends on the way in which the prediction is exploited. Our intuition is that the value of a prediction has to be related to the planning approach that has to exploit such prediction: it may be the case that using the optimal plan cost could make finding a solution significantly harder for a given search technique. Also, the value of a prediction cannot be directly related to the cost of the solution that the approach would have found *without* using such prediction: this is because the use of a prediction modifies the way in which the search space is explored. Since our aim is to provide a prediction that helps the search approach in findings solutions, we decided to evaluate the quality of a prediction according to how close it is to the cost of a plan that will then be found by the approach that is exploiting such prediction.

## Results

We are now turning our attention to the results of the performed experiments.

<table id="tab:preliminary_overall">
<thead>
<tr>
<th style="text-align: left;"><strong>Coverage</strong></th>
<th colspan="5" style="text-align: center;"><strong>Search configuration</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>2-6</span></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mi>h</mi><mtext mathvariant="normal">FF</mtext></msup><mo stretchy="false" form="prefix">(</mo><mi>B</mi><mo stretchy="false" form="postfix">)</mo></mrow><annotation encoding="application/x-tex">h^{\text{FF}}(B)</annotation></semantics></math></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mi>h</mi><mtext mathvariant="normal">LM</mtext></msup><mo stretchy="false" form="prefix">(</mo><mi>B</mi><mo stretchy="false" form="postfix">)</mo></mrow><annotation encoding="application/x-tex">h^{\text{LM}}(B)</annotation></semantics></math></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mi>h</mi><mtext mathvariant="normal">FF</mtext></msup><mo stretchy="false" form="prefix">(</mo><mi>B</mi><mo stretchy="false" form="postfix">)</mo></mrow><annotation encoding="application/x-tex">h^{\text{FF}}(B)</annotation></semantics></math>,<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msup><mi>h</mi><mtext mathvariant="normal">LM</mtext></msup><annotation encoding="application/x-tex">h^{\text{LM}}</annotation></semantics></math></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msup><mi>h</mi><mtext mathvariant="normal">FF</mtext></msup><annotation encoding="application/x-tex">h^{\text{FF}}</annotation></semantics></math>,<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mi>h</mi><mtext mathvariant="normal">LM</mtext></msup><mo stretchy="false" form="prefix">(</mo><mi>B</mi><mo stretchy="false" form="postfix">)</mo></mrow><annotation encoding="application/x-tex">h^{\text{LM}}(B)</annotation></semantics></math></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mi>h</mi><mtext mathvariant="normal">FF</mtext></msup><mo stretchy="false" form="prefix">(</mo><mi>B</mi><mo stretchy="false" form="postfix">)</mo></mrow><annotation encoding="application/x-tex">h^{\text{FF}}(B)</annotation></semantics></math>,<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mi>h</mi><mtext mathvariant="normal">LM</mtext></msup><mo stretchy="false" form="prefix">(</mo><mi>B</mi><mo stretchy="false" form="postfix">)</mo></mrow><annotation encoding="application/x-tex">h^{\text{LM}}(B)</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>d</mi><mi>i</mi><mi>s</mi><mi>c</mi><mi>o</mi><mi>u</mi><mi>n</mi><mi>t</mi></mrow><annotation encoding="application/x-tex">discount</annotation></semantics></math></td>
<td style="text-align: center;">183</td>
<td style="text-align: center;">40</td>
<td style="text-align: center;"><strong>252</strong></td>
<td style="text-align: center;">234</td>
<td style="text-align: center;">187</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>d</mi><mi>i</mi><mi>s</mi><mi>c</mi><mi>o</mi><mi>u</mi><mi>n</mi><mi>t</mi><mtext mathvariant="normal">-</mtext><mi>p</mi><mi>r</mi></mrow><annotation encoding="application/x-tex">discount\text{-}pr</annotation></semantics></math></td>
<td style="text-align: center;">214</td>
<td style="text-align: center;">163</td>
<td style="text-align: center;"><strong>264</strong></td>
<td style="text-align: center;">246</td>
<td style="text-align: center;">223</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>d</mi><mi>e</mi><mi>l</mi><mi>t</mi><mi>a</mi></mrow><annotation encoding="application/x-tex">delta</annotation></semantics></math></td>
<td style="text-align: center;">216</td>
<td style="text-align: center;">171</td>
<td style="text-align: center;"><strong>261</strong></td>
<td style="text-align: center;">243</td>
<td style="text-align: center;">247</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>p</mi><mi>e</mi><mi>n</mi><mi>a</mi><mi>l</mi><mi>t</mi><mi>y</mi></mrow><annotation encoding="application/x-tex">penalty</annotation></semantics></math></td>
<td style="text-align: center;">179</td>
<td style="text-align: center;">170</td>
<td style="text-align: center;">220</td>
<td style="text-align: center;"><strong>242</strong></td>
<td style="text-align: center;">224</td>
</tr>
<tr>
<td style="text-align: left;">Baseline</td>
<td style="text-align: center;">214</td>
<td style="text-align: center;">170</td>
<td style="text-align: center;">234</td>
<td style="text-align: center;">234</td>
<td style="text-align: center;">234</td>
</tr>
</tbody>
</table>

<span id="tab:preliminary_overall" data-label="tab:preliminary_overall"></span>

### Choosing the Guiding Heuristic

As hinted at above, our first set of experiments evaluates the effect of our adaptive heuristics by varying the guiding heuristic. To this end, we run $`w`$A\* across all possible configurations and compare its performance against the very same search with the adaptation disabled. Table <a href="#tab:preliminary_overall" data-reference-type="ref" data-reference="tab:preliminary_overall">2</a> summarises the coverage for each considered configuration. $`(B)`$ indicates which heuristic is modified through the given adaptive schema. Overall, it is easy to observe that the best performance are achieved when two heuristics are used.

More precisely:

- if –$`h^{\text{FF}}(B)`$,$`h^{\text{LM}}`$– is used, then each adaptive approach performs better with respect to the baseline, except for $`penalty`$;

- if –$`h^{\text{FF}}`$,$`h^{\text{LM}}(B)`$– is used, then each adaptive approach performs better with respect to the baseline;

- if –$`h^{\text{FF}}(B)`$,$`h^{\text{LM}}(B)`$– is used, then each adaptive approach performs worse, with respect to the baseline, except for $`delta`$;

Given the presented results, we focus our attention on the –$`h^{\text{FF}}(B)`$,$`h^{\text{LM}}`$– configuration in what follows. For the sake of conciseness, we simplify our notation:

- $`discount\text{-}pr`$ denotes $`w`$A\*, with $`w=5`$ and the pair –$`h^{\text{FF}}(B)`$,$`h^{\text{LM}}`$– as heuristics, where $`h^{\text{FF}}(B) = \ensuremath{h_{B}}^{discount\text{-}pr}`$ is configured in a way that $`h_s=h^{\text{FF}}`$ and $`h_\delta = h^{\text{max}}`$;

- $`discount`$ denotes $`w`$A\*, with $`w=5`$ and –$`h^{\text{FF}}(B)`$,$`h^{\text{LM}}`$– as heuristics, where $`h^{\text{FF}}(B) = \ensuremath{h_{B}}^{discount}`$ is configured in a way that $`h_s=h^{\text{FF}}`$ and $`h_\delta = h^{\text{max}}`$;

- $`delta`$ denotes $`w`$A\* with $`w=5`$ and –$`h^{\text{FF}}(B)`$,$`h^{\text{LM}}`$– as heuristics, where $`h^{\text{FF}}(B) = \ensuremath{h_{B}}^{delta}`$ is configured in a way that $`h_s=h^{\text{FF}}`$ and $`h_\delta = h^{\text{max}}`$;

- $`penalty`$ denotes $`w`$A\* with $`w=5`$ and –$`h^{\text{FF}}(B)`$,$`h^{\text{LM}}`$– as heuristics, where $`h^{\text{FF}}(B) = \ensuremath{h_{B}}^{penalty}`$ is configured in a way that $`h_s=h^{\text{FF}}`$ and $`h_\delta = h^{\text{max}}`$.

As a baseline, we consider a $`w`$A\* search, with $`w=5`$, using –$`h^{\text{FF}}`$,$`h^{\text{LM}}`$– as heuristics in a multi-queue fashion.

### Overall

Table <a href="#tab:overall" data-reference-type="ref" data-reference="tab:overall">3</a> summarises the results achieved by our adaptive heuristics and the Baseline. Compared to the baseline, the performance of the search engine improves by exploiting the predicted plan costs. This happens in particular with the two variants of $`discount`$ and with $`delta`$. Instead, $`penalty`$ reduces the coverage and the speed substantially. This is not surprising though: as we have seen in the previous section, $`penalty`$ gives lower priority to those nodes leading to prefixes of higher predicted cost (i.e., those where $`B <(g(n) + h_{\delta}(n))`$). On the other hand, while $`discount`$ and $`delta`$ cause a slight increase on the average cost of the plans, $`penalty`$ tends to produce plans of higher quality. This is reflected in the average cost of plans (avg-C in Table <a href="#tab:overall" data-reference-type="ref" data-reference="tab:overall">3</a>): it is worth noting that the IPC quality score (score-Q in the Table) of $`penalty`$ is the worst among the considered approaches, because such metric takes coverage into account as well.

| **Approach** | **Coverage** | **avg-C** | **score-Q** | **PAR10** | **score-T** |
|:---|:--:|:--:|:--:|:--:|:--:|
| $`{discount\text{-}pr}`$ | **264** | 388.8 | **243.2** | **8948.8** | **232.9** |
| $`{discount}`$ | 252 | 389.6 | 230.5 | 9356.0 | 213.3 |
| $`{delta}`$ | 261 | 391.6 | 236.8 | 9055.2 | 225.5 |
| $`{penalty}`$ | 220 | **378.5** | 214.8 | 10452.4 | 182.8 |
| Baseline | 234 | 381.6 | 223.9 | 9970.0 | 207.5 |

<span id="tab:overall" data-label="tab:overall"></span>

Both variants of $`discount`$, and the $`delta`$, push the algorithm deeper in the search tree, as suggested by the generally higher average plan cost. On the other hand, this allows $`discount\text{-}pr`$ to improve coverage and also runtime of about +$`12\%`$. The negative impact on the average cost seems to remain very limited on average (we have an increase of approximately $`0.02\%`$).

### $`{penalty}`$ versus Baseline

<span id="tab:penalty" data-label="tab:penalty"></span>

Table <a href="#tab:penalty" data-reference-type="ref" data-reference="tab:penalty">[tab:penalty]</a> shows the performance by domain of Baseline compared to $`penalty`$. In this table, and in all the subsequent tables where domain-by-domain results are presented, we use $`P`$ to refer to the system exploiting the given prediction $`B`$, and we use $`w`$A\* to indicate the baseline approach. By looking at the results presented in Table <a href="#tab:penalty" data-reference-type="ref" data-reference="tab:penalty">[tab:penalty]</a>, it is apparent that the $`penalty`$ does not behave particularly well in terms of coverage and speed, yet, when the predicted cost is rather close to the cost of the found solution, the $`penalty`$ approach tends to produce solutions of good quality. In many cases, it outperforms the baseline in terms of quality of the generated solutions. Conversely, for all the domains where the difference between the predicted plan cost and the actual plan cost is more pronounced, for instance in Caldera and Spider, the quality of the solutions identified by $`penalty`$ is severely affected.

### $`delta`$ versus Baseline

Table <a href="#tab:delta" data-reference-type="ref" data-reference="tab:delta">[tab:delta]</a> shows the domain-by-domain performance comparison between $`delta`$ and the baseline. Overall, $`delta`$ has a very positive impact on coverage, and its use can lead to a substantial reduction of node expansions (the ratio is well below 1). The reduction is well spread across all benchmark domains and, as it should be expected, it bumps up only when the $`\delta`$ value is particularly large (for instance in organic-synthesis and caldera). However, it seems that this adaptive heuristic is quite robust in handling grossly inaccurate predictions. Also the results concerning the cost of the found solutions are good, making exceptions for those situations where the adaptive heuristic causes the system to behave in a much more greedy fashion. For instance the increase of solution cost in the Transport domain is significant.

### $`{discount}`$ versus Baseline

<span id="tab:discpr" data-label="tab:discpr"></span>

Tables <a href="#tab:discount" data-reference-type="ref" data-reference="tab:discount">[tab:discount]</a> and <a href="#tab:discount-pr" data-reference-type="ref" data-reference="tab:discount-pr">[tab:discount-pr]</a> report the performance of, respectively, $`discount`$ and $`discount\text{-}pr`$ with regards to the performance of the considered baseline.

$`discount\text{-}pr`$ is the approach that allows to deliver the best coverage performance. Intuitively, considering also the performance of $`discount`$, this seems to be due to the penalty rate mechanism (the $`p_{rate}`$) that can limit some of the issues of $`discount`$. In particular, looking at the expanded nodes, $`discount\text{-}pr`$ tends to expanded a lower number of nodes on average. This is easy to observe in domains such as caldera (both versions), termes, and spider. Further, in Settlers the use of the penalty rate restricts the difference of performance with the baseline to only 2 instances. Similarly in spider, $`discount\text{-}pr`$ solves two instances that were not solvable using the baseline, while $`discount`$ solves only one instance more.

### Complementarity of adaptive heuristic

Our experimental findings highlight that the approaches complement each other. To quantify this aspect we consider the coverage that would be obtained by a Virtual Best Planner (VBP), i.e., by an oracle that for each instance is able to select the best adaptive heuristic to use among the considered ones. Figure <a href="#fig:coverage-over-time" data-reference-type="ref" data-reference="fig:coverage-over-time">3</a> reports such an information comparing the VBP against all adaptive heuristics and the baseline. Figure <a href="#fig:coverage-over-time" data-reference-type="ref" data-reference="fig:coverage-over-time">3</a> also shows how for very small instances solved in less than one CPU-time minute, there is no significant performance difference among the compared approaches; intuitively this is due to the fact that for quickly solved instances, the use of the predicted cost does not lead to the exploration of substantially different areas of the search space. When more CPU time is used, and larger areas of the search space are explored, the three best performing adaptive heuristics, i.e., $`delta`$, $`discount`$, and $`discount\text{-}pr`$ obtain better coverage results than the baseline when more than approximately 100 CPU-time seconds are given to solve instances. In terms of coverage, the use of $`p_{rate}`$ is clearly useful in $`discount`$, and the benefit is evenly spread with regards to the given runtime limits.

<figure id="fig:coverage-over-time" data-latex-placement="ht">
<img src="figures/coverage_over_time.png" />
<figcaption>Coverage over CPU time for <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>w</mi><annotation encoding="application/x-tex">w</annotation></semantics></math>A* with <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msup><mi>h</mi><mrow><mi>B</mi><mi>o</mi><mi>u</mi><mi>n</mi><mi>d</mi></mrow></msup><annotation encoding="application/x-tex">h^{Bound}</annotation></semantics></math> (with and without using <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>p</mi><mrow><mi>r</mi><mi>a</mi><mi>t</mi><mi>e</mi></mrow></msub><annotation encoding="application/x-tex">p_{rate}</annotation></semantics></math>) and the Baseline (<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>w</mi><annotation encoding="application/x-tex">w</annotation></semantics></math>A*) on all the considered benchmark instances.</figcaption>
</figure>

We conclude our experimental analysis with an experiment on the performance of $`discount\text{-}pr`$ when used together with Greedy Best First Search (GBFS). This setting is sometimes exploited by anytime planners to incrementally improve on a solution. The baseline here is GBFS+$`w`$A\*, where our approach is GBFS+ $`discount\text{-}pr`$. Note that the second episode of search does not consider the solution found by GBFS during search: GBFS is used only to help increasing instance coverage, since it can be the case that GBFS solves instances that $`w`$A\* alone can not. In other words, the cost of the GBFS solution (if any) is not used instead of $`B`$ in $`h^{Bound}`$. In both the considered configurations, if the second episode of $`w`$A\*(with or without the considered adaptive heuristic) is not completed, we penalise the runtime by an amount equal to $`1800`$ seconds. As shown in Table <a href="#tab:overall2" data-reference-type="ref" data-reference="tab:overall2">4</a>, GBFS+$`w`$A\* tends to provide slightly better quality solutions ($`1.7\%`$ better), but GBFS+$`discount\text{-}pr`$ reduces runtime. This suggests that there can be useful synergies between the proposed adaptive heuristic and the GBFS settings. Moreover, the results presented in Table <a href="#tab:overall2" data-reference-type="ref" data-reference="tab:overall2">4</a> indicate that there may exist different ways for combining GBFS and $`w`$A\* searches, different from the configuration exploited by state-of-the-art approaches like LAMA, that can lead to further performance improvement.

| **Approach** | **Coverage** | **avg-C** | **score-Q** | **PAR10** | **score-T** |
|:---|:--:|:--:|:--:|:--:|:--:|
| $`discount\text{-}pr`$ | **264** | 478.8 | **251.3** | **8948.8** | **247.7** |
| $`w`$A\* | 234 | **470.8** | 230.5 | 9970.0 | 219.1 |
| GBFS+$`discount\text{-}pr`$ | **314** | 845.1 | 307.6 | **7472.9** | **299.4** |
| GBFS+$`w`$A\* | **314** | **830.0** | **308.2** | 7524.8 | 290.1 |

<span id="tab:overall2" data-label="tab:overall2"></span>

## Discussion

The results of the performed extensive experimental analysis, indicate that the use of the adaptive heuristics can have a strong impact on the way in which the considered search framework works. Overall, Table <a href="#tab:overall" data-reference-type="ref" data-reference="tab:overall">3</a> suggests that the $`discount\text{-}pr`$ delivers the best performance in terms of coverage and runtime, while $`penalty`$ tends to be significantly slower, but can generate plans of the average best quality. As it should be apparent, the focus of the proposed adaptive heuristics is on exploiting the prediction $`B`$ in order to speed up the search process, and little consideration is given to the quality of the generated solution. To better understand the significance of the performance gain in terms of runtime, we ran a Wilcoxon signed-rank test (Wilcoxon and Wilcox 1964), which has been commonly used in AI planning for similar purposes (see, for instance the work of (Roberts and Howe 2009; Vallati et al. 2018; Gerevini et al. 2009)). The test indicated that the $`penalty`$, with regards to runtime, is statistically worse ($`p<0.05`$) than the considered baseline. There is instead not a statistically significant difference between the baseline, and the other introduced adaptive heuristics. This is despite a clear coverage gap between some of the proposed adaptive heuristics, particularly $`discount\text{-}pr`$ and $`delta`$. To better understand this aspect, Figure <a href="#fig:scatter_exp" data-reference-type="ref" data-reference="fig:scatter_exp">5</a> compares the number of nodes expanded by $`w`$A\* and each adaptive heuristics. The figure highlights that, beside the mentioned $`penalty`$ case, for all the other adaptive heuristics there is not a clear gain in terms of number of expanded nodes.

<figure id="fig:scatter_exp" data-latex-placement="t!">
<figure>
<img src="figures/EXP_scatter_plot_lama_2011_delta-rhmax-_1_vs_fd-lama2011-no-greedy.png" />
<figcaption aria-hidden="true"></figcaption>
</figure>
<figure>
<img src="figures/EXP_scatter_plot_lama_2011_discount_h_2_with_alpha_one_prate_-rhmax-_1_vs_fd-lama2011-no-greedy.png" />
<figcaption aria-hidden="true"></figcaption>
</figure>
<figure>
<img src="figures/EXP_scatter_plot_lama_2011_discount_h_2_with_alpha_one-rhmax-_1_vs_fd-lama2011-no-greedy.png" />
<figcaption aria-hidden="true"></figcaption>
</figure>
<figure id="fig:scatter_exp_penalty">
<img src="figures/EXP_scatter_plot_lama_2011_penalty_plus-rhmax-_1_vs_fd-lama2011-no-greedy.png" />
<figcaption aria-hidden="true"></figcaption>
</figure>
<figcaption>Scatter plot of the expanded nodes for the proposed approaches compared to the baseline.</figcaption>
</figure>

We performed the Wilcoxon test also for comparing the VBP and the baseline, and in this case the test indicates that the VBP is capable of delivering runtime performance that are statistically better than those of the considered baseline. This confirms the high degree of complementarity between the proposed adaptive heuristics. An interesting point to explore in future work is therefore how to effectively combine the proposed adaptive heuristics.

With regards to the quality of generated plans, it is easy to observe from Table <a href="#tab:overall" data-reference-type="ref" data-reference="tab:overall">3</a>, and by the domain-by-domain analysis, that the use of the adaptive heuristics generally reduces the quality of solutions. Only $`penalty`$ is capable of generating solutions that are, on average, better than those identified by the baseline approach.

Finally, regarding the relation between the predicted $`B`$ and the actual found solution, we observed that for a large number of benchmark domains the predictions tend to be reasonably accurate. Focusing on the results achieved by the best performing adaptive heuristic $`discount\text{-}pr`$, and shown in Table <a href="#tab:discpr" data-reference-type="ref" data-reference="tab:discpr">[tab:discpr]</a>: in 10 domains the prediction is proved wrong by less than $`40\%`$; in 5 domains, however, predictions overestimate by more than three times the cost of the solution found. Interestingly, the use of reformulation on a domain model can lead to dramatically different predictions. Notable examples are the Caldera and the Organic-synthesis benchmark domains: predictions on the original domain model tend to be significantly wrong, but on the split models are very accurate. Split models are generated by automatically performing the operator schema split approach (Areces, Bustos, Domı́nguez, et al. 2014). Further, it seems that a large overestimation does not always lead to worse performance. In GED and Maintenance, where predictions largely overestimate, the use of the proposed adaptive heuristics is still beneficial. This is not the case in Spider, where the large overestimation leads instead to significantly worse performance. It may indeed be the case that the structure of the domain plays a pivotal role in the behaviour of the proposed adaptive heuristics, when $`B`$ is a large over- or under- estimation. The usefulness of a provided prediction does not only depend on the fact that it accurately identifies the quality of a solution plan that the considered system would have found. As noted, the use of the prediction is modifying the way in which the search space is explored, so the usefulness of a prediction also depends on the structure of the search space for the considered domain, and on the way in which the search space is explored. Our intuition is that a good prediction should point the search towards a region of the search space that is “rich” of solutions, i.e. where many solutions can be found. In that way, it would effectively support the search process.

Summarising, the proposed approaches demonstrated the be capable of exploiting the knowledge provided under the form of predictions of the quality of a solution. Some approaches are able to generate solutions faster, while others are more focused on the quality of the generated plans. The results seem to indicate that having some information about the quality of a solution plan, even if grossly inaccurate, is better than having no information at all. Further, our analysis highlighted that given the high level of complementarity of the proposed approaches, they can be fruitfully combined in order to further extend the capabilities of a planning approach.

# Related Work

In this section, we describe related work on (i) the use of feature-based models in automated reasoning, (ii) feature-based predictive models in automated planning, (iii) the use of bounds in automated planning, and (iv) the combination of inductive and deductive approaches, pointing out some important differences between our approach and the most related work.

## Feature-based Predictive Models for Automated Reasoning

SATZilla is a prominent example of an algorithm portfolio designed for SAT (Xu et al. 2008). It exploits regression techniques to build a predictor of the runtime of a number of provided SAT solvers. For solving a new SAT problem, SATZilla computes the values of a large set of features, predicts the performance of the considered SAT solvers. The solvers are then ordered according to the predicted runtime, and executed for the predicted time, following the established ordering. It should be noted that, for the sake of overall performance, SATZilla exploits also pre- and backup solvers: the former is used before extracting features, in order to quickly solve trivial instances. The latter is run when all the selected solvers failed.

Similarly, Claspfolio (Gebser et al. 2011) exploits regression-based predictive models for selecting, among a range of predefined configurations of the well-known ASP solver Clasp (Gebser et al. 2007), the best configuration to minimise the runtime on a given ASP instances. Predictions are made according to a set of features that are extracted from the considered ASP problem. Claspfolio 2 (Hoos et al. 2014) is an improved version of Claspfolio, that provides a modular architecture that allows for integrating several different approaches and techniques for extracting features, predicting solvers’ performance, and combine solvers into a portfolio.

Matos et al. (2008) ((2008)) propose an algorithm portfolio solving the MaxSAT problem. According to the values of several features, it estimates the runtime of each incorporated solver, and then solves the instance with the estimated fastest solver. The estimation is done using a (linear) model configured by performing ridge regression (Marquardt and Snee 1975).

Similarly, (Pulina and Tacchella 2007) study an algorithm portfolio solving the QBF problem. They identify some features of the QBF problem, and investigate the usage of four inductive models to select the best solver to use according to the values of the identified features. (Maratea et al. 2014) applied a similar approach for solving ASP problems: given a set of easy-to-compute features, extracted from the given instance, the authors propose a classification-based approach for selecting the most promising solver to run in order to minimise the required runtime.

In the abstract argumentation field, recent works (Cerutti et al. 2020; Vallati et al. 2019) demonstrate how predictive models, based on feature extracted by considering the directed graph representation of argumentation frameworks, can be used to predict the runtime of solvers, and to predict some interesting properties of the framework, such as the number of extensions of a given type.

## Features-based Approaches for Automated Planning

Approaches based on features for performing predictions have been studied for decades in the planning field. (Howe et al. 1999) build regression models based on five features to predict performance of six planners, in order to identify the best to use for solving a given classical planning instance. Subsequent work by (<span class="nocase">Roberts et al.</span> 2008) and (Roberts and Howe 2009) includes comprehensive features regarding PDDL statistics, considered additional planners, and explored more complex models to predict the runtime of planners on previously unseen instances. (Fawcett et al. 2014) introduce the set of features that is considered in this paper, and exploited them to generate a domain-independent approach to accurately predict the runtime of planners.

IBaCoP (Cenamor et al. 2016) is a planning system that considers a large set of features, also including the SAS+ reformulation of a planning instance, to combine planners into an instance-specific portfolio. A version of IBaCoP took part in the 2014 edition of the International Planning Competition (IPC), and won the sequential satisficing track (Vallati et al. 2018). On a similar note, (Cenamor et al. 2019) proposed a set of features to predict the performance of planners on temporal planning problems. Some work has also focused on designing features-based domain-independent predictors of the runtime of optimal planners (Rizzini et al. 2017).

Aside from predicting the runtime of planners on instances, for the sake of performing algorithm selection or combining solvers into portfolios, features have also been used as a measure to compare planning instances, for supporting case-based planning (Vallati et al. 2016), and for assessing the informativeness and complexity of existing benchmarks (Cenamor and Pozanco 2019).

Finally, (Gerevini et al. 2015) propose a domain-specific approach, based on a very limited set of features, for predicting the make-span optimal length of a plan to boost SAT-based planning. Our approach is similar to the one proposed by (Gerevini et al. 2015), but we introduce a domain-independent predictor, that leverages on a wide range of features.

A slightly different line of work introduced stratified sampling to predict the optimal cost of a solution in regular search spaces (Lelis et al. 2016). The designed approach can provide very accurate estimations, but is able to handle only search problems with single and fully defined goal states – i.e. with cases where the goal is unique and fully described and the search space is regular.

## Bounds in Automated Planning

There has been a significant amount of work focusing on the problem of finding a solution constrained to satisfy a given bound, i.e. an hard constraint on the quality (cost) of the solution. Beside the anytime search approach implemented in a large number of the existing satisficing planning engines, (Stern et al. 2014) introduce approaches to quickly find a plan whose cost is within a given bound. (Thayer and Ruml 2011) propose an algorithm for dealing with the so-called Bounded suboptimal search: given an external bound $`B \geq 1`$, the task is to find a solution whose cost is lower than or equal to $`B \times cost_\text{opt}`$, where $`cost_\text{opt}`$ is the cost of the optimal solution. (Percassi et al. 2017) propose an extension of the well-know planner LAMA where, at each search episode, the cost of the incumbent solution is used as a bound to prune the search space through an admissible heuristic.

## Combination of planning and learning approaches

With regards to the combination of inductive and deductive approaches for deriving implicit knowledge about the problem instance to be solved, an extensive overview of the area (and of the more general field of learning for planning) is provided by (Celorrio et al. 2012). A notable approach that takes advantage of this combination include the use of decision trees (Rosa et al. 2011), to learn some control knowledge that can be exploited during the exploration of the search space. (Krajnanský et al. 2014) introduced a technique for learning rules to prune the search space, and (Yoon et al. 2006) use learning to optimise a generalised heuristic approach for solving a given class of planning instances. There is also an increasing interest in trying to exploit neural network to improve on planning algorithms, (e.g., (Shen et al. 2019; Toyer et al. 2020)). For example the work done by (Toyer et al. 2020) does so by proposing the ASNET architecture, a layered graph representation whose scope is that of approximating the state space by using a planning graph representation ((Blum and Furst 1997)). The training of the ASNET gives weights to propositional and action atoms and blends them together in a convolutions neural network approach. The authors show how this can be used to devise policies for generalising the problem of action selection from smaller to larger problems, for both deterministic and probabilistic planning tasks. The main difference with our work lies in the overall objective. Their solution is indented to predict information that is to be used in a domain specific way, while our predictor is domain independent; this introduces different challenges, but we do not exclude that there could be ways to exploit some synergy between the two approaches.

# Conclusions

Automated planning is a prominent Artificial Intelligence challenge, as well as being a common capability requirement for intelligent autonomous agents. In this paper we have addressed the problem of exploiting plan cost predictions, computed at preprocessing through machine learning techniques, in order to improve planning performance for propositional domains with action costs.

An effective use of these predictions during planning should take into account that the predicted cost can be (even grossly) inaccurate with respect to the best quality plan that a planning approach can found within a certain time limit. We have developed a cost prediction model that is based on standard machine learning techniques using a large set of instance features, and we have proposed a set of methods to exploit the predictions made by our model in the context of $`w`$A\*. The underlying idea is to dynamically adjust, during search, the input weight $`w`$ of the heuristic used in $`w`$A\*, taking into account the predicted plan cost, and preventing the search to be misguided when the prediction is severely inaccurate.

We have carried out a large experimental evaluation demonstrating the usefulness of the designed approaches. In particular, we observed that: (i) it is possible to exploit a prediction of the cost of a solution to improve the planning performance either in terms of runtime, or in terms of quality of the generated solutions, and (ii) the proposed methods to guide the search process using a given prediction lead to very different explorations of the search space, and this can be exploited by combining them into a very effective portfolio. We observed that it is challenging to clearly specify what is the most suitable value to be predicted: an accurate prediction of the cost of an optimal plan can drive the search towards an area of the search space where it is hard to find a solution; large under- or over- estimations can reduce the effectiveness of the approaches. Nevertheless, our results suggest that, even if the prediction is highly inaccurate, exploiting the prediction can be beneficial: in other words, some (potentially wrong) knowledge is better than no knowledge.

We are interested in exploiting the highlighted complementarity of the introduced techniques, possibly in a portfolio configuration, and we are interested in testing the predicting model and the introduced policies in a more controlled environment, using synthetically generated benchmarks (Roberts et al. 2014). We are also interested in investigating an extension of our approach to predict and exploit makespan and plan cost in PDDL metric-temporal planning (Fox and Long 2003), taking also into account potential issues of existing IPC benchmarks (Radzi 2010), and in multi-agent planning (Nissim and Brafman 2014; Gerevini, Lipovetzky, Percassi, et al. 2019; Gerevini, Lipovetzky, Peli, et al. 2019). Moreover, we plan to explore novel predictive approaches, that can make state-dependent predictions of the distance from a goal state, rather a single than problem-dependent prediction of the cost of a good quality solution. Finally, we are looking at improving the quality of predictions by combining different predictors together.

# Acknowledgements

We thank the anonymous reviewers for their useful comments. This work was supported by MIUR “Fondo Dipartimenti di Eccellenza 2018-2022" of the DII Department at the University of Brescia. Mauro Vallati was supported by a UKRI Future Leaders Fellowship \[grant number MR/T041196/1\].

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-joerg" class="csl-entry">

Areces, Carlos, Facundo Bustos, Martı́n Dominguez, and Jörg Hoffmann. 2014. “Optimizing Planning Domains by Automatic Action Schema Splitting.” *Proc. Of ICAPS 2014*.

</div>

<div id="ref-DBLP:conf/aips/ArecesBD014" class="csl-entry">

Areces, Carlos, Facundo Bustos, Martı́n Ariel Domı́nguez, and Jörg Hoffmann. 2014. “Optimizing Planning Domains by Automatic Action Schema Splitting.” *Proceedings of the Twenty-Fourth International Conference on Automated Planning and Scheduling, ICAPS*.

</div>

<div id="ref-blum:97:graphplan" class="csl-entry">

Blum, Avrim, and Merrick L. Furst. 1997. “Fast Planning through Planning Graph Analysis.” *Artif. Intell.* 90 (1-2): 281–300.

</div>

<div id="ref-DBLP:journals/ai/BonetG01" class="csl-entry">

Bonet, Blai, and Hector Geffner. 2001. “Planning as Heuristic Search.” *Artificial Intelligence* 129 (1-2): 5–33.

</div>

<div id="ref-BonisoliGSS15" class="csl-entry">

Bonisoli, Andrea, Alfonso Gerevini, Alessandro Saetti, and Ivan Serina. 2015. “Effective Plan Retrieval in Case-Based Planning for Metric-Temporal Problems.” *J. Exp. Theor. Artif. Intell.* 27 (5): 603–47.

</div>

<div id="ref-BorrajoRS14" class="csl-entry">

Borrajo, Daniel, Anna Roubı́cková, and Ivan Serina. 2014. “Progress in Case-Based Planning.” *ACM Comput. Surv.* 47 (2): 35:1–39.

</div>

<div id="ref-macroff" class="csl-entry">

Botea, A., M. Enzenberger, M. Müller, and J. Schaeffer. 2005. “Macro-FF: Improving AI Planning with Automatically Learned Macro-Operators.” *J. Artif.Intell. Res. (JAIR)* 24: 581–621.

</div>

<div id="ref-DBLP:journals/ker/JimenezRFFB12" class="csl-entry">

Celorrio, Sergio Jiménez, Tomás de la Rosa, Susana Fernández, Fernando Fernández, and Daniel Borrajo. 2012. “A Review of Machine Learning for Automated Planning.” *The Knowledge Engineering Review (KER)* 27 (4): 433–67.

</div>

<div id="ref-wipc19" class="csl-entry">

Cenamor, Isabel, and Alberto Pozanco. 2019. “Insights from the 2018 IPC Benchmarks.” *Proc. Of the Workshop of the IPC WIPC*.

</div>

<div id="ref-cenamor12" class="csl-entry">

Cenamor, Isabel, Tomás de la Rosa, and Fernando Fernández. 2012. “Mining IPC-2011 Results.” *Proceedings of the 3rd Workshop on the International Planning Competition*.

</div>

<div id="ref-cenamor13" class="csl-entry">

Cenamor, Isabel, Tomás de la Rosa, and Fernando Fernández. 2013. “Learning Predictive Models to Configure Planning Portfolios.” *Proceedings of the 4th Workshop on Planning and Learning (ICAPS-PAL 2013)*, 14–22.

</div>

<div id="ref-DBLP:journals/jair/CenamorRF16" class="csl-entry">

Cenamor, Isabel, Tomás de la Rosa, and Fernando Fernández. 2016. “The IBaCoP Planning System: Instance-Based Configured Portfolios.” *J. Artif. Intell. Res.* 56: 657–91.

</div>

<div id="ref-DBLP:journals/ci/CenamorVC19" class="csl-entry">

Cenamor, Isabel, Mauro Vallati, and Lukás Chrpa. 2019. “On the Predictability of Domain-Independent Temporal Planners.” *Comput. Intell.* 35 (4): 745–73.

</div>

<div id="ref-DBLP:journals/argcom/CeruttiTV20" class="csl-entry">

Cerutti, Federico, Matthias Thimm, and Mauro Vallati. 2020. “An Experimental Analysis on the Similarity of Argumentation Semantics.” *Argument Comput.* 11 (3): 269–304.

</div>

<div id="ref-DBLP:conf/aaai/ChrpaV19" class="csl-entry">

Chrpa, Lukás, and Mauro Vallati. 2019. “Improving Domain-Independent Planning via Critical Section Macro-Operators.” *The Thirty-Third AAAI Conference on Artificial Intelligence, AAAI*, 7546–53.

</div>

<div id="ref-DBLP:journals/ci/ChrpaVM19" class="csl-entry">

Chrpa, Lukás, Mauro Vallati, and Thomas Leo McCluskey. 2019. “Inner Entanglements: Narrowing the Search in Classical Planning by Problem Reformulation.” *Computational Intelligence* 35 (2): 395–429.

</div>

<div id="ref-domshlak:15:redblack" class="csl-entry">

Domshlak, Carmel, Jörg Hoffmann, and Michael Katz. 2015. “Red-Black Planning: A New Systematic Approach to Partial Delete Relaxation.” *Artificial Intelligence* 221: 73–114.

</div>

<div id="ref-DBLP:conf/aips/FawcettVH0HL14" class="csl-entry">

Fawcett, Chris, Mauro Vallati, Frank Hutter, Jörg Hoffmann, Holger H. Hoos, and Kevin Leyton-Brown. 2014. “Improved Features for Runtime Prediction of Domain-Independent Planners.” *Proc. Of ICAPS 2014*.

</div>

<div id="ref-nilsson:71:strips" class="csl-entry">

Fikes, Richard, and Nils J. Nilsson. 1971. “STRIPS: A New Approach to the Application of Theorem Proving to Problem Solving.” *Artif. Intell.* 2 (3/4): 189–208.

</div>

<div id="ref-fox" class="csl-entry">

Fox, Maria, and Derek Long. 2003. “PDDL2.1: An Extension to PDDL for Expressing Temporal Planning Domains.” *J. Artif. Intell. Res. (JAIR)* 20: 61–124.

</div>

<div id="ref-claspfolio" class="csl-entry">

Gebser, Martin, Roland Kaminski, Benjamin Kaufmann, Torsten Schaub, Marius Thomas Schneider, and Stefan Ziller. 2011. “A Portfolio Solver for Answer Set Programming: Preliminary Report.” *Proceedings of the 11th International Conference Logic Programming and Nonmonotonic Reasoning (LPNMR)*, 352–57.

</div>

<div id="ref-clasp" class="csl-entry">

Gebser, Martin, Benjamin Kaufmann, André Neumann, and Torsten Schaub. 2007. “*Clasp* : A Conflict-Driven Answer Set Solver.” *Proceedings of the 9th International Conference Logic Programming and Nonmonotonic Reasoning (LPNMR)*, 260–65.

</div>

<div id="ref-GHLS+09" class="csl-entry">

Gerevini, A., P. Haslum, D. Long, A. Saetti, and Y. Dimopoulos. 2009. “Deterministic Planning in the Fifth International Planning Competition: PDDL3 and Experimental Evaluation of the Planners.” *Artificial Intelligence* 173 (5-6): 619–68.

</div>

<div id="ref-GereviniLPPSS19SOCS" class="csl-entry">

Gerevini, Alfonso, Nir Lipovetzky, Nico Peli, Francesco Percassi, Alessandro Saetti, and Ivan Serina. 2019. “Novelty Messages Filtering for Multi Agent Privacy-Preserving Plannin.” *Proceedings of the Twelfth International Symposium on Combinatorial Search, SOCS*, 79–87.

</div>

<div id="ref-GereviniLPSS19ICAPS" class="csl-entry">

Gerevini, Alfonso, Nir Lipovetzky, Francesco Percassi, Alessandro Saetti, and Ivan Serina. 2019. “Best-First Width Search for Multi Agent Privacy-Preserving Planning.” *Proceedings of the Twenty-Ninth International Conference on Automated Planning and Scheduling, ICAPS*, 163–71.

</div>

<div id="ref-lpg-jair03" class="csl-entry">

Gerevini, Alfonso, Alessandro Saetti, and Ivan Serina. 2003. “Planning through Stochastic Local Search and Temporal Action Graphs.” *J. Artif.Intell. Res. (JAIR)* 20: 239–90.

</div>

<div id="ref-lpg06" class="csl-entry">

Gerevini, Alfonso, Alessandro Saetti, and Ivan Serina. 2006. “An Approach to Temporal Planning and Scheduling in Domains with Predictable Exogenous Events.” *J. Artif. Intell. Res.* 25: 187–231.

</div>

<div id="ref-GereviniSS08" class="csl-entry">

Gerevini, Alfonso, Alessandro Saetti, and Ivan Serina. 2008. “An Approach to Efficient Planning with Numerical Fluents and Multi-Criteria Plan Quality.” *Artif. Intell.* 172 (8-9): 899–944.

</div>

<div id="ref-GereviniSS11" class="csl-entry">

Gerevini, Alfonso, Alessandro Saetti, and Ivan Serina. 2011a. “An Empirical Analysis of Some Heuristic Features for Planning through Local Search and Action Graphs.” *Fundam. Inform.* 107 (2-3): 167–97.

</div>

<div id="ref-GereviniSS11x" class="csl-entry">

Gerevini, Alfonso, Alessandro Saetti, and Ivan Serina. 2011b. “Planning in Domains with Derived Predicates through Rule-Action Graphs and Local Search.” *Ann. Math. Artif. Intell.* 62 (3-4): 259–98.

</div>

<div id="ref-pbp" class="csl-entry">

Gerevini, Alfonso, Alessandro Saetti, and Mauro Vallati. 2014. “Planning through Automatic Portfolio Configuration: The PbP Approach.” *J. Artif.Intell. Res. (JAIR)* 50: 639–96.

</div>

<div id="ref-DBLP:journals/aicom/GereviniSV15" class="csl-entry">

Gerevini, Alfonso, Alessandro Saetti, and Mauro Vallati. 2015. “Exploiting Macro-Actions and Predicting Plan Length in Planning as Satisfiability.” *AI Commun.* 28 (2): 323–44.

</div>

<div id="ref-DBLP:conf/aaai/GereviniS00" class="csl-entry">

Gerevini, Alfonso, and Lenhart K. Schubert. 2000. “Discovering State Constraints in DISCOPLAN: Some New Results.” *Proceedings of the Seventeenth National Conference on Artificial Intelligence and Twelfth Conference on on Innovative Applications of Artificial Intelligence*, 761–67.

</div>

<div id="ref-ghallab:04:book" class="csl-entry">

Ghallab, Malik, Dana S. Nau, and Paolo Traverso. 2004. *Automated Planning - Theory and Practice*. Elsevier.

</div>

<div id="ref-hall2009weka" class="csl-entry">

Hall, Mark, Eibe Frank, Geoffrey Holmes, Bernhard Pfahringer, Peter Reutemann, and Ian H Witten. 2009. “The WEKA Data Mining Software: An Update.” *ACM SIGKDD Explorations* 11 (1): 10–18.

</div>

<div id="ref-DBLP:journals/ai/Helmert03" class="csl-entry">

Helmert, Malte. 2003. “Complexity Results for Standard Benchmark Domains in Planning.” *Artif. Intell.* 143 (2): 219–62.

</div>

<div id="ref-fastd06" class="csl-entry">

Helmert, Malte. 2006. “The Fast Downward Planning System.” *J. Artif.Intell. Res. (JAIR)* 26: 191–246.

</div>

<div id="ref-DBLP:conf/aips/HelmertD09" class="csl-entry">

Helmert, Malte, and Carmel Domshlak. 2009. “Landmarks, Critical Paths and Abstractions: What’s the Difference Anyway?” *Proc. Of ICAPS 2009*.

</div>

<div id="ref-torchlight" class="csl-entry">

Hoffmann, J. 2011. “Analyzing Search Topology without Running Any Search: On the Connection between Causal Graphs and h+.” *J. Artif.Intell. Res. (JAIR)* 41: 155–229.

</div>

<div id="ref-ff" class="csl-entry">

Hoffmann, J., and B. Nebel. 2001. “The FF Planning System: Fast Plan Generation through Heuristic Search.” *J. Artif.Intell. Res. (JAIR)* 14: 253–302.

</div>

<div id="ref-claspfolio2" class="csl-entry">

Hoos, Holger, Marius Thomas Lindauer, and Torsten Schaub. 2014. “Claspfolio 2: Advances in Algorithm Selection for Answer Set Programming.” *<span class="nocase">Theory and Practice of Logic Programming</span>* 14 (4-5): 569–85.

</div>

<div id="ref-howe99" class="csl-entry">

Howe, Adele, Eric Dahlman, Chistopher Hansen, Anneliese Von Mayrhauser, and Michael Scheetz. 1999. “Exploiting Competitive Planner Performance.” *Proc. Of ECP-99*, 62–72.

</div>

<div id="ref-HutterHLS09" class="csl-entry">

Hutter, F., H. H. Hoos, K. Leyton-Brown, and T. Stützle. 2009. “ParamILS: An Automatic Algorithm Configuration Framework.” *J. Artif. Intell. Res. (JAIR)* 36: 267–306.

</div>

<div id="ref-DBLP:journals/ai/HutterXHL14" class="csl-entry">

Hutter, Frank, Lin Xu, Holger H. Hoos, and Kevin Leyton-Brown. 2014a. “Algorithm Runtime Prediction: Methods & Evaluation.” *Artif. Intell.* 206: 79–111.

</div>

<div id="ref-epms" class="csl-entry">

Hutter, Frank, Lin Xu, Holger H. Hoos, and Kevin Leyton-Brown. 2014b. “Algorithm Runtime Prediction: Methods & Evaluation.” *Artificial Intelligence* 206: 79–111.

</div>

<div id="ref-korf:85:macro" class="csl-entry">

Korf, Richard E. 1985. “Macro-Operators: A Weak Method for Learning.” *Artif. Intell.* 26 (1): 35–77. <https://doi.org/10.1016/0004-3702(85)90012-8>.

</div>

<div id="ref-DBLP:journals/jmlr/KotthoffTHHL17" class="csl-entry">

Kotthoff, Lars, Chris Thornton, Holger H. Hoos, Frank Hutter, and Kevin Leyton-Brown. 2017. “Auto-WEKA 2.0: Automatic Model Selection and Hyperparameter Optimization in WEKA.” *Journal of Machine Learning Research* 18: 25:1–5.

</div>

<div id="ref-DBLP:conf/ecai/Krajnansky0BF14" class="csl-entry">

Krajnanský, Michal, Jörg Hoffmann, Olivier Buffet, and Alan Fern. 2014. “Learning Pruning Rules for Heuristic Search Planning.” *Proceedings of the Twenty-First European Conference on Artificial Intelligence (ECAI 2014)*, 483–88.

</div>

<div id="ref-LELIS201651" class="csl-entry">

Lelis, Levi H. S., Roni Stern, Shahab Jabbari Arfaee, Sandra Zilles, Ariel Felner, and Robert C. Holte. 2016. “Predicting Optimal Solution Costs with Bidirectional Stratified Sampling in Regular Search Spaces.” *Artificial Intelligence* 230: 51–73.

</div>

<div id="ref-probe" class="csl-entry">

Lipovetzky, Nir, and Hector Geffner. 2011. “Searching for Plans with Carefully Designed Probes.” *Proc. Of ICAPS 2011*, 154–61.

</div>

<div id="ref-MarateaPR14" class="csl-entry">

Maratea, Marco, Luca Pulina, and Francesco Ricca. 2014. “A Multi-Engine Approach to Answer-Set Programming.” *<span class="nocase">Theory and Practice of Logic Programming</span>* 14 (6): 841–68.

</div>

<div id="ref-MD75" class="csl-entry">

Marquardt, W., D., and D. Snee. 1975. “Ridge Regression in Practice.” *The American Statistician* 29(1): 3–20.

</div>

<div id="ref-MPLM08" class="csl-entry">

Matos, P., J. Planes, F. Letombe, and J. Marques-Silva. 2008. “A MAX-SAT Algorithm Portfolio.” *Proceedings of the 18th European Conference on Artificial Intelligence (ECAI)*, 911–12.

</div>

<div id="ref-arvand" class="csl-entry">

Nakhost, Hootan, Martin Müller, Richard Valenzano, and Fan Xie. 2011. “Arvand: The Art of Random Walks.” *Booklet of the Seventh International Planning Competition*.

</div>

<div id="ref-NissimB14" class="csl-entry">

Nissim, Raz, and Ronen I. Brafman. 2014. “Distributed Heuristic Forward Search for Multi-Agent Planning.” *J. Artif. Intell. Res.* 51: 293–332.

</div>

<div id="ref-DBLP:conf/aips/PercassiGSSV20" class="csl-entry">

Percassi, Francesco, Alfonso Emilio Gerevini, Enrico Scala, Ivan Serina, and Mauro Vallati. 2020. “Generating and Exploiting Cost Predictions in Heuristic State-Space Planning.” *Proceedings of the Thirtieth International Conference on Automated Planning and Scheduling,* 569–73.

</div>

<div id="ref-DBLP:conf/socs/PercassiGG17" class="csl-entry">

Percassi, Francesco, Alfonso Gerevini, and Hector Geffner. 2017. “Improving Plan Quality through Heuristics for Guiding and Pruning the Search: A Study Using LAMA.” *Proceedings of the Tenth International Symposium on Combinatorial Search (SOCS 2017)*, 144–48.

</div>

<div id="ref-DBLP:journals/ai/Pohl70" class="csl-entry">

Pohl, Ira. 1970. “Heuristic Search Viewed as Path Finding in a Graph.” *Artificial Intelligence* 1 (3): 193–204.

</div>

<div id="ref-PT07" class="csl-entry">

Pulina, L., and A. Tacchella. 2007. “A Multi-Engine Solver for Quantified Boolean Formulas.” *Proceedings of the 13th International Conference on Principles and Practice of Constraint Programming (CP)*, 574–89.

</div>

<div id="ref-radzi" class="csl-entry">

Radzi, Nor Haizan Mohamed. 2010. “Multi-Objective Planning Using Linear Programming.” PhD thesis, University of Strathclyde, Glasgow, UK.

</div>

<div id="ref-lama10" class="csl-entry">

Richter, Silvia, and Matthias Westphal. 2010. “The LAMA Planner: Guiding Cost-Based Anytime Planning with Landmarks.” *J. Artif.Intell. Res. (JAIR)* 39: 127–77.

</div>

<div id="ref-rintanen12" class="csl-entry">

Rintanen, Jussi. 2012. “Engineering Efficient Planners with SAT.” *Proceedings of the 20th European Conference on Artificial Intelligence (ECAI)*, 684–89.

</div>

<div id="ref-DBLP:journals/ijait/RizziniFVGH17" class="csl-entry">

Rizzini, Mattia, Chris Fawcett, Mauro Vallati, Alfonso Gerevini, and Holger Hoos. 2017. “Static and Dynamic Portfolio Methods for Optimal Planning: An Empirical Analysis.” *International Journal on Artificial Intelligence Tools* 26 (1): 1–27.

</div>

<div id="ref-DBLP:journals/ai/RobertsH09" class="csl-entry">

Roberts, Mark, and Adele E. Howe. 2009. “Learning from Planner Performance.” *Artif. Intell.* 173 (5-6): 536–61.

</div>

<div id="ref-roba1" class="csl-entry">

Roberts, Mark, Adele E. Howe, and Indrajit Ray. 2014. “Evaluating Diversity in Classical Planning.” *Proceedings of the Twenty-Fourth International Conference on International Conference on Automated Planning and Scheduling*, 253–61.

</div>

<div id="ref-robertshowe08" class="csl-entry">

<span class="nocase">Roberts, Mark, Adele E. Howe, Brandon Wilson, and Marie desJardins</span>. 2008. “What Makes Planners Predictable?” *Proceedings of the 18th International Conference on Automated Planning and Scheduling (ICAPS 2008)*, 288–95.

</div>

<div id="ref-10.5555/645526.657141" class="csl-entry">

Robnik-Sikonja, Marko, and Igor Kononenko. 1997. “An Adaptation of Relief for Attribute Estimation in Regression.” *Proceedings of the Fourteenth International Conference on Machine Learning* (San Francisco, CA, USA), ICML ’97, 296–304.

</div>

<div id="ref-roller" class="csl-entry">

Rosa, Tomás de la, Sergio Jiménez Celorrio, Raquel Fuentetaja, and Daniel Borrajo. 2011. “Scaling up Heuristic Planning with Relational Decision Trees.” *J. Artif.Intell. Res. (JAIR)* 40.

</div>

<div id="ref-scala:14:macro" class="csl-entry">

Scala, Enrico. 2014. “Plan Repair for Resource Constrained Tasks via Numeric Macro Actions.” *Proc. Of ICAPS 2014*.

</div>

<div id="ref-scala:15:macro2" class="csl-entry">

Scala, Enrico, and Pietro Torasso. 2015. “Deordering and Numeric Macro Actions for Plan Repair.” *Proc. Of IJCAI 2015*, 1673–81.

</div>

<div id="ref-DBLP:conf/aaai/SeippSHH15" class="csl-entry">

Seipp, Jendrik, Silvan Sievers, Malte Helmert, and Frank Hutter. 2015. “Automatic Configuration of Sequential Planning Portfolios.” *Proc. Of AAAI 2015*, 3364–70.

</div>

<div id="ref-SerinaAIJ2010" class="csl-entry">

Serina, I. 2010. “Kernel Functions for Case-Based Planning.” *Artificial Intelligence* 174(16-17): 1369–406.

</div>

<div id="ref-shen:19:nnhypergraph" class="csl-entry">

Shen, William, Felipe W. Trevizan, and Sylvie Thiébaux. 2019. “Learning Domain-Independent Planning Heuristics with Hypergraph Networks.” *CoRR* abs/1911.13101.

</div>

<div id="ref-DBLP:journals/ai/SternFBPSG14" class="csl-entry">

Stern, Roni, Ariel Felner, Jur van den Berg, Rami Puzis, Rajat Shah, and Ken Goldberg. 2014. “Potential-Based Bounded-Cost Search and Anytime Non-Parametric A$`{}^{\mbox{*}}`$.” *Artificial Intelligence* 214: 1–25.

</div>

<div id="ref-DBLP:conf/ijcai/ThayerR11" class="csl-entry">

Thayer, Jordan Tyler, and Wheeler Ruml. 2011. “Bounded Suboptimal Search: A Direct Approach Using Inadmissible Estimates.” *Proc. Of IJCAI 2011*, 674–79.

</div>

<div id="ref-toyer:20:asnet" class="csl-entry">

Toyer, Sam, Sylvie Thiébaux, Felipe W. Trevizan, and Lexing Xie. 2020. “ASNets: Deep Learning for Generalised Planning.” *J. Artif. Intell. Res.* 68: 1–68.

</div>

<div id="ref-DBLP:journals/ker/VallatiCG19" class="csl-entry">

Vallati, Mauro, Federico Cerutti, and Massimiliano Giacomin. 2019. “Predictive Models and Abstract Argumentation: The Case of High-Complexity Semantics.” *Knowl. Eng. Rev.* 34.

</div>

<div id="ref-DBLP:journals/ker/VallatiCM18" class="csl-entry">

Vallati, Mauro, Lukás Chrpa, and Thomas Leo McCluskey. 2018. “What You Always Wanted to Know about the Deterministic Part of the International Planning Competition (IPC) 2014 (but Were Too Afraid to Ask).” *The Knowledge Engineering Review (KER)* 33: e3.

</div>

<div id="ref-VallatiCS20" class="csl-entry">

Vallati, Mauro, Lukás Chrpa, and Ivan Serina. 2020. “MEvo: A Framework for Effective Macro Sets Evolution.” *J. Exp. Theor. Artif. Intell.* 32 (4): 685–703.

</div>

<div id="ref-DBLP:conf/ijcai/VallatiHCM15" class="csl-entry">

Vallati, Mauro, Frank Hutter, Lukás Chrpa, and Thomas Leo McCluskey. 2015. “On the Effective Configuration of Planning Domain Models.” *Proceedings of the Twenty-Fourth International Joint Conference on Artificial Intelligence, IJCAI*, 1704–11.

</div>

<div id="ref-DBLP:conf/aips/VallatiS18" class="csl-entry">

Vallati, Mauro, and Ivan Serina. 2018. “A General Approach for Configuring PDDL Problem Models.” *Proc. Of ICAPS 2019*, 431–36.

</div>

<div id="ref-DBLP:journals/fuin/VallatiSSG16" class="csl-entry">

Vallati, Mauro, Ivan Serina, Alessandro Saetti, and Alfonso Gerevini. 2016. “Identifying and Exploiting Features for Effective Plan Retrieval in Case-Based Planning.” *Fundam. Inform.* 149 (1-2): 209–40.

</div>

<div id="ref-Wilcoxon64" class="csl-entry">

Wilcoxon, F., and R. A. Wilcox. 1964. *Some Rapid Approximate Statistical Procedures*. American Cyanamid Co.

</div>

<div id="ref-satzilla" class="csl-entry">

Xu, Lin, Frank Hutter, Holger H Hoos, and Kevin Leyton-Brown. 2008. “SATzilla: Portfolio-Based Algorithm Selection for SAT.” *Journal of Artificial Intelligence Research*, 565–606.

</div>

<div id="ref-DBLP:conf/aips/YoonFG06" class="csl-entry">

Yoon, Sung Wook, Alan Fern, and Robert Givan. 2006. “Learning Heuristic Functions from Relaxed Plans.” *Proceedings of the Sixteenth International Conference on Automated Planning and Scheduling, (ICAPS 2006)*, 162–71.

</div>

</div>

[^1]: The grounding of a planning task is a transformation of all operators in a set of action instances, one for each possible instantiate of its parameters. Powerful techniques to do this automatically and in a way to focus only on actually reachable actions is described by (Helmert 2003).

[^2]: This can be downloaded from the <http://planning.domains/> website.

[^3]: The actual predicted costs and the model parameterisation can be found at <https://bitbucket.org/maurovallati/icaps-2020/>
