---
title: "Planning with Critical Section Macros: Theory and Practice"
authors: ["Lukás Chrpa", "Mauro Vallati"]
venue: "J. Artif. Intell. Res."
year: 2022
type: "journal"
doi: "10.1613/JAIR.1.13269"
url: "https://doi.org/10.1613/JAIR.1.13269"
volume: "74"
pages: "691-732"
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:journals/jair/ChrpaV22"
abstract: "Macro-operators (macros) are a well-known technique for enhancing performance of planning engines by providing \"short-cuts\" in the state space. Existing macro learning systems usually generate macros by considering most frequent action sequences in training plans. Unfortunately, frequent action sequences might not capture meaningful activities as a whole, leading to a limited beneficial impact for the planning process. In this paper, inspired by resource locking in critical sections in parallel computing, we propose a technique that generates macros able to capture whole activities in which limited resources (e.g., a robotic hand, or a truck) are used. Specifically, such a Critical Section macro starts by locking the resource (e.g., grabbing an object), continues by using the resource (e.g., manipulating the object) and finishes by releasing the resource (e.g., dropping the object). Hence, such a macro bridges states in which the resource is locked and cannot be used. We also introduce versions of Critical Section macros dealing with multiple resources and phased locks. Usefulness of macros is evaluated using a range of state-of-the-art planners, and a large number of benchmarks from the deterministic and learning tracks of recent editions of the International Planning Competition."
---

> **Author accepted manuscript.** Lukás Chrpa, Mauro Vallati. Planning with Critical Section Macros: Theory and Practice. J. Artif. Intell. Res., 2022.
> Published version: https://doi.org/10.1613/JAIR.1.13269

# Planning with Critical Section Macros: Theory and Practice

Lukás Chrpa, Mauro Vallati

## Abstract

Macro-operators (macros) are a well-known technique for enhancing performance of planning engines by providing "short-cuts" in the state space. Existing macro learning systems usually generate macros by considering most frequent action sequences in training plans. Unfortunately, frequent action sequences might not capture meaningful activities as a whole, leading to a limited beneficial impact for the planning process. In this paper, inspired by resource locking in critical sections in parallel computing, we propose a technique that generates macros able to capture whole activities in which limited resources (e.g., a robotic hand, or a truck) are used. Specifically, such a Critical Section macro starts by locking the resource (e.g., grabbing an object), continues by using the resource (e.g., manipulating the object) and finishes by releasing the resource (e.g., dropping the object). Hence, such a macro bridges states in which the resource is locked and cannot be used. We also introduce versions of Critical Section macros dealing with multiple resources and phased locks. Usefulness of macros is evaluated using a range of state-of-the-art planners, and a large number of benchmarks from the deterministic and learning tracks of recent editions of the International Planning Competition.

# Introduction

Automated planning is an important research area of Artificial Intelligence that deals with the problem of finding a sequence of actions whose application in an initial state of the environment leads to a desired goal state (Ghallab et al. 2004). Automated planning has been successfully applied in challenging real-world domains, including drilling (Fox et al. 2018), transport (Vallati et al. 2016; Cardellini et al. 2021), smart grid (Thiébaux et al. 2013), UAV control (Ramı́rez et al. 2018), e-learning (Garrido et al. 2012) and mining (Lipovetzky, Burt, et al. 2014).

Since 1998, the International Planning Competition (IPC)[^1] has been organised and is increasingly attracting the attention of the automated planning community. IPCs are a driving factor for developing domain-independent planning engines, predominantly based on heuristic search (Bonet and Geffner 2001), that accept planning task specification in the PDDL language (Mcdermott et al. 1998) on the input and output a plan (if it exists). This decoupling between the planning engine and the planning task specification supports the use of reformulation techniques, that can automatically re-formulate planning models provided as input to the engines, while keeping to the same input language, in order to increase the efficiency of planning engines and increase the range of problems solved.

A very well-known reformulation approach is the generation of macro-operators, macros for short, that encapsulate sequences of (primitive) planning operators. Macros are encoded as ordinary planning operators and, hence, they can be easily added into planning domain models such that standard planning engines can straightforwardly take advantage of them. Macros, informally speaking, provide short-cuts in the state space and, consequently, planning engines can generate plans in a smaller number of steps. This comes at the cost of increased branching factor, since macros often have much more instances than primitive operators and thus their use might introduce additional overheads as well as larger memory requirements. Although in theory the use of macros might reduce complexity of planning (Korf 1985), in practice, macros are considered only if they are frequently used in solution plans (Hofmann et al. 2017), their number of instances is small (Chrpa et al. 2014), or they address weaknesses of a specific planning engine (Coles et al. 2007).

In this paper we present a detailed study of *Critical Section Macros (CSMs)*, that are inspired by parallel computing critical sections, and show their beneficial impact on the performance of domain-independent planning engines. In parallel computing, a *critical section* is a part of the code that deals with one or more shared resources such that the resources are initially locked (to prevent other processes or threads to concurrently access them), then processed and at the end they are released. In automated planning we can observe parts of plans that share similar characteristics of critical sections. For example, a hand of a robotic barman can be understood as a shared (or limited) resource, since the hand can hold at most one object at a time. Then a sequence of actions starting with the hand grasping a shaker, following with shaking the cocktail, pouring the cocktail into a glass and cleaning the shaker, and finishing by releasing the shaker can be referred to as a critical section. Assembling such an action sequence into a (Critical Section) macro bridges states in which the resource is locked and cannot be used (e.g. the hand cannot grasp a different object at the same time). Consequently, it might, to some extent, mitigate the incorrect assumption of some heuristics (e.g. delete-related ones) that a resource can be used with multiple objects simultaneously. Due to their nature, CSMs can sometimes replace primitive operators they are assembled from and/or can be effectively combined with other macro generating techniques.

Contributions of this paper, in which we significantly extend the work presented in our conference paper (Chrpa and Vallati 2019), are as follows:

- We describe the concept of standard and phased *resource locks*.

- We define and describe the concept of *Critical Section Macros* (CSMs).

- We consider complex variants of CSMs, namely multi-locks CSMs and multi-phased lock CSMs.

- We introduce the concept of compound CSMs that, in a nutshell, account for incremental construction of more complex CSMs from simple ones.

- We consider the aggressive approach of CSM use in which we eliminate replaced original operators.

- We provide an extensive and detailed empirical evaluation on a broad range of domains.

The remainder of this work is organised as follows. Section <a href="#sec:related" data-reference-type="ref" data-reference="sec:related">2</a> contextualises the proposed approach with regards to existing related work. The necessary background, in terms of classical planning, macros and outer entanglements, is given in Section <a href="#sec:back" data-reference-type="ref" data-reference="sec:back">3</a>. Critical Section Macros and their compound variant are formally introduced in Sections <a href="#sec:csm" data-reference-type="ref" data-reference="sec:csm">4</a> and <a href="#sec:compound" data-reference-type="ref" data-reference="sec:compound">5</a>, and the approach for extracting such macros is provided in Section <a href="#sec:algorithm" data-reference-type="ref" data-reference="sec:algorithm">6</a>. The experimental analysis is presented in Section <a href="#sec:exp" data-reference-type="ref" data-reference="sec:exp">7</a>. Finally, in Section <a href="#sec:conclusion" data-reference-type="ref" data-reference="sec:conclusion">8</a>, conclusions are given.

# Related Work

Using macros dates back to 1970s and 1980s. REFLECT (Dawson and Siklóssy 1977) builds macro-operators from pairs of primitive operators that can be successively applied and share at least one argument. MORRIS (Minton 1988) learns macro-operators from parts of plans appearing frequently (S-macros) or being potentially useful despite having low priority (T-macros). Macro Problem Solver (Korf 1985) learns macros for particular non-serialisable sub-goals (e.g. in Rubik’s cube).

Recent planner-independent techniques aim at improving performance of any standard planner. MacroFF (Botea et al. 2005) generates macros according to several pre-defined rules (e.g., the “locality rule”) that apply on adjacent actions in training plans. Wizard (Newton et al. 2007) learns macros from training plans by exploiting genetic programming. Alhossaini and Beck (2013) (2013) select problem-specific macros from a given pool of macros (hand-coded or generated by another technique). Dulac et al. (2013) (2013) exploit n-gram algorithm to analyse training plans to learn macros. DBMP/S (Hofmann et al. 2017) applies Map Reduce for learning macros from a larger set of training plans. The recent extension of DBMP/S supports ADL features (Hofmann et al. 2020). CAP (Asai and Fukunaga 2015) exploits component abstraction (introduced by MacroFF) for generating sub-goal specific macros.

MUM (Chrpa et al. 2014) leverages “outer entanglements”, which are relations between operators and initial or goal atoms (Chrpa et al. 2018), as a heuristic for generating macros step by step (i.e., assembling two “macro candidates”, which can be both primitive operators or macros, in a given step). Generated macros have limited number of instances, specifically, the number of macro instances has to be in the same order of magnitude as the number of primitive operator instances. Junghanns and Schaeffer (2001) (2001) introduce the concept of “tunnel macros” aiming at bypassing “uninteresting” intermediate states for the Sokoban game. The idea of “tunnel macros” was later elaborated in the context of breaking variable coupling in order to decompose abstracted planning tasks (Haslum 2007). Conceptually, CSMs, which are the contribution of this paper, can be seen as “tunnel macros” in the sense of bypassing states in which the (limited) resource is being used. BloMa (Chrpa and Siddiqui 2015) leverages block deordering, which rearranges plans into “blocks” that can no longer be deordered (Siddiqui and Haslum 2012), for generating longer macros. In particular, BloMa generates a large pool of macros from “macroblocks”, which are derived from “blocks” by applying a set of rules, that is later reduced by applying (strict) frequency requirements. CSMs, in contrast to other macro generating techniques, have a specific structure capturing whole activities in which limited resources are used. Although the aim of generating meaningful long macros is similar to BloMa, CSMs are targeted to bypassing states in which limited resources are being used that in consequence might help, for example, delete-relaxation-based approaches to make better heuristic estimates. CSMs can be combined with “chaining” macro generation approaches such as MUM, as shown in our previous work (Chrpa and Vallati 2019).

Macro generation is not limited to classical planning, a few recent works concern the use of macros in plan repair in numeric planning (Scala 2014; Scala and Torasso 2015).

Several works go in the opposite direction of macros. Haslum and Jonsson (2000) (2000) proposed a method that identifies and removes “redundant” actions, i.e. actions whose effects can be achieved by sequences of other actions. In other words, the method identifies and removes macros from the planning task description. From another perspective, operator schema splitting (Areces et al. 2014) deals with decomposing complex planning operators into simpler ones; basically, the contrary of what macro generation approaches are aiming at. It should be mentioned that these works do not contradict the usefulness of macro generation techniques, they just highlight the importance of careful selection of useful macros, or careful positioning of macros in domain models (Vallati et al. 2021) – and to some extent, the importance of the wider knowledge engineering process of encoding domain models (McCluskey et al. 2017).

# Classical Planning

Classical planning is concerned with finding a (partially or totally ordered) sequence of actions transforming the static, deterministic and fully observable environment from the given initial state to a desired goal state (Ghallab et al. 2004; Mcdermott et al. 1998).

In the classical representation, a *planning task* consists of a *planning domain model* and a *planning problem*, where the planning domain model describes the environment and defines planning operators while the planning problem defines concrete objects, an initial state and a set of goals. The environment is described by *predicates* that are specified via a unique identifier and terms (variable symbols or constants). For example, a predicate <span class="sans-serif">(at ?t ?p)</span>, where <span class="sans-serif">at</span> is a unique identifier, and <span class="sans-serif">?t</span> and <span class="sans-serif">?p</span> are variable symbols, denotes that a truck <span class="sans-serif">?t</span> is at a location <span class="sans-serif">?p</span>. Predicates thus capture general relations between objects.

<div class="definition">

**Definition 1**. *A **planning task** is a pair $`\Pi = (Dom_\Pi,Prob_\Pi)`$ where a **planning domain model** $`Dom_\Pi = (P_\Pi,Ops_\Pi)`$ is a pair consisting of a finite set of predicates $`P_\Pi`$ and planning operators $`Ops_\Pi`$, and a **planning problem** $`Prob_\Pi=(Objs_\Pi,I_\Pi,G_\Pi)`$ is a triple consisting of a finite set of objects $`Objs_\Pi`$, initial state $`I_\Pi`$ and goal $`G_\Pi`$.*

*Let $`ats_\Pi`$ be the set of all **atoms** that are formed from the predicates $`P_\Pi`$ by substituting the objects $`Objs_\Pi`$ for the predicates’ arguments. In other words, an atom is an **instance** of a predicate (in the rest of the paper when we use the term instance, we mean an instance that is fully *ground*). A **state** is a subset of $`ats_\Pi`$, and the **initial state** $`I_\Pi`$ is a distinguished state. The **goal** $`G_\Pi`$ is a non-empty subset of $`ats_\Pi`$, and a **goal state** is any state that contains the goal $`G_\Pi`$.*

</div>

Notice that the semantics of state reflects the full observability of the environment. That is, that for a state $`s`$, atoms present in $`s`$ are assumed to be true in $`s`$, while atoms not present in $`s`$ are assumed to be false in $`s`$.

*Planning operators* are the mean that allows to modify the environment. They consist of *preconditions*, i.e., what must hold prior an operators’ application, and *effects*, i.e., what is changed after operators’ application. Specifically, we distinguish between *delete effects*, i.e., what becomes false, and *add effects*, i.e., what becomes true after applying the operator. *Actions* are instances of planning operators, i.e., operators’ arguments as well as corresponding variable symbols in operators’ preconditions and effects are substituted by objects (constants). Planning operators capture general types of activities that can be performed. Planning operators can be instantiated to actions in order to capture given activities between concrete objects.

<div class="definition">

**Definition 1**. *A **planning operator** $`o=(\text{\textit{name}}(o),\text{\textit{pre}}(o),\text{\textit{del}}(o),\text{\textit{add}}(o))`$ is specified such that $`\text{\textit{name}}(o) =
\text{\textit{op\_name}}(x_1,\dots,x_k)`$, where $`\text{\textit{op\_name}}`$ is a unique identifier and $`x_1,\dots x_k`$ are all the variable symbols (arguments) appearing in the operator, $`\text{\textit{pre}}(o)`$ is a set of predicates representing the precondition of $`o`$, $`\text{\textit{del}}(o)`$ and $`\text{\textit{add}}(o)`$ are sets of predicates representing the negative (or delete) and positive (or add) effects of $`o`$.*

***Actions** are instances of planning operators that are formed by substituting objects, defined in a planning problem, for operators’ arguments as well as for corresponding variable symbols in operators’ preconditions and effects. An action $`a=(\text{\textit{pre}}(a),\text{\textit{del}}(a),\text{\textit{add}}(a))`$ is **applicable** in a state $`s`$ if and only if $`\text{\textit{pre}}(a)\subseteq s`$. Application of $`a`$ in $`s`$, if possible, results in a state $`(s\setminus\text{\textit{del}}(a))\cup \text{\textit{add}}(a)`$.*

</div>

We define a ***transition function*** $`\gamma:S\times A^n\rightarrow S`$, where $`S`$ is a set of states, $`A`$ is a set of actions and $`n`$ is a non-negative integer, as follows:
``` math
\begin{align*}
    \gamma(s,\langle\rangle)&=s\\
    \gamma(s,\langle a\rangle)&=(s\setminus\text{\textit{del}}(a))\cup \text{\textit{add}}(a) \text{ if }a\text{ is applicable in }s \text{, or undefined otherwise}\\
    \gamma(s,\langle a_1,a_2,\dots,a_n\rangle)&=\gamma(\gamma(s,\langle a_1\rangle),\langle a_2,\dots,a_n\rangle) \text{, or undefined if }\gamma(s,\langle a_1\rangle)\text{ is undefined}
\end{align*}
```

A solution of a planning task is a sequence of actions transforming the environment from the given initial state to a goal state.

<div class="definition">

**Definition 1**. *A **plan** is a sequence of actions. A plan is a **solution** of a planning task $`\Pi`$, a **solution plan** of $`\Pi`$ in other words, if and only if a consecutive application of the actions from the plan starting in the initial state of $`\Pi`$ results in the goal state of $`\Pi`$.*

</div>

Given a planning task $`\Pi`$, we say that a state $`s'`$ is ***reachable*** from a state $`s`$ if and only if there exists a sequence of actions such that their consecutive application starting in $`s`$ results in $`s'`$. We say that atoms $`p`$ and $`q`$ are ***mutex*** if and only if no reachable state contains both of them. We also say that a set of atoms is a ***mutex group*** if and only if in each reachable state at most one atom from the set is true. We say that an action $`a_i`$ is an ***achiever*** for an action $`a_j`$ if an only if $`\text{\textit{add}}(a_i)\cap\text{\textit{pre}}(a_j)\neq\emptyset`$. We also say that actions $`a_i`$ and $`a_j`$ are ***independent*** if and only if $`\text{\textit{del}}(a_i)\cap(\text{\textit{pre}}(a_j)\cup\text{\textit{add}}(a_j))=\emptyset`$ and $`\text{\textit{del}}(a_j)\cap(\text{\textit{pre}}(a_i)\cup\text{\textit{add}}(a_i))=\emptyset`$. We also say that actions $`a_i`$ and $`a_j`$ are ***equivalent*** if and only if for each state $`s`$ it is the case that $`\gamma(s,a_i)=\gamma(s,a_j)`$ or both $`\gamma(s,a_i)`$ and $`\gamma(s,a_j)`$ are undefined.

## Running Examples

Throughout the paper, we will use examples from several benchmark domains that were introduced in the International Planning Competitions[^2].

*BlocksWorld* (Bw, in short) is perhaps the best known domain in the planning community. In Bw, the task is to rearrange towers of blocks by a robotic hand. A “clear” block (i.e., nothing is stacked on that block) can be *picked up* from the table if the robotic hand is free. A “clear” block can be *unstacked* from another block if the robotic hand is free. A block can be *put down* on the table if held by the robotic hand. Similarly, a block can be *stacked* on another “clear” block if held by the robotic hand.

The *Transport* domain is a variant of a logistics domain in which packages have to be delivered by limited-capacity trucks from their locations of origin to their destination locations. A package can be *picked up* by a truck if they both are at the same location and the truck has sufficient capacity to carry the package. A package can be *dropped* by the truck if the package is inside the truck. A truck can *drive* from one location to another if the locations are connected by road.

In the *Storage* domain, crates have to be delivered by hoists from the areas of their origin to the areas of their destination. A “free” hoist can *pick up* a crate if the hoist is located in the area next to the area in which the crate is placed. A hoist can *drop* the crate to a free store area next to the area the hoist is located. A hoist can *move* to a free adjacent store area. A hoist can *go out* from the store area to an adjacent transit area and, finally, a hoist can *go in* to a free adjacent store area from the transit area the hoist is located.

The *Barman* domain models a robotic barman which has to prepare a collection of drinks and cocktails. The robotic barman has two hands that can be used to carry and manipulate containers (shots or shakers). Cocktails are prepared in a shaker to which the barman has to put required ingredients (two of them). Ingredients can be poured from dispensers to shots and then put to the shaker that has to be clean before use. The shot has to be clean as well before use unless it is used for the same ingredient as before.

## Macro-actions and Macro-operators

<div class="algorithm">

<div class="algorithmic">

$`\langle a_1,\dots a_n\rangle`$ $`a_{1,\dots,n}`$ $`\text{\textit{pre}}(a_{i,j})\gets\text{\textit{pre}}(a_i)\cup (\text{\textit{pre}}(a_j)\setminus \text{\textit{add}}(a_i))`$ $`\text{\textit{del}}(a_{i,j})\gets(\text{\textit{del}}(a_i)\setminus \text{\textit{add}}(a_i))\cup \text{\textit{del}}(a_j)`$ $`\text{\textit{add}}(a_{i,j})\gets(\text{\textit{add}}(a_i)\setminus \text{\textit{del}}(a_j))\cup \text{\textit{add}}(a_j)`$ $`a_{i,j}`$ $`a_{1,\dots,i+1}\gets`$AssembleTwo($`a_{1\dots,i},a_{i+1}`$)

</div>

</div>

Sequences of actions can be assembled into single actions, called macro-actions. Macro-actions can be understood as short-cuts in state-transition systems representing planning tasks. Plan generation might hence be done in a smaller number of steps. Macro-actions are formally defined as follows.

<div id="def:macro" class="definition">

**Definition 1**. *Let $`\langle a_1,\dots a_n\rangle`$ be a sequence of actions. We say that $`a_{1,\dots,n}`$ is a ***macro-action*** over $`\langle a_1,\dots a_n\rangle`$ if and only if for each state $`s`$ it is the case that $`\gamma(s,a_{1,\dots,n})=\gamma(s,\langle a_1,\dots a_n\rangle)`$ or both $`\gamma(s,a_{1,\dots,n})`$ and $`\gamma(s,\langle a_1,\dots a_n\rangle)`$ are undefined.*

*We also say that $`a_{1,\dots,n}`$ is ***sound*** if and only if for each $`1<i\leq n`$ it is the case that $`\text{\textit{pre}}(a_i)\cap\bigcup_{j=1}^{i-1}(\text{\textit{del}}(a_j)\setminus\bigcup_{l=j}^{i-1}\text{\textit{add}}(a_l))=\emptyset`$.*

</div>

A macro-action $`a_{1,\dots,n}`$ can be assembled from a sequence of actions $`\langle a_1,\dots a_n\rangle`$ as shown in Algorithm <a href="#alg:ma" data-reference-type="ref" data-reference="alg:ma">[alg:ma]</a>. The algorithm iteratively assembles actions one by one until the required macro-action is created.

At a more general level, macro-operators encapsulate sequences of ordinary planning operators and as actions are grounded instances of planning operators, macro-actions are instances of macro-operators. Also, macro-operators are domain-specific rather than problem-specific and hence they can be added into a domain model and exploited in a *planner independent* way (e.g. encoded in PDDL). We generalise Definition <a href="#def:macro" data-reference-type="ref" data-reference="def:macro">1</a> for macro-operators as follows.

<div id="def:macro-op" class="definition">

**Definition 1**. *Let $`\langle o_1,\dots o_n\rangle`$ be a sequence of planning operators. We say that $`o_{1,\dots,n}`$ is a ***macro-operator*** over $`\langle o_1,\dots o_n\rangle`$ if for each instance $`a_{1,\dots,n}`$ of $`o_{1,\dots,n}`$ it is the case that $`a_{1,\dots,n}`$ is a macro-action over $`\langle a_1,\dots a_n\rangle`$, where for each $`1\leq i\leq n`$ it holds that $`a_i`$ is an instance of $`o_i`$.*

*We also say that $`o_{1,\dots,n}`$ is ***sound*** if and only if each of its instances is sound as well.*

</div>

Macro-operators, in the most general case, contain all the variable symbols (parameters) of operators they are assembled from. However, it is useful to bind some variables to be equal. For example, in BlocksWorld, assembling two operators <span class="sans-serif">pickup(?x)</span> and <span class="sans-serif">stack(?z ?y)</span> into a macro-operator makes sense if <span class="sans-serif">?x</span> and <span class="sans-serif">?z</span> are equal since we would like to stack the same block we picked up. Instead of explicitly putting equality constraints into macro-operators’ preconditions, we unify equal variables by renaming substitutions. That is, in our example, renaming <span class="sans-serif">?z</span> to <span class="sans-serif">?x</span>, so the macro-operator <span class="sans-serif">pickup-stack(?x ?y)</span> has two parameters.

Note that hereinafter we will use the term *macro* to refer to both macro-actions and macro-operators. Where not clear from the context we will use the notions macro-action/macro-operator to disambiguate. Another type of variable binding is *inequality constraints*, which might be necessary to handle a possible source of unsoundness of macro-operators (Chrpa 2010b). For example, in the BlocksWorld domain, a macro <span class="sans-serif">pickup-stack(?x ?y)</span> that has <span class="sans-serif">(clear ?x)(ontable ?x)(clear ?y)(handempty)</span> in its precondition can be instantiated into <span class="sans-serif">pickup-stack(A A)</span> that is applicable if <span class="sans-serif">(clear A)(ontable A)(handempty)</span> is true in some state. However, actions <span class="sans-serif">(pickup A)</span> and <span class="sans-serif">stack(A A)</span> cannot be applied consecutively because <span class="sans-serif">(pickup A)</span> deletes <span class="sans-serif">(clear A)</span> which is required by <span class="sans-serif">stack(A A)</span>. By generalising this observation we can see that if some (different) variable symbols are substituted by the same constants, a macro-operator might become unsound. To avoid such cases, a constraint requiring different instantiation of affected variable symbols, i.e., the inequality constraint, is added into macro-operator’s precondition (e.g. <span class="sans-serif">(not (= ?x ?y))</span> is added into <span class="sans-serif">pickup-stack(?x ?y)</span>’s precondition).

## Outer Entanglements

*Outer Entanglements* are relations between planning operators and initial or goal predicates, and have been introduced as a technique for eliminating potentially unnecessary instances of these operators (Chrpa et al. 2018).

Generally speaking, entanglements by init capture situations where only instances of a given operator that requires instances of a certain predicate present in the initial state are needed to solve the problem. Similarly, entanglements by goal capture situations where only instances of a given operator that achieves instances of a certain predicate present in the goal are needed to solve the problem.

For example, in the BlocksWorld domain, the operator <span class="sans-serif">unstack</span> is entangled by init with the predicate <span class="sans-serif">on</span>, since we need to unstack blocks only from their initial positions. Similarly, the operator <span class="sans-serif">stack</span> is entangled by goal with the predicate <span class="sans-serif">on</span>, since we need to stack blocks only to their goal positions.

<div id="ent" class="definition">

**Definition 1**. *Let $`\Pi=(D,P)`$ be a planning task, where $`P=(Obj,I,G)`$ is a planning problem and $`D=(P,O)`$ is a domain model. We say that operator $`o\in O`$ is **entangled by init (resp., goal)** with a predicate $`p\in P`$ if and only if $`p\in \text{\textit{pre}}(o)`$ (resp., $`p\in \text{\textit{add}}(o)`$) and there exists a solution plan $`\pi`$ of $`\Pi`$ such that for every $`o`$’s instance $`a\in\pi`$ and for every $`p`$’s instance $`p_\mathit{gnd}`$ it holds: $`p_\mathit{gnd}\in \text{\textit{pre}}(a) \Rightarrow p_\mathit{gnd}\in I`$ (resp., $`p_\mathit{gnd}\in \text{\textit{add}}(a)\Rightarrow p_\mathit{gnd}\in G`$).*

</div>

Outer entanglements have been used as a reformulation technique, as they can be directly encoded into a problem instance. The way outer entanglements are encoded is inspired by one of their properties: given a static predicate $`p_s`$ ($`p_s`$ is not a part of effects of any operator), an operator $`o`$ is entangled by init with $`p_s`$ if and only if $`p_s\in\text{\textit{pre}}(o)`$ (Chrpa and Barták 2009). For an operator $`o`$ being entangled by init (resp., goal) with a predicate $`p`$, a supplementary static predicate $`p'`$ that “clones” $`p`$ is introduced and put into $`\text{\textit{pre}}(o)`$. Initial (resp., goal) instances of $`p`$ are cloned and put into the initial state.

Formally, let $`\Pi`$ be a planning task, $`I`$ be its initial state and $`G`$ its goal. Let an operator $`o`$ be entangled by init (resp., goal) with a predicate $`p`$. Then $`\Pi`$ is reformulated as follows (Chrpa et al. 2018):

1.  Add a new static predicate $`p'`$ having the same arguments as $`p`$ to the domain model of $`\Pi`$.

2.  Add $`p'`$ into $`o`$’s precondition such that $`p'`$ has the same arguments as $`p`$ which is in precondition (resp., add effects) of $`o`$.

3.  Add instances of $`p'`$ which correspond to instances of $`p`$ in $`I`$ (resp., in $`G`$) into $`I`$.

To give an example, operator <span class="sans-serif">unstack(?x ?y)</span> that is entangled by init with <span class="sans-serif">(on ?x ?y)</span> is modified such that a new static predicate <span class="sans-serif">(ei_on ?x ?y)</span> is added to its precondition. Then, assuming that, for example, <span class="sans-serif">(on A B)</span> and <span class="sans-serif">(on B C)</span> are present in the initial state of a planning task, the initial state of the reformulated planning task will contain <span class="sans-serif">(ei_on A B)</span> and <span class="sans-serif">(ei_on B C)</span>.

# Critical Section Macros (CSMs)

In parallel computing, critical sections are used to regulate the access to resources, to guarantee the integrity of the overall system by avoiding situations where multiple different processes are concurrently modifying a shared resource. To prevent other processes (or threads) to access the resource while it is in use, the resource is locked at the beginning of the critical section, then the required operations are made with the resource by the process that is locking it, and then –at the end of critical section– the resource is released and is therefore available for other processes.

In planning, we can observe that some subsequences of actions in plans replicate the underlying structure of critical sections, i.e., locking a resource, using it, and releasing it. In BlocksWorld, the robotic hand can be seen as a resource. When the robotic hand picks-up or unstacks a block it becomes locked, that is, no other block can be carried by the robotic hand at that time. When the robotic hand stacks or puts-down the block it is holding, then the hand is released, that is, it can be used to manipulate other blocks. A more complicated example can be found in the Barman domain, in which a robotic barman prepares cocktails. Here, a critical section activity, for instance, involves grabbing a shaker (locking robot’s hand), shaking a cocktail, pouring the cocktail into a shot, cleaning the shaker before putting it back on the table (releasing robot’s hand).

The rationale behind CSMs is to *bridge* resource use with a single macro. Such macros can hence capture a whole activity that deals with a limited resource (or more limited resources). This might be beneficial, for instance, for planning techniques incorporating delete-relaxation, i.e., ignoring delete effects of actions (Hoffmann and Nebel 2001). For states in which a resource is available, delete-relaxation heuristics might incorrectly assume that the resource can be simultaneously used by multiple objects (e.g. a robotic hand holding multiple blocks at the same time), potentially leading to inaccurate heuristic estimates.

Technically speaking, a free resource, as well as a locked resource, is represented by corresponding atoms. For example, <span class="sans-serif">(handfree)</span> represents a free resource (the robotic hand) while <span class="sans-serif">(holding a)</span> represents a locked resource (the robotic hand carrying block <span class="sans-serif">a</span>).

We recognise critical activities by identifying mutex atoms $`p`$ and $`q`$ that represent a free and a locked resource, respectively. We consider two different conditions for $`p`$ and $`q`$ such that one has to be met in order to recognise $`p`$ and $`q`$ as a lock. In the first condition, the arguments of $`q`$ must be a superset (not necessarily proper) of the arguments of $`p`$. Arguably, since $`q`$ represents a locked resource, it might contain additional arguments referring to why the resource is locked (e.g. a hand holding an object), however, it cannot contain fewer arguments (in order to recover a corresponding atom $`p`$ after releasing the resource). In the second condition, $`p`$ and $`q`$ must have the same name and the same number of arguments but they differ at exactly one argument. Such a condition refers to a situation, for example, where a predicate represents a capacity of a resource (e.g. a truck). One argument describes the capacity of the resource (in that argument in which $`p`$ and $`q`$ differ) while the other arguments describe the resource itself (e.g. a truck).

Locking and releasing resources is done by specific actions. An action that deletes $`p`$ and adds $`q`$, a *locker*, locks a given resource. Analogously, an action that deletes $`q`$ and adds $`p`$, a *releaser*, releases (unlocks) the given resource. An action having $`q`$ in its precondition but not deleting it, a *user*, uses the given resource. This idea is formalised as follows (note that $`args(p)`$ represents the set of arguments of a predicate $`p`$).

<div id="def:cs" class="definition">

**Definition 1**. *Let $`\Pi`$ be a planning task and $`ats_\Pi`$ be atoms and $`A_\Pi`$ be actions (defined in $`\Pi`$). Let $`p,q\in ats_\Pi`$ be atoms that are mutex and where (i) $`args(p)\subseteq args(q)`$, or (ii) $`name(p)=name(q)`$ and $`|args(p)\cap args(q)|+1=|args(p)|=|args(q)|`$. We say that an action $`a\in A_\Pi`$ is a **$`p,q`$-locker** if $`p\in\text{\textit{del}}(a)`$ and $`q\in\text{\textit{add}}(a)`$. We also say that $`a'\in A_\Pi`$ is a **$`p,q`$-releaser** if $`q\in\text{\textit{del}}(a')`$ and $`p\in\text{\textit{add}}(a')`$. We also say that $`a''\in A_\Pi`$ is a **$`q`$-user** if $`q\in\text{\textit{pre}}(a'')\setminus(\text{\textit{del}}(a'')\setminus\text{\textit{add}}(a''))`$. We denote the pair $`p,q`$ as a ***lock***.*

</div>

The above definition considers single-phased locks, i.e., resources are locked/released by one action only. However, it might be the case that locking and/or releasing a resource has to be done in multiple steps. For illustration, multi-phase locks might account for capacity of a truck that might carry at most $`k`$ packages. Then, a sequence of “pick” actions might account for a multi-phase locker and a sequence of “drop” actions might account for a multi-phase releaser. To consider multi-phased locks, we extend Definition <a href="#def:cs" data-reference-type="ref" data-reference="def:cs">1</a> as follows.

<div id="def:mcs" class="definition">

**Definition 1**. *Let $`\Pi`$ be a planning task and $`ats_\Pi`$ be atoms and $`A_\Pi`$ be actions (defined in $`\Pi`$). Let $`p^1,\dots,p^k\in ats_\Pi`$ be atoms forming a mutex group and where (i) $`args(p^1)\subseteq\dots\subseteq args(p^k)`$, or (ii) $`name(p^1)=\dots=name(p^k)`$ and $`|\bigcap_{i=1}^k args(p^i)|+1=|args(p^1)|=\dots=|args(p^k)|`$. We say that a sequence of actions $`a^{l_1},\dots,a^{l_m}`$ forms a **$`p^1,\dots,p^k`$-locker** if for each $`i\in\{1,\dots,m\}`$ it is the case that $`a^{l_i}`$ is a $`p^{c_i},p^{c_{i+1}}`$-locker, where $`1=c_1<c_2<\dots<c_m<c_{m+1}=k`$. Similarly, we say that a sequence of actions $`a^{r_1},\dots,a^{r_n}`$ forms a **$`p^1,\dots,p^k`$-releaser** if for each $`i\in\{1,\dots,n\}`$ it is the case that $`a^{r_i}`$ is a $`p^{d_{i+1}},p^{d_i}`$-releaser, where $`k=d_1>d_2>\dots>d_n>d_{n+1}=1`$. We denote the sequence $`p^1,\dots,p^k`$ as a ***phased lock***.*

*We say that $`p^1,\dots,p^k`$-locker and $`p^1,\dots,p^k`$-releaser are ***balanced*** if and only if $`m=n`$ and for the indices it is the case that $`c_1=d_{n+1},c_2=d_n,\dots,c_{n+1}=d_1`$.*

</div>

It should be noted that one action can be a locker/releaser or a part of action sequence forming a locker/releaser for more locks (single- or multi-phased).

In the following subsections, we describe in detail three kinds of CSMs, the simple ones that use a single-phased lock such that they start with a locker and end up with a releaser over that (single) lock, and the complex ones that involve multi-phased locks or multiple locks.

## Single-phased Single-lock CSMs

A Single-phased Single-lock (SpSl) CSM, in general, encapsulates a sequence of actions starting with a *locker* and ending up with a *releaser*. Such an action sequence might also contain *users* and “gluing” actions. A gluing action, roughly speaking, is an action that cannot be moved before the locker or after the releaser without compromising the sequence – by invalidating a precondition of some action or by achieving a different outcome than the original action sequence. To give an example, an action sequence – <span class="sans-serif">pick(truck pkg loc1), drive(truck loc1 loc2), drop(truck pkg loc2)</span> – can form a CSM. The <span class="sans-serif">drive</span> action is a gluing action as it neither can be moved before <span class="sans-serif">pick</span>, since these actions are not independent because <span class="sans-serif">drive</span> deletes <span class="sans-serif">pick</span>’s precondition, nor can be moved after <span class="sans-serif">drop</span>, since <span class="sans-serif">drive</span> achieves a fact required by <span class="sans-serif">drop</span>. In another action sequence – <span class="sans-serif">pick(truck pkg loc1), drive(truck loc1 loc2), drive(truck2 loc2 loc3), drop(truck pkg loc2)</span> –, we can see that we can move the latter <span class="sans-serif">drive</span> action (<span class="sans-serif">drive(truck2 loc2 loc3)</span>) after <span class="sans-serif">drop</span> as it is not an achiever for <span class="sans-serif">drop</span> and both actions are independent. Note that the latter <span class="sans-serif">drive</span> action can also be moved before <span class="sans-serif">pick</span> as it is independent with both <span class="sans-serif">pick</span> and the former <span class="sans-serif">drive</span> action (<span class="sans-serif">drive(truck loc1 loc2)</span>) and none of these actions is an achiever for it (the latter <span class="sans-serif">drive</span> action).

We define the notion of a “potentially gluing” action that unifies the conditions under which the action can be considered as “gluing” within a CSM.

<div id="def:gluing" class="definition">

**Definition 1**. *Let $`a_{1,\dots,k}`$ be a macro over $`\langle a_1,\dots,a_k\rangle`$. We say that an action $`a_i`$, where $`1<i<k`$, is a ***potentially gluing action*** with respect to $`a_{1,\dots,k}`$ if the following conditions hold:*

- *there exists an action $`a_j`$, where $`1\leq j<i`$, such that $`a_i`$ and $`a_j`$ are not independent or $`a_j`$ is an achiever for $`a_i`$*

- *there exists an action $`a_m`$, where $`i<m\leq k`$, such that $`a_i`$ and $`a_m`$ are not independent or $`a_i`$ is an achiever for $`a_m`$*

</div>

Formally, a CSM with a single-phased single lock is defined as follows.

<div id="def:csm" class="definition">

**Definition 1**. *Let $`\Pi`$ be a planning task and $`ats_\Pi`$ be atoms and $`A_\Pi`$ be actions (defined in $`\Pi`$). Let $`a_1,a_2,\dots,a_k\in A_\Pi`$ be actions. We say that $`a_{1,\dots,k}`$ is a **Single-phased Single-lock Critical Section Macro** over a lock $`p,q`$ ($`p,q\in ats_\Pi`$) if it is a macro over a sequence of actions $`\langle a_1,\dots,a_k\rangle`$ such that*

1.  *$`a_1`$ is a $`p,q`$-locker*

2.  *$`a_i`$, where $`1<i<k`$, is either a $`q`$-user, or a potentially gluing action not being a $`q`$-user (a gluing action, for short)*

3.  *$`a_k`$ is a $`p,q`$-releaser*

</div>

Furthermore, we can classify SpSl CSMs into the following categories with regards to their shape.

Trivial  
– CSM contains only a locker and a releaser

Using  
– CSM contains also users, besides a locker and a releaser

Gluing  
– CSM contains also gluing operators, besides a locker and a releaser

Full  
– CSM contains all types of operators

For example, a macro <span class="sans-serif">pickup-stack(?x ?y)</span>, representing that a block <span class="sans-serif">?x</span> is moved from the table to a block <span class="sans-serif">?y</span>, is a CSM consisting of only a locker (<span class="sans-serif">pickup(?x)</span>) and a releaser (<span class="sans-serif">stack(?x ?y)</span>) and hence is classified as *trivial*. In Storage instead, a macro <span class="sans-serif">go_out-lift-go_in(?hoist ?storearea1 ?transitarea ?crate ?storearea2 ?place)</span>, representing that <span class="sans-serif">?hoist</span> initially moves from <span class="sans-serif">?storearea1</span> to <span class="sans-serif">?transitarea</span> in order to lift <span class="sans-serif">?crate</span> from <span class="sans-serif">?place</span> in <span class="sans-serif">?storearea2</span> and then moves back to <span class="sans-serif">?storearea1</span>, is a CSM consisting of a locker (<span class="sans-serif">go_out(?hoist ?storearea1 ?transitarea)</span>), a releaser (<span class="sans-serif">go_in(?hoist ?transitarea ?storearea1)</span>) and a user (<span class="sans-serif">lift(?hoist ?crate ?storearea2 ?transitarea ?place)</span>) and hence is classified as *using*. In a variant of Transport in which each truck can carry at most one package, a macro <span class="sans-serif">pick-drive-drop(?truck ?package ?location1 ?location2)</span>, representing that <span class="sans-serif">?truck</span> delivers <span class="sans-serif">?package</span> from <span class="sans-serif">?location1</span> to <span class="sans-serif">?location2</span>, is a CSM consisting of a locker (<span class="sans-serif">pick(?truck ?package ?location1)</span>), a releaser (<span class="sans-serif">drop(?truck ?package ?location2)</span>) and a gluing action (<span class="sans-serif">drive(?truck ?location1 ?location2)</span>) and hence is classified as *gluing*.

## Single-Phased Multi-lock Critical Section Macros

Operators involved in one CSM might be lockers or releasers for other CSMs. That said, a SpSl CSM might contain a part of another CSM (could be more than one). Consequently, some CSMs might overlap, i.e., sharing a common subsequence of actions, and such a situation might be impractical during planning, as the planner might use only one of these macros. To give an example, in the Storage domain we can find two SpSl CSMs (parameters are omitted for the sake of clarity): <span class="sans-serif">go_out-lift-go_in</span> (see Section <a href="#sec:spsl" data-reference-type="ref" data-reference="sec:spsl">4.1</a>) and <span class="sans-serif">lift-go_in-drop</span>, where the hoist lifts a crate, moves from the transit area to a store area and then drops the crate. These CSMs overlap in the <span class="sans-serif">lift</span> and <span class="sans-serif">go_in</span> actions.

To deal with this issue we introduce *Single-phased Multi-lock (SpMl) CSMs* that contain multiple lockers and releasers.

<div id="def:mlcsm" class="definition">

**Definition 1**. *Let $`\Pi`$ be a planning task and $`ats_\Pi`$ be atoms and $`A_\Pi`$ be actions (defined in $`\Pi`$). Let $`a_1,a_2,\dots,a_k\in A_\Pi`$ be actions. We say that $`a_{1,\dots,k}`$ is a **Single-phased Multi-lock Critical Section Macro** over a set of locks $`p^1,q^1,p^2,q^2,\dots,p^l,q^l`$ ($`p^1,q^1,p^2,q^2,\dots,p^l,q^l\in ats_\Pi`$) if it is a macro over a sequence of actions $`\langle a_1,\dots,a_k\rangle`$ such that*

1.  *$`a_1`$ is a $`p^i,q^i`$-locker*

2.  *$`a_i`$, where $`1<i<k`$, is either*

    1.  *a $`q^x`$-user, where there exists $`j<i`$ such that $`a_j`$ is a $`p^x,q^x`$-locker and there exists $`m>i`$ such that $`a_m`$ is a $`p^x,q^x`$-releaser*

    2.  *a $`p^v,q^v`$-releaser, where $`1\leq v\leq l`$, there exists $`1\leq m<i`$ such that $`a_m`$ is a $`p^v,q^v`$-locker*

    3.  *a potentially gluing action which is neither a $`q^x`$-user nor a $`p^v,q^v`$-releaser as in (a) or (b), respectively (a gluing action, for short)*

    4.  *a $`p^v,q^v`$-locker, where $`1\leq v\leq l`$, there exists $`m`$, where $`i<m\leq k`$, such that $`a_m`$ is a $`p^v,q^v`$-releaser, and $`a_i`$ is a $`q^x`$-user ($`x\neq v`$), a gluing action, or a $`p^x,q^x`$-releaser ($`x\neq v`$).*

3.  *$`a_k`$ is a $`p^j,q^j`$-releaser*

*Let $`locks(i)=\{a_j\ |\ j\leq i, a_j\text{ is a }p^v,q^v\text{-locker}, 1\leq v\leq l\}`$ be a set of lockers up to the index $`i`$ and $`rels(i)=\{a_j\ |\ j\leq i, a_j\text{ is a }p^v,q^v\text{-releaser}, 1\leq v\leq l\}`$ be a set of releasers up to the index $`i`$. It is the case for each $`1\leq i\leq k-1`$ that $`|locks(i)|>|rels(i)|`$.*

</div>

Returning to the above Storage domain example, we can construct a SpMl CSM – <span class="sans-serif">go_out-lift-go_in-drop</span> (parameters are omitted for the sake of clarity) representing that a hoist moves to a transit area, lifts a crate from an adjacent store area, returns back to the store area the hoist was before and drops the crate to a (different) adjacent store area. By constructing such a CSM, we effectively deal with the above mentioned overlap.

Note that if a SpMl CSM starts with a $`p^i,q^i`$-locker and ends with a $`p^i,q^i`$-releaser, it also classifies as a SpSl CSM, where the other lockers and releasers count as users or gluing actions.

## Multi-phased Single-lock Critical Section Macros

More complex situations involve multi-phased locks, that is, a sequence of actions need to be applied to get the lock and similarly a sequence of other actions need to be applied to release the lock. *Multi-phased Single-lock (MpSl) CSMs* are defined as follows.

<div id="def:mpcsm" class="definition">

**Definition 1**. *Let $`\Pi`$ be a planning task and $`ats_\Pi`$ be atoms and $`A_\Pi`$ be actions (defined in $`\Pi`$). Let $`a_1,a_2,\dots,a_k\in A_\Pi`$ be actions. We say that $`a_{1,\dots,k}`$ is a **Multi-phased Single-lock Critical Section Macro** over a multi-phased lock $`p^1,p^2,\dots,p^l`$ ($`p^1,p^2,\dots,p^l\in ats_\Pi`$) if it is a macro over a sequence of actions $`\langle a_1,\dots,a_k\rangle`$ such that*

1.  *there exist $`1=l_1<\dots<l_m<r_1<\dots r_n=k`$ such that $`a^{l_1},\dots,a^{l_m}`$ forms a $`p^1,p^2,\dots,p^l`$-locker and $`a^{r_1},\dots,a^{r_n}`$ forms a $`p^1,p^2,\dots,p^l`$-releaser*

2.  *$`a_i`$, where $`1<i<k`$ and $`i\not\in\{l_1,\dots,l_m,r_1,\dots,r_n\}`$, is a $`p^x`$-user ($`1\leq x\leq l`$), or a potentially gluing action not being a $`p^x`$-user (a gluing action, for short)*

</div>

For example, in the Transport domain, a MpSl CSM, is <span class="sans-serif">pick-pick-drive-drop-drive-drop</span>. The macro represents that a truck initially picks up two packages at the same location and delivers the first package to a location adjacent to the location of origin, and the second package to a location adjacent to the first delivery location.

Note that if a MpSl CSM starts with a $`p^1,p^2`$-locker and finishes with a $`p^1,p^2`$-releaser (it is always the case for balanced locks), it is also a SpSl CSM (the other actions being part of the phased lock will count as gluing actions).

It is possible to define *Multi-phased Multi-lock (MpMl) CSMs* that, roughly speaking, would combine Definitions <a href="#def:mlcsm" data-reference-type="ref" data-reference="def:mlcsm">1</a> and <a href="#def:mpcsm" data-reference-type="ref" data-reference="def:mpcsm">1</a>. To give an example, in the Barman domain, we can have two SpSl CSMs, i.e., 1) grasping a shot, filling a shot by an ingredient, pouring the shot to the shaker, cleaning the shot, filling the shot by another ingredient, pouring the shot to the shaker, cleaning the shot, leaving the shot, 2) grasping a shaker, shaking a cocktail, serving the cocktail, emptying, cleaning and leaving the shaker, and one MpSl CSM, i.e., 3) pouring the shot to the shaker, cleaning the shot, filling the shot with another ingredient, pouring the shot to the shaker, cleaning the shot, leaving the shot, grasping the shaker, shaking the cocktail, serving it and emptying the shaker. For the first and second CSM, the limited resource is a barman’s hand which holds a shot in the first case and the shaker in the second case. For the third macro, the limited resource is the capacity of the shaker. The shaker is filled by two pouring actions and emptied by the “pouring to shot” action and the “empty” action. It can be observed that the third macro overlaps with the other two. To deal with the overlap, we can generate a MpMl CSM, i.e., grasping a shot, filling a shaker with ingredients and leaving the shot, grasping the shaker, shaking a cocktail, serving the cocktail, cleaning the shaker and leaving the shaker.

# Compound Critical Section Macros

<figure id="fig:storage" data-latex-placement="!t">

<figcaption>Example of a SpMl CSM in the Storage Domain.</figcaption>
</figure>

As macros are encoded as ordinary actions, this fact can be leveraged for assembling more complex CSMs from simpler ones. In particular, we might only need a method that learns SpSl CSMs (we refer to this type of macros as simple CSMs) and by iterative use of the method, we can construct more complex CSMs (i.e., SpMl, MpSl or even MpMl CSMs). Also, as we learn CSMs from training plans, which might be noisy (e.g., contain some peculiarities such as very suboptimal action sequences, or redundant actions), it seems to be a more feasible option to learn CSMs incrementally as shorter macros might be easier to identify in noisy plans.

Initially, we define the notion of *compound CSMs* that captures the property where one CSM (strictly) incorporates a simpler CSM.

<div id="def:compound" class="definition">

**Definition 1**. *Let $`a_{1,\dots,k}`$ be a Critical Section Macro over the sequence of actions $`\langle a_1,\dots,a_k\rangle`$. Let $`a_{i,\dots,i+m}`$ be another Critical Section Macro over the sequence of actions $`\langle a_{i},a_{i+1}\dots,a_{i+m}\rangle`$ such that $`1\leq i<i+m\leq k`$. Then, we say that $`a_{1,\dots,k}`$ **incorporates** $`a_{i,\dots,i+m}`$. If $`(m-1)<k`$, then we also say that $`a_{1,\dots,k}`$ **strictly incorporates** $`a_{i,\dots,i+m}`$*

*We say that a Critical Section Macro $`cm`$ is **compound** if there exists a Critical Section Macro $`m`$ such that $`cm`$ strictly incorporates $`m`$.*

</div>

As can be observed from Definition <a href="#def:compound" data-reference-type="ref" data-reference="def:compound">1</a>, Compound CSMs form hierarchies which are defined by the relation of strict incorporation.

<div id="def:hierarchy" class="definition">

**Definition 1**. *Let $`m`$ be a (compound) Critical Section Macro. We say that $`\mathcal{H}(m)`$ is a ***Critical Section Macro hierarchy*** over $`m`$, where $`\mathcal{H}(m)=(N,E)`$ is a directed graph such that $`N=\{m_i\ |\ m \text{ incorporates } m_i\}`$ is a set of nodes and $`E=\{(m_i,m_j)\ |\ m_i,m_j\in N,  m_i \text{ strictly incorporates } m_j,\ \nexists m_k: m_i\text{ strictly incorporates }m_k\wedge m_k\text{ strictly incorporates }m_j\}`$ is a set of edges. We say that a Critical Section Macro $`m_p`$ is ***primitive*** with respect to $`\mathcal{H}(m)`$ if and only if there is no outgoing edge from the $`m_p`$ node in $`\mathcal{H}(m)`$.*

</div>

For the recent Storage example, the SpMl CSM – <span class="sans-serif">go_out-lift-go_in-drop</span> – has two primitive successors in its CSM hierarchy, i.e., <span class="sans-serif">go_out-lift-go_in</span> and <span class="sans-serif">lift-go_in-drop</span>, as depicted in Figure <a href="#fig:storage" data-reference-type="ref" data-reference="fig:storage">1</a>.

Since macros are encoded as ordinary actions, we can leverage such a property to condense more complex CSMs by replacing a strictly incorporated action sequences forming CSMs by actual macros.

<div id="def:condensation" class="definition">

**Definition 1**. *Let $`a_{1,\dots,i,\dots,i+m,\dots,k}`$ be a Critical Section Macro over the sequence of actions $`\langle a_1,\dots,a_i,\dots,a_{i+m},\dots,a_k\rangle`$. Let $`a_{i,\dots,i+m}`$ be another Critical Section Macro over the sequence of actions $`\langle a_{i},a_{i+1}\dots,a_{i+m}\rangle`$ such that $`a_{1,\dots,i,\dots,i+m,\dots,k}`$ strictly incorporates $`a_{i,\dots,i+m}`$. We say that a Critical Section Macro $`a_{1,\dots,\{i,\dots,i+m\},\dots,k}`$, over $`\langle a_1,\dots,a_{i,\dots,i+m},\dots,a_k\rangle`$, is a ***condensation*** of $`a_{1,\dots,i,\dots,i+m,\dots,k}`$ with respect to $`a_{i,\dots,i+m}`$.*

*We say that a Critical Section Macro is ***maximally condensed*** if its Critical Section Macro hierarchy contains exactly one node.*

</div>

<div id="lemma:condensation" class="lemma">

**Lemma 1**. *For any triplet of Critical Section Macros, $`m_c,m,m'`$, such that $`m_c`$ is a condensation of $`m`$ with respect to $`m'`$, it is the case that $`m_c`$ and $`m`$ are equivalent.*

</div>

<div class="proof">

*Proof.* The claim immediately follows from Definition <a href="#def:macro" data-reference-type="ref" data-reference="def:macro">1</a>. ◻

</div>

The above definition gives an intuition of how more complex CSMs can be incrementally constructed from simpler CSMs. In particular, we show how more complex CSMs can be generated while having only a method for generating simple (SpSl) CSMs. The case of SpMl CSMs is shown in the following proposition.

<div id="prop:multilock" class="proposition">

**Proposition 1**. *For each Single-phased Multi-lock Critical Section Macro $`m`$, there exists an equivalent Single-Phased Multi-lock Critical Section Macro $`m'`$ whose Critical Section Macro hierarchy $`\mathcal{H}(m')`$ has the following property. For each node $`m_n`$ in $`\mathcal{H}(m')`$ (it holds that $`m'`$ incorporates $`m_n`$) it is the case that a maximally condensed Critical Section Macro equivalent to $`m_n`$ is a Single-phased Single-lock Critical Section Macro.*

</div>

<div class="proof">

*Proof.* Initially, we show that for each SpMl CSM $`m`$ we can find an equivalent SpMl CSM $`m'`$ such that for each lock considered in $`m`$, $`m'`$ incorporates a SpSl CSM over that lock.

Without loss of generality let us assume that $`p,q`$ is a lock and $`\langle a_i,\dots,a_{i+r-1},a_{i+r},a_{i+r+1},`$ $`\dots,a_{i+m}\rangle`$ is a subsequence of the sequence of actions $`m`$ is assembled from, where $`a_i`$ is a $`p,q`$-locker, $`a_{i+m}`$ is a $`p,q`$-releaser and $`a_{i+r}`$ is neither a $`p,q`$-user nor a gluing action (as in ii) of Definition <a href="#def:csm" data-reference-type="ref" data-reference="def:csm">1</a>). Hence, the action subsequence does not form a CSM because of $`a_{i+r}`$. As $`a_{i+r}`$ is not a potentially gluing action (see Def. <a href="#def:gluing" data-reference-type="ref" data-reference="def:gluing">1</a>) there are two possibilities. If it is the case that $`a_{i+r}`$ is independent with all actions $`a_i,\dots,a_{i+r-1}`$ and no action $`a_{i+j}`$ ($`0\leq j< r`$) is an achiever for $`a_{i+r}`$, then we can move $`a_{i+r}`$ before $`a_i`$. The independence condition ensures that $`a_{i+r}`$ will not delete preconditions for $`a_{i},\dots,a_{i+r-1}`$ as well as these actions will not delete add effects of $`a_{i+r}`$. Also, these actions are not important to satisfy the precondition of $`a_{i+r}`$ as none is the achiever for it . Analogously, if it is the case that $`a_{i+r}`$ is independent with all actions $`a_{i+r+1},\dots,a_{i+m}`$ and an achiever for none of them, then we can move $`a_{i+r}`$ after $`a_{i+m}`$.

Hence, $`m'`$ can be constructed from $`m`$ by moving the $`a_{i+r}`$ actions as above. Note that since the $`a_{i+r}`$ actions have to meet condition (ii) in Definition <a href="#def:mlcsm" data-reference-type="ref" data-reference="def:mlcsm">1</a> they cannot be moved outside the macro (i.e., either before the first locker or after the last releaser).

Next, we show that for each node $`m_c`$ of $`\mathcal{H}(m')`$ it is the case that its maximally condensed equivalent is a SpSl CSM. If $`m_c`$ starts with a locker and ends with a releaser for the same lock(s), then $`m_c`$ is also a SpSl CSM (see Definition <a href="#def:csm" data-reference-type="ref" data-reference="def:csm">1</a>). It is straightforward to see that a maximally condensed CSM, equivalent to $`m_c`$, is also a SpSl CSM. If $`m_c`$ starts with a locker and ends with a releaser for at least one different lock, then there exist two CSMs that are successors of $`m_c`$ in $`\mathcal{H}(m')`$ as follows (note that more than the two following successors might exist). Let us assume that $`m_c`$ is a CSM over $`\langle a_i,\dots,a_j\rangle`$. Let $`k`$ be the smallest $`k`$ such that $`k>i`$ and $`\langle a_{k},\dots,a_j\rangle`$ forms a CSM. Consequently, this CSM is a successor of $`m_c`$ in $`\mathcal{H}(m')`$. Such $`k`$ exists because if $`a_j`$ is a releaser for a lock that $`a_i`$ is not a locker for, then a different action in $`m_c`$ has to be that locker. Note that $`a_{k}`$ does not necessarily have to be that locker, it might be a locker for a different lock of $`m_c`$. We can also observe that there is a releaser $`a_u`$ with $`k\leq u<j`$ for a lock for which $`a_i`$ is a locker but $`a_j`$ is not a releaser. If $`a_u`$ was placed before $`a_k`$, then all locks would have been released before $`a_k`$ and hence $`m_c`$ would not have been a valid CSM (see Definition <a href="#def:mlcsm" data-reference-type="ref" data-reference="def:mlcsm">1</a>). A condensation of $`m_c`$ with respect to $`\langle a_{k},\dots,a_j\rangle`$ is a SpSl CSM since the CSM over $`\langle a_{k},\dots,a_j\rangle`$ is a releaser of lock(s) that $`a_i`$ is the locker for (as the releaser $`a_u`$ is part of the incorporated CSM).

We can also find the largest $`l`$ such that $`l<j`$ and $`\langle a_{i},\dots,a_l\rangle`$ forms a CSM, which is a successor of $`m_c`$ in $`\mathcal{H}(m')`$. In analogy to the previous case, we can observe that there is a locker $`a_v`$ with $`i< v\leq l`$ for a lock for which $`a_j`$ is a releaser but $`a_i`$ is not a locker. A condensation of $`m_c`$ with respect to $`\langle a_{i},\dots,a_l\rangle`$ is a SpSl CSM since the CSM over $`\langle a_{i},\dots,a_l\rangle`$ is a locker of lock(s) that $`a_j`$ is the releaser for.

It can be straightforwardly observed that a successor of SpMl CSM in a CSM hierarchy has at least one less lock and all primitive CSMs are SpSl CSMs (otherwise they would have had at least two successors as described above). ◻

</div>

To understand the practical consequences of the above proposition (including the proof), we recall the Storage example. We also assume that we can only identify SpSl CSMs. Hence sequences in form – <span class="sans-serif">go_out-lift-go_in-drop</span> – would not be immediately identified as SpMl CSMs. Yet we can identify subsequences – <span class="sans-serif">go_out-lift-go_in</span> – and – <span class="sans-serif">lift-go_in-drop</span> – as SpSl CSMs (see Figure <a href="#fig:storage" data-reference-type="ref" data-reference="fig:storage">1</a>). We can condense both subsequeces into macros. As the subsequences overlap, only one of them would be a part of the SpMl macro. For the first subsequence, we get <span class="sans-serif">CSM1-drop</span>. CSM1 inherits the locker property from the lift action and hence <span class="sans-serif">CSM1-drop</span> forms a compound SpSl CSM. For the second subsequence, we then get – <span class="sans-serif">go_out-CSM2</span>. CSM2 inherits the releaser property from the go_in action and hence <span class="sans-serif">go_out-CSM2</span> also forms a compound SpSl CSM.

In a similar fashion, MpSl CSMs, where multi-phased locks are balanced, can be incrementally constructed from SpSl CSMs.

<div id="prop:multiphased" class="proposition">

**Proposition 1**. *For each Multi-phased Single-lock Critical Section Macro $`m`$, where the lock is balanced, there exists an equivalent Multi-phased Single-lock Critical Section Macro $`m'`$ whose Critical Section Macro hierarchy $`\mathcal{H}(m')`$ has the following property. For each node $`m_n`$ in $`\mathcal{H}(m')`$ (it holds that $`m'`$ incorporates $`m_n`$) it is the case that a maximally condensed Critical Section Macro equivalent to $`m_n`$ is a Single-phased Single-lock Critical Section Macro.*

</div>

<div class="proof">

*Proof.* In analogy to proof of Proposition <a href="#prop:multilock" data-reference-type="ref" data-reference="prop:multilock">1</a>, we can obtain $`m'`$ from $`m`$ by moving actions that are neither users nor gluing actions before the lockers or after the releasers.

Let $`m'`$ be a MpSl over $`p^1,\dots,p^k`$-lock. Let $`m^i`$ be a CSM over $`p^i,\dots,p^k`$-lock with $`1\leq i<k`$ such that $`m'`$ incorporates $`m^i`$. We can observe directly from Definition <a href="#def:mpcsm" data-reference-type="ref" data-reference="def:mpcsm">1</a> that $`m^i`$ strictly incorporates $`m^j`$ for every $`1\leq i<j<k`$. We can also observe that a condensation of $`m^i`$ with respect to $`m^{i+1}`$ ($`1\leq i<k-1)`$ is a maximally condensed SpSl CSM over $`p^i,p^{i+1}`$-lock ($`m^{i+1}`$ becomes a $`p^{i+1}`$-user). Finally, we can observe that $`m^{k-1}`$ is a SpSl CSM over (single-phased) $`p^{k-1},p^k`$-lock, which is primitive in $`\mathcal{H}(m')`$. ◻

</div>

For MpSl CSMs, the CSM hierarchy is linear, so the bottom-up construction of MpSl CSMs is straightforward. In Transport we might, for example, initially generate a SpSl CSM – <span class="sans-serif">pick-drive-drop</span>, which is condensed to CSM1. Then we might, for example, generate a compound SpSl CSM – <span class="sans-serif">pick-CSM1-drive-drop</span> – which is equivalent to MpSl CSM – <span class="sans-serif">pick-pick-drive-drop-drive-drop</span>. Technically, as we deal with balanced locks the macro in each level of the hierarchy is a SpSl CSM. Hence, it might be possible to identify MpSl CSMs with balanced locks at once even if we assume that we can only identify SpSl CSMs. In practice, however, the bottom-up incremental approach might be useful to deal with noise in training plans or to limit the number of macros’ arguments (see Section <a href="#sec:algorithm" data-reference-type="ref" data-reference="sec:algorithm">6</a>).

By combining proposition <a href="#prop:multilock" data-reference-type="ref" data-reference="prop:multilock">1</a> and <a href="#prop:multiphased" data-reference-type="ref" data-reference="prop:multiphased">1</a> we can also construct MpMl CSMs, where multi-phased locks are balanced.

# Constructing Critical Section Macros from Training Plans

<div class="algorithm">

<div class="algorithmic">

$`cs\gets\{(p,q,O_{l},O_{r})\ |\ o_{l}\in~O_{l}`$ is a $`p,q`$-locker; $`o_{r}\in O_{r}`$ is a $`p,q`$-releaser$`\}`$ $`lr\_pairs\gets\{(a_l,a_r,p_g,q_g)\ |\ (p,q,O_{l},O_{r})\in cs; r>l; a_l,a_r,p_g,q_g`$ are instances of $`o_{l}\in O_{l},o_{r}\in O_{r}, p,q`$ respectively; $`p_g\in\text{\textit{del}}(a_l)\cap\text{\textit{add}}(a_r); q_g\in\text{\textit{add}}(a_l)\cap\text{\textit{del}}(a_r)\}`$ $`in\_ma\gets\{a_k\ |\ l<k<r; q_g\in\text{\textit{pre}}(a_k)\}\cup\{a_l,a_r\}`$ $`out\_ma\gets\{a_k\ |\ l<k<r; a_k\not\in in\_ma\}`$ ConsiderDependent($`in\_ma`$,$`out\_ma`$) $`ma\gets`$CreateMacro($`in\_ma`$) ConsiderGoalAchieving($`ma`$) ConsiderConnected($`ma`$) AddMacro($`mcr\_db`$,$`ma`$) FilterUnderrepresentedMacros($`mcr\_db`$,$`\nu_1`$) RefineMacroOperators($`mcr\_db`$) $`out\_ma\gets out\_ma\setminus\{a_k\}`$ $`out\_ma\gets out\_ma\setminus\{a_k\}`$ $`in\_ma\gets in\_ma\cup out\_ma`$

</div>

</div>

To learn CSMs from training plans, we have to determine locks, lockers and releasers. Since macro-operators are a domain-specific (or class-of-problems-specific) kind of knowledge, locks, lockers and releasers have to be in lifted form. We capture the information in quadruples $`(p,q,O_{l},O_{r})`$, where $`p,q`$ are predicates and $`O_{l},O_{r}`$ are sets of operators defined in the given domain model. Then, for each $`p_{g}`$ and $`q_{g}`$ being instances of $`p`$ and $`q`$, respectively, and forming a lock, it is the case that for each operator $`o_l\in O_l`$ there exists its instance being a $`p_{g},q_{g}`$-locker and for each operator $`o_r\in O_r`$ there exists its instance being a $`p_{g},q_{g}`$-releaser. The quadruples $`(p,q,O_{l},O_{r})`$ are determined by considering whether each operator, defined in the domain model, that deletes $`p`$ (resp. $`q`$) adds the corresponding variant of $`q`$ (resp. $`p`$). Such operators then form the $`O_l`$ (resp. $`O_r`$) set. On top of that, corresponding instances of $`p`$ and $`q`$ must not be simultaneously present in initial states of the considered planning tasks (otherwise the instances of $`p`$ and $`q`$ are not mutex). Note that our notion of mutex corresponds with the notion of Fact Alternating Mutex (Fiser and Komenda 2018).

## Constructing Single-phased Single-lock Critical Section Macros

Algorithm <a href="#alg:csm" data-reference-type="ref" data-reference="alg:csm">[alg:csm]</a> describes the method for learning SpSl CSMs from a set of training plans. Initially, quadruples $`(p,q,O_{l},O_{r})`$ are determined (Line 1). For each training plan, we determine all possible locker/releaser pairs ($`a_l,a_r`$) with corresponding instances of the locks ($`p_g,q_g`$) (Line 3). Then, we iterate through the locker/releaser pairs (Lines 4–14). Besides $`a_l`$ ($`p_g,q_g`$-locker) and $`a_r`$ ($`p_g,q_g`$-releaser) we consider $`q_g`$-users into a possible macro-action (Line 5). Other actions placed in between $`a_l`$ and $`a_r`$ are checked whether they can be moved away (either before $`a_l`$ or after $`a_r`$). This is done by the ConsiderDependent function. The idea of how intermediate actions can be moved away, formalised in Definition <a href="#def:gluing" data-reference-type="ref" data-reference="def:gluing">1</a>, is based on the observation that: if for two adjacent actions $`a,a'`$ in a plan (in this order), it is the case that $`a`$ and $`a'`$ are independent and $`a`$ is not an achiever for $`a'`$, then $`a,a'`$ can be swapped without compromising the correctness of the plan (a similar approach has been used by MUM (Chrpa et al. 2014)). Those actions that cannot be moved away are *gluing* actions (see ii) in Definition <a href="#def:csm" data-reference-type="ref" data-reference="def:csm">1</a>). See Section <a href="#sec:spsl" data-reference-type="ref" data-reference="sec:spsl">4.1</a> for details. Optionally, we might not consider macro-actions where some of the gluing actions introduced one or more extra arguments (Line 8) to prevent a possibly large number of instances of macro-operators, refined from such macro-actions (Line 18). After the macro-action is created by assembling the sequence of actions in $`in\_ma`$ (Line 11), it is checked whether it is *goal achieving*, i.e., whether some of its add effects are goal atoms. Goal achieving macro-operators (refined from goal-achieving macro-actions), in fact, are entangled by goal with some predicate whose instances are present in the goal. On top of that, if a macro-action is goal achieving we check whether the macro-action is *connected*, i.e., its precondition atoms that contain some of the arguments of the goal achieving atoms are also present in the initial state. That is, we try to identify whether there are predicates a macro-operator (refined from connected macro-actions) is entangled by init with such that each of the predicates has at least one shared argument with a predicate the macro-operator is entangled by goal with. Note that the concept of connected macros was discussed by Chrpa, Vallati, et al. (2015) (2015).

A macro database ($`mcr\_db`$) groups together macro-actions that are assembled from the same action sequence, have the same argument binding, are goal achieving for the same predicates (or not goal achieving at all) and are connected by the same predicates (or not connected at all). Before refining macro-operators from the (remaining) groups of macro-actions in the macro database (Line 18), which is done analogously to other macro learning techniques (Botea et al. 2005; Chrpa 2010b), macro-actions that are underrepresented, i.e., their number in the macro database is below a specified threshold $`\nu_1`$, are filtered out (Line 17). Note that underrepresented macro-operators, in the Machine Learning terminology, can be understood as noise in training data. They are, for example, problem-specific macros that do not generalise for a class of planning problems, or capture peculiarities in training plans. Such macros are very unlikely to be beneficial. Other macro learning techniques such as MacroFF (Botea et al. 2005) or MUM (Chrpa et al. 2014) also eliminate underrepresented macros for the same reason. If the macro database contains more groups referring to a macro assembled from the same action sequence (but there are differences in the constraints) we prefer the most constrained version of the macro (i.e., we prefer connected over goal achieving and goal achieving over unconstrained macros).

<div class="algorithm">

<div class="algorithmic">

Generate training plans by solving training problem instances Learn (SpSl) CSMs by applying Algorithm <a href="#alg:csm" data-reference-type="ref" data-reference="alg:csm">[alg:csm]</a> and add the macro-operators into the domain model Generate plans by solving training problem instances with the enhanced domain model Eliminate macro-operators that are underrepresented in the plans, i.e., their number is below $`\nu_2`$ Learn and apply Outer Entanglements on the remaining macro-operators

</div>

</div>

The whole procedure of learning (SpSl) CSMs is summarised in Algorithm <a href="#alg:spsl" data-reference-type="ref" data-reference="alg:spsl">[alg:spsl]</a> (the procedure is inspired by BloMa (Chrpa and Siddiqui 2015)): It might often be the case that the number of learned macro-operators (after step 2) is rather large and there also might be overlaps in operator sequences macros are assembled from. Generating the plans again, but now with the enhanced domain model, will identify possibly useful and useless macros, according the frequency of their use in the plans ($`\nu_2`$ is the threshold). Note that such a strategy has also been exploited by MacroFF (Botea et al. 2005) and BloMa (Chrpa and Siddiqui 2015). Applying Outer Entanglements on the remaining macros has been shown to be a useful strategy to reduce the number of their possible instances (Chrpa 2010a) and such a strategy was also used by BloMa (Chrpa and Siddiqui 2015).

## Constructing Compound Critical Section Macros

<div class="algorithm">

<div class="algorithmic">

Generate training plans by solving training problem instances (with the enhanced domain model since the second iteration) Learn CSMs by applying Algorithm <a href="#alg:csm" data-reference-type="ref" data-reference="alg:csm">[alg:csm]</a> (macros in the current enhanced domain model are considered as ordinary operators) If new macro-operators are generated, enhance the domain model and go to step 1 Generate plans by solving training problem instances with the enhanced domain model Eliminate macro-operators that are underrepresented in the plans, i.e., their number is below $`\nu_2`$ Learn and apply Outer Entanglements on the remaining macro-operators

</div>

</div>

Compound CSMs are composed from primitive actions/operators as well as other CSMs (see Definition <a href="#def:compound" data-reference-type="ref" data-reference="def:compound">1</a>). That said, compound CSMs can be constructed from simpler CSMs. The consequence of Proposition <a href="#prop:multilock" data-reference-type="ref" data-reference="prop:multilock">1</a> is that we can incrementally build any “interesting” SpMl CSM[^3] by repeatedly using the algorithm for identifying SpSl CSMs (Algorithm <a href="#alg:csm" data-reference-type="ref" data-reference="alg:csm">[alg:csm]</a>). Analogously, the consequence of Proposition <a href="#prop:multiphased" data-reference-type="ref" data-reference="prop:multiphased">1</a> is that we can incrementally build any “interesting” MpSl CSM with a balanced lock. Consequently, we can incrementally build any “interesting” MpMl CSM with balanced multi-phased locks.

To summarise the procedure for incrementally generating compound CSMs as in Algorithm <a href="#alg:compound" data-reference-type="ref" data-reference="alg:compound">[alg:compound]</a>, SpSl CSMs are initially learned by Algorithm <a href="#alg:csm" data-reference-type="ref" data-reference="alg:csm">[alg:csm]</a>, then these CSMs are encoded into the domain model as ordinary operators, then Algorithm <a href="#alg:csm" data-reference-type="ref" data-reference="alg:csm">[alg:csm]</a> is applied again to learn compound CSMs, which if generated are also encoded into the domain model, and the process continues until no new (compound) CSMs are generated. At the end, underrepresented CSMs are eliminated and Outer Entanglements applied on the remaining CSMs in the same way as the SpSl CSM generation procedure does in Algorithm <a href="#alg:spsl" data-reference-type="ref" data-reference="alg:spsl">[alg:spsl]</a>.

Technically, in each iteration of the compound CSM learning method, we move up in CSM hierarchy. Initially, we can identify only SpSl CSMs. Note that SpSl CSMs might not be necessarily primitive, i.e., even a SpSl CSM might strictly incorporate another CSM. In our Storage example (see Figure <a href="#fig:storage" data-reference-type="ref" data-reference="fig:storage">1</a>), we can initially learn primitive SpSl CSMs – <span class="sans-serif">go_to_transit-lift-go_back</span> and <span class="sans-serif">lift-go_back-drop</span>. In the second iteration, we can learn SpMl CSM – <span class="sans-serif">go_to_transit-lift-go_back-drop</span>.

Besides generating “interesting” complex CSMs, the incremental method for generating compound macros has two practical benefits. One benefit is about being more robust to noise in training plans. Shorter macros can be identified more easily. For longer macros the issue is that, besides higher “chance” for noise to prevent identifying such macros, longer macros are (much) less frequent despite being possibly (very) useful. Hence, it is more likely that trying to identify more complex CSM at once might fail due to noise in training plans. The other, perhaps not so obvious, benefit is in keeping the number of candidate macros reasonably low. If we generate all possible CSMs (including the complex ones) at once, the number of macros might be (very) high. Since between different CSMs there will be a lot of overlaps (a simple example of overlaps can be seen in the Storage domain), only a small number of candidate CSMs will be useful. However, with a large number of complex CSMs even training tasks might be difficult to solve for planners and hence step 4 of Algorithm <a href="#alg:compound" data-reference-type="ref" data-reference="alg:compound">[alg:compound]</a> would have likely failed in some occasions.

## Aggressive Approach

Adding sound macro-operators into a domain model does not compromise completeness. On the other hand, the size of (grounded) representation can considerably grow as macros often have more instances than ordinary operators, due to a larger number of arguments. Consequently, planners might suffer with increased memory requirements and with extra burden in pre-processing.

To mitigate such an issue, original operators that are effectively replaced by macros can be removed from the domain model. CSMs have a good potential to replace original operators that operate with particular resources because the activities these macros represent have to be usually performed either as whole or not at all. For example, in a variant of the Transport domain, where all locations are connected with each other, a CSM <span class="sans-serif">pick-drive-drop</span> replaces original operators <span class="sans-serif">pick</span> and <span class="sans-serif">drop</span> (unless some truck initially carries some package or it is required that some truck carries a package in the goal).

The aggressive version of our CSM approach consists of the following steps:

1.  Generate CSMs (simple or compound) and add them into the domain model.

2.  Remove the first and the last operators of each CSM (i.e., lockers and releasers) from the domain model.

3.  Generate plans for the training problem instances with the modified domain model.

4.  If some task cannot be solved, then fail (removed original operators are necessary).

5.  Otherwise analyse the plans and eventually remove also those operators whose instances are never used in these plans.

The aggressive approach can compromise completeness as it can remove original operators that might be necessary to solve some (non-training) tasks. On the other hand, by removing original operators the aggressive approach can (sometimes considerably) reduce the size of the representation, and prune the search space. In the above Transport example, removing the <span class="sans-serif">pick</span> and <span class="sans-serif">drop</span> operators prunes out states in which a package is inside a truck and thus considerably reduces the size of (grounded) representation. The risk of making a task unsolvable can be alleviated by incorporating aggressive approaches into portfolios containing conservative components (e.g., the original model, a model with macros but containing all original operators).

# Experimental Evaluation

This experimental analysis aims at: (i) assessing the capabilities of the introduced approaches to extend domain models with CSMs that can improve the performance of domain-independent planning engines; (ii) comparing the performance gap between the complete and incomplete (aggressive) CSMs, and (iii) comparing the proposed CSMs with state-of-the-art techniques, MUM (Chrpa et al. 2014) and BloMa (Chrpa and Siddiqui 2015).

## Benchmarks and Planning Engines

We considered a range of well-known benchmark domains from both deterministic and learning tracks of IPCs. In particular: Elevators, Floortile, GED, Hiking, Termes, and Transport from the deterministic track of IPCs 2011, 2014 and 2018, and Barman, Blocksworld (Bw), Depots, Gold Miner (Gold), Gripper, Matching-Bw, Rovers, Sokoban, and Thoughtful from the learning track of IPCs 2008 and 2011. We have also considered the Storage domain from IPC 2006, that was used for evaluating the BloMa technique (Chrpa and Siddiqui 2015). We did not include in the experimental analysis domains from the aforementioned competitions, where no CSMs were generated, and domains that include unsupported ADL features (we partially support only negative preconditions). Note that we modified the Transport domain such that the <span class="sans-serif">Drive</span> action has constant cost of $`20`$ since our implementation does not fully support cost increase by numeric fluents.

As testing instances, for each domain we used those exploited in IPCs. There are 20 instances for the domains included in the deterministic tracks (except Storage), and 30 instances for the learning track benchmarks and Storage.

We selected 8 state-of-the-art planning engines, according to their results in the IPCs while considering a diverse range of planning techniques they leverage, namely: *FF* (Hoffmann and Nebel 2001), *LAMA* (Richter and Westphal 2010), *Probe* (Lipovetzky, Ramirez, et al. 2014), *MpC* (Rintanen 2014), *Mercury* (Katz and Hoffmann 2014), *Yahsp3* (Vidal 2014), *FDSS 2018* (Seipp and Röger 2018) and *Dual BFWS* (Lipovetzky et al. 2018). We aimed at including planning engines exploiting very different planning techniques, to better capture the impact of the generated macros on a wide range of approaches.

## Evaluation Metrics

Three metrics were used to evaluate planners’ performance, namely *coverage* (number of solved problems), *PAR10 score* and *IPC quality score*. For each testing task a time limit of 900 seconds and a memory limit of 4 GB is applied (as in the learning tracks of IPCs). All the experiments were conducted on Intel Xeon E5-2620 v4 2.10 GHz with 32GB RAM.

Penalised Average Runtime (PAR10) score is a metric usually exploited in machine learning and algorithm configuration techniques. This metric trades off coverage and runtime for solved problems: if a planner $`p`$ solves a problem instance $`\Pi`$ in time $`t\leq T`$ ($`T=900`$s in our case), then $`\text{\textit{PAR10}}(p,\Pi)=t`$, otherwise $`\text{\textit{PAR10}}(p,\Pi)=10T`$ (i.e., $`9000`$s in our case).

IPC quality score is defined as in the learning track of IPC-7 (Coles et al. 2012). For an encoding $`e`$ of a problem instance $`\Pi`$, *IPC*$`(\Pi,e)`$ is 0 if $`\Pi`$ is unsolved in $`e`$, and $`(m^*_{\Pi}/m_{\Pi,e}))`$, where $`m_{\Pi,e}`$ is the cost of the plan of $`\Pi`$ in $`e`$ and $`m^*_{\Pi}`$ is the minimum cost of the plan of $`\Pi`$ in any considered encodings, otherwise.

## Learning

Similarly to other macro learning techniques (Chrpa et al. 2014; Chrpa and Siddiqui 2015), we considered 6 training tasks per each domain such that their plan length was mostly within 30-80 actions[^4]. One training plan was considered per training task.

For each individual domain, out of all considered planners, a planner which generates best quality training plans, i.e., the minimum sum of the lengths of the plans or the minimum sum of the costs of the plans (depending whether action costs are/not considered), is selected to generate training plans for that domain. This methodology, used also by BloMa (Chrpa and Siddiqui 2015), follows an intuition that good quality training plans yield to most promising knowledge for all planners rather than when each planner generates training plans for itself, which has been empirically verified in the recent work (Chrpa and Vallati 2019).

The thresholds for underrepresented macros, $`\nu_1`$ and $`\nu_2`$ (see Algorithms <a href="#alg:csm" data-reference-type="ref" data-reference="alg:csm">[alg:csm]</a>,<a href="#alg:spsl" data-reference-type="ref" data-reference="alg:spsl">[alg:spsl]</a> and <a href="#alg:compound" data-reference-type="ref" data-reference="alg:compound">[alg:compound]</a>) were set according to results of preliminary experiments. In particular, $`\nu_1`$ was set to maximum of $`1/2`$ of the number of the training tasks and $`1/3`$ occurrences of the most frequent macro, while $`\nu_2`$ was set to the number of training tasks. The thresholds are set more conservatively than in the BloMa approach (Chrpa and Siddiqui 2015) as CSMs are more “focused”. The number of occurrences of the most frequent macro identified in training plans indicates how many times a useful macro should occur. Setting the $`\nu_1`$ threshold to $`1/3`$ of the occurrences of the most frequent macro turned up to be a reasonable compromise (note that BloMa considered the threshold of $`1/2`$ of the occurrences of the most frequent macro). In Floortile, for example, the most frequent macro has $`108`$ occurrences while the second most frequent macro has $`23`$ occurrences (there were $`29`$ detected macros in total). Although out of these $`29`$ macros only $`16`$ passed the lower threshold, i.e., $`1/2`$ of the training tasks, they still possessed considerable burden for the planning process. The $`\nu_1`$ threshold, however, eliminated all the identified macros, except the most frequent one, which had improved the planning process (especially, in the aggressive version). The lower threshold of $`\nu_1`$, that is, $`1/2`$ of the number of the training tasks is very conservative, on the other hand, it can still effectively filter out useless macros that occur once or twice and rather than general knowledge they reflect peculiarities of individual training plans. On the other hand, such a low threshold allows to consider possibly useful macros. A good example can be found in the Hiking domain, where one useful macro has initially only $`4`$ occurrences (the most frequent macro has $`7`$). Note that that macro after generating training plans with macros (step 3 in Algorithm <a href="#alg:spsl" data-reference-type="ref" data-reference="alg:spsl">[alg:spsl]</a>) occurred $`12`$ times in the (macro-enhanced) training plans and hence the macro passed the $`\nu_2`$ threshold. That threshold ($`\nu_2`$) ensures that there is at least one macro per training problem in average which has shown to be reasonable as it eliminates possibly useless macros but conservative enough to keep more complex (often compound) macros that are useful but not that frequent.

The learning process usually took at most several seconds with some notable exceptions such as compound CSM generation in Sokoban and Transport, where the learning process took more than 10 minutes. Also, in Hiking during compound CSM generation the planner (FF) crashed (buffer overflow) in Step 4 of Algorithm <a href="#alg:compound" data-reference-type="ref" data-reference="alg:compound">[alg:compound]</a>. Note that the plan generation is the most computationally expensive part of the learning process, and can be done offline – so it does not have any impact on the performance of the planning engines that are going to exploit generated macros[^5].

## Complete (Conservative) Approaches

Table <a href="#tab:scm_full_st_avg" data-reference-type="ref" data-reference="tab:scm_full_st_avg">1</a> gives an overview of the average performance achieved by the considered planning engines on the selected benchmarks, when using the original domain model (O) or the models extended with the learnt CSMs. In particular, extended with simple CSMs with (C) and without argument limit (nC), i.e., whether the extra argument check on Line 8 of Algorithm <a href="#alg:csm" data-reference-type="ref" data-reference="alg:csm">[alg:csm]</a> is enabled or not, and compound CSMs with (cC) and without argument limit (ncC). Detailed results, showing planning engine by domain performance, are provided in Appendix <a href="#sec:app-complete" data-reference-type="ref" data-reference="sec:app-complete">9.1</a>.

Considering the coverage results shown in Table <a href="#tab:scm_full_st_avg" data-reference-type="ref" data-reference="tab:scm_full_st_avg">1</a>, it is easy to notice that the use of models extended with CSMs can usually considerably improve the performance of domain-independent planning engines. Only in four domains, namely Termes, Transport, Gold-miner and Thoughtful, the use of macros leads to a slight underperformance when compared to the original domain model. The only case in which the use of macros is significantly reducing the solving capabilities of planning engines is in Transport, when compound CSMs without argument limits are used: learnt macros have a very large number of instances, that makes basically impossible to solve any instance due to its grounded size. Overall, CSMs have a very beneficial impact on planners’ performance on the considered benchmarks.

Imposing argument limits for macros is not new (Botea et al. 2005; Chrpa 2010b) and the rationale behind it is to avoid generating macros with a possibly huge number of instances. Hence it is not a big surprise that CSMs do often perform better with argument limit than without it (it is more apparent for compound CSMs, especially in the Transport domain). However, there are some exceptions to the rule. One example is the GED domain. By lifting the argument limit constraint, we are able to learn a useful CSM which captures genome cutting and splicing (in this order). On top of that, arguments of that macro are strongly intertwined by learnt entanglements and hence such a macro despite having extra arguments has only a few instances. Another example, where lifting the argument limit constraint was beneficial, concerns the Hiking domain, where a useful compound CSM was generated. The macro, assembled from $`12`$ primitive operators, captures the activity of transporting and setting up a tent in a hikers’ walking destination, performing the walk and returning the tent back to its former place. Contrary to the GED macro, arguments of the Hiking macro are only loosely intertwined. Hence, the number of instances of the Hiking macro is relatively large (about 45% of the number of instances of the original operators). Yet, such a drawback of the macro is outweighed by its length and by its (very) frequent use in plans.

Table <a href="#tab:scm_full_st_avg" data-reference-type="ref" data-reference="tab:scm_full_st_avg">1</a> also shows PAR10 and IPC quality results. The use of models enhanced with macros is usually reflected in better PAR10 score; this comes as no surprise, since PAR10 mixes runtime and coverage – that are exactly the aspects that macros aim at improving. With regards to IPC quality, that measures a trade-off between quality of generated plans and coverage, we can see that the use of macros does not have a detrimental impact on the quality of generated plans: this can be better observed in domains where coverage is similar, like Thoughtful and Storage.

With regards to the generated CSMs, Table <a href="#tab:type_csm" data-reference-type="ref" data-reference="tab:type_csm">2</a> provides an overview of the extracted set of macros, in terms of the number of CSMs per type and equality of learnt macro sets among the different approaches (where applicable). As it is apparent, in many of the considered benchmarks, the macro sets are identical: this is partially due to the structure of the domain models that might allow only some specific kinds of CSMs. Regarding types of SpSl CSMs (or simple CSMs, in other words) we can observe that Trivial CSMs considerably improve planners’ performance in Bw and Matching-Bw domains. In other domains, where Trivial CSMs were generated the performance difference (with respect to the original domains) is negligible. For the Using CSMs, we can observe a great performance improvement in Barman while, in contrary, decrease of performance in Termes. Similarly, Gluing CSMs work very well in Gripper but underperform in Transport. With regards to complex CSMs, we can observe that MpMl CSMs perform very well in Hiking and Barman while the use of MpSl CSMs in Termes and Transport leads to (considerable) performance decrease. These domains are, however, the only domains in which MpMl or MpSl CSMs were generated and thus the observations we made here are inconclusive in general. Regarding SpMl CSMs we observed an increase of performance in Rovers and Storage while in Termes the performance was worse. In summary, there does not seem to be any (significant) correlation between the type of CSMs and its effect on planners’ performance.

<table id="tab:scm_full_st_avg">
<caption>Average Results: (O)riginal models with CSM enhanced models, namely CSMs with (C) and without argument limit (nC). Compound CSMs with (cC) and without argument limit (ncC). Totals do not include GED and Hiking domains, for which some set of macros were not generated. Top part of the table shows results on deterministic benchmarks, excl. Storage (20 instances per domain), bottom on learning, incl. Storage (30). Coloured cells indicate best performance for the corresponding metric. </caption>
<thead>
<tr>
<th style="text-align: left;"></th>
<th colspan="5" style="text-align: center;"><strong>Coverage</strong></th>
<th colspan="5" style="text-align: center;"><strong>PAR10</strong></th>
<th colspan="5" style="text-align: center;"><strong>IPC quality</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>2-16</span> Domain</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">nC</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;">ncC</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">nC</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;">ncC</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">nC</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;">ncC</td>
</tr>
<tr>
<td style="text-align: left;">Elevators</td>
<td style="text-align: center;">16.8</td>
<td style="text-align: center;">19.4</td>
<td style="text-align: center;">19.4</td>
<td style="text-align: center;">18.5</td>
<td style="text-align: center;">18.5</td>
<td style="text-align: center;">1494.8</td>
<td style="text-align: center;">299.2</td>
<td style="text-align: center;">300.6</td>
<td style="text-align: center;">713.6</td>
<td style="text-align: center;">703.3</td>
<td style="text-align: center;">15.3</td>
<td style="text-align: center;">16.6</td>
<td style="text-align: center;">16.6</td>
<td style="text-align: center;">14.6</td>
<td style="text-align: center;">14.6</td>
</tr>
<tr>
<td style="text-align: left;">Floortile</td>
<td style="text-align: center;">8.4</td>
<td style="text-align: center;">8.5</td>
<td style="text-align: center;">8.5</td>
<td style="text-align: center;">8.5</td>
<td style="text-align: center;">8.5</td>
<td style="text-align: center;">5251.2</td>
<td style="text-align: center;">5192.2</td>
<td style="text-align: center;">5190.8</td>
<td style="text-align: center;">5191.2</td>
<td style="text-align: center;">5189.7</td>
<td style="text-align: center;">8.4</td>
<td style="text-align: center;">6.4</td>
<td style="text-align: center;">6.4</td>
<td style="text-align: center;">6.4</td>
<td style="text-align: center;">6.4</td>
</tr>
<tr>
<td style="text-align: left;">GED</td>
<td style="text-align: center;">13.8</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">15.6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">15.6</td>
<td style="text-align: center;">2830.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1984.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1984.4</td>
<td style="text-align: center;">12.4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">14.5</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">14.5</td>
</tr>
<tr>
<td style="text-align: left;">Hiking</td>
<td style="text-align: center;">13.5</td>
<td style="text-align: center;">17.0</td>
<td style="text-align: center;">13.3</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17.8</td>
<td style="text-align: center;">3000.8</td>
<td style="text-align: center;">1382.3</td>
<td style="text-align: center;">3107.9</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1034.1</td>
<td style="text-align: center;">12.4</td>
<td style="text-align: center;">12.2</td>
<td style="text-align: center;">9.4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">11.4</td>
</tr>
<tr>
<td style="text-align: left;">Termes</td>
<td style="text-align: center;">6.0</td>
<td style="text-align: center;">5.3</td>
<td style="text-align: center;">5.5</td>
<td style="text-align: center;">5.0</td>
<td style="text-align: center;">3.6</td>
<td style="text-align: center;">6320.3</td>
<td style="text-align: center;">6669.4</td>
<td style="text-align: center;">6542.5</td>
<td style="text-align: center;">6787.6</td>
<td style="text-align: center;">7380.4</td>
<td style="text-align: center;">5.3</td>
<td style="text-align: center;">4.4</td>
<td style="text-align: center;">4.7</td>
<td style="text-align: center;">3.5</td>
<td style="text-align: center;">2.6</td>
</tr>
<tr>
<td style="text-align: left;">Transport</td>
<td style="text-align: center;">14.1</td>
<td style="text-align: center;">10.3</td>
<td style="text-align: center;">11.6</td>
<td style="text-align: center;">10.1</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">2697.6</td>
<td style="text-align: center;">4464.6</td>
<td style="text-align: center;">3858.1</td>
<td style="text-align: center;">4521.1</td>
<td style="text-align: center;">9000.0</td>
<td style="text-align: center;">12.7</td>
<td style="text-align: center;">8.9</td>
<td style="text-align: center;">10.1</td>
<td style="text-align: center;">8.9</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">Barman</td>
<td style="text-align: center;">7.1</td>
<td style="text-align: center;">21.9</td>
<td style="text-align: center;">22.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">6918.8</td>
<td style="text-align: center;">2521.0</td>
<td style="text-align: center;">2509.7</td>
<td style="text-align: center;">47.7</td>
<td style="text-align: center;">42.3</td>
<td style="text-align: center;">5.6</td>
<td style="text-align: center;">21.1</td>
<td style="text-align: center;">21.3</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">Bw</td>
<td style="text-align: center;">16.4</td>
<td style="text-align: center;">22.6</td>
<td style="text-align: center;">22.6</td>
<td style="text-align: center;">22.9</td>
<td style="text-align: center;">22.6</td>
<td style="text-align: center;">4137.1</td>
<td style="text-align: center;">2261.1</td>
<td style="text-align: center;">2268.3</td>
<td style="text-align: center;">2188.9</td>
<td style="text-align: center;">2268.8</td>
<td style="text-align: center;">11.7</td>
<td style="text-align: center;">21.3</td>
<td style="text-align: center;">21.3</td>
<td style="text-align: center;">21.4</td>
<td style="text-align: center;">21.3</td>
</tr>
<tr>
<td style="text-align: left;">Depots</td>
<td style="text-align: center;">10.9</td>
<td style="text-align: center;">11.8</td>
<td style="text-align: center;">11.8</td>
<td style="text-align: center;">11.8</td>
<td style="text-align: center;">11.9</td>
<td style="text-align: center;">5833.0</td>
<td style="text-align: center;">5535.0</td>
<td style="text-align: center;">5535.1</td>
<td style="text-align: center;">5538.3</td>
<td style="text-align: center;">5501.1</td>
<td style="text-align: center;">9.7</td>
<td style="text-align: center;">11.3</td>
<td style="text-align: center;">11.3</td>
<td style="text-align: center;">11.3</td>
<td style="text-align: center;">11.4</td>
</tr>
<tr>
<td style="text-align: left;">Gold</td>
<td style="text-align: center;">29.8</td>
<td style="text-align: center;">28.6</td>
<td style="text-align: center;">29.5</td>
<td style="text-align: center;">28.6</td>
<td style="text-align: center;">29.5</td>
<td style="text-align: center;">77.8</td>
<td style="text-align: center;">433.0</td>
<td style="text-align: center;">158.0</td>
<td style="text-align: center;">433.0</td>
<td style="text-align: center;">158.1</td>
<td style="text-align: center;">26.2</td>
<td style="text-align: center;">24.0</td>
<td style="text-align: center;">22.9</td>
<td style="text-align: center;">24.0</td>
<td style="text-align: center;">22.9</td>
</tr>
<tr>
<td style="text-align: left;">Gripper</td>
<td style="text-align: center;">0.9</td>
<td style="text-align: center;">11.1</td>
<td style="text-align: center;">11.0</td>
<td style="text-align: center;">11.0</td>
<td style="text-align: center;">11.0</td>
<td style="text-align: center;">8753.6</td>
<td style="text-align: center;">5706.3</td>
<td style="text-align: center;">5746.3</td>
<td style="text-align: center;">5746.1</td>
<td style="text-align: center;">5746.5</td>
<td style="text-align: center;">0.8</td>
<td style="text-align: center;">11.1</td>
<td style="text-align: center;">11.0</td>
<td style="text-align: center;">11.0</td>
<td style="text-align: center;">11.0</td>
</tr>
<tr>
<td style="text-align: left;">Match-Bw</td>
<td style="text-align: center;">15.6</td>
<td style="text-align: center;">27.0</td>
<td style="text-align: center;">27.0</td>
<td style="text-align: center;">27.0</td>
<td style="text-align: center;">27.0</td>
<td style="text-align: center;">4330.9</td>
<td style="text-align: center;">914.7</td>
<td style="text-align: center;">914.3</td>
<td style="text-align: center;">914.1</td>
<td style="text-align: center;">914.9</td>
<td style="text-align: center;">13.0</td>
<td style="text-align: center;">26.3</td>
<td style="text-align: center;">26.3</td>
<td style="text-align: center;">26.3</td>
<td style="text-align: center;">26.3</td>
</tr>
<tr>
<td style="text-align: left;">Rovers</td>
<td style="text-align: center;">23.3</td>
<td style="text-align: center;">24.3</td>
<td style="text-align: center;">24.1</td>
<td style="text-align: center;">24.3</td>
<td style="text-align: center;">24.0</td>
<td style="text-align: center;">2193.9</td>
<td style="text-align: center;">1902.6</td>
<td style="text-align: center;">1946.0</td>
<td style="text-align: center;">1910.8</td>
<td style="text-align: center;">1974.1</td>
<td style="text-align: center;">22.6</td>
<td style="text-align: center;">23.4</td>
<td style="text-align: center;">23.3</td>
<td style="text-align: center;">23.7</td>
<td style="text-align: center;">23.4</td>
</tr>
<tr>
<td style="text-align: left;">Sokoban</td>
<td style="text-align: center;">25.5</td>
<td style="text-align: center;">27.0</td>
<td style="text-align: center;">23.9</td>
<td style="text-align: center;">26.8</td>
<td style="text-align: center;">23.9</td>
<td style="text-align: center;">1373.7</td>
<td style="text-align: center;">935.8</td>
<td style="text-align: center;">1963.7</td>
<td style="text-align: center;">1004.5</td>
<td style="text-align: center;">1963.3</td>
<td style="text-align: center;">23.0</td>
<td style="text-align: center;">23.8</td>
<td style="text-align: center;">20.3</td>
<td style="text-align: center;">23.5</td>
<td style="text-align: center;">20.3</td>
</tr>
<tr>
<td style="text-align: left;">Storage</td>
<td style="text-align: center;">22.8</td>
<td style="text-align: center;">22.1</td>
<td style="text-align: center;">22.1</td>
<td style="text-align: center;">23.1</td>
<td style="text-align: center;">23.1</td>
<td style="text-align: center;">3272.5</td>
<td style="text-align: center;">3559.1</td>
<td style="text-align: center;">3559.1</td>
<td style="text-align: center;">3125.9</td>
<td style="text-align: center;">3124.5</td>
<td style="text-align: center;">20.2</td>
<td style="text-align: center;">20.2</td>
<td style="text-align: center;">20.2</td>
<td style="text-align: center;">21.7</td>
<td style="text-align: center;">21.7</td>
</tr>
<tr>
<td style="text-align: left;">Thoughtful</td>
<td style="text-align: center;">19.0</td>
<td style="text-align: center;">18.6</td>
<td style="text-align: center;">18.6</td>
<td style="text-align: center;">18.6</td>
<td style="text-align: center;">18.6</td>
<td style="text-align: center;">3305.5</td>
<td style="text-align: center;">3420.8</td>
<td style="text-align: center;">3421.1</td>
<td style="text-align: center;">3422.2</td>
<td style="text-align: center;">3422.2</td>
<td style="text-align: center;">18.3</td>
<td style="text-align: center;">18.0</td>
<td style="text-align: center;">18.0</td>
<td style="text-align: center;">18.0</td>
<td style="text-align: center;">18.0</td>
</tr>
<tr>
<td style="text-align: left;">Overall</td>
<td style="text-align: center;">13.5</td>
<td style="text-align: center;">16.2</td>
<td style="text-align: center;">16.1</td>
<td style="text-align: center;">16.6</td>
<td style="text-align: center;">15.8</td>
<td style="text-align: center;">3497.5</td>
<td style="text-align: center;">2738.4</td>
<td style="text-align: center;">2744.6</td>
<td style="text-align: center;">2596.9</td>
<td style="text-align: center;">2961.8</td>
<td style="text-align: center;">12.1</td>
<td style="text-align: center;">14.8</td>
<td style="text-align: center;">14.6</td>
<td style="text-align: center;">15.3</td>
<td style="text-align: center;">14.4</td>
</tr>
</tbody>
</table>

<table id="tab:type_csm">
<caption>Numbers of generated macros per type. NL represents “no argument limit”. N/A represents “no macro generated”. The set name in the row (e.g. Simple CSM) represents that the given set is the same as the one stated. <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msup><mi></mi><mo>*</mo></msup><annotation encoding="application/x-tex">^\ast</annotation></semantics></math> means that the given set differs from the stated one by outer entanglements.</caption>
<tbody>
<tr>
<td style="text-align: left;"></td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
<td colspan="4" style="text-align: center;">Simple CSM (NL)</td>
<td colspan="4" style="text-align: center;">Compound CSM</td>
<td colspan="4" style="text-align: center;">Compound CSM (NL)</td>
</tr>
<tr>
<td style="text-align: left;">Domain</td>
<td style="text-align: center;">Triv</td>
<td style="text-align: center;">Use</td>
<td style="text-align: center;">Glu</td>
<td style="text-align: center;">Full</td>
<td style="text-align: center;">Triv</td>
<td style="text-align: center;">Use</td>
<td style="text-align: center;">Glu</td>
<td style="text-align: center;">Full</td>
<td style="text-align: center;">SpSl</td>
<td style="text-align: center;">SpMl</td>
<td style="text-align: center;">MpSl</td>
<td style="text-align: center;">MpMl</td>
<td style="text-align: center;">SpSl</td>
<td style="text-align: center;">SpMl</td>
<td style="text-align: center;">MpSl</td>
<td style="text-align: center;">MpMl</td>
</tr>
<tr>
<td style="text-align: left;">Elevators</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
<td colspan="4" style="text-align: center;">Simple CSM<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msup><mi></mi><mo>*</mo></msup><annotation encoding="application/x-tex">^\ast</annotation></semantics></math></td>
<td colspan="4" style="text-align: center;">Simple CSM<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msup><mi></mi><mo>*</mo></msup><annotation encoding="application/x-tex">^\ast</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;">Floortile</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
</tr>
<tr>
<td style="text-align: left;">GED</td>
<td colspan="4" style="text-align: center;">N/A</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td colspan="4" style="text-align: center;">N/A</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
</tr>
<tr>
<td style="text-align: left;">Hiking</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">2</td>
<td colspan="4" style="text-align: center;">N/A</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: left;">Storage</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td colspan="4" style="text-align: center;">Compound CSM</td>
</tr>
<tr>
<td style="text-align: left;">Termes</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">3</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
</tr>
<tr>
<td style="text-align: left;">Transport</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">0</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
</tr>
<tr>
<td style="text-align: left;">Barman</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td colspan="4" style="text-align: center;">Compound CSM</td>
</tr>
<tr>
<td style="text-align: left;">Bw</td>
<td style="text-align: center;">3</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
</tr>
<tr>
<td style="text-align: left;">Depots</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
</tr>
<tr>
<td style="text-align: left;">Gold</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
<td colspan="4" style="text-align: center;">Simple CSM (NL)</td>
</tr>
<tr>
<td style="text-align: left;">Gripper</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
</tr>
<tr>
<td style="text-align: left;">Matching-Bw</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
</tr>
<tr>
<td style="text-align: left;">Rovers</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td colspan="4" style="text-align: center;">Compound CSM</td>
</tr>
<tr>
<td style="text-align: left;">Sokoban</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
<td colspan="4" style="text-align: center;">Simple CSM (NL)</td>
</tr>
<tr>
<td style="text-align: left;">Thoughtful</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
<td colspan="4" style="text-align: center;">Simple CSM</td>
</tr>
</tbody>
</table>

Table <a href="#tab:coverageDetail" data-reference-type="ref" data-reference="tab:coverageDetail">3</a> shows how the coverage performance of the considered planning engines are affected by the use of domain models enhanced by CSMs and Compound CSMs. For both set of macros, we considered the version with argument limit as, according to Table <a href="#tab:scm_full_st_avg" data-reference-type="ref" data-reference="tab:scm_full_st_avg">1</a>, they allow to deliver the best overall performance. The coverage results confirm that the generated macros are usually beneficial for the planning engines in the majority of the benchmark domains. Interestingly, the impact of macros seems to be more related to the domain model structure, rather than on the specific characteristics of planning engines. In benchmark domains where macros are beneficial, the improvement is usually noticeable for most (all) of the planning engines. As previously discussed, in four domains, namely Termes, Transport, Gold-miner and Thoughtful, the use of macros leads to a slight underperformance when compared to the original domain model.

<table id="tab:coverageDetail">
<caption>Coverage Results: (O)riginal models, CSMs with argument limit (C), Compound CSMs with argument limit (cC). GED domain is omitted since no macros for those sets were generated. First row of the table shows results on deterministic benchmarks; the other rows shows results on learning benchmarks. Coloured cells indicate best performance. </caption>
<thead>
<tr>
<th colspan="4" style="text-align: center;"><strong>Elevators</strong></th>
<th style="text-align: center;"></th>
<th colspan="4" style="text-align: center;"><strong>Floortile</strong></th>
<th style="text-align: center;"></th>
<th colspan="4" style="text-align: center;"><strong>Hiking</strong></th>
<th style="text-align: center;"></th>
<th colspan="4" style="text-align: center;"><strong>Transport</strong></th>
<th style="text-align: center;"></th>
<th colspan="4" style="text-align: center;"><strong>Termes</strong></th>
<th style="text-align: center;"></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;"></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;"></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;"></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;"></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">FF</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FF</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FF</td>
<td style="text-align: center;">9</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FF</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FF</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">LAMA</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">LAMA</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">LAMA</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">LAMA</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">LAMA</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">MpC</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">MpC</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">MpC</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">MpC</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">Mercury</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Mercury</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Mercury</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">mMrcury</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Mercury</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">9</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">Yahsp</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Yahsp</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Yahsp</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Yahsp</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Yahsp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">3</td>
<td style="text-align: center;">3</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">9</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td colspan="4" style="text-align: center;"><strong>Barman</strong></td>
<td style="text-align: center;"></td>
<td colspan="4" style="text-align: center;"><strong>Bw</strong></td>
<td style="text-align: center;"></td>
<td colspan="4" style="text-align: center;"><strong>Depots</strong></td>
<td style="text-align: center;"></td>
<td colspan="4" style="text-align: center;"><strong>Gold</strong></td>
<td style="text-align: center;"></td>
<td colspan="4" style="text-align: center;"><strong>Gripper</strong></td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;"></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;"></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;"></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;"></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">FF</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FF</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FF</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FF</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FF</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">LAMA</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">LAMA</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">LAMA</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">LAMA</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">LAMA</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">MpC</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">MpC</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">MpC</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">MpC</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">MpC</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">Mercury</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Mercury</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Mercury</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Mercury</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Mercury</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">Yahsp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Yahsp</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Yahsp</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Yahsp</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Yahsp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">3</td>
<td style="text-align: center;">3</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">24</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td colspan="4" style="text-align: center;"><strong>Matching-Bw</strong></td>
<td style="text-align: center;"></td>
<td colspan="4" style="text-align: center;"><strong>Rovers</strong></td>
<td style="text-align: center;"></td>
<td colspan="4" style="text-align: center;"><strong>Sokoban</strong></td>
<td style="text-align: center;"></td>
<td colspan="4" style="text-align: center;"><strong>Storage</strong></td>
<td style="text-align: center;"></td>
<td colspan="4" style="text-align: center;"><strong>Thoughtful</strong></td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;"></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;"></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;"></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;"></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">FF</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FF</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FF</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FF</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FF</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">LAMA</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">LAMA</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">LAMA</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">LAMA</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">LAMA</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">MpC</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">MpC</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">MpC</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">MpC</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">MpC</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">Mercury</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Mercury</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Mercury</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">24</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Mercury</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Mercury</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">Yahsp</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Yahsp</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Yahsp</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Yahsp</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">Yahsp</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;"></td>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;"></td>
</tr>
</tbody>
</table>

To give a better overview of the overall performance of the original models and of the models enhanced with macro actions, Figure <a href="#fig:summaries" data-reference-type="ref" data-reference="fig:summaries">2</a> provides a graphical representation of coverage performance. Given a considered planning model, the figure shows, for each domain, the percentage of planning engines that solved few instances ($`< 33\%`$), around half of the instances (between $`33\%`$ and $`66\%`$), and most of the instances ($`> 66\%`$). The figure presents the results achieved by the considered planners running with the original domain models (a), and with the two best CSM enhanced models –as for Table <a href="#tab:scm_full_st_avg" data-reference-type="ref" data-reference="tab:scm_full_st_avg">1</a>: CSMs with argument limit (b), and compound CSMs with argument limit (c). As it is apparent, the enhanced models are generally allowing planning engines to solve a larger number of instances within the allowed CPU-time limit.

<figure id="fig:summaries" data-latex-placement="t">
<figure>
![](figures/original.png)
<figcaption aria-hidden="true"></figcaption>
</figure>
<figure>
![](figures/nc-macros.png)
<figcaption aria-hidden="true"></figcaption>
</figure>
<figure>
![](figures/cc-Macros.png)
<figcaption aria-hidden="true"></figcaption>
</figure>
<figcaption>For each domain, the percentages of planners able to solve: more than 66% (green); between 34 and 66 % (yellow); and less than 33% of the instances (red). (a) using the original domain model, (b) using models reformulated with CSMs with argument limit, and (c) using models reformulated with Compound CSMs with argument limit.</figcaption>
</figure>

As a rule of thumb a macro that is goal achieving and captures frequent and non-trivial activity usually considerably improves planners’ performance. Besides the above GED and Hiking examples, our approach can generate a useful compound CSM in the Barman domain. The macro, assembled from $`14`$ primitive operators, captures the whole process of cocktail preparation, i.e., putting required ingredients into the shaker, shaking the cocktail and cleaning the shaker afterwards for further use. On the flip side, macros that are complex, having a lot of instances and are only occasionally used in plans have usually detrimental effects on planners’ performance. It can be seen, for example, in Sokoban, where one compound CSM involves two move operators in between of two push operators. Such a macro has potentially a lot of instances while it is only occasionally used in plans. In Transport, for the no argument limit compound CSM set, the issue is much more apparent. One potentially problematic macro has four drive operators in between pickup and drop operators. Another potentially problematic macro has four drive operators in between two pickup and two drop operators. Both macros have rather huge number of instances while not being used in plans very often. This highlights one of the weaknesses of the proposed CSMs: they may not work well in domains where the critical sections are of variable length, in terms of actions that are between the locker and the releaser.

### Aggressive (Incomplete) Approaches

Despite the excellent improvements that can be achieved by the complete approaches, as shown in the previous section, one may argue that the aggressive approach presented in Section <a href="#sec:aggressive" data-reference-type="ref" data-reference="sec:aggressive">6.3</a> may further improve the benefits of using CSMs – even though at the cost of compromising completeness. Table <a href="#tab:scm_full_st_avg-agg" data-reference-type="ref" data-reference="tab:scm_full_st_avg-agg">4</a> gives an overview of the average performance achieved by the considered planning engines on the selected benchmarks, when using the original domain model (O) or the models extended with CSMs learnt by using the Aggressive version of the approaches. The table includes only domains in which the aggressive approach could remove original operators without losing solvability of any training task. Detailed results, showing planning engine by domain performance, are provided in Appendix <a href="#sec:app-incomplete" data-reference-type="ref" data-reference="sec:app-incomplete">9.2</a>.

As expected, the use of the aggressive approach can lead to a considerable improvement of planning performance, when compared to the original models with a notable exception of the Transport domain. In most of the cases, the use of the aggressive approach allows the planning engine to solve all the benchmark instances and, noteworthy, each planner managed to solve testing instances in Floortile and Depots in less than $`1`$ second in average (see Appendix <a href="#sec:app-incomplete" data-reference-type="ref" data-reference="sec:app-incomplete">9.2</a> for details). However, we have to emphasise that there is no guarantee about the completeness of such models (besides the training tasks). The aggressive approach can be used together with complete approaches in portfolios. In such a setting, we can benefit from performance boost of the aggressive approach while alleviating the risk of tasks becoming unsolvable as the complete approaches can still solve the task. In its most straightforward implementation, such a portfolio can run for half of the available CPU-time a planning engine on the enhanced domain model, and the remaining half on the original domain model. Considering the results shown for AncC in Table <a href="#tab:scm_full_st_avg-agg" data-reference-type="ref" data-reference="tab:scm_full_st_avg-agg">4</a>, the described portfolio would allow to maintain the excellent performance of planning engines on the vast majority of the benchmark domains, and would also allow planning engines to solve instances from the Transport domain.

<table id="tab:scm_full_st_avg-agg">
<caption>Average Results: Results comparing the (O)riginal models with aggressive CSM enhanced models, namely CSMs with (AC) and without argument limit (AnC). Compound CSMs with (AcC) and without argument limit (AncC). Overall averages do not include Hiking and Transport domains, for which some set of macros were not generated. Top part of the table shows results on deterministic benchmarks (20 instances per domain), bottom on learning (30). Coloured cells indicate best performance for the corresponding metric.</caption>
<thead>
<tr>
<th style="text-align: left;"></th>
<th colspan="5" style="text-align: center;"><strong>Coverage</strong></th>
<th colspan="5" style="text-align: center;"><strong>PAR10</strong></th>
<th colspan="5" style="text-align: center;"><strong>IPC quality</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>2-16</span> Domain</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">AC</td>
<td style="text-align: center;">AnC</td>
<td style="text-align: center;">AcC</td>
<td style="text-align: center;">AncC</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">AC</td>
<td style="text-align: center;">AnC</td>
<td style="text-align: center;">AcC</td>
<td style="text-align: center;">AncC</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">AC</td>
<td style="text-align: center;">AnC</td>
<td style="text-align: center;">AcC</td>
<td style="text-align: center;">AncC</td>
</tr>
<tr>
<td style="text-align: left;">Floortile</td>
<td style="text-align: center;">8.4</td>
<td style="text-align: center;">20.0</td>
<td style="text-align: center;">20.0</td>
<td style="text-align: center;">20.0</td>
<td style="text-align: center;">20.0</td>
<td style="text-align: center;">5251.2</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">8.3</td>
<td style="text-align: center;">18.2</td>
<td style="text-align: center;">18.2</td>
<td style="text-align: center;">18.2</td>
<td style="text-align: center;">18.2</td>
</tr>
<tr>
<td style="text-align: left;">Hiking</td>
<td style="text-align: center;">13.5</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">16.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">3000.8</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1884.4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">12.6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">13.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">Transport</td>
<td style="text-align: center;">14.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">2697.6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000.0</td>
<td style="text-align: center;">14.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">Barman</td>
<td style="text-align: center;">7.1</td>
<td style="text-align: center;">26.4</td>
<td style="text-align: center;">26.4</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">6918.8</td>
<td style="text-align: center;">1100.5</td>
<td style="text-align: center;">1100.1</td>
<td style="text-align: center;">3.5</td>
<td style="text-align: center;">3.3</td>
<td style="text-align: center;">5.6</td>
<td style="text-align: center;">26.4</td>
<td style="text-align: center;">26.4</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">Bw</td>
<td style="text-align: center;">16.4</td>
<td style="text-align: center;">25.6</td>
<td style="text-align: center;">25.6</td>
<td style="text-align: center;">25.6</td>
<td style="text-align: center;">25.6</td>
<td style="text-align: center;">4137.1</td>
<td style="text-align: center;">1324.8</td>
<td style="text-align: center;">1324.9</td>
<td style="text-align: center;">1324.6</td>
<td style="text-align: center;">1324.3</td>
<td style="text-align: center;">12.1</td>
<td style="text-align: center;">24.5</td>
<td style="text-align: center;">24.5</td>
<td style="text-align: center;">24.5</td>
<td style="text-align: center;">24.5</td>
</tr>
<tr>
<td style="text-align: left;">Depots</td>
<td style="text-align: center;">10.9</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">5833.0</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">7.2</td>
<td style="text-align: center;">29.8</td>
<td style="text-align: center;">29.8</td>
<td style="text-align: center;">29.8</td>
<td style="text-align: center;">29.8</td>
</tr>
<tr>
<td style="text-align: left;">Gripper</td>
<td style="text-align: center;">0.9</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">8753.6</td>
<td style="text-align: center;">44.1</td>
<td style="text-align: center;">44.5</td>
<td style="text-align: center;">44.2</td>
<td style="text-align: center;">43.3</td>
<td style="text-align: center;">0.9</td>
<td style="text-align: center;">29.9</td>
<td style="text-align: center;">29.9</td>
<td style="text-align: center;">29.9</td>
<td style="text-align: center;">29.9</td>
</tr>
<tr>
<td style="text-align: left;">Match-Bw</td>
<td style="text-align: center;">15.6</td>
<td style="text-align: center;">28.1</td>
<td style="text-align: center;">28.1</td>
<td style="text-align: center;">28.1</td>
<td style="text-align: center;">28.1</td>
<td style="text-align: center;">4330.9</td>
<td style="text-align: center;">562.5</td>
<td style="text-align: center;">562.5</td>
<td style="text-align: center;">562.5</td>
<td style="text-align: center;">562.5</td>
<td style="text-align: center;">12.3</td>
<td style="text-align: center;">27.5</td>
<td style="text-align: center;">27.5</td>
<td style="text-align: center;">27.5</td>
<td style="text-align: center;">27.5</td>
</tr>
<tr>
<td style="text-align: left;">Overall</td>
<td style="text-align: center;">9.9</td>
<td style="text-align: center;">26.7</td>
<td style="text-align: center;">26.7</td>
<td style="text-align: center;">27.3</td>
<td style="text-align: center;">27.3</td>
<td style="text-align: center;">5870.8</td>
<td style="text-align: center;">505.4</td>
<td style="text-align: center;">505.4</td>
<td style="text-align: center;">322.5</td>
<td style="text-align: center;">322.3</td>
<td style="text-align: center;">7.7</td>
<td style="text-align: center;">26.0</td>
<td style="text-align: center;">26.0</td>
<td style="text-align: center;">26.6</td>
<td style="text-align: center;">26.6</td>
</tr>
</tbody>
</table>

Table <a href="#tab:scm_ag_macro_sets" data-reference-type="ref" data-reference="tab:scm_ag_macro_sets">5</a> shows how the sets generated by the different approaches relate to each other. In most of the cases, the aggressive approaches are generating the same sets of macros; the only difference can be found in the Barman domain.

| Domain      |    AC     |    AnC    |     AcC      |     AncC     |
|:------------|:---------:|:---------:|:------------:|:------------:|
| Floortile   | $`\star`$ | $`\star`$ |  $`\star`$   |  $`\star`$   |
| Hiking      |    \-     | $`\odot`$ |      \-      |      \-      |
| Transport   |    \-     |    \-     |      \-      |  $`\odot`$   |
| Barman      | $`\star`$ | $`\star`$ | $`\diamond`$ | $`\diamond`$ |
| Bw          | $`\star`$ | $`\star`$ |  $`\star`$   |  $`\star`$   |
| Depots      | $`\star`$ | $`\star`$ |  $`\star`$   |  $`\star`$   |
| Gripper     | $`\star`$ | $`\star`$ |  $`\star`$   |  $`\star`$   |
| Matching-Bw | $`\star`$ | $`\star`$ |  $`\star`$   |  $`\star`$   |

Comparison of sets of learned macros by the aggressive version, namely CSMs with (AC) and without argument limit (AnC). Compound CSMs with (AcC) and without argument limit (AncC). For a given domain, sets with the same symbol are identical. {#tab:scm_ag_macro_sets}

### Comparison Against the State of the Art

To contextualise the performance of the proposed complete and incomplete techniques to learn CSMs, this section provides a comparison against the state of the art of techniques for learning macros for classical planning. In this analysis we consider the MUM and the BloMa approaches, that have been shown to consistently generate high quality macros. MUM (Chrpa et al. 2014) is a state-of-the-art chaining macro generation approach (macros are being constructed iteratively), which aims at keeping the number of possible instances of macros at most at the same order of magnitude as the number of instances of primitive operators they are assembled from. BloMa (Chrpa and Siddiqui 2015) generates macros from macro-blocks, which are part of plans that are causally bound (cannot be further deordered). BloMa thus aims at generating longer macros that capture meaningful activities, an analogous philosophy to CSMs. For the comparison, we selected the most promising set of both conservative and aggressive CSMs by considering only the training instances. In domains with more different sets of CSMs, we selected the one having minimum product of the ratios of the number of steps in plans (macros count as one step) and the number of instantiated actions with respect to the original models for the training problem instances. The intuition behind the selection is that minimising the number of steps needed to generate plans as well as the number of actions (instances of both of macros and primitive operators) is usually beneficial for planning engines.

Table <a href="#tab:average-soa" data-reference-type="ref" data-reference="tab:average-soa">6</a> gives an overview of the average performance achieved by the considered planning engines on all the selected benchmarks, when running on the original domain model, the model enhanced by macros learnt using MUM, BloMa, (conservative) CSMs (CS), and aggressive CSMs (ACS). Detailed results, showing planning engine by domain performance, are provided in Appendix <a href="#sec:app-sota" data-reference-type="ref" data-reference="sec:app-sota">9.3</a>. The presented results indicate that ACS is generally the best option in terms of coverage and runtime: it allows planning engines to consistently deliver their best performance. There are, however, two exception to the rule. In Hiking, CS performance are slightly better while, in Transport, ACS “inherited” macros that have way too many instances, which prohibited to solve any problem. With regards to MUM and BloMa, both CS and ACS are usually able to generate macros that better improve the performance of planning engines on average. In some domains, differences are very significant, such as in Hiking, Barman and Matching-Bw. In a few cases, the models enhanced using MUM or BloMa macros allow planning engine to outperform CS and ACS, albeit marginally.

<table id="tab:average-soa">
<caption>Average Results: Results comparing the (O)riginal models with macro enhanced models, namely (M)UM, (B)loMa, CSMs (CS) and the Aggressive CSMs (ACS). “-” indicates that no macros has been learnt by the considered approach. Top part of the table shows results on deterministic benchmarks, excl. Storage (20 instances per domain), bottom on learning, incl. Storage (30). Coloured cells indicate best performance for the corresponding metric.</caption>
<thead>
<tr>
<th style="text-align: left;"></th>
<th colspan="5" style="text-align: center;"><strong>Coverage</strong></th>
<th colspan="5" style="text-align: center;"><strong>PAR10</strong></th>
<th colspan="5" style="text-align: center;"><strong>IPC quality</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>2-16</span> Planner</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">M</td>
<td style="text-align: center;">B</td>
<td style="text-align: center;">CS</td>
<td style="text-align: center;">ACS</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">M</td>
<td style="text-align: center;">B</td>
<td style="text-align: center;">CS</td>
<td style="text-align: center;">ACS</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">M</td>
<td style="text-align: center;">B</td>
<td style="text-align: center;">CS</td>
<td style="text-align: center;">ACS</td>
</tr>
<tr>
<td style="text-align: left;">Elevator</td>
<td style="text-align: center;">16.8</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">16.4</td>
<td style="text-align: center;">19.4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1494.8</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1697.8</td>
<td style="text-align: center;">299.2</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">14.7</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">14.4</td>
<td style="text-align: center;">15.3</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">Floortile</td>
<td style="text-align: center;">8.4</td>
<td style="text-align: center;">8.8</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">8.5</td>
<td style="text-align: center;">20.0</td>
<td style="text-align: center;">5251.2</td>
<td style="text-align: center;">5081.4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">5192.2</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">8.1</td>
<td style="text-align: center;">8.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">6.2</td>
<td style="text-align: center;">18.0</td>
</tr>
<tr>
<td style="text-align: left;">GED</td>
<td style="text-align: center;">13.8</td>
<td style="text-align: center;">13.0</td>
<td style="text-align: center;">15.0</td>
<td style="text-align: center;">15.6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2830.1</td>
<td style="text-align: center;">3172.8</td>
<td style="text-align: center;">2284.8</td>
<td style="text-align: center;">1984.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">11.6</td>
<td style="text-align: center;">11.1</td>
<td style="text-align: center;">9.7</td>
<td style="text-align: center;">13.7</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">Hiking</td>
<td style="text-align: center;">13.5</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">17.8</td>
<td style="text-align: center;">16.0</td>
<td style="text-align: center;">3000.8</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">8887.5</td>
<td style="text-align: center;">1034.1</td>
<td style="text-align: center;">1884.4</td>
<td style="text-align: center;">12.4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">11.6</td>
<td style="text-align: center;">12.5</td>
</tr>
<tr>
<td style="text-align: left;">Termes</td>
<td style="text-align: center;">6.0</td>
<td style="text-align: center;">3.6</td>
<td style="text-align: center;">5.4</td>
<td style="text-align: center;">5.3</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">6320.3</td>
<td style="text-align: center;">7395.0</td>
<td style="text-align: center;">6610.6</td>
<td style="text-align: center;">6669.4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">5.5</td>
<td style="text-align: center;">2.3</td>
<td style="text-align: center;">4.2</td>
<td style="text-align: center;">4.6</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">Transport</td>
<td style="text-align: center;">14.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">13.0</td>
<td style="text-align: center;">11.6</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">2697.6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">3223.1</td>
<td style="text-align: center;">3858.1</td>
<td style="text-align: center;">9000.0</td>
<td style="text-align: center;">13.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">11.4</td>
<td style="text-align: center;">10.3</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">Barman</td>
<td style="text-align: center;">7.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9.9</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">6918.8</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">6169.8</td>
<td style="text-align: center;">49.1</td>
<td style="text-align: center;">3.5</td>
<td style="text-align: center;">5.6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">8.6</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">Bw</td>
<td style="text-align: center;">16.4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">14.9</td>
<td style="text-align: center;">22.9</td>
<td style="text-align: center;">25.6</td>
<td style="text-align: center;">4137.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4588.8</td>
<td style="text-align: center;">2189.8</td>
<td style="text-align: center;">1324.8</td>
<td style="text-align: center;">10.8</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">12.0</td>
<td style="text-align: center;">20.2</td>
<td style="text-align: center;">23.3</td>
</tr>
<tr>
<td style="text-align: left;">Depots</td>
<td style="text-align: center;">10.9</td>
<td style="text-align: center;">11.8</td>
<td style="text-align: center;">12.1</td>
<td style="text-align: center;">11.8</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">5833.0</td>
<td style="text-align: center;">5542.3</td>
<td style="text-align: center;">5424.8</td>
<td style="text-align: center;">5535.0</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">7.2</td>
<td style="text-align: center;">8.2</td>
<td style="text-align: center;">8.3</td>
<td style="text-align: center;">8.2</td>
<td style="text-align: center;">29.7</td>
</tr>
<tr>
<td style="text-align: left;">Gold</td>
<td style="text-align: center;">29.8</td>
<td style="text-align: center;">27.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">29.5</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">77.8</td>
<td style="text-align: center;">910.9</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">158.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">26.0</td>
<td style="text-align: center;">22.6</td>
<td style="text-align: center;">20.9</td>
<td style="text-align: center;">22.5</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">Gripper</td>
<td style="text-align: center;">0.9</td>
<td style="text-align: center;">11.0</td>
<td style="text-align: center;">11.0</td>
<td style="text-align: center;">11.1</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">8753.6</td>
<td style="text-align: center;">5746.9</td>
<td style="text-align: center;">5746.5</td>
<td style="text-align: center;">5706.3</td>
<td style="text-align: center;">44.1</td>
<td style="text-align: center;">0.8</td>
<td style="text-align: center;">11.0</td>
<td style="text-align: center;">11.0</td>
<td style="text-align: center;">11.1</td>
<td style="text-align: center;">29.5</td>
</tr>
<tr>
<td style="text-align: left;">Match-Bw</td>
<td style="text-align: center;">15.6</td>
<td style="text-align: center;">17.5</td>
<td style="text-align: center;">4.6</td>
<td style="text-align: center;">27.0</td>
<td style="text-align: center;">28.1</td>
<td style="text-align: center;">4330.9</td>
<td style="text-align: center;">3764.1</td>
<td style="text-align: center;">7613.5</td>
<td style="text-align: center;">914.7</td>
<td style="text-align: center;">562.5</td>
<td style="text-align: center;">11.8</td>
<td style="text-align: center;">13.9</td>
<td style="text-align: center;">3.6</td>
<td style="text-align: center;">24.0</td>
<td style="text-align: center;">26.7</td>
</tr>
<tr>
<td style="text-align: left;">Rovers</td>
<td style="text-align: center;">23.3</td>
<td style="text-align: center;">20.9</td>
<td style="text-align: center;">20.4</td>
<td style="text-align: center;">24.3</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2193.9</td>
<td style="text-align: center;">2878.6</td>
<td style="text-align: center;">3027.9</td>
<td style="text-align: center;">1910.8</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">22.5</td>
<td style="text-align: center;">18.1</td>
<td style="text-align: center;">19.7</td>
<td style="text-align: center;">23.6</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">Sokoban</td>
<td style="text-align: center;">25.5</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">25.0</td>
<td style="text-align: center;">27.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1373.7</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1529.2</td>
<td style="text-align: center;">935.8</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">23.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20.4</td>
<td style="text-align: center;">23.8</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">Storage</td>
<td style="text-align: center;">22.8</td>
<td style="text-align: center;">23.5</td>
<td style="text-align: center;">23.6</td>
<td style="text-align: center;">23.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">3272.5</td>
<td style="text-align: center;">2943.5</td>
<td style="text-align: center;">2878.1</td>
<td style="text-align: center;">3125.9</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">19.3</td>
<td style="text-align: center;">21.1</td>
<td style="text-align: center;">21.6</td>
<td style="text-align: center;">21.1</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">Thoughtful</td>
<td style="text-align: center;">19.0</td>
<td style="text-align: center;">19.3</td>
<td style="text-align: center;">18.8</td>
<td style="text-align: center;">18.6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">3305.5</td>
<td style="text-align: center;">3232.6</td>
<td style="text-align: center;">3384.3</td>
<td style="text-align: center;">3420.8</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">18.1</td>
<td style="text-align: center;">18.1</td>
<td style="text-align: center;">17.9</td>
<td style="text-align: center;">17.7</td>
<td style="text-align: center;">-</td>
</tr>
</tbody>
</table>

Now, we give a more detailed overview on difference between MUM, BloMa and (A)CS. MUM failed to generate macros in 6 domains. In domains such as Barman or Hiking, MUM’s “instance wise” nature prevented macro generation while in Bw, interestingly, failing to identify outer entanglements in the initial step of the macro learning process resulted in failure to generate any macro. BloMa, on the other hand, succeeded to generate macros in all domains, except Floortile. All the methods generated the same set of macros in Depots and Gripper (note that small discrepancies in results are caused by different ordering of elements in enhanced domain models). In Matching-Bw, for instance, MUM and BloMa generated only 2 macros each, both being subsets of 6 macros generated by CS. BloMa learned macros that were “submacros” of SpSl CSMs learned in Hiking and Barman[^6]. In Hiking, such a “submacro” had a very detrimental effect on planners’ performance. In Storage, BloMa generated a different SpMl CSM than CS did (and BloMa’s macro slightly outperformed ours).

The above observations show that state-of-the-art techniques such as MUM or BloMa are able to learn some CSMs, although as our experiments shown, only short ones. The results shown that CSMs are usually (albeit not always) beneficial to a wide range of planning techniques and hence methods tailored for generating CSMs can be very useful for classes of domains in which limited resources are considered.

# Conclusion

Critical Section Macros, introduced and described in this paper, are inspired by their counterpart in parallel computing. They capture the whole activities in which limited resources are being used (e.g., a robotic hand holding an object). We described three variants of CSMs, the simple one with Single-phased Single-lock, and two more complex variants, one concerning multiple locks (i.e., dealing with multiple limited resources) and the other concerning multi-phased locks (e.g., a truck gets full after loading several packages). Further, we introduced the concept of compound CSMs that allows constructing more complex CSMs incrementally starting from simple ones using the method for generating SpSl CSMs and have shown theoretically that by such a method we can generate all “interesting” SpMl CSMs and MpSl CSMs with balanced locks (and consequently also MpMl CSMs with balanced locks). We presented algorithms for learning (both simple and compound) CSMs from training plans, and described an aggressive variant of CSMs, where at least first and last operators from which CSMs are assembled are removed from the domain model. This can compromise the completeness of the use of CSMs, but has the potential to lead to even more substantial performance improvements.

Our empirical evaluation demonstrated the usefulness of CSMs across a wide range of benchmark domains and planning engines. The use of CSMs allowed planning engines to outperform the original model, MUM macros (Chrpa et al. 2014) and BloMa macros (Chrpa and Siddiqui 2015) in $`11`$ out of $`16`$ domains. Compound CSMs considerably increased planners’ performance in Barman and Hiking domains. The aggressive version of CSMs achieved the most impressive results in Floortile, Barman and Depots. The results indicate that long, goal achieving and frequent CSMs tend to improve planners’ performance the most (as in Barman and Hiking).

In the future, we plan to investigate possibilities of adapting CSMs into numerical and temporal domains, possibly leveraging the notion of numerical entanglements (Chrpa, Scala, et al. 2015). This may prove beneficial as numerical fluents often refer to resource use and hence the concept of CSMs can be successfully applied in numeric planning. As CSMs capture whole activities in which one or more resources are used, it might be natural to use them in temporal planning too.

## Acknowledgements

We would like to thank the anonymous reviewers for their constructive feedback that helped to considerably improve the paper.

This research was funded by the Czech Science Foundation (project no. 18-07252S) and by the OP VVV funded project CZ.02.1.01/0.0/0.0/16_019/0000765 “Research Center for Informatics”. Mauro Vallati was supported by a UKRI Future Leaders Fellowship \[grant number MR/T041196/1\].

# Detailed Results

In the following, we provide the detailed results of the performed experiments.

## Conservative Version

<table id="tab:scm_full_st">
<caption>Results comparing the (O)riginal models with CSM enhanced models, namely CSMs with (C) and without argument limit (nC). Compound CSMs with (cC) and without argument limit (ncC).</caption>
<thead>
<tr>
<th style="text-align: left;"></th>
<th colspan="5" style="text-align: center;"><strong>Coverage</strong></th>
<th colspan="5" style="text-align: center;"><strong>PAR10</strong></th>
<th colspan="5" style="text-align: center;"><strong>IPC quality</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>2-16</span> Planner</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">nC</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;">ncC</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">nC</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;">ncC</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">nC</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;">ncC</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">elevators</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">92</td>
<td style="text-align: center;">38</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">19.5</td>
<td style="text-align: center;">19.5</td>
<td style="text-align: center;">17.3</td>
<td style="text-align: center;">17.3</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">36</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">482</td>
<td style="text-align: center;">482</td>
<td style="text-align: center;">19.9</td>
<td style="text-align: center;">14.3</td>
<td style="text-align: center;">14.3</td>
<td style="text-align: center;">11.1</td>
<td style="text-align: center;">11.1</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">602</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">44</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">18.4</td>
<td style="text-align: center;">18.7</td>
<td style="text-align: center;">18.7</td>
<td style="text-align: center;">17.3</td>
<td style="text-align: center;">17.3</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">2256</td>
<td style="text-align: center;">2258</td>
<td style="text-align: center;">2258</td>
<td style="text-align: center;">911</td>
<td style="text-align: center;">911</td>
<td style="text-align: center;">13.7</td>
<td style="text-align: center;">12.5</td>
<td style="text-align: center;">12.5</td>
<td style="text-align: center;">17.1</td>
<td style="text-align: center;">17.1</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">4.1</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">40</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">19.7</td>
<td style="text-align: center;">15.7</td>
<td style="text-align: center;">15.7</td>
<td style="text-align: center;">13.9</td>
<td style="text-align: center;">13.9</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">41</td>
<td style="text-align: center;">33</td>
<td style="text-align: center;">3227</td>
<td style="text-align: center;">3650</td>
<td style="text-align: center;">11.9</td>
<td style="text-align: center;">19.4</td>
<td style="text-align: center;">19.4</td>
<td style="text-align: center;">11.1</td>
<td style="text-align: center;">10.3</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">7.0</td>
<td style="text-align: center;">5.3</td>
<td style="text-align: center;">5.6</td>
<td style="text-align: center;">5.1</td>
<td style="text-align: center;">5.4</td>
<td style="text-align: center;">19.6</td>
<td style="text-align: center;">16.6</td>
<td style="text-align: center;">16.6</td>
<td style="text-align: center;">16.7</td>
<td style="text-align: center;">16.7</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">929</td>
<td style="text-align: center;">483</td>
<td style="text-align: center;">19.5</td>
<td style="text-align: center;">16.4</td>
<td style="text-align: center;">16.4</td>
<td style="text-align: center;">11.9</td>
<td style="text-align: center;">12.7</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">floortile</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">8100</td>
<td style="text-align: center;">8107</td>
<td style="text-align: center;">8102</td>
<td style="text-align: center;">8105</td>
<td style="text-align: center;">8105</td>
<td style="text-align: center;">2.0</td>
<td style="text-align: center;">1.7</td>
<td style="text-align: center;">1.7</td>
<td style="text-align: center;">1.7</td>
<td style="text-align: center;">1.7</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">6367</td>
<td style="text-align: center;">5897</td>
<td style="text-align: center;">5895</td>
<td style="text-align: center;">5895</td>
<td style="text-align: center;">5897</td>
<td style="text-align: center;">6.0</td>
<td style="text-align: center;">4.8</td>
<td style="text-align: center;">4.8</td>
<td style="text-align: center;">4.8</td>
<td style="text-align: center;">4.8</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">7204</td>
<td style="text-align: center;">7237</td>
<td style="text-align: center;">7234</td>
<td style="text-align: center;">7236</td>
<td style="text-align: center;">7221</td>
<td style="text-align: center;">4.0</td>
<td style="text-align: center;">2.8</td>
<td style="text-align: center;">2.8</td>
<td style="text-align: center;">2.8</td>
<td style="text-align: center;">2.8</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">19.9</td>
<td style="text-align: center;">14.4</td>
<td style="text-align: center;">14.4</td>
<td style="text-align: center;">14.4</td>
<td style="text-align: center;">14.4</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">5889</td>
<td style="text-align: center;">5874</td>
<td style="text-align: center;">5874</td>
<td style="text-align: center;">5874</td>
<td style="text-align: center;">5871</td>
<td style="text-align: center;">7.0</td>
<td style="text-align: center;">4.6</td>
<td style="text-align: center;">4.6</td>
<td style="text-align: center;">4.6</td>
<td style="text-align: center;">4.6</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">6347</td>
<td style="text-align: center;">6322</td>
<td style="text-align: center;">6321</td>
<td style="text-align: center;">6319</td>
<td style="text-align: center;">6323</td>
<td style="text-align: center;">6.0</td>
<td style="text-align: center;">5.2</td>
<td style="text-align: center;">5.2</td>
<td style="text-align: center;">5.2</td>
<td style="text-align: center;">5.2</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">8102</td>
<td style="text-align: center;">8100</td>
<td style="text-align: center;">8100</td>
<td style="text-align: center;">8100</td>
<td style="text-align: center;">8100</td>
<td style="text-align: center;">2.0</td>
<td style="text-align: center;">1.8</td>
<td style="text-align: center;">1.8</td>
<td style="text-align: center;">1.8</td>
<td style="text-align: center;">1.8</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">0.6</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">20.0</td>
<td style="text-align: center;">15.9</td>
<td style="text-align: center;">15.9</td>
<td style="text-align: center;">15.9</td>
<td style="text-align: center;">15.9</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">GED</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">6306</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">6306</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">6.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">6.0</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">3.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">6.2</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">5.9</td>
<td style="text-align: center;">18.3</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">19.6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">19.6</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">55</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">73</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">74</td>
<td style="text-align: center;">15.2</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">16.6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">16.6</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">8101</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">8100</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">8100</td>
<td style="text-align: center;">2.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2.0</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">3.8</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">5.9</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">5.6</td>
<td style="text-align: center;">19.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">18.2</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">18.2</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">4113</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">6.6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">5.8</td>
<td style="text-align: center;">9.5</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17.3</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17.3</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">1359</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1363</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1366</td>
<td style="text-align: center;">16.7</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17.0</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">6.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">18.3</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">19.6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">19.6</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">Hiking</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">9</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">5077</td>
<td style="text-align: center;">963</td>
<td style="text-align: center;">3699</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1378</td>
<td style="text-align: center;">8.3</td>
<td style="text-align: center;">15.7</td>
<td style="text-align: center;">8.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9.5</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">566</td>
<td style="text-align: center;">2312</td>
<td style="text-align: center;">4111</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">57</td>
<td style="text-align: center;">19.0</td>
<td style="text-align: center;">9.4</td>
<td style="text-align: center;">6.4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">11.6</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">7.1</td>
<td style="text-align: center;">102</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1.9</td>
<td style="text-align: center;">18.2</td>
<td style="text-align: center;">15.9</td>
<td style="text-align: center;">18.5</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">10.2</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">5850</td>
<td style="text-align: center;">8550</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4501</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">7.0</td>
<td style="text-align: center;">0.4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">8.1</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">3769</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">3217</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">936</td>
<td style="text-align: center;">11.0</td>
<td style="text-align: center;">13.9</td>
<td style="text-align: center;">10.9</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">13.8</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">1457</td>
<td style="text-align: center;">949</td>
<td style="text-align: center;">2811</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">12.2</td>
<td style="text-align: center;">8.0</td>
<td style="text-align: center;">6.8</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17.7</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">4065</td>
<td style="text-align: center;">905</td>
<td style="text-align: center;">1804</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1350</td>
<td style="text-align: center;">10.9</td>
<td style="text-align: center;">14.3</td>
<td style="text-align: center;">9.4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">8.9</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">59</td>
<td style="text-align: center;">43</td>
<td style="text-align: center;">569</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">19.2</td>
<td style="text-align: center;">13.5</td>
<td style="text-align: center;">14.8</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">11.2</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">storage</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">5403</td>
<td style="text-align: center;">4953</td>
<td style="text-align: center;">4954</td>
<td style="text-align: center;">4967</td>
<td style="text-align: center;">4966</td>
<td style="text-align: center;">17.6</td>
<td style="text-align: center;">17.3</td>
<td style="text-align: center;">17.3</td>
<td style="text-align: center;">17.8</td>
<td style="text-align: center;">17.8</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">4957</td>
<td style="text-align: center;">4508</td>
<td style="text-align: center;">4508</td>
<td style="text-align: center;">4101</td>
<td style="text-align: center;">4101</td>
<td style="text-align: center;">16.6</td>
<td style="text-align: center;">17.8</td>
<td style="text-align: center;">17.8</td>
<td style="text-align: center;">19.9</td>
<td style="text-align: center;">19.9</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">4050</td>
<td style="text-align: center;">507</td>
<td style="text-align: center;">505</td>
<td style="text-align: center;">476</td>
<td style="text-align: center;">469</td>
<td style="text-align: center;">20.8</td>
<td style="text-align: center;">26.8</td>
<td style="text-align: center;">26.8</td>
<td style="text-align: center;">26.4</td>
<td style="text-align: center;">26.4</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">454</td>
<td style="text-align: center;">5400</td>
<td style="text-align: center;">5400</td>
<td style="text-align: center;">5400</td>
<td style="text-align: center;">5400</td>
<td style="text-align: center;">25.9</td>
<td style="text-align: center;">15.6</td>
<td style="text-align: center;">15.6</td>
<td style="text-align: center;">17.5</td>
<td style="text-align: center;">17.5</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">4515</td>
<td style="text-align: center;">5400</td>
<td style="text-align: center;">5400</td>
<td style="text-align: center;">4066</td>
<td style="text-align: center;">4065</td>
<td style="text-align: center;">19.5</td>
<td style="text-align: center;">16.2</td>
<td style="text-align: center;">16.2</td>
<td style="text-align: center;">20.2</td>
<td style="text-align: center;">20.2</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">3612</td>
<td style="text-align: center;">4050</td>
<td style="text-align: center;">4050</td>
<td style="text-align: center;">3172</td>
<td style="text-align: center;">3165</td>
<td style="text-align: center;">15.7</td>
<td style="text-align: center;">19.5</td>
<td style="text-align: center;">19.5</td>
<td style="text-align: center;">22.1</td>
<td style="text-align: center;">22.1</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">1.6</td>
<td style="text-align: center;">33</td>
<td style="text-align: center;">34</td>
<td style="text-align: center;">476</td>
<td style="text-align: center;">484</td>
<td style="text-align: center;">27.4</td>
<td style="text-align: center;">28.8</td>
<td style="text-align: center;">28.8</td>
<td style="text-align: center;">27.4</td>
<td style="text-align: center;">27.4</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">3187</td>
<td style="text-align: center;">3622</td>
<td style="text-align: center;">3622</td>
<td style="text-align: center;">2349</td>
<td style="text-align: center;">2346</td>
<td style="text-align: center;">17.8</td>
<td style="text-align: center;">19.2</td>
<td style="text-align: center;">19.2</td>
<td style="text-align: center;">22.5</td>
<td style="text-align: center;">22.3</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">termes</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">8554</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">1.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">2747</td>
<td style="text-align: center;">2784</td>
<td style="text-align: center;">2754</td>
<td style="text-align: center;">3249</td>
<td style="text-align: center;">3647</td>
<td style="text-align: center;">12.0</td>
<td style="text-align: center;">12.2</td>
<td style="text-align: center;">12.1</td>
<td style="text-align: center;">8.3</td>
<td style="text-align: center;">8.5</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">5900</td>
<td style="text-align: center;">6363</td>
<td style="text-align: center;">5884</td>
<td style="text-align: center;">6819</td>
<td style="text-align: center;">6331</td>
<td style="text-align: center;">6.5</td>
<td style="text-align: center;">5.2</td>
<td style="text-align: center;">5.8</td>
<td style="text-align: center;">3.2</td>
<td style="text-align: center;">4.4</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">9</td>
<td style="text-align: center;">9</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">3196</td>
<td style="text-align: center;">5044</td>
<td style="text-align: center;">4978</td>
<td style="text-align: center;">4610</td>
<td style="text-align: center;">8550</td>
<td style="text-align: center;">12.3</td>
<td style="text-align: center;">6.7</td>
<td style="text-align: center;">7.5</td>
<td style="text-align: center;">7.2</td>
<td style="text-align: center;">0.8</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">3</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">3</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">8100</td>
<td style="text-align: center;">7655</td>
<td style="text-align: center;">8107</td>
<td style="text-align: center;">7662</td>
<td style="text-align: center;">8110</td>
<td style="text-align: center;">1.7</td>
<td style="text-align: center;">2.8</td>
<td style="text-align: center;">1.8</td>
<td style="text-align: center;">2.5</td>
<td style="text-align: center;">1.9</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">9</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;">3619</td>
<td style="text-align: center;">4509</td>
<td style="text-align: center;">4063</td>
<td style="text-align: center;">4961</td>
<td style="text-align: center;">5405</td>
<td style="text-align: center;">10.2</td>
<td style="text-align: center;">8.6</td>
<td style="text-align: center;">9.7</td>
<td style="text-align: center;">6.6</td>
<td style="text-align: center;">5.0</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">transport</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">8570</td>
<td style="text-align: center;">7270</td>
<td style="text-align: center;">8575</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">1.0</td>
<td style="text-align: center;">3.8</td>
<td style="text-align: center;">1.0</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1442</td>
<td style="text-align: center;">2385</td>
<td style="text-align: center;">558</td>
<td style="text-align: center;">3228</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">15.8</td>
<td style="text-align: center;">13.0</td>
<td style="text-align: center;">17.2</td>
<td style="text-align: center;">11.3</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1944</td>
<td style="text-align: center;">3234</td>
<td style="text-align: center;">1165</td>
<td style="text-align: center;">3229</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">13.8</td>
<td style="text-align: center;">12.2</td>
<td style="text-align: center;">16.8</td>
<td style="text-align: center;">12.2</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">9</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">4129</td>
<td style="text-align: center;">4984</td>
<td style="text-align: center;">4131</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">20.0</td>
<td style="text-align: center;">5.8</td>
<td style="text-align: center;">4.6</td>
<td style="text-align: center;">5.8</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;">3</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1.5</td>
<td style="text-align: center;">5555</td>
<td style="text-align: center;">7700</td>
<td style="text-align: center;">5598</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">16.2</td>
<td style="text-align: center;">8.0</td>
<td style="text-align: center;">2.5</td>
<td style="text-align: center;">8.0</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">18.4</td>
<td style="text-align: center;">19.1</td>
<td style="text-align: center;">17.6</td>
<td style="text-align: center;">19.1</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">165</td>
<td style="text-align: center;">2814</td>
<td style="text-align: center;">165</td>
<td style="text-align: center;">2382</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">17.4</td>
<td style="text-align: center;">12.2</td>
<td style="text-align: center;">18.1</td>
<td style="text-align: center;">13.4</td>
<td style="text-align: center;">0.0</td>
</tr>
</tbody>
</table>

<table id="tab:scm_full_lt">
<caption>Results comparing the (O)riginal models with CSM enhanced models, namely simple CSMs with (C) and without argument limit (nC). Compound CSMs with (cC) and without argument limit (ncC).</caption>
<thead>
<tr>
<th style="text-align: left;"></th>
<th colspan="5" style="text-align: center;">Coverage</th>
<th colspan="5" style="text-align: center;">PAR10</th>
<th colspan="5" style="text-align: center;">IPC quality</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>2-16</span> Planner</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">nC</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;">ncC</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">nC</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;">ncC</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">C</td>
<td style="text-align: center;">nC</td>
<td style="text-align: center;">cC</td>
<td style="text-align: center;">ncC</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">barman</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">1.1</td>
<td style="text-align: center;">0.9</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">8418</td>
<td style="text-align: center;">183</td>
<td style="text-align: center;">372</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">1.7</td>
<td style="text-align: center;">26.4</td>
<td style="text-align: center;">26.4</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">7581</td>
<td style="text-align: center;">7596</td>
<td style="text-align: center;">7607</td>
<td style="text-align: center;">47</td>
<td style="text-align: center;">44</td>
<td style="text-align: center;">3.4</td>
<td style="text-align: center;">5.0</td>
<td style="text-align: center;">5.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">145</td>
<td style="text-align: center;">146</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">1307</td>
<td style="text-align: center;">51</td>
<td style="text-align: center;">74</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">18.0</td>
<td style="text-align: center;">28.8</td>
<td style="text-align: center;">28.8</td>
<td style="text-align: center;">29.9</td>
<td style="text-align: center;">29.9</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">185</td>
<td style="text-align: center;">150</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">29.1</td>
<td style="text-align: center;">29.1</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">3006</td>
<td style="text-align: center;">2727</td>
<td style="text-align: center;">3.0</td>
<td style="text-align: center;">2.7</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">19.9</td>
<td style="text-align: center;">20.9</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">24</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">2044</td>
<td style="text-align: center;">146</td>
<td style="text-align: center;">147</td>
<td style="text-align: center;">160</td>
<td style="text-align: center;">118</td>
<td style="text-align: center;">22.0</td>
<td style="text-align: center;">29.9</td>
<td style="text-align: center;">29.9</td>
<td style="text-align: center;">29.9</td>
<td style="text-align: center;">29.9</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">bw</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">6602</td>
<td style="text-align: center;">6602</td>
<td style="text-align: center;">6601</td>
<td style="text-align: center;">6602</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">8.0</td>
<td style="text-align: center;">8.0</td>
<td style="text-align: center;">8.0</td>
<td style="text-align: center;">8.0</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">656</td>
<td style="text-align: center;">345</td>
<td style="text-align: center;">366</td>
<td style="text-align: center;">349</td>
<td style="text-align: center;">346</td>
<td style="text-align: center;">25.4</td>
<td style="text-align: center;">24.8</td>
<td style="text-align: center;">24.8</td>
<td style="text-align: center;">24.8</td>
<td style="text-align: center;">24.8</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">1101</td>
<td style="text-align: center;">83</td>
<td style="text-align: center;">111</td>
<td style="text-align: center;">68</td>
<td style="text-align: center;">129</td>
<td style="text-align: center;">25.0</td>
<td style="text-align: center;">29.2</td>
<td style="text-align: center;">29.2</td>
<td style="text-align: center;">29.2</td>
<td style="text-align: center;">29.2</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">435</td>
<td style="text-align: center;">439</td>
<td style="text-align: center;">430</td>
<td style="text-align: center;">437</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">29.0</td>
<td style="text-align: center;">29.0</td>
<td style="text-align: center;">29.0</td>
<td style="text-align: center;">29.0</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">3327</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">24</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">8.2</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">631</td>
<td style="text-align: center;">933</td>
<td style="text-align: center;">933</td>
<td style="text-align: center;">660</td>
<td style="text-align: center;">931</td>
<td style="text-align: center;">7.6</td>
<td style="text-align: center;">27.0</td>
<td style="text-align: center;">27.0</td>
<td style="text-align: center;">28.0</td>
<td style="text-align: center;">27.0</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">3</td>
<td style="text-align: center;">3</td>
<td style="text-align: center;">3</td>
<td style="text-align: center;">3</td>
<td style="text-align: center;">7814</td>
<td style="text-align: center;">8109</td>
<td style="text-align: center;">8109</td>
<td style="text-align: center;">8107</td>
<td style="text-align: center;">8109</td>
<td style="text-align: center;">3.4</td>
<td style="text-align: center;">2.5</td>
<td style="text-align: center;">2.5</td>
<td style="text-align: center;">2.5</td>
<td style="text-align: center;">2.5</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">1568</td>
<td style="text-align: center;">1563</td>
<td style="text-align: center;">1562</td>
<td style="text-align: center;">1275</td>
<td style="text-align: center;">1577</td>
<td style="text-align: center;">23.6</td>
<td style="text-align: center;">20.2</td>
<td style="text-align: center;">20.2</td>
<td style="text-align: center;">19.8</td>
<td style="text-align: center;">20.2</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">depots</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">8703</td>
<td style="text-align: center;">5789</td>
<td style="text-align: center;">5792</td>
<td style="text-align: center;">5797</td>
<td style="text-align: center;">5511</td>
<td style="text-align: center;">1.0</td>
<td style="text-align: center;">10.8</td>
<td style="text-align: center;">10.8</td>
<td style="text-align: center;">10.8</td>
<td style="text-align: center;">11.8</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">8724</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">1.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">36</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">27.5</td>
<td style="text-align: center;">28.8</td>
<td style="text-align: center;">28.8</td>
<td style="text-align: center;">28.8</td>
<td style="text-align: center;">28.8</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">8400</td>
<td style="text-align: center;">8400</td>
<td style="text-align: center;">8400</td>
<td style="text-align: center;">8400</td>
<td style="text-align: center;">8400</td>
<td style="text-align: center;">1.6</td>
<td style="text-align: center;">2.0</td>
<td style="text-align: center;">2.0</td>
<td style="text-align: center;">2.0</td>
<td style="text-align: center;">2.0</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">2479</td>
<td style="text-align: center;">3036</td>
<td style="text-align: center;">3020</td>
<td style="text-align: center;">3028</td>
<td style="text-align: center;">3032</td>
<td style="text-align: center;">16.8</td>
<td style="text-align: center;">19.2</td>
<td style="text-align: center;">19.2</td>
<td style="text-align: center;">19.2</td>
<td style="text-align: center;">19.2</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">5759</td>
<td style="text-align: center;">4309</td>
<td style="text-align: center;">4311</td>
<td style="text-align: center;">4306</td>
<td style="text-align: center;">4308</td>
<td style="text-align: center;">9.6</td>
<td style="text-align: center;">15.3</td>
<td style="text-align: center;">15.3</td>
<td style="text-align: center;">15.3</td>
<td style="text-align: center;">15.3</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">3563</td>
<td style="text-align: center;">4732</td>
<td style="text-align: center;">4732</td>
<td style="text-align: center;">4749</td>
<td style="text-align: center;">4732</td>
<td style="text-align: center;">20.0</td>
<td style="text-align: center;">14.0</td>
<td style="text-align: center;">14.0</td>
<td style="text-align: center;">14.0</td>
<td style="text-align: center;">14.0</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">gold</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">921</td>
<td style="text-align: center;">331</td>
<td style="text-align: center;">928</td>
<td style="text-align: center;">333</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">27.0</td>
<td style="text-align: center;">22.8</td>
<td style="text-align: center;">27.0</td>
<td style="text-align: center;">22.8</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">77</td>
<td style="text-align: center;">600</td>
<td style="text-align: center;">77</td>
<td style="text-align: center;">600</td>
<td style="text-align: center;">21.5</td>
<td style="text-align: center;">25.5</td>
<td style="text-align: center;">22.8</td>
<td style="text-align: center;">25.5</td>
<td style="text-align: center;">22.8</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">23.5</td>
<td style="text-align: center;">22.0</td>
<td style="text-align: center;">23.5</td>
<td style="text-align: center;">22.0</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">29.3</td>
<td style="text-align: center;">21.2</td>
<td style="text-align: center;">22.2</td>
<td style="text-align: center;">21.2</td>
<td style="text-align: center;">22.2</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">1.3</td>
<td style="text-align: center;">1242</td>
<td style="text-align: center;">0.4</td>
<td style="text-align: center;">1241</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">23.0</td>
<td style="text-align: center;">24.6</td>
<td style="text-align: center;">19.7</td>
<td style="text-align: center;">24.6</td>
<td style="text-align: center;">19.7</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">610</td>
<td style="text-align: center;">1224</td>
<td style="text-align: center;">332</td>
<td style="text-align: center;">1222</td>
<td style="text-align: center;">331</td>
<td style="text-align: center;">20.0</td>
<td style="text-align: center;">18.5</td>
<td style="text-align: center;">27.0</td>
<td style="text-align: center;">18.5</td>
<td style="text-align: center;">27.0</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">27.2</td>
<td style="text-align: center;">22.9</td>
<td style="text-align: center;">27.2</td>
<td style="text-align: center;">22.9</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">28.8</td>
<td style="text-align: center;">27.2</td>
<td style="text-align: center;">24.9</td>
<td style="text-align: center;">27.2</td>
<td style="text-align: center;">24.9</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">gripper</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">686</td>
<td style="text-align: center;">712</td>
<td style="text-align: center;">713</td>
<td style="text-align: center;">735</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">28.0</td>
<td style="text-align: center;">28.0</td>
<td style="text-align: center;">28.0</td>
<td style="text-align: center;">28.0</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">7029</td>
<td style="text-align: center;">69</td>
<td style="text-align: center;">75</td>
<td style="text-align: center;">71</td>
<td style="text-align: center;">63</td>
<td style="text-align: center;">6.5</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">1653</td>
<td style="text-align: center;">1664</td>
<td style="text-align: center;">1665</td>
<td style="text-align: center;">1654</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">25.0</td>
<td style="text-align: center;">25.0</td>
<td style="text-align: center;">25.0</td>
<td style="text-align: center;">25.0</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">7516</td>
<td style="text-align: center;">7519</td>
<td style="text-align: center;">7520</td>
<td style="text-align: center;">7520</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">5.0</td>
<td style="text-align: center;">5.0</td>
<td style="text-align: center;">5.0</td>
<td style="text-align: center;">5.0</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">8726</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">1.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">matching-bw</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">5160</td>
<td style="text-align: center;">900</td>
<td style="text-align: center;">900</td>
<td style="text-align: center;">900</td>
<td style="text-align: center;">900</td>
<td style="text-align: center;">10.6</td>
<td style="text-align: center;">27.0</td>
<td style="text-align: center;">27.0</td>
<td style="text-align: center;">27.0</td>
<td style="text-align: center;">27.0</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">1201</td>
<td style="text-align: center;">301</td>
<td style="text-align: center;">301</td>
<td style="text-align: center;">301</td>
<td style="text-align: center;">301</td>
<td style="text-align: center;">23.1</td>
<td style="text-align: center;">27.1</td>
<td style="text-align: center;">27.1</td>
<td style="text-align: center;">27.1</td>
<td style="text-align: center;">27.1</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">5104</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.4</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">7.3</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">2105</td>
<td style="text-align: center;">2104</td>
<td style="text-align: center;">2103</td>
<td style="text-align: center;">2105</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">23.0</td>
<td style="text-align: center;">23.0</td>
<td style="text-align: center;">23.0</td>
<td style="text-align: center;">23.0</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">6025</td>
<td style="text-align: center;">2425</td>
<td style="text-align: center;">2425</td>
<td style="text-align: center;">2426</td>
<td style="text-align: center;">2425</td>
<td style="text-align: center;">8.2</td>
<td style="text-align: center;">21.9</td>
<td style="text-align: center;">21.9</td>
<td style="text-align: center;">21.9</td>
<td style="text-align: center;">21.9</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">2725</td>
<td style="text-align: center;">1216</td>
<td style="text-align: center;">1214</td>
<td style="text-align: center;">1214</td>
<td style="text-align: center;">1214</td>
<td style="text-align: center;">15.8</td>
<td style="text-align: center;">25.8</td>
<td style="text-align: center;">25.8</td>
<td style="text-align: center;">25.8</td>
<td style="text-align: center;">25.8</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">5431</td>
<td style="text-align: center;">369</td>
<td style="text-align: center;">369</td>
<td style="text-align: center;">367</td>
<td style="text-align: center;">373</td>
<td style="text-align: center;">11.0</td>
<td style="text-align: center;">28.0</td>
<td style="text-align: center;">28.0</td>
<td style="text-align: center;">28.0</td>
<td style="text-align: center;">28.0</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">1.1</td>
<td style="text-align: center;">1.2</td>
<td style="text-align: center;">1.2</td>
<td style="text-align: center;">1.2</td>
<td style="text-align: center;">1.1</td>
<td style="text-align: center;">28.1</td>
<td style="text-align: center;">27.4</td>
<td style="text-align: center;">27.4</td>
<td style="text-align: center;">27.4</td>
<td style="text-align: center;">27.4</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">rovers</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">8714</td>
<td style="text-align: center;">6998</td>
<td style="text-align: center;">7293</td>
<td style="text-align: center;">6698</td>
<td style="text-align: center;">7022</td>
<td style="text-align: center;">0.9</td>
<td style="text-align: center;">6.9</td>
<td style="text-align: center;">5.9</td>
<td style="text-align: center;">7.8</td>
<td style="text-align: center;">6.8</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">96</td>
<td style="text-align: center;">95</td>
<td style="text-align: center;">96</td>
<td style="text-align: center;">417</td>
<td style="text-align: center;">405</td>
<td style="text-align: center;">29.1</td>
<td style="text-align: center;">28.9</td>
<td style="text-align: center;">28.9</td>
<td style="text-align: center;">28.2</td>
<td style="text-align: center;">28.2</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">338</td>
<td style="text-align: center;">603</td>
<td style="text-align: center;">617</td>
<td style="text-align: center;">322</td>
<td style="text-align: center;">224</td>
<td style="text-align: center;">29.5</td>
<td style="text-align: center;">28.5</td>
<td style="text-align: center;">28.5</td>
<td style="text-align: center;">29.2</td>
<td style="text-align: center;">29.2</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">4384</td>
<td style="text-align: center;">4102</td>
<td style="text-align: center;">4104</td>
<td style="text-align: center;">4405</td>
<td style="text-align: center;">4382</td>
<td style="text-align: center;">15.5</td>
<td style="text-align: center;">16.8</td>
<td style="text-align: center;">16.8</td>
<td style="text-align: center;">15.6</td>
<td style="text-align: center;">15.6</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">766</td>
<td style="text-align: center;">446</td>
<td style="text-align: center;">491</td>
<td style="text-align: center;">458</td>
<td style="text-align: center;">751</td>
<td style="text-align: center;">26.7</td>
<td style="text-align: center;">27.5</td>
<td style="text-align: center;">27.5</td>
<td style="text-align: center;">28.5</td>
<td style="text-align: center;">27.5</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">9.5</td>
<td style="text-align: center;">9.7</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">29.2</td>
<td style="text-align: center;">28.4</td>
<td style="text-align: center;">28.4</td>
<td style="text-align: center;">29.7</td>
<td style="text-align: center;">29.7</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">2971</td>
<td style="text-align: center;">2666</td>
<td style="text-align: center;">2662</td>
<td style="text-align: center;">2686</td>
<td style="text-align: center;">2681</td>
<td style="text-align: center;">20.8</td>
<td style="text-align: center;">21.1</td>
<td style="text-align: center;">21.1</td>
<td style="text-align: center;">21.6</td>
<td style="text-align: center;">21.6</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">272</td>
<td style="text-align: center;">301</td>
<td style="text-align: center;">295</td>
<td style="text-align: center;">290</td>
<td style="text-align: center;">318</td>
<td style="text-align: center;">29.0</td>
<td style="text-align: center;">29.2</td>
<td style="text-align: center;">29.2</td>
<td style="text-align: center;">28.9</td>
<td style="text-align: center;">28.9</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">sokoban</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">3331</td>
<td style="text-align: center;">2117</td>
<td style="text-align: center;">1609</td>
<td style="text-align: center;">2114</td>
<td style="text-align: center;">1610</td>
<td style="text-align: center;">17.9</td>
<td style="text-align: center;">19.6</td>
<td style="text-align: center;">22.6</td>
<td style="text-align: center;">19.6</td>
<td style="text-align: center;">22.6</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">2729</td>
<td style="text-align: center;">3034</td>
<td style="text-align: center;">2435</td>
<td style="text-align: center;">3034</td>
<td style="text-align: center;">2437</td>
<td style="text-align: center;">19.2</td>
<td style="text-align: center;">15.8</td>
<td style="text-align: center;">19.3</td>
<td style="text-align: center;">15.8</td>
<td style="text-align: center;">19.3</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">1519</td>
<td style="text-align: center;">65</td>
<td style="text-align: center;">8729</td>
<td style="text-align: center;">340</td>
<td style="text-align: center;">8728</td>
<td style="text-align: center;">22.7</td>
<td style="text-align: center;">27.8</td>
<td style="text-align: center;">0.6</td>
<td style="text-align: center;">26.8</td>
<td style="text-align: center;">0.6</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">0.8</td>
<td style="text-align: center;">2.2</td>
<td style="text-align: center;">1.4</td>
<td style="text-align: center;">2.6</td>
<td style="text-align: center;">1.5</td>
<td style="text-align: center;">28.5</td>
<td style="text-align: center;">26.2</td>
<td style="text-align: center;">25.2</td>
<td style="text-align: center;">26.2</td>
<td style="text-align: center;">25.2</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">24</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">2158</td>
<td style="text-align: center;">1878</td>
<td style="text-align: center;">2482</td>
<td style="text-align: center;">2151</td>
<td style="text-align: center;">2484</td>
<td style="text-align: center;">20.5</td>
<td style="text-align: center;">20.6</td>
<td style="text-align: center;">19.3</td>
<td style="text-align: center;">19.6</td>
<td style="text-align: center;">19.3</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">1237</td>
<td style="text-align: center;">367</td>
<td style="text-align: center;">48</td>
<td style="text-align: center;">371</td>
<td style="text-align: center;">47</td>
<td style="text-align: center;">18.6</td>
<td style="text-align: center;">26.9</td>
<td style="text-align: center;">24.3</td>
<td style="text-align: center;">26.9</td>
<td style="text-align: center;">24.3</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">0.7</td>
<td style="text-align: center;">1.0</td>
<td style="text-align: center;">394</td>
<td style="text-align: center;">1.0</td>
<td style="text-align: center;">388</td>
<td style="text-align: center;">28.8</td>
<td style="text-align: center;">28.6</td>
<td style="text-align: center;">26.5</td>
<td style="text-align: center;">28.6</td>
<td style="text-align: center;">26.5</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">27.4</td>
<td style="text-align: center;">24.8</td>
<td style="text-align: center;">24.7</td>
<td style="text-align: center;">24.8</td>
<td style="text-align: center;">24.7</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">thoughtful</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">3900</td>
<td style="text-align: center;">3001</td>
<td style="text-align: center;">3001</td>
<td style="text-align: center;">3001</td>
<td style="text-align: center;">3001</td>
<td style="text-align: center;">16.4</td>
<td style="text-align: center;">19.3</td>
<td style="text-align: center;">19.3</td>
<td style="text-align: center;">19.3</td>
<td style="text-align: center;">19.3</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">1503</td>
<td style="text-align: center;">2103</td>
<td style="text-align: center;">2103</td>
<td style="text-align: center;">2103</td>
<td style="text-align: center;">2103</td>
<td style="text-align: center;">24.4</td>
<td style="text-align: center;">22.2</td>
<td style="text-align: center;">22.2</td>
<td style="text-align: center;">22.2</td>
<td style="text-align: center;">22.2</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">2709</td>
<td style="text-align: center;">2106</td>
<td style="text-align: center;">2107</td>
<td style="text-align: center;">2107</td>
<td style="text-align: center;">2107</td>
<td style="text-align: center;">19.1</td>
<td style="text-align: center;">22.4</td>
<td style="text-align: center;">22.4</td>
<td style="text-align: center;">22.4</td>
<td style="text-align: center;">22.4</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">2704</td>
<td style="text-align: center;">3903</td>
<td style="text-align: center;">3903</td>
<td style="text-align: center;">3903</td>
<td style="text-align: center;">3903</td>
<td style="text-align: center;">20.8</td>
<td style="text-align: center;">16.6</td>
<td style="text-align: center;">16.6</td>
<td style="text-align: center;">16.6</td>
<td style="text-align: center;">16.6</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">6603</td>
<td style="text-align: center;">7218</td>
<td style="text-align: center;">7218</td>
<td style="text-align: center;">7228</td>
<td style="text-align: center;">7228</td>
<td style="text-align: center;">7.8</td>
<td style="text-align: center;">5.9</td>
<td style="text-align: center;">5.9</td>
<td style="text-align: center;">5.9</td>
<td style="text-align: center;">5.9</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">1.6</td>
<td style="text-align: center;">1.7</td>
<td style="text-align: center;">1.6</td>
<td style="text-align: center;">1.8</td>
<td style="text-align: center;">1.7</td>
<td style="text-align: center;">29.3</td>
<td style="text-align: center;">29.4</td>
<td style="text-align: center;">29.4</td>
<td style="text-align: center;">29.4</td>
<td style="text-align: center;">29.4</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">34</td>
<td style="text-align: center;">35</td>
<td style="text-align: center;">34</td>
<td style="text-align: center;">34</td>
<td style="text-align: center;">28.9</td>
<td style="text-align: center;">28.4</td>
<td style="text-align: center;">28.4</td>
<td style="text-align: center;">28.4</td>
<td style="text-align: center;">28.4</td>
</tr>
</tbody>
</table>

Tables <a href="#tab:scm_full_st" data-reference-type="ref" data-reference="tab:scm_full_st">7</a> and <a href="#tab:scm_full_lt" data-reference-type="ref" data-reference="tab:scm_full_lt">8</a> show detailed results of planners’ performance achieved by the considered planners on the considered benchmark domains, when using the original domain model (O) or the models extended with CSMs with (C) and without argument limit (nC), i.e., whether the “extra argument” check on Line 8 of Algorithm <a href="#alg:csm" data-reference-type="ref" data-reference="alg:csm">[alg:csm]</a> is enabled or not, and Compound CSMs with (cC) and without argument limit (ncC).

## Aggressive Version

<table id="tab:agscm_full_st">
<caption>Results comparing the (O)riginal models with aggressive CSM enhanced models, namely CSMs with (AC) and without argument limit (AnC). Compound CSMs with (AcC) and without argument limit (AncC).</caption>
<thead>
<tr>
<th style="text-align: left;"></th>
<th colspan="5" style="text-align: center;">Coverage</th>
<th colspan="5" style="text-align: center;">PAR10</th>
<th colspan="5" style="text-align: center;">IPC quality</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>2-16</span> Planner</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">AC</td>
<td style="text-align: center;">AnC</td>
<td style="text-align: center;">AcC</td>
<td style="text-align: center;">AncC</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">AC</td>
<td style="text-align: center;">AnC</td>
<td style="text-align: center;">AcC</td>
<td style="text-align: center;">AncC</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">AC</td>
<td style="text-align: center;">AnC</td>
<td style="text-align: center;">AcC</td>
<td style="text-align: center;">AncC</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">floortile</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">8100</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">2.0</td>
<td style="text-align: center;">19.8</td>
<td style="text-align: center;">19.8</td>
<td style="text-align: center;">19.8</td>
<td style="text-align: center;">19.8</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">6367</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">6.0</td>
<td style="text-align: center;">17.9</td>
<td style="text-align: center;">17.9</td>
<td style="text-align: center;">17.9</td>
<td style="text-align: center;">17.9</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">7204</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">3.9</td>
<td style="text-align: center;">19.2</td>
<td style="text-align: center;">19.2</td>
<td style="text-align: center;">19.2</td>
<td style="text-align: center;">19.2</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">20.0</td>
<td style="text-align: center;">15.3</td>
<td style="text-align: center;">15.3</td>
<td style="text-align: center;">15.3</td>
<td style="text-align: center;">15.3</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">5889</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">7.0</td>
<td style="text-align: center;">17.9</td>
<td style="text-align: center;">17.9</td>
<td style="text-align: center;">17.9</td>
<td style="text-align: center;">17.9</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">6347</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">5.9</td>
<td style="text-align: center;">19.8</td>
<td style="text-align: center;">19.8</td>
<td style="text-align: center;">19.8</td>
<td style="text-align: center;">19.8</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">8102</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">2.0</td>
<td style="text-align: center;">19.6</td>
<td style="text-align: center;">19.6</td>
<td style="text-align: center;">19.6</td>
<td style="text-align: center;">19.6</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">0.6</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">19.9</td>
<td style="text-align: center;">16.1</td>
<td style="text-align: center;">16.1</td>
<td style="text-align: center;">16.1</td>
<td style="text-align: center;">16.1</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">Hiking</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">9</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">5077</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1966</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">14.9</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">566</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2789</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">18.6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9.5</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">59</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">18.3</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">18.5</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">7202</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">3769</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1007</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">11.2</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">16.9</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1457</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1044</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">13.8</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">13.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4065</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">909</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">11.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">12.9</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">59</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">99</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">19.2</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">15.2</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">transport</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1442</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">17.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1944</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">16.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">20.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1.5</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">20.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">20.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">165</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">20.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
</tr>
</tbody>
</table>

<table id="tab:agscm_full_lt">
<caption>Results comparing the (O)riginal models with aggressive CSM enhanced models, namely CSMs with (AC) and without argument limit (AnC). Compound CSMs with (AcC) and without argument limit (AncC).</caption>
<thead>
<tr>
<th style="text-align: left;"></th>
<th colspan="5" style="text-align: center;">Coverage</th>
<th colspan="5" style="text-align: center;">PAR10</th>
<th colspan="5" style="text-align: center;">IPC quality</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>2-16</span> Planner</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">AC</td>
<td style="text-align: center;">AnC</td>
<td style="text-align: center;">AcC</td>
<td style="text-align: center;">AncC</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">AC</td>
<td style="text-align: center;">AnC</td>
<td style="text-align: center;">AcC</td>
<td style="text-align: center;">AncC</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">AC</td>
<td style="text-align: center;">AnC</td>
<td style="text-align: center;">AcC</td>
<td style="text-align: center;">AncC</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">barman</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">8418</td>
<td style="text-align: center;">7.8</td>
<td style="text-align: center;">7.6</td>
<td style="text-align: center;">6.8</td>
<td style="text-align: center;">6.4</td>
<td style="text-align: center;">1.7</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">7581</td>
<td style="text-align: center;">74</td>
<td style="text-align: center;">69</td>
<td style="text-align: center;">5.8</td>
<td style="text-align: center;">4.0</td>
<td style="text-align: center;">3.4</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">8700</td>
<td style="text-align: center;">8700</td>
<td style="text-align: center;">1.3</td>
<td style="text-align: center;">1.5</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">1.0</td>
<td style="text-align: center;">1.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">1307</td>
<td style="text-align: center;">4.9</td>
<td style="text-align: center;">4.8</td>
<td style="text-align: center;">6.0</td>
<td style="text-align: center;">6.2</td>
<td style="text-align: center;">18.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">6.1</td>
<td style="text-align: center;">7.6</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">1.1</td>
<td style="text-align: center;">1.3</td>
<td style="text-align: center;">0.4</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">24</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">2044</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">7.6</td>
<td style="text-align: center;">7.6</td>
<td style="text-align: center;">22.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">bw</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">608</td>
<td style="text-align: center;">608</td>
<td style="text-align: center;">607</td>
<td style="text-align: center;">607</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">28.0</td>
<td style="text-align: center;">28.0</td>
<td style="text-align: center;">28.0</td>
<td style="text-align: center;">28.0</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">656</td>
<td style="text-align: center;">610</td>
<td style="text-align: center;">609</td>
<td style="text-align: center;">609</td>
<td style="text-align: center;">608</td>
<td style="text-align: center;">25.6</td>
<td style="text-align: center;">24.9</td>
<td style="text-align: center;">24.9</td>
<td style="text-align: center;">24.9</td>
<td style="text-align: center;">24.9</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">1101</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">24.8</td>
<td style="text-align: center;">29.2</td>
<td style="text-align: center;">29.2</td>
<td style="text-align: center;">29.2</td>
<td style="text-align: center;">29.2</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">3600</td>
<td style="text-align: center;">3600</td>
<td style="text-align: center;">3600</td>
<td style="text-align: center;">3600</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">18.0</td>
<td style="text-align: center;">18.0</td>
<td style="text-align: center;">18.0</td>
<td style="text-align: center;">18.0</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">3327</td>
<td style="text-align: center;">5734</td>
<td style="text-align: center;">5735</td>
<td style="text-align: center;">5734</td>
<td style="text-align: center;">5733</td>
<td style="text-align: center;">14.5</td>
<td style="text-align: center;">11.0</td>
<td style="text-align: center;">11.0</td>
<td style="text-align: center;">11.0</td>
<td style="text-align: center;">11.0</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">631</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">6.8</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">7814</td>
<td style="text-align: center;">36</td>
<td style="text-align: center;">37</td>
<td style="text-align: center;">37</td>
<td style="text-align: center;">36</td>
<td style="text-align: center;">1.5</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">1568</td>
<td style="text-align: center;">9.8</td>
<td style="text-align: center;">9.8</td>
<td style="text-align: center;">9.8</td>
<td style="text-align: center;">9.8</td>
<td style="text-align: center;">23.2</td>
<td style="text-align: center;">24.8</td>
<td style="text-align: center;">24.8</td>
<td style="text-align: center;">24.8</td>
<td style="text-align: center;">24.8</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">depots</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">8703</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.6</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">8724</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">36</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">26.3</td>
<td style="text-align: center;">29.8</td>
<td style="text-align: center;">29.8</td>
<td style="text-align: center;">29.8</td>
<td style="text-align: center;">29.8</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">8400</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">1.3</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">2479</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">2.5</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">5759</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">6.9</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">3563</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">19.9</td>
<td style="text-align: center;">28.5</td>
<td style="text-align: center;">28.5</td>
<td style="text-align: center;">28.5</td>
<td style="text-align: center;">28.5</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">gripper</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9.2</td>
<td style="text-align: center;">9.2</td>
<td style="text-align: center;">8.3</td>
<td style="text-align: center;">9.2</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">7029</td>
<td style="text-align: center;">2.8</td>
<td style="text-align: center;">2.7</td>
<td style="text-align: center;">2.8</td>
<td style="text-align: center;">2.8</td>
<td style="text-align: center;">7.0</td>
<td style="text-align: center;">29.4</td>
<td style="text-align: center;">29.4</td>
<td style="text-align: center;">29.4</td>
<td style="text-align: center;">29.4</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">8.3</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">29.9</td>
<td style="text-align: center;">29.9</td>
<td style="text-align: center;">29.9</td>
<td style="text-align: center;">29.9</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.7</td>
<td style="text-align: center;">0.7</td>
<td style="text-align: center;">0.7</td>
<td style="text-align: center;">0.7</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">2.1</td>
<td style="text-align: center;">2.1</td>
<td style="text-align: center;">2.2</td>
<td style="text-align: center;">2.1</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">323</td>
<td style="text-align: center;">326</td>
<td style="text-align: center;">325</td>
<td style="text-align: center;">319</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">4.2</td>
<td style="text-align: center;">4.2</td>
<td style="text-align: center;">4.1</td>
<td style="text-align: center;">4.3</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">matching-bw</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">5160</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">10.1</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">1201</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">22.0</td>
<td style="text-align: center;">28.4</td>
<td style="text-align: center;">28.4</td>
<td style="text-align: center;">28.4</td>
<td style="text-align: center;">28.4</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">5104</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">7.4</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">3000</td>
<td style="text-align: center;">3000</td>
<td style="text-align: center;">3000</td>
<td style="text-align: center;">3000</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">20.0</td>
<td style="text-align: center;">20.0</td>
<td style="text-align: center;">20.0</td>
<td style="text-align: center;">20.0</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">6025</td>
<td style="text-align: center;">1500</td>
<td style="text-align: center;">1500</td>
<td style="text-align: center;">1500</td>
<td style="text-align: center;">1500</td>
<td style="text-align: center;">8.1</td>
<td style="text-align: center;">25.0</td>
<td style="text-align: center;">25.0</td>
<td style="text-align: center;">25.0</td>
<td style="text-align: center;">25.0</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">2725</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">14.8</td>
<td style="text-align: center;">29.4</td>
<td style="text-align: center;">29.4</td>
<td style="text-align: center;">29.4</td>
<td style="text-align: center;">29.4</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">5431</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">9.9</td>
<td style="text-align: center;">28.8</td>
<td style="text-align: center;">28.8</td>
<td style="text-align: center;">28.8</td>
<td style="text-align: center;">28.8</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">1.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">26.4</td>
<td style="text-align: center;">28.2</td>
<td style="text-align: center;">28.2</td>
<td style="text-align: center;">28.2</td>
<td style="text-align: center;">28.2</td>
</tr>
</tbody>
</table>

Tables <a href="#tab:agscm_full_st" data-reference-type="ref" data-reference="tab:agscm_full_st">9</a> and <a href="#tab:agscm_full_lt" data-reference-type="ref" data-reference="tab:agscm_full_lt">10</a> show detailed results of planners’ performance achieved by the considered planners on the considered benchmark domains, when using the original domain model (O) or the models extended with the aggressive variant of CSMs with (AC) and without argument limit (AnC), i.e., whether the “extra argument” check on Line 8 of Algorithm <a href="#alg:csm" data-reference-type="ref" data-reference="alg:csm">[alg:csm]</a> is enabled or not, and Compound CSMs with (AcC) and without argument limit (AncC).

## Comparing against the state of the art

<table id="tab:all_full_st">
<caption>Results comparing the (O)riginal models with macro enhanced models, namely (M)UM, (B)loMa, CSMs (CS) and the Aggressive CSMs (ACS).</caption>
<thead>
<tr>
<th style="text-align: left;"></th>
<th colspan="5" style="text-align: center;">Coverage</th>
<th colspan="5" style="text-align: center;">PAR10</th>
<th colspan="5" style="text-align: center;">IPC quality</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>2-16</span> Planner</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">M</td>
<td style="text-align: center;">B</td>
<td style="text-align: center;">CS</td>
<td style="text-align: center;">ACS</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">M</td>
<td style="text-align: center;">B</td>
<td style="text-align: center;">CS</td>
<td style="text-align: center;">ACS</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">M</td>
<td style="text-align: center;">B</td>
<td style="text-align: center;">CS</td>
<td style="text-align: center;">ACS</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">elevators</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1486</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">13.2</td>
<td style="text-align: center;">14.7</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">36</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">134</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">19.7</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">15.4</td>
<td style="text-align: center;">14.1</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">602</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">141</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">16.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">19.7</td>
<td style="text-align: center;">16.0</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2256</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">6302</td>
<td style="text-align: center;">2258</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">14.4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4.6</td>
<td style="text-align: center;">13.3</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">54</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">19.2</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17.5</td>
<td style="text-align: center;">15.2</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4052</td>
<td style="text-align: center;">41</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">11.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">10.3</td>
<td style="text-align: center;">18.5</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">7.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">8.5</td>
<td style="text-align: center;">5.3</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">18.3</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">19.1</td>
<td style="text-align: center;">15.4</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1405</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">18.6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">15.6</td>
<td style="text-align: center;">15.5</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">floortile</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">8100</td>
<td style="text-align: center;">8100</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">8107</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">2.0</td>
<td style="text-align: center;">1.7</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1.7</td>
<td style="text-align: center;">19.8</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">6367</td>
<td style="text-align: center;">5905</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">5897</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">5.8</td>
<td style="text-align: center;">6.4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4.4</td>
<td style="text-align: center;">17.5</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">7204</td>
<td style="text-align: center;">6751</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">7237</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">3.8</td>
<td style="text-align: center;">4.6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2.7</td>
<td style="text-align: center;">19.2</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">19.8</td>
<td style="text-align: center;">18.6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">14.2</td>
<td style="text-align: center;">15.2</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">5889</td>
<td style="text-align: center;">5890</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">5874</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">6.6</td>
<td style="text-align: center;">6.4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4.4</td>
<td style="text-align: center;">17.6</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">6347</td>
<td style="text-align: center;">5905</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">6322</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">5.7</td>
<td style="text-align: center;">6.4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">5.0</td>
<td style="text-align: center;">19.6</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">8102</td>
<td style="text-align: center;">8100</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">8100</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">2.0</td>
<td style="text-align: center;">1.8</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1.8</td>
<td style="text-align: center;">19.6</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">0.6</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">19.3</td>
<td style="text-align: center;">18.7</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">15.4</td>
<td style="text-align: center;">15.5</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">GED</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">8550</td>
<td style="text-align: center;">8106</td>
<td style="text-align: center;">6306</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.8</td>
<td style="text-align: center;">1.8</td>
<td style="text-align: center;">6.0</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">3.0</td>
<td style="text-align: center;">2.7</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">6.2</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17.5</td>
<td style="text-align: center;">18.5</td>
<td style="text-align: center;">13.1</td>
<td style="text-align: center;">18.8</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">55</td>
<td style="text-align: center;">97</td>
<td style="text-align: center;">1043</td>
<td style="text-align: center;">73</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">13.6</td>
<td style="text-align: center;">16.7</td>
<td style="text-align: center;">10.1</td>
<td style="text-align: center;">15.0</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">8101</td>
<td style="text-align: center;">7201</td>
<td style="text-align: center;">8551</td>
<td style="text-align: center;">8100</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2.0</td>
<td style="text-align: center;">4.0</td>
<td style="text-align: center;">0.9</td>
<td style="text-align: center;">2.0</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">3.8</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">5.9</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">19.1</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">8.0</td>
<td style="text-align: center;">18.2</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4113</td>
<td style="text-align: center;">6.9</td>
<td style="text-align: center;">73</td>
<td style="text-align: center;">6.6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">8.1</td>
<td style="text-align: center;">15.0</td>
<td style="text-align: center;">14.1</td>
<td style="text-align: center;">15.0</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1359</td>
<td style="text-align: center;">520</td>
<td style="text-align: center;">452</td>
<td style="text-align: center;">1363</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">14.7</td>
<td style="text-align: center;">15.9</td>
<td style="text-align: center;">16.6</td>
<td style="text-align: center;">15.0</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">6.1</td>
<td style="text-align: center;">4.5</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17.9</td>
<td style="text-align: center;">17.6</td>
<td style="text-align: center;">13.1</td>
<td style="text-align: center;">19.2</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">Hiking</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">9</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">5077</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">1378</td>
<td style="text-align: center;">1966</td>
<td style="text-align: center;">9.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">10.9</td>
<td style="text-align: center;">14.9</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">566</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">57</td>
<td style="text-align: center;">2789</td>
<td style="text-align: center;">18.6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">11.3</td>
<td style="text-align: center;">9.5</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">1.9</td>
<td style="text-align: center;">59</td>
<td style="text-align: center;">18.3</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">10.0</td>
<td style="text-align: center;">18.5</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">4501</td>
<td style="text-align: center;">7202</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">9.1</td>
<td style="text-align: center;">3.8</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">3769</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">8550</td>
<td style="text-align: center;">936</td>
<td style="text-align: center;">1007</td>
<td style="text-align: center;">11.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1.0</td>
<td style="text-align: center;">13.1</td>
<td style="text-align: center;">16.4</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">1457</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">1044</td>
<td style="text-align: center;">12.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">17.7</td>
<td style="text-align: center;">8.7</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">4065</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">1350</td>
<td style="text-align: center;">909</td>
<td style="text-align: center;">11.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">9.3</td>
<td style="text-align: center;">12.9</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">59</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">8550</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">99</td>
<td style="text-align: center;">19.2</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.5</td>
<td style="text-align: center;">11.1</td>
<td style="text-align: center;">15.1</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">storage</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">5403</td>
<td style="text-align: center;">5404</td>
<td style="text-align: center;">4950</td>
<td style="text-align: center;">4967</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17.3</td>
<td style="text-align: center;">16.3</td>
<td style="text-align: center;">16.9</td>
<td style="text-align: center;">17.3</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">24</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4957</td>
<td style="text-align: center;">2706</td>
<td style="text-align: center;">4050</td>
<td style="text-align: center;">4101</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">15.8</td>
<td style="text-align: center;">22.2</td>
<td style="text-align: center;">19.9</td>
<td style="text-align: center;">18.7</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4050</td>
<td style="text-align: center;">4052</td>
<td style="text-align: center;">930</td>
<td style="text-align: center;">476</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20.8</td>
<td style="text-align: center;">17.9</td>
<td style="text-align: center;">25.1</td>
<td style="text-align: center;">26.8</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">454</td>
<td style="text-align: center;">2253</td>
<td style="text-align: center;">1801</td>
<td style="text-align: center;">5400</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">22.6</td>
<td style="text-align: center;">20.9</td>
<td style="text-align: center;">22.4</td>
<td style="text-align: center;">17.4</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">24</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4515</td>
<td style="text-align: center;">2743</td>
<td style="text-align: center;">4051</td>
<td style="text-align: center;">4066</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">18.8</td>
<td style="text-align: center;">22.0</td>
<td style="text-align: center;">19.9</td>
<td style="text-align: center;">19.5</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">3612</td>
<td style="text-align: center;">3642</td>
<td style="text-align: center;">4051</td>
<td style="text-align: center;">3172</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">14.7</td>
<td style="text-align: center;">19.6</td>
<td style="text-align: center;">19.5</td>
<td style="text-align: center;">20.8</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1.6</td>
<td style="text-align: center;">451</td>
<td style="text-align: center;">2.0</td>
<td style="text-align: center;">476</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">26.9</td>
<td style="text-align: center;">27.0</td>
<td style="text-align: center;">28.3</td>
<td style="text-align: center;">26.9</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">3187</td>
<td style="text-align: center;">2297</td>
<td style="text-align: center;">3190</td>
<td style="text-align: center;">2349</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17.5</td>
<td style="text-align: center;">22.6</td>
<td style="text-align: center;">21.1</td>
<td style="text-align: center;">21.5</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">termes</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">8572</td>
<td style="text-align: center;">8568</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">1.0</td>
<td style="text-align: center;">1.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2747</td>
<td style="text-align: center;">4131</td>
<td style="text-align: center;">2804</td>
<td style="text-align: center;">2784</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">12.1</td>
<td style="text-align: center;">7.1</td>
<td style="text-align: center;">10.3</td>
<td style="text-align: center;">12.3</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">5900</td>
<td style="text-align: center;">8564</td>
<td style="text-align: center;">6331</td>
<td style="text-align: center;">6363</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">6.4</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">5.1</td>
<td style="text-align: center;">5.2</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">9</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">3196</td>
<td style="text-align: center;">5444</td>
<td style="text-align: center;">3674</td>
<td style="text-align: center;">5044</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">12.5</td>
<td style="text-align: center;">4.4</td>
<td style="text-align: center;">9.4</td>
<td style="text-align: center;">6.9</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">3</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">8100</td>
<td style="text-align: center;">8109</td>
<td style="text-align: center;">8101</td>
<td style="text-align: center;">7655</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1.7</td>
<td style="text-align: center;">1.8</td>
<td style="text-align: center;">1.7</td>
<td style="text-align: center;">2.9</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">3619</td>
<td style="text-align: center;">6340</td>
<td style="text-align: center;">5407</td>
<td style="text-align: center;">4509</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">10.9</td>
<td style="text-align: center;">3.8</td>
<td style="text-align: center;">5.9</td>
<td style="text-align: center;">9.3</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">transport</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4157</td>
<td style="text-align: center;">7270</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">10.5</td>
<td style="text-align: center;">3.7</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1442</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1001</td>
<td style="text-align: center;">558</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">16.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">15.6</td>
<td style="text-align: center;">17.5</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1944</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">114</td>
<td style="text-align: center;">1165</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">14.4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17.4</td>
<td style="text-align: center;">17.2</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">6751</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">5.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">9</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">4984</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">20.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">4.6</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">3</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1.5</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4636</td>
<td style="text-align: center;">7700</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">16.4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">8.2</td>
<td style="text-align: center;">2.7</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">19.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17.3</td>
<td style="text-align: center;">18.3</td>
<td style="text-align: center;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">165</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">110</td>
<td style="text-align: center;">165</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">18.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17.1</td>
<td style="text-align: center;">18.7</td>
<td style="text-align: center;">0.0</td>
</tr>
</tbody>
</table>

<table id="tab:all_full_lt">
<caption>Results comparing the (O)riginal models with macro enhanced models, namely (M)UM, (B)loMa, CSMs (CS) and the Aggressive CSMs (ACS).</caption>
<thead>
<tr>
<th style="text-align: left;"></th>
<th colspan="5" style="text-align: center;">Coverage</th>
<th colspan="5" style="text-align: center;">PAR10</th>
<th colspan="5" style="text-align: center;">IPC quality</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>2-16</span> Planner</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">M</td>
<td style="text-align: center;">B</td>
<td style="text-align: center;">CS</td>
<td style="text-align: center;">ACS</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">M</td>
<td style="text-align: center;">B</td>
<td style="text-align: center;">CS</td>
<td style="text-align: center;">ACS</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">M</td>
<td style="text-align: center;">B</td>
<td style="text-align: center;">CS</td>
<td style="text-align: center;">ACS</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">barman</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">8418</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">3233</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">6.8</td>
<td style="text-align: center;">1.7</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">18.4</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">7581</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">5737</td>
<td style="text-align: center;">47</td>
<td style="text-align: center;">5.8</td>
<td style="text-align: center;">3.4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">8.7</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">145</td>
<td style="text-align: center;">1.3</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">1307</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4976</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">6.0</td>
<td style="text-align: center;">18.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9.9</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">7824</td>
<td style="text-align: center;">3.0</td>
<td style="text-align: center;">0.4</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">3.4</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">24</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">2044</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">588</td>
<td style="text-align: center;">160</td>
<td style="text-align: center;">7.6</td>
<td style="text-align: center;">22.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">28.0</td>
<td style="text-align: center;">29.9</td>
<td style="text-align: center;">29.9</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">bw</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">8700</td>
<td style="text-align: center;">6602</td>
<td style="text-align: center;">608</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.9</td>
<td style="text-align: center;">7.7</td>
<td style="text-align: center;">28.0</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">656</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">356</td>
<td style="text-align: center;">345</td>
<td style="text-align: center;">610</td>
<td style="text-align: center;">24.3</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">21.7</td>
<td style="text-align: center;">23.6</td>
<td style="text-align: center;">23.4</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">1101</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">182</td>
<td style="text-align: center;">83</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">24.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">29.5</td>
<td style="text-align: center;">28.1</td>
<td style="text-align: center;">28.3</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">435</td>
<td style="text-align: center;">3600</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">27.7</td>
<td style="text-align: center;">16.7</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">3327</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">5777</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">5734</td>
<td style="text-align: center;">8.2</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">10.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">9.2</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">24</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">631</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1834</td>
<td style="text-align: center;">933</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">6.1</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17.4</td>
<td style="text-align: center;">23.4</td>
<td style="text-align: center;">27.2</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">3</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">7814</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">8427</td>
<td style="text-align: center;">8109</td>
<td style="text-align: center;">36</td>
<td style="text-align: center;">1.5</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.9</td>
<td style="text-align: center;">1.4</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">1568</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2434</td>
<td style="text-align: center;">1563</td>
<td style="text-align: center;">9.8</td>
<td style="text-align: center;">22.4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">15.7</td>
<td style="text-align: center;">18.3</td>
<td style="text-align: center;">23.7</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">depots</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">9</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">8703</td>
<td style="text-align: center;">6386</td>
<td style="text-align: center;">5758</td>
<td style="text-align: center;">5789</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.6</td>
<td style="text-align: center;">6.0</td>
<td style="text-align: center;">6.9</td>
<td style="text-align: center;">7.4</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">8724</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">36</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">26.2</td>
<td style="text-align: center;">26.4</td>
<td style="text-align: center;">27.0</td>
<td style="text-align: center;">27.5</td>
<td style="text-align: center;">29.7</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">8400</td>
<td style="text-align: center;">8400</td>
<td style="text-align: center;">8400</td>
<td style="text-align: center;">8400</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">1.3</td>
<td style="text-align: center;">1.6</td>
<td style="text-align: center;">1.6</td>
<td style="text-align: center;">1.6</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">2479</td>
<td style="text-align: center;">3032</td>
<td style="text-align: center;">3031</td>
<td style="text-align: center;">3036</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">2.5</td>
<td style="text-align: center;">3.2</td>
<td style="text-align: center;">3.2</td>
<td style="text-align: center;">3.2</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">5759</td>
<td style="text-align: center;">3762</td>
<td style="text-align: center;">3450</td>
<td style="text-align: center;">4309</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">6.8</td>
<td style="text-align: center;">14.3</td>
<td style="text-align: center;">14.0</td>
<td style="text-align: center;">11.8</td>
<td style="text-align: center;">29.6</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">3563</td>
<td style="text-align: center;">4732</td>
<td style="text-align: center;">4733</td>
<td style="text-align: center;">4732</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">19.9</td>
<td style="text-align: center;">13.8</td>
<td style="text-align: center;">13.8</td>
<td style="text-align: center;">13.8</td>
<td style="text-align: center;">28.3</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">gold</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">2402</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">331</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">20.6</td>
<td style="text-align: center;">23.3</td>
<td style="text-align: center;">22.8</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">600</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">23.3</td>
<td style="text-align: center;">20.9</td>
<td style="text-align: center;">20.4</td>
<td style="text-align: center;">24.9</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">1.8</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">29.0</td>
<td style="text-align: center;">26.1</td>
<td style="text-align: center;">25.0</td>
<td style="text-align: center;">21.2</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">28.3</td>
<td style="text-align: center;">25.5</td>
<td style="text-align: center;">18.8</td>
<td style="text-align: center;">21.4</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1.3</td>
<td style="text-align: center;">301</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.4</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">23.0</td>
<td style="text-align: center;">23.1</td>
<td style="text-align: center;">20.5</td>
<td style="text-align: center;">20.0</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">610</td>
<td style="text-align: center;">965</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">332</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17.2</td>
<td style="text-align: center;">23.1</td>
<td style="text-align: center;">16.3</td>
<td style="text-align: center;">23.4</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">3600</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">12.8</td>
<td style="text-align: center;">19.6</td>
<td style="text-align: center;">22.9</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.6</td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">27.1</td>
<td style="text-align: center;">28.4</td>
<td style="text-align: center;">23.1</td>
<td style="text-align: center;">23.3</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">gripper</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">718</td>
<td style="text-align: center;">708</td>
<td style="text-align: center;">686</td>
<td style="text-align: center;">9.2</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">28.0</td>
<td style="text-align: center;">28.0</td>
<td style="text-align: center;">28.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">7029</td>
<td style="text-align: center;">68</td>
<td style="text-align: center;">74</td>
<td style="text-align: center;">69</td>
<td style="text-align: center;">2.8</td>
<td style="text-align: center;">6.5</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;">25.8</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.7</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">1671</td>
<td style="text-align: center;">1671</td>
<td style="text-align: center;">1653</td>
<td style="text-align: center;">2.1</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">24.9</td>
<td style="text-align: center;">24.9</td>
<td style="text-align: center;">24.9</td>
<td style="text-align: center;">29.9</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">7518</td>
<td style="text-align: center;">7519</td>
<td style="text-align: center;">7516</td>
<td style="text-align: center;">323</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">4.9</td>
<td style="text-align: center;">4.9</td>
<td style="text-align: center;">4.9</td>
<td style="text-align: center;">30.0</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">8726</td>
<td style="text-align: center;">4.2</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">1.0</td>
<td style="text-align: center;">29.9</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">matching-bw</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">9</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">5160</td>
<td style="text-align: center;">6308</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">900</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">10.0</td>
<td style="text-align: center;">7.6</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">26.8</td>
<td style="text-align: center;">29.7</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">1201</td>
<td style="text-align: center;">1201</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">301</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">21.5</td>
<td style="text-align: center;">21.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">25.0</td>
<td style="text-align: center;">27.7</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">5104</td>
<td style="text-align: center;">3904</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">7.3</td>
<td style="text-align: center;">11.1</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">29.5</td>
<td style="text-align: center;">29.5</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">2105</td>
<td style="text-align: center;">3000</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">17.0</td>
<td style="text-align: center;">19.9</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">6025</td>
<td style="text-align: center;">4804</td>
<td style="text-align: center;">2405</td>
<td style="text-align: center;">2425</td>
<td style="text-align: center;">1500</td>
<td style="text-align: center;">7.5</td>
<td style="text-align: center;">11.9</td>
<td style="text-align: center;">17.7</td>
<td style="text-align: center;">21.1</td>
<td style="text-align: center;">24.1</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">2725</td>
<td style="text-align: center;">622</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">1216</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">13.4</td>
<td style="text-align: center;">20.9</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">22.7</td>
<td style="text-align: center;">27.7</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">5431</td>
<td style="text-align: center;">4273</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">369</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">9.7</td>
<td style="text-align: center;">13.3</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">25.3</td>
<td style="text-align: center;">28.2</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">15</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">1.1</td>
<td style="text-align: center;">1.1</td>
<td style="text-align: center;">4503</td>
<td style="text-align: center;">1.2</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">24.9</td>
<td style="text-align: center;">25.4</td>
<td style="text-align: center;">10.7</td>
<td style="text-align: center;">24.2</td>
<td style="text-align: center;">26.6</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">rovers</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">8714</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">8423</td>
<td style="text-align: center;">6698</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.9</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">1.9</td>
<td style="text-align: center;">7.9</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">96</td>
<td style="text-align: center;">88</td>
<td style="text-align: center;">94</td>
<td style="text-align: center;">417</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">29.2</td>
<td style="text-align: center;">24.6</td>
<td style="text-align: center;">28.9</td>
<td style="text-align: center;">28.3</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">24</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">338</td>
<td style="text-align: center;">2151</td>
<td style="text-align: center;">1868</td>
<td style="text-align: center;">322</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">29.4</td>
<td style="text-align: center;">21.8</td>
<td style="text-align: center;">24.2</td>
<td style="text-align: center;">29.2</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4384</td>
<td style="text-align: center;">6125</td>
<td style="text-align: center;">6107</td>
<td style="text-align: center;">4405</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">15.3</td>
<td style="text-align: center;">7.7</td>
<td style="text-align: center;">9.9</td>
<td style="text-align: center;">15.3</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">766</td>
<td style="text-align: center;">1026</td>
<td style="text-align: center;">408</td>
<td style="text-align: center;">458</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">26.5</td>
<td style="text-align: center;">22.4</td>
<td style="text-align: center;">27.8</td>
<td style="text-align: center;">28.3</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">28.9</td>
<td style="text-align: center;">29.4</td>
<td style="text-align: center;">28.8</td>
<td style="text-align: center;">29.4</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2971</td>
<td style="text-align: center;">4446</td>
<td style="text-align: center;">7034</td>
<td style="text-align: center;">2686</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20.8</td>
<td style="text-align: center;">13.2</td>
<td style="text-align: center;">6.9</td>
<td style="text-align: center;">21.6</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">272</td>
<td style="text-align: center;">183</td>
<td style="text-align: center;">279</td>
<td style="text-align: center;">290</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">29.1</td>
<td style="text-align: center;">25.5</td>
<td style="text-align: center;">29.0</td>
<td style="text-align: center;">29.1</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">sokoban</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">3331</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">3327</td>
<td style="text-align: center;">2117</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">17.9</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">16.7</td>
<td style="text-align: center;">19.8</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2729</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">4861</td>
<td style="text-align: center;">3034</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">19.6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">11.8</td>
<td style="text-align: center;">15.9</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">28</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1519</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">631</td>
<td style="text-align: center;">65</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20.9</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">24.3</td>
<td style="text-align: center;">25.8</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.8</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.6</td>
<td style="text-align: center;">2.2</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">27.7</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">28.4</td>
<td style="text-align: center;">25.4</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">24</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2158</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2152</td>
<td style="text-align: center;">1878</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">21.3</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">18.9</td>
<td style="text-align: center;">21.3</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1237</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1251</td>
<td style="text-align: center;">367</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">19.6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">14.9</td>
<td style="text-align: center;">28.4</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.7</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1.3</td>
<td style="text-align: center;">1.0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">28.7</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">26.5</td>
<td style="text-align: center;">28.5</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">27.9</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">21.3</td>
<td style="text-align: center;">25.3</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td colspan="16" style="text-align: center;">thoughtful</td>
</tr>
<tr>
<td style="text-align: left;">ff</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">3900</td>
<td style="text-align: center;">3301</td>
<td style="text-align: center;">3001</td>
<td style="text-align: center;">3001</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">16.4</td>
<td style="text-align: center;">17.8</td>
<td style="text-align: center;">19.0</td>
<td style="text-align: center;">19.0</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">lama</td>
<td style="text-align: center;">25</td>
<td style="text-align: center;">22</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1503</td>
<td style="text-align: center;">2403</td>
<td style="text-align: center;">2103</td>
<td style="text-align: center;">2103</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">24.1</td>
<td style="text-align: center;">21.0</td>
<td style="text-align: center;">21.9</td>
<td style="text-align: center;">21.9</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">probe</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">26</td>
<td style="text-align: center;">24</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2709</td>
<td style="text-align: center;">1207</td>
<td style="text-align: center;">1808</td>
<td style="text-align: center;">2106</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">18.8</td>
<td style="text-align: center;">23.7</td>
<td style="text-align: center;">22.6</td>
<td style="text-align: center;">21.5</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">9000</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">mercury</td>
<td style="text-align: center;">21</td>
<td style="text-align: center;">20</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">17</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">2704</td>
<td style="text-align: center;">3009</td>
<td style="text-align: center;">3903</td>
<td style="text-align: center;">3903</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">20.5</td>
<td style="text-align: center;">19.4</td>
<td style="text-align: center;">16.4</td>
<td style="text-align: center;">16.4</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">yahsp</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">6603</td>
<td style="text-align: center;">6904</td>
<td style="text-align: center;">7224</td>
<td style="text-align: center;">7218</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">7.7</td>
<td style="text-align: center;">6.4</td>
<td style="text-align: center;">5.9</td>
<td style="text-align: center;">5.9</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">BFWS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">1.6</td>
<td style="text-align: center;">1.7</td>
<td style="text-align: center;">1.7</td>
<td style="text-align: center;">1.7</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">29.1</td>
<td style="text-align: center;">28.7</td>
<td style="text-align: center;">29.3</td>
<td style="text-align: center;">29.2</td>
<td style="text-align: center;">-</td>
</tr>
<tr>
<td style="text-align: left;">FDSS</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">35</td>
<td style="text-align: center;">34</td>
<td style="text-align: center;">34</td>
<td style="text-align: center;">-</td>
<td style="text-align: center;">28.2</td>
<td style="text-align: center;">27.8</td>
<td style="text-align: center;">27.7</td>
<td style="text-align: center;">27.7</td>
<td style="text-align: center;">-</td>
</tr>
</tbody>
</table>

Tables <a href="#tab:all_full_st" data-reference-type="ref" data-reference="tab:all_full_st">11</a> and <a href="#tab:all_full_lt" data-reference-type="ref" data-reference="tab:all_full_lt">12</a> show detailed results of planners’ performance achieved by the considered planners on the considered benchmark domains, when using the original domain model (O) or the models extended with the (M)UM macros, (B)LoMa macros, the conservative variant of CSMs (the most promising sets of CSMs were considered), the aggressive variant of CSMs (the most promising sets of the aggressive CSMs were considered).

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-alhos" class="csl-entry">

Alhossaini, Maher A., and J. Christopher Beck. 2013. “Instance-Specific Remodelling of Planning Domains by Adding Macros and Removing Operators.” *Proceedings of SARA*, 16–24.

</div>

<div id="ref-hoffmann14" class="csl-entry">

Areces, C., F. Bustos, M. Dominguez, and J. Hoffmann. 2014. “Optimizing Planning Domains by Automatic Action Schema Splitting.” *Proc. Of ICAPS*, 11–19.

</div>

<div id="ref-AsaiF15" class="csl-entry">

Asai, Masataro, and Alex Fukunaga. 2015. “Solving Large-Scale Planning Problems by Decomposition and Macro Generation.” *ICAPS*, 16–24.

</div>

<div id="ref-heu" class="csl-entry">

Bonet, Blai, and Hector Geffner. 2001. “Planning as Heuristic Search.” *Artificial Intelligence* 129 (1-2): 5–33. <https://doi.org/10.1016/S0004-3702(01)00108-4>.

</div>

<div id="ref-macroff" class="csl-entry">

Botea, A., M. Enzenberger, M. Müller, and J. Schaeffer. 2005. “Macro-FF: Improving AI Planning with Automatically Learned Macro-Operators.” *Journal of Artificial Intelligence Research (JAIR)* 24: 581–621.

</div>

<div id="ref-DBLP:conf/aips/CardelliniMVBO21" class="csl-entry">

Cardellini, Matteo, Marco Maratea, Mauro Vallati, Gianluca Boleto, and Luca Oneto. 2021. “In-Station Train Dispatching: A PDDL+ Planning Approach.” *Proceedings of the Thirty-First International Conference on Automated Planning and Scheduling, ICAPS*, 450–58.

</div>

<div id="ref-my_ictai" class="csl-entry">

Chrpa, L. 2010a. “Combining Learning Techniques for Classical Planning: Macro-Operators and Entanglements.” *Proceedings of ICTAI* 2: 79–86.

</div>

<div id="ref-my_ker" class="csl-entry">

Chrpa, L. 2010b. “Generation of Macro-Operators via Investigation of Action Dependencies in Plans.” *Knowledge Engineering Review* 25 (3): 281–97.

</div>

<div id="ref-my_sara" class="csl-entry">

Chrpa, L., and R. Barták. 2009. “Reformulating Planning Problems by Eliminating Unpromising Actions.” *Proceedings of SARA*, 50–57.

</div>

<div id="ref-DBLP:conf/socs/ChrpaSV15" class="csl-entry">

Chrpa, Lukás, Enrico Scala, and Mauro Vallati. 2015. “Towards a Reformulation Based Approach for Efficient Numeric Planning: Numeric Outer Entanglements.” *Proceedings of the Eighth Annual Symposium on Combinatorial Search, SOCS*, 166–70.

</div>

<div id="ref-bloma" class="csl-entry">

Chrpa, Lukás, and Fazlul Hasan Siddiqui. 2015. “Exploiting Block Deordering for Improving Planners Efficiency.” *IJCAI*, 1537–43.

</div>

<div id="ref-my_icaps2" class="csl-entry">

Chrpa, Lukás, Mauro Vallati, and Thomas Leo McCluskey. 2014. “MUM: A Technique for Maximising the Utility of Macro-Operators by Constrained Generation and Use.” *ICAPS*, 65–73.

</div>

<div id="ref-oma" class="csl-entry">

Chrpa, Lukás, Mauro Vallati, and Thomas Leo McCluskey. 2015. “On the Online Generation of Effective Macro-Operators.” *Proceedings of the Twenty-Fourth International Joint Conference on Artificial Intelligence, IJCAI*, 1544–50.

</div>

<div id="ref-ChrpaVM18" class="csl-entry">

Chrpa, Lukás, Mauro Vallati, and Thomas Leo McCluskey. 2018. “Outer Entanglements: A General Heuristic Technique for Improving the Efficiency of Planning Algorithms.” *J. Exp. Theor. Artif. Intell.* 30 (6): 831–56.

</div>

<div id="ref-csm" class="csl-entry">

Chrpa, L., and M. Vallati. 2019. “Improving Domain-Independent Planning via Critical Section Macro-Operators.” *Proceedings of the Thirty-Third AAAI Conference on Artificial Intelligence*, 7546–53.

</div>

<div id="ref-ma2" class="csl-entry">

Coles, A., M. Fox, and A. Smith. 2007. “Online Identification of Useful Macro-Actions for Planning.” *Proceedings of ICAPS*, 97–104.

</div>

<div id="ref-ipc7" class="csl-entry">

Coles, Amanda, Andrew Coles, Angel G. Olaya, et al. 2012. “A Survey of the Seventh International Planning Competition.” *AI Magazine* 33: 83–88.

</div>

<div id="ref-prep" class="csl-entry">

Dawson, C., and L. Siklóssy. 1977. “The Role of Preprocessing in Problem Solving Systems.” *Proceedings of IJCAI*, 465–71.

</div>

<div id="ref-DulacPFJ13" class="csl-entry">

Dulac, Adrien, Damien Pellier, Humbert Fiorino, and David Janiszek. 2013. “Learning Useful Macro-Actions for Planning with n-Grams.” *ICTAI*, 803–10.

</div>

<div id="ref-FiserK18" class="csl-entry">

Fiser, Daniel, and Antonı́n Komenda. 2018. “Fact-Alternating Mutex Groups for Classical Planning.” *J. Artif. Intell. Res.* 61: 475–521.

</div>

<div id="ref-fox2018creating" class="csl-entry">

Fox, Maria, Derek Long, Guillaume Tamboise, and Rustam Isangulov. 2018. *Creating and Executing a Well Construction/Operation Plan*.

</div>

<div id="ref-DBLP:conf/aips/GarridoMS12" class="csl-entry">

Garrido, Antonio, Lluvia Morales, and Ivan Serina. 2012. “Using AI Planning to Enhance e-Learning Processes.” *Proceedings of the Twenty-Second International Conference on Automated Planning and Scheduling, ICAPS*.

</div>

<div id="ref-apl" class="csl-entry">

Ghallab, M., D. Nau, and P. Traverso. 2004. *Automated Planning, Theory and Practice*. Morgan Kaufmann.

</div>

<div id="ref-Haslum07" class="csl-entry">

Haslum, Patrik. 2007. “Reducing Accidental Complexity in Planning Problems.” *IJCAI 2007, Proceedings of the 20th International Joint Conference on Artificial Intelligence, Hyderabad, India, January 6-12, 2007*, 1898–903.

</div>

<div id="ref-haslum00" class="csl-entry">

Haslum, Patrik, and Peter Jonsson. 2000. “Planning with Reduced Operator Sets.” *Proceedings of AIPS*, 150–58.

</div>

<div id="ref-ff" class="csl-entry">

Hoffmann, J., and B. Nebel. 2001. “The FF Planning System: Fast Plan Generation through Heuristic Search.” *Journal of Artificial Intelligence Research (JAIR)* 14: 253–302.

</div>

<div id="ref-HofmannNL17" class="csl-entry">

Hofmann, Till, Tim Niemueller, and Gerhard Lakemeyer. 2017. “Initial Results on Generating Macro Actions from a Plan Database for Planning on Autonomous Mobile Robots.” *ICAPS*, 498–503.

</div>

<div id="ref-hofmannmacro" class="csl-entry">

Hofmann, Till, Tim Niemueller, and Gerhard Lakemeyer. 2020. “Macro Operator Synthesis for ADL Domains.” *Proceedings Oo the European Conference on Artificial Intelligence (ECAI)*.

</div>

<div id="ref-JunghannsS01" class="csl-entry">

Junghanns, Andreas, and Jonathan Schaeffer. 2001. “Sokoban: Enhancing General Single-Agent Search Methods Using Domain Knowledge.” *Artif. Intell.* 129 (1-2): 219–51.

</div>

<div id="ref-mercury" class="csl-entry">

Katz, Michael, and Joerg Hoffmann. 2014. “Mercury Planner: Pushing the Limits of Partial Delete Relaxation.” *The Eighth IPC. Description of Participant Planners of the Deterministic Track*, 43–47.

</div>

<div id="ref-mo" class="csl-entry">

Korf, R. E. 1985. “Macro-Operators: A Weak Method for Learning.” *Artificial Intelligence* 26 (1): 35–77.

</div>

<div id="ref-lipovetzky2014planning" class="csl-entry">

Lipovetzky, Nir, Christina N Burt, Adrian R Pearce, and Peter J Stuckey. 2014. “Planning for Mining Operations with Time and Resource Constraints.” *Proceedings of the <span class="nocase">International Conference on Automated Planning and Scheduling</span>*.

</div>

<div id="ref-bfws" class="csl-entry">

Lipovetzky, Nir, Miquel Ramirez, Guillem Frances, and Hector Geffner. 2018. “Best-First Width Search in the IPC2018: Complete, Simulated, and Polynomial Variants.” *The Ninth International Planning Competition. Description of Participant Planners of the Deterministic Track*.

</div>

<div id="ref-probe14" class="csl-entry">

Lipovetzky, Nir, Miquel Ramirez, Christian Muise, and Hector Geffner. 2014. “Width and Inference Based Planners: SIW, BFS(f), and PROBE.” *The Eighth IPC. Description of Participant Planners of the Deterministic Track*, 6–7.

</div>

<div id="ref-McCluskeyVV17" class="csl-entry">

McCluskey, Thomas Leo, Tiago Stegun Vaquero, and Mauro Vallati. 2017. “Engineering Knowledge for Automated Planning: Towards a Notion of Quality.” *Proceedings of the Knowledge Capture Conference, K-CAP*, 14:1–8.

</div>

<div id="ref-pddl" class="csl-entry">

Mcdermott, D., M. Ghallab, A. Howe, et al. 1998. *PDDL - The Planning Domain Definition Language*. TR-98-003. Yale Center for Computational Vision; Control,.

</div>

<div id="ref-minton" class="csl-entry">

Minton, Steven. 1988. “Quantitative Results Concerning the Utility of Explanation-Based Learning.” *Proceedings of AAAI*, 564–69.

</div>

<div id="ref-ma" class="csl-entry">

Newton, M. A. H., J. Levine, M. Fox, and D. Long. 2007. “Learning Macro-Actions for Arbitrary Planners and Domains.” *Proceedings of ICAPS*, 256–63.

</div>

<div id="ref-DBLP:conf/atal/RamirezPLBMPSZ18" class="csl-entry">

Ramı́rez, Miquel, Michael Papasimeon, Nir Lipovetzky, et al. 2018. “Integrated Hybrid Planning and Programmed Control for Real Time UAV Maneuvering.” *Proceedings of the 17th International Conference on Autonomous Agents and MultiAgent Systems, AAMAS*, 1318–26.

</div>

<div id="ref-lama" class="csl-entry">

Richter, S., and M. Westphal. 2010. “The LAMA Planner: Guiding Cost-Based Anytime Planning with Landmarks.” *Journal Artificial Intelligence Research (JAIR)* 39: 127–77.

</div>

<div id="ref-mpc" class="csl-entry">

Rintanen, Jussi. 2014. “Madagascar: Scalable Planning with SAT.” *The Eighth IPC. Description of Participant Planners of the Deterministic Track*, 66–70.

</div>

<div id="ref-Scala14" class="csl-entry">

Scala, Enrico. 2014. “Plan Repair for Resource Constrained Tasks via Numeric Macro Actions.” *Proceedings of the Twenty-Fourth International Conference on Automated Planning and Scheduling, ICAPS 2014, Portsmouth, New Hampshire, USA, June 21-26, 2014*.

</div>

<div id="ref-ScalaT15" class="csl-entry">

Scala, Enrico, and Pietro Torasso. 2015. “Deordering and Numeric Macro Actions for Plan Repair.” *Proceedings of the Twenty-Fourth International Joint Conference on Artificial Intelligence, IJCAI 2015, Buenos Aires, Argentina, July 25-31, 2015*, 1673–81.

</div>

<div id="ref-fdss" class="csl-entry">

Seipp, Jendrik, and Gabriele Röger. 2018. “Fast Downward Stone Soup 2018.” *The Ninth International Planning Competition. Description of Participant Planners of the Deterministic Track*.

</div>

<div id="ref-siddiqui-haslum:ai12" class="csl-entry">

Siddiqui, F. H., and P. Haslum. 2012. “Block-Structured Plan Deordering.” *25th Australasian Joint Conference*, LNAI, vol. 7691: 803–14.

</div>

<div id="ref-thiebaux2013planning" class="csl-entry">

Thiébaux, Sylvie, Carleton Coffrin, Hassan Hijazi, and John Slaney. 2013. “Planning with MIP for Supply Restoration in Power Distribution Systems.” *Proceedings of the International Joint Conference on Artificial Intelligence*.

</div>

<div id="ref-DBLP:journals/jar/VallatiCMH21" class="csl-entry">

Vallati, Mauro, Lukás Chrpa, Thomas Leo McCluskey, and Frank Hutter. 2021. “On the Importance of Domain Model Configuration for Automated Planning Engines.” *J. Autom. Reason.* 65 (6): 727–73.

</div>

<div id="ref-DBLP:conf/aaai/VallatiMSCM16" class="csl-entry">

Vallati, Mauro, Daniele Magazzeni, Bart De Schutter, Lukás Chrpa, and Thomas Leo McCluskey. 2016. “Efficient Macroscopic Urban Traffic Models for Reducing Congestion: A PDDL+ Planning Approach.” *Proceedings of the Thirtieth AAAI Conference on Artificial Intelligence*, 3188–94.

</div>

<div id="ref-yahsp3" class="csl-entry">

Vidal, Vincent. 2014. “YAHSP3 and YAHSP3-MT in the 8th International Planning Competition.” *The Eighth IPC. Description of Participant Planners of the Deterministic Track*, 64–65.

</div>

</div>

[^1]: <http://ipc.icaps-conference.org>

[^2]: <http://ipc.icaps-conference.org>

[^3]: For each SpMl CSM which cannot be incrementally built there exists an equivalent SpMl CSM we can incrementally build (see Proposition <a href="#prop:multilock" data-reference-type="ref" data-reference="prop:multilock">1</a> for details).

[^4]: For the IPC 2011 domains, we used provided problem generators while for the IPC 2008 domains, we selected the tasks from the provided sets of bootstrap tasks. For the deterministic track domains, we used problem instances from the optimal track, if available, or the satisficing track otherwise.

[^5]: Our code and benchmarks can be found at: <https://github.com/lchrpa/CSMs>.

[^6]: By “submacros” we mean macros assembled from subsequences of operators the CSMs we refer to were assembled
