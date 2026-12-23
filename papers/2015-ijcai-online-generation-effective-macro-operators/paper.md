---
title: "On the Online Generation of Effective Macro-Operators"
authors: ["Lukás Chrpa", "Mauro Vallati", "Thomas Leo McCluskey"]
venue: "Proceedings of the Twenty-Fourth International Joint Conference on Artificial Intelligence, IJCAI 2015, Buenos Aires, Argentina, July 25-31, 2015"
year: 2015
type: "conference"
url: "http://ijcai.org/Abstract/15/221"
pages: "1544-1550"
publisher: "AAAI Press"
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:conf/ijcai/ChrpaVM15"
abstract: "Macro-operator (\"macro\", for short) generation is a well-known technique that is used to speed-up the planning process. Most published work on using macros in automated planning relies on an offline learning phase where training plans, that is, solutions of simple problems, are used to generate the macros. However, there might not always be a place to accommodate training. In this paper we propose OMA, an efficient method for generating useful macros without an offline learning phase, by utilising lessons learnt from existing macro learning techniques. Empirical evaluation with IPC benchmarks demonstrates performance improvement in a range of state-of-the-art planning engines, and provides insights into what macros can be generated without training."
---

> **Author accepted manuscript.** Lukás Chrpa, Mauro Vallati, Thomas Leo McCluskey. On the Online Generation of Effective Macro-Operators. Proceedings of the Twenty-Fourth International Joint Conference on Artificial Intelligence, IJCAI 2015, Buenos Aires, Argentina, July 25-31, 2015, 2015.

# On the Online Generation of Effective Macro-Operators

Lukás Chrpa, Mauro Vallati, Thomas Leo McCluskey

## Abstract

Macro-operator ("macro", for short) generation is a well-known technique that is used to speed-up the planning process. Most published work on using macros in automated planning relies on an offline learning phase where training plans, that is, solutions of simple problems, are used to generate the macros. However, there might not always be a place to accommodate training. In this paper we propose OMA, an efficient method for generating useful macros without an offline learning phase, by utilising lessons learnt from existing macro learning techniques. Empirical evaluation with IPC benchmarks demonstrates performance improvement in a range of state-of-the-art planning engines, and provides insights into what macros can be generated without training.

# Introduction

Macros are a well-known technique for encapsulating sequences of operators in the same format as original operators, and therefore can be used to reformulate planning domain models. The idea of using macros in planning dates back to 1970s where, for example, it was applied in STRIPS (Fikes and Nilsson 1971) and REFLECT (Dawson and Siklóssy 1977). Most published work on using macros as a planner-independent technique relies on a learning phase where training plans (solutions of simple problems) are used to generate the macros. It is the case of MacroFF (Botea et al. 2005), Wizard (Newton et al. 2007), and MUM (Chrpa et al. 2014). These approaches depend to some extent on the bias of the selection of the training problems as well as on the planners used to generate training plans. In real-world applications, however, it can be hard to identify, select, and properly manage a complete –and usually expensive– learning phase. Moreover, the real world is dynamic and changes frequently. In many applications, the structure and topology of problems that a planner is expected to solve can change over time, thus the training instances used for the offline learning may not be a representative example of testing problems. Nowadays, specially in planning applications, planners can be understood as “black boxes” taking domain and problem descriptions as inputs and providing solution plans as output. Hence, there is a good motivation for a macro learning technique that can be wrapped around an existing planning engine and will enhance its performance. Existing online techniques are mostly planner-dependent, such as Marvin (Coles et al. 2007), which is built on top of the FF planner (Hoffmann and Nebel 2001). Although planner-dependent techniques can focus on drawbacks of planners, e.g., escaping plateaus efficiently, their adaptability for different planning engines is usually low. Finally, there is no single planner that outperforms all others in every known benchmark domain. Therefore, different planners can be useful in solving problems from different domains. Hence, there is a good motivation for developing a planner-independent method that can generate macros without an offline learning phase, but by analysing domain and problem description only.

In this paper we introduce OMA, a method for Online MAcro generation. Evidently, online generation requires to be efficient, i.e., able to generates macros in a very short time. Furthermore, the absence of training plans brings a challenge since we do not get useful information about structure of plans, i.e., which instances of which operators and how often they are applied consecutively. On the other hand, domain and problem models can still provide some information, e.g., dependencies between planning operators and, moreover, existing macro learning techniques can give us valuable insights into how useful macros can be generated. In particular, macros have to be sound and should be applicable at some point of the planning process. Also, macros are often useful if they capture a single and meaningful activity, and have a relatively small number of instances. OMA combines these ideas. We empirically evaluate it using International Planning Competition (IPC) benchmarks and a range of state-of-the-art planning engines. The empirical evaluation demonstrates performance improvement in considered planners, and provides insights into what macros can be generated without training.

# Background

AI planning deals with finding a partially or totally ordered sequence of actions to transform the environment from an initial state to a desired goal state. Classical planning is a restricted form of AI planning, where environment is static and fully observable, and actions are deterministic and instantaneous (Ghallab et al. 2004).

In the PDDL representation, the environment is described by predicates. *States* are defined as sets of grounded predicates. We say that $`o=(\mbox{\it name}(o), \mbox{\it pre}(o), \mbox{\it eff}^-(o), \mbox{\it eff}^+(o), \mbox{\it cost}(o))`$ is a *planning operator*, where $`\mbox{\it name}(o) =
\mbox{\it op\_name}(x_1,\dots,x_k)`$ ($`\mbox{\it op\_name}`$ is an unique operator name and $`x_1,\dots x_k`$ are variable symbols (arguments) appearing in the operator) and $`\mbox{\it pre}(o),\mbox{\it eff}^-(o)`$ and $`\mbox{\it eff}^+(o)`$ are sets of (ungrounded) predicates with variables taken only from $`x_1,\dots x_k`$ representing $`o`$’s precondition[^1], negative, and positive effects, and $`\mbox{\it cost}(o)`$ is a numerical value representing $`o`$’s cost[^2]. *Actions* are grounded instances of planning operators. An action $`a`$ is *applicable* in a state $`s`$ if and only if $`\mbox{\it pre}(a)\subseteq s`$. Application of $`a`$ in $`s`$ (if possible) results in a state $`(s\setminus\mbox{\it eff}^-(a))\cup
\mbox{\it eff}^+(a)`$.

A *planning domain model* is specified by a set of predicates and a set of planning operators. A *planning problem* is specified via a domain model, an initial state, and a set of goal predicates. A *solution plan* of a planning problem is a sequence of actions such that their consecutive application starting from the initial state results in a state containing all the goal predicates. Static predicates are an important class in this paper. A predicate is *static* if it is not present in the effects of any operator in a given domain model.

A *Substitution* is a mapping from variable symbols to terms that is used to determine which arguments (variable symbols) operators share. Hereinafter, we will assume that different operators have distinct parameters as arguments unless stated otherwise. In the set operations over sets of ungrounded predicates, we assume that only predicates having the same name and the same arguments (i.e., the same parameter symbols ordered in the same way) are equivalent.

Naturally, operators create predicates required by other operators. This indicates how instances of these operators will be ordered in plans. Such a relation is denoted as being an *achiever* and is formally defined as follows.

<div class="definition">

**Definition 1**. *We say that an operator $`o_1`$ is an **achiever** for an operator $`o_2`$ with respect to a substitution $`\Theta`$ if and only if $`\mbox{\it eff}^+(o_1)\cap\mbox{\it pre}(\Theta(o_2))\neq\emptyset`$.*

</div>

Also, we may observe that some predicates cannot be present together in any valid state (reachable by applying a sequence of actions from an initial state), which are known as *mutex predicates*.

<div class="definition">

**Definition 2**. *We say that grounded predicates $`p_g`$ and $`q_g`$ are **mutex** with respect to a problem $`P`$ if and only if for every state $`s`$ such that $`s`$ is reachable from the initial state of $`P`$ it is the case that $`\{p_g,q_g\}\not\subseteq s`$.*

</div>

Heuristically, we can determine whether grounded predicates $`p_g`$, $`q_g`$ are mutex by checking the following conditions: i) $`p_g`$, $`q_g`$ are not both present in an initial state, and ii) for every action $`a`$, if $`p_g\in\mbox{\it eff}^+(a)`$, then $`q_g\in\mbox{\it eff}^-(a)\setminus\mbox{\it eff}^+(a)`$, and analogously if $`q_g\in\mbox{\it eff}^+(a)`$, then $`p_g\in\mbox{\it eff}^-(a)\setminus\mbox{\it eff}^+(a)`$. This can be easily extended for determining whether ungrounded predicates are mutex.

## Macro-operators

Macros can be encoded in the same way as ordinary planning operators, but encapsulate sequences of planning operators. This gives the technique the potential of being *planner independent*. A macro $`o_{i,j}`$ is constructed by assembling planning operators (or macros) $`o_i`$ and $`o_j`$ (in that order) with respect to a substitution $`\Theta`$ ($`o_i`$ and $`o_j`$ may share some arguments), i.e.,
``` math
\begin{align*}
o_{i,j} = &\mbox{\it name}(o_i)\cdot\mbox{\it name}(o_j),\\
          &\mbox{\it pre}(o_i)\cup (\mbox{\it pre}(\Theta(o_j))\setminus \mbox{\it eff}^+(o_i)), \\
          &(\mbox{\it eff}^-(o_i)\setminus \mbox{\it eff}^+(\Theta(o_j)))\cup \mbox{\it eff}^-(\Theta(o_j)), \\
          &(\mbox{\it eff}^+(o_i)\setminus \mbox{\it eff}^-(\Theta(o_j)))\cup \mbox{\it eff}^+(\Theta(o_j)), \\
          &\mbox{\it cost}(o_i)+\mbox{\it cost}(o_j).
\end{align*}
```

To ensure correctness of planning with macros, each macro has to be sound. A macro $`o_{i,j}`$ is *sound* if and only if for all its grounded instances $`(\mbox{\it eff}^-(a_i)\setminus\mbox{\it eff}^+(a_i))\cap\mbox{\it pre}(a_j)=\emptyset`$, where $`a_i`$ and $`a_j`$ are instances of $`o_i`$ and $`\Theta(o_j)`$ respectively. If soundness of $`o_{i,j}`$ is violated $`o_{i}`$ and $`o_{j}`$ cannot be applied consecutively because $`o_{i}`$ deletes a predicate required by $`o_{j}`$.

Macros can be understood as ‘shortcuts’ in the state space. This property can be useful since by exploiting them it is possible to reach the goals in fewer steps. However, the number of instances of macros is often high, because they usually have a large set of parameters, that derives from the parameters of the original operators that are encapsulated. This increases the branching factor in the search space, which can slow down the planning process and, moreover, increase the memory consumption. Therefore, it is important that benefits of macros exploitation outweigh their drawbacks. This problem is known as the *utility problem* (Minton 1988).

## Outer Entanglements

*Outer Entanglements* are relations between planning operators and initial or goal predicates, and have been introduced as a technique for eliminating potentially unnecessary instances of these operators (Chrpa and McCluskey 2012).

Generally speaking, entanglements by init (hereinafter entInit) capture situations, where only instances of a given operator that requires instances of a certain predicate present in the initial state are needed to solve the problem. Similarly, entanglements by goal (entGoal) capture situations, where only instances of a given operator that achieves instances of a certain predicates present in the set of goal predicates are needed to solve the problem.

For example, in the BlocksWorld domain, the operator <span class="sans-serif">unstack</span> is entInit with the predicate <span class="sans-serif">on</span>, since we need to unstack blocks only from their initial positions. Similarly, the operator <span class="sans-serif">stack</span> is entGoal with the predicate <span class="sans-serif">on</span>, since we need to stack blocks only to their goal positions.

<div id="ent" class="definition">

**Definition 3**. *Let $`P`$ be a planning problem, where $`I`$ is the initial state and $`G`$ is a set of goal predicates. Let $`o`$ be a planning operator and $`p`$ be a predicate defined in $`P`$. We say that operator $`o`$ is **entangled by init (resp., goal)** with predicate $`p`$ if and only if $`p\in \mbox{\it pre}(o)`$ (resp., $`p\in \mbox{\it eff}^+(o)`$) and there exists a solution plan $`\pi`$ of $`P`$ such that for every $`o`$’s instance $`a\in\pi`$ and for every $`p`$’s grounded instance $`p_\mathit{gnd}`$ it holds: $`p_\mathit{gnd}\in \mbox{\it pre}(a) \Rightarrow p_\mathit{gnd}\in I`$ (resp., $`p_\mathit{gnd}\in \mbox{\it eff}^+(a)\Rightarrow p_\mathit{gnd}\in G`$).*

</div>

Outer entanglements have been used as a reformulation technique, as they can be directly encoded into a problem and domain model. The way outer entanglements are encoded is inspired by one of their properties: given a static predicate $`p_s`$, an operator $`o`$ is entangled by init with $`p_s`$ if and only if $`p_s\in\mbox{\it pre}(o)`$ (Chrpa and Barták 2009). For an operator $`o`$ being entangled by init (resp., goal) with a predicate $`p`$, a supplementary static predicate $`p'`$ that “clones” $`p`$ is introduced and put into $`\mbox{\it pre}(o)`$. Initial (resp., goal) instances of $`p`$ are “cloned” and put into the initial state. For a formal description of the reformulation process, the interested reader is referred to (Chrpa and McCluskey 2012).

## Estimating the Number of Operator Instances

Estimating the number of instances of a macro is important for a more accurate determination of its utility (Chrpa et al. 2014). For example, in the Depots domain the operator <span class="sans-serif">Lift(?h - hoist ?c -crate ?s - surface ?p - place)</span> can potentially have $`\#hoists\cdot \#crates\cdot \#\mathit{surfaces}\cdot \#places`$ instances. In <span class="sans-serif">Lift</span>’s precondition, there is a static predicate <span class="sans-serif">(at ?h ?p)</span> constraining a hoist to be at exactly one place. Hence, the number of <span class="sans-serif">Lift</span>’s instances can drop to $`\#hoists\cdot \#crates\cdot
\#\mathit{surfaces}`$. It can be observed that <span class="sans-serif">Lift</span> is entangled by init with predicates <span class="sans-serif">(on ?c ?s)</span> and <span class="sans-serif">(at ?c ?p)</span>. A crate can be initially stacked only on one surface (another crate or a pallet) and be at one place. Hence, if the entanglements are involved the potential number of <span class="sans-serif">Lift</span>’s instances can drop to $`\#crates`$.

Static predicates and outer entanglements thus provide matching between arguments (parameters) of planning operators. For every operator, we can construct an *argument matching graph* (or a *simple argument matching graph* if only static predicates are involved) such that arguments of the operator are nodes and edges are between nodes whose corresponding arguments appear together in a static predicate present in operator’s precondition or in a predicate involved in the outer entanglement relation with the operator (for the formal definition, see (Chrpa et al. 2014)).

Given the problem description, it is possible to determine whether the number of instances of static predicates or predicates involved in an entanglement relation in the initial or goal situation is bounded by $`\mathcal{O}(n)`$ ($`n`$ stands for the number of objects). Predicates that do not follow this are not considered when constructing (simple) argument matching graphs. Let $`n`$ be the number of objects defined in a planning problem, $`o`$ be a planning operator, and $`c`$ be the number of components of the (simple) argument matching graph of $`o`$. Then, the number of $`o`$’s instances is estimated as $`\mathcal{O}(n^{c})`$. It will be useful for estimating impact of generated macros on branching factor.

# Online Macros Learning

A wrapper, which enables a planning engine to exploit macros without altering the planner, can be designed as follows: i) macros are generated online by analysing the original domain and problem model; ii) reformulated models, that include extracted knowledge, are prepared; iii) the planning engine is run using reformulated models; iv) the solution plan is passed to a “macro unfolding” tool that replaces macros by corresponding sequences of actions. Hereinafter, we will focus on the OMA module for online macros generation.

OMA has only the problem and domain model that is available from the input to work with. In summary, macros are often useful when: i) they capture some “coherent and meaningful” activity (e.g., moving an object from its initial to its goal position), ii) they do not have a considerably larger number of instances than original operators, iii) the number of learnt macros is small. While iii) is easy to accommodate, there are some fundamental issues regarding i) and ii). To tackle these issues, we use insights from existing techniques, namely, MUM (Chrpa et al. 2014), MacroFF (Botea et al. 2005), and DHG (Armano et al. 2004). OMA incorporates the idea of using outer entanglements to reduce the number of instances of macros exploited by MUM. As in MUM, we apply entanglements only on macros (so completeness is not compromised). However, we cannot extract entanglements from training plans as MUM could. Instead, OMA makes an informed selection of them from the problem and domain model descriptions.

## Identifying Outer Entanglements

Deciding outer entanglements is intractable (PSPACE-complete) in general: entanglements are heuristically extracted from training plans (Chrpa and McCluskey 2012). However, without training plans, we have to derive entanglements from the domain and problem description only.

It has been observed from training-based approaches (e.g., MUM) that a higher number of initial or goal instances of a predicate with respect to the number of objects relevant to the predicate makes the chance that the predicate is in an outer entanglement relation rise. Where we have all the possible initial or goal instances of a predicate, then the predicate is certainly involved in the entanglement relation, while having no initial or goal instance of the predicate, the predicate might be involved in the entanglement relation only with an operator that is not used in plan generation. We have to compromise in order to achieve a satisfactory level of accuracy of entanglement identification (i.e., the number of initial or goal instances of the predicate should not be too low) and exploiting the pruning power of outer entanglements (i.e., the number of initial or goal instances of the predicate should not be too high).

From the observation above, we derive the following formula that determines whether a predicate $`p`$ is a suitable candidate for the outer entanglement relation. Notice that $`\#p`$ is the number of $`p`$’s initial or goal instances. Assume each predicate argument is typed and it is possible to calculate the number of possible objects that can fill each argument. Then $`\#x`$ is defined as the maximum of the number of possible objects in each argument. (e.g., having a predicate (at ?truck ?place), and 10 trucks and 15 places, then $`\#x`$ = 15).
``` math
c_1\cdot\#x\leq\#p\leq\ c_2\cdot\#x,\ 0<c_1 \leq c_2
```

Hence, the most suitable candidate for the outer entanglement is determined by having the number of initial or goal instances within “reasonable” bounds. $`c_2`$ should not be greater than 1.0 in order to sustain the accuracy of instances estimation by the Argument Matching Graphs (see Section <a href="#sec:amg" data-reference-type="ref" data-reference="sec:amg">2.3</a>). With a decreasing value of $`c_1`$ the risk of “false positives” (i.e., identification of incorrect entanglements) rises.

If a predicate is considered for the entInit (or entGoal) relation with two (or more) operators and one operator deletes an effect achieved by (one of) the other operator(s), then the predicate is unlikely to be in the entanglement relation with both. This is because such operators often take place in different phases of plans (e.g., in Depots, <span class="sans-serif">Lift</span> acts in the initial stage and <span class="sans-serif">Drop</span> acts in the final stage while both have the entanglement candidate <span class="sans-serif">(at ?crate ?surface)</span> in their preconditions). In the EntInit case, one operator whose instances are more “likely” to be applicable in the initial state than instances of the other operator is a good candidate for the EntInit relation with the predicate.

<div class="definition">

**Definition 4**. *Let $`o_1`$ and $`o_2`$ be planning operators. $`o_1`$ is more **likely** to be applicable in the initial state than $`o_2`$, denoted as $`o_1\prec o_2`$, is determined as follows. For every $`p\in\mbox{\it pre}(o_1)`$ such that for no substitution $`\Theta`$, $`\Theta(p)\in\mbox{\it pre}(o_2)`$, it holds that $`c_1\cdot\#x\leq\#p\leq c_2\cdot\#x`$ ($`c_1`$, $`c_2`$, $`\#p`$ and $`\#x`$ have the same meaning as before).*

</div>

Assume we have a predicate $`p`$ such that $`p`$ is, according to the previous formula, a suitable candidate for the entanglement relation. Further, assume we have operators $`o_1`$ and $`o_2`$ such that $`p`$ is present in both $`o_1`$ and $`o_2`$’s precondition (resp., positive effects). Entanglements are determined according to following rules (second and third rules apply only to entInit):

- If there is no substitution $`\Theta`$ such that $`\mbox{\it eff}^-(o_1)\cap\mbox{\it eff}^+(\Theta(o_2))\neq\emptyset`$ or $`\mbox{\it eff}^+(o_1)\cap\mbox{\it eff}^-(\Theta(o_2))\neq\emptyset`$, then both $`o_1`$ or $`o_2`$ are entInit (resp., entGoal) with $`p`$.

- If $`o_1\prec o_2`$ and $`o_2\not\prec o_1`$, then $`o_1`$ is entInit with $`p`$.

- If $`o_2\prec o_1`$ and $`o_1\not\prec o_2`$, then $`o_2`$ is entInit with $`p`$.

This approach can be easily extended for situations where more than two operators are candidates for the entanglement relation with the same predicate.

## Generating Macros

<div class="algorithm">

<div class="algorithmic">

IdentifyEntanglements() $`\Phi = \{\Theta\ |\ o \mbox{ is an achiever for } o' \mbox{ w.r.t } \Theta\}`$ $`\Theta =`$ PopMostSpecific($`\Phi`$) $`ma =`$ CreateMacro($`o,o',\Theta`$) $`ops = ops\cup\{ma\}`$ break FilterMacros()

</div>

</div>

For OMA’s purpose, we define a special class of macros, called “connected macros”. A *connected macro* contains both the entInit and entGoal relations in which the same object is involved. Connected macros thus transform the object state from a given initial state to a required goal one (a similar idea was previously used as a heuristic for identifying useful macros in the work of  (McCluskey and Porteous 1997)). For example, in the Gripper domain, <span class="sans-serif">Pick-Move-Drop</span> is a connected macro, since it moves a ball from its initial to its goal position.

OMA is depicted in Algorithm <a href="#alg" data-reference-type="ref" data-reference="alg">[alg]</a>. As a preliminary step, we identify possible outer entanglements as described in the previous subsection. Lines 2–12 contain the main loop, where pairs of (different) operators (including macros generated in the iterative process) are checked whether they are suitable to become macros. The loop terminates when either all the pairs have been checked or a number ($`l`$) of extracted macros is reached. Since the macro generation process is performed online, it is of critical importance to avoid the generation of large number of macros. Check of limit $`l`$ is not shown in Algorithm <a href="#alg" data-reference-type="ref" data-reference="alg">[alg]</a> for the sake of readability. For a potential macro candidate composed by $`o`$ and $`o'`$ (in this order), it must hold that neither $`o`$ nor $`o'`$ is a connected macro, $`o`$ has not any entGoal, $`o`$ has an entInit with a non-static predicate or $`o'`$ has an entGoal. Connected macros already capture coherent activities, so they do not have to be expanded. In other cases, original operators are chained starting by one having an entInit (with a non-static predicate) or ending by one having an entGoal. Moreover, an original operator having an entGoal can be only the last in the chain. So, outer entanglements serve as a heuristics for devising macros capturing a “meaningful” activity, i.e., those that come out of initial state or achieves goal predicates.

We require that $`o`$ is an achiever for $`o'`$ (i.e., the “chaining rule” in MacroFF), so we compute all substitutions for which it holds (Line 3) (arguments appearing in the definition of $`o'`$ can be substituted only for arguments appearing in the definition of $`o`$). If $`o`$ is not an achiever for $`o'`$, then no substitution is found (notice that if $`o`$ achieves a nullary predicate for $`o'`$, an empty substitution is found). The most specific substitution, i.e., the substitution which substitutes the largest number of arguments, is taken (Line 5). Then, a new macro $`ma`$ is created (Line 6) with entanglements considered in its encoding. If $`ma`$ passes the “usefulness check” (Line 7), $`ma`$ is added into the set of operators and we go back to Line 2. If $`ma`$ fails the “usefulness check” (Line 7), we go back to Line 4 and try the next most specific substitution, or (if no substitution left) try other macro candidates.

The usefulness of a potential macro $`ma`$ is assessed by the following checks. **First**, $`o`$ must not delete a predicate required by $`o'`$, otherwise the macro $`ma`$ is not sound. **Second**, $`ma`$ cannot contain mutex predicates in its precondition, since otherwise no instance of $`ma`$ is applicable in any point. A similar constraint has been used by DHG. **Third**, $`ma`$ cannot contain consecutive inverse (original) operators, that is, operators which reverse each other effects. **Fourth**, no operator can be present more than once in $`ma`$. This is a stronger form of “anti-recursion rule” (i.e., preventing recursions within macros such as <span class="sans-serif">Lift-Load-Lift-Load</span>) that was used by MUM. Our experience indicates that useful macros do not usually contain any of the original operators more than once. **Fifth**, $`ma`$ cannot contain more variants of some static predicate in the precondition than $`o`$ or $`o'`$ contains. It is not allowed, for instance, to have predicates <span class="sans-serif">(at ?h ?p1)</span> and <span class="sans-serif">(at ?h ?p2)</span> in the precondition of a <span class="sans-serif">Lift-Load</span> macro, since the original operators <span class="sans-serif">Lift</span> and <span class="sans-serif">Load</span> contain only one variant of the <span class="sans-serif">at</span> predicate. This is a stronger form of the “locality rule” used by Macro-FF, and helps macros to be focused on a single activity. **Sixth**, the number of components of Argument Matching Graph of $`ma`$ (AMG($`ma`$)) cannot be larger than that for $`o`$ or that for $`o'`$ (for original operators, we consider Simple Argument Matching Graphs). This constraint (derived by MUM) prevents generating macros with a large number of instances.

Out of the generated macros, OMA prefers (in this order) macros that have fewer possible instances, connected macros, or macros that contain less operators. Therefore, filtering is composed of the following steps. **First**, a macro $`ma`$ such that AMG($`ma`$)$`\geq \frac{\sum_{o\in O} \text{AMG}(o)}{|O|}`$ is filtered out ($`O`$ is a set of original operators). **Second**, macros are ordered according to their “potential utility”. A macro $`ma`$ is considered as “better” than a macro $`ma'`$ if: i) AMG($`ma`$)$`<`$AMG($`ma'`$), or ii) AMG($`ma`$)$`=`$AMG($`ma'`$), and $`ma`$ is connected, while $`ma'`$ is not, or iii) AMG($`ma`$)$`=`$AMG($`ma'`$), and Length($`ma`$)$`<`$Length($`ma'`$). Notice that Length($`ma`$) denotes the number of original operators incorporated in $`ma`$. Finally, top $`k`$ macros are selected ($`k`$ is a OMA parameter)[^3].

# Experimental Analysis

The aims of this experimental analysis are: i) to evaluate the effectiveness of OMA, with respect to increasing the speed and coverage of plan generation over a range of domains and planning engine combinations, and ii) to compare OMA to the state-of-the-art of conventional macro generation methods which have the benefit of training plans. All the experiments were run on 3.0 Ghz machine CPU with 4GB of RAM. The constants $`c_1`$, $`c_2`$, $`l`$ and $`k`$ (see the previous section) were set to 0.4, 1.0, $`\min(8,2\cdot|ops|)`$ and $`\min(4,|ops|)`$ respectively for all the benchmarks. They were set by considering results on a small set of problems/domains. In this experimental analysis, IPC score as defined in IPC-7 is used (Coles et al. 2012). For a planner $`\cal C`$ and a problem $`p`$, *Score*$`({\cal C},p)`$ is 0 if $`p`$ is unsolved, and $`1/(1 + \log_{10}(T_{p}({\cal C})/T^*_{p}))`$, where $`T_{p}({\cal C})`$ is the CPU-time needed by planner $`\cal C`$ to solve problem $`p`$ and $`T^*_{p}`$ is the CPU-time needed by the best considered planner, otherwise. The IPC score on a set of problems is given by the sum of the scores achieved on each considered problem.

<div class="center">

<table id="tab:cfr">
<caption>Cumulative IPC score, coverage, and average runtime of planners exploiting original (P) and OMA enhanced (O) problems. Average runtime considers only problems solved by both P and O, only. Results are cumulative with regards to domains (top table) or planners (bottom table). The best results in boldface.</caption>
<tbody>
<tr>
<td style="text-align: left;"></td>
<td colspan="2" style="text-align: center;"><strong>IPC score</strong></td>
<td colspan="2" style="text-align: center;"><strong>Solved</strong></td>
<td colspan="2" style="text-align: center;"><strong>Runtime</strong></td>
</tr>
<tr>
<td style="text-align: left;">Domain</td>
<td style="text-align: center;">P</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">P</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">P</td>
<td style="text-align: center;">O</td>
</tr>
<tr>
<td style="text-align: left;">Floortile</td>
<td style="text-align: center;">29.9</td>
<td style="text-align: center;"><span><strong>47.7</strong></span></td>
<td style="text-align: center;">32</td>
<td style="text-align: center;"><span><strong>48</strong></span></td>
<td style="text-align: center;">28.0</td>
<td style="text-align: center;"><span><strong>21.6</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">GED</td>
<td style="text-align: center;"><span><strong>80.0</strong></span></td>
<td style="text-align: center;">76.4</td>
<td style="text-align: center;"><span><strong>86</strong></span></td>
<td style="text-align: center;">84</td>
<td style="text-align: center;"><span><strong>69.4</strong></span></td>
<td style="text-align: center;">72.5</td>
</tr>
<tr>
<td style="text-align: left;">Hiking</td>
<td style="text-align: center;"><span><strong>62.9</strong></span></td>
<td style="text-align: center;">60.0</td>
<td style="text-align: center;"><span><strong>64</strong></span></td>
<td style="text-align: center;">61</td>
<td style="text-align: center;">70.8</td>
<td style="text-align: center;"><span><strong>65.4</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">Parking</td>
<td style="text-align: center;">11.2</td>
<td style="text-align: center;"><span><strong>25.0</strong></span></td>
<td style="text-align: center;">12</td>
<td style="text-align: center;"><span><strong>25</strong></span></td>
<td style="text-align: center;">206.7</td>
<td style="text-align: center;"><span><strong>148.0</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">Transport</td>
<td style="text-align: center;"><span><strong>43.9</strong></span></td>
<td style="text-align: center;">41.5</td>
<td style="text-align: center;"><span><strong>44</strong></span></td>
<td style="text-align: center;">43</td>
<td style="text-align: center;"><span><strong>73.5</strong></span></td>
<td style="text-align: center;">78.9</td>
</tr>
<tr>
<td style="text-align: left;">Planner</td>
<td style="text-align: center;">P</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">P</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">P</td>
<td style="text-align: center;">O</td>
</tr>
<tr>
<td style="text-align: left;">ArvandHerd</td>
<td style="text-align: center;">32.6</td>
<td style="text-align: center;"><span><strong>36.9</strong></span></td>
<td style="text-align: center;">34</td>
<td style="text-align: center;"><span><strong>38</strong></span></td>
<td style="text-align: center;">153.2</td>
<td style="text-align: center;"><span><strong>146.3</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">Bfs-f</td>
<td style="text-align: center;">16.7</td>
<td style="text-align: center;"><span><strong>20.6</strong></span></td>
<td style="text-align: center;">18</td>
<td style="text-align: center;"><span><strong>21</strong></span></td>
<td style="text-align: center;">62.6</td>
<td style="text-align: center;"><span><strong>44.3</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">Cedalion</td>
<td style="text-align: center;">36.5</td>
<td style="text-align: center;"><span><strong>53.5</strong></span></td>
<td style="text-align: center;">38</td>
<td style="text-align: center;"><span><strong>54</strong></span></td>
<td style="text-align: center;">107.8</td>
<td style="text-align: center;"><span><strong>98.1</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">Freelunch</td>
<td style="text-align: center;">11.9</td>
<td style="text-align: center;"><span><strong>12.7</strong></span></td>
<td style="text-align: center;">12</td>
<td style="text-align: center;"><span><strong>13</strong></span></td>
<td style="text-align: center;">30.3</td>
<td style="text-align: center;"><span><strong>28.4</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">Mpc</td>
<td style="text-align: center;"><span><strong>44.3</strong></span></td>
<td style="text-align: center;">34.6</td>
<td style="text-align: center;"><span><strong>45</strong></span></td>
<td style="text-align: center;">35</td>
<td style="text-align: center;">42.3</td>
<td style="text-align: center;"><span><strong>35.4</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">34.1</td>
<td style="text-align: center;"><span><strong>40.8</strong></span></td>
<td style="text-align: center;">36</td>
<td style="text-align: center;"><span><strong>43</strong></span></td>
<td style="text-align: center;">73.2</td>
<td style="text-align: center;"><span><strong>71.7</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">Yahsp3</td>
<td style="text-align: center;"><span><strong>51.7</strong></span></td>
<td style="text-align: center;">51.4</td>
<td style="text-align: center;">55</td>
<td style="text-align: center;"><span><strong>57</strong></span></td>
<td style="text-align: center;"><span><strong>14.5</strong></span></td>
<td style="text-align: center;">27.3</td>
</tr>
</tbody>
</table>

</div>

## Results of Macros Use

Since macros primarily aim at speeding-up the planning process, we decided to use the same methodology for evaluating the performance as the one used in the Agile track of the last International Planning Competition (IPC-8). We have considered all the benchmark domains from this track. As benchmarking planners, we chose the top 7 performing planners of the Agile track, namely, Yahsp3, Mpc, Probe, Bfs-f, Cedalion, Freelunch, and Arvandherd. The interested reader can find description of planners in the IPC booklet (Vallati et al. 2014). Different versions of a planner were not included. A runtime cutoff of 300 CPU seconds (as in Agile track) was used.

CPU-time required by OMA for learning and unfolding macros is usually smaller than 0.1 seconds, and is included. In Floortile, GED, and Parking, macros were found for each problem, while in Transport and Hiking, respectively in 5 and 13 instances. Usually, between 1 and 3 macros were generated per problem, and they included 2 or 3 operators. On the other hand, in Barman, Child-Snack, Tetris, Thoughtful, and Visitall no macros were found in any of the benchmarks, often because no entanglements were generated. The remaining domains include features that are not currently supported (e.g., conditional effects). Notice that failing to find macros leaves the domain and problem encoding the same as the original one, and has negligible impact on CPU time.

Results of the evaluation are presented in Table <a href="#tab:cfr" data-reference-type="ref" data-reference="tab:cfr">1</a>, where we compared the performance achieved by planners exploiting OMA against their performance on original formulations. Values consider domains in which OMA generated at least one macro for at least one problem, only. Generally, we can see that macros improved performance of the planners except Mpc, where macros performed very poorly in the GED domain. From the domains perspective, the performance in Floortile and Parking have been improved considerably for most of the planners, while in the rest of the domains it has remained nearly the same. Regarding plan quality, 47% of the solved problems have same quality, while using macros improved quality in 22%. Concerning domains, only in GED we observed that some planners provided often worse quality solutions when using macros. Figure <a href="#fig:scatter" data-reference-type="ref" data-reference="fig:scatter">1</a> provides a better overview of the impact of OMA online macros on planners’ performance. It can be seen that online macros improves performance of the planners in most of the cases, both in terms of runtime and coverage (see the right edge of the graph). It is worth noting that many original problems are quickly solved, without leaving much space for improvements.

<figure id="fig:scatter" data-latex-placement="t">
<img src="figures/scatter-nolog.jpg" />
<figcaption>CPU time of planners exploiting problems extended with online macros (y-axis) w.r.t original problem formulation (x-axis) for all the considered benchmarks.</figcaption>
</figure>

## Comparison with other Online Technique

We compared OMA with Marvin (Coles et al. 2007), a state-of-the-art planner-specific online macro learning technique. For the comparison, we used the same benchmarks and the same methodology as in the Agile track of the IPC-8 (as in the previous subsection). Although Marvin is able to carry macros forward (i.e., macros learnt in one problem can be used for solving another problem), we did not use this feature in order to provide fair comparison.

On considered benchmarks the overall difference of IPC scores with respect to original encodings is $`-20.7`$ for Marvin and $`-4.5`$ for OMA (we used the Marvin implementation of FF). OMA did not perform very well in Hiking and Floortile, while Marvin was considerably worse in the Barman domain, where OMA did not generate any macro. It is worth noting that FF did not solve a large number of benchmark instances and, therefore, it might not be sufficient to draw conclusions.

## Comparison with Offline Technique

In order to compare OMA with a state-of-the-art approach that extract macros offline, we compare it against MUM (Chrpa et al. 2014). For avoiding issues related to a possible selection bias of training problems, and to consider a broader range of benchmarks, the comparison has been run using the same setup that Chrpa et al. (2014) used in their analysis. Therefore, we use all the benchmark instances used in the learning track of IPC-7. As benchmarking planners we use Metric-FF (Hoffmann and Nebel 2001), LPG-td (Gerevini et al. 2003), LAMA-11 (Richter and Westphal 2010), Mp (Rintanen 2012) and Probe (Lipovetzky and Geffner 2011). A runtime cutoff of 900 CPU seconds (as in learning tracks of IPC) was used. Table <a href="#tab:cfr2" data-reference-type="ref" data-reference="tab:cfr2">2</a> shows the results of such comparison, in terms of improvement gap between performance achieved by using original domain formulation and reformulation that include macros (respectively, MUM or OMA). Remarkably, OMA macros are able to improve the performance of planners in terms of both coverage and runtime, and never decrease their overall performance. Surprisingly, out of 5 planers, two of them (LPG and Probe) performed better on online macros than offline ones generated by MUM. In terms of per-domain analysis, in Barman none of the methods extracted any macro. OMA performed considerably well in BW and Parking and considerably outperformed MUM. In BW, in some cases no macro was extracted by MUM because of the poor quality of training plans. In the other domains OMA’s performance was nearly the same as for original problems.

<div class="center">

<table id="tab:cfr2">
<caption><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="normal">Δ</mi><annotation encoding="application/x-tex">\Delta</annotation></semantics></math> of performance between planners exploiting macros and original domain models. M stands for offline macros learned by MUM technique, O for online macros.</caption>
<tbody>
<tr>
<td style="text-align: left;"></td>
<td colspan="2" style="text-align: center;"><strong><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="normal">Δ</mi><annotation encoding="application/x-tex">\Delta</annotation></semantics></math> IPC score</strong></td>
<td colspan="2" style="text-align: center;"><strong><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi mathvariant="normal">Δ</mi><annotation encoding="application/x-tex">\Delta</annotation></semantics></math> Solved</strong></td>
</tr>
<tr>
<td style="text-align: left;">Domain</td>
<td style="text-align: center;">M</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">M</td>
<td style="text-align: center;">O</td>
</tr>
<tr>
<td style="text-align: left;">Bw</td>
<td style="text-align: center;">30.0</td>
<td style="text-align: center;"><span><strong>73.3</strong></span></td>
<td style="text-align: center;">19</td>
<td style="text-align: center;"><span><strong>49</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">Depots</td>
<td style="text-align: center;"><span><strong>24.3</strong></span></td>
<td style="text-align: center;">0.2</td>
<td style="text-align: center;"><span><strong>13</strong></span></td>
<td style="text-align: center;">-5</td>
</tr>
<tr>
<td style="text-align: left;">Gripper</td>
<td style="text-align: center;"><span><strong>59.0</strong></span></td>
<td style="text-align: center;">-0.7</td>
<td style="text-align: center;"><span><strong>63</strong></span></td>
<td style="text-align: center;">4</td>
</tr>
<tr>
<td style="text-align: left;">Parking</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;"><span><strong>22.7</strong></span></td>
<td style="text-align: center;">–</td>
<td style="text-align: center;"><span><strong>21</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">Rovers</td>
<td style="text-align: center;"><span><strong>6.5</strong></span></td>
<td style="text-align: center;">–</td>
<td style="text-align: center;"><span><strong>12</strong></span></td>
<td style="text-align: center;">–</td>
</tr>
<tr>
<td style="text-align: left;">Satellite</td>
<td style="text-align: center;">-2.9</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;"><span><strong>2</strong></span></td>
<td style="text-align: center;">–</td>
</tr>
<tr>
<td style="text-align: left;">Spanner</td>
<td style="text-align: center;"><span><strong>12.8</strong></span></td>
<td style="text-align: center;">–</td>
<td style="text-align: center;"><span><strong>16</strong></span></td>
<td style="text-align: center;">–</td>
</tr>
<tr>
<td style="text-align: left;">TPP</td>
<td style="text-align: center;"><span><strong>14.6</strong></span></td>
<td style="text-align: center;">3.1</td>
<td style="text-align: center;"><span><strong>9</strong></span></td>
<td style="text-align: center;">1</td>
</tr>
<tr>
<td style="text-align: left;">Planner</td>
<td style="text-align: center;">M</td>
<td style="text-align: center;">O</td>
<td style="text-align: center;">M</td>
<td style="text-align: center;">O</td>
</tr>
<tr>
<td style="text-align: left;">FF</td>
<td style="text-align: center;"><span><strong>35.5</strong></span></td>
<td style="text-align: center;">3.0</td>
<td style="text-align: center;"><span><strong>35</strong></span></td>
<td style="text-align: center;">2</td>
</tr>
<tr>
<td style="text-align: left;">LAMA</td>
<td style="text-align: center;"><span><strong>85.3</strong></span></td>
<td style="text-align: center;">19.1</td>
<td style="text-align: center;"><span><strong>77</strong></span></td>
<td style="text-align: center;">14</td>
</tr>
<tr>
<td style="text-align: left;">LPG</td>
<td style="text-align: center;">-30.8</td>
<td style="text-align: center;"><span><strong>9.5</strong></span></td>
<td style="text-align: center;">-13</td>
<td style="text-align: center;"><span><strong>4</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">Mp</td>
<td style="text-align: center;"><span><strong>34.1</strong></span></td>
<td style="text-align: center;">17.9</td>
<td style="text-align: center;"><span><strong>33</strong></span></td>
<td style="text-align: center;">18</td>
</tr>
<tr>
<td style="text-align: left;">Probe</td>
<td style="text-align: center;">20.9</td>
<td style="text-align: center;"><span><strong>40.3</strong></span></td>
<td style="text-align: center;">6</td>
<td style="text-align: center;"><span><strong>23</strong></span></td>
</tr>
</tbody>
</table>

</div>

## Discussion

In summary, OMA demonstrated that in most cases we can improve the performance of planning engines by exploiting macros learned in a very quick and effective pre-processing step. The time needed for identifying macros and extending the domain and problem models is marginal (usually tens of milliseconds), which, in contrary to offline macro learning methods brings a lot of flexibility. The results indicate that OMA can be successful on a number of domains (e.g., Parking, BW), in which it was able to generate very useful macros, while in the others achieved performance is comparable – neither much better nor much worse – to those achievable by using original models. Of course, this observation might be related to a kind of conservative strategy OMA uses for generating and filtering macros – heavily focusing on the number of their possible instances.

The space of macros OMA can generate is huge (infinite, if macros’ length is not limited). The only actual hard constraint that can be used for pruning the “macro” space is soundness (i.e., within the macro, an operator cannot delete a predicate required by another operator). Even macros having mutex predicates in their preconditions might be useful, for instance, while computing heuristics on delete-relaxed Planning Graph, as showed by Newton et al. (2007) ((2007)). Overall, the rules OMA used for generating and filtering macros provided a good guidance for identifying useful macros.

We observed that OMA does not perform well in ‘Logistic’-like domains. It often did not generate macros such as <span class="sans-serif">load-move-unload</span>, or generated some counter-intuitive and possibly useless macros (e.g. <span class="sans-serif">move-load-unload</span>). In the Gripper domain, MUM generated only the macro <span class="sans-serif">pick-move-drop</span>, while OMA generated macros such as <span class="sans-serif">pick-drop</span>. Therefore, the rules for pruning the space of macros do not filter all the potentially useless macros; extending domain models with useless macros lead to decrementing performance. However, we should not forget that the usefulness of types of macro might heavily depend on the specific formulation of the domain (e.g., vehicle capacity, road network) and, to some extent, on the planner that will exploit them.

# Conclusions

In this paper we introduced OMA, a method for online generation of macros that can be wrapped around standard planning engines. An extensive empirical evaluation shows that OMA improves the performance of planning engines by reducing the time to generate plans and increasing the number of solved problems, on benchmarks from IPC-8 (agile track) and IPC-7 (learning track). Interestingly, OMA outperformed Marvin –a planner-specific macro generating method– and in some cases also MUM –an offline macro generating method– despite their clear advantages. OMA is thus a good alternative for situations, where it is not possible to use an offline technique to generate macros.

As part of future research, we want to investigate the exploitation of predictive models based on planning features – real numbers that characterise some aspects of a planning problem – (Cenamor et al. 2013; Fawcett et al. 2014) for improving the selection of macros.

**Acknowledgements** The research was funded by the UK EPSRC Autonomous and Intelligent Systems Programme (grant no. EP/J011991/1). The authors would like to acknowledge the use of the University of Huddersfield Queensgate Grid in carrying out this work.

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-dhg" class="csl-entry">

Armano, G., G. Cherchi, and E. Vargiu. 2004. “Automatic Generation of Macro-Operators from Static Domain Analysis.” *Proceedings of ECAI*, 955–56.

</div>

<div id="ref-macroff" class="csl-entry">

Botea, A., M. Enzenberger, M. Müller, and J. Schaeffer. 2005. “Macro-FF: Improving AI Planning with Automatically Learned Macro-Operators.” *Journal of Artificial Intelligence Research (JAIR)* 24: 581–621.

</div>

<div id="ref-isabel" class="csl-entry">

Cenamor, I., T. De La Rosa, and F. Fernández. 2013. “Learning Predictive Models to Configure Planning Portfolios.” *Proceedings of ICAPS-PAL*, 14–22.

</div>

<div id="ref-my_sara" class="csl-entry">

Chrpa, L., and R. Barták. 2009. “Reformulating Planning Problems by Eliminating Unpromising Actions.” *Proceedings of SARA*, 50–57.

</div>

<div id="ref-my_ecai" class="csl-entry">

Chrpa, L., and T. L. McCluskey. 2012. “On Exploiting Structures of Classical Planning Problems: Generalizing Entanglements.” *Proceedings of ECAI*, 240–45.

</div>

<div id="ref-my_icaps2" class="csl-entry">

Chrpa, L., M. Vallati, and T. L. McCluskey. 2014. “MUM: A Technique for Maximising the Utility of Macro-Operators by Constrained Generation and Use.” *Proceedings of ICAPS*, 65–73.

</div>

<div id="ref-ipc7" class="csl-entry">

Coles, A., A. Coles, A. G. Olaya, et al. 2012. “A Survey of the Seventh International Planning Competition.” *AI Magazine* 33: 83–88.

</div>

<div id="ref-ma2" class="csl-entry">

Coles, A., M. Fox, and A. Smith. 2007. “Online Identification of Useful Macro-Actions for Planning.” *Proceedings of ICAPS*, 97–104.

</div>

<div id="ref-prep" class="csl-entry">

Dawson, C., and L. Siklóssy. 1977. “The Role of Preprocessing in Problem Solving Systems.” *Proceedings of IJCAI*, 465–71.

</div>

<div id="ref-mauro" class="csl-entry">

Fawcett, C., M. Vallati, F. Hutter, J. Hoffmann, H. H. Hoos, and K. Leyton-Brown. 2014. “Improved Features for Runtime Prediction of Domain-Independent Planners.” *Proceedings of ICAPS*, 355–59.

</div>

<div id="ref-strips" class="csl-entry">

Fikes, R., and N. J. Nilsson. 1971. “STRIPS: A New Approach to the Application of Theorem Proving to Problem Solving.” *Artificial Intelligence* 2 (3/4): 189–208.

</div>

<div id="ref-lpg" class="csl-entry">

Gerevini, A. E., A. Saetti, and I. Serina. 2003. “Planning through Stochastic Local Search and Temporal Action Graphs.” *Journal of Artificial Intelligence Research (JAIR)* 20: 239–90.

</div>

<div id="ref-apl" class="csl-entry">

Ghallab, M., D. Nau, and P. Traverso. 2004. *Automated Planning, Theory and Practice*. Morgan Kaufmann.

</div>

<div id="ref-ff" class="csl-entry">

Hoffmann, J., and B. Nebel. 2001. “The FF Planning System: Fast Plan Generation through Heuristic Search.” *Journal of Artificial Intelligence Research (JAIR)* 14: 253–302.

</div>

<div id="ref-probe" class="csl-entry">

Lipovetzky, Nir, and Hector Geffner. 2011. “Searching for Plans with Carefully Designed Probes.” *Proceedings of ICAPS*, 154–61.

</div>

<div id="ref-McCPort" class="csl-entry">

McCluskey, T. L., and J. M. Porteous. 1997. “Engineering and Compiling Planning Domain Models to Promote Validity and Efficiency.” *Artificial Intelligence* 95 (1): 1–65.

</div>

<div id="ref-minton" class="csl-entry">

Minton, S. 1988. “Quantitative Results Concerning the Utility of Explanation-Based Learning.” *Proceedings of AAAI*, 564–69.

</div>

<div id="ref-ma" class="csl-entry">

Newton, M. A. H., J. Levine, M. Fox, and D. Long. 2007. “Learning Macro-Actions for Arbitrary Planners and Domains.” *Proceedings of ICAPS*, 256–63.

</div>

<div id="ref-lama" class="csl-entry">

Richter, S., and M. Westphal. 2010. “The LAMA Planner: Guiding Cost-Based Anytime Planning with Landmarks.” *Journal Artificial Intelligence Research (JAIR)* 39: 127–77.

</div>

<div id="ref-mp" class="csl-entry">

Rintanen, J. 2012. “Engineering Efficient Planners with SAT.” *Proceedings of ECAI*, 684–89.

</div>

<div id="ref-ipc8" class="csl-entry">

Vallati, M., L. Chrpa, and T. L. McCluskey. 2014. *The Eighth International Planning Competition. Description of Participant Planners of the Deterministic Track*.

</div>

</div>

[^1]: including negative equality

[^2]: For domain models, where action cost is not explicitly enabled, every operator $`o`$ has implicitly $`\mbox{\it cost}(o)=1`$.

[^3]: If $`k`$ is too high, we might keep many useless macros.
