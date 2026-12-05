---
title: "Maximising goals achievement through abstract argumentation frameworks: An optimal approach"
authors: ["Andrea Cohen", "Sebastian Gottifredi", "Mauro Vallati", "Alejandro Javier García", "Grigoris Antoniou"]
venue: "Expert Syst. Appl."
year: 2020
type: "journal"
doi: "10.1016/J.ESWA.2019.112930"
url: "https://doi.org/10.1016/J.ESWA.2019.112930"
volume: "141"
keywords: ["abstract argumentation", "argumentation dynamics", "goals achievement", "MaxSAT"]
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:journals/eswa/CohenGVGA20"
abstract: "Argumentation is a prominent AI research area, focused on approaches and techniques for performing common-sense reasoning, that is of paramount importance in a wide range of real-world applications, such as decision support and recommender systems. In this work we introduce an approach for updating an abstract Argumentation Framework (AF) so that achievement with respect to a given set of goals is maximised. The set of goals identifies arguments for which a specific acceptability status (a labelling) will be pursued, distinguishing between \" \" and \" \" goals. Given an AF, a set of goals and a set of available actions allowing to add or remove arguments and attacks from the AF, our approach will select the strategy (set of actions) that should be applied in order to obtain a new AF where the goals achievement is maximised. Moreover, the selected strategy will be optimal with respect to the number of actions to be applied. In the context of argumentation-based expert and intelligent systems, our approach will provide tools allowing the user to interact with the argumentative reasoning process carried out by the system, learning how the strategy she undertakes will affect the recommendations she receives. For that, we propose an encoding of the AF, the available actions and goals as weighted Boolean formulas, and rely on MaxSAT techniques for selecting the optimal strategy. We provide an experimental analysis of our approach, and formally show that the results we obtain correspond to the optimal strategy."
---

> **Author accepted manuscript.** Andrea Cohen, Sebastian Gottifredi, Mauro Vallati, Alejandro Javier García, Grigoris Antoniou. Maximising goals achievement through abstract argumentation frameworks: An optimal approach. Expert Syst. Appl., 2020.
> Published version: https://doi.org/10.1016/J.ESWA.2019.112930

# Maximising goals achievement through abstract argumentation frameworks: An optimal approach

Andrea Cohen, Sebastian Gottifredi, Mauro Vallati, Alejandro Javier García, Grigoris Antoniou

## Abstract

Argumentation is a prominent AI research area, focused on approaches and techniques for performing common-sense reasoning, that is of paramount importance in a wide range of real-world applications, such as decision support and recommender systems. In this work we introduce an approach for updating an abstract Argumentation Framework (AF) so that achievement with respect to a given set of goals is maximised. The set of goals identifies arguments for which a specific acceptability status (a labelling) will be pursued, distinguishing between " " and " " goals. Given an AF, a set of goals and a set of available actions allowing to add or remove arguments and attacks from the AF, our approach will select the strategy (set of actions) that should be applied in order to obtain a new AF where the goals achievement is maximised. Moreover, the selected strategy will be optimal with respect to the number of actions to be applied. In the context of argumentation-based expert and intelligent systems, our approach will provide tools allowing the user to interact with the argumentative reasoning process carried out by the system, learning how the strategy she undertakes will affect the recommendations she receives. For that, we propose an encoding of the AF, the available actions and goals as weighted Boolean formulas, and rely on MaxSAT techniques for selecting the optimal strategy. We provide an experimental analysis of our approach, and formally show that the results we obtain correspond to the optimal strategy.

<div class="frontmatter">

**Keywords:** abstract argumentation, argumentation dynamics, goals achievement, MaxSAT

</div>

# Introduction

Argumentation is an attractive and effective paradigm for conceptualising common-sense reasoning (Bench-Capon and Dunne 2007; Besnard and Hunter 2008; Simari and Rahwan 2009). Briefly, it is a form of reasoning where a piece of information (claim) is accepted or rejected after considering the reasons for and against that acceptance providing a reasoning mechanism capable of handling contradictory, incomplete and/or uncertain information. The argumentation process has been employed in various applications and domains such as decision making and negotiation (Black and Hunter 2009; Ferretti et al. 2017), multi-agent systems (Thimm 2014; Atkinson et al. 2016), and has led to the development of argumentation-based recommender and decision support systems (Chesñevar et al. 2009; Briguez et al. 2014; Bedi and Vashisth 2014; Teze et al. 2015a; Gómez et al. 2016). There exist different approaches to argumentation-based reasoning, among which we can distinguish abstract (Dung 1995) and structured (Besnard et al. 2014) ones. In particular, the interest in studying abstract Argumentation Frameworks (AFs) (Dung 1995) has greatly increased over the years and several extensions of AFs have been proposed, incorporating support relations (Cayrol and Lagasquie-Schiex 2013; Cohen et al. 2014) and recursive interactions (Baroni et al. 2011; Gottifredi et al. 2018), among the others.

Recently, the argumentation community has invested great effort in addressing efficiency issues surrounding the computation of extensions of AFs under different semantics, as witnessed by the first two editions of the *International Competition on Computational Models of Argumentation (ICCMA)*[^1]. However, it is worth noting that those works appear in the context of static argumentation, where the considered AFs are not allowed to change over time. Even though, in the last decade, there have been works considering the dynamics of AFs with regards to the arguments’ acceptance, they were somewhat limited. For instance, in (Cayrol et al. 2008) the authors addressed the problem of updating the sets of extensions of an AF after an argument has been added; nevertheless, their proposal is restricted to the case of adding just one argument. As another example, (Amgoud and Vesic 2009) studied the evolution in the acceptability of arguments when new arguments are incorporated, without requiring the computation of the whole extensions; however, again, only the situation were one argument is added was considered.

Within the past decade, works like (Liao et al. 2011; Baroni et al. 2014), (Doutre et al. 2014, 2017) and (Alfano et al. 2017) have gone further by considering a set of updates on the framework and the efficient re-computation of its extensions. Related to this line of work, there has also been growing interest in investigating the notion of extension enforcement (Doutre and Mailly 2018). Briefly, works like (Coste-Marquis et al. 2015), (Niskanen et al. 2016) and (Baumeister et al. 2018) study how changes in an AF can help enforcing that a given set of arguments is (respectively, is contained in) an extension of the framework. Since these works have some common ground with our proposal, we will discuss them further in Section <a href="#Sec.relatedWork" data-reference-type="ref" data-reference="Sec.relatedWork">6</a>.

In this work we propose an approach for updating an AF driven by a set of goals, with the aim of maximising achievement with respect to those goals. Given an AF, goals identify arguments of the AF for which a specific acceptability status is wanted. In particular, we will distinguish between “$`\mathtt{in}`$” and “$`\mathtt{out}`$” goals, where the type of goal can be associated with the labelling of the corresponding arguments under a particular semantics; in other words, “$`\mathtt{in}`$” and “$`\mathtt{out}`$” goals can be associated with accepted and rejected arguments, respectively.

It should be noted that our approach is general, and agnostic with regards to the specific domain. It is therefore in the best position to serve a variety of application domains where argumentation is suitable for carrying out knowledge representation and reasoning tasks. Motivated by the developments on argumentation-based recommender systems (Briguez et al. 2014; Bedi and Vashisth 2014; Teze et al. 2015b; Rodrı́guez et al. 2017) and the ongoing need for providing users with ways to interact with the systems and their recommendations (He et al. 2016), in this paper we will consider an argumentation-based recommender system setting. These systems usually encode the knowledge used for building arguments through rules of the form premises-conclusion (*e.g.*, (Briguez et al. 2014)). In that way, the user obtains recommendations based on the set of accepted and rejected arguments of the system at a given state. As explained below, there is an inherently dynamic component in this kind of systems.

The inference rules used for building the arguments involved in the system reasoning process will not be applicable at every moment. Rather, the system will only be able to use a rule when it is capable of retrieving every piece of information present in the rule’s premises; the rules that can be used at a given state can be identified as the active rules. Similarly, an argument built using a set of active rules is identified as active. As a result, in a given state of the system there will be a specific set of active arguments, and this set may vary from state to state. Moreover, since the set of accepted and rejected arguments is determined by considering only the set of active arguments, the sets of accepted and rejected arguments of the system may also vary from state to state.

Given the above mentioned setting, let us suppose that the user of such a system is not interested in obtaining a recommendation given the current state. Rather, she is interested in finding out what changes should be made to the current state in order to obtain the recommendations she desires. In other words, the user wants to know what actions she should undertake for the system to provide the recommendations she expects, which are specified in terms of the sets of arguments she wants to have as accepted or rejected. In that setting, we will abstract from the internal representation of arguments and assume that the knowledge handled by the system is represented through the use of AFs; briefly, an AF is defined by a set of arguments and an attack or conflict relation among them. On the other hand, the user goals will be expressed as arguments that will be tried to be made “$`\mathtt{in}`$” or “$`\mathtt{out}`$” in the corresponding AF. Then, in a particular state (represented as an AF), the user can check what goals are achieved by looking at the accepted arguments of the corresponding AF. Furthermore, in order to induce a change of state, the user has a set of actions she may perform. As a consequence, the application of actions will result in a new AF (obtained by adding/removing arguments and their associated attacks, as specified by the actions) that encodes the new state the system is in. To exemplify this, we consider the following scenario, which will serve as a running example throughout the rest of the paper.

<div id="Ex.description" class="example">

**Example 1**. * Suppose that a hotel H is not being recommended by an expert system (consequently, the hotel is not receiving many guests) and the hotel administrator has to do something about it. Guests have stated that the hotel has uncomfortable beds, and that it is expensive. Also, it seems to be the case that the hotel yields no revenue. In order to achieve her goal of making the hotel H be considered as a good choice for guests, the administrator has to undertake some actions, while also avoiding to obtain zero revenue.*

</div>

It is worth mentioning that the user goals may be conflicting. For instance, given the above example, the administrator might choose to lower the rates so that the hotel becomes a good choice; however, in that case, the hotel revenue could decrease. As a result, in order to achieve some goal, the user might be forced to leave others aside. Furthermore, it could be the case that a user is not able to perform the course of action leading to achieve a particular goal, due to some external constraints. In this context, the user is in need of a strategy for selecting the actions leading her to perform her tasks, while maximising the achievement of her goals. To this end, we will exploit a weighted MaxSAT approach (Li and Manya 2009), where the knowledge in the current state of the system (represented as an AF), and the available actions and goals of the user are encoded as weighted Boolean formulas. Thus, the proposed encoding for selecting the accepted arguments of the AF will account for the effect of the user actions. As part of the theoretical contribution of this paper, we will formally show the optimality of generated strategies, both in terms of the number of actions to be applied and in terms of the number of goals being achieved. Furthermore, we will provide an experimental analysis of the performance of our approach.

Our approach will contribute to expand the reasoning capabilities of expert and intelligent systems, particularly, argumentation-based recommender systems. As recalled in (He et al. 2016), the effectiveness of recommender systems goes beyond recommendation accuracy and thus, different methods and techniques facilitating the interaction between the user and the system have become of great relevance. Consequently, our contribution is to provide users of argumentation-based recommender systems with additional tools, indicating the set of actions that will have to be pursued in order to get the desired recommendations, so that they align with the users goals. In that sense, our approach has the novelty and utility of allowing the user to interact with the argumentative reasoning process carried out by the recommender system, learning how the actions she undertakes will affect the recommendations she receives.

The rest of this work is organised as follows. In Section <a href="#Sec.background" data-reference-type="ref" data-reference="Sec.background">2</a> we will start by introducing some background notions on argumentation that are required for developing our approach. Then, in Section <a href="#Sec.systemCharacterisation" data-reference-type="ref" data-reference="Sec.systemCharacterisation">3</a> we will provide a formal characterisation of a system specification, its dynamics, and define the conditions under which the user goals are achieved. Section <a href="#Sec.stratGeneration" data-reference-type="ref" data-reference="Sec.stratGeneration">4</a> introduces the MaxSAT approach for maximising goals achievement and minimising actions, including the specification of the algorithm we developed and formal results. Later, in Section <a href="#Sec.experimentation" data-reference-type="ref" data-reference="Sec.experimentation">5</a> we present and discuss the results obtained in a large empirical analysis. Finally, in Section <a href="#Sec.relatedWork" data-reference-type="ref" data-reference="Sec.relatedWork">6</a> we provide a discussion of related work and then move to Section <a href="#Sec.conclusion" data-reference-type="ref" data-reference="Sec.conclusion">7</a> to draw some conclusions and comment on future lines of work.

# Argumentation Background

As mentioned before, in this work we will consider that knowledge is represented through abstract Argumentation Frameworks (AFs) (Dung 1995). Briefly, an AF is defined in terms of a set of arguments and a set of attacks among them.

<div class="definition">

**Definition 1**. *An abstract *Argumentation Framework (AF)* is a pair $`\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle`$ where $`\mathcal{A}`$ is a finite and non-empty set of arguments and $`\ensuremath{\mathcal{R}}\subseteq \ensuremath{\mathcal{A}}\times \ensuremath{\mathcal{A}}`$ is an attack relation.*

</div>

Arguments in an AF are abstract entities (their origin is not specified), and will be denoted using bold lower-case letters. The attack relation between two arguments $`\mathbf{a}`$ and $`\mathbf{b}`$ denotes the fact that these arguments cannot be simultaneously accepted, since they are conflicting. An argument $`\mathbf{a}`$ attacks an argument $`\mathbf{b}`$ iff $`(\ensuremath{\mathbf{a}},\ensuremath{\mathbf{b}}) \in \ensuremath{\mathcal{R}}`$, noted as $`\ensuremath{\ensuremath{\mathbf{a}} \rightarrow \ensuremath{\mathbf{b}}}`$. The set of attackers of an argument $`\ensuremath{\mathbf{a}}`$ will be noted as $`\ensuremath{\mathbf{a}}^{-} \triangleq \ensuremath{\{\ensuremath{\mathbf{b}}\ |\ \ensuremath{\ensuremath{\mathbf{b}} \rightarrow \ensuremath{\mathbf{a}}}\}}`$. To illustrate this, let us consider the following example.

<div id="Ex.AF" class="example">

**Example 2**. *Let us consider the situation described in Example <a href="#Ex.description" data-reference-type="ref" data-reference="Ex.description">1</a>. In addition, suppose the administrator can lower the hotel rates, buy new beds to replace the old ones, buy slot machines to be placed in the hotel, or declare bankruptcy. To represent all the potential knowledge in the system, let us consider the following arguments and their conclusions:*

- *$`\mathbf{a}`$: “Hotel H is a good choice ”*

- *$`\mathbf{b}`$: “Hotel H has uncomfortable beds”*

- *$`\mathbf{c}`$: “Hotel H has brand-new beds”*

- *$`\mathbf{d}`$: “Hotel H is expensive”*

- *$`\mathbf{e}`$: “Hotel H yields no revenue”*

- *$`\mathbf{f}`$: “Hotel H has slot machines”*

- *$`\mathbf{g}`$: “Hotel H is bankrupt”*

*We can characterise these arguments and the conflicts between them as an AF $`\ensuremath{\ensuremath{\Omega}_{Ex}}=  \langle \{\ensuremath{\mathbf{a}}, \ensuremath{\mathbf{b}}, \ensuremath{\mathbf{c}}, \ensuremath{\mathbf{d}},  \ensuremath{\mathbf{e}}, \ensuremath{\mathbf{f}}, \ensuremath{\mathbf{g}}\},  \{\ensuremath{\ensuremath{\mathbf{b}} \rightarrow \ensuremath{\mathbf{a}}}, \ensuremath{\ensuremath{\mathbf{c}} \rightarrow \ensuremath{\mathbf{b}}}, \ensuremath{\ensuremath{\mathbf{d}} \rightarrow \ensuremath{\mathbf{a}}}, \ensuremath{\ensuremath{\mathbf{d}} \rightarrow \ensuremath{\mathbf{e}}}, \ensuremath{\ensuremath{\mathbf{f}} \rightarrow \ensuremath{\mathbf{e}}}, \ensuremath{\ensuremath{\mathbf{f}} \rightarrow \ensuremath{\mathbf{g}}}, \ensuremath{\ensuremath{\mathbf{g}} \rightarrow \ensuremath{\mathbf{f}}}, \linebreak \ensuremath{\ensuremath{\mathbf{g}} \rightarrow \ensuremath{\mathbf{a}}}, \ensuremath{\ensuremath{\mathbf{g}} \rightarrow \ensuremath{\mathbf{c}}}, \ensuremath{\ensuremath{\mathbf{c}} \rightarrow \ensuremath{\mathbf{g}}}\} \rangle`$, depicted in Figure <a href="#Fig.PotentialAF" data-reference-type="ref" data-reference="Fig.PotentialAF">1</a>. In particular, arguments $`\mathbf{b}`$ and $`\mathbf{d}`$ attack argument $`\mathbf{a}`$ since they provide reasons against the hotel H being a good choice. Then, argument $`\mathbf{d}`$ also attacks argument $`\mathbf{e}`$ because if the hotel is expensive, then there are reasons to believe that it would be profitable (*i.e.*, it would not be the case that it yields no revenue). Similarly, argument $`\mathbf{f}`$ attacks argument $`\mathbf{e}`$ because slot machines are known to be profitable. On the other hand, argument $`\mathbf{c}`$ attacks argument $`\mathbf{b}`$ since new beds are not supposed to be uncomfortable. Finally, note that arguments $`\mathbf{c}`$, $`\mathbf{f}`$ and $`\mathbf{g}`$ are linked to the effect of performing some of the administrator’s actions (respectively, buy new beds, buy slot machines, and declare bankruptcy). Moreover, the attacks between $`\mathbf{c}`$ and $`\mathbf{g}`$, and between $`\mathbf{f}`$ and $`\mathbf{g}`$ express that the conflicting arguments cannot be simultaneously accepted, since the hotel would not have been able to buy any new goods if it were bankrupt.*

</div>

<figure id="Fig.PotentialAF">
<div class="center">
<img src="figures/TotalFrame-New.png" />
</div>
<figcaption>AF of Example <a href="#Ex.AF" data-reference-type="ref" data-reference="Ex.AF">2</a></figcaption>
</figure>

In abstract argumentation, the formal definition of methods ruling the arguments evaluation process corresponds to the characterisation of argumentation semantics. A semantics definition specifies how to obtain a set of extensions, where an extension is a set of arguments that can survive together or are considered to be collectively acceptable (Baroni and Giacomin 2009). In (Dung 1995), the semantics are defined in terms of the following notions.

<div id="Def.semanticsNotions" class="definition">

**Definition 2**. *Let $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ be an abstract Argumentation Framework and $`S \subseteq \ensuremath{\mathcal{A}}`$. Then:*

- *$`S`$ is *conflict-free* iff $`\nexists \ensuremath{\mathbf{a}},\ensuremath{\mathbf{b}}\in S`$ s.t. $`(\ensuremath{\mathbf{a}},\ensuremath{\mathbf{b}}) \in \ensuremath{\mathcal{R}}`$.*

- *An argument $`\ensuremath{\mathbf{a}}\in \ensuremath{\mathcal{A}}`$ is *acceptable* w.r.t. $`S`$ iff $`\forall \ensuremath{\mathbf{b}}\in \ensuremath{\mathcal{A}}`$ s.t. $`(\ensuremath{\mathbf{b}},\ensuremath{\mathbf{a}}) \in \ensuremath{\mathcal{R}}`$, $`\exists \ensuremath{\mathbf{c}}\in S`$ s.t. $`(\ensuremath{\mathbf{c}},\ensuremath{\mathbf{b}}) \in \ensuremath{\mathcal{R}}`$.*

- *$`S`$ is *admissible* iff $`S`$ is conflict-free and every argument in $`S`$ is acceptable w.r.t. $`S`$.*

</div>

Intuitively, an argument $`\mathbf{a}`$ is acceptable with regards to a set of arguments $`S`$ if for every argument $`\mathbf{b}`$ that attacks $`\mathbf{a}`$, there is an argument $`\mathbf{c}`$ in $`S`$ that attacks $`\mathbf{b}`$(in which case $`\mathbf{c}`$ is said to defend $`\mathbf{a}`$). An admissible set of arguments $`S`$ can then be interpreted as a coherent defensible position. For instance, given the AF $`\ensuremath{\ensuremath{\Omega}_{Ex}}`$ of Example <a href="#Ex.AF" data-reference-type="ref" data-reference="Ex.AF">2</a>, the sets $`\{\ensuremath{\mathbf{d}}\}`$ and $`\{\ensuremath{\mathbf{c}}, \ensuremath{\mathbf{f}}\}`$ are admissible whereas the set $`\{\ensuremath{\mathbf{a}}, \ensuremath{\mathbf{e}}\}`$ is not. Regarding the notions of admissibility and acceptability, let us consider the admissible set $`\{\ensuremath{\mathbf{c}}, \ensuremath{\mathbf{f}}\}`$ of $`\ensuremath{\ensuremath{\Omega}_{Ex}}`$. It can be noted that adding argument $`\mathbf{d}`$ to that set will result in another admissible set. Then, we can keep adding arguments that are acceptable w.r.t. the resulting set, until every argument that can be defended by the set is in that set. Such a set will hold arguments that can stand on their own, and are associated to the notion of *complete extension* proposed in (Dung 1995). In addition, if we look for maximal complete extensions of an AF, we obtain its *preferred extensions*.

A plethora of semantics for abstract argumentation frameworks has been proposed in the literature (Baroni and Giacomin 2009; Charwat et al. 2015). In this paper, we will focus on the complete and preferred semantics proposed in (Dung 1995), since they are comprehensive enough for us to study how the addition/removal of arguments (and the attacks they are involved in) affects the goals achievement. Among the four traditional semantics proposed by (Dung 1995), preferred semantics is one of the most widely used in the literature of argumentation as it is less sceptical than grounded semantics, because the existence of extensions is always guaranteed (as opposed to stable semantics), and no extension is a proper subset of another extension (differently from complete semantics).

<div id="Def.completePreferredExtensions" class="definition">

**Definition 3**. *Let $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ be an abstract Argumentation Framework and $`S \subseteq \ensuremath{\mathcal{A}}`$. Then:*

- *$`S`$ is a *complete extension* of $`\Gamma`$ iff $`S`$ is an admissible set of $`\Gamma`$ and all arguments that are acceptable w.r.t. $`S`$ belong to $`S`$.*

- *$`S`$ is a *preferred extension* of $`\Gamma`$ iff $`S`$ is a maximal (w.r.t. $`\subseteq`$) complete extension of $`\Gamma`$.*

</div>

Given the AF $`\ensuremath{\ensuremath{\Omega}_{Ex}}`$ of Example <a href="#Ex.AF" data-reference-type="ref" data-reference="Ex.AF">2</a>, we can obtain the following preferred extensions: $`\ensuremath{\mathcal{E}}^{1}_{\ensuremath{\ensuremath{\Omega}_{Ex}}}=\{\ensuremath{\mathbf{c}},\ensuremath{\mathbf{d}}, \ensuremath{\mathbf{f}}\}`$ and $`\ensuremath{\mathcal{E}}^{2}_{\ensuremath{\ensuremath{\Omega}_{Ex}}}=\{\ensuremath{\mathbf{b}}, \ensuremath{\mathbf{d}}, \ensuremath{\mathbf{g}}\}`$. Note that none of the extensions simultaneously contains $`\mathbf{f}`$ and $`\mathbf{g}`$ or $`\mathbf{c}`$ and $`\mathbf{g}`$, capturing the conflicting nature of the administrator’s actions. Then, for instance, extension $`\ensuremath{\mathcal{E}}^{2}_{\ensuremath{\ensuremath{\Omega}_{Ex}}}`$ containing argument $`\mathbf{g}`$ would correspond to a scenario where the administrator declared the bankruptcy of the hotel. Alternatively, extension $`\ensuremath{\mathcal{E}}^{1}_{\ensuremath{\ensuremath{\Omega}_{Ex}}}`$ containing arguments $`\mathbf{c}`$ and $`\mathbf{f}`$ would correspond to a scenario where the administrator acquired new goods for the hotel.

As shown in (Caminada and Gabbay 2009), an extension of an AF $`\Gamma`$ characterises a three-valued labelling of every argument in $`\Gamma`$. Using such a characterisation, argumentation semantics can be equivalently defined in terms of labellings (see *e.g.*, (Baroni et al. 2013)). In particular, the notion of complete labelling (Caminada and Gabbay 2009) provides an equivalent characterisation of the complete semantics, establishing a one-to-one correspondence between complete labellings and complete extensions.

<div class="definition">

**Definition 4**. *Let $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ be an abstract Argumentation Framework. A total function $`\ensuremath{\mathcal{L}ab}: \ensuremath{\mathcal{A}}\mapsto \{\ensuremath{\mathtt{in}},\ensuremath{\mathtt{out}},\ensuremath{\mathtt{nondec}}\footnote{\ensuremath{\mathtt{nondec}}\ corresponds to the $\mathtt{undec}$ labelling used in the literature of argumentation. 
We have renamed it in order to avoid misunderstandings with the notation of some concepts that will be introduced in Section~\ref{Sec.stratGeneration}.} 
\}`$ is a *complete labelling* for $`\Gamma`$ iff for every $`\ensuremath{\mathbf{a}}\in \ensuremath{\mathcal{A}}`$ it holds that:*

- *$`\ensuremath{\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{a}})} = \ensuremath{\mathtt{in}}`$ iff $`\forall \ensuremath{\mathbf{b}}\in \ensuremath{\mathbf{a}}^{-}`$, $`\ensuremath{\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{b}})} = \ensuremath{\mathtt{out}}`$;*

- *$`\ensuremath{\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{a}})} = \ensuremath{\mathtt{out}}`$ iff $`\exists \ensuremath{\mathbf{b}}\in \ensuremath{\mathbf{a}}^{-}`$ s.t. $`\ensuremath{\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{b}})} = \ensuremath{\mathtt{in}}`$; and*

- *$`\ensuremath{\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{a}})} = \ensuremath{\mathtt{nondec}}`$ iff $`\nexists \ensuremath{\mathbf{b}}\in \ensuremath{\mathbf{a}}^{-}`$ s.t. $`\ensuremath{\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{b}})} = \ensuremath{\mathtt{in}}`$ and $`\exists \ensuremath{\mathbf{c}}\in \ensuremath{\mathbf{a}}^{-}`$ s.t. $`\ensuremath{\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{c}})} = \ensuremath{\mathtt{nondec}}`$*

</div>

It has been also shown in (Caminada and Gabbay 2009) that the preferred extensions of an AF $`\Gamma`$ are in one-to-one correspondence with those complete labellings of $`\Gamma`$ that maximise the set of arguments labelled $`\mathtt{in}`$. For instance, if we consider the preferred extension $`\ensuremath{\mathcal{E}}^{1}_{\ensuremath{\ensuremath{\Omega}_{Ex}}}`$ of $`\ensuremath{\ensuremath{\Omega}_{Ex}}`$, the corresponding labelling is $`\ensuremath{\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{a}})} = \ensuremath{\mathtt{out}}`$, $`\ensuremath{\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{b}})} = \ensuremath{\mathtt{out}}`$, $`\ensuremath{\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{c}})} = \ensuremath{\mathtt{in}}`$, $`\ensuremath{\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{d}})} = \ensuremath{\mathtt{in}}`$, $`\ensuremath{\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{e}})} = \ensuremath{\mathtt{out}}`$, $`\ensuremath{\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{f}})} = \ensuremath{\mathtt{in}}`$, and $`\ensuremath{\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{g}})} = \ensuremath{\mathtt{out}}`$.

# System Characterisation

As discussed in the introduction, our approach is general and thus, it can be applied to a variety of application domains where argumentation has proved being useful.

For illustration purposes, in this paper we will consider an expert or recommender system setting, where the system’s knowledge and the user goals and actions are represented by means of an AF and its components. In particular, a system will be characterised by a specification and a state. The system specification holds static information: an AF containing all conceivable arguments and the attacks between them, the available actions that the user may perform, and the goals the user has.

<div id="Def.specif" class="definition">

**Definition 5**. *A *specification* of a system for a user $`\mathtt{U}`$ is a tuple $`\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}= \ensuremath{\ensuremath{(\ensuremath{\Omega}, \ensuremath{\mathsf{Add}}, \ensuremath{\mathsf{Rem}}, \ensuremath{\mathcal{I}}, \ensuremath{\mathcal{O}})}}`$ where $`\ensuremath{\Omega}= \ensuremath{\langle \ensuremath{\mathcal{P}}, \ensuremath{\ensuremath{\mathcal{R}}}\rangle}`$ is an AF representing the potential knowledge stored within the system, $`\ensuremath{\mathsf{Add}}, \ensuremath{\mathsf{Rem}}\subseteq \ensuremath{\mathcal{P}}`$ are the sets of arguments that can be added and removed as the effect of actions performed by $`\mathtt{U}`$, and $`\ensuremath{\mathcal{I}}, \ensuremath{\mathcal{O}}\subseteq \ensuremath{\mathcal{P}}`$ are sets of arguments denoting the “$`\mathtt{in}`$” and “$`\mathtt{out}`$” goals the user $`\mathtt{U}`$ has.*

</div>

The first component in a system specification corresponds to the *potential knowledge*; that is, all the information that could be stored within the system. We refer to this knowledge as potential since it may be the case that the system has stored a piece of information (represented by a given argument) that is not currently available, for instance, because one of its premises is not available in the current state. Then, the user goals, and actions (represented in terms of the arguments they add or remove) are specified with respect to such potential knowledge.

Note that Definition <a href="#Def.specif" data-reference-type="ref" data-reference="Def.specif">5</a> does not place any restriction on the sets of user goals and actions in a system specification. Therefore, it could be the case that, for instance, an argument $`\mathbf{a}`$ is simultaneously considered as an $`\mathtt{in}`$ and $`\mathtt{out}`$ goal. Similarly, it could be the case that the user has available actions for both adding and removing an argument $`\mathbf{b}`$. Even though situations like these do not introduce technical complications (for instance, in the case of having $`\mathbf{a}`$ as an $`\mathtt{in}`$ and $`\mathtt{out}`$ goal, the user would just have to choose one goal to achieve — as they cannot be simultaneously satisfied), for simplicity, we will assume that a system specification is coherent in the sense that $`\ensuremath{\mathsf{Add}}\cap \ensuremath{\mathsf{Rem}}= \emptyset`$ and $`\ensuremath{\mathcal{I}}\cap \ensuremath{\mathcal{O}}= \emptyset`$.

In a particular *state*, the system’s active knowledge will be a subset of the potential knowledge; this is formalised as follows.

<div class="definition">

**Definition 6**. *Let $`\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}= \ensuremath{\ensuremath{(\ensuremath{\Omega}, \ensuremath{\mathsf{Add}}, \ensuremath{\mathsf{Rem}}, \ensuremath{\mathcal{I}}, \ensuremath{\mathcal{O}})}}`$ be the specification of a system for a user $`\mathtt{U}`$, with $`\ensuremath{\Omega}= \ensuremath{\langle \ensuremath{\mathcal{P}}, \ensuremath{\ensuremath{\mathcal{R}}}\rangle}`$. A *state* of $`\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}`$ is an AF $`\ensuremath{\Sigma}= \ensuremath{\langle \ensuremath{\ensuremath{\mathcal{A}}_{\ensuremath{\Sigma}}}, \ensuremath{\ensuremath{\mathcal{R}}_{\ensuremath{\Sigma}}} \rangle}`$, where $`\ensuremath{\ensuremath{\mathcal{A}}_{\ensuremath{\Sigma}}} \subseteq \ensuremath{\mathcal{P}}`$ is the set of available arguments in the state $`\ensuremath{\Sigma}`$ and $`\ensuremath{\ensuremath{\mathcal{R}}_{\ensuremath{\Sigma}}} = \ensuremath{\{(\ensuremath{\mathbf{a}},\ensuremath{\mathbf{b}})\ |\ \ensuremath{\mathbf{a}}, \ensuremath{\mathbf{b}}\in \ensuremath{\ensuremath{\mathcal{A}}_{\ensuremath{\Sigma}}},\ (\ensuremath{\mathbf{a}},\ensuremath{\mathbf{b}}) \in \ensuremath{\ensuremath{\mathcal{R}}}\}}`$ is the set of attacks between them.*

</div>

In other words, a state holds the information (arguments and attacks) that is available for the system in a particular moment. Then, given a system specification and a state, an argument from the system’s potential knowledge is said to be $`\mathtt{available}`$ if it belongs to the set of arguments of that state; otherwise, it is said to be $`\mathtt{unavailable}`$.

<div id="Ex.agent" class="example">

**Example 3**. *Consider the scenario presented in Examples <a href="#Ex.description" data-reference-type="ref" data-reference="Ex.description">1</a> and <a href="#Ex.AF" data-reference-type="ref" data-reference="Ex.AF">2</a>. The administrator (user) has the goal of making the hotel H a good choice for guests. Therefore, her set of $`\mathtt{in}`$-goals will be $`\ensuremath{\mathcal{I}}= \{\ensuremath{\mathbf{a}}\}`$, whereas her set of $`\mathtt{out}`$-goals will be $`\ensuremath{\mathcal{O}}= \{\ensuremath{\mathbf{e}}\}`$. As shown in Example <a href="#Ex.AF" data-reference-type="ref" data-reference="Ex.AF">2</a>, the administrator can lower the hotel rates (which has the effect of removing argument $`\mathbf{d}`$), buy new beds to replace the old ones (add argument $`\mathbf{c}`$), buy slot machines to be placed in the hotel (add argument $`\mathbf{f}`$) or declare the hotel bankrupt (add argument $`\mathbf{g}`$). Thus, the system specification for the administrator in such a scenario will be $`\ensuremath{\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}_{Ex}}= (\ensuremath{\ensuremath{\Omega}_{Ex}}, \{\ensuremath{\mathbf{c}}, \ensuremath{\mathbf{f}}, \ensuremath{\mathbf{g}}\}, \{\ensuremath{\mathbf{d}}\}, \{\ensuremath{\mathbf{a}}\}, \{\ensuremath{\mathbf{e}}\})`$. In addition, if we consider that the current state of the system reflects the situation described in Example <a href="#Ex.description" data-reference-type="ref" data-reference="Ex.description">1</a>, the corresponding state in $`\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}_{Ex}`$ will be $`\ensuremath{\ensuremath{\Sigma}_{Ex}}= \langle \{\ensuremath{\mathbf{a}}, \ensuremath{\mathbf{b}}, \ensuremath{\mathbf{d}}, \ensuremath{\mathbf{e}}\}, \{\ensuremath{\ensuremath{\mathbf{b}} \rightarrow \ensuremath{\mathbf{a}}}, \ensuremath{\ensuremath{\mathbf{d}} \rightarrow \ensuremath{\mathbf{a}}}, \ensuremath{\ensuremath{\mathbf{d}} \rightarrow \ensuremath{\mathbf{e}}}\}\rangle`$.*

</div>

The system state $`\ensuremath{\Sigma}_{Ex}`$ from Example <a href="#Ex.agent" data-reference-type="ref" data-reference="Ex.agent">3</a> is depicted in Figure <a href="#Fig.InitialStateAF" data-reference-type="ref" data-reference="Fig.InitialStateAF">2</a>. In particular, note that the available knowledge in $`\ensuremath{\Sigma}_{Ex}`$ is a proper subset of the universal knowledge; the available arguments and attacks are highlighted in Figure <a href="#Fig.InitialStateAF" data-reference-type="ref" data-reference="Fig.InitialStateAF">2</a>.

<figure id="Fig.InitialStateAF">
<div class="center">
<img src="figures/PartialFrame-Init.png" />
</div>
<figcaption>AF illustrating the system state <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi mathvariant="normal">Σ</mi><mrow><mi>E</mi><mi>x</mi></mrow></msub><annotation encoding="application/x-tex">\ensuremath{\Sigma}_{Ex}</annotation></semantics></math> from Example <a href="#Ex.agent" data-reference-type="ref" data-reference="Ex.agent">3</a></figcaption>
</figure>

Clearly, system inferences might change from state to state, depending on the available knowledge. Furthermore, the recommendations a user gets from the system in a given state will be determined by the arguments that end up accepted after an argumentative analysis carried out over the available knowledge in that state. Then, since the user goals are represented as arguments that will be tried to be made “$`\mathtt{in}`$” or “$`\mathtt{out}`$”, their achievement will depend on the state the system is in. Briefly, the system will achieve a user $`\mathtt{in}`$-goal  in a given state under a preferred extension if belongs to the extension in that state. In contrast, a user $`\mathtt{out}`$-goal  will be achieved by the system in a given state under a preferred extension if is available in that state but does not belong to the extension.

<div class="definition">

**Definition 7**. *Let $`\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}= \ensuremath{\ensuremath{(\ensuremath{\Omega}, \ensuremath{\mathsf{Add}}, \ensuremath{\mathsf{Rem}}, \ensuremath{\mathcal{I}}, \ensuremath{\mathcal{O}})}}`$ be the specification of a system for a user $`\mathtt{U}`$, $`\ensuremath{\Sigma}`$ a state of $`\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}`$, and $`\ensuremath{\mathcal{E}}`$ a preferred extension of $`\Sigma`$, with $`\mathcal{L}ab`$ its corresponding labelling:*

- *$`\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}`$ *achieves an $`\mathtt{in}`$-goal* $`\argi \in \ensuremath{\mathcal{I}}`$ in the state $`\ensuremath{\Sigma}`$ under the extension $`\ensuremath{\mathcal{E}}`$ iff $`\ensuremath{\ensuremath{\mathcal{L}ab}(\argi)} = \ensuremath{\mathtt{in}}`$; and*

- *$`\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}`$ *achieves an $`\mathtt{out}`$-goal* $`\argo \in \ensuremath{\mathcal{O}}`$ in the state $`\ensuremath{\Sigma}`$ under the extension $`\ensuremath{\mathcal{E}}`$ iff $`\ensuremath{\ensuremath{\mathcal{L}ab}(\argo)} = \ensuremath{\mathtt{out}}`$.*

</div>

<div id="Ex.achievement" class="example">

**Example 4**. *Let us consider the specification $`\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}_{Ex}`$ and the state $`\ensuremath{\Sigma}_{Ex}`$ from Example <a href="#Ex.agent" data-reference-type="ref" data-reference="Ex.agent">3</a>, corresponding to the situation described in Examples <a href="#Ex.description" data-reference-type="ref" data-reference="Ex.description">1</a> and <a href="#Ex.AF" data-reference-type="ref" data-reference="Ex.AF">2</a>. In state $`\ensuremath{\Sigma}_{Ex}`$, the system’s only preferred extension is $`\{\ensuremath{\mathbf{d}}, \ensuremath{\mathbf{b}}\}`$, under which the $`\mathtt{out}`$-goal $`\mathbf{e}`$ is achieved but the $`\mathtt{in}`$-goal $`\mathbf{a}`$ is not.*

</div>

As shown in Definition <a href="#Def.specif" data-reference-type="ref" data-reference="Def.specif">5</a>, a system specification for a user establishes, among other things, the actions (sets $`\mathsf{Add}`$ and $`\mathsf{Rem}`$) the user is able to perform. These actions allow the user to induce a state change in the system, modifying the set of available arguments; however, it must be noted that the set of actions does not change from state to state. Hence, if the user chooses to apply an action that adds an argument $`\mathbf{a}`$, the system will reach a state where argument $`\mathbf{a}`$ is available. Furthermore, if $`\mathbf{a}`$ was already available, then the new state will coincide with the previous one (*i.e.*, the action will have no effect).

In our approach, we are abstracting from the internal structure of actions; hence, they are simply specified in terms of the arguments (and attacks) they affect. As a result, the presence of an argument in $`\mathsf{Add}`$ (respectively, $`\mathsf{Rem}`$) represents that the user is able to perform an action that will render such argument as $`\mathtt{available}`$ (respectively, $`\mathtt{unavailable}`$). Next, we characterise the effect of applying a set of actions in a given state the system is in.

<div id="Def.actionApplication" class="definition">

**Definition 8**. *Let $`\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}= \ensuremath{\ensuremath{(\ensuremath{\Omega}, \ensuremath{\mathsf{Add}}, \ensuremath{\mathsf{Rem}}, \ensuremath{\mathcal{I}}, \ensuremath{\mathcal{O}})}}`$ be the specification of system for a user $`\mathtt{U}`$, $`\ensuremath{\Sigma}= \ensuremath{\langle \ensuremath{\ensuremath{\mathcal{A}}_{\ensuremath{\Sigma}}}, \ensuremath{\ensuremath{\mathcal{R}}_{\ensuremath{\Sigma}}} \rangle}`$ a state of $`\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}`$, $`\ensuremath{\mathsf{Add}}' \subseteq \ensuremath{\mathsf{Add}}`$ and $`\ensuremath{\mathsf{Rem}}' \subseteq \ensuremath{\mathsf{Rem}}`$. We define the effect of applying $`\ensuremath{\mathsf{Add}}'`$ and $`\ensuremath{\mathsf{Rem}}'`$ in the state $`\ensuremath{\Sigma}`$ as $`\ensuremath{\mathsf{Effect}(\ensuremath{\mathsf{Add}}', \ensuremath{\mathsf{Rem}}', \ensuremath{\Sigma})} = \ensuremath{\Sigma}'`$, where $`\ensuremath{\Sigma}'= \ensuremath{\langle \ensuremath{\ensuremath{\mathcal{A}}_{\ensuremath{\Sigma}'}}, \ensuremath{\ensuremath{\mathcal{R}}_{\ensuremath{\Sigma}'}} \rangle}`$ is a state of $`\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}`$ s.t. $`\ensuremath{\mathcal{A}}_{\ensuremath{\Sigma}'}`$ = $`(\ensuremath{\ensuremath{\mathcal{A}}_{\ensuremath{\Sigma}}}\cup \ensuremath{\mathsf{Add}}') \setminus \ensuremath{\mathsf{Rem}}'`$ and $`\ensuremath{\ensuremath{\mathcal{R}}_{\ensuremath{\Sigma}'}} = \{(\ensuremath{\mathbf{a}}, \ensuremath{\mathbf{b}}) \in \ensuremath{\ensuremath{\mathcal{R}}_{\ensuremath{\Sigma}}} \ | \ \ensuremath{\mathbf{a}}, \ensuremath{\mathbf{b}}\in \ensuremath{\ensuremath{\mathcal{A}}_{\ensuremath{\Sigma}'}}\}`$.*

</div>

Note that, even though actions are specified in terms of arguments, they also affect the attacks those arguments are involved in. That is, when applying a set of actions, the system reaches a state where the available knowledge is updated both in terms of arguments (by adding/removing arguments, as determined by the applied actions) and the attacks associated with those arguments (as the resulting state only includes attacks between available arguments).

Ideally, the user of a system that is in a particular state should strategically decide which actions to apply with the aim of achieving a desired state. Next, we define the notion of strategy for a user, which identifies a set of actions the user can apply in order to change the system’s current state.

<div class="definition">

**Definition 9**. *Let $`\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}= \ensuremath{\ensuremath{(\ensuremath{\Omega}, \ensuremath{\mathsf{Add}}, \ensuremath{\mathsf{Rem}}, \ensuremath{\mathcal{I}}, \ensuremath{\mathcal{O}})}}`$ be the specification of a system for a user $`\mathtt{U}`$ and $`\ensuremath{\Sigma}= \ensuremath{\langle \ensuremath{\ensuremath{\mathcal{A}}_{\ensuremath{\Sigma}}}, \ensuremath{\ensuremath{\mathcal{R}}_{\ensuremath{\Sigma}}} \rangle}`$ a state of $`\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}`$. A *strategy* for $`\mathtt{U}`$ in $`\Sigma`$ is defined as $`\ensuremath{\mathsf{Strat}(\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}, \ensuremath{\Sigma})} = (\ensuremath{\mathsf{Add}}', \ensuremath{\mathsf{Rem}}')`$, where $`\ensuremath{\mathsf{Add}}' \subseteq \ensuremath{\mathsf{Add}}`$ and $`\ensuremath{\mathsf{Rem}}' \subseteq \ensuremath{\mathsf{Rem}}`$.*

</div>

<div id="Ex.strategy" class="example">

**Example 5**. *Let us consider the system specification $`\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}_{Ex}`$ and the state $`\ensuremath{\Sigma}_{Ex}`$ from Example <a href="#Ex.agent" data-reference-type="ref" data-reference="Ex.agent">3</a>. If the administrator chooses to lower the hotel rates and buy new beds to replace the old ones, she will be selecting the strategy $`\ensuremath{\mathsf{Strat}(\ensuremath{\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}_{Ex}}, \ensuremath{\ensuremath{\Sigma}_{Ex}})} = (\{\ensuremath{\mathbf{c}}\}, \{\ensuremath{\mathbf{d}}\})`$. The effect of applying the actions corresponding to that strategy in the state $`\ensuremath{\Sigma}_{Ex}`$ is $`\ensuremath{\mathsf{Effect}(\{\ensuremath{\mathbf{c}}\}, \{\ensuremath{\mathbf{d}}\}, \ensuremath{\ensuremath{\Sigma}_{Ex}})} = \ensuremath{\ensuremath{\Sigma}_{Ex}}'`$; a new state $`\ensuremath{\ensuremath{\Sigma}_{Ex}}' = \langle \{\ensuremath{\mathbf{a}}, \ensuremath{\mathbf{b}}, \ensuremath{\mathbf{c}}, \ensuremath{\mathbf{e}}\}, \{\ensuremath{\ensuremath{\mathbf{b}} \rightarrow \ensuremath{\mathbf{a}}}, \ensuremath{\ensuremath{\mathbf{c}} \rightarrow \ensuremath{\mathbf{b}}}\}\rangle`$ is obtained, depicted in Figure <a href="#Fig.newStateAF" data-reference-type="ref" data-reference="Fig.newStateAF">3</a>. Furthermore, note that state $`\ensuremath{\ensuremath{\Sigma}_{Ex}}'`$ has only one preferred extension $`\{\ensuremath{\mathbf{a}}, \ensuremath{\mathbf{e}}, \ensuremath{\mathbf{c}}\}`$, under which the $`\mathtt{in}`$-goal $`\mathbf{a}`$ is achieved, but the $`\mathtt{out}`$-goal $`\mathbf{e}`$ is not.*

</div>

<figure id="Fig.newStateAF">
<div class="center">
<img src="figures/PartialFrame-StratEx.png" />
</div>
<figcaption>AF illustrating the system’s state <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msup><msub><mi mathvariant="normal">Σ</mi><mrow><mi>E</mi><mi>x</mi></mrow></msub><mo>′</mo></msup><annotation encoding="application/x-tex">\ensuremath{\ensuremath{\Sigma}_{Ex}}&#39;</annotation></semantics></math> from Example <a href="#Ex.strategy" data-reference-type="ref" data-reference="Ex.strategy">5</a></figcaption>
</figure>

As observed in the previous example, the user adopted a strategy leading to a state of the system where her goals are not fully achieved. In contrast, had she chosen a strategy where she also bought slot machines, every goal would have been achieved. Next, given a system specification for a user and a state, we will address the issue of obtaining an optimal strategy leading to a state where achievement of the user goals is maximised.

# Strategy Generation

For the generation of user strategies, we propose a two-step approach that reduces the search for strategies to a sequence of weighted MaxSAT formulae to be solved. The algorithm is based on the idea of encoding the system specification for the user $`\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}`$ and the current state $`\Sigma`$ into a sequence of MaxSAT problems, in order to identify the maximum set of goals that can be simultaneously achieved while minimising the number of actions to be applied.

A weighted MaxSAT formula is a Boolean formula composed by hard constraints, that must be satisfied in every possible solution, and soft constraints. Each soft constraint has an associated weight. The MaxSAT problem consists of finding an assignment that maximises the sum of the weights of the satisfied clauses.

## The MaxSAT Encoding

Given an AF $`\ensuremath{\Omega}= \ensuremath{\langle \ensuremath{\mathcal{P}}, \ensuremath{\ensuremath{\mathcal{R}}}\rangle}`$ representing the potential knowledge in a system specification, letting $`k = |\ensuremath{\mathcal{P}}|`$ we can identify each argument in $`\mathcal{P}`$ with an index in $`\ensuremath{\{1, \ldots k\}}`$ or, more precisely, we can define a bijection $`\phi : \ensuremath{\{1, \ldots, k\}} \mapsto \ensuremath{\mathcal{P}}`$ (the inverse map will be denoted as $`\phi^{-1}`$). $`\phi`$ will be called an indexing of $`\mathcal{P}`$ and the argument $`\phi(i)`$ will be sometimes referred to as argument $`i`$ for brevity. For each argument $`i`$ we define four Boolean variables, $`I_i`$, $`O_i`$, $`N_i`$, and $`U_i`$, with the intended meaning that $`I_i`$ is true when argument $`i`$ is labelled $`\mathtt{in}`$  false otherwise, and analogously $`O_i`$, $`N_i`$, and $`U_i`$ correspond to labels $`\mathtt{out}`$  $`\mathtt{nondec}`$  and $`\mathtt{unavailable}`$. Formally, given $`\Omega = \ensuremath{\langle \ensuremath{\mathcal{P}}, \ensuremath{\ensuremath{\mathcal{R}}}\rangle}`$ we define the corresponding set of variables as $`\mathcal{V}(\Omega) \triangleq \cup_{1 \leq i \leq k}\ensuremath{\{I_i,O_i,N_i,U_i\}}`$. Remarkably, there is not an explicit labelling for describing an argument $`i`$ as $`\mathtt{available}`$ since, in our encoding, $`i`$ is considered as $`\mathtt{available}`$ if it is labelled as $`\mathtt{in}`$, $`\mathtt{out}`$, or $`\mathtt{nondec}`$.

<div id="Def.encoding" class="definition">

**Definition 10**. *Let $`\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}= \ensuremath{\ensuremath{(\ensuremath{\Omega}, \ensuremath{\mathsf{Add}}, \ensuremath{\mathsf{Rem}}, \ensuremath{\mathcal{I}}, \ensuremath{\mathcal{O}})}}`$ be the specification of a system for a user $`\mathtt{U}`$ with $`\ensuremath{\Omega}= \ensuremath{\langle \ensuremath{\mathcal{P}}, \ensuremath{\ensuremath{\mathcal{R}}}\rangle}`$ and $`k = |\ensuremath{\mathcal{P}}|`$, $`\Sigma`$ a state of $`\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}`$, and $`\mathcal{L}ab`$ a labelling corresponding to a preferred extension of $`\Sigma`$. Let us also define, for the sake of conciseness and readability, as $`\ensuremath{\mathtt{available}}`$ a set of arguments $`\ensuremath{\mathbf{a}}`$ so that $`\{\ensuremath{\mathbf{a}}\in \ensuremath{\mathcal{P}}| \ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{a}}) = \ensuremath{\mathtt{in}}\vee \ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{a}}) = \ensuremath{\mathtt{out}}\vee \ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{a}}) = \ensuremath{\mathtt{nondec}}\}`$, and $`\ensuremath{\mathtt{unavailable}}= \ensuremath{\mathcal{P}}\backslash \ensuremath{\mathtt{available}}`$. Given a propositional language and the definitions provided above, the weighted MaxSAT encoding for identifying a strategy $`\ensuremath{\mathsf{Strat}(\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}, \ensuremath{\Sigma})}`$ minimising the number of actions needed to achieve the user goals is given by the conjunction of clauses (<a href="#lab:i" data-reference-type="ref" data-reference="lab:i">[lab:i]</a>)–(<a href="#lab:in5in" data-reference-type="ref" data-reference="lab:in5in">[lab:in5in]</a>) listed below for each argument $`\phi(i)`$:*

*``` math
\begin{equation}
\label{lab:i}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}}
\Bigl( (I_i \lor O_i \lor U_i \lor N_i) \land (\lnot I_i \lor \lnot O_i) \\  
\land (\lnot I_i \lor \lnot N_i) \land (\lnot I_i \lor \lnot U_i) \land (\lnot O_i \lor \lnot N_i) \\ 
\land (\lnot O_i \lor \lnot U_i) \land (\lnot N_i \lor \lnot U_i) \Bigr)
\end{split}
\end{equation}
```*

*``` math
\begin{equation}
\label{lab:ib}
\bigwedge_{\ensuremath{\{i | \phi(i) \in \ensuremath{\mathtt{available}}\ \wedge \ \phi(i)^{-} = \emptyset\}}}  (I_i)
\end{equation}
```*

*``` math
\begin{equation}
\label{lab:cin}
\begin{split}
\bigwedge_{\ensuremath{\{i | \phi(i)^{-} \neq \emptyset\}}} &
\left(
I_i \lor U_i \lor 
\left(\bigvee_{\ensuremath{\{ j | \ensuremath{\phi(j) \rightarrow \phi(i)}\}}} I_j \lor N_j
\right)
\right)
\end{split}
\end{equation}
```*

*``` math
\begin{equation}
\label{lab:ii}
\begin{split}
\bigwedge_{\ensuremath{\{i | \phi(i)^{-} \neq \emptyset\}}} &
\left( \bigwedge_{\ensuremath{\{j | \ensuremath{\phi(j) \rightarrow \phi(i)}\}}} \lnot I_i \lor O_j \lor U_j
\right) 
\end{split}
\end{equation}
```*

*``` math
\begin{equation}
\label{lab:iii}
\begin{split}
\bigwedge_{\ensuremath{\{i | \phi(i)^{-} \neq \emptyset\}}} &
\left( \bigwedge_{\ensuremath{\{j | \ensuremath{\phi(i) \rightarrow \phi(j)}\}}} \lnot I_i \lor O_j  \lor U_j \right) 
\end{split}
\end{equation}
```*

*``` math
\begin{equation}
\label{lab:iv}
\begin{split}
\bigwedge_{\ensuremath{\{i | \phi(i)^{-} \neq \emptyset\}}} &
\left(
\lnot O_i \lor 
\left(\bigvee_{\ensuremath{\{ j | \ensuremath{\phi(j) \rightarrow \phi(i)}\}}} I_j
\right)
\right)
\end{split}
\end{equation}
```*

<div class="minipage">

*``` math
\begin{equation}
\label{lab:inGoals}
\begin{split}
\bigwedge_{\ensuremath{\{i | \phi(i) \in \ensuremath{\mathcal{I}}\}}}
\Bigl(& I_i \Bigr)
\end{split}
\end{equation}
```*

</div>

<div class="minipage">

*``` math
\begin{equation}
\label{lab:outGoals}
\begin{split}
\bigwedge_{\ensuremath{\{i | \phi(i) \in \ensuremath{\mathcal{O}}\}}}
\Bigl(& O_i \Bigr)
\end{split}
\end{equation}
```*

</div>

<div class="minipage">

*``` math
\begin{equation}
\label{lab:notav}
\begin{split}
\bigwedge_{\ensuremath{\{i | \phi(i) \in (\ensuremath{\mathtt{available}}\setminus \ensuremath{\mathsf{Rem}})\}}}
\Bigl(& \lnot U_i \Bigr)
\end{split}
\end{equation}
```*

</div>

<div class="minipage">

*``` math
\begin{equation}
\label{lab:av}
\begin{split}
\bigwedge_{\ensuremath{\{i | \phi(i) \in (\ensuremath{\mathtt{unavailable}}\setminus \ensuremath{\mathsf{Add}})\}}}
\Bigl(& U_i \Bigr)
\end{split}
\end{equation}
```*

</div>

<div class="minipage">

*``` math
\begin{equation}
\label{lab:add}
\begin{split}
\bigwedge_{\ensuremath{\{i | \phi(i) \in \ensuremath{\mathsf{Add}}\}}}
\Bigl(&  U_i \Bigr)
\end{split}
\end{equation}
```*

</div>

<div class="minipage">

*``` math
\begin{equation}
\label{lab:rem}
\begin{split}
\bigwedge_{\ensuremath{\{i | \phi(i) \in \ensuremath{\mathsf{Rem}}\}}}
\Bigl(& \lnot U_i  \Bigr)
\end{split}
\end{equation}
```*

</div>

*In order to encode the current state $`\Sigma`$ of the system, different sets of soft clauses are added, according to the current label of an argument $`\phi(i)`$. If $`\ensuremath{\mathcal{L}ab}(\phi(i)) = \ensuremath{\mathtt{in}}`$, clauses (<a href="#lab:in2" data-reference-type="ref" data-reference="lab:in2">[lab:in2]</a>)–(<a href="#lab:un2" data-reference-type="ref" data-reference="lab:un2">[lab:un2]</a>) are added:*

<div class="minipage">

*``` math
\begin{equation}
\label{lab:in2}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}} 
\Bigl(& I_i \Bigr)
\end{split}
\end{equation}
```*

</div>

<div class="minipage">

*``` math
\begin{equation}
\label{lab:out2}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}} 
\Bigl(& \lnot O_i \Bigr)
\end{split}
\end{equation}
```*

</div>

<div class="minipage">

*``` math
\begin{equation}
\label{lab:nondec2}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}} 
\Bigl(& \lnot N_i \Bigr)
\end{split}
\end{equation}
```*

</div>

<div class="minipage">

*``` math
\begin{equation}
\label{lab:un2}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}} 
\Bigl(& \lnot U_i \Bigr)
\end{split}
\end{equation}
```*

</div>

*If $`\ensuremath{\mathcal{L}ab}(\phi(i)) = \ensuremath{\mathtt{out}}`$, clauses (<a href="#lab:in3" data-reference-type="ref" data-reference="lab:in3">[lab:in3]</a>)–(<a href="#lab:in3in" data-reference-type="ref" data-reference="lab:in3in">[lab:in3in]</a>) are added:*

<div class="minipage">

*``` math
\begin{equation}
\label{lab:in3}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}} 
\Bigl(& \lnot I_i \Bigr)
\end{split}
\end{equation}
```*

</div>

<div class="minipage">

*``` math
\begin{equation}
\label{lab:out3}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}} 
\Bigl(& O_i \Bigr)
\end{split}
\end{equation}
```*

</div>

<div class="minipage">

*``` math
\begin{equation}
\label{lab:nondec3}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}} 
\Bigl(& \lnot N_i \Bigr)
\end{split}
\end{equation}
```*

</div>

<div class="minipage">

*``` math
\begin{equation}
\label{lab:un3}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}} 
\Bigl(& \lnot U_i \Bigr)
\end{split}
\end{equation}
```*

</div>

<div class="minipage">

*``` math
\begin{equation}
\label{lab:in3in}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}} 
\Bigl(& I_i \Bigr)
\end{split}
\end{equation}
```*

</div>

*If $`\ensuremath{\mathcal{L}ab}(\phi(i)) = \ensuremath{\mathtt{nondec}}`$, clauses (<a href="#lab:in4" data-reference-type="ref" data-reference="lab:in4">[lab:in4]</a>)–(<a href="#lab:in4in" data-reference-type="ref" data-reference="lab:in4in">[lab:in4in]</a>) are added:*

<div class="minipage">

*``` math
\begin{equation}
\label{lab:in4}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}} 
\Bigl(& \lnot I_i \Bigr)
\end{split}
\end{equation}
```*

</div>

<div class="minipage">

*``` math
\begin{equation}
\label{lab:out4}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}} 
\Bigl(& \lnot O_i \Bigr)
\end{split}
\end{equation}
```*

</div>

<div class="minipage">

*``` math
\begin{equation}
\label{lab:nondec4}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}} 
\Bigl(&  N_i \Bigr)
\end{split}
\end{equation}
```*

</div>

<div class="minipage">

*``` math
\begin{equation}
\label{lab:un4}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}} 
\Bigl(& \lnot U_i \Bigr)
\end{split}
\end{equation}
```*

</div>

<div class="minipage">

*``` math
\begin{equation}
\label{lab:in4in}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}} 
\Bigl(& I_i \Bigr)
\end{split}
\end{equation}
```*

</div>

*If $`\phi(i) \in \ensuremath{\mathtt{unavailable}}`$, clauses (<a href="#lab:in5" data-reference-type="ref" data-reference="lab:in5">[lab:in5]</a>)–(<a href="#lab:in5in" data-reference-type="ref" data-reference="lab:in5in">[lab:in5in]</a>) are added:*

<div class="minipage">

*``` math
\begin{equation}
\label{lab:in5}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}} 
\Bigl(& \lnot I_i \Bigr)
\end{split}
\end{equation}
```*

</div>

<div class="minipage">

*``` math
\begin{equation}
\label{lab:out5}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}} 
\Bigl(& \lnot O_i \Bigr)
\end{split}
\end{equation}
```*

</div>

<div class="minipage">

*``` math
\begin{equation}
\label{lab:nondec5}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}} 
\Bigl(& \lnot N_i \Bigr)
\end{split}
\end{equation}
```*

</div>

<div class="minipage">

*``` math
\begin{equation}
\label{lab:un5}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}} 
\Bigl(& U_i \Bigr)
\end{split}
\end{equation}
```*

</div>

<div class="minipage">

*``` math
\begin{equation}
\label{lab:in5in}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}} 
\Bigl(& I_i \Bigr)
\end{split}
\end{equation}
```*

</div>

*Finally, weights of clauses (<a href="#lab:add" data-reference-type="ref" data-reference="lab:add">[lab:add]</a>)–(<a href="#lab:in5in" data-reference-type="ref" data-reference="lab:in5in">[lab:in5in]</a>) are assigned maintaining the following proportion: sets (<a href="#lab:in2" data-reference-type="ref" data-reference="lab:in2">[lab:in2]</a>)–(<a href="#lab:in5in" data-reference-type="ref" data-reference="lab:in5in">[lab:in5in]</a>) are assigned a weight of $`w`$, and sets (<a href="#lab:add" data-reference-type="ref" data-reference="lab:add">[lab:add]</a>)–(<a href="#lab:rem" data-reference-type="ref" data-reference="lab:rem">[lab:rem]</a>) are assigned a weight of $`5 \times w \times k`$.*

</div>

The set of clauses (<a href="#lab:i" data-reference-type="ref" data-reference="lab:i">[lab:i]</a>) ensures that exactly one label per argument is enforced. Set of clauses (<a href="#lab:ib" data-reference-type="ref" data-reference="lab:ib">[lab:ib]</a>) settles the case of unattacked $`\mathtt{available}`$ arguments –that cannot be removed by any action– that must be labelled $`\mathtt{in}`$. Note that there is no need to add similar clauses for the arguments that are currently labelled as $`\mathtt{unavailable}`$, but that can be “availabilised” via actions. This comes from the MaxSAT optimisation: if an argument is made $`\mathtt{available}`$, this is because it is needed to a achieve some goal and, in the case of unattacked arguments, the only way for affecting the extension is by being set $`\mathtt{in}`$.

Set of clauses (<a href="#lab:cin" data-reference-type="ref" data-reference="lab:cin">[lab:cin]</a>) states that if none of the attackers of argument $`i`$ is labelled as $`\mathtt{in}`$ or $`\mathtt{nondec}`$, then $`i`$ must be $`\mathtt{in}`$ or $`\mathtt{unavailable}`$. Set (<a href="#lab:ii" data-reference-type="ref" data-reference="lab:ii">[lab:ii]</a>) encodes that if an argument $`i`$ is $`\mathtt{in}`$, then all of its attackers must be either $`\mathtt{out}`$ or $`\mathtt{unavailable}`$. Similarly, set (<a href="#lab:iii" data-reference-type="ref" data-reference="lab:iii">[lab:iii]</a>) encodes that if an argument $`i`$ is $`\mathtt{in}`$, the arguments attacked by $`i`$ must be either $`\mathtt{out}`$ or $`\mathtt{unavailable}`$. Set (<a href="#lab:iv" data-reference-type="ref" data-reference="lab:iv">[lab:iv]</a>) encodes that if an argument is $`\mathtt{out}`$, then one of its attackers must be $`\mathtt{in}`$. It is worth noting that sets of clauses (<a href="#lab:i" data-reference-type="ref" data-reference="lab:i">[lab:i]</a>)–(<a href="#lab:iv" data-reference-type="ref" data-reference="lab:iv">[lab:iv]</a>) are encoding the constraints of Definition <a href="#Def.completePreferredExtensions" data-reference-type="ref" data-reference="Def.completePreferredExtensions">3</a> in terms of a complete extension, incorporating the notion of $`\mathtt{unavailable}`$ arguments, and with the additional condition that exactly one label must be assigned to each argument $`i`$.

The sets of clauses (<a href="#lab:inGoals" data-reference-type="ref" data-reference="lab:inGoals">[lab:inGoals]</a>) and (<a href="#lab:outGoals" data-reference-type="ref" data-reference="lab:outGoals">[lab:outGoals]</a>) are used to specify the goals the user has. Then, when searching for a strategy, every argument associated with an $`\mathtt{in}`$-goal will have to be labelled as $`\mathtt{in}`$. Analogously, every argument corresponding to an $`\mathtt{out}`$-goal will have to be labelled as $`\mathtt{out}`$.

Further hard constraints, specified by sets of clauses (<a href="#lab:notav" data-reference-type="ref" data-reference="lab:notav">[lab:notav]</a>) and (<a href="#lab:av" data-reference-type="ref" data-reference="lab:av">[lab:av]</a>), are used to encode the fact that some arguments which are $`\mathtt{available}`$ (respectively, $`\mathtt{unavailable}`$) cannot be removed (respectively, added) as the effect of actions performed by the user. Thus, an $`\mathtt{available}`$ argument $`i`$ for which there is no $`\mathsf{Rem}`$-action in the system specification for the user, can never be labelled as $`\mathtt{unavailable}`$. On the other hand, if $`i`$ is $`\mathtt{unavailable}`$ and there is no $`\mathsf{Add}`$-action for it, then it must remain labelled as $`\mathtt{unavailable}`$.

Sets of soft clauses (<a href="#lab:add" data-reference-type="ref" data-reference="lab:add">[lab:add]</a>) and (<a href="#lab:rem" data-reference-type="ref" data-reference="lab:rem">[lab:rem]</a>) encode the actions available to the user, in terms of the arguments that can be added or removed from the system’s knowledge (expressed as an AF). In particular, these sets of clauses encode the pre-state of arguments that may be subject to the actions performed by the user: in order for an argument to be added, it has to be labelled as $`\mathtt{unavailable}`$; analogously, in order to be removed, an argument has not to be labelled as $`\mathtt{unavailable}`$. In that way, only relevant actions are considered. It is important to note that the application of an action leads to unsatisfying the corresponding soft clause, thus reducing the quality of the solution. This mechanism prevents the solver from changing the availability of arguments that are not relevant for the sake of achieving the specified goals. Also, the weights assigned to sets of clauses (<a href="#lab:add" data-reference-type="ref" data-reference="lab:add">[lab:add]</a>) and (<a href="#lab:rem" data-reference-type="ref" data-reference="lab:rem">[lab:rem]</a>) are equal, so that all actions have the same cost.

Finally, in order to encode the current state $`\Sigma`$ of the system, different sets of soft clauses are added, according to the current label of each argument $`i`$: clauses (<a href="#lab:in2" data-reference-type="ref" data-reference="lab:in2">[lab:in2]</a>)–(<a href="#lab:un2" data-reference-type="ref" data-reference="lab:un2">[lab:un2]</a>) if $`i`$ is initially labelled as $`\mathtt{in}`$, (<a href="#lab:in3" data-reference-type="ref" data-reference="lab:in3">[lab:in3]</a>)–(<a href="#lab:in3in" data-reference-type="ref" data-reference="lab:in3in">[lab:in3in]</a>) if $`i`$ is initially labelled as $`\mathtt{out}`$, (<a href="#lab:in4" data-reference-type="ref" data-reference="lab:in4">[lab:in4]</a>)–(<a href="#lab:in4in" data-reference-type="ref" data-reference="lab:in4in">[lab:in4in]</a>) if $`i`$ is initially labelled as $`\mathtt{nondec}`$ or (<a href="#lab:in5" data-reference-type="ref" data-reference="lab:in5">[lab:in5]</a>)–(<a href="#lab:in5in" data-reference-type="ref" data-reference="lab:in5in">[lab:in5in]</a>) if $`i`$ is initially labelled as $`\mathtt{unavailable}`$.

It is important to notice the differences between the soft clauses used to encode arguments labelled as $`\mathtt{in}`$ in the current state $`\Sigma`$  and the clauses used for representing arguments currently labelled as $`\mathtt{out}`$, $`\mathtt{nondec}`$ or $`\mathtt{unavailable}`$. In fact, four clauses are used for $`\mathtt{in}`$ arguments, and five clauses are used for the remaining cases. This is due to the fact that the MaxSAT encoding is aiming at maximising the number of arguments labelled as $`\mathtt{in}`$, in cases where the current label of an argument has to be changed in order to achieve some predefined goals. For arguments currently labelled as $`\mathtt{in}`$, any change in the labelling of such arguments will result in a reduction of the weight of satisfied soft clauses. In particular, given a weight per clause of $`1`$, changing the label of an $`\mathtt{in}`$ argument will reduce the score achieved by clauses (<a href="#lab:in2" data-reference-type="ref" data-reference="lab:in2">[lab:in2]</a>)–(<a href="#lab:un2" data-reference-type="ref" data-reference="lab:un2">[lab:un2]</a>) from $`4`$ to $`2`$. In that, the MaxSAT solver will try to maintain the current labelling of such $`\mathtt{in}`$ arguments in order to maximise the overall quality of the solution. For arguments that are not labelled as $`\mathtt{in}`$ in the current state, an additional soft clause is needed. As an example, let us focus on arguments labelled as $`\mathtt{out}`$. Soft clauses (<a href="#lab:in3" data-reference-type="ref" data-reference="lab:in3">[lab:in3]</a>)–(<a href="#lab:un3" data-reference-type="ref" data-reference="lab:un3">[lab:un3]</a>), which all have a weight of $`1`$, encode the preference for maintaining the current label. For cases in which this is not possible, then the additional soft clauses (<a href="#lab:in3in" data-reference-type="ref" data-reference="lab:in3in">[lab:in3in]</a>) encode the preference for labelling arguments $`\mathtt{in}`$, if possible. Considering only clauses (<a href="#lab:in3" data-reference-type="ref" data-reference="lab:in3">[lab:in3]</a>)–(<a href="#lab:in3in" data-reference-type="ref" data-reference="lab:in3in">[lab:in3in]</a>): if the argument maintains the same label, the overall score achieved is $`4`$. If the argument is labelled as $`\mathtt{in}`$, the score is then $`3`$; any other label would result in a lower score of $`2`$. This is also the case for arguments labelled as $`\mathtt{nondec}`$ and $`\mathtt{unavailable}`$ in the current state $`\Sigma`$.

Sets (<a href="#lab:add" data-reference-type="ref" data-reference="lab:add">[lab:add]</a>)–(<a href="#lab:rem" data-reference-type="ref" data-reference="lab:rem">[lab:rem]</a>) and sets (<a href="#lab:in2" data-reference-type="ref" data-reference="lab:in2">[lab:in2]</a>)–(<a href="#lab:in5in" data-reference-type="ref" data-reference="lab:in5in">[lab:in5in]</a>) are, to some extent, complementary. The former sets explicitly encode the actions that the user can employ with the aim of achieving her goals. The latter sets are used to evaluate the impact that an action has on the current state of the system. It should be noted that the weight assigned to sets (<a href="#lab:add" data-reference-type="ref" data-reference="lab:add">[lab:add]</a>)–(<a href="#lab:rem" data-reference-type="ref" data-reference="lab:rem">[lab:rem]</a>) should be significantly larger than weight of sets (<a href="#lab:in2" data-reference-type="ref" data-reference="lab:in2">[lab:in2]</a>)–(<a href="#lab:in5in" data-reference-type="ref" data-reference="lab:in5in">[lab:in5in]</a>): in this way, the user will minimise the number of actions and, in cases where different actions allow to satisfy the goals, the action with the smallest impact on the framework is selected. Continuing with our example, clauses (<a href="#lab:add" data-reference-type="ref" data-reference="lab:add">[lab:add]</a>)–(<a href="#lab:rem" data-reference-type="ref" data-reference="lab:rem">[lab:rem]</a>) would have a weight of $`5 \times k`$; in this way, the cost of applying an action is higher than the cost of changing the labellings of all the considered arguments. This is because the application of an action would imply that the corresponding clause (<a href="#lab:add" data-reference-type="ref" data-reference="lab:add">[lab:add]</a>) or (<a href="#lab:rem" data-reference-type="ref" data-reference="lab:rem">[lab:rem]</a>) ceases to be satisfied, losing its weight. Therefore, actions are applied only when strictly necessary. If, instead, weights of sets (<a href="#lab:add" data-reference-type="ref" data-reference="lab:add">[lab:add]</a>)–(<a href="#lab:rem" data-reference-type="ref" data-reference="lab:rem">[lab:rem]</a>) and (<a href="#lab:in2" data-reference-type="ref" data-reference="lab:in2">[lab:in2]</a>)–(<a href="#lab:in5in" data-reference-type="ref" data-reference="lab:in5in">[lab:in5in]</a>) are similar, the user will not minimise the number of actions, but will minimise the overall impact on the current state of the system, ignoring the actual number of actions exploited.

## The Proposed Algorithm

We are now in the position to illustrate the proposed procedure, listed in Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a>, to generate optimal strategies for the user.

Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a> requires as input the elements in a system specification for a user: the argumentation framework $`\Omega`$ —which encodes the potential knowledge stored within the system— the set of available actions for the user $`A_\Omega = \ensuremath{\mathsf{Add}}\cup \ensuremath{\mathsf{Rem}}`$, the sets of user $`\mathtt{in}`$-goals $`\mathcal{I}`$ and $`\mathtt{out}`$-goals $`\mathcal{O}`$. Also, it takes as input an initial labelling $`L_i`$ —which distinguishes what arguments are initially $`\mathtt{in}`$, $`\mathtt{out}`$, $`\mathtt{nondec}`$ or $`\mathtt{unavailable}`$ given an initial state of the system and a preferred extension of the AF encoding that state. The provided output is a labelling $`L_m`$ which maximises the achievement of the user goals, and at the same time minimises the number of actions to be undertaken.

<div class="algorithm">

<div class="algorithmic">

$`F`$=formulaAchieveAll($`\Omega, A_\Omega, L_i, \ensuremath{\mathcal{I}}, \ensuremath{\mathcal{O}}`$) $`L_m`$ = MaxSAT($`F`$) $`F_c`$=formulaMaxAchievement($`\Omega, A_\Omega, L_i, \ensuremath{\mathcal{I}}, \ensuremath{\mathcal{O}}`$) $`L_c`$ = MaxSAT($`F_c`$) $`\ensuremath{\mathcal{I}}_s, \ensuremath{\mathcal{O}}_s`$= maximisedAchievement($`L_c`$) *unsatisfiable* $`F`$=formulaAchieveAll($`\Omega, A_\Omega, L_i, \ensuremath{\mathcal{I}}_s, \ensuremath{\mathcal{O}}_s`$) $`L_m`$ = MaxSAT($`F`$) $`L_m`$

</div>

</div>

Initially, in lines 1–3 of Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a>, it is checked whether it is possible for the agent to achieve all her goals. This can be checked by generating an appropriate MaxSAT formula, where goals are encoded using hard constraints. If the formula is satisfiable, then the MaxSAT encoding proposed in the previous section will return the labelling $`L_m`$ allowing to generate the appropriate strategy $`\ensuremath{\mathsf{Strat}(\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}, \ensuremath{\Sigma})}`$ minimising the number of actions needed to achieve every goal.

In cases where total achievement is not possible, the proposed procedure identifies the maximum set (w.r.t. size) of goals that can be achieved. This is done in lines 5–7, and corresponds to generating a MaxSAT formula where sets of clauses (<a href="#lab:in2" data-reference-type="ref" data-reference="lab:in2">[lab:in2]</a>)–(<a href="#lab:in5in" data-reference-type="ref" data-reference="lab:in5in">[lab:in5in]</a>) are omitted, sets of clauses (<a href="#lab:inGoals" data-reference-type="ref" data-reference="lab:inGoals">[lab:inGoals]</a>) and (<a href="#lab:outGoals" data-reference-type="ref" data-reference="lab:outGoals">[lab:outGoals]</a>) are encoded as *soft* clauses with a high weight, and sets of clauses (<a href="#lab:add" data-reference-type="ref" data-reference="lab:add">[lab:add]</a>) and (<a href="#lab:rem" data-reference-type="ref" data-reference="lab:rem">[lab:rem]</a>) have a very small weight. In this way, the focus is given to the maximisation of goals achievement. Once the largest achievement set has been identified, it is established as the new set of goals for the user, and a new MaxSAT formula is generated to obtain the labelling $`L_m`$ (lines 11–12) and then create the strategy $`\ensuremath{\mathsf{Strat}(\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}, \ensuremath{\Sigma})}`$. In this formula, only the goals identified in lines 5–7 are encoded by setting their corresponding *hard* clauses (<a href="#lab:inGoals" data-reference-type="ref" data-reference="lab:inGoals">[lab:inGoals]</a>) and (<a href="#lab:outGoals" data-reference-type="ref" data-reference="lab:outGoals">[lab:outGoals]</a>).

It may occur that none of the user goals can be achieved. This case is handled in lines 8–9, and an *unsatisfiable* value is returned by the algorithm.

Finally, given a system specification for a user $`\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}= \ensuremath{\ensuremath{(\ensuremath{\Omega}, \ensuremath{\mathsf{Add}}, \ensuremath{\mathsf{Rem}}, \ensuremath{\mathcal{I}}, \ensuremath{\mathcal{O}})}}`$ with $`\ensuremath{\Omega}= \ensuremath{\langle \ensuremath{\mathcal{P}}, \ensuremath{\ensuremath{\mathcal{R}}}\rangle}`$, and a labelling $`L_i`$ corresponding to a preferred extension of a state $`\Sigma`$ of $`\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}`$, the strategy $`\ensuremath{\mathsf{Strat}(\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}, \ensuremath{\Sigma})} = (\ensuremath{\mathsf{Add}}', \ensuremath{\mathsf{Rem}}')`$ is obtained from Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a> as follows: for each argument $`\ensuremath{\mathbf{a}} \in \ensuremath{\mathcal{P}}`$ labelled as $`\mathtt{unavailable}`$ in $`L_i`$ and labelled as $`\mathtt{in}`$, $`\mathtt{out}`$ or $`\mathtt{nondec}`$ in $`L_m`$, it holds that $`\ensuremath{\mathbf{a}} \in \ensuremath{\mathsf{Add}}'`$; for each argument $`\mathbf{b}`$ labelled as $`\mathtt{in}`$, $`\mathtt{out}`$ or $`\mathtt{nondec}`$ in $`L_i`$ and labelled as $`\mathtt{unavailable}`$ in $`L_m`$, it holds that $`\ensuremath{\mathbf{b}} \in \ensuremath{\mathsf{Rem}}'`$.

Next, we will show that Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a> indeed returns a strategy that minimises the number of actions and leads to a state of the system where there exists a preferred extension maximising the goals achievement. For that purpose, given a system specification for a user $`\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}`$ and a labelling $`L_i`$ corresponding to a preferred extension $`\mathcal{E}`$ of a state $`\Sigma`$ the system is in, the number of goals being achieved in $`\Sigma`$ under $`\mathcal{E}`$ will be identified as $`\mathsf{Ach}(\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}, \Sigma, L_i)`$. We start by showing that the strategy obtained form Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a> is optimal in the sense that it maximises the number of user goals that are achieved.

<div id="Th.maximiseAchievement" class="theorem">

**Theorem 1**. *Let $`\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}= \ensuremath{\ensuremath{(\ensuremath{\Omega}, \ensuremath{\mathsf{Add}}, \ensuremath{\mathsf{Rem}}, \ensuremath{\mathcal{I}}, \ensuremath{\mathcal{O}})}}`$ be the specification of a system for a user $`\mathtt{U}`$ with $`\ensuremath{\Omega}= \ensuremath{\langle \ensuremath{\mathcal{P}}, \ensuremath{\ensuremath{\mathcal{R}}}\rangle}`$, $`\Sigma`$ be a state of $`\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}`$, and $`L_i`$ a labelling corresponding to a preferred extension of $`\Sigma`$. Given the labelling $`L_m`$ returned by Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a>, the strategy $`\ensuremath{\mathsf{Strat}(\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}, \ensuremath{\Sigma})} = (\ensuremath{\mathsf{Add}}', \ensuremath{\mathsf{Rem}}')`$ obtained from Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a>, and $`\ensuremath{\mathsf{Effect}(\ensuremath{\mathsf{Add}}', \ensuremath{\mathsf{Rem}}', \ensuremath{\Sigma})} = \ensuremath{\Sigma}'`$, it holds that: there is no strategy $`\ensuremath{\mathsf{Strat}(\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}, \ensuremath{\Sigma})} = (\ensuremath{\mathsf{Add}}'', \ensuremath{\mathsf{Rem}}'')`$, with $`\ensuremath{\mathsf{Effect}(\ensuremath{\mathsf{Add}}'', \ensuremath{\mathsf{Rem}}'', \ensuremath{\Sigma})} = \ensuremath{\Sigma}''`$, s.t. there is a labelling $`L_m''`$ corresponding to a preferred extension of $`\ensuremath{\Sigma}''`$ and $`\mathsf{Ach}(\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}, \ensuremath{\Sigma}'', L_m'') > \mathsf{Ach}(\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}, \ensuremath{\Sigma}', L_m)`$.*

<div class="proof">

**Proof.* If every goal in the agent’s specification can be achieved, then the labelling $`L_m`$ will be returned by Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a> in line 3. Therefore, there will be no strategy leading to a higher level of achievement than the one found by Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a>. Otherwise, if total achievement is not possible, Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a> maximises the number of goals that can be simultaneously achieved by setting them as soft constraints instead of hard constraints (lines 5–7). Then, Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a> returns labelling $`L_m`$ by setting the sets of goals identified in line 7 as hard constraints (lines 11-12). As a result, since labelling $`L_m`$ allows to achieve every goal obtained in line 7, there is no other strategy leading to a higher level of achievement. ◻*

</div>

</div>

Theorem <a href="#Th.minimiseActions" data-reference-type="ref" data-reference="Th.minimiseActions">2</a> then shows that Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a> leads to obtaining an optimal strategy with respect to the number of actions to be applied.

<div id="Th.minimiseActions" class="theorem">

**Theorem 2**. *Let $`\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}= \ensuremath{\ensuremath{(\ensuremath{\Omega}, \ensuremath{\mathsf{Add}}, \ensuremath{\mathsf{Rem}}, \ensuremath{\mathcal{I}}, \ensuremath{\mathcal{O}})}}`$ be the specification of a system for a user $`\mathtt{U}`$ with $`\ensuremath{\Omega}= \ensuremath{\langle \ensuremath{\mathcal{P}}, \ensuremath{\ensuremath{\mathcal{R}}}\rangle}`$, $`\Sigma`$ be a state of $`\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}`$, and $`L_i`$ a labelling corresponding to a preferred extension of $`\Sigma`$. Given the labelling $`L_m`$ returned by Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a>, the strategy $`\ensuremath{\mathsf{Strat}(\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}, \ensuremath{\Sigma})} = (\ensuremath{\mathsf{Add}}', \ensuremath{\mathsf{Rem}}')`$ obtained from Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a>, and $`\ensuremath{\mathsf{Effect}(\ensuremath{\mathsf{Add}}', \ensuremath{\mathsf{Rem}}', \ensuremath{\Sigma})} = \ensuremath{\Sigma}'`$, it holds that: if there is a strategy $`\ensuremath{\mathsf{Strat}(\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}, \ensuremath{\Sigma})} = (\ensuremath{\mathsf{Add}}'', \ensuremath{\mathsf{Rem}}'')`$, with $`\ensuremath{\mathsf{Effect}(\ensuremath{\mathsf{Add}}'', \ensuremath{\mathsf{Rem}}'', \ensuremath{\Sigma})} = \ensuremath{\Sigma}''`$, and a labelling $`L_m''`$ corresponding to a preferred extension of $`\ensuremath{\Sigma}''`$ s.t. $`\mathsf{Ach}(\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}, \ensuremath{\Sigma}'', L_m'') = \mathsf{Ach}(\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}, \ensuremath{\Sigma}', L_m)`$, then $`|\ensuremath{\mathsf{Add}}'' \cup \ensuremath{\mathsf{Rem}}''| >= |\ensuremath{\mathsf{Add}}' \cup \ensuremath{\mathsf{Rem}}'|`$.*

<div class="proof">

**Proof.* By Theorem <a href="#Th.maximiseAchievement" data-reference-type="ref" data-reference="Th.maximiseAchievement">1</a>, the labelling $`L_m`$ maximises the number of user goals that can be achieved. Then, when the calls to MaxSAT are made in line 3 or 12, Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a> ensures that the selected goals (respectively, the sets $`\mathcal{I}`$ and $`\mathcal{O}`$, or the sets $`\ensuremath{\mathcal{I}}_s`$ and $`\ensuremath{\mathcal{O}}_s`$) can be fully achieved. Therefore, sets of clauses (<a href="#lab:inGoals" data-reference-type="ref" data-reference="lab:inGoals">[lab:inGoals]</a>)–(<a href="#lab:outGoals" data-reference-type="ref" data-reference="lab:outGoals">[lab:outGoals]</a>) will be set as hard constraints and the solver will focus on minimising the number of actions to be undertaken by considering the weights assigned to the sets of clauses (<a href="#lab:add" data-reference-type="ref" data-reference="lab:add">[lab:add]</a>)–(<a href="#lab:rem" data-reference-type="ref" data-reference="lab:rem">[lab:rem]</a>) and (<a href="#lab:in2" data-reference-type="ref" data-reference="lab:in2">[lab:in2]</a>)–(<a href="#lab:in5in" data-reference-type="ref" data-reference="lab:in5in">[lab:in5in]</a>). By Definition <a href="#Def.encoding" data-reference-type="ref" data-reference="Def.encoding">10</a>, weights of clauses (<a href="#lab:add" data-reference-type="ref" data-reference="lab:add">[lab:add]</a>)–(<a href="#lab:rem" data-reference-type="ref" data-reference="lab:rem">[lab:rem]</a>) are $`5 \times w \times k`$, with $`w`$ being the weight of clauses (<a href="#lab:in2" data-reference-type="ref" data-reference="lab:in2">[lab:in2]</a>)–(<a href="#lab:in5in" data-reference-type="ref" data-reference="lab:in5in">[lab:in5in]</a>) and $`k = |\ensuremath{\mathcal{P}}|`$. Then, when the current status of an argument cannot be maintained to achieve every goal, the MaxSAT solver will choose (if possible) to change its labelling without moving it from $`\mathtt{available}`$ ($`\mathtt{in}`$, $`\mathtt{out}`$, $`\mathtt{nondec}`$) to $`\mathtt{unavailable}`$ or vice-versa, as the cost reduction of doing so will be smaller than that of applying an $`\mathsf{Add}`$/$`\mathsf{Rem}`$ action on that argument. As a result, the solver will find the assignment of values (the labelling $`L_m`$) requiring the minimum number of actions (hence, the lower reduction in the quality of the solution) to be applied in order to achieve every goal. ◻*

</div>

</div>

Finally, Theorem <a href="#Th.preferredLabelling" data-reference-type="ref" data-reference="Th.preferredLabelling">3</a> shows that by applying the strategy obtained from Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a> the system reaches a state where there exists a preferred extension corresponding to the labelling returned by Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a>.

<div id="Th.preferredLabelling" class="theorem">

**Theorem 3**. *Let $`\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}= \ensuremath{\ensuremath{(\ensuremath{\Omega}, \ensuremath{\mathsf{Add}}, \ensuremath{\mathsf{Rem}}, \ensuremath{\mathcal{I}}, \ensuremath{\mathcal{O}})}}`$ be the specification of a system for a user $`\mathtt{U}`$ with $`\ensuremath{\Omega}= \ensuremath{\langle \ensuremath{\mathcal{P}}, \ensuremath{\ensuremath{\mathcal{R}}}\rangle}`$, $`\Sigma`$ be a state of $`\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}`$, and $`L_i`$ a labelling corresponding to a preferred extension of $`\Sigma`$. Given the labelling $`L_m`$ returned by Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a>, the strategy $`\ensuremath{\mathsf{Strat}(\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}, \ensuremath{\Sigma})} = (\ensuremath{\mathsf{Add}}', \ensuremath{\mathsf{Rem}}')`$ obtained from Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a>, and $`\ensuremath{\mathsf{Effect}(\ensuremath{\mathsf{Add}}', \ensuremath{\mathsf{Rem}}', \ensuremath{\Sigma})} = \ensuremath{\Sigma}'`$, it holds that $`L_m`$ is the labelling of a preferred extension of $`\ensuremath{\Sigma}'`$.*

<div class="proof">

**Proof.* Sets of clauses (<a href="#lab:i" data-reference-type="ref" data-reference="lab:i">[lab:i]</a>)–(<a href="#lab:iv" data-reference-type="ref" data-reference="lab:iv">[lab:iv]</a>) in Definition <a href="#Def.encoding" data-reference-type="ref" data-reference="Def.encoding">10</a> characterise complete labellings (Cerutti et al. 2013). Then, since Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a> sets them as hard constraints for the MaxSAT solver, the returned labelling $`L_m`$ is a complete labelling. The encoding of sets of clauses (<a href="#lab:in2" data-reference-type="ref" data-reference="lab:in2">[lab:in2]</a>)–(<a href="#lab:in5in" data-reference-type="ref" data-reference="lab:in5in">[lab:in5in]</a>) with equal weights results in that, when the current labelling of an argument is $`\mathtt{out}`$ or $`\mathtt{nondec}`$ and cannot be maintained (respectively, clauses (<a href="#lab:out3" data-reference-type="ref" data-reference="lab:out3">[lab:out3]</a>) and (<a href="#lab:nondec4" data-reference-type="ref" data-reference="lab:nondec4">[lab:nondec4]</a>)), then the solver will try to label that argument as $`\mathtt{in}`$. This is because shifting from the current labelling to $`\mathtt{in}`$ would result in satisfying three clauses ((<a href="#lab:nondec3" data-reference-type="ref" data-reference="lab:nondec3">[lab:nondec3]</a>)–(<a href="#lab:in3in" data-reference-type="ref" data-reference="lab:in3in">[lab:in3in]</a>) in the case of $`\mathtt{out}`$ arguments, and (<a href="#lab:out4" data-reference-type="ref" data-reference="lab:out4">[lab:out4]</a>), (<a href="#lab:un4" data-reference-type="ref" data-reference="lab:un4">[lab:un4]</a>)–(<a href="#lab:in4in" data-reference-type="ref" data-reference="lab:in4in">[lab:in4in]</a>) in the case of $`\mathtt{nondec}`$ arguments), whereas shifting to $`\mathtt{nondec}`$, $`\mathtt{out}`$ (depending on the initial label) or $`\mathtt{unavailable}`$ would lead to satisfy only two clauses; furthermore, in the case of shifting to $`\mathtt{unavailable}`$, the quality of the solution will be reduced even further as it would require to apply a $`\mathsf{Rem}`$ action, losing the weight of the previously satisfied clause (<a href="#lab:rem" data-reference-type="ref" data-reference="lab:rem">[lab:rem]</a>). On the other hand, in the case of an argument labelled as $`\mathtt{unavailable}`$ whose label cannot be maintained (thus, the application of an $`\mathsf{Add}`$ action is strictly necessary) the solver will also try to choose the $`\mathtt{in}`$ labelling for the same reason as with the $`\mathtt{out}`$ and $`\mathtt{nondec}`$ labellings. Thus, since by Theorem <a href="#Th.minimiseActions" data-reference-type="ref" data-reference="Th.minimiseActions">2</a> the strategy obtained from Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a> keeps the number of actions to a minimum, the MaxSAT solver will maximise the $`\mathtt{in}`$ labellings and $`L_m`$ will be a labelling corresponding to a preferred extension of $`\ensuremath{\Sigma}'`$; this is because, by Definition <a href="#Def.completePreferredExtensions" data-reference-type="ref" data-reference="Def.completePreferredExtensions">3</a>, maximising the number of arguments labelled as $`\mathtt{in}`$ leads to a maximal (w.r.t $`\subseteq`$) complete extension. ◻*

</div>

</div>

Next, we illustrate the outcome of Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a>, when applied to the running example.

<div id="Ex.strategyOpt" class="example">

**Example 6**. *Let us consider the system specification $`\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}_{Ex}`$ and the state $`\ensuremath{\Sigma}_{Ex}`$ from Example <a href="#Ex.agent" data-reference-type="ref" data-reference="Ex.agent">3</a>. Suppose we apply Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a> with the input parameters $`\Omega`$, $`A_\Omega`$, $`\mathcal{I}`$ and $`\mathcal{O}`$ being taken from the specification $`\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}_{Ex}`$, and the labelling $`L_i`$ corresponding to the preferred extension of the state $`\ensuremath{\Sigma}_{Ex}`$: $`\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{a}}) = \ensuremath{\mathtt{out}}`$, $`\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{b}}) = \ensuremath{\mathtt{in}}`$, $`\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{d}}) = \ensuremath{\mathtt{in}}`$, $`\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{e}}) = \ensuremath{\mathtt{out}}`$. Then, Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a> returns the labelling $`L_m`$: $`\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{a}}) = \ensuremath{\mathtt{in}}`$, $`\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{b}}) = \ensuremath{\mathtt{out}}`$, $`\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{c}}) = \ensuremath{\mathtt{in}}`$, $`\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{e}}) = \ensuremath{\mathtt{out}}`$, $`\ensuremath{\mathcal{L}ab}(\ensuremath{\mathbf{f}}) = \ensuremath{\mathtt{in}}`$. Note that the labelling $`L_m`$ corresponds to the preferred extension $`\{\ensuremath{\mathbf{a}}, \ensuremath{\mathbf{c}}, \ensuremath{\mathbf{f}}\}`$ of state $`\ensuremath{\ensuremath{\Sigma}_{Ex}}'' = \langle \{\ensuremath{\mathbf{a}}, \ensuremath{\mathbf{b}}, \ensuremath{\mathbf{c}}, \ensuremath{\mathbf{e}}, \ensuremath{\mathbf{f}}\},  \linebreak \{\ensuremath{\ensuremath{\mathbf{b}} \rightarrow \ensuremath{\mathbf{a}}}, \ensuremath{\ensuremath{\mathbf{c}} \rightarrow \ensuremath{\mathbf{b}}}, \ensuremath{\ensuremath{\mathbf{f}} \rightarrow \ensuremath{\mathbf{e}}}\}\rangle`$, illustrated in Figure <a href="#Fig.newStateAF-Optimal" data-reference-type="ref" data-reference="Fig.newStateAF-Optimal">4</a>. Specifically, the optimal strategy obtained from the labelling $`L_m`$ (output of Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a>) is $`\ensuremath{\mathsf{Strat}(\ensuremath{\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}_{Ex}}, \ensuremath{\ensuremath{\Sigma}_{Ex}})} = (\ensuremath{\mathsf{Add}}'', \ensuremath{\mathsf{Rem}}'')`$, with $`\ensuremath{\mathsf{Add}}'' = \{\ensuremath{\mathbf{c}}, \ensuremath{\mathbf{f}}\}`$ and $`\ensuremath{\mathsf{Rem}}'' = \{\ensuremath{\mathbf{d}}\}`$; in addition, note that $`\ensuremath{\mathsf{Effect}(\ensuremath{\mathsf{Add}}'', \ensuremath{\mathsf{Rem}}'', \ensuremath{\ensuremath{\Sigma}_{Ex}})} = \ensuremath{\ensuremath{\Sigma}_{Ex}}''`$. Finally, as expressed by the labelling $`L_m`$, the user $`\mathtt{in}`$-goal $`\mathbf{a}`$ and the $`\mathtt{out}`$-goal $`\mathbf{e}`$ are achieved in the state $`\ensuremath{\ensuremath{\Sigma}_{Ex}}''`$, reached by applying the optimal strategy $`(\ensuremath{\mathsf{Add}}'', \ensuremath{\mathsf{Rem}}'')`$.*

</div>

<figure id="Fig.newStateAF-Optimal">
<div class="center">
<img src="figures/PartialFrame-StratOpt.png" />
</div>
<figcaption>AF illustrating the system’s state <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msup><msub><mi mathvariant="normal">Σ</mi><mrow><mi>E</mi><mi>x</mi></mrow></msub><mo>″</mo></msup><annotation encoding="application/x-tex">\ensuremath{\ensuremath{\Sigma}_{Ex}}&#39;&#39;</annotation></semantics></math> from Example <a href="#Ex.strategyOpt" data-reference-type="ref" data-reference="Ex.strategyOpt">6</a></figcaption>
</figure>

# Experimental Analysis

We implemented the proposed approach using a mix of C++, for generating the encodings, and Python. Our current implementation exploits the open-wbo MaxSAT framework (Martins et al. 2014), using glucose3.0 (Audemard and Simon 2014).

For the purposes of testing, we selected 50 AFs from the benchmarks available for the ICCMA 2015 and 2017. We focused on AFs with different underlying structures, by covering all categories considered by the competition benchmarks. We selected AFs among the smallest and medium-size instances of each category, leading to consider AFs with a proportion of $`\sim 10\times`$ number of attacks with respect to the number of arguments for the 2015 benchmarks, and $`\sim 3\times`$ for the 2017 ones; the number of arguments ranges between $`189`$ and $`1,880`$, whereas the number of attacks goes from $`221`$ to $`35,559`$.

We generated different sets of experiments by considering three parameters: the deactivation quota *D* —which refers to the percentage of unavailable arguments in the initial state— the percentage of arguments to be considered as goals *G*, and the percentage of arguments that can be made available or unavailable via actions *A*. Given an AF and the value of the *D*, *G*, and *A* parameters, the system specification for a user $`\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}`$ is randomly generated using a specifically-developed Prolog approach.

A strategy $`\ensuremath{\mathsf{Strat}(\ensuremath{\ensuremath{\mathtt{S}}_{\ensuremath{\mathtt{U}}}}, \ensuremath{\Sigma})}`$ is then obtained using the proposed approach (hereinafter, MaxSAT) and three baseline approaches: *Enumeration, Brute-Force, and Randomised*. Enumeration is based on the idea of enumerating all the preferred extensions of the largest possible state the system can reach, and then selecting the preferred extension that maximises the achievement of goals. In a nutshell, it simulates cases where no reasoning can be done in terms of actions, and existing solvers —in this case ArgTools (Nofal et al. 2014), that is also used to provide the initial labelling $`L_i`$— are used to determine the level of achievement of a set of goals. Brute-Force exploits a typical brute force approach, testing all the possible combinations of actions in order to identify the combination that maximises goals achievement. Finally, Randomised exploits the knowledge of the number of actions to be applied with MaxSAT: it applies the same number of actions, but randomly selected, enumerates the preferred extensions of the resulting state and selects the one maximising goals achievement. Note that, for the three baseline approaches, the chosen preferred extension (labelling) is then used to obtain the corresponding strategy following the methodology described in Section <a href="#Sec.Algorithm" data-reference-type="ref" data-reference="Sec.Algorithm">4.2</a>.

Experiments were performed on Intel i5 2.80GHz with 8GB RAM. Each approach run was limited to a single core. The cut-off time was set to 600 CPU-time seconds.

<div class="center">

<table id="tab:exp1">
<caption>Performance of the proposed approach (MaxSAT) and the three baselines on the considered benchmarks. Results are presented in terms of average CPU-time (seconds), coverage, average achievement improvements over the initial achievement level (standard deviation), and average number of applied actions (standard deviation). Averages are computed by considering only instances solved by at least three approaches. </caption>
<thead>
<tr>
<th colspan="5" style="text-align: center;"><strong><em>D</em>=50, <em>A</em>=30, <em>G</em>=20 (20.0)</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">Approach</td>
<td style="text-align: center;">Runtime</td>
<td style="text-align: center;">Cov.</td>
<td style="text-align: center;">Ach. Imp.</td>
<td style="text-align: center;">Actions</td>
</tr>
<tr>
<td style="text-align: left;">MaxSAT</td>
<td style="text-align: center;">1.6</td>
<td style="text-align: center;">98.0</td>
<td style="text-align: center;">14.5 (4.6)</td>
<td style="text-align: center;">24.7 (20.7)</td>
</tr>
<tr>
<td style="text-align: left;">Enumeration</td>
<td style="text-align: center;">21.3</td>
<td style="text-align: center;">86.0</td>
<td style="text-align: center;">6.5 (5.9)</td>
<td style="text-align: center;">79.2 (62.9)</td>
</tr>
<tr>
<td style="text-align: left;">Brute-Force</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">—</td>
</tr>
<tr>
<td style="text-align: left;">Randomised</td>
<td style="text-align: center;">0.6</td>
<td style="text-align: center;">98.0</td>
<td style="text-align: center;">-0.5 (7.2)</td>
<td style="text-align: center;">24.7 (20.7)</td>
</tr>
<tr>
<td colspan="5" style="text-align: center;"><strong><em>D</em>=50, <em>A</em>=45, <em>G</em>=20 (18.1)</strong></td>
</tr>
<tr>
<td style="text-align: left;">Approach</td>
<td style="text-align: center;">Runtime</td>
<td style="text-align: center;">Cov.</td>
<td style="text-align: center;">Ach. Imp.</td>
<td style="text-align: center;">Actions</td>
</tr>
<tr>
<td style="text-align: left;">MaxSAT</td>
<td style="text-align: center;">4.3</td>
<td style="text-align: center;">90.0</td>
<td style="text-align: center;">21.6 (4.5)</td>
<td style="text-align: center;">34.6 (21.6)</td>
</tr>
<tr>
<td style="text-align: left;">Enumeration</td>
<td style="text-align: center;">56.2</td>
<td style="text-align: center;">74.0</td>
<td style="text-align: center;">9.4 (7.0)</td>
<td style="text-align: center;">110.6 (77.5)</td>
</tr>
<tr>
<td style="text-align: left;">Brute-Force</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">—</td>
</tr>
<tr>
<td style="text-align: left;">Randomised</td>
<td style="text-align: center;">0.7</td>
<td style="text-align: center;">90.0</td>
<td style="text-align: center;">0.7 (2.7)</td>
<td style="text-align: center;">34.6 (21.6)</td>
</tr>
<tr>
<td colspan="5" style="text-align: center;"><strong><em>D</em>=50, <em>A</em>=30, <em>G</em>=40 (19.7)</strong></td>
</tr>
<tr>
<td style="text-align: left;">Approach</td>
<td style="text-align: center;">Runtime</td>
<td style="text-align: center;">Cov.</td>
<td style="text-align: center;">Ach. Imp.</td>
<td style="text-align: center;">Actions</td>
</tr>
<tr>
<td style="text-align: left;">MaxSAT</td>
<td style="text-align: center;">7.5</td>
<td style="text-align: center;">88.0</td>
<td style="text-align: center;">13.2 (5.9)</td>
<td style="text-align: center;">35.2 (24.8)</td>
</tr>
<tr>
<td style="text-align: left;">Enumeration</td>
<td style="text-align: center;">53.9</td>
<td style="text-align: center;">80.0</td>
<td style="text-align: center;">4.0 (9.9)</td>
<td style="text-align: center;">72.4 (52.3)</td>
</tr>
<tr>
<td style="text-align: left;">Brute-Force</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">0.0</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">—</td>
</tr>
<tr>
<td style="text-align: left;">Randomised</td>
<td style="text-align: center;">0.4</td>
<td style="text-align: center;">88.0</td>
<td style="text-align: center;">0.8 (5.4)</td>
<td style="text-align: center;">35.2 (24.8)</td>
</tr>
</tbody>
</table>

</div>

Table <a href="#tab:exp1" data-reference-type="ref" data-reference="tab:exp1">1</a> compares the performance of the proposed MaxSAT approach and the three considered baseline approaches on the 50 AFs benchmarks when using *D*=50, *A*=30, and *G*=20 parameters’ value. Achievement improvement is calculated by considering the initial achievement level, which corresponds to the achievement level under the initial preferred extension of $`\ensuremath{\Sigma}`$, where no actions have been applied. Unsurprisingly, Brute-Force is never able to increase the initial achievement within the given cut-off time. It is also worth noting that an unwise actions selection can lead to dramatical reduction in the achievement level, as testified by the performance of Randomised. MaxSAT is generally fast in providing the optimal strategies, that significantly improve the initial achievement levels.

Table <a href="#tab:exp1" data-reference-type="ref" data-reference="tab:exp1">1</a> also reports the results of experiments where, in turn, the value of *A* and *G* has been increased, in order to test cases where a larger number of actions is available, and where a higher number of goals needs to be satisfied. A higher number of actions leads to a general increment in the average runtime of the considered approaches, but allows MaxSAT to furtherly increase the achievement improvement. Conversely, the higher the number of goals to be satisfied is, the harder it is to increase achievement levels. This was also confirmed by a set of additional experiments in which the *A* and *G* values were decreased: that led to an easier strategy generation process. Overall, the proposed approach demonstrated to be able to quickly generate optimal strategies for the considered benchmarks. Only in few cases, $`7`$ across all the experiments run, it runs out of CPU-time before returning a strategy, as shown by the coverage in Table <a href="#tab:exp1" data-reference-type="ref" data-reference="tab:exp1">1</a>.

In order to evaluate the impact of the deactivation quota value on the runtime performance of the proposed approach, we run additional experiment by fixing the values of *A* and *G* to, respectively, 30 and 20, while changing the value of *D* between 30, 50, and 70. Figure <a href="#fig:eva-d" data-reference-type="ref" data-reference="fig:eva-d">5</a> shows how the PAR10 of the considered approaches is affected by the value of . We omitted Brute-Force results as it did not solve any of the testing instances.

Results shown in Figure <a href="#fig:eva-d" data-reference-type="ref" data-reference="fig:eva-d">5</a> indicate that a higher percentage of de-activated arguments leads to smaller states of the system, that can be analysed faster by the approaches. On the contrary, a lower *D* value results in larger and more complex states. Nevertheless, the proposed MaxSAT approach showed to be able to quickly provide optimal strategies.

<figure id="fig:eva-d" data-latex-placement="t">
<embed src="figures/nome-crop.png" style="width:50.0%" />
<figcaption>PAR10 performance variability of MaxSAT, Enumeration (Enum) and Randomised (Rand) approaches with regards to 30, 50, and 70% deactivation quota values. Whiskers refer to the best and worst performance achieved by the system, while the box indicates the first, second, and third quartiles. <span id="fig:eva-d" data-label="fig:eva-d"></span></figcaption>
</figure>

# Related Work

Recently, the community of argumentation has gained interest in studying the computation of extensions in AFs that may change dynamically. On the one hand, there exist works aimed at efficiently computing extensions after changes in an AF have been produced, such as (Baroni et al. 2014) and (Alfano et al. 2017). When an AF is updated, the division-based method of (Baroni et al. 2014) separates the updated AF into two parts, *affected* and *unaffected*, where the set of affected arguments consists of those reachable from the added/removed arguments. Then, existing outcomes of extension computation in the unaffected sub-AF can be reused and only the acceptability status of affected arguments needs to be recomputed after updates.

Based on the work by (Baroni et al. 2014),  (Alfano et al. 2017) propose an incremental approach for efficiently re-computing a given extension of such an AF, given a set of updates to be applied to the AF known a-priori. For that purpose, they first identify a sub-AF, called *reduced AF*, on the basis of the influenced set (the portion of the original AF affected by the updates) and additional information provided by the initial extension. Then, they use any non-incremental algorithm to compute an extension of the reduced AF. Finally, they obtain the resulting extension by merging a portion of the initial extension with that computed for the reduced AF.

Although, similarly to (Baroni et al. 2014) and (Alfano et al. 2017), our approach deals with the dynamics behind the re-computation of extensions in updated AFs, there are differences between them. In particular, our approach does not rely on a set of updates (*i.e.*, the set of add/remove actions that can be performed over the AF) provided beforehand; in contrast, our proposal has the aim of identifying the optimal set of actions the user should perform in order to induce a change of state in the system (represented by an updated AF) where achievement of her goals is maximised. Furthermore, the selected course of action (following the terminology in (Alfano et al. 2017), the update) will be minimal in terms of the number of actions to be applied.

Another line of work addressing dynamics in argumentation frameworks concerns the laying of theoretical foundations for adding/removing arguments and/or attacks from AFs. As an example, (Doutre et al. 2014, 2017) provide the grounds for updating an AF by adding/removing attacks or arguments, as well as changing the acceptance status of arguments. They represent an AF using propositional logical formulas, together with constraints encoding a semantics, and describe how to update the AF in terms of operations over these formulas by means of propositional dynamic logic. Similarly to us, their approach aims at minimising the changes needed to guarantee the acceptance of one or more arguments. However, the main difference between (Doutre et al. 2014, 2017) and our work is that, given a set of possible changes (available actions), a user in our approach will select the course of action (strategy) leading to maximise achievement of her goals, even in the case where total achievement is not possible.

(Coste-Marquis et al. 2015) propose an approach where it is possible to add arguments, and also add or remove attacks between arguments of an AF in order to enforce the existence of a given extension under a particular semantics (*strict enforcement*); alternatively, when strict enforcement cannot be achieved, they propose a *non-strict* version of *enforcement* that aims at finding an extension that contains a given set of arguments. It should be noted that enforcement in (Coste-Marquis et al. 2015) can only be performed on the set of original arguments of the AF (*e.g.*, new arguments cannot be enforced to belong to an extension of the modified framework). In contrast, in our approach, the sets of $`\mathtt{in}`$-goals and $`\mathtt{out}`$-goals are defined in terms of the potential knowledge; hence, for instance, arguments that are originally unavailable can be considered as goals as well. Regarding the notion of enforcement, our approach can be considered to be closer to *non-strict enforcement*, when considering the $`\mathtt{in}`$-goals. Furthermore, when the set of goals cannot be satisfied simultaneously, our approach allows to maximise (in terms of quantity) the set of goals that can be simultaneously achieved. On the other hand, it should be noted that our approach not only accounts for “positive” enforcement (*i.e.*, the presence of arguments in a given extension) but also for “negative” enforcement; in other words, for the $`\mathtt{out}`$-goals we seek a specific labelling to be assigned on arguments: we require the corresponding arguments to be part of the available knowledge within a state, but to be labelled as $`\mathtt{out}`$.

It is important to note that, when characterising the addition of arguments and the addition or removal attacks, (Coste-Marquis et al. 2015) do not specify why those changes can be made. On the one hand, the origin of the new arguments is not specified (it is not known where do they come from, or whether they could exist at all). On the other hand, the addition or removal of attacks between arguments in their approach can be made arbitrarily. For instance, one could just remove all attacks between arguments in order to enforce the desired extension. Notwithstanding this, it is important to note that similarly to us, (Coste-Marquis et al. 2015) follow a minimal-change approach, where modifications to an AF are tried to be kept to a minimum, and exploited only when strictly necessary; however, this does not change the fact that the choice for the addition or removal of elements within the AF is arbitrary. In our approach, the modifications that are allowed to be made on an AF are specified in terms of the set of actions that can be performed; that is, they specify what arguments from the potential knowledge (and their associated attacks, when corresponding) can be added or removed from the AF that encodes a given state. As a result, arguments and attacks that do not belong to the AF encoding the potential knowledge will never be allowed to be added or removed. In this regard also note that, differently from (Coste-Marquis et al. 2015), our actions can have the effect of removing arguments.

In (Niskanen et al. 2016) the authors focus on the status enforcement of arguments. Specifically, they account for *accepted* and *rejected* statuses of arguments, similarly to our specification of arguments within the sets of $`\mathtt{in}`$-goals and $`\mathtt{out}`$-goals. Like in our approach, they allow changes in an AF to be made, and enforcement is then considered over the modified AF. However, differently from us, the only changes allowed into an AF are the addition and removal of attacks, and these can be made arbitrarily like in (Coste-Marquis et al. 2015). As another remarkable difference, their approach also characterises sceptical and credulous acceptance and rejection of sets of arguments. In particular, for instance, to enforce the credulous acceptance of a set of arguments, they look for an AF whose union of extensions contains the given set of arguments. That is, they do not enforce that the set of arguments as a whole is contained in the same extension of the AF. Hence, it could be the case that the arguments within the given set are separately contained in different extensions of the AF. In contrast, our approach guarantees to reach a state (encoded as an AF) where, when possible, the entire set of $`\mathtt{in}`$-goals is satisfied. In other words, we ensure that the set of arguments corresponding to the $`\mathtt{in}`$-goals will be contained in the same extension of the AF.

The work presented in (Baumeister et al. 2018) tackles the problem of expressing incomplete knowledge in AFs. Similarly to us, it considers a notion of uncertain knowledge (following our terminology, potential knowledge) expressed in terms of sets of uncertain arguments and attacks, leading to the existence of argument-incomplete AFs, attack-incomplete AFs, or the combination of both. In that paper, the authors seek to investigate how the modifications on AFs and the different kinds of uncertainty (on the set of arguments, on the set of attacks, or both) affects the complexity of verification problems; for instance, given an AF and a set of arguments S, they consider the following question: is there a completion AF$`^*`$ (where AF$`^*`$ is the modified version of AF after adding some uncertain arguments and/or attacks) such that S is an extension of AF$`^*`$?  Note that their approach does not focus on what characteristics such a completion should have (*e.g.*, if it adds the least possible amount of arguments and/or attacks); rather, their interest relies on the computational cost of obtaining completions, with the aim of making the process as efficient as possible.

Considering the dynamics of AFs, our approach focuses on obtaining a new AF (which encodes a new state) by applying a minimal number of actions expressed in terms of additions/removals of arguments and attacks on the original AF (encoding the previous state) so that the new AF maximises the achievement of the established sets of goals. Moreover, like in the previous cases, we can highlight the following differences between our approach and the one proposed by (Baumeister et al. 2018): whereas their approach only allows to add arguments and attacks, our approach also allows to remove arguments and their associated attacks. Also, the problem of finding a completion such that a given set of arguments is one of its extensions, addressed by (Baumeister et al. 2018), can be considered to be similar to the (positive) strict enforcement problem from (Coste-Marquis et al. 2015). On the other hand, as discussed before, our approach handles both “positive” and “negative” enforcement.

# Discussion and Concluding Remarks

In this work we proposed a combined argumentation-MaxSAT approach for maximising the achievement of the user goals, given the specification of a system. Furthermore, our approach allows the user to select a strategy for reaching the desired state of the system, requiring the minimum number of actions to be undertaken; thus, our approach is optimal with regards to two different dimensions: goals achievement and number of actions. We provided a formal analysis of the correctness of our approach, and we empirically showed that it outperforms the three baseline approaches it was tested against.

It should be noted that our approach is general but, as also illustrated in the paper, could be applied in contexts where argumentation is used to perform reasoning within expert or recommender systems. Furthermore, our approach can complement such systems, providing a decision-support mechanism for the user. This is because our approach allows the user to identify what actions she should perform in order to induce a change of state in the system, so that she obtains the recommendations she expects.

Following the discussion in Section <a href="#Sec.relatedWork" data-reference-type="ref" data-reference="Sec.relatedWork">6</a>, we can conclude that our approach is complementary to existing works in the literature of argumentation that deal with efficient re-computation of extensions in dynamic AFs, as well as those addressing the issue of extension enforcement. Future work will include an experimental evaluation of the proposed approach on complex real-world scenarios, and the possibility for the user to challenge her goals. That is, it would be interesting to argumentatively reason about the validity of the user goals. Then, for instance, a user may be able to find arguments to challenge the fact that $`\mathbf{g}`$ is a goal and, in that case, the acceptability status of $`\mathbf{g}`$ will not be relevant for determining the level of achievement.

Furthermore, we plan to extend our approach to account for priorities between the user goals in cases where total achievement is not possible. To that end, when turning sets (<a href="#lab:inGoals" data-reference-type="ref" data-reference="lab:inGoals">[lab:inGoals]</a>) and (<a href="#lab:outGoals" data-reference-type="ref" data-reference="lab:outGoals">[lab:outGoals]</a>) into soft clauses, their weights would have to be adjusted to reflect the priorities so that the higher the weight of a clause is, the higher the importance of the goal it encodes. As a result, the strategy obtained from Algorithm <a href="#alg-total" data-reference-type="ref" data-reference="alg-total">[alg-total]</a> would lead the system to achieve the set of user goals that provides the best balance between quantity and priority; this is because the MaxSAT solver will search for the solution that maximises the sum of the weights associated with the soft clauses encoding the agent’s goals.

Related to the above, the literature of argumentation offers some approaches where the elements in an AF can be associated with different weights or strengths (Bench-Capon 2003; Amgoud et al. 2017), which can be considered to extend our approach. In particular, Value-based Argumentation Frameworks (Bench-Capon 2003) extend Dung’s AFs by mapping each argument in the framework to a value. Hence, the strength of an argument depends on the social values it advances, and determining whether the attack of one argument on another succeeds depends on the comparative strength of the values advanced by the arguments concerned. Similarly, (Amgoud et al. 2017) incorporates a weighting function $`w`$ which associates each argument in the framework with a real number in the interval $`[0,1]`$, where $`w(\ensuremath{\mathbf{a}})`$ represents the intrinsic strength of argument $`\mathbf{a}`$. Then, the authors focus on the characterisation of different acceptability semantics which satisfy a set of principles, with the aim to establish the overall strength of each argument in the framework. Specifically, as a perspective for future work, we could consider one of these extended frameworks and make use of the weights associated with arguments to, as mentioned before, establish priorities between the user goals. In that way, the weights of the goal arguments will have a direct impact in the solution obtained through our combined argumentation-MaxSAT approach.

Finally, it should be noted that our approach currently has the limitation that each action only allows for the addition or removal of one argument, respectively. As a perspective for future work, we also plan to generalise the characterisation of actions in two complementary directions. On the one hand, we plan to redefine the actions so that they allow for the addition and/or removal of multiple arguments. In that sense, they would be more closely related to the characterisation of actions in domains like planning. On the other hand, we intend to include new kinds of actions enabling the addition and removal of attacks between arguments in the framework. In this way, we would bring our approach even more close to others like (Alfano et al. 2017), where updates to an AF concerning the addition and/or removal of attacks are considered.

# Acknowledgments

This work has been partially supported by EU H2020 research and innovation programme under the Marie Sklodowska-Curie grant agreement No. 690974 for the project MIREL: MIning and REasoning with Legal texts.

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-AlfanoGP17" class="csl-entry">

Alfano, Gianvincenzo, Sergio Greco, and Francesco Parisi. 2017. “Efficient Computation of Extensions for Dynamic Abstract Argumentation Frameworks: An Incremental Approach.” *Proceedings of the Twenty-Sixth International Joint Conference on Artificial Intelligence, IJCAI*, 49–55.

</div>

<div id="ref-AmgoudBDV17" class="csl-entry">

Amgoud, Leila, Jonathan Ben-Naim, Dragan Doder, and Srdjan Vesic. 2017. “Acceptability Semantics for Weighted Argumentation Frameworks.” *Proceedings of the Twenty-Sixth International Joint Conference on Artificial Intelligence, IJCAI 2017, Melbourne, Australia, August 19-25, 2017*, 56–62.

</div>

<div id="ref-AmgoudV09" class="csl-entry">

Amgoud, Leila, and Srdjan Vesic. 2009. “On Revising Argumentation-Based Decision Systems.” *ECSQARU*, Lecture notes in computer science, vol. 5590: 71–82.

</div>

<div id="ref-AtkinsonCMPR16" class="csl-entry">

Atkinson, Katie, Federico Cerutti, Peter McBurney, Simon Parsons, and Iyad Rahwan. 2016. “Special Issue on Argumentation in Multi-Agent Systems.” *Argument & Computation* 7 (2-3): 109–12.

</div>

<div id="ref-glucose" class="csl-entry">

Audemard, Gilles, and Laurent Simon. 2014. “Lazy Clause Exchange Policy for Parallel SAT Solvers.” In *Theory and Applications of Satisfiability Testing–SAT 2014*.

</div>

<div id="ref-BaroniCDG13" class="csl-entry">

Baroni, Pietro, Federico Cerutti, Paul E. Dunne, and Massimiliano Giacomin. 2013. “Automata for Infinite Argumentation Structures.” *Artif. Intell.* 203: 104–50. <https://doi.org/10.1016/j.artint.2013.05.002>.

</div>

<div id="ref-BaroniCGG11" class="csl-entry">

Baroni, Pietro, Federico Cerutti, Massimiliano Giacomin, and Giovanni Guida. 2011. “AFRA: Argumentation Framework with Recursive Attacks.” *Int. J. Approx. Reasoning* 52 (1): 19–37.

</div>

<div id="ref-BaroniG09" class="csl-entry">

Baroni, Pietro, and Massimiliano Giacomin. 2009. “Semantics of Abstract Argument Systems.” In *Argumentation in Artificial Intelligence*. <https://doi.org/10.1007/978-0-387-98197-0_2>.

</div>

<div id="ref-BaroniGL14" class="csl-entry">

Baroni, Pietro, Massimiliano Giacomin, and Beishui Liao. 2014. “On Topology-Related Properties of Abstract Argumentation Semantics. A Correction and Extension to Dynamics of Argumentation Systems: A Division-Based Method.” *Artif. Intell.* 212: 104–15.

</div>

<div id="ref-BaumeisterEtal18" class="csl-entry">

Baumeister, Dorothea, Daniel Neugebauer, Jörg Rothe, and Hilmar Schadrack. 2018. “Verification in Incomplete Argumentation Frameworks.” *Artif. Intell.* 264: 1–26.

</div>

<div id="ref-Bedi-Vashisth14" class="csl-entry">

Bedi, Punam, and Pooja Bhatt Vashisth. 2014. “Empowering Recommender Systems Using Trust and Argumentation.” *Inf. Sci.* 279: 569–86.

</div>

<div id="ref-Bench-Capon03" class="csl-entry">

Bench-Capon, Trevor J. M. 2003. “Persuasion in Practical Argument Using Value-Based Argumentation Frameworks.” *J. Log. Comput.* 13 (3): 429–48.

</div>

<div id="ref-Bench-CaponD07" class="csl-entry">

Bench-Capon, Trevor J. M., and Paul E. Dunne. 2007. “Argumentation in Artificial Intelligence.” *Artif. Intell.* 171 (10-15): 619–41. <https://doi.org/10.1016/j.artint.2007.05.001>.

</div>

<div id="ref-BesnardGHMPST14" class="csl-entry">

Besnard, Philippe, Alejandro Javier Garcı́a, Anthony Hunter, et al. 2014. “Introduction to Structured Argumentation.” *Argument & Computation* 5 (1): 1–4.

</div>

<div id="ref-BesnardH09" class="csl-entry">

Besnard, Philippe, and Anthony Hunter. 2008. *Elements of Argumentation*. MIT Press.

</div>

<div id="ref-BlackH09" class="csl-entry">

Black, Elizabeth, and Anthony Hunter. 2009. “An Inquiry Dialogue System.” *Autonomous Agents and Multi-Agent Systems* 19 (2): 173–209.

</div>

<div id="ref-BriguezEtal14" class="csl-entry">

Briguez, Cristian E., Maximiliano Celmo Budán, Cristhian A. D. Deagustini, Ana Gabriela Maguitman, Marcela Capobianco, and Guillermo Ricardo Simari. 2014. “Argument-Based Mixed Recommenders and Their Application to Movie Suggestion.” *Expert Syst. Appl.* 41 (14): 6467–82.

</div>

<div id="ref-CaminadaG09" class="csl-entry">

Caminada, Martin W. A., and Dov M. Gabbay. 2009. “A Logical Account of Formal Argumentation.” *Studia Logica* 93 (2-3): 109–45. <https://doi.org/10.1007/s11225-009-9218-x>.

</div>

<div id="ref-CayrolL13" class="csl-entry">

Cayrol, Claudette, and Marie-Christine Lagasquie-Schiex. 2013. “Bipolarity in Argumentation Graphs: Towards a Better Understanding.” *Int. J. Approx. Reasoning* 54 (7): 876–99.

</div>

<div id="ref-CayrolSL08" class="csl-entry">

Cayrol, Claudette, Florence Dupin de Saint-Cyr, and Marie-Christine Lagasquie-Schiex. 2008. “Revision of an Argumentation System.” *KR*, 124–34.

</div>

<div id="ref-CeruttiDGV13" class="csl-entry">

Cerutti, Federico, Paul E. Dunne, Massimiliano Giacomin, and Mauro Vallati. 2013. “Computing Preferred Extensions in Abstract Argumentation: A SAT-Based Approach.” *Theory and Applications of Formal Argumentation - Second International Workshop, TAFA 2013, Beijing, China, August 3-5, 2013, Revised Selected Papers*, 176–93.

</div>

<div id="ref-CharwatDGWW15" class="csl-entry">

Charwat, Günther, Wolfgang Dvorák, Sarah Alice Gaggl, Johannes Peter Wallner, and Stefan Woltran. 2015. “Methods for Solving Reasoning Problems in Abstract Argumentation - A Survey.” *Artif. Intell.* 220: 28–63. <https://doi.org/10.1016/j.artint.2014.11.008>.

</div>

<div id="ref-Chesnevar-Maguitman-Gonzalez09" class="csl-entry">

Chesñevar, Carlos Iván, Ana Gabriela Maguitman, and Marı́a Paula González. 2009. “Empowering Recommendation Technologies through Argumentation.” In *Argumentation in Artificial Intelligence*.

</div>

<div id="ref-CohenGGS14" class="csl-entry">

Cohen, Andrea, Sebastian Gottifredi, Alejandro Javier Garcı́a, and Guillermo Ricardo Simari. 2014. “A Survey of Different Approaches to Support in Argumentation Systems.” *Knowledge Eng. Review* 29 (5): 513–50.

</div>

<div id="ref-Coste-MarquisEtal15" class="csl-entry">

Coste-Marquis, Sylvie, Sébastien Konieczny, Jean-Guy Mailly, and Pierre Marquis. 2015. “Extension Enforcement in Abstract Argumentation as an Optimization Problem.” *Proceedings of the Twenty-Fourth International Joint Conference on Artificial Intelligence, IJCAI 2015, Buenos Aires, Argentina, July 25-31, 2015*, 2876–82.

</div>

<div id="ref-DoutreHP14" class="csl-entry">

Doutre, Sylvie, Andreas Herzig, and Laurent Perrussel. 2014. “A Dynamic Logic Framework for Abstract Argumentation.” *Principles of Knowledge Representation and Reasoning: Proceedings of the Fourteenth International Conference, KR 2014, Vienna, Austria, July 20-24, 2014*.

</div>

<div id="ref-DoutreMM17" class="csl-entry">

Doutre, Sylvie, Faustine Maffre, and Peter McBurney. 2017. “A Dynamic Logic Framework for Abstract Argumentation: Adding and Removing Arguments.” *Advances in Artificial Intelligence: From Theory to Practice - 30th International Conference on Industrial Engineering and Other Applications of Applied Intelligent Systems, IEA/AIE 2017, Arras, France, June 27-30, 2017, Proceedings, Part II*, 295–305.

</div>

<div id="ref-DoutreMailly18" class="csl-entry">

Doutre, Sylvie, and Jean-Guy Mailly. 2018. “Constraints and Changes: A Survey of Abstract Argumentation Dynamics.” *Argument & Computation* 9 (3): 223–48.

</div>

<div id="ref-dung1995" class="csl-entry">

Dung, Phan M. 1995. “<span class="nocase">On the Acceptability of Arguments and Its Fundamental Role in Nonmonotonic Reasoning, Logic Programming, and n-Person Games</span>.” *Artif Intell* 77 (2): 321–57.

</div>

<div id="ref-FerrettiTGES17" class="csl-entry">

Ferretti, Edgardo, Luciano H. Tamargo, Alejandro Javier Garcı́a, Marcelo Luis Errecalde, and Guillermo Ricardo Simari. 2017. “An Approach to Decision Making Based on Dynamic Argumentation Systems.” *Artif. Intell.* 242: 107–31.

</div>

<div id="ref-GomezEtal16" class="csl-entry">

Gómez, Sergio Alejandro, Anca Goron, Adrian Groza, and Ioan Alfred Letia. 2016. “Assuring Safety in Air Traffic Control Systems with Argumentation and Model Checking.” *Expert Syst. Appl.* 44: 367–85.

</div>

<div id="ref-GottifrediCGS18" class="csl-entry">

Gottifredi, Sebastian, Andrea Cohen, Alejandro Javier Garcı́a, and Guillermo Ricardo Simari. 2018. “Characterizing Acceptability Semantics of Argumentation Frameworks with Recursive Attack and Support Relations.” *Artif. Intell.* 262: 336–68.

</div>

<div id="ref-HePV16" class="csl-entry">

He, Chen, Denis Parra, and Katrien Verbert. 2016. “Interactive Recommender Systems: A Survey of the State of the Art and Future Research Challenges and Opportunities.” *Expert Syst. Appl.* 56: 9–27.

</div>

<div id="ref-li2009maxsat" class="csl-entry">

Li, Chu Min, and Felip Manya. 2009. “MaxSAT, Hard and Soft Constraints.” *Handbook of Satisfiability* 185: 613–31.

</div>

<div id="ref-LiaoJK11" class="csl-entry">

Liao, Bei Shui, Li Jin, and Robert C. Koons. 2011. “Dynamics of Argumentation Systems: A Division-Based Method.” *Artif. Intell.* 175 (11): 1790–814.

</div>

<div id="ref-openwbo" class="csl-entry">

Martins, Ruben, Vasco Manquinho, and Inês Lynce. 2014. “Open-WBO: A Modular MaxSAT Solver.” In *Theory and Applications of Satisfiability Testing–SAT 2014*.

</div>

<div id="ref-Niskanen-Wallner-Jarvislao16" class="csl-entry">

Niskanen, Andreas, Johannes Peter Wallner, and Matti Järvisalo. 2016. “Optimal Status Enforcement in Abstract Argumentation.” *Proceedings of the Twenty-Fifth International Joint Conference on Artificial Intelligence, IJCAI 2016, New York, NY, USA, 9-15 July 2016*, 1216–22.

</div>

<div id="ref-NofalAD14" class="csl-entry">

Nofal, Samer, Katie Atkinson, and Paul E. Dunne. 2014. “Algorithms for Decision Problems in Argument Systems under Preferred Semantics.” *Artif. Intell.* 207: 23–51. <https://doi.org/10.1016/j.artint.2013.11.001>.

</div>

<div id="ref-RodriguezHPPDJ17" class="csl-entry">

Rodrı́guez, Paula, Stella Heras, Javier Palanca, Jhon M. Poveda, Néstor D. Duque, and Vicente Julián. 2017. “An Educational Recommender System Based on Argumentation Theory.” *AI Commun.* 30 (1): 19–36.

</div>

<div id="ref-SimariR2009" class="csl-entry">

Simari, Guillermo Ricardo, and Iyad Rahwan, eds. 2009. *Argumentation in Artificial Intelligence*. Springer.

</div>

<div id="ref-TezeGGS15" class="csl-entry">

Teze, Juan Carlos, Sebastian Gottifredi, Alejandro Javier Garcı́a, and Guillermo Ricardo Simari. 2015b. “Improving Argumentation-Based Recommender Systems through Context-Adaptable Selection Criteria.” *Expert Syst. Appl.* 42 (21): 8243–58.

</div>

<div id="ref-TezeEtal15" class="csl-entry">

Teze, Juan Carlos, Sebastian Gottifredi, Alejandro Javier Garcı́a, and Guillermo Ricardo Simari. 2015a. “Improving Argumentation-Based Recommender Systems through Context-Adaptable Selection Criteria.” *Expert Syst. Appl.* 42 (21): 8243–58.

</div>

<div id="ref-Thimm14" class="csl-entry">

Thimm, Matthias. 2014. “Strategic Argumentation in Multi-Agent Systems.” *KI* 28 (3): 159–68.

</div>

</div>

[^1]: `http://argumentationcompetition.org`
