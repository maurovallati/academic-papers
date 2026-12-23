---
title: "The Power of Reformulation: From Validation to Planning in PDDL+"
authors: ["Francesco Percassi", "Enrico Scala", "Mauro Vallati"]
venue: "Proceedings of the Thirty-Second International Conference on Automated Planning and Scheduling, ICAPS 2022, Singapore (virtual), June 13-24, 2022"
year: 2022
type: "conference"
url: "https://ojs.aaai.org/index.php/ICAPS/article/view/19812"
pages: "288-296"
publisher: "AAAI Press"
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:conf/aips/PercassiSV22"
abstract: "allows the formal specification of systems representing mixed discrete-continuous representation, under both discrete and continuous dynamics; this expressiveness is pivotal in real-world applications. An important aspect is the capability of validating plans obtained by planning systems, and assessing their compliance against the domain's model. Unfortunately, a very limited number of validation tools are capable of dealing with tasks. To overcome this problem, in this work we propose an approach that allows exploiting any domain-independent or planning engine for validating plans. We introduce a set of translations that, given a plan and the corresponding task, generate a new or whose solvability is bound to the validity of the considered plan. We empirically evaluate the usefulness of the proposed approach on a range of benchmarks under an interpretation of time that can be either continuous (through a translation) and discrete (through a or a translation)."
---

> **Author accepted manuscript.** Francesco Percassi, Enrico Scala, Mauro Vallati. The Power of Reformulation: From Validation to Planning in PDDL+. Proceedings of the Thirty-Second International Conference on Automated Planning and Scheduling, ICAPS 2022, Singapore (virtual), June 13-24, 2022, 2022.

# The Power of Reformulation: From Validation to Planning in PDDL+

Francesco Percassi, Enrico Scala, Mauro Vallati

## Abstract

allows the formal specification of systems representing mixed discrete-continuous representation, under both discrete and continuous dynamics; this expressiveness is pivotal in real-world applications. An important aspect is the capability of validating plans obtained by planning systems, and assessing their compliance against the domain's model. Unfortunately, a very limited number of validation tools are capable of dealing with tasks. To overcome this problem, in this work we propose an approach that allows exploiting any domain-independent or planning engine for validating plans. We introduce a set of translations that, given a plan and the corresponding task, generate a new or whose solvability is bound to the validity of the considered plan. We empirically evaluate the usefulness of the proposed approach on a range of benchmarks under an interpretation of time that can be either continuous (through a translation) and discrete (through a or a translation).

# Introduction

The nature of real-world applications often necessitates the ability to represent and reason in terms of hybrid discrete/continuous changes. In automated planning, this necessity lead to the design of a dedicated language called <span class="smallcaps">pddl+</span>(Fox and Long 2006), that supports the compact encoding of hybrid models involving mixed discrete/continuous effects, processes, exogenous events, and continuous change. Hybrid <span class="smallcaps">pddl+</span> problems are notoriously hard to cope with, due to the intrinsic difficulties of reasoning with numeric variables (Helmert 2002), and time in an intertwined way.

The importance of validation for automated planning has long been recognised in both domain-independent planning (McCluskey and Porteous 1997) and in space applications (Penix et al. 1998). In real-world applications validation is a crucial process to assess the overall quality of a planning model as well as the correctness of the planning process as a whole (Bensalem et al. 2014; McCluskey et al. 2017). In particular, plan validation plays a major role in real-world applications, as it aims at checking if a given plan is executable and produces a final state where all the goal conditions are satisfied, given a corresponding planning knowledge model.

The flagship tool for plan validation is $`\textsc{Val}`$(Howey et al. 2004; Fox et al. 2005), which supports the validation of plans of a large number of <span class="smallcaps">pddl</span> planning formalisms, e.g., <span class="smallcaps">pddl2.1</span>(Fox and Long 2003), $`\textsc{pddl3}`$(Gerevini et al. 2009) and <span class="smallcaps">pddl+</span>(Fox and Long 2006). The exacerbated complexity of <span class="smallcaps">pddl+</span> problems is also reflected in the increased complexity of validating <span class="smallcaps">pddl+</span> solution plans against the corresponding <span class="smallcaps">pddl+</span> knowledge models (Howey et al. 2004). On top of that, it is also arguable that the reliance on a single software tool for validating complex hybrid plans from disparate real-world applications lays itself open to faults due to potential bugs or limited support of <span class="smallcaps">pddl+</span> language features. To mitigate the mentioned issues, one approach is to extend the number of validating tools (see for instance <span class="smallcaps">inval</span>[^1]). However, the development of such tools for <span class="smallcaps">pddl+</span> is extremely time-consuming and demanding – and this is one of the reasons why there is just one validation tool available.

A different line of research looked into the reformulation of the validation task into theorem proving (Abdulaziz and Lammich 2018). This has the advantage of reducing the possibility of bugs but is currently limited to classical planning formalism. Arguably, there is a wide availability of planning engines. Their exploitation as part of a validation framework would be beneficial to tackle the issues mentioned above related to the reliance on a single validation system. In this work, we propose an innovative reformulation-based methodology for validating <span class="smallcaps">pddl+</span> plans, that allows one to tap into the available pool of domain-independent planning engines. More specifically, we introduce a set of translations that, given a <span class="smallcaps">pddl+</span> task and a solution plan, allows one to generate a corresponding *validating* <span class="smallcaps">pddl+</span> task whose solvability is intrinsically related to the validity of the considered solution plan against the <span class="smallcaps">pddl+</span> model. In this way, any planning engine that supports <span class="smallcaps">pddl+</span> can also be used to validate <span class="smallcaps">pddl+</span> solutions, thus significantly extending the range of software tools available for the validation process. Further, according to the characteristics of the planning engine, the validity of a solution can be tested against different semantics. The use of engines that exploit a discretisation-based approach to <span class="smallcaps">pddl+</span>, such as <span class="smallcaps">enhsp</span> (Scala et al. 2016), allows demonstrating the validity of a plan with respect to the discrete semantics, while the use of engines capable of reasoning over a continuous timeline, like <span class="smallcaps">SMTPlan</span>(Cashmore et al. 2020), allows to test the validity with regards to the continuous semantics. Further, leveraging the work by Percassi et al. (2021) to translate <span class="smallcaps">pddl+</span> tasks into numeric <span class="smallcaps">pddl2.1</span>(level 2) tasks, we introduce an optimised translation that allows extending the pool of planning engines to include those that support <span class="smallcaps">pddl2.1</span>. Our approach enables the validation of domain models using non-polynomial dynamics, and the validation of plans under discrete semantics (Percassi et al. 2021). We are not aware of approaches that are capable of handling these two aspects.

Our empirical analysis assesses the merits of the proposed approach and evaluates the usefulness of the introduced translations over a large set of <span class="smallcaps">pddl+</span> benchmarks under both discrete and continuous semantics.

# Background

In this section we report on the <span class="smallcaps">pddl+</span> problem (Fox and Long 2006). We specify our problems using propositional formulas over numeric and Boolean conditions defined over sets of numeric and Boolean variables. A numeric condition is of the form $`\ensuremath{\langle \xi \bowtie 0 \rangle}`$ with $`\xi`$ being a numeric expression, and $`\bowtie \in \{\leq, <, =, >, \geq\}`$. A Boolean condition is of the form $`f = \ensuremath{\{\top, \bot\}}`$ with $`f`$ being a Boolean variable.

A <span class="smallcaps">pddl+</span> planning problem $`\Pi`$ is the tuple $`\ensuremath{\langle  F, X, I, G, A, E, P  \rangle}`$ in which each element is detailed in the following. $`F`$ and $`X`$ are the Boolean and numeric variables. Numeric variables take values from $`\mathbb{R}`$. $`I`$ is the description of the initial state, expressed as a full assignment to all variables in $`X`$ and $`F`$. $`G`$ is the description of the goal, expressed as a formula. $`A`$ and $`E`$ are the sets of actions and events, respectively. Actions and events are pairs $`\ensuremath{\langle p,e \rangle}`$ where $`p`$ is a formula and $`e`$ is a set of conditional effects of the form $`c \triangleright e`$. Each conditional effect $`c \triangleright e`$ is such that (i) $`c`$ is a formula and (ii) $`e`$ is a set of Boolean assignments of the form $`\ensuremath{\langle f := \ensuremath{\{\bot, \top\}} \rangle}`$ or numeric assignments of the form $`\ensuremath{\langle \ensuremath{\{asgn,inc,dec\}}, x, \xi \rangle}`$ where $`\xi`$ is a numeric expression. $`P`$ is a set of processes. A process is a pair $`\ensuremath{\langle p,e' \rangle}`$ where $`p`$ is a formula and $`e'`$ is a set of numeric continuous effects expressed as pairs $`\ensuremath{\langle x, \xi \rangle}`$ where $`\xi`$ is the net derivative of $`x`$.

Let $`a = \ensuremath{\langle p,e \rangle}`$ be an action/event/process, we use $`\textit{pre}(a)`$ to refer to the precondition $`p`$ of $`a`$, and $`\textit{eff}(a)`$ to the effect $`e`$ of $`a`$. Moreover, in the following we will use $`a`$, $`\rho`$, and $`\varepsilon`$ to refer to a generic action, process, and event, respectively. In order to make the notation more concise, Boolean conditions and assignments of the form $`\ensuremath{\langle f = \bot \rangle}`$ ($`\ensuremath{\langle f := \bot \rangle}`$) and $`\ensuremath{\langle f = \top \rangle}`$ ($`\ensuremath{\langle f:= \top \rangle}`$) are shortened to $`f`$ and $`\lnot f`$, and conditional effects of the form $`\ensuremath{\top \triangleright e}`$ are rewritten as $`e`$.

A <span class="smallcaps">pddl+</span> plan $`\pi_t`$ is a pair $`\ensuremath{\langle  \pi, \langle t_s, t_e \rangle  \rangle}`$ where: $`\pi = \langle a_1, t_1 \rangle ,...,\langle a_{n}, t_{n} \rangle`$ with $`t_i \in \mathbb{Q}`$ is a sequence of time-stamped actions; $`\langle t_s, t_e \rangle`$, with $`t_s, t_e \in \mathbb{Q}`$ and $`t_s \leq t_e`$, is the envelope within which $`\pi`$ is performed. We say that $`\pi_t`$ is well-formed iff $`\forall~i,j \in [1..n]`$ and $`i < j`$, then $`t_i \leq t_j`$ and $`t_s \leq t_i \leq t_e`$ hold. Hereinafter we consider just well-formed plans.

Intuitively, a <span class="smallcaps">pddl+</span> problem consists in finding plans along a potentially infinite timeline, whilst conforming to a number of processes and events that may change the state of the world as time goes by. Both processes and events are applied as soon as their preconditions become satisfied (must transitions); differently, actions are decisions that need to be taken (may transitions).

Following Percassi et al. (2021) and Shin and Davis (2005), we formalise the <span class="smallcaps">pddl+</span> semantics through the notion of time points, histories and the projection of a plan given a domain. We assume the reader is familiar with well known notions of action/event applicability, and use in the rest $`\gamma(s,\cdot)`$ to denote the state resulting by applying either an action/event ($`\gamma(s,a)`$) or a sequence of action/events ($`\gamma(s,\ensuremath{\langle a_1,...,a_n \rangle})`$) in a state $`s`$.

A time point $`T`$ is a pair $`\ensuremath{\langle t,n \rangle}`$ where $`t \in \mathbb{R}`$ and $`n \in \mathbb{N}`$. Time points over $`\mathbb{R} \times \mathbb{N}`$ are ordered lexicographically. A history $`\mathcal{H}`$ over an interval $`\mathcal{I} =[T_s, T_e]`$ maps each time point in $`\mathcal{I}`$ into a situation. A “situation at time point $`T`$” is the tuple $`\mathcal{H}(T) = \langle\mathcal{H}_{A}(T), \mathcal{H}_s(T) \rangle`$, where $`\mathcal{H}_{A}(T)`$ is the sequence of actions executed at time point $`T`$ and $`\mathcal{H}_{s}(T)`$ is a state, i.e., an assignment to all variables in $`X`$ and $`F`$ at time point $`T`$. We denote by $`\mathcal{H}_{s}(T)[v]`$ and $`\mathcal{H}_{s}(T)[\xi]`$ the value assumed by $`v \in F \cup X`$ and by a numeric expression $`\xi`$, respectively, in state $`s`$ at time $`T`$. $`\ensuremath{E_\textit{trigg} (} T)`$ indicates the sequence of active events in $`T`$. $`T`$ is a significant time point (STP) of $`\mathcal{H}`$ over $`\mathcal{I}`$ iff either at least an action is applied ($`\mathcal{H}_A(T) \neq \ensuremath{\langle  \rangle}`$), a non empty sequence of events is triggered ($`\ensuremath{E_\textit{trigg} (} T) \neq \ensuremath{\langle  \rangle}`$),[^2] at least a process $`\rho`$ has started or stopped, the precondition of $`\rho`$ becomes (un)satisfied, or there has been a discrete change just before. A history $`\mathcal{H}`$ is monotonous over a real interval $`\mathcal{I}_t`$ if there are no STPs in $`\mathcal{I}_t`$.

The validity of plans can be determined both over a continuous or a discrete interpretation of time. Both require the definition of a PDDL+ plan (discrete) projection.

<div id="def:plan_projection" class="defi">

**Definition 1** (<span class="smallcaps">pddl+</span> plan projection). *We say that $`\mathcal{H}^\pi`$ is a projection of $`\pi_t`$ which starts in $`I`$ iff $`\mathcal{H}^\pi`$ induces a sequence of STPs $`T_\mathcal{H} =  \ensuremath{\langle T_0 =\ensuremath{\langle t_s,0 \rangle},...,T_{m} = \ensuremath{\langle t_{e},n_{m} \rangle}  \rangle}`$ such that $`\mathcal{H}^\pi`$ is defined over $`\mathcal{I} = [T_0, T_m]`$ with $`\mathcal{H}^\pi_s(T_0)= I`$, $`\mathcal{H}^\pi_A(T_m) = \ensuremath{\tup}`$, $`\ensuremath{E_\textit{trigg} (} T_m) = \ensuremath{\tup}`$ and, for $`i \in [0..m]`$, the following rules hold:*

- *$`E_\textit{trigg}(T_i) \not = \ensuremath{\tup}`$ iff $`\mathcal{H}_s^\pi(T_{i+1}) = \gamma(\mathcal{H}_s^\pi(T_i), \ensuremath{E_\textit{trigg} (} T_i))`$, $`\mathcal{H}_A^\pi(T_i) = \ensuremath{\tup}`$, $`t_{i+1} = t_i`$ and $`n_{i+1} = n_i + 1`$;*

- *$`\mathcal{H}^\pi_A(T_i) \not = \ensuremath{\tup}`$ iff $`\mathcal{H}_s^\pi(T_{i+1}) = \gamma(\mathcal{H}_s^\pi(T_{i}), \mathcal{H}^\pi_A(T_i))`$, $`E_\textit{trigg}(T_i) = \ensuremath{\tup}`$, $`t_{i+1} = t_i`$ and $`n_{i+1} = n_i + 1`$;*

- *for each $`\langle a_i, t_i \rangle, \langle a_j, t_j \rangle \in \pi`$, with $`i < j`$ and $`t_i = t_j`$ there exists $`T_k , T_z \in  T_\mathcal{H}`$ such that $`a_i \in \mathcal{H}_{A}^\pi(T_k)`$ and $`a_j \in \mathcal{H}_{A}^\pi(T_z)`$ where $`t_k = t_z = t_i`$ and $`n_k < n_z`$;*

- *$`\mathcal{H}^\pi`$ is monotonous over $`\mathcal{I}_t = (t_i, t_{i+1})`$, iff $`t_{i+1} > t_i`$ and for each $`t \in \mathcal{I}_t`$ and for each $`x \in X`$, we have that:*

</div>

<div id="def:valid_pddlplus_plan" class="defi">

**Definition 2** (Valid <span class="smallcaps">pddl+</span> plan). *$`\pi_t`$ is valid plan for $`\Pi`$ iff $`\mathcal{H}^\pi_s(T_m) \models G`$ and, for each $`a \in \mathcal{H}^{\pi}_A(T)`$ with $`T \in \mathcal{I}`$, $`\mathcal{H}_{s}^\pi(T) \models \textit{pre}(a)`$.*

</div>

For the <span class="smallcaps">pddl+</span> plan discrete projection we make use of a fixed discretisation step $`\delta \in \mathbb{Q}`$. $`\delta`$ implies that time points can only be of the form $`\ensuremath{\langle t = \delta \cdot n, n' \rangle}`$ with $`n,n'\in \mathbb{N}`$. We use $`\mathcal{H}`$ to indicate a history in the continuous context while $`\mathds{H}`$ to indicate a history in the discrete context. Under a discretised semantics, the net derivative expressions are discretised using $`\Delta(\xi, \delta) = \xi \cdot \delta`$. For example, let $`\ensuremath{\langle x, 1.5 \cdot y \rangle}`$ ($`\dot{x} = 1.5 \cdot y`$) and $`\delta = 2`$ be a continuous numeric effect and a discretisation parameter, the discretised expression of $`x`$ is equal to $`\Delta(1.5 \cdot y, \delta) = 3 \cdot y`$.

<div id="def:pddlplus_discrete_proj" class="defi">

**Definition 3** (<span class="smallcaps">pddl+</span> plan discrete projection). *We say that $`\mathds{H}^\pi`$ is a *discrete projection of $`\pi_t`$ which starts in $`I`$* iff $`\mathds{H}^\pi`$ induces the STPs $`T_\mathds{H} =  \ensuremath{\langle T_0 =\ensuremath{\langle t_s,0 \rangle},...,T_m = \ensuremath{\langle t_e,n_m \rangle}  \rangle}`$ where either $`t_{i+1}`$ = $`t_{i} + \delta`$ or $`t_{i+1}`$ = $`t_{i}`$ and, for $`i \in [0..m]`$, we have R1–R3 as for Definition <a href="#def:plan_projection" data-reference-type="ref" data-reference="def:plan_projection">1</a> and R4 substituted with the following:*

- *for each pair of contiguous significant time points $`T_i =\langle t_{i}, n_i \rangle`$, $`T_{i+1} = \langle t_{i+1}, 0 \rangle`$ such that $`t_{i+1} = t_i + \delta`$, the value of each numeric variable $`x \in X`$ is updated as:
  ``` math
  \begin{equation*}
              \mathds{H}_s^\pi(T_{i+1})[x] =  \mathds{H}_s^\pi(T_i)[x] + 
              \hspace{-1cm}
              \sum_{
              \substack{
              \ensuremath{\langle x', \xi \rangle} \in \textit{eff}{(\rho)}, \;x'=x\\
              % \tup{p,e'} \in 
              \rho \in 
              % \{\tup{p,e'} \in P, \mathds{H}_s^\pi(T_i) \models p\}
              \{\rho \in P, \;\mathds{H}_s^\pi(T_i) \models \textit{pre}(\rho)\}
              }
              }
              \hspace{-1cm}
              {
              \mathds{H}^\pi_s(T_i)[\Delta(\xi, \delta)]}
              \label{eqn:discrete_update_rule}
  \end{equation*}
  ```*

  *and values of unaffected variables remain unchanged (frame-axiom).*

</div>

With reference to the rules R1–R4 of Defs. <a href="#def:plan_projection" data-reference-type="ref" data-reference="def:plan_projection">1</a> and <a href="#def:pddlplus_discrete_proj" data-reference-type="ref" data-reference="def:pddlplus_discrete_proj">3</a>, R1 (R2) states that if at least an action (event) is executed (triggered) in a significant time point $`\ensuremath{\langle t,n \rangle}`$, then there necessarily exists a successor, i.e., $`\ensuremath{\langle t,n+1 \rangle}`$, whose state associated is calculated by simply applying the discrete effects of the action(s) (event(s)). R3 is used to enforce how actions of a <span class="smallcaps">pddl+</span> plan $`\pi`$ are projected over an history, preserving their original ordering in case they share the same time-stamp in $`\pi`$. R4 in Def. <a href="#def:plan_projection" data-reference-type="ref" data-reference="def:plan_projection">1</a> is used to enforce how a numeric variable change continuously over time according to the active processes in those monotonous temporal intervals. R4 in Def. <a href="#def:pddlplus_discrete_proj" data-reference-type="ref" data-reference="def:pddlplus_discrete_proj">3</a>, is used to enforce how a numeric variables changes when time advances for a discrete quantum of time $`\delta`$.

<div id="def:valid_delta_pddlplus_plan" class="defi">

**Definition 4** (Valid <span class="smallcaps">pddl+</span> plan under $`\delta`$ discretisation). *$`\pi_t`$ is a valid plan for $`\Pi`$ under $`\delta`$ discretisation iff $`\mathds{H}_s^\pi(T_m) \models G`$ and, for each $`T \in \mathcal{I}`$ such that $`\mathds{H}^\pi_A(T) \not = \ensuremath{\tup}`$, then $`\mathcal{H}_{s}^\pi(T) \models \textit{pre}(a)`$.*

</div>

In this paper, we are interested in the validation problem. That is, we are given a <span class="smallcaps">pddl+</span> problem and a plan, and we want to see whether such a plan is a valid solution plan for the problem over a continuous timeline or under a discretisation parameter $`\delta`$.

<div id="def:validation_problem" class="defi">

**Definition 5** ((Discrete) Validation Problem). *Let $`\Pi`$ be a <span class="smallcaps">pddl+</span> problem, $`\pi_t`$ be a plan for $`\Pi`$. The *validation problem* aims at establishing whether $`\pi_t`$ is valid for $`\Pi`$. The *discrete validation problem* aims at establishing whether $`\pi_t`$ is valid for $`\Pi`$ under $`\delta \in \mathbb{Q}`$ discretisation.*

</div>

<span class="smallcaps">pddl2.1</span> is the fragment of <span class="smallcaps">pddl+</span> where there is no time; from a syntactical perspective, this is reflected in the absence of events and processes. A <span class="smallcaps">pddl2.1</span> problem simply looks for sequences of actions that are applicable in the initial state and yields a state satisfying the goal. In the next section, we briefly survey a technique that solves the <span class="smallcaps">pddl+</span> problem through a translation into a <span class="smallcaps">pddl2.1</span> specification.

## Solving Discrete <span class="smallcaps">pddl+</span> via Numeric Planning

As shown by Percassi et al. (2021), a <span class="smallcaps">pddl+</span> problem can be transformed into a numeric one using two different translations, i.e., <span class="smallcaps">exp</span> and <span class="smallcaps">poly</span>. Such encodings called $`\Pi_\textsc{exp}`$ and $`\Pi_\textsc{poly}`$ can be used to seek discrete valid <span class="smallcaps">pddl+</span> plans. The key idea in both translations consists in transforming all the processes and events into regular actions and forcing the occurrence of such actions when the planner decides to move time forward. The glaring difference between $`\Pi_\textsc{exp}`$ and $`\Pi_\textsc{poly}`$ is in how the processes’ specifications are transferred into the actions. Indeed, $`\Pi_\textsc{exp}`$ devises a single action with exponentially many conditional effects, while $`\Pi_\textsc{poly}`$ decomposes all processes in a polynomial number of actions. $`\Pi_\textsc{poly}`$ turned out more effective than $`\Pi_\textsc{exp}`$ (Percassi et al. 2021), therefore we turn our attention on this translation. We summarise the event-free translation step.

Let $`\Pi = \ensuremath{\langle  F, X, I, G, A,  \emptyset, P \rangle}`$ be an event-free <span class="smallcaps">pddl+</span> problem, and let $`\delta \in \mathbb{Q}`$ be a discretisation parameter, <span class="smallcaps">poly</span> generates a new <span class="smallcaps">pddl2.1</span> problem $`\Pi_{\textsc{poly}} = \ensuremath{\langle  F \cup D \cup \{\textit{pause}\}, X \cup \ensuremath{X^{\textit{cp}}}, I, G \wedge \lnot \textit{pause}, A_c \cup A_P \cup \ensuremath{\{\textit{start},\textit{end}\}}, c  \rangle}`$ such that:
``` math
\begin{align*}
     \ensuremath{X^{\textit{cp}}}&= \{x^{\textit{copy}} \; \mid \; x \in X \}
     ~
     D =  \bigcup_{\substack{\textit{ne} \in \textit{eff}(\rho)\\ \rho \in P}}\ensuremath{\{\ensuremath{\textit{done}}_\textit{ne}\}}\\
     A_c                &= \{\ensuremath{\langle  \textit{pre}(a) \land \lnot \textit{pause}, \textit{eff}(a) \rangle} \mid a \in A\}\\
% \end{align*}
% \begin{align*}    
     \textit{start}&= \ensuremath{\langle \lnot \textit{pause}, \ensuremath{\{\textit{pause}\}} \cup \ensuremath{\bigcup_{x \in X}\ensuremath{\{\ensuremath{\langle asgn, x^{\textit{copy}}, x \rangle}\}}} \rangle} \\
     \textit{end}&= \ensuremath{\langle \bigwedge_{\ensuremath{\textit{done}}_{}\in D} \ensuremath{\textit{done}}_{} \wedge \textit{pause},
     	                       \ensuremath{\{\neg \textit{pause}\}} \cup \bigcup_{\ensuremath{\textit{done}}_{}\in D}\{\neg \ensuremath{\textit{done}}_{}\}   \rangle}\\
     A_P                &= 
     \bigcup_{\substack{\textit{ne}:\textit{\ensuremath{\langle x,\xi \rangle}} \in \textit{eff}(\rho)\\ \rho \in P}}
                           \ensuremath{\{\ensuremath{\langle \textit{pause}\land \lnot \ensuremath{\textit{done}}_{\textit{ne}},
                           			%\cond{\sigma(\pre(p),\xcopy)}{\tup{op,x,
                           			\{\ensuremath{\sigma(\textit{pre}(\rho),\ensuremath{X^{\textit{cp}}}) \triangleright \\} &\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;{\ensuremath{\{\ensuremath{\langle inc, x,
                           				\Delta(\delta,\sigma(\xi,\ensuremath{X^{\textit{cp}}}) \rangle}\}}}\} \cup \{\ensuremath{\textit{done}}_{\textit{ne}}\}
                           				 \rangle}\}} \\
\end{align*}
```
Whenever the passage of a discrete amount of time $`\delta`$ has to be simulated within $`\ensuremath{\Pi_{\textsc{poly}}}`$, the sequence of actions $`\textit{wait}= \ensuremath{\langle \textit{start}, seq(A_P), \textit{end} \rangle}`$ ($`seq(A_P)`$ is any permutation of all $`A_P`$ actions) is enforced to be performed. A thorough discussion of this discretising translation is referred to the work by Percassi et al. (2021).

# Validation via Translation

This section proposes a collection of translations for producing, given a <span class="smallcaps">pddl+</span> task $`\Pi`$ and a plan $`\pi_t`$ for $`\Pi`$, a new *<span class="smallcaps">pddl+</span>* problem $`\Pi_{\mathcal{V}}^{\pi_t}`$, where $`\mathcal{V}`$ denotes a specific translation. This <span class="smallcaps">pddl+</span> problem is built in such a way that finding a solution for it is equivalent to answering the following question: *is $`\pi_t`$ valid for $`\Pi`$?* Conversely, proving that $`\Pi_{\mathcal{V}}^{\pi_t}`$ is unsolvable is equivalent to demonstrating that $`\pi_t`$ is invalid for $`\Pi`$.

We propose a basic translation first, namely $`\ensuremath{{\mathcal{V}_0}}`$, and then two optimisations separately addressing two problems with $`\ensuremath{{\mathcal{V}_0}}`$, namely $`\ensuremath{{\mathcal{V}_{\text{U}}}}`$ and $`\ensuremath{{\mathcal{V}_\text{D}}}`$. After presenting these translations, we will discuss how these can be concatenated with <span class="smallcaps">poly</span> and <span class="smallcaps">exp</span>, obtaining a set of translations that generate a <span class="smallcaps">pddl2.1</span> task. This way the pool of validation systems can be expanded even further; not only we can use <span class="smallcaps">pddl+</span> planners, but also <span class="smallcaps">pddl2.1</span> planners.

### $`{\mathcal{V}_0}`$ translation

Here, we present the simplest translation for producing a <span class="smallcaps">pddl+</span> validating task, namely $`{\mathcal{V}_0}`$. The idea is to generate a new <span class="smallcaps">pddl+</span> problem in which the actions belonging to $`\pi_t`$ are the only executable ones. These actions have to be performed according to what is prescribed by the plan, that is, applying them in their respective time-stamps and preserving their order of execution.

Let $`\Pi = \ensuremath{\langle  F, X, I, G, A, E, P  \rangle}`$ be a <span class="smallcaps">pddl+</span> problem, and let $`\pi_t = \ensuremath{\langle \pi, \ensuremath{\langle t_s, t_e \rangle} \rangle}`$ be a plan for $`\Pi`$. $`{\mathcal{V}_0}`$ produces a new validating <span class="smallcaps">pddl+</span> problem $`\Pi_\ensuremath{{\mathcal{V}_0}}^{\pi_t} = \ensuremath{\langle F \cup F_A \cup \ensuremath{\{ \textsc{t}\}}, X \cup \ensuremath{\{\ensuremath{ \textit{time} }\}}, I \cup{ \ensuremath{\{ \adone__0, \ensuremath{\langle \ensuremath{ \textit{time} }:= t_s \rangle}, \textsc{t}\}} }, G \land \adone__n \land \ensuremath{\langle \ensuremath{ \textit{time} }= t_e \rangle}, A_\pi, E,  P  \cup { \ensuremath{\{ \ensuremath{ \rho_{\ensuremath{ \textit{time} }} }\}} }  \rangle}`$[^3] such that $`\ensuremath{ \rho_{\ensuremath{ \textit{time} }} }= \ensuremath{\langle \textsc{t}, \ensuremath{\{\ensuremath{\langle \ensuremath{ \textit{time} }, 1 \rangle}\}} \rangle}`$ and:
``` math
\begin{align*}
    F_A   & = \bigcup_{i=0}^{n = |\pi|} { \ensuremath{\{ \adone__i \}} } \\
    A_\pi & = \bigcup_{
    \substack{
    \ensuremath{\langle a_i, t_i \rangle} \textit{ in } \pi
    % \\
    % i \in \set{1,...,n}
    }
    } \ensuremath{\{\ensuremath{\langle  \textit{pre}(a_i) \land \adone__{i-1} \land \lnot \adone__{i} \land \ensuremath{\langle \ensuremath{ \textit{time} }= t_i \rangle},\\
    &\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\textit{eff}(a_i) \cup \ensuremath{\{\adone__i\}} \rangle} \}}
    % BOUND te
    %P_{t_e} & = \bigcup_{\rho \in P}
    % \set{
    % \tup{ {\pre(\rho) \land \tup{\timefunct < t_e}}, \eff(\rho) }} \\
\end{align*}
```
$`\Pi_{\mathcal{V}_0}^{\pi_t}`$ contains a new process, i.e. $`\rho_{\ensuremath{ \textit{time} }}`$. Such a process is always active and its only purpose is to progress time explicitly using the numeric variable $`\textit{time}`$. Keeping track of the elapsed time is necessary to perform the $`\pi`$ actions at their respective time-stamps.

$`{\mathcal{V}_0}`$ restricts the actions $`A`$ of $`\Pi`$ to $`A_\pi`$ of $`\Pi_\ensuremath{{\mathcal{V}_0}}`$; it indeed only considers the actions in $`\pi`$. An action $`a \text{ in } A`$ is added to $`A_{\pi}`$ iff it exists $`\ensuremath{\langle a_i, t_i \rangle} \textit{ in }\pi`$ such that $`a = a_i`$ (note that there can be multiple occurrences of the same action in $`A_\pi`$ if $`a`$ appears more than once in the plan). If this condition holds, then $`a`$ is appropriately modified by extending its precondition so that $`a`$ can be performed only whenever $`\textit{time}`$ is equal to $`t_i`$ ($`\ensuremath{\langle \ensuremath{ \textit{time} }= t_i \rangle}`$). Furthermore, these actions are extended in their preconditions and effects through the novel $`F_A`$ predicates so that they can be performed by following the prescribed order and executed at most once.

<div id="zzero_ex" class="ex">

**Example 1** ($`{\mathcal{V}_0}`$ translation). *Let $`\Pi = \ensuremath{\langle F, X, I, G, A, \emptyset, P \rangle}`$ be a <span class="smallcaps">pddl+</span> problem without events encompassing one Boolean variable, i.e., $`F = \ensuremath{\{f_1\}}`$, two numeric variables, i.e., $`X = \ensuremath{\{x_1, x_2\}}`$ and one process $`\rho_1 = \ensuremath{\langle x_1 > 0, \ensuremath{\{\ensuremath{\langle x_2, 1 \rangle}\}} \rangle}`$ (i.e., $`P = \ensuremath{\{\rho_1\}}`$). Furthermore, let $`\pi_t = \ensuremath{\langle \pi, \ensuremath{\langle 0, 10 \rangle} \rangle}`$ be a <span class="smallcaps">pddl+</span> plan for $`\Pi`$, where $`\pi = \ensuremath{\langle \ensuremath{\langle a_1, 1 \rangle}, \ensuremath{\langle a_2,5 \rangle}, \ensuremath{\langle a_3, 5 \rangle}, \ensuremath{\langle a_4, 10 \rangle} \rangle}`$. Actions in $`\pi`$ are such that: $`\ensuremath{\{a_1 = \ensuremath{\langle f_1, \ensuremath{\{\lnot f_1\}} \rangle}, a_2 = \ensuremath{\langle \lnot f_1, \ensuremath{\{f_1\}} \rangle}, a_3 = \ensuremath{\langle \ensuremath{\langle x_1>0 \rangle}, \ensuremath{\{\ensuremath{\langle inc, x_1, 1 \rangle}\}} \rangle}, a_4 = \ensuremath{\langle \ensuremath{\langle x_1 < 0 \rangle}, \ensuremath{\{\ensuremath{\langle inc, x_2, 1 \rangle}\}} \rangle}\}} \subset A`$.*

*$`{\mathcal{V}_0}`$ produces the validating <span class="smallcaps">pddl+</span> task $`\ensuremath{\Pi_{\mathcal{V}_0}^{\pi_t}}= \ensuremath{\langle F \cup \ensuremath{\{\adone__0, \adone__1, \adone__2, \adone__3, \adone__4, \textsc{t}\}}, X \cup \ensuremath{\{\ensuremath{ \textit{time} }\}}, I \cup \ensuremath{\{\adone__0, \ensuremath{\langle \ensuremath{ \textit{time} }:= 0 \rangle}, \textsc{t}\}}, G \land {\ensuremath{\langle \ensuremath{ \textit{time} }= 10 \rangle}}, \ensuremath{\{a'_1, a'_2, a'_3, a'_4\}}, \emptyset, \ensuremath{\{\rho_1, \ensuremath{\langle \textsc{t}, \ensuremath{\{\ensuremath{\langle \ensuremath{ \textit{time} }, 1 \rangle}\}} \rangle}\}} \rangle}`$ where:
``` math
\begin{align*}
    % a1
    a'_1 =&\ensuremath{\langle f_1 \land \adone__0 \land 
    \lnot \adone__1
    \land \ensuremath{\langle \ensuremath{ \textit{time} }= 1 \rangle}, \ensuremath{\{\lnot f_1, \adone__1\}} \rangle}\\ 
    % a2
    a'_2 =&\ensuremath{\langle \lnot f_1 \land \adone__1 
    \lnot \adone__2
    \land \ensuremath{\langle \ensuremath{ \textit{time} }= 5 \rangle},\ensuremath{\{f_1, \lnot \adone__1\}} \rangle}\\
    % a3
    a'_3 =&\ensuremath{\langle \ensuremath{\langle x_1 > 0 \rangle} \land \adone__2 
    \land \lnot \adone__3
    \land \ensuremath{\langle \ensuremath{ \textit{time} }= 5 \rangle},
    %\\& 
    \ensuremath{\{\ensuremath{\langle inc, x_1, 1  \rangle},
    \adone__3\}} \rangle}\\ 
    %a4
    a'_4 =&\ensuremath{\langle \ensuremath{\langle x_1 < 0 \rangle} \land \adone__3 \land \lnot \adone__4\land \ensuremath{\langle \ensuremath{ \textit{time} }= 10 \rangle}, 
    % \\&
    \ensuremath{\{ \ensuremath{\langle inc, x_2, 1 \rangle},{ \adone__4}\}} \rangle}
\end{align*}
```*

</div>

<div id="th:correctness" class="theo">

**Theorem 1** (Soundness and completeness of $`\mathcal{V}_0`$). *Let $`\Pi = \ensuremath{\langle F,X,I,G,A,E,P \rangle}`$ be a <span class="smallcaps">pddl+</span> problem, let $`\pi_t`$ be a plan for $`\Pi`$, and let $`\Pi_{\mathcal{V}_0}^{\pi_t}`$ be the <span class="smallcaps">pddl+</span> validating task obtained by using $`\mathcal{V}_{0}`$. It follows that $`\pi_t`$ is valid for $`\Pi`$ iff $`\Pi_{\mathcal{V}_0}^{\pi_t}`$ admits a solution.*

</div>

<div class="proof">

*Proof Sketch.* ($`\Rightarrow`$) Let $`\pi_t = \ensuremath{\langle \pi, \ensuremath{\langle 0, t_e \rangle} \rangle}`$ be a valid plan for $`\Pi`$ (assume w.l.o.g. $`t_s = 0`$), and let $`\pi'_{t} = \ensuremath{\langle \pi_{\mathcal{V}_0}, \ensuremath{\langle 0, t_e \rangle} \rangle}`$ a plan for $`\Pi_{\mathcal{V}_0}^{\pi_t}`$ where, for each $`\ensuremath{\langle a_i, t_i \rangle}`$ in $`\pi`$ there is $`\ensuremath{\langle a'_i, t_i \rangle}`$ in $`\pi_{\mathcal{V}_0}`$, where $`a'_i \in A_\pi`$ is the corresponding action of $`a_i \in A`$, executed at time $`t_i`$, compiled according to $`{\mathcal{V}_0}`$.

The extensions of $`\Pi_{\mathcal{V}_0}^{\pi_t}`$ w.r.t. $`\Pi`$ do not affect the goal $`G`$ and the original preconditions of the actions $`A`$. The novel process $`\rho_{\ensuremath{ \textit{time} }}`$ affects only the novel $`\textit{time}`$ numeric variable, synchronising it with the actual time elapsed. The compiled actions are copies of the original actions except for the $`\textit{time}`$ condition in the preconditions, and the assignments over $`F_A`$ variables. Let $`\mathcal{H}`$ and $`\mathcal{H}'`$ be the <span class="smallcaps">pddl+</span> plan projections of $`\pi_t`$ and $`\pi'_t`$, respectively and let $`\tau`$ and $`\tau'`$ be the sequences of states associated to each STPs of $`\mathcal{H}`$ and $`\mathcal{H}'`$, i.e., $`\tau=\ensuremath{\langle \mathcal{H}_s(T_0), ..., \mathcal{H}_s(T_m) \rangle}`$ and $`\tau'=\ensuremath{\langle \mathcal{H}'_s(T_0), ...,\mathcal{H}'_s(T_{m}) \rangle}`$. Given the aforementioned premises, proceed by induction over $`\tau`$ ($`\tau'`$), and show that (i) if the $`\ensuremath{\langle a_i, t_i \rangle}`$ actions of $`\pi`$ are applicable, so the corresponding ones $`\ensuremath{\langle a'_i, t_i \rangle}`$ are too (*instantaneous transition*), and (ii) numeric variables $`X`$ change as time passes in $`\Pi_{\mathcal{V}_0}^{\pi_t}`$ in the same way as they change when time passes in $`\Pi`$ (*temporal transition*). This also entails reaching the goal.

($`\Leftarrow`$) Let $`\pi'_t = \ensuremath{\langle \pi_{\mathcal{V}_0}, \ensuremath{\langle 0, t_e \rangle} \rangle}`$ be a valid plan for $`\Pi_{\mathcal{V}_0}^{\pi_t}`$, and let $`\pi_{t} = \ensuremath{\langle \pi, \ensuremath{\langle 0, t_e \rangle} \rangle}`$ a plan for $`\Pi`$ built as follows: for each $`\ensuremath{\langle a'_i, t_i \rangle}`$ in $`\pi_{\mathcal{V}_0}`$ there is $`\ensuremath{\langle a_i, t_i \rangle}`$ in $`\pi`$, where $`a_i \in A`$ is the original action of $`a'_i \in A_\pi`$ that can be obtained by removing from $`a'_i`$ the conditions and assignments concerning $`\textit{time}`$ and \_, respectively. As noted in the opposite direction, the $`\Pi_{\mathcal{V}_0}^{\pi_t}`$ extension w.r.t. $`\Pi`$ affects only the novel variables. Then, since $`\Pi`$ is a reduced version of $`\Pi_{\mathcal{V}_0}^{\pi_t}`$, it is easy to notice that the operators of $`\pi`$ are still applicable if their correspondents of $`\pi_{\mathcal{V}_0}`$ are, and numeric variables change as time passes in $`\Pi`$ in the same way when time passes in $`\Pi_{\mathcal{V}_0}^{\pi_t}`$. ◻

</div>

This baseline has a weakness. The state-space induced by $`\ensuremath{{\mathcal{V}_0}}`$ is dense of dead-ends, i.e., states beyond which there is no solution. Indeed, all states where $`\ensuremath{ \textit{time} }> t_e`$ are dead-ends as they do not belong to the envelope $`\ensuremath{\langle t_s, t_e \rangle}`$ prescribed by the plan. Despite this, $`{\mathcal{V}_0}`$ allows their exploration.

The translations presented below, i.e., $`{\mathcal{V}_{\text{U}}}`$ and $`{\mathcal{V}_\text{D}}`$, are aimed to overcome this problem by explicitly avoiding these dead-ends.

### $`{\mathcal{V}_{\text{U}}}`$ translation

The main idea of the $`{\mathcal{V}_{\text{U}}}`$ translation is to avoid some dead-ends through an explicit constraint on the numeric variable $`\textit{time}`$. This constraint disallows the occurrence of any process whenever time gets beyond what is prescribed by the plan. More precisely, let $`\Pi = \ensuremath{\langle  F, X, I, G, A, E, P  \rangle}`$ be a <span class="smallcaps">pddl+</span> problem, and let $`\pi_t = \ensuremath{\langle \pi, \ensuremath{\langle t_s, t_e \rangle} \rangle}`$ be a plan for $`\Pi`$, $`{\mathcal{V}_{\text{U}}}`$ produces a new validating <span class="smallcaps">pddl+</span> problem $`\Pi_\ensuremath{{\mathcal{V}_{\text{U}}}}^{\pi_t} = \ensuremath{\langle F \cup F_A \cup \ensuremath{\{\textsc{t}\}}, X \cup \ensuremath{\{\ensuremath{ \textit{time} }\}}, I \cup{ \ensuremath{\{ \adone__0, \ensuremath{\langle \ensuremath{ \textit{time} }:= t_s \rangle}, \textsc{t}\}} }, G \land \adone__n \land \ensuremath{\langle \ensuremath{ \textit{time} }= t_e \rangle}, A_\pi, E,  P_{\text{U}}  \rangle}`$. The $`\Pi_{\ensuremath{{\mathcal{V}_{\text{U}}}}}`$ problem has a similar structure to what produced using $`{\mathcal{V}_0}`$, with the following difference:
``` math
\begin{align*}
    P_{\text{U}} & = \bigcup_{\rho \in P \cup \ensuremath{\{\ensuremath{ \rho_{\ensuremath{ \textit{time} }} }\}}}
    \ensuremath{\{
    \ensuremath{\langle  {\ensuremath{\langle \ensuremath{ \textit{time} }< t_e \rangle} \land \textit{pre}(\rho) }, \textit{eff}(\rho)  \rangle}\}}
\end{align*}
```
All processes in $`\Pi`$, including $`\rho_{\ensuremath{ \textit{time} }}`$, are extended with the same precondition, i.e., $`\ensuremath{\langle \ensuremath{ \textit{time} }< t_e \rangle}`$, so that, when time flows beyond $`t_e`$, then the processes $`P_{\text{U}}`$ can not cause any change. In other words, after $`t_e`$, the environment gets static.

### $`{\mathcal{V}_\text{D}}`$ translation

Even with $`{\mathcal{V}_{\text{U}}}`$, it is still possible to do some unnecessary search for our validation problem.

Consider a plan $`\pi_t = \ensuremath{\langle  \pi = \ensuremath{\langle \ensuremath{\langle  a1, 0 \rangle}, \ensuremath{\langle  a2, 10  \rangle}  \rangle} , \ensuremath{\langle 0, 10 \rangle}  \rangle}`$ for a <span class="smallcaps">pddl+</span> task $`\Pi`$. The action $`a2`$ executed at time $`10`$ achieves the goal of $`\Pi`$, but its applicability is subordinated to the execution of $`a1`$ at time $`0`$. Given $`\Pi_{\ensuremath{{\mathcal{V}_{\text{U}}}}}^{\pi_t}`$, the planner can choose at time 0 whether to execute $`a1`$ or to explore states with higher timings. Yet, this second choice will prevent the execution of $`a2`$ at time 10, necessary to reach the goal.

The following translation, namely $`{\mathcal{V}_\text{D}}`$, prevents situations like this by introducing fresh events that make everything else inapplicable when some timing condition is reached. This variant requires some notation. More precisely, let $`\pi_t = \ensuremath{\langle \pi = \ensuremath{\langle \ensuremath{\langle a_1, t_1 \rangle},...,\ensuremath{\langle a_{n}, t_{n} \rangle} \rangle}, \ensuremath{\langle t_s, t_e \rangle} \rangle}`$ be a <span class="smallcaps">pddl+</span> plan, and let $`t \in \mathbb{Q}`$, we indicate with $`\pi(t)`$ the sub-sequence of $`\pi`$ containing all actions with time-stamp $`t`$, and ordered so as to preserve the order given by $`\pi`$. $`\pi`$ can therefore be reshaped as a sequence of sub-sequences each containing actions with identical time-stamp, i.e., $`\pi = \pi(t'_1) \cdot ... \cdot \pi(t'_{m})`$, where, if $`t_s < t_e`$, then $`m \in [2...n + 2]`$, $`t'_1 = t_s`$ and $`t'_m = t_e`$. Note that the sub-sequences placed at the extremes of $`\pi`$ may be empty if no action is executed at time $`t_s`$ and $`t_e`$. Let $`\pi(t')`$ be a non empty sub-sequence of actions of $`\pi`$, $`last(\pi(t'))`$ denotes the position of the last action of $`\pi(t')`$ with respect to $`\pi`$. Furthermore we define the set of sub-intervals induced by $`\pi_t`$ as follows $`\ensuremath{\mathcal{I}(\pi_t)}= \bigcup_{i=1}^{m-1}\ensuremath{\{ \ensuremath{\langle t'_i, t'_{i+1} \rangle} \}}`$. We clarify this notations with an example.

<div id="ex_notation" class="ex">

**Example 2** (Introductory notation). *Let $`\pi_t = \ensuremath{\langle  \pi = \ensuremath{\langle \ensuremath{\langle a_1, 1 \rangle}, \ensuremath{\langle a_2,5 \rangle}, \ensuremath{\langle a_3, 5 \rangle}, \ensuremath{\langle a_4, 10 \rangle} \rangle}, \ensuremath{\langle 0, 10 \rangle} \rangle}`$ be a <span class="smallcaps">pddl+</span> plan. $`\pi`$ can be reshaped as $`\pi = {\pi(0) \cdot \pi(1) \cdot \pi(5) \cdot \pi(10)}`$, where $`\pi(0) = \ensuremath{\langle  \rangle}`$, $`\pi(1) = \ensuremath{\langle \ensuremath{\langle a_1, 1 \rangle} \rangle}`$, $`\pi(5) = \ensuremath{\langle \ensuremath{\langle a_2,5 \rangle}, \ensuremath{\langle a_3, 5 \rangle} \rangle}`$ and $`\pi(10) = \ensuremath{\langle \ensuremath{\langle a_4, 10 \rangle} \rangle}`$. We get that $`last(\pi(0))`$ is undefined ($`\pi(0) = \ensuremath{\langle  \rangle}`$), $`last(\pi(1))= 1`$ ($`a_1`$ is the last action of $`\pi(1)`$ and the first of $`\pi_t`$), $`last(\pi(5)) = 3`$ ($`a_3`$ is the last action of $`\pi(5)`$ and the third of $`\pi_t`$) and $`last(\pi(10)) = 4`$ ($`a_4`$ is the last action of $`\pi(10)`$ and the fourth of $`\pi_t`$). The sub-intervals of $`\pi_t`$ are thus defined as $`\ensuremath{\mathcal{I}(\pi_t)}= \ensuremath{\{\ensuremath{\langle 0, 1 \rangle}, \ensuremath{\langle 1, 5 \rangle}, \ensuremath{\langle 5, 10 \rangle}\}}`$.*

</div>

Let $`\Pi = \ensuremath{\langle  F, X, I, G, A, E, P  \rangle}`$ be a <span class="smallcaps">pddl+</span> problem, and let $`\pi_t = \ensuremath{\langle \pi, \ensuremath{\langle t_s, t_e \rangle} \rangle}`$ a plan for $`\Pi`$, $`{\mathcal{V}_\text{D}}`$ produces a new validating <span class="smallcaps">pddl+</span> problem $`\Pi_\ensuremath{{\mathcal{V}_\text{D}}}^{\pi_t} = \ensuremath{\langle F \cup F_A \cup \ensuremath{\{\textsc{t}\}}, 
X \cup \ensuremath{\{\ensuremath{ \textit{time} }\}}, 
I \cup{ \ensuremath{\{ \adone__0, \ensuremath{\langle  \ensuremath{ \textit{time} }:= t_s \rangle}, \textsc{t}\}} }, 
G \land \adone__n \land \ensuremath{\langle \ensuremath{ \textit{time} }= t_e \rangle} \land \textsc{t}, 
A_\pi, 
E \cup E_{\text{D}}, 
P_\text{D} \cup { \ensuremath{\{ \ensuremath{ \rho_{\ensuremath{ \textit{time} }} }\}} }  \rangle}`$. $`\Pi_{\ensuremath{{\mathcal{V}_{\text{U}}}}}^{\pi_t}`$ has a similar structure to that produced using $`{\mathcal{V}_0}`$, with the following differences:
``` math
\begin{align*}
E_\text{D} &= \hspace{-0.45cm} \bigcup_{
\substack{\pi(t') \textit{ in } \pi\\
\pi(t') \not = \ensuremath{\langle  \rangle} \land t' \not = t_e
}
} \hspace{-0.45cm} \ensuremath{\{\ensuremath{\langle 
\ensuremath{\langle \ensuremath{ \textit{time} }> t' \rangle} \land \lnot \adone__{\ensuremath{\textit{last}}(\pi(t'))} \land \textsc{t},  \ensuremath{\{\lnot \textsc{t}\}} \rangle}
\}}
\\
P_\text{D} &= \bigcup_{\rho \in P}\ensuremath{\{\ensuremath{\langle \textit{pre}(\rho) \land \textsc{t}, \textit{eff}(\rho) \rangle}\}}
\end{align*}
```
The events $`E`$ of $`\Pi`$ are extended in $`\Pi_{\ensuremath{{\mathcal{V}_\text{D}}}}^{\pi_t}`$ with the set of novel events $`E_{\text{D}}`$. Each event $`\varepsilon \in E_{\text{D}}`$ refers to a non-empty sub-sequence $`\pi(t')`$ of $`\pi`$ and is triggered whenever time flows beyond $`t'`$ without the last $`\pi(t')`$ action being performed, i.e., when the predicate $`\adone__{\ensuremath{\textit{last}}(\pi_{t'})}`$ is still false. Each triggered event $`\varepsilon \in E_{\text{D}}`$ makes $`\textsc{t}`$ false, making the goal unreachable and every process unable to change the state of the world (note that <span class="smallcaps">t</span> is added to each process and it required to be true in the goal $`G \land \adone__n \land \ensuremath{\langle  \ensuremath{ \textit{time} }= t_e  \rangle} \land \textsc{t}`$). The <span class="smallcaps">t</span> variable is also added to the precondition of each fresh event since an event, when triggered, has to self-deactivate (Fox and Long 2006).

### Composition of $`{\mathcal{V}_{\text{U}}}`$ and $`{\mathcal{V}_\text{D}}`$

$`{\mathcal{V}_{\text{U}}}`$ and $`{\mathcal{V}_\text{D}}`$ can be combined in a new schema that incorporates both enhancements denoted with $`\ensuremath{{\mathcal{V}_{\text{U}\text{D}}}}= \ensuremath{{\mathcal{V}_{\text{U}}}}\circ \ensuremath{{\mathcal{V}_\text{D}}}`$.

<div class="ex">

**Example 3** ($`{\mathcal{V}_{\text{U}\text{D}}}`$ translation - Continuing on Ex. <a href="#zzero_ex" data-reference-type="ref" data-reference="zzero_ex">1</a>). *Let $`\Pi`$ be a <span class="smallcaps">pddl+</span> task and let $`\pi_t`$ be a plan for $`\Pi`$ as defined in Example <a href="#zzero_ex" data-reference-type="ref" data-reference="zzero_ex">1</a>. $`{\mathcal{V}_{\text{U}\text{D}}}`$ produces the validating <span class="smallcaps">pddl+</span> task $`\Pi_\ensuremath{{\mathcal{V}_{\text{U}\text{D}}}}^{\pi_t} = 
\ensuremath{\langle F \cup 
\ensuremath{\{\adone__0, \adone__1, \adone__2, \adone__3, \adone__4, \textsc{t}\}},
% \cup 
% \textcolor{blue}{\set{\adone__1^+, \adone__2^+, \adone__3^+, \adone__4^+}}, 
X \cup \ensuremath{\{\ensuremath{ \textit{time} }\}}, 
I \cup{ \ensuremath{\{ \adone__0, \ensuremath{\langle  \ensuremath{ \textit{time} }:= 0 \rangle}, {\textsc{t}}\}} }, 
G \land \adone__n \land \ensuremath{\langle \ensuremath{ \textit{time} }= 10 \rangle} \land {\textsc{t}}, 
{A_\pi}, {E_{\text{D}}}, {P_{\text{UD}}}  \rangle}`$.*

*We show how the events $`E_{\text{D}}`$ are generated. The sub-sequences placed at the extremes of the plan, i.e., $`\pi_{t=0}`$, and $`\pi_{t=10}`$, do not generate events as $`\pi_{t=0} = \ensuremath{\tup}`$ while $`\pi_{t=10} \not = \ensuremath{\tup}`$ but $`t = 10 = t_e`$, and then they are not considered in generating $`E_\text{D}`$. The sub-sequences $`\pi_{t=1} = \ensuremath{\langle a_1 \rangle} \not = \ensuremath{\langle   \rangle}`$, with $`\ensuremath{\textit{last}}(\pi_{t=1}) = 1`$, and $`\pi_{t=5} = \ensuremath{\langle a_2, a_3 \rangle} \not = \ensuremath{\tup}`$, with $`\ensuremath{\textit{last}}(\pi_{t=5}) = 3`$, generate two dead-ends events which are $`\varepsilon_{\text{D}}^{1}`$ and $`\varepsilon_{\text{D}}^{5}`$, respectively (where the superscript denotes the time-stamps they refer to). According to $`E_{\text{D}}`$ definition, we get that $`E_{\text{D}} = \ensuremath{\{ 
\varepsilon_{\text{D}}^{1},
\varepsilon_{\text{D}}^{5}
\}}`$ where $`\varepsilon_{\text{D}}^{1} = \ensuremath{\langle  \ensuremath{\langle \ensuremath{ \textit{time} }> 1 \rangle} \land \lnot \adone__1 \land \textsc{t}, \ensuremath{\{\lnot \textsc{t}\}}  \rangle}`$ and $`\varepsilon_{\text{D}}^{5} = \ensuremath{\langle  
\ensuremath{\langle \ensuremath{ \textit{time} }> 5 \rangle} \land \lnot \adone__3 \land \textsc{t}, \ensuremath{\{\lnot \textsc{t}\}} \rangle}`$. Note that, by construction of $`E_{\text{D}}`$, $`\pi_{t=0}`$ and $`\pi_{t=10}`$ do not generate any unnecessary events. In the first case, because, since no actions are performed when $`t_s = 0 \leq \ensuremath{ \textit{time} }< 5`$, time can flow without further preconditions, in the second case because time can not flow beyond $`t_e = 10`$.*

*Finally, we get that $`P_{\text{UD}} = \ensuremath{\{\rho'_1, \rho'_2, \ensuremath{ \rho_{\ensuremath{ \textit{time} }} }'\}}`$ where $`\rho'_1 = \ensuremath{\langle  \ensuremath{\langle \ensuremath{ \textit{time} }< 10 \rangle} \land \ensuremath{\langle x_1 > 0 \rangle} \land \textsc{t}, \ensuremath{\{\ensuremath{\langle x_2, 1 \rangle}\}}  \rangle}`$, $`\rho'_2 = \ensuremath{\langle  \ensuremath{\langle \ensuremath{ \textit{time} }< 10 \rangle} \land \ensuremath{\langle x_2 > 0 \rangle} \land \textsc{t}, \ensuremath{\{\ensuremath{\langle x_1, x_2 \rangle}, \ensuremath{\langle x_2, x_1^2 \rangle}\}}  \rangle}`$ and $`\ensuremath{ \rho_{\ensuremath{ \textit{time} }} }' = \ensuremath{\langle  \ensuremath{\langle \ensuremath{ \textit{time} }< 10 \rangle} \land \textsc{t}, \ensuremath{\{\ensuremath{\langle \ensuremath{ \textit{time} }, 1 \rangle}\}} \rangle}`$.*

</div>

<figure id="wf">
<img src="figures/FLOW.png" />
<figcaption>Workflow for producing a numeric validating task. The <em>upper</em> part describes the workflow for <span class="math inline">$\mathcal{V}\!\circ\!\textsc{poly}$</span> with <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="script">𝒱</mi><mo>∈</mo><mrow><mo stretchy="false" form="prefix">{</mo><msub><mi mathvariant="script">𝒱</mi><mn>0</mn></msub><mo>,</mo><msub><mi mathvariant="script">𝒱</mi><mtext mathvariant="normal">U</mtext></msub><mo>,</mo><msub><mi mathvariant="script">𝒱</mi><mtext mathvariant="normal">D</mtext></msub><mo>,</mo><msub><mi mathvariant="script">𝒱</mi><mrow><mtext mathvariant="normal">U</mtext><mtext mathvariant="normal">D</mtext></mrow></msub><mo stretchy="false" form="postfix">}</mo></mrow></mrow><annotation encoding="application/x-tex">\mathcal{V} \in \ensuremath{\{\ensuremath{{\mathcal{V}_0}}, \ensuremath{{\mathcal{V}_{\text{U}}}}, \ensuremath{{\mathcal{V}_\text{D}}}, \ensuremath{{\mathcal{V}_{\text{U}\text{D}}}}\}}</annotation></semantics></math>, while the <em>lower</em> part describes the workflow for <span class="math inline">$\textsc{poly}^\mathcal{V}$</span>. <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msubsup><mi mathvariant="normal">Π</mi><mi mathvariant="script">𝒱</mi><msub><mi>π</mi><mi>t</mi></msub></msubsup><annotation encoding="application/x-tex">\Pi_\mathcal{V}^{\pi_t}</annotation></semantics></math> is a <span class="smallcaps">pddl+</span> validating task while <span class="math inline">$\Pi_{\mathcal{V} \circ \textsc{poly}}^{\pi_t}$</span> and <span class="math inline">$\Pi^{\pi_t}_{\textsc{poly}^{\mathcal{V}}}$</span> are <span class="smallcaps">pddl2.1</span> ones.</figcaption>
</figure>

## Optimising <span class="smallcaps">pddl+</span> to <span class="smallcaps">pddl2.1</span> translation

All schemata proposed so far can be concatenated with the <span class="smallcaps">poly</span> translation from <span class="smallcaps">pddl+</span> to <span class="smallcaps">pddl2.1</span> presented by Percassi et al. (2021). As <span class="smallcaps">poly</span> is sound and complete, exploiting Theorem <a href="#th:correctness" data-reference-type="ref" data-reference="th:correctness">1</a>, we can feed the validating <span class="smallcaps">pddl+</span> encoding (obtained by any of the previous translations) to <span class="smallcaps">poly</span>, and use the resulting <span class="smallcaps">pddl2.1</span> formulation to validate <span class="smallcaps">pddl+</span> plans, too. That is, we can use a simpler numeric planner to check whether a <span class="smallcaps">pddl+</span> plan is valid or not under discrete semantics by checking if the problem is solvable or not. However, both the optimisations presented, i.e., $`{\mathcal{V}_{\text{U}}}`$ and $`{\mathcal{V}_\text{D}}`$, are not effective when the resulting formulation is given to <span class="smallcaps">poly</span>. Indeed, the *start* action computed by <span class="smallcaps">poly</span> completely obscures the given optimisations. In fact, under $`{\mathcal{V}_{\text{U}}}`$, <span class="smallcaps">poly</span> makes useless the precondition added to the processes: the action *start* does not require that $`\ensuremath{ \textit{time} }> t_e`$. Similarly, under $`{\mathcal{V}_\text{D}}`$, <span class="smallcaps">poly</span> makes irrelevant the dead-end events. Every $`\varepsilon \in E_{\text{D}}`$, when triggered, makes the propositional variables <span class="smallcaps">t</span> false, and, as above, the *start* is not aware of <span class="smallcaps">t</span>.

To overcome these limitations, we propose a variant of <span class="smallcaps">poly</span> specifically designed for supporting validation; we call such a translation $`\textsc{poly}^\mathcal{V}`$. Such a variant is designed to be combined with $`\ensuremath{{\mathcal{V}_0}}`$ for producing a <span class="smallcaps">pddl2.1</span> problem that mimics the optimisations in $`{\mathcal{V}_{\text{U}\text{D}}}`$. $`\textsc{poly}^\mathcal{V}`$ is based on the encoding of <span class="smallcaps">poly</span>, and extends it by taking the knowledge about the validation problem into account. $`\textsc{poly}^\mathcal{V}`$ replaces the initialisation action *start* of <span class="smallcaps">poly</span> with a set of actions defined in such a way that one and only one of them can be performed in each sub-interval induced by $`\pi_t`$.

The set of start actions $`\textit{START}_{\ensuremath{\mathcal{I}(\pi_t)}}`$ are defined as follows.
``` math
\begin{align*}
    \ensuremath{\textit{START}_{\ensuremath{\mathcal{I}(\pi_t)}}}&= \hspace{-0.7cm}\bigcup_{\substack{
    \ensuremath{\langle t'_i, t'_{i+1} \rangle} \in \ensuremath{\mathcal{I}(\pi_t)}
    }}
    \hspace{-0.7cm}
    \ensuremath{\{\ensuremath{\langle \textit{pre}(\textit{start}) \land \textit{Done}(t'_i) \land \ensuremath{\langle \ensuremath{ \textit{time} }\geq t'_i \rangle} \land\\ 
    &\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\ensuremath{\langle \ensuremath{ \textit{time} }< t'_{i+1} \rangle}, 
    \textit{eff}(\textit{start}) \rangle}
    \}}\\
    \textit{Done}(t'_i) &= \begin{cases}
        \adone__{\ensuremath{\textit{last}}(\pi(t'))} \text{ if } \pi(t') \not = \ensuremath{\langle  \rangle}
        \\
        \textsc{t}\text{ otherwise }
        \end{cases}
\end{align*}
```
$`\textit{START}_{\ensuremath{\mathcal{I}(\pi_t)}}`$ encompasses a specific action *start* for each temporal sub-interval $`\ensuremath{\langle t'_i, t'_{i+1} \rangle} \in \ensuremath{\mathcal{I}(\pi_t)}`$; such an action can only be performed when (i) $`t'_{i}\leq \ensuremath{ \textit{time} }< t'_{i+1}`$, and (ii) when all the actions having the time-stamp equal to $`t'_i`$, i.e., those in $`\pi(t'_i)`$, have been performed. Let $`\Pi = \ensuremath{\langle F, X, I, G, A, \emptyset, P \rangle}`$ be an event-free <span class="smallcaps">pddl+</span> problem, and let $`\pi_t`$ a <span class="smallcaps">pddl+</span> plan for $`\Pi`$, $`\textsc{poly}^\mathcal{V}`$ produces a <span class="smallcaps">pddl2.1</span> validating task $`\Pi^{\pi_t}_{\ensuremath{\textsc{poly}^\mathcal{V}}} = \ensuremath{\langle F \cup D \cup \ensuremath{\{\textit{pause}, \textsc{t}\}} \cup F_A, X \cup X^{\textit{copy}} \cup \ensuremath{\{\ensuremath{ \textit{time} }\}}, I \cup \ensuremath{\{\adone__0, \ensuremath{\langle \ensuremath{ \textit{time} }:= t_s  \rangle}, \textsc{t}\}}, G \land \lnot \textit{pause}\land \adone__{n} \land \ensuremath{\langle \ensuremath{ \textit{time} }= t_e  \rangle} \land \textsc{t}, A'_{\pi} \cup A_P \cup \ensuremath{\textit{START}_{\ensuremath{\mathcal{I}(\pi_t)}}}\cup \ensuremath{\{\textit{end}\}}, c \rangle}`$, where $`A'_\pi = \ensuremath{\{\ensuremath{\langle \textit{pre}(a) \land \lnot \textit{pause}, \textit{eff}(a) \rangle}, \; a \in A_\pi\}}`$ and $`A_\pi`$ is defined as $`{\mathcal{V}_0}`$.

Figure <a href="#wf" data-reference-type="ref" data-reference="wf">1</a> compares the workflow to generate a <span class="smallcaps">pddl2.1</span> problem using the naive concatenation $`\mathcal{V}\!\circ\!\textsc{poly}`$ where $`\mathcal{V} \in \ensuremath{\{\ensuremath{{\mathcal{V}_0}}, \ensuremath{{\mathcal{V}_{\text{U}}}}, \ensuremath{{\mathcal{V}_\text{D}}}, \ensuremath{{\mathcal{V}_{\text{U}\text{D}}}}\}}`$ (top) with the validation sensitive translation $`\textsc{poly}^\mathcal{V}`$(bottom). As it is possible to observe, the main difference is that the validation sensitive translation takes in input the <span class="smallcaps">pddl+</span> plan too, and uses this to split and precondition the simulation through the above mechanism.

# Experimental Analysis

<div class="table*">

<table>
<thead>
<tr>
<th colspan="2" style="text-align: center;"></th>
<th colspan="7" style="text-align: center;"><p><span class="smallcaps">Blind</span></p></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
<td colspan="3" style="text-align: center;"><p><span class="smallcaps">pddl+</span></p></td>
<td colspan="4" style="text-align: center;"><p><span class="smallcaps">pddl2.1</span></p></td>
</tr>
<tr>
<td style="text-align: center;"><p><span>3-9</span></p></td>
<td style="text-align: left;"></td>
<td style="text-align: center;"><p><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi mathvariant="script">𝒱</mi><mn>0</mn></msub><annotation encoding="application/x-tex">{\mathcal{V}_0}</annotation></semantics></math></p></td>
<td style="text-align: center;"><p><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi mathvariant="script">𝒱</mi><mtext mathvariant="normal">U</mtext></msub><annotation encoding="application/x-tex">{\mathcal{V}_{\text{U}}}</annotation></semantics></math></p></td>
<td style="text-align: center;"><p><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi mathvariant="script">𝒱</mi><mrow><mtext mathvariant="normal">U</mtext><mtext mathvariant="normal">D</mtext></mrow></msub><annotation encoding="application/x-tex">{\mathcal{V}_{\text{U}\text{D}}}</annotation></semantics></math></p></td>
<td style="text-align: center;"><p><span class="math inline">${\mathcal{V}_0\!\circ\!\textsc{poly}}$</span></p></td>
<td style="text-align: center;"><p><span class="math inline">${\mathcal{V}_{\text{U}}\!\circ\!\textsc{poly}}$</span></p></td>
<td style="text-align: center;"><p><span class="math inline">${\mathcal{V}_{\text{UD}}\circ\textsc{poly}}$</span></p></td>
<td style="text-align: center;"><p><span class="math inline">$\textsc{poly}^\mathcal{V}$</span></p></td>
</tr>
<tr>
<td rowspan="8" style="text-align: center;"><table>
<tbody>
<tr>
<td style="text-align: center;">Expanded</td>
</tr>
<tr>
<td style="text-align: center;">Nodes</td>
</tr>
</tbody>
</table></td>
<td style="text-align: left;"><p><span><span class="smallcaps">Lin-Car</span></span> (10/10)</p></td>
<td style="text-align: center;"><p>95.0/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>67.0/65.9</p></td>
<td style="text-align: center;"><p><span><strong>28.0</strong></span>/<span><strong>26.9</strong></span></p></td>
<td style="text-align: center;"><p>241.0/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>241.0/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>306.0/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>61.0/59.9</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Ot-Car</span></span> (19/19)</p></td>
<td style="text-align: center;"><p>878.3/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>495.0/491.4</p></td>
<td style="text-align: center;"><p><span><strong>75.8</strong></span>/<span><strong>72.6</strong></span></p></td>
<td style="text-align: center;"><p>3663.4/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>3663.4/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>3700.0/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>231.1/224.1</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Lin-Gen</span></span> (10/10)</p></td>
<td style="text-align: center;"><p>7534.3/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>7507.5/7500.0</p></td>
<td style="text-align: center;"><p><span><strong>1014.0</strong></span>/<span><strong>1013.0</strong></span></p></td>
<td style="text-align: center;"><p>136485.0/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>136485.0/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>136485.0/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>16009.5/15993.5</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Utc</span></span> (7/7)</p></td>
<td style="text-align: center;"><p>1417.1/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>1041.0/1036.1</p></td>
<td style="text-align: center;"><p><span><strong>103.7</strong></span>/<span><strong>99.1</strong></span></p></td>
<td style="text-align: center;"><p>34852.1/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>34852.1/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>34852.1/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>2425.0/2219.1</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Baxter</span></span> (17/17)</p></td>
<td style="text-align: center;"><p>139.6/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>85.9/76.9</p></td>
<td style="text-align: center;"><p><span><strong>28.2</strong></span>/<span><strong>26.1</strong></span></p></td>
<td style="text-align: center;"><p>5755.1/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>5755.1/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>5734.4/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>821.4/758.7</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Rover</span></span> (5/5)</p></td>
<td style="text-align: center;"><p>621.6/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>609.4/603.4</p></td>
<td style="text-align: center;"><p><span><strong>160.0</strong></span>/<span><strong>158.0</strong></span></p></td>
<td style="text-align: center;"><p>4238.8/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>4238.8/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>4239.6/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>1066.0/1058.8</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Descent</span></span><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>†</mi><annotation encoding="application/x-tex">\dagger</annotation></semantics></math> (20/20)</p></td>
<td style="text-align: center;"><p>121.5/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>108.0/101.5</p></td>
<td style="text-align: center;"><p><span><strong>42.0</strong></span>/<span><strong>38.3</strong></span></p></td>
<td style="text-align: center;"><p>917.6/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>917.6/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>924.7/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>292.1/269.6</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Hvac</span></span><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>†</mi><annotation encoding="application/x-tex">\dagger</annotation></semantics></math> (16/16)</p></td>
<td style="text-align: center;"><p>2791.2/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>2151.1/2130.2</p></td>
<td style="text-align: center;"><p><span><strong>150.9</strong></span>/<span><strong>147.1</strong></span></p></td>
<td style="text-align: center;"><p>8466.1/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>8466.1/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>10597.4/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>373.9/367.9</p></td>
</tr>
<tr>
<td rowspan="8" style="text-align: center;"><p>CPU-Time</p></td>
<td style="text-align: left;"><p><span><span class="smallcaps">Lin-Car</span></span> (10/10)</p></td>
<td style="text-align: center;"><p>2.2/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>2.2/3.3</p></td>
<td style="text-align: center;"><p>2.2/<span><strong>2.4</strong></span></p></td>
<td style="text-align: center;"><p><span><strong>2.1</strong></span>/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p><span><strong>2.1</strong></span>/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>2.2/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>2.2/2.9</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Ot-Car</span></span> (19/19)</p></td>
<td style="text-align: center;"><p>2.7/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>2.8/2.5</p></td>
<td style="text-align: center;"><p>2.7/<span><strong>2.1</strong></span></p></td>
<td style="text-align: center;"><p><span><strong>2.6</strong></span>/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p><span><strong>2.6</strong></span>/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p><span><strong>2.6</strong></span>/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p><span><strong>2.6</strong></span>/2.4</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Lin-Gen</span></span> (10/10)</p></td>
<td style="text-align: center;"><p>2.1/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>2.2/2.4</p></td>
<td style="text-align: center;"><p><span><strong>2.0</strong></span>/<span><strong>2.0</strong></span></p></td>
<td style="text-align: center;"><p>3.1/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>3.1/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>3.1/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>2.4/2.4</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Utc</span></span> (7/7)</p></td>
<td style="text-align: center;"><p><span><strong>2.3</strong></span>/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p><span><strong>2.3</strong></span>/<span><strong>2.3</strong></span></p></td>
<td style="text-align: center;"><p><span><strong>2.3</strong></span>/<span><strong>2.3</strong></span></p></td>
<td style="text-align: center;"><p>3.1/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>3.2/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>3.1/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>2.9/2.8</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Baxter</span></span> (17/17)</p></td>
<td style="text-align: center;"><p><span><strong>2.0</strong></span>/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p><span><strong>2.0</strong></span>/2.1</p></td>
<td style="text-align: center;"><p><span><strong>2.0</strong></span>/<span><strong>2.0</strong></span></p></td>
<td style="text-align: center;"><p>2.2/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>2.2/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>2.2/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>2.2/2.3</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Rover</span></span> (5/5)</p></td>
<td style="text-align: center;"><p><span><strong>1.9</strong></span>/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p><span><strong>1.9</strong></span>/2.5</p></td>
<td style="text-align: center;"><p><span><strong>1.9</strong></span>/<span><strong>1.9</strong></span></p></td>
<td style="text-align: center;"><p>2.0/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>2.0/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>2.0/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>2.0/2.3</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Descent</span></span><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>†</mi><annotation encoding="application/x-tex">\dagger</annotation></semantics></math> (20/20)</p></td>
<td style="text-align: center;"><p><span><strong>1.8</strong></span>/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p><span><strong>1.8</strong></span>/1.9</p></td>
<td style="text-align: center;"><p><span><strong>1.8</strong></span>/<span><strong>1.8</strong></span></p></td>
<td style="text-align: center;"><p>1.9/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>1.9/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>1.9/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>1.9/2.3</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Hvac</span></span><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>†</mi><annotation encoding="application/x-tex">\dagger</annotation></semantics></math> (16/16)</p></td>
<td style="text-align: center;"><p>2.1/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>2.1/2.3</p></td>
<td style="text-align: center;"><p><span><strong>2.0</strong></span>/<span><strong>2.0</strong></span></p></td>
<td style="text-align: center;"><p><span><strong>2.0</strong></span>/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>2.1/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>2.1/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p><span><strong>2.0</strong></span>/2.3</p></td>
</tr>
<tr>
<td rowspan="8" style="text-align: center;"><p>Coverage</p></td>
<td style="text-align: left;"><p><span><span class="smallcaps">Lin-Car</span></span> (10/10)</p></td>
<td style="text-align: center;"><p>10/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>10/10</p></td>
<td style="text-align: center;"><p>10/10</p></td>
<td style="text-align: center;"><p>10/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>10/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>10/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>10/10</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Ot-Car</span></span> (19/19)</p></td>
<td style="text-align: center;"><p>19/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>19/19</p></td>
<td style="text-align: center;"><p>19/19</p></td>
<td style="text-align: center;"><p>19/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>19/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>19/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>19/19</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Lin-Gen</span></span> (10/10)</p></td>
<td style="text-align: center;"><p>10/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>10/10</p></td>
<td style="text-align: center;"><p>10/10</p></td>
<td style="text-align: center;"><p>10/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>10/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>10/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>10/10</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Utc</span></span> (7/7)</p></td>
<td style="text-align: center;"><p>7/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>7/7</p></td>
<td style="text-align: center;"><p>7/7</p></td>
<td style="text-align: center;"><p>7/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>7/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>7/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>7/7</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Baxter</span></span> (17/17)</p></td>
<td style="text-align: center;"><p>17/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>17/17</p></td>
<td style="text-align: center;"><p>17/17</p></td>
<td style="text-align: center;"><p>17/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>17/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>17/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>17/17</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Rover</span></span> (5/5)</p></td>
<td style="text-align: center;"><p>5/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>5/5</p></td>
<td style="text-align: center;"><p>5/5</p></td>
<td style="text-align: center;"><p>5/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>5/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>5/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>5/5</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Descent</span></span><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>†</mi><annotation encoding="application/x-tex">\dagger</annotation></semantics></math> (20/20)</p></td>
<td style="text-align: center;"><p>20/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>20/20</p></td>
<td style="text-align: center;"><p>20/20</p></td>
<td style="text-align: center;"><p>20/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>20/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>20/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>20/20</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Hvac</span></span><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>†</mi><annotation encoding="application/x-tex">\dagger</annotation></semantics></math> (16/16)</p></td>
<td style="text-align: center;"><p>16/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>16/16</p></td>
<td style="text-align: center;"><p>16/16</p></td>
<td style="text-align: center;"><p>16/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>16/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>16/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>16/16</p></td>
</tr>
<tr>
<td style="text-align: center;"><p><span>1-9</span></p></td>
<td style="text-align: left;"><p><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="normal">Σ</mi><annotation encoding="application/x-tex">\Sigma</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>104/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>104/104</p></td>
<td style="text-align: center;"><p>104/104</p></td>
<td style="text-align: center;"><p>104/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>104/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>104/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>104/104</p></td>
</tr>
<tr>
<td colspan="2" style="text-align: center;"><p>Planning Approach</p></td>
<td colspan="3" style="text-align: center;"><p>A<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mi></mi><mo>*</mo></msup><mo stretchy="false" form="prefix">(</mo><msup><mi>h</mi><mtext mathvariant="italic">𝑎𝑖𝑏𝑟</mtext></msup><mo stretchy="false" form="postfix">)</mo></mrow><annotation encoding="application/x-tex">^*(h^{\textit{aibr}})</annotation></semantics></math></p></td>
<td colspan="4" style="text-align: center;"><p><span class="smallcaps">Metric-FF</span></p></td>
</tr>
<tr>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
<td colspan="3" style="text-align: center;"><p><span class="smallcaps">pddl+</span></p></td>
<td colspan="4" style="text-align: center;"><p><span class="smallcaps">pddl2.1</span></p></td>
</tr>
<tr>
<td style="text-align: center;"><p><span>3-9</span></p></td>
<td style="text-align: left;"></td>
<td style="text-align: center;"><p><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi mathvariant="script">𝒱</mi><mn>0</mn></msub><annotation encoding="application/x-tex">{\mathcal{V}_0}</annotation></semantics></math></p></td>
<td style="text-align: center;"><p><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi mathvariant="script">𝒱</mi><mtext mathvariant="normal">U</mtext></msub><annotation encoding="application/x-tex">{\mathcal{V}_{\text{U}}}</annotation></semantics></math></p></td>
<td style="text-align: center;"><p><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi mathvariant="script">𝒱</mi><mrow><mtext mathvariant="normal">U</mtext><mtext mathvariant="normal">D</mtext></mrow></msub><annotation encoding="application/x-tex">{\mathcal{V}_{\text{U}\text{D}}}</annotation></semantics></math></p></td>
<td style="text-align: center;"><p><span class="math inline">${\mathcal{V}_0\!\circ\!\textsc{poly}}$</span></p></td>
<td style="text-align: center;"><p><span class="math inline">${\mathcal{V}_{\text{U}}\!\circ\!\textsc{poly}}$</span></p></td>
<td style="text-align: center;"><p><span class="math inline">${\mathcal{V}_{\text{UD}}\circ\textsc{poly}}$</span></p></td>
<td style="text-align: center;"><p><span class="math inline">$\textsc{poly}^\mathcal{V}$</span></p></td>
</tr>
<tr>
<td rowspan="8" style="text-align: center;"><p>CPU-Time</p></td>
<td style="text-align: left;"><p><span><span class="smallcaps">Lin-Car</span></span> (10/10)</p></td>
<td style="text-align: center;"><p>2.4/2.5</p></td>
<td style="text-align: center;"><p>2.5/2.6</p></td>
<td style="text-align: center;"><p>2.5/2.5</p></td>
<td style="text-align: center;"><p><strong>1.9</strong>/2.0</p></td>
<td style="text-align: center;"><p>2.0/1.9</p></td>
<td style="text-align: center;"><p>2.1/<strong>1.8</strong></p></td>
<td style="text-align: center;"><p><strong>1.9</strong>/1.9</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Ot-Car</span></span> (19/19)</p></td>
<td style="text-align: center;"><p>2.9/2.8</p></td>
<td style="text-align: center;"><p>2.9/2.8</p></td>
<td style="text-align: center;"><p>3.0/2.7</p></td>
<td style="text-align: center;"><p><strong>1.9</strong>/<strong>1.8</strong></p></td>
<td style="text-align: center;"><p><strong>1.9</strong>/<strong>1.8</strong></p></td>
<td style="text-align: center;"><p>2.1/1.9</p></td>
<td style="text-align: center;"><p>2.0/<strong>1.8</strong></p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Lin-Gen</span></span> (10/10)</p></td>
<td style="text-align: center;"><p><strong>5.0</strong>/<strong>4.0</strong></p></td>
<td style="text-align: center;"><p>5.3/4.2</p></td>
<td style="text-align: center;"><p>5.3/4.3</p></td>
<td style="text-align: center;"><p>19.4/17.4</p></td>
<td style="text-align: center;"><p>22.8/20.3</p></td>
<td style="text-align: center;"><p>22.6/20.8</p></td>
<td style="text-align: center;"><p>23.4/20.5</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Utc</span></span> (7/7)</p></td>
<td style="text-align: center;"><p><strong>2.5</strong>/<strong>2.5</strong></p></td>
<td style="text-align: center;"><p><strong>2.5</strong>/2.6</p></td>
<td style="text-align: center;"><p>2.6/2.6</p></td>
<td style="text-align: center;"><p>5.4/5.9</p></td>
<td style="text-align: center;"><p>5.9/6.2</p></td>
<td style="text-align: center;"><p>6.2/6.7</p></td>
<td style="text-align: center;"><p>3.0/4.8</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Baxter</span></span> (17/17)</p></td>
<td style="text-align: center;"><p>2.0/2.0</p></td>
<td style="text-align: center;"><p>2.1/2.1</p></td>
<td style="text-align: center;"><p>2.1/2.1</p></td>
<td style="text-align: center;"><p><strong>1.5</strong>/<strong>1.5</strong></p></td>
<td style="text-align: center;"><p><strong>1.5</strong>/<strong>1.5</strong></p></td>
<td style="text-align: center;"><p><strong>1.5</strong>/<strong>1.5</strong></p></td>
<td style="text-align: center;"><p><strong>1.5</strong>/<strong>1.5</strong></p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Rover</span></span> (5/5)</p></td>
<td style="text-align: center;"><p><span>2.5</span>/2.7</p></td>
<td style="text-align: center;"><p><span>2.5</span>/2.7</p></td>
<td style="text-align: center;"><p>2.7/2.8</p></td>
<td style="text-align: center;"><p>2.5/<span><strong>2.6</strong></span></p></td>
<td style="text-align: center;"><p>2.4/2.8</p></td>
<td style="text-align: center;"><p><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math>/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></p></td>
<td style="text-align: center;"><p><span><strong>2.2</strong></span>/<span><strong>2.6</strong></span></p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Descent</span></span><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>†</mi><annotation encoding="application/x-tex">\dagger</annotation></semantics></math> (20/20)</p></td>
<td style="text-align: center;"><p><span><strong>2.5</strong></span>/2.7</p></td>
<td style="text-align: center;"><p><span><strong>2.5</strong></span>/<span><strong>2.5</strong></span></p></td>
<td style="text-align: center;"><p>2.6/2.6</p></td>
<td style="text-align: center;"><p><em>na</em>/<em>na</em></p></td>
<td style="text-align: center;"><p><em>na</em>/<em>na</em></p></td>
<td style="text-align: center;"><p><em>na</em>/<em>na</em></p></td>
<td style="text-align: center;"><p><em>na</em>/<em>na</em></p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Hvac</span></span><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>†</mi><annotation encoding="application/x-tex">\dagger</annotation></semantics></math> (16/16)</p></td>
<td style="text-align: center;"><p>3.0/<span><strong>2.6</strong></span></p></td>
<td style="text-align: center;"><p><span><strong>2.9</strong></span>/<span><strong>2.6</strong></span></p></td>
<td style="text-align: center;"><p>3.0/<span><strong>2.6</strong></span></p></td>
<td style="text-align: center;"><p><em>na</em>/<em>na</em></p></td>
<td style="text-align: center;"><p><em>na</em>/<em>na</em></p></td>
<td style="text-align: center;"><p><em>na</em>/<em>na</em></p></td>
<td style="text-align: center;"><p><em>na</em>/<em>na</em></p></td>
</tr>
<tr>
<td rowspan="8" style="text-align: center;"><p>Coverage</p></td>
<td style="text-align: left;"><p><span><span class="smallcaps">Lin-Car</span></span> (10/10)</p></td>
<td style="text-align: center;"><p>10/10</p></td>
<td style="text-align: center;"><p>10/10</p></td>
<td style="text-align: center;"><p>10/10</p></td>
<td style="text-align: center;"><p>10/10</p></td>
<td style="text-align: center;"><p>10/10</p></td>
<td style="text-align: center;"><p>10/10</p></td>
<td style="text-align: center;"><p>10/10</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Ot-Car</span></span> (19/19)</p></td>
<td style="text-align: center;"><p>19/19</p></td>
<td style="text-align: center;"><p>19/19</p></td>
<td style="text-align: center;"><p>19/19</p></td>
<td style="text-align: center;"><p>19/19</p></td>
<td style="text-align: center;"><p>19/19</p></td>
<td style="text-align: center;"><p>19/19</p></td>
<td style="text-align: center;"><p>19/19</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Lin-Gen</span></span> (10/10)</p></td>
<td style="text-align: center;"><p>10/10</p></td>
<td style="text-align: center;"><p>10/10</p></td>
<td style="text-align: center;"><p>10/10</p></td>
<td style="text-align: center;"><p>10/10</p></td>
<td style="text-align: center;"><p>10/10</p></td>
<td style="text-align: center;"><p>10/10</p></td>
<td style="text-align: center;"><p>10/10</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Utc</span></span> (7/7)</p></td>
<td style="text-align: center;"><p>7/7</p></td>
<td style="text-align: center;"><p>7/7</p></td>
<td style="text-align: center;"><p>7/7</p></td>
<td style="text-align: center;"><p>7/7</p></td>
<td style="text-align: center;"><p>7/7</p></td>
<td style="text-align: center;"><p>7/7</p></td>
<td style="text-align: center;"><p>7/7</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Baxter</span></span> (17/17)</p></td>
<td style="text-align: center;"><p>17/17</p></td>
<td style="text-align: center;"><p>17/17</p></td>
<td style="text-align: center;"><p>17/17</p></td>
<td style="text-align: center;"><p>17/17</p></td>
<td style="text-align: center;"><p>17/17</p></td>
<td style="text-align: center;"><p>17/17</p></td>
<td style="text-align: center;"><p>17/17</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Solar-Rover</span></span> (5/5)</p></td>
<td style="text-align: center;"><p>5/5</p></td>
<td style="text-align: center;"><p>5/5</p></td>
<td style="text-align: center;"><p>5/5</p></td>
<td style="text-align: center;"><p>5/5</p></td>
<td style="text-align: center;"><p>5/5</p></td>
<td style="text-align: center;"><p><span><strong>0</strong></span>/<span><strong>0</strong></span></p></td>
<td style="text-align: center;"><p>5/5</p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Descent</span></span><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>†</mi><annotation encoding="application/x-tex">\dagger</annotation></semantics></math> (20/20)</p></td>
<td style="text-align: center;"><p>20/20</p></td>
<td style="text-align: center;"><p>20/20</p></td>
<td style="text-align: center;"><p>20/20</p></td>
<td style="text-align: center;"><p><em>na</em>/<em>na</em></p></td>
<td style="text-align: center;"><p><em>na</em>/<em>na</em></p></td>
<td style="text-align: center;"><p><em>na</em>/<em>na</em></p></td>
<td style="text-align: center;"><p><em>na</em>/<em>na</em></p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span><span class="smallcaps">Hvac</span></span><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>†</mi><annotation encoding="application/x-tex">\dagger</annotation></semantics></math> (16/16)</p></td>
<td style="text-align: center;"><p>16/16</p></td>
<td style="text-align: center;"><p>16/16</p></td>
<td style="text-align: center;"><p>16/16</p></td>
<td style="text-align: center;"><p><em>na</em>/<em>na</em></p></td>
<td style="text-align: center;"><p><em>na</em>/<em>na</em></p></td>
<td style="text-align: center;"><p><em>na</em>/<em>na</em></p></td>
<td style="text-align: center;"><p><em>na</em>/<em>na</em></p></td>
</tr>
<tr>
<td style="text-align: center;"><p><span>1-9</span></p></td>
<td style="text-align: left;"><p><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="normal">Σ</mi><annotation encoding="application/x-tex">\Sigma</annotation></semantics></math></p></td>
<td style="text-align: center;"><p>104/104</p></td>
<td style="text-align: center;"><p>104/104</p></td>
<td style="text-align: center;"><p>104/104</p></td>
<td style="text-align: center;"><p><span><strong>68</strong></span>/<span><strong>68</strong></span></p></td>
<td style="text-align: center;"><p><span><strong>68</strong></span>/<span><strong>68</strong></span></p></td>
<td style="text-align: center;"><p><span><strong>63</strong></span>/<span><strong>63</strong></span></p></td>
<td style="text-align: center;"><p><span><strong>68</strong></span>/<span><strong>68</strong></span></p></td>
</tr>
</tbody>
</table>

</div>

Our experimental analysis aims at corroborating the proposed approach for validating <span class="smallcaps">pddl+</span> plans under discrete and continuous semantics, and discussing how different translations impact the validation activity computationally.

As benchmarks, we used the domains adopted by Percassi et al. (2021) as they include a large variety of planning problems, and we extended their benchmark set with two non-linear domains: <span class="smallcaps">Hvac</span> (Scala et al. 2016) and a modification of <span class="smallcaps">Descent</span> (Piotrowski et al. 2016). The translator and the benchmark suite can be found a https://bit.ly/30gMyNW. For each benchmark domain, we collect between $`10`$ and $`20`$ problem instances. We generated plans for the discrete case using a planning engine while we used a semi-automated approach to generate plans for the continuous case. This process led to a grand total of $`104`$ valid plans for the discrete semantics with $`\delta=1`$. For the continuous semantics experiment, we collected 50 valid plans. To generate invalid plans for the considered domains, for both the continuous and the discrete setting, we modified each of the $`104`$/$`50`$ plans by randomly performing one or more of the following modifications: (i) changing the order of the actions; (ii) changing the wait time between two subsequent actions, and (iii) changing actions’ parameters. To challenge the validation process, we apply these modifications near the end of the plans, e.g., changing the last couple of actions.

We evaluate coverage as the number of instances that a planning engine proves valid/invalid, and CPU-Time, i.e., the time spent by the planning engine to provide an answer. Each experiment ran on an Intel i7-8565U CPU with 1.80GHz, up to $`300`$ CPU-time seconds and with memory limited to 4 GB.

**Discrete Semantics Evaluation.** We consider (i) uniform cost search, hereinafter denoted with <span class="smallcaps">Blind</span>, (ii) A$`^*`$ with the $`h^{\textit{aibr}}`$ heuristic (Scala et al. 2016), hereinafter denoted with A$`^*(h^{\textit{aibr}})`$, and (iii) <span class="smallcaps">Metric-FF</span>(Hoffmann 2003) with default settings. <span class="smallcaps">Blind</span> is used on the formulation obtained with $`\mathcal{V} \in \bigcup_{\mathcal{T} \in \ensuremath{\{0,\text{U},\text{UD}\}}}\ensuremath{\{\mathcal{V}_\mathcal{T}, \mathcal{V}_\mathcal{T}\!\circ\!\textsc{poly}\}} \cup \ensuremath{\{\ensuremath{\textsc{poly}^\mathcal{V}}\}}`$, A$`^*(h^{\textit{aibr}})`$ on those obtained with $`\mathcal{V} \in \ensuremath{\{\ensuremath{{\mathcal{V}_0}}, \ensuremath{{\mathcal{V}_{\text{U}}}}, \ensuremath{{\mathcal{V}_{\text{U}\text{D}}}}\}}`$ while <span class="smallcaps">Metric-FF</span> on those obtained with $`\mathcal{V} \in \bigcup_{\mathcal{T} \in \ensuremath{\{0,\text{U},\text{UD}\}}}\ensuremath{\{\mathcal{V}_\mathcal{T}\!\circ\!\textsc{poly}\}} \cup \ensuremath{\{\ensuremath{\textsc{poly}^\mathcal{V}}\}}`$. That is, <span class="smallcaps">blind</span> performed over <span class="smallcaps">pddl+</span> and <span class="smallcaps">pddl2.1</span> inputs, A$`^*(h^{\textit{aibr}})`$ over <span class="smallcaps">pddl+</span> translations while <span class="smallcaps">Metric-FF</span> over <span class="smallcaps">pddl2.1</span> ones.

Table <a href="#overall_results" data-reference-type="ref" data-reference="overall_results">[overall_results]</a> provides an overview of the results obtained by <span class="smallcaps">blind</span> (upper table) and by A$`^*(h^{\textit{aibr}})`$ and <span class="smallcaps">Metric-FF</span>(lower). For each introduced translation, the table presents a domain-by-domain analysis with average CPU-Time and the number of plans correctly identified as valid (invalid). For <span class="smallcaps">blind</span>, the table also shows the average number of expanded nodes. Bold highlights the best performer, red the cases where at least one instance has not been solved.

Considering <span class="smallcaps">blind</span>, the $`{\mathcal{V}_0}`$ compilation is not effective in demonstrating that plans are not valid. This is due to the uninformed nature of the search, which does not allow the detection of many dead-ends. $`{\mathcal{V}_\text{D}}`$ and $`{\mathcal{V}_{\text{U}\text{D}}}`$ overcome such a limitation, bringing <span class="smallcaps">blind</span> to demonstrate the invalidity of all the invalid plans. Similarly, with <span class="smallcaps">pddl2.1</span>, only the optimised $`\textsc{poly}^\mathcal{V}`$ translation is able to solve all the instances.

Concerning the average number of expanded nodes, the $`{\mathcal{V}_{\text{U}\text{D}}}`$ translation is the one that requires the minimum effort. The reduction of expansion w.r.t. the other translation is generally significant, often up to an order of magnitude, but not enough to get a substantial reduction of CPU-Time. This discrepancy is due to the fact that the $`{\mathcal{V}_\text{D}}`$ translation leads to larger and more complex instances, and in such small instances such optimisation does not pay off that much. However, in domains like <span class="smallcaps">Linear-Generator</span>(<span class="smallcaps">Lin-Gen</span>) where the difference between the number of expanded nodes is on average of several thousands of nodes, it is possible to notice that the use of $`{\mathcal{V}_\text{D}}`$ reduces the CPU-Time of approximately $`10\%`$. To better understand the behaviour of <span class="smallcaps">blind</span>, Figure <a href="#fig:hvac" data-reference-type="ref" data-reference="fig:hvac">2</a> evaluates the performance of different <span class="smallcaps">pddl+</span> translations over a set of increasingly larger instances on the <span class="smallcaps">Hvac</span> domain. It is easy to notice that the longer are the plans to validate, the larger is the benefit in terms of CPU-Time. In other words, when uniformed search approaches are used, and the plans to validate are complex, it is better to use a more advanced translation. These benefits are less evident in the presence of heuristics effectively guiding the search, e.g., $`h^{\textit{aibr}}`$, that reduces the impact of advanced translations.

Turning our attention on A$`^*(h^{\textit{aibr}})`$ and <span class="smallcaps">Metric-FF</span>(bottom part of Table <a href="#overall_results" data-reference-type="ref" data-reference="overall_results">[overall_results]</a>), it is interesting to observe that in most of the domains that <span class="smallcaps">Metric-FF</span> supports, the use of the corresponding translations can lead to the best CPU-Time. The notable exception is <span class="smallcaps">Lin-Gen</span> where the significant size of the considered plans (thousands of actions) is proven to be challenging to deal with by <span class="smallcaps">Metric-FF</span>. In <span class="smallcaps">Solar-Rover</span>(<span class="smallcaps">Rover</span>), the use of $`{\mathcal{V}_{\text{UD}}\circ\textsc{poly}}`$ does not allow <span class="smallcaps">Metric-FF</span> to demonstrate the validity/invalidity of any of the plans: this is because that translation heavily relies on events – whose translation into conditional effects in <span class="smallcaps">pddl2.1</span> can be challenging (Percassi et al. 2021). On the contrary, the use of A$`^*(h^{\textit{aibr}})`$ on the corresponding <span class="smallcaps">pddl+</span> translations lead to CPU-Time values that consistently range between $`1.8`$ and $`2.8`$ seconds. By looking at our raw data, we observed that regardless of the considered translation, A$`^*(h^{\textit{aibr}})`$ always expands the same number of nodes. Finally, we did a scalability experiment on <span class="smallcaps">Lin-Car</span>, <span class="smallcaps">Rover</span> and <span class="smallcaps">Lin-Gen</span>. We took the largest instances and generate several validation problems with decreasing $`\delta`$ (from $`1`$ to $`1/2^7`$), and verified that the given plan is valid for each such discretisation. As it is possible to observe in Figures <a href="#fig:lincar" data-reference-type="ref" data-reference="fig:lincar">3</a>, <a href="#fig:solarrover" data-reference-type="ref" data-reference="fig:solarrover">4</a> and <a href="#fig:lingen" data-reference-type="ref" data-reference="fig:lingen">5</a>, <span class="smallcaps">Blind</span> has been, surprisingly, the configuration that scales better. Our intuition is that an increasingly huge number of expansions needed to solve the validity tasks, coupled with a very constrained search space make the use of heuristics and smart search enhancements detrimental. We also collect data for the other configurations (not displayed in the figures for clarity reasons), while the optimisations did not affect the behaviour of A$`^*(h^{\textit{aibr}})`$, <span class="smallcaps">Blind</span> achieves such performance only when used in combination with $`{\mathcal{V}_{\text{U}\text{D}}}`$. For example, validating the plan with the smallest discretisation in <span class="smallcaps">Lin-Gen</span> took about $`15`$ seconds with <span class="smallcaps">Blind</span> and $`{\mathcal{V}_0}`$, while only $`1`$ second with <span class="smallcaps">Blind</span> and $`{\mathcal{V}_{\text{U}\text{D}}}`$.

<figure id="fig:three graphs">
<figure id="fig:hvac">
<img src="figures/hvac.png" />
<figcaption><span class="smallcaps">Hvac</span></figcaption>
</figure>
<figure id="fig:lincar">
<img src="figures/linCar[final].png" />
<figcaption><span class="smallcaps">Lin-Car</span></figcaption>
</figure>
<figure id="fig:solarrover">
<img src="figures/rover[final].png" />
<figcaption><span class="smallcaps">Rover</span></figcaption>
</figure>
<figure id="fig:lingen">
<img src="figures/lingen[final].png" />
<figcaption><span class="smallcaps">Lin-Gen</span></figcaption>
</figure>
<figcaption> (<a href="#fig:hvac" data-reference-type="ref" data-reference="fig:hvac">2</a>) CPU-Time for <span class="smallcaps">Blind</span> on <span class="smallcaps"><span class="smallcaps">Hvac</span></span> (extended benchmark set). (<a href="#fig:lincar" data-reference-type="ref" data-reference="fig:lincar">3</a>-<a href="#fig:solarrover" data-reference-type="ref" data-reference="fig:solarrover">4</a>-<a href="#fig:lingen" data-reference-type="ref" data-reference="fig:lingen">5</a>) Scalability analysis over <span class="smallcaps">Lin-Car</span>, <span class="smallcaps">Rover</span> and <span class="smallcaps">Lin-Gen</span>. <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math> indicates a timeout. </figcaption>
</figure>

**Continuous Semantics Evaluation.** Table <a href="#Tab:valcomp" data-reference-type="ref" data-reference="Tab:valcomp">1</a> presents an overview of the number of correct plans validated by the systems adopting a continuous semantics, i.e., $`\textsc{Val}`$ and <span class="smallcaps">SMTPlan</span>, over the <span class="smallcaps">pddl+</span> obtained by using $`\mathcal{V} \in \ensuremath{\{\ensuremath{{\mathcal{V}_0}}, \ensuremath{{\mathcal{V}_{\text{U}}}}, \ensuremath{{\mathcal{V}_{\text{U}\text{D}}}}\}}`$. We did not consider <span class="smallcaps">Hvac</span>, <span class="smallcaps">Descent</span> and <span class="smallcaps">Utc</span>. <span class="smallcaps">Hvac</span> and <span class="smallcaps">Descent</span> are not supported by both systems, and we did not manage to find any valid plan for <span class="smallcaps">Utc</span>.

$`\textsc{Val}`$ can validate more plans and faster than <span class="smallcaps">SMTPlan</span> as expected but crashes in <span class="smallcaps">Baxter</span>. $`\textsc{Val}`$ wrongly loops over a finite sequence of alternating events, likely given by some numeric precision error. Instead, <span class="smallcaps">SMTPlan</span> manages to validate some plans in <span class="smallcaps">Baxter</span>. The optimisations on validation through <span class="smallcaps">SMTPlan</span> gives mixed results. Finally, $`\textsc{Val}`$ always manages to prove the invalidity of plans, while <span class="smallcaps">SMTPlan</span> fails since it is an incomplete planning engine. To limit the exploration, and to guarantee the exhaustion of the search space if the plan considered is invalid, it would be necessary to provide to <span class="smallcaps">SMTPlan</span> a horizon of happenings. However, how to set this bound is not clear, especially since the validation problem under continuous semantics is undecidable (Fox and Long 2006).

<table id="Tab:valcomp">
<caption> Continuous validating results obtained by using <span class="math inline">$\textsc{Val}$</span> and <span class="smallcaps">SMTPlan</span> over the range of translations in place. Average CPU-Time is calculated over instances solved by every approach. <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math> indicates a timeout, while <em>na</em> indicates that the system does not support that domain. </caption>
<thead>
<tr>
<th style="text-align: center;"></th>
<th style="text-align: center;"></th>
<th style="text-align: center;"><span class="math inline">$\textsc{Val}$</span></th>
<th colspan="3" style="text-align: center;"><span class="smallcaps">SMTPlan</span></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>4-6</span></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi mathvariant="script">𝒱</mi><mn>0</mn></msub><annotation encoding="application/x-tex">{\mathcal{V}_0}</annotation></semantics></math></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi mathvariant="script">𝒱</mi><mtext mathvariant="normal">U</mtext></msub><annotation encoding="application/x-tex">{\mathcal{V}_{\text{U}}}</annotation></semantics></math></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi mathvariant="script">𝒱</mi><mrow><mtext mathvariant="normal">U</mtext><mtext mathvariant="normal">D</mtext></mrow></msub><annotation encoding="application/x-tex">{\mathcal{V}_{\text{U}\text{D}}}</annotation></semantics></math></td>
</tr>
<tr>
<td rowspan="6" style="text-align: left;">Coverage</td>
<td style="text-align: left;"><span class="smallcaps">Lin-Car</span></td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">10</td>
</tr>
<tr>
<td style="text-align: left;"><span class="smallcaps">Ot-Car</span></td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">0</td>
</tr>
<tr>
<td style="text-align: left;"><span class="smallcaps">Lin-Gen</span></td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">2</td>
</tr>
<tr>
<td style="text-align: left;"><span class="smallcaps">Baxter</span></td>
<td style="text-align: center;"><em>na</em></td>
<td style="text-align: center;">9</td>
<td style="text-align: center;">9</td>
<td style="text-align: center;">9</td>
</tr>
<tr>
<td style="text-align: left;"><span class="smallcaps">Rover</span></td>
<td style="text-align: center;">5</td>
<td style="text-align: center;">0</td>
<td style="text-align: center;">5</td>
<td style="text-align: center;">5</td>
</tr>
<tr>
<td style="text-align: left;"><span class="smallcaps">Lin-Car</span></td>
<td style="text-align: center;">0.01</td>
<td style="text-align: center;">2.7</td>
<td style="text-align: center;">2.7</td>
<td style="text-align: center;">3.0</td>
</tr>
<tr>
<td style="text-align: left;"><span>2-6</span></td>
<td style="text-align: left;"><span class="smallcaps">Ot-Car</span></td>
<td style="text-align: center;">0.02</td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><span>2-6</span></td>
<td style="text-align: left;"><span class="smallcaps">Lin-Gen</span></td>
<td style="text-align: center;">0.01</td>
<td style="text-align: center;">2.7</td>
<td style="text-align: center;">2.5</td>
<td style="text-align: center;">2.4</td>
</tr>
<tr>
<td style="text-align: left;"><span>2-6</span></td>
<td style="text-align: left;"><span class="smallcaps">Baxter</span></td>
<td style="text-align: center;"><em>na</em></td>
<td style="text-align: center;">3.5</td>
<td style="text-align: center;">4.3</td>
<td style="text-align: center;">4.3</td>
</tr>
<tr>
<td style="text-align: left;"><span>2-6</span></td>
<td style="text-align: left;"><span class="smallcaps">Rover</span></td>
<td style="text-align: center;">0.01</td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></td>
<td style="text-align: center;">2.6</td>
<td style="text-align: center;">2.6</td>
</tr>
</tbody>
</table>

# Conclusion

To foster plan validation for <span class="smallcaps">pddl+</span>, we present a methodology for reformulating plan validation as planning, hence enabling the use of planning engines as validators. In particular, we propose a set of translations to generate a <span class="smallcaps">pddl+</span> problem that has a solution if and only if the plan is valid w.r.t. the considered model. Such translations can be used both under continuous and discrete semantics. Further, starting from known <span class="smallcaps">pddl+</span> to <span class="smallcaps">pddl2.1</span> translations, we present an optimised variant allowing the use of <span class="smallcaps">pddl2.1</span> engines for validating <span class="smallcaps">pddl+</span> plans under discrete semantics. The empirical analysis shows that our approach is suitable for both semantics. Future work will focus on extending our approach to different planning formalism, and on supporting the engineering of knowledge planning models.

# Acknowledgments

Francesco Percassi and Mauro Vallati were supported by a UKRI Future Leaders Fellowship \[grant number MR/T041196/1\].

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-abdulaziz" class="csl-entry">

Abdulaziz, Mohammad, and Peter Lammich. 2018. “A Formally Verified Validator for Classical Planning Problems and Solutions.” *IEEE 30th International Conference on Tools with Artificial Intelligence, ICTAI 2018*, 474–79.

</div>

<div id="ref-bensalem2014verification" class="csl-entry">

Bensalem, Saddek, Klaus Havelund, and Andrea Orlandini. 2014. “Verification and Validation Meet Planning and Scheduling.” *International Journal on Software Tools for Technology Transfer* 16 (1): 1–12.

</div>

<div id="ref-smtplan" class="csl-entry">

Cashmore, Michael, Daniele Magazzeni, and Parisa Zehtabi. 2020. “Planning for Hybrid Systems via Satisfiability modulo Theories.” *Journal of Artificial Intelligence Research* 67: 235–83.

</div>

<div id="ref-val_2005_paper" class="csl-entry">

Fox, Maria, Richard Howey, and Derek Long. 2005. “Validating Plans in the Context of Processes and Exogenous Events.” *Proceedings, the Twentieth National Conference on Artificial Intelligence and the Seventeenth Innovative Applications of Artificial Intelligence Conference*, 1151–56.

</div>

<div id="ref-fox2003pddl2" class="csl-entry">

Fox, Maria, and Derek Long. 2003. “PDDL2.1: An Extension to PDDL for Expressing Temporal Planning Domains.” *Journal of Artificial Intelligence Research* 20: 61–124.

</div>

<div id="ref-foxlong_pddlplus" class="csl-entry">

Fox, Maria, and Derek Long. 2006. “Modelling Mixed Discrete-Continuous Domains for Planning.” *Journal of Artificial Intelligence Research* 27: 235–97.

</div>

<div id="ref-DBLP:journals/ai/GereviniHLSD09" class="csl-entry">

Gerevini, Alfonso, Patrik Haslum, Derek Long, Alessandro Saetti, and Yannis Dimopoulos. 2009. “Deterministic Planning in the Fifth International Planning Competition: PDDL3 and Experimental Evaluation of the Planners.” *Artificial Intelligence* 173 (5-6): 619–68.

</div>

<div id="ref-helmert:02:decnum" class="csl-entry">

Helmert, Malte. 2002. “Decidability and Undecidability Results for Planning with Numerical State Variables.” *Proceedings of the Sixth International Conference on Artificial Intelligence Planning Systems*, 44–53.

</div>

<div id="ref-metricff" class="csl-entry">

Hoffmann, Jörg. 2003. “The Metric-FF Planning System: Translating ”Ignoring Delete Lists” to Numeric State Variables.” *Journal of Artificial Intelligence Research* 20: 291–341.

</div>

<div id="ref-howey2004val" class="csl-entry">

Howey, Richard, Derek Long, and Maria Fox. 2004. “VAL: Automatic Plan Validation, Continuous Effects and Mixed Initiative Planning Using PDDL.” *16th IEEE International Conference on Tools with Artificial Intelligence, ICTAI 2004*, 294–301.

</div>

<div id="ref-DBLP:journals/ai/McCluskeyP97" class="csl-entry">

McCluskey, Thomas Leo, and J. M. Porteous. 1997. “Engineering and Compiling Planning Domain Models to Promote Validity and Efficiency.” *Artificial Intelligence* 95 (1): 1–65.

</div>

<div id="ref-DBLP:conf/kcap/McCluskeyVV17" class="csl-entry">

McCluskey, Thomas Leo, Tiago Stegun Vaquero, and Mauro Vallati. 2017. “Engineering Knowledge for Automated Planning: Towards a Notion of Quality.” *Proceedings of the Knowledge Capture Conference, K-CAP 2017*, 14:1–8.

</div>

<div id="ref-penix1998using" class="csl-entry">

Penix, John, Charles Pecheur, and Klaus Havelund. 1998. “Using Model Checking to Validate AI Planner Domain Models.” *Proceedings of the 23rd Annual Software Engineering Workshop, NASA Goddard*.

</div>

<div id="ref-pddlplus_translations" class="csl-entry">

Percassi, Francesco, Enrico Scala, and Mauro Vallati. 2021. “Translations from Discretised PDDL+ to Numeric Planning.” *Proceedings of the Thirty-First International Conference on Automated Planning and Scheduling, ICAPS 2021*, 252–61.

</div>

<div id="ref-DBLP:conf/aaai/PiotrowskiFLMM16" class="csl-entry">

Piotrowski, Wiktor Mateusz, Maria Fox, Derek Long, Daniele Magazzeni, and Fabio Mercorio. 2016. “Heuristic Planning for Hybrid Systems.” *Proceeding of the Thirtieth AAAI Conference on Artificial Intelligence*, 4254–55.

</div>

<div id="ref-DBLP:conf/ecai/ScalaHTR16" class="csl-entry">

Scala, Enrico, Patrik Haslum, Sylvie Thiébaux, and Miquel Ramı́rez. 2016. “Interval-Based Relaxation for General Numeric Planning.” *Proceedings of the Twenty-Second European Conference on Artificial Intelligence, ECAI 2016* 285: 655–63.

</div>

<div id="ref-processes_events_sat" class="csl-entry">

Shin, Ji-Ae, and Ernest Davis. 2005. “Processes and Continuous Change in a SAT-Based Planner.” *Artificial Intelligence* 166 (1-2): 194–253.

</div>

</div>

[^1]: https://github.com/patrikhaslum/INVAL

[^2]: We assume that <span class="smallcaps">pddl+</span> problems are event-deterministic (Fox and Long 2006). Then, given a state in which multiple events are triggered, we can sequence them arbitrarily always obtaining the same outcome.

[^3]: For lack of space the notation for the propositional variables *a-d* and <span class="smallcaps">t</span> are the contraction of *a-done* and <span class="smallcaps">true</span>, respectively.
