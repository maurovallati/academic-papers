---
title: "Reformulation techniques for automated planning: a systematic review"
authors: ["Diaeddin Alarnaouti", "George Baryannis", "Mauro Vallati"]
venue: "Knowl. Eng. Rev."
year: 2023
type: "journal"
doi: "10.1017/S0269888923000097"
url: "https://doi.org/10.1017/S0269888923000097"
volume: "38"
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:journals/ker/AlarnaoutiBV23"
abstract: "Automated planning is a prominent area of Artificial Intelligence, and an important component for intelligent autonomous agents. A cornerstone of domain-independent planning is the separation between planning logic, i.e. the automated reasoning side, and the knowledge model, that encodes a formal representation of domain knowledge needed to reason upon a given problem to synthesise a solution plan. Such a separation enables the use of reformulation techniques, which transform how a model is represented in order to improve the efficiency of plan generation. Over the past decades, significant research effort has been devoted to the design of reformulation techniques. In this paper, we present a systematic review of the large body of work on reformulation techniques for classical planning, aiming to provide a holistic view of the field and to foster future research in the area. As a tangible outcome, we provide a qualitative comparison of the existing classes of techniques, that can help researchers gain an overview of their strengths and weaknesses."
---

> **Author accepted manuscript.** Diaeddin Alarnaouti, George Baryannis, Mauro Vallati. Reformulation techniques for automated planning: a systematic review. Knowl. Eng. Rev., 2023.
> Published version: https://doi.org/10.1017/S0269888923000097

# Reformulation techniques for automated planning: a systematic review

Diaeddin Alarnaouti, George Baryannis, Mauro Vallati

## Abstract

Automated planning is a prominent area of Artificial Intelligence, and an important component for intelligent autonomous agents. A cornerstone of domain-independent planning is the separation between planning logic, i.e. the automated reasoning side, and the knowledge model, that encodes a formal representation of domain knowledge needed to reason upon a given problem to synthesise a solution plan. Such a separation enables the use of reformulation techniques, which transform how a model is represented in order to improve the efficiency of plan generation. Over the past decades, significant research effort has been devoted to the design of reformulation techniques. In this paper, we present a systematic review of the large body of work on reformulation techniques for classical planning, aiming to provide a holistic view of the field and to foster future research in the area. As a tangible outcome, we provide a qualitative comparison of the existing classes of techniques, that can help researchers gain an overview of their strengths and weaknesses.

# Introduction

Automated planning is a research discipline that addresses the problem of generating a totally- or partially-ordered sequence of actions that transform the environment from some initial state to a desired goal state. Within this discipline, domain-independent planning refers to those approaches that keep the knowledge model, the domain knowledge related to the problem at hand, separate from planning logic, that enables automated reasoning to generate plans. The development of domain-independent planners within the AI Planning community facilitates the use of this “off-the-shelf” technology for a wide range of applications, including UAV manoeuvring (Ramı́rez et al. 2018), space exploration (<span class="nocase">Ai-Chang et al.</span> 2004), and train dispatching (Cardellini et al. 2021). This is despite the complexity issues inherent in plan generation, which are exacerbated by the separation of planner logic from domain knowledge. On the other hand, this separation has the advantage that planning engines can be interchanged in a modular way, provided that they accept the same language for describing planning problems and deliver the same type of plans.

This modular approach has fostered the development of planning engines, as well as the design and exploitation of reformulation techniques. These refer to the ability to automatically re-formulate, re-represent or tune the domain model and/or a problem description, while keeping to the same input language, in order to increase the efficiency of a planning engine and expand the scope of problems solved (Riddle et al. 2011). The aim is to make these techniques independent of domain and planner to some degree (that is, applicable to a range of domains and planning engine technology), and use them to form a wrapper around a planner, improving its overall performance for the particular domain to which it is applied.

In the past few decades, a number of reformulation techniques have been introduced. This is particularly true for classical planning which, despite its intrinsic simplicity, provides an ideal ground to study and investigate planning techniques that can then be extended beyond a specific framework. For this reason, classical planning has been studied for several decades, and is still a focal point of research within the automated planning community, as evidenced by the papers devoted to it in the flagship conference, the International Conference on Automated Planning and Scheduling (ICAPS)[^1] and by the number of papers focusing on knowledge engineering for classical planning that are accepted at the Workshop on Knowledge Engineering for Planning and Scheduling (KEPS).

In this paper, we systematically review the state of the art of reformulation techniques for classical planning, with the aim of providing a holistic view of the field and answering the following research questions:

- What reformulation techniques have been proposed in literature?

- How can they be applied on an indicative planning problem?

- What are the particular strengths and weaknesses of each individual reformulation technique?

The main purpose of this review is to provide a qualitative comparison of the existing reformulation approaches, with the aim of helping experts and practitioners in identifying the most promising technique to be used, and to highlight research gaps that can foster further research in the area. Note that empirical analysis of the reviewed reformulation techniques is beyond the scope of this work due to the high variability, among different papers, of considered benchmarks, planning engines, and software/hardware infrastructure (Bocchese et al. 2018).

The remainder of this paper is organised as follows. Section <a href="#sec:background" data-reference-type="ref" data-reference="sec:background">2</a> the necessary background on planning and reformulation, and we introduce an example domain model to be used as a running example throughout the paper. Then, Section <a href="#sec:methodology" data-reference-type="ref" data-reference="sec:methodology">3</a> describes the methodology used for this literature review. Section <a href="#sec:ref" data-reference-type="ref" data-reference="sec:ref">4</a> is the main part of the review, presenting the existing reformulation techniques, and showing how they can be implemented on the running example. We then compare the reviewed techniques in Section <a href="#sec:qual" data-reference-type="ref" data-reference="sec:qual">5</a>, while in Section <a href="#sec:non" data-reference-type="ref" data-reference="sec:non">6</a> we briefly discuss some reformulation techniques that target non-classical planning problems. Finally, we provide conclusions and suggested directions for future research in the area of reformulation techniques for automated planning.

# Background

This section is devoted to providing the required background in terms of automated classical planning, the Gripper domain model used as a running example, and the notion of reformulation.

## Classical Planning

Classical planning is concerned with finding a (partially or totally ordered) sequence of actions transforming the static, deterministic and fully observable environment from the given initial state to a desired goal state (Ghallab et al. 2004).

In the classical representation, a *planning task* consists of a *planning domain model* and a *planning problem*, where the planning domain model describes the environment and defines planning operators while the planning problem defines concrete objects, an initial state and a set of goals. The environment is described by *predicates* that are specified via a unique identifier and terms (variable symbols or constants).

Formally, a *planning task* is a pair $`\Pi = (Dom_\Pi,Prob_\Pi)`$ where a *planning domain model* $`Dom_\Pi = (P_\Pi,Ops_\Pi)`$ is a pair consisting of a finite set of predicates $`P_\Pi`$ and planning operators $`Ops_\Pi`$, and a *planning problem* $`Prob_\Pi=(Objs_\Pi,I_\Pi,G_\Pi)`$ is a triple consisting of a finite set of objects $`Objs_\Pi`$, initial state $`I_\Pi`$ and goal $`G_\Pi`$.

Let $`ats_\Pi`$ be the set of all *atoms* that are formed from the predicates $`P_\Pi`$ by applying all possible substitution mappings from the predicate parameters (variable symbols) to the objects from $`Objs_\Pi`$. In other words, an atom is an *instance* of a predicate (in this article, when we use the term instance, we mean an instance that is fully *ground*). A *state* is a subset of $`ats_\Pi`$, and the *initial state* $`I_\Pi`$ is a distinguished state. The *goal* $`G_\Pi`$ is a non-empty subset of $`ats_\Pi`$, and a *goal state* is any state that contains the goal $`G_\Pi`$. Note that the semantics of *state* reflect the full observability of the environment; that is, for a state $`s`$, atoms present in $`s`$ are assumed to be true in $`s`$, while atoms not present in $`s`$ are assumed to be false in $`s`$.

*Planning operators* are “modifiers” of the environment. They consist of *preconditions*, i.e., what must hold prior to an operator’s application, and *effects*, i.e., what is changed after its application. We distinguish between *negative effects*, i.e., what becomes false, and *positive effects*, i.e., what becomes true after an operator’s application. *Actions* are instances of planning operators, i.e., an operator’s parameters, as well as corresponding variable symbols in its preconditions and effects, are substituted by objects (constants). Planning operators capture general types of activities that can be performed. While predicates can be instantiated to atoms to capture given relations between concrete objects, planning operators can be instantiated to actions to capture given activities between concrete objects.

A *planning operator* $`o=(\mbox{\it name}(o),\mbox{\it pre}(o),\mbox{\it eff}(o))`$ is specified such that $`\mbox{\it name}(o) =
\mbox{\it op\_name}(x_1, \dots, x_k)`$, where $`\mbox{\it op\_name}`$ is a unique identifier and $`x_1, \dots, x_k`$ are all the variable symbols (parameters) appearing in the operator, $`\mbox{\it pre}(o)`$ is a set of predicates representing its precondition, and $`\mbox{\it eff}(o)`$ represents its effects, divided into $`\mbox{\it eff}^-(o)`$ and $`\mbox{\it eff}^+(o)`$ (i.e., $`\mbox{\it eff}(o)=\mbox{\it eff}^-(o)\cup \mbox{\it eff}^+(o)`$) that are sets of predicates representing the operator’s negative and positive effects, respectively. *Actions* are instances of planning operators that are formed by substituting objects, which are defined in a planning problem, for operators’ parameters as well as for the corresponding variable symbols in operators’ preconditions and effects. An action $`a=(\mbox{\it pre}(a),\mbox{\it eff}^-(a)\cup\mbox{\it eff}^+(a))`$ is *applicable* in a state $`s`$ if and only if $`\mbox{\it pre}(a)\subseteq s`$. Application of $`a`$ in $`s`$, if possible, results in a state $`(s\setminus\mbox{\it eff}^-(a))\cup \mbox{\it eff}^+(a)`$.

A solution of a planning task is a sequence of actions transforming the environment from the given initial state to a goal state. A *plan* is a sequence of actions. A plan is a *solution* of a planning task $`\Pi`$, a *solution plan* of $`\Pi`$ in other words, if and only if a consecutive application of the actions from the plan starting in the initial state of $`\Pi`$ results in the goal state of $`\Pi`$.

The standardised language for describing classical planning tasks is PDDL (McDermott 2000), that was introduced in 1998 by the organisers of the first International Planning Competition,[^2] building on top of STRIPS (Fikes and Nilsson 1971) and the Action Description Language (ADL) (Pednault 1987).

## The Gripper Domain

As a running example in this paper, we consider the well-known Gripper domain model, initially introduced in the first International Planning Competition in 1998 by Jana Kohler (McDermott 2000). This domain was selected in this paper because of its simplicity, and due to its suitability for being reformulated. In a nutshell, the Gripper domain consists of a robot that has two grippers, and is tasked to moved a number of balls between two rooms. The domain model includes three operators:

Move:  
to move the robot between rooms.

Pick:  
to use a gripper to pick up a ball.

Drop:  
to drop a ball that the robot is holding in one of its grippers.

Figure <a href="#fig:gripper_domain" data-reference-type="ref" data-reference="fig:gripper_domain">1</a> shows the PDDL code of the domain model, including the relevant predicates and the three mentioned operators. Figure <a href="#fig:gripper_problem" data-reference-type="ref" data-reference="fig:gripper_problem">2</a> shows an example Gripper planning problem, where the robot has 2 grippers, and has to move 4 balls between the considered rooms. The initial state defines the initial position of balls and robot, and the initial status of the grippers. The goal section specifies the desired goal position of the 4 balls.

<figure id="fig:gripper_domain">
<pre><code>(:predicates (room ?r) (ball ?b) (gripper ?g) (at-robby ?r) (at ?b ?r) (free ?g) (carry ?o ?g))
    
(:action move
       :parameters  (?from ?to)
       :precondition (and  (room ?from) (room ?to) (at-robby ?from))
       :effect (and  (at-robby ?to) (not (at-robby ?from))))

(:action pick
       :parameters (?obj ?room ?gripper)
       :precondition  (and  (ball ?obj) (room ?room) (gripper ?gripper) (at ?obj ?room) 
                                            (at-robby ?room) (free ?gripper))
       :effect (and (carry ?obj ?gripper) (not (at ?obj ?room) (not (free ?gripper))))

(:action drop
       :parameters  (?obj  ?room ?gripper)
       :precondition  (and  (ball ?obj) (room ?room) (gripper ?gripper) 
       (carry ?obj ?gripper) (at-robby ?room))
       :effect (and (at ?obj ?room) (free ?gripper)  (not (carry ?obj ?gripper))))</code></pre>
<figcaption>The Gripper PDDL domain model.</figcaption>
</figure>

<figure id="fig:gripper_problem">
<pre><code>   (:objects rooma roomb ball4 ball3 ball2 ball1 left right)
   (:init (room rooma) (room roomb)
          (ball ball4) (ball ball3) (ball ball2) (ball ball1)
          (at-robby rooma)
          (free left) (free right)
          (at ball4 rooma) (at ball3 rooma) (at ball2 rooma) (at ball1 rooma)
          (gripper left) (gripper right))
   (:goal (and (at ball4 roomb) (at ball3 roomb) (at ball2 roomb) (at ball1 roomb)))</code></pre>
<figcaption>An example Gripper planning problem that consists of 4 balls to be carried from <code>rooma</code> to <code>roomb</code>.</figcaption>
</figure>

## Reformulation in Domain-Independent planning

Taking a general perspective, reformulation is a term meaning a change to the way in which one thinks about a problem, and it has been demonstrated to be a common practice employed also by people to tackle challenging problems (Riddle et al. 2013). A theoretical framework for describing reformulation schemes in automated planning has been presented by (Chrpa et al. 2012). Early research in the area of reformulation in AI started in the 1960s (Amarel 1968), and reformulation has rapidly become a major field of research. In the field of automated planning and, more general, of state-space search, reformulation is intended as a change of representation. Different representations of the same problem can result in different search spaces, and the use of reformulation techniques can allow to make a problem more amenable for a considered planning engine by providing a search space that is easier to be explored to find a goal state.

Focusing on automated planning, the domain-independent paradigm decouples reasoning from knowledge representation. This supports the use of reformulation techniques which can re-formulate, re-represent or tune the domain model and/or problem description, while keeping to the same input language, in order to increase the efficiency of a planning engine and expand the scope of problems solved. The idea is that these techniques are independent from application domain and planning engines (that is, applicable to a range of domains and planning engine technology), and use them to form a wrapper around a planner, improving its overall performance for the domain to which it is applied.

<figure id="fig:domain_independent" data-latex-placement="t">
![](figures/ref-wrapper.png)
<figcaption> <span id="fig:domain_independent" data-label="fig:domain_independent"></span> An overview of the use of a domain- and planner-independent reformulation technique.</figcaption>
</figure>

Figure <a href="#fig:domain_independent" data-reference-type="ref" data-reference="fig:domain_independent">3</a> gives an overview of the use of reformulation wrapper to modify the representation of a planning task in a domain- and planner-independent way that allows to reuse the same technique in any domain and with any engine that supports the considered formal language. In this review, we focus on classical planning reformulation approaches that aim at changing the representation of a planning task within the same formal language, with the goal of making the task more amenable for a given (class of) engines.

# Review Methodology

This section is devoted to presenting the methodology used for performing the literature review. To ensure deeper understanding of the reformulation approaches that are applicable in domain-independent classical planning, we applied a variation of the systematic literature review methodology as proposed by (Kitchenham and Charters 2017) for software engineering and previously applied for reviews of AI-related literature (Baryannis et al. 2019).

## Search strategy

The collection of literature concerning reformulation techniques in classical planning was performed through automated search using Google Scholar, Scopus and the University of Huddersfield library search engine (Summon). Two levels of keyword terms were utilised. On the first level, we used a disjunction (OR) of the following three keyword phrases: “classical planning reformulation”, “PDDL reformulation”, and “domain-independent reformulation”. On the basis of the techniques identified using the aforementioned keyword phrases, we provided a second level of keywords, to obtain all the relevant works for each of them. This second-level search was with the following keywords linked to one another by OR: “macro-operators”, “macro-actions”, “entanglements”, “actions elimination”, “bagged representation, “action schema splitting”, and “model configuration”.

The previously mentioned libraries were used equally as results vary between them. The covered time period is set from 1980 to January 2022. Notably, thanks to the introduction of the standardised PDDL language and the first edition of the International Planning Competition in 1998, most of the relevant work has been published after 2000.

To maximise coverage and completeness of the conducted search, two ancillary procedures were included: (1) checking reference lists of select primary studies (often referred to as backwards snowballing); and (2) identifying existing literature reviews on automated planning that may include reformulation (more details in Section <a href="#sec:relrev" data-reference-type="ref" data-reference="sec:relrev">[sec:relrev]</a>).

## Search scope

A series of inclusion and exclusion criteria frames the scope of this review, to ensure quality and relevance of the selected works. First, studies must be peer-reviewed and written in English. Then, they should contain a formal description of at least one reformulation technique for automated planning models, accompanied with an empirical analysis of the usefulness of the proposed technique. Third, the proposed reformulation technique must be domain-independent and must focus on classical planning. Fourth, the reformulation must accept planning models as input, and provide as output models that can be processed by domain-independent classical planning engines. It should be noted that the last point excludes some well-known approaches such as DISCOPLAN (Gerevini and Schubert 1998) and TIM (Fox and Long 1998), that do not allow to include the extracted knowledge in planning models. While the main focus of the review is on techniques for reformulating classical PDDL lifted models, here we also include works proposed before the introduction of the language, and that propose techniques for reformulating STRIPS (Fikes and Nilsson 1971) models; for the purposes of this review these can be considered to be similar in nature to PDDL ones.

A search based on the keywords and the engines described in Section <a href="#sec:strat" data-reference-type="ref" data-reference="sec:strat">3.1</a> yields several thousands of results. By carefully and thoroughly applying all aforementioned criteria and ancillary search strategies, and by considering also abstracts of the identified studies, $`54`$ studies remain and are analysed in the rest of this paper. For the sake of readability, the selected studies are divided into different classes, presented in Section <a href="#sec:ref" data-reference-type="ref" data-reference="sec:ref">4</a>, according to the reformulation approach that they present.

## Related surveys

 <span id="sec:relrev" data-label="sec:relrev"></span> The main motivation behind this systematic review is the limited amount of works covering the field of domain-independent reformulation for automated planning. The most relevant published work is a survey of machine learning methods for automated planning (Jiménez et al. 2012) where a section is dedicated to macro-actions. This survey covers only 4 studies that are also covered in this paper, published between 1977 and 2007. The work of (Long et al. 2002) provides a definition of reformulation for automated planning, and briefly discusses some ways in which it has been applied in the field, though it also includes cases not within the scope of this review. To the best of our knowledge, this review is the first attempt at systematically analysing reformulation approaches for automated planning.

# Reformulation Techniques for Classical Planning

In this section we present the reviewed studies, classified according to the implemented reformulation approach. For each approach, we also provide an example of applying the reformulation approach to the Gripper domain.

## Entanglements

The entanglements approach was firstly introduced in (Chrpa and Barták 2009), and aims at removing useless actions from a ground planning task, to reduce the branching factor of a task at hand. Such useless actions are identified by analysing the relationship between predicates of the problem, and operators. In a nutshell, the idea is to change the representation of a planning task so that only potentially useful actions can be grounded and considered during search.

In literature, two main classes of entanglements have been proposed: outer and inner. Outer entanglements (Chrpa and McCluskey 2012; Chrpa et al. 2018) identify useless actions on the basis of their relationships with predicates from the initial state or the goal state. Inner entanglements (Chrpa et al. 2019) focus instead on the relation between pairs of actions. There are two types of inner entanglements: *entanglements by preceding*, which defines the case where a certain predicate is required by an operator as a precondition, and *entanglements by succeeding*, which denotes the case where a particular operator makes a predicate available as one of its effects.

According to the results presented in (Chrpa et al. 2012), exactly finding entanglements is as hard as solving the planning task itself. For this reason, most of the work in literature focuses on approximate approaches for identifying entanglement relations. To exemplify how entanglements can reformulate a given planning task, here we show how the Gripper domain can be modified by entanglements by init for the operator `pick`. The basis of entanglement in this case for the particular encoding is that it is useful to perform a `pick` action only on balls that are in the initial room. In any other occasion, the `pick` action should not be considered. The relationship is therefore captured by the `(at ?b ?r)` predicate, that indicates the position of a ball and is a precondition of the considered operator. To implement the entanglement, a new predicate $`p^{\prime}`$ `(at-ent ?b ?r)` should be created and added to the domain model, having the same arguments of `(at ?b ?r)`. The `pick` operator should be modified by adding $`p^{\prime}`$ as a precondition. In the initial state description of the problem, an additional $`p^{\prime}`$ predicate should be created for each existing `(at ?b ?r)`. This is similar in nature to the auxiliary predicate added to preconditions to account for unforeseen circumstances to address the qualification problem in service specifications (Baryannis et al. 2017; Baryannis and Plexousakis 2013) An excerpt of the modified domain and problem models is presented in Figure <a href="#fig:outer_ent" data-reference-type="ref" data-reference="fig:outer_ent">4</a>.

<figure id="fig:outer_ent">
<pre><code>(:predicates ... (at-ent ?obj ?room))
...
(:action pick
       :parameters (?obj ?room ?gripper)
       :precondition  (and  (ball ?obj) (room ?room) (gripper ?gripper) (at ?obj ?room) 
       (at-ent ?obj ?room) (at-robby ?room) (free ?gripper))
       :effect (and (carry ?obj ?gripper) (not (at ?obj ?room) (not (free ?gripper))))
...)
....
(:init ... (at ball4 rooma) (at ball3 rooma) (at ball2 rooma) (at ball1 rooma) ... 
(at-ent ball4 rooma) (at-ent ball3 rooma) (at-ent ball2 rooma) (at-ent ball1 rooma))
...</code></pre>
<figcaption><span id="fig:outer_ent" data-label="fig:outer_ent"></span> An excerpt of the modified Gripper planning task when the <code>pick</code> operator is entangled by init on the basis of the <code>at</code> predicate.</figcaption>
</figure>

## Macro-Operators

Macro-operators (macros) represent a well-known and well-studied technique for enhancing performance of planning engines. In a nutshell, macros encapsulate sequences of (primitive) planning operators. Macros are encoded as ordinary planning operators and, hence, they can be added into planning domain models. Macros, informally speaking, provide short-cuts in the state space and, consequently, planning engines can generate plans in a smaller number of steps. This comes at the cost of an increased branching factor, since macros often have many more instances than primitive operators and thus their use might introduce additional overheads as well as larger memory requirements.

The notion of macros can be traced back to 1970s and 1980s. REFLECT (Dawson and Siklossy 1977) builds macros from pairs of primitive operators that can be applied in sequence and share at least one argument. Macro Problem Solver (Korf 1985) is capable of learning macros for achieving particular non-serialisable sub-goals (e.g. in Rubik’s cube). MORRIS (Minton 1985) learns macro-operators from parts of plans appearing frequently (S-macros) or being potentially useful despite having low priority (T-macros). FM (McCluskey 1987) learns sequences of operators frequently used together, and combines them in potentially long sequences called chunks. MACLEARN (Iba 1985; Iba 1989) is a heuristic approach for learning re-usable macros for solving puzzle problems; the system includes three subcomponents that are in charge of proposing promising macros and testing their usefulness for solving problems.

The first International Planning Competition, held in 1998, introduces PDDL that became the "de facto" standard language for planning models. The introduction of a language supported the design and testing of approaches for the generation and identification of macros, that started to thrive. MacroFF (Botea et al. 2005), based on the well-known FF planning engine (Hoffmann and Nebel 2001), generates macros according to a number of pre-defined rules (e.g., the “locality rule”) that apply on adjacent actions in training plans. MacroFF is capable of generating planner-independent macros, that can be added to domain models as standard operators, or planner-specific macros for FF, that can be provided as additional input to the planning engine. DHG (Armano et al. 2004) is able to learn macro-operators from static domain analysis by exploring a graph of dependencies between operators. WIZARD (Newton and Levine 2007) is a framework that exploits genetic programming to create macros; starting from the primitive operators of the domain model, WIZARD leverages genetic algorithms to combine them into useful macros for a given planning engine. (Lukáš Chrpa 2010) propose an approach for identifying suitable macros by looking at action dependencies in generated plans. (Dulac et al. 2013) propose to exploit n-gram algorithm to analyse training plans to automatically learn macros.

DBMP/S (Hofmann et al. 2017) applies Map Reduce for learning macros from a large training plan databases. More recently, the same authors propose an approach for generating macros for ADL domain models, that includes PDDL features that are rarely supported by more traditional methods (Hofmann et al. 2020). CAP (Asai and Fukunaga 2015) exploits component abstraction, that allows to cluster together similar objects (introduced by MacroFF), for generating sub-goal specific macros. In other words, CAP divides complex planning problems into independent sub-problems by abstracting the components of the original problem. Then it finds sub-plans for each sub-problem, and connects the actions of every sub-plan into a solo macro operator. BloMa (Chrpa and Siddiqui 2015) leverages block deordering, which rearranges plans into “blocks” that can no longer be deordered (Siddiqui and Haslum 2012), for generating longer macros. In particular, BloMa generates a large pool of macros from “macroblocks”, which are derived from “blocks” by applying a set of rules. (Chrpa and Vallati 2019) introduce the idea of critical section macros, that are inspired by parallel computing critical sections; such macros aim at capturing a whole activity that deals with a limited resource (or more limited resources). Finally, (Castellanos-Paez et al. 2021a, 2021b) introduce ERA, an approach for extracting macros from plans that is based on pattern mining; an important feature of ERA is its ability to identify macros even if the included operators are not always adjacent in the considered plans.

A different line of work looks into exploiting the notion of entanglements to identify promising macros. (Lukas Chrpa 2010) focuses on combining both macro-operators and entanglements in order to get the benefit behind each of them, as macros can reduce the size of the search space whereas the usage of entanglements is capable of reducing the branching factor which may occur because of the generated instances of macros. (Chrpa et al. 2013) propose an automated approach that combine two primitive operators that are linked by inner entanglement relationships, and leverages on such relationships to eliminate one or both of the primitive operators from the domain model. MUM (Chrpa et al. 2014) is a learning system that exploits outer entanglements as heuristics in the process of generating macros. Macros generated by MUM have a limited number of instances, specifically, the number of macro instances has to be in the same order of magnitude as the number of primitive operator instances. OMA (Chrpa, Vallati, et al. 2015) is capable of generating macros online, i.e. without the need for offline training, by considering entanglement relations between operators of the domain model.

Notably, there is also a line of work that considers the problem of identifying the best (set of) macros to be used, given an initial pool of candidates. (Alhossaini and Beck 2013) select problem-specific macros from a given pool of macros (hand-coded or generated by another technique) using a specifically trained predictor. ASAP (Vallati et al. 2013) uses a set of provided training plans to identify the best combination of planning engine and macro set (also considering entanglements) to be used on a given domain. PbP (Gerevini et al. 2014) uses statistical tests to identify the most promising portfolio of planning engines and macro actions to be used for solving challenging planning instance. Finally, MeVo (Vallati et al. 2020), given a large pool of macros, can evolve over time the best set of macros to be used by a planning engine for solving a continuous stream of problems from a considered domain. This features allows MeVo to overcome the issue of having training instances that are not representative of the testing ones.

Technically speaking, the way in which a macro-operator is generated by assembling two operators is straightforward and quite similar to the way composition works in the case of services (Baryannis and Plexousakis 2014). Considering two operators $`a_{i}`$ and $`a_{j}`$, the resulting macro encapsulating their execution in sequence can be generated as follows:

$`pre\left(a_{i, j}\right)=Pre\left(a_{i}\right) \cup\left(Pre\left(a_{j}\right) \backslash eff^{+}\left(a_{i}\right)\right)`$

$`eff^{-}\left(a_{i, j}\right)=\left(eff^{-}\left(a_{i}\right) \cup eff^{-}\left(a_{j}\right)\right) \backslash eff^{+}\left(a_{j}\right)`$

$`eff^{+}\left(a_{i, j}\right)=\left(eff^{+}\left(a_{i}\right) \cup eff^{+}\left(a_{j}\right)\right) \backslash eff^{-}\left(a_{j}\right)`$\
More than two operators can be encapsulated in a single macro by iteratively repeating the described process. Figure <a href="#fig:fig_macros" data-reference-type="ref" data-reference="fig:fig_macros">5</a> shows the macro-operator `pick-move-drop` for the Gripper domain model. It has been generated by composing the primitive operators `pick`, `move`, and `drop`, with the idea of providing a single operator that can represent a whole movement of a ball from its initial position to its goal position. It can be added to the original domain model, and planning engines will take it into account when solving a given planning task. Notably, the resulting plans may include the macro operator and therefore, to be valid with regards to the original domain model, will need to be parsed.

<figure id="fig:fig_macros" data-latex-placement="t">
<pre><code>    (:action pick-move-drop  
       :parameters (?from ?to ?obj ?gripper) 
       :precondition (and  (ball ?obj) (gripper ?gripper) 
                (at ?obj ?from) (at-robby ?from) (free ?gripper)
                (room ?from) (room ?to)) 
       :effect (and  
            (not (at ?obj ?from))  
            (not (at-robby ?from)) 
            (at ?obj ?to) 
            (at-robby ?to)))    </code></pre>
<figcaption>An example macro-operator that encapsulates the sequence of operators pick(?obj ?from ?gripper), move(?from ?to), drop(?obj ?to ?gripper). For the sake of clarity, we use the same name for matched variables between operators.</figcaption>
</figure>

## Operators Elimination

Operators elimination aims at reducing the branching factor by removing from the domain model those operators whose effects can be achieved by executing a sequence of other operators. In a nutshell, the main point is to minimise the size of the model by identifying operators that can be considered redundant. It should of course be noted that it may not always be possible to remove operators from a domain model. (Haslum and Jonsson 2000) introduce a technique for performing operators elimination, by formally defining the notions of a redundant operator and of a minimal set of operators, also proposing a greedy algorithm to identify the minimal set of operators for a given domain model.

Operators elimination may be of limited impact when used on its own, particularly in the case of highly engineered domain models. However, it can be particularly helpful when performed after another reformulation approach. For instance, (Chrpa and Barták 2009) discuss operators elimination after the exploitation of entanglements, and there has been a large body of work investigating the elimination of primitive operators that are encapsulated into macros (e.g., (Chrpa and Vallati 2019; Lukáš Chrpa 2010; Alhossaini and Beck 2013)).

Considering the Gripper domain, in the original model shown in Figure <a href="#fig:gripper_domain" data-reference-type="ref" data-reference="fig:gripper_domain">1</a> there are no operators that are redundant and can be removed. However, if the domain model is extended by adding the macro shown in Figure <a href="#fig:fig_macros" data-reference-type="ref" data-reference="fig:fig_macros">5</a>, then both `pick` and `drop` operators can be removed without compromising solvability of problems sharing the structure of the one shown in Figure <a href="#fig:gripper_problem" data-reference-type="ref" data-reference="fig:gripper_problem">2</a> – i.e. where the goal is not for the robot to hold a ball in its gripper.

## Bagged Representation

In domain models encoded in PDDL, it is usually the case that each object is uniquely identified, even if it is not important to distinguish between objects. In the presence of large sets of objects, this can lead to an explosion of the combinatorial problem, that needs to take into account the specific information of each individual object. The bagged representation reformulation addresses the above criticism: in cases where only the number of objects is relevant, and it is not important to have the ability to distinguish between objects, they can be represented as “bags” of identical objects. The main advantage is to reduce the branching factor, by basically pruning states that are identical but for the specific object.

Bagged representation was first introduced in 2013 (Riddle et al. 2013), and then further extended by providing an in-depth analysis of its impact on well-known benchmarks and automated techniques to perform the reformulation (Pat Riddle et al. 2015b, 2015a; Patricia Riddle et al. 2015; Riddle et al. 2016).

When it comes to reformulating the Gripper domain model, objects of type `ball` are an excellent candidate to be represented using bagged representation. It is important to know their number in every room, but it is not important to know which specific ball is where. Figure <a href="#fig:bagged_domain" data-reference-type="ref" data-reference="fig:bagged_domain">6</a> presents an excerpt of the reformulated domain and problem models. Objects of type ball are removed, and are substituted by counters. The predicate `count` is used to record the number of balls in a room. Predicate `more` is used to link together the different possible values of a counter. This is required because in classical planning there is no notion of numeric elements, so this allows to use Boolean predicates such as `more` as counters. The reformulated operator `pick` is also shown in Figure <a href="#fig:bagged_domain" data-reference-type="ref" data-reference="fig:bagged_domain">6</a>, with the main change being that it now updates the counter of the room where it is applied. The `drop` operator (not shown in the figure) is modified in a similar way. Finally, the problem model is reformulated by removing the ball objects, appropriately setting the initial values of the counters for the considered rooms, and expressing the goal in terms of the number of balls that need to be in the final room.

<figure id="fig:bagged_domain">
<pre><code>(:predicates ... (count ?b ?r ?n) (more ?n1 ?n2))
    
(:action pick 
    :parameters (?n1 ?n0 ?obj ?room ?gripper)
    :precondition (and (ball ?obj)(room ?room)
            (gripper ?gripper)(at-robby ?room)(free ?gripper)
            (more ?n1 ?n0)(count ?obj ?room ?n0))
    :effect (and (carry ?obj ?gripper)
        (not (count ?obj ?room ?n0))
        (count ?obj ?room ?n1)(not (free ?gripper))))
...)
....

(:objects n4 n3 n2 n1 n0 rooma roomb ballX left right)
(:init .... (ball ballX) (more n0 n1) (more n1 n2)(count ballX rooma n4)
(count ballX roomb n0) ...)
(:goal (count ballX roomb n4))
)</code></pre>
<figcaption>An excerpt of the Gripper domain and problem models reformulated using bagged representation for objects of the type <code>ball</code>.</figcaption>
</figure>

## Action Schema Splitting

The presence of operators with a large number of parameters can be problematic for the grounding step of domain-independent planning engines, as they usually have to instantiate all possible actions before filtering out those that are irrelevant. The number of ground actions grows exponentially with the number of parameters and the number of objects of the problem to solve. In order to address this issue, the idea of action schema splitting (Areces et al. 2014) is to split large operators into smaller ones (with regard to the number of parameters). The main aim is to break the exponential growth by dividing parameters between different operators. While the idea is intuitively easy, its exploitation has a number of hidden issues to be taken into account. When an operator is broken into two smaller operators, the order in which these two operators are executed becomes important, as is to consider whether their execution can be interleaved with different operators – that can change the state of the world in some unexpected ways.

Considering the example Gripper domain model, in the original version of the model there is no operator that is suitable to be split using the described methodology. However, action schema splitting can be understood also as the “opposite” of macro-operators and in fact, it can also be used to find reformulations of models by first encapsulating primitive operators into macros, and then splitting them in different ways. For this reason, to exemplify the use of this technique, we consider the macro encapsulating `pick, move, drop` operators shown in Figure <a href="#fig:fig_macros" data-reference-type="ref" data-reference="fig:fig_macros">5</a> and we split it into two operators, `pick-move` and `drop`. Figure <a href="#fig:schema_domain" data-reference-type="ref" data-reference="fig:schema_domain">7</a> shows the resulting operators. It is worth highlighting that the example also shows a drawback of the action schema splitting technique, i.e. the fact that the resulting operators may have the same number of parameters as the initial large operator.

<figure id="fig:schema_domain" data-latex-placement="h">
<pre><code>   (:action drop
       :parameters  (?obj  ?room ?gripper)
       :precondition  (and  (ball ?obj) (room ?room) (gripper ?gripper)
                (carry ?obj ?gripper) (at-robby ?room))
       :effect (and (at ?obj ?room) (free ?gripper) (not (carry ?obj ?gripper))))

    (:action pick-move
       :parameters (?obj ?from ?to ?gripper)
       :precondition  (and  (ball ?obj) (room ?from) (room ?to) (gripper ?gripper)
                (at ?obj ?from) (at-robby ?from) (free ?gripper))
       :effect (and (carry ?obj ?gripper) (at-robby ?to) (not (at ?obj ?from))
            (not (at-robby ?from)) (not (free ?gripper))))</code></pre>
<figcaption>Action Schema Splitting applied to the macro operator shown in Figure <a href="#fig:fig_macros" data-reference-type="ref" data-reference="fig:fig_macros">5</a>, and resulting in two operators.</figcaption>
</figure>

## Domain Model Configuration

It is well known that the way in which elements of planning models are ordered can have an impact on the performance of domain-independent planning engines (Howe and Dahlman 2002). In this context, the term elements can refer to operators, pre and post conditions, predicate definitions, etc. for the domain models; objects, initial and goal state predicates listing for problem definitions.

The idea behind domain model configuration is to identify an ordering of elements that can improve the performance of a considered domain-independent planning engine. (Vallati et al. 2015) introduce an approach that leverages on algorithm configuration techniques to identify a suitable configuration of a domain model to improve the performance of a planning engine. The work has been subsequently extended (Vallati et al. 2021) to consider also cases where macro-operators have to be added to the domain model. (Vallati et al. 2017) describe a method for the online reordering of domain models by means of dedicated heuristics, based on aspects such as the number of preconditions, number of effects, etc. In a different line of work, (Vallati and Serina 2018) explore the configuration of planning problem models, by considering a structure called Planning Encoding Graph (PEG) (Serina 2010) to produce information that helps in creating the basis on which the reordering of elements should be done. In a nutshell, the PEG can provide information about how important some objects of the problem are based on their involvement in predicates of both initial and goal descriptions. This knowledge can then be exploited in the ordering of the predicates, according to the objects that they deal with.

Considering the guidelines in (Vallati et al. 2015), there are no unpromising operators that we may prefer to put last in the Gripper domain model. However, following the introduced notion of *directionality*, we may change the ordering of operators to `pick, move, drop`. In this way, the ordering of operators follow the expected typical ordering of corresponding actions in solution plans that has been demonstrated to be useful for a range of planning engines.

# Qualitative Comparison

Having completed an overview of the existing literature on domain- and planner-independent reformulation for classical planning, we are now able to qualitatively compare the considered techniques. In fact, we will now focus on the advantages and disadvantages of the reviewed techniques, with the aim of providing useful guidelines for planning experts and practitioners in the process of selecting a promising technique to be used to improve planning performance on a domain of interest. Table <a href="#tab:comparison" data-reference-type="ref" data-reference="tab:comparison">1</a> gives an overview of the reviewed reformulation techniques in terms of their main advantages and the major potential drawbacks.

<div class="center">

<table id="tab:comparison">
<caption>Qualitative comparison of the main strengths and weaknesses of the reviewed reformulation techniques.</caption>
<thead>
<tr>
<th style="text-align: left;"><p><strong>Reformulation Approach</strong></p></th>
<th style="text-align: left;"><p><strong>Benefits</strong></p></th>
<th style="text-align: left;"><p><strong>Drawbacks</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><p>Macro-Operators</p></td>
<td style="text-align: left;"><p>- Reduce depth (reduce the transitions needed to reach goal states).</p></td>
<td style="text-align: left;"><p>- Increase branching factor.</p>
<p>- Increase of the ground size.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Entanglements</p></td>
<td style="text-align: left;"><p>- Reduce the branching factor.</p></td>
<td style="text-align: left;"><p>- Potentially incomplete.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Actions Elimination</p></td>
<td style="text-align: left;"><p>- Reduce the branching factor.</p></td>
<td style="text-align: left;"><p>- Rarely applicable.</p>
<p>- Potentially incomplete.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Bagged Representation</p></td>
<td style="text-align: left;"><p>- Reduce the branching factor.</p></td>
<td style="text-align: left;"><p>- Only applicable when having indistinguishable numerable objects.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Action Schema Splitting</p></td>
<td style="text-align: left;"><p>- Reduce the ground size of the problem.</p></td>
<td style="text-align: left;"><p>- Potential increase of the branching factor.</p></td>
</tr>
<tr>
<td style="text-align: left;"><p>Domain Model Configuration</p></td>
<td style="text-align: left;"><p>- Ease the exploration of the search space.</p></td>
<td style="text-align: left;"><p>- Can have limited impact if planners re-order elements internally.</p>
<p>- Potential reduction of performance if wrong ordering is used.</p></td>
</tr>
</tbody>
</table>

</div>

As indicated in Table <a href="#tab:comparison" data-reference-type="ref" data-reference="tab:comparison">1</a>, most reformulation techniques aim at making the exploration of the search space easier by reducing the branching factor, reducing the number of steps needed to reach a goal state, or reducing the ground size of the problem to be solved. However, every technique has potential drawbacks to be weighed in when deciding whether to exploit it. Drawbacks range from the serious potential loss of completeness to a more shallow limited impact on performance in the worst case. The use of macros can boost the performance of a planning engine by reducing the number of steps needed to reach a goal state, at the cost of a potentially significant increase in terms of the branching factor and a larger ground problem. Entanglements aim at reducing the branching factor and the ground size of a problem by eliminating unpromising actions, but in doing so can remove some or all of the paths to goal states. In a similar fashion, action elimination directly reduces the ground size by eliminating operators deemed to be useless, but on its own it is rarely applicable to well-formed domain models. Further, if applied in an “aggressive” way, this may undermine completeness. Bagged representation provides an elegant way to reduce branching factor by removing the differences between objects, but it is again a technique that is rarely applicable on its own. Action schema splitting aims at reducing the ground size of a problem by splitting complex operators, but this comes at the cost of increasing the branching factor. Finally, configuring a domain model can help improve the performance of planning engines by listing the most important planning elements first, but if used inappropriately it can also lead to adverse effects.

It should be noted, however, that in many cases it is possible to combine different techniques to maximise performance boost and mitigate drawbacks of individual techniques (Vallati and Kitchin 2020). As mentioned in previous sections, macros are frequently combined with other reformulation techniques. For instance, they have been used with entanglements (Chrpa et al. 2014), with action elimination (Chrpa and Vallati 2022), or with domain model configuration (Vallati et al. 2021). While domain model configuration can be straightforwardly combined with any other reformulation technique, the combination of macros and entanglements can lead to significant performance improvements, as entanglements are tackling the main drawback that is associated with the use of macros, i.e. the branching factor.

The main take-home messages that can be diluted by the performed systematic review of the literature, can be summarised as follows.

- The majority of existing literature is dedicated to techniques for generating macros, while comparatively limited effort has been devoted to investigating alternative or different reformulation techniques. Admittedly, the planning community should aim at expanding the spectrum of reformulation techniques as much as possible, to foster their combination and the possibility to use them fruitfully in large and challenging domain models –where they are needed the most.

- A substantial number of existing reformulation techniques aims at addressing issues that are typical of planning engines that reason on the basis of a ground representation. This focus is historically motivated, as domain-independent planning engines traditionally ground the lifted PDDL representation. However, as engines capable of reasoning with lifted or partially ground representation are gaining momentum (see for instance (Horčı́k and Fišer 2021; Corrêa et al. 2020)), reformulations that are effective also on lifted models can and should be investigated more convincingly.

- On a similar note as the previous point, there is a lack of reformulations that look into exploiting the potential synergies with planning approaches that are based on compiling the planning problem into an equivalent SAT or ASP problem to be solved. Given the fact that reformulations for such languages have been proposed (see for instance (DODARO et al. 2022)), there may be changes in PDDL models that can result in performance boost in the resulting compiled instances.

- A potentially interesting area to explore is the reformulation of problem models. Existing techniques tend to have a strong focus on the domain model, to be widely applicable on problems from the same domain. However, as planning is more and more used in real-world applications, the complexity of problems is increasing as well. Further, in some domains like urban traffic control (McCluskey and Vallati 2017) or energy network balancing (Piacentini et al. 2013), large parts of the problem models remain the same between problems (i.e. the network description); so it would we worth exploring if problem models can benefit from a targeted reformulation.

- We recognise that further work is needed to improve the usability of planning techniques in real-world applications, as the main focus of existing reformulation techniques is still on classical planning. However, as demonstrated by a number of recent works, in many cases classical planning reformulation approaches can be extended to, or provide inspiration for, non-classical systems.

# Beyond classical planning

In this review, we focused on reformulation techniques for classical planning. However, it is worth mentioning that there is also a (limited) body of work looking at reformulation for problems beyond classical planning. In this section we provide an overview, by no means complete, of some of the reformulation approaches introduced for planning problems beyond classical. On the one hand, non-classical planning models include additional language features that can complicate the reformulation process. Examples of languages that have the expressive power to represent non-classical prolems include PDDL 2 (Fox and Long 2003) and PDDL 3 (Gerevini et al. 2009), for numeric, temporal planning and for encoding preferences; PDDL + (Fox and Long 2006) for mixed discrete-continuous problems, PPDDL (Younes and Littman 2004) and RDDL (Sanner 2010) for probabilistic planning, and MA-PDDL (Kovács 2012) for multi-agent problems. On the other hand, it can be argued that non-classical planning is needed in most real-world applications, and it is therefore imperative to investigate techniques and approaches to boost planning performance in such circumstances.

A line of research that looks into extending reformulation techniques for classical planning to more expressive cases is that of (Chrpa, Scala, et al. 2015), which investigates the use of entanglements in numeric planning problems. Specifically, the authors extend the notion of outer entanglements to allow them to handle numeric variables. Similarly, (Scala 2014) extended macros to be used in the presence of numeric fluents. Finally, (Franco et al. 2019) present a technique to reduce the ground size of PDDL+ planning problems by reducing the arity of sparse predicates, drawing a parallel to bagged representation for classical planning.

A different line of research focuses instead on translating a planning model from an original input language, to a different less-expressive one. The main advantage of this approach is increasing the number of planning engines that are able to reason upon the planning problem, and leverage existing robust technologies devised for solving more restricted cases. Examples of this class of reformulation approaches include (Percassi et al. 2021), that translates PDDL+ problems into PDDL2.1 ones, (Grastien and Scala 2020; Taig and Brafman 2013) that provides approaches for translating of conformant planning problems into classical problems, the re-representation of uncertainty in conformant planning problems (Palacios and Geffner 2009), the translation of complex temporal aspects in PDDL2.1 (Cooper et al. 2010), and the removal from PDDL3 of soft trajectory constraints (Percassi and Gerevini 2019).

# Conclusion

Reformulation represents a well-known class of approaches for improving the performance of domain-independent planning systems. The main idea is to re-represent a given planning problem in a way that allows to increase the efficiency of a selected planning engine to be used to solve the considered problem or class of problems. In this paper, we reviewed the state of the art of reformulation approaches for classical planning. We first presented in detail the different techniques, and then took the opportunity to provide a qualitative comparison of their expected benefits and drawbacks, with the aim of providing some useful guidelines to select the most appropriate reformulation to be used for a considered problem. Notably, the provided comparison helps also in highlighting potentially fruitful combinations of reformulation techniques. Finally, to emphasise the importance of reformulation for planning models beyond classical, we briefly presented well-known work in the area.

Mauro Vallati is supported by the UKRI Future Leaders Fellowship \[grant number MR/T041196/1\].

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-ai2004mapgen" class="csl-entry">

<span class="nocase">Ai-Chang, Mitchell, John Bresina, Len Charest, et al.</span> 2004. “Mapgen: Mixed-Initiative Planning and Scheduling for the Mars Exploration Rover Mission.” *IEEE Intelligent Systems* 19 (1): 8–12.

</div>

<div id="ref-alhossaini2013instance" class="csl-entry">

Alhossaini, Maher, and J Christopher Beck. 2013. “Instance-Specific Remodelling of Planning Domains by Adding Macros and Removing Operators.” *Tenth Symposium of Abstraction, Reformulation, and Approximation*.

</div>

<div id="ref-Amarel1968OnRO" class="csl-entry">

Amarel, Saul. 1968. “On Representations of Problems of Reasoning about Actions.” *Machine Intelligence*.

</div>

<div id="ref-areces2014optimizing" class="csl-entry">

Areces, Carlos Eduardo, Facundo Bustos, Martı́n Dominguez, and Jörg Hoffmann. 2014. “Optimizing Planning Domains by Automatic Action Schema Splitting.” *Twenty-Fourth International Conference on Automated Planning and Scheduling*.

</div>

<div id="ref-armano2004automatic" class="csl-entry">

Armano, Giuliano, Giancarlo Cherchi, and Eloisa Vargiu. 2004. “Automatic Generation of Macro-Operators from Static Domain Analysis.” *Proceedings of the 16th European Conference on Artificial Intelligence*, 955–56.

</div>

<div id="ref-asai2015solving" class="csl-entry">

Asai, Masataro, and Alex Fukunaga. 2015. “Solving Large-Scale Planning Problems by Decomposition and Macro Generation.” *Proceedings of the International Conference on Automated Planning and Scheduling* 25: 16–24.

</div>

<div id="ref-Baryannis2017" class="csl-entry">

Baryannis, George, Kyriakos Kritikos, and Dimitris Plexousakis. 2017. “<span class="nocase">A specification-based QoS-aware design framework for service-based applications</span>.” *Service Oriented Computing and Applications* 11 (3): 301–14. <https://doi.org/10.1007/s11761-017-0210-4>.

</div>

<div id="ref-Baryannis2013" class="csl-entry">

Baryannis, George, and Dimitris Plexousakis. 2013. “<span class="nocase">WSSL: A Fluent Calculus-Based Language for Web Service Specifications</span>.” In *<span class="nocase">25th International Conference on Advanced Information Systems Engineering (CAiSE 2013)</span>*, edited by Camille Salinesi, Moira C. Norrie, and Óscar Pastor, vol. 7908. Lecture Notes in Computer Science. Springer Berlin Heidelberg. [https://doi.org/10.1007/978-3-642-38709-8\\\_17](https://doi.org/10.1007/978-3-642-38709-8\_17).

</div>

<div id="ref-Baryannis2014" class="csl-entry">

Baryannis, George, and Dimitris Plexousakis. 2014. “<span class="nocase">Fluent Calculus-based Semantic Web Service Composition and Verification using WSSL</span>.” In *<span class="nocase">9th International Workshop on Semantic Web Enabled Software Engineering (SWESE2013), co-located with ICSOC 2013</span>*, <span class="nocase">edited by A. R. Lomuscio et al.</span>, vol. 8377. Lecture Notes in Computer Science. Springer International Publishing Switzerland. [https://doi.org/10.1007/978-3-319-06859-6\\\_23](https://doi.org/10.1007/978-3-319-06859-6\_23).

</div>

<div id="ref-Baryannis2019" class="csl-entry">

Baryannis, George, Sahar Validi, Samir Dani, and Grigoris Antoniou. 2019. “Supply Chain Risk Management and Artificial Intelligence: State of the Art and Future Research Directions.” *International Journal of Production Research* 57 (7): 2179–202. <https://doi.org/10.1080/00207543.2018.1530476>.

</div>

<div id="ref-DBLP:journals/aicom/BoccheseFVGH18" class="csl-entry">

Bocchese, Andrea F., Chris Fawcett, Mauro Vallati, Alfonso Emilio Gerevini, and Holger H. Hoos. 2018. “Performance Robustness of AI Planners in the 2014 International Planning Competition.” *AI Commun.* 31 (6): 445–63.

</div>

<div id="ref-botea2005macro" class="csl-entry">

Botea, Adi, Markus Enzenberger, Martin Müller, and Jonathan Schaeffer. 2005. “Macro-FF: Improving AI Planning with Automatically Learned Macro-Operators.” *Journal of Artificial Intelligence Research* 24: 581–621.

</div>

<div id="ref-cardellini2021station" class="csl-entry">

Cardellini, Matteo, Marco Maratea, Mauro Vallati, Gianluca Boleto, and Luca Oneto. 2021. “In-Station Train Dispatching: A PDDL+ Planning Approach.” *Proceedings of the International Conference on Automated Planning and Scheduling*, 450–58.

</div>

<div id="ref-castellanos2021era" class="csl-entry">

Castellanos-Paez, Sandra, Romain Rombourg, and Philippe Lalanda. 2021a. “<span class="nocase">ERA: Extracting planning macro-operators from adjacent and non-adjacent sequences</span>.” *Pacific Rim Knowledge Acquisition Workshop*, 30–45.

</div>

<div id="ref-castellanos2021relevance" class="csl-entry">

Castellanos-Paez, Sandra, Romain Rombourg, and Philippe Lalanda. 2021b. “On the Relevance of Extracting Macro-Operators with Non-Adjacent Actions: Does It Matter?” *13th International Conference on Agents and Artificial Intelligence*.

</div>

<div id="ref-chrpa2010combining" class="csl-entry">

Chrpa, Lukas. 2010. “Combining Learning Techniques for Classical Planning: Macro-Operators and Entanglements.” *2010 22nd IEEE International Conference on Tools with Artificial Intelligence* 2: 79–86.

</div>

<div id="ref-chrpa2010generation" class="csl-entry">

Chrpa, Lukáš. 2010. “Generation of Macro-Operators via Investigation of Action Dependencies in Plans.” *The Knowledge Engineering Review* 25 (3): 281–97.

</div>

<div id="ref-chrpa2009reformulating" class="csl-entry">

Chrpa, Lukáš, and Roman Barták. 2009. “Reformulating Planning Problems by Eliminating Unpromising Actions.” *Eighth Symposium on Abstraction, Reformulation, and Approximation*.

</div>

<div id="ref-chrpa2012exploiting" class="csl-entry">

Chrpa, Lukás, and Thomas Leo McCluskey. 2012. “On Exploiting Structures of Classical Planning Problems: Generalizing Entanglements.” *ECAI*, 240–45.

</div>

<div id="ref-chrpa2012reformulating" class="csl-entry">

Chrpa, Lukáš, Thomas Leo McCluskey, and Hugh Osborne. 2012. “Reformulating Planning Problems: A Theoretical Point of View.” *25th International Florida Artificial Intelligence Research Society Conference*, 14–19.

</div>

<div id="ref-chrpa2015towards" class="csl-entry">

Chrpa, Lukáš, Enrico Scala, and Mauro Vallati. 2015. “Towards a Reformulation Based Approach for Efficient Numeric Planning: Numeric Outer Entanglements.” *Eighth Annual Symposium on Combinatorial Search*.

</div>

<div id="ref-chrpa2015exploiting" class="csl-entry">

Chrpa, Lukáš, and Fazlul Hasan Siddiqui. 2015. “Exploiting Block Deordering for Improving Planners Efficiency.” *Twenty-Fourth International Joint Conference on Artificial Intelligence*.

</div>

<div id="ref-chrpa2022" class="csl-entry">

Chrpa, Lukas, and Mauro Vallati. 2022. “Planning with Critical Section Macros: Theory and Practice.” *Journal of Artificial Intelligence Research*.

</div>

<div id="ref-chrpa2019improving" class="csl-entry">

Chrpa, Lukáš, and Mauro Vallati. 2019. “Improving Domain-Independent Planning via Critical Section Macro-Operators.” *Proceedings of the AAAI Conference on Artificial Intelligence*, 7546–53.

</div>

<div id="ref-chrpa2014mum" class="csl-entry">

Chrpa, Lukáš, Mauro Vallati, and Thomas Leo McCluskey. 2014. “MUM: A Technique for Maximising the Utility of Macro-Operators by Constrained Generation and Use.” *Twenty-Fourth International Conference on Automated Planning and Scheduling*.

</div>

<div id="ref-chrpa2015online" class="csl-entry">

Chrpa, Lukáš, Mauro Vallati, and Thomas Leo McCluskey. 2015. “On the Online Generation of Effective Macro-Operators.” *Twenty-Fourth International Joint Conference on Artificial Intelligence*.

</div>

<div id="ref-chrpa2018outer" class="csl-entry">

Chrpa, Lukáš, Mauro Vallati, and Thomas Leo McCluskey. 2018. “Outer Entanglements: A General Heuristic Technique for Improving the Efficiency of Planning Algorithms.” *Journal of Experimental & Theoretical Artificial Intelligence* 30 (6): 831–56.

</div>

<div id="ref-chrpa2019inner" class="csl-entry">

Chrpa, Lukáš, Mauro Vallati, and Thomas Leo McCluskey. 2019. “Inner Entanglements: Narrowing the Search in Classical Planning by Problem Reformulation.” *Computational Intelligence* 35 (2): 395–429.

</div>

<div id="ref-chrpa2013generating" class="csl-entry">

Chrpa, Lukáš, Mauro Vallati, Thomas Leo McCluskey, and Diane Kitchin. 2013. “Generating Macro-Operators by Exploiting Inner Entanglements.” *Tenth Symposium of Abstraction, Reformulation, and Approximation*.

</div>

<div id="ref-5671413" class="csl-entry">

Cooper, M. C., F. Maris, and P. Régnier. 2010. “<span class="nocase">Compilation of a High-level Temporal Planning Language into PDDL 2.1</span>.” *2010 22nd IEEE International Conference on Tools with Artificial Intelligence*, 181–88.

</div>

<div id="ref-correa2020lifted" class="csl-entry">

Corrêa, Augusto B, Florian Pommerening, Malte Helmert, and Guillem Frances. 2020. “Lifted Successor Generation Using Query Optimization Techniques.” *Proceedings of the International Conference on Automated Planning and Scheduling* 30: 80–89.

</div>

<div id="ref-dawson1977role" class="csl-entry">

Dawson, Clive, and Laurent Siklossy. 1977. “The Role of Preprocessing in Problem Solving Systems: " an Ounce of Reflection Is Worth a Pound of Backtracking".” *Proceedings of the 5th International Joint Conference on Artificial Intelligence-Volume 1*, 465–71.

</div>

<div id="ref-dodaro_maratea_vallati_2022" class="csl-entry">

DODARO, CARMINE, MARCO MARATEA, and MAURO VALLATI. 2022. “On the Configuration of More and Less Expressive Logic Programs.” *Theory and Practice of Logic Programming*, 1–29. <https://doi.org/10.1017/S1471068422000096>.

</div>

<div id="ref-dulac2013learning" class="csl-entry">

Dulac, Adrien, Damien Pellier, Humbert Fiorino, and David Janiszek. 2013. “Learning Useful Macro-Actions for Planning with n-Grams.” *2013 IEEE 25th International Conference on Tools with Artificial Intelligence*, 803–10.

</div>

<div id="ref-fikes1971strips" class="csl-entry">

Fikes, Richard E, and Nils J Nilsson. 1971. “STRIPS: A New Approach to the Application of Theorem Proving to Problem Solving.” *Artificial Intelligence* 2 (3-4): 189–208.

</div>

<div id="ref-DBLP:journals/jair/FoxL98" class="csl-entry">

Fox, Maria, and Derek Long. 1998. “The Automatic Inference of State Invariants in TIM.” *J. Artif. Intell. Res.* 9: 367–421.

</div>

<div id="ref-fox2003pddl2" class="csl-entry">

Fox, Maria, and Derek Long. 2003. “<span class="nocase">PDDL2.1: An extension to PDDL for expressing temporal planning domains</span>.” *Journal of Artificial Intelligence Research* 20: 61–124.

</div>

<div id="ref-fox2006modelling" class="csl-entry">

Fox, Maria, and Derek Long. 2006. “Modelling Mixed Discrete-Continuous Domains for Planning.” *Journal of Artificial Intelligence Research* 27: 235–97.

</div>

<div id="ref-DBLP:conf/iccS/FrancoVLM19" class="csl-entry">

Franco, Santiago, Mauro Vallati, Alan Lindsay, and Thomas Lee McCluskey. 2019. “Improving Planning Performance in PDDL+ Domains via Automated Predicate Reformulation.” *Computational Science - ICCS*, 491–98.

</div>

<div id="ref-gerevini2009deterministic" class="csl-entry">

Gerevini, Alfonso E, Patrik Haslum, Derek Long, Alessandro Saetti, and Yannis Dimopoulos. 2009. “<span class="nocase">Deterministic planning in the fifth international planning competition: PDDL3 and experimental evaluation of the planners</span>.” *Artificial Intelligence* 173 (5-6): 619–68.

</div>

<div id="ref-gerevini2014planning" class="csl-entry">

Gerevini, Alfonso, Alessandro Saetti, and Mauro Vallati. 2014. “Planning through Automatic Portfolio Configuration: The Pbp Approach.” *Journal of Artificial Intelligence Research* 50: 639–96.

</div>

<div id="ref-gerevini1998inferring" class="csl-entry">

Gerevini, Alfonso, and Lenhart Schubert. 1998. “Inferring State Constraints for Domain-Independent Planning.” *Proceedings of the American Artificial Intelligence Conference, AAAI/IAAI*, 905–12.

</div>

<div id="ref-apl" class="csl-entry">

Ghallab, Malik, Dana Nau, and Paolo Traverso. 2004. *Automated Planning: Theory and Practice*. Elsevier.

</div>

<div id="ref-grastien:20:aij" class="csl-entry">

Grastien, Alban, and Enrico Scala. 2020. “CPCES: A Planning Framework to Solve Conformant Planning Problems through a Counterexample Guided Refinement.” *Artif. Intell.* 284: 103271.

</div>

<div id="ref-haslum2000planning" class="csl-entry">

Haslum, Patrik, and Peter Jonsson. 2000. “Planning with Reduced Operator Sets.” *AIPS*, 150–58.

</div>

<div id="ref-hoffmann2001ff" class="csl-entry">

Hoffmann, Jörg, and Bernhard Nebel. 2001. “The FF Planning System: Fast Plan Generation through Heuristic Search.” *Journal of Artificial Intelligence Research* 14: 253–302.

</div>

<div id="ref-hofmann2017initial" class="csl-entry">

Hofmann, Till, Tim Niemueller, and Gerhard Lakemeyer. 2017. “Initial Results on Generating Macro Actions from a Plan Database for Planning on Autonomous Mobile Robots.” *Twenty-Seventh International Conference on Automated Planning and Scheduling*.

</div>

<div id="ref-hofmann2020macro" class="csl-entry">

Hofmann, Till, Tim Niemueller, and Gerhard Lakemeyer. 2020. “Macro Operator Synthesis for Adl Domains.” In *ECAI 2020*. IOS Press.

</div>

<div id="ref-horvcik2021endomorphisms" class="csl-entry">

Horčı́k, Rostislav, and Daniel Fišer. 2021. “Endomorphisms of Lifted Planning Problems.” *Proceedings of the International Conference on Automated Planning and Scheduling* 31: 174–83.

</div>

<div id="ref-howe2002critical" class="csl-entry">

Howe, Adele E, and Eric Dahlman. 2002. “A Critical Assessment of Benchmark Comparison in Planning.” *Journal of Artificial Intelligence Research* 17: 1–33.

</div>

<div id="ref-iba1989heuristic" class="csl-entry">

Iba, Glenn A. 1989. “A Heuristic Approach to the Discovery of Macro-Operators.” *Machine Learning* 3 (4): 285–317.

</div>

<div id="ref-10.5555/1625135.1625259" class="csl-entry">

Iba, Glenn A. 1985. “Learning by Discovering Macros in Puzzle Solving.” *Proceedings of the 9th International Joint Conference on Artificial Intelligence - Volume 1*, 640–42.

</div>

<div id="ref-jimenez2012review" class="csl-entry">

Jiménez, Sergio, Tomás De La Rosa, Susana Fernández, Fernando Fernández, and Daniel Borrajo. 2012. “A Review of Machine Learning for Automated Planning.” *The Knowledge Engineering Review* 27 (4): 433–67.

</div>

<div id="ref-Kitchenham2017" class="csl-entry">

Kitchenham, Barbara, and Stuart Charters. 2017. *Guidelines for Performing Systematic Literature Reviews in Software Engineering*. EBSE-2007-01. EBSE Technical Report.

</div>

<div id="ref-korf1985macro" class="csl-entry">

Korf, Richard E. 1985. “Macro-Operators: A Weak Method for Learning.” *Artificial Intelligence* 26 (1): 35–77.

</div>

<div id="ref-kovacs2012multi" class="csl-entry">

Kovács, Dániel László. 2012. “<span class="nocase">A multi-agent extension of PDDL3.1</span>.” *<span class="nocase">Proceedings of the 3rd Workshop on the International Planning Competition (IPC), ICAPS-2012</span>* (Atibaia, Sao Paulo, Brazil), 19–27.

</div>

<div id="ref-long2002reformulation" class="csl-entry">

Long, Derek, Maria Fox, and Muna Hamdi. 2002. “Reformulation in Planning.” *International Symposium on Abstraction, Reformulation, and Approximation*, 18–32.

</div>

<div id="ref-mccluskey1987combining" class="csl-entry">

McCluskey, T. L. 1987. “Combining Weak Learning Heuristics in General Problem Solvers.” *Proceedings of the 10th International Joint Conference on Artificial Intelligence - Volume 1* (San Francisco, CA, USA), IJCAI’87, 331–33.

</div>

<div id="ref-DBLP:conf/aips/McCluskeyV17" class="csl-entry">

McCluskey, Thomas Leo, and Mauro Vallati. 2017. “Embedding Automated Planning within Urban Traffic Management Operations.” *Proceedings of the Twenty-Seventh International Conference on Automated Planning and Scheduling, ICAPS*, 391–99.

</div>

<div id="ref-mcdermott20001998" class="csl-entry">

McDermott, Drew M. 2000. “The 1998 AI Planning Systems Competition.” *AI Magazine* 21 (2): 35–35.

</div>

<div id="ref-minton1985selectively" class="csl-entry">

Minton, Steven. 1985. “Selectively Generalizing Plans for Problem-Solving.” *IJCAI*, 596–99.

</div>

<div id="ref-newton2007wizard" class="csl-entry">

Newton, MA Hakim, and John Levine. 2007. “Wizard: Suggesting Macro-Actions Comprehensively.” *Proceedings of the Doctoral Consortium Held at ICAPS* 7.

</div>

<div id="ref-palacios2009compiling" class="csl-entry">

Palacios, Hector, and Hector Geffner. 2009. “Compiling Uncertainty Away in Conformant Planning Problems with Bounded Width.” *Journal of Artificial Intelligence Research* 35: 623–75.

</div>

<div id="ref-pednault1987formulating" class="csl-entry">

Pednault, Edwin PD. 1987. “Formulating Multiagent, Dynamic-World Problems in the Classical Planning Framework.” In *Reasoning about Actions & Plans*. Elsevier.

</div>

<div id="ref-DBLP:conf/aips/PercassiG19" class="csl-entry">

Percassi, Francesco, and Alfonso Emilio Gerevini. 2019. “On Compiling Away PDDL3 Soft Trajectory Constraints without Using Automata.” *Proceedings of the Twenty-Ninth International Conference on Automated Planning and Scheduling, ICAPS*, 320–28.

</div>

<div id="ref-percassi2021translations" class="csl-entry">

Percassi, Francesco, Enrico Scala, and Mauro Vallati. 2021. “<span class="nocase">Translations from Discretised PDDL+ to Numeric Planning</span>.” *Proceedings of the International Conference on Automated Planning and Scheduling* 31: 252–61.

</div>

<div id="ref-DBLP:conf/aips/PiacentiniAFL13" class="csl-entry">

Piacentini, Chiara, Varvara Alimisis, Maria Fox, and Derek Long. 2013. “Combining a Temporal Planner with an External Solver for the Power Balancing Problem in an Electricity Network.” *Proceedings of the Twenty-Third International Conference on Automated Planning and Scheduling, ICAPS*.

</div>

<div id="ref-DBLP:conf/atal/RamirezPLBMPSZ18" class="csl-entry">

Ramı́rez, Miquel, Michael Papasimeon, Nir Lipovetzky, et al. 2018. “Integrated Hybrid Planning and Programmed Control for Real Time UAV Maneuvering.” *Proceedings of AAMAS*, 1318–26.

</div>

<div id="ref-riddle2015bagged2" class="csl-entry">

Riddle, Pat, Mike Barley, Santiago Franco, and Jordan Douglas. 2015a. “<span class="nocase">Analysis of Bagged Representations in PDDL</span>.” *Workshop on Heuristics and Search for Domain-Independent Planning*, 17–23.

</div>

<div id="ref-riddle2015bagged" class="csl-entry">

Riddle, Pat, Mike Barley, Santiago Franco, and Jordan Douglas. 2015b. “<span class="nocase">Bagged representations in PDDL</span>.” *4th Workshop on the Intl Planning Competition*, 17–23.

</div>

<div id="ref-riddle2016improving" class="csl-entry">

Riddle, Pat, Jordan Douglas, Mike Barley, and Santiago Franco. 2016. “<span class="nocase">Improving performance by reformulating PDDL into a bagged representation</span>.” *Proceedings of the 8th Workshop on Heuristic Search for Domain-Independent Planning (HSDIP@ ICAPS)*, 28–36.

</div>

<div id="ref-riddle2011does" class="csl-entry">

Riddle, Patricia J, Robert C Holte, and Michael W Barley. 2011. “Does Representation Matter in the Planning Competition?” *Ninth Symposium of Abstraction, Reformulation, and Approximation*.

</div>

<div id="ref-riddle2013problem" class="csl-entry">

Riddle, Patricia, M Barley, and Santiago Franco. 2013. “Problem Reformulation as Meta-Level Search.” *Proceedings of the Conference on Advances in Cognitive Systems*.

</div>

<div id="ref-riddle2015automated" class="csl-entry">

Riddle, Patricia, Michael Barley, Santiago Franco, and Jordan Douglas. 2015. “<span class="nocase">Automated transformation of PDDL representations</span>.” *International Symposium on Combinatorial Search*.

</div>

<div id="ref-sanner2010relational" class="csl-entry">

Sanner, Scott. 2010. “Relational Dynamic Influence Diagram Language (Rddl): Language Description.” *Unpublished Ms. Australian National University* 32: 27.

</div>

<div id="ref-scala2014plan" class="csl-entry">

Scala, Enrico. 2014. “<span class="nocase">Plan Repair for Resource Constrained Tasks via Numeric Macro Actions</span>.” *Proceedings of the Twenty-Fourth International Conferenc on International Conference on Automated Planning and Scheduling* (Portsmouth, New Hampshire, USA), ICAPS’14, 280–88.

</div>

<div id="ref-serina2010kernel" class="csl-entry">

Serina, Ivan. 2010. “Kernel Functions for Case-Based Planning.” *Artificial Intelligence* 174 (16-17): 1369–406.

</div>

<div id="ref-siddiqui2012block" class="csl-entry">

Siddiqui, Fazlul Hasan, and Patrik Haslum. 2012. “Block-Structured Plan Deordering.” *Australasian Joint Conference on Artificial Intelligence*, 803–14.

</div>

<div id="ref-taig2013compiling" class="csl-entry">

Taig, Ran, and Ronen I Brafman. 2013. “Compiling Conformant Probabilistic Planning Problems into Classical Planning.” *Twenty-Third International Conference on Automated Planning and Scheduling*.

</div>

<div id="ref-vallati2013automatic" class="csl-entry">

Vallati, Mauro, Luka Chrpa, and Diane Kitchin. 2013. “An Automatic Algorithm Selection Approach for Planning.” *2013 IEEE 25th International Conference on Tools with Artificial Intelligence*, 1–8.

</div>

<div id="ref-vallati2017improving" class="csl-entry">

Vallati, Mauro, Lukás Chrpa, and Thomas McCluskey. 2017. “Improving a Planner’s Performance through Online Heuristic Configuration of Domain Models.” *<span class="nocase">Proceedings of the 10th International Symposium on Combinatorial Search (SoCS 2017)</span>*, 171–72.

</div>

<div id="ref-vallati2021importance" class="csl-entry">

Vallati, Mauro, Lukáš Chrpa, Thomas Leo McCluskey, and Frank Hutter. 2021. “On the Importance of Domain Model Configuration for Automated Planning Engines.” *Journal of Automated Reasoning* 65 (6): 727–73.

</div>

<div id="ref-vallati2020mevo" class="csl-entry">

Vallati, Mauro, Lukáš Chrpa, and Ivan Serina. 2020. “MEvo: A Framework for Effective Macro Sets Evolution.” *Journal of Experimental & Theoretical Artificial Intelligence* 32 (4): 685–703.

</div>

<div id="ref-vallati2015effective" class="csl-entry">

Vallati, Mauro, Frank Hutter, Lukás Chrpa, and Thomas Leo McCluskey. 2015. “On the Effective Configuration of Planning Domain Models.” *Twenty-Fourth International Joint Conference on Artificial Intelligence*.

</div>

<div id="ref-vallati2020knowledge" class="csl-entry">

Vallati, Mauro, and Diane Kitchin. 2020. *Knowledge Engineering Tools and Techniques for AI Planning*. Springer.

</div>

<div id="ref-vallati2018general" class="csl-entry">

Vallati, Mauro, and Ivan Serina. 2018. “<span class="nocase">A general approach for configuring PDDL problem models</span>.” *Twenty-Eighth International Conference on Automated Planning and Scheduling*.

</div>

<div id="ref-younes2004ppddl1" class="csl-entry">

Younes, Håkan LS, and Michael L Littman. 2004. “<span class="nocase">PPDDL1.0: An extension to PDDL for expressing planning domains with probabilistic effects</span>.” *Techn. Rep. CMU-CS-04-162* 2: 99.

</div>

</div>

[^1]: The interested reader is referred to the ICAPS website: https://www.icaps-conference.org/

[^2]: https://www.icaps-conference.org/competitions/
