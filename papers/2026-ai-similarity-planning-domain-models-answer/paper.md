---
title: "Similarity of planning domain models via answer set programming"
authors: ["Lukás Chrpa", "Carmine Dodaro", "Marco Maratea", "Marco Mochi", "Mauro Vallati"]
venue: "Artif. Intell."
year: 2026
type: "journal"
doi: "10.1016/J.ARTINT.2026.104620"
url: "https://doi.org/10.1016/J.ARTINT.2026.104620"
volume: "360"
pages: "104620"
keywords: ["Automated Planning", "Answer Set Programming", "Domain Model Similarity"]
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:journals/ai/ChrpaDMMV26"
abstract: "Automated planning is a prominent area of Artificial Intelligence, and an important component for intelligent autonomous agents. A critical aspect of domain-independent planning is the domain model, that encodes a formal representation of domain knowledge needed to reason about a given problem. Despite the crucial role of domain models in automated planning, there is a lack of tools supporting the knowledge engineering process by comparing different versions of the models, in particular, determining and highlighting differences the models have. In this paper, we formalise the notions of structural equivalence and strong equivalence of domain models, and, on top of these, we introduce a novel concept of similarity of domain models. To measure the similarity of two models, we introduce a directed graph representation of lifted domain models that allows the formulation of the domain model similarity problem as a variant of the graph edit distance problem. We propose an Answer Set Programming approach to optimally solve the domain model similarity problem, that identifies the minimum number of modifications the models need to become strongly equivalent, and we demonstrate the capabilities of the approach on a range of benchmark models."
---

> **Author accepted manuscript.** Lukás Chrpa, Carmine Dodaro, Marco Maratea, Marco Mochi, Mauro Vallati. Similarity of planning domain models via answer set programming. Artif. Intell., 2026.
> Published version: https://doi.org/10.1016/J.ARTINT.2026.104620

# Similarity of planning domain models via answer set programming

Lukás Chrpa, Carmine Dodaro, Marco Maratea, Marco Mochi, Mauro Vallati

## Abstract

Automated planning is a prominent area of Artificial Intelligence, and an important component for intelligent autonomous agents. A critical aspect of domain-independent planning is the domain model, that encodes a formal representation of domain knowledge needed to reason about a given problem. Despite the crucial role of domain models in automated planning, there is a lack of tools supporting the knowledge engineering process by comparing different versions of the models, in particular, determining and highlighting differences the models have. In this paper, we formalise the notions of structural equivalence and strong equivalence of domain models, and, on top of these, we introduce a novel concept of similarity of domain models. To measure the similarity of two models, we introduce a directed graph representation of lifted domain models that allows the formulation of the domain model similarity problem as a variant of the graph edit distance problem. We propose an Answer Set Programming approach to optimally solve the domain model similarity problem, that identifies the minimum number of modifications the models need to become strongly equivalent, and we demonstrate the capabilities of the approach on a range of benchmark models.

<div class="frontmatter">

**Keywords:** Automated Planning ,Answer Set Programming ,Domain Model Similarity

</div>

# Introduction

Automated planning is a research discipline that addresses the problem of generating a totally- or partially-ordered sequence of actions that transforms the environment from an initial state to a desired goal state. It has matured to such a degree that there exists a wide range of applications utilising planning, including UAV manoeuvring (Ramı́rez et al. 2018), space exploration (<span class="nocase">Ai-Chang et al.</span> 2004), and train dispatching (Cardellini et al. 2021).

A critical aspect of domain-independent planning is the domain knowledge that must be fed into a planning engine that comes under the form of a domain model, a symbolic representation of the environment and actions, that has to be engineered prior to its use (McCluskey and Porteous 1997). The importance of good quality domain models in planning, and of the corresponding knowledge engineering process, has been well-argued (McCluskey et al. 2017; Vallati and McCluskey 2021; Vallati and Chrpa 2019). However, there is a lack of approaches to support the knowledge engineering process, and with the widespread use of LLM-based techniques, there is the concrete risk of generating a large number of low quality models (Oswald et al. 2024). In particular, there is no “diff” tool that compares different versions of a domain model and highlights differences among them. Tools such as D-VAL (Shrinah et al. 2021) or the more recent work of (Coulter et al. 2022) provide some limited support to compare domain models focusing on the state space they can generate, and the model reconciliation problem focuses on explaining why two models cannot create the same optimal plans (Chakraborti et al. 2017).

To address the highlighted research gap, we propose a novel concept of domain model similarity and present a theoretical framework underlying the concept, which employs an extension of the notion of *strong equivalence* informally introduced by (Shoeeb and McCluskey 2011), which determines whether domain models are the same except for naming. Besides formalising the notion of *strong equivalence* of domain models, we introduce and formalise the notion of *structural equivalence* (of domain models) as a necessary condition (but not necessarily sufficient condition) for strong equivalence. We start with domain models expressed in classical STRIPS planning, and then extend the framework by introducing negative preconditions and durative actions as introduced in PDDL2.1 (Fox and Long 2003). We propose a directed graph representation of lifted domain models and we show that domain models are structurally equivalent if and only if the graphs representing them are isomorphic. For strong equivalence, on top of structural equivalence, the numeric attributes, such as action durations or action costs, must be equal. Then, we define the *domain model similarity problem* between domain models as the minimum number of modifications that have to be made to both models to make them strongly equivalent. It corresponds to a variant of the well-known notion of *edit distance* between two graphs (representing the domain models). The introduced theoretical framework gives us the notion of *similarity* by measuring the distance between domain models and enumerating the modifications that need to be done to make the models (strongly) equivalent. Then, we present an approach based on Answer Set Programming (ASP) (Baral 2003; Gelfond and Lifschitz 1991; Niemelä 1999; Brewka et al. 2011) that allows comparing planning domain models to assess their similarity. Our solution relies on a directed graph representation of the lifted domain models, and is capable of solving the domain model similarity problem. Beside providing the first concrete approach to assess if two domain models are strongly equivalent, the proposed notion of similarity, and the ASP-based approach to measure it, have several practical implications: (i) it can be incorporated into a “diff” tool for highlighting differences between two versions of a domain model, to help knowledge engineers in understanding modifications; (ii) it can support the evaluation of tools for automated domain model acquisition (e.g., LOCM (Cresswell et al. 2013)) by comparing acquired domain models to the reference domain models; (iii) it can be exploited as an advanced plagiarism checker, where it can provide a “similarity” score to flag potential cases of plagiarism; (iv) it can support the evaluation of models in competitions on domain modelling such as the International Competition on Knowledge Engineering for Planning and Scheduling (ICKEPS) (Chrpa et al. 2017); and (v) it can help to compute "common cores" to support inheritance and modularity for modelling PDDL planning models (Lindsay 2023).

We evaluate the approach on well-known benchmark domains from international competitions involving classical planning domains and PDDL2.1 domains containing durative actions, of different sizes with regard to the number of models’ predicates and operators, on ICKEPS domains (point (iv) above), and on the problem of computing "common cores" of planning domains (point (v) above). Our fully declarative approach is able to compare a number of planning domains, except the largest, and an improved solution that exploits a preprocessor via imperative programming that acts as a sort of “problem-aware pre-grounder”, which complements the declarative encoding, is able to compare all planning domains analyzed. The related empirical evaluation shows that, by employing the improved solution, the comparison can be performed in less than a CPU-time second for the planning models coming from IPC competitions, hence suggesting that it can be fruitfully exploited to support the knowledge engineering process of domain models in real time. This paper is an extended and revised version of (Chrpa et al. 2023), whose main additions are: $`(i)`$ We extended the whole framework, which in the JELIA 2023 paper considered classical STRIPS domains only, to include negative preconditions and some PDDL2.1 elements, i.e., durative actions and action cost. $`(ii)`$ We extended the experimental analysis, other than using PDDL2.1 domains, to include the computation of "common structures" of planning domains (Section <a href="#subsec:common" data-reference-type="ref" data-reference="subsec:common">7.4</a>). $`(iii)`$ We added a proposition with corresponding proof about the correctness of the proposed ASP program for solving the introduced problem. $`(iv)`$ We significantly expanded the related work (next section), and added more explanation, motivation and justification.

The remainder of this paper is structured as follows. In Section <a href="#sec:rela" data-reference-type="ref" data-reference="sec:rela">2</a> we discuss related literature. In Section <a href="#sec:back" data-reference-type="ref" data-reference="sec:back">3</a>, we present needed preliminaries about automated planning, graph similarity and ASP. Then, Section <a href="#sec:strong" data-reference-type="ref" data-reference="sec:strong">4</a> reviews and extends the concept of domain model equivalence, while Section <a href="#sec:simil" data-reference-type="ref" data-reference="sec:simil">5</a> presents a novel concept of domain model similarity with a related problem, respectively. Section <a href="#sec:asp" data-reference-type="ref" data-reference="sec:asp">6</a> presents our approach based on ASP, while Section <a href="#sec:experiments" data-reference-type="ref" data-reference="sec:experiments">7</a> is devoted to the experimental analysis. The paper ends in Section <a href="#sec:conc" data-reference-type="ref" data-reference="sec:conc">8</a> with a conclusion.

# Related Work

The general notion of quality of planning domain models and of the corresponding knowledge engineering processes has been widely investigated by the research community. While the knowledge engineering in the planning and scheduling field was formally defined in 2003 (Biundo et al. 2003), significant effort was already dedicated to support the generation of models for domain-independent planning systems. For example, (Aitken and Shadbolt 1994) proposed an approach based on KADS, a proven methodology for knowledge base systems development, to structure the engineering of planning models, and (McCluskey and Porteous 1997) introduced tools and methods for promoting the quality of the resulting planning models. (McCluskey et al. 2017) introduced a number of general properties that can help in understanding the quality of a domain model, while (Shah et al. 2013) proposed an application-specific investigation of how different knowledge engineering processes can affect planning models. Quantitative metrics to manually compare models were introduced as part of the 2016 edition of ICKEPS (Chrpa et al. 2017). (Vallati and McCluskey 2021) proposed a quality framework for assessing models and comparing engineering processes and tools. To support the engineering of models in planning, notions such as design patterns and inheritance have been borrowed from well-established areas of software engineering (Lindsay 2023; Simpson et al. 2002; Vallati and McCluskey 2020). Differently from such works, our paper introduce a quantitative metric for comparing in an automated way two models of planning domains.

Significant effort has been dedicated to the design of approaches to generate and maintain domain models for planning. Work in the area includes: (i) frameworks for use by knowledge engineers, such as GIPO (Simpson et al. 2007), itSIMPLE (Vaquero et al. 2007), KEWI (Wickler et al. 2014), and, to some extent, the planning.domains system[^2]; (ii) approaches to automated or semi-automated domain model acquisition from observations (Cresswell et al. 2013; Mourão et al. 2012; Gregory and Lindsay 2016; Arora et al. 2018; Mordoch et al. 2024; Aineto and Scala 2024) or Large Language Models (Oswald et al. 2024); (iii) techniques to assist in refining and extending existing models (Lindsay et al. 2020; Porteous et al. 2021); and (iv) techniques to reformulate existing models to improve operationality and solvability of models (Chrpa and Vallati 2022; Alarnaouti et al. 2023). Our work, instead, focuses on the comparison of models.

The notion of strong domain model equivalence has been informally introduced in (Shoeeb and McCluskey 2011). Leveraging on a similar notion, (Shrinah et al. 2021) proposed an automated approach, D-VAL, to check the functional equivalence of two domain models, i.e., their ability to parse the same set of problems. D-VAL focuses on comparing models of the same domain that have been reformulated to ensure that the reformulation process did not undermine the domain model capabilities. The approach proposed in this paper is more general and allows to compare even very different models in terms of their corresponding solution spaces and to obtain a measure of their similarity. (Coulter et al. 2022) introduced an approach to compare two planning tasks based on their ability to reach exactly the same state space (from the initial states of both tasks). This approach assumes that the compared models (of the planning tasks) share part of the structure in terms of objects, types, and operator signatures. In contrast, our work compares domain models and thus is not planning task specific.

The model reconciliation problem (MRP) by (Chakraborti et al. 2017; Sreedharan et al. 2021) focuses on identifying and fixing the reasons why two domain models are not able to generate the same optimal plans. It is worth noting that the reconciled models are by no means functionally equivalent as the process is performed with regards to an individual planning problem. Further, the reconciliation approach requires the models to share predicates and operators. (Sreedharan et al. 2019) extended the MRP by interacting with a human user to explain some transitions in a considered model. The work still focuses on individual problems, and, differently from our approach, does not allow to compare the overall planning models considered. A different line of work focused on the MRP is concerned with identifying the planning domain model that better explains a sequence of observations (Aineto et al. 2019). In a related fashion, the model characterisation problem has been recently introduced to help define the characteristics of planning domain models to support formal classification (Grundke et al. 2024). Thus, MRP focuses on optimal plans and on single problem instances, while our approach is more general.

Notably, an approach based on ASP has also been proposed for the MRP in planning (Nguyen et al. 2020), while (Son et al. 2021) deals with the MRP but is specifically defined on two logic programs and their answer sets. Some authors of (Son et al. 2021) followed a similar direction in (Nguyen et al. 2021), but in the context of (numerical) scheduling and employing the clingo-dl language, which is an extension of ASP enriched with a limited form of arithmetic (Janhunen et al. 2017).

# Background

In this section, we present, in separate subsections, the needed preliminaries about automated planning, graph similarity and answer set programming, respectively.

## Automated Planning

Traditionally, automated planning deals with finding a sequence of actions transforming the environment from some initial state to a desired goal state (Ghallab et al. 2004).

In the *grounded STRIPS representation*, the environment is represented by *propositions* (or *facts*), where each proposition represents an element of the environment we want to observe (e.g., package “x” is inside truck “t”). *States* are defined as sets of these propositions such that if a proposition is in the set it is considered true in that state, otherwise it is considered false. An *action* is a quadruple $`a=(\text{\textit{name}}(a)`$, $`\text{\textit{pre}}(a), \text{\textit{del}}(a),\text{\textit{add}}(a))`$, where $`\text{\textit{name}}(a)`$ represents a unique action name, $`\text{\textit{pre}}(a)`$, $`\text{\textit{del}}(a)`$ and $`\text{\textit{add}}(a)`$ are sets of propositions representing the *precondition* of $`a`$, the *delete* and *add effects* of $`a`$, respectively. We assume $`a`$ is always *well defined*, i.e., $`\text{\textit{del}}(a)\cup\text{\textit{add}}(a)\neq\emptyset`$ (as an action without any effect would be useless). We say that an action $`a`$ is *applicable* in a state $`s`$ if and only if $`\text{\textit{pre}}(a)\subseteq s`$. Application of $`a`$ in $`s`$ (if possible) results in a state $`(s\setminus\text{\textit{del}}(a))\cup \text{\textit{add}}(a)`$.

A *(grounded) domain model* $`\mathcal{D}=(L,A)`$ is specified via a set of propositions (facts) $`L`$ and a set of actions $`A`$. A *problem instance* $`\mathcal{P}=(I,G)`$ for $`\mathcal{D}`$ is specified via the initial state $`I\subseteq L`$ and a set of propositions representing the goal $`G\subseteq L`$.

In the *lifted STRIPS representation*, the environment is represented by first-order logic *predicates* that are specified via unique predicate symbols (representing their names) and lists of terms, which are free variables or constants. Predicates capture general relations between objects (e.g., a truck is at a location). A state of the environment is specified via a set of grounded predicates (all free variables are substituted by constants), where if a (grounded) predicate is in the set it is considered true in that state, otherwise it is considered false. A *planning operator* $`o=(\text{\textit{name}}(o), \text{\textit{pre}}(o), \text{\textit{del}}(o), \text{\textit{add}}(o))`$ is specified such that $`\text{\textit{name}}(o) =
\text{\textit{op\_name}}(x_1,\dots,x_k)`$ ($`\text{\textit{op\_name}}`$ represents a unique operator name and $`x_1,\dots x_k`$ are variable symbols (parameters) appearing in the operator), $`\text{\textit{pre}}(o)`$ is a set of predicates representing the operator’s *preconditions*, $`\text{\textit{del}}(o)`$ and $`\text{\textit{add}}(o)`$ are sets of predicates representing the operator’s *delete* and *add* effects, respectively. Again, we assume $`o`$ is always *well defined*, i.e., $`\text{\textit{del}}(o)\cup\text{\textit{add}}(o)\neq\emptyset`$. Planning operators can be understood as templates for actions, as they can describe general mechanics (e.g., moving trucks between locations, loading packages into trucks).

A *lifted domain model* $`\mathcal{D}=(P,O)`$ is specified via a set of predicates $`P`$ such that each predicate has a distinct predicate symbol (or name) and all terms are free variables, and a set of planning operators $`O`$ such that each operator has a unique name. Lifted domain models enable a compact representation of the state space and actions of a given domain.

A *problem instance* $`\mathcal{P}=(Obj,I,G)`$ for a lifted domain model $`\mathcal{D}`$ is specified via a set of objects (constants) $`Obj`$, the initial state $`I`$ and a set of grounded predicates representing the goal $`G`$. Given the set of predicates $`P`$ and the set of operators $`O`$ from the lifted domain model, and the set of objects $`Obj`$ from the problem instance, we can generate a grounded domain model such that a set $`L`$ contains all possible instances of predicates from $`P`$ obtained by substituting their free variables by the constants from $`Obj`$. Note that although $`L`$ in this case contains grounded predicates, they can be treated in the same way as propositions (facts). In a similar fashion, we can generate a set of actions $`A`$ by considering all possible substitutions of free variables in the parameters of all operators from $`O`$ by the constants from $`Obj`$.

A *planning task* $`(\mathcal{D},\mathcal{P})`$ consists of a domain model $`\mathcal{D}`$ and a problem instance $`\mathcal{P}`$. A *solution plan* for a planning task is a (partially-ordered) sequence of actions such that the consecutive application of the actions in the plan (starting in the initial state) results in a state in which all the goal facts are true. For more details about (grounded and lifted) STRIPS representation, an interested reader is referred to (Ghallab et al. 2004).

We say that predicates are *equal* if they have the same predicate symbols and their parameters, including their order, are identical. We define a function $`sym(\cdot)`$ that returns the predicate symbol (or name) of a predicate. Then, we define a function $`pars(\cdot)`$ that returns the set of variable symbols of a predicate or an operator. We also define a function $`arity(\cdot)`$ that returns the number of variable symbols of a predicate or an operator. With regard to *substitution mappings* that map free variables into terms (variables or constants in our case), we use a specific notation in order to disambiguate with other types of mappings. In particular, for a substitution mapping $`\chi`$ and a predicate (or an operator) $`p(x_1,\dots,x_n)`$, $`(p|\chi)`$ refers to substituting $`x_1,\dots,x_n`$ for terms according to $`\chi`$, i.e., $`(p|\chi)\equiv p(\chi(x_1),\dots,\chi(x_n))`$. Substitution mapping can be applied for other structures (including other substitution mappings) analogously.

### Planning Domain Definition Language (PDDL)

PDDL is a widely used language for specifying planning tasks, decoupled into domain models and problem instances. PDDL was introduced in 1998 for the purpose of the first International Planning Competition (IPC) (Mcdermott et al. 1998). PDDL is inspired by the STRIPS planner representation, which is predicate-centric and aligns with the definition of “lifted STRIPS representation” as above (Fikes and Nilsson 1971). In the subsequent years, PDDL has evolved to allow representing more expressive planning features. Perhaps the most prominent version of PDDL is version 2.1 (Fox and Long 2003) that introduced durative actions (apart from other features).

To align with the planning literature, we will use the PDDL syntax to describe predicates, operators and actions in the running examples throughout the paper. In PDDL, free variables start with “?”, i.e., <span class="sans-serif">?x</span> denotes a free variable named “x”. Predicates are specified in form <span class="sans-serif">($`\langle`$predicate-name$`\rangle`$ $`\langle`$term$`\rangle`$\*)</span> and actions/operators in form <span class="sans-serif">$`\langle`$operator-name$`\rangle`$($`\langle`$term$`\rangle`$\*)</span>. “Term” denotes either a free variable or a constant. Constants, predicate names and operator names are strings beginning with a letter and containing letters, digits, hyphens and underscores (for more details, see (Mcdermott et al. 1998)).

<div id="ex:run" class="example">

**Example 1** (Running example). *We consider as a running example a simplified version of the well-known Logistics domain, originally introduced in the IPC 2000. In the simplified version, a number of trucks are used to deliver packages from a location of origin to a destination location. The domain model includes 4 predicates: <span class="sans-serif">(at-truck ?Loc ?Truck)</span>, <span class="sans-serif">(at-package ?Loc ?Pkg)</span>, <span class="sans-serif">(in-package ?Pkg ?Truck)</span>, <span class="sans-serif">(in-city ?Cty ?Loc)</span> and 3 operators: <span class="sans-serif">load(?Loc ?Pkg ?Truck)</span>, <span class="sans-serif">unload(?Loc ?Pkg ?Truck)</span>, and <span class="sans-serif">move(?Cty ?Loc1 ?Loc2 ?Truck)</span>.*

</div>

### Beyond Classical (STRIPS) Planning

Extending the concept of a planning operator beyond STRIPS, most notably to reflect *durative actions* that were introduced in PDDL 2.1 (Fox and Long 2003), involves defining operators that contain more sets of predicates (e.g. to reflect “at start” or “at end” preconditions and effects etc.) and numeric attributes (e.g. to reflect action duration and/or action cost). Note that we consider the semantics of PDDL 2.1 durative actions, in which preconditions and effects are specified by a relative time of their occurrence.

We define an *extended planning operator* as a tuple $`o=(\text{\textit{name}}(o)`$, $`\text{\textit{attr}}_1(o)`$, $`\dots`$, $`\text{\textit{attr}}_m(o)`$, $`Z^1(o)`$, $`\dots`$, $`Z^n(o))`$, where $`\text{\textit{name}}(o) = \text{\textit{op\_name}}(x_1,\dots,x_k)`$ ($`\text{\textit{op\_name}}`$ represents a unique operator name and $`x_1,\dots x_k`$ are variable symbols (parameters) appearing in the operator), $`\text{\textit{attr}}_1(o),\dots, \text{\textit{attr}}_m(o)`$ are numeric attributes, and $`Z^1(o)`$, $`\dots`$, $`Z^n(o)`$ are sets of predicates. An *extended lifted domain model* $`\mathcal{D}=(P,O)`$ is specified via a set of predicates $`P`$ and a set of extended operators $`O`$ (in analogy to a lifted domain model).

Notably, the extended planning operator definition generalizes the lifted STRIPS planning operator definition, since $`\text{\textit{pre}}(o), \text{\textit{del}}(o), \text{\textit{add}}(o)`$ are sets of predicates that correspond to the $`Z^1(o),Z^2(o),Z^3(o)`$ sets, respectively, in the extended operator definition. A planning operator that also contain *negative preconditions* and *action cost* can also be represented by an extended planning operator, where $`\text{\textit{attr}}_1(o)`$ corresponds to the action cost, and the $`Z^1(o),Z^2(o),Z^3(o),Z^4(o)`$ sets of predicates correspond to the positive and negative preconditions, and delete and add effects.

## Graph Similarity

Comparing graphs, in terms of how similar they are, belongs under the umbrella of *graph matching* (Bengoetxea 2002). For our purpose, we will consider (labelled) directed graphs with different types of edges.

Let $`\mathcal{G}=(V,E^1,E^2,\dots,E^k)`$ be a *multi-edged directed graph*, where $`V`$ is a set of vertices and $`E^1,\dots,E^k`$ are sets of edges. We say that multi-edged directed graphs $`\mathcal{G}_1=(V_1,E_1^1,\dots,E_1^k)`$ and $`\mathcal{G}_2=(V_2,E_2^1,\dots,E_2^k)`$ are *isomorphic* if and only if there exist bijective mapping $`\xi: V_1\rightarrow V_2`$ such that for each $`1\leq i\leq k: (x,y)\in E_1^i\Leftrightarrow(\xi(x),\xi(y))\in E_2^i`$.

A multi-edged directed graph $`\mathcal{G}=(V,E^1,E^2,\dots,E^k)`$ is called *labelled* if there exists a set of labels $`L`$ and mappings $`\mathcal{L}^1:E^1\rightarrow L,\dots,\mathcal{L}^k:E^k\rightarrow L`$ that assign labels to each edge. Let $`\mathcal{G}_1, \mathcal{G}_2`$ and $`\xi`$ be defined as above, and let $`L_1`$ and $`L_2`$ be sets of labels for $`\mathcal{G}_1`$ and $`\mathcal{G}_2`$, respectively, and let $`\mathcal{L}_1^1,\dots,\mathcal{L}_1^k`$ and $`\mathcal{L}_2^1,\dots,\mathcal{L}_2^k`$ be mappings from edges to labels defined analogously as above. If there exists $`\nu:L_1\rightarrow L_2`$ such that for each $`1\leq i\leq k: (x,y)\in E_1^i\Leftrightarrow(\xi(x),\xi(y))\in E_2^i\wedge \nu(\mathcal{L}_1^i((x,y)))\equiv \mathcal{L}_2^i((\xi(x),\xi(y)))`$, then $`\mathcal{G}_1`$ and $`\mathcal{G}_2`$ are *isomorphic*.

For the sake of simplicity, we will denote labelled edges in the form $`(x,l,y)`$ which is a shortcut of $`\mathcal{L}^i(x,y)=l`$.

Let $`\mathcal{G}'_1`$ and $`\mathcal{G}'_2`$ be subgraphs of $`\mathcal{G}_1`$ and $`\mathcal{G}_2`$, respectively. We say that $`\mathcal{G}'_1`$ and $`\mathcal{G}'_2`$ are *common isomorphic subgraphs* of $`\mathcal{G}_1`$ and $`\mathcal{G}_2`$ if and only if $`\mathcal{G}'_1`$ and $`\mathcal{G}'_2`$ are isomorphic.

Let $`elem`$ denote the number of elements in a graph (with $`k`$ different types of edges), i.e., for $`\mathcal{G}=(V,E^1,\dots,E^k)`$, $`elem(\mathcal{G})=|V|+\sum_{i=1}^k|E^i|`$. We say that $`\mathcal{G}'_1`$ and $`\mathcal{G}'_2`$ are *maximum common isomorphic subgraphs* of $`\mathcal{G}_1`$ and $`\mathcal{G}_2`$ if and only if (i) $`\mathcal{G}'_1`$ and $`\mathcal{G}'_2`$ are common isomorphic subgraphs of $`\mathcal{G}_1`$ and $`\mathcal{G}_2`$ and (ii) for every pair $`\mathcal{G}''_1`$ and $`\mathcal{G}''_2`$ being also common isomorphic subgraphs of $`\mathcal{G}_1`$ and $`\mathcal{G}_2`$ it is the case that $`elem(\mathcal{G}'_1)\geq elem(\mathcal{G}''_1)`$ (and $`elem(\mathcal{G}'_2)\geq elem(\mathcal{G}''_2)`$). Then, we define a function $`\text{\textit{dist}}`$ representing a *distance* between graphs $`\mathcal{G}_1`$ and $`\mathcal{G}_2`$ as $`\text{\textit{dist}}(\mathcal{G}_1,\mathcal{G}_2)=elem(\mathcal{G}_1)+elem(\mathcal{G}_2)-2*elem(\mathcal{G}'_1)`$ with $`\mathcal{G}'_1`$ and $`\mathcal{G}'_2`$ being maximum common isomorphic subgraphs of $`\mathcal{G}_1`$ and $`\mathcal{G}_2`$. Note that our notion of distance is a variant of the *Graph Edit Distance* (Sanfeliu and Fu 1983) in which vertex and edge substitutions are not explicitly counted. The notion of distance means the number of changes that need to be made to both graphs to make them isomorphic, that, in our context, refers to the number of changes to domain models (e.g. adding predicates into the model, or preconditions or effects into the actions) to make them (structurally) equivalent.

## Answer Set Programming

Answer Set Programming (ASP) (Brewka et al. 2011) is a programming paradigm developed in the area of KRR and logic programming. In this section, we overview the language of ASP (Calimeri et al. 2020). Note that the ASP terminology may not be perfectly aligned to the one of planning in the usage of some terms, e.g., atoms and predicates.

### Syntax

The syntax of ASP is similar to the one of Prolog. Variables are strings starting with an uppercase letter, and constants are integers or strings starting with lowercase letters. A *term* is either a variable or a constant. A *standard atom* is an expression `p(t$_1$,$\ldots$,t$_n$)`, where `p` is a *predicate* of arity $`n`$ and `t$_1$,$\ldots$,t$_n$` are terms. An atom `p(t$_1$,$\ldots$,t$_n$)` is ground if `t$_1$,$\ldots$,t$_n$` are constants. A *ground set* is a set of pairs of the form $`\langle consts\! :\!conj \rangle`$, where $`consts`$ is a list of constants and $`conj`$ is a conjunction of ground standard atoms. A *symbolic set* is a set specified syntactically as `{Terms$_1$ : Conj$_1$; $\ldots$, Terms$_t$ : Conj$_t$}` where $`t>0`$, and for all $`i \in [1,t]`$, each `Terms$_i$` is a non-empty list of terms, and each `Conj$_i$` is a non-empty conjunction of standard atoms. A *set term* is either a symbolic set or a ground set. Intuitively, a set term `{X:a(X,c),p(X); Y:b(Y,m)}` stands for the union of two sets: the first one contains the `X`-values making the conjunction `a(X,c), p(X)` true, and the second one contains the `Y`-values making the conjunction `b(Y,m)` true. An *aggregate function* is of the form $`f(S)`$, where $`S`$ is a set term, and $`f`$ is an *aggregate function symbol*. Basically, aggregate functions map multisets of constants to a constant. The most common functions implemented in ASP systems are `#count`, for counting number of terms; `#sum`, for computing sum of integers, `#min`, for computing the minimum integer in a set, and `#max`, for computing the maximum integer in a set (Faber et al. 2011). An *aggregate atom* is of the form $`f(S) \prec T`$, where $`f(S)`$ is an aggregate function, `$\prec\ \in \{$<, <=, >, >=, !=, =$\}$` is a comparison operator, and $`T`$ is a term called guard. An aggregate atom $`f(S) \prec T`$ is ground if $`T`$ is a constant and $`S`$ is a ground set. An *atom* is either a standard atom or an aggregate atom. A *rule* $`r`$ has the following form:

<div class="aspnonumbers">

a$`_1`$ \| $`\ldots`$ \| a$`_n`$ :- b$`_1`$, $`\ldots`$, b$`_k`$, not b$`_{k+1}`$, $`\ldots`$, not b$`_m`$.

</div>

where `a$_1$,$\ldots$,a$_n$` are standard atoms (with $`n \geq 0`$), `b$_1$,$\ldots$,b$_k$` are atoms, and `b$_{k+1}$,$\ldots$,b$_m$` are standard atoms (with $`m\geq k \geq 0`$). A literal is either a standard atom `a` or its negation `not a`. The disjunction `a$_1$ | $\ldots$ | a$_n$` is the *head* of $`r`$, while the conjunction `b$_1$, $\ldots$, b$_k$, not b$_{k+1}$, $\ldots$, not b$_m$` is its *body*. Rules with empty body are called *facts*. Rules with empty head are called *constraints*. A variable that appears uniquely in set terms of a rule $`r`$ is said to be *local* in $`r`$, otherwise it is a *global* variable of $`r`$. An ASP program is a set of *safe* rules, where a rule $`r`$ is *safe* if the following conditions hold: *(i)* for each global variable $`X`$ of $`r`$ there is a positive standard atom $`\ell`$ in the body of $`r`$ such that $`X`$ appears in $`\ell`$; and *(ii)* each local variable of $`r`$ appearing in a symbolic set `{Terms : Conj}` also appears in a positive atom in `Conj`. A *weak constraint* $`\omega`$ (Buccafurri et al. 2000) is of the form:

<div class="aspnonumbers">

:  b$`_1`$, $`\ldots`$, b$`_k`$, not b$`_{k+1}`$, $`\ldots`$, not b$`_m`$. \[w@l, t$`_1`$, $`\ldots`$, t$`_z`$\]

</div>

where `t$_1$, $\ldots$, t$_z$` are terms, `w` and `l` are the weight and level of $`\omega`$, respectively. Intuitively, `[w@l]` is read “as weight `w` at level `l`”, where weight is the “cost” of violating the condition in the body of `w`, whereas levels can be specified for defining a priority among preference criteria. An ASP program with weak constraints is $`\Pi = \langle P,W \rangle`$, where $`P`$ is a program and $`W`$ is a set of weak constraints. A standard atom, a literal, a rule, a program or a weak constraint is *ground* if no variables appear in it.

### Semantics

Let $`P`$ be an ASP program. The *Herbrand universe* $`U_{P}`$ and the *Herbrand base* $`B _{P}`$ of $`P`$ are defined as usual. The ground instantiation $`G_P`$ of $`P`$ is the set of all the ground instances of rules of $`P`$ that can be obtained by substituting variables with constants from $`U_{P}`$. An *interpretation* $`I`$ for $`P`$ is a subset $`I`$ of $`B_{P}`$. A ground standard atom `p` is true w.r.t. $`I`$ if `p $\in I$`, and false otherwise. A literal `not p` is true w.r.t. $`I`$ if `p` is false w.r.t. $`I`$, and false otherwise. An aggregate atom is true w.r.t. $`I`$ if the evaluation of its aggregate function (i.e., the result of the application of $`f`$ on the multiset $`S`$) with respect to $`I`$ satisfies the guard; otherwise, it is false. A ground rule $`r`$ is *satisfied* by $`I`$ if at least one atom in the head is true w.r.t. $`I`$ whenever all conjuncts of the body of $`r`$ are true w.r.t. $`I`$. A model is an interpretation that satisfies all rules of a program. Given a ground program $`G_P`$ and an interpretation $`I`$, the *reduct* of $`G_P`$ w.r.t. $`I`$ is the subset $`G_P^I`$ of $`G_P`$ obtained by deleting from $`G_P`$ the rules in which a body literal is false w.r.t. $`I`$ (Faber et al. 2011). An interpretation $`I`$ for $`P`$ is an *answer set* (or stable model) for $`P`$ if $`I`$ is a minimal model (under subset inclusion) of $`G_P^I`$ (i.e., $`I`$ is a minimal model for $`G_P^I`$). Given a program with weak constraints $`\Pi = \langle P,W \rangle`$ and an interpretation $`I`$, the semantics of $`\Pi`$ extends from the basic case defined above. Thus, let $`G_P`$ and $`G_W`$ be the instantiation of $`P`$ and $`W`$, respectively. Then, let $`G^I_W`$ be the set

<div class="asp">

$`\{(`$w@l,t$`_1`$,$`\ldots`$,t$`_z)\ \mid\`$:  b$`_1`$,$`\ldots`$,b$`_k`$,not b$`_{k+1}`$,$`\ldots`$,not b$`_m`$. \[w@l,t$`_1`$,$`\ldots`$,t$`_z`$\] $`\in G_W`$, $`b_1`$,$`\ldots`$,b$`_k`$ $`\in I`$, $`and \`$b$`_{k+1}`$,$`\ldots`$,b$`_m`$ $`\not\in I\}.`$

</div>

Moreover, for an integer $`l`$, $`P_l^I = \sum_{(w@l, t_1,\ldots,t_z) \in G^I_W} w`$ if there is at least one tuple in $`G^I_W`$ whose level is equal to $`l`$, and 0 otherwise. Given a program with weak constraints $`\Pi = \langle P,W \rangle`$, an answer set $`M`$ for $`P`$ is said to be dominated by an answer set $`M'`$ for $`P`$, if there exists an integer $`l`$ such that $`P_l^{M'} < P_l^M`$ and $`P_{l'}^{M'} = P_{l'}^M`$ for all integers $`l' > l`$. An answer set $`M`$ for $`P`$ is said to be *optimal* or *optimum* for $`\Pi`$ if there is no other answer set $`M'`$ that dominates $`M`$ (Calimeri et al. 2020).

### Syntactic shortcuts

In the following, `p(1..n).` denotes the set of facts `p(1).` `$\ldots$ p(n).` Moreover, we use *choice rules* of the form `{X}`, where `X` is a set of atoms. Choice rules of this kind can be viewed as a syntactic shortcut for the rule `p | p'.` for each `p` $`\in`$ `X`, where `p'` is a fresh new atom not appearing elsewhere in the program, meaning that the atom $`p`$ can be chosen as true. Choice rules can also have bounds, e.g., `1 <= {X} <= 1`, and in this case can be seen as a shortcut for the choice rule `{X}` and the rule `:- #count{X} != 1.`

# Structural and Strong Equivalence of Domain Models

In knowledge engineering for planning and scheduling, there is a growing interest in designing approaches to characterise the similarity of two domain models. In particular, for cases where no assumptions are made on the models being compared. In this line of work, *strong equivalence* of domain models has been informally defined by (Shoeeb and McCluskey 2011) as models being identical up to naming. It assumes that there exist bijective mappings between particular elements (e.g., facts, action names). For the STRIPS representation, we formally define *structural and strong equivalence* for two domain models as follows.

<div id="def:strong_eq" class="definition">

**Definition 1**. *Let $`\mathcal{D}=(L,A)`$ and $`\mathcal{D}'=(L',A')`$ be domain models. If there exist bijective mappings $`\mathcal{L}:L\rightarrow L'`$ and $`\mathcal{A}:\{\text{\textit{name}}(a)\ |\ a\in A\}\rightarrow\{\text{\textit{name}}(a')\ |\ a'\in A'\}`$ such that for each $`a\in A`$, if $`\text{\textit{name}}(a')=\mathcal{A}(\text{\textit{name(a)}})`$, then following conditions hold*

- *$`\text{\textit{pre}}(a')=\{\mathcal{L}(f)\ |\ f\in\text{\textit{pre}}(a)\}`$*

- *$`\text{\textit{del}}(a')=\{\mathcal{L}(f)\ |\ f\in\text{\textit{del}}(a)\}`$*

- *$`\text{\textit{add}}(a')=\{\mathcal{L}(f)\ |\ f\in\text{\textit{add}}(a)\}`$*

*then $`\mathcal{D}`$ and $`\mathcal{D}'`$ are ***structurally equivalent*** as well as ***strongly equivalent***.*

</div>

Next, we will construct a *Domain Model Graph* (DMG) which is a directed graph connecting actions with facts in a given domain model. DMG has vertices standing for both facts and action names, and three types of edges referring to preconditions, delete and add effects, respectively. To show that two domain models are strongly equivalent, their respective DMGs have to be isomorphic.

<div id="def:dmg" class="definition">

**Definition 2**. *Let $`\mathcal{D}=(L,A)`$ be a domain model. We say that $`\mathcal{G}=(V,E_{\text{\textit{pre}}},E_{\text{\textit{del}}},E_{\text{\textit{add}}})`$ is a ***Domain Model Graph (DMG)*** of $`\mathcal{D}`$, where $`V=L\cup\{\text{\textit{name}}(a)\ |\ a\in A\}`$ is a set of vertices, $`E_{\text{\textit{pre}}}=\{(\text{\textit{name}}(a),f)\ |\ f\in\text{\textit{pre}}(a), a\in A\}`$, $`E_{\text{\textit{del}}}=\{(\text{\textit{name}}(a),f)\ |\ f\in\text{\textit{del}}(a), a\in A\}`$ and $`E_{\text{\textit{add}}}=\{(\text{\textit{name}}(a),f)\ |\ f\in\text{\textit{add}}(a), a\in A\}`$ are sets of directed edges.*

</div>

<div id="thm:seq" class="theorem">

**Theorem 1**. *Let $`\mathcal{D}=(L,A)`$ and $`\mathcal{D}'=(L',A')`$ be domain models. $`\mathcal{D}`$ and $`\mathcal{D}'`$ are structurally (and strongly) equivalent if and only if $`\mathcal{G}=(V,E_{\text{\textit{pre}}},E_{\text{\textit{del}}},E_{\text{\textit{add}}})`$ being the DMG of $`\mathcal{D}`$ and $`\mathcal{G}'=(V',E'_{\text{\textit{pre}}},E'_{\text{\textit{del}}},E'_{\text{\textit{add}}})`$ being the DMG of $`\mathcal{D}'`$ are isomorphic.*

</div>

($`\Rightarrow`$): If $`\mathcal{D}`$ and $`\mathcal{D}'`$ are structurally (and strongly) equivalent, then there exist bijective mappings $`\mathcal{L}`$ and $`\mathcal{A}`$ between facts and action names of both domain models as in Definition <a href="#def:strong_eq" data-reference-type="ref" data-reference="def:strong_eq">1</a>. We can combine $`\mathcal{L}`$ and $`\mathcal{A}`$ into $`\xi`$ such that for each $`f\in L: \xi(f)=\mathcal{L}(f)`$ and for each $`a\in A:\xi(\text{\textit{name}}(a))=\mathcal{A}(\text{\textit{name}}(a))`$. Hence, $`\xi`$ is a bijective mapping from $`V`$ to $`V'`$. Then, we can observe that for each $`a\in A`$ and $`f\in\text{\textit{pre}}(a)`$ there exists $`a'\in A'`$ such that $`\xi(\text{\textit{name}}(a))=\text{\textit{name}}(a')`$ and $`\xi(f)\in\text{\textit{pre}}(a')`$. Hence, $`(\text{\textit{name}}(a),f)\in E_{\text{\textit{pre}}}`$ if and only if $`(\xi(\text{\textit{name}}(a)),\xi(f))\in E'_{\text{\textit{pre}}}`$. For $`E_{\text{\textit{del}}}`$ and $`E_{\text{\textit{add}}}`$, it can be proven analogously.

($`\Leftarrow`$): From Definition <a href="#def:dmg" data-reference-type="ref" data-reference="def:dmg">2</a> and the fact that every action is well defined, we can derive that $`X=\{x\ |\ (x,y)\in E_{\text{\textit{del}}}\cup E_{\text{\textit{add}}}\}=\{\text{\textit{name}}(a)\ |\ a\in A\}`$. If $`\mathcal{G}`$ and $`\mathcal{G}'`$ are isomorphic, then there exists a bijective mapping $`\xi:V\rightarrow V'`$ such that $`(x,y)\in E_{\text{\textit{add}}}`$ if and only if $`(\xi(x),\xi(y))\in E'_{\text{\textit{add}}}`$. Hence, we can “split” $`\xi`$ into two bijective mappings $`\mathcal{L}`$ and $`\mathcal{A}`$ such that for each $`x\in X: \mathcal{A}(x)=\xi(x)`$ and for each $`y\in(V\setminus X): \mathcal{L}(y)=\xi(y)`$. We can also observe that for each $`a\in A`$ and $`f\in\text{\textit{add}}(a)`$ (it holds that $`(\text{\textit{name}}(a),f)\in E_{\text{\textit{add}}}`$), there exists $`a'\in A'`$ such that $`\text{\textit{name}}(a')=\mathcal{A}(\text{\textit{name(a)}})`$ and $`\mathcal{L}(f)\in\text{\textit{add}}(a')`$. For $`\text{\textit{del}}(a')`$ and $`\text{\textit{pre}}(a')`$, it can be proven analogously.

The bijective mappings $`\mathcal{L}`$ and $`\mathcal{A}`$ can be leveraged for “translating” between problem instances or plans of particular strongly equivalent domain models.

Theorem <a href="#thm:seq" data-reference-type="ref" data-reference="thm:seq">1</a> also shows that determining the structural equivalence of two domain models is at most as hard as determining whether two graphs are isomorphic. The graph isomorphism problem is GI-complete (Köbler et al. 1993) – the problem belongs to NP but it is unknown whether it can be solved polynomially. We would like to note that DMGs have a specific structure, i.e., they are bipartite graphs with edges going only from action to fact vertices. Hence, checking whether the problem of determining structural (and strong) equivalence of domain models is GI-hard (or can be solved polynomially) is still an open question.

As a final note, for STRIPS representation, both structural and strong equivalence are identical as the representation does not contain any numerical attributes.

## Structural and Strong Equivalence of Lifted Domain Models

Since the lifted representation contains free variables, the notions of *structural* and *strong equivalence* have to be extended in order to consider free variables besides the naming. That said, we have to make sure that for each corresponding grounded instance of two strongly (structurally) equivalent lifted domain models, it is the case that these instances are strongly (structurally) equivalent too. Whereas the (bijective) mapping between predicates needs to consider only naming and arity (without loss of generality we assume that free variables in each predicate are distinct), the (bijective) mapping between planning operators also has to distinguish between their parameters (free variables). For the lifted STRIPS representation, we formally define *structural and strong equivalence* for two models as follows. Note that for the lifted STRIPS representation, again, both structural and strong equivalence are identical as the representation does not contain any numeric attributes.

<div id="def:l_strong_eq" class="definition">

**Definition 3**. *Let $`\mathcal{D}=(P,O)`$ and $`\mathcal{D}'=(P',O')`$ be lifted domain models. If there exist bijective mappings $`\mathcal{P}:\{sym(p)\ |\ p\in P\}\rightarrow \{sym(p')\ |\ p'\in P'\}`$ and $`\mathcal{O}:\{\text{\textit{name}}(o)\ |\ o\in O\}\rightarrow\{\text{\textit{name}}(o')\ |\ o'\in O'\}`$ such that*

- *for each $`p\in P`$, there exists $`p'\in P`$ such that $`sym(p')\equiv\mathcal{P}(sym(p))`$ and $`arity(p)=arity(p')`$*

- *for each $`o\in O`$, $`arity(\text{\textit{name}}(o))=arity(\mathcal{O}(\text{\textit{name}}(o)))`$ and if $`\text{\textit{name}}(o')=\mathcal{O}(\text{\textit{name(o)}})`$, then the following conditions hold for some bijective substitution mapping $`\chi^o: pars(o)\rightarrow pars(o')`$*

  - *$`\text{\textit{pre}}(o')=\{(\mathcal{P}(sym(p))(pars(p))|\chi^o)\ |\ p\in\text{\textit{pre}}(o)\}`$*

  - *$`\text{\textit{del}}(o')=\{(\mathcal{P}(sym(p))(pars(p))|\chi^o)\ |\ p\in\text{\textit{del}}(o)\}`$*

  - *$`\text{\textit{add}}(o')=\{(\mathcal{P}(sym(p))(pars(p))|\chi^o)\ |\ p\in\text{\textit{add}}(o)\}`$*

*then $`\mathcal{D}`$ and $`\mathcal{D}'`$ are ***structurally equivalent*** as well as ***strongly equivalent***.*

</div>

Next, we will construct a *Lifted Domain Model Graph* (LDMG) which is a labelled directed graph connecting operators with predicates in a given lifted domain model. LDMG has vertices standing for both predicates and operator names, and three types of edges referring to preconditions, delete, and add effects, respectively. Edge labels represent matchings between operators’ and predicates’ variables. To show that two domain models are strongly equivalent, their respective LDMGs have to be isomorphic. Note that the variable symbols defined in both domain models must be distinct, which can be trivially done by renaming them.

<div id="def:ldmg" class="definition">

**Definition 4**. *Let $`\mathcal{D}=(P,O)`$ be a lifted domain model. We assume, without loss of generality, that all variable symbols defined in the arguments of the predicates from $`P`$ and the operators from $`O`$ are distinct. We say that $`\mathcal{G}=(V,E_{\text{\textit{pre}}},E_{\text{\textit{del}}},E_{\text{\textit{add}}})`$ is a ***Lifted Domain Model Graph (LDMG)*** of $`\mathcal{D}`$, where $`V=P\cup\{\text{\textit{name}}(o)\ |\ o\in O\}`$ is a set of vertices, $`E_{\text{\textit{pre}}}=\{(\text{\textit{name}}(o),\Theta^{o}_p,p)\ |\ (p|\Theta^{o}_p)\in\text{\textit{pre}}(o), o\in O, p\in P, \Theta^{o}_{p}:pars(p)\rightarrow pars(o) \}`$, $`E_{\text{\textit{del}}}=\{(\text{\textit{name}}(o),\Theta^{o}_p,p)\ |\ (p|\Theta^{o}_p)\in\text{\textit{del}}(o), o\in O, p\in P, \Theta^{o}_{p}:pars(p)\rightarrow pars(o) \}`$ and $`E_{\text{\textit{add}}}=\{(\text{\textit{name}}(o),\Theta^{o}_p,p)\ |\ (p|\Theta^{o}_p)\in\text{\textit{add}}(o), o\in O, p\in P, \Theta^{o}_{p}:pars(p)\rightarrow pars(o) \}`$ are sets of labelled directed edges.*

</div>

As an example, Figure <a href="#fig:exG1" data-reference-type="ref" data-reference="fig:exG1">1</a> shows the LDMG of our Logistics domain in Example <a href="#ex:run" data-reference-type="ref" data-reference="ex:run">1</a> that illustrates how operators are connected with predicates (variables are omitted for the sake of readability). To give an example of how variables are bound between operators and predicates, let’s assume the <span class="sans-serif">load</span> actions with the following parameters: <span class="sans-serif">?t, ?p, ?l</span> (we intentionally consider different parameter names than in Example <a href="#ex:run" data-reference-type="ref" data-reference="ex:run">1</a> to highlight the binding of variables). The predicates <span class="sans-serif">(at-truck ?Loc ?Truck)</span>, <span class="sans-serif">(at-package ?Loc ?Pkg)</span> are defined as in Example <a href="#ex:run" data-reference-type="ref" data-reference="ex:run">1</a>. The substitutions for both predicates (and the <span class="sans-serif">load</span> action) are defined as $`\Theta^{\text{load}}_{\text{at-truck}}=\{\text{?Loc}\rightarrow\text{?l},\text{?Truck}\rightarrow\text{?t}\}`$ and $`\Theta^{\text{load}}_{\text{at-package}}=\{\text{?Loc}\rightarrow\text{?l},\text{?Pkg}\rightarrow\text{?p}\}`$.

<figure id="fig:exG1" data-latex-placement="t!">

<figcaption>LDMG for the simplified Logistics original domain model. Dotted lines indicate preconditions, dashed lines indicate negative effects, and full lines indicate positive effects. For the sake of readability, we represent operators by circles and predicates by rectangles as well as we omit variables for the same reason.</figcaption>
</figure>

<div id="thm:l_seq" class="theorem">

**Theorem 2**. *Let $`\mathcal{D}=(P,O)`$ and $`\mathcal{D}'=(P',O')`$ be lifted domain models such that all variable symbols defined in the arguments of the predicates from $`P`$ and $`P'`$ and the operators from $`O`$ and $`O'`$ are distinct. Let $`\mathcal{G}=(V,E_{\text{\textit{pre}}},E_{\text{\textit{del}}},E_{\text{\textit{add}}})`$ and $`\mathcal{G}'=(V',E'_{\text{\textit{pre}}},E'_{\text{\textit{del}}},E'_{\text{\textit{add}}})`$ be LDMGs of $`\mathcal{D}`$ and $`\mathcal{D}'`$, respectively. $`\mathcal{D}`$ and $`\mathcal{D}'`$ are structurally and strongly equivalent if and only if $`\mathcal{G}`$ and $`\mathcal{G}'`$ are isomorphic with a bijective mapping $`\xi:V\rightarrow V'`$ such that for each $`x\in V: arity(x)=arity(\xi(x))`$.*

</div>

($`\Rightarrow`$): If $`\mathcal{D}`$ and $`\mathcal{D}'`$ are structurally (strongly) equivalent, then there exist bijective mappings $`\mathcal{P}`$ and $`\mathcal{O}`$ between predicates and operator names of both domain models as in Definition <a href="#def:l_strong_eq" data-reference-type="ref" data-reference="def:l_strong_eq">3</a>. We can combine $`\mathcal{P}`$ and $`\mathcal{O}`$ into $`\xi`$ analogously to the proof of Theorem <a href="#thm:seq" data-reference-type="ref" data-reference="thm:seq">1</a>, except that the “predicate” part of the mapping concerns “whole” predicates instead of only predicate symbols (names) as in Definition <a href="#def:l_strong_eq" data-reference-type="ref" data-reference="def:l_strong_eq">3</a>, i.e., for all $`p\in P`$, it is the case that $`\xi(p)\in P'`$ and $`\mathcal{P}(sym(p))=sym(\xi(p))`$. Then, we can observe that for each $`o\in O`$ there exists $`o'\in O'`$ such that $`\xi(\text{\textit{name}}(o))=\text{\textit{name}}(o')`$, $`arity(\xi(\text{\textit{name}}(o)))=arity(\text{\textit{name}}(o'))`$. There also exist substitution mappings $`\chi^o`$ for each $`o\in O`$ as in Definition <a href="#def:l_strong_eq" data-reference-type="ref" data-reference="def:l_strong_eq">3</a>. Now we can define a bijective substitution mapping $`\nu:\bigcup_{o\in O}pars(o)\cup\bigcup_{p\in P}pars(p)\rightarrow\bigcup_{o'\in O'}pars(o')\cup\bigcup_{p'\in P'}pars(p')`$ (since variable symbols are distinct) such that for all $`o\in O`$ and $`x\in pars(o)`$, $`(x|\nu)=(x|\chi^o)`$, and for all $`p\in P`$, $`(\mathcal{P}(sym(p))(pars(p))|\nu)=\xi(p)`$. Then, if for $`o\in O`$ and $`p\in P`$ it is the case that $`(p|\Theta^{o}_p)\in\text{\textit{pre}}(o)`$, then there exists $`o'\in O'`$ such that $`(\xi(p)|\Theta^{o'}_{p'})\in\text{\textit{pre}}(o')`$ while $`\Theta^{o'}_{p'}=(\Theta^{o}_{p}|\nu)`$ ($`\Theta^{o}_{p}`$ and $`\Theta^{o'}_{p'}`$ are defined as in Definition <a href="#def:ldmg" data-reference-type="ref" data-reference="def:ldmg">4</a>). Hence, if $`(\text{\textit{name}}(o),\Theta^{o}_p,p)\in E_{\text{\textit{pre}}}`$, then $`(\xi(\text{\textit{name}}(o)),(\Theta^{o}_p|\nu),\xi(p))\in E'_{\text{\textit{pre}}}`$. For $`E_{\text{\textit{del}}}`$ and $`E_{\text{\textit{add}}}`$, it can be proven analogously.

($`\Leftarrow`$): If $`\mathcal{G}`$ and $`\mathcal{G}'`$ are isomorphic, then there exist a bijective mapping $`\xi:V\rightarrow V'`$ and a bijective substitution mapping $`\nu:\bigcup_{o\in O}pars(o)\cup\bigcup_{p\in P}pars(p)\rightarrow\bigcup_{o'\in O'}pars(o')\cup\bigcup_{p'\in P'}pars(p')`$. Bijective mappings $`\mathcal{P}`$ and $`\mathcal{O}`$ can be derived from $`\xi`$ analogously to the proof of Theorem <a href="#thm:seq" data-reference-type="ref" data-reference="thm:seq">1</a> and that $`\mathcal{P}`$ considers only predicate symbols (names) as in Definition <a href="#def:l_strong_eq" data-reference-type="ref" data-reference="def:l_strong_eq">3</a>. Also, having $`\forall x\in V:arity(x)=arity(\xi(x))`$ we can derive $`arity(\text{\textit{name}}(o))=arity(\mathcal{O}(\text{\textit{name}}(o)))`$ and that there exists $`p'\in P'`$ such that $`sym(p')\equiv\mathcal{P}(sym(p))`$ and $`arity(p)=arity(p')`$. We can also observe (from the isomorphism of $`\mathcal{G}`$ and $`\mathcal{G}'`$) that for each $`o\in O`$ and $`x\in pars(o)`$, $`(x|\nu)=y`$ for some $`o'\in O'`$ and $`y\in pars(o')`$. We can define a bijective substitution mapping $`\chi^o:pars(o)\rightarrow pars(o')`$ such that $`(x|\chi^o)=y`$, which coincides with $`\nu`$ for $`o`$. Hence, we can derive for each $`o\in O`$ and $`p\in\text{\textit{pre}}(o)`$ that there exists $`o'\in O'`$ such that $`(\mathcal{P}(sym(p))(pars(p))|\chi^o)\in\text{\textit{pre}}(o')`$. For $`\text{\textit{del}}(o')`$ and $`\text{\textit{add}}(o')`$, it can be proven analogously.

Lifted domain models are “templates” from which grounded domain models can be generated. Strong equivalence of lifted domain models is more general as it does not depend on particular objects. We show that strongly equivalent lifted domain models can be grounded to strongly equivalent (grounded) domain models if the number of objects used for grounding is the same for both (lifted) models.

<div id="thm:seq_l_to_gnd" class="theorem">

**Theorem 3**. *Let $`\mathcal{D}=(P,O)`$ and $`\mathcal{D}'=(P',O')`$ be strongly equivalent lifted domain models, and $`Obj`$ and $`Obj'`$ be sets of objects. Let $`\mathcal{D}_{Obj}`$ ($`\mathcal{D}'_{Obj'}`$) be grounded domain models obtained by substituting free variables in predicates and operators of $`\mathcal{D}`$ ($`\mathcal{D}'`$) by objects $`Obj`$ ($`Obj'`$). If $`|Obj|=|Obj'|`$, then $`\mathcal{D}_{Obj}=(L,A)`$ and $`\mathcal{D}'_{Obj'}=(L',A')`$ are strongly equivalent grounded domain models.*

</div>

Since $`\mathcal{D}`$ and $`\mathcal{D}'`$ are strongly equivalent there exists mappings $`\mathcal{P}:P\rightarrow P'`$ and $`\mathcal{O}:\{\text{\textit{name}}(o)\ |\ o\in O\}\rightarrow\{\text{\textit{name}}(o')\ |\ o'\in O'\}`$ as in Definition <a href="#def:l_strong_eq" data-reference-type="ref" data-reference="def:l_strong_eq">3</a>. Also, corresponding predicates and operators have the same arity (see Definition <a href="#def:l_strong_eq" data-reference-type="ref" data-reference="def:l_strong_eq">3</a>) and hence $`\mathcal{D}`$ and $`\mathcal{D}'`$ have the same number of distinct variable symbols. With $`|Obj|=|Obj'|`$, we can derive that for each substitution mapping $`\phi`$ that maps (all) variable symbols of $`\mathcal{D}`$ to $`Obj`$ there exists a corresponding substitution mapping $`\psi`$ that maps (all) variable symbols of $`\mathcal{D}'`$ to $`Obj'`$. Therefore, we can find bijective mappings $`\mathcal{L}:L\rightarrow L'`$ and $`\mathcal{A}:\{\text{\textit{name}}(a)\ |\ a\in A\}\rightarrow\{\text{\textit{name}}(a')\ |\ a'\in A'\}`$ as in Definition <a href="#def:strong_eq" data-reference-type="ref" data-reference="def:strong_eq">1</a> such that $`\mathcal{L}((p|\phi))=(p'|\psi)`$ and $`(\mathcal{O}(name(o))|\phi)=(name(o')|\psi)`$ for all $`p\in P, o\in O`$ and all substitution mappings $`\phi`$ and $`\psi`$.

<div id="ex:running" class="example">

**Example 2** (Running example (continuing Example <a href="#ex:run" data-reference-type="ref" data-reference="ex:run">1</a>).

*We can define another domain model that concerns transporting passengers, other than the Logistics domain of Example <a href="#ex:run" data-reference-type="ref" data-reference="ex:run">1</a>, from one location to another by shuttles. The domain model includes 4 predicates: <span class="sans-serif">(at-shuttle ?Loc ?Shtl)</span>, <span class="sans-serif">(at-passenger ?Loc ?Psg)</span>, <span class="sans-serif">(in-passenger ?Psg ?Shtl)</span>, <span class="sans-serif">(in-city ?Cty ?Loc)</span> and 3 operators: <span class="sans-serif">embark(?Loc ?Psg ?Shtl)</span>, <span class="sans-serif">debark(?Loc ?Psg ?Shtl)</span>, and <span class="sans-serif">move(?Cty ?Loc1 ?Loc2 ?Shtl)</span>. We can observe that the structure of the domain model is identical to the Logistics model apart from the naming of (most of) predicates and operators. Hence, the domain models are strongly equivalent.*

</div>

## Beyond Classical STRIPS Planning

The introduced concept of *strong equivalence* can be straightforwardly extended to more expressive domain models in which planning operators are defined by considering more sets of predicates that we defined as *extended planning operators* (see Section <a href="#sec:back" data-reference-type="ref" data-reference="sec:back">3</a>). To give some examples, we might consider *negative preconditions*, *action cost*, or *durative actions* in which preconditions and effects are distinguished by a relative time of their occurrence (for details, see the description of durative actions in PDDL2.1 (Fox and Long 2003)). Those language features are commonly used in realistic applications of planning.

The definition of structural equivalence for extended operators is done in analogy to Definition <a href="#def:l_strong_eq" data-reference-type="ref" data-reference="def:l_strong_eq">3</a>. For strong equivalence, we additionally require that the attributes of “matched” operators are equal.

<div id="def:l_ext_strong_eq" class="definition">

**Definition 5**. *Let $`\mathcal{D}=(P,O)`$ and $`\mathcal{D}'=(P',O')`$ be lifted domain models, where $`O`$ and $`O'`$ are sets of extended planning operators. If there exist bijective mappings $`\mathcal{P}:\{sym(p)\ |\ p\in P\}\rightarrow \{sym(p')\ |\ p'\in P'\}`$ and $`\mathcal{O}:\{\text{\textit{name}}(o)\ |\ o\in O\}\rightarrow\{\text{\textit{name}}(o')\ |\ o'\in O'\}`$ such that*

- *for each $`p\in P`$, $`arity(p)=arity(\mathcal{P}(p))`$*

- *for each $`o\in O`$, $`arity(\text{\textit{name}}(o))=arity(\mathcal{O}(\text{\textit{name}}(o)))`$, if $`\text{\textit{name}}(o')=\mathcal{O}(\text{\textit{name(o)}})`$, then $`Z^i(o')=\{(\mathcal{P}(sym(p))(pars(p))|\chi^o)\ |\ p\in Z^i(o)\} (1\leq i\leq n`$) holds for some bijective substitution mapping $`\chi^o: pars(o)\rightarrow pars(o')`$*

*then $`\mathcal{D}`$ and $`\mathcal{D}'`$ are ***structurally equivalent***. If for each $`o\in O`$ there exists its structurally equivalent counterpart $`o'\in O'`$ (as above) it holds that $`\text{\textit{attr}}_j(o')=\text{\textit{attr}}_j(o) (1\leq j\leq m)`$, then we say that $`\mathcal{D}`$ and $`\mathcal{D}'`$ are ***strongly equivalent****

</div>

The definition of extended LDMG (ELDMG) is analogous to Definition <a href="#def:ldmg" data-reference-type="ref" data-reference="def:ldmg">4</a>.

<div id="def:ldmg_ext" class="definition">

**Definition 6**. *Let $`\mathcal{D}=(P,O)`$ be a lifted domain model, where $`O`$ is a set of extended planning operators. We assume, without loss of generality, that all variable symbols in the arguments of the predicates from $`P`$ and the operators from $`O`$ are distinct. We say that $`\mathcal{G}=(V,E_1,\dots,E_n)`$ is a ***Extended Lifted Domain Model Graph (ELDMG)*** of $`\mathcal{D}`$, where $`V=P\cup\{\text{\textit{name}}(o)\ |\ o\in O\}`$ is a set of vertices, $`E_i=\{(\text{\textit{name}}(o),\Theta^{o}_p,p)\ |\ (p|\Theta^{o}_p)\in Z^i(o), o\in O, p\in P, \Theta^{o}_{p}:pars(p)\rightarrow pars(o) \}`$ with $`1\leq i\leq n`$ are sets of labelled directed edges.*

</div>

Determining the structural equivalence of domain models with extended planning operators can be reduced to the problem of determining whether their ELDMGs are isomorphic. Thus, we can extend Theorem <a href="#thm:l_seq" data-reference-type="ref" data-reference="thm:l_seq">2</a> by considering extended planning operators. For strong equivalence, we have to ensure that all attributes of “matched” operators are equal.

<div id="thm:e_l_seq" class="theorem">

**Theorem 4**. *Let $`\mathcal{D}=(P,O)`$ and $`\mathcal{D}'=(P',O')`$ be lifted domain models, where $`O`$ and $`O'`$ are sets of extended planning operators such that all variable symbols defined in the arguments of the predicates from $`P`$ and $`P'`$ and the operators from $`O`$ and $`O'`$ are distinct. Let $`\mathcal{G}=(V,E_1,\dots,E_n)`$ and $`\mathcal{G}'=(V',E'_1,\dots,E'_n)`$ be ELDMGs of $`\mathcal{D}`$ and $`\mathcal{D}'`$, respectively. $`\mathcal{D}`$ and $`\mathcal{D}'`$ are structurally equivalent if and only if $`\mathcal{G}`$ and $`\mathcal{G}'`$ are isomorphic with a bijective mapping $`\xi:V\rightarrow V'`$ such that for each $`x\in V: arity(x)=arity(\xi(x))`$. $`\mathcal{D}`$ and $`\mathcal{D}'`$ are strongly equivalent if and only if they are structurally equivalent and for each $`o\in O`$ and $`o'\in O'`$ such that $`\text{\textit{name}}(o')=\xi(\text{\textit{name}}(o))`$ it is the case that $`\text{\textit{attr}}_j(o')=\text{\textit{attr}}_j(o), 1\leq j\leq m`$.*

</div>

The claim directly follows from the proof of Theorem <a href="#thm:l_seq" data-reference-type="ref" data-reference="thm:l_seq">2</a>, since it can be generalised for more sets of predicates and sets of edges, and from Definition <a href="#def:l_ext_strong_eq" data-reference-type="ref" data-reference="def:l_ext_strong_eq">5</a> (equality of corresponding attributes).

We would like to note that attributes such as action cost or duration can be expressed (and often are) by lifted function symbols specified by their unique name and a set of variable symbols (parameters), analogously to predicates in the lifted STRIPS representation. Hence, we can represent these function symbols as vertices in ELDMGs and introduce corresponding types of edges (e.g. “cost” edges or “duration” edges) to connect operators with these vertices and directly leverage Theorem <a href="#thm:e_l_seq" data-reference-type="ref" data-reference="thm:e_l_seq">4</a> to determine strong equivalence. Note that such an approach may not be applicable if action cost or duration (or any other attribute) is specified by arithmetic expressions involving combinations of multiple function symbols and/or constants.

In cases where a domain model contains operators having both numeric and functional cost (or duration), we can consider both attributes and “cost” (or “duration”) edges. For an operator with a numeric cost (or duration), we set the attribute to the corresponding value. For an operator with a functional cost (or duration), we include the corresponding “cost” (or “duration“) edge while setting the cost (or duration) attribute to zero.

In cases where a domain model contains both durative actions and STRIPS operators, we need to consider both types of operators as extended operators with all predicate sets and attributes as for durative actions. We can map preconditions, delete, and add effects of a STRIPS operator to “at start” preconditions, “at start” delete, and “at end” add effects, respectively, of an extended operator, while having a duration attribute set to zero.

<div id="ex:running_temporal" class="example">

**Example 3**. *Let us recall both logistics domain models from Example <a href="#ex:running" data-reference-type="ref" data-reference="ex:running">2</a>. Now, we assume that the operators <span class="sans-serif">load(?Loc ?Pkg ?Truck)</span>, <span class="sans-serif">unload(?Loc ?Pkg ?Truck)</span>, and <span class="sans-serif">move(?Cty ?Loc1 ?Loc2 ?Truck)</span> are temporal (according to PDDL 2.1 semantics) such that durations of loading and unloading are constant while duration of the <span class="sans-serif">move</span> operator is represented by a numeric fluent <span class="sans-serif">(distance ?Loc1 ?Loc2)</span>. Analogously, we can define temporal operators <span class="sans-serif">embark(?Loc ?Psg ?Shtl)</span>, <span class="sans-serif">debark(?Loc ?Psg ?Shtl)</span>, and <span class="sans-serif">move(?Cty ?Loc1 ?Loc2 ?Shtl)</span> for the other model with durations of <span class="sans-serif">embark</span> and <span class="sans-serif">debark</span> being constant and duration of the <span class="sans-serif">move</span> operator represented by a numeric fluent <span class="sans-serif">(distance ?Loc1 ?Loc2)</span>. Both models (with temporal operators) can be strongly equivalent as they differ only in naming if and only if the durations for loading/unloading are the same as for embarking/debarking. If, for instance, embarking/debarking is faster than loading/unloading packages, then the models are not strongly equivalent but are structurally equivalent.*

</div>

# Domain Model Similarity

The notions of *structural and strong equivalence* that were introduced in the previous section are important building blocks for quantifying how similar two domain models are. In particular, *domain model similarity* enumerates how many manipulations (adding/modifying an element in either of the models) are needed to make the models strongly equivalent. This notion carries both syntactical and semantical meanings: on the syntactical side, it quantifies the modifications needed to perfectly align two models. On the semantical side, an analysis of the changes needed can shed some light into the ability of the models to generate similar sets of solutions.

In principle, we build upon the theoretical results in the previous section that reduce the problem of determining structural equivalence of two domain models into the problem of determining whether (E)LDMGs of these domain models are isomorphic. Then, *domain model similarity* can be measured by a variant of *edit distance* of (E)LDMGs as we present in this section.

Initially, we define the notion of *submodel* that describes the relation between (extended) domain models based on the subgraph relation between their (E)LDMGs.

<div id="def:submodel" class="definition">

**Definition 7**. *Let $`\mathcal{D}`$ and $`\mathcal{D}'`$ be (extended) domain models. We say that $`\mathcal{D}'`$ is a ***submodel*** of $`\mathcal{D}`$ if the (E)LDMG of $`\mathcal{D}'`$ is a subgraph of the (E)LDMG of $`\mathcal{D}`$. We say that an (extended) domain model $`\mathcal{D}''`$ is a ***strongly (structurally) equivalent submodel*** of $`\mathcal{D}`$ if $`\mathcal{D}''`$ is strongly (structurally) equivalent with $`\mathcal{D}'`$ (being a submodel of $`\mathcal{D}`$).*

</div>

Often, (extended) domain models share the same structure only partially, hence, they share common structurally (strongly) equivalent submodels.

<div id="def:common_submodels" class="definition">

**Definition 8**. *Let $`\mathcal{D}_1`$ and $`\mathcal{D}_2`$ be (extended) domain models. We say that submodels $`\mathcal{D}'_1`$ and $`\mathcal{D}'_2`$ of $`\mathcal{D}_1`$ and $`\mathcal{D}_2`$, respectively, are ***common strongly (structurally) equivalent submodels*** of $`\mathcal{D}_1`$ and $`\mathcal{D}_2`$ if and only if $`\mathcal{D}'_1`$ and $`\mathcal{D}'_2`$ are strongly equivalent.*

</div>

The following proposition makes the connection between common structurally equivalent submodels and common isomorphic subgraphs of models’ respective (E)LDMGs.

<div id="prop:common_submodels" class="proposition">

**Proposition 1**. *Let $`\mathcal{D}'_1`$ and $`\mathcal{D}'_2`$ be submodels of (extended) domain models $`\mathcal{D}_1`$ and $`\mathcal{D}_2`$, respectively. It holds that $`\mathcal{D}'_1`$ and $`\mathcal{D}'_2`$ are common structurally equivalent submodels of $`\mathcal{D}_1`$ and $`\mathcal{D}_2`$ if and only if the (E)LDMG of $`\mathcal{D}'_1`$ and the (E)LDMG of $`\mathcal{D}'_2`$ are common isomorphic subgraphs of the (E)LDMGs of $`\mathcal{D}_1`$ and $`\mathcal{D}_2`$, respectively.*

</div>

The claim of the proposition is directly implied from the definition of common isomorphic subgraphs (see the Background Section) and Theorems <a href="#thm:l_seq" data-reference-type="ref" data-reference="thm:l_seq">2</a> and <a href="#thm:e_l_seq" data-reference-type="ref" data-reference="thm:e_l_seq">4</a>.

We can generalise the notion of *common structurally equivalent submodels* for multiple domain models. The key idea is to identify a *common core*, i.e., submodels of the models such that every two submodels are structurally equivalent. Note that we can straightforwardly extend Proposition <a href="#prop:common_submodels" data-reference-type="ref" data-reference="prop:common_submodels">1</a> such that it applies to multiple submodels.

<div id="def:common_core" class="definition">

**Definition 9**. *Let $`\mathcal{D}_1,\mathcal{D}_2,\dots,\mathcal{D}_n`$ be (extended) domain models. We say that submodels $`\mathcal{D}'_1,\mathcal{D}'_2,\dots\mathcal{D}'_n`$ of $`\mathcal{D}_1,\mathcal{D}_2,\dots,\mathcal{D}_n`$, respectively, are a ***common core*** for $`\mathcal{D}_1,\mathcal{D}_2,\dots,\mathcal{D}_n`$ if and only if $`\mathcal{D}'_i`$ and $`\mathcal{D}'_j`$, for all $`1\leq i,j\leq n`$, are structurally equivalent.*

</div>

The next definition connects our variant of the edit distance of graphs and the distance of domain models. In the case of lifted domain models (or extended domain models without attributes), the notion of *graph edit distance* corresponds with the notion of *distance of domain models*.

<div id="def:distance" class="definition">

**Definition 10**. *Let $`\mathcal{D}_1`$ and $`\mathcal{D}_2`$ be domain models and $`\mathcal{G}_1`$ and $`\mathcal{G}_2`$ be their LDMGs, respectively. We define a $`\text{\textit{dist}}`$ function representing the ***distance*** between $`\mathcal{D}_1`$ and $`\mathcal{D}_2`$ as $`\text{\textit{dist}}(\mathcal{D}_1,\mathcal{D}_2)=\text{\textit{dist}}(\mathcal{G}_1,\mathcal{G}_2)`$.*

</div>

The notion of distance between two lifted domain models is determined through the concept of *elementary operations* that will be defined later for extended domains, and will correspond to the (minimum) number of modifications needed by these two models to make them strongly equivalent. That corresponds to adding vertices and edges to the LDMGs of these two models.

We would like to emphasise that we do not explicitly distinguish operator and predicate nodes. We can observe that an operator has to have at least one add or delete effect and hence the corresponding vertex in the underlying LDMG has to have at least one outgoing “del” or “add” edge. Note, again, that we assume that all operators are well defined. On the other hand, each predicate node has no outgoing edge.

<div id="ex:running2" class="example">

**Example 4** (Example 1 cont’d). *Let us simplify the model introduced in Example <a href="#ex:running" data-reference-type="ref" data-reference="ex:running">2</a> by removing the <span class="sans-serif">(in-city ?Cty ?Loc)</span> predicate. The simplified model is a submodel of the original one. Now, let us add a macro-operator <span class="sans-serif">move-load(?Pkg ?Truck ?Loc1 ?Loc2 ?Cty)</span> encapsulating the sequence of <span class="sans-serif">move</span> and <span class="sans-serif">load</span> operators into the simplified model. The simplified model is a submodel of the “macro” model. Finally, we can compare the “macro” Logistics model with the “passenger” model from Example <a href="#ex:running" data-reference-type="ref" data-reference="ex:running">2</a>. The models are not strongly equivalent. We can, on the other hand, find their maximum common strongly equivalent submodels, i.e., the simplified Logistic model and the “passenger” model which is simplified by removing <span class="sans-serif">(in-city ?Cty ?Loc)</span>.*

</div>

For more expressive domain models (as described in Section <a href="#sec:strong_equivalence_non_classical" data-reference-type="ref" data-reference="sec:strong_equivalence_non_classical">4.2</a>), the above concepts of domain model similarity can be straightforwardly extended for models in which operators do not contain attributes. The existence of attributes, however, affects the notion of distance (of domain models) as it does not only depend on our variant of edit distance between ELDMGs, but also on the equality of attributes of “matched” operators.

In contrast to Definition <a href="#def:distance" data-reference-type="ref" data-reference="def:distance">10</a>, we have to take into account differences in attributes and, hence, the graph edit distance of ELDMGs is not necessarily equal to the distance of the extended domain models (with attributes). The distance between extended domain models, formally defined as follows, has to take into account both common structurally equivalent submodels and (in)equal attributes of corresponding operators. Note that for the sake of clarity, we will abuse the notation by considering the (bijective) mapping between operators rather than operator names (and parameters) as in Definition <a href="#def:l_ext_strong_eq" data-reference-type="ref" data-reference="def:l_ext_strong_eq">5</a>.

<div id="def:distance_extended" class="definition">

**Definition 11**. *Let $`\mathcal{D}_1`$ and $`\mathcal{D}_2`$ be extended domain models and $`\mathcal{G}_1`$ and $`\mathcal{G}_2`$ be their ELDMGs, respectively. Let $`\mathcal{D}'_1`$ and $`\mathcal{D}'_2`$ be common structurally equivalent submodels of $`\mathcal{D}_1`$ and $`\mathcal{D}_2`$, and $`\mathcal{G}'_1`$ and $`\mathcal{G}'_2`$ be their ELDMGs, respectively, with $`\xi`$ as the bijective mapping from vertices of $`\mathcal{G}'_1`$ to vertices of $`\mathcal{G}'_2`$ making $`\mathcal{G}'_1`$ and $`\mathcal{G}'_2`$ isomorphic. We define a function $`\text{\textit{diff}}`$ such as $`\text{\textit{diff}}(D_1,D_2,D'_1,D'_2)=\text{\textit{dist}}(\mathcal{G}'_1,\mathcal{G}'_2)+|\{(o,attr_i)\ |\ o \text{ defined in } D_1, attr_i(o)\neq attr(\xi(o))\}|`$. Then, we define a $`\text{\textit{dist}}`$ function representing the ***distance*** between $`\mathcal{D}_1`$ and $`\mathcal{D}_2`$ as $`\text{\textit{dist}}(\mathcal{D}_1,\mathcal{D}_2)`$ being the minimum of $`\text{\textit{diff}}(D_1,D_2,D'_1,D'_2)`$ with $`D'_1,D'_2`$ being common structurally equivalent submodels of $`D_1,D_2`$.*

</div>

The notion of distance between two (extended) lifted domain models determines a minimum number of *elementary operations* to modify these two models to make them strongly equivalent. That corresponds to adding vertices and edges to the (E)LDMGs of these two models. A single elementary operation performed on either model reduces the distance between the models by one.

<div id="def:elementary_operations" class="definition">

**Definition 12**. *Let $`\mathcal{D}=(P,O)`$ be an (extended) lifted domain model and $`\mathcal{G}=(V,E_1,E_2,\dots,E_n)`$ its ELDMG, and let $`\mathcal{D}'=(P',O')`$ be another (extended) lifted domain model and $`\mathcal{G'}=(V',E'_1,E'_2,\dots,E'_n)`$ its ELDMG. We define the following **elementary operations** over $`\mathcal{D}`$ and $`\mathcal{G}`$ (resp. $`\mathcal{D}'`$ and $`\mathcal{G'}`$) such that for $`\mathcal{D}''`$, the resulting model after performing a single elementary operation, it is the case that $`dist(\mathcal{D}'',\mathcal{D}')=dist(\mathcal{D},\mathcal{D}')-1`$ (resp. $`dist(\mathcal{D},\mathcal{D}'')=dist(\mathcal{D},\mathcal{D}')-1`$):*

1.  *Add $`o`$ into $`O`$ iff $`o`$ is added into $`V`$ and $`(o,p)`$ is added into $`E_i`$ for some $`p`$ and $`i`$ (resp. add $`o'`$ into $`O'`$ iff $`o'`$ is added into $`V'`$ and $`(o',p')`$ is added into $`E'_i`$ for some $`p'`$ and $`i`$).*

2.  *Add $`p`$ into $`P`$ iff $`p`$ is added into $`V`$ and no edge from $`p`$ is added to $`E_i`$ for any $`i`$ (resp. add $`p'`$ into $`P'`$ iff $`p'`$ is added into $`V'`$ and no edge from $`p'`$ is added to $`E'_i`$ for any $`i`$).*

3.  *Add $`p`$ into $`Z^i(o)`$ iff $`(o,p)`$ is added into $`E_i`$ (resp. add $`p'`$ into $`Z'^i(o')`$ iff $`(o',p')`$ is added into $`E'_i`$).*

4.  *Remove $`p`$ from $`Z^i(o)`$ iff $`(o,p)`$ is removed from $`E_i`$ (resp. remove $`p'`$ from $`Z'^i(o')`$ iff $`(o',p')`$ is removed from $`E'_i`$).*

5.  *Set $`attr(o)`$ ($`o\in O`$) to $`attr(\xi(o))`$ (resp. $`attr(o')`$ ($`o'\in O'`$) to $`attr(\xi(o'))`$), where $`\xi`$ is a bijective mapping from the vertices of $`\mathcal{G}`$ to the vertices of $`\mathcal{G}'`$ (resp. from the vertices of $`\mathcal{G'}`$ to the vertices of $`\mathcal{G}`$).*

</div>

We would like to emphasise that we do not explicitly distinguish operator and predicate nodes. We can observe that an operator has to have at least one add or delete effect and hence the corresponding vertex in the underlying ELDMG has to have at least one outgoing edge. Note, again, that we assume that all operators are well defined. On the other hand, each predicate node has no outgoing edge.

The problem of *domain model similarity* is to find the minimum number of elementary operations such that the models become strongly equivalent.

<div id="def:similarity" class="definition">

**Definition 13**. *Let $`\mathcal{D}_1`$ and $`\mathcal{D}_2`$ be (extended) lifted domain models. The **domain model similarity problem** is to find a minimum number of elementary operations (over $`\mathcal{D}_1`$ and $`\mathcal{D}_2`$) such that the resulting models after performing the elementary operations are strongly equivalent.*

</div>

It is known that the problem of graph edit distance is NP-hard (Zeng et al. 2009). Due to the specific structure of (E)LDMGs, again, the question of whether determining the distance between domain models is NP-hard or easier (in P) is still open.

# Comparing Domain Models via ASP

In this section, we describe our approach based on Answer Set Programming (ASP): following the previous organization, we first present the approach on classical STRIPS domains, then on extended domains including, e.g., durative actions, in two separate subsections.

## ASP-based comparison on classical domains

<div class="algorithm">

$`\Pi := \mathit{preprocessing}(\mathcal{G}_1, \mathcal{G}_2)`$<span id="alg:ln:preprocessing'" data-label="alg:ln:preprocessing'"></span>

$`\Pi_f := \Pi \cup \Pi'\cup \Pi''`$ $`A := \mathit{ASPSolver}(\Pi_f)`$<span id="alg:ln:solver" data-label="alg:ln:solver"></span> $`\mathit{ProcessSolution}(A)`$ <span id="alg:ln:output" data-label="alg:ln:output"></span>

</div>

<div class="algorithm">

<span id="alg:ln:start'" data-label="alg:ln:start'"></span>

</div>

Following the theory presented in previous sections, we implemented the ASP-based approach depicted in Algorithm <a href="#alg:dur" data-reference-type="ref" data-reference="alg:dur">[alg:dur]</a>. The algorithm can also work with extended domains including durative actions and action costs which will be presented in the next subsection. The algorithm receives two LDMGs (referred to as $`\mathcal{G}_1`$ and $`\mathcal{G}_2`$) and a Boolean variable (referred to as $`\mathit{Preprocessing}`$) as input, and prints $`\mathit{dist}(\mathcal{G}_1,\mathcal{G}_2)`$, i.e., the minimum number of elementary operations to the graphs to make them isomorphic as output. In the following, we assume that the number of vertices representing an operator (resp. a predicate) of $`\mathcal{G}_1`$ is less than or equal to the number of vertices representing an operator (resp. a predicate) of $`\mathcal{G}_2`$, and we perform the elementary operations only on $`\mathcal{G}_1`$. The idea of the algorithm is to $`(i)`$ first create an ASP program $`\Pi`$ starting from the input graphs, by either using the function at line <a href="#alg:ln:preprocessing&#39;" data-reference-type="ref" data-reference="alg:ln:preprocessing&#39;">[alg:ln:preprocessing']</a> or <a href="#alg:ln:nopreprocessing&#39;" data-reference-type="ref" data-reference="alg:ln:nopreprocessing&#39;">[alg:ln:nopreprocessing']</a> depending on the value of $`\mathit{Preprocessing}`$, then $`(ii)`$ $`\Pi`$ is extended with an ASP program used to compute the distance between $`\mathcal{G}_1`$ and $`\mathcal{G}_2`$, and an ASP solver is used to compute an (optimal) answer set of $`\Pi`$. Finally, $`(iii)`$ such an answer set is processed to produce human-readable instructions of the elementary operations needed to make the two graphs isomorphic. Steps $`(i)`$-$`(iii)`$ are described in the following, first for the case in which the value of the variable $`Preprocessing`$ is false, then for true. Finally, note that ASP solvers already permit enumerating all (optimal) answer sets. Therefore, Algorithm <a href="#alg:dur" data-reference-type="ref" data-reference="alg:dur">[alg:dur]</a> can be easily extended to deal with the generation of multiple solutions by applying line <a href="#alg:ln:output" data-reference-type="ref" data-reference="alg:ln:output">[alg:ln:output]</a> to each computed answer set.

#### Preprocessing disabled

The ASP program for step $`(i)`$ operates on atoms over the predicates $`\mathit{ver}`$, $`\mathit{edge}`$, and $`\mathit{map}`$, as follows:

- $`\mathit{ver}`$($`\mathit{id}`$, $`\mathit{status},`$ $`\mathit{graph},`$ $`\mathit{name},`$ $`\mathit{type},`$ $`\mathit{parameters},`$ $`\mathit{changes}`$) denotes the vertices of the input graphs, where $`\mathit{id}`$ is a unique identifier of the vertex, $`\mathit{status}`$ indicates if the vertex was in the input graph ($`\mathit{orig}`$) or if it must be added ($`\mathit{add}`$), $`\mathit{graph}`$ indicates the graph of the vertex (between $`\mathcal{G}_1`$ and $`\mathcal{G}_2`$), $`\mathit{name}`$ is the name of the vertex, $`\mathit{type}`$ indicates if the vertex is a predicate or an operator, $`\mathit{parameters}`$ is a string representing the parameters of the predicate, and $`\mathit{changes}`$ indicates if (and how) the parameters of the vertex must be changed for a correct match.

- $`\mathit{edge}`$($`\mathit{status}`$, $`\mathit{graph}`$, $`\mathit{id\_ver1}`$, $`\mathit{id\_ver2}`$, $`\mathit{type}`$, $`\mathit{label}`$) denotes the edges of the input graphs, where $`\mathit{status}`$ and $`\mathit{graph}`$ are as the ones of $`\mathit{ver}`$, $`\mathit{id\_ver1}`$ and $`\mathit{id\_ver2}`$ are the identifiers of the vertices connected by the edges, $`\mathit{type}`$ indicates if the edge is in $`E_{pre}`$, $`E_{del}`$, or $`E_{add}`$, respectively, and $`\mathit{label}`$ is the label of the edge.

- $`\mathit{map}`$($`\mathit{id\_ver1}`$,$`\mathit{id\_ver2}`$,$`\mathit{params1}`$,$`\mathit{params2}`$) denotes the mapping from vertices of the different graphs, where $`\mathit{id\_ver1}`$ and $`\mathit{id\_ver2}`$ belong to $`\mathcal{G}_2`$ and $`\mathcal{G}_1`$, respectively, whereas $`\mathit{params1}`$ and $`\mathit{params2}`$ denote the parameters of the two matched vertices, respectively.

Since the value of $`\mathit{Preprocessing}`$ is false, the function $`\mathit{nopreprocessing}(\mathcal{G}_1, \mathcal{G}_2)`$ at line <a href="#alg:ln:nopreprocessing&#39;" data-reference-type="ref" data-reference="alg:ln:nopreprocessing&#39;">[alg:ln:nopreprocessing']</a> of Algorithm <a href="#alg:dur" data-reference-type="ref" data-reference="alg:dur">[alg:dur]</a> for classical STRIPS domains is invoked, and creates the following rules:

1.  $`\mathit{ver}`$($`\mathit{id}`$,$`\mathit{orig}`$,$`\mathit{gr}_i`$,$`\mathit{name}`$,$`\mathit{t}`$,$`"\mathit{x_1,\ldots,x_k}"`$,$`"\mathit{x_1,\ldots,x_k}"`$).\
    for each vertex $`\mathit{name}(x_1, \ldots, x_k)`$ in $`\mathcal{G}_i (i \in \{1,2\})`$ representing a vertex of type $`\mathit{t}`$, where $`\mathit{t}`$ is $`\mathit{predicate}`$ or $`\mathit{operator}`$, and $`\mathit{id}`$ is an identifier of the vertex;

2.  $`\mathit{edge}`$($`\mathit{orig}`$,$`\mathit{gr}_i`$,$`\mathit{v_1}`$,$`\mathit{v_2}`$,$`\mathit{x}`$,$`\mathit{label}`$).\
    for each edge $`(v_1, v_2)`$ in $`E_{\mathit{x}} (`$with $`x \in \{\mathit{pre}, \mathit{del}, \mathit{add}\})`$ of the graph $`\mathcal{G}_i (`$with $`i \in \{1,2\})`$, where $`\mathit{label}`$ is the label of the edge;

3.  $`\{\mathit{ver}`$($`\mathit{id}`$,$`\mathit{add}`$,$`\mathit{gr}_1`$,$`\mathit{name}`$,$`\mathit{t}`$,$`"\mathit{x_1,\ldots,x_k}"`$,$`"\mathit{x_1,\ldots,x_k}"`$)}.\
    for each vertex $`name(x_1, \ldots, x_k)`$ in $`\mathcal{G}_2`$ of type $`\mathit{t}`$, such that there is no corresponding vertex $`name(x_1, \ldots, x_k)`$ of type $`\mathit{t}`$ in $`\mathcal{G}_1`$; i.e., $`G_1`$ contains no vertex with the same name, type, and ordered parameter representation. This condition only avoids generating a duplicate vertex-insertion candidate;

4.  $`\mathit{\{elementToElement}`$($`"\mathit{x_1,\ldots,x_k}"`$,$`"\mathit{y_1,\ldots,y_z}"`$,$`\mathit{t}`$)}.\
    for each mapping of terms/operators of type $`\mathit{t}`$ with the set of the parameters $`\mathit{x_1,\ldots,x_k}`$ different from the set of the parameters $`\mathit{y_1,\ldots,y_z}`$.

In particular, rules of type 4 are needed for the solver to create new added vertices with the correct types and terms, and to generate explicitly all the possible mappings for all terms/operator combinations; then, it is left to the solver to guess the combination.

The program $`\Pi`$ produced before is combined with another ASP encoding $`\Pi'`$ in line <a href="#alg:ln:extrension" data-reference-type="ref" data-reference="alg:ln:extrension">[alg:ln:extrension]</a> (step $`(ii)`$), which is described next (note that $`\Pi''`$ is empty since we are dealing with classical STRIPS domains). In particular, $`\Pi'`$ is made of the following rules ($`r_1`$–$`r_{11}`$):

<div class="asp">

map(ID1,ID2,N1,N2):ver(ID2,\_,$`gr_1`$,\_,T,P,N1) = 1 :- ver(ID1,\_,$`gr_2`$,\_,T,P,N2). :- ver(ID,\_,$`gr_1`$,\_,\_,\_,\_), \#countX: map(X,ID,\_,\_) != 1. :- \#sum1,ID: ver(ID,\_,$`gr_2`$,\_,\_,\_,\_); -1,ID: ver(ID,\_,$`gr_1`$,\_,\_,\_,\_) != 0. edge(add,$`gr_1`$,X2,X4,L,R) :- map(X1,X2,\_,\_), map(X3,X4,\_,\_), edge(orig,$`gr_2`$,X1,X3,L,R), not edge(orig,$`gr_1`$,X2,X4,L,R). edge(del,$`gr_1`$,X2,X4,L,R) :- map(X1,X2,\_,\_), map(X3,X4,\_,\_), edge(orig,$`gr_1`$,X2,X4,L,R), not edge(orig,$`gr_2`$,X1,X3,L,R). ver(ID1,orig,$`gr_1`$,NAME,T,P1,(P1, P2)) :- ver(ID1,orig,$`gr_1`$,NAME,T,P2,\_), elementToElement(P2,P1,T). :  ver(ID,orig,G,\_,\_,\_,N1), ver(ID,orig,G,\_,\_,\_,N2), N1 != N2. \[1@1,ID\] :  elementToElement(P2,P1,T). \[1@1,P2,P1,T\] :  ver(ID,add,G,\_,\_,\_,\_). \[1@2,ID,G\] :  edge(add,G,N1,N2,L,R). \[1@2,G,N1,N2,L,R\] :  edge(del,G,N1,N2,L,R). \[1@2,G,N1,N2,L,R\]

</div>

Rules $`r_1`$ and $`r_2`$ associate each vertex of $`\mathcal{G}_2`$ to exactly one vertex of the same type of $`\mathcal{G}_1`$. Rule $`r_3`$ ensures that the number of vertices of the two graphs is the same. Rules $`r_4`$ and $`r_5`$ generate the edge modifications required by the mapping: $`r_4`$ introduces edges to be added to $`\mathcal{G}_1`$, while $`r_5`$ identifies edges to be removed from $`\mathcal{G}_1`$. Rule $`r_6`$ is needed to change the parameters to the original vertices. Finally, weak constraints $`r_7`$, $`r_8`$, $`r_9`$, $`r_{10}`$, and $`r_{11}`$ minimise the number of vertices with different parameters, the number of mappings between elements, the number of added vertices, the number of added edges, and the number of removed edges, respectively. Observe that weak constraints $`r_9`$, $`r_{10}`$, $`r_{11}`$ have a higher priority level than $`r_7`$ and $`r_8`$, that is, preserving the same number of vertices and edges has a higher priority.

An ASP solver is then executed at line <a href="#alg:ln:solver" data-reference-type="ref" data-reference="alg:ln:solver">[alg:ln:solver]</a> of Algorithm <a href="#alg:dur" data-reference-type="ref" data-reference="alg:dur">[alg:dur]</a> on the resulting program, and produces the (optimal) solution $`A`$.

The final step of our algorithm is presented in Algorithm <a href="#alg:output" data-reference-type="ref" data-reference="alg:output">[alg:output]</a>, where $`ProcessSolution(A)`$ is presented. It takes as input an (optimal) answer set, which is processed to produce human-readable instructions of the elementary operations needed to make the two graphs isomorphic (lines <a href="#alg:ln:start_ver" data-reference-type="ref" data-reference="alg:ln:start_ver">[alg:ln:start_ver]</a>–<a href="#alg:ln:end_ver" data-reference-type="ref" data-reference="alg:ln:end_ver">[alg:ln:end_ver]</a> and <a href="#alg:ln:start_map" data-reference-type="ref" data-reference="alg:ln:start_map">[alg:ln:start_map]</a>–<a href="#alg:ln:end_map" data-reference-type="ref" data-reference="alg:ln:end_map">[alg:ln:end_map]</a> with the mapping only on vertexes: Given we are considering classical STRIPS domains, including negative preconditions, lines <a href="#alg:ln:start_durative" data-reference-type="ref" data-reference="alg:ln:start_durative">[alg:ln:start_durative]</a>–<a href="#alg:ln:end_durative" data-reference-type="ref" data-reference="alg:ln:end_durative">[alg:ln:end_durative]</a> and <a href="#alg:ln:start_map_v" data-reference-type="ref" data-reference="alg:ln:start_map_v">[alg:ln:start_map_v]</a>–<a href="#alg:ln:end_map_v" data-reference-type="ref" data-reference="alg:ln:end_map_v">[alg:ln:end_map_v]</a> will never be executed.)

Note that in Algorithm <a href="#alg:output" data-reference-type="ref" data-reference="alg:output">[alg:output]</a>, text in *italics* denotes the literal text generated in the human-readable report. Expressions enclosed in \[\[...\]\] denote placeholders that are instantiated with the corresponding values extracted from the answer set $`A`$.

#### Preprocessing enabled

If, instead, the value of the input variable $`\mathit{Preprocessing}`$ is true, the function $`\mathit{preprocessing}(\mathcal{G}_1, \mathcal{G}_2)`$ at line <a href="#alg:ln:preprocessing&#39;" data-reference-type="ref" data-reference="alg:ln:preprocessing&#39;">[alg:ln:preprocessing']</a> of Algorithm <a href="#alg:dur" data-reference-type="ref" data-reference="alg:dur">[alg:dur]</a> for classical STRIPS domains is invoked. In step $`(i)`$ it creates a program $`\Pi`$ made of rules of type 1-3, while rules of type 4 are substituted by:

1.  $`\{\mathit{ver}(`$$`\mathit{id}`$,$`\mathit{orig}`$,$`\mathit{gr}_1`$,$`\mathit{name}`$,$`\mathit{t}`$,$`"\mathit{y_1,\ldots,y_z}"`$,$`("\mathit{y_1,\ldots,y_z}","\mathit{x_1,\ldots,x_k}"))`$}.\
    for each vertex $`name(x_1, \ldots, x_k)`$ in $`\mathcal{G}_1`$ of type $`\mathit{t}`$ and each vertex $`name(y_1,\ldots,y_z)`$ in $`\mathcal{G}_{2}`$ of type $`\mathit{t}`$ having a different parameter representation. The sixth argument is the target parameter representation, so that the candidate can be selected by $`r_1`$, while the last argument records the target and original representations, as in $`r_6`$.

In practice, rules of type 4’ allow generating only the meaningful combinations of vertices and terms in a graph via imperative programming by iterating on the meaningful mapping of terms/operators. These combinations are added as choice rules and can be selected by the solver as alternative parameter representations of original vertices.

Further, $`\Pi'`$ is made of the rules reported in Listing <a href="#fig:encoding" data-reference-type="ref" data-reference="fig:encoding">[fig:encoding]</a>, without considering the ones containing the atom $`\mathit{elementToElement}(\cdot)`$, i.e., rules $`r_6`$ and $`r_8`$, since they are no longer needed. Finally, the last step proceeds as in the case where $`\mathit{Preprocessing}`$ is false.

We now establish the correspondence between the answer sets of $`\Pi\cup\Pi'`$ and the transformations represented by the encoding. Since the weak constraints use two priority levels, we state the optimisation criterion explicitly.

<div id="prop:main" class="proposition">

**Proposition 2**. *For either value of $`\mathit{Preprocessing}`$, the answer sets of $`\Pi\cup\Pi'`$ encode exactly the transformations of $`\mathcal{G}_1`$ that make it isomorphic to $`\mathcal{G}_2`$. Moreover, its optimal answer sets encode exactly the transformations that lexicographically minimise the number of structural changes and then the cost of parameter remappings.*

</div>

We first show that $`\Pi \cup \Pi'`$ makes available every vertex candidate that may be selected by $`r_1`$. Rules of type 3 generate a vertex-insertion candidate for every vertex of $`\mathcal{G}_2`$ that is not already represented in $`\mathcal{G}_1`$. Consider now an original vertex of $`\mathcal{G}_1`$ and a vertex of $`\mathcal{G}_2`$ of the same type. If their parameter representations coincide, the original fact generated by rule type 1 is already available to $`r_1`$. Otherwise, we distinguish two cases:

- when preprocessing is disabled, a rule of type 4 makes the corresponding atom of the form $`\mathit{elementToElement}`$ available and $`r_6`$ derives the required $`\mathit{ver}`$ atom with the target parameter representation;

- when preprocessing is enabled, the same $`\mathit{ver}`$ candidate is generated directly by a rule of type 4’.

Thus, both variants of $`\Pi`$ provide every vertex insertion and parameter remapping that can be required by a type- and parameter-compatible mapping from $`\mathcal{G}_2`$ to $`\mathcal{G}_1`$.

For soundness, let $`A`$ be an answer set of $`\Pi \cup \Pi'`$, and let $`V_i^A`$ be the set of vertex identifiers occurring in atoms of the form $`\mathit{ver}(id,\_,gr_i,\ldots)`$ in $`A`$. The facts generated by rules of types 1 and 2 encode all original vertices and edges. A selected rule of type 3 introduces a new vertex identifier, whereas alternative parameter representations generated by type 4 and $`r_6`$, or by type 4’, retain the identifier of the original vertex and therefore do not introduce distinct graph vertices. The representation used in the transformation is the one occurring in the selected mapping atom.

Constraint $`r_3`$ enforces $`|V_1^A|=|V_2^A|`$. For every identifier $`id_1\in V_2^A`$, rule $`r_1`$ selects exactly one atom
``` math
\mathit{map}(id_1,id_2,n_1,n_2)
```
whose endpoints have the same type and parameter representation. Conversely, $`r_2`$ requires every $`id_2\in V_1^A`$ to occur in exactly one selected mapping atom. Hence, the mapping atoms in $`A`$ define a bijection $`\mu_A:V_2^A\to V_1^A`$ that preserves vertex types and the selected parameter representations.

It remains to consider the edges. Rule $`r_4`$ adds every edge of $`\mathcal{G}_2`$ whose corresponding edge under $`\mu_A`$ is missing from $`\mathcal{G}_1`$. Conversely, rule $`r_5`$ removes every edge of $`\mathcal{G}_1`$ whose corresponding edge under $`\mu_A^{-1}`$ is missing from $`\mathcal{G}_2`$. Both rules preserve the edge type and label. Therefore, after applying the additions and deletions encoded by $`A`$, an edge $`(u,v)`$ of type $`t`$ and label $`\ell`$ belongs to $`\mathcal{G}_2`$ if and only if the corresponding edge $`(\mu_A(u),\mu_A(v))`$, with the same type and label, belongs to the transformed graph $`\mathcal{G}_1^A`$. Hence, $`\mu_A`$ is an isomorphism from $`\mathcal{G}_2`$ to $`\mathcal{G}_1^A`$. This proves soundness.

For completeness, let $`\tau`$ transform $`\mathcal{G}_1`$ into a graph $`\mathcal{G}_1^\tau`$ isomorphic to $`\mathcal{G}_2`$, and let $`\mu:V_2\to V_1^\tau`$ witness the isomorphism. By the candidate-generation argument above, every vertex insertion and parameter remapping used by $`\tau`$ is available in $`\Pi \cup \Pi'`$. Select the corresponding type 3 candidates. If preprocessing is disabled, select the required type 4 atoms, from which $`r_6`$ derives the remapped vertex representations; if it is enabled, select the corresponding type 4’ candidates directly. Then select in $`r_1`$ the mapping atoms induced by $`\mu`$. Since $`\mu`$ is bijective, constraints $`r_2`$ and $`r_3`$ are satisfied. Rules $`r_4`$ and $`r_5`$ derive exactly the edge additions and deletions in the symmetric difference of the edge relations under $`\mu`$. Once the choices are fixed, the remaining normal rules form a stratified program whose negative literals refer only to the input-edge facts. Its least model therefore extends the selected atoms to an answer set encoding $`\tau`$. This proves completeness.

Finally, let $`c_s(A)`$ be the total weight contributed at priority level 2 by $`r_9`$–$`r_{11}`$. Since all their weights are one and their tuples identify individual operations, $`c_s(A)`$ is the number of selected vertex insertions and edge additions or deletions. Let $`c_p(A)`$ be the total weight contributed at priority level 1 by $`r_7`$ and, when preprocessing is disabled, $`r_8`$. Weak constraints do not change the set of answer sets. Since priority level 2 is optimised before priority level 1, they select precisely the answer sets with lexicographically minimum cost
``` math
\mathit{cost}(A)=\langle c_s(A),c_p(A)\rangle.
```
Together with soundness and completeness of the feasible answer sets, this proves the optimality claim.

The primary optimisation criterion, represented by priority level 2, coincides with Definition <a href="#def:similarity" data-reference-type="ref" data-reference="def:similarity">13</a>: rules $`r_9`$–$`r_{11}`$ minimise the number of vertex insertions, edge additions, and edge deletions. The weak constraints at priority level 1 do not contribute to this distance; they are used only as a secondary criterion to prefer, among transformations having the same minimum number of elementary operations, those requiring fewer parameter remappings.

The behaviour of Algorithm <a href="#alg:output" data-reference-type="ref" data-reference="alg:output">[alg:output]</a> is exemplified in the following Example <a href="#ex:example2cont" data-reference-type="ref" data-reference="ex:example2cont">5</a> together with a full execution of Algorithm <a href="#alg:dur" data-reference-type="ref" data-reference="alg:dur">[alg:dur]</a>.

<div id="ex:example2cont" class="example">

**Example 5** (Continuing Example <a href="#ex:running" data-reference-type="ref" data-reference="ex:running">2</a>). *Let $`\mathcal{G}_1`$ and $`\mathcal{G}_2`$ be the LDMGs of the Logistics domains considered in Example <a href="#ex:running" data-reference-type="ref" data-reference="ex:running">2</a> and the “macro” variant with the $`\mathit{incity}`$ predicate (see Example <a href="#ex:running2" data-reference-type="ref" data-reference="ex:running2">4</a>), respectively. For the sake of compactness, we shorten the names of variables of STRIPS predicates and operators to a single capital letter. Thus, $`\mathcal{G}_2`$ consists of the vertices of $`\mathcal{G}_1`$ extended with a vertex of the form $`\mathit{moveload}(?P, ?T, ?L1, ?L2, ?C)`$.*

*Moreover, $`E^2_{\mathit{t}} = E^1_{\mathit{t}} \cup E'_{\mathit{t}}`$ $`(t \in \{\mathit{pre}, \mathit{del}, \mathit{add}\})`$, where*

- *$`E'_{\mathit{pre}} :=`$ $`\{(\mathit{moveload}`$, $`?T=?T`$, $`?L1=?L`$, $`\mathit{attruck})`$, $`(\mathit{moveload}`$, $`?L1=?L`$, $`?C=?C`$, $`\mathit{incity})`$, $`(\mathit{moveload}`$, $`?L2=?L`$, $`?C=?C`$, $`\mathit{incity})`$, $`(\mathit{moveload}`$, $`?P=?P`$, $`?L1=?L`$, $`\mathit{atpackage})\}`$; and*

- *$`E'_{\mathit{add}} :=`$ $`\{(\mathit{moveload}`$, $`?T=?T`$,$`?L1=?L`$, $`\mathit{atpackage})`$, $`(\mathit{moveload}`$, $`?P=?P`$, $`?T=?T`$, $`\mathit{inpackage})\}`$; and*

- *$`E'_{\mathit{del}} :=`$ $`\{(\mathit{moveload}`$, $`?T=?T`$, $`?L1=?L`$, $`\mathit{attruck})`$, $`(\mathit{moveload}`$, $`?P=?P`$, $`?L1=?L`$, $`\mathit{atpackage})\}`$.*

*Note that rules 1 and 2 encode the vertices and the edge, for instance $`\mathit{ver}(0,`$ $`\mathit{orig}`$, $`gr_1`$, $`\mathit{load}`$, $`\mathit{operator}`$, $`"L,P,T", "L,P,T")`$ represents the vertex $`\mathit{load}`$ of $`\mathcal{G}_1`$, where 0 is a unique identifier of the vertex, and $`"L,P,T"`$ corresponds to the (ordered) parameters. Moreover, there is only one rule of type 3, i.e., $`\{\mathit{ver}`$($`7`$, $`\mathit{add}`$, $`gr_1`$, $`\mathit{moveload}`$, $`\mathit{operator}`$, $`"C,L,L,P,T"`$, $`"C,L,L,P,T"`$)$`\}`$, since there is only one vertex in $`\mathcal{G}_2`$ that is not in $`\mathcal{G}_1`$. Finally, in case $`Preprocessing`$ is false an excerpt of the generated rules of type 4 is:*

*``` math
\begin{array}{l}
\{\mathit{elementToElement}("C,L,L,T","L,P,T", \mathit{operator})\}.\\
\{\mathit{elementToElement}("C,L,L,T","C,L,L,P,T", \mathit{operator})\}.\\
\{\mathit{elementToElement}("L,P,T","C,L,L,P,T", \mathit{operator})\}.\\
\{\mathit{elementToElement}("P,T", "L,T", \mathit{predicate})\}.\\
\{\mathit{elementToElement}("P,T", "L,P", \mathit{predicate})\}.\\
\{\mathit{elementToElement}("P,T", "C,L", \mathit{predicate})\}.\\
\{\mathit{elementToElement}("L,T", "L,P", \mathit{predicate})\}.\\
\{\mathit{elementToElement}("L,T", "C,L", \mathit{predicate})\}.\\
\{\mathit{elementToElement}("L,P", "C,L", \mathit{predicate})\}.\\
\end{array}
```*

*while, in case it is true, an excerpt of the rules of type 4’ created is in the following:
``` math
\begin{array}{l}
\{\mathit{ver}(0,\mathit{orig},gr_1,\mathit{load},
\mathit{operator},"C,L,L,T",
("C,L,L,T","L,P,T"))\}.\\

\{\mathit{ver}(0,\mathit{orig},gr_1,\mathit{load},
\mathit{operator},"C,L,L,P,T",
("C,L,L,P,T","L,P,T"))\}.\\

\ \dots \\

\{\mathit{ver}(6,\mathit{orig},gr_1,\mathit{incity},
\mathit{predicate},"L,P",
("L,P","C,L"))\}.\\

\{\mathit{ver}(6,\mathit{orig},gr_1,\mathit{incity},
\mathit{predicate},"L,T",
("L,T","C,L"))\}.\\

\{\mathit{ver}(6,\mathit{orig},gr_1,\mathit{incity},
\mathit{predicate},"P,T",
("P,T","C,L"))\}.\\
\end{array}
```*

*Then, the ASP solver is executed (line <a href="#alg:ln:solver" data-reference-type="ref" data-reference="alg:ln:solver">[alg:ln:solver]</a> of Algorithm <a href="#alg:dur" data-reference-type="ref" data-reference="alg:dur">[alg:dur]</a>) on the resulting program extended with $`\Pi'`$ (line <a href="#alg:ln:extrension" data-reference-type="ref" data-reference="alg:ln:extrension">[alg:ln:extrension]</a>). Further, Algorithm <a href="#alg:output" data-reference-type="ref" data-reference="alg:output">[alg:output]</a> analyses the output (from line <a href="#alg:ln:start&#39;" data-reference-type="ref" data-reference="alg:ln:start&#39;">[alg:ln:start']</a> on) and produces the instructions about the modifications to be done, an excerpt (i.e., one for each type of instruction) is in the following:*

- *Add vertex $`\mathit{moveload}`$ in $`gr_1`$.*

- *Add $`\mathit{pre}`$ edge with label T=T,L1=L from vertex $`\mathit{moveload}`$ to vertex $`\mathit{attruck}`$ in $`gr_1`$.*

- *Add $`\mathit{add}`$ edge with label T=T,L1=L from vertex $`\mathit{moveload}`$ to vertex $`\mathit{attruck}`$ in $`gr_1`$.*

- *Add $`\mathit{del}`$ edge with label T=T,L1=L from vertex $`\mathit{moveload}`$ to vertex $`\mathit{attruck}`$ in $`gr_1`$.*

- *Map vertex $`\mathit{v}`$ of $`gr_2`$ to vertex $`\mathit{v}`$ of $`gr_1`$, where $`v \in\{\mathit{load}`$, $`\mathit{unload}`$, $`\mathit{move}`$, $`\mathit{attruck}`$, $`\mathit{atpackage}`$, $`\mathit{inpackage}`$, $`\mathit{incity}`$, $`\mathit{moveload}\}`$.*

</div>

## Handling temporal domains

To handle negative preconditions, durative actions and action costs, full Algorithm <a href="#alg:dur" data-reference-type="ref" data-reference="alg:dur">[alg:dur]</a> is needed. Graphs $`\mathcal{G}_1`$ and $`\mathcal{G}_2`$ in input are now ELDMGs, and $`\Pi''`$ is the ASP program reported in Listing <a href="#fig:encoding_ext" data-reference-type="ref" data-reference="fig:encoding_ext">[fig:encoding_ext]</a>.

The updates to steps $`(i)`$-$`(ii)`$ to handle extended domains are in the following. The ASP program now operates on new atoms: $`\mathit{val}`$, $`\mathit{toMap}`$, and $`\mathit{mapValue}`$. These atoms have the following form:

- $`\mathit{val(cost\_or\_duration, id, status, graph, type, value, params)}`$ represents the costs and the durations of the durative actions in the graphs, where $`\mathit{cost\_or\_duration}`$ can be either $`\mathit{duration}`$ or $`\mathit{cost}`$, $`\mathit{id}`$ identifies the duration or cost, $`\mathit{status}`$ denotes if the duration or the cost was in the input graph ($`\mathit{orig}`$) or if it must be added ($`\mathit{add}`$), $`\mathit{graph}`$ indicates the graph of the related durative action, $`\mathit{type}`$ indicates the type of duration or cost, and can be either $`\mathit{Function}`$ or $`\mathit{Natural\;Number}`$, $`\mathit{value}`$ represents the duration/cost when $`\mathit{type}`$ is equal to $`\mathit{Natural\;Number}`$ or the id of the function when $`\mathit{type}`$ is equal to $`\mathit{Function}`$, and $`\mathit{params}`$ denotes if the type of the cost/duration has been changed.

- $`\mathit{toMap(id1, id2)}`$ denotes the vertices, identified by a unique identifier $`\mathit{id1}`$ and $`\mathit{id2}`$, whose type $`\mathit{t}`$ is equal to $`\mathit{(operator,durative)}`$ and that have been mapped by the encoding.

- $`\mathit{mapValue(id1, id2, params1, params2)}`$ denotes the mapping of the durations and costs of the two graphs, $`\mathcal{G}_1`$ and $`\mathcal{G}_2`$, respectively, identified by a unique identifier $`\mathit{id1}`$ and $`\mathit{id2}`$, while $`\mathit{params1}`$ and $`\mathit{params2}`$ denote the type of the durations and cost, which is $`\mathit{Function}`$ or $`\mathit{Natural\;Number}`$.

Further, rules of types 1 are updated to 1’ as follows:

1.  $`\mathit{ver}`$($`\mathit{id}`$,$`\mathit{orig}`$,$`\mathit{gr}_i`$,$`\mathit{name}`$,$`\mathit{t}`$,$`"\mathit{x_1,\ldots,x_k}"`$,$`"\mathit{x_1,\ldots,x_k}"`$).\
    for each vertex $`\mathit{name}(x_1, \ldots, x_k)`$ in $`\mathcal{G}_i (`$with $`i \in \{1,2\})`$ representing a vertex of type $`\mathit{t}`$, where $`\mathit{t}`$ can be $`\mathit{(predicate, function)}`$ or $`\mathit{(operator, durative)}`$, and $`\mathit{id}`$ is an identifier of the vertex.

and further rules connected to the new atoms are added:

1.  $`\mathit{val}`$($`\mathit{cost\_or\_duration}`$, $`\mathit{id}`$,$`\mathit{orig}`$,$`\mathit{gr}_i`$,$`\mathit{type}`$,$`\mathit{value}`$,$`\mathit{label}`$).\
    for each vertex in $`\mathcal{G}_i (`$with $`i \in \{1,2\})`$ having $`t`$ equals to $`\mathit{(operator, durative)}`$ representing the duration $`\mathit{cost\_or\_duration}`$ equal to $`\mathit{duration}`$ or the cost $`\mathit{cost\_or\_duration}`$ equal to $`\mathit{cost}`$ of the vertex with the identifier $`id`$, where $`type`$ is either $`\mathit{Natural\,Number}`$ or $`\mathit{Function}`$, and $`\mathit{value}`$ is a natural number if $`type`$ is equal to $`\mathit{Natural\, Number}`$, and $`\mathit{value}`$ is an id of a rule created in 1’ if $`\mathit{type}`$ is equal to $`\mathit{Function}`$;

2.  $`\{\mathit{val}`$($`\mathit{cost\_or\_duration}`$,$`\mathit{id}`$,$`\mathit{add}`$,$`\mathit{gr}_1`$,$`\mathit{type}`$,$`\mathit{value}`$,$`\mathit{label}`$)}.\
    for each vertex created with rules 3 with identifier $`\mathit{id}`$ starting from a vertex in $`\mathcal{G}_2`$ with identifier $`\mathit{id'}`$, such that there is an atom $`\mathit{val}`$($`\mathit{cost\_or\_duration}`$, $`\mathit{id'}`$,$`\mathit{orig}`$,$`\mathit{gr}_2`$,$`\mathit{type}`$,$`\mathit{value}`$, $`\mathit{label}`$);

3.  $`\{\mathit{val}`$($`\mathit{cost\_or\_duration}`$,$`\mathit{id}`$,$`\mathit{orig}`$,$`\mathit{gr}_1`$,$`\mathit{type}`$,$`\mathit{value}'`$,$`\mathit{label}'`$)}.\
    for each atom of the form $`\mathit{val}`$($`\mathit{cost\_or\_duration}`$, $`\mathit{id}`$,$`\mathit{orig}`$,$`\mathit{gr}_1`$,$`\mathit{type}`$,$`\mathit{value}`$,$`\mathit{label}`$) appearing in a rule created in 5, and for each atom of the form $`\mathit{val}`$($`\mathit{cost\_or\_duration}`$,$`\mathit{id'}`$, $`\mathit{orig}`$,$`\mathit{gr}_2`$,$`\mathit{type}`$,$`\mathit{value'}`$,$`\mathit{label}`$), with $`\mathit{value} \neq \mathit{value'}`$, and $`\mathit{label'}`$ is $`"\mathit{value},\mathit{value'}"`$.

In step $`(ii)`$, the ASP solver is executed (line <a href="#alg:ln:solver" data-reference-type="ref" data-reference="alg:ln:solver">[alg:ln:solver]</a> of Algorithm <a href="#alg:dur" data-reference-type="ref" data-reference="alg:dur">[alg:dur]</a>) on the resulting program now extended with $`\Pi' \cup \Pi''`$ (line <a href="#alg:ln:extrension" data-reference-type="ref" data-reference="alg:ln:extrension">[alg:ln:extrension]</a>): by exploiting the modularity of ASP, we were able to handle temporal domains by adding the following rules:

<div class="asp">

toMap(ID1,ID2) :- map(ID1,ID2,\_,\_), ver(ID1,\_,$`gr_1`$,\_,"type(Operator,Durative)",\_,\_). mapValue(ID1,ID2,N1,N2) : val(ValueType,ID2,\_,$`gr_2`$,T,\_,N1), val(ValueType,\_,$`gr_1`$,T,\_,N2) = 1 :- toMap(ID1,ID2), val(ValueType,ID1,\_,$`gr_1`$,\_,\_,\_). val(ValueType,ID1,orig,$`gr_1`$,"Natural Number",V,"(’Function’;’Natural Number’)") :- toMap(ID1,ID2), val(ValueType,ID2,\_,$`gr_2`$,"Natural Number",V,\_), val(ValueType,ID1,\_,$`gr_1`$,"Function",\_,\_). :- mapValue(ID1,ID2,\_,N), val(ValueType,ID2,\_,$`gr_2`$,"Natural Number",V,\_), not val(ValueType,ID1,\_,$`gr_1`$,"Natural Number",V,N). :- mapValue(ID1,ID2,N,\_), val(ValueType,ID2,\_,$`gr_2`$,"Function",V2,N), val(ValueType,ID1,\_,$`gr_1`$,"Function",V1,\_), not map(V1,V2,\_,\_). :- val(ValueType,ID,\_,$`gr_2`$,\_,\_,\_), \#countV : mapValue(V,ID,\_,\_) != 1. :  val(ValueType,ID,add,\_,\_,\_,\_). \[1@2, ID\] :  val(ValueType,ID,\_,$`gr_1`$,T1,\_,\_), val(ValueType,ID,\_,$`gr_1`$,T2,\_,\_), T1 \> T2. \[1@2, ID\] :  val(ValueType,ID,\_,$`gr_1`$,T,V1,\_), val(ValueType,ID,\_,$`gr_1`$,T,V2,\_), V1 \> V2. \[1@2, ID, V1\]

</div>

Rule $`r_{12}`$ gets the pair of durative actions that have been mapped. Rule $`r_{13}`$, starting from the atoms inferred in $`r_{12}`$, creates a mapping between the duration and the costs of the graph $`\mathcal{G}_1`$ to exactly one duration and one cost of graph $`\mathcal{G}_2`$, respectively. Rule $`r_{14}`$ generates an atom of type Natural Number for the durations and costs that are of type Function in the original graph but that should be mapped to a duration or cost of type Natural Number. Rules $`r_{15}`$ and $`r_{16}`$ ensure that the mapped durations and costs have the same values and that the relative functions are mapped, if the duration or cost are of type Natural Number and Function, respectively. Rule $`r_{17}`$ ensures that each duration and cost of the graph $`\mathcal{G}_2`$ are mapped to exactly one duration and cost. Weak constraints $`r_{18}`$ and $`r_{19}`$ minimise the number of added durations and costs, and changes of type. Then, weak constraint $`r_{20}`$, with a lower priority level, minimises the changes of values.

Finally, as before, the behaviour of $`Process Solution(A)`$ at line <a href="#alg:ln:output" data-reference-type="ref" data-reference="alg:ln:output">[alg:ln:output]</a> of Algorithm <a href="#alg:dur" data-reference-type="ref" data-reference="alg:dur">[alg:dur]</a>, which is detailed in Algorithm <a href="#alg:output" data-reference-type="ref" data-reference="alg:output">[alg:output]</a>, is presented within a full execution of Algorithm <a href="#alg:dur" data-reference-type="ref" data-reference="alg:dur">[alg:dur]</a> in the following Example <a href="#ex:example2cont2" data-reference-type="ref" data-reference="ex:example2cont2">6</a>.

<div id="ex:example2cont2" class="example">

**Example 6** (Example <a href="#ex:example2cont" data-reference-type="ref" data-reference="ex:example2cont">5</a> with durative actions). *Let $`\mathcal{G}_1`$ and $`\mathcal{G}_2`$ be the ELDMGs of the Logistics domains considered in Example <a href="#ex:example2cont" data-reference-type="ref" data-reference="ex:example2cont">5</a> but with the “macro” action being $`\mathit{durative}`$ and with a duration expressed by the same numeric fluent as in Example <a href="#ex:running_temporal" data-reference-type="ref" data-reference="ex:running_temporal">3</a>. Thus, $`\mathcal{G}_2`$ consists of the vertices of $`\mathcal{G}_1`$ extended with a vertex of the form $`\mathit{moveload}(?P, ?T, ?L1, ?L2, ?C)`$ having a duration represented by a numeric fluent. Since in this example there is a durative action involved, Algorithm <a href="#alg:dur" data-reference-type="ref" data-reference="alg:dur">[alg:dur]</a> produces the same rules presented in Example <a href="#ex:example2cont" data-reference-type="ref" data-reference="ex:example2cont">5</a> but for two rules of type 3: $`\{\mathit{ver}`$($`7`$, $`\mathit{add}`$, $`gr_1`$, $`\mathit{moveload}`$, $`\mathit{(operator,durative)}`$, $`"C,L,L,P,T"`$, $`"C,L,L,P,T"`$)$`\}`$, since there is only one vertex in $`\mathcal{G}_2`$ of type $`\mathit{(operator,durative)}`$ that is not in $`\mathcal{G}_1`$ and one rule $`\{\mathit{ver}`$($`8`$, $`\mathit{add}`$, $`gr_1`$, $`\mathit{distance}`$, $`\mathit{(predicate,function)}`$, $`"C,L,L,P,T"`$, $`"C,L,L,P,T"`$)$`\}`$. Moreover, it also adds a rule of type (6): $`\{\mathit{val}`$($`\mathit{duration}`$, $`7`$, $`\mathit{add}`$, $`gr_1`$, $`\mathit{Function}`$, $`8`$, $`"8;8"`$)$`\}`$.*

*Then, Algorithm <a href="#alg:dur" data-reference-type="ref" data-reference="alg:dur">[alg:dur]</a> analyses its output (from line <a href="#alg:ln:start&#39;" data-reference-type="ref" data-reference="alg:ln:start&#39;">[alg:ln:start']</a> on) and produces the same instructions as in Example <a href="#ex:example2cont" data-reference-type="ref" data-reference="ex:example2cont">5</a> but for the rules related to the durative action which become:*

- *Add duration with id $`7`$ of type $`\mathit{Function}`$ with value $`8`$ in $`gr_1`$.*

- *Map value $`distance`$ of $`gr_1`$ to value $`distance`$ of $`gr_2`$.*

</div>

# Experimental Analysis

Our experimental analysis aims to assess the ability of the proposed ASP-based approach to compare domain models of different sizes, and to generate optimally minimum number of changes that allow for transforming a model into the other one. Particularly, we are interested in understanding what dimensions of domain models affect the scalability of the proposed approach, and its ability to generate one or more optimally minimum number of changes accordingly.

Moreover, to demonstrate a practical exploitation of the approach in the knowledge engineering process, we present how our approach can be used to extract a common core of actions and predicates among different domains.

## Benchmark models

To fully assess the capabilities of the proposed approach, in this analysis we consider both classical and temporal domain benchmarks. With regards to classical planning, we selected 7 different domain models from well-known international competitions. In particular, we considered the domains of Barman, Blocksworld, (simplified) Logistics, Rovers, Satellite, and Sokoban from various editions of the International Planning Competition (IPC)[^3], and the RPG and Match-3 domains from the ICKEPS 2016[^4]. In the simplified Logistics, we consider only truck movements to obtain a more compact model. For temporal planning models, we selected 4 domain models from IPC 2018, maximising their diversity in terms of application domain and overall size. The selected domains are Cushing, Floortile, Parking, and Sokoban.

Models from the IPC are well-refined to support a wide range of planning engines in generating solutions to complex tasks, while ICKEPS models are designed with a focus on the knowledge engineering processes and on the quality of the models to be maintained and extended according to future needs (McCluskey et al. 2017; Chrpa et al. 2017). For these reasons, considering benchmarks from both competitions provides an ideal ground to assess the capabilities of the proposed method. This is also reflected in the technique we implemented to generate different models for the same domain. In all domains, both the classical and the temporal ones, but RPG and Match-3, we reformulated the original models by considering a mix of entanglements and macro-actions (Alarnaouti et al. 2023), and by modifying preconditions and effects of original operators. For the RPG and Match-3 domains, we compared two models crafted by two of the teams that took part in the competition: such models present significant differences in terms of predicates and operators as they embody very different interpretations of the domain at hand. In a nutshell, the RPG domain models a simplified role-playing game instance, where an agent has to navigate through a maze, that includes a range of rooms with various threats and obstacles. One approach, implemented by a team that took part in ICKEPS, is to accurately model all possible interactions between the agent and the environment (even those that are leading to the death of the agent), and leave to the planning engine the task of identifying safe actions and exploiting them. A radically different approach is to model only the interactions that are safe to be used by an agent, hence reducing the computational complexity for the planning engine. However, this comes at the cost of a decreased ability of the model to accurately replicate the encoded domain. While we are not advocating for one approach to be best, we reckon it is in the interest of the research community to be able to compare such models and to assess their differences, in order to access initial insights into how groups of experts may differ in developing models. The Match-3 domain is a classical planning benchmark modelled after popular tile-matching puzzle games. The problem involves a two-dimensional grid populated by various types of tiles. The actions are to swap two orthogonally adjacent tiles and to remove 3 matching tiles. The complexity comes from the fact that some combinations of swaps can destroy the involved tiles. The considered models differ in how they represent this tile-destroying dynamics – particularly in terms of supporting or preventing its use.

For the considered classical planning models, the number of operators ranges between 2 and 12, and the number of predicates between 4 and 25, while for the temporal planning models, the number of durative actions ranges between 3 and 6, and the number of predicates between 3 and 10. Details of the (E)LDMGs corresponding to the models are shown in Table <a href="#tab:details-initial" data-reference-type="ref" data-reference="tab:details-initial">1</a>, where the column Year indicates when the model was introduced. (Note that, in the experiments, it is no longer assumed $`|\mathcal{G}_2| \geq |\mathcal{G}_1|`$, since the implementation supports all cases.)

<table id="tab:details-initial">
<caption>Overview of the considered benchmark models. Vertices and Edges give information about the size of the graphs to compare, <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi mathvariant="script">𝒢</mi><mn>1</mn></msub><annotation encoding="application/x-tex">\mathcal{G}_1</annotation></semantics></math> is the graph obtained by considering the original domain model, <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi mathvariant="script">𝒢</mi><mn>2</mn></msub><annotation encoding="application/x-tex">\mathcal{G}_2</annotation></semantics></math> is obtained from the reformulated model for all the domains but RPG, where two independently crafted original models are compared. RPG and Match-3 were presented at ICKEPS, while the other domains have been used as IPC benchmarks.</caption>
<tbody>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: center;"></td>
<td colspan="2" style="text-align: center;"></td>
<td colspan="2" style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;">Domain</td>
<td style="text-align: center;">Year</td>
<td colspan="2" style="text-align: center;">Vertices</td>
<td colspan="2" style="text-align: center;">Edges</td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi mathvariant="script">𝒢</mi><mn>1</mn></msub><annotation encoding="application/x-tex">\mathcal{G}_1</annotation></semantics></math></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi mathvariant="script">𝒢</mi><mn>2</mn></msub><annotation encoding="application/x-tex">\mathcal{G}_2</annotation></semantics></math></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi mathvariant="script">𝒢</mi><mn>1</mn></msub><annotation encoding="application/x-tex">\mathcal{G}_1</annotation></semantics></math></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi mathvariant="script">𝒢</mi><mn>2</mn></msub><annotation encoding="application/x-tex">\mathcal{G}_2</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;">Sokoban</td>
<td style="text-align: center;">2008</td>
<td style="text-align: center;">6</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">18</td>
</tr>
<tr>
<td style="text-align: left;">Logistics</td>
<td style="text-align: center;">1998</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">8</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">21</td>
</tr>
<tr>
<td style="text-align: left;">Blocksworld</td>
<td style="text-align: center;">2000</td>
<td style="text-align: center;">9</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">29</td>
</tr>
<tr>
<td style="text-align: left;">Satellite</td>
<td style="text-align: center;">2002</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">16</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">44</td>
</tr>
<tr>
<td style="text-align: left;">Barman</td>
<td style="text-align: center;">2011</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">29</td>
<td style="text-align: center;">97</td>
<td style="text-align: center;">123</td>
</tr>
<tr>
<td style="text-align: left;">Rovers</td>
<td style="text-align: center;">2002</td>
<td style="text-align: center;">34</td>
<td style="text-align: center;">39</td>
<td style="text-align: center;">75</td>
<td style="text-align: center;">103</td>
</tr>
<tr>
<td style="text-align: left;">Sokoban</td>
<td style="text-align: center;">2018</td>
<td style="text-align: center;">9</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">36</td>
<td style="text-align: center;">16</td>
</tr>
<tr>
<td style="text-align: left;">Parking</td>
<td style="text-align: center;">2018</td>
<td style="text-align: center;">10</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">32</td>
<td style="text-align: center;">22</td>
</tr>
<tr>
<td style="text-align: left;">Floortile</td>
<td style="text-align: center;">2018</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">45</td>
<td style="text-align: center;">33</td>
</tr>
<tr>
<td style="text-align: left;">Cushing</td>
<td style="text-align: center;">2018</td>
<td style="text-align: center;">9</td>
<td style="text-align: center;">7</td>
<td style="text-align: center;">36</td>
<td style="text-align: center;">16</td>
</tr>
<tr>
<td style="text-align: left;">RPG</td>
<td style="text-align: center;">2016</td>
<td style="text-align: center;">13</td>
<td style="text-align: center;">34</td>
<td style="text-align: center;">23</td>
<td style="text-align: center;">74</td>
</tr>
<tr>
<td style="text-align: left;">Match-3</td>
<td style="text-align: center;">2016</td>
<td style="text-align: center;">14</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">58</td>
<td style="text-align: center;">57</td>
</tr>
</tbody>
</table>

<span id="tab:details-initial" data-label="tab:details-initial"></span>

## Experimental Settings

We performed experiments on an Apple M1 CPU @ 3.22 GHz machine with 8 GB of physical RAM. Each system run was given an overall memory limit of 6 GB and 5 CPU-time minutes. As ASP system we used the state-of-the-art tool <span class="smallcaps">clingo</span> (Gebser et al. 2016) 5.6.2, configured with the option `--parallel-mode=4`, which enables the use of multiple threads (with different solving strategies). We used 4 threads, and in our experiments this helps improve the performance of <span class="smallcaps">clingo</span> compared to the default configuration. Moreover, we used the open-source python library <span class="smallcaps">pyspel</span> (Alviano et al. 2021) which simplifies the implementation of Algorithm <a href="#alg:dur" data-reference-type="ref" data-reference="alg:dur">[alg:dur]</a>. We tested two approaches according to the value of the $`Preprocessing`$ variable.

## Results

Firstly, we tested on all the original domains, the ability of our solution to compare models that are exactly the same but for the names of the involved operators and predicates, i.e., if they are strongly equivalent. The results, as presented in Table <a href="#tab:strong_equivalence" data-reference-type="ref" data-reference="tab:strong_equivalence">2</a>, indicate that the ASP solution employing preprocessing always identifies the compared graphs as isomorphic, and provides an appropriate mapping between the nodes of the compared LDMGs, in less than 0.1 CPU-time seconds while, without using the preprocessing technique, the solution is not able to handle the Barman and Rovers domains because they exceed the memory limit. The better scalability obtained with the usage of preprocessing is highlighted by the big increase in the number of rules generated by the solutions without preprocessing in different domains compared to the solutions that use preprocessing.

<table id="tab:strong_equivalence">
<caption>Time required to find the optimal solution in the generated graphs for the strong equivalence case. Results are presented in terms of seconds needed to find the Optimal solution. (# Rules) shows the size of the ASP program.</caption>
<tbody>
<tr>
<td style="text-align: left;"></td>
<td colspan="2" style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi><mi>r</mi><mi>e</mi><mi>p</mi><mi>r</mi><mi>o</mi><mi>c</mi><mi>e</mi><mi>s</mi><mi>s</mi><mi>i</mi><mi>n</mi><mi>g</mi></mrow><annotation encoding="application/x-tex">Preprocessing</annotation></semantics></math>=false</td>
<td colspan="2" style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi><mi>r</mi><mi>e</mi><mi>p</mi><mi>r</mi><mi>o</mi><mi>c</mi><mi>e</mi><mi>s</mi><mi>s</mi><mi>i</mi><mi>n</mi><mi>g</mi></mrow><annotation encoding="application/x-tex">Preprocessing</annotation></semantics></math>=true</td>
</tr>
<tr>
<td style="text-align: left;">Domain</td>
<td style="text-align: center;">CPU</td>
<td style="text-align: center;">#</td>
<td style="text-align: center;">CPU</td>
<td style="text-align: center;">#</td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: center;">Time</td>
<td style="text-align: center;">Rules</td>
<td style="text-align: center;">Time</td>
<td style="text-align: center;">Rules</td>
</tr>
<tr>
<td style="text-align: left;">Sokoban</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">1,431</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">652</td>
</tr>
<tr>
<td style="text-align: left;">Logistics</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">3,235</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">791</td>
</tr>
<tr>
<td style="text-align: left;">Blocksworld</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">163,256</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">58,687</td>
</tr>
<tr>
<td style="text-align: left;">Satellite</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">137,684</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">3,353</td>
</tr>
<tr>
<td style="text-align: left;">Barman</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">43,432</td>
</tr>
<tr>
<td style="text-align: left;">Rovers</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">46,844</td>
</tr>
<tr>
<td style="text-align: left;">RPG</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">13,801</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">8,022</td>
</tr>
<tr>
<td style="text-align: left;">Match-3</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">29,859</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">5,035</td>
</tr>
</tbody>
</table>

<span id="tab:strong_equivalence" data-label="tab:strong_equivalence"></span>

<table id="tab:details">
<caption>Performance of the proposed ASP-based approach on classical domains without/with preprocessing. Results are presented in terms of seconds needed to enumerate all the optimal solutions, and the number of optimal models (Opt Mod.). Square brackets indicate that the optimal solution was not proved. (# of Changes) represents the minimum number of elementary operations needed. (# Rules) shows the size of the ASP program.</caption>
<tbody>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
<td colspan="2" style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi><mi>r</mi><mi>e</mi><mi>p</mi><mi>r</mi><mi>o</mi><mi>c</mi><mi>e</mi><mi>s</mi><mi>s</mi><mi>i</mi><mi>n</mi><mi>g</mi></mrow><annotation encoding="application/x-tex">Preprocessing</annotation></semantics></math>=false</td>
<td colspan="2" style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi><mi>r</mi><mi>e</mi><mi>p</mi><mi>r</mi><mi>o</mi><mi>c</mi><mi>e</mi><mi>s</mi><mi>s</mi><mi>i</mi><mi>n</mi><mi>g</mi></mrow><annotation encoding="application/x-tex">Preprocessing</annotation></semantics></math>=true</td>
</tr>
<tr>
<td style="text-align: left;">Domain</td>
<td style="text-align: center;">Opt.</td>
<td style="text-align: center;"># Of</td>
<td style="text-align: center;">CPU</td>
<td style="text-align: center;">#</td>
<td style="text-align: center;">CPU</td>
<td style="text-align: center;">#</td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: center;">Mod.</td>
<td style="text-align: center;">Changes</td>
<td style="text-align: center;">Time</td>
<td style="text-align: center;">Rules</td>
<td style="text-align: center;">Time</td>
<td style="text-align: center;">Rules</td>
</tr>
<tr>
<td style="text-align: left;">Sokoban</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">3</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">1,975</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">636</td>
</tr>
<tr>
<td style="text-align: left;">Logistics</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">11</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">7,106</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">697</td>
</tr>
<tr>
<td style="text-align: left;">Blocksworld</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">37</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">3,324</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">1,545</td>
</tr>
<tr>
<td style="text-align: left;">Satellite</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">2.7</td>
<td style="text-align: center;">536,020</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">5,476</td>
</tr>
<tr>
<td style="text-align: left;">Barman</td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">32</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">50,210</td>
</tr>
<tr>
<td style="text-align: left;">Rovers</td>
<td style="text-align: center;">4</td>
<td style="text-align: center;">38</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">0.4</td>
<td style="text-align: center;">63,522</td>
</tr>
<tr>
<td style="text-align: left;">RPG</td>
<td style="text-align: center;">[1]</td>
<td style="text-align: center;">113</td>
<td style="text-align: center;">[1.9]</td>
<td style="text-align: center;">338,676</td>
<td style="text-align: center;">[0.4]</td>
<td style="text-align: center;">16,522</td>
</tr>
<tr>
<td style="text-align: left;">Match-3</td>
<td style="text-align: center;">[1]</td>
<td style="text-align: center;">89</td>
<td style="text-align: center;">[1.5]</td>
<td style="text-align: center;">62,121</td>
<td style="text-align: center;">[0.5]</td>
<td style="text-align: center;">9,467</td>
</tr>
<tr>
<td style="text-align: left;">Barman_Log.</td>
<td style="text-align: center;">[1]</td>
<td style="text-align: center;">34</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">[0.1]</td>
<td style="text-align: center;">39,088</td>
</tr>
<tr>
<td style="text-align: left;">Rovers_Sat.</td>
<td style="text-align: center;">[1]</td>
<td style="text-align: center;">33</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">[0.8]</td>
<td style="text-align: center;">16,565</td>
</tr>
</tbody>
</table>

<span id="tab:details" data-label="tab:details"></span>

Then, we move to the general case and the results of the experimental analysis are shown in Table <a href="#tab:details" data-reference-type="ref" data-reference="tab:details">3</a> where, for each domain and tested approach, we report the number of optimal models found, the minimum number of elementary operations needed to make the models strongly equivalent, the CPU time to find the optimal solutions, and the number of rules generated by the grounding. The table is divided horizontally into three parts: The top part considers cases where a model has been reformulated, the middle part is the ICKEPS domains, while the bottom part focuses on comparing very different models (Barman vs Logistics, Rovers vs Satellite) as a stress test for our approach. Square brackets indicate that an optimal solution has been found in the reported CPU time (checked manually), but has not been proved by clingo. As a first observation, the approach employing preprocessing is extremely fast, since for all the tested benchmarks we are able to find an optimal solution (though not always proved) in less than 1 CPU-time second. Instead, plain ASP encoding exceeds the memory limits when executed on large domains (Barman and Rovers) or in the presence of significant differences between the compared domains, showing that preprocessing is indeed necessary in challenging cases. Note that even the mid-size Satellite domain leads to more than half a million rules, whereas the approach using preprocessing produces only around five thousand rules. In models with few tens of edges, there is no substantial difference between finding one optimal solution and finding all of them. This result can be explained by the fact that the number of optimal solutions is rather small (maximum 4) and this paves the way for the development of more comparison techniques, e.g., by proposing preferences among the possible solutions.

Turning our attention to the analysis in the bottom part of the table, which is expected to be challenging, it is easy to notice that despite the fact that for the RPG domain required 4 additional nodes and 78 edges, removals and remapping of the parameters, the proposed solution was able to generate an optimal result for this case and for the comparison of different domains in less than 1 CPU-time second. However, differently from the other tests, in the cases of different domains the approach was able to generate a single optimal solution and not to enumerate all the optimal ones.

<table id="tab:strong_durative">
<caption>Time required to find the optimal solution in the generated graphs for the strong equivalence of temporal domains, all containing durative actions. Results are presented in terms of seconds needed to find all optimal solutions. (# Rules) shows the size of the ASP program.</caption>
<tbody>
<tr>
<td style="text-align: left;"></td>
<td colspan="2" style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi><mi>r</mi><mi>e</mi><mi>p</mi><mi>r</mi><mi>o</mi><mi>c</mi><mi>e</mi><mi>s</mi><mi>s</mi><mi>i</mi><mi>n</mi><mi>g</mi></mrow><annotation encoding="application/x-tex">Preprocessing</annotation></semantics></math>=false</td>
<td colspan="2" style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi><mi>r</mi><mi>e</mi><mi>p</mi><mi>r</mi><mi>o</mi><mi>c</mi><mi>e</mi><mi>s</mi><mi>s</mi><mi>i</mi><mi>n</mi><mi>g</mi></mrow><annotation encoding="application/x-tex">Preprocessing</annotation></semantics></math>=true</td>
</tr>
<tr>
<td style="text-align: left;">Domain</td>
<td style="text-align: center;">CPU</td>
<td style="text-align: center;">#</td>
<td style="text-align: center;">CPU</td>
<td style="text-align: center;">#</td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: center;">Time</td>
<td style="text-align: center;">Rules</td>
<td style="text-align: center;">Time</td>
<td style="text-align: center;">Rules</td>
</tr>
<tr>
<td style="text-align: left;">Sokoban</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">18,989</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">1,947</td>
</tr>
<tr>
<td style="text-align: left;">Parking</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">20,492</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">5,277</td>
</tr>
<tr>
<td style="text-align: left;">Floortile</td>
<td style="text-align: center;">1.2</td>
<td style="text-align: center;">347,333</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">10,679</td>
</tr>
<tr>
<td style="text-align: left;">Cushing</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">7,864</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">1,506</td>
</tr>
</tbody>
</table>

<span id="tab:strong_durative" data-label="tab:strong_durative"></span>

<table id="tab:details_durative">
<caption>Performance of the proposed ASP-based approach with preprocessing on temporal domains, all containing durative actions. Results are presented in terms of seconds needed to enumerate all the optimal solutions, and the number of optimal models (Opt Mod.). Square brackets indicate that the (last) optimal solution was not proved. (# of Changes) represents the minimum number of elementary operations needed for extended domains. (# Rules) shows the size of the ASP program.</caption>
<tbody>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
<td colspan="2" style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi><mi>r</mi><mi>e</mi><mi>p</mi><mi>r</mi><mi>o</mi><mi>c</mi><mi>e</mi><mi>s</mi><mi>s</mi><mi>i</mi><mi>n</mi><mi>g</mi></mrow><annotation encoding="application/x-tex">Preprocessing</annotation></semantics></math>=false</td>
<td colspan="2" style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi><mi>r</mi><mi>e</mi><mi>p</mi><mi>r</mi><mi>o</mi><mi>c</mi><mi>e</mi><mi>s</mi><mi>s</mi><mi>i</mi><mi>n</mi><mi>g</mi></mrow><annotation encoding="application/x-tex">Preprocessing</annotation></semantics></math>=true</td>
</tr>
<tr>
<td style="text-align: left;">Domain</td>
<td style="text-align: center;">Opt.</td>
<td style="text-align: center;"># Of</td>
<td style="text-align: center;">CPU</td>
<td style="text-align: center;">#</td>
<td style="text-align: center;">CPU</td>
<td style="text-align: center;">#</td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: center;">Mod.</td>
<td style="text-align: center;">Changes</td>
<td style="text-align: center;">Time</td>
<td style="text-align: center;">Rules</td>
<td style="text-align: center;">Time</td>
<td style="text-align: center;">Rules</td>
</tr>
<tr>
<td style="text-align: left;">Sokoban</td>
<td style="text-align: center;">256</td>
<td style="text-align: center;">30</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">11,505</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">2,123</td>
</tr>
<tr>
<td style="text-align: left;">Parking</td>
<td style="text-align: center;">12</td>
<td style="text-align: center;">27</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">10,927</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">1,865</td>
</tr>
<tr>
<td style="text-align: left;">Floortile</td>
<td style="text-align: center;">2</td>
<td style="text-align: center;">33</td>
<td style="text-align: center;">[67.2]</td>
<td style="text-align: center;">150,227</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">8,136</td>
</tr>
<tr>
<td style="text-align: left;">Cushing</td>
<td style="text-align: center;">720</td>
<td style="text-align: center;">19</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">12,756</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">1,374</td>
</tr>
<tr>
<td style="text-align: left;">Sokoban_Parking</td>
<td style="text-align: center;">[1]</td>
<td style="text-align: center;">115</td>
<td style="text-align: center;">[7.3]</td>
<td style="text-align: center;">109,093</td>
<td style="text-align: center;">0.3</td>
<td style="text-align: center;">4,295</td>
</tr>
<tr>
<td style="text-align: left;">Sokoban_Floortile</td>
<td style="text-align: center;">[1]</td>
<td style="text-align: center;">124</td>
<td style="text-align: center;">[28.4]</td>
<td style="text-align: center;">1,995,031</td>
<td style="text-align: center;">0.5</td>
<td style="text-align: center;">7,732</td>
</tr>
<tr>
<td style="text-align: left;">Sokoban_Cushing</td>
<td style="text-align: center;">[1]</td>
<td style="text-align: center;">75</td>
<td style="text-align: center;">17.3</td>
<td style="text-align: center;">10,906</td>
<td style="text-align: center;">0.1</td>
<td style="text-align: center;">2,723</td>
</tr>
<tr>
<td style="text-align: left;">Parking_Floortile</td>
<td style="text-align: center;">[1]</td>
<td style="text-align: center;">122</td>
<td style="text-align: center;">[10.4]</td>
<td style="text-align: center;">1,389,805</td>
<td style="text-align: center;">1.1</td>
<td style="text-align: center;">6,687</td>
</tr>
<tr>
<td style="text-align: left;">Parking_Cushing</td>
<td style="text-align: center;">[1]</td>
<td style="text-align: center;">77</td>
<td style="text-align: center;">[0.6]</td>
<td style="text-align: center;">9,663</td>
<td style="text-align: center;">0.4</td>
<td style="text-align: center;">5,910</td>
</tr>
<tr>
<td style="text-align: left;">Cushing_Floortile</td>
<td style="text-align: center;">[1]</td>
<td style="text-align: center;">108</td>
<td style="text-align: center;">[2.3]</td>
<td style="text-align: center;">36,227</td>
<td style="text-align: center;">2.2</td>
<td style="text-align: center;">16,076</td>
</tr>
</tbody>
</table>

<span id="tab:details_durative" data-label="tab:details_durative"></span>

After the evaluation of our approach on classical planning models, we further tested it with temporal planning models, following a similar process. We began by checking, on all the original domains, if our solution was able to detect strong equivalence between models. As can be seen in Table <a href="#tab:strong_durative" data-reference-type="ref" data-reference="tab:strong_durative">4</a>, which is organized as Table <a href="#tab:strong_equivalence" data-reference-type="ref" data-reference="tab:strong_equivalence">2</a>, even with durative actions, our solution can verify strong equivalence between two models almost immediately, both not using and using the preprocessing technique. Then, we tested each domain against a slightly modified version of itself. In the top half of Table <a href="#tab:details_durative" data-reference-type="ref" data-reference="tab:details_durative">5</a>, which is organized as Table <a href="#tab:details" data-reference-type="ref" data-reference="tab:details">3</a>, are presented the results obtained in each of the domains. As in the previously presented experiments, the ASP-based approach can find an optimal solution in less than 0.1 CPU-time seconds when employing preprocessing. Moreover, within this time frame, it is able to enumerate all optimal solutions, which can now also be a consistent number. Without the preprocessing, the number of generated rules is significantly larger, and, as expected, this deteriorates the solution’s performance. Next, in the bottom part of Table <a href="#tab:details_durative" data-reference-type="ref" data-reference="tab:details_durative">5</a>, we conducted more demanding tests by comparing different domains. In this way, each domain is compared to a very different alternative. Without preprocessing, the solution is able to prove the optimality of only one problem. In the other cases, the solution is able to find an optimal solution in a few seconds, but not to prove it within the time limit. Moreover, in these instances, the advantages of using the preprocessing step are even larger in terms of the number of generated rules. Indeed, in two instances, more than 1 million rules are generated without preprocessing compared to less than 10 thousand rules when using preprocessing. As previously noted, when the domains are similar, the enumeration of all the solutions is completed quickly. When comparing different domains, while one solution is still found rapidly, the enumeration of all the optimal solutions is challenging.

Summarising, the performed experimental analysis indicates that the presented ASP solution, enhanced with the preprocessing step, is very efficient in generating optimally minimum number of modifications, even when comparing one optimal solution of different models that allows to transform a model into the compared one, on the basis of the corresponding (E)LDMGs. Considering that results are generated efficiently, the proposed tool can also be exploited during the domain encoding step for comparing alternative representations of a domain’s dynamics.

## Common core

Finally, we are interested in assessing how the proposed approach can provide an operational tool for the knowledge engineering process of planning domain models. One of the potential uses of the concept of similarity in the context of knowledge engineering is the comparison of different planning domain models to identify common structures: a common set of actions or predicates between the models that interact with the other actions and predicates similarly. In this way, it is possible to identify a set of actions and predicates in each model, the core, that can express a similar behaviour shared among the models. For instance, it can be possible to clearly identify how the movement of vehicles has been encoded in PDDL benchmarks, or how loading and unloading operations have been modelled. The core is then the ideal candidate to become a design pattern for planning models, or to support notions such as inheritance and polymorphism, that knowledge engineers for planning borrowed from the more traditional field of software engineering (Lindsay 2023; Vallati and McCluskey 2020).

The problem of extracting the core from a set of models can be addressed using our ASP-based approach to compare domain models. It can be achieved by deriving the mapping between the models each pair at a time. Then, having evaluated the mapping of each possible pair of models, it is possible to derive the core by deriving the chain of actions and predicates mapped together in all the found mappings. In the following, we present the results of an analysis obtained by employing Algorithm <a href="#alg:dur" data-reference-type="ref" data-reference="alg:dur">[alg:dur]</a> using 3 different planning models that work on declinations of the logistics problem: Logistics, Driverlog, and Depots, taken from the IPC benchmarks.

To extract the core, we obtained the mapping of actions and predicates between all pairs of models: Logistics and Driverlog, Logistics and Depots, and finally Driverlog and Depots. To identify the core, we checked whether the actions and predicates in the Driverlog to which the actions and predicates of the Logistics model are mapped are also mapped to each other in the comparison between the Driverlog and Depots models.

The actions in the different domains are the following:

- Logistics: $`\mathit{load}`$, $`\mathit{unload}`$, $`\mathit{move}`$

- Driverlog: $`\mathit{load}`$-$`\mathit{truck}`$, $`\mathit{unload}`$-$`\mathit{truck}`$, $`\mathit{board}`$-$`\mathit{truck}`$, $`\mathit{disembark}`$-$`\mathit{truck}`$, $`\mathit{drive}`$-$`\mathit{truck}`$

- Depots: $`\mathit{walk}`$, $`\mathit{drive}`$, $`\mathit{lift}`$, $`\mathit{drop}`$, $`\mathit{load}`$, $`\mathit{unload}`$

Comparing the Logistics model with the other models, we obtained that the action $`\mathit{move}`$ is mapped to $`\mathit{drive}`$-$`\mathit{truck}`$ of the Driverlog model and to $`\mathit{drive}`$ of the Depots model. Thus, to define these actions as part of the core, we should check if $`\mathit{drive}`$ of the Depots domain and $`\mathit{drive}`$-$`\mathit{truck}`$ of the Driverlog domain are mapped when comparing Driverlog and Depots. In this case, we found that there is such a mapping and thus it is possible to state that these three actions are part of the common core. Similarly, we checked all the other actions and found that a common core is composed of the following actions (for each item of the list, the first action belongs to the Logistics domain, the second one to the Driverlog domain and the last one to the Depots domain) :

- $`\mathit{move}`$, $`\mathit{drive}`$-$`\mathit{truck}`$, $`\mathit{drive}`$

- $`\mathit{load}`$, $`\mathit{load}`$-$`\mathit{truck}`$, $`\mathit{load}`$

- $`\mathit{unload}`$, $`\mathit{unload}`$-$`\mathit{truck}`$, $`\mathit{unload}`$

Thus, it is possible to affirm that all the actions in the Logistics model compose a common core of the three planning models and that these models, through the actions in the core, share a common behaviour. In knowledge engineering terms, this can suggest that to represent the basic dynamics of moving vehicles that can be loaded, the identified set of actions and predicates provide the ideal building ground on which new models can be based. While the considered case can be seen as trivial, it is worth noting that this is the first approach that allows to identify, in an automated way, shared structures between PDDL planning models.

# Conclusion

This paper contributes to the theory and practice of the problem of comparing planning domain models, by defining the domain model similarity problem, which builds on the notion of strong equivalence of domain models, also introduced in the paper. We proposed an approach based on Answer Set Programming for specifying and solving the problem – with particular attention given to the identification of optimal minimum number of modifications that allow to transform one model into the compared one. Experiments on benchmarks from classical and temporal domains of different sizes show that the approach can solve the domain model similarity problem in a very short time when preprocessing is enabled. We also applied our solution for solving the problem of computing “common cores” of domain models that can identify common parts of multiple domain models in order to determine their “class-like” hierarchy that allows for leveraging the novel concept of action inheritance (Lindsay 2023).

Future work will focus on testing our approach on the application domains $`(i)`$-$`(iii)`$ mentioned in the introduction, and on its extension to more expressive planning representation languages, such as PDDL+ (Fox and Long 2006), that can also consider hybrid discrete-continuous numeric changes, and improve the explanations provided as output. Furthermore, we plan to investigate how different changes to the model affect its expressivity and, possibly, the sets of plans it can admit.

# Acknowledgements

L. Chrpa was funded by the Czech Science Foundation (project no. 25-18003S) and by the European Union under the project ROBOPROX (reg. no. CZ.02.01.01/00/22_008/0004590). M. Vallati was supported by the UKRI Future Leaders Fellowship \[grant number MR/T041196/1\]. C. Dodaro was supported by Italian Ministry of Research (MUR) under PNRR projects FAIR “Future AI Research”, CUP H23C22000860006, and Tech4You “Technologies for climate change adaptation and quality of life improvement”, CUP H23C22000370006;

# Declaration of competing interest 

The authors declare none.

# Data availability

A link containing the code and the benchmarks employed in the paper is included in the article.

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-ai2004mapgen" class="csl-entry">

<span class="nocase">Ai-Chang, Mitchell, John Bresina, Len Charest, et al.</span> 2004. “Mapgen: Mixed-Initiative Planning and Scheduling for the Mars Exploration Rover Mission.” *IEEE Intelligent Systems* 19 (1): 8–12.

</div>

<div id="ref-aineto2019model" class="csl-entry">

Aineto, Diego, Sergio Jiménez, Eva Onaindia, and Miquel Ramı́rez. 2019. “Model Recognition as Planning.” *Proc. Of ICAPS*, 13–21.

</div>

<div id="ref-DBLP:conf/kr/AinetoS24" class="csl-entry">

Aineto, Diego, and Enrico Scala. 2024. “Action Model Learning with Guarantees.” *Proc. Of KR*.

</div>

<div id="ref-soton252337" class="csl-entry">

Aitken, S., and N. R. Shadbolt. 1994. “Knowledge Level Planning.” *Current Trends in AI Planning- Proc. Of EWSP*.

</div>

<div id="ref-alarnaouti2023reformulation" class="csl-entry">

Alarnaouti, Diaeddin, George Baryannis, and Mauro Vallati. 2023. “Reformulation Techniques for Automated Planning: A Systematic Review.” *The Knowledge Engineering Review* 38: e9.

</div>

<div id="ref-pyspel" class="csl-entry">

Alviano, Mario, Carmine Dodaro, and Alessandro Previti. 2021. *Python Specification Language, Https://Github.com/Dodaro/Pyspel*.

</div>

<div id="ref-Arora_Fiorino_Pellier_Métivier_Pesty_2018" class="csl-entry">

Arora, Ankuj, Humbert Fiorino, Damien Pellier, Marc Métivier, and Sylvie Pesty. 2018. “A Review of Learning Planning Action Models.” *The Knowledge Engineering Review* 33: e20.

</div>

<div id="ref-baral2003" class="csl-entry">

Baral, Chitta. 2003. *Knowledge Representation, Reasoning and Declarative Problem Solving*. Cambridge University Press.

</div>

<div id="ref-bengoetxeaPHD02" class="csl-entry">

Bengoetxea, E. 2002. “Inexact Graph Matching Using Estimation of Distribution Algorithms.” PhD thesis, Ecole Nationale Supérieure des Télécommunications.

</div>

<div id="ref-roadmap00" class="csl-entry">

Biundo, S., R. Aylett, M. Beetz, et al. 2003. “<span class="nocase">PLANET roadmap</span>.” *<span class="nocase">http://www. planetnoe.org/service/Resources/Roadmap/Roadmap2.pdf</span>*.

</div>

<div id="ref-DBLP:journals/cacm/BrewkaET11" class="csl-entry">

Brewka, Gerhard, Thomas Eiter, and Miroslaw Truszczynski. 2011. “Answer Set Programming at a Glance.” *Communications of the ACM* 54 (12): 92–103.

</div>

<div id="ref-DBLP:journals/tkde/BuccafurriLR00" class="csl-entry">

Buccafurri, Francesco, Nicola Leone, and Pasquale Rullo. 2000. “Enhancing Disjunctive Datalog by Constraints.” *IEEE Transactions on Knowledge and Data Engineering* 12 (5): 845–60.

</div>

<div id="ref-DBLP:journals/tplp/CalimeriFGIKKLM20" class="csl-entry">

Calimeri, Francesco, Wolfgang Faber, Martin Gebser, et al. 2020. “ASP-Core-2 Input Language Format.” *Theory and Practice of Logic Programming* 20 (2): 294–309.

</div>

<div id="ref-cardellini2021station" class="csl-entry">

Cardellini, Matteo, Marco Maratea, Mauro Vallati, Gianluca Boleto, and Luca Oneto. 2021. “In-Station Train Dispatching: A PDDL+ Planning Approach.” *Proc. Of ICAPS*, 450–58.

</div>

<div id="ref-DBLP:conf/ijcai/ChakrabortiSZK17" class="csl-entry">

Chakraborti, Tathagata, Sarath Sreedharan, Yu Zhang, and Subbarao Kambhampati. 2017. “Plan Explanations as Model Reconciliation: Moving beyond Explanation as Soliloquy.” *Proc. Od IJCAI*, 156–63.

</div>

<div id="ref-DBLP:conf/jelia/ChrpaDMMV23" class="csl-entry">

Chrpa, Lukás, Carmine Dodaro, Marco Maratea, Marco Mochi, and Mauro Vallati. 2023. “Comparing Planning Domain Models Using Answer Set Programming.” *Proc. Of JELIA*, 227–42.

</div>

<div id="ref-DBLP:journals/aim/ChrpaMVV17" class="csl-entry">

Chrpa, Lukás, Thomas Leo McCluskey, Mauro Vallati, and Tiago Vaquero. 2017. “The Fifth International Competition on Knowledge Engineering for Planning and Scheduling: Summary and Trends.” *AI Magazine* 38 (1): 104–6.

</div>

<div id="ref-chrpa2022planning" class="csl-entry">

Chrpa, Lukas, and Mauro Vallati. 2022. “Planning with Critical Section Macros: Theory and Practice.” *Journal of Artificial Intelligence Research* 74: 691–732.

</div>

<div id="ref-coultertheory" class="csl-entry">

Coulter, Alex, Teo Ilie, Renee Tibando, and Christian Muise. 2022. “Theory Alignment via a Classical Encoding of Regular Bisimulation.” *KEPS Workshop*.

</div>

<div id="ref-DBLP:journals/ker/CresswellMW13" class="csl-entry">

Cresswell, Stephen, Thomas Leo McCluskey, and Margaret Mary West. 2013. “Acquiring Planning Domain Models Using *LOCM*.” *The Knowledge Engineering Review* 28 (2): 195–213.

</div>

<div id="ref-DBLP:journals/ai/FaberPL11" class="csl-entry">

Faber, Wolfgang, Gerald Pfeifer, and Nicola Leone. 2011. “Semantics and Complexity of Recursive Aggregates in Answer Set Programming.” *Artificial Intelligence* 175 (1): 278–98.

</div>

<div id="ref-DBLP:journals/ai/FikesN71" class="csl-entry">

Fikes, Richard, and Nils J. Nilsson. 1971. “STRIPS: A New Approach to the Application of Theorem Proving to Problem Solving.” *Artificial Intelligence* 2 (3/4): 189–208.

</div>

<div id="ref-DBLP:journals/jair/FoxL03" class="csl-entry">

Fox, Maria, and Derek Long. 2003. “PDDL2.1: An Extension to PDDL for Expressing Temporal Planning Domains.” *Journal of Artificial Intelligence Research* 20: 61–124.

</div>

<div id="ref-foxlong_pddlplus" class="csl-entry">

Fox, Maria, and Derek Long. 2006. “<span class="nocase">Modelling Mixed Discrete-Continuous Domains for Planning</span>.” *<span class="nocase">Journal of Artificial Intelligence Research</span>* 27: 235–97.

</div>

<div id="ref-DBLP:conf/iclp/GebserKKOSW16" class="csl-entry">

Gebser, Martin, Roland Kaminski, Benjamin Kaufmann, Max Ostrowski, Torsten Schaub, and Philipp Wanko. 2016. “Theory Solving Made Easy with Clingo 5.” *Proc. Of ICLP (Technical Communications)*, 2:1–15.

</div>

<div id="ref-DBLP:journals/ngc/GelfondL91" class="csl-entry">

Gelfond, Michael, and Vladimir Lifschitz. 1991. “<span class="nocase">Classical Negation in Logic Programs and Disjunctive Databases</span>.” *New Generation Computing* 9 (3/4): 365–86.

</div>

<div id="ref-Nau:2004" class="csl-entry">

Ghallab, Malik, Dana Nau, and Paolo Traverso. 2004. *Automated Planning: Theory & Practice*. Morgan Kaufmann.

</div>

<div id="ref-gregory2016domain" class="csl-entry">

Gregory, Peter, and Alan Lindsay. 2016. “Domain Model Acquisition in Domains with Action Costs.” *Proc. Of ICAPS*, 149–57.

</div>

<div id="ref-grundke2024formal" class="csl-entry">

Grundke, Claudia, Gabriele Röger, and Malte Helmert. 2024. “Formal Representations of Classical Planning Domains.” *Proc. Of ICAPS*, 239–48.

</div>

<div id="ref-DBLP:journals/tplp/JanhunenKOSWS17" class="csl-entry">

Janhunen, Tomi, Roland Kaminski, Max Ostrowski, Sebastian Schellhorn, Philipp Wanko, and Torsten Schaub. 2017. “Clingo Goes Linear Constraints over Reals and Integers.” *Theory and Practice of Logic Programming* 17 (5-6): 872–88.

</div>

<div id="ref-KST93" class="csl-entry">

Köbler, Johannes, Uwe Schöning, and Jacobo Torán. 1993. *The Graph Isomorphism Problem: Its Structural Complexity*. Progress in Theoretical Computer Science. Birkhäuser/Springer.

</div>

<div id="ref-lindsay2023using" class="csl-entry">

Lindsay, Alan. 2023. “On Using Action Inheritance and Modularity in PDDL Domain Modelling.” *Proc. Of ICAPS*, 259–67.

</div>

<div id="ref-lindsay2020refining" class="csl-entry">

Lindsay, Alan, Santiago Franco, Rubiya Reba, and Thomas L McCluskey. 2020. “Refining Process Descriptions from Execution Data in Hybrid Planning Domain Models.” *Proc. Of ICAPS*, 469–77.

</div>

<div id="ref-DBLP:journals/ai/McCluskeyP97" class="csl-entry">

McCluskey, Thomas Leo, and J. M. Porteous. 1997. “Engineering and Compiling Planning Domain Models to Promote Validity and Efficiency.” *Artificial Intelligence* 95 (1): 1–65.

</div>

<div id="ref-DBLP:conf/kcap/McCluskeyVV17" class="csl-entry">

McCluskey, Thomas Leo, Tiago Stegun Vaquero, and Mauro Vallati. 2017. “Engineering Knowledge for Automated Planning: Towards a Notion of Quality.” *Proc. Of K-CAP*, 14:1–8.

</div>

<div id="ref-mcdermott98pddl" class="csl-entry">

Mcdermott, Drew, Malik Ghallab, Adele Howe, et al. 1998. *PDDL - The Planning Domain Definition Language*. CVC TR-98-003/DCS TR-1165, Yale Center for Computational Vision; Control.

</div>

<div id="ref-DBLP:conf/icaps/MordochSSJ24" class="csl-entry">

Mordoch, Argaman, Enrico Scala, Roni Stern, and Brendan Juba. 2024. “Safe Learning of PDDL Domains with Conditional Effects.” *Proc. Of ICAPS*, 387–95.

</div>

<div id="ref-mourao2012learning" class="csl-entry">

Mourão, Kira, Luke Zettlemoyer, Ronald PA Petrick, and Mark Steedman. 2012. “Learning STRIPS Operators from Noisy and Incomplete Observations.” *Proc. Of UAI*, 614–23.

</div>

<div id="ref-DBLP:conf/socs/NguyenS021" class="csl-entry">

Nguyen, Van, Tran Cao Son, and William Yeoh. 2021. “Explainable Problem in Clingo-Dl Programs.” *Proc. Of SoCS*, 231–32.

</div>

<div id="ref-DBLP:conf/kr/NguyenSS020" class="csl-entry">

Nguyen, Van, Vasileiou Loukas Stylianos, Tran Cao Son, and William Yeoh. 2020. “Explainable Planning Using Answer Set Programming.” *Proc. Of KR*, 662–66.

</div>

<div id="ref-DBLP:journals/amai/Niemela99" class="csl-entry">

Niemelä, Ilkka. 1999. “<span class="nocase">Logic Programs with Stable Model Semantics as a Constraint Programming Paradigm</span>.” *Annals of Mathematics and Artificial Intelligence* 25 (3-4): 241–73.

</div>

<div id="ref-oswald2024large" class="csl-entry">

Oswald, James, Kavitha Srinivas, Harsha Kokel, Junkyu Lee, Michael Katz, and Shirin Sohrabi. 2024. “Large Language Models as Planning Domain Generators.” *Proc. Of ICAPS*, 423–31.

</div>

<div id="ref-porteous2021automated" class="csl-entry">

Porteous, Julie, João F Ferreira, Alan Lindsay, and Marc Cavazza. 2021. “Automated Narrative Planning Model Extension.” *Autonomous Agents and Multi-Agent Systems* 35 (2): 19.

</div>

<div id="ref-DBLP:conf/atal/RamirezPLBMPSZ18" class="csl-entry">

Ramı́rez, Miquel, Michael Papasimeon, Nir Lipovetzky, et al. 2018. “Integrated Hybrid Planning and Programmed Control for Real Time UAV Maneuvering.” *Proc. Of AAMAS*, 1318–26.

</div>

<div id="ref-SanfeliuF83" class="csl-entry">

Sanfeliu, Alberto, and King-Sun Fu. 1983. “A Distance Measure between Attributed Relational Graphs for Pattern Recognition.” *IEEE Transactions on Systems, Man, and Cybernetics* 13 (3): 353–62.

</div>

<div id="ref-DBLP:conf/ijcai/ShahCKMV13" class="csl-entry">

Shah, Mohammad Munshi Shahin, Lukás Chrpa, Diane E. Kitchin, Thomas Leo McCluskey, and Mauro Vallati. 2013. “Exploring Knowledge Engineering Strategies in Designing and Modelling a Road Traffic Accident Management Domain.” *Proc. Of IJCAI*, 2373–79.

</div>

<div id="ref-shoeeb" class="csl-entry">

Shoeeb, Salihin, and T. L. McCluskey. 2011. “On Comparing Planning Domain Models.” *PlanSIG Workshop*.

</div>

<div id="ref-shrinah2021d" class="csl-entry">

Shrinah, Anas, Derek Long, and Kerstin Eder. 2021. “D-VAL: An Automatic Functional Equivalence Validation Tool for Planning Domain Models.” *arXiv Preprint arXiv:2104.14602*.

</div>

<div id="ref-article" class="csl-entry">

Simpson, R., T. Mccluskey, Derek Long, and Maria Fox. 2002. “Generic Types as Design Patterns for Planning Domain Specification.” *KETTAIP Workshop*.

</div>

<div id="ref-simpson2007planning" class="csl-entry">

Simpson, Ron M, Diane E Kitchin, and Thomas Leo McCluskey. 2007. “Planning Domain Definition Using GIPO.” *The Knowledge Engineering Review* 22 (2): 117–34.

</div>

<div id="ref-DBLP:conf/jelia/SonNV021" class="csl-entry">

Son, Tran Cao, Van Nguyen, Stylianos Loukas Vasileiou, and William Yeoh. 2021. “Model Reconciliation in Logic Programs.” *Proc. Of JELIA*, 393–406.

</div>

<div id="ref-DBLP:journals/ai/SreedharanCK21" class="csl-entry">

Sreedharan, Sarath, Tathagata Chakraborti, and Subbarao Kambhampati. 2021. “Foundations of Explanations as Model Reconciliation.” *Artificial Intelligence* 301: 103558.

</div>

<div id="ref-ijcai2019p83" class="csl-entry">

Sreedharan, Sarath, Alberto Olmo Hernandez, Aditya Prasad Mishra, and Subbarao Kambhampati. 2019. “Model-Free Model Reconciliation.” *Proc. Of IJCAI*, 587–94.

</div>

<div id="ref-DBLP:conf/kcap/VallatiC19" class="csl-entry">

Vallati, Mauro, and Lukás Chrpa. 2019. “On the Robustness of Domain-Independent Planning Engines: The Impact of Poorly-Engineered Knowledge.” *Proc. Of K-CAP*, 197–204.

</div>

<div id="ref-DBLP:conf/aiia/VallatiM20a" class="csl-entry">

Vallati, Mauro, and Thomas Leo McCluskey. 2020. “In Defence of Design Patterns for AI Planning Knowledge Models.” *Proc. Of AIxIA*, 191–203.

</div>

<div id="ref-DBLP:conf/icaart/VallatiM21" class="csl-entry">

Vallati, Mauro, and Thomas Leo McCluskey. 2021. “A Quality Framework for Automated Planning Knowledge Models.” *Proc. Of ICAART*, 635–44.

</div>

<div id="ref-DBLP:conf/aips/VaqueroRTS07" class="csl-entry">

Vaquero, Tiago Stegun, Victor Romero, Flavio Tonidandel, and José Reinaldo Silva. 2007. “itSIMPLE 2.0: An Integrated Tool for Designing Planning Domains.” *Proc. Of ICAPS*, 336–43.

</div>

<div id="ref-wickler2014kewi" class="csl-entry">

Wickler, Gerhard, Lukáš Chrpa, and Thomas Leo McCluskey. 2014. “Kewi: A Knowledge Engineering Tool for Modelling Ai Planning Tasks.” *Proc. Of KEOD*, 36–47.

</div>

<div id="ref-ZengTWFZ09" class="csl-entry">

Zeng, Zhiping, Anthony K. H. Tung, Jianyong Wang, Jianhua Feng, and Lizhu Zhou. 2009. “Comparing Stars: On Approximating Graph Edit Distance.” *Proc. Of VLDB Endow.* 2 (1): 25–36.

</div>

</div>

[^1]: This paper is an extended and revised version of a conference paper that appeared in the proceedings of the 2023 European Conference on Logics in Artificial Intelligence (JELIA) (Chrpa et al. 2023).

[^2]: <a href="planning.domains" class="uri">planning.domains</a>

[^3]: <https://www.icaps-conference.org/competitions/>

[^4]: Encoding and benchmarks are available at: <https://github.com/MarcoMochi/AIJ-planning-similarity>.
