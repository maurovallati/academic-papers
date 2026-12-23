---
title: "A Sound (But Incomplete) Polynomial Translation from Discretised PDDL+ to Numeric Planning"
authors: ["Francesco Percassi", "Enrico Scala", "Mauro Vallati"]
venue: "AIxIA 2021 - Advances in Artificial Intelligence - 20th International Conference of the Italian Association for Artificial Intelligence, Virtual Event, December 1-3, 2021, Revised Selected Papers"
year: 2021
type: "conference"
doi: "10.1007/978-3-031-08421-8\\_2"
url: "https://doi.org/10.1007/978-3-031-08421-8\\_2"
volume: "13196"
pages: "18-31"
publisher: "Springer"
keywords: ["Automated Planning for Hybrid Systems", "Planning via Translation"]
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:conf/aiia/PercassiSV21"
abstract: "is an expressive planning formalism that enables the modelling of domains having both discrete and continuous dynamics. Recently, two mappings for translating discretised problems into a numeric a-temporal task have been proposed. Such translations produce a task of exponential or polynomial size w.r.t. the size of the native task. In this work, starting from the above-mentioned polynomial translation, we introduce a sound but not generally complete variant that has the potential to improve the performance of numeric planning engines. We define the subclass of problems where the variant is safely applicable, and we assess the advantages of such a translation."
---

> **Author accepted manuscript.** Francesco Percassi, Enrico Scala, Mauro Vallati. A Sound (But Incomplete) Polynomial Translation from Discretised PDDL+ to Numeric Planning. AIxIA 2021 - Advances in Artificial Intelligence - 20th International Conference of the Italian Association for Artificial Intelligence, Virtual Event, December 1-3, 2021, Revised Selected Papers, 2021.
> Published version: https://doi.org/10.1007/978-3-031-08421-8\_2

# A Sound (But Incomplete) Polynomial Translation from Discretised PDDL+ to Numeric Planning

Francesco Percassi, Enrico Scala, Mauro Vallati

## Abstract

is an expressive planning formalism that enables the modelling of domains having both discrete and continuous dynamics. Recently, two mappings for translating discretised problems into a numeric a-temporal task have been proposed. Such translations produce a task of exponential or polynomial size w.r.t. the size of the native task. In this work, starting from the above-mentioned polynomial translation, we introduce a sound but not generally complete variant that has the potential to improve the performance of numeric planning engines. We define the subclass of problems where the variant is safely applicable, and we assess the advantages of such a translation.

# Introduction

Automated planning is a solid branch of artificial intelligence that aims to design methodologies for synthesising a sequence of actions capable to transform a given state, i.e., the initial state, into the desired state, i.e., a goal state.

Many real-world systems are *hybrid* in nature, as they are characterised by the coexistence of a discrete and continuous dynamic. In automated planning, hybrid systems can be represented and modelled using the <span class="smallcaps">pddl+</span> formalism (Fox and Long 2006). <span class="smallcaps">pddl+</span> provides a representation that elegantly puts together an agent, via an action-oriented formalisation, with an explicit representation of the environment and its exogenous dynamics. However, <span class="smallcaps">pddl+</span> planning problems are notoriously difficult to be solved, and there is a restricted set of planning engines that can natively support <span class="smallcaps">pddl+</span>.

Recently, to increase the pool of planning engines that can tackle <span class="smallcaps">pddl+</span> planning problems, an exponential and a polynomial translation schemes have been proposed (Percassi et al., n.d.). The aim of such translations is to transform a <span class="smallcaps">pddl+</span> problem into a simpler problem, more precisely, a discrete a-temporal numeric planning problem represented using the <span class="smallcaps">pddl2.1</span> formalism (Fox and Long 2003). This approach is part of a broader family of approaches aimed at solving problems represented in highly-expressive languages by means of translation into some less expressive languages (see, e.g., (Keyder and Geffner 2009; Palacios and Geffner 2009; Cooper et al. 2010; Taig and Brafman 2013; Percassi and Gerevini 2019; Grastien and Scala 2017; Scala and Grastien 2021)). This way, any solver that can tackle the simpler case can be used to solve the more expressive case as well.

In this work, we present a variant of the polynomial (<span class="smallcaps">poly</span>) scheme proposed in (Percassi et al., n.d.). This variant starts from the observation that in many planning problems the continuous effects of <span class="smallcaps">pddl+</span> processes can be decomposed to obtain translations that are lighter and more approachable by numeric, a-temporal planners. We study this variant, that we name $`\textsc{poly}^-`$, both theoretically and practically. Our theoretical results indicate that $`\textsc{poly}^-`$ is sound, but generally incomplete for a general discretised <span class="smallcaps">pddl+</span> planning problem. After having formally presented the $`\textsc{poly}^-`$ translation, we first identify which kinds of solution are excluded from the search space induced by the novel transformation, and second, we outline in which class of planning problems $`\textsc{poly}^-`$ is complete, too. From a practical point of view, we study this translation against the original <span class="smallcaps">poly</span>. Our experimental analysis indicates that $`\textsc{poly}^-`$ is competitive and well complements existing approaches to <span class="smallcaps">pddl+</span>. Further, even in cases when the variant does not guarantee the completeness, it can still speed up the planning process if used in a portfolio-based approach.

# Background

In this section we report on the <span class="smallcaps">pddl+</span> problem (Fox and Long 2006) interpreted over a discrete timeline (Percassi et al., n.d.), and the problem of numeric planning as the one that can be specified in <span class="smallcaps">pddl2.1</span>(level 2) (Fox and Long 2003). Then, we introduce the polynomial translation. We borrow notation and the semantics from (Percassi et al., n.d.), and focus here on the description of those aspects that are crucial to understand this work. We detail our problems using propositional formulas over comparisons and Boolean variables[^1]. A comparison is $`\xi \bowtie 0`$ where $`\xi`$ is a mathematical expression, and $`\bowtie \in \{\leq, <, =, >, \geq\}`$.

<div class="defi">

**Definition 1**. *A <span class="smallcaps">pddl+</span> problem $`\Pi`$ is the tuple $`\ensuremath{\langle  F, X, I, G, A, E, P  \rangle}`$ where: $`F`$ and $`X`$ are the sets of Boolean and numeric variables, respectively; $`I`$ and $`G`$ are the description of the initial state, expressed as a full assignment to all variables in $`X`$ and $`F`$, and the description of the goal, expressed as a formula, respectively; $`A`$ and $`E`$ are the sets of actions and events, respectively. Actions and events are pairs $`\ensuremath{\langle p,e \rangle}`$ where $`p`$ is a propositional formula and $`e`$ is a set of conditional effects of the form $`c \triangleright e`$ where (i) $`c`$ is a formula and (ii) $`e`$ is a set of Boolean ($`f = \ensuremath{\{\bot,\top\}}`$) or numeric ($`\ensuremath{\langle \ensuremath{\{ass,inc,dec\}}, x, \xi \rangle}`$, where $`\xi`$ is an expression over $`X`$) assignments; Finally, $`P`$ is a set of processes. A process is a pair $`\ensuremath{\langle p,e' \rangle}`$ where $`p`$ is a formula and $`e'`$ is a set of numeric continuous effects expressed as pairs $`\ensuremath{\langle x, \xi \rangle}`$, with the meaning that $`\xi`$ represents the time-derivative of $`x`$, with $`x \in X`$.*

</div>

Let $`a = \ensuremath{\langle p,e \rangle}`$ be an action/event/process, $`\textit{pre}(a)`$ is the precondition $`p`$ of $`a`$, and $`\textit{eff}(a)`$ the effect of $`a`$. In the following we will use $`a`$, $`\rho`$, and $`\varepsilon`$ for denoting an action, process, and event, respectively.

A plan for a <span class="smallcaps">pddl+</span> problem is an ordered set of timed actions plus a time envelope, organised formally as following.

<div id="def:pddlplus_plan" class="defi">

**Definition 2**. *A <span class="smallcaps">pddl+</span> plan $`\pi_t`$ is a pair $`\ensuremath{\langle  \pi, \langle t_s, t_e \rangle  \rangle}`$ where: $`\pi = \langle \langle a_0, t_0 \rangle,
	\langle a_1, t_1 \rangle ,\\ ...,
	\langle a_{n-1}, t_{n-1} \rangle \rangle`$, with $`t_i \in \mathbb{R}`$, is a sequence of time-stamped actions; $`\langle t_s, t_e \rangle`$, with $`t_s, t_e \in \mathbb{R}`$, is a real interval, called envelope, within which $`\pi`$ is performed.*

</div>

<span class="smallcaps">pddl2.1</span> is the subclass of <span class="smallcaps">pddl+</span> where there we only have actions and no explicit management of metric time.

<div class="defi">

**Definition 3**. *A <span class="smallcaps">pddl2.1</span> problem $`\Pi`$ is the tuple $`\ensuremath{\langle F, X, I, G, A, c \rangle}`$ where all elements are as for <span class="smallcaps">pddl+</span>, yet there are neither processes nor events and $`c`$ associates to each action a rational cost.*

</div>

<div class="defi">

**Definition 4**. *A <span class="smallcaps">pddl2.1</span> plan is a sequence of actions $`\langle a_0,...,a_{n-1} \rangle`$. The cost of the plan $`\pi`$ is the sum of all action costs in $`\pi`$, $`cost(\pi)  = \sum_{a \in \pi} c(a)`$.*

</div>

$`\gamma(s,\cdot)`$ denotes the state resulting by applying either an action/event ($`\gamma(s,a)`$) or a sequence of action/events ($`\gamma(s,\ensuremath{\langle a_0,\ldots,a_n \rangle})`$) in state $`s`$. As for formal specification (Fox and Long 2003), an action is valid if no numeric variable appears as left hand side of the effect (lvalue) in more than one effect.

The semantics of a discretised <span class="smallcaps">pddl+</span> is defined through the notion of a time point, histories and the induced discrete projection of a plan given a domain. A time point $`T`$ is a pair $`\ensuremath{\langle t,n \rangle}`$ where $`t \in \mathbb{R}`$ and $`n \in \mathbb{N}`$. Time points over $`\mathbb{R} \times \mathbb{N}`$ are ordered lexicographically. A history $`\mathcal{H}`$ over $`\mathcal{I} =[T_s, T_e]`$ maps each time point in $`\mathcal{I}`$ into a situation. A “situation at time $`T`$” is the tuple $`\mathcal{H}(T) = \langle\mathcal{H}_{A}(T), \mathcal{H}_s(T) \rangle`$, where $`\mathcal{H}_{A}(T)`$ is the set of actions executed at time $`T`$ and $`\mathcal{H}_{s}(T)`$ is a state, i.e., an assignment to all variables in $`X`$ and $`F`$ at time $`T`$. We denote by $`\mathcal{H}_{s}(T, v)`$ and $`\mathcal{H}_{s}(T, \xi)`$ the value assumed in the state at time $`T`$ by $`v \in F \cup X`$ and by a numeric expression $`\xi`$, respectively. $`\ensuremath{E_\textit{trigg} (} T)`$ indicates the set of active events in $`T`$. $`T`$ is a significant time point (hereinafter STP) of $`\mathcal{H}`$ over $`[T_s,T_e]`$ iff, in such a time point, an action is applied, an event is triggered, a process has started or stopped or there has been a discrete change just before. A history $`\mathcal{H}`$ is monotonous over a real interval $`\mathcal{I}_t`$ if there are no significant time points in $`\mathcal{I}_t`$.

We use $`\Delta(\xi, \delta)`$ to denote the discretised expression of the derivative value $`\xi`$. For example, let $`\dot{x} = 1.5 \cdot y`$ a $`\delta = 2`$ be a continuous effect and a discretisation parameter. The discretised expression $`\Delta(1.5 \cdot y, \delta) = 3 \cdot y`$.

<div id="def:pddlplus_discrete_proj" class="defi">

**Definition 5** (Induced discrete projection). *Let $`\delta \in \mathbb{Q}`$, let $`\mathds{H}^\pi`$ be a history, let $`I`$ be an initial state and let $`\pi_t`$ be a <span class="smallcaps">pddl+</span> plan. We say that $`\mathds{H}^\pi`$ is a discrete projection of $`\pi_t`$ which starts in $`I`$ iff $`\mathds{H}^\pi`$ induces the significant time points $`T_\mathds{H} =  \ensuremath{\langle T_0 =\ensuremath{\langle t_0,n_0 \rangle},\cdots,T_m = \ensuremath{\langle t_m,n_m \rangle}  \rangle}`$ where either $`t_{i+1}`$ = $`t_{i} + \delta`$ or $`t_{i+1}`$ = $`t_{i}`$*

- *$`E_\textit{trigg}(T_i) \not = \emptyset`$ iff $`\mathcal{H}_s^\pi(T_{i+1}) = \gamma(\mathcal{H}_s^\pi(T_i), \ensuremath{E_\textit{trigg} (} T_i))`$, $`\mathcal{H}_A^\pi(T_i) = \emptyset`$, $`t_{i+1} = t_i`$ and $`n_{i+1} = n_i + 1`$;*

- *$`\mathcal{H}^\pi_A(T_i) \not = \emptyset`$ iff $`\mathcal{H}_s^\pi(T_{i+1}) = \gamma(\mathcal{H}_s^\pi(T_{i}), \mathcal{H}^\pi_A(T_i))`$, $`E_\textit{trigg}(T_i) = \emptyset`$, $`t_{i+1} = t_i`$ and $`n_{i+1} = n_i + 1`$;*

- *for each $`\langle a_i, t_i \rangle, \langle a_j, t_j \rangle \in \pi`$, with $`i < j`$ and $`t_i = t_j`$ there exists $`T_k , T_z \in  T_\mathcal{H}`$ such that $`a_i \in \mathcal{H}_{A}^\pi(T_k)`$ and $`a_j \in \mathcal{H}_{A}^\pi(T_z)`$ where $`t_k = t_z = t_i`$ and $`n_k < n_z`$;*

- *for each pair of contiguous significant time points $`T_i =\langle t_{i}, n_i \rangle`$, $`T_{i+1} = \langle t_{i+1}, 0 \rangle`$ such that $`t_{i+1} = t_i + \delta`$, the value of each numeric variable $`x \in X`$ is updated as:
  ``` math
  \begin{equation*}
              \mathds{H}_s^\pi(T_{i+1}, x) =  \mathds{H}_s^\pi(T_i, x) + 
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
              {\mathds{H}^\pi_s(T_i, \Delta(\xi, \delta))}
              \label{eqn:discrete_update_rule}
  \end{equation*}
  ```*

  *and values of unaffected variables remain unchanged (frame-axiom).*

</div>

<div id="def:valid_delta_pddlplus_plan" class="defi">

**Definition 6** (Valid PDDL+ plans under $`\delta`$ discretisation). *$`\pi_t`$ is a valid plan for $`\Pi`$ under $`\delta`$ discretisation iff $`\mathds{H}_s^\pi(T_m) \models G`$ and, for each $`T \in \mathcal{I}`$ such that $`\mathds{H}^\pi_A(T) \not = \emptyset`$, then $`\mathcal{H}_{s}^\pi(T) \models \textit{pre}(a)`$.*

</div>

The validity of a plan for <span class="smallcaps">pddl2.1</span> can be formalised in a much simpler way.

<div class="defi">

**Definition 7** (Valid <span class="smallcaps">pddl2.1</span> plans). *A plan $`\pi = \langle  a_1, \dots, a_n \rangle`$ is valid for a <span class="smallcaps">pddl2.1</span> problem $`\Pi = \langle F,X,I,G,A,c \rangle`$ if the trajectory of states $`\langle s_0 = I,s_1,\dots,s_n \rangle`$ generated applying actions from $`\pi`$ iteratively is such that (i) each action $`a_i`$ is executable in $`s_{i-1}`$, (ii) $`s_n \models G`$.*

</div>

## Polynomial Translation

As shown in (Percassi et al., n.d.), it is possible to translate a discretised <span class="smallcaps">pddl+</span> into a <span class="smallcaps">pddl2.1</span> that is only polynomial w.r.t. the size of the <span class="smallcaps">pddl+</span>. The key idea in <span class="smallcaps">poly</span> consists in simulating the progress of a discrete amount of time $`\delta \in \mathbb{Q}`$ by means of a sequence of actions. In what follows, and without loss of generality, we focus on the first step of such a translation, which assumes that the <span class="smallcaps">pddl+</span> problem has no event. Events can be captured by adding an extra-step of translation ((Percassi et al., n.d.)) that does not impact the variant proposed in this paper.

Let $`\Pi = \ensuremath{\langle  F, X, I, G, A, P, \emptyset  \rangle}`$ be an event-free <span class="smallcaps">pddl+</span> problem, and a discretisation parameter $`t =\delta`$, <span class="smallcaps">poly</span> generates a new <span class="smallcaps">pddl2.1</span> problem $`\Pi_{\textsc{poly}} = \ensuremath{\langle  F \cup D \cup \{\textit{pause}\}, X \cup \ensuremath{X^{\textit{cp}}}, I, G \wedge \lnot \textit{pause}, A_c \cup A_P \cup \ensuremath{\{\textit{start},\textit{end}\}}, c  \rangle}`$ such that:
``` math
\begin{align*}
     \ensuremath{X^{\textit{cp}}}&= \{x^{\textit{copy}} \; \mid \; x \in X \}\\
     D                 &=  \bigcup_{\substack{\textit{ne} \in \textit{eff}(\rho)\\ \rho \in P}}\ensuremath{\{\ensuremath{\textit{done}}_\textit{ne}\}}\\
     A_c                &= \{\ensuremath{\langle  \textit{pre}(a) \land \lnot \textit{pause}, \textit{eff}(a) \rangle} \mid a \in A\}\\
% \end{align*}
% \begin{align*}    
     \textit{start}&= \ensuremath{\langle \lnot \textit{pause}, \ensuremath{\{\textit{pause}\}} \cup \ensuremath{\bigcup_{x \in X}\ensuremath{\{\ensuremath{\langle ass, x_{\textit{copy}}, x \rangle}\}}} \rangle} \\
     \textit{end}&= \ensuremath{\langle \bigwedge_{\ensuremath{\textit{done}}_{}\in D} \ensuremath{\textit{done}}_{} \wedge \textit{pause},
     	                       \ensuremath{\{\neg \textit{pause}\}} \cup \bigcup_{\ensuremath{\textit{done}}_{}\in D}\{\neg \ensuremath{\textit{done}}_{}\}   \rangle}\\
     A_P                &= 
     \bigcup_{\substack{\textit{ne}:\textit{\ensuremath{\langle x,\xi \rangle}} \in \textit{eff}(\rho)\\ \rho \in P}}
                           \ensuremath{\{\ensuremath{\langle \textit{pause}\land \lnot \ensuremath{\textit{done}}_{ne},
                           			%\cond{\sigma(\pre(p),\xcopy)}{\tup{op,x,
                           			\{\ensuremath{\sigma(\textit{pre}(\rho),\ensuremath{X^{\textit{cp}}}) \triangleright \\} &\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;\;{\ensuremath{\{\ensuremath{\langle inc, x,
                           				\Delta(\delta,\sigma(\xi,\ensuremath{X^{\textit{cp}}}) \rangle}\}}}\} \cup \{\ensuremath{\textit{done}}_{\textit{ne}}\}
                           				 \rangle}\}} \\
\end{align*}
```
Whenever the passage of a discrete amount of time $`\delta`$ has to be simulated within $`\ensuremath{\Pi_{\textsc{poly}}}`$, the sequence of actions $`\textit{wait}= \ensuremath{\langle \textit{start}, seq(A_P), \textit{end} \rangle}`$, where $`seq(A_P)`$ is any permutation of all $`A_P`$ actions, has to be performed. Such simulation consists of the following steps: (i) *start*, this action enables the execution of all $`A_P`$ actions and, at the same time, disables all those that do not belong to $`A_P`$ through the use of the *pause* predicate; (ii) $`seq(A_P)`$, this sequence modifies the state of the world according to the dynamics of the active processes; to prevent the $`A_P`$ actions from interfering with each other, the *start* action performs a copy of all the numeric variables $`X`$, assigning the current value to the corresponding $`X^{\textit{cp}}`$ variables; this allows to correctly modify the state of the world, regardless of the specific sorting chosen for $`seq(A_P)`$; (iii) *end*, this actions closes the simulation and can be executed, by using the $`\textit{done}`$ predicates, if all the $`A_P`$ actions have been executed.

# POLY$`^-`$: A Sound (but Incomplete) Translation

For an event-free <span class="smallcaps">pddl+</span> problem $`\Pi`$, $`\textsc{poly}^-`$ generates a <span class="smallcaps">pddl2.1</span> problem $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}= \langle F, X, I, G, A \cup \{\textit{SIM}\}, c \rangle`$, discretised in $`t =\delta`$. $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$ is almost identical to $`\Pi`$ but for the absence of processes and the presence of the special action $`\textit{SIM}`$ playing the role of the simulator, i.e., what changes when time goes forward (similarly to the *wait* sequence for <span class="smallcaps">poly</span> translation). $`\textit{SIM}`$ is defined as follows:
``` math
\begin{align*}
\textit{pre}(\textit{SIM}) & = \top\\
\textit{eff}(\textit{SIM}) & = \bigcup_{
\substack{\\
\rho \in P}
}{\ensuremath{\{
\ensuremath{\textit{pre}(\rho) \triangleright \bigcup\limits_{\ensuremath{\langle x, \xi \rangle} \in \textit{eff}(\rho)}{\ensuremath{\{ \ensuremath{\langle inc, x, \Delta(\xi, \delta) \rangle}\}}}}
\}}}
\end{align*}
```

*SIM* action is always applicable and features a conditional effect for each process $`\rho \in P`$. Such conditional effect is triggered if the precondition of $`\rho`$ holds when *SIM* is applied, modifying, for each $`\ensuremath{\langle x, \xi \rangle} \in \textit{eff}(\rho)`$, the affected numeric variable $`x`$ according to the discretised effect expression, i.e $`\Delta(\xi, \delta)`$.

Hereinafter when we say “$`\Pi`$ admits a valid solution” we imply “under discrete interpretation”.

<div id="prop:sound" class="prop">

**Proposition 1** (Soundness of POLY$`^-`$). *Let $`\Pi`$ be a <span class="smallcaps">pddl+</span> problem, and let $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$ be the <span class="smallcaps">pddl2.1</span> problem obtained by using the $`\textsc{poly}^-`$ translation discretised in $`t = \delta`$. If $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$ admits a solution then so does $`\Pi`$.*

</div>

<div class="proof">

*Sketch.* Note that every plan solving $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$ is structured alternating an agent’s action and a sequence (possibly empty) of *SIM* actions. Let $`\pi_{\ensuremath{\textsc{poly}^-}} = 
    \ensuremath{\langle 
        \ensuremath{\langle \textit{SIM}\hspace{0.04cm} \rangle}\times{\frac{t_0 }{\delta}}, a'_0, \ensuremath{\langle \textit{SIM}\hspace{0.04cm} \rangle}\times{\frac{t_1-t_0}{\delta}}, ..., a'_{n{-}1}, \ensuremath{\langle \textit{SIM}\hspace{0.04cm} \rangle}\times{\frac{t_e - t_{n{-}1}}{\delta}}
     \rangle}`$ be such a plan. We can construct a valid <span class="smallcaps">pddl+</span> plan $`\pi_t = \langle \pi, \ensuremath{\langle  0, t_e  \rangle} \rangle`$ as follows: i) for each action $`a'_i \in \pi_{\ensuremath{\textsc{poly}^-}}`$ such that $`a'_i \not = \textit{SIM}`$ then $`\langle a_i, t_i \rangle \in \pi`$, where $`t_i`$ is equal to $`\delta`$ multiplied for the occurrences of *SIM* in $`\pi_{\ensuremath{\textsc{poly}^-}}`$ before $`a'_i`$; ii) for each $`a'_i, a'_j`$ such that $`a'_i \prec a'_j`$ in $`\pi_{\ensuremath{\textsc{poly}^-}}`$ then $`\ensuremath{\langle  a_i, t_i  \rangle} \prec \ensuremath{\langle  a_j, t_j  \rangle}`$ in $`\pi`$ and iii) $`t_e`$ is equal to $`\delta`$ multiplied by the number of *SIM* in $`\pi_{\ensuremath{\textsc{poly}^-}}`$. The plan we get by using this construction is:
``` math
\pi_t = \ensuremath{\langle 
\ensuremath{\langle \pi =
\ensuremath{\langle a_0, t_0 \rangle},
\ensuremath{\langle a_1, t_1 \rangle}, ...,
\ensuremath{\langle a_{n-1}, t_{n-1} \rangle}
 \rangle},
\ensuremath{\langle 0, t_e \rangle}
 \rangle}
```

In order to show the validity of $`\pi_t`$, we reason on the discrete projection $`\mathds{H}^\pi`$ of $`\pi_t`$ which is built by using the rules provided in Def. <a href="#def:pddlplus_discrete_proj" data-reference-type="ref" data-reference="def:pddlplus_discrete_proj">5</a>. Once we have built $`\mathds{H}^\pi`$ (see (Percassi et al., n.d.), Lemma 1, for further details) we can generate $`\tau`$ as the sequence of states associated to each STP of $`\mathds{H}^\pi`$. Let $`\tau' = \ensuremath{\langle s_0, ..., s_{m-1} \rangle}`$ be the sequences of states executing $`\pi_{\ensuremath{\textsc{poly}^-}}`$. Knowing that $`\pi_{\ensuremath{\textsc{poly}^-}}`$ is valid for $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$ we show that $`\pi_t`$ is valid too by noticing that $`\mathds{H}_s^\pi(T_i)`$ and $`s_i`$ are equivalent for each $`0 \leq i \leq m - 1`$, i.e. they agree over $`F \cup X`$. To do this we proceed by induction over $`\tau`$ and $`\tau'`$ in a similar way to what was done for Lemma 1 in (Percassi et al., n.d.). The case base and the inductive for the *instantaneous transition* are inherited straightforwardly from the aforementioned proof, while the *temporal transition* remains to be demonstrated.

*Temporal Transition*. Let $`i`$ be an index such that $`T_{i} = \langle t_{i}, n_{i} \rangle`$ and $`T_{i+1} = \langle t_{i} + \delta, 0 \rangle`$ are two STPs of $`\mathds{H}^\pi`$. We denote with $`\textit{SIM}_i`$ the application of *SIM* in the $`i`$-th state of $`\tau'`$. State $`s_i`$ induces the context $`\mathcal{C}(s_i) = \{\rho \in P, \; s_i \models \textit{pre}(\rho)\}`$ and then $`\textit{SIM}_i = \ensuremath{\langle \top, 
{{{\bigcup\limits_{\substack{\ensuremath{\langle x, \xi \rangle} \in \textit{eff}(\rho)\\
\rho \in \mathcal{C}(s_i)} }{\ensuremath{\{ \ensuremath{\langle inc, x, \Delta(\xi, \delta) \rangle}\}}}}
}} 
 \rangle}`$, since the conditional effects that are not triggered in $`s_i`$ have been removed. To show that the state produced by the application of $`\textit{SIM}_i`$ in $`s_i`$ is equivalent to that produced according to the discrete <span class="smallcaps">pddl+</span> semantic, when a quantum of $`\delta`$ time passes, it is sufficient to focus on a single variable $`x \in X`$, and then generalise to all the numeric one. Propositional variables can be neglected as they are not affected by processes.

Since $`\pi_{\ensuremath{\textsc{poly}^-}}`$ is valid for $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$ then every occurrence of *SIM* in $`\pi_{\ensuremath{\textsc{poly}^-}}`$ is applicable. Therefore in $`s_i`$, for each $`x \in X`$, at most one conditional effect affecting $`x`$ is triggered, i.e. $`\ensuremath{\langle inc, x, \Delta(\xi, \delta) \rangle} \in \textit{eff}({\textit{SIM}_i})`$, which corresponds to enforce the transition as the following:
``` math
\begin{equation}
s_{i+1}[x] = \gamma(s_i, \textit{SIM}_i)[x] =
% \gamma(s_i, \tup{\top, \set{ \tup{inc, x, \Delta(\xi, \delta)}}})[x] = 
s_i[x] + s_i[\Delta(\xi, \delta)]
\label{eqn:proof_inc_2}
\end{equation}
```

According to Rule 4 of Def. <a href="#def:pddlplus_discrete_proj" data-reference-type="ref" data-reference="def:pddlplus_discrete_proj">5</a>, each numeric variable $`x \in X`$ changes over $`\delta`$ according to the active processes but, since $`\mathds{H}^\pi(T_i) \equiv s_i`$, due to the inductive hypothesis, then there exists at most a single numeric continuous effects affecting $`x`$ in $`s_i`$, i.e., $`\ensuremath{\langle x, \xi \rangle}`$, and then the update-rule for $`x`$ can be simplified as follows:
``` math
\begin{equation}
\mathds{H}_s^\pi(T_{i+1})[x] = 
\mathds{H}_s^\pi(T_i)[x] + %\hspace{-1.5cm}
\mathds{H}_s^\pi(T_i)[\Delta(\xi, \delta)].
\label{eqn:proof_inc_1}
\end{equation}
```

Since $`s_i \equiv \mathds{H}^\pi_s(T_i)`$ by inductive hypothesis, the right-hand side expressions of Formulae <a href="#eqn:proof_inc_1" data-reference-type="ref" data-reference="eqn:proof_inc_1">[eqn:proof_inc_1]</a>-<a href="#eqn:proof_inc_2" data-reference-type="ref" data-reference="eqn:proof_inc_2">[eqn:proof_inc_2]</a> are the same. Thus $`s_{i+1}`$ and $`\mathds{H}^\pi_s(T_{i+1})`$ are equivalent. $`\square`$ ◻

</div>

<div id="prop:not_complete" class="prop">

**Proposition 2** (Incompleteness of POLY$`^-`$). *Let $`\Pi`$ be a <span class="smallcaps">pddl+</span> problem, and let $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$ be the <span class="smallcaps">pddl2.1</span> problem obtained by using the $`\textsc{poly}^-`$ translation discretised in $`t = \delta`$. If $`\Pi`$ admits a solution then $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$ may not admit it.*

</div>

<div class="proof">

*Sketch.* To show the correctness of the proposition we build the simplest case in which a solution $`\pi_t`$ for $`\Pi`$ does not admit a corresponding solution $`\pi'`$ for $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$. Let $`\pi_t = \ensuremath{\langle \pi, (0, t_e) \rangle}`$ be a valid solution for $`\Pi`$ (assume w.l.o.g. $`t_s=0`$) under $`\delta`$ discretisation and assume that $`\pi_t`$ induces, according to Def. <a href="#def:pddlplus_discrete_proj" data-reference-type="ref" data-reference="def:pddlplus_discrete_proj">5</a>, a discrete projection $`\mathds{H}^{\pi}`$ in which the following conditions are satisfied:

- in the first STP of $`\mathds{H}^{\pi}`$, i.e., $`T_0 = \ensuremath{\langle 0, 0 \rangle}`$, two numeric continuous effect affecting the same variable $`x \in X`$ are active, i.e, $`\mathds{H}^\pi_{s}(T_0) \models \textit{pre}(\rho) \land \textit{pre}(\rho')`$ with $`\rho, \rho' \in P, 
  %\; \rho \not = \rho', 
  \; \ensuremath{\langle x, \xi \rangle} \in \textit{eff}(\rho)`$ and $`\ensuremath{\langle x, \xi' \rangle} \in \textit{eff}(\rho')`$;

- $`\mathds{H}^{\pi}`$ is monotonous over $`(0, \delta)`$.

Using the translation $`\textsc{poly}^-`$, we get a <span class="smallcaps">pddl2.1</span> planning problem $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$ where the action *SIM* has, w.r.t. $`\rho`$ and $`\rho'`$, the following conditional effects:
``` math
\begin{align*}
\small
\textit{eff}(\textit{SIM}) = \ensuremath{\{
\ensuremath{\textit{pre}(\rho) \triangleright \ensuremath{\{\ensuremath{\langle op, x, \Delta(\xi, \delta) \rangle}\}}},
\ensuremath{\textit{pre}(\rho') \triangleright \ensuremath{\{\ensuremath{\langle op', x, \Delta(\delta, \xi') \rangle}\}}},...
\}}
\end{align*}
```

Let $`\pi'`$ be a <span class="smallcaps">pddl2.1</span> plan constructed in such a way that: i) for each $`\ensuremath{\langle  a, t  \rangle} \in \pi`$ then $`a' \in \pi'`$ (where $`a'`$ is the compiled version of $`a`$); ii) for each $`\ensuremath{\langle  a_i, t_i  \rangle}, \ensuremath{\langle  a_j, t_j  \rangle}`$ with $`a_i \prec a_j`$ in $`\pi`$ then $`a'_i \prec a'_j`$ in $`\pi'`$ iii) a sequence, possibly empty, of *SIM* actions has to be placed before each action $`a'_i \in \pi'`$ and at the end of $`\pi'`$ according to the following structure:
``` math
{
\pi' = 
\ensuremath{\langle 
\ensuremath{\langle \textit{SIM} \rangle}\times{\frac{t_0 }{\delta}}, a'_0, \ensuremath{\langle \textit{SIM} \rangle}\times{\frac{t_1-t_0}{\delta}}, ..., a'_{n{-}1}, \ensuremath{\langle \textit{SIM} \rangle}\times{\frac{t_e - t_{n{-}1}}{\delta}}
 \rangle}
}
```
where $`\ensuremath{\langle \textit{SIM} \rangle} \times k`$ indicates $`k`$ repetitions of $`\textit{SIM}`$.

By using this mapping from $`\pi_t`$ to $`\pi'`$, we get that the first action of $`\pi'`$ is *SIM*, which is used to simulate the passage of time from $`0`$ to $`\delta`$. $`\Pi`$ and $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$ have the same initial state and then *SIM* is applied in a state $`I \models \textit{pre}(\rho) \land \textit{pre}(\rho')`$, thus activating the aforementioned conditional effects which both affect $`x`$. The state thus generated has to be considered, according to the <span class="smallcaps">pddl2.1</span> semantic, inconsistent and it has to be pruned from the search space induced by $`\Pi_{\ensuremath{\textsc{poly}^-}}`$. It follows that the action *SIM* is not applicable in $`I`$ within $`\Pi_{\ensuremath{\textsc{poly}^-}}`$, and then $`\pi'`$ is not a valid solution for $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$. $`\square`$ ◻

</div>

Above, we have shown an example where the translation scheme $`\textsc{poly}^-`$ generates a numeric problem whose induced search space does not contain some of the states present and reachable in the original problem. The next definition formalises this aspect in general terms through the notion of forbidden states.

<div id="def:fs" class="defi">

**Definition 8**. *Let $`\Pi`$ and $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$ be a <span class="smallcaps">pddl+</span> and a <span class="smallcaps">pddl2.1</span> problem obtained by using the $`\textsc{poly}^-`$ translation discretised in $`t = \delta`$. Let $`\ensuremath{\textit{FP}}(\Pi)  = \ensuremath{\{
    \ensuremath{\langle \rho, \rho' \rangle} \; \mid \; \ensuremath{\langle x, \xi \rangle} \in \textit{eff}(\rho), \ensuremath{\langle x', \xi' \rangle} \in \textit{eff}(\rho'), 
     x = x', \; \rho \not = \rho'
    \}}`$ and $`states(\Pi)  = \ensuremath{\{\bot, \top\}}^{|F|} \times (\mathbb{R} \cup \ensuremath{\{\bot\}})^{|X|}`$, we define the set of forbidden states for $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$ as follows:
``` math
\ensuremath{\textit{FS}}(\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}) = \ensuremath{\{s \mid s\in states(\Pi), s \models \hspace{-0.5cm} \bigvee_{
    \ensuremath{\langle \rho, \rho' \rangle} \in \ensuremath{\textit{FP}}(\Pi)
    }{
    \hspace{-0.5cm}
    \textit{pre}(\rho) \land \textit{pre}(\rho')
    }\}}
```*

</div>

The set of forbidden states for $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$ is defined as the set of states over $`X \cup V`$ where there exists at least one pair of active forbidden processes. A pair of processes $`\ensuremath{\langle \rho, \rho' \rangle}`$ is said to be forbidden, i.e., $`\ensuremath{\langle \rho, \rho' \rangle} \in \ensuremath{\textit{FP}}(\Pi)`$, iff $`\rho`$ and $`\rho'`$ have continuous numeric effects having the same variable as right-hand side value.

Note that these states are labeled as *forbidden* in the sense that, once reached, it is not possible to apply the *SIM* action as its execution would cause the generation of an undefined state. This means that a $`\pi'`$ plan solving $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$ can induce a forbidden state as long as no *SIM* action is applied in it.

Also note that Def. <a href="#def:fs" data-reference-type="ref" data-reference="def:fs">8</a> is independent of $`I`$, $`G`$ or of the reachability of such states. Therefore we could have a $`\Pi`$ problem such that $`\ensuremath{\textit{FS}}(\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}) \not = \emptyset`$ but in which such states are unreachable.

In the following we outline a syntactic property that a domain has to satisfy in order to ensure that $`\textsc{poly}^-`$ is complete other than sound.

<div id="def:monolvalue-instance" class="defi">

**Definition 9**. *Let $`\Pi`$ be a <span class="smallcaps">pddl+</span> problem. We say that $`\Pi`$ is mono left-hand side (shortened in $`\textit{1-lhs}`$) if it does not have two processes having numeric continuous effects having as left-hand side value the same numeric variable.*

</div>

<div id="prop:complete_if1lhs" class="prop">

**Proposition 3** (Completeness of POLY$`^-`$ over $`\textit{1-lhs}`$ problems). *Let $`\Pi`$ be a $`\textit{1-lhs}`$ <span class="smallcaps">pddl+</span> problem, and let $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$ be the <span class="smallcaps">pddl2.1</span> problem obtained by using the $`\textsc{poly}^-`$ translation discretised in $`t = \delta`$. If $`\Pi`$ admits a solution then also $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$ admits it.*

</div>

<div class="proof">

*Sketch.* Let $`\pi_t = \ensuremath{\langle \pi, \ensuremath{\langle 0, t_e \rangle} \rangle}`$ be a valid solution for $`\Pi`$ (assume w.l.o.g. that $`t_s = 0`$). Let $`\pi_{\ensuremath{\textsc{poly}^-}}`$ be a <span class="smallcaps">pddl2.1</span> plan constructed in such a way that: i) for each $`\ensuremath{\langle  a, t  \rangle} \in \pi`$ then $`a' \in \pi_{\ensuremath{\textsc{poly}^-}}`$ (where $`a'`$ is the compiled version of $`a`$); ii) for each $`\ensuremath{\langle  a_i, t_i  \rangle}, \ensuremath{\langle  a_j, t_j  \rangle}`$ with $`a_i \prec a_j`$ in $`\pi`$ then $`a'_i \prec a'_j`$ in $`\pi_{\ensuremath{\textsc{poly}^-}}`$ iii) a sequence, possibly empty, of *SIM* actions has to be placed before each action $`a'_i \in \pi_{\ensuremath{\textsc{poly}^-}}`$ and at the end of $`\pi_{\ensuremath{\textsc{poly}^-}}`$ according to the following structure
``` math
{
\pi_{\ensuremath{\textsc{poly}^-}} = 
\ensuremath{\langle 
\ensuremath{\langle \textit{SIM}\hspace{0.04cm} \rangle}\times{\frac{t_0 }{\delta}}, a'_0, \ensuremath{\langle \textit{SIM}\hspace{0.04cm} \rangle}\times{\frac{t_1-t_0}{\delta}}, ..., a'_{n{-}1}, \ensuremath{\langle \textit{SIM}\hspace{0.04cm} \rangle}\times{\frac{t_e - t_{n{-}1}}{\delta}}
 \rangle}
}
```
where $`\ensuremath{\langle \textit{SIM}\hspace{0.04cm} \rangle}\times k`$ indicates $`k`$ repetitions of $`\textit{SIM}`$.

In order to prove that $`\pi_{\ensuremath{\textsc{poly}^-}}`$ is a valid solution for $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$, it suffices to show that the states belonging to $`\tau`$ and $`\tau'`$, and having the same position, are equivalent. This is proved by induction on $`\tau'`$ and $`\tau'`$ in a similar way to the opposite direction. The structure of the proof remains unchanged except for the discussion of *temporal transitions* exploiting the $`\textit{1-lhs}`$ property.

*Temporal Transition* Let $`i`$ be an index such that $`T_{i} = \langle t_{i}, n_{i} \rangle`$ and $`T_{i+1} = \langle t_{i} + \delta, 0 \rangle`$ are two STPs of $`\mathds{H}^\pi`$. Again, we focus the discussion on a single numeric variable $`x \in X`$. According to Rule 4 of Def. <a href="#def:pddlplus_discrete_proj" data-reference-type="ref" data-reference="def:pddlplus_discrete_proj">5</a>, each numeric variable $`x \in X`$ changes over $`\delta`$ according to the active processes in $`\ensuremath{\mathcal{C}}(\mathds{H}_s^\pi(T_i))`$ but, since $`\Pi`$ is by hypothesis a $`\textit{1-lhs}`$ task, then there exists at most a single numeric effects affecting $`x`$, i.e., $`\ensuremath{\langle x, \xi \rangle}`$, and the update-rule for $`x`$ can be simplified as follows:
``` math
\begin{equation}
\mathds{H}_s^\pi(T_{i+1})[x] = 
\mathds{H}_s^\pi(T_i)[x] + %\hspace{-1.5cm}
\mathds{H}_s^\pi(T_i)[\Delta(\xi, \delta)].
\label{eqn:proof_inc_3}
\end{equation}
```

Since $`s_i \equiv \mathds{H}^\pi_s(T_i)`$ by inductive hypothesis, then each effect of $`\textit{SIM}_i`$ has to refer to one and only one variable. Therefore $`\ensuremath{\langle inc, x, \Delta(\xi, \delta) \rangle} \in \textit{eff}{(\textit{SIM}_i)}`$, which corresponds to enforce the transition as the following:
``` math
\begin{equation}
s_{i+1}[x] = \gamma(s_i, \textit{SIM}_i)[x] =
% \gamma(s_i, \tup{\top, \set{ \tup{inc, x, \Delta(\xi, \delta)}}})[x] = 
s_i[x] + s_i[\Delta(\xi, \delta)]
\label{eqn:proof_inc_4}
\end{equation}
```
Since $`s_i = \mathds{H}^\pi_s(T_i)`$ by inductive hypothesis, then the right-hand side expressions of Formulae <a href="#eqn:proof_inc_3" data-reference-type="ref" data-reference="eqn:proof_inc_3">[eqn:proof_inc_3]</a>-<a href="#eqn:proof_inc_4" data-reference-type="ref" data-reference="eqn:proof_inc_4">[eqn:proof_inc_4]</a> are the same. Thus $`s_{i+1}`$ and $`\mathds{H}^\pi_s(T_{i+1})`$ are equivalent. $`\square`$ ◻

</div>

The property of completeness stated in Proposition <a href="#prop:complete_if1lhs" data-reference-type="ref" data-reference="prop:complete_if1lhs">3</a> derives from the definition of $`\textit{1-lhs}`$ domain which implies that the set of forbidden states is necessarily empty as forbidden pair processes cannot exist. The semantic property of being $`\textit{1-lhs}`$ is sufficient but not necessary (in the sense that there may be problems that are not $`\textit{1-lhs}`$ where $`\textsc{poly}^-`$ is sound and complete).

In the following, we study in what relationship the solution space of $`\Pi`$ and $`\Pi_{\ensuremath{\textsc{poly}^-}}`$ are in order to actually understand what we can expect if we use $`\textsc{poly}^-`$. To do so, let us denote with $`\pi_{\ensuremath{\textsc{poly}^-}} = map^{-1}(\pi_t)`$ the procedure used in Proposition <a href="#prop:sound" data-reference-type="ref" data-reference="prop:sound">1</a> to generate a <span class="smallcaps">pddl2.1</span> starting from <span class="smallcaps">pddl+</span>

<div class="defi">

**Definition 10**. *Let $`\Pi`$ be a $`\textit{1-lhs}`$ <span class="smallcaps">pddl+</span> problem, and let $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$ be the <span class="smallcaps">pddl2.1</span> problem obtained by using the $`\textsc{poly}^-`$ translation discretised in $`t = \delta`$. We define the solution space of $`\Pi`$ and $`\Pi_{\ensuremath{\textsc{poly}^-}}`$ as follows:
``` math
\begin{align*}
\ensuremath{\textit{SS}}(\Pi) & = \ensuremath{\{
\pi_t \; \mid \; \pi_t \text{ is a valid solution for }\Pi
\}},\\
\ensuremath{\textit{SS}}(\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}) & = \ensuremath{\{
map^{-1}(\pi_{\ensuremath{\textsc{poly}^-}}) \; \mid \; \pi_{\ensuremath{\textsc{poly}^-}} \text{ is a valid solution for }\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}
\}}\\
\end{align*}
```*

</div>

<div id="prop:prop_ss" class="obs">

**Observation 1**. *Let $`\Pi`$ be a <span class="smallcaps">pddl+</span> problem, and let $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$ be the <span class="smallcaps">pddl2.1</span> problem obtained by using the $`\textsc{poly}^-`$ translation discretised in $`t = \delta`$, then the following relationship hold:*

1.  *in the general case it holds that $`\ensuremath{\textit{SS}}(\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}) \subseteq \ensuremath{\textit{SS}}(\Pi)`$;*

2.  *if $`\Pi`$ is $`\textit{1-lhs}`$, then $`\ensuremath{\textit{SS}}(\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}) = \ensuremath{\textit{SS}}(\Pi)`$;*

3.  *if $`\Pi`$ is not $`\textit{1-lhs}`$ and then there exists a plan $`\pi`$ for $`\Pi`$ whose execution generates a $`s \in \ensuremath{\textit{FS}}(\Pi)`$, in which time has to pass, then $`\pi \not \in \ensuremath{\textit{SS}}(\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}})`$ and thus $`\ensuremath{\textit{SS}}(\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}) \subset \ensuremath{\textit{SS}}(\Pi)`$;*

4.  *if $`\Pi`$ is not $`\textit{1-lhs}`$ and each $`\pi \in \ensuremath{\textit{SS}}(\Pi)`$ generates a state $`s \in \ensuremath{\textit{FS}}(\Pi)`$, in which time has to pass, $`\ensuremath{\textit{SS}}(\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}) = \emptyset`$.*

</div>

<div class="ex">

**Example 1**. *Let $`\Pi = \ensuremath{\langle F, X, I, G, A, \emptyset, P \rangle}`$ be a <span class="smallcaps">pddl+</span> problem without events encompassing one Boolean variable, i.e., $`F = \ensuremath{\{f_1\}}`$, four numeric variables, i.e., $`X = \ensuremath{\{x_1, x_2, x_3, x_4\}}`$ and two processes $`P = \ensuremath{\{\rho_1, \rho_2\}}`$ such that:
``` math
\begin{align*}
\centering
\rho_1 = \ensuremath{\langle x_1 > 0,
\ensuremath{\{\ensuremath{\langle x_2, x_3  \rangle}\}}
 \rangle}, \;
\rho_2 = \ensuremath{\langle f_1,
\ensuremath{\{\ensuremath{\langle x_2, x_4  \rangle}\}}
 \rangle}
\end{align*}
```
According to R4 of Def. <a href="#def:pddlplus_discrete_proj" data-reference-type="ref" data-reference="def:pddlplus_discrete_proj">5</a>, $`\rho_1`$ affects $`x_2`$ according to $`\frac{dx_2}{dt} = x_3`$ when $`x_1 > 0`$ holds and, similarly, $`\rho_1`$ affects $`x_2`$ according to $`\frac{dx_2}{dt} = x_4`$ when $`f_1`$ holds. Finally, if $`x_1 > 0 \land f_1`$, then $`\frac{dx_2}{dt} = x_3 + x_4`$.*

#### <span class="smallcaps">poly</span>

*Let $`\textit{ne}_1 = \ensuremath{\langle x_2,x_3 \rangle}`$ and $`\textit{ne}_2 = \ensuremath{\langle x_2,x_4 \rangle}`$ be the numeric continuous effects of $`\rho_1`$ and $`\rho_2`$, respectively. The <span class="smallcaps">pddl2.1</span> problem obtained using <span class="smallcaps">poly</span> discretised in $`t = \delta`$ is $`\Pi_{\textsc{poly}} = \ensuremath{\langle F \cup \{\textit{ne}_1,\textit{ne}_2\} \cup \ensuremath{\{\textit{pause}\}}, X \cup \{\ensuremath{x_1^{\textit{copy}}}, \ensuremath{x_2^{\textit{copy}}}, \ensuremath{x_3^{\textit{copy}}}, \ensuremath{x_4^{\textit{copy}}}\}, I, G \wedge \lnot \textit{pause}, A_c \cup \ensuremath{\{\textit{SIM}\text{-}\textit{ne}_1, \textit{SIM}\text{-}\textit{ne}_2\}} \cup \ensuremath{\{\textit{start}, \textit{end}\}} , c \rangle}`$ such that:
``` math
\begin{align*}
\textit{start}= & \ensuremath{\langle \lnot \textit{pause}, \ensuremath{\{
\ensuremath{\langle ass, \ensuremath{x_1^{\textit{copy}}}, x_1 \rangle},
\ensuremath{\langle ass, \ensuremath{x_2^{\textit{copy}}}, x_2 \rangle},\\
&\ensuremath{\langle ass, \ensuremath{x_3^{\textit{copy}}}, x_3 \rangle},
\ensuremath{\langle ass, \ensuremath{x_4^{\textit{copy}}}, x_4 \rangle}, \textit{pause}
\}} \rangle}\\
\textit{SIM}\text{-}\textit{ne}_1 = & \ensuremath{\langle \textit{pause}\land \lnot \ensuremath{\textit{done}}_{\textit{ne}_1},
\ensuremath{\{\ensuremath{(\ensuremath{x_1^{\textit{copy}}} > 0) \triangleright \ensuremath{\{\ensuremath{\langle inc, x_2, \ensuremath{x_3^{\textit{copy}}} \cdot \delta \rangle}\}}}, \ensuremath{\textit{done}}_{\textit{ne}_1}\}}
 \rangle}\\
\textit{SIM}\text{-}\textit{ne}_2 = & \ensuremath{\langle \textit{pause}\lnot \land \ensuremath{\textit{done}}_{\textit{ne}_2},
\ensuremath{\{
\ensuremath{f_1 \triangleright \ensuremath{\{\ensuremath{\langle inc, x_2, \ensuremath{x_4^{\textit{copy}}} \cdot \delta \rangle}\}}}, \ensuremath{\textit{done}}_{\textit{ne}_2}
\}}
 \rangle}
\\
\textit{end}= & \ensuremath{\langle \textit{pause}\land \ensuremath{\textit{done}}_{\textit{ne}_1} \land \ensuremath{\textit{done}}_{\textit{ne}_2}, \ensuremath{\{\lnot \textit{pause}, \lnot \ensuremath{\textit{done}}_{\textit{ne}_1}, \\&
\lnot \ensuremath{\textit{done}}_{\textit{ne}_2}\}}  \rangle}
\end{align*}
```*

#### $`\textsc{poly}^-`$

*The <span class="smallcaps">pddl2.1</span> problem obtained using $`\textsc{poly}^-`$ discretised in $`t = \delta`$ is $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}= \ensuremath{\langle F, X , I, G , A \cup \ensuremath{\{\textit{SIM}\}}, c \rangle}`$ such that:\
``` math
\begin{align*}
{
\textit{SIM}= \ensuremath{\langle \top, \ensuremath{x_1 > 0 \triangleright \ensuremath{\langle inc, x_2, x_3 \cdot \delta \rangle}}, \ensuremath{f_1 \triangleright \ensuremath{\langle inc, x_2, x_4 \cdot \delta \rangle}}
 \rangle}
}
\end{align*}
```
Note that $`\Pi`$ is not a $`\textit{1-lhs}`$ because $`\textit{ne}_1`$ and $`\textit{ne}_2`$ affect the same variable, i.e., $`x_2`$, and so the transformation $`\textsc{poly}^-`$ could not preserve the solution space of $`\Pi.`$ We can define the set of forbidden state for $`\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}`$ as follows:
``` math
\begin{align*}
{
\ensuremath{\textit{FS}}(\ensuremath{\Pi_{\ensuremath{\textsc{poly}^-}}}) = \ensuremath{\{s \in states(\Pi), \; s \models f_1 \land x_1 > 0\}}
}
\end{align*}
```*

</div>

# Experimental Analysis

Our experimental analysis aims to evaluate the benefit that the proposed translation can provide to a numeric planning engine, with particular regards to the polynomial translation proposed in (Percassi et al., n.d.).

<table id="poly-table">
<caption>Performance achieved by <span class="smallcaps">Metric-FF</span> when run on models generated using the <span class="smallcaps">poly</span> and <span class="math inline">$\textsc{poly}^-$</span> translations. Results are presented in terms of coverage (number of solved instances), average runtime, average makespan, and average number of nodes expanded during the search process. Averages are calculated considering instances solved by all approaches. ‘’—‘’ indicates that no instances can be considered for the average calculation. <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow></mrow><annotation encoding="application/x-tex"></annotation></semantics></math> is used to indicate domain models that do not satisfy the <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="italic">1-𝑙ℎ𝑠</mtext><annotation encoding="application/x-tex">\textit{1-lhs}</annotation></semantics></math> property. </caption>
<tbody>
<tr>
<td rowspan="3" style="text-align: left;">Domain</td>
<td colspan="2" style="text-align: center;">Coverage</td>
<td colspan="2" style="text-align: center;">Search Time</td>
<td colspan="2" style="text-align: center;">Makespan</td>
<td colspan="2" style="text-align: center;">Evaluated Nodes</td>
</tr>
<tr>
<td colspan="2" style="text-align: center;"></td>
<td colspan="2" style="text-align: center;">(seconds)</td>
<td colspan="2" style="text-align: center;"></td>
<td colspan="2" style="text-align: center;">(<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>×</mi><annotation encoding="application/x-tex">\times</annotation></semantics></math>1000)</td>
</tr>
<tr>
<td style="text-align: center;"><span class="smallcaps">poly</span></td>
<td style="text-align: center;"><span class="math inline">$\textsc{poly}^{-}$</span></td>
<td style="text-align: center;"><span class="smallcaps">poly</span></td>
<td style="text-align: center;"><span class="math inline">$\textsc{poly}^{-}$</span></td>
<td style="text-align: center;"><span class="smallcaps">poly</span></td>
<td style="text-align: center;"><span class="math inline">$\textsc{poly}^{-}$</span></td>
<td style="text-align: center;"><span class="smallcaps">poly</span></td>
<td style="text-align: center;"><span class="math inline">$\textsc{poly}^{-}$</span></td>
</tr>
<tr>
<td style="text-align: left;">Rover (20)</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;"><strong>20</strong></td>
<td style="text-align: center;">61.4</td>
<td style="text-align: center;"><strong>12.4</strong></td>
<td style="text-align: center;"><strong>500.0</strong></td>
<td style="text-align: center;"><strong>500.0</strong></td>
<td style="text-align: center;">14.0</td>
<td style="text-align: center;"><strong>4.0</strong></td>
</tr>
<tr>
<td style="text-align: left;">Lin-Car (10)</td>
<td style="text-align: center;"><strong>10</strong></td>
<td style="text-align: center;"><strong>10</strong></td>
<td style="text-align: center;">7.0</td>
<td style="text-align: center;"><strong>3.8</strong></td>
<td style="text-align: center;">16.1</td>
<td style="text-align: center;"><strong>14.9</strong></td>
<td style="text-align: center;">2.6</td>
<td style="text-align: center;"><strong>0.4</strong></td>
</tr>
<tr>
<td style="text-align: left;">Lin-Gen (10)</td>
<td style="text-align: center;"><strong>10</strong></td>
<td style="text-align: center;">—</td>
<td style="text-align: center;">—</td>
<td style="text-align: center;">—</td>
<td style="text-align: center;">—</td>
<td style="text-align: center;">—</td>
<td style="text-align: center;">—</td>
<td style="text-align: center;">—</td>
</tr>
<tr>
<td style="text-align: left;">UTC (10)</td>
<td style="text-align: center;"><strong>7</strong></td>
<td style="text-align: center;">—</td>
<td style="text-align: center;">—</td>
<td style="text-align: center;">—</td>
<td style="text-align: center;">—</td>
<td style="text-align: center;">—</td>
<td style="text-align: center;">—</td>
<td style="text-align: center;">—</td>
</tr>
<tr>
<td style="text-align: left;">Baxter (20)</td>
<td style="text-align: center;"><strong>19</strong></td>
<td style="text-align: center;"><strong>19</strong></td>
<td style="text-align: center;"><strong>12.2</strong></td>
<td style="text-align: center;">12.4</td>
<td style="text-align: center;">17.7</td>
<td style="text-align: center;"><strong>14.6</strong></td>
<td style="text-align: center;"><strong>27.1</strong></td>
<td style="text-align: center;">68.3</td>
</tr>
<tr>
<td style="text-align: left;">OT-Car (20)</td>
<td style="text-align: center;">18</td>
<td style="text-align: center;"><strong>19</strong></td>
<td style="text-align: center;">14.1</td>
<td style="text-align: center;"><strong>6.2</strong></td>
<td style="text-align: center;">43.1</td>
<td style="text-align: center;"><strong>24.6</strong></td>
<td style="text-align: center;">106.3</td>
<td style="text-align: center;"><strong>15.3</strong></td>
</tr>
</tbody>
</table>

We consider the well-known numeric planning system <span class="smallcaps">Metric-FF</span>(Hoffmann 2003), and compare the performance of such a system with both the complete and the incomplete polynomial schemata followed by the (unchanged) translation that handles events. Our experiments were run on an Intel Xeon Gold 6140M CPUs with 2.30 GHz. For each instance, we set a cutoff time of $`900`$ seconds, and RAM was limited to 8 GB. As benchmarks, we consider the same suite examined in (Percassi et al., n.d.) which includes the following domains: Solar-Rover (Rover), Linear-Car (Lin-Car), Linear-Generator (Lin-Gen), Urban-Traffic-Control (UTC) from (Vallati et al. 2016), Baxter from (Bertolucci et al. 2019) and Overtaking-Car (OT-Car). The benchmark suite is available at: <https://bit.ly/30gMyNW>. Out of the considered benchmark domains, 3 satisfy the $`\textit{1-lhs}`$ property: Solar-Rover, Linear-Car, and Overtaking-Car. The remaining domains, i.e. Linear-Generator, UTC, and Baxter, do not satisfy the mentioned property.

Table <a href="#poly-table" data-reference-type="ref" data-reference="poly-table">1</a> shows how the $`\textsc{poly}^-`$ translation performs compared to the <span class="smallcaps">poly</span> translation. It is worth reminding that $`\textsc{poly}^-`$ is a translation that does not guarantee completeness, unless the $`\textit{1-lhs}`$ property is satisfied for the <span class="smallcaps">pddl+</span> domain model. In UTC and Lin-Gen, <span class="smallcaps">Metric-FF</span> is not able to solve any instance when using the models generated using the $`\textsc{poly}^-`$ translation. However, in Baxter, $`\textsc{poly}^-`$ allows <span class="smallcaps">Metric-FF</span> to deliver good coverage and plan quality performance: this is due to the fact that Baxter instances can be solved in numerous different ways, and therefore the incompleteness is not removing all the paths to goal states. However, the use of $`\textsc{poly}^-`$ in Baxter forces the planning engine to explore a larger chunk of the search space, resulting in a higher runtime. In the other domains, where the $`\textit{1-lhs}`$ property is satisfied, $`\textsc{poly}^-`$ always allows <span class="smallcaps">Metric-FF</span> to deliver much better performance than <span class="smallcaps">poly</span> in terms of runtime.

Results presented in Table <a href="#poly-table" data-reference-type="ref" data-reference="poly-table">1</a> suggest that there is a trade-off to consider when selecting between <span class="smallcaps">poly</span> and $`\textsc{poly}^-`$. The former provides guarantees of completeness, but the latter can generate translations that are more amenable to be exploited by the selected <span class="smallcaps">pddl2.1</span> planning engine. This trade-off is easily observed when the number of evaluated nodes is compared. Figure <a href="#fig:polycomparison" data-reference-type="ref" data-reference="fig:polycomparison">1</a> compares the number of nodes evaluated and the search time of <span class="smallcaps">Metric-FF</span> when using <span class="smallcaps">poly</span>(y-axis) or $`\textsc{poly}^-`$(x-axis): besides the instances where the use of $`\textsc{poly}^-`$ does not allow to generate a solution, in almost all cases it allows the planning engine to find a solution while expanding a significantly smaller number of nodes, and requiring less CPU-time.

<figure id="fig:polycomparison" data-latex-placement="t">
<div class="minipage">
<img src="figures/poly_vs_polyminus_total_scatter_ExpNodes.jpg" />
</div>
<div class="minipage">
<img src="figures/poly_vs_polyminus_total_scatter_Time.jpg" />
</div>
<figcaption>Scatter plots comparing the number of nodes evaluated (left) and the search time (right) needed by <span class="smallcaps">Metric-FF</span> when run using models generated by the <span class="smallcaps">poly</span> translation (y-axis) or the <span class="math inline">$\textsc{poly}^-$</span> translation (x-axis).</figcaption>
</figure>

<figure id="fig:polyportfolio" data-latex-placement="t">
<img src="figures/polystar.png" style="width:50.0%" />
<figcaption>Coverage over time of <span class="smallcaps">Metric-FF</span> when using <span class="smallcaps">poly</span>, <span class="math inline">$\textsc{poly}^-$</span>, or a portfolio approach combining them (<span class="math inline">$\textsc{poly}^*$</span>).</figcaption>
</figure>

Given the results presented in Table <a href="#poly-table" data-reference-type="ref" data-reference="poly-table">1</a> and Figure <a href="#fig:polycomparison" data-reference-type="ref" data-reference="fig:polycomparison">1</a>, a question naturally arises: is it possible to combine the strengths of <span class="smallcaps">poly</span> and $`\textsc{poly}^-`$? Interestingly, the fact that a <span class="smallcaps">pddl+</span> domain model satisfies the $`\textit{1-lhs}`$ property can be straightforwardly checked while parsing the model. This opens the way to the combination of the <span class="smallcaps">poly</span> and $`\textsc{poly}^-`$ translations into a portfolio approach, where $`\textsc{poly}^-`$ is used on a considered instance if the $`\textit{1-lhs}`$ property is satisfied, and <span class="smallcaps">poly</span> is exploited otherwise. Figure <a href="#fig:polyportfolio" data-reference-type="ref" data-reference="fig:polyportfolio">2</a> shows the coverage over time of <span class="smallcaps">Metric-FF</span> when the above described portfolio ($`\textsc{poly}^*`$) is in use, compared to the performance achieved by using only <span class="smallcaps">poly</span> or $`\textsc{poly}^-`$. For reference, we include also the performance achieved by ENHSP20 (Scala et al. 2016), a native <span class="smallcaps">pddl+</span> state-of-the-art planning engine, when run on the original PDDL+ models. As expected, the combination of the translations allows to exploit the strengths of $`\textsc{poly}^-`$, in terms of quickly solving a large number of instances, without the drawback of limited coverage due to the incompleteness of the translation. Even when a significant amount of CPU-time is made available to the planning engine, the combination of the translations can be beneficial in terms of overall coverage.

# Conclusion

We introduced a sound but not complete translation from discretised <span class="smallcaps">pddl+</span> to numeric planning. The introduced $`\textsc{poly}^-`$ translation can generate more compact encodings, but its completeness is guaranteed only on a subclass of <span class="smallcaps">pddl+</span> problems, that we defined as $`\textit{1-lhs}`$. Our experimental analysis, run on a variety of <span class="smallcaps">pddl+</span> benchmarks, confirms the benefits of using the proposed $`\textsc{poly}^-`$ translation. Further, it shows that $`\textsc{poly}^-`$ can be beneficial also in some cases where the model is not $`\textit{1-lhs}`$, if the solution space of a problem admits solutions that do not require intermediate states in which two continuous numerical effects that affect the same variable are simultaneously active.

Future work will focus on optimising the considered polynomial translations, and in investigating advanced ways for selecting and combining different translations at runtime.

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-DBLP:conf/aiia/BertolucciCMMV19" class="csl-entry">

Bertolucci, Riccardo, Alessio Capitanelli, Marco Maratea, Fulvio Mastrogiovanni, and Mauro Vallati. 2019. “Automated Planning Encodings for the Manipulation of Articulated Objects in 3D with Gravity.” *Proceedings of AI\*IA*, 135–50.

</div>

<div id="ref-5671413" class="csl-entry">

Cooper, M. C., F. Maris, and P. Régnier. 2010. “Compilation of a High-Level Temporal Planning Language into PDDL 2.1.” *2010 22nd IEEE International Conference on Tools with Artificial Intelligence*, 181–88.

</div>

<div id="ref-fox2003pddl2" class="csl-entry">

Fox, Maria, and Derek Long. 2003. “PDDL2.1: An Extension to PDDL for Expressing Temporal Planning Domains.” *Journal of Artificial Intelligence Research* 20: 61–124.

</div>

<div id="ref-foxlong_pddlplus" class="csl-entry">

Fox, Maria, and Derek Long. 2006. “Modelling Mixed Discrete-Continuous Domains for Planning.” *Journal of Artificial Intelligence Research* 27: 235–97.

</div>

<div id="ref-grastien:17:cpces" class="csl-entry">

Grastien, Alban, and Enrico Scala. 2017. “Intelligent Belief State Sampling for Conformant Planning.” *Proceedings of IJCAI*, 4317–23.

</div>

<div id="ref-metricff" class="csl-entry">

Hoffmann, Jörg. 2003. “The Metric-FF Planning System: Translating ”Ignoring Delete Lists” to Numeric State Variables.” *Journal of Artificial Intelligence Research* 20: 291–341.

</div>

<div id="ref-keyder2009soft" class="csl-entry">

Keyder, Emil, and Hector Geffner. 2009. “Soft Goals Can Be Compiled Away.” *Journal of Artificial Intelligence Research* 36: 547–56.

</div>

<div id="ref-palacios2009compiling" class="csl-entry">

Palacios, Hector, and Hector Geffner. 2009. “Compiling Uncertainty Away in Conformant Planning Problems with Bounded Width.” *Journal of Artificial Intelligence Research* 35: 623–75.

</div>

<div id="ref-percassi2019compiling" class="csl-entry">

Percassi, Francesco, and Alfonso E Gerevini. 2019. “On Compiling Away PDDL3 Soft Trajectory Constraints without Using Automata.” *Proceedings of ICAPS*, 320–28.

</div>

<div id="ref-pddlplus_translations" class="csl-entry">

Percassi, Francesco, Enrico Scala, and Mauro Vallati. n.d. “Translations from Discretised PDDL+ to Numeric Planning.” *Proceedings of ICAPS*, 252–61.

</div>

<div id="ref-scala:21:ndcpces" class="csl-entry">

Scala, Enrico, and Alban Grastien. 2021. “Non-Deterministic Conformant Planning Using a Counterexample-Guided Incremental Compilation to Classical Planning.” *Proceedings of ICAPS*, 299–307.

</div>

<div id="ref-DBLP:conf/ecai/ScalaHTR16" class="csl-entry">

Scala, Enrico, Patrik Haslum, Sylvie Thiébaux, and Miquel Ramı́rez. 2016. “Interval-Based Relaxation for General Numeric Planning.” *ECAI 2016 - 22nd European Conference on Artificial Intelligence* 285: 655–63.

</div>

<div id="ref-taig2013compiling" class="csl-entry">

Taig, Ran, and Ronen I Brafman. 2013. “Compiling Conformant Probabilistic Planning Problems into Classical Planning.” *Proceedings of ICAPS*, 197–205.

</div>

<div id="ref-DBLP:conf/aaai/VallatiMSCM16" class="csl-entry">

Vallati, Mauro, Daniele Magazzeni, Bart De Schutter, Lukás Chrpa, and Thomas Leo McCluskey. 2016. “Efficient Macroscopic Urban Traffic Models for Reducing Congestion: A PDDL+ Planning Approach.” *Proceedings of AAAI*, 3188–94.

</div>

</div>

[^1]: We use positive and negative literals to short-cut $`f = \{\top\}`$ and $`f = \{\bot\}`$
