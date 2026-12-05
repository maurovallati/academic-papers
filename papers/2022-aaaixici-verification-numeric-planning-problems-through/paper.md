---
title: "Verification of Numeric Planning Problems Through Domain Dynamic Consistency"
authors: ["Enrico Scala", "Thomas L. McCluskey", "Mauro Vallati"]
venue: "AIxIA 2022 - Advances in Artificial Intelligence - XXIst International Conference of the Italian Association for Artificial Intelligence, AIxIA 2022, Udine, Italy, November 28 - December 2, 2022, Proceedings"
year: 2022
type: "conference"
doi: "10.1007/978-3-031-27181-6\\_12"
url: "https://doi.org/10.1007/978-3-031-27181-6\\_12"
volume: "13796"
pages: "171-183"
publisher: "Springer"
keywords: ["Automated Planning", "Numeric Planning", "Verification"]
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:conf/aiia/ScalaMV22"
abstract: "Verification of the development of complex problem models is an open problem in real-world applications of automated planning. To facilitate the verification task, this paper introduces the notion of Domain Dynamic Consistency for planning problems expressed in PDDL. This notion is aimed at signalling suspicious inputs arising at the intersection between the abstract description of the model and its concrete instantiation. Together with the notion we present an approximation based approach that is devoted to automatically solve the problem of deciding when a PDDL numeric planning problem is not Domain Dynamic Consistent. The paper terminates with an example of application of this notion and its related technique within a Urban Traffic Control scenario."
---

> **Author accepted manuscript.** Enrico Scala, Thomas L. McCluskey, Mauro Vallati. Verification of Numeric Planning Problems Through Domain Dynamic Consistency. AIxIA 2022 - Advances in Artificial Intelligence - XXIst International Conference of the Italian Association for Artificial Intelligence, AIxIA 2022, Udine, Italy, November 28 - December 2, 2022, Proceedings, 2022.
> Published version: https://doi.org/10.1007/978-3-031-27181-6\_12

# Verification of Numeric Planning Problems Through Domain Dynamic Consistency

Enrico Scala, Thomas L. McCluskey, Mauro Vallati

## Abstract

Verification of the development of complex problem models is an open problem in real-world applications of automated planning. To facilitate the verification task, this paper introduces the notion of Domain Dynamic Consistency for planning problems expressed in PDDL. This notion is aimed at signalling suspicious inputs arising at the intersection between the abstract description of the model and its concrete instantiation. Together with the notion we present an approximation based approach that is devoted to automatically solve the problem of deciding when a PDDL numeric planning problem is not Domain Dynamic Consistent. The paper terminates with an example of application of this notion and its related technique within a Urban Traffic Control scenario.

# Introduction

AI Planning is an important research area of Artificial Intelligence that deals with the problem of finding a sequence of actions whose application in an initial state of the environment leads to a desired goal state (Ghallab et al. 2016). Automated planning is exploited in many real-world applications as it is a common capability requirement for intelligent autonomous agents (McCluskey, Vaquero, et al. 2017). Example application domains include drilling (Fox et al. 2018), smart grid (Thiébaux et al. 2013), machine tool calibration (Parkinson et al. 2014), and mining (Lipovetzky et al. 2014).

Modelling AI planning problems is a challenging and error-prone tasks, as even small mistakes can compromise the validity of a representation. In real-world planning applications, where knowledge is acquired from different sources, the verification of the problem model is crucial. This may be caused both by some erroneous input done by the user, or by some automatic tool that does not work properly. For instance, one can simply forget to mention the initial value of a variable and this may indirectly cause some other variable to be not changeable anymore. Syntactic errors are easily recognised, whilst more profound interactions among the variables are difficult to intercept.

Verification of a problem model means demonstrating that it is a correct implementation of the abstract or conceptual model. One important aspect of this is checking that the implementation does not introduce errors or behaviours inconsistent with the conceptual model. To help address this problem, we propose the notion of Domain Dynamic Consistency (DDC) of a planning problem, and illustrate its use in problems expressed in the Planning Domain Definition Language (PDDL), the standard de-facto language used by the AI Planning community. Intuitively, we say that a planning problem is DDC if each variable that is present in the initial state is fluent in the same way in which it is fluent in the model of domain dynamics. Consider the problem involving a robot that can move in a metric uni-dimensional space. Assume that variable $`x`$ is used to model its position, and that the movement of such a robot is modelled through a single move-right PDDL action, whose precondition requires the fuel to be at least of one unit. Further assume that the effects simply state that the position of the robot is increased by 1 unit anytime the action is applied. Now consider a state where the position of the robot is such that $`x=1`$, and the fuel is equal to $`1`$. The initial state, and therefore the planning problem, is DDC in that the only fluent variable that we are modelling can indeed be increased by 1 unit. Let us consider another situation. This time, assume a state has variable $`x`$ set to $`1`$ (as before) but the fuel is instead equal to $`0`$. According to our definition, this state is not DDC in that the variable can never be increased. Although this does not represent an issue from a semantics perspective in that it is perfectly possible given the domain and the problem instance, this is somewhat a suspicious situation for an initial state; why would a state like this one make any sense at all if we cannot even model the movement of the robot? Why did we bother modelling its position and its modification, if this position cannot actually be changed? Though the illustration above is simple, in reality, when initial states are complex and/or auto-generated, this property helps to uncover errors in the verification and validation process.

Other works have looked into the problem of verification and validation of planning problems, e.g., (Bensalem et al. 2014; Fourati et al. 2016; Shrinah and Eder 2020; Raimondi et al. 2009). Yet, to the best of our knowledge, none has investigated the problem through the lens of planning *with* numeric information (Fox and Long 2003) and *without* the need to express some additional explicit knowledge (e.g., through Linear Temporal Logic (Pnueli 1979; De Giacomo and Vardi 2015)).

In this study we formally characterise the notion of DDC focusing on PDDL 2.1, the extension of PDDL that lets the user explicitly express numeric conditions and numeric changes. First, we discuss the general difficulty of the apparently simple problem of checking problems for DDC, observing that in general terms deciding when an initial state is DDC is as hard as solving a planning problem. To overcome this barrier we present an approximation schema and show how this can be used to verify whether a planning problem is not DDC. Finally, we show an example of the use of the DDC in strategy generation for Urban Traffic Control.

The remainder of this paper is organised as follows. Section <a href="#sec:formalisation" data-reference-type="ref" data-reference="sec:formalisation">2</a> provides the necessary background. Then, the Domain Dynamic Consistency notion is introduced, and Section <a href="#sec:approx" data-reference-type="ref" data-reference="sec:approx">4</a> presents an approach to test the DDC property. The usefulness of the notion is then assessed using a case study, that is presented in Section <a href="#sec:case" data-reference-type="ref" data-reference="sec:case">5</a>. Finally, conclusions are given.

# Background

This section provides the necessary background on numeric planning, the corresponding definition of a numeric planning problem, and on the additive interval-based relaxation.

## Numeric Planning

We consider planning problems (Ghallab et al. 2016) as those that can be expressed in PDDL2.1 level 2 (Fox and Long 2003). These problems are called numeric planning problems (Scala et al. 2020), but we will in the rest simply refer to planning problems. Without loss of generality, we restrict our attention to the case with untyped objects, and with only numeric fluents[^2] (see below). A full treatment of the syntax and semantics of the language is beyond the scope of this work; the full details can be found in (Fox and Long 2003). Next, we provide only those aspects necessary to understand our proposal.

A planning problem consists of two elements: a domain model and a problem model. Following the PDDL terminology, the domain model contains the definition of the predicates, the numeric fluents, and a set of actions. In particular, numeric fluents indicate properties of lists of objects; mathematically, they define mappings between lists of objects to numeric values. The domain model defines them in an abstract way: it specifies a name, a string label for each such mapping, and a list of variables. Variables specify the order and the number of objects to be mapped.

An action $`a`$ is defined by means of a name (which we will often omit in the interest of space), a list of variables (called the parameters of the actions), a precondition formula (i.e., $`\textit{pre}(a)`$) and a set of effects (i.e., $`\textit{eff}(a)`$). The precondition formula is a first-order logic proposition having equalities or inequalities involving numeric fluents as terms (e.g., `(> (battery ?r1) 4)` $`\wedge`$ `(> (battery ?r2) 5)`). Each formula can make use of the standard logical connectives from propositional logic, i.e., $`\wedge, \vee, \neg`$, together with arbitrary nesting of universal ($`\forall`$) and existential ($`\exists`$) quantifier over the objects of the problem. Effects are triplets of the form $`\langle\{inc,dec,ass\},x,\xi\rangle`$, where the first term is the modifier, and can either be an increase (i.e., $`inc`$), a decrease (i.e., $`dec`$) or an assignment (i.e., $`ass`$), the second term is a numeric fluent, and the third term is a numeric expression that together with the modifier determines the state of the numeric fluent if the action is applied.

Each numeric fluent in the action structure can have its parameters expressed as concrete objects (i.e., actual objects of the problem to be solved) or variables. When all parameters are concrete objects, a numeric fluent is said to be ground. Similarly, an action with all parameters and free variables substituted with concrete objects is said to be ground. This also requires to eliminate all quantifiers in the preconditions using standard quantifier elimination techniques. In this work we focus on actions whose effects can increase, decrease or assign the value to a numeric fluent by means of a constant (e.g., `(increase (battery ?r1) 5.4)`).

A domain model is a tuple $`\langle \ensuremath{\mathcal{X}}, A \rangle`$ where $`\ensuremath{\mathcal{X}}`$ is the numeric fluents set as above, and $`A`$ the set of actions. Let $`\ensuremath{\mathcal{O}}`$ be a set of objects and $`x`$ a numeric fluent from $`\ensuremath{\mathcal{X}}`$. The grounding of $`x`$ is the set of numeric fluents each having the same name of $`x`$ but the list of variables replaced with concrete objects from some subset of $`\ensuremath{\mathcal{O}}`$. The set of ground numeric fluents given $`\ensuremath{\mathcal{O}}`$ is denoted by $`\ensuremath{\mathcal{X}}[\ensuremath{\mathcal{O}}]`$. Finally, we use $`abs(x)`$ to denote the abstraction of an object $`x`$ into a variable, i.e., the ungrounded version of the numeric fluent.

A state $`s`$ gives a value to each numeric fluent in $`\ensuremath{\mathcal{X}}[\ensuremath{\mathcal{O}}]`$. The domain of each numeric fluent is the set of rational number plus the special term $`\bot`$; $`\bot`$ is used to state that a given numeric fluent is undefined. Let $`x \in \ensuremath{\mathcal{X}}`$ and $`s`$ be a state, we denote with $`[x]_s`$ the value of numeric fluent $`x`$ in state $`s`$. Then, we use $`succ(s)`$ for the set of states reachable by $`s`$ through actions from $`A`$. For more information on what a ground action is, and how actions can be grounded automatically, look at (Helmert 2009) and (Scala and Vallati 2020).

A ground action is applicable in state $`s`$ iff its precondition is satisfied in $`s`$. A precondition is satisfied iff, by assigning all numeric fluents their values as for state $`s`$, the evaluation of the formula returns true. The application of a ground action in a state $`s`$ generates a new state $`s' = s[a]`$ such that all numeric fluents conform with the effects of the action. For instance, if an action features a numeric effect $`\langle inc, x, 1\rangle`$ and the state is such that $`x = 1`$, then the successor state will be such that $`x = 2`$.

A problem model is given by a set of objects, a state, called the initial state, and a goal. The goal is structured as the precondition of an action, with the difference that any component which is not quantified only involves ground numeric fluents. A problem model is formally expressed as a tuple $`\langle \ensuremath{\mathcal{O}}, I, G \rangle`$. The combination of a domain and a problem instance is a planning problem $`\ensuremath{\mathcal{P}}= \langle D, P \rangle`$. A plan for a planning problem is a sequence of actions $`\tau`$ such that $`\tau`$ can be iteratively applied starting from the initial state $`I`$, and the last produced state is one where the goal $`G`$ is satisfied.

## Problem Relaxation and Heuristics

A popular technique to finding plans for planning problems is that of performing a search over the state space induced by the problem. In order to make such a search effective, planners usually employ heuristics devised directly from the description of the problem, and a very solid approach to make that happen is to extract such a heuristic from a proper relaxation of the problem itself (Bonet and Geffner 2001). State space planners use these two facilities during search by avoiding the exploration of dead-ends states, and by steering the search only towards the most promising paths. Heuristics that well approximate the cost to reach the goal can lead the search to only explore a linear number of states on the length of the optimal path.

The Additive Interval-Based Relaxation (AIBR) of a numeric planning problem is a relaxation specifically designed to support problems involving complex numeric expressions. As many other relaxations (e.g., (Bonet and Geffner 2001; Scala et al. 2020; Edelkamp and Kissmann 2008)), the AIBR serves two purposes in state-space planners: the former is to prune states and the latter is providing the basis for computing heuristic estimates ((Hoffmann 2003; Scala, Haslum, Thiébaux, and Ramı́rez 2016; Aldinger and Nebel 2017)). Pruning is given by the ability of the AIBR to correctly identify when a state does not allow the planner to reach the goal. Heuristic estimates can be computed by finding concrete relaxed plan, that is, plans that solve the problem at a relaxation level. As hinted at above, the additive interval-based relaxation belongs to the family of frameworks that tries to exploit as much as possible the structure of the problem expressed in some language, in our case PDDL. This means that the user can take advantage of induced heuristics without the need of providing them manually.

The relaxation at the basis of the AIBR grounds on a reinterpretation of the semantics of the numeric planning problem. Such a reinterpretation guarantees to over-approximate whether some goal or subgoal is reachable. Indeed AIBR is able to correctly identify unsolvable problems with an algorithm that is polynomial on the size of the problem. It does so with the following expedients. First, under AIBR, a planning state is not a single valuation for each numeric fluent. Rather, each numeric fluent $`x`$ is mapped into an interval $`(x^-,x^+)`$ defining the minimum (i.e., $`x^-`$) and the maximum (i.e., $`x^+`$) value for $`x`$; this way, a AIBR planning relaxed state approximates a concrete state with a number of intervals. Each such interval approximates all values that can ever be attained by a single numeric fluent. Second, the AIBR changes the way satisfiability of a formula is evaluated. Instead of operating using standard arithmetic operations, it uses interval analysis (Moore et al. 2009). That is, let $`s`$ be some state, an inequality in some formula is evaluated using interval enclosures of the possible evaluation of the numeric fluents it encompasses. Then a generic propositional formula is evaluated by combining the evaluated terms recursively navigating a tree-shaped formula up to the root. Finally, whenever an action is applied in the AIBR, the result is given by the convex union of the interval for each variable associated with the state in which the action is applied, and the interval associated to the state obtained by applying the effects of the action. This way, the successor state monotonically accepts the values of the state in which the action is applied, and the new values that can be obtained by the execution of the action. Because of this, all formulas that are satisfied before the execution of the action are also satisfied after its application. To make this process run for a finite number of times, the AIBR makes use of the notion of asymptotic supporters. Intuitively, each asymptotic supporter makes the effect of an action idempotent, therefore limiting the number of iterations needed to estimate the relaxed reachability of a condition.

The AIBR is not the only heuristic seen in the literature. For instance, (Scala et al. 2020) defines subgoaling-based relaxations that work with a different principle. Albeit such relaxations can provide more guidance, they are focused more on improving on the performances of state-space planners. The AIBR on the other hand aims at handling general numeric planning problems, which is what we target in this paper.

# Domain Dynamic Consistency

Modelling planning problems using abstract, parametrized actions (also known as lifted actions) is very convenient. Indeed, one may encode compactly several actual transitions by just declaring the types of the variables the actions depend on. However, the plans that are going to be executed are composed by ground actions only. That is, actions where all variables are substituted with concrete objects from some particular problem model. While the modelling of abstract actions make things much more elegant, it may introduce some false expectations too. We argue that when one model an action at an abstract level, it is very likely that if some set of objects compatible with that action have most but not all object relevant conditions in the action preconditions satisfiable, some modelling bug may have occurred at the level of the problem formulation. And this may be related to the fact that one condition that we were expecting to be satisfiable at some point, it is actually not satisfiable because it does not follow the dynamics that we were expecting at an abstract level.

To capture situations as this one, we formalise the notion of Dynamic Domain Consistency. Roughly speaking we say that a problem is dynamic domain consistent if and only if, whenever we have some object fluent that is expected to be dynamic at an abstract level, this object is dynamic at a ground level too. Though, we focus our attention on numeric fluents only, as we expect these can be the main source of domain inconsistencies.

In what follows we formalise the notion of Domain Dynamic Consistency (DDC). DDC is a property that is desired by some particular state. Such a notion makes sense when the state is evaluated in a planning problem context.

<div class="definition">

<span id="def:dcc" data-label="def:dcc"></span> Let $`\ensuremath{\mathcal{P}}= \langle D, P \rangle`$ be a planning problem such that $`D  = \langle \ensuremath{\mathcal{X}}, A \rangle`$ and $`P =  \langle \ensuremath{\mathcal{O}}, I, G \rangle`$. We say that $`\ensuremath{\mathcal{P}}`$ is Domain Dynamic Consistent (DDC) iff $`\forall x \in \ensuremath{\mathcal{X}}[\ensuremath{\mathcal{O}}]`$ it holds that\
\- if $`\exists \langle inc, y,k \rangle \in \textrm{eff}(a)`$ for some $`a \in A`$ with $`k > 0`$ s.t. $`y = x`$ or $`y = abs(x)`$ then $`\exists s' \in succ(I)`$ s.t. $`[x]_I < [x]_ {s'}`$\
\- if $`\exists \langle dec, y,k \rangle  \in \textrm{eff}(a)`$ for some $`a \in A`$ with $`k > 0`$ s.t. $`y = x`$ or $`y = abs(x)`$ then $`\exists s' \in succ(I)`$ s.t. $`[x]_I > [x]_ {s'}`$\
\- if $`\exists \langle ass, y,k \rangle  \in \textrm{eff}(a)`$ for some $`a \in A`$ with $`k \neq [x]_I`$ s.t. $`y = x`$ or $`y = abs(x)`$ then $`\exists s' \in succ(I)`$ s.t. $`[x]_ {s'} = k`$

</div>

Intuitively, the notion establishes that a planning problem is DDC if each numeric fluent mentioned in the initial state is dynamic, i.e. if actions in the domain model enable the numeric fluent to dynamically change, at an abstract level. We are interested in determining if that is the case. To understand whether this property is generally true for well formed and operational planning problems, we considered a range of well known numeric benchmark instances (Scala, Haslum, and Thiébaux 2016). The set includes the following domains: Counters, Plant-watering, Block-grouping, Sailing, and Farmland. We manually checked all the instances of the benchmarks, and observed that all of them are DDC. In all the considered instances, all the numeric fluents that can be modified via actions are indeed initially set to be modifiable. This empirical evidence gives a solid ground to support our intuition, and suggests that it can provide a meaningful way to verify initial states. Of course, the considered instances are very easy to be checked, given their simple structure. Yet, and that is also where the DDC notion can be helpful, real-world planning applications can lead to problem models that are complex and large. An example will be given in Section <a href="#sec:case" data-reference-type="ref" data-reference="sec:case">5</a>. It can be proven that, in general, checking the DDC is indeed much more involved.

<div class="proposition">

<span id="prop:dccund" data-label="prop:dccund"></span> Deciding whether a planning problem is DDC is undecidable

</div>

<div class="proof">

*Sketch.* Observe that deciding whether a planning problem is DDC is as hard as finding a solution plan for it. Indeed, we can emulate a planning problem by encoding the goal into the precondition of a dummy action having a single numeric effect. Then we make sure that this action is necessary to solve the problem. To do so we introduce a fresh numeric fluent initially set to a random number, say 0, and model a numeric effect for this action to set the fresh numeric variable to 1. Checking whether this problem is DDC necessitates making sure that the precondition of this action is achievable. Therefore, this is possible iff the original problem admits a solution. As numeric planning is undecidable (Helmert 2002), so is the problem of verifying whether a planning problem is DDC. ◻

</div>

# Approximating Domain Dynamic Consistency

To overcome the complexity of determining if a planning problem $`\ensuremath{\mathcal{P}}`$ is DDC, we approximate the DDC checking through the additive interval-based relaxation (Scala, Haslum, Thiébaux, and Ramı́rez 2016; Aldinger et al. 2015).

We make use of the AIBR for a different purpose than that employed in state-space planners (e.g., (Scala, Haslum, Thiébaux, and Ramı́rez 2016; Hoffmann 2003)). Our objective is not to provide a heuristic estimate or doing pruning. Instead, we aim at evaluating the DDC of a problem. As a very first step, we run the AIBR up to fix point – note that such a fix point does exist and can be computed efficiently because of the use of asymptotic supporters. This gives us an interval for each associated variable. Then we use such intervals to predict whether the conditions of Definition <a href="#def:dcc" data-reference-type="ref" data-reference="def:dcc">[def:dcc]</a> are satisfied. More precisely, for each variable for which we know that there exists an action that can change its value abstractly, we see whether this may happen also at the ground level. We do so for each of the conditions that we want to evaluate.

Algorithm <a href="#alg:asymptoticgraphplan" data-reference-type="ref" data-reference="alg:asymptoticgraphplan">[alg:asymptoticgraphplan]</a> reports the AIBR reachability algorithm (Scala, Haslum, Thiébaux, and Ramı́rez 2016), slightly modified to return the last relaxed state obtained after fix-point computation. Algorithm <a href="#alg:rechable_value" data-reference-type="ref" data-reference="alg:rechable_value">[alg:rechable_value]</a> describes how to use Algorithm <a href="#alg:asymptoticgraphplan" data-reference-type="ref" data-reference="alg:asymptoticgraphplan">[alg:asymptoticgraphplan]</a> to approximate the DDC of a problem w.r.t. a domain. For any fluent $`x`$, $`[x]_{s^+}`$ is used to denote the interval of values for $`x`$ in $`s^+`$. $`lo([x]_{s^+})`$ and $`up([x]_{s^+})`$ denote the minimum and maximum value, respectively.

<div class="algorithm">

$`\Omega =`$ supporters of $`A`$.

$`s^+ = s_0^+`$.

$`S`$ = $`\{a \in \Omega : s^+ \models \textit{pre}(a)\}`$\

</div>

<div class="algorithm">

$`{\ensuremath{\mathcal{P}}}_g`$ = grounding($`\ensuremath{\mathcal{P}}`$)\
$`s^+ = AIBR({\ensuremath{\mathcal{P}}}^{++}_g)`$\

</div>

Algorithm <a href="#alg:rechable_value" data-reference-type="ref" data-reference="alg:rechable_value">[alg:rechable_value]</a> works as follows. First, it grounds the planning problem, obtaining $`\ensuremath{\mathcal{P}}_g`$; AIBR indeed is defined for fully grounded problems only. Then it calls the AIBR specified by Algorithm <a href="#alg:asymptoticgraphplan" data-reference-type="ref" data-reference="alg:asymptoticgraphplan">[alg:asymptoticgraphplan]</a>. This algorithm returns the fix point AIBR planning state. Then, we iterate over all the variables that are expressed in the initial state of $`P`$. This set is denoted by $`\ensuremath{\mathcal{X}}_P`$. For each action that abstractly modifies the variable under iteration, we distinguish the three possible effects of an action on the variable: an increase, a decrease and an assignment. If the action abstractly increases (decreases) the value of a numeric fluent $`x`$, then we check whether the interval for $`x`$ at the fix point $`s^+`$ has increased (decreased) the variable. This is done by inspecting the lower and the upper bound of the interval (function *lo* and *up* in the code), and determining whether the fix-point value admits an increase, a decrease, or the foreseen assignment; for the assignment it suffices to check whether the interval at fix point does not include the value $`k`$. For instance, if we have a variable $`x`$ with an initial value of $`0`$, an effect $`\langle inx, x', 5 \rangle`$ where $`x'`$ is the abstracted version of $`x`$, a fixpoint $`[x]_{s^+}=[-\inf,0]`$ will imply that $`x`$ is never going to be increased, even if it was supposed to do so at an abstract level. If at least one of these cases is not satisfied, the algorithm returns that the problem is not DDC. Otherwise it carries on and explores the next variable from $`X_p`$.

Algorithm <a href="#alg:rechable_value" data-reference-type="ref" data-reference="alg:rechable_value">[alg:rechable_value]</a> correctly identifies whether a problem is not DDC and can thus be used to signal suspicious situations.

<div class="proposition">

If Algorithm <a href="#alg:rechable_value" data-reference-type="ref" data-reference="alg:rechable_value">[alg:rechable_value]</a> returns False for a problem $`\ensuremath{\mathcal{P}}`$, then $`\mathcal{P}`$ is not DDC.

</div>

<div class="proof">

*Sketch.* Observe that the algorithm terminates with True only for those cases where the relaxation proves that one variable violates Definition <a href="#def:dcc" data-reference-type="ref" data-reference="def:dcc">[def:dcc]</a>. AIBR overestimates all values that can ever be obtained. If some value is not reached under AIBR, it is not reachable in real semantics either. ◻

</div>

# The Case of Urban Traffic Control

Urban traffic control (UTC) aims at optimising traffic flows in urban areas by reducing travel time delays and avoiding congestion of road links. One possibility, which is usually considered by traffic authorities, is configuring traffic lights on the intersections (McCluskey, Vallati, et al. 2017; Vallati et al. 2016). A *traffic signal configuration* of an intersection is defined by a sequence of green light phases, each with its specified duration, that, in consequence, affects the traffic movement through the intersection. Traffic movements are described in terms of Passenger Car Units (PCUs) that on average can move from incoming to outgoing links of the intersection. Traffic signal configurations operate in cycles, i.e. the sequences of green phases they define are being repeated (until the configuration changes). When specifying a configuration, we need to keep in mind any rules governing minimum and maximum green phase length. In addition, we also need to respect the constraints on minimum and maximum duration of entire cycles as well. Intergreens typically have specified durations which we are not allowed to change.

This section shows an UTC instance where the notion of DDC can be used to capture when the PDDL encoding of the UTC is faulty because of some erroneous input in defining the problem.

A UTC problem includes the definition of two actions modelling extension and reduction of the length of the default green time for a *stage* $`s`$ in a *junction* $`j`$. The PDDL abstract model for such two actions is reported in Fig. <a href="#fig:action" data-reference-type="ref" data-reference="fig:action">1</a>.

<figure id="fig:action" data-latex-placement="h!">
<pre><code>        (:action extendStage
            :parameters (?p1 - stage ?i - junction)
            :precondition (and (controllable ?i)
                (contains ?i ?p1)
                (active ?p1)
                (&lt; (defaultgreentime ?p1)
                (maxgreentime ?p1))
                (&lt; (cycletime ?i) (maxcycletime ?i)))
            :effect (and
                (increase (defaultgreentime ?p1) (granularity))
                (increase (cycletime ?i) (granularity))))
        (:action reduceStage
            :parameters (?p1 - stage ?i - junction)
            :precondition (and (controllable ?i) 
                (contains ?i ?p1)
                (active ?p1)
                (&gt; (defaultgreentime ?p1) (mingreentime ?p1))
                (&gt; (cycletime ?i) (mincycletime ?i)))
            :effect (and
                (decrease (defaultgreentime ?p1) (granularity))
                (decrease (cycletime ?i) (granularity))))</code></pre>
<figcaption>Snippet of PDDL UTC model. All blocks find a direct correspondence to the more mathematical formalisation provided in Section <a href="#sec:formalisation" data-reference-type="ref" data-reference="sec:formalisation">2</a>.</figcaption>
</figure>

To change the default green time for a phase, several conditions have to be satisfied; focusing on numeric conditions, time needs to be less than the maximum green time or higher than the minimum green time. It is important, therefore, that both the minimum green time and the maximum green time are properly set in order to give room to the planner to modify the value of the default green time if necessary.

<figure id="fig:problem" data-latex-placement="h!">
<pre><code>    (:objects
        wrac1 - junction 
        ... 
        wrac1_stage1 wrac1_stage2 - stage)
    (:init
        (= (granularity) 10.0)
        (active wrac1_stage1)
        (active wrac1_stage2)
        (= (cycletime wrac1) 100)
        (= (maxcycletime wrac1) 200)
        (= (mincycletime wrac1) 50)
        (= (defaultgreentime wrac1_stage1) 45)
        (= (defaultgreentime wrac1_stage2) 14)
        (controllable wrac1)
        (contains wrac1 wrac1_stage1)
        (contains wrac1 wrac1_stage2)
        (= (mingreentime wrac1_stage1 ) 10 )
        (= (maxgreentime wrac1_stage1 ) 120 )
        (= (mingreentime wrac1_stage2 ) 15 )
        (= (maxgreentime wrac1_stage2 ) 120 ) 
        ...</code></pre>
<figcaption>Snippet of a UTC problem, presenting some elements of a single junction with two stages. In PDDL syntax, the block ‘’:init‘’ is the initial state; ‘’:objects‘’ define the universe of objects.</figcaption>
</figure>

Fig. <a href="#fig:problem" data-reference-type="ref" data-reference="fig:problem">2</a> shows an excerpt of a problem specification. Notably, UTC problem specifications include knowledge pulled from a range of different data sources, that may therefore be inconsistent or noisy and need to be carefully verified (Bhatnagar et al. 2022). Further, the models are large, composed by thousands of lines, making manual verification unfeasible. Run over the problem of Fig. <a href="#fig:problem" data-reference-type="ref" data-reference="fig:problem">2</a>, Algorithm <a href="#alg:rechable_value" data-reference-type="ref" data-reference="alg:rechable_value">[alg:rechable_value]</a> yields a fix-point interval state where `(defaultgreentime wrac1_stage1)` is any value between $`-\infty`$ and $`\infty`$. Instead, in the considered excerpt, the value of `(defaultgreentime` ` wrac1_` `stage2)` will never change through time. Indeed, neither reduceStage nor extendStage can be applied. The default green time is not within the minimum and maximum green time. Although this is not a problem modelling wise, the notion of DDC detects this as a suspicious situation. The abstract version of default green time is non static due to the actions of Fig. <a href="#fig:action" data-reference-type="ref" data-reference="fig:action">1</a>. Yet, there is a concrete specialisation, `(defaultgreentime wrac1_stage2)` that is static, and this makes the problem to be non consistent w.r.t. the domain. Because such a problem is deemed as non Domain Dynamic Consistent, the user can be alarmed and fix the problem accordingly, i.e., modifying the minimum green time variable for `wrac1_stage2` to a consistent value.

Using a prototype implementation of the presented algorithm on real-world data, we were able to quickly identify a dozen of issues and inconsistencies on automatically generated UTC initial states, effectively addressing the issues raising from pulling data from different sources. The use of DDC also allowed to identify unforeseen failure points of the knowledge acquisition process. For instance, we identified a case where one junction went offline and did not communicate its status (missing `defaultgreentime` value).

# Conclusion

The use of automated planning in real-world applications, particularly when instances are generating by including data pulled together from a range of sources, comes with the challenge of verifying that the resulting instances are consistent. In this paper, to address the above-mentioned challenge, we introduced the notion of Domain Dynamic Consistency (DDC) to identify instances that may not behave as expected. The notion of DDC can be used as a means to verify the knowledge acquisition process of a planning problem initial state, and the fact that pulled data provide a consistent overall figure.

The DDC notion has been captured in PDDL, a well known formalism used by the planning community. This notion can be useful in contexts where one wants to have an automatic mechanism to inspect suspicious input. The idea being that DDC does not necessarily identify mistakes, but can flag aspects that are suspicious and deserve in-depth investigation. We then presented a sound technique to prove when a problem is not DDC, that leverages on existing numeric relaxation-based heuristics. Finally, we provided an example application where the use of DDC helped in catching a number of issues in large PDDL models.

We see several avenues for future work. First, we are interested in extending the DDC notion to more complex planning formalisms, for instance PDDL+ (Fox and Long 2011). Second, we plan to develop a suitable interface to allow non-planning experts to take advantage of this technique. Finally, we are interested in exploiting the DDC notion also to suggest potential issues of the domain models, to provide a tool that can also help in revising and improving the planning models used.

# Acknowledgements

Mauro Vallati was supported by a UKRI Future Leaders Fellowship \[grant number MR/T041196/1\]. Enrico Scala has been partially supported by AIPlan4EU, a project funded by EU Horizon 2020 research and innovation programme under GA n. 101016442, and by the Italian MUR programme PRIN 2020, Prot.20203FFYLK (RIPER – Resilient AI-Based Self-Programming and Strategic Reasoning).

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-aldinger:15:complexityibr" class="csl-entry">

Aldinger, Johannes, Robert Mattmüller, and Moritz Göbelbecker. 2015. “Complexity of Interval Relaxed Numeric Planning.” *Proceedings of the 36th Annual German Conference on AI (KI)*, 19–31.

</div>

<div id="ref-aldinger:17:nfd" class="csl-entry">

Aldinger, Johannes, and Bernhard Nebel. 2017. “Interval Based Relaxation Heuristics for Numeric Planning with Action Costs.” *Proceedings of the 38th Annual German Conference on AI (KI)*, 15–28.

</div>

<div id="ref-bensalem:14:model" class="csl-entry">

Bensalem, Saddek, Klaus Havelund, and Andrea Orlandini. 2014. “Verification and Validation Meet Planning and Scheduling.” *Int. J. Softw. Tools Technol. Transf.* 16 (1): 1–12.

</div>

<div id="ref-bhatnagar2021challenges" class="csl-entry">

Bhatnagar, Saumya, Sumit Mund, Enrico Scala, Keith McCabe, Lee McCluskey, and Mauro Vallati. 2022. “On the Challenges of on-the-Fly Knowledge Acquisition for Automated Planning Applications.” *14th International Conference on Agents and Artificial Intelligence*.

</div>

<div id="ref-bonet:01:hsp" class="csl-entry">

Bonet, Blai, and Hector Geffner. 2001. “Planning as Heuristic Search.” *Artif. Intell.* 129 (1-2): 5–33.

</div>

<div id="ref-degiacomo:15:ltlf" class="csl-entry">

De Giacomo, Giuseppe, and Moshe Vardi. 2015. “Synthesis for LTL and LDL on Finite Traces.” *Proceedings of the International Joint Conference on Artificial Intelligence (IJCAI)*, 1558–64.

</div>

<div id="ref-edelkamp:08:abstraction" class="csl-entry">

Edelkamp, Stefan, and Peter Kissmann. 2008. “Partial Symbolic Pattern Databases for Optimal Sequential Planning.” *KI*, Lecture notes in computer science, vol. 5243: 193–200.

</div>

<div id="ref-fourati:16:verification" class="csl-entry">

Fourati, Farah, Mohamed Tahar Bhiri, and Riadh Robbana. 2016. “Verification and Validation of PDDL Descriptions Using Event-b Formal Method.” *Proceedings of the 5th International Conference on Multimedia Computing and Systems (ICMCS)*, 770–76.

</div>

<div id="ref-fox:03:pddl21" class="csl-entry">

Fox, Maria, and Derek Long. 2003. “PDDL2.1: An Extension to PDDL for Expressing Temporal Planning Domains.” *J. Artif. Intell. Res.* 20: 61–124.

</div>

<div id="ref-fox:06:pddl+" class="csl-entry">

Fox, Maria, and Derek Long. 2011. “Modelling Mixed Discrete-Continuous Domains for Planning.” *CoRR* abs/1110.2200.

</div>

<div id="ref-fox2018creating" class="csl-entry">

Fox, Maria, Derek Long, Guillaume Tamboise, and Rustam Isangulov. 2018. *Creating and Executing a Well Construction/Operation Plan*.

</div>

<div id="ref-ghallab:16:book" class="csl-entry">

Ghallab, Malik, Dana S. Nau, and Paolo Traverso. 2016. *Automated Planning and Acting*. Cambridge University Press.

</div>

<div id="ref-helmert:02:decnum" class="csl-entry">

Helmert, Malte. 2002. “Decidability and Undecidability Results for Planning with Numerical State Variables.” *Proceedings of the Sixth International Conference on Artificial Intelligence Planning Systems (AIPS)*, 44–53.

</div>

<div id="ref-helmert:09:grounding" class="csl-entry">

Helmert, Malte. 2009. “Concise Finite-Domain Representations for PDDL Planning Tasks.” *Artif. Intell.* 173 (5-6): 503–35.

</div>

<div id="ref-hoffman:03:metricff" class="csl-entry">

Hoffmann, Jörg. 2003. “The Metric-FF Planning System: Translating ”Ignoring Delete Lists” to Numeric State Variables.” *J. Artif. Intell. Res.* 20: 291–341.

</div>

<div id="ref-lipovetzky2014planning" class="csl-entry">

Lipovetzky, Nir, Christina N Burt, Adrian R Pearce, and Peter J Stuckey. 2014. “Planning for Mining Operations with Time and Resource Constraints.” *Proceedings of the <span class="nocase">International Conference on Automated Planning and Scheduling</span>*.

</div>

<div id="ref-lee:17:utcpddl+" class="csl-entry">

McCluskey, Thomas Leo, Mauro Vallati, and Santiago Franco. 2017. “Automated Planning for Urban Traffic Management.” *Proceedings of the International Joint Conference on Artificial Intelligence (IJCAI)*, 5238–40.

</div>

<div id="ref-DBLP:conf/kcap/McCluskeyVV17" class="csl-entry">

McCluskey, Thomas Leo, Tiago Stegun Vaquero, and Mauro Vallati. 2017. “Engineering Knowledge for Automated Planning: Towards a Notion of Quality.” *Proceedings of the Knowledge Capture Conference, K-CAP*, 14:1–8.

</div>

<div id="ref-moore:09:ia" class="csl-entry">

Moore, Ramon E., R. Baker Kearfott, and Michael J. Cloud. 2009. *Introduction to Interval Analysis*. SIAM.

</div>

<div id="ref-DBLP:journals/eaai/ParkinsonLF14" class="csl-entry">

Parkinson, Simon, Andrew Longstaff, and Simon Fletcher. 2014. “Automated Planning to Minimise Uncertainty of Machine Tool Calibration.” *Engineering Applications of Artificial Intelligence* 30: 63–72.

</div>

<div id="ref-pnueli:79:ltl" class="csl-entry">

Pnueli, Amir. 1979. “The Temporal Semantics of Concurrent Programs.” *Proc. Of Semantics of Concurrent Computation*, 1–20.

</div>

<div id="ref-raimondi:09:pdver" class="csl-entry">

Raimondi, Franco, Charles Pecheur, and Guillaume Brat. 2009. “PDVer, a Tool to Verify PDDL Planning Domains.” *In Proc. Workshop on Verification and Validation of Planning and Scheduling Systems, ICAPS*.

</div>

<div id="ref-scala:16:hnadd" class="csl-entry">

Scala, Enrico, Patrik Haslum, and Sylvie Thiébaux. 2016. “Heuristics for Numeric Planning via Subgoaling.” *Proceedings of the International Joint Conference on Artificial Intelligence (IJCAI)*, 3228–34.

</div>

<div id="ref-scala:16:aibr" class="csl-entry">

Scala, Enrico, Patrik Haslum, Sylvie Thiébaux, and Miquel Ramı́rez. 2016. “Interval-Based Relaxation for General Numeric Planning.” *Proceedings of the 22nd European Conference on Artificial Intelligence (ECAI)*, 655–63.

</div>

<div id="ref-scala:20:jair" class="csl-entry">

Scala, Enrico, Patrik Haslum, Sylvie Thiébaux, and Miquel Ramı́rez. 2020. “Subgoaling Techniques for Satisficing and Optimal Numeric Planning.” *J. Artif. Intell. Res.* 68: 691–752.

</div>

<div id="ref-scala:20:ictai" class="csl-entry">

Scala, Enrico, and Mauro Vallati. 2020. “Exploiting Classical Planning Grounding in Hybrid PDDL+ Planning Engines.” *Proceedings of the 32nd IEEE International Conference on Tools with Artificial Intelligence, (ICTAI)*, 85–92.

</div>

<div id="ref-shrinah:20:modvergoal" class="csl-entry">

Shrinah, Anas, and Kerstin Eder. 2020. “Goal-Constrained Planning Domain Model Verification of Safety Properties.” *STAIRS@ECAI*.

</div>

<div id="ref-thiebaux2013planning" class="csl-entry">

Thiébaux, Sylvie, Carleton Coffrin, Hassan Hijazi, and John Slaney. 2013. “Planning with MIP for Supply Restoration in Power Distribution Systems.” *Proceedings of the International Joint Conference on Artificial Intelligence*.

</div>

<div id="ref-DBLP:conf/aaai/VallatiMSCM16" class="csl-entry">

Vallati, Mauro, Daniele Magazzeni, Bart De Schutter, Lukás Chrpa, and Thomas Leo McCluskey. 2016. “Efficient Macroscopic Urban Traffic Models for Reducing Congestion: A PDDL+ Planning Approach.” *Proceedings of the Thirtieth AAAI Conference on Artificial Intelligence*, 3188–94.

</div>

</div>

[^1]: Corresponding author

[^2]: A Boolean fluent can be mapped into a $`\{0,1\}`$ numeric fluent.
