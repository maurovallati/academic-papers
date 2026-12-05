---
title: "An Extensive Empirical Analysis of Macro-actions for Numeric Planning"
authors: ["Diaeddin Alarnaouti", "Francesco Percassi", "Mauro Vallati"]
venue: "AIxIA 2024 - Advances in Artificial Intelligence - XXIIIrd International Conference of the Italian Association for Artificial Intelligence, AIxIA 2024, Bolzano, Italy, November 25-28, 2024, Proceedings"
year: 2024
type: "conference"
doi: "10.1007/978-3-031-80607-0\\_3"
url: "https://doi.org/10.1007/978-3-031-80607-0\\_3"
volume: "15450"
pages: "23-36"
publisher: "Springer"
keywords: ["Automated Planning Macro Actions Numeric Planning"]
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:conf/aiia/AlarnaoutiPV24"
abstract: "Automated Planning is a pivotal field of artificial intelligence, focusing on intelligent agents' ability to generate action sequences leading from an initial state to a desired goal condition. A well-known technique to improve planning performance is based on macro-actions, which can reduce search depth by merging multiple primitive actions together, generating \"shortcuts\" in the search space. Macros have been studied extensively in classical planning, but rarely in more expressive formalisms. In this study, we investigate macro-actions in numeric planning, formalising the macro generation process and exploring a semi-automated methodology for selecting candidate primitive actions to be combined into macro-actions. Our extensive experimental analysis demonstrates the potential benefits of macros for numeric planning engines, providing useful insights into their effectiveness for efficient plan generation. Automated Planning Macro Actions Numeric Planning."
---

> **Author accepted manuscript.** Diaeddin Alarnaouti, Francesco Percassi, Mauro Vallati. An Extensive Empirical Analysis of Macro-actions for Numeric Planning. AIxIA 2024 - Advances in Artificial Intelligence - XXIIIrd International Conference of the Italian Association for Artificial Intelligence, AIxIA 2024, Bolzano, Italy, November 25-28, 2024, Proceedings, 2024.
> Published version: https://doi.org/10.1007/978-3-031-80607-0\_3

# An Extensive Empirical Analysis of Macro-actions for Numeric Planning

Diaeddin Alarnaouti, Francesco Percassi, Mauro Vallati

## Abstract

Automated Planning is a pivotal field of artificial intelligence, focusing on intelligent agents' ability to generate action sequences leading from an initial state to a desired goal condition. A well-known technique to improve planning performance is based on macro-actions, which can reduce search depth by merging multiple primitive actions together, generating "shortcuts" in the search space. Macros have been studied extensively in classical planning, but rarely in more expressive formalisms. In this study, we investigate macro-actions in numeric planning, formalising the macro generation process and exploring a semi-automated methodology for selecting candidate primitive actions to be combined into macro-actions. Our extensive experimental analysis demonstrates the potential benefits of macros for numeric planning engines, providing useful insights into their effectiveness for efficient plan generation. Automated Planning Macro Actions Numeric Planning.

# Introduction

Automated Planning is a prominent field of artificial intelligence, that focuses on the capability of intelligent agents to generate sequences of actions whose application, starting from a given initial state, would lead to a state where a given goal condition is satisfied (Ghallab et al. 2004).

In domain-independent planning, the separation between planning knowledge and reasoning supports the use of reformulation approaches (McCluskey et al. 2017). These techniques involve automatically re-formulating, re-representing, or adjusting the planning knowledge (Long et al. 2002; Riddle et al. 2013; Riddle et al. 2011; Vallati et al. 2021) to enhance the efficiency of planning engines or to allow the use of different classes of solving approaches. In literature, there is a substantial body of work on reformulation techniques, primarily focused on the classical planning paradigm (Alarnaouti et al. 2023). Among other reformulation techniques, macro-actions are a well-studied approach, that aims to reduce the search depth by merging actions together, to provide shortcuts in the search space (Asai and Fukunaga 2015; Botea et al. 2005; Chrpa 2010; McCluskey 1987). Scala (Scala 2014) proposed the most relevant work on macro actions in numeric planning. Still, the work focuses on macros for repairing plans, rather than macros that can boost the plan generation process. Given the positive performance impact that macro techniques allow to achieve in classical planning, a promising avenue for research is the use of macros in more expressive planning formalisms.

Given the recent renewed interest in numeric planning, both from a practical and theoretical point of view (Bonassi et al. 2024; Cardellini et al. 2024; Chen and Thiébaux 2024; Gigante and Scala 2023; Helal and Lakemeyer 2024; Kouaiti et al. 2024; Percassi et al. 2023; Shleyfman et al. 2023; Taitler et al. 2023), in this study, we investigate macro-actions in the context of numeric planning. We formalise the process of macro generation in numeric planning, and we introduce a semi-automated methodology for selecting candidate primitive actions to be combined into macro-actions. We introduce a categorisation of macros for numeric planning by taking into account syntactical aspects, which can help shed some light on performance and the expected impact of macros. Finally, we run an extensive empirical evaluation of macros in numeric planning to assess their impact on plan generation performance.

# Background

Traditionally, numeric planning tasks are described by means of <span class="smallcaps">Pddl2.1</span> (Fox and Long 2003). A *numeric planning task* is a pair $`\Pi = \langle \ensuremath{\mathcal{D}}, \ensuremath{\mathcal{P}}\rangle`$ where $`\mathcal{D}`$ is a *planning domain model* and $`\mathcal{P}`$ is a *planning problem*. $`\mathcal{D}`$ is a tuple $`\langle F, X, A \rangle`$ where $`F`$ and $`X`$ are sets of *Boolean* and *numeric functions* returning values in $`\mathbb{B} = \ensuremath{\{\bot, \top\}}`$ and $`\mathbb{Q}`$, respectively, and $`A`$ is a set of lifted actions. Elements from $`F \cup X`$ are referred to as lifted functions. $`\mathcal{P}`$ is a tuple $`\langle O, I, G \rangle`$ where $`O`$ is a set of *objects*, $`I`$ is the initial state, and $`G`$ is the goal description. A function $`p \in F \cup X`$ has arity $`k`$, and every occurrence of $`p`$ in $`\Pi`$ features $`k`$ arguments $`\ensuremath{\{v_1, \ldots, v_k\}}`$, written as $`p(v_1, \ldots, v_k)`$. Numeric functions can be combined to obtain mathematical expressions defined as $`\varphi:=\varphi + \varphi \;\mid\; \varphi * \varphi \;\mid\; x \;\mid\;q`$, where $`x \in X`$ and $`q \in \mathbb{Q}`$.

Let $`F^O`$ ($`X^O`$) be the sets of all *Boolean* (*numeric*) *variables* formed from the functions $`F`$ ($`X`$) by substituting objects $`O`$ in the functions’ arguments. Elements from $`F^O \cup X^0`$ are referred to as grounded variables. A *state* $`s`$ is a complete assignment over the variables $`F^O \cup X^O`$, mapping elements from $`F^O`$ to $`\mathbb{B}`$ and from $`X^O`$ to $`\mathbb{Q}`$. The initial state $`I`$ is then a complete assignment. The goal $`G`$ is a partial assignment over $`F^O \cup X^O`$.

A lifted action $`a`$ is a tuple $`\ensuremath{\langle\ensuremath{\mathrm{par}}(a), \ensuremath{\mathrm{name}}(a), \ensuremath{\mathrm{pre}}(a), \ensuremath{\mathrm{eff}}(a)\rangle}`$, where $`\ensuremath{\mathrm{par}}(a)`$ is the set of arguments of $`a`$, $`\ensuremath{\mathrm{name}}(a)`$ is the unique identifier of the action, $`\ensuremath{\mathrm{pre}}(a)`$ (preconditions of $`a`$) is a set of conditions, $`\ensuremath{\mathrm{eff}}(a)`$ (effects of $`a`$) is a set of effects. $`\ensuremath{\mathrm{pre}}(a)`$ is partitioned in numeric and Boolean conditions, i.e., $`\ensuremath{\mathrm{pre}}(a) = \ensuremath{\mathrm{pre}_{\sf num}}(a) \cup \ensuremath{\mathrm{pre}_{\sf prop}}(a)`$. A numeric condition in $`\ensuremath{\mathrm{pre}_{\sf num}}(a)`$ has the form $`\ensuremath{\langle\varphi \bowtie 0\rangle}`$, where $`\varphi`$ is a mathematical expression defined over $`X`$ and $`\mathbb{Q}`$ and $`\bowtie \in \ensuremath{\{<, \leq, =, \geq, >\}}`$. A Boolean condition in $`\ensuremath{\mathrm{pre}_{\sf prop}}(a)`$ has the form $`p`$ or $`\lnot p`$ where $`p \in F`$. Similarly, the effects are partitioned into numeric and Boolean effects, i.e., $`\ensuremath{\mathrm{eff}}(a) = \ensuremath{\mathrm{eff}_{\sf num}}(a) \cup \ensuremath{\mathrm{eff}_{\sf prop}}(a)`$. A numeric effect in $`\ensuremath{\mathrm{eff}_{\sf num}}(a)`$ has the form $`\ensuremath{\langle x:=\varphi\rangle}`$ where $`x \in X`$ and $`\varphi`$ is a mathematical expression defined over $`X`$ and $`\mathbb{Q}`$. A Boolean condition in $`\ensuremath{\mathrm{pre}_{\sf prop}}(a)`$ has the form $`p`$ or $`\lnot p`$ where $`p \in F`$. To differentiate positive and negative effects, i.e., we use $`\ensuremath{\mathrm{eff}_{\sf prop}}^+(a)`$ and $`\ensuremath{\mathrm{eff}_{\sf prop}}^-(a)`$, respectively.

Let $`A^O`$ be the set of all grounded actions formed from the lifted actions $`A`$ by substituting objects $`O`$ for the parameter symbols in their preconditions and effects. This process produces *grounded actions* $`\ensuremath{\langle\ensuremath{\mathrm{pre}}(a), \ensuremath{\mathrm{eff}}(a)\rangle}`$ without arguments, where $`\ensuremath{\mathrm{pre}}(a)`$ and $`\ensuremath{\mathrm{eff}}(a)`$ are defined over variables $`F^O \cup X^O`$. Note that all definitions of conditions, effects, and mathematical expressions can be syntactically redefined for grounded variables.

Let $`s`$ be a state, $`v`$ a variable in $`F^O \cup X^O`$ and $`\varphi`$ a mathematical expression defined over $`X^O`$ and $`\mathbb{Q}`$, we denote with $`s[v]`$ the value assumed by $`v`$ in $`s`$, and with $`s[\varphi]`$ the evaluation of $`\varphi`$ in $`s`$. A numeric condition $`c = \ensuremath{\langle\varphi \bowtie 0\rangle}`$ is satisfied by a state $`s`$, denoted $`s \models c`$, if and only if $`s[\varphi] \bowtie 0`$ holds. Similarly, the Boolean condition $`v`$ ($`\lnot v`$) is satisfied if and only if $`s[v] = \top`$ ($`s[v] = \bot`$). A state $`s`$ satisfies a set of conditions $`C`$, denoted $`s \models C`$ if and only if $`\bigwedge_{c \in C} s \models c`$. Applying a grounded action $`a`$ in a state $`s`$ yields a new state $`s' = \gamma(s, a)`$ where:
``` math
\begin{align}
s[v] = &
\begin{cases}
    %b   & \text{if }  \tup{v:=b} \in \eff(a), v \in F^O, b \in \booleandomain \\
    %b   & \text{if }  \tup{v:=b} \in \eff(a), v \in F^O, b \in \booleandomain \\
    \top   & \text{if }  v \in \ensuremath{\mathrm{eff}}(a), v \in F^O \\
    \bot   & \text{if }  \lnot v \in \ensuremath{\mathrm{eff}}(a), v \in F^O\\
    s[\varphi] & \text{if }  \ensuremath{\langle v:=\varphi\rangle} \in \ensuremath{\mathrm{eff}}(a), v \in X^O\\
    %s[v] + s[\xi] & \text{if } \tup{\incr,v,\xi} \in \eff(a), v \in X\\
    s[v] & \text{otherwise (frame axiom)}
\end{cases}
\notag
\end{align}
```

An action is applicable in a state $`s`$ if $`s \models \ensuremath{\mathrm{pre}}(a)`$, there are no conflicting effects, i.e., more than one effect affecting the same variable differently and the result of each numeric effect $`s[\varphi]`$ is well-defined. A plan $`\pi`$ for $`\Pi`$ is a sequence of grounded actions, i.e., $`\ensuremath{\langle a_1,\ldots,a_n\rangle}`$. A plan $`\pi`$ is valid for $`\Pi`$ if each action is iteratively applicable starting from $`I`$ and the resulting state achieves $`G`$.

## Example

To illustrate the concepts presented in the background, we will refer to a well-known domain, namely $`\textsc{Settlers}`$(Long and Fox 2003). We will focus on two actions that will be used to demonstrate the generation of macro-actions.

Let $`O = \{ p_1, p_2 \}`$ be a set of objects representing two places. We consider a single Boolean function, parameterised by $`p`$, that indicates whether a coal stack is present at place $`p`$, i.e., $`F = \{ has\text{-}coal\text{-}stack(p) \}`$. Additionally, we use numeric functions to track the available timber or coal at each location, as well as the overall pollution emitted or labour consumed, i.e., $`X = \ensuremath{\{timb(p), coal(p), poll, lab\}}`$.

We consider two lifted actions $`a_1`$ and $`a_2`$ to build a coal stack or to burn the coal, respectively. Both actions are parametrised in $`p`$, i.e., $`par(a_1) = par(a_2) = \ensuremath{\{p\}}`$ and $`name(a_1) = build\text{-}coal\text{-}stack(p)`$ and $`name(a_2) = burn\text{-}coal(p)`$. The preconditions and effects of these actions are defined as:
``` math
\begin{flalign*}
\ensuremath{\mathrm{pre}}(a_1) &= \ensuremath{\{\ensuremath{\langle timb(p) \geq 1\rangle}\}} \\
\ensuremath{\mathrm{eff}}(a_1) &= \ensuremath{\{
    has\text{-}coal\text{-}stack(p),
    \ensuremath{\langle lab:= lab+ 2\rangle},
    \ensuremath{\langle timb(p) := timb(p) - 1\rangle}
    \}}\\
\ensuremath{\mathrm{pre}}(a_2) & = \ensuremath{\{
    has\text{-}coal\text{-}stack(p), \ensuremath{\langle timb(p) \geq 1\rangle}\}}\\
\ensuremath{\mathrm{eff}}(a_2) & = \ensuremath{\{\ensuremath{\langle timb(p):=timb(p) - 1\rangle}, \ensuremath{\langle coal(p):=coal(p) + 1\rangle}, \ensuremath{\langle poll:=poll+ 1\rangle}\}},
\end{flalign*}
```

The grounded variables instantiated through the objects $`O = \ensuremath{\{p1, p2\}}`$ are $`F^O = \ensuremath{\{has\text{-}coal\text{-}stack(p1), has\text{-}coal\text{-}stack(p2)\}}`$ and $`X^O = \{timb(p1), timb(p2),`$ $`coal(p1), coal(p2), poll, lab\}`$. To illustrate the grounding process for the lifted actions, we consider action $`a_1`$ grounded using place $`p_1`$. The resulting grounded action is $`a_1^{p1}`$, where $`\ensuremath{\mathrm{pre}}(a_1^{p1}) = \ensuremath{\{\ensuremath{\langle timb(p1) \geq 1\rangle}\}}`$ and $`\ensuremath{\mathrm{eff}}(a_1^{p1}) = \ensuremath{\{
has\text{-}coal\text{-}stack(p1),$ 
$\ensuremath{\langle lab:=lab+ 1\rangle},
\ensuremath{\langle timb(p1):=timb(p1) -1\rangle}
\}}`$.

# Generating Macro-Actions

This section describes how a pair of candidate actions can be combined to obtain an equivalent macro-action. We refer to the input actions as *c*andidates because two actions may not be combinable, for instance, if the first action consumes a resource violating a precondition of the second one.

The generation of macro-actions in the numeric context must consider the Boolean and numeric components. For the Boolean component, a standard methodology from classical planning is used. The numeric component, on the other hand, is handled by adopting a technique from the work of Scala (Scala 2014).

Algorithm <a href="#alg:macro" data-reference-type="ref" data-reference="alg:macro">[alg:macro]</a> outlines the overall methodology. This algorithm takes two candidate actions, namely $`a_i`$ and $`a_j`$, along with an identifier $`id`$ that ensures the generation of uniquely named macro-actions. The resulting macro-action, denoted as $`a_{i,j}`$ is obtained by separately combining the propositional and numeric preconditions, as well as effects.

The parameters of $`\ensuremath{a_{i,j}}`$ are obtained by merging the parameters of the candidate actions, while the name is obtained by simply chaining the names of $`a_i`$ and $`a_j`$ and the unique identifier $`id`$. The propositional precondition of $`\ensuremath{a_{i,j}}`$ is obtained by merging the preconditions of $`a_i`$ and $`a_j`$, from which the additive effects of $`a_i`$ are removed. Specifically, these are removed because they may not hold before applying $`a_i`$.

The merging of numeric preconditions is accomplished using the procedure $`\textsc{MergeNumPrecs}(\cdot)`$, the pseudocode of which is outlined in Algorithm <a href="#alg:mergeNumPrec" data-reference-type="ref" data-reference="alg:mergeNumPrec">[alg:mergeNumPrec]</a>. Specifically, the numeric preconditions of $`\ensuremath{a_{i,j}}`$ are constructed by directly including all the preconditions of $`a_i`$ in their original form. In contrast, the preconditions of $`a_j`$ must be manipulated to account for the effects of $`a_i`$. Specifically, the algorithm iterates over all the numeric conditions $`\ensuremath{\langle\varphi \bowtie 0\rangle} \in \ensuremath{\mathrm{pre}}(a_j)`$, and adds the regressed condition $`\ensuremath{\langle\mathcal{S}(\varphi, \ensuremath{\mathrm{eff}}(a_i)) \bowtie 0\rangle}`$ to $`\ensuremath{\mathrm{pre}}(\ensuremath{a_{i,j}})`$. Here, $`\mathcal{S}`$ is a function that substitutes each numeric function $`x`$ appearing in $`\varphi`$ with the right-hand side expression of the numeric effect involving $`x`$ in $`\ensuremath{\mathrm{eff}}(a_j)`$. If there is no interaction between $`\ensuremath{\mathrm{eff}}(a_i)`$ and $`\varphi`$ the substitution function returns $`\varphi`$ untouched.

Similarly, for the effects, it is necessary to assemble the Boolean and numeric effects of the two actions. For the former, the positive (negative) effects of $`a_{i,j}`$ are obtained by merging the positive (negative) effects of the two actions, from which the negative (positive) effects of $`a_j`$ are subtracted. The numeric effects of $`a_{i,j}`$ are obtained using the procedure $`\textsc{MergeNumEffs}(\cdot)`$, the pseudocode of which is provided in Algorithm <a href="#alg:mergeNumEff" data-reference-type="ref" data-reference="alg:mergeNumEff">[alg:mergeNumEff]</a>. Intuitively, the effects of $`a_{i,j}`$ are obtained (i) by adding all the effects of $`a_j`$ and projecting forward the effects of $`a_i`$. (ii) All effects of $`a_i`$ that do not interfere with the effects of $`a_j`$, and therefore have not been projected forward through $`a_j`$, must be added to the effects of $`a_{i,j}`$.

Point (i) is handled by the first *for* loop. Each effect $`\ensuremath{\langle x := \varphi\rangle} \in \ensuremath{\mathrm{eff}_{\sf num}}(a_j)`$ is added to the effects of $`a_{i,j}`$ by projecting the effects of $`a_i`$ using the substitution function $`\mathcal{S}`$. If $`a_i`$ does not interfere, the function returns $`\varphi`$ unchanged. The following example illustrates the case in which there is an interaction between the $`a_i`$ and $`a_j`$ effects.

<div class="algorithm">

**Input:** A pair of actions $`a_i, a_j`$ and a unique identifier $`id`$.\
**Output:** A macro-action $`a_{i,j}`$.

<div class="algorithmic">

$`\ensuremath{\mathrm{par}}(\ensuremath{a_{i,j}}) \leftarrow \ensuremath{\mathrm{par}}(a_i) \cup \ensuremath{\mathrm{par}}(a_j)`$ $`\ensuremath{\mathrm{name}}(\ensuremath{a_{i,j}}) \leftarrow \ensuremath{\mathrm{name}}(a_i) + ``+" + \ensuremath{\mathrm{name}}(a_j) + ``\_" + id`$ $`\ensuremath{\mathrm{pre}_{\sf prop}}(\ensuremath{a_{i,j}}) \leftarrow (\ensuremath{\mathrm{pre}_{\sf prop}}(a_{i}) \cup \ensuremath{\mathrm{pre}_{\sf prop}}(a_{j})) \setminus 
    %\set{\tup{f = \top}\mid f \in 
    \ensuremath{\mathrm{eff}_{\sf prop}}^+(a_{i})
    %}`$ <span id="line:removeADD" data-label="line:removeADD"></span> $`\ensuremath{\mathrm{pre}_{\sf num}}(a_{i,j}) \leftarrow \textsc{MergeNumPrecs}(\ensuremath{\mathrm{pre}_{\sf num}}(a_i), \ensuremath{\mathrm{pre}_{\sf num}}(a_j))`$ $`\ensuremath{\mathrm{pre}}(\ensuremath{a_{i,j}}) \leftarrow \ensuremath{\mathrm{pre}_{\sf num}}(\ensuremath{a_{i,j}}) \cup \ensuremath{\mathrm{pre}_{\sf prop}}(\ensuremath{a_{i,j}})`$ $`\ensuremath{\mathrm{eff}_{\sf prop}}^-(\ensuremath{a_{i,j}}) \leftarrow (\ensuremath{\mathrm{eff}_{\sf prop}}^-(a_i) \cup \ensuremath{\mathrm{eff}_{\sf prop}}^-(a_j)) \setminus (\ensuremath{\mathrm{eff}_{\sf prop}}^+(a_j))`$ $`\ensuremath{\mathrm{eff}_{\sf prop}}^+(\ensuremath{a_{i,j}}) \leftarrow (\ensuremath{\mathrm{eff}_{\sf prop}}^+(a_i) \cup \ensuremath{\mathrm{eff}_{\sf prop}}^+(a_j)) \setminus (\ensuremath{\mathrm{eff}_{\sf prop}}^-(a_j))`$ <span id="line:addplus" data-label="line:addplus"></span> $`\ensuremath{\mathrm{eff}_{\sf prop}}(\ensuremath{a_{i,j}}) \leftarrow 
    \ensuremath{\mathrm{pre}_{\sf prop}}^+(\ensuremath{a_{i,j}}) \cup \ensuremath{\mathrm{pre}_{\sf prop}}^-(\ensuremath{a_{i,j}})`$ $`\ensuremath{\mathrm{eff}_{\sf num}}(\ensuremath{a_{i,j}}) \leftarrow \textsc{MergNumEffs}(\ensuremath{\mathrm{eff}_{\sf num}}(a_i), \ensuremath{\mathrm{eff}_{\sf num}}(a_j))`$ $`\ensuremath{\mathrm{eff}}(\ensuremath{a_{i,j}}) \leftarrow \ensuremath{\mathrm{eff}_{\sf num}}(\ensuremath{a_{i,j}}) \cup \ensuremath{\mathrm{eff}_{\sf prop}}(\ensuremath{a_{i,j}})`$ $`\ensuremath{a_{i,j}}\leftarrow \ensuremath{\langle\ensuremath{\mathrm{par}}(\ensuremath{a_{i,j}}), \ensuremath{\mathrm{name}}(\ensuremath{a_{i,j}}), \ensuremath{\mathrm{pre}}(\ensuremath{a_{i,j}}), \ensuremath{\mathrm{eff}}(\ensuremath{a_{i,j}})\rangle}`$ $`a_{i,j}`$

</div>

<span id="alg:macro" data-label="alg:macro"></span>

</div>

<div class="algorithm">

**Input:** A pair of numeric preconditions $`\ensuremath{\mathrm{pre}_{\sf num}}(a_i)`$ and $`\ensuremath{\mathrm{pre}_{\sf num}}(a_j)`$.\
**Output:** A numeric precondition $`\ensuremath{\mathrm{pre}_{\sf num}}(\ensuremath{a_{i,j}})`$.

<div class="algorithmic">

$`\ensuremath{\mathrm{pre}_{\sf num}}(\ensuremath{a_{i,j}}) = \ensuremath{\mathrm{pre}_{\sf num}}(a_i)`$ $`\ensuremath{\mathrm{pre}_{\sf num}}(\ensuremath{a_{i,j}}) = \ensuremath{\mathrm{pre}_{\sf num}}(\ensuremath{a_{i,j}}) \cup \ensuremath{\{ 
        \ensuremath{\langle
            \mathcal{S}(\varphi, \ensuremath{\mathrm{eff}}(a_i)) \bowtie 0
        \rangle} \label{line:sub1}
    \}}`$

</div>

<span id="alg:mergeNumPrec" data-label="alg:mergeNumPrec"></span>

</div>

<div class="algorithm">

**Input:** $`a_i`$ and $`a_j`$ actions.\
**Output:** A macro-action $`a_{i,j}`$

<div class="algorithmic">

$`\ensuremath{\mathrm{eff}_{\sf num}}(\ensuremath{a_{i,j}}) \leftarrow \emptyset`$ $`\ensuremath{\mathrm{eff}_{\sf num}}(\ensuremath{a_{i,j}}) \leftarrow \ensuremath{\mathrm{eff}_{\sf num}}(\ensuremath{a_{i,j}}) \cup \ensuremath{\{
            \ensuremath{\langle x:=\mathcal{S}(\varphi, \ensuremath{\mathrm{eff}_{\sf num}}(a_i))\rangle}\}}`$ $`\ensuremath{\mathrm{eff}_{\sf num}}(\ensuremath{a_{i,j}}) \leftarrow \ensuremath{\mathrm{eff}_{\sf num}}(\ensuremath{a_{i,j}}) \cup \ensuremath{\{ \ensuremath{\langle x:=\varphi\rangle} \}}`$

</div>

<span id="alg:mergeNumEff" data-label="alg:mergeNumEff"></span>

</div>

# Selecting Candidates

This section outlines the methodology for selecting candidates to be considered for macro-actions in numeric planning, based on the algorithm described in the previous section.

Generating macro-actions efficiently is well-known to be extremely challenging, due to the potentially large number of possible combinations of actions to be considered. With $`|A| = n`$, there are a quadratic number of possible candidates. For this reason, in this work, we initially explored possible macros for each domain by partially adopting an approach used in classical planning (Chrpa and Barták 2008; Chrpa 2010). This approach generates macro-actions by analysing several plans and extracting pairs or groups of actions that are promising candidates for combination. Specifically, to select actions for creating effective macro-actions, we applied the following conditions:

- Actions were identified to often occur sequentially in generated plans across various problem instances, using different planning engines. This suggests that these actions are likely needed to be used in sequence to achieve common goals in the considered domain.

- There should be no conflicts between the preconditions and effects of candidate actions. In particular, effects of the first action should not delete preconditions of the following.

After selecting the candidate actions for each domain, the input for the Algorithm <a href="#alg:macro" data-reference-type="ref" data-reference="alg:macro">[alg:macro]</a> is ready.

The increased expressiveness of $`\textsc{Pddl2.1}`$ when compared to classical planning allows for a classification of generated macros based on syntactic criteria. We did this to investigate whether different kinds of macro-actions might have varying experimental impacts. Specifically, we consider the following types:

- *same numeric fluent* (shortened as <span class="smallcaps">snf</span>): this category includes all macro-actions obtained by combining two primitive actions that share at least one numeric fluent in their preconditions or effects.

- *different numeric fluent* (shortened as <span class="smallcaps">dnf</span>): this category includes all macro-actions in which the two primitives involve at least one numeric variable, and these variables do not overlap.

- *propositional* (shortened as <span class="smallcaps">prop</span>): this category includes all macro-actions in which at least one of the two primitives has no numeric component.

It is worth to remind that the most intuitive class to consider is <span class="smallcaps">snf</span>, as it represents macro-actions formed by combining actions that share at least one numeric variable and are therefore believed to be useful in a numeric setting.

For our investigation, we consider well-known numeric domains: $`\textsc{Depots}`$, $`\textsc{Rovers}`$, $`\textsc{Settlers}`$, $`\textsc{TPP}`$, and $`\textsc{ZenoTravel}`$. These domains are taken from different editions of the International Planning Competition (<span class="smallcaps">ipc</span>). Specifically, $`\textsc{Depots}`$ is from the second <span class="smallcaps">ipc</span> (Bacchus 2001); $`\textsc{Rovers}`$, $`\textsc{Settlers}`$, and $`\textsc{ZenoTravel}`$ are from the third <span class="smallcaps">ipc</span> (Long and Fox 2003); and $`\textsc{TPP}`$ is from the fifth <span class="smallcaps">ipc</span> (Gerevini et al. 2009). In the following, we provide a brief description of each domain, followed by a description of the macro-actions that were derived from the original formulation, classifying them by type.

#### $`\textsc{Depots}`$

The domain focuses on actions involving loading and unloading trucks using hoists fixed at specific locations. The loads are crates, which can be stacked and unstacked onto pallets available at these locations. Trucks hold crates flexibly, allowing crates to be rearranged as needed. The trucks can be moved between locations, to deliver packages to specific depots. The numeric version includes weight attributes for crates and weight capacities for trucks, with fuel consumption needing to be minimised during travel and crate handling.

The actions in many plans often follow a similar pattern, with `lift` and `load` complementing each other, as well as `unload` and `drop`. Driving the truck to the required locations can occur before or after these actions. The macro-action `lift+load` is classified as <span class="smallcaps">dnf</span> because the first action involves the `fuel-cost` variable, while the second action involves the `current_load` variable. The macro-action `unload+drop` is classified as <span class="smallcaps">prop</span> because `drop` is a pure propositional action. Additionally, we consider a macro-action obtained by sequencing three actions, i.e., `lift`, `load`, and `drive`. This macro-action is classified as <span class="smallcaps">snf</span> as `lift` and `drive` share the `fuel-cost` variable.

#### $`\textsc{Rovers}`$

Inspired by planetary rover problems, this domain involves navigating a planet’s surface, collecting samples, and communicating findings to a lander. Some rovers can only traverse specific terrains, and data transmission requires direct visibility between waypoints and the lander. The numeric component of the domain introduces energy consumption for rover activities and allows recharging only in sunlight, emphasising efficient energy management.

According to our methodology, firstly, we combined the actions `calibrate` and `take_image`. We observed that whenever `calibrate` is used in any generated plan, the action `take_image` always follows for the same objects because the camera must be calibrated before use. This macro-action is classified as <span class="smallcaps">snf</span> because the `calibrate` action involves `energy` both in its preconditions and effects, and the same applies to the `take_image` action.

Secondly, we combined the actions `sample_soil` and `sample_rock` with `drop`. In both instances, the `sample` action should be followed by the `drop` action to ensure that the rover’s storage is empty and available for other operations. These macros are classified as <span class="smallcaps">prop</span> since `drop` is a propositional action.

#### $`\textsc{Settlers}`$

Due to the numerous actions available in this domain, it is particularly well-suited for exploring macro-actions. The analysis of the plans generated for settlers resulted in 16 macro-actions, covering the <span class="smallcaps">snf</span> and <span class="smallcaps">dnf</span> classes, each with the same number of actions (see Table <a href="#tab:macros" data-reference-type="ref" data-reference="tab:macros">6</a> for details).

#### $`\textsc{TPP}`$

The Traveling Purchaser Problem ($`\textsc{TPP}`$) is an extension of the Traveling Salesman Problem. It involves selecting markets to buy a set of products, minimising both travel and purchase costs. Each market offers products at different prices and limited quantities. The numeric version features three operators, two of them, `buy-all` and `buy-allneeded`, handle purchasing actions. The `buy-all` operator buys all available goods of a specific type at a market, while the `buy-allneeded` operator buys only the remaining amount needed to meet the purchase goals. In this model, all markets are interconnected and linked to depots. There is one depot and one truck available for transportation.

In most generated plans, the action `drive` consistently precedes the actions `buy-all` and `buy-allneeded`. The two resulting macro-actions are thus classified as <span class="smallcaps">snf</span> since they involve distinct numeric variables. Specifically, both actions involve the `total-cost` variable, but even other variables.

#### $`\textsc{ZenoTravel}`$

This domain revolves around transportation, utilising planes to carry passengers through two modes: fast movement, called `zoom`, and slow movement, called `fly`. In the numeric formulation, aircraft fuel consumption varies based on the mode of travel. Each plane is characterised by its unique fuel consumption rate and passenger capacity.

Analysing a multitude of plans, we have observed that the `board` action is typically followed by either `fly` or `zoom`. This makes sense since passengers are boarded to be transported. Similarly, the `fly` and `zoom` actions are always followed by `debark`. All of these macro-actions involve different numeric variables and are therefore classified as <span class="smallcaps">dnf</span>.

<table id="tab:macros">
<caption>Summary of all the macro-actions generated in the domains.</caption>
<thead>
<tr>
<th style="text-align: left;"><p>Domain</p></th>
<th colspan="3" style="text-align: center;"><p>Macro Class</p></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><p><span>2-4</span></p></td>
<td style="text-align: center;"><p><span class="smallcaps">snf</span></p></td>
<td style="text-align: center;"><p><span class="smallcaps">dnf</span></p></td>
<td style="text-align: center;"><p><span class="smallcaps">prop</span></p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span class="math inline">$\textsc{Depots}$</span></p></td>
<td style="text-align: center;"><p><code>lift+load+drive</code></p></td>
<td style="text-align: center;"><p><code>lift+load</code></p></td>
<td style="text-align: center;"><p><code>unload+drop</code></p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span class="math inline">$\textsc{Rovers}$</span></p></td>
<td style="text-align: center;"><p><code>calibrate+take_image</code></p></td>
<td style="text-align: center;"><p><em>na</em></p></td>
<td style="text-align: center;"><table id="tab:macros">
<caption>Summary of all the macro-actions generated in the domains.</caption>
<tbody>
<tr>
<td style="text-align: center;"><code>sample_soil+drop</code>,</td>
</tr>
<tr>
<td style="text-align: center;"><code>sample_rock+drop</code></td>
</tr>
</tbody>
</table></td>
</tr>
<tr>
<td style="text-align: left;"><p><span class="math inline">$\textsc{Settlers}$</span></p></td>
<td style="text-align: center;"><table id="tab:macros">
<caption>Summary of all the macro-actions generated in the domains.</caption>
<tbody>
<tr>
<td style="text-align: center;"><code>load+move-cart</code>,</td>
</tr>
<tr>
<td style="text-align: center;"><code>move+cart-load</code>,</td>
</tr>
<tr>
<td style="text-align: center;"><code>move+cart-unload</code>,</td>
</tr>
<tr>
<td style="text-align: center;"><code>b-cabin+fell-timber</code>,</td>
</tr>
<tr>
<td style="text-align: center;"><code>b-quarry+break-stone</code>,</td>
</tr>
<tr>
<td style="text-align: center;"><code>b-coalstack+burn-coal</code>,</td>
</tr>
<tr>
<td style="text-align: center;"><code>b-sawmill+saw-wood</code>,</td>
</tr>
<tr>
<td style="text-align: center;"><code>b-docks+b-wharf</code></td>
</tr>
</tbody>
</table></td>
<td style="text-align: center;"><table id="tab:macros">
<caption>Summary of all the macro-actions generated in the domains.</caption>
<tbody>
<tr>
<td style="text-align: center;"><code>load+move-train</code>,</td>
</tr>
<tr>
<td style="text-align: center;"><code>load+move-ship</code>,</td>
</tr>
<tr>
<td style="text-align: center;"><code>move+train-load</code>,</td>
</tr>
<tr>
<td style="text-align: center;"><code>move+ship-load</code>,</td>
</tr>
<tr>
<td style="text-align: center;"><code>move+ship-unload</code>,</td>
</tr>
<tr>
<td style="text-align: center;"><code>b-mine+mine-ore</code>,</td>
</tr>
<tr>
<td style="text-align: center;"><code>b-ironworks+make-iron</code>,</td>
</tr>
<tr>
<td style="text-align: center;"><code>b-docks+b-wharf</code></td>
</tr>
</tbody>
</table></td>
<td style="text-align: center;"><p><em>na</em></p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span class="math inline">$\textsc{TPP}$</span></p></td>
<td style="text-align: center;"><table id="tab:macros">
<caption>Summary of all the macro-actions generated in the domains.</caption>
<tbody>
<tr>
<td style="text-align: center;"><code>drive+buy-all</code>,</td>
</tr>
<tr>
<td style="text-align: center;"><code>drive+buy-allneeded</code></td>
</tr>
</tbody>
</table></td>
<td style="text-align: center;"><p><em>na</em></p></td>
<td style="text-align: center;"><p><em>na</em></p></td>
</tr>
<tr>
<td style="text-align: left;"><p><span class="math inline">$\textsc{ZenoTravel}$</span></p></td>
<td style="text-align: center;"><p><em>na</em></p></td>
<td style="text-align: center;"><table id="tab:macros">
<caption>Summary of all the macro-actions generated in the domains.</caption>
<tbody>
<tr>
<td style="text-align: center;"><code>board+fly</code>, <code>board+zoom</code></td>
</tr>
<tr>
<td style="text-align: center;"><code>fly+debark</code>, <code>zoom+debark</code></td>
</tr>
</tbody>
</table></td>
<td style="text-align: center;"><p><em>na</em></p></td>
</tr>
</tbody>
</table>

## Example

In this example, we analyse the generation of an <span class="smallcaps">snf</span> macro-action by referring to the $`\textsc{Settlers}`$ example using Algorithm <a href="#alg:macro" data-reference-type="ref" data-reference="alg:macro">[alg:macro]</a>. We combine the actions $`a_1`$ (`build-coal-stack`) and $`a_2`$ (`burn-coal`).

The two involved actions share the same parameter $`p`$ representing a place, then $`par(a_{1,2}) = \ensuremath{\{p\}}`$. Given a unique identifier $`id = ``1"`$, we combine the names of $`a_1`$ and $`a_2`$ obtaining $`name(a_{1,2}) = build\text{-}coal\text{-}stack\text{+}burn\text{-}coal\_1`$.

As for the Boolean preconditions, note that the only Boolean condition of $`a_2`$ is $`has\text{-}coal\text{-}stack(p) \in \ensuremath{\mathrm{pre}_{\sf prop}}(a_2)`$. However, $`has\text{-}coal\text{-}stack(p) \in \ensuremath{\mathrm{eff}_{\sf prop}}^+(a_1)`$. Then, by Line <a href="#line:removeADD" data-reference-type="ref" data-reference="line:removeADD">[line:removeADD]</a> of Algorithm <a href="#alg:macro" data-reference-type="ref" data-reference="alg:macro">[alg:macro]</a>, we obtain $`\ensuremath{\mathrm{pre}}(\ensuremath{a_{i,j}}) = (\ensuremath{\mathrm{pre}_{\sf prop}}(a_1) \cup \ensuremath{\mathrm{pre}_{\sf prop}}(a_2)) \setminus \ensuremath{\mathrm{eff}_{\sf prop}}^+(a_1) =
(\emptyset \cup \ensuremath{\{has\text{-}coal\text{-}stack(p)) \setminus \ensuremath{\{has\text{-}coal\text{-}stack(p)\}}\}} = \emptyset`$.

As for the numeric preconditions, note that there is an interaction between the effect $`e = \ensuremath{\langle timb(p):=timb(p) - 1\rangle} \in \ensuremath{\mathrm{eff}_{\sf num}}(a_1)`$ and the condition $`c = \ensuremath{\langle timb(p) \geq 1\rangle} \in \ensuremath{\mathrm{pre}_{\sf num}}(a_2)`$. Therefore the formula involved in the condition $`c`$, i.e., $`timb(p) - 1`$, must be regressed considering the effect $`e`$. By applying the substitution function as Line <a href="#line:sub1" data-reference-type="ref" data-reference="line:sub1">[line:sub1]</a> from Algorithm <a href="#alg:mergeNumPrec" data-reference-type="ref" data-reference="alg:mergeNumPrec">[alg:mergeNumPrec]</a>, i.e., $`\mathcal{S}(timb(p) - 1, \ensuremath{\{timb(p):=timb(p) - 1, \ldots\}}) = timb(p) - 2`$, we obtain the numeric condition $`\ensuremath{\langle timb(p) \geq 2\rangle}`$ to be added to $`\ensuremath{\mathrm{pre}_{\sf num}}(\ensuremath{a_{i,j}})`$. This condition reflects that $`a_2`$ requires one unit of fuel and, since $`a_1`$ consumes one unit, their sequential execution requires at least two units of fuel.

As for the Boolean effects, the only effect to be added to the effects of $`a_{i,j}`$ is $`has\text{-}coal\text{-}stack(p) \in \ensuremath{\mathrm{eff}_{\sf prop}}(a_1)`$ as it is not negated by $`a_2`$. By applying Line <a href="#line:addplus" data-reference-type="ref" data-reference="line:addplus">[line:addplus]</a> of Algorithm <a href="#alg:mergeNumPrec" data-reference-type="ref" data-reference="alg:mergeNumPrec">[alg:mergeNumPrec]</a>, we obtain $`\ensuremath{\mathrm{eff}_{\sf prop}}^+(\ensuremath{a_{i,j}}) = (\ensuremath{\mathrm{eff}_{\sf prop}}^+(a_1) \cup \ensuremath{\mathrm{eff}_{\sf prop}}^+(a_2)) \setminus \ensuremath{\mathrm{eff}_{\sf prop}}^-(a_2) = (\ensuremath{\{has\text{-}coal\text{-}stack(p)\}} \cup \emptyset) \setminus \emptyset = \ensuremath{\{has\text{-}coal\text{-}stack(p)\}}`$. Since there are no negated effects we have that $`\ensuremath{\mathrm{eff}_{\sf prop}}^-(a_{1,2}) = \emptyset`$ and then $`\ensuremath{\mathrm{eff}_{\sf prop}}(a_{1,2}) = \ensuremath{\{has\text{-}coal\text{-}stack(p)\}}`$.

As for the numeric effects, note that the only effects to be combined are those concerning the available timber. In contrast, all others can be merged without further manipulations as no interactions exist among them. Specifically, the right-hand-side effect $`\ensuremath{\langle timb(p):=timb(p) - 1\rangle} \in \ensuremath{\mathrm{eff}_{\sf num}}(a_2)`$ must undergo the substitution function to take into account the effect of $`a_1`$ affecting $`timb(p)`$. Then, by applying Line 4 of Algorithm <a href="#alg:mergeNumEff" data-reference-type="ref" data-reference="alg:mergeNumEff">[alg:mergeNumEff]</a>, i.e., $`\mathcal{S}(timb(p) - 1, \ensuremath{\mathrm{eff}_{\sf num}}(a_1)) = \mathcal{S}(timb(p) - 1, \ensuremath{\{timb(p):=timb(p) - 1\}}) = timb(p) - 2`$, we obtain a new composite effect $`\ensuremath{\langle timb(p):=timb(p) - 2\rangle}`$ to be added to the effect of $`a_{1,2}`$. This effect reflects the fact that, since both actions consume one unit of fuel, their sequential execution results in the consumption of two units of fuel. Assembling all the elements obtained, the action $`a_{1,2}`$ has the following preconditions and effects:
``` math
\begin{flalign*}
    \ensuremath{\mathrm{pre}}(a_{1,2}) = & \ensuremath{\{\ensuremath{\langle timb(p) \geq 2\rangle}\}}\\
    \ensuremath{\mathrm{eff}}(a_{1,2}) = & \ensuremath{\{has\text{-}coal\text{-}stack(p), \ensuremath{\langle lab:= lab+ 2\rangle},
    \ensuremath{\langle timb(p):=timb- 2\rangle},
    \\
    &\ensuremath{\langle coal(p):=coal(p) + 1
    \rangle},
    \ensuremath{\langle
    poll:=poll+1
    \rangle}
    \}}
\end{flalign*}
```

# Experimental Analysis

The experimental analysis aims to empirically assess the effectiveness of the macros in the context of numeric planning. We evaluated the impact of using different types of reformulations—<span class="smallcaps">snf</span>, <span class="smallcaps">dnf</span>, and <span class="smallcaps">prop</span>—compared to the original version of the models, across four well-established numeric planners. We also considered a fourth formulation, called <span class="smallcaps">all</span>, in which we combined all macros of different types. Regarding the numeric planning systems, to explore a variety of methodologies, the following planners have been considered: <span class="smallcaps">enhsp</span>(Scala 2014), <span class="smallcaps">lpg</span>(Gerevini et al. 2003, 2008), <span class="smallcaps">metric-ff</span>(Hoffmann 2003), and <span class="smallcaps">optic</span>(Benton et al. 2012). All experiments run on an Intel Core i9-10885H CPUs with 2.40GHz with a cutoff time of 900 seconds, and 8GB of RAM.

Table <a href="#tab:overview" data-reference-type="ref" data-reference="tab:overview">[tab:overview]</a> provides an overview of the results in terms of coverage, i.e., the number of problems solved, and IPC-Score calculated for the runtime, denoted as IPC-Score(T). The IPC-Score for the runtime is calculated according to the metric commonly used in the International Planning Competitions (Taitler et al. 2023). Specifically, given a planning problem $`p`$ in the test suite solved in $`t`$ seconds, the IPC-Score(T) of $`p`$ is assigned to 1 if $`t \leq 1`$, $`1 - \log(t) / \log(900)`$ otherwise.

As a first interesting result, it is easy to note that the effectiveness of macros in improving planning performance varies widely. This is influenced by several factors, including the type of macro employed, the characteristics of the domain, and the planning system. For example, in the case of $`\textsc{Depots}`$, applying reformulation techniques consistently proves beneficial for <span class="smallcaps">enhsp</span>. When all macros are utilised together in this domain, there is a notable increase in coverage, with six additional instances being solved. Conversely, in the $`\textsc{ZenoTravel}`$ domain, the impact of macros is less favourable. Here, we observe a decrease in coverage for both <span class="smallcaps">enhsp</span> and <span class="smallcaps">lpg</span>. This indicates that these macros in $`\textsc{ZenoTravel}`$ might introduce additional complexities to the problem, in the form of increased breadth, that outweigh their potential benefits. However, for other systems within this domain, the coverage is unaffected.

In all other examined benchmark domains, the influence of macros on coverage is minimal, with only minimal fluctuations observed. These oscillations are both positive and negative, indicating that the impact of macros is not uniformly beneficial or detrimental but varies depending on the specific circumstances, as observed in previous work on macros.

To clarify the mixed results, we measured the frequency with which macros provided faster solutions compared to the original formulation. Figure <a href="#fig:stacked" data-reference-type="ref" data-reference="fig:stacked">1</a> illustrates, for each planner, the proportion of instances where a specific type of macro allows a planner to solve a problem instance faster. It is clear that <span class="smallcaps">enhsp</span> benefited the most from macros, especially with <span class="smallcaps">snf</span>, <span class="smallcaps">prop</span>, and <span class="smallcaps">all</span> macros. Other planners saw more modest, but still significant, improvements, with up to 20% of instances being solved faster. Additionally, Figure <a href="#fig:barMacro" data-reference-type="ref" data-reference="fig:barMacro">2</a> shows, for each planner, the proportion of instances where any macro enabled a faster solution than the original formulation, with results broken down by domain.

Overall, the performed analysis indicates that some planners are more prone than others to exploit the potential benefits of macros in numeric planning problems. However, for all considered planners macros have been beneficial for solving at least a few instances from the benchmarks. Turning our attention to the domains, $`\textsc{ZenoTravel}`$ is not suitable for using macros, while most of the others show significant benefits.

<figure id="fig:stacked" data-latex-placement="t">
<p><img src="figures/stackedFULL-enhsp.png" style="width:49.0%" alt="image" /> <img src="figures/stackedFULL-lpg.png" style="width:49.0%" alt="image" /><br />
<img src="figures/stackedFULL-metric-ff.png" style="width:49.0%" alt="image" /> <img src="figures/stackedFULL-optic.png" style="width:49.0%" alt="image" /></p>
<figcaption> Percentage of problems solved faster by a given planner when using the original domain model (blue) or the corresponding macro set (orange). Results are cumulative across all considered benchmarks. </figcaption>
</figure>

<figure id="fig:barMacro" data-latex-placement="t!">
<p><img src="figures/enhsp.png" style="width:49.0%" alt="image" /> <img src="figures/lpg.png" style="width:49.0%" alt="image" /><br />
<img src="figures/metric-ff.png" style="width:49.0%" alt="image" /> <img src="figures/optic.png" style="width:49.0%" alt="image" /><br />
</p>
<figcaption> Percentage of problems solved faster by a given planner when using the original domain model (blue) or any corresponding macro set (orange) on each considered benchmark domain. </figcaption>
</figure>

# Conclusions

In this study, we conducted an extensive investigation into the use of macro-actions in numeric planning. We formalised the macro generation process and explored a semi-automated methodology for selecting candidate primitive actions to be combined into macro-actions. Our experimental analysis demonstrates both the potential benefits and drawbacks of using macros in numeric planning engines. The results highlight that planners can respond very differently to domain models enhanced with macro-actions, and that some domain models may not be suitable for reformulation.

Future work will focus on identifying techniques for filtering and selecting macros that are tailored to the needs of the planning system, to characterise domain models suitable for macros reformulation, and explore the possibility to generate macros by combining more primitive actions together.

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-alarnaouti2023reformulation" class="csl-entry">

Alarnaouti, Diaeddin, George Baryannis, and Mauro Vallati. 2023. “<span class="nocase">Reformulation techniques for automated planning: a systematic review</span>.” *The Knowledge Engineering Review* 38: e9.

</div>

<div id="ref-macroASAI" class="csl-entry">

Asai, Masataro, and Alex Fukunaga. 2015. “<span class="nocase">Solving Large-Scale Planning Problems by Decomposition and Macro Generation</span>.” *Proc. Of ICAPS*, 16–24.

</div>

<div id="ref-aips00" class="csl-entry">

Bacchus, Fahiem. 2001. “The AIPS ’00 Planning Competition.” *AI Mag.* 22 (3): 47–56.

</div>

<div id="ref-benton2012temporal" class="csl-entry">

Benton, J, Amanda Coles, and Andrew Coles. 2012. “<span class="nocase">Temporal Planning with Preferences and Time-Dependent Continuous Costs</span>.” *Proc. Of ICAPS* 22: 2–10.

</div>

<div id="ref-DBLP:conf/aaai/BonassiGS24" class="csl-entry">

Bonassi, Luigi, Alfonso Emilio Gerevini, and Enrico Scala. 2024. “Dealing with Numeric and Metric Time Constraints in PDDL3 via Compilation to Numeric Planning.” *AAAI*, 20036–43.

</div>

<div id="ref-macroFF" class="csl-entry">

Botea, Adi, Markus Enzenberger, Martin Müller, and Jonathan Schaeffer. 2005. “<span class="nocase">Macro-FF: Improving AI Planning with Automatically Learned Macro-Operators</span>.” *J. Artif. Intell. Res.* 24: 581–621.

</div>

<div id="ref-cardellini2024symbolic" class="csl-entry">

Cardellini, Matteo, Enrico Giunchiglia, and Marco Maratea. 2024. “Symbolic Numeric Planning with Patterns.” *Proceedings of the AAAI Conference on Artificial Intelligence* 38: 20070–77.

</div>

<div id="ref-dillonSOCS2024" class="csl-entry">

Chen, Dillon Z., and Sylvie Thiébaux. 2024. “Novelty Heuristics, Multi-Queue Search, and Portfolios for Numeric Planning.” *SOCS*, 203–7.

</div>

<div id="ref-macro2chrpa" class="csl-entry">

Chrpa, Lukás. 2010. “Generation of Macro-Operators via Investigation of Action Dependencies in Plans.” *Knowl. Eng. Rev.* 25 (3): 281–97.

</div>

<div id="ref-macro1chrpa" class="csl-entry">

Chrpa, Lukás, and Roman Barták. 2008. “<span class="nocase">Towards Getting Domain Knowledge: Plans Analysis through Investigation of Actions Dependencies</span>.” *Proc. Of FLAIRS*, 531–36.

</div>

<div id="ref-fox2003pddl2" class="csl-entry">

Fox, Maria, and Derek Long. 2003. “<span class="nocase">PDDL2.1: An Extension to PDDL for Expressing Temporal Planning Domains</span>.” *JAIR* 20: 61–124.

</div>

<div id="ref-gerevini2009deterministic" class="csl-entry">

Gerevini, Alfonso E, Patrik Haslum, Derek Long, Alessandro Saetti, and Yannis Dimopoulos. 2009. “Deterministic Planning in the Fifth International Planning Competition: PDDL3 and Experimental Evaluation of the Planners.” *Artificial Intelligence* 173 (5-6): 619–68.

</div>

<div id="ref-lpg1" class="csl-entry">

Gerevini, Alfonso, Alessandro Saetti, and Ivan Serina. 2003. “<span class="nocase">Planning Through Stochastic Local Search and Temporal Action Graphs in LPG</span>.” *J. Artif. Intell. Res.* 20: 239–90.

</div>

<div id="ref-lpg2" class="csl-entry">

Gerevini, Alfonso, Alessandro Saetti, and Ivan Serina. 2008. “<span class="nocase">An approach to efficient planning with numerical fluents and multi-criteria plan quality</span>.” *Artif. Intell.* 172 (8-9): 899–944.

</div>

<div id="ref-ghallab" class="csl-entry">

Ghallab, Malik, Dana Nau, and Paolo Traverso. 2004. *<span class="nocase">Automated Planning: theory and practice</span>*. Elsevier.

</div>

<div id="ref-DBLP:conf/ijcai/GiganteS23" class="csl-entry">

Gigante, Nicola, and Enrico Scala. 2023. “On the Compilability of Bounded Numeric Planning.” *IJCAI*, 5341–49.

</div>

<div id="ref-DBLP:conf/icaps/HelalL24" class="csl-entry">

Helal, Hayyan, and Gerhard Lakemeyer. 2024. “An Analysis of the Decidability and Complexity of Numeric Additive Planning.” *ICAPS*, 267–75.

</div>

<div id="ref-metricff" class="csl-entry">

Hoffmann, Jörg. 2003. “The Metric-FF Planning System: Translating ”Ignoring Delete Lists” to Numeric State Variables.” *J. Artif. Intell. Res.* 20: 291–341.

</div>

<div id="ref-trafficUTC2024" class="csl-entry">

Kouaiti, Anas El, Francesco Percassi, Alessandro Saetti, Thomas Leo McCluskey, and Mauro Vallati. 2024. “PDDL+ Models for Deployable yet Effective Traffic Signal Optimisation.” *ICAPS*, 168–77.

</div>

<div id="ref-ipcfoxlong" class="csl-entry">

Long, Derek, and Maria Fox. 2003. “<span class="nocase">The 3rd International Planning Competition: Results and Analysis</span>.” *J. Artif. Intell. Res.* 20: 1–59.

</div>

<div id="ref-foxlongREF" class="csl-entry">

Long, Derek, Maria Fox, and Muna Hamdi. 2002. “<span class="nocase">Reformulation in Planning</span>.” In *Proc. Of SARA*, edited by Sven Koenig and Robert C. Holte, vol. 2371.

</div>

<div id="ref-macroOLD" class="csl-entry">

McCluskey, Thomas Leo. 1987. “<span class="nocase">Combining Weak Learning Heuristics in General Problem Solvers</span>.” *Proc. Of IJCAI*, 331–33.

</div>

<div id="ref-DBLP:conf/kcap/McCluskeyVV17" class="csl-entry">

McCluskey, Thomas Leo, Tiago Stegun Vaquero, and Mauro Vallati. 2017. “Engineering Knowledge for Automated Planning: Towards a Notion of Quality.” *Proceedings of the Knowledge Capture Conference, K-CAP*, 14:1–8.

</div>

<div id="ref-percassiJAIR" class="csl-entry">

Percassi, Francesco, Enrico Scala, and Mauro Vallati. 2023. “A Practical Approach to Discretised PDDL+ Problems by Translation to Numeric Planning.” *J. Artif. Intell. Res.* 76: 115–62.

</div>

<div id="ref-riddle2013problem" class="csl-entry">

Riddle, Patricia J, M Barley, and S Franco. 2013. “<span class="nocase">Problem Reformulation as Meta-Level Search</span>.” *Proc. Of the Conference on Advances in Cognitive Systems*, 199–216.

</div>

<div id="ref-representationMatter" class="csl-entry">

Riddle, Patricia J., Robert C. Holte, and Michael W. Barley. 2011. “<span class="nocase">Does Representation Matter in the Planning Competition?</span>” *Proceedings of the Ninth Symposium on Abstraction, Reformulation, and Approximation, SARA*.

</div>

<div id="ref-scala2014plan" class="csl-entry">

Scala, Enrico. 2014. “<span class="nocase">Plan Repair for Resource Constrained Tasks via Numeric Macro Actions</span>.” *Proc. Of ICAPS* 24: 280–88.

</div>

<div id="ref-symmetryNumeric" class="csl-entry">

Shleyfman, Alexander, Ryo Kuroiwa, and J. Christopher Beck. 2023. “Symmetry Detection and Breaking in Linear Cost-Optimal Numeric Planning.” *ICAPS*, 393–401.

</div>

<div id="ref-ipc2023" class="csl-entry">

Taitler, Ayal, Ron Alford, Joan Espasa, et al. 2023. “The 2023 International Planning Competition.” *AI Mag.*, 1–17.

</div>

<div id="ref-DBLP:journals/jar/VallatiCMH21" class="csl-entry">

Vallati, Mauro, Lukás Chrpa, Thomas Leo McCluskey, and Frank Hutter. 2021. “On the Importance of Domain Model Configuration for Automated Planning Engines.” *J. Autom. Reason.* 65 (6): 727–73.

</div>

</div>
