---
title: "An SCC Recursive Meta-Algorithm for Computing Preferred Labellings in Abstract Argumentation"
authors: ["Federico Cerutti", "Massimiliano Giacomin", "Mauro Vallati", "Marina Zanella"]
venue: "Principles of Knowledge Representation and Reasoning: Proceedings of the Fourteenth International Conference, KR 2014, Vienna, Austria, July 20-24, 2014"
year: 2014
type: "conference"
url: "https://aaai.org/papers/0042-7974-an-scc-recursive-meta-algorithm-for-computing-preferred-labellings-in-abstract-argumentation/"
publisher: "AAAI Press"
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:conf/kr/CeruttiGVZ14"
abstract: "This paper presents a meta-algorithm for the computation of preferred labellings, based on the general recursive schema for argumentation semantics called SCC-Recursiveness. The idea is to recursively decompose a framework so as to compute semantics labellings on restricted sub-frameworks, in order to reduce the computational effort. The meta-algorithm can be instantiated with a specific \"base algorithm\", applied to the base case of the recursion, which can be obtained by generalizing existing algorithms in order to compute labellings in restricted sub-frameworks. We devise for this purpose a generalization of a SAT-based algorithm, and provide an empirical investigation to show the significant improvement of performances obtained by exploiting the SCC-recursive schema."
---

> **Author accepted manuscript.** Federico Cerutti, Massimiliano Giacomin, Mauro Vallati, Marina Zanella. An SCC Recursive Meta-Algorithm for Computing Preferred Labellings in Abstract Argumentation. Principles of Knowledge Representation and Reasoning: Proceedings of the Fourteenth International Conference, KR 2014, Vienna, Austria, July 20-24, 2014, 2014.

# An SCC Recursive Meta-Algorithm for Computing Preferred Labellings in Abstract Argumentation

Federico Cerutti, Massimiliano Giacomin, Mauro Vallati, Marina Zanella

## Abstract

This paper presents a meta-algorithm for the computation of preferred labellings, based on the general recursive schema for argumentation semantics called SCC-Recursiveness. The idea is to recursively decompose a framework so as to compute semantics labellings on restricted sub-frameworks, in order to reduce the computational effort. The meta-algorithm can be instantiated with a specific "base algorithm", applied to the base case of the recursion, which can be obtained by generalizing existing algorithms in order to compute labellings in restricted sub-frameworks. We devise for this purpose a generalization of a SAT-based algorithm, and provide an empirical investigation to show the significant improvement of performances obtained by exploiting the SCC-recursive schema.

# Introduction

Dung’s theory of abstract argumentation (Dung 1995) is a unifying framework able to encompass a large variety of specific formalisms in the areas of nonmonotonic reasoning, logic programming and computational argumentation. It is based on the notion of argumentation framework ($`AF`$), consisting of a set of arguments and an *attack* relation between them. Different *argumentation semantics* introduce in a declarative way the criteria to determine which arguments emerge as ‘justified’ from the conflict, by identifying a number of *extensions*, i.e. sets of arguments that can “survive the conflict together”. In (Dung 1995) four “traditional” semantics were introduced, namely *complete*, *grounded*, *stable*, and *preferred* semantics. For an introduction on alternative semantics, see (Baroni et al. 2011).

The main computational problems in abstract argumentation include *decision* and *construction* problems, and turn out to be computationally intractable for most of argumentation semantics (Dunne and Wooldridge 2009). In this paper we focus on the *extension enumeration* problem, i.e. constructing *all* extensions prescribed for a given $`AF`$: its solution provides complete information concerning the justification status of arguments and subsumes the solutions to the other problems.

On the practical side, few results are available on the development of efficient algorithms for abstract argumentation and their empirical assessment. In particular, in (Cerutti et al. 2013, 2014) a SAT-based approach has been proposed to solve the extension enumeration problem for preferred semantics. Preferred semantics represents the main contribution in Dung’s theory, as it allows multiple extensions (differently from grounded semantics), the existence of extensions is always guaranteed (differently from stable semantics), and no extension is a proper subset of another extension (differently from complete semantics). The proposed approach basically performs a search in the space of complete extensions to enumerate the maximal ones, exploiting a SAT solver to identify the relevant search states. In (Cerutti et al. 2014) it has been shown to be competitive w.r.t. other state-of-the-art systems including ASPARTIX (Egly et al. 2010), ASPARTIX-META (Dvořák et al. 2011) and the system presented in (Nofal et al. 2012). A limitation of this approach is that it is always applied to the $`AF`$ as a whole, without dividing the enumeration problem into a number of simpler sub-problems.

In this paper, we aim at showing (i) an approach for dividing the problem of enumerating the preferred extensions into sub-problems, and (ii) that such an approach reduces the overall computational effort. In particular, we rely on the SCC-recursive schema, first introduced in (Baroni et al. 2005), which is a semantics definition schema where extensions are defined at the level of the sub-frameworks identified by the strongly connected components. It is worth to mention that the focus of this paper is on preferred semantics, but the devised meta-algorithm can be instantiated with various specific “base algorithms” and applied to a variety of semantics.

The paper is organised as follows. After recallling some necessary background in the first section, the SCC-recursive schema is reviewed in the next one. Then the parametric meta-algorithm is presented, and the generalization of the SAT-based algorithm of (Cerutti et al. 2014) is described. Next section describes the test setting and comments the experimental results, while the last section provides a final discussion and concludes the paper. Proofs are omitted or sketched due to space limitations.

# Background

An argumentation framework (Dung 1995) consists of a set of arguments[^1] and a binary attack relation between them.

<div class="definition">

**Definition 1**. *An *argumentation framework* ($`AF`$) is a pair $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ where $`\ensuremath{\mathcal{A}}`$ is a set of arguments and $`\ensuremath{\mathcal{R}}\subseteq \ensuremath{\mathcal{A}}\times \ensuremath{\mathcal{A}}`$. We say that $`\textrm{\textbf{b}}`$ *attacks* $`\textrm{\textbf{a}}`$ iff $`\ensuremath{\langle \ensuremath{\textrm{\textbf{b}}},\ensuremath{\textrm{\textbf{a}}} \rangle} \in \ensuremath{\mathcal{R}}`$, also denoted as $`\ensuremath{\ensuremath{\textrm{\textbf{b}}} \rightarrow \ensuremath{\textrm{\textbf{a}}}}`$. The set of attackers of an argument $`\ensuremath{\textrm{\textbf{a}}}`$ will be denoted as $`\ensuremath{\textrm{\textbf{a}}}^{-} \triangleq \ensuremath{\{\ensuremath{\textrm{\textbf{b}}}: \ensuremath{\ensuremath{\textrm{\textbf{b}}} \rightarrow \ensuremath{\textrm{\textbf{a}}}}\}}`$, the set of arguments attacked by $`\ensuremath{\textrm{\textbf{a}}}`$ will be denoted as $`\ensuremath{\textrm{\textbf{a}}}^{+} \triangleq \ensuremath{\{\ensuremath{\textrm{\textbf{b}}}: \ensuremath{\ensuremath{\textrm{\textbf{a}}} \rightarrow \ensuremath{\textrm{\textbf{b}}}}\}}`$. We also extend these notations to sets of arguments, i.e. given $`E \subseteq \ensuremath{\mathcal{A}}`$, $`E^{-} \triangleq \ensuremath{\{\ensuremath{\textrm{\textbf{b}}}\mid \exists \ensuremath{\textrm{\textbf{a}}}\in E, \ensuremath{\ensuremath{\textrm{\textbf{b}}} \rightarrow \ensuremath{\textrm{\textbf{a}}}}\}}`$ and $`E^{+} \triangleq \ensuremath{\{\ensuremath{\textrm{\textbf{b}}}\mid \exists \ensuremath{\textrm{\textbf{a}}}\in E, \ensuremath{\ensuremath{\textrm{\textbf{a}}} \rightarrow \ensuremath{\textrm{\textbf{b}}}}\}}`$.*

</div>

An argument $`\ensuremath{\textrm{\textbf{a}}}`$ without attackers, i.e. such that $`\ensuremath{\textrm{\textbf{a}}}^{-} = \emptyset`$, is said *initial*. Moreover, each argumentation framework has an associated directed graph where the vertices are the arguments, and the edges are the attacks.

The basic properties of conflict–freeness, acceptability, and admissibility of a set of arguments are fundamental for the definition of argumentation semantics.

<div id="def:recall" class="definition">

**Definition 2**. *Given an $`\ensuremath{AF}`$ $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$:*

- *a set $`\ensuremath{S}\subseteq \ensuremath{\mathcal{A}}`$ is a *conflict–free* set of $`\ensuremath{\Gamma}`$ if $`\nexists~ \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{S}`$ s.t. $`\ensuremath{\ensuremath{\textrm{\textbf{a}}} \rightarrow \ensuremath{\textrm{\textbf{b}}}}`$;*

- *an argument $`\ensuremath{\textrm{\textbf{a}}}\in \ensuremath{\mathcal{A}}`$ is *acceptable* with respect to a set $`\ensuremath{S}\subseteq \ensuremath{\mathcal{A}}`$ of $`\ensuremath{\Gamma}`$ if $`\forall \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{\mathcal{A}}`$ s.t. $`\ensuremath{\ensuremath{\textrm{\textbf{b}}} \rightarrow \ensuremath{\textrm{\textbf{a}}}}`$, $`\exists~ \ensuremath{\textrm{\textbf{c}}}\in \ensuremath{S}`$ s.t. $`\ensuremath{\ensuremath{\textrm{\textbf{c}}} \rightarrow \ensuremath{\textrm{\textbf{b}}}}`$;*

- *a set $`\ensuremath{S}\subseteq \ensuremath{\mathcal{A}}`$ is an *admissible set* of $`\ensuremath{\Gamma}`$ if $`\ensuremath{S}`$ is a conflict–free set of $`\ensuremath{\Gamma}`$ and every element of $`\ensuremath{S}`$ is acceptable with respect to $`\ensuremath{S}`$ of $`\ensuremath{\Gamma}`$.*

</div>

An argumentation semantics $`\sigma`$ prescribes for any $`AF`$ $`\ensuremath{\Gamma}`$ a set of *extensions*, denoted as $`\mathcal{E}_{\sigma}(\ensuremath{\Gamma})`$, namely a set of sets of arguments satisfying the conditions dictated by $`\sigma`$. Here we need to recall the definitions of complete (denoted as $`\mathcal{CO}`$), grounded (denoted as $`\mathcal{GR}`$) and preferred (denoted as $`\mathcal{PR}`$) semantics only.

<div id="def_sem_recall" class="definition">

**Definition 3**. *Given an $`\ensuremath{AF}`$ $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$:*

- *a set $`\ensuremath{S}\subseteq \ensuremath{\mathcal{A}}`$ is a *complete extension* of $`\ensuremath{\Gamma}`$, i.e. $`\ensuremath{S}\in \mathcal{E}_{\mathcal{CO}}(\ensuremath{\Gamma})`$, iff $`\ensuremath{S}`$ is admissible and $`\forall \ensuremath{\textrm{\textbf{a}}}\in \ensuremath{\mathcal{A}}`$ s.t. $`\ensuremath{\textrm{\textbf{a}}}`$ is acceptable w.r.t. $`\ensuremath{S}`$, $`\ensuremath{\textrm{\textbf{a}}}\in \ensuremath{S}`$;*

- *a set $`\ensuremath{S}\subseteq \ensuremath{\mathcal{A}}`$ is the *grounded extension* of $`\ensuremath{\Gamma}`$, i.e. $`\ensuremath{S}\in \mathcal{E}_{\mathcal{GR}}(\ensuremath{\Gamma})`$, iff $`\ensuremath{S}`$ is the minimal (w.r.t. set inclusion) complete extension of $`\ensuremath{\Gamma}`$. Its existence and uniqueness have been proved in (Dung et al. 2006);*

- *a set $`\ensuremath{S}\subseteq \ensuremath{\mathcal{A}}`$ is a *preferred extension* of $`\ensuremath{\Gamma}`$, i.e. $`\ensuremath{S}\in \mathcal{E}_{\mathcal{PR}}(\ensuremath{\Gamma})`$, iff $`\ensuremath{S}`$ is a maximal (w.r.t. set inclusion) complete extension of $`\ensuremath{\Gamma}`$.*

</div>

It can be noted that each extension $`\ensuremath{S}`$ implicitly defines a three-valued *labelling* of arguments: an argument $`\ensuremath{\textrm{\textbf{a}}}`$ is labelled $`\ensuremath{\mathrm{\mathtt{in}}}`$ iff $`\ensuremath{\textrm{\textbf{a}}}\in \ensuremath{S}`$; is labelled $`\ensuremath{\mathrm{\mathtt{out}}}`$ iff $`\exists~ \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{S}`$ s.t. $`\ensuremath{\ensuremath{\textrm{\textbf{b}}} \rightarrow \ensuremath{\textrm{\textbf{a}}}}`$; is labelled $`\ensuremath{\mathrm{\mathtt{undec}}}`$ if neither of the above conditions holds. In the light of this correspondence, argumentation semantics can be equivalently defined in terms of labellings rather than of extensions (Caminada 2006; Baroni et al. 2011). For technical reasons, we introduce the notion of labelling both for argumentation frameworks and for arbitrary sets of arguments.

<div id="def-gen-labelling" class="definition">

**Definition 4**. *Given a set of arguments $`\ensuremath{S}`$, a *labelling* of $`\ensuremath{S}`$ is a total function $`\ensuremath{\mathcal{L}ab}: \ensuremath{S}\longrightarrow \ensuremath{\{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}, \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}, \ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}\}}`$. The set of all *labellings* of $`\ensuremath{S}`$ is denoted as $`{\mathfrak{L}}_{\ensuremath{S}}`$. Given an $`AF`$ $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$, a *labelling* of $`\ensuremath{\Gamma}`$ is a labelling of $`\ensuremath{\mathcal{A}}`$. The set of all *labellings* of $`\ensuremath{\Gamma}`$ is denoted as $`{\mathfrak{L}(\ensuremath{\Gamma})}`$.*

</div>

In particular, complete labellings can be defined as follows.

<div id="def:complete-labelling" class="definition">

**Definition 5**. *Let $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ be an argumentation framework. A labelling $`\ensuremath{\mathcal{L}ab}\in {\mathfrak{L}(\ensuremath{\Gamma})}`$ is a *complete labelling* of $`\ensuremath{\Gamma}`$ iff it satisfies the following conditions for any $`\ensuremath{\textrm{\textbf{a}}}\in \ensuremath{\mathcal{A}}`$:*

- *$`\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}\Leftrightarrow \forall \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{\textrm{\textbf{a}}}^{-} \ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{b}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}`$;*

- *$`\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}\Leftrightarrow \exists \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{\textrm{\textbf{a}}}^{-}: \ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{b}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}`$;*

</div>

The grounded and preferred labelling can then be defined on the basis of complete labellings.

<div class="definition">

**Definition 6**. *Let $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ be an argumentation framework. A labelling $`\ensuremath{\mathcal{L}ab}\in {\mathfrak{L}(\ensuremath{\Gamma})}`$ is *the grounded labelling* of $`\ensuremath{\Gamma}`$ if it is the complete labelling of $`\ensuremath{\Gamma}`$ minimizing the set of arguments labelled $`\ensuremath{\mathrm{\mathtt{in}}}`$, and it is a *preferred labelling* of $`\ensuremath{\Gamma}`$ if it is a complete labelling of $`\ensuremath{\Gamma}`$ maximizing the set of arguments labelled $`\ensuremath{\mathrm{\mathtt{in}}}`$.*

</div>

In order to show the connection between extensions and labellings, let us recall the definition of the function $`\mathtt{Ext2Lab}`$, returning the labelling corresponding to a conflict–free set of arguments $`\ensuremath{S}`$.

<div id="set-lab-corresp" class="definition">

**Definition 7**. *Given an $`AF`$ $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ and a conflict–free set $`\ensuremath{S}\subseteq \ensuremath{\mathcal{A}}`$, the corresponding labelling $`\mathtt{Ext2Lab}(\ensuremath{S})`$ is defined as $`\mathtt{Ext2Lab}(\ensuremath{S}) \equiv \ensuremath{\mathcal{L}ab}`$, where*

- *$`\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}\Leftrightarrow \ensuremath{\textrm{\textbf{a}}}\in \ensuremath{S}`$*

- *$`\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}\Leftrightarrow \exists~ \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{S}`$ s.t. $`\ensuremath{\ensuremath{\textrm{\textbf{b}}} \rightarrow \ensuremath{\textrm{\textbf{a}}}}`$*

- *$`\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}\Leftrightarrow \ensuremath{\textrm{\textbf{a}}}\notin \ensuremath{S}\wedge \nexists~ \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{S}`$ s.t. $`\ensuremath{\ensuremath{\textrm{\textbf{b}}} \rightarrow \ensuremath{\textrm{\textbf{a}}}}`$*

</div>

(Caminada 2006) shows that there is a bijective correspondence between the complete, grounded, preferred extensions and the complete, grounded, preferred labellings, respectively.

<div class="proposition">

**Proposition 1**. *Given an an $`AF`$ $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$, $`\ensuremath{\mathcal{L}ab}`$ is a complete (grounded, preferred) labelling of $`\ensuremath{\Gamma}`$ if and only if there is a complete (grounded, preferred) extension $`\ensuremath{S}`$ of $`\ensuremath{\Gamma}`$ such that $`\ensuremath{\mathcal{L}ab}= \mathtt{Ext2Lab}(\ensuremath{S})`$.*

</div>

The set of complete labellings of $`\ensuremath{\Gamma}`$ is denoted as $`{\mathcal{L}}_{\mathcal{CO}}(\ensuremath{\Gamma})`$, the set of preferred labellings as $`{\mathcal{L}}_{\mathcal{PR}}(\ensuremath{\Gamma})`$, while $`{\mathcal{L}}_{\mathcal{GR}}(\ensuremath{\Gamma})`$ denotes the set including the grounded labelling.

# SCC-Recursiveness Revisited

In (Baroni and Giacomin 2004) it has been recognised that each argumentation framework can be partitioned into a set of sub-frameworks in such a way that most common argumentation semantics (originally defined at the global level) can be equivalently defined at the level of these sub-frameworks. In particular, an extension-based semantics definition schema has been introduced, called *SCC (strongly connected component)-recursiveness*, based on the graph-theoretical notion of SCCs i.e. the equivalence classes induced by the path equivalence (i.e. mutual reachability) relation between the nodes of the associated graph of an argumentation framework (given the direct correspondence between each $`AF`$ and its associated graph, in the following we will equivalently refer to both of them as $`AF`$).

<div class="definition">

**Definition 8**. *Given an $`AF`$ $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$, the binary relation of *path-equivalence* between nodes, denoted as $`\ensuremath{\mathit{PE}_{\ensuremath{\Gamma}}} \subseteq \ensuremath{\mathcal{A}}\times \ensuremath{\mathcal{A}}`$, is defined as follows:*

- *$`\forall \ensuremath{\textrm{\textbf{a}}}\in \ensuremath{\mathcal{A}}, \ensuremath{\langle \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{a}}} \rangle} \in \ensuremath{\mathit{PE}_{\ensuremath{\Gamma}}}`$;*

- *$`\forall \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{\mathcal{A}}`$, $`\ensuremath{\textrm{\textbf{a}}}\neq \ensuremath{\textrm{\textbf{b}}}`$, $`\ensuremath{\langle \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}} \rangle} \in \ensuremath{\mathit{PE}_{\ensuremath{\Gamma}}}`$ iff there is a path from $`\ensuremath{\textrm{\textbf{a}}}`$ to $`\ensuremath{\textrm{\textbf{b}}}`$ and vice versa.*

</div>

Two main features of the SCC-recursive schema are worth remarking.

First, the SCC-recursive schema exploits the partial order of SCCs induced by the attack relation and can be regarded as a constructive procedure to incrementally build extensions following such partial order. At the beginning, the extensions of the frameworks restricted to the *initial* SCCs (i.e. those not receiving attacks from others) are computed and combined together. Then each SCC which is attacked only from initial SCCs is considered, and for each extension $`E`$ already obtained, the extensions of such a SCC are locally computed and merged with $`E`$. The process is then applied to all SCCs following their partial order, until no remaining SCCs are left to process.

A second feature is that the schema, as the name suggests, is recursive. In particular, for every SCC considered in the above procedure, the local computation is performed as follows. First, all arguments attacked by the extension selected in the previous SCCs are suppressed. Then, the procedure is recursively applied to the remaining part of the SCC. The base of the recursion is reached when there is one SCC only: in this case, a base function $`\mathcal{BF}_{}`$ is called. Such a function receives as input an argumentation framework $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ and a set $`C \subseteq \ensuremath{\mathcal{A}}`$: $`\ensuremath{\Gamma}`$ is a sub-framework of the original $`AF`$ $`\ensuremath{\Gamma}' = \ensuremath{\langle \ensuremath{\mathcal{A}}', \ensuremath{\mathcal{R}}' \rangle}`$, and $`C`$ contains the arguments that are “externally accepted” (i.e. their attackers in $`\ensuremath{\mathcal{A}}' \setminus \ensuremath{\mathcal{A}}`$ are attacked by the part of the extension constructed so far).

The following definitions introduce the SCC-recursive schema in its original extension-based form (Baroni et al. 2005).

First, let us recall the definition of *restriction* of an $`AF`$ $`\ensuremath{\Gamma}`$ to a set of arguments $`I`$, in symbol $`{\ensuremath{\Gamma}}{\downarrow_{I}}`$.

<div class="definition">

**Definition 9**. *Given an argumentation framework $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ and a set $`I \subseteq \ensuremath{\mathcal{A}}`$, the restriction of $`\ensuremath{\Gamma}`$ to $`I`$ is defined as $`{\ensuremath{\Gamma}}{\downarrow_{I}} \equiv (\ensuremath{\mathcal{A}}\cap I, \ensuremath{\mathcal{R}}\cap (I \times I))`$.*

</div>

Then, Definition <a href="#def:SCCscheme" data-reference-type="ref" data-reference="def:SCCscheme">10</a> introduces the function $`\mathcal{GF}(\ensuremath{\Gamma},C)`$ which recursively computes the semantics extensions on the basis of the SCCs of $`\ensuremath{\Gamma}`$. Let us denote as $`{\mbox{SCC}}_{{\ensuremath{\Gamma}}}`$ the set including the SCCs of an argumentation framework $`\ensuremath{\Gamma}`$.

<div id="def:SCCscheme" class="definition">

**Definition 10**. *A given argumentation semantics $`\sigma`$ is SCC-recursive if for any argumentation framework $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$, $`\mathcal{E}_{\sigma}(\ensuremath{\Gamma}) = \mathcal{GF}(\ensuremath{\Gamma},\ensuremath{\mathcal{A}}) \subseteq 2^{\ensuremath{\mathcal{A}}}`$. For any $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ and for any set $`C \subseteq \ensuremath{\mathcal{A}}`$, $`E \in \mathcal{GF}(\ensuremath{\Gamma},C)`$ if and only if*

- *$`E \in \mathcal{BF}_{\sigma}(\ensuremath{\Gamma},C)`$ if  $`|{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| = 1`$*

- *$`\forall S \in {\mbox{SCC}}_{{\ensuremath{\Gamma}}} ~ (E \cap S) \in
                     \mathcal{GF}({\ensuremath{\Gamma}}{\downarrow_{S \setminus (E \setminus S)^{+}}},U_{\ensuremath{\Gamma}}(S,E) \cap C)`$ otherwise*

*where*

- *$`\mathcal{BF}_{\sigma}(\ensuremath{\Gamma},C)`$ is a function, called *base function*, that, given an argumentation framework $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ such that $`|{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| = 1`$ and a set $`C \subseteq \ensuremath{\mathcal{A}}`$, gives a subset of $`2^\ensuremath{\mathcal{A}}`$*

- *$`U_{\ensuremath{\Gamma}}(S,E) = \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}\in S \setminus (E \setminus S)^{+} \mid 
                           \forall \ensuremath{\textrm{\textbf{b}}}\in (\ensuremath{\textrm{\textbf{a}}}^{-} \setminus S),~\ensuremath{\textrm{\textbf{b}}}\in E^{+} \}}`$*

</div>

As shown below, this schema is based on the notions of admissible set, complete, grounded, preferred extension of an $`AF`$ *in a set of arguments*.

<div id="def:extinc" class="definition">

**Definition 11**. *Given an $`AF`$ $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ and a set $`C \subseteq \ensuremath{\mathcal{A}}`$, a set $`E \subseteq \ensuremath{\mathcal{A}}`$ is:*

- *an *admissible set of $`\ensuremath{\Gamma}`$ in $`C`$* if and only if $`E`$ is an admissible set of $`\ensuremath{\Gamma}`$ and $`E \subseteq C`$*

- *a *complete extension of $`\ensuremath{\Gamma}`$ in $`C`$* if and only if $`E`$ is an admissible set of $`\ensuremath{\Gamma}`$ in $`C`$, and every argument $`\alpha \in C`$ which is acceptable with respect to $`E`$ belongs to $`E`$*

- *the *grounded extension of $`\ensuremath{\Gamma}`$ in $`C`$* if and only if it is the least (with respect to set inclusion) complete extension of $`\ensuremath{\Gamma}`$ in $`C`$*

- *a *preferred extension of $`\ensuremath{\Gamma}`$ in $`C`$* if and only if it is a maximal (with respect to set inclusion) complete extension of $`\ensuremath{\Gamma}`$ in $`C`$.*

</div>

The existence and uniqueness of the grounded extension in $`C`$, as well as the existence of at least a preferred extension in $`C`$, have been proved in (Baroni et al. 2005). The set of admissible sets in $`C`$ is denoted as $`\mathcal{E}_{\mathcal{AD}}(\ensuremath{\Gamma}, C)`$, the set of complete extensions in $`C`$ as $`\mathcal{E}_{\mathcal{CO}}(\ensuremath{\Gamma}, C)`$, the set of preferred extensions in $`C`$ as $`\mathcal{E}_{\mathcal{PR}}(\ensuremath{\Gamma}, C)`$, while $`\mathcal{E}_{\mathcal{GR}}(\ensuremath{\Gamma}, C)`$ denotes the set including the grounded extension in $`C`$.

(Baroni et al. 2005) proves that $`\mathcal{GF}(\ensuremath{\Gamma},C)`$, as defined in Def. <a href="#def:SCCscheme" data-reference-type="ref" data-reference="def:SCCscheme">10</a>, returns $`\mathcal{E}_{\sigma}(\ensuremath{\Gamma}, C)`$ (with $`\sigma\in \ensuremath{\{\mathcal{CO}, \mathcal{GR}, \mathcal{PR}\}}`$), provided that $`\mathcal{BF}_{\sigma}(\ensuremath{\Gamma},C)`$ returns the complete, grounded, and preferred extensions in $`C`$, respectively. The correctness of the schema then follows from the fact that, according to Definition <a href="#def:extinc" data-reference-type="ref" data-reference="def:extinc">11</a>, $`\mathcal{E}_{\sigma}(\ensuremath{\Gamma}, \ensuremath{\mathcal{A}}) = \mathcal{E}_{\sigma}(\ensuremath{\Gamma})`$.

# A Parametric Meta-Algorithm to Enumerate Preferred Labellings

In this section, we develop a “meta-algorithm” based on the SCC-recursive schema for the computation of preferred labellings. We use the term meta-algorithm since it is parametric w.r.t. an algorithm $`\mbox{B-{PR}}`$ to compute the base function $`\mathcal{BF}_{\mathcal{PR}}`$, without committing on the way $`\mbox{B-{PR}}`$ performs its computation.

The meta-algorithm consists of Algorithms <a href="#alg:base" data-reference-type="ref" data-reference="alg:base">[alg:base]</a> and <a href="#alg:v2" data-reference-type="ref" data-reference="alg:v2">[alg:v2]</a>. It represents an implementation of the SCC-recursive schema with two main improvements. First, the schema has been adapted to the labelling-based approach: the following definition introduces the labelling-based counterpart of the complete, grounded and preferred extension in $`C`$.

<div id="def:labsinc" class="definition">

**Definition 12**. *Given an $`AF`$ $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ and a set $`C \subseteq \ensuremath{\mathcal{A}}`$, a labelling $`\ensuremath{\mathcal{L}ab}\in {\mathfrak{L}(\ensuremath{\Gamma})}`$ is a *complete (grounded, preferred) labelling of $`\ensuremath{\Gamma}`$ in $`C`$* if there is a complete (grounded, preferred) extension $`\ensuremath{S}`$ of $`\ensuremath{\Gamma}`$ in $`C`$ such that $`\ensuremath{\mathcal{L}ab}= \mathtt{Ext2Lab}(\ensuremath{S})`$. The set of complete and preferred labellings of $`\ensuremath{\Gamma}`$ in $`C`$ are denoted as $`{\mathcal{L}}_{\mathcal{CO}}(\ensuremath{\Gamma}, C)`$ and $`{\mathcal{L}}_{\mathcal{PR}}(\ensuremath{\Gamma}, C)`$, respectively, and the set including the grounded labelling of $`\ensuremath{\Gamma}`$ in $`C`$ is denoted as $`{\mathcal{L}}_{\mathcal{GR}}(\ensuremath{\Gamma}, C)`$.*

</div>

Finally, a pre-processing step computing the grounded labelling $`\ensuremath{\mathcal{L}ab}^*`$ in $`C`$ is performed. The labellings of the whole argumentation framework can then be obtained by extending $`\ensuremath{\mathcal{L}ab}^*`$, on the basis to the following result.

<div id="prop:prextrestr" class="proposition">

**Proposition 2**. *Let $`\ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ be an argumentation framework and let $`C \subseteq \ensuremath{\mathcal{A}}`$ a set of arguments. Considering the grounded labelling $`\ensuremath{\mathcal{L}ab}^*`$ of $`\ensuremath{\Gamma}`$ in $`C`$ and the set $`U`$ including the $`\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}`$-labelled arguments according to $`\ensuremath{\mathcal{L}ab}^*`$, it holds that $`{\mathcal{L}}_{\mathcal{PR}}(\ensuremath{\Gamma}, C) = 
     \ensuremath{\{\ensuremath{\mathcal{L}ab}^* \cup E \mid E \in {\mathcal{L}}_{\mathcal{PR}}({\ensuremath{\Gamma}}{\downarrow_{U}}, C \cap U)\}}`$.*

<div class="proof">

**Sketch of proof.* This extends the known result (Baroni et al. 2011) that the grounded extension is a subset of the intersections of preferred extensions. ◻*

</div>

</div>

Let us turn to the description of the meta-algorithm. The function $`\mbox{PREF}`$ (Algorithm <a href="#alg:base" data-reference-type="ref" data-reference="alg:base">[alg:base]</a>) receives as input an argumentation framework $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ and returns the set of preferred labellings of $`\ensuremath{\Gamma}`$. This is simply achieved by invoking (at line $`3`$) $`\mbox{R-PREF}(\ensuremath{\Gamma},\ensuremath{\mathcal{A}})`$, where the function $`\mbox{R-PREF}`$ ($`\mathcal{GF}`$ in Def. <a href="#def:SCCscheme" data-reference-type="ref" data-reference="def:SCCscheme">10</a>) receives as input an argumentation framework $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ and a set $`C \subseteq \ensuremath{\mathcal{A}}`$, and computes the set $`{\mathcal{L}}_{\mathcal{PR}}(\ensuremath{\Gamma}, C)`$, i.e. the set of preferred labellings of $`\ensuremath{\Gamma}`$ in $`C`$.

<div class="algorithm">

**$`\mbox{PREF}(\ensuremath{\Gamma})`$**

<div class="algorithmic">

**Input:** $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ **Output:** $`E_p \in \ensuremath{2^{{\mathfrak{L}(\ensuremath{\Gamma})}}}`$ **return $`\mbox{R-PREF}(\ensuremath{\Gamma},\ensuremath{\mathcal{A}})`$**

</div>

</div>

<div class="algorithm">

**$`\mbox{R-PREF}(\ensuremath{\Gamma},C)`$**

<div class="algorithmic">

**Input:** $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$, $`C \subseteq \ensuremath{\mathcal{A}}`$ **Output:** $`E_p \in \ensuremath{2^{{\mathfrak{L}(\ensuremath{\Gamma})}}}`$ $`(\ensuremath{\mathcal{L}ab}, U) = \mbox{GROUNDED}(\ensuremath{\Gamma}, C)`$ $`E_p~:=~\ensuremath{\{\ensuremath{\mathcal{L}ab}\}}`$ $`\ensuremath{\Gamma}= {\ensuremath{\Gamma}}{\downarrow_{U}}`$ $`(S_1, \ldots, S_n)~:= \mbox{SCCSSEQ}(\ensuremath{\Gamma})`$ $`E'_p~:=~\emptyset`$ $`(O, I)~:=~\mbox{BOUNDCOND}(\ensuremath{\Gamma}, S_i, \ensuremath{\mathcal{L}ab})`$ $`\ensuremath{\mathcal{L}ab}= \ensuremath{\mathcal{L}ab}\cup \ensuremath{\{(\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}) \mid \ensuremath{\textrm{\textbf{a}}}\in O\}} 
                                                                \cup \ensuremath{\{(\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}) \mid \ensuremath{\textrm{\textbf{a}}}\in S_i \setminus O\}}`$ $`E'_p = E'_p \cup \ensuremath{\{\ensuremath{\mathcal{L}ab}\}}`$ $`E_* = \mbox{B-{PR}}({\ensuremath{\Gamma}}{\downarrow_{S_i}}, I \cap C)`$ $`\ensuremath{\mathcal{L}ab}= \ensuremath{\mathcal{L}ab}\cup \ensuremath{\{(\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}) \mid \ensuremath{\textrm{\textbf{a}}}\in O\}}`$ $`E_* = \mbox{R-PREF}({\ensuremath{\Gamma}}{\downarrow_{S_i \setminus O}}, I \cap C)`$ $`E'_p = E'_p \cup (\ensuremath{\mathcal{L}ab}\otimes E_*)`$ $`E_p~:=~E'_p`$ **return** $`E_p`$

</div>

</div>

Algorithm <a href="#alg:v2" data-reference-type="ref" data-reference="alg:v2">[alg:v2]</a> implements the function $`\mbox{R-PREF}`$. First, a pre-processing step which computes the grounded labelling in $`C`$ is executed at line $`3`$ by means of the call $`(\ensuremath{\mathcal{L}ab}, U) = \mbox{GROUNDED}(\ensuremath{\Gamma}, C)`$.

The procedure $`\mbox{GROUNDED}`$ (Alg. <a href="#alg:grounded" data-reference-type="ref" data-reference="alg:grounded">[alg:grounded]</a>) receives as input an argumentation framework $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ and a set $`C \subseteq \ensuremath{\mathcal{A}}`$, and returns $`\ensuremath{\mathcal{L}ab}`$ and $`U`$: $`\ensuremath{\mathcal{L}ab}`$ is the restriction of the grounded labelling to the arguments that are $`\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}`$ or $`\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}`$-labelled; $`U`$ is the set including the remaining ($`\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}`$-labelled) arguments. The $`\mbox{GROUNDED}`$ procedure iteratively labels $`\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}`$ each argument $`\ensuremath{\textrm{\textbf{a}}}\in C`$ which either is initial, or receives attacks from arguments labelled $`\ensuremath{\mathrm{\mathtt{out}}}`$, and then labels $`\ensuremath{\mathrm{\mathtt{out}}}`$ each argument attacked by $`\ensuremath{\textrm{\textbf{a}}}`$.

<div class="algorithm">

**$`\mbox{GROUNDED}(\ensuremath{\Gamma},C)`$**

<div class="algorithmic">

**Input:** $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$, $`C \subseteq \ensuremath{\mathcal{A}}`$ **Output:** $`(\ensuremath{\mathcal{L}ab}, U): U \subseteq \ensuremath{\mathcal{A}}, \ensuremath{\mathcal{L}ab}\in {\mathfrak{L}}_{\ensuremath{\mathcal{A}}\setminus U}`$ $`\ensuremath{\mathcal{L}ab}~:=~\emptyset`$ $`U~:=~\ensuremath{\mathcal{A}}`$ $`initialfound~:=~\ensuremath{\bot}`$ $`initialfound~:=~\ensuremath{\top}`$ $`\ensuremath{\mathcal{L}ab}~:=~\ensuremath{\mathcal{L}ab}\cup \ensuremath{\{(\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\ensuremath{\mathrm{\mathtt{in}}}})\}}`$ $`U~:=~ U \setminus \ensuremath{\textrm{\textbf{a}}}`$ $`C~:=~C \setminus \ensuremath{\textrm{\textbf{a}}}`$ $`\ensuremath{\mathcal{L}ab}~:=~\ensuremath{\mathcal{L}ab}\cup \ensuremath{\{(\ensuremath{\textrm{\textbf{b}}}, \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}})\}}`$ $`U~:=~ U \setminus \ensuremath{\textrm{\textbf{b}}}`$ $`C~:=~C \setminus \ensuremath{\textrm{\textbf{b}}}`$ ($`initialfound`$) **return**$`(\ensuremath{\mathcal{L}ab}, U)`$

</div>

</div>

After the computation of $`\ensuremath{\mathcal{L}ab}`$ and $`U`$, Alg. <a href="#alg:v2" data-reference-type="ref" data-reference="alg:v2">[alg:v2]</a> initialises the variable $`E_p`$ to $`\ensuremath{\{\ensuremath{\mathcal{L}ab}\}}`$ at line 4. $`E_p`$ stores the set of labellings that are incrementally constructed. Then the computation proceeds by considering the argumentation framework $`{\ensuremath{\Gamma}}{\downarrow_{U}}`$ (line $`5`$).

At line $`6`$ the strongly connected components of the argumentation framework are identified. We assume that an algorithm is available, denoted as $`\mbox{SCCSSEQ}`$, which receives as input an argumentation framework $`\ensuremath{\Gamma}`$ and returns as output a sequence $`(S_1, \ldots, S_n)`$ including the strongly connected components of $`\ensuremath{\Gamma}`$ in a topological order, i.e. if $`\exists \ensuremath{\textrm{\textbf{a}}}\in S_i, \ensuremath{\textrm{\textbf{b}}}\in S_j`$ such that $`\ensuremath{\ensuremath{\textrm{\textbf{a}}} \rightarrow \ensuremath{\textrm{\textbf{b}}}}`$ then $`i \leq j`$. This can be done in linear time under the number of attacks (Cormen et al. 2009, 617).

The incremental construction of the preferred labellings is performed by the outer loop (lines $`7`$-$`25`$), which iteratively selects the $`i`$-th SCC. At the beginning of the iteration, $`E_p`$ includes the partial labellings constructed for $`S_1 \cup \ldots \cup S_{i-1}`$. Then the inner loop is entered, which extends any labelling $`\ensuremath{\mathcal{L}ab}\in E_p`$ to $`S_i`$ (lines $`9`$-$`23`$) storing the labellings thus obtained in $`E'_p`$ (initialised at line $`8`$). At line $`10`$ variable $`O`$ is set to include arguments of $`S_i`$ that are attacked by “outside” $`\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}`$-labelled arguments according to $`\ensuremath{\mathcal{L}ab}`$, and variable $`I`$ is set to include arguments of $`S_i`$ that are only attacked by “outside” $`\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}`$-labelled arguments. Formally, $`\mbox{BOUNDCOND}(\ensuremath{\Gamma}, S_i, \ensuremath{\mathcal{L}ab})`$ returns $`(O, I)`$ where $`O = \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}\in S_i \mid \exists \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{S}\cap \ensuremath{\textrm{\textbf{a}}}^{-} : \ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{b}}})=\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}\}}`$ and $`I = \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}\in S_i \mid \forall \ \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{S}\cap \ensuremath{\textrm{\textbf{a}}}^{-} , \ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{b}}})=\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}\}}`$, with $`\ensuremath{S}\equiv S_1 \cup \ldots \cup S_{i-1}`$.

If $`I = \emptyset`$ then no argument of $`S_i`$ can be labelled $`\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}`$, in particular each argument in $`O`$ is labelled $`\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}`$ and each arguments in $`S_i \setminus O`$ is labelled $`\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}`$. Accordingly, $`\ensuremath{\mathcal{L}ab}`$ is extended with such a labelling (line $`12`$) and included in $`E'_p`$ (line $`13`$). Then a new iteration of the loop is entered to process a new labelling $`\ensuremath{\mathcal{L}ab}\in E_p`$ (if any).

Otherwise, two cases are considered. If $`O = \emptyset`$ then there are no arguments to suppress from $`S_i`$, thus the base case of the recursion applies. This is a small improvement w.r.t. Def. <a href="#def:SCCscheme" data-reference-type="ref" data-reference="def:SCCscheme">10</a> which allows to avoid an unnecessary recursive step. In the base case, the preferred labellings of $`{\ensuremath{\Gamma}}{\downarrow_{S_i}}`$ in $`S_i \cap C`$ are computed by means of the algorithm $`\mbox{B-{PR}}`$, and assigned to $`E_*`$ (line $`16`$). If $`O \neq \emptyset`$ then each argument in $`O`$ is labelled $`\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}`$, and the $`\mbox{R-PREF}`$ procedure is recursively invoked on $`{\ensuremath{\Gamma}}{\downarrow_{S_i \setminus O}}`$ and $`I \cap C`$ (line $`19`$). In both cases, line $`21`$ extends the labelling $`\ensuremath{\mathcal{L}ab}`$ to cover the whole component $`S_i`$ — by combining it with all labelling of $`E_*`$ — and update $`E'_p`$. Indeed, $`\ensuremath{\mathcal{L}ab}\otimes E_*`$ denotes the set $`\ensuremath{\{\ensuremath{\mathcal{L}ab}\cup {\ensuremath{\mathcal{L}ab}}^* \mid {\ensuremath{\mathcal{L}ab}}^* \in E_*\}}`$.

After the inner loop is exited, i.e. when all labellings of $`E_p`$ have been considered, the obtained labellings $`E'_p`$ are those covering $`S_1, \ldots, S_i`$, thus $`E_p`$ is set to $`E'_p`$ at line $`24`$. After the outer loop is exited all strongly connected components have been processed, thus $`E_p`$ is returned as the set of preferred labellings in $`C`$ (line $`26`$).

The following theorem shows that Algorithm <a href="#alg:v2" data-reference-type="ref" data-reference="alg:v2">[alg:v2]</a> (and thus Algorithm <a href="#alg:base" data-reference-type="ref" data-reference="alg:base">[alg:base]</a>) is correct

<div class="theorem">

**Theorem 1**. *Given an $`AF`$ $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ and a set $`C \subseteq \ensuremath{\mathcal{A}}`$, Algorithm <a href="#alg:base" data-reference-type="ref" data-reference="alg:base">[alg:base]</a> returns $`E_p = {\mathcal{L}}_{\mathcal{PR}}(\ensuremath{\Gamma}, C)`$.*

</div>

# A SAT-Based Approach for the Base Case

R-PREF (Alg. <a href="#alg:v2" data-reference-type="ref" data-reference="alg:v2">[alg:v2]</a>) relies on an external algorithm (B-PR) for enumerating the preferred labellings of $`\ensuremath{\Gamma}`$ in a set of arguments $`C`$. In order to empirically prove the improvements obtained using Alg. <a href="#alg:v2" data-reference-type="ref" data-reference="alg:v2">[alg:v2]</a>, in this section we discuss a specific implementation of B-PR generalizing the approach of (Cerutti et al. 2014).

The proposed algorithm performs a search in the space of complete extensions in $`C`$, in order to maximise the set of $`\ensuremath{\mathrm{\mathtt{in}}}`$ arguments (cf. Definitions <a href="#def:labsinc" data-reference-type="ref" data-reference="def:labsinc">12</a> and <a href="#def:extinc" data-reference-type="ref" data-reference="def:extinc">11</a>). Each step of the search process requires to encode in a propositional formula the constraints corresponding to complete labellings of an $`AF`$ in $`C`$, with opportune modifications due to the search process. Then, a SAT solver checks whether the formula is satisfiable, i.e. there exists a truth assignment of the variables such that the formula evaluates to $`\top`$, and if this is the case returns such an assignment.

As a first step to identify the encoding, here we provide the definition of *complete labelling of $`\ensuremath{\Gamma}`$ in $`C`$* in a more algorithmic way than Definition <a href="#def:labsinc" data-reference-type="ref" data-reference="def:labsinc">12</a>.

<div id="def:complete-labellinginc" class="definition">

**Definition 13**. *Let $`\ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ be an argumentation framework and $`C \subseteq \ensuremath{\mathcal{A}}`$ be a set of arguments. A total function $`\ensuremath{\mathcal{L}ab}: \ensuremath{\mathcal{A}}\mapsto \ensuremath{\{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}, \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}, \ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}\}}`$ is a *complete labelling of $`\ensuremath{\Gamma}`$ in $`C`$* iff it satisfies the following conditions for any $`\ensuremath{\textrm{\textbf{a}}}\in C`$:*

- *$`\mathcal{L}_C^{1}`$: $`\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}\Leftrightarrow \forall \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{\textrm{\textbf{a}}}^{-} \ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{b}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}`$;*

- *$`\mathcal{L}_C^{2}`$: $`\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}\Leftrightarrow \exists \ensuremath{\textrm{\textbf{b}}}\in (\ensuremath{\textrm{\textbf{a}}}^{-} \cap C): \ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{b}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}`$;*

- *$`\mathcal{L}_C^{3}`$: $`\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}\Leftrightarrow  
                \forall \ensuremath{\textrm{\textbf{b}}}\in (\ensuremath{\textrm{\textbf{a}}}^{-} \cap C), 
                     \ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{b}}}) \neq \ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}\land \exists \ensuremath{\textrm{\textbf{c}}}\in \ensuremath{\textrm{\textbf{a}}}^{-}: \ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{c}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}`$;*

*and the following conditions for any $`\ensuremath{\textrm{\textbf{a}}}\in (\ensuremath{\mathcal{A}}\setminus C)`$:*

- *$`\mathcal{L}_{\ensuremath{\mathcal{A}}\setminus C}^{1}`$: $`\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}\Leftrightarrow \exists \ensuremath{\textrm{\textbf{b}}}\in (\ensuremath{\textrm{\textbf{a}}}^{-} \cap C): \ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{b}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}`$;*

- *$`\mathcal{L}_{\ensuremath{\mathcal{A}}\setminus C}^{2}`$: $`\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}\Leftrightarrow  
                \forall \ensuremath{\textrm{\textbf{b}}}\in (\ensuremath{\textrm{\textbf{a}}}^{-} \cap C), \ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{b}}}) \neq \ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}`$.*

</div>

The following proposition shows that Definition <a href="#def:complete-labellinginc" data-reference-type="ref" data-reference="def:complete-labellinginc">13</a> actually identifies the complete labellings in $`C`$ as introduced in Definition <a href="#def:labsinc" data-reference-type="ref" data-reference="def:labsinc">12</a>.

<div id="propn:complete-conditions" class="proposition">

**Proposition 3**. *Given an an $`AF`$ $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ and a set $`C \subseteq \ensuremath{\mathcal{A}}`$, $`\ensuremath{\mathcal{L}ab}`$ satisfies the conditions of Definition <a href="#def:complete-labellinginc" data-reference-type="ref" data-reference="def:complete-labellinginc">13</a> if and only if there is a complete extension $`\ensuremath{S}`$ of $`\ensuremath{\Gamma}`$ in $`C`$ such that $`\ensuremath{\mathcal{L}ab}= \mathtt{Ext2Lab}(\ensuremath{S})`$.*

<div class="proof">

**Sketch of proof.* The proof generalizes (Cerutti et al. 2014, Proposition 2), to take into account the parameter $`C`$. ◻*

</div>

</div>

## The Complete Labelling Formula of $`\ensuremath{\Gamma}`$ in $`C`$

Given an $`AF`$ $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ and a set $`C \subseteq \ensuremath{\mathcal{A}}`$, we are interested in identifying a boolean formula in conjunctive normal form (as required by the SAT solver), called *complete labelling formula of $`\ensuremath{\Gamma}`$ in $`C`$* and denoted as $`\ensuremath{\Pi}_{{\ensuremath{\Gamma}}, C}`$, such that the satisfying assignments of the formula are in one-to-one correspondence with the complete labellings of $`\ensuremath{\Gamma}`$ in $`C`$.

To this purpose, we have to introduce some notation. Let $`\phi`$ be a bijection $`\phi : \ensuremath{\{1, \ldots, |\ensuremath{\mathcal{A}}|\}} \mapsto \ensuremath{\mathcal{A}}`$ (the inverse map will be denoted as $`\phi^{-1}`$): $`\phi`$ is an indexing of $`\ensuremath{\mathcal{A}}`$. Argument $`\phi(i)`$ will be sometimes referred to as argument $`i`$ for brevity. For each argument $`i`$ we define three boolean variables, $`I_i`$, $`O_i`$, and $`U_i`$, with the intended meaning that $`I_i`$ is $`\top`$ when argument $`i`$ is labelled $`\ensuremath{\mathrm{\mathtt{in}}}`$, $`\bot`$ otherwise (and analogously $`O_i`$ and $`U_i`$ correspond to labels $`\ensuremath{\mathrm{\mathtt{out}}}`$ and $`\ensuremath{\mathrm{\mathtt{undec}}}`$). Formally, given $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ we define the corresponding set of variables as $`\mathcal{V}(\ensuremath{\Gamma}) \triangleq \cup_{i \in \phi^{-1}(\ensuremath{\mathcal{A}})}\ensuremath{\{I_i,O_i,U_i\}}`$.

The following definition expresses the constraints of Definition <a href="#def:complete-labelling" data-reference-type="ref" data-reference="def:complete-labelling">5</a> in terms of the variables $`\mathcal{V}(\ensuremath{\Gamma})`$.

<div id="def:cnfinc" class="definition">

**Definition 14**. *Given an $`AF`$ $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ with $`|\ensuremath{\mathcal{A}}|=k`$ and a set $`C \subseteq \ensuremath{\mathcal{A}}`$, let $`\phi : \ensuremath{\{1, \ldots, k\}} \mapsto \ensuremath{\mathcal{A}}`$ be an indexing of $`\ensuremath{\mathcal{A}}`$. The *$`ENC_{all}^{}`$ encoding* defined on the variables in $`\mathcal{V}(\ensuremath{\Gamma})`$ is given by the conjunction of the formulae listed below:*

*``` math
\begin{equation}
\label{comp:ia}
\begin{split}
\bigwedge_{i \in \phi^{-1}(C)} 
\Bigl(& (I_i \lor O_i \lor U_i) \land (\lnot I_i \lor \lnot O_i) \Bigr. \Bigl. \land  \\
&(\lnot I_i \lor \lnot U_i) \land (\lnot O_i \lor \lnot U_i) \Bigr)
\end{split}
\end{equation}
```*

*``` math
\begin{equation}
\label{comp:iiia}
\begin{split}
\bigwedge_{i \in \phi^{-1}(C) } &
\left(
I_i \lor 
\left( \bigvee_{\ensuremath{\{ j | \ensuremath{\phi(j) \rightarrow \phi(i)}\}}} (\lnot O_j)
\right)
\right)
\end{split}
\end{equation}
```*

*``` math
\begin{equation}
\label{comp:iiib}
\begin{split}
\bigwedge_{i \in \phi^{-1}(C)} &
\left( \bigwedge_{\ensuremath{\{j | \ensuremath{\phi(j) \rightarrow \phi(i)}\}}} \lnot I_i \lor O_j 
\right) 
\end{split}
\end{equation}
```*

*``` math
\begin{equation}
\label{comp:iva}
\begin{split}
\bigwedge_{i \in \phi^{-1}(C)} &
\left( \bigwedge_{\ensuremath{\{j \in \phi^{-1}(C) | \ensuremath{\phi(j) \rightarrow \phi(i)}\}}} \lnot I_j \lor O_i \right) 
\end{split}
\end{equation}
```*

*``` math
\begin{equation}
\label{comp:ivb}
\begin{split}
\bigwedge_{i \in \phi^{-1}(C)} &
\left(
\lnot O_i \lor 
\left(\bigvee_{\ensuremath{\{ j \in \phi^{-1}(C)  | \ensuremath{\phi(j) \rightarrow \phi(i)}\}}} I_j
\right)
\right)
\end{split}
\end{equation}
```*

*``` math
\begin{equation}
\label{comp:va}
\begin{split}
\bigwedge_{i \in \phi^{-1}(C)} 
  \Bigl(&
  \bigwedge_{\ensuremath{\{k | \ensuremath{\phi(k) \rightarrow \phi(i)}\}}}
   \Bigl(
      U_i \lor \lnot U_k \lor \\ &\Bigl(\bigvee_{\ensuremath{\{j \in \phi^{-1}(C) | \ensuremath{\phi(j) \rightarrow \phi(i)}\}}} I_j \Bigr) 
    \Bigr)
 \Bigr)
\end{split}
\end{equation}
```*

*``` math
\begin{equation}
\label{comp:vb}
\begin{split}
\bigwedge_{i \in \phi^{-1}(C)} 
\Bigl(&
 \Bigl(
 \bigwedge_{\ensuremath{\{j \in \phi^{-1}(C) | \ensuremath{\phi(j) \rightarrow \phi(i)}\}}} (\lnot U_i \lor \lnot I_j)
 \Bigr)
% \right.
 \land \\ &
% \left.
 \Bigl(
  \lnot U_i \lor
  \Bigl(
   \bigvee_{\ensuremath{\{k | \ensuremath{\phi(k) \rightarrow \phi(i)}\}}} U_k
  \Bigr)
 \Bigr)
\Bigr)
\end{split}
\end{equation}
```*

*``` math
\begin{equation}
\label{comp:ib}
\begin{split}
\bigwedge_{i \in \phi^{-1}(\ensuremath{\mathcal{A}}\setminus C)} 
\Bigl(& \lnot I_i \land (O_i \lor U_i) \land (\lnot O_i \lor \lnot U_i) \Bigr)
\end{split}
\end{equation}
```*

*``` math
\begin{equation}
\label{comp:via}
\begin{split}
\bigwedge_{i \in \phi^{-1}(\ensuremath{\mathcal{A}}\setminus C)}  &
\left( \bigwedge_{\ensuremath{\{j \in \phi^{-1}(C) | \ensuremath{\phi(j) \rightarrow \phi(i)}\}}} \lnot I_j \lor O_i \right) 
\end{split}
\end{equation}
```*

*``` math
\begin{equation}
\label{comp:vib}
\begin{split}
\bigwedge_{i \in \phi^{-1}(\ensuremath{\mathcal{A}}\setminus C)}  &
\left(
\lnot O_i \lor 
\left(\bigvee_{\ensuremath{\{ j \in \phi^{-1}(C)  | \ensuremath{\phi(j) \rightarrow \phi(i)}\}}} I_j
\right)
\right)
\end{split}
\end{equation}
```*

*``` math
\begin{equation}
\label{comp:viia}
\begin{split}
\bigwedge_{i \in \phi^{-1}(\ensuremath{\mathcal{A}}\setminus C)} &
\left(
U_i \lor 
\left( \bigvee_{\ensuremath{\{ j \in \phi^{-1}(C) | \ensuremath{\phi(j) \rightarrow \phi(i)}\}}} I_j
\right)
\right)
\end{split}
\end{equation}
```*

*``` math
\begin{equation}
\label{comp:viib}
\begin{split}
\bigwedge_{i \in \phi^{-1}(\ensuremath{\mathcal{A}}\setminus C)} &
\left( \bigwedge_{\ensuremath{\{j \in \phi^{-1}(C) | \ensuremath{\phi(j) \rightarrow \phi(i)}\}}} \lnot U_i \lor \lnot I_j 
\right) 
\end{split}
\end{equation}
```*

</div>

Formulas (<a href="#comp:ia" data-reference-type="ref" data-reference="comp:ia">[comp:ia]</a>) and (<a href="#comp:ib" data-reference-type="ref" data-reference="comp:ib">[comp:ib]</a>) encode the fact that $`\ensuremath{\mathcal{L}ab}`$ is a total function. The other formulas are in direct correspondence with the conditions of Definition <a href="#def:complete-labellinginc" data-reference-type="ref" data-reference="def:complete-labellinginc">13</a>:

- formulas (<a href="#comp:iiia" data-reference-type="ref" data-reference="comp:iiia">[comp:iiia]</a>) and (<a href="#comp:iiib" data-reference-type="ref" data-reference="comp:iiib">[comp:iiib]</a>) encode $`\mathcal{L}_C^{1}`$;

- formulas (<a href="#comp:iva" data-reference-type="ref" data-reference="comp:iva">[comp:iva]</a>) and (<a href="#comp:ivb" data-reference-type="ref" data-reference="comp:ivb">[comp:ivb]</a>) encode $`\mathcal{L}_C^{2}`$;

- formulas (<a href="#comp:va" data-reference-type="ref" data-reference="comp:va">[comp:va]</a>) and (<a href="#comp:vb" data-reference-type="ref" data-reference="comp:vb">[comp:vb]</a>) encode $`\mathcal{L}_C^{3}`$;

- formulas (<a href="#comp:via" data-reference-type="ref" data-reference="comp:via">[comp:via]</a>) and (<a href="#comp:vib" data-reference-type="ref" data-reference="comp:vib">[comp:vib]</a>) encode $`\mathcal{L}_{\ensuremath{\mathcal{A}}\setminus C}^{1}`$;

- formulas (<a href="#comp:viia" data-reference-type="ref" data-reference="comp:viia">[comp:viia]</a>) and (<a href="#comp:viib" data-reference-type="ref" data-reference="comp:viib">[comp:viib]</a>) encode $`\mathcal{L}_{\ensuremath{\mathcal{A}}\setminus C}^{2}`$.

The following proposition shows that $`ENC_{all}^{}`$ is a complete labelling formula of $`\ensuremath{\Gamma}`$ in $`C`$, i.e. every satisfying assignment of the $`ENC_{all}^{}`$ encoding corresponds to a complete extension in $`C`$, and vice versa. For ease of notation, if a variable is not assigned to $`\top`$ then it is $`\bot`$.

<div id="prop:correnccompl" class="proposition">

**Proposition 4**. *Let $`\ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ be an argumentation framework and $`C \subseteq \ensuremath{\mathcal{A}}`$ be a set of arguments. If $`\ensuremath{\mathcal{L}ab}`$ is a complete labelling of $`\ensuremath{\Gamma}`$ in $`C`$, then the assignment $`\Phi_{\mathcal{V}(\ensuremath{\Gamma})} \equiv \ensuremath{\{(I_i, \ensuremath{\top}) \mid \ensuremath{\mathcal{L}ab}(\phi(i)) = \ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}\}} \cup
    \ensuremath{\{(O_i, \ensuremath{\top}) \mid \ensuremath{\mathcal{L}ab}(\phi(i)) = \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}\}} \cup
    \ensuremath{\{(U_i, \ensuremath{\top}) \mid \ensuremath{\mathcal{L}ab}(\phi(i)) = \ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}\}}`$ satisfies the $`ENC_{all}^{}`$ encoding of Definition <a href="#def:cnfinc" data-reference-type="ref" data-reference="def:cnfinc">14</a>. Conversely, if $`\Phi_{\mathcal{V}(\ensuremath{\Gamma})}`$ is a satisfying assignment of the $`ENC_{all}^{}`$ encoding, then the labelling $`\ensuremath{\mathcal{L}ab}\equiv \ensuremath{\{(\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}) \mid I_{\phi^{-1}(\ensuremath{\textrm{\textbf{a}}})} \in \Phi_{\mathcal{V}(\ensuremath{\Gamma})}\}} \cup
    \ensuremath{\{(\ensuremath{\textrm{\textbf{b}}}, \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}) \mid O_{\phi^{-1}(\ensuremath{\textrm{\textbf{b}}})} \in \Phi_{\mathcal{V}(\ensuremath{\Gamma})}\}} \cup
    \ensuremath{\{(\ensuremath{\textrm{\textbf{c}}}, \ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}) \mid U_{\phi^{-1}(\ensuremath{\textrm{\textbf{c}}})} \in \Phi_{\mathcal{V}(\ensuremath{\Gamma})}\}}`$ is a complete labelling of $`\ensuremath{\Gamma}`$ in $`C`$.*

<div class="proof">

**Sketch of proof.* The result derives from Proposition <a href="#propn:complete-conditions" data-reference-type="ref" data-reference="propn:complete-conditions">3</a> by transforming logical implications in AND/OR. ◻*

</div>

</div>

Several syntactically different encodings can be devised which, while being logically equivalent, can significantly affect the performance of the overall process (Cerutti et al. 2014). The following proposition shows the $`20`$ non redundant encodings (i.e. it is not possible to drop out some clauses so as to obtain a simpler logically equivalent encoding) equivalent to $`\ensuremath{ENC_{all}^{}}`$.

<div id="prop:equivalence" class="proposition">

**Proposition 5**. *Let $`\ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ be an argumentation framework and $`C \subseteq \ensuremath{\mathcal{A}}`$ be a set of arguments. Referring to the formulae listed in Definition <a href="#def:cnfinc" data-reference-type="ref" data-reference="def:cnfinc">14</a>, let us define the following formulae (for the arguments in $`C`$):*

$`\ensuremath{C_{1}^{a}}:`$  
*$`(\ref{comp:ia}) \wedge (\ref{comp:iiia}) \wedge (\ref{comp:iiib}) \wedge (\ref{comp:iva}) \wedge (\ref{comp:ivb})`$*

$`\ensuremath{C_{1}^{b}}:`$  
*$`(\ref{comp:ia}) \wedge (\ref{comp:iva}) \wedge (\ref{comp:ivb}) \wedge (\ref{comp:va}) \wedge (\ref{comp:vb})`$*

$`\ensuremath{C_{1}^{c}}:`$  
*$`(\ref{comp:ia}) \wedge (\ref{comp:iiia}) \wedge (\ref{comp:iiib}) \wedge (\ref{comp:va}) \wedge (\ref{comp:vb})`$*

$`\ensuremath{C_{2}^{}}:`$  
*$`(\ref{comp:ia}) \wedge (\ref{comp:iiib}) \wedge (\ref{comp:ivb}) \wedge (\ref{comp:vb})`$*

$`\ensuremath{C_{3}^{}}:`$  
*$`(\ref{comp:ia}) \wedge (\ref{comp:iiia}) \wedge (\ref{comp:iva}) \wedge (\ref{comp:va})`$*

*as well as the following ones (for the arguments in $`\ensuremath{\mathcal{A}}\setminus C`$):*

$`\ensuremath{NC_{1}^{a}}:`$  
*$`(\ref{comp:ib}) \wedge (\ref{comp:via}) \wedge (\ref{comp:vib})`$*

$`\ensuremath{NC_{1}^{b}}:`$  
*$`(\ref{comp:ib}) \wedge (\ref{comp:viia}) \wedge (\ref{comp:viib})`$*

$`\ensuremath{NC_{2}^{}}:`$  
*$`(\ref{comp:ib}) \wedge (\ref{comp:vib}) \wedge (\ref{comp:viib})`$*

$`\ensuremath{NC_{3}^{}}:`$  
*$`(\ref{comp:ib}) \wedge (\ref{comp:via}) \wedge (\ref{comp:viia})`$*

*Any encoding of the form $`\ensuremath{C_{}^{}} \wedge \ensuremath{NC_{}^{}}`$, where $`\ensuremath{C_{}^{}} \in \ensuremath{\{\ensuremath{C_{1}^{a}}, \ensuremath{C_{1}^{b}}, \ensuremath{C_{1}^{c}}, \ensuremath{C_{2}^{}}, \ensuremath{C_{3}^{}}\}}`$ and $`\ensuremath{NC_{}^{}} \in \ensuremath{\{\ensuremath{NC_{1}^{a}}, \ensuremath{NC_{1}^{b}}, \ensuremath{NC_{2}^{}}, \ensuremath{NC_{3}^{}}\}}`$, is equivalent to $`\ensuremath{ENC_{all}^{}}`$, i.e. it has the same satisfying assignments of the variables in $`\mathcal{V}(\ensuremath{\Gamma})`$.*

<div class="proof">

**Sketch of proof.* The proof exploits the fact that $`\ensuremath{\mathcal{L}ab}`$ is a total function and shows that the conditions in $`\ensuremath{C_{}^{}} \wedge \ensuremath{NC_{}^{}}`$ entail those included in $`\ensuremath{ENC_{all}^{}}`$. ◻*

</div>

</div>

<div class="corollary">

**Corollary 1**. *Let $`\ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ be an argumentation framework and $`C \subseteq \ensuremath{\mathcal{A}}`$ be a set of arguments. Any encoding of the form $`\ensuremath{C_{}^{}} \wedge \ensuremath{NC_{}^{}}`$ (see Proposition <a href="#prop:equivalence" data-reference-type="ref" data-reference="prop:equivalence">5</a>) is a complete labelling formula of $`\ensuremath{\Gamma}`$ in $`C`$.*

</div>

<div class="algorithm">

**$`\mbox{SAT\_basepref}(\ensuremath{\Gamma},C)`$**

<div class="algorithmic">

**Input:** $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$, $`C \subseteq \ensuremath{\mathcal{A}}`$ **Output:** $`E_p \in \ensuremath{2^{{\mathfrak{L}(\ensuremath{\Gamma})}}}`$ $`E_p~:=~\emptyset`$ $`cnf~:=~\ensuremath{\Pi}_{{\ensuremath{\Gamma}}, C} \land {INC}_{C}`$ $`prefcand~:=~\emptyset`$ $`cnfdf~:=~cnf`$ $`lastcompfound~:=~SS(cnfdf)`$ $`prefcand~:=~lastcompfound`$ $`cnfdf~:=~cnfdf \land I_{\phi^{-1}(\ensuremath{\textrm{\textbf{a}}})}`$ $`cnfdf~:=~cnfdf \land O_{\phi^{-1}(\ensuremath{\textrm{\textbf{a}}})}`$ $`remaining~:=~\ensuremath{\bot}`$ $`remaining~:=~remaining \lor I_{\phi^{-1}(\ensuremath{\textrm{\textbf{a}}})}`$ $`cnfdf~:=~cnfdf \land remaining`$ ($`lastcompfound~!=~\varepsilon`$) $`E_p~:=~E_p \cup \ensuremath{\{\mbox{LAB}(prefcand)\}}`$ $`oppsolution~:=~\ensuremath{\bot}`$ $`oppsolution ~:=~oppsolution \lor I_{\phi^{-1}(\ensuremath{\textrm{\textbf{a}}})}`$ $`cnf~:=~cnf \land oppsolution`$ ($`prefcand~!=~\emptyset`$) $`E_p = \ensuremath{\{(\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}) \mid \ensuremath{\textrm{\textbf{a}}}\in \ensuremath{\mathcal{A}}\}}`$ **return** $`E_p`$

</div>

</div>

## The SAT_basepref Algorithm

We are now able to describe the proposed procedure to implement $`\mbox{B-{PR}}`$. The procedure, called $`\mbox{SAT\_basepref}`$, resorts to five external functions: $`SS`$, $`\mbox{I-ARGS}`$, $`\mbox{O-ARGS}`$, $`\mbox{U-ARGS}`$ and $`\mbox{LAB}`$. $`SS`$ is a SAT solver able to prove unsatisfiability too: it accepts as input a CNF formula and returns a variable assignment satisfying the formula if it exists, $`\varepsilon`$ otherwise. All the other functions accept as input a variable assignment concerning $`\mathcal{V}(\ensuremath{\Gamma})`$: $`\mbox{I-ARGS}`$ returns the corresponding set of arguments labelled as $`\ensuremath{\mathrm{\mathtt{in}}}`$, $`\mbox{O-ARGS}`$ returns the corresponding set of arguments labelled as $`\ensuremath{\mathrm{\mathtt{out}}}`$, $`\mbox{U-ARGS}`$ returns the corresponding set of arguments labelled as $`\ensuremath{\mathrm{\mathtt{undec}}}`$, while $`\mbox{LAB}`$ returns the labelling corresponding to the input variable assignment. Moreover, $`{INC}_{C}`$ denotes the clause $`\bigvee_{i \in \phi^{-1}(C)} I_i`$.

The SAT_basepref procedure (Alg. <a href="#algorithm:optiterative-preferred-SAT" data-reference-type="ref" data-reference="algorithm:optiterative-preferred-SAT">[algorithm:optiterative-preferred-SAT]</a>) initialises, at line $`3`$, the variable $`E_p`$ which stores the generated labellings. Then $`cnf`$ is initialized to $`\ensuremath{\Pi}_{{\ensuremath{\Gamma}}, C} \land {INC}_{C}`$: $`\ensuremath{\Pi}_{{\ensuremath{\Gamma}}, C}`$ is a complete labelling formula of $`\ensuremath{\Gamma}`$ in $`C`$, e.g. one of the equivalent encodings shown in Proposition <a href="#prop:equivalence" data-reference-type="ref" data-reference="prop:equivalence">5</a>, while $`{INC}_{C}`$ restricts the search process to a non empty labelling (this is non restrictive due to the check of line $`34`$). The search process is carried out by two nested **repeat-until** loops. Roughly, the inner loop (lines 8–24) resembles a depth-first search which, starting from a non-empty complete labelling in $`C`$, produces a sequence of complete labellings in $`C`$ strictly ordered by set inclusion. When the sequence can no more be extended, its last element corresponds to a complete labelling in $`C`$ maximizing the set of $`\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}`$-labelled arguments, namely to a preferred labelling. The outer loop (lines 5–33) drives the search: it ensures, through proper settings of the variables, that the inner loop is entered with different initial conditions, so that all preferred labellings in $`C`$ are found.

The following theorem shows that Algorithm <a href="#algorithm:optiterative-preferred-SAT" data-reference-type="ref" data-reference="algorithm:optiterative-preferred-SAT">[algorithm:optiterative-preferred-SAT]</a> is correct.

<div class="theorem">

**Theorem 2**. *Given an $`AF`$ $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ and a set $`C \subseteq \ensuremath{\mathcal{A}}`$, Algorithm <a href="#algorithm:optiterative-preferred-SAT" data-reference-type="ref" data-reference="algorithm:optiterative-preferred-SAT">[algorithm:optiterative-preferred-SAT]</a> returns $`{\mathcal{L}}_{\mathcal{PR}}(\ensuremath{\Gamma}, C)`$.*

</div>

# The Empirical Analysis

In this section, we present the results of a large experimental study examining the reduction of computational effort in enumerating preferred extensions due to the application of the proposed meta-algorithm (Alg. <a href="#alg:base" data-reference-type="ref" data-reference="alg:base">[alg:base]</a>) instantiated with Alg. <a href="#algorithm:optiterative-preferred-SAT" data-reference-type="ref" data-reference="algorithm:optiterative-preferred-SAT">[algorithm:optiterative-preferred-SAT]</a> as $`\mbox{B-{PR}}`$.

## Experimental Setup

The experiments were performed on AMD Opteron 2.4 Ghz, 8 Gb of RAM and Linux operating system. As in the International Planning Competition (IPC) (Jiménez et al. 2012), a limit of 15 minutes was imposed to compute the preferred labellings for each AF. No limit was imposed on the RAM usage, but a run fails at saturation of the available memory. Moreover, we adopted the IPC speed score, also borrowed from the planning community, which is defined as follows. For each $`AF`$, each system gets a score of $`1/(1 + \log_{10}(T/T^*))`$, where $`T`$ is its execution time and $`T^*`$ the best execution time among the compared systems, or a score of 0 if it fails in that case. Runtimes below 0.01 sec get by default the maximal score of 1.

In order to evaluate PREF, we compared it with the implementation of the approach discussed in (Cerutti et al. 2014), which has been proved to be competitive w.r.t other state-of-the-art systems. In the following we refer to $`\mathrm{\mbox{SCC-P}}`$ as the prototype implementing the algorithm PREF with $`C_{2}^{}`$ and $`NC_{2}^{}`$, and $`\mathrm{\mbox{SAT-P}}`$ as the current version (rev. 128) of the software presented in (Cerutti et al. 2014) with $`C_{2}^{}`$. We chose to compare $`\mathrm{\mbox{SCC-P}}`$ not with the implementation of Alg. <a href="#algorithm:optiterative-preferred-SAT" data-reference-type="ref" data-reference="algorithm:optiterative-preferred-SAT">[algorithm:optiterative-preferred-SAT]</a> called as $`\mbox{PREF}(\ensuremath{\Gamma}, \ensuremath{\mathcal{A}})`$, but with $`\mathrm{\mbox{SAT-P}}`$ in order to give additional strength to this empirical evaluation. Both $`\mathrm{\mbox{SCC-P}}`$ and $`\mathrm{\mbox{SAT-P}}`$ are implemented in C++ and both adopt Glucose (Audemard and Simon 2009, 2012) as integrated SAT solver.

We designed three experiments aimed at addressing the following hypotheses:

- $`I1`$: on $`\ensuremath{\Gamma}`$ s.t. $`|{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| = 1`$, $`\mathrm{\mbox{SCC-P}}`$ performs worse than $`\ensuremath{\mathrm{\mbox{SAT-P}}}`$;

- $`I2`$: there exists a value $`\chi`$ such that on $`\ensuremath{\Gamma}`$ where $`|{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| > \chi`$, $`\mathrm{\mbox{SCC-P}}`$ performs better that $`\ensuremath{\mathrm{\mbox{SAT-P}}}`$;

- $`I3`$: on $`\ensuremath{\Gamma}`$ s.t. $`|{\mbox{SCC}}_{{\ensuremath{\Gamma}}}|>\chi`$, the greater $`|\mathcal{E}_{\mathcal{PR}}(\ensuremath{\Gamma})|`$, the more $`\ensuremath{\mathrm{\mbox{SAT-P}}}`$ performs worse than $`\mathrm{\mbox{SCC-P}}`$.

To check the first hypothesis, we conducted an experiment on 790 randomly generated $`AF`$s ($`\ensuremath{\Gamma}`$), s.t. $`|{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| = 1`$, varying $`\ensuremath{\mathcal{A}}`$ between 25 and 250 with a step of 25.

Coming to the second hypothesis, we randomly generated 720 $`AF`$s varying $`|{\mbox{SCC}}_{{\ensuremath{\Gamma}}}|`$ between 5 and 45 with a step of 5. The size of the SCCs is determined by normal distributions with means between 20 and 40 with a step of 5, and with a fixed standard deviation of 5. We similarly varied the probability of having attacks between arguments among SCCs.

Finally, we addressed the third hypothesis conducting an experiment on 2800 $`AF`$s randomly generated as before, such that $`50 \leq |{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| \leq 80`$ with a step of 5.

In the following we rely on the Wilcoxon Signed-Rank Test (WSRT) in order to identify significant subset of data.

<figure id="fig:scc1" data-latex-placement="htb">
<embed src="figures/scc1-numargs.png" style="width:45.0%" />
<figcaption>Significant (<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>p</mi><mo>&lt;</mo><mn>0.05</mn></mrow><annotation encoding="application/x-tex">p &lt; 0.05</annotation></semantics></math>) IPC values (normalised) for <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="normal">SCC-P</mtext><annotation encoding="application/x-tex">\mathrm{\mbox{SCC-P}}</annotation></semantics></math> and <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="normal">SAT-P</mtext><annotation encoding="application/x-tex">\ensuremath{\mathrm{\mbox{SAT-P}}}</annotation></semantics></math> when <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false" form="prefix">|</mo><msub><mtext mathvariant="normal">SCC</mtext><mi mathvariant="normal">Γ</mi></msub><mo stretchy="false" form="prefix">|</mo><mo>=</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">|{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| = 1</annotation></semantics></math> varying <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false" form="prefix">|</mo><mi mathvariant="script">𝒜</mi><mo stretchy="false" form="prefix">|</mo></mrow><annotation encoding="application/x-tex">|\ensuremath{\mathcal{A}}|</annotation></semantics></math>.</figcaption>
</figure>

## Experiments on $`\ensuremath{\Gamma}`$ s.t. $`|{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| = 1`$

Figure <a href="#fig:scc1" data-reference-type="ref" data-reference="fig:scc1">1</a> depicts the significant ($`p < 0.05`$) IPC values (normalised to 100) for $`\mathrm{\mbox{SCC-P}}`$ and $`\ensuremath{\mathrm{\mbox{SAT-P}}}`$ when $`|{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| = 1`$ varying $`|\ensuremath{\mathcal{A}}|`$ and $`|\mathcal{E}_{\mathcal{PR}}(\ensuremath{\Gamma})|`$. From this, we can observe that there is a significant statistical evidence supporting hypothesis $`I1`$. It is worth to mention that when $`|{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| = 1`$, PREF (i) identifies the presence of a single SCC, (ii) calls the $`\mbox{B-{PR}}`$ on the single computed SCC. Since $`\mbox{B-{PR}}`$ is a variation (cf. Alg. <a href="#algorithm:optiterative-preferred-SAT" data-reference-type="ref" data-reference="algorithm:optiterative-preferred-SAT">[algorithm:optiterative-preferred-SAT]</a>) of the algorithm $`\ensuremath{\mathrm{\mbox{SAT-P}}}`$, the great difference of performance shown in Fig. <a href="#fig:scc1" data-reference-type="ref" data-reference="fig:scc1">1</a> suggests that refining the prototypical implementation we used in these experiments would lead to better results.

## Experiments on $`\ensuremath{\Gamma}`$ s.t. $`5 \leq |{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| \leq 45`$

Figure <a href="#fig:scc45" data-reference-type="ref" data-reference="fig:scc45">2</a> summarises the results obtained in the experiment aimed at proving hypothesis $`I2`$, about the existence of a number $`\chi`$ such that on $`\ensuremath{\Gamma}`$ with $`|{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| > \chi`$, $`\mathrm{\mbox{SCC-P}}`$ performs better than $`\mathrm{\mbox{SAT-P}}`$.

<figure id="fig:scc45" data-latex-placement="ht">
<embed src="figures/sccs45.png" style="width:45.0%" />
<figcaption>Significant (<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>p</mi><mo>&lt;</mo><mn>0.05</mn></mrow><annotation encoding="application/x-tex">p &lt; 0.05</annotation></semantics></math>) IPC values (normalised) for <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="normal">SCC-P</mtext><annotation encoding="application/x-tex">\mathrm{\mbox{SCC-P}}</annotation></semantics></math> and <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="normal">SAT-P</mtext><annotation encoding="application/x-tex">\ensuremath{\mathrm{\mbox{SAT-P}}}</annotation></semantics></math> when <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>5</mn><mo>≤</mo><mo stretchy="false" form="prefix">|</mo><msub><mtext mathvariant="normal">SCC</mtext><mi mathvariant="normal">Γ</mi></msub><mo stretchy="false" form="prefix">|</mo><mo>≤</mo><mn>45</mn></mrow><annotation encoding="application/x-tex">5 \leq |{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| \leq 45</annotation></semantics></math> varying <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false" form="prefix">|</mo><msub><mtext mathvariant="normal">SCC</mtext><mi mathvariant="normal">Γ</mi></msub><mo stretchy="false" form="prefix">|</mo></mrow><annotation encoding="application/x-tex">|{\mbox{SCC}}_{{\ensuremath{\Gamma}}}|</annotation></semantics></math>.</figcaption>
</figure>

In particular, it turns out that:

- for $`|{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| = 30`$, $`Md(\ensuremath{\mathrm{\mbox{SCC-P}}}) = 6.43`$, $`Md(\ensuremath{\mathrm{\mbox{SAT-P}}}) = 5.63`$, $`z=-2.87`$, $`p < 0.01`$;

- for $`|{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| = 35`$, $`Md(\ensuremath{\mathrm{\mbox{SCC-P}}}) = 8.81`$, $`Md(\ensuremath{\mathrm{\mbox{SAT-P}}}) = 8.53`$, $`z=-0.35`$, $`p = 0.73`$;

- for $`|{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| = 40`$, $`Md(\ensuremath{\mathrm{\mbox{SCC-P}}}) = 10.49`$, $`Md(\ensuremath{\mathrm{\mbox{SAT-P}}}) = 12.53`$, $`z=-3.56`$, $`p < 0.01`$;

where $`Md(\cdot)`$ indicates the median of execution times.

In other terms, when $`|{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| = 35`$, the performances of $`\mathrm{\mbox{SCC-P}}`$ and $`\mathrm{\mbox{SAT-P}}`$ are statistically indistinguishable ($`p = 0.73 > 0.05`$). However, for $`|{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| > 35`$, Fig. <a href="#fig:scc45" data-reference-type="ref" data-reference="fig:scc45">2</a> shows that $`\ensuremath{\mathrm{\mbox{SCC-P}}}`$ performs significantly ($`p < 0.05`$) better than $`\ensuremath{\mathrm{\mbox{SAT-P}}}`$.

## Experiments on $`\ensuremath{\Gamma}`$ s.t. $`50 \leq |{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| \leq 80`$

Figure <a href="#fig:sccs80-exts" data-reference-type="ref" data-reference="fig:sccs80-exts">3</a> depicts the medians of significant execution times of $`\mathrm{\mbox{SCC-P}}`$ and $`\ensuremath{\mathrm{\mbox{SAT-P}}}`$ varying the number of computed labellings. It illustrates a dependency of the execution times on the number of computed preferred labellings. Given the linear regression of these data, it turns out that the execution times of $`\ensuremath{\mathrm{\mbox{SAT-P}}}`$ grows $`\approx 2 \cdot |\mathcal{E}_{\mathcal{PR}}(\ensuremath{\Gamma})|`$, while $`\ensuremath{\mathrm{\mbox{SCC-P}}}`$ grows $`\approx \frac{1}{2} \cdot |\mathcal{E}_{\mathcal{PR}}(\ensuremath{\Gamma})|`$, thus supporting hypothesis $`I3`$.

Moreover, the third experiment provides additional statistically significant ($`p < 0.05`$) evidence in support of hypothesis $`I2`$, as Figure <a href="#fig:sccs80-exts" data-reference-type="ref" data-reference="fig:sccs80-exts">3</a> summarises. Roughly speaking, computing the increment of performance as the average of the difference of execution times normalised on the maximum time between $`\mathrm{\mbox{SCC-P}}`$ and $`\mathrm{\mbox{SAT-P}}`$, we can conclude that there is a significant increment of performances up to 56%.

<figure id="fig:sccs80-exts" data-latex-placement="t">
<embed src="figures/sccs80-exts.png" style="width:45.0%" />
<figcaption>Significant median values for <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="normal">SCC-P</mtext><annotation encoding="application/x-tex">\mathrm{\mbox{SCC-P}}</annotation></semantics></math> and <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="normal">SAT-P</mtext><annotation encoding="application/x-tex">\ensuremath{\mathrm{\mbox{SAT-P}}}</annotation></semantics></math> when <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>50</mn><mo>≤</mo><mo stretchy="false" form="prefix">|</mo><msub><mtext mathvariant="normal">SCC</mtext><mi mathvariant="normal">Γ</mi></msub><mo stretchy="false" form="prefix">|</mo><mo>≤</mo><mn>80</mn></mrow><annotation encoding="application/x-tex">50 \leq |{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| \leq 80</annotation></semantics></math> varying <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false" form="prefix">|</mo><msub><mi mathvariant="script">ℰ</mi><mrow><mi mathvariant="script">𝒫</mi><mi mathvariant="script">ℛ</mi></mrow></msub><mo stretchy="false" form="prefix">(</mo><mi mathvariant="normal">Γ</mi><mo stretchy="false" form="postfix">)</mo><mo stretchy="false" form="prefix">|</mo></mrow><annotation encoding="application/x-tex">|\mathcal{E}_{\mathcal{PR}}(\ensuremath{\Gamma})|</annotation></semantics></math>, and their regression to the function <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>f</mi><mo stretchy="false" form="prefix">(</mo><mi>x</mi><mo stretchy="false" form="postfix">)</mo><mo>=</mo><mi>a</mi><mspace width="0.222em"></mspace><mi>x</mi><mo>+</mo><mi>b</mi></mrow><annotation encoding="application/x-tex">f(x) = a~x + b</annotation></semantics></math>: <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="normal">SCC-P</mtext><annotation encoding="application/x-tex">\mathrm{\mbox{SCC-P}}</annotation></semantics></math>, <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>a</mi><mo>=</mo><mn>0.43</mn></mrow><annotation encoding="application/x-tex">a=0.43</annotation></semantics></math>, <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>b</mi><mo>=</mo><mn>31.33</mn></mrow><annotation encoding="application/x-tex">b=31.33</annotation></semantics></math>; <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtext mathvariant="normal">SAT-P</mtext><annotation encoding="application/x-tex">\ensuremath{\mathrm{\mbox{SAT-P}}}</annotation></semantics></math>, <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>a</mi><mo>=</mo><mn>2.40</mn></mrow><annotation encoding="application/x-tex">a=2.40</annotation></semantics></math>, <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>b</mi><mo>=</mo><mn>87.53</mn></mrow><annotation encoding="application/x-tex">b=87.53</annotation></semantics></math>.</figcaption>
</figure>

# Conclusions

In this paper we devised and evaluated a general parametric algorithm in order to decompose the preferred extensions enumeration problem into restricted subframeworks. To this purpose, several research challenges have been tackled.

First, an efficient algorithmic implementation of the SCC-recursive schema, originally introduced in a declarative form, has been developed, also leading to a labelling-based formulation. Let us notice that, recently, an approach has been proposed in (Liao et al. 2013) which partially exploits the SCC-recursive schema. In particular, while it borrows from (Baroni et al. 2005) the idea of decomposing the argumentation framework into its SCCs, it does not exploit the recursion step to achieve a deeper decomposition of the $`AF`$. Other “splitting” techniques have been proposed in literature. In particular, in the context of argumentation dynamics (Baumann et al. 2012) introduces a decomposition of an argumentation framework into two parts, while (Dvořák, Pichler, et al. 2012) exploits a tree-based decomposition. A general study of decomposability properties w.r.t. arbitrary partitions of an argumentation framework is also presented in (Baroni et al. 2012). Comparing different approaches for dividing an $`AF`$ in subframeworks represents an interesting future work.

A second contribution of the present paper is the generalization of the approach in (Cerutti et al. 2014) to the computation of labellings in a restricted sub-framework, which is mandatory for applying the SCC-recursive schema. As acknowledged in (Cerutti et al. 2014), the relationship between argumentation semantics and the satisﬁability problem has been already considered in the literature, e.g. in (Besnard and Doutre 2004; Dvořák, Järvisalo, et al. 2012; Arieli and Caminada 2013), where different encodings for labellings of an $`AF`$ according to several semantics have been introduced. Generalizing these proposals in order to integrate them into the SCC-recursive schema is another challenge for future work.

Finally, an empirical investigation has been carried out to show a statistical evidence in favour of the reduction of computational effort by the exploitation of the SCC-recursive schema. In particular, as shown in the previous section, despite the fact that the current prototypical implementation needs further refinements (cf. the results of experiments on $`\ensuremath{\Gamma}`$ s.t. $`|{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| = 1`$), for $`\ensuremath{\Gamma}`$ with $`|{\mbox{SCC}}_{{\ensuremath{\Gamma}}}| > \chi = 35`$ there is a statistical evidence showing how implementing the SCC-recursive schema reduces the computational effort of enumerating the preferred labellings. Moreover, as depicted in Fig. <a href="#fig:sccs80-exts" data-reference-type="ref" data-reference="fig:sccs80-exts">3</a>, the execution time of the SCC-recursive implementation is less sensible to the number of labellings, i.e. its execution time grows less than the non SCC-recursive implementation when the number of computed preferred labellings increases. This suggests to explore an hybrid approach where, at each recursion step, a choice is made on whether computing the preferred labellings with a direct call to $`\mbox{B-{PR}}`$ or applying the SCC-recursive schema. Such choice can be based on an heuristic to estimate the number of SCCs and labellings, and can be easily implemented with an additional step after line $`5`$ of Alg. <a href="#alg:v2" data-reference-type="ref" data-reference="alg:v2">[alg:v2]</a>.

Several other future works are envisaged. First, we want to strengthen the statistical evidence in favour of the SCC-recursive schema by exploiting and comparing different encodings of complete labellings derived from $`ENC_{all}^{}`$, including the redundant ones. Moreover, Alg. <a href="#alg:v2" data-reference-type="ref" data-reference="alg:v2">[alg:v2]</a> can be instantiated with a different $`\mbox{B-{PR}}`$ algorithm, e.g. generalizing the algorithms presented in (Egly et al. 2010; Nofal et al. 2014; Dvořák et al. 2014) for computing labellings in sub-frameworks.

Finally, we intend to apply the devised meta-algorithm to stable and CF2 semantics, which directly fit the SCC-recursive schema (Baroni et al. 2005), as well as to semi-stable and ideal semantics by exploiting the relationship with preferred semantics.

# Acknowledgements

The authors would like to acknowledge the use of the University of Huddersfield Queensgate Grid in carrying out this work. The authors also thank the anonymous reviewers for their helpful comments.

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-Arieli2013" class="csl-entry">

Arieli, Ofer, and Martin W. A. Caminada. 2013. “<span class="nocase">A QBF-based formalization of abstract argumentation semantics</span>.” *Journal of Applied Logic* 11 (2): 229–52. <https://doi.org/10.1016/j.jal.2013.03.009>.

</div>

<div id="ref-Audemard2009" class="csl-entry">

Audemard, G, and L Simon. 2009. “<span class="nocase">Predicting Learnt Clauses Quality in Modern SAT Solvers</span>.” *Proceedings of the 21st International Joint Conference on Artifical Intelligence (IJCAI 2009)*, 399–404.

</div>

<div id="ref-Audemard2012" class="csl-entry">

Audemard, G, and L Simon. 2012. *GLUCOSE 2.1*. <a href="http://www.labri.fr/perso/lsimon/glucose/" class="uri">Http://www.labri.fr/perso/lsimon/glucose/</a>.

</div>

<div id="ref-KER2011" class="csl-entry">

Baroni, P, M Caminada, and M Giacomin. 2011. “<span class="nocase">An introduction to argumentation semantics</span>.” *Knowledge Engineering Review* 26 (4): 365–410.

</div>

<div id="ref-Baroni2012" class="csl-entry">

Baroni, Pietro, Guido Boella, Federico Cerutti, Massimiliano Giacomin, Leendert van der Torre, and Serena Villata. 2012. “On Input/Output Argumentation Frameworks.” *Proceedings of the 4th International Conference on Computational Models of Arguments (COMMA 2012)*, 358–65. <http://ebooks.iospress.nl/publication/7449>.

</div>

<div id="ref-Baroni2013" class="csl-entry">

Baroni, Pietro, Federico Cerutti, Paul E. Dunne, and Massimiliano Giacomin. 2013. “<span class="nocase">Automata for Infinite Argumentation Structures</span>.” *Artificial Intelligence* 203 (0): 104–50. <https://doi.org/10.1016/j.artint.2013.05.002>.

</div>

<div id="ref-Baroni2004" class="csl-entry">

Baroni, Pietro, and Massimiliano Giacomin. 2004. “<span class="nocase">A General Recursive Schema for Argumentation Semantics.</span>” *Proceedings of the 14th European Conference on Artificial Intelligence (ECAI 2004)*, 783–87. <http://dblp.uni-trier.de/db/conf/ecai/ecai2004.html#BaroniG04>.

</div>

<div id="ref-AIJ05" class="csl-entry">

Baroni, Pietro, Massimiliano Giacomin, and Giovanni Guida. 2005. “<span class="nocase">SCC-recursiveness: a general schema for argumentation semantics</span>.” *Artificial Intelligence* 168 (1-2): 165–210.

</div>

<div id="ref-Baumann2012" class="csl-entry">

Baumann, Ringo, Gerhard Brewka, Wolfgang Dvořák, and Stefan Woltran. 2012. “Parameterized Splitting: A Simple Modification-Based Approach.” In *Correct Reasoning*, edited by Esra Erdem, Joohyung Lee, Yuliya Lierler, and David Pearce, vol. 7265. Lecture Notes in Computer Science. Springer Berlin Heidelberg. <https://doi.org/10.1007/978-3-642-30743-0_5>.

</div>

<div id="ref-Besnard2004" class="csl-entry">

Besnard, Philippe, and Sylvie Doutre. 2004. “<span class="nocase">Checking the acceptability of a set of arguments</span>.” *Proceedings of the 10th International Workshop on Non-Monotonic Reasoning (NMR 2004)*, 59–64.

</div>

<div id="ref-Caminada2006" class="csl-entry">

Caminada, Martin. 2006. “<span class="nocase">On the Issue of Reinstatement in Argumentation</span>.” *Proceedings of the 10th European Conference on Logics in Artificial Intelligence (JELIA 2006)*, 111–23.

</div>

<div id="ref-Cerutti2013a" class="csl-entry">

Cerutti, Federico, Paul E. Dunne, Massimiliano Giacomin, and Mauro Vallati. 2013. “<span class="nocase">A SAT-based Approach for Computing Extensions in Abstract Argumentation</span>.” *Second International Workshop on Theory and Applications of Formal Argumentation (TAFA-13)*. <http://homepages.abdn.ac.uk/n.oren/pages/TAFA-13/Programme_files/paper14.pdf>.

</div>

<div id="ref-Cerutti2014" class="csl-entry">

Cerutti, Federico, Paul E. Dunne, Massimiliano Giacomin, and Mauro Vallati. 2014. “<span class="nocase">Computing Preferred Extensions in Abstract Argumentation: A SAT-Based Approach</span>.” In *TAFA 2013*, edited by Elizabeth Black, Sanjay Modgil, and Nir Oren, vol. 8306. Lecture Notes in Computer Science. Springer-Verlag Berlin Heidelberg.

</div>

<div id="ref-Cormen2009" class="csl-entry">

Cormen, Thomas H., Charles E. Leiserson, Ronald L. Rivest, and Clifford Stein. 2009. *<span class="nocase">Introduction to Algorithms</span>*. MIT Press.

</div>

<div id="ref-dung1995" class="csl-entry">

Dung, P M. 1995. “<span class="nocase">On the Acceptability of Arguments and Its Fundamental Role in Nonmonotonic Reasoning, Logic Programming, and n-Person Games</span>.” *Artificial Intelligence* 77 (2): 321–57.

</div>

<div id="ref-dungetal2006" class="csl-entry">

Dung, P M, P Mancarella, and F Toni. 2006. “<span class="nocase">A dialectic procedure for sceptical, assumption-based argumentation</span>.” *Prooceedings of the 1st International Conference on Computational Models of Arguments (COMMA 2006)*, 145–56.

</div>

<div id="ref-dw:2009" class="csl-entry">

Dunne, Paul E., and Michael Wooldridge. 2009. “<span class="nocase">Complexity of abstract argumentation</span>.” Chap. 5 in *Argumentation in AI*, edited by I Rahwan and G Simari. Springer-Verlag.

</div>

<div id="ref-Dvorak2011" class="csl-entry">

Dvořák, Wolfgang, Sarah Alice Gaggl, Johannes Wallner, and Stefan Woltran. 2011. “<span class="nocase">Making Use of Advances in Answer-Set Programming for Abstract Argumentation Systems</span>.” *Proceedings of the 19th International Conference on Applications of Declarative Programming and Knowledge Management (INAP 2011)*.

</div>

<div id="ref-Dvorak2012" class="csl-entry">

Dvořák, Wolfgang, Matti Järvisalo, Johannes Peter Wallner, and Stefan Woltran. 2012. “<span class="nocase">Complexity-Sensitive Decision Procedures for Abstract Argumentation</span>.” *Proceedings of 13th International Conference on Principles of Knowledge Representation and Reasoning (KR 2012)*, 54–64.

</div>

<div id="ref-Dvorak2014" class="csl-entry">

Dvořák, Wolfgang, Matti Järvisalo, Johannes Peter Wallner, and Stefan Woltran. 2014. “<span class="nocase">Complexity-sensitive decision procedures for abstract argumentation</span>.” *Artificial Intelligence* 206: 53–78. <http://www.sciencedirect.com/science/article/pii/S0004370213001069>.

</div>

<div id="ref-Dvorak2012a" class="csl-entry">

Dvořák, Wolfgang, Reinhard Pichler, and Stefan Woltran. 2012. “<span class="nocase">Towards fixed-parameter tractable algorithms for abstract argumentation</span>.” *Artificial Intelligence* 186 (July): 1–37. <https://doi.org/10.1016/j.artint.2012.03.005>.

</div>

<div id="ref-Egly2010" class="csl-entry">

Egly, Uwe, Sarah Alice Gaggl, and Stefan Woltran. 2010. “<span class="nocase">Answer-set programming encodings for argumentation frameworks</span>.” *Argument & Computation* 1 (2): 147–77. <https://doi.org/10.1080/19462166.2010.486479>.

</div>

<div id="ref-Jimenez2012" class="csl-entry">

Jiménez, Sergio, Tomás de la Rosa, Susana Fernández, Fernando Fernández, and Daniel Borrajo. 2012. “<span class="nocase">A review of machine learning for automated planning</span>.” *Knowledge Engineering Review* 27 (4): 433–67.

</div>

<div id="ref-Liao2013" class="csl-entry">

Liao, Beishui, Liyun Lei, and Jianhua Dai. 2013. “<span class="nocase">Computing Preferred Labellings by Exploiting SCCs and Most Sceptically Rejected Arguments</span>.” *Second International Workshop on Theory and Applications of Formal Argumentation (TAFA-13)*.

</div>

<div id="ref-Nofal2014" class="csl-entry">

Nofal, Samer, Katie Atkinson, and Paul E. Dunne. 2014. “<span class="nocase">Algorithms for decision problems in argument systems under preferred semantics</span>.” *Artificial Intelligence* 207: 23–51. <http://www.sciencedirect.com/science/article/pii/S0004370213001161>.

</div>

<div id="ref-DBLP:conf/comma/NofalDA12" class="csl-entry">

Nofal, S, P E Dunne, and K Atkinson. 2012. “<span class="nocase">On Preferred Extension Enumeration in Abstract Argumentation</span>.” *Proceedings of 3rd International Conference on Computational Models of Arguments (COMMA 2012)*, 205–16.

</div>

</div>

[^1]: In this paper we consider only *finite* sets of arguments: see (Baroni et al. 2013) for a discussion on infinite sets of arguments.
