---
title: "An Approach to Quantify Plans Robustness in Real-world Applications"
authors: ["Francesco Percassi", "Sandra Castellanos-Paez", "Romain Rombourg", "Mauro Vallati"]
venue: "Proceedings of the Thirty-Fourth International Joint Conference on Artificial Intelligence, IJCAI 2025, Montreal, Canada, August 16-22, 2025"
year: 2025
type: "conference"
doi: "10.24963/IJCAI.2025/956"
url: "https://doi.org/10.24963/IJCAI.2025/956"
pages: "8600-8607"
publisher: "ijcai.org"
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:conf/ijcai/PercassiCRV25"
abstract: "Automated planning systems are increasingly exploited in real-world applications, that are characterised by uncertainty and noise coming from for instance sensors, actuators, and exogenous conditions. Under such circumstances, it is crucial to maximise the deployability of generated plans by assessing their robustness with regards to different conditions, minimising the need for replanning: replanning is often computationally expensive and can hinder the usefulness of planning systems. In the light of noise and uncertainty, in many application domains goals tend to be an indication of expected outcomes, and achieving exactly the stated goal is not necessary; it is sufficient that plans reach an acceptable region around the goal (see, e.g., urban traffic control or underwater exploration). A key aspect is therefore the distinction between valid and executable plans in the considered context. To foster the use of automated planning in real-world applications, in this paper we crisply define execution-invariant problems, i.e. problems for which plans maintain executability regardless of noise and uncertainty. We then propose a statistical approach to evaluate the robustness of such plans, providing a quantifiable framework for assessing their resilience to reach a goal within a defined bound, and the impact of different perturbations. Finally, we demonstrate on realistic benchmarks the capabilities of the proposed approaches and techniques."
---

> **Author accepted manuscript.** Francesco Percassi, Sandra Castellanos-Paez, Romain Rombourg, Mauro Vallati. An Approach to Quantify Plans Robustness in Real-world Applications. Proceedings of the Thirty-Fourth International Joint Conference on Artificial Intelligence, IJCAI 2025, Montreal, Canada, August 16-22, 2025, 2025.
> Published version: https://doi.org/10.24963/IJCAI.2025/956

# An Approach to Quantify Plans Robustness in Real-world Applications

Francesco Percassi, Sandra Castellanos-Paez, Romain Rombourg, Mauro Vallati

## Abstract

Automated planning systems are increasingly exploited in real-world applications, that are characterised by uncertainty and noise coming from for instance sensors, actuators, and exogenous conditions. Under such circumstances, it is crucial to maximise the deployability of generated plans by assessing their robustness with regards to different conditions, minimising the need for replanning: replanning is often computationally expensive and can hinder the usefulness of planning systems. In the light of noise and uncertainty, in many application domains goals tend to be an indication of expected outcomes, and achieving exactly the stated goal is not necessary; it is sufficient that plans reach an acceptable region around the goal (see, e.g., urban traffic control or underwater exploration). A key aspect is therefore the distinction between valid and executable plans in the considered context. To foster the use of automated planning in real-world applications, in this paper we crisply define execution-invariant problems, i.e. problems for which plans maintain executability regardless of noise and uncertainty. We then propose a statistical approach to evaluate the robustness of such plans, providing a quantifiable framework for assessing their resilience to reach a goal within a defined bound, and the impact of different perturbations. Finally, we demonstrate on realistic benchmarks the capabilities of the proposed approaches and techniques.

# Introduction

Automated planning is increasingly exploited to tackle complex problems in diverse real-world applications, including urban traffic control (Vallati et al. 2016), digital forensics (Khan et al. 2023), unmanned aerial vehicle control (Kiam et al. 2020), and pharmacokinetic optimization (Alaboud and Coles 2019). However, the effective use of planning systems in such scenarios is often hindered by the inherent presence of uncertainty and noise. Imperfect sensors, unreliable actuators, and unpredictable external factors–such as weather conditions or unexpected traffic demands–can render plans ineffective when deployed. When execution deviates from the expected trajectory, a traditional approach is to replan or to perform plan repair (<span class="nocase">Fox, Gerevini, et al.</span> 2006), but this can significantly diminish the utility of planning systems. Replanning and repairing are computationally expensive, especially when using expressive formalisms like PDDL+, and can disrupt ongoing operations. Consequently, the practical usability of plans in real-world scenarios heavily depends on their robustness to varying conditions, minimising the need for costly additional operations.

Several works have addressed plan robustness from various perspectives. Some focus on generating robust plans from the outset (Fritz and McIlraith 2009; Chrpa and Karpas 2024), explicitly considering exogenous events and dynamic environments. Others analyse the robustness of existing plans, such as the work by (Fox, Howey, et al. 2006), which investigates robustness concerning action timing uncertainty. The work (Cashmore et al. 2021) proposes an approach to identify decoupled robustness envelopes for temporal plans, characterizing their validity with respect to temporal constraints and contingencies. More recently, (Percassi and Vallati 2024) introduced a “what-if” analysis for urban traffic control, assessing plan performance under manually injected perturbations. However, these analyses often neglect the true underlying distribution of variables, limiting their effectiveness when historical data is available. This motivates the need for approaches that can leverage such data for a more accurate assessment of robustness.

Furthermore, in many real-world domains operating under noisy and dynamic conditions, goals often represent desired outcomes rather than strict targets. Achieving the precisely stated goal is frequently unnecessary; it suffices for plans to guide execution towards an acceptable region around the goal. This is evident in domains like underwater exploration (Chrpa et al. 2017), where the objective is often to provide a general survey of an area rather than reaching a precise set of waypoints, or in autonomous driving, where arriving within a reasonable proximity of a destination is sufficient. This shift from strict goal satisfaction to achieving acceptable outcomes necessitates new approaches to robustness evaluation that focus on plans executability rather than strict validity.

To foster the use of automated planning in real-world applications, this paper introduces the concept of execution-invariant problems, which formalise planning problems where plans maintain executability despite noise and uncertainty. We propose a novel statistical framework for evaluating the robustness of such plans, offering a quantifiable measure of their resilience in reaching a goal within defined bounds. Our approach can explicitly incorporate statistical information about perturbations, allowing for more accurate and informative robustness assessments when historical data or variable distributions are available. We demonstrate the applicability of our framework on realistic benchmarks, showcasing its effectiveness in evaluating plan robustness.

# Background

In this section, we briefly introduce the syntax and semantics of time-discrete <span class="smallcaps">Pddl+</span>, which is the planning formalism considered in the experiments for this work.

A *time-discrete <span class="smallcaps">Pddl+</span> planning task*, denoted as $`\Pi`$, is defined as a tuple $`\ensuremath{\langle  F, X, I, G, A, E, P  \rangle}`$ along with a *time discretisation step* $`\delta \in \mathbb{Q}^+`$. $`F`$ is a finite set of Boolean variables, each taking values in $`\mathbb{B} = \{ \bot, \top \}`$. $`X`$ is a finite set of numeric variables, each with a domain in $`\mathbb{Q}`$. $`I`$ is the initial state, where a state is defined as a full assignment of values to all variables in $`F`$ and $`X`$, consistent with their respective domains. $`G`$ is the goal state description, expressed as a set of Boolean and numeric. A boolean condition is of the form $`\ensuremath{\langle f = b \rangle}`$, where $`f \in F`$ and $`b \in \mathbb{B}`$. A numeric condition is of the form $`\ensuremath{\langle \varphi \bowtie 0 \rangle}`$, where $`\varphi`$ is a mathematical expression defined over $`X`$ and $`\bowtie \in \ensuremath{\{<, \leq, =, \geq, >\}}`$. $`A`$, $`E`$ and $`P`$ are finite sets of actions, events, and processes. An element $`z \in A \cup E \cup P`$ is represented as a pair $`\ensuremath{\langle \textit{pre}(z), \textit{eff}(z) \rangle}`$, where $`\textit{pre}(z)`$ and $`\textit{eff}(z)`$ denote the precondition and effects of $`z`$, respectively. $`\textit{pre}(z)`$ is expressed as propositional formulae having Boolean and numeric conditions as terms. $`\textit{eff}(z)`$, for action and events, consists of a set of Boolean and numeric effects of the form $`\ensuremath{\langle f:=b \rangle}`$ and $`\ensuremath{\langle x:=\varphi \rangle}`$, respectively. Processes have preconditions like actions and events, but their effects are defined as a set of time-discrete numeric effects of the form $`\langle x, \varphi \rangle`$, meaning that $`\varphi`$ contributes to the finite difference of $`x`$ as time progresses by $`\delta`$, i.e., $`x(t + \delta) = x(t) + \varphi(\delta) \cdot \delta`$.

A <span class="smallcaps">Pddl+</span> plan $`\pi_t`$ is represented as a pair $`\langle \pi, t_e \rangle`$, where $`\pi`$ is a sequence of timestamped actions $`\langle \langle a_1, t_1 \rangle, \ldots, \langle a_n, t_n \rangle \rangle`$, and $`t_e \in \mathbb{Q}_{\geq 0}`$ denotes the plan’s makespan or total duration. The plan is well-defined if $`t_i`$ and $`t_e`$ are multiples of $`\delta`$, and the condition $`0 \leq t_i \leq t_{i+1} \leq t_e`$ holds for all $`i \in \{1, \ldots, n-1\}`$.

The validity of $`\pi_t`$ is determined by simulating its execution over discrete timestamps that are multiples of $`\delta`$. This simulation tracks all changes to the state over time by considering the effects of actions, any events triggered during execution, and processes active at each time step. Each action $`a`$ applied at its timestamp $`t_i`$ induces an instantaneous state transition, applying its effects and producing a new state. After the application of each action and after the time progresses by $`\delta`$, events are evaluated and applied if their preconditions are satisfied. At every discrete timestamp within the interval $`\{0, \delta, 2\cdot\delta, \ldots, t_e\}`$, processes also contribute to temporal state transitions. This iterative procedure continues throughout the entire makespan. A plan $`\pi_t`$ is valid for $`\Pi`$ if and only if every action is applicable and the final state satisfies the goal condition $`G`$. For further details about this semantics, see (Fox et al. 2012; Percassi et al. 2023).

Although background concepts have been presented for the <span class="smallcaps">Pddl+</span> planning formalism, since it is the most expressive planning formalism and it is exploited in a number of real-world applications, the following notions can be applied to any planning formalism featuring a numeric component, such as <span class="smallcaps">Pddl2.1</span>(Fox and Long 2003).

# Case Studies

This section presents the three case studies that will be considered in the paper. The first domain, Non-Linear Car, is a toy problem introduced for explanatory purposes and will be used as a running example. Urban Traffic Control and Baxter are drawn from real-world applications, and will be considered for the experimental analysis.

#### Non-Linear-Car.

In this well-known domain the aim is to guide a car along a straight road. The domain involves five numeric variables, i.e., $`X = \{x, v, a, \ensuremath{c_\textit{drag}}, i_a\}`$, where $`x`$, $`v`$, and $`a`$ represent the car’s position, velocity, and acceleration, respectively. The variable $`c_\textit{drag}`$ accounts for drag and $`i_a`$ denotes the intensity of the acceleration. Two actions control acceleration, i.e., $`A  = \ensuremath{\{\ensuremath{\textit{acc}}, \ensuremath{\textit{dec}}\}}`$ where $`\ensuremath{\textit{acc}}= \ensuremath{\langle \top, \ensuremath{\{\ensuremath{\langle a:= a + i_a \rangle}\}} \rangle}`$ and $`\ensuremath{\textit{dec}}= \ensuremath{\langle \top, \ensuremath{\{\ensuremath{\langle a:= a - i_a \rangle}\}} \rangle}`$. In the initial state, the car is stationary, and $`c_\textit{drag}`$ and $`i_a`$ are set according to estimated values. The physics of the car is modelled through the processes $`P = \ensuremath{\{\rho_\textit{move}, \rho_\textit{drag}\}}`$. $`\rho_{\textit{move}} = \ensuremath{\langle \top, \ensuremath{\{\ensuremath{\langle x,v \rangle}, \ensuremath{\langle v, a \rangle}\}} \rangle}`$ accounts for the position and velocity of the car. $`\rho_\textit{drag} = \ensuremath{\langle \ensuremath{\langle v \geq v_\textit{threshold} \rangle}, \ensuremath{\{\ensuremath{\langle v, - \ensuremath{c_\textit{drag}}\cdot v \rangle}\}} \rangle}`$ models the drag force, which is linearly dependent on the velocity of the car, and acts as a resistive force opposing the motion whenever a threshold velocity is reached. The objective is to control the car through a sequence of timed accelerations and decelerations, bringing it to a specific distance while returning it to a stationary state. <span id="exmp:runningexapmle" data-label="exmp:runningexapmle"></span>

#### Urban Traffic Control.

The urban traffic control (UTC) <span class="smallcaps">Pddl+</span> domain model addresses the problem of traffic signal optimisation in a given urban network, with the overall goal of minimise congestion (Kouaiti et al. 2024). The network is modelled as a directed graph, where nodes represent junctions and edges denote road links. Each junction operates through predefined traffic signal configurations, which regulate flows between incoming and outgoing links. Traffic flows are modelled as continuous processes, while transitions between signal stages are represented as discrete events. The planning system is in charge of selecting which configuration to use, and when, on each junction of the region.

#### Baxter.

This domain model encodes in <span class="smallcaps">Pddl+</span> a robotic manipulation scenario of an articulated object in a three-dimensional space (Bertolucci et al. 2020). More specifically, it considers a Baxter robot, that is provided with two arms, tasked to manipulate an object into a desired final configuration. The manipulation involves a sequence of actions that allows the Baxter to grasp two links and modify the angle of the joint connecting these links together. Joints are not explicitly modelled in the representation, but by the fact that two links are connected and by the value of the numerical function describing their related orientation on the vertical or horizontal plane. Notably, the effects of the manipulation of two connected links are propagated via corresponding predicates to the upstream part of the object.

# Assumptions and Notation

Before formally presenting the notions of execution-invariant tasks, of plan robustness, and the related aspects and dimensions, it is essential to outline the underlying assumptions and to introduce the necessary notation.

#### Usage of Invariant Variables

We assume the form of the mathematical expression $`\varphi`$ used in the planning task definition. Specifically, $`\varphi`$ is defined as $`\varphi := \varphi + \varphi \; \mid \; \varphi - \varphi \; \mid \; \varphi \cdot \varphi \; \mid \; \varphi / \varphi \; \mid \; x`$, where $`x`$ is a numeric variable. This formulation intentionally excludes the direct use of constants in the mathematical expressions. This syntactic approach allows us to model constant parameters of the domain as variables.

#### Numeric Variables Domains

In formalisms related to numeric planning, numeric variables are defined over unbounded domains. However, in many application contexts, numeric variables naturally exhibit bounded domains determined by the application’s specifics. For instance, in the UTC domain, the link occupancy (i.e., number of vehicles in a link) is implicitly constrained by the domain. Specifically, given a link $`l`$, its occupancy $`\textit{occupancy}_l`$ can vary within the range $`[0, \textit{capacity}_l]`$, where $`\textit{capacity}_l`$ denotes the maximum capacity of $`l`$. This observation is well-established in the literature and has significant implications for the decidability of numeric planning tasks (Helmert 2002; Gigante and Scala 2023).

While we agree that, in general, deducing implicit bounds is not always straightforward (Kuroiwa et al. 2023), for this work we assume that explicit bounds are known for the numeric variables. Whenever bounds cannot be derived from the domain itself, it is possible to define meaningful ranges relevant to the application under consideration.

Formally, for each $`x \in X`$, we assume a finite domain $`\mathbb{D}_x = [\underline{x}, \overline{x}]`$, where $`\underline{x}, \overline{x} \in \mathbb{Q}`$ and $`\underline{x} \leq \overline{x}`$. Given a generic set of variable $`V`$, we denote by $`\ensuremath{\textsc{States}}(V)`$ the set of all possible full assignments to $`V`$ over their respective domains.

#### Executable and Valid Plans

In this work, we are interested in distinguishing between the notions of executability and validity of a plan. Given a plan $`\pi`$ for a problem $`\Pi`$ expressed in some planning formalism, we define a plan as executable if and only if it can be successfully executed from the initial state, satisfying all the necessary conditions at each step, following the adopted semantics. A plan is valid if it is executable and, in addition, it reaches a state satisfying the goal. The sets of all executable and valid plans for $`\Pi`$ are denoted by $`\ensuremath{\textsc{Exec}}(\Pi)`$ and $`\ensuremath{\textsc{Plans}}(\Pi)`$, respectively.

In terms of notation, since we will investigate the validity of a plan under unknown variations of the initial state, we denote by $`\Pi`$ the original planning task and by $`\Pi[I]`$ the planning task where the initial state is replaced by $`I`$. The initial states are assumed to be realisations of a random variable $`\mathcal{I}`$ with a distribution $`f_{\mathcal{I}}`$ representative of its possible outcomes.

# Execution-Invariant Planning Tasks

Many real-world domains involve noise and uncertainty, where the exact achievement of a goal is less critical than reaching an acceptable outcome. A key aspect is therefore the distinction between valid and executable plans in such context. To crisply define execution-invariant problems, we first need to define the space of possible variations with respect to a subset of the numeric variables.

<div class="defi">

**Definition 1** (Perturbation State Space). *Let $`\Pi`$ be a planning task with variables $`F \cup X`$ where $`\ensuremath{\tilde{X}}\subseteq X`$ and $`\ensuremath{\tilde{X}}\neq \emptyset`$, and let $`s \in \ensuremath{\textsc{States}}(\Pi)`$. The *perturbation state space induced by $`s`$ over $`\ensuremath{\tilde{X}}`$* is defined as:
``` math
\begin{align*}
\ensuremath{\tilde{S}(s, \ensuremath{\tilde{X}})} &= \ensuremath{\{
\tilde{s} = \ensuremath{s_\textit{fix}}\cup \ensuremath{s_\textit{noise}}\mid \ensuremath{s_\textit{noise}}\in \ensuremath{\textsc{States}}(\ensuremath{\tilde{X}}
%\mathbb{D}_{\noisyX}
)
\}}\\
\ensuremath{s_\textit{fix}}&= \ensuremath{\{x:=s[x] \mid x \in F \cup X \setminus \ensuremath{\tilde{X}}\}}.
\end{align*}
```*

</div>

Intuitively, the state space $`\ensuremath{\tilde{S}(s, \ensuremath{\tilde{X}})}`$ is obtained by keeping the state $`s`$ fixed for the variables that are not perturbed, i.e., $`\ensuremath{s_\textit{fix}}`$, while allowing all the variables in $`\ensuremath{\tilde{X}}`$ to vary within their domain, i.e., $`\ensuremath{s_\textit{noise}}`$. Any state in this space is denoted by $`\tilde{s}`$. Henceforth, when we use $`\tilde{S}`$, we denote a generic perturbation state space corresponding to a set of variables $`\ensuremath{\tilde{X}}`$ and an initial state for a planning task $`\Pi`$.

The perturbation state space can be partitioned based on a given plan $`\pi`$ for $`\Pi`$, according to how states within it impact the validity of $`\pi`$. In particular, given a perturbed state $`\tilde{I}`$, we can validate the given plan $`\pi_t`$ for the problem $`\Pi[\tilde{I}]`$. This validation evaluation can result in three possible outcomes: (i) the plan is valid, meaning it is executable and achieves the goal, (ii) the plan is not valid but is executable, and (iii) the plan is not valid and is not executable. The states in a perturbation state space can therefore be grouped based on these three outcomes.

<div class="defi">

**Definition 2** (Validity, Executability and Failure Region). *Let $`\Pi`$ be a planning task and $`\tilde{S}`$ the corresponding perturbation state space. A plan $`\pi`$ for $`\Pi`$ induces a partition of $`\tilde{S}`$:
``` math
\begin{align*}
        \tilde{S}  &= V(\tilde{S}, \pi) \cup E(\tilde{S}, \pi) \cup F(\tilde{S}, \pi)\text{ such that }\\
        V(\tilde{S}, \pi) &= \ensuremath{\{
        \tilde{I} \in\tilde{S} \mid \pi \in \ensuremath{\textsc{Plans}}(\Pi[\tilde{I}])\}}\text{}\\
        E(\tilde{S}, \pi) &= \ensuremath{\{
        \tilde{I} \in \tilde{S}  \mid \pi \not \in \ensuremath{\textsc{Plans}}(\Pi[\tilde{I}]), \pi \in \ensuremath{\textsc{Exec}}(\Pi[\tilde{I}])\}}\text{}\\
        F(\tilde{S}, \pi) &= \ensuremath{\{
        \tilde{I} \in \tilde{S}  \mid \pi \not \in \ensuremath{\textsc{Exec}}(\Pi[\tilde{I}])\}}\text{, }
\end{align*}
```
where $`V(\tilde{S}, \pi)`$, $`E(\tilde{S}, \pi)`$ and $`F(\tilde{S}, \pi)`$ are referred to as *plan validity*, *executability* and *failure region*, respectively.*

</div>

With this definition in place, we can introduce the subclass of planning tasks we are interested in studying in this work. Specifically, we focus on planning tasks where the plan remains executable even if certain numeric variables in the initial state are perturbed in a given space. First, given a plan, we characterise this property.

<div class="defi">

**Definition 3** (Execution-Invariant Plan). *Let $`\Pi`$ be a planning task and $`\tilde{S}`$ a perturbation state space for some numeric variables $`\ensuremath{\tilde{X}}`$. A plan $`\pi \in \ensuremath{\textsc{Exec}}(\Pi)`$ is said to be *execution invariant* to $`\ensuremath{\tilde{X}}`$ if and only if $`F(\tilde{S}, \pi) = \emptyset`$.*

</div>

In other words, an execution-invariant plan remains executable regardless of variations in the initial state. This condition is enforced by requiring that the failure region be empty. Subsequently, using the property just introduced, we can formally identify the class of planning tasks considered in this work.

<div class="defi">

**Definition 4** (Execution-Invariant Planning Tasks). *A planning task is *execution-invariant* if and only if there exists a non-empty subset of its numeric variables $`\ensuremath{\tilde{X}}`$ such that every plan $`\pi \in \ensuremath{\textsc{Exec}}(\Pi)`$ is execution-invariant with respect to $`\ensuremath{\tilde{X}}`$.*

</div>

In other words, a planning task is execution-invariant if there exists a group of numeric variables such that the applicability of any executable plan is not affected by variations in those variables, provided the variations remain within a certain range.

The case studies introduced earlier align with the definition of execution-invariance. For instance, the Non-Linear-Car domain is trivially execution-invariant, as the actions *accelerate* and *decelerate* are always executable. This domain was deliberately selected as a simple example to illustrate the presented framework. In contrast, UTC and Baxter are domains that naturally exhibit execution-invariance. In the case of UTC, this property arises because the occupancies in the initial state do not appear in the preconditions of actions, making their values irrelevant to action applicability. For Baxter, it is always possible to change the configuration of two connected links regardless of their initial positions.

It is worth noting that, although the framework presented here can be applied to any planning formalism involving numeric components, it is particularly well-suited for <span class="smallcaps">Pddl+</span>. This suitability stems from <span class="smallcaps">Pddl+</span>’s explicit distinction between the agent and the environment, which naturally gives rise to scenarios where certain parameters, such as occupancies in UTC, influence only the environmental dynamics without affecting the applicability of actions.

# Plan Robustness

Having identified the class of planning tasks of interest for this work, we can now turn our attention to discuss how to quantify plan robustness. In essence, it is the probability that a given plan $`\pi`$ reaches a given goal $`G`$ across various instances of the problem. The formal definition is as follows:

<div id="def:robustness" class="defi">

**Definition 5** (Plan Robustness). *Let $`\Pi`$ be a planning task, let $`\mathcal{I}`$ be a random variable representing the possible initial states and $`f_{\mathcal{I}}`$ its distribution. The robustness of a plan $`\pi`$ with respect to $`\mathcal{I}`$ is defined as:
``` math
\begin{align*}
\ensuremath{R_{\mathcal{I}}}(\pi) = \mathbb{E}_{\mathcal{I} \sim f_{\mathcal{I}}} 
\left[ 
\llbracket
\pi \in \ensuremath{\textsc{Plans}}(\Pi[\mathcal{I}])
\rrbracket
\right],
\end{align*}
```
where $`\llbracket P \rrbracket`$ is the Iverson bracket which returns 1 if $`P`$ is true and 0 otherwise.*

</div>

The nature of the probability distribution $`f_{\mathcal{I}}`$ will depend on the specific application. For instance, it can be unknown if historical data is available, as in the case of studying the robustness of a plan for UTC, or it may be known if we can accurately model the underlying processes leading to the uncertainty.

To compute an approximate value of $`\ensuremath{R_{\mathcal{I}}}`$, we compute a confidence interval using Bayesian estimation. Since the random variable $`\llbracket
\pi \in \ensuremath{\textsc{Plans}}(\Pi[\mathcal{I}])
\rrbracket`$ takes binary outcomes, it follows a Bernoulli distribution with probability of success $`\ensuremath{R_{\mathcal{I}}}`$. Since we estimate the robustness using a Bayesian method we must specify a prior, i.e. our state of belief regarding robustness values before observing the results. Here, using a Uniform prior on the robustness is a natural choice since no robustness value is *a priori* more probable. This leads to the *a posteriori* robustness (the distribution of possible robustness values given the observations) being distributed as a Beta distribution. Using this approach, we can derive confidence bounds for $`\ensuremath{R_{\mathcal{I}}}`$ based on the observed number of successes $`S`$ across $`N`$ trials.

The confidence interval $`[\underline{\ensuremath{R_{\mathcal{I}}}}, \overline{\ensuremath{R_{\mathcal{I}}}}]`$ for $`\ensuremath{R_{\mathcal{I}}}`$ is given by:
``` math
\begin{align}
\resizebox{\columnwidth}{!}{%
$
[\underline{\ensuremath{R_{\mathcal{I}}}}, \overline{\ensuremath{R_{\mathcal{I}}}}] =
\begin{cases}
[0, b_{1-\alpha, S+1, N-S+1}] & \text{if } S=0, \\
[b_{\alpha, S+1, N-S+1}, 1] & \text{if } S=N, \\
[b_{\frac{\alpha}{2}, S+1, N-S+1}, b_{1-\frac{\alpha}{2}, S+1, N-S+1}] & \text{otherwise},
\end{cases}
$
}
\label{def:estimateBeta}
\end{align}
```
where $`b_{ q, S + 1, N - S + 1 }`$ is the $`q`$-quantile of the Beta distribution with shape parameters $`S + 1`$ (number of success plus 1) and $`N - S  + 1`$ (number of failure plus one), and $`1-\alpha`$ is the desired confidence level.

In the following example, we apply this definition to the Non-Linear-Car domain.

<div class="example">

**Example 1**. *In the description for the Non-Linear-Car domain, variables $`c_\textit{drag}`$ and $`i_a`$ are invariant, i.e., they are used to model some domain parameters. Suppose that the estimated values for these parameters are as $`I = \ensuremath{\{x:0, v:0, a:0, \ensuremath{c_\textit{drag}}: 0.1, i_a = 1\}}`$ and the goal is defined as $`G = \ensuremath{\{
\ensuremath{\langle x \geq 99 \rangle}, \ensuremath{\langle x \leq 101 \rangle}, \ensuremath{\langle v \leq 0.1 \rangle}
\}}`$. Now consider a pair of valid plans for this planning task having initial state $`I`$, i.e., $`\pi_t^\mathsf{s} = \ensuremath{\langle \pi^\mathsf{s}, 25 \rangle}`$ and $`\pi_t^\mathsf{f} = \ensuremath{\langle \pi^\mathsf{f}, 17 \rangle}`$ where $`\mathsf{s}`$ and $`\mathsf{f}`$ stands for slow and fast, respectively. Particularly, the plans encompass the following actions:
``` math
\begin{align*}
\pi^\mathsf{s} & = \ensuremath{\langle 
\ensuremath{\langle \ensuremath{\textit{a}}, 0 \rangle},
\ensuremath{\langle \ensuremath{\textit{d}}, 5 \rangle},
\ensuremath{\langle \ensuremath{\textit{d}}, 20 \rangle},
\ensuremath{\langle \ensuremath{\textit{a}}, 25 \rangle}
 \rangle}\\
\pi_t^\mathsf{f} &= \langle
    \ensuremath{\langle \ensuremath{\textit{a}}, 0 \rangle},
    \ensuremath{\langle \ensuremath{\textit{a}}, 1 \rangle},
    \ensuremath{\langle \ensuremath{\textit{a}}, 2 \rangle},
    \ensuremath{\langle \ensuremath{\textit{d}}, 4 \rangle},
    \ensuremath{\langle \ensuremath{\textit{d}}, 6 \rangle},
    \ensuremath{\langle \ensuremath{\textit{d}}, 8 \rangle},
    \ensuremath{\langle \ensuremath{\textit{d}}, 9 \rangle},
    \ensuremath{\langle \ensuremath{\textit{d}}, 17 \rangle}
\rangle
\end{align*}
```
where, for the sake of brevity, we abbreviated the actions *accelerate* and *decelerate* as $`\textit{a}`$ and $`\textit{d}`$, respectively.*

*$`\pi_t^\mathsf{s}`$, is a slower plan with a longer makespan, as it involves fewer actions. Conversely, $`\pi_t^\mathsf{f}`$ achieves a shorter makespan due to executing more actions, allowing the system to reach its goal faster.*

*Suppose that $`\ensuremath{c_\textit{drag}}`$ and $`i_a`$ are subject to uncertainty, and we aim to evaluate the robustness of the considered plans under different error rates, so $`\ensuremath{\tilde{X}}= \ensuremath{\{\ensuremath{c_\textit{drag}}, i_a\}}`$. For this domain, we assume that the assignments of the variables $`\ensuremath{\tilde{X}}`$ in the initial state are distributed according to uniform distributions centred around the original values of these variables in the state. The boundaries of these distributions are determined by an error factor $`\epsilon \in \{0.01, 0.05, 0.1\}`$. $`\mathcal{U}^\epsilon`$ is used as a shorthand for $`\mathcal{U}(-\epsilon, \epsilon)`$ the uniform distribution in $`[ -\epsilon, \epsilon]`$, where $`x \in \ensuremath{\tilde{X}}`$ is perturbed within $`I[x](1 \pm \epsilon)`$. Applying the approximation of the robustness of a plan, using a sample population of size 1000 and a significance level of $`\alpha = 0.05`$, we obtain the robustness estimates for different error rates shown in Table <a href="#tab:plan-robustness" data-reference-type="ref" data-reference="tab:plan-robustness">1</a>.*

| *$`\epsilon`$* | *$`\pi_t^\mathsf{s}`$* | *$`\pi_t^\mathsf{f}`$* |     |     |
|:--------------:|:----------------------:|:----------------------:|:---:|:---:|
|     *0.01*     |   *$`[0.99, 1.00]`$*   |   *$`[0.54, 0.60]`$*   |     |     |
|     *0.05*     |   *$`[0.18, 0.22]`$*   |   *$`[0.09, 0.12]`$*   |     |     |
|     *0.1*      |   *$`[0.08, 0.12]`$*   |   *$`[0.04, 0.07]`$*   |     |     |

*Plan robustness for different $`\epsilon`$ values.* {#tab:plan-robustness}

*The results indicate that the slow plan is generally more robust than the fast plan, regardless of the magnitude of the error considered. Figure <a href="#fig:validInvalid" data-reference-type="ref" data-reference="fig:validInvalid">1</a> provides a graphical representation of the robustness calculation, where the outcome of $`\llbracket \pi_t \in \ensuremath{\textsc{Plans}}(\Pi[\mathcal{I}]) \rrbracket`$ is displayed for each perturbation.*

<figure id="fig:validInvalid">

<figcaption><em> Outcome of <span class="math inline">$\llbracket \pi \in \ensuremath{\textsc{Plans}}(\Pi[\mathcal{I}]) \rrbracket$</span> for plan <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msubsup><mi>π</mi><mi>t</mi><mi mathvariant="sans-serif">𝗌</mi></msubsup><annotation encoding="application/x-tex">\pi_t^\mathsf{s}</annotation></semantics></math> (upper) and <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msubsup><mi>π</mi><mi>t</mi><mi mathvariant="sans-serif">𝖿</mi></msubsup><annotation encoding="application/x-tex">\pi_t^\mathsf{f}</annotation></semantics></math> (lower), with <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="script">ℐ</mi><mo>∼</mo><mi>I</mi><mo>+</mo><msup><mi mathvariant="script">𝒰</mi><mi>ϵ</mi></msup></mrow><annotation encoding="application/x-tex">\mathcal{I} \sim I + \mathcal{U}^\epsilon</annotation></semantics></math> and <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>ϵ</mi><mo>∈</mo><mrow><mo stretchy="false" form="prefix">{</mo><mn>0.01</mn><mo>,</mo><mn>0.05</mn><mo>,</mo><mn>0.1</mn><mo stretchy="false" form="postfix">}</mo></mrow></mrow><annotation encoding="application/x-tex">\epsilon \in \ensuremath{\{0.01, 0.05, 0.1\}}</annotation></semantics></math>. An orange dot corresponds to an initial state realisation that ensures the plan’s validity, while a blue dot corresponds to a realisation that guarantees executability but not validity. </em></figcaption>
</figure>

</div>

In many application domains, goals should be treated as indications of expected outcomes rather than strict requirements. Achieving the exact goal is often unnecessary; it suffices for plans to reach an acceptable region around the goal. This perspective is particularly relevant in areas such as urban traffic control or underwater exploration, where uncertainty makes the robustness definition provided, which assesses the ability to exactly achieve the original goal, too strict.

To address this, we extend the notion of plan robustness to measure the plan’s ability to reach a neighbourhood of states that satisfy the goal, controlled by an acceptance tolerance. Particularly, we define $`B`$-robustness as a measure of a plan’s ability to achieve the goal within a tolerance factor $`B`$. When $`B = 0`$, the extended definition collapses to Definition <a href="#def:robustness" data-reference-type="ref" data-reference="def:robustness">5</a>, meaning we accept a plan only if it strictly achieves the goal.

To characterise $`B`$-robustness, we need a notion a distance between a state achieved by executing a plan starting from a realisation of the initial state random variable and the set of states captured by the goal state description.

#### Distance

Let $`\Pi`$ be a planning task with a goal description $`G`$, and let $`\pi`$ be an executable plan for $`\Pi`$.

Consider a realisation $`I`$ of the initial state random variable $`\mathcal{I}`$, which induces a final state $`s_{\mathrm{final}}`$ when the plan $`\pi`$ is executed starting from $`I`$. This final state is denoted by $`s_{\mathrm{final}} = \gamma(I, \pi)`$, where $`\gamma`$ represents the state transition function that transforms $`I`$ according to the plan $`\pi`$ and the semantics of the given planning problem. The notion of distance will be specific to each planning task, however to be sensible it must satisfy the following properties:

- $`\forall A, d_G(A) \geq 0`$

- $`d_G(A) = 0 \iff G \subset A`$

Meaning that the distance to the goal $`G`$ of a state $`A`$, $`d_G(A)`$ should always be positive and zero if and only if $`A`$ satisfies the goal.

<div class="defi">

**Definition 6** ($`B`$-Robustness). *Given a tolerance factor $`B`$, the $`B`$-robustness of a plan $`\pi`$ $`\ensuremath{R_{\mathcal{I}}}(\pi, B)`$, is defined as follows:
``` math
\begin{align*}
\ensuremath{R_{\mathcal{I}}}(\pi, B) =
\mathbb{E}_{\mathcal{I} \sim f_{\mathcal{I}}} 
\left[ \llbracket d_G(\gamma(\mathcal{I}, \pi)) \leq B \rrbracket
\right].
\end{align*}
```*

</div>

Again, in order to estimate the $`B`$-robustness of a plan, we can resort to Equation <a href="#def:estimateBeta" data-reference-type="ref" data-reference="def:estimateBeta">[def:estimateBeta]</a>.

Another way to quantify the robustness of a plan can be to find the minimum tolerance factor ensuring a given $`B`$-robustness. Let $`R^\star \in [0, 1]`$ denote the desired robustness. We define $`B_{\mathrm{min}}(\pi, R^\star)`$ as follows:

``` math
\begin{align*}
B_\mathrm{min}(\pi, R^\star) = \inf\limits_{\mathbb{R}_+} \ensuremath{\{B \mid {R}(\pi, B) \geq R^\star \}}
\end{align*}
```

where $`\inf_B A`$ is the infimum of $`A`$ where $`A \subset B`$, i.e. the biggest element of $`B`$ smaller than all the elements of $`A`$. Note that if $`A = \emptyset`$ and $`B = \mathbb{R}_+`$ then $`\inf_B A = +\infty`$.

The value $`B_\mathrm{min}`$ can be efficiently computed using a dichotomic search, provided that the domain-specific distance function $`d_G`$ satisfies the properties described earlier. If this holds, then we can iteratively narrow the search interval for $`B`$. Starting with an initial interval $`[B_{\mathrm{low}}, B_{\mathrm{high}}]`$, We compute the midpoint $`B_{\mathrm{mid}}`$, which splits the current interval in half. Next, we evaluate the robustness $`R(\pi, B_{\mathrm{mid}})`$. Depending on whether $`R(\pi, B_{\mathrm{mid}})`$ meets the target robustness $`R^\star`$, we update the interval by focusing on either the lower or the upper half. This process is repeated until the interval is sufficiently small, providing an approximation of $`B_\mathrm{min}`$. Note that, in the first iteration $`B_\mathrm{low} = 0`$, while $`B_\mathrm{high}`$ can be set based on prior knowledge of the relevant ranges within the domain of interest.

<div class="example">

**Example 2**. *To formalise the concept of distance in the Non-Lin-Car domain, we focus on the problem’s subgoals related to distance, specifically $`G' = \ensuremath{\{\ensuremath{\langle x \geq 99 \rangle}, \ensuremath{\langle x \leq 101 \rangle}\}}`$. Let $`I`$ be a realisation of the initial state random variable $`\mathcal{I}`$, and let $`s'`$ denote the state obtained by applying the given plan starting from $`I`$. The distance $`d_G(\gamma(I, \pi))`$ is defined as the Euclidean distance, calculated by summing terms for each numeric condition $`c = \ensuremath{\langle x \bowtie K \rangle} \in G'`$. For each condition, the term $`(s'[x] - K)^2`$ is included in the sum if $`s' \not\models c`$. If $`s' \models c`$, its contribution to the distance is zero. Figure <a href="#fig:Dexample" data-reference-type="ref" data-reference="fig:Dexample">2</a> shows the discrepancy in the position reached by the plan $`\pi_t^\mathsf{f}`$ for each realisation of $`\mathcal{I}`$.*

<figure id="fig:Dexample">
<embed src="figures/distance_gradient.png" style="width:100.0%" />
<figcaption><em> Outcome of <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>d</mi><mi>G</mi></msub><mo stretchy="false" form="prefix">(</mo><mi>γ</mi><mo stretchy="false" form="prefix">(</mo><mi mathvariant="script">ℐ</mi><mo>,</mo><mi>π</mi><mo stretchy="false" form="postfix">)</mo><mo stretchy="false" form="postfix">)</mo></mrow><annotation encoding="application/x-tex">d_G(\gamma(\mathcal{I}, \pi))</annotation></semantics></math> for Non-Linear-Car. Each point’s gradient colour represents the car’s deviation from the required distance after applying the plan, starting from a realisation of the initial state. </em></figcaption>
</figure>

</div>

# Experimental Evaluation

In this section, we present the application of the proposed framework to two case studies, i.e., UTC and Baxter. For each case study, we evaluate the following aspects across a set of plans: (i) their robustness with respect to variations in the initial state concerning the numeric component (ii) the minimum tolerance factor $`B_\mathrm{min}`$ required to achieve a desired robustness level $`R^\star = 0.9`$ considering two approaches: a conservative $`\underline{R}`$ (the confidence lower bound of $`R`$) and a most probable $`R`$ (the number of successes $`S`$ across $`N`$ trials), and (iii) the trade-off between $`B_\mathrm{min}`$ and $`R^\star \in [0.6, 0.95]`$. For both domains we set the significance level $`\alpha = 0.05`$, while the probability distribution about $`I`$ and the number of trials $`N`$ will depend on the case study. Furthermore, for points (ii) and (iii), we will define two domain-specific distances.

All plans are generated using ENHSP, an expressive numeric planner that also supports <span class="smallcaps">Pddl+</span>(Scala et al. 2020).

## UTC

We consider the <span class="smallcaps">Pddl+</span> formulation *Fixed Repetition* (<span class="smallcaps">FiRe)</span>, (Kouaiti et al. 2024), as it has proven to be the most effective among deployable UTC domains.

The uncertain variables for which we study the robustness of UTC plans are link occupancies and turn rates. Turn rates model the average flow of vehicles in junctions between ingoing and outgoing links, during given green times. Flows can be safely assumed invariant over the predefined time window of 15 minutes (<span class="nocase">Bhatnagar et al.</span> 2022). Therefore, given the set of link and movements $`\textsc{Links}`$ and $`\textsc{Movs}`$, we set
``` math
\ensuremath{\tilde{X}}= 
        \ensuremath{\{\textit{occ}_l \mid l \in \textsc{Links}\}} \cup
        \ensuremath{\{\textit{tr}_{l,l', s} \mid \ensuremath{\langle l, l', s \rangle} \in  \textsc{Movs} \}}\text{, }
```

where $`\textit{occ}_l`$ is the occupancy of the link $`l`$ and $`\textit{tr}_{l, l', s}`$ is the turnrate associated with the vehicle movement from link $`l`$ to $`l'`$ during a stage $`s`$ related to a cycle junction.

We analysed a statistical population of problems, from a major corridor in the UK county of Yorkshire, consisting of 90 instances derived from historical data corresponding to the morning peak hour on weekdays, at 8:00 AM. We considered week days between the 26th of January and the 15th of February, 2022, for which we have reliable sensor data. For the robustness calculations, we collected 10 plans generated across the first 10 days. Since <span class="smallcaps">FiRe</span> is a challenging problem for domain-independent planners, we used ENHSP configured with a greedy best-first search and either $`h^\textrm{max}`$ or $`h^\textrm{add}`$ heuristics (Scala et al. 2016).

Figure <a href="#fig:RconfidenceInterval" data-reference-type="ref" data-reference="fig:RconfidenceInterval">3</a> shows the robustness confidence intervals computed for the plans considered. It is interesting to note that, while the robustness confidence can vary quite significantly between plans for different days, the heuristic used for generating such plans do not usually have a major impact on the corresponding robustness.

To quantify the minimum tolerance factor that can guarantee us a robustness $`R^\star = 0.9`$, we need to define $`d_G(\gamma(I, \pi))`$. In the UTC formulation we are considering, we denote by <span class="smallcaps">Corridor</span> the subset of network links that lie on the main corridor of the network. Each of them is associated with a numeric variable $`\textit{count}_l`$, which tracks the number of vehicles that have traversed $`l`$ during the temporal progression of the plan. We also denote $`l_{\textit{last}}`$ as the final link of the corridor, corresponding to the corridor’s exit. The goal of a UTC planning task will therefore be expressed as follows:
``` math
\resizebox{0.48\textwidth}{!}{$
G = \ensuremath{\{\ensuremath{\langle 
\textit{count}_l \geq L_l
 \rangle}
\mid l \in \textsc{Corridor}
\}} \cup \ensuremath{\{
\ensuremath{\langle 
\textit{count}_{l_\textit{last}} \leq U
 \rangle}
\}}.
$}
```

In other words, we require that for each link in the main corridor, a minimum number of vehicles equal to $`L_l`$ must flow through, while on the final link, this number must not exceed $`U`$. Specifically, the latter condition aims to prevent the network from discharging too many vehicles at the exit, thus avoiding congestion in the adjacent region. Given such a goal, we redefine $`d_G`$ as follows:
``` math
\resizebox{0.48\textwidth}{!}{$
d_G(s) = 
%\frac{1}{|G|} \cdot
\sqrt{
    \sum\limits_{g \in G}
    \begin{cases}
    ({s[\textit{count}_l] - K})^2
    &\text{ if } s \not \models g = \ensuremath{\langle \textit{count}_l \bowtie K \rangle} \\
    0 &\text{ otherwise }
    %s' \models g
    %, \\
    %w_\geq \cdot 
    \end{cases}
}
$}
```
Essentially, $`d_G`$ for UTC, is a Euclidean distance that measures the deviation from the goal with respect to each subgoal $`g \in G`$ that is not satisfied by the final state $`s`$. This distance function satisfies the previously discussed properties. We can therefore calculate $`B_{\mathrm{min}}(\pi_{\textit{day}}, 0.9)`$ for each of the computed plans $`\pi_\textit{day}`$. The results of this evaluation are shown in Figure <a href="#fig:ResultsBminPLOT" data-reference-type="ref" data-reference="fig:ResultsBminPLOT">4</a>, where the distance has been normalised. These results indicate that the conservative approach requires a tolerance factor of approximately $`20\%`$, while the most probable case is usually around $`5\%`$.

Finally, Figure <a href="#fig:BoverRstar" data-reference-type="ref" data-reference="fig:BoverRstar">5</a> illustrates the trade-off between $`B_{\text{min}}`$ and the required robustness $`R^\star \in [0.6, 0.95]`$ for three plans computed for distinct days.

<figure id="fig:robusteness" data-latex-placement="t">
<figure id="fig:RconfidenceInterval">

<figcaption> <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false" form="prefix">[</mo><munder><mi>R</mi><mo accent="true">_</mo></munder><mo>,</mo><mover><mi>R</mi><mo accent="true">¯</mo></mover><mo stretchy="false" form="postfix">]</mo></mrow><annotation encoding="application/x-tex">[\underline{R},\overline{R}]</annotation></semantics></math> per day. </figcaption>
</figure>
<figure id="fig:ResultsBminPLOT">

<figcaption> <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>B</mi><mrow><mi mathvariant="normal">m</mi><mi mathvariant="normal">i</mi><mi mathvariant="normal">n</mi></mrow></msub><annotation encoding="application/x-tex">B_\mathrm{min}</annotation></semantics></math> per day. </figcaption>
</figure>
<figure id="fig:BoverRstar">

<figcaption> <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>B</mi><mrow><mi mathvariant="normal">m</mi><mi mathvariant="normal">i</mi><mi mathvariant="normal">n</mi></mrow></msub><annotation encoding="application/x-tex">B_\mathrm{min}</annotation></semantics></math> vs <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msup><mi>R</mi><mo>⋆</mo></msup><annotation encoding="application/x-tex">R^\star</annotation></semantics></math>. </figcaption>
</figure>
<figcaption>Results obtained on the UTC domain. (a) shows the robustness confidence intervals for the plans generated by the 2 considered heuristics, for different week days; (b) shows the <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>B</mi><mrow><mi mathvariant="normal">m</mi><mi mathvariant="normal">i</mi><mi mathvariant="normal">n</mi></mrow></msub><annotation encoding="application/x-tex">B_\mathrm{min}</annotation></semantics></math> value per each considered day, and (c) illustrates the trade-off between <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>B</mi><mtext mathvariant="normal">min</mtext></msub><annotation encoding="application/x-tex">B_{\text{min}}</annotation></semantics></math> and the required robustness <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mi>R</mi><mo>⋆</mo></msup><mo>∈</mo><mo stretchy="false" form="prefix">[</mo><mn>0.6</mn><mo>,</mo><mn>0.95</mn><mo stretchy="false" form="postfix">]</mo></mrow><annotation encoding="application/x-tex">R^\star \in [0.6, 0.95]</annotation></semantics></math> for three plans computed for distinct days. </figcaption>
</figure>

<figure id="fig:Baxter_robusteness" data-latex-placement="t">
<figure id="fig:Baxter_R">

<figcaption> <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false" form="prefix">[</mo><munder><mi>R</mi><mo accent="true">_</mo></munder><mo>,</mo><mover><mi>R</mi><mo accent="true">¯</mo></mover><mo stretchy="false" form="postfix">]</mo></mrow><annotation encoding="application/x-tex">[\underline{R},\overline{R}]</annotation></semantics></math> per plan. </figcaption>
</figure>
<figure id="fig:Baxter_mind">

<figcaption> <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>B</mi><mrow><mi mathvariant="normal">m</mi><mi mathvariant="normal">i</mi><mi mathvariant="normal">n</mi></mrow></msub><annotation encoding="application/x-tex">B_\mathrm{min}</annotation></semantics></math> per plan. </figcaption>
</figure>
<figure id="fig:Baxter_BvsRstar">

<figcaption> <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>B</mi><mrow><mi mathvariant="normal">m</mi><mi mathvariant="normal">i</mi><mi mathvariant="normal">n</mi></mrow></msub><annotation encoding="application/x-tex">B_\mathrm{min}</annotation></semantics></math> vs <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msup><mi>R</mi><mo>⋆</mo></msup><annotation encoding="application/x-tex">R^\star</annotation></semantics></math>. </figcaption>
</figure>
<figcaption>Results obtained on the Baxter domain. (a) shows the robustness confidence intervals for the 10 plans with regards to a generated population; (b) shows the <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>B</mi><mrow><mi mathvariant="normal">m</mi><mi mathvariant="normal">i</mi><mi mathvariant="normal">n</mi></mrow></msub><annotation encoding="application/x-tex">B_\mathrm{min}</annotation></semantics></math> value per each plan, and (c) illustrates the trade-off between <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>B</mi><mtext mathvariant="normal">min</mtext></msub><annotation encoding="application/x-tex">B_{\text{min}}</annotation></semantics></math> and the required robustness <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mi>R</mi><mo>⋆</mo></msup><mo>∈</mo><mo stretchy="false" form="prefix">[</mo><mn>0.6</mn><mo>,</mo><mn>0.95</mn><mo stretchy="false" form="postfix">]</mo></mrow><annotation encoding="application/x-tex">R^\star \in [0.6, 0.95]</annotation></semantics></math> for three plans computed for different variations of the initial object pose.</figcaption>
</figure>

## Baxter

For this experiment, we consider the formulation presented in (Bertolucci et al. 2020), and we only consider uncertainty over the initial object pose. The initial object pose is characterised by the orientation of each link, denoted by $`l`$, which is described by two angles: $`\theta_l^{xy}`$ for the horizontal plane and $`\theta_l^z`$ for the $`z`$-axis. With five links, this results in a total of ten angles, which completely define the object pose. Finally, we consider a goal characterised by five numeric conditions imposed on the orientation variables of links $`L3`$, $`L4`$, and $`L5`$. These conditions specify thresholds for the orientation angles of the involved links: for $`L3`$, $`\ensuremath{\langle  \theta_{L3}^{xy} > 40.1  \rangle}`$ and $`\ensuremath{\langle  \theta_{L3}^z > 107.2  \rangle}`$; for $`L5`$, $`\ensuremath{\langle  \theta_{L5}^{xy} > 92.3  \rangle}`$ and $`\ensuremath{\langle  \theta_{L5}^z > 249.7  \rangle}`$; and finally, for $`L4`$, $`\ensuremath{\langle \theta_{L4}^{xy} < 157.4 \rangle}`$.

Since this planning task is not linked to a real world setup where historical data could be collected or object pose distribution could be inferred, we chose a distribution that tries to emulate a noisy pose estimation for the object. More precisely, we generate a population of 1000 problems by adding an error to each of the ten angles of the same initial object pose. For the angle $`\theta`$ in a given initial state, we assume a random variable $`\theta_\epsilon`$ that follows $`\theta_\epsilon \sim \mathcal{N}(0, \sigma^2)`$ with $`\sigma = \frac{\pi}{12}`$. We use the following function $`f(x) = x -2\pi\lfloor(\frac{x}{2\pi})\rfloor`$ to guarantee that $`\theta + \theta_\epsilon`$ lies within the interval $`[0, 2\pi]`$. Note that the chosen distribution does not represent any physical system.

In this domain, to calculate the distance $`d_G`$ we need to take into account the angles in the final state that did not reach the goal and quantify their distance to the respective angle in the goal. We define the distance as:

``` math
\begin{align}
  d_G(s) = \sum\limits_{g = \ensuremath{\langle \theta \bowtie \beta \rangle}\in G | s \nvDash g} \arccos(
  cos(s[\theta] - \beta))
  %\cos(s[\theta]-g[\theta])
  %)
\end{align}
```

More intuitively, $`d_G`$ is the cumulated angle the links need to turn in any direction to satisfy the goal.

Figure <a href="#fig:Baxter_R" data-reference-type="ref" data-reference="fig:Baxter_R">7</a> presents the confidence intervals of $`R`$ for 10 plans for the generated population of $`1,000`$ problems. The plans were computed for 10 random problems representing different variations of the studied initial object pose. Figure <a href="#fig:Baxter_mind" data-reference-type="ref" data-reference="fig:Baxter_mind">8</a> shows the computation for each plan of $`B_{\mathrm{min}}(\pi_{i})`$ for a target $`R`$ value of 0.9. In this domain, differently from UTC, there no significant difference between the conservative and the most probable case, also given the randomised distribution that has been used. However, in general, plans tend to be robust. Finally, Figure <a href="#fig:Baxter_BvsRstar" data-reference-type="ref" data-reference="fig:Baxter_BvsRstar">9</a> presents the trade-off between $`B_{\text{min}}`$ and the desired robustness for $`R^\star \in [0.6, 0.95]`$ for three plans computed from distinct variations of the initial object pose.

# Conclusion

In this paper, we introduced the concept of execution-invariant problems, formalising tasks where plans maintain executability under uncertainty and noise. We proposed a novel statistical framework to evaluate the robustness of such plans, also in cases where it is not crucial to exactly achieve the stated goal, leveraging statistical information about perturbations to provide an informative evaluation of their resilience. Our experimental results on realistic benchmarks demonstrate the effectiveness of our framework in quantifying robustness.

We see several avenues for future work. First, we plan to investigate approaches to automatically derive meaningful bounds for numeric variables in domain models. Second, we plan to explore techniques for repairing executable plans that do not satisfy the required $`B`$ robustness. Finally, we plan to use the notion of robustness to guide the generation of more resilient plans.

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-pddplus_personalized_medication" class="csl-entry">

Alaboud, Fares K., and Andrew Coles. 2019. “<span class="nocase">Personalized Medication and Activity Planning in PDDL+</span>.” *Proc. Of ICAPS*, 492–500.

</div>

<div id="ref-9288333" class="csl-entry">

Bertolucci, Riccardo, Alessio Capitanelli, Marco Maratea, Fulvio Mastrogiovanni, and Mauro Vallati. 2020. “Collaborative Robotic Manipulation: A Use Case of Articulated Objects in Three-Dimensions with Gravity.” *2020 IEEE 32nd International Conference on Tools with Artificial Intelligence (ICTAI)*, 1167–74.

</div>

<div id="ref-bhatnagar2022fly" class="csl-entry">

<span class="nocase">Bhatnagar, Saumya, Sumit Mund, Enrico Scala, et al.</span> 2022. “<span class="nocase">On-the-Fly Knowledge Acquisition for Automated Planning Applications: Challenges and Lessons Learnt</span>.” *ICAART (2)*, 387–97.

</div>

<div id="ref-cashmore2021efficient" class="csl-entry">

Cashmore, Michael, Alessandro Cimatti, Daniele Magazzeni, Andrea Micheli, and Parisa Zehtabi. 2021. “Efficient Anytime Computation and Execution of Decoupled Robustness Envelopes for Temporal Plans.” *TIME 2021-International Symposium on Temporal Representation and Reasoning*.

</div>

<div id="ref-chrpa2024verifying" class="csl-entry">

Chrpa, Lukas, and Erez Karpas. 2024. “On Verifying and Generating Robust Plans for Planning Tasks with Exogenous Events.” *Proceedings of the International Conference on Principles of Knowledge Representation and Reasoning* 21: 273–83.

</div>

<div id="ref-chrpa2017mixed" class="csl-entry">

Chrpa, Lukáš, José Pinto, Tiago Sá Marques, Manuel A Ribeiro, and João Sousa. 2017. “Mixed-Initiative Planning, Replanning and Execution: From Concept to Field Testing Using AUV Fleets.” *2017 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)*, 6825–30.

</div>

<div id="ref-fox2006plan" class="csl-entry">

<span class="nocase">Fox, Maria, Alfonso Gerevini, Derek Long, Ivan Serina, et al.</span> 2006. “Plan Stability: Replanning versus Plan Repair.” *ICAPS* 6: 212–21.

</div>

<div id="ref-robustnessTUBE" class="csl-entry">

Fox, Maria, Richard Howey, and Derek Long. 2006. “Exploration of the Robustness of Plans.” *AAAI*, 834–39.

</div>

<div id="ref-fox2003pddl2" class="csl-entry">

Fox, Maria, and Derek Long. 2003. “<span class="nocase">PDDL2.1: An extension to PDDL for expressing temporal planning domains</span>.” *Journal of Artificial Intelligence Research* 20: 61–124.

</div>

<div id="ref-fox2012plan" class="csl-entry">

Fox, Maria, Derek Long, and Daniele Magazzeni. 2012. “Plan-Based Policies for Efficient Multiple Battery Load Management.” *J. Artif. Intell. Res.* 44: 335–82.

</div>

<div id="ref-fritz2009computing" class="csl-entry">

Fritz, Christian, and Sheila McIlraith. 2009. “Computing Robust Plans in Continuous Domains.” *Proceedings of the International Conference on Automated Planning and Scheduling* 19: 346–49.

</div>

<div id="ref-DBLP:conf/ijcai/GiganteS23" class="csl-entry">

Gigante, Nicola, and Enrico Scala. 2023. “On the Compilability of Bounded Numeric Planning.” *IJCAI*, 5341–49.

</div>

<div id="ref-DBLP:conf/aips/Helmert02" class="csl-entry">

Helmert, Malte. 2002. “Decidability and Undecidability Results for Planning with Numerical State Variables.” *AIPS*, 44–53.

</div>

<div id="ref-khan2023automated" class="csl-entry">

Khan, Saad, Simon Parkinson, Monika Roopak, Rachel Armitage, and Andrew Barlow. 2023. “Automated Planning to Prioritise Digital Forensics Investigation Cases Containing Indecent Images of Children.” *Proceedings of the International Conference on Automated Planning and Scheduling* 33: 500–508.

</div>

<div id="ref-UAV" class="csl-entry">

Kiam, Jane Jean, Enrico Scala, Miquel Ramı́rez Jávega, and Axel Schulte. 2020. “An AI-Based Planning Framework for HAPS in a Time-Varying Environment.” *ICAPS*, 412–20.

</div>

<div id="ref-DBLP:conf/icaps/KouaitiPSMV24" class="csl-entry">

Kouaiti, Anas El, Francesco Percassi, Alessandro Saetti, Thomas Leo McCluskey, and Mauro Vallati. 2024. “PDDL+ Models for Deployable yet Effective Traffic Signal Optimisation.” *ICAPS*, 168–77.

</div>

<div id="ref-DBLP:conf/ecai/0002SB23" class="csl-entry">

Kuroiwa, Ryo, Alexander Shleyfman, and J. Christopher Beck. 2023. “Extracting and Exploiting Bounds of Numeric Variables for Optimal Linear Numeric Planning.” *ECAI*, Frontiers in artificial intelligence and applications, vol. 372: 1332–39.

</div>

<div id="ref-pddlplus_translations" class="csl-entry">

Percassi, Francesco, Enrico Scala, and Mauro Vallati. 2023. “A Practical Approach to Discretised PDDL+ Problems by Translation to Numeric Planning.” *J. Artif. Intell. Res.* 76: 115–62.

</div>

<div id="ref-itsc2024whatif" class="csl-entry">

Percassi, Francesco, and Mauro Vallati. 2024. “Leveraging AI Planning in a What-If Analysis Framework for Assessing Traffic Signal Strategies.” *27th IEEE International Conference on Intelligent Transportation Systems*.

</div>

<div id="ref-scala2020subgoaling" class="csl-entry">

Scala, Enrico, Patrik Haslum, Sylvie Thiébaux, and Miquel Ramirez. 2020. “<span class="nocase">Subgoaling Techniques for Satisficing and Optimal Numeric Planning</span>.” *Journal of Artificial Intelligence Research* 68: 691–752.

</div>

<div id="ref-DBLP:conf/ecai/ScalaHTR16" class="csl-entry">

Scala, Enrico, Patrik Haslum, Sylvie Thiébaux, and Miquel Ramı́rez. 2016. “Interval-Based Relaxation for General Numeric Planning.” *Proc. Of ECAI*, 655–63.

</div>

<div id="ref-DBLP:conf/aaai/VallatiMSCM16" class="csl-entry">

Vallati, Mauro, Daniele Magazzeni, Bart De Schutter, Lukás Chrpa, and Thomas Leo McCluskey. 2016. “<span class="nocase">Efficient Macroscopic Urban Traffic Models for Reducing Congestion: A PDDL+ Planning Approach</span>.” *Proc. Of AAAI 2016*, 3188–94.

</div>

</div>
