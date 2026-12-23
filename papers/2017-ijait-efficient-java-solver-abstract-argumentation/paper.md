---
title: "An Efficient Java-Based Solver for Abstract Argumentation Frameworks: jArgSemSAT"
authors: ["Federico Cerutti", "Mauro Vallati", "Massimiliano Giacomin"]
venue: "Int. J. Artif. Intell. Tools"
year: 2017
type: "journal"
doi: "10.1142/S0218213017500026"
url: "https://doi.org/10.1142/S0218213017500026"
volume: "26"
issue: "2"
pages: "1750002:1-1750002:26"
keywords: ["Abstract Argumentation", "Argumentation Semantics", "Off-The-Shelf Solver"]
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:journals/ijait/CeruttiVG17"
abstract: "Dung's argumentation frameworks are adopted in a variety of applications, from argument-mining, to intelligence analysis and legal reasoning. Despite this broad spectrum of already existing applications, the mostly adopted solver–-in virtue of its simplicity–-is far from being comparable to the current state-of-the-art solvers. On the other hand, most of the current state-of-the-art solvers are far too complicated to be deployed in real-world settings. In this paper we provide and extensive description of , a Java re-implementation of ArgSemSAT. ArgSemSAT represents the best single solver for argumentation semantics with the highest level of computational complexity. We show that can be easily integrated in existing argumentation systems (1) as an off-the-shelf, standalone, library; (2) as a Tweety compatible library; and (3) as a fast and robust web service freely available on the Web. Our large experimental analysis shows that–-despite being written in Java–- would have scored in most of the cases among the three bests solvers for the two semantics with highest computational complexity–-Stable and Preferred–-in the last competition on computational models of argumentation."
---

> **Author accepted manuscript.** Federico Cerutti, Mauro Vallati, Massimiliano Giacomin. An Efficient Java-Based Solver for Abstract Argumentation Frameworks: jArgSemSAT. Int. J. Artif. Intell. Tools, 2017.
> Published version: https://doi.org/10.1142/S0218213017500026

# An Efficient Java-Based Solver for Abstract Argumentation Frameworks: jArgSemSAT

Federico Cerutti, Mauro Vallati, Massimiliano Giacomin

## Abstract

Dung's argumentation frameworks are adopted in a variety of applications, from argument-mining, to intelligence analysis and legal reasoning. Despite this broad spectrum of already existing applications, the mostly adopted solver–-in virtue of its simplicity–-is far from being comparable to the current state-of-the-art solvers. On the other hand, most of the current state-of-the-art solvers are far too complicated to be deployed in real-world settings. In this paper we provide and extensive description of , a Java re-implementation of ArgSemSAT. ArgSemSAT represents the best single solver for argumentation semantics with the highest level of computational complexity. We show that can be easily integrated in existing argumentation systems (1) as an off-the-shelf, standalone, library; (2) as a Tweety compatible library; and (3) as a fast and robust web service freely available on the Web. Our large experimental analysis shows that–-despite being written in Java–- would have scored in most of the cases among the three bests solvers for the two semantics with highest computational complexity–-Stable and Preferred–-in the last competition on computational models of argumentation.

An Efficient Java-Based Solver for Abstract Argumentation Frameworks: jArgSemSAT

# Introduction

Dung’s theory of abstract argumentation(Dung 1995) is a unifying framework able to encompass a large variety of specific formalisms in the areas of nonmonotonic reasoning, logic programming and computational argumentation. It is based on the notion of argumentation framework ($`AF`$), that consists of a set of arguments and an *attack* relation between them. Different *argumentation semantics* introduce in a declarative way the criteria to determine which arguments emerge as “justified” from the conflict, by identifying a number of *extensions*, i.e. sets of arguments that can “survive the conflict together”. In Dung’s paper(Dung 1995) three “traditional” semantics are introduced, namely *grounded*, *stable*, and *preferred* semantics, as well as the auxiliary notion of *complete* extension, to highlight the linkage between grounded and preferred semantics. Other literature proposals include *semi-stable*(Caminada 2006b), *ideal*(Dung et al. 2006), and *CF2*(Baroni et al. 2005) semantics.

The preferred semantics represents one of the main contributions in Dung’s theory(Dung 1995) and is widely adopted—among other areas—in decision support systems(Tamani et al. 2015) and in critical thinking support systems(Toniolo et al. 2015), as it allows multiple extensions (differently from grounded semantics), the existence of extensions is always guaranteed (differently from stable semantics), and no extension is a proper subset of another extension. The investigation on alternative argumentation semantics is an active research area since two decades(Baroni et al. 2011).

Many problems associated to preferred, but also to stable, semantics turn to be at the high levels of the polynomial hierarchy(Dunne and Wooldridge 2009). In this paper we will focus on four problems, namely *credulous* and *skeptical* acceptance of an argument with respect to a given argumentation framework and a given semantics and *enumeration* of *all* or *some* semantics extensions given an argumentation framework. Those are the problems considered in the first *International Competition on Computational Models of Argumentation* (ICCMA2015) that determined the state-of-the-art of the current implementations for addressing the above problems with respect to the three aforementioned semantics (plus the complete extensions).

Surprisingly, the winner of ICCMA2015—CoQuiAAS[^1] (Lagniez et al. 2015)—never scored in the first two positions with respect to the most computationally expensive semantics, namely stable and preferred semantics. Indeed, CoQuiAAS performed very well on grounded semantics—where each problem is polynomial—thanks to a very efficient unit propagation mechanism, as well as on the tracks associated to complete extensions problems. The interested reader is referred to the competition summary(Thimm et al. 2015) and to the competition website[^2] for an overview of the results.

Instead, $`\mathsf{ArgSemSAT}`$ is the best single solver when facing semantics with an high level of computational complexity. It is constantly either first or second placed in each track associated to stable and preferred semantics—except one due to an implementation bug discovered after the competition[^3]. Despite this bug, $`\mathsf{ArgSemSAT}`$ scored second—at one single Borda count point from CoQuiAAS—and the overhead in solving problems associated to grounded semantics is—on average—of $`3.88`$ seconds from CoQuiASS. Therefore, this difference is neglectable in most real-world situation, when ultimately a human user will consume the result of argumentation-based reasoning procedures.

Building on top of the success of $`\mathsf{ArgSemSAT}`$, we introduced $`\mathsf{jArgSemSAT}`$ that is specifically designed for being easily integrated within existing argumentation systems. Indeed, $`\mathsf{ArgSemSAT}`$—as well as many other solvers that participated in ICCMA2015—is written in C++ and requires an external SAT solver as an np oracle. This can hardly be considered an off-the-shelf system, as most of the current tools using argumentation technology are based on existing Java approaches (such as Dung-O-Matic(Snaith et al. 2010), adopted e.g. in CISpaces(Toniolo et al. 2015)), or on the Tweety libraries for knowledge representation and reasoning(Thimm 2014), or use a web-service interface as ArgTech(Bex et al. 2013). We developed $`\mathsf{jArgSemSAT}`$ in Java, with a specific focus on being compatible with Dung-O-Matic, Tweety, and with a web-service interface in turn compatible with ArgTech. A large experimental analysis confirms that $`\mathsf{jArgSemSAT}`$—despite being written in Java—would have been one of the best solvers for most of the ICCMA2015 tracks associated to the two semantics with highest computational complexity. Therefore, not only $`\mathsf{ArgSemSAT}`$ is compatible with existing technology, but it is also among the best solvers for stable and preferred semantics.

This paper is an extension of the short *report from the field* work presented at the 15th Conference on Principles of Knowledge Representation and Reasoning(Cerutti et al. 2016) with substantial additional material, including: (i) a complete description of $`\mathsf{jArgSemSAT}`$  which includes a thorough description of the implemented algorithms and processes; (ii) a significantly extended experimental analysis, that considers a comparison with the state of the art—including solvers which took part in ICCMA2015—on several problems associated to stable and preferred semantics; and (iii) an extensive discussion of the benefits of employing $`\mathsf{jArgSemSAT}`$ within CISpaces(Toniolo et al. 2015).

The rest of the paper is organised as follows. Section <a href="#background" data-reference-type="ref" data-reference="background">2</a> provides the required background on abstract argumentation; Section <a href="#description" data-reference-type="ref" data-reference="description">3</a> gives an overview of the $`\mathsf{jArgSemSAT}`$ system, while Section <a href="#sysdesign" data-reference-type="ref" data-reference="sysdesign">4</a> focuses on system design; Section <a href="#experiments" data-reference-type="ref" data-reference="experiments">5</a> reports our experimental results; finally, conclusions and discussions of the benefits of $`\mathsf{jArgSemSAT}`$ are given in Section <a href="#secconclusion" data-reference-type="ref" data-reference="secconclusion">6</a>.

# Background

## Argumentation frameworks and semantics

An argumentation framework(Dung 1995) consists of a set of arguments[^4] and a binary attack relation between them.

<div class="definition">

An *argumentation framework* ($`AF`$) is a pair $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ where $`\ensuremath{\mathcal{A}}`$ is a set of arguments and $`\ensuremath{\mathcal{R}}\subseteq \ensuremath{\mathcal{A}}\times \ensuremath{\mathcal{A}}`$. We say that $`\textrm{\textbf{b}}`$ *attacks* $`\textrm{\textbf{a}}`$ iff $`\ensuremath{\langle \ensuremath{\textrm{\textbf{b}}},\ensuremath{\textrm{\textbf{a}}} \rangle} \in \ensuremath{\mathcal{R}}`$, also denoted as $`\ensuremath{\ensuremath{\textrm{\textbf{b}}} \rightarrow \ensuremath{\textrm{\textbf{a}}}}`$. The set of attackers of an argument $`\ensuremath{\textrm{\textbf{a}}}`$ will be denoted as $`\ensuremath{\textrm{\textbf{a}}}^{-} \triangleq \ensuremath{\{\ensuremath{\textrm{\textbf{b}}}: \ensuremath{\ensuremath{\textrm{\textbf{b}}} \rightarrow \ensuremath{\textrm{\textbf{a}}}}\}}`$, the set of arguments attacked by $`\ensuremath{\textrm{\textbf{a}}}`$ will be denoted as $`\ensuremath{\textrm{\textbf{a}}}^{+} \triangleq \ensuremath{\{\ensuremath{\textrm{\textbf{b}}}: \ensuremath{\ensuremath{\textrm{\textbf{a}}} \rightarrow \ensuremath{\textrm{\textbf{b}}}}\}}`$. We also extend these notations to sets of arguments, i.e. given $`E \subseteq \ensuremath{\mathcal{A}}`$, $`E^{-} \triangleq \ensuremath{\{\ensuremath{\textrm{\textbf{b}}}\mid \exists \ensuremath{\textrm{\textbf{a}}}\in E, \ensuremath{\ensuremath{\textrm{\textbf{b}}} \rightarrow \ensuremath{\textrm{\textbf{a}}}}\}}`$ and $`E^{+} \triangleq \ensuremath{\{\ensuremath{\textrm{\textbf{b}}}\mid \exists \ensuremath{\textrm{\textbf{a}}}\in E, \ensuremath{\ensuremath{\textrm{\textbf{a}}} \rightarrow \ensuremath{\textrm{\textbf{b}}}}\}}`$.

</div>

An argument $`\ensuremath{\textrm{\textbf{a}}}`$ without attackers, i.e. such that $`\ensuremath{\textrm{\textbf{a}}}^{-} = \emptyset`$, is said *initial*. Moreover, each argumentation framework has an associated directed graph where the vertices represent the arguments, and the edges represent the attacks.

The basic properties of conflict–freeness, acceptability, and admissibility of a set of arguments are fundamental for the definition of argumentation semantics.

<div class="definition">

<span id="def:recall" data-label="def:recall"></span> Given an $`\ensuremath{AF}`$ $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$:

- a set $`\ensuremath{S}\subseteq \ensuremath{\mathcal{A}}`$ is a *conflict–free* set of $`\ensuremath{\Gamma}`$ if $`\nexists~ \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{S}`$ s.t. $`\ensuremath{\ensuremath{\textrm{\textbf{a}}} \rightarrow \ensuremath{\textrm{\textbf{b}}}}`$;

- an argument $`\ensuremath{\textrm{\textbf{a}}}\in \ensuremath{\mathcal{A}}`$ is *acceptable* with respect to a set $`\ensuremath{S}\subseteq \ensuremath{\mathcal{A}}`$ of $`\ensuremath{\Gamma}`$ if $`\forall \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{\mathcal{A}}`$ s.t. $`\ensuremath{\ensuremath{\textrm{\textbf{b}}} \rightarrow \ensuremath{\textrm{\textbf{a}}}}`$, $`\exists~ \ensuremath{\textrm{\textbf{c}}}\in \ensuremath{S}`$ s.t. $`\ensuremath{\ensuremath{\textrm{\textbf{c}}} \rightarrow \ensuremath{\textrm{\textbf{b}}}}`$;

- the function $`\ensuremath{\mathrm{F}_{\ensuremath{\Gamma}}}: 2^{\ensuremath{\mathcal{A}}} \rightarrow 2^{\ensuremath{\mathcal{A}}}`$ such that $`\ensuremath{\mathrm{F}_{\ensuremath{\Gamma}}}(\ensuremath{S}) = \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}\mid \ensuremath{\textrm{\textbf{a}}}\mbox{ is } \mbox{acceptable} \mbox{ w.r.t. } \ensuremath{S}\}}`$ is called the *characteristic function* of $`\Gamma`$;

- a set $`\ensuremath{S}\subseteq \ensuremath{\mathcal{A}}`$ is an *admissible* set of $`\ensuremath{\Gamma}`$ if $`\ensuremath{S}`$ is a conflict–free set of $`\ensuremath{\Gamma}`$ and every element of $`\ensuremath{S}`$ is acceptable with respect to $`\ensuremath{S}`$, i.e. $`\ensuremath{S}\subseteq \ensuremath{\mathrm{F}_{\ensuremath{\Gamma}}}(\ensuremath{S})`$;

- a set $`\ensuremath{S}\subseteq \ensuremath{\mathcal{A}}`$ is a *complete* extension of $`\ensuremath{\Gamma}`$ if $`\ensuremath{S}`$ is an admissible set of $`\ensuremath{\Gamma}`$ such that it contains each argument acceptable with respect to $`\ensuremath{S}`$, i.e. $`\ensuremath{S}= \ensuremath{\mathrm{F}_{\ensuremath{\Gamma}}}(\ensuremath{S})`$.

</div>

An argumentation semantics $`\sigma`$ prescribes for any $`AF`$ $`\ensuremath{\Gamma}`$ a set of *extensions*, denoted as $`\mathcal{E}_{\sigma}(\ensuremath{\Gamma})`$, namely a set of sets of arguments satisfying the conditions dictated by $`\sigma`$. Here we need to recall the definitions of grounded (denoted as $`\ensuremath{\mathsf{GR}}`$), stable (denoted as $`\ensuremath{\mathsf{ST}}`$), and preferred (denoted as $`\ensuremath{\mathsf{PR}}`$) semantics only.

<div class="definition">

<span id="def_sem_recall" data-label="def_sem_recall"></span> Given an $`\ensuremath{AF}`$ $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$:

- a set $`\ensuremath{S}\subseteq \ensuremath{\mathcal{A}}`$ is the *grounded extension* of $`\ensuremath{\Gamma}`$, i.e. $`\ensuremath{S}\in \mathcal{E}_{\ensuremath{\mathsf{GR}}}(\ensuremath{\Gamma})`$, iff $`\ensuremath{S}`$ is the least fixed point of $`\ensuremath{\mathrm{F}_{\ensuremath{\Gamma}}}`$;

- a set $`\ensuremath{S}\subseteq \ensuremath{\mathcal{A}}`$ is a *stable extension* of $`\ensuremath{\Gamma}`$, i.e. $`\ensuremath{S}\in \mathcal{E}_{\ensuremath{\mathsf{ST}}}(\ensuremath{\Gamma})`$, iff $`\ensuremath{S}`$ is a conflict-free set of $`\ensuremath{\Gamma}`$ and $`\ensuremath{S}\cup\ensuremath{S}^{+}=\ensuremath{\mathcal{A}}`$;

- a set $`\ensuremath{S}\subseteq \ensuremath{\mathcal{A}}`$ is a *preferred extension* of $`\ensuremath{\Gamma}`$, i.e. $`\ensuremath{S}\in \mathcal{E}_{\ensuremath{\mathsf{PR}}}(\ensuremath{\Gamma})`$, iff $`\ensuremath{S}`$ is a maximal (w.r.t. set inclusion) admissible set of $`\ensuremath{\Gamma}`$.

</div>

The notion of complete extension has been introduced(Dung 1995) as a linkage between preferred and grounded semantics. Given an $`\ensuremath{AF}`$ $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$, a set $`\ensuremath{S}\subseteq \ensuremath{\mathcal{A}}`$ is a *complete extension* of $`\ensuremath{\Gamma}`$ iff $`\ensuremath{S}`$ is a conflict-free set of $`\Gamma`$ and $`\ensuremath{S}= \ensuremath{\mathrm{F}_{\ensuremath{\Gamma}}}(\ensuremath{S})`$. The auxiliary notion of complete extension provides a mean for re-defining the grounded extension as the minimal (with respect to set inclusion) complete extension, and a preferred extension as a maximal (w.r.t. set inclusion) complete extension.

Each extension $`\ensuremath{S}`$ implicitly defines a three-valued *labelling* of arguments: an argument $`\ensuremath{\textrm{\textbf{a}}}`$ is labelled $`\ensuremath{\mathrm{\mathtt{in}}}`$ iff $`\ensuremath{\textrm{\textbf{a}}}\in \ensuremath{S}`$; is labelled $`\ensuremath{\mathrm{\mathtt{out}}}`$ iff $`\exists~ \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{S}`$ s.t. $`\ensuremath{\ensuremath{\textrm{\textbf{b}}} \rightarrow \ensuremath{\textrm{\textbf{a}}}}`$; is labelled $`\ensuremath{\mathrm{\mathtt{undec}}}`$ if neither of the above conditions holds. In the light of this correspondence, argumentation semantics can be equivalently defined in terms of labellings rather than of extensions(Caminada 2006a; Baroni et al. 2011).

<div class="definition">

<span id="def-gen-labelling" data-label="def-gen-labelling"></span> Given a set of arguments $`\ensuremath{S}`$, a *labelling* of $`\ensuremath{S}`$ is a total function $`\ensuremath{\mathcal{L}ab}: \ensuremath{S}\longrightarrow \ensuremath{\{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}, \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}, \ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}\}}`$. The set of all *labellings* of $`\ensuremath{S}`$ is denoted as $`{\mathfrak{L}}_{\ensuremath{S}}`$. Given an $`AF`$ $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$, a *labelling* of $`\ensuremath{\Gamma}`$ is a labelling of $`\ensuremath{\mathcal{A}}`$. The set of all *labellings* of $`\ensuremath{\Gamma}`$ is denoted as $`{\mathfrak{L}(\ensuremath{\Gamma})}`$.

</div>

In particular, complete labellings can be defined as follows.

<div class="definition">

<span id="def:complete-labelling" data-label="def:complete-labelling"></span> Let $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ be an argumentation framework. A labelling $`\ensuremath{\mathcal{L}ab}\in {\mathfrak{L}(\ensuremath{\Gamma})}`$ is a *complete labelling* of $`\ensuremath{\Gamma}`$ iff it satisfies the following conditions for any $`\ensuremath{\textrm{\textbf{a}}}\in \ensuremath{\mathcal{A}}`$:

- $`\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}\Leftrightarrow \forall \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{\textrm{\textbf{a}}}^{-} \ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{b}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}`$;

- $`\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}\Leftrightarrow \exists \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{\textrm{\textbf{a}}}^{-}: \ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{b}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}`$;

</div>

The grounded, stable, and preferred labelling can then be defined on the basis of complete labellings.

<div class="definition">

<span id="def:semlab" data-label="def:semlab"></span> Let $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ be an argumentation framework. A labelling $`\ensuremath{\mathcal{L}ab}\in {\mathfrak{L}(\ensuremath{\Gamma})}`$ is

- the *grounded labelling* of $`\ensuremath{\Gamma}`$ if it is the complete labelling of $`\ensuremath{\Gamma}`$ maximising the set of arguments labelled $`\ensuremath{\mathrm{\mathtt{undec}}}`$;

- a *stable labelling* $`\ensuremath{\Gamma}`$ if it is a complete labelling of $`\ensuremath{\Gamma}`$ and there is no argument labelled $`\ensuremath{\mathrm{\mathtt{undec}}}`$;

- a *preferred labelling* of $`\ensuremath{\Gamma}`$ if it is a complete labelling of $`\ensuremath{\Gamma}`$ maximizing the set of arguments labelled $`\ensuremath{\mathrm{\mathtt{in}}}`$.

</div>

In order to show the connection between extensions and labellings, let us recall(Baroni et al. 2011) the definition of the function $`\mathtt{Ext2Lab}`$, returning the labelling corresponding to a conflict–free set of arguments $`\ensuremath{S}`$.

<div class="definition">

<span id="set-lab-corresp" data-label="set-lab-corresp"></span> Given an $`AF`$ $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ and a conflict–free set $`\ensuremath{S}`$ of $`\ensuremath{\Gamma}`$, the corresponding labelling $`\mathtt{Ext2Lab}(\ensuremath{S})`$ is the labelling of $`\ensuremath{\Gamma}`$ $`\ensuremath{\mathcal{L}ab}`$ where

- $`\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}\Leftrightarrow \ensuremath{\textrm{\textbf{a}}}\in \ensuremath{S}`$

- $`\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}\Leftrightarrow \exists~ \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{S}`$ s.t. $`\ensuremath{\ensuremath{\textrm{\textbf{b}}} \rightarrow \ensuremath{\textrm{\textbf{a}}}}`$

- $`\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}\Leftrightarrow \ensuremath{\textrm{\textbf{a}}}\notin \ensuremath{S}\wedge \nexists~ \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{S}`$ s.t. $`\ensuremath{\ensuremath{\textrm{\textbf{b}}} \rightarrow \ensuremath{\textrm{\textbf{a}}}}`$

</div>

There is a bijective correspondence between the complete, grounded, stable, preferred extensions and the complete, grounded, stable, preferred labellings, respectively.(Caminada 2006a)

<div class="proposition">

Given an an $`AF`$ $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$, $`\ensuremath{\mathcal{L}ab}`$ is a complete (grounded, stable, preferred) labelling of $`\ensuremath{\Gamma}`$ if and only if there is a complete (grounded, stable, preferred) extension $`\ensuremath{S}`$ of $`\ensuremath{\Gamma}`$ such that $`\ensuremath{\mathcal{L}ab}= \mathtt{Ext2Lab}(\ensuremath{S})`$.

</div>

## Computational Problems in Abstract Argumentation

<table>
<thead>
<tr>
<th style="text-align: left;"></th>
<th colspan="3" style="text-align: center;">Semantics <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>σ</mi><annotation encoding="application/x-tex">\sigma</annotation></semantics></math></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>2-4</span></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝖦</mi><mi mathvariant="sans-serif">𝖱</mi></mrow><annotation encoding="application/x-tex">\ensuremath{\mathsf{GR}}</annotation></semantics></math></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖳</mi></mrow><annotation encoding="application/x-tex">\ensuremath{\mathsf{ST}}</annotation></semantics></math></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝖯</mi><mi mathvariant="sans-serif">𝖱</mi></mrow><annotation encoding="application/x-tex">\ensuremath{\mathsf{PR}}</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝖣</mi><mi mathvariant="sans-serif">𝖢</mi></mrow><annotation encoding="application/x-tex">\mathsf{DC}</annotation></semantics></math>-<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>σ</mi><annotation encoding="application/x-tex">{\sigma}</annotation></semantics></math></td>
<td style="text-align: center;">in <span>p</span></td>
<td style="text-align: center;"><span>np</span>-compl.</td>
<td style="text-align: center;"><span>np</span>-compl.</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝖣</mi><mi mathvariant="sans-serif">𝖲</mi></mrow><annotation encoding="application/x-tex">\mathsf{DS}</annotation></semantics></math>-<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>σ</mi><annotation encoding="application/x-tex">{\sigma}</annotation></semantics></math></td>
<td style="text-align: center;">in <span>p</span></td>
<td style="text-align: center;">co<span>np</span>-compl.</td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msubsup><mi mathvariant="normal">Π</mi><mn>2</mn><mi>p</mi></msubsup><annotation encoding="application/x-tex">\Pi_2^p</annotation></semantics></math>-compl.</td>
</tr>
</tbody>
</table>

Credulous and skeptical acceptance of an argument are the two most studied decision problems in argumentation theory (see Ref. ).

An argument $`\textrm{\textbf{a}}`$ is *credulously* accepted with respect to a given semantics $`\sigma`$ and a given $`AF`$ $`\Gamma`$ iff $`\textrm{\textbf{a}}`$ belongs to at least one extension of $`\Gamma`$ under $`\sigma`$: $`\exists E \in \mathcal{E}_{\sigma}(\ensuremath{\Gamma})`$ s.t. $`\ensuremath{\textrm{\textbf{a}}}\in E`$. We denote such a problem as $`\mathsf{DC}`$-$`\sigma`$. An argument $`\textrm{\textbf{a}}`$ is *skeptically* accepted with respect to a given semantics $`\sigma`$ and a given $`AF`$ $`\Gamma`$ iff $`\textrm{\textbf{a}}`$ belongs to each extension of $`\Gamma`$ under $`\sigma`$: $`\forall E \in \mathcal{E}_{\sigma}(\ensuremath{\Gamma})`$ $`\ensuremath{\textrm{\textbf{a}}}\in E`$. We denote this problem as $`\mathsf{DS}`$-$`\sigma`$.

The complexity of $`\mathsf{DC}`$-$`\sigma`$ and $`\mathsf{DS}`$-$`\sigma`$ when $`\sigma`$ is the stable or preferred semantics lies at the first or second level of the polynomial hierarchy, as shown in Table <a href="#tab:alg-complexity" data-reference-type="ref" data-reference="tab:alg-complexity">[tab:alg-complexity]</a> (see Ref. ).[^5]

In addition to credulous and skeptical acceptance, the following two problems are worth considering and have been included in ICCMA2015:

- given an $`AF`$, determine some extension ($`\mathsf{SE}`$) of a given semantics;

- given an $`AF`$, determine all extensions ($`\mathsf{EE}`$) of a given semantics.

<table>
<thead>
<tr>
<th style="text-align: left;"></th>
<th colspan="3" style="text-align: center;">Semantics <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>σ</mi><annotation encoding="application/x-tex">\sigma</annotation></semantics></math></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>2-4</span></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖳</mi></mrow><annotation encoding="application/x-tex">\mathsf{ST}</annotation></semantics></math></td>
<td style="text-align: left;"></td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝖯</mi><mi mathvariant="sans-serif">𝖱</mi></mrow><annotation encoding="application/x-tex">\mathsf{PR}</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝖣</mi><mi mathvariant="sans-serif">𝖢</mi></mrow><annotation encoding="application/x-tex">\mathsf{DC}</annotation></semantics></math>-<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>σ</mi><annotation encoding="application/x-tex">\sigma</annotation></semantics></math></td>
<td style="text-align: left;">1.ASPARTIX-D</td>
<td style="text-align: left;"></td>
<td style="text-align: left;">1.<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝗋</mi><mi mathvariant="sans-serif">𝗀</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖾</mi><mi mathvariant="sans-serif">𝗆</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝖳</mi></mrow><annotation encoding="application/x-tex">\mathsf{ArgSemSAT}</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;">2.<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝗋</mi><mi mathvariant="sans-serif">𝗀</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖾</mi><mi mathvariant="sans-serif">𝗆</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝖳</mi></mrow><annotation encoding="application/x-tex">\mathsf{ArgSemSAT}</annotation></semantics></math></td>
<td style="text-align: left;"></td>
<td style="text-align: left;">2.LabSATSolver</td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;">3. LabSATSolver</td>
<td style="text-align: left;"></td>
<td style="text-align: left;">3. CoQuiAAS</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝖣</mi><mi mathvariant="sans-serif">𝖲</mi></mrow><annotation encoding="application/x-tex">\mathsf{DS}</annotation></semantics></math>-<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>σ</mi><annotation encoding="application/x-tex">\sigma</annotation></semantics></math></td>
<td style="text-align: left;">1. ASPARTIX-D</td>
<td style="text-align: left;"></td>
<td style="text-align: left;">1. <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝗋</mi><mi mathvariant="sans-serif">𝗀</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖾</mi><mi mathvariant="sans-serif">𝗆</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝖳</mi></mrow><annotation encoding="application/x-tex">\mathsf{ArgSemSAT}</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;">2. LabSATSolver</td>
<td style="text-align: left;"></td>
<td style="text-align: left;">2. Cegartix</td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;">3. CoQuiAAS</td>
<td style="text-align: left;"></td>
<td style="text-align: left;">3. LabSATSolver</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖤</mi></mrow><annotation encoding="application/x-tex">\mathsf{SE}</annotation></semantics></math>-<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>σ</mi><annotation encoding="application/x-tex">\sigma</annotation></semantics></math></td>
<td style="text-align: left;">1. ASPARTIX-D</td>
<td style="text-align: left;"></td>
<td style="text-align: left;">1. Cegartix</td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;">2. <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝗋</mi><mi mathvariant="sans-serif">𝗀</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖾</mi><mi mathvariant="sans-serif">𝗆</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝖳</mi></mrow><annotation encoding="application/x-tex">\mathsf{ArgSemSAT}</annotation></semantics></math></td>
<td style="text-align: left;"></td>
<td style="text-align: left;">2. <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝗋</mi><mi mathvariant="sans-serif">𝗀</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖾</mi><mi mathvariant="sans-serif">𝗆</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝖳</mi></mrow><annotation encoding="application/x-tex">\mathsf{ArgSemSAT}</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;">3. LabSATSolver</td>
<td style="text-align: left;"></td>
<td style="text-align: left;">3. LabSATSolver</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝖤</mi><mi mathvariant="sans-serif">𝖤</mi></mrow><annotation encoding="application/x-tex">\mathsf{EE}</annotation></semantics></math>-<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>σ</mi><annotation encoding="application/x-tex">\sigma</annotation></semantics></math></td>
<td style="text-align: left;">1. ASPARTIX-D</td>
<td style="text-align: left;"></td>
<td style="text-align: left;">1. Cegartix</td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;">2. <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝗋</mi><mi mathvariant="sans-serif">𝗀</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖾</mi><mi mathvariant="sans-serif">𝗆</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝖳</mi></mrow><annotation encoding="application/x-tex">\mathsf{ArgSemSAT}</annotation></semantics></math></td>
<td style="text-align: left;"></td>
<td style="text-align: left;">2. <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝗋</mi><mi mathvariant="sans-serif">𝗀</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖾</mi><mi mathvariant="sans-serif">𝗆</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝖳</mi></mrow><annotation encoding="application/x-tex">\mathsf{ArgSemSAT}</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;">3. CoQuiAAS</td>
<td style="text-align: left;"></td>
<td style="text-align: left;">3. CoQuiAAS</td>
</tr>
</tbody>
</table>

As shown in Table <a href="#tab:competition" data-reference-type="ref" data-reference="tab:competition">[tab:competition]</a>, $`\mathsf{ArgSemSAT}`$ is always in the first two positions both in the case of stable and preferred semantics, except for $`\mathsf{DS}`$-$`\mathsf{ST}`$ due to an implementation bug discovered after the competition.

$`\mathsf{ArgSemSAT}`$ scored second considering the Borda count across all tracks of ICCMA2015[^6], at one point of distance from CoQuiAAS, which scored at most third in the tracks associated to stable and preferred semantics, but was constantly the best for grounded semantics. For this semantics, CoQuiAAS uses an efficient unit propagation mechanism, while $`\mathsf{ArgSemSAT}`$ searches for it via a maximisation process in the space of complete labellings. Despite this massive difference in the approaches, the difference of execution times between CoQuiAAS and $`\mathsf{ArgSemSAT}`$ over the competition benchmark and with respect to the four tracks related to grounded semantics is of $`3.88`$ seconds on average (standard deviation $`5.89`$).

# Overview of jArgSemSAT

$`\mathsf{jArgSemSAT}`$ and $`\mathsf{ArgSemSAT}`$ enumerate preferred extensions by multiple calls to a SAT solver(Cerutti, Dunne, et al. 2014). A propositional formula over a set of Boolean variables is satisfiable iff there exists a truth assignment of the variables such that the formula evaluates to True. Checking whether such an assignment exists is the satisfiability (SAT) problem. $`\mathsf{jArgSemSAT}`$ and $`\mathsf{ArgSemSAT}`$ exploit an encoding of complete extensions as a propositional formula in Conjunctive Normal Form (CNF) and apply a filtering procedure over the space of complete extensions to select the maximal ones, i.e. the preferred extensions.

There are therefore three main components within $`\mathsf{jArgSemSAT}`$ and $`\mathsf{ArgSemSAT}`$: (1) a propositional formula for complete labelling—cf. Definition <a href="#def:complete-labelling" data-reference-type="ref" data-reference="def:complete-labelling">[def:complete-labelling]</a>; (2) an np-oracle in the form of a SAT solver; and (3) a filtering process.

## Propositional formulae for complete labellings 

Given an $`AF`$ $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ we identify a propositional formula $`\ensuremath{\Pi}_{\ensuremath{\Gamma}}`$ such that each satisfying assignment of the formula corresponds to a complete labelling. Such formula is based on Definition <a href="#def:complete-labelling" data-reference-type="ref" data-reference="def:complete-labelling">[def:complete-labelling]</a>, which however admits several logically equivalent propositional encodings that lead to severely different performance(Cerutti, Dunne, et al. 2014).

As a first step to explore alternative encodings, the conditions in Definition <a href="#def:complete-labelling" data-reference-type="ref" data-reference="def:complete-labelling">[def:complete-labelling]</a> can be redundantly expressed as a conjunction of $`6`$ terms, i.e. $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\rightarrow\wedge C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\leftarrow\wedge C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\rightarrow\wedge C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\leftarrow\wedge C_{\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}}^\rightarrow\wedge C_{\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}}^\leftarrow`$, where

- $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\rightarrow\equiv (\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}\Rightarrow \forall \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{\textrm{\textbf{a}}}^{-} \ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{b}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}})`$;

- $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\leftarrow\equiv (\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}\Leftarrow \forall \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{\textrm{\textbf{a}}}^{-} \ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{b}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}})`$;

- $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\rightarrow\equiv (\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}\Rightarrow \exists \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{\textrm{\textbf{a}}}^{-}: \ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{b}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{in}}}})`$;

- $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\leftarrow\equiv (\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}\Leftarrow \exists \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{\textrm{\textbf{a}}}^{-}: \ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{b}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{in}}}})`$;

- $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}}^\rightarrow\equiv (\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}\Rightarrow \forall \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{\textrm{\textbf{a}}}^{-} \ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{b}}}) \neq \ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}\land \exists \ensuremath{\textrm{\textbf{c}}}\in \ensuremath{\textrm{\textbf{a}}}^{-}: \ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{c}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}})`$;

- $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}}^\leftarrow\equiv (\ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{a}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}\Leftarrow \forall \ensuremath{\textrm{\textbf{b}}}\in \ensuremath{\textrm{\textbf{a}}}^{-} \ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{b}}}) \neq \ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}\land \exists \ensuremath{\textrm{\textbf{c}}}\in \ensuremath{\textrm{\textbf{a}}}^{-}: \ensuremath{\mathcal{L}ab}(\ensuremath{\textrm{\textbf{c}}}) = \ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}})`$.

Moreover we define $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\leftrightarrow\equiv C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\rightarrow\wedge C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\leftarrow`$, $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\leftrightarrow\equiv C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\rightarrow\wedge C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\leftarrow`$, $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}}^\leftrightarrow\equiv C_{\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}}^\rightarrow\wedge C_{\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}}^\leftarrow`$.

We identify(Cerutti, Dunne, et al. 2014, Proposition 2) $`5`$ non redundant strict subsets of the above six terms that equivalently characterize complete extensions[^7], namely: (i) $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\leftrightarrow\wedge C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\leftrightarrow`$, (ii) $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\leftrightarrow\wedge C_{\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}}^\leftrightarrow`$, (iii) $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\leftrightarrow\wedge C_{\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}}^\leftrightarrow`$, (iv) $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\rightarrow\wedge C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\rightarrow\wedge C_{\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}}^\rightarrow`$, (v) $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\leftarrow\wedge C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\leftarrow\wedge C_{\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}}^\leftarrow`$.

SAT solvers require such constraints in conjunctive normal form (CNF). Letting $`k = |\ensuremath{\mathcal{A}}|`$ we define a bijection $`\phi : \ensuremath{\{1, \ldots, k\}} \mapsto \ensuremath{\mathcal{A}}`$ (the inverse map is denoted as $`\phi^{-1}`$). $`\phi`$ is an indexing of $`\ensuremath{\mathcal{A}}`$: for sake of brevity we might refer to the argument $`\phi(i)`$ as “argument $`i`$.” For each argument $`i`$ we define three Boolean variables, $`I_i`$, $`O_i`$, and $`U_i`$, with the intended meaning that $`I_i`$ (resp $`O_i`$, $`U_i`$) is True when argument $`i`$ is labelled $`\ensuremath{\mathrm{\mathtt{in}}}`$ (resp. $`\ensuremath{\mathrm{\mathtt{out}}}`$, $`\ensuremath{\mathrm{\mathtt{undec}}}`$), False otherwise. Given $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ we define the corresponding set of variables as $`\mathcal{V}(\ensuremath{\Gamma}) \triangleq \cup_{1 \leq i \leq |\ensuremath{\mathcal{A}}|}\ensuremath{\{I_i,O_i,U_i\}}`$.

The conjunction of the following formulae in CNF format is equivalent to $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\leftrightarrow\wedge C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\leftrightarrow\wedge C_{\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}}^\leftrightarrow`$:

``` math
\begin{equation}
\label{comp:i}
\begin{split}
\bigwedge_{i \in \ensuremath{\{1, \ldots, k\}}} 
\Bigl.& (I_i \lor O_i \lor U_i) \land (\lnot I_i \lor \lnot O_i) \Bigr. \\
      & \Bigl. \land (\lnot I_i \lor \lnot U_i) \land (\lnot O_i \lor \lnot U_i) \Bigr.
\end{split}
\end{equation}
```

``` math
\begin{equation}
\label{comp:ii}
\bigwedge_{\ensuremath{\{i | \phi(i)^{-} = \emptyset\}}} I_i \land \lnot O_i \land \lnot U_i
\end{equation}
```

``` math
\begin{equation}
\label{comp:iiib}
\begin{split}
\bigwedge_{\ensuremath{\{i | \phi(i)^{-} \neq \emptyset\}}} &
%\left( 
\left. \bigwedge_{\ensuremath{\{j | \ensuremath{\phi(j) \rightarrow \phi(i)}\}}} \lnot I_i \lor O_j 
\right. 
% \land 
% \right.  
% \left.
% \left(
% I_i \lor 
% \left( \LOR_{\set{ j | \attacks{\phi(j)}{\phi(i)}}} (\lnot O_j)
% \right)
% \right)
% \right)
\end{split}
\end{equation}
```

``` math
\begin{equation}
\label{comp:iiia}
\begin{split}
\bigwedge_{\ensuremath{\{i | \phi(i)^{-} \neq \emptyset\}}} &
%\left( 
%\left( \LAND_{\set{j | \attacks{\phi(j)}{\phi(i)}}} \lnot I_i \lor O_j 
%\right) 
%\land 
%\right.  
%\left.
\left.
I_i \lor 
\left. \bigvee_{\ensuremath{\{ j | \ensuremath{\phi(j) \rightarrow \phi(i)}\}}} (\lnot O_j)
\right.
\right.
%\right)
\end{split}
\end{equation}
```

``` math
\begin{equation}
\label{comp:ivb}
\begin{split}
\bigwedge_{\ensuremath{\{i | \phi(i)^{-} \neq \emptyset\}}} &
% \left(
% \left( \LAND_{\set{j | \attacks{\phi(j)}{\phi(i)}}} \lnot I_j \lor O_i \right) 
% \land 
% \right. 
% \left.
\left.
\lnot O_i \lor 
\left.\bigvee_{\ensuremath{\{ j | \ensuremath{\phi(j) \rightarrow \phi(i)}\}}} I_j
\right.
\right.
%\right)
\end{split}
\end{equation}
```

``` math
\begin{equation}
\label{comp:iva}
\begin{split}
\bigwedge_{\ensuremath{\{i | \phi(i)^{-} \neq \emptyset\}}} &
%\left(
\left. \bigwedge_{\ensuremath{\{j | \ensuremath{\phi(j) \rightarrow \phi(i)}\}}} \lnot I_j \lor O_i \right.
%\land 
%\right. 
%\left.
%\left(
%\lnot O_i \lor 
%\left(\LOR_{\set{ j | \attacks{\phi(j)}{\phi(i)}}} I_j
%\right)
%\right)
%\right)
\end{split}
\end{equation}
```

``` math
\begin{equation}
\label{comp:vb}
\begin{split}
\bigwedge_{\ensuremath{\{i | \phi(i)^{-} \neq \emptyset\}}} &
\left.
 \left.
 \bigwedge_{\ensuremath{\{j | \ensuremath{\phi(j) \rightarrow \phi(i)}\}}} \lnot U_i \lor \lnot I_j
 \right.
 \right.\\
 & 
 \land
 \left.
 \left.
  \lnot U_i \lor
  \left.
   \bigvee_{\ensuremath{\{j | \ensuremath{\phi(j) \rightarrow \phi(i)}\}}} U_j
  \right.
 \right.
% \land \\
%  \land 
%   \left(
%   \LAND_{\set{k | \attacks{\phi(k)}{\phi(i)}}} 
%    \right. &
%    \left. 
%     \left.
%    \left(
%       U_i \lor \lnot U_k \lor \left(\LOR_{\set{j | \attacks{\phi(j)}{\phi(i)}}} I_j \right)
%     \right)
%  \right)
\right.
\end{split}
\end{equation}
```

``` math
\begin{equation}
\label{comp:va}
\begin{split}
\bigwedge_{\ensuremath{\{i | \phi(i)^{-} \neq \emptyset\}}} &
%\left(
% \left(
% \LAND_{\set{j | \attacks{\phi(j)}{\phi(i)}}} (\lnot U_i \lor \lnot I_j)
% \right)
% \right.
% \land \\
% & \land
% \left(
%  \lnot U_i \lor
%  \left(
%   \LOR_{\set{j | \attacks{\phi(j)}{\phi(i)}}} U_j
%  \right)
% \right)
% \land \\
% \land 
  \left.
  \bigwedge_{\ensuremath{\{k | \ensuremath{\phi(k) \rightarrow \phi(i)}\}}} 
  % \right. &
  % \left. 
  %  \left.
   \left.
      U_i \lor \lnot U_k \lor \left. \hspace{-2pt} \bigvee_{\ensuremath{\{j | \ensuremath{\phi(j) \rightarrow \phi(i)}\}}} I_j \right.
    \right.
 \right.
%\right)
\end{split}
\end{equation}
```

where $`(\ref{comp:i}) \land (\ref{comp:iiib}) \equiv C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\rightarrow`$; $`(\ref{comp:i}) \land (\ref{comp:ii}) \land (\ref{comp:iiia}) \equiv C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\leftarrow`$; $`(\ref{comp:i}) \land (\ref{comp:ivb}) \equiv C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\rightarrow`$; $`(\ref{comp:i}) \land (\ref{comp:iva}) \equiv C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\leftarrow`$; $`(\ref{comp:i}) \land (\ref{comp:vb}) \equiv C_{\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}}^\rightarrow`$; $`(\ref{comp:i}) \land (\ref{comp:va}) \equiv C_{\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}}^\leftarrow`$.

Users can choose the desired encoding of complete labellings, i.e. the formula $`\ensuremath{\Pi}_{\ensuremath{\Gamma}}`$, by specifying a sequence of $`6`$ Boolean values—$`0`$ for $`\bot`$ and $`1`$ for $`\top`$, corresponding to the sequence $`\ensuremath{\langle C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\rightarrow, C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\leftarrow, C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\rightarrow, C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\leftarrow, C_{\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}}^\rightarrow, C_{\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}}^\leftarrow \rangle}`$. For instance, the sequence $`101010`$ identifies $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\rightarrow\land C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\rightarrow\land C_{\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}}^\rightarrow`$. Incorrect configurations that do not correspond to encodings of complete labellings—e.g. $`000000`$—are discarded and the user receives an error message.

## SAT solvers

The second component of $`\mathsf{jArgSemSAT}`$ and $`\mathsf{ArgSemSAT}`$ is an np-oracle in the form of a SAT solver, whose efficiency can be very sensible to the chosen encoding(Cerutti, Dunne, et al. 2014). Following the experience of $`\mathsf{ArgSemSAT}`$, $`\mathsf{jArgSemSAT}`$ allows the user to choose any desired SAT solver—whose full path must be provided—that supports the DIMACS format, accepts a CNF from the STDIN, and returns a model to the STDOUT. For instance, $`\mathsf{jArgSemSAT}`$ can—as $`\mathsf{ArgSemSAT}`$ does—use GLUCOSE(Audemard and Simon 2014) as an external SAT solver.

In order to provide an off-the-shelf solver, $`\mathsf{jArgSemSAT}`$ also integrates as a library Sat4j(Le Berre and Parrain 2010). Sat4j[^8] is an open source library which allows Java programmers to access cross-platform SAT-based solvers. The Sat4j library project started in 2004 as an implementation in Java of the MiniSAT specification(Eén and Sörensson 2003). It has been developed with the spirit to keep the technology easily accessible to a newcomer. For instance, it allows the Java programmer to express constraints on objects and hides all the mapping to the various research community input formats from the user.

By default, $`\mathsf{jArgSemSAT}`$ utilises Sat4j with the encoding $`111100`$—equivalent to $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\leftrightarrow\land C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\leftrightarrow`$—that on average performs best on MiniSAT-based approaches(Cerutti, Dunne, et al. 2014).

## Filtering process

Computing grounded, stable and preferred labellings is then a question of implementing efficient filters of complete labellings (see Definition <a href="#def:semlab" data-reference-type="ref" data-reference="def:semlab">[def:semlab]</a>) that can be computed as a SAT assignment of a propositional formula $`\Pi_{\ensuremath{\Gamma}}`$ variables.

Stable labellings—i.e. complete labellings with no $`\ensuremath{\mathrm{\mathtt{undec}}}`$ arguments—are the solutions to the formula $`\Pi_{\ensuremath{\Gamma}}' := \Pi_{\ensuremath{\Gamma}} \land \bigwedge_{\ensuremath{\textrm{\textbf{a}}}\in \ensuremath{\mathcal{A}}} \lnot U_{\phi^{-1}(\ensuremath{\textrm{\textbf{a}}})}`$. Each time the SAT solver finds a solution $`\mathit{sol}`$, the formula $`\Pi_{\ensuremath{\Gamma}}'`$ is updated to $`\Pi_{\ensuremath{\Gamma}}' \land \lnot \mathit{sol}`$ and the SAT solver is called on $`\Pi_{\ensuremath{\Gamma}}'`$ in order to find an additional stable labelling. The process is iterated until the SAT solver returns no solution, thus enumerating all stable labellings.

Preferred extensions are computed as per Algorithm <a href="#algorithm:iterative-preferred-SAT" data-reference-type="ref" data-reference="algorithm:iterative-preferred-SAT">[algorithm:iterative-preferred-SAT]</a>, that is an—unpublished—evolution of the algorithm presented in previous work(Cerutti, Dunne, et al. 2014).

<div class="Algorithm">

<div class="algorithmic">

**Input:** $`\ensuremath{\Gamma}= \ensuremath{\langle \ensuremath{\mathcal{A}}_{}, \ensuremath{\mathcal{R}}_{} \rangle}`$ **Output:** $`E_p \subseteq \ensuremath{2^{\ensuremath{\mathcal{A}}}}`$ $`E_p~:=~\emptyset`$ $`\mathit{cnf}~:=~\ensuremath{\Pi}_{\ensuremath{\Gamma}} \land \bigvee_{\ensuremath{\textrm{\textbf{a}}}\in \ensuremath{\mathcal{A}}} I_{\phi^{-1}(\ensuremath{\textrm{\textbf{a}}})}`$ $`\mathit{cnfdf}~:=~\mathit{cnf}`$ $`\mathit{prefcand}~:=~\emptyset`$ $`\mathit{aCompl}~:=~\ensuremath{\mathit{SatS}}(\mathit{cnfdf})`$ $`\mathit{prefcand}~:=~\mathit{aCompl}`$ $`\displaystyle{\mathit{cnfdf}~:=~\mathit{cnfdf} \land \hspace{-1.5em} \bigwedge_{\ensuremath{\textrm{\textbf{a}}}\in \mbox{I-ARGS}(\mathit{aCompl})} \hspace{-2.5em} I_{\phi^{-1}(\ensuremath{\textrm{\textbf{a}}})} \land \bigwedge_{\ensuremath{\textrm{\textbf{a}}}\in \mbox{O-ARGS}(\mathit{aCompl})} \hspace{-2.5em} O_{\phi^{-1}(\ensuremath{\textrm{\textbf{a}}})} \land \bigvee_{\ensuremath{\textrm{\textbf{a}}}\in \mbox{U-ARGS}(\mathit{aCompl})} \hspace{-2.5em} I_{\phi^{-1}(\ensuremath{\textrm{\textbf{a}}})} }`$ $`\displaystyle{\mathit{cnf}~:=~\mathit{cnf} \land \bigvee_{\ensuremath{\textrm{\textbf{a}}}\in \ensuremath{\mathcal{A}}\setminus\mbox{I-ARGS}(\mathit{aCompl})} I_{\phi^{-1}(\ensuremath{\textrm{\textbf{a}}})}}`$ ($`\mathit{aCompl}~\neq~\varepsilon  \wedge  \mbox{U-ARGS}(\mathit{aCompl})~\neq~\emptyset`$) $`E_p~:=~E_p \cup \ensuremath{\{\mbox{I-ARGS}(\mathit{prefcand})\}}`$ $`\displaystyle{\mathit{cnf} ~:=~ \mathit{cnf} \land  \lnot \left( \bigwedge_{\ensuremath{\textrm{\textbf{a}}}\in \mbox{I-ARGS}(\mathit{prefcand})} \hspace{-2.5em} I_{\phi^{-1}(\ensuremath{\textrm{\textbf{a}}})} \land \bigwedge_{\ensuremath{\textrm{\textbf{a}}}\in \mbox{O-ARGS}(\mathit{prefcand})}  \hspace{-2.5em} O_{\phi^{-1}(\ensuremath{\textrm{\textbf{a}}})} \land \bigwedge_{\ensuremath{\textrm{\textbf{a}}}\in \mbox{U-ARGS}(\mathit{prefcand})} \hspace{-2.5em} U_{\phi^{-1}(\ensuremath{\textrm{\textbf{a}}})} \right)}`$ ($`\mathit{prefcand}~\neq~\emptyset`$) $`E_p = \ensuremath{\{\emptyset\}}`$ **return** $`E_p`$

</div>

</div>

Algorithm <a href="#algorithm:iterative-preferred-SAT" data-reference-type="ref" data-reference="algorithm:iterative-preferred-SAT">[algorithm:iterative-preferred-SAT]</a> consists of two nested loops. The external one—lines 5–22—iterates over a (sub)set of complete labellings to identify preferred labellings, while the internal one—lines 8–17—performs an optimisation procedure on a complete labelling to maximise the set of $`\ensuremath{\mathrm{\mathtt{in}}}`$-labelled arguments. Algorithm <a href="#algorithm:iterative-preferred-SAT" data-reference-type="ref" data-reference="algorithm:iterative-preferred-SAT">[algorithm:iterative-preferred-SAT]</a> uses four auxiliary functions. $`\ensuremath{\mathit{SatS}}`$ refers to a SAT solver able to prove unsatisfiability too: it accepts as input a CNF formula and returns a variable assignment satisfying the formula if it exists, $`\varepsilon`$ otherwise. $`\mbox{I-ARGS}`$ (resp. $`\mbox{O-ARGS}`$, $`\mbox{U-ARGS}`$) accepts as input a variable assignment concerning $`\mathcal{V}(\ensuremath{\Gamma})`$ and returns the corresponding set of arguments labelled as $`\ensuremath{\mathrm{\mathtt{in}}}`$ (resp. $`\ensuremath{\mathrm{\mathtt{out}}}`$, $`\ensuremath{\mathrm{\mathtt{undec}}}`$).

There are two variables that play a pivotal role in Algorithm <a href="#algorithm:iterative-preferred-SAT" data-reference-type="ref" data-reference="algorithm:iterative-preferred-SAT">[algorithm:iterative-preferred-SAT]</a>: $`\mathit{cnf}`$ and $`\mathit{cnfdf}`$. The former, $`\mathit{cnf}`$, keeps track of the complete labellings already visited, and thus affects both loops. The latter, $`\mathit{cnfdf}`$, keeps track of the search within the optimisation process, thus affecting the inner loop only.

At first, $`\mathit{cnf}`$ is initialised (l. 4) to $`\ensuremath{\Pi}_{\ensuremath{\Gamma}} \land \bigvee_{\ensuremath{\textrm{\textbf{a}}}\in \ensuremath{\mathcal{A}}} I_{\phi^{-1}(\ensuremath{\textrm{\textbf{a}}})}`$: $`\emptyset`$ is excluded since it is always admissible. At l. 6 $`\mathit{cnfdf}`$ is initialised to the value of $`\mathit{cnf}`$ and, after entering the inner loop, the SAT solver is called over $`\mathit{cnfdf}`$ returning a complete labelling $`\mathit{aCompl}`$ (l. 9). This is a candidate to become a preferred labelling until either (i) a “bigger” complete labelling containing $`\mathit{aCompl}`$ is found; or (ii) it is proven that there are no further complete labellings containing $`\mathit{aCompl}`$. To search for (i), at line 13 each $`\ensuremath{\mathrm{\mathtt{in}}}`$-labelled ($`\ensuremath{\mathrm{\mathtt{out}}}`$-labelled) argument in $`\mathit{aCompl}`$ is forced to be labelled $`\ensuremath{\mathrm{\mathtt{in}}}`$ ($`\ensuremath{\mathrm{\mathtt{out}}}`$) until a preferred labelling is found, and to guide future searches towards a strictly bigger labelling at least one more argument is enforced to be labelled $`\ensuremath{\mathrm{\mathtt{in}}}`$.

The inner loop is exited when either (i) $`\ensuremath{\mathit{SatS}}`$ returns no solution ($`\varepsilon`$); or (ii) $`\mbox{I-ARGS}(\mathit{aCompl}) \cup \mbox{O-ARGS}(\mathit{aCompl}) = \ensuremath{\mathcal{A}}`$. In the first case, the $`\mathit{prefcand}`$ preferred labelling candidate found at the previous iteration cannot be extended to a complete labelling including a greater set of $`\ensuremath{\mathrm{\mathtt{in}}}`$-labelled arguments, thus it is a preferred labelling[^9]. In the second case, this is due to the fact that there are no undecided arguments.

Once a preferred labelling is found, the set of preferred extensions is enriched (l. 19) with $`\mbox{I-ARGS}(\mathit{prefcand})`$ and $`\lnot \mathit{prefcand}`$ is added as a further constraint (line 20) within $`\mathit{cnf}`$ before executing the external loop once again.

The implemented procedure for computing the grounded labelling is analogous, with the difference that the set of $`\ensuremath{\mathrm{\mathtt{undec}}}`$-labelled arguments—instead of the set of $`\ensuremath{\mathrm{\mathtt{in}}}`$-labelled arguments—is maximised in the inner loop.

As per checking the credulous acceptance of an argument $`\ensuremath{\textrm{\textbf{x}}}`$ w.r.t. the:

- grounded semantics: $`\mathsf{jArgSemSAT}`$ checks whether $`\textrm{\textbf{x}}`$ is in the set of $`\ensuremath{\mathrm{\mathtt{in}}}`$-labelled arguments of the grounded labelling;

- stable semantics: $`\mathsf{jArgSemSAT}`$ checks whether there is a solution to the formula $`\Pi_{\ensuremath{\Gamma}}' \land I_{\phi^{-1}(\ensuremath{\textrm{\textbf{x}}})}`$;

- preferred semantics: $`\mathsf{jArgSemSAT}`$ checks whether there is a solution to $`\Pi_{\ensuremath{\Gamma}} \land I_{\phi^{-1}(\ensuremath{\textrm{\textbf{x}}})}`$, which implies that there is a maximum labelling—i.e. a preferred labelling—containing that argument.

As per checking the skeptical acceptance of an argument $`\ensuremath{\textrm{\textbf{x}}}`$ w.r.t. the:

- grounded semantics: since the grounded extension is unique, it is equivalent to check the credulous acceptance of $`\textrm{\textbf{x}}`$;

- stable semantics:

  1.  if there is a solution to the formula $`\Pi_{\ensuremath{\Gamma}}' \land O_{\phi^{-1}(\ensuremath{\textrm{\textbf{x}}})}`$ (equivalent to the question: does a stable labelling where $`\textrm{\textbf{x}}`$ is $`\ensuremath{\mathrm{\mathtt{out}}}`$ exist?) then $`\mathsf{jArgSemSAT}`$ returns False;

  2.  at this point, if there is a solution to the formula $`\Pi_{\ensuremath{\Gamma}}'`$ (i.e. there exists at least a stable extension), then $`\textrm{\textbf{x}}`$ belongs to the $`\ensuremath{\mathrm{\mathtt{in}}}`$-labelled sets for each stable labellings, and $`\mathsf{jArgSemSAT}`$ returns True (otherwise it returns False);

- preferred semantics: $`\mathsf{jArgSemSAT}`$ checks within Algorithm <a href="#algorithm:iterative-preferred-SAT" data-reference-type="ref" data-reference="algorithm:iterative-preferred-SAT">[algorithm:iterative-preferred-SAT]</a> whether $`\textrm{\textbf{x}}`$ is not in the set of $`\ensuremath{\mathrm{\mathtt{in}}}`$-labelled arguments of a found preferred labelling and returns False in this case. $`\mathsf{jArgSemSAT}`$ returns True otherwise.

# System design

$`\mathsf{jArgSemSAT}`$ is a mature application that now exists in four different versions:

1.  Stand-alone application: this guarantees compatibility with the <span class="sans-serif">Probo</span> interface for the International Competition on Computational Models of Argumentation (ICCMA)(Cerutti, Oren, et al. 2014);

2.  Dung-O-Matic (DoM)(Snaith et al. 2010) compatible library: this ensures compatibility for works already using DoM such as CISpaces(Toniolo et al. 2015);

3.  Tweety compatible library(Thimm 2014): we proudly support the Tweety project whose aim is to provide a general framework for implementing and testing knowledge representation formalisms;

4.  ArgTech (Bex et al. 2013) compatible web-service: we created a Tomcat web-service exporting $`\mathsf{jArgSemSAT}`$ with ArgTech-compatible RESTful interfaces.

$`\mathsf{jArgSemSAT}`$ is freely (MIT licence) available on SourceForge[^10] and as Maven projects directly accessible from the central repository[^11]. It is composed by two `jar` files and a `war` file.

`jArgSemSAT-VERSION.jar` provides both the stand-alone application compatible with the <span class="sans-serif">Probo</span> interface and the DoM compatible library: we chose not to distribute the library without the <span class="sans-serif">Probo</span> interface to facilitate future experiments also from different research groups and to improve the awareness in the community of the ICCMA competition.

<figure id="fig:uml">
<embed src="figures/uml.png" style="width:90.0%" />
<figcaption>UML diagram of the core components of jArgSemSAT</figcaption>
</figure>

Figure <a href="#fig:uml" data-reference-type="ref" data-reference="fig:uml">1</a> depicts the UML graph of the main classes included in the `net.sf.jargsemsat.jarsemsat.alg`, namely those implementing the algorithms for computing complete, grounded, preferred, stable, and semi–stable[^12] extensions. In particular, two methods are particularly important in `CompleteSemantics` class: `basicComplete` and `satlab`.

`basicComplete` computes—depending on the parameter `Encoding` passed to it—the propositional formula for complete labellings among all those introduced in Section <a href="#sec:prop-form-compl" data-reference-type="ref" data-reference="sec:prop-form-compl">3.1</a>. Instead, `satlab` is the method which deals with SAT solvers: it requires as input an object of type `SATFormulae`, an empty `Labelling` to store the result of the computation, and a `DungAF`.[^13] It returns `true` if a satisfiable assignment is found, `false` otherwise.

`jArgSemSATTweety-VERSION.jar` is a self-contained, Tweety-compatible, library: it includes `jArgSemSAT-VERSION.jar` and provides a Tweety-compatible interface.

`jArgSemSATWeb-VERSION.war` is a self-contained Tomcat[^14] web-service archive compatible with ArgTech[^15] specifications. This web-service is also available free-of-charge—with best effort SLA—at <http://cicero.cs.cf.ac.uk/jArgSemSATWeb/restapi/argtech/> . Its source code is also freely available.

## Stand-alone application

$`\mathsf{jArgSemSAT}`$ exports the same command line interface of $`\mathsf{ArgSemSAT}`$, which is a superset of the <span class="sans-serif">Probo</span> interface. In addition to the options discussed in previous work(Cerutti, Oren, et al. 2014), $`\mathsf{jArgSemSAT}`$ allows the user to choose (1) the SAT solver to be used—Sat4j is the default; and (2) the encoding to use—111100, equivalent to $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\leftrightarrow\land C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\leftrightarrow`$, is the default.

## Dung-O-Matic (DoM) compatible library

$`\mathsf{jArgSemSAT}`$ exports methods whose signature are compatible with Dung-O-Matic(Snaith et al. 2010): those methods encapsulate the code for calling $`\mathsf{jArgSemSAT}`$ with the default configurations, and on data-structures that reside on memory instead on a file.

Therefore, the following snippet code:

    Vector<String> args 
                 = new Vector<String>();
    args.add("a");
    args.add("b");
    Vector<String []> atts 
                 = new Vector<String []>();
    atts.add(new String []{"a", "b"});
    new DungAF(args, atts).getStableExts();

is valid if either DoM or $`\mathsf{jArgSemSAT}`$ library is imported.

## Tweety compatible library

Tweety libraries(Thimm 2014) implement abstract argumentation reasoning procedures in the package `net.sf.tweety.arg.dung`. For instance, Figure <a href="#lst:tweetyAAF" data-reference-type="ref" data-reference="lst:tweetyAAF">2</a> depicts a simple piece of code for creating a Dung’s argumentation framework with two arguments, $`\textrm{\textbf{a}}`$, and $`\textrm{\textbf{b}}`$, where $`\textrm{\textbf{a}}`$ attacks $`\textrm{\textbf{b}}`$, and for enumerating its preferred extensions using the Tweety libraries.

<figure id="lst:tweetyAAF" data-latex-placement="t">
<div class="sourceCode" id="cb1" data-language="java" data-frame="single" data-basicstyle="\ttfamily"><pre class="sourceCode java"><code class="sourceCode java"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a>DungTheory at <span class="op">=</span> <span class="kw">new</span> <span class="fu">DungTheory</span><span class="op">();</span></span>
<span id="cb1-2"><a href="#cb1-2" aria-hidden="true" tabindex="-1"></a>    at<span class="op">.</span><span class="fu">add</span><span class="op">(</span><span class="kw">new</span> <span class="fu">Argument</span><span class="op">(</span><span class="st">&quot;a&quot;</span><span class="op">));</span></span>
<span id="cb1-3"><a href="#cb1-3" aria-hidden="true" tabindex="-1"></a>    at<span class="op">.</span><span class="fu">add</span><span class="op">(</span><span class="kw">new</span> <span class="fu">Argument</span><span class="op">(</span><span class="st">&quot;b&quot;</span><span class="op">));</span></span>
<span id="cb1-4"><a href="#cb1-4" aria-hidden="true" tabindex="-1"></a>    at<span class="op">.</span><span class="fu">add</span><span class="op">(</span><span class="kw">new</span> <span class="fu">Attack</span><span class="op">(</span>a<span class="op">,</span>b<span class="op">));</span></span>
<span id="cb1-5"><a href="#cb1-5" aria-hidden="true" tabindex="-1"></a>    PreferredReasoner r <span class="op">=</span> <span class="kw">new</span> <span class="fu">PreferredReasoner</span><span class="op">(</span>at<span class="op">);</span></span>
<span id="cb1-6"><a href="#cb1-6" aria-hidden="true" tabindex="-1"></a>    <span class="bu">System</span><span class="op">.</span><span class="fu">out</span><span class="op">.</span><span class="fu">println</span><span class="op">(</span>r<span class="op">.</span><span class="fu">getExtensions</span><span class="op">());</span></span></code></pre></div>
<figcaption>Creating a simple Dung’s Argumentation Framework using Tweety libraries and enumerating its preferred extensions.</figcaption>
</figure>

In order to guarantee the full compatibility with the Tweety libraries(Thimm 2014), and to reduce the burden on programmers already using them, `jArgSemSATTweety` extends the `net.sf.tweety.arg.dung.GroundReasoner`, `net.sf.tweety.arg.dung.PreferredReasoner`, and `net.sf.tweety.arg.dung.StableReasoner`, overriding only the method `computeExtensions` in each of them. Therefore, by importing `jArgSemSATTweety` and using `net.sf.jargsemsat.jArgSemSATTweety.PreferredReasoner` instead of `net.sf.tweety.arg.dung.PreferredReasoner`, the software will automatically use Algorithm <a href="#algorithm:iterative-preferred-SAT" data-reference-type="ref" data-reference="algorithm:iterative-preferred-SAT">[algorithm:iterative-preferred-SAT]</a> for enumerating preferred extensions. As for the DoM compatible library, $`\mathsf{jArgSemSAT}`$ uses the default configurations only.

## ArgTech compatible web-service

As presented in <http://ws.arg.tech/>, the ArgTech web-service solver(Bex et al. 2013) for abstract argumentation problems requires a POST message with the following fields:

- `arguments`, type String Array, e.g. `["A","B", "Arg_1"]`;

- `attacks`, type String Array, e.g. `["(A,B)", "(B,Arg_1)"]`;

- `semantics`, type String, one of `grounded`, `preferred`, `stable`, `semistable`[^16].

For instance, the following JSon structure

    {"arguments":["a","b"],
     "attacks":["(a,b)"],
     "semantics":"stable"}

is a valid POST request for `jArgSemSATWeb`. $`\mathsf{jArgSemSAT}`$ is then invoked with the default configurations only.

# Evaluation

In this section, we present the result of a large experimental analysis comparing the performance of $`\mathsf{jArgSemSAT}`$ with respect to $`\mathsf{ArgSemSAT}`$(Cerutti, Giacomin, et al. 2014), Dung-o-Matic(Snaith et al. 2010) and top ICCMA2015 solvers of tracks related to preferred and stable semantics: namely, ASPARTIX-D(Gaggl and Manthey 2015), Cegartix(Dvorák et al. 2012), CoQuiAAS(Lagniez et al. 2015), and LabSATSolver(Beierle et al. 2015). To complete the picture, we also include an analysis on complete extensions in <a href="#sec:exper-eval-compl" data-reference-type="ref" data-reference="sec:exper-eval-compl">7</a>.

The aim of this section is to provide a good overview of the performance gap between the Java-based proposed system and the more efficient C++ implementations commonly exploited in competitions and academic studies. Moreover, the comparison with Dung-o-Matic (hereinafter DoM), helps to compare the performance of $`\mathsf{jArgSemSAT}`$ with a Java-based tool that is currently exploited in research-grade prototypes such as those presented in Refs. . Among those, CISpaces(Toniolo et al. 2015) is now under analysis for transitioning into commercial products.

## Experimental Setup

The experiments were performed on a cluster with computing nodes equipped with 2.4 Ghz Dual Core AMD Opteron<sup>TM</sup> processors, 4 GB of RAM and Linux operating system. A cutoff of 600 seconds (10 minutes) —as in ICCMA2015— was imposed for solving each problem on a single $`AF`$.

$`\mathsf{jArgSemSAT}`$ can exploit any SAT solver that supports the DIMACS format. In the current version, it comes with the Java-based SAT solver Sat4j(Le Berre and Parrain 2010) integrated. This guarantees the maximum portability of the proposed system, and minimises the overhead due to external system calls. Therefore, Sat4j is the SAT solver used by $`\mathsf{jArgSemSAT}`$ in this experimental analysis, unless differently specified. For the solvers selected according to their ICCMA2015 performance, the latest available version has been considered in this analysis[^17]. DoM has been provided with a <span class="sans-serif">Probo</span> compatible command line interface by reusing part of the code wrote for $`\mathsf{jArgSemSAT}`$. For each solver we recorded the overall result: success, crashed, timed-out or ran out of memory.

Experiments have been conducted on the ICCMA2015 benchmark, which is a set of 192 randomly generated $`AF`$s. They have been generated considering three different graph models, in order to provide different levels of complexity. More details can be found on the ICCMA website. Here we considered credulous acceptance $`\mathsf{DC}`$-$`\sigma`$, skeptical acceptance $`\mathsf{DS}`$-$`\sigma`$ and extensions enumeration $`\mathsf{EE}`$-$`\sigma`$ problems for $`\sigma \in \ensuremath{\{\mbox{stable}, \mbox{preferred}\}}`$, as they are the most computationally difficult problems among those included in the competition.

Performance are measured in terms of IPC score and Penalised Average Runtime. The IPC score, borrowed from the planning community[^18], is defined as follows. For each $`AF`$, each system gets a score of $`1/(1 + \log_{10}(T/T^*))`$, where $`T`$ is its execution time and $`T^*`$ the best execution time among the compared systems, or a score of 0 if it fails in that case. Runtimes below 1.0 sec get by default the maximal score of 1.

The Penalised Average Runtime (PAR score) is a real number which counts (i) runs that fail to solve the considered problem as ten times the cutoff time (PAR10) and (ii) runs that succeed as the actual runtime. PAR scores are commonly used in automated algorithm configuration, algorithm selection, and portfolio construction(Hoos 2012) because using them allows runtime to be considered while still placing a strong emphasis on high instance set coverage.

## Comparison with the State of the Art of Abstract Argumentation Solvers

<table>
<thead>
<tr>
<th colspan="5" style="text-align: center;"><strong>DC-PR</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span><strong>Solver</strong></span></td>
<td style="text-align: left;"><span><strong>ICCMA15 Rank</strong></span></td>
<td style="text-align: center;"><span><strong>IPC score</strong></span></td>
<td style="text-align: center;"><span><strong>PAR10</strong></span></td>
<td style="text-align: center;"><span><strong>% Success</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">ArgSemSAT</td>
<td style="text-align: left;">1</td>
<td style="text-align: center;">164.7</td>
<td style="text-align: center;">3.2</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;">LabSATSolver</td>
<td style="text-align: left;">2</td>
<td style="text-align: center;">167.9</td>
<td style="text-align: center;">3.4</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝗃</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝗋</mi><mi mathvariant="sans-serif">𝗀</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖾</mi><mi mathvariant="sans-serif">𝗆</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝖳</mi></mrow><annotation encoding="application/x-tex">\mathsf{jArgSemSAT}</annotation></semantics></math></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">135.4</td>
<td style="text-align: center;">30.7</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;">CoQuiAAS</td>
<td style="text-align: left;">3</td>
<td style="text-align: center;">186.4</td>
<td style="text-align: center;">63.6</td>
<td style="text-align: center;">98.9</td>
</tr>
<tr>
<td colspan="5" style="text-align: center;"><strong>DS-PR</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span><strong>Solver</strong></span></td>
<td style="text-align: left;"><span><strong>ICCMA15 Rank</strong></span></td>
<td style="text-align: center;"><span><strong>IPC score</strong></span></td>
<td style="text-align: center;"><span><strong>PAR10</strong></span></td>
<td style="text-align: center;"><span><strong>% Success</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">ArgSemSAT</td>
<td style="text-align: left;">1</td>
<td style="text-align: center;">171.2</td>
<td style="text-align: center;">5.9</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;">Cegartix</td>
<td style="text-align: left;">2</td>
<td style="text-align: center;">161.2</td>
<td style="text-align: center;">7.9</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;">LabSATSolver</td>
<td style="text-align: left;">3</td>
<td style="text-align: center;">171.0</td>
<td style="text-align: center;">12.6</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝗃</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝗋</mi><mi mathvariant="sans-serif">𝗀</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖾</mi><mi mathvariant="sans-serif">𝗆</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝖳</mi></mrow><annotation encoding="application/x-tex">\mathsf{jArgSemSAT}</annotation></semantics></math></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">136.9</td>
<td style="text-align: center;">40.4</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td colspan="5" style="text-align: center;"><strong>EE-PR</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span><strong>Solver</strong></span></td>
<td style="text-align: left;"><span><strong>ICCMA15 Rank</strong></span></td>
<td style="text-align: center;"><span><strong>IPC score</strong></span></td>
<td style="text-align: center;"><span><strong>PAR10</strong></span></td>
<td style="text-align: center;"><span><strong>% Success</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">Cegartix</td>
<td style="text-align: left;">1</td>
<td style="text-align: center;">157.8</td>
<td style="text-align: center;">15.2</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;">ArgSemSAT</td>
<td style="text-align: left;">2</td>
<td style="text-align: center;">147.7</td>
<td style="text-align: center;">66.1</td>
<td style="text-align: center;">99.5</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝗃</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝗋</mi><mi mathvariant="sans-serif">𝗀</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖾</mi><mi mathvariant="sans-serif">𝗆</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝖳</mi></mrow><annotation encoding="application/x-tex">\mathsf{jArgSemSAT}</annotation></semantics></math></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">122.7</td>
<td style="text-align: center;">194.2</td>
<td style="text-align: center;">97.9</td>
</tr>
<tr>
<td style="text-align: left;">CoQuiAAS</td>
<td style="text-align: left;">3</td>
<td style="text-align: center;">172.9</td>
<td style="text-align: center;">218.2</td>
<td style="text-align: center;">96.9</td>
</tr>
</tbody>
</table>

This set of experiments focuses on assessing the performance gap between the proposed $`\mathsf{jArgSemSAT}`$, $`\mathsf{ArgSemSAT}`$ and the top three solvers of the ICCMA2015 stable and preferred semantics tracks.

Table <a href="#tab:cfriccmapr" data-reference-type="ref" data-reference="tab:cfriccmapr">[tab:cfriccmapr]</a> shows the results, in terms of IPC score, PAR10 and percentage of successfully analysed frameworks, of the performed comparison on the preferred semantics tracks. Results of stable semantics tracks are reported in Table <a href="#tab:cfriccmast" data-reference-type="ref" data-reference="tab:cfriccmast">[tab:cfriccmast]</a>.

According to results shown in Table <a href="#tab:cfriccmapr" data-reference-type="ref" data-reference="tab:cfriccmapr">[tab:cfriccmapr]</a> and Table <a href="#tab:cfriccmast" data-reference-type="ref" data-reference="tab:cfriccmast">[tab:cfriccmast]</a>, we can safely state that $`\mathsf{jArgSemSAT}`$ is an off-the-shelf and ready-to-use efficient solver for computationally complex abstract argumentation problems. In terms of $`AF`$s successfully analysed, $`\mathsf{jArgSemSAT}`$ shows performance that are very similar to $`\mathsf{ArgSemSAT}`$ and to the winner of the considered tracks, though it is slower according to PAR10 and IPC score. Tables <a href="#tab:cfriccmapr" data-reference-type="ref" data-reference="tab:cfriccmapr">[tab:cfriccmapr]</a> and <a href="#tab:cfriccmast" data-reference-type="ref" data-reference="tab:cfriccmast">[tab:cfriccmast]</a> also allow one to identify the performance gain given by the C++ implementation. Admittedly, $`\mathsf{ArgSemSAT}`$ is faster than $`\mathsf{jArgSemSAT}`$; however, the performance gap is not critical.

<table>
<thead>
<tr>
<th colspan="5" style="text-align: center;"><strong>DC-ST</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span><strong>Solver</strong></span></td>
<td style="text-align: left;"><span><strong>ICCMA15 Rank</strong></span></td>
<td style="text-align: center;"><span><strong>IPC score</strong></span></td>
<td style="text-align: center;"><span><strong>PAR10</strong></span></td>
<td style="text-align: center;"><span><strong>% Success</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">ASPARTIX-D</td>
<td style="text-align: left;">1</td>
<td style="text-align: center;">183.2</td>
<td style="text-align: center;">1.7</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;">LabSATSolver</td>
<td style="text-align: left;">3</td>
<td style="text-align: center;">186.7</td>
<td style="text-align: center;">1.7</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;">ArgSemSAT</td>
<td style="text-align: left;">2</td>
<td style="text-align: center;">172.5</td>
<td style="text-align: center;">2.7</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝗃</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝗋</mi><mi mathvariant="sans-serif">𝗀</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖾</mi><mi mathvariant="sans-serif">𝗆</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝖳</mi></mrow><annotation encoding="application/x-tex">\mathsf{jArgSemSAT}</annotation></semantics></math></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">138.1</td>
<td style="text-align: center;">30.3</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td colspan="5" style="text-align: center;"><strong>DS-ST</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span><strong>Solver</strong></span></td>
<td style="text-align: left;"><span><strong>ICCMA15 Rank</strong></span></td>
<td style="text-align: center;"><span><strong>IPC score</strong></span></td>
<td style="text-align: center;"><span><strong>PAR10</strong></span></td>
<td style="text-align: center;"><span><strong>% Success</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">ASPARTIX-D</td>
<td style="text-align: left;">1</td>
<td style="text-align: center;">173.3</td>
<td style="text-align: center;">2.6</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;">ArgSemSAT</td>
<td style="text-align: left;">7</td>
<td style="text-align: center;">150.8</td>
<td style="text-align: center;">11.2</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;">LabSATSolver</td>
<td style="text-align: left;">2</td>
<td style="text-align: center;">138.0</td>
<td style="text-align: center;">18.6</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝗃</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝗋</mi><mi mathvariant="sans-serif">𝗀</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖾</mi><mi mathvariant="sans-serif">𝗆</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝖳</mi></mrow><annotation encoding="application/x-tex">\mathsf{jArgSemSAT}</annotation></semantics></math></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">125.1</td>
<td style="text-align: center;">42.0</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;">CoQuiAAS</td>
<td style="text-align: left;">3</td>
<td style="text-align: center;">180.2</td>
<td style="text-align: center;">65.7</td>
<td style="text-align: center;">99.0</td>
</tr>
<tr>
<td colspan="5" style="text-align: center;"><strong>EE-ST</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span><strong>Solver</strong></span></td>
<td style="text-align: left;"><span><strong>ICCMA15 Rank</strong></span></td>
<td style="text-align: center;"><span><strong>IPC score</strong></span></td>
<td style="text-align: center;"><span><strong>PAR10</strong></span></td>
<td style="text-align: center;"><span><strong>% Success</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">ASPARTIX-D</td>
<td style="text-align: left;">1</td>
<td style="text-align: center;">172.6</td>
<td style="text-align: center;">5.4</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;">ArgSemSAT</td>
<td style="text-align: left;">2</td>
<td style="text-align: center;">144.7</td>
<td style="text-align: center;">51.3</td>
<td style="text-align: center;">99.5</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝗃</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝗋</mi><mi mathvariant="sans-serif">𝗀</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖾</mi><mi mathvariant="sans-serif">𝗆</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝖳</mi></mrow><annotation encoding="application/x-tex">\mathsf{jArgSemSAT}</annotation></semantics></math></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">122.9</td>
<td style="text-align: center;">82.9</td>
<td style="text-align: center;">99.5</td>
</tr>
<tr>
<td style="text-align: left;">CoQuiAAS</td>
<td style="text-align: left;">3</td>
<td style="text-align: center;">184.1</td>
<td style="text-align: center;">135.0</td>
<td style="text-align: center;">97.9</td>
</tr>
</tbody>
</table>

According to the results shown in Tables <a href="#tab:cfriccmapr" data-reference-type="ref" data-reference="tab:cfriccmapr">[tab:cfriccmapr]</a> and <a href="#tab:cfriccmast" data-reference-type="ref" data-reference="tab:cfriccmast">[tab:cfriccmast]</a>, $`\mathsf{jArgSemSAT}`$ is comparable with the state of the art of solvers for abstract argumentation problems. Only in the $`\mathsf{DC}`$-$`ST`$ and $`\mathsf{DS}`$-$`PR`$ tracks $`\mathsf{jArgSemSAT}`$ is not among the best three considered solvers.

## Comparison with the State of the Art of Off-the-Shelf Solvers

This analysis aims at comparing $`\mathsf{jArgSemSAT}`$ with the only available Java-based, off-the-shelf solver DoM.

<table>
<tbody>
<tr>
<td style="text-align: left;"><span><strong>Track</strong></span></td>
<td colspan="2" style="text-align: center;"><strong>IPC score (192.0)</strong></td>
<td colspan="2" style="text-align: center;"><strong>PAR10</strong></td>
<td colspan="2" style="text-align: center;"><strong>% Success</strong></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: center;">jArg</td>
<td style="text-align: center;">DoM</td>
<td style="text-align: center;">jArg</td>
<td style="text-align: center;">DoM</td>
<td style="text-align: center;">jArg</td>
<td style="text-align: center;">DoM</td>
</tr>
<tr>
<td style="text-align: left;">DC-PR</td>
<td style="text-align: center;">192.0</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">30.7</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">–</td>
</tr>
<tr>
<td style="text-align: left;">DS-PR</td>
<td style="text-align: center;">192.0</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">40.4</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">–</td>
</tr>
<tr>
<td style="text-align: left;">EE-PR</td>
<td style="text-align: center;">187.7</td>
<td style="text-align: center;">31.5</td>
<td style="text-align: center;">194.2</td>
<td style="text-align: center;">4332.1</td>
<td style="text-align: center;">97.9</td>
<td style="text-align: center;">28.1</td>
</tr>
<tr>
<td style="text-align: left;"><span><strong>Track</strong></span></td>
<td colspan="2" style="text-align: center;"><strong>IPC score (192.0)</strong></td>
<td colspan="2" style="text-align: center;"><strong>PAR10</strong></td>
<td colspan="2" style="text-align: center;"><strong>% Success</strong></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: center;">jArg</td>
<td style="text-align: center;">DoM</td>
<td style="text-align: center;">jArg</td>
<td style="text-align: center;">DoM</td>
<td style="text-align: center;">jArg</td>
<td style="text-align: center;">DoM</td>
</tr>
<tr>
<td style="text-align: left;">DC-ST</td>
<td style="text-align: center;">192.0</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">30.3</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">–</td>
</tr>
<tr>
<td style="text-align: left;">DS-ST</td>
<td style="text-align: center;">192.0</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">41.9</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">–</td>
</tr>
<tr>
<td style="text-align: left;">EE-ST</td>
<td style="text-align: center;">190.0</td>
<td style="text-align: center;">31.6</td>
<td style="text-align: center;">82.9</td>
<td style="text-align: center;">4331.6</td>
<td style="text-align: center;">99.5</td>
<td style="text-align: center;">28.1</td>
</tr>
</tbody>
</table>

Compared to the existing off-the-shelf implementation, DoM, $`\mathsf{jArgSemSAT}`$ statistically significantly outperforms[^19] DoM in both considered $`\mathsf{EE}`$-$`\sigma`$ problems in terms of runtime (WSRT, $`p < 0.05`$), cf. Table <a href="#tab:cfrdom" data-reference-type="ref" data-reference="tab:cfrdom">[tab:cfrdom]</a>. It is also noticeable the fact that DoM is able to successfully analyse a small number of benchmark $`AF`$s. Interestingly, we observed that DoM is the only system—among considered—that does not show a statistically significant difference (WSRT, $`p = 0.90`$) in the CPU-time required for enumerating stable and preferred extensions of a given $`AF`$. Moreover, it is worth noting that DoM demonstrated to be very sensitive to the structure of the $`AF`$s to solve. Specifically, it did not solve—with respect to the considered enumeration problems—any of the graphs generated by using the “GroundedGenerator”. Such graphs are characterised by a very large grounded extension and a large number of nodes.

## Importance of the SAT Solver

<table>
<tbody>
<tr>
<td style="text-align: left;"></td>
<td colspan="2" style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝗃</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝗋</mi><mi mathvariant="sans-serif">𝗀</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖾</mi><mi mathvariant="sans-serif">𝗆</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝖳</mi></mrow><annotation encoding="application/x-tex">\mathsf{jArgSemSAT}</annotation></semantics></math> </td>
<td style="text-align: center;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝗋</mi><mi mathvariant="sans-serif">𝗀</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖾</mi><mi mathvariant="sans-serif">𝗆</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝖳</mi></mrow><annotation encoding="application/x-tex">\mathsf{ArgSemSAT}</annotation></semantics></math> </td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: center;">  Sat4j  </td>
<td style="text-align: center;">glucose3.0</td>
<td style="text-align: center;">     </td>
</tr>
<tr>
<td style="text-align: left;">IPC score</td>
<td style="text-align: center;"><span><strong>151.2</strong></span></td>
<td style="text-align: center;">146.0</td>
<td style="text-align: center;">184.4</td>
</tr>
<tr>
<td style="text-align: left;">% success</td>
<td style="text-align: center;">97.9</td>
<td style="text-align: center;"><span><strong>99.5</strong></span></td>
<td style="text-align: center;">99.5</td>
</tr>
<tr>
<td style="text-align: left;">% best</td>
<td style="text-align: center;"><span><strong>13.5</strong></span></td>
<td style="text-align: center;">9.9</td>
<td style="text-align: center;">65.6</td>
</tr>
<tr>
<td style="text-align: left;">PAR10</td>
<td style="text-align: center;">194.2</td>
<td style="text-align: center;"><span><strong>81.7</strong></span></td>
<td style="text-align: center;">66.1</td>
</tr>
</tbody>
</table>

This analysis investigates the impact of different SAT solvers on the performance of $`\mathsf{jArgSemSAT}`$. Specifically, we considered the Java-based SAT solver Sat4j—which guarantees high portability and easy usage— and glucose3.0(Audemard and Simon 2014) that is written in C++. It should be noted that Sat4j can keep the learned constraints between two satisfiability checks, in order to exploit the gained knowledge in subsequent calls on very similar CNFs. For the sake of modularity, and for providing a more objective comparison, this feature is not exploited in the $`\mathsf{jArgSemSAT}`$ framework.

We are aware that the exploitation of a C++ software can pose some strong portability issues, mainly due to compilers and libraries, but C++ solvers are generally believed to be faster than corresponding Java-based systems. Therefore, here we are interested in measuring such performance gap, in order to make $`\mathsf{jArgSemSAT}`$ users aware of the importance of the solver. However, it should be noted that Sat4j has been included in the overall $`\mathsf{jArgSemSAT}`$ framework, while glucose3.0 has to be executed through PIPE communication system among processes.

For stressing the importance of SAT solvers, thus obtaining a better understanding of their impact on $`\mathsf{jArgSemSAT}`$ performance, we considered the empirically most computationally expensive tasks. According to the results shown in Table <a href="#tab:cfriccmapr" data-reference-type="ref" data-reference="tab:cfriccmapr">[tab:cfriccmapr]</a> and Table <a href="#tab:cfriccmast" data-reference-type="ref" data-reference="tab:cfriccmast">[tab:cfriccmast]</a>, the problem of enumerating the preferred extensions (EE-PR) of a given $`AF`$ requires the largest amount of CPU-time. This can be easily derived by the PAR10 scores and the percentage of successfully analysed $`AF`$s by the considered solvers.

Table <a href="#tab:cfrEEPR" data-reference-type="ref" data-reference="tab:cfrEEPR">[tab:cfrEEPR]</a> shows the results of the comparison between $`\mathsf{jArgSemSAT}`$ exploiting the Java-based Sat4j solver and $`\mathsf{jArgSemSAT}`$ using the C++ glucose3.0 SAT solver. For the sake of comparison, also the performance of the $`\mathsf{ArgSemSAT}`$ system are shown. Interestingly, results shown in Table <a href="#tab:cfrEEPR" data-reference-type="ref" data-reference="tab:cfrEEPR">[tab:cfrEEPR]</a> seem to indicate that the use of glucose3.0 does not provide a remarkable performance improvement. In particular, the exploitation of the external C++ solver has a detrimental effect on the performance of $`\mathsf{jArgSemSAT}`$ in terms of IPC score and number of times the approach has been the fastest. However, when a closer look to the observed performance is taken, an interesting pattern emerges. Surprisingly, the performance of considered SAT solvers are not directly related to the number of preferred extensions, i.e. there is no direct relation between the number of times the solver is called by $`\mathsf{jArgSemSAT}`$ and the runtime. Furthermore, Sat4j improves the performance of $`\mathsf{jArgSemSAT}`$ on $`AF`$s that can be solved in less than—approximately—50 CPU-time seconds; on more complex $`AF`$s, the use of glucose3.0 is usually beneficial. Mainly because of that, the Wilcoxon test indicates that the performance of the compared systems are significantly different (WSRT, $`p = 0.01`$). The ability of glucose3.0 to handle empirically complex $`AF`$s, is confirmed by the fact that the use of glucose3.0 allows $`\mathsf{jArgSemSAT}`$ to solve, within the given time, a few more $`AF`$s from the considered ICCMA2015 benchmark.

# Conclusion

In this paper we present $`\mathsf{jArgSemSAT}`$, an efficient off-the-shelf solver for abstract argumentation problems. In the previous sections we give evidence of how $`\mathsf{jArgSemSAT}`$ not only is compatible with the current off-the-shelf solver, namely Dung-O-Matic(Snaith et al. 2010), and with the Tweety libraries(Thimm 2014); not only exists in a web-service version compatible with ArgTech technologies(Bex et al. 2013)—and we made it freely available at <http://cicero.cs.cf.ac.uk/jArgSemSATWeb/restapi/argtech/>—; but it is among the best solvers in particular for most of the tracks of the ICCMA2015 competition associated to the two semantics with highest computational complexity, namely stable and preferred semantics. As discussed in Section <a href="#sec:import-sat-solv" data-reference-type="ref" data-reference="sec:import-sat-solv">5.4</a>, the choice of the oracle can significantly impact the performance of a solver. This is true not only for the proposed $`\mathsf{jArgSemSAT}`$ solver, but also for competitors. Indeed, as noticed by one of the reviewers, it would be interesting how other systems such as CoQuiAAS would perform with a more powerful MSS enumerator, such as the one proposed in Ref. .

Currently, $`\mathsf{jArgSemSAT}`$ is used within CISpaces(Toniolo et al. 2015) that has been our main use-case. CISpaces (Collaborative Intelligence Spaces) is a tool mostly written in Java—only the GUI is written in Python—to help analysts in acquiring, evaluating and interpreting information. Indeed, the aim of intelligence analysis is to make sense of information that is often conflicting or incomplete, and to weigh competing hypotheses that may explain a situation. This imposes a high cognitive load on analysts, and there are few automated tools to aid them in their task. CISpaces assists analysts in reasoning with different types of evidence: analysts are supported in structuring evidence using argumentation schemes, and in identifying plausible hypotheses via the computation of preferred extensions.

By adopting $`\mathsf{jArgSemSAT}`$, CISpaces now computes the preferred extensions of average analysis almost instantaneously: before, using Dung-O-Matic, it required 60 seconds or more. This was becoming a serious impediment to the adoption of CISpaces for training new analysts—its main goal—and it was listed as one of the improvements needed to be addressed before moving the project towards a commercial transition. After the excellent performance of $`\mathsf{ArgSemSAT}`$ at ICCMA2015, we decided to re-code it in Java to ease the integration. This also satisfied the other requirement to make it available as a replacement for Dung-O-Matic and integrate it within the Tweety libraries—both written in Java. Finally, it also greatly simplified the task of producing a web-service interface.

Moreover, $`\mathsf{jArgSemSAT}`$ allows CISpaces to use its probabilistic argumentation engine in real analysis. Indeed, CIspaces includes a probabilistic argumentation engine(Li et al. 2012; Li 2015) that heavily resides on preferred extensions computed on probabilistic manipulation of $`AF`$s. Therefore, the preferred extension enumeration solver needs to be invoked an exponential number of times.

As discussed in Section 3.3 of Li’s work(Li 2015), when an argumentation framework is analysed from a probabilistic standpoint, it is necessary to know the semantics extensions of all the possible combinations of sub-graphs. Therefore, for a simple argumentation framework with two arguments $`\textrm{\textbf{a}}`$, and $`\textrm{\textbf{b}}`$, this requires to enumerate the semantics extensions of the frameworks: $`\ensuremath{\langle \emptyset, \emptyset \rangle}`$, $`\ensuremath{\langle \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}\}}, \emptyset \rangle}`$, $`\ensuremath{\langle \ensuremath{\{\ensuremath{\textrm{\textbf{b}}}\}}, \emptyset \rangle}`$, $`\ensuremath{\langle \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}}\}}, \emptyset \rangle}`$, $`\ensuremath{\langle \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}}\}}, \ensuremath{\{\ensuremath{\langle \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}} \rangle}\}} \rangle}`$, $`\ensuremath{\langle \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}}\}}, \ensuremath{\{\ensuremath{\langle \ensuremath{\textrm{\textbf{b}}}, \ensuremath{\textrm{\textbf{a}}} \rangle}\}} \rangle}`$, $`\ensuremath{\langle \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}}\}}, \ensuremath{\{\ensuremath{\langle \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}} \rangle}, \ensuremath{\langle \ensuremath{\textrm{\textbf{b}}}, \ensuremath{\textrm{\textbf{a}}} \rangle}\}} \rangle}`$, $`\ensuremath{\langle \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}\}}, \ensuremath{\{\ensuremath{\langle \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{a}}} \rangle}\}} \rangle}`$, $`\ensuremath{\langle \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}}\}}, \ensuremath{\{\ensuremath{\langle \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{a}}} \rangle}\}} \rangle}`$, $`\ensuremath{\langle \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}}\}}, \ensuremath{\{\ensuremath{\langle \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{a}}} \rangle}, \ensuremath{\langle \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}} \rangle}\}} \rangle}`$, $`\ensuremath{\langle \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}}\}}, \ensuremath{\{\ensuremath{\langle \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{a}}} \rangle}, \ensuremath{\langle \ensuremath{\textrm{\textbf{b}}}, \ensuremath{\textrm{\textbf{a}}} \rangle}\}} \rangle}`$, $`\ensuremath{\langle \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}}\}}, \ensuremath{\{\ensuremath{\langle \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{a}}} \rangle}, \ensuremath{\langle \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}} \rangle}, \ensuremath{\langle \ensuremath{\textrm{\textbf{b}}}, \ensuremath{\textrm{\textbf{a}}} \rangle}\}} \rangle}`$, $`\ensuremath{\langle \ensuremath{\{\ensuremath{\textrm{\textbf{b}}}\}}, \ensuremath{\{\ensuremath{\langle \ensuremath{\textrm{\textbf{b}}}, \ensuremath{\textrm{\textbf{b}}} \rangle}\}} \rangle}`$, $`\ensuremath{\langle \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}}\}}, \ensuremath{\{\ensuremath{\langle \ensuremath{\textrm{\textbf{b}}}, \ensuremath{\textrm{\textbf{b}}} \rangle}\}} \rangle}`$, $`\ensuremath{\langle \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}}\}}, \ensuremath{\{\ensuremath{\langle \ensuremath{\textrm{\textbf{b}}}, \ensuremath{\textrm{\textbf{b}}} \rangle}, \ensuremath{\langle \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}} \rangle}\}} \rangle}`$, $`\ensuremath{\langle \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}}\}}, \ensuremath{\{\ensuremath{\langle \ensuremath{\textrm{\textbf{b}}}, \ensuremath{\textrm{\textbf{b}}} \rangle}, \ensuremath{\langle \ensuremath{\textrm{\textbf{b}}}, \ensuremath{\textrm{\textbf{a}}} \rangle}\}} \rangle}`$, $`\ensuremath{\langle \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}}\}}, \ensuremath{\{\ensuremath{\langle \ensuremath{\textrm{\textbf{b}}}, \ensuremath{\textrm{\textbf{b}}} \rangle}, \ensuremath{\langle \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}} \rangle}, \ensuremath{\langle \ensuremath{\textrm{\textbf{b}}}, \ensuremath{\textrm{\textbf{a}}} \rangle}\}} \rangle}`$, $`\ensuremath{\langle \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}}\}}, \ensuremath{\{\ensuremath{\langle \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{a}}} \rangle}, \ensuremath{\langle \ensuremath{\textrm{\textbf{b}}}, \ensuremath{\textrm{\textbf{b}}} \rangle}\}} \rangle}`$, $`\ensuremath{\langle \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}}\}}, \ensuremath{\{\ensuremath{\langle \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{a}}} \rangle}, \ensuremath{\langle \ensuremath{\textrm{\textbf{b}}}, \ensuremath{\textrm{\textbf{b}}} \rangle}, \ensuremath{\langle \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}} \rangle}\}} \rangle}`$, $`\ensuremath{\langle \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}}\}}, \ensuremath{\{\ensuremath{\langle \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{a}}} \rangle}, \ensuremath{\langle \ensuremath{\textrm{\textbf{b}}}, \ensuremath{\textrm{\textbf{b}}} \rangle}, \ensuremath{\langle \ensuremath{\textrm{\textbf{b}}}, \ensuremath{\textrm{\textbf{a}}} \rangle}\}} \rangle}`$, $`\ensuremath{\langle \ensuremath{\{\ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}}\}}, \ensuremath{\{\ensuremath{\langle \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{a}}} \rangle}, \ensuremath{\langle \ensuremath{\textrm{\textbf{b}}}, \ensuremath{\textrm{\textbf{b}}} \rangle}, \ensuremath{\langle \ensuremath{\textrm{\textbf{a}}}, \ensuremath{\textrm{\textbf{b}}} \rangle}, \ensuremath{\langle \ensuremath{\textrm{\textbf{b}}}, \ensuremath{\textrm{\textbf{a}}} \rangle}\}} \rangle}`$.

In order to compute the results for those probabilistic approaches, semantics extensions must be computed exhaustively for all the possible sub-graphs. While there is some work in the dynamics in abstract argumentation (e.g. Ref. ) to produce efficient algorithms for reusing partially computed results, possibly exploiting the concept of Input/Output multipoles(Baroni et al. 2014), efficient algorithms for computing such results are surely needed.

In the case of CISpaces, while Dung-O-Matic limited the use of the probabilistic argumentation engine to toy examples of less than ten arguments, and still requiring between 30-90 seconds, $`\mathsf{jArgSemSAT}`$ makes it available for real analysis involving up to 50/60 arguments with solutions within 10 seconds.

Therefore, $`\mathsf{jArgSemSAT}`$ has positively contributed to push the research grade prototype CISpaces towards a plan for transitioning into a commercial product. Indeed, $`\mathsf{jArgSemSAT}`$ helped CISpaces to receive positive qualitative feedback from trained analysts chosen to evaluate it.

The future of $`\mathsf{jArgSemSAT}`$, in our view, lays in supporting all the research community to build and exploit argumentation-based tools. That is the reason that motivated us in providing a free-of-charge, but clearly with best-effort only SLA, web-service interface to $`\mathsf{jArgSemSAT}`$. From a technical perspective, we need to ultimate the technical documentation and we plan to include support for the remaining semantics, notably semi-stable(Caminada 2006b)—that is already supported in an experimental, non-optimised version.

We will also create a web-based interface for goal-driven manipulation and evaluation of $`AF`$s. Currently, most of the web-based interfaces to argumentation tools, e.g. OVA[^20], TOAST[^21], Aspartix[^22], Conarg[^23], allow a user first to prepare an argumentation knowledge base, and then to run a solver on it. However, they do not provide “versioning” support: a user needs to manually keep track of the correspondence between its action on the knowledge base and the effects on the computed extensions. Moreover, they do not provide “strategical” support: a user aiming at having a specific argument accepted has no guidance on how to achieve such a goal. The tool we plan to build will prove itself very useful for researchers on dynamics and argumentation(Liao et al. 2011; Baumann 2011; Baroni et al. 2014) and more broadly for the entire argumentation community.

# Acknowledgments

The authors thank (in alphabetical order) Prof. Chris Reed and Dr. Mark Snaith—University of Dundee—for their support in ensuring compatibility between $`\mathsf{jArgSemSAT}`$ and existing technologies at ArgTech. Moreover, we thank Dr. Matthias Thimm—Universität Koblenz-Landau—for his support in integrating $`\mathsf{jArgSemSAT}`$ with Tweety, and Dr. Alice Toniolo—University of Aberdeen—for integrating $`\mathsf{jArgSemSAT}`$ within CISpaces.

The authors would like to acknowledge the use of the University of Huddersfield Queensgate Grid in carrying out this work.

The authors also thank the anonymous reviewers for their helpful comments.

# Experimental Evaluation for Complete Extensions

<table>
<thead>
<tr>
<th colspan="5" style="text-align: center;"><strong>DC-CO</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span><strong>Solver</strong></span></td>
<td style="text-align: left;"><span><strong>ICCMA15 Rank</strong></span></td>
<td style="text-align: center;"><span><strong>IPC score</strong></span></td>
<td style="text-align: center;"><span><strong>PAR10</strong></span></td>
<td style="text-align: center;"><span><strong>% Success</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">ArgSemSAT</td>
<td style="text-align: left;">1</td>
<td style="text-align: center;">179.0</td>
<td style="text-align: center;">2.5</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;">LabSATSolver</td>
<td style="text-align: left;">3</td>
<td style="text-align: center;">182.0</td>
<td style="text-align: center;">2.8</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;">ASPARTIX-D</td>
<td style="text-align: left;">2</td>
<td style="text-align: center;">171.2</td>
<td style="text-align: center;">3.1</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝗃</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝗋</mi><mi mathvariant="sans-serif">𝗀</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖾</mi><mi mathvariant="sans-serif">𝗆</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝖳</mi></mrow><annotation encoding="application/x-tex">\mathsf{jArgSemSAT}</annotation></semantics></math></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">145.6</td>
<td style="text-align: center;">15.5</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td colspan="5" style="text-align: center;"><strong>DS-CO</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span><strong>Solver</strong></span></td>
<td style="text-align: left;"><span><strong>ICCMA15 Rank</strong></span></td>
<td style="text-align: center;"><span><strong>IPC score</strong></span></td>
<td style="text-align: center;"><span><strong>PAR10</strong></span></td>
<td style="text-align: center;"><span><strong>% Success</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">LabSATSolver</td>
<td style="text-align: left;">2</td>
<td style="text-align: center;">179.8</td>
<td style="text-align: center;">1.1</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;">ASGL</td>
<td style="text-align: left;">1</td>
<td style="text-align: center;">191.5</td>
<td style="text-align: center;">2.3</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;">ConArg</td>
<td style="text-align: left;">3</td>
<td style="text-align: center;">169.1</td>
<td style="text-align: center;">3.9</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;">ArgSemSAT</td>
<td style="text-align: left;">4</td>
<td style="text-align: center;">161.0</td>
<td style="text-align: center;">4.5</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝗃</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝗋</mi><mi mathvariant="sans-serif">𝗀</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖾</mi><mi mathvariant="sans-serif">𝗆</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝖳</mi></mrow><annotation encoding="application/x-tex">\mathsf{jArgSemSAT}</annotation></semantics></math></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">148.6</td>
<td style="text-align: center;">14.5</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td colspan="5" style="text-align: center;"><strong>EE-CO</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span><strong>Solver</strong></span></td>
<td style="text-align: left;"><span><strong>ICCMA15 Rank</strong></span></td>
<td style="text-align: center;"><span><strong>IPC score</strong></span></td>
<td style="text-align: center;"><span><strong>PAR10</strong></span></td>
<td style="text-align: center;"><span><strong>% Success</strong></span></td>
</tr>
<tr>
<td style="text-align: left;">ASPARTIX-D</td>
<td style="text-align: left;">1</td>
<td style="text-align: center;">175.8</td>
<td style="text-align: center;">8.0</td>
<td style="text-align: center;">100.0</td>
</tr>
<tr>
<td style="text-align: left;">CoQuiAAS</td>
<td style="text-align: left;">3</td>
<td style="text-align: center;">181.3</td>
<td style="text-align: center;">46.1</td>
<td style="text-align: center;">99.4</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="sans-serif">𝗃</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝗋</mi><mi mathvariant="sans-serif">𝗀</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖾</mi><mi mathvariant="sans-serif">𝗆</mi><mi mathvariant="sans-serif">𝖲</mi><mi mathvariant="sans-serif">𝖠</mi><mi mathvariant="sans-serif">𝖳</mi></mrow><annotation encoding="application/x-tex">\mathsf{jArgSemSAT}</annotation></semantics></math></td>
<td style="text-align: left;"></td>
<td style="text-align: center;">114.6</td>
<td style="text-align: center;">215.7</td>
<td style="text-align: center;">97.4</td>
</tr>
<tr>
<td style="text-align: left;">ArgSemSAT</td>
<td style="text-align: left;">2</td>
<td style="text-align: center;">131.2</td>
<td style="text-align: center;">254.0</td>
<td style="text-align: center;">96.4</td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr>
<td style="text-align: left;"><span><strong>Track</strong></span></td>
<td colspan="2" style="text-align: center;"><strong>IPC score (192.0)</strong></td>
<td colspan="2" style="text-align: center;"><strong>PAR10</strong></td>
<td colspan="2" style="text-align: center;"><strong>% Success</strong></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: center;">jArg</td>
<td style="text-align: center;">DoM</td>
<td style="text-align: center;">jArg</td>
<td style="text-align: center;">DoM</td>
<td style="text-align: center;">jArg</td>
<td style="text-align: center;">DoM</td>
</tr>
<tr>
<td style="text-align: left;">DC-CO</td>
<td style="text-align: center;">192.0</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">15.5</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">–</td>
</tr>
<tr>
<td style="text-align: left;">DS-CO</td>
<td style="text-align: center;">192.0</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">14.5</td>
<td style="text-align: center;">–</td>
<td style="text-align: center;">100.0</td>
<td style="text-align: center;">–</td>
</tr>
<tr>
<td style="text-align: left;">EE-CO</td>
<td style="text-align: center;">180.1</td>
<td style="text-align: center;">39.3</td>
<td style="text-align: center;">215.7</td>
<td style="text-align: center;">4325.0</td>
<td style="text-align: center;">97.4</td>
<td style="text-align: center;">28.1</td>
</tr>
</tbody>
</table>

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-glucose" class="csl-entry">

Audemard, Gilles, and Laurent Simon. 2014. “Lazy Clause Exchange Policy for Parallel SAT Solvers.” In *Theory and Applications of Satisfiability Testing–SAT 2014*.

</div>

<div id="ref-KER2011" class="csl-entry">

Baroni, P, M Caminada, and M Giacomin. 2011. “<span class="nocase">An introduction to argumentation semantics</span>.” *Knowledge Engineering Review* 26 (4): 365–410.

</div>

<div id="ref-Baronia" class="csl-entry">

Baroni, Pietro, Guido Boella, Federico Cerutti, Massimiliano Giacomin, Leendert van der Torre, and Serena Villata. 2014. “<span class="nocase">On the Input/Output behavior of argumentation frameworks</span>.” *Artificial Intelligence* 217 (0): 144—–197. <http://www.sciencedirect.com/science/article/pii/S0004370214001131>.

</div>

<div id="ref-AIJ05" class="csl-entry">

Baroni, Pietro, Massimiliano Giacomin, and Giovanni Guida. 2005. “<span class="nocase">SCC-recursiveness: a general schema for argumentation semantics</span>.” *Artificial Intelligence* 168 (1-2): 165–210.

</div>

<div id="ref-Baumann2011" class="csl-entry">

Baumann, Ringo. 2011. “<span class="nocase">Splitting an Argumentation Framework</span>.” *Proceedings of the 11th International Conference on Logic Programming and Nonmonotonic Reasoning (LPNMR 2011)*, 40–53.

</div>

<div id="ref-labsatsolver" class="csl-entry">

Beierle, Christoph, Florian Brons, and Nico Potyka. 2015. “A Software System Using a SAT Solver for Reasoning under Complete, Stable, Preferred, and Grounded Argumentation Semantics.” In *KI 2015: Advances in Artificial Intelligence: 38th Annual German Conference on AI*, edited by Steffen Hölldobler, Markus Krötzsch, Rafael Peñaloza, and Sebastian Rudolph.

</div>

<div id="ref-Bex2013" class="csl-entry">

Bex, Floris, John Lawrence, Mark Snaith, and Chris Reed. 2013. “<span class="nocase">Implementing the argument web</span>.” *Communications of the ACM* 56 (10): 66.

</div>

<div id="ref-Caminada2006" class="csl-entry">

Caminada, Martin. 2006a. “<span class="nocase">On the Issue of Reinstatement in Argumentation</span>.” *Proceedings of the 10th European Conference on Logics in Artificial Intelligence (JELIA 2006)*, 111–23.

</div>

<div id="ref-Caminada06" class="csl-entry">

Caminada, Martin. 2006b. “Semi-Stable Semantics.” *Proceedings of the 1st International Conference on Computational Models of Arguments (COMMA 2006)* (Liverpool, UK), 121–30.

</div>

<div id="ref-Cerutti2014" class="csl-entry">

Cerutti, Federico, Paul E. Dunne, Massimiliano Giacomin, and Mauro Vallati. 2014. “<span class="nocase">Computing Preferred Extensions in Abstract Argumentation: A SAT-Based Approach</span>.” In *TAFA 2013*, vol. 8306. Lecture Notes in Computer Science. Http://homepages.abdn.ac.uk/f.cerutti/pages/preprint/conferences/2014/TAFA13pp.pdf; Springer-Verlag Berlin Heidelberg. <http://link.springer.com/chapter/10.1007%2F978-3-642-54373-9_12>.

</div>

<div id="ref-Cerutti2014i" class="csl-entry">

Cerutti, Federico, Massimiliano Giacomin, and Mauro Vallati. 2014. “ArgSemSAT: Solving Argumentation Problems Using SAT.” *Proceedings of the 5th International Conference on Computational Models of Argument (COMMA 2014)*, 455–56. <http://ebooks.iospress.nl/volumearticle/37818>.

</div>

<div id="ref-Cerutti2014g" class="csl-entry">

Cerutti, Federico, Nir Oren, Hannes Strass, Matthias Thimm, and Mauro Vallati. 2014. “<span class="nocase">A Benchmark Framework for a Computational Argumentation Competition</span>.” *Proceedings of the 5th International Conference on Computational Models of Argument (COMMA 2014)*, 459–60. <http://ebooks.iospress.nl/volumearticle/37820>.

</div>

<div id="ref-cerutti2016" class="csl-entry">

Cerutti, Federico, Mauro Vallati, and Massimiliano Giacomin. 2016. “jArgSemSAT: An Efficient off-the-Shelf Solver for Abstract Argumentation Frameworks.” *Proceedings of the 15th International Conference on Principles of Knowledge Representation and Reasoning (KR)*.

</div>

<div id="ref-dungetal2006" class="csl-entry">

Dung, P M, P Mancarella, and F Toni. 2006. “<span class="nocase">A dialectic procedure for sceptical, assumption-based argumentation</span>.” *Prooceedings of the 1st International Conference on Computational Models of Arguments (COMMA 2006)*, 145–56.

</div>

<div id="ref-dung1995" class="csl-entry">

Dung, Phan Minh. 1995. “<span class="nocase">On the Acceptability of Arguments and Its Fundamental Role in Nonmonotonic Reasoning, Logic Programming, and n-Person Games</span>.” *Artificial Intelligence* 77 (2): 321–57.

</div>

<div id="ref-dw:2009" class="csl-entry">

Dunne, Paul E., and Michael Wooldridge. 2009. “<span class="nocase">Complexity of abstract argumentation</span>.” Chap. 5 in *Argumentation in AI*. Springer-Verlag.

</div>

<div id="ref-cegartix" class="csl-entry">

Dvorák, Wolfgang, Matti Järvisalo, Johannes Peter Wallner, and Stefan Woltran. 2012. “CEGARTIX: A SAT-Based Argumentation System⋆.” *Pragmatics of SAT Workshop (POS)*.

</div>

<div id="ref-DBLP:conf/sat/EenS03" class="csl-entry">

Eén, Niklas, and Niklas Sörensson. 2003. “An Extensible SAT-Solver.” *Theory and Applications of Satisfiability Testing, 6th International Conference, SAT 2003. Santa Margherita Ligure, Italy, May 5-8, 2003 Selected Revised Papers*, 502–18. <https://doi.org/10.1007/978-3-540-24605-3_37>.

</div>

<div id="ref-aspartixd" class="csl-entry">

Gaggl, Sarah Alice, and Norbert Manthey. 2015. “ASPARTIX-d: ASP Argumentation Reasoning Tool-Dresden.” *System Descriptions of the First International Competition on Computational Models of Argumentation (ICCMA’15)*.

</div>

<div id="ref-hoos2012automated" class="csl-entry">

Hoos, Holger H. 2012. “Automated Algorithm Configuration and Parameter Tuning.” In *Autonomous Search*. Springer.

</div>

<div id="ref-LagniezLM15" class="csl-entry">

Lagniez, Jean-Marie, Emmanuel Lonca, and Jean-Guy Mailly. 2015. “CoQuiAAS: A Constraint-Based Quick Abstract Argumentation Solver.” *27th IEEE International Conference on Tools with Artificial Intelligence, (ICTAI 2015)*, 928–35.

</div>

<div id="ref-LeBerre2010" class="csl-entry">

Le Berre, Daniel, and Anne Parrain. 2010. “<span class="nocase">The Sat4j library, release 2.2 system description</span>.” *Journal on Satisfiability, Boolean Modeling and Computation* 7 (2010): 59–64. <http://jsat.ewi.tudelft.nl/content/sd/JSAT7_4_LeBerre.pdf>.

</div>

<div id="ref-Li2015" class="csl-entry">

Li, Hengfei. 2015. “Probabilistic Argumentation.” PhD thesis, U. Aberdeen.

</div>

<div id="ref-li2012" class="csl-entry">

Li, Hengfei, Nir Oren, and TimothyJ. Norman. 2012. “Probabilistic Argumentation Frameworks.” In *Theorie and Applications of Formal Argumentation*, vol. 7132. Lecture Notes in Computer Science. Springer Berlin Heidelberg.

</div>

<div id="ref-Liao2011" class="csl-entry">

Liao, Beishui, Li Jin, and Robert C. Koons. 2011. “<span class="nocase">Dynamics of argumentation systems: A division-based method</span>.” *Artificial Intelligence* 175 (11): 1790–814. <https://doi.org/10.1016/j.artint.2011.03.006>.

</div>

<div id="ref-dungomatto" class="csl-entry">

Snaith, Mark, Joseph Devereux, John Lawrence, and Chris Reed. 2010. “Pipelining Argumentation Technologies.” *Proceedings of the 3rd International Conference on Computational Models of Arguments (COMMA 2010)*, 447–53.

</div>

<div id="ref-Tamani2015" class="csl-entry">

Tamani, Nouredine, Patricio Mosse, Madalina Croitoru, et al. 2015. “<span class="nocase">An argumentation system for eco-efficient packaging material selection</span>.” *Computers and Electronics in Agriculture* 113 (April): 174–92. <https://doi.org/10.1016/j.compag.2015.02.012>.

</div>

<div id="ref-Thimm:2014" class="csl-entry">

Thimm, Matthias. 2014. “Tweety - a Comprehensive Collection of Java Libraries for Logical Aspects of Artificial Intelligence and Knowledge Representation.” *Proceedings of the 14th International Conference on Principles of Knowledge Representation and Reasoning (KR’14)* (Vienna, Austria).

</div>

<div id="ref-thimm2016summary" class="csl-entry">

Thimm, Matthias, Serena Villata, Federico Cerutti, Nir Oren, Hannes Strass, and Mauro Vallati. 2015. “Summary Report of the First International Competition on Computational Models of Argumentation.” *AI Magazine*.

</div>

<div id="ref-Toniolo2015" class="csl-entry">

Toniolo, Alice, Timothy J. Norman, Anthony Etuk, et al. 2015. “<span class="nocase">Agent Support to Reasoning with Different Types of Evidence in Intelligence Analysis</span>.” *Proceedings of the 14th International Conference on Autonomous Agents and Multiagent Systems (AAMAS 2015)*, 781–89. [http://aamas2015.com/en/AAMAS{\\\_}2015{\\\_}USB/aamas/p781.pdf](http://aamas2015.com/en/AAMAS{\_}2015{\_}USB/aamas/p781.pdf).

</div>

<div id="ref-Wilcoxon1945" class="csl-entry">

Wilcoxon, Frank. 1945. “Individual Comparisons by Ranking Methods.” *Biometrics Bulletin* 1 (6): 80–83.

</div>

</div>

[^1]: <http://www.cril.univ-artois.fr/coquiaas/>

[^2]: <http://argumentationcompetition.org/2015/>

[^3]: Details can be found in <http://downloads.sourceforge.net/project/argsemsat/ArgSemSAT-1.0rc3/ArgSemSAT_1.0rc3.zip>

[^4]: In this paper we consider only *finite* sets of arguments: see Ref.  for a discussion on infinite sets of arguments.

[^5]: Computational complexity for credulous and skeptical acceptance w.r.t. admissible sets, as well as w.r.t. complete extensions can easily been identified, cf. Ref. . In particular, credulous acceptance w.r.t. admissible and complete extensions is equivalent to credulous acceptance w.r.t. preferred semantics, skeptical acceptance w.r.t. admissible sets is trivial, and skeptical acceptance w.r.t. complete extensions is equivalent to acceptance w.r.t. grounded semantics.

[^6]: <http://argumentationcompetition.org/2015/results.html>

[^7]: $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\leftrightarrow\wedge C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\leftrightarrow`$ and $`C_{\ensuremath{\ensuremath{\mathrm{\mathtt{in}}}}}^\rightarrow\wedge C_{\ensuremath{\ensuremath{\mathrm{\mathtt{out}}}}}^\rightarrow\wedge C_{\ensuremath{\ensuremath{\mathrm{\mathtt{undec}}}}}^\rightarrow`$ correspond to the alternative definitions of complete labellings in Ref. , where a proof of their equivalence is provided.

[^8]: <http://www.sat4j.org/>

[^9]: In the case this happens at the first execution, it means that $`\emptyset`$ is the only preferred extension, cf. lines 23–24.

[^10]: <https://sourceforge.net/projects/jargsemsat/>

[^11]: <http://search.maven.org/>

[^12]: semi–stable semantics implementation is still experimental and, as such, not described in this document.

[^13]: `SATFormulae`, `Labelling`, and `DungAF` belong to the package `net.sf.jargsemsat.jargsemsat.datastructures`.

[^14]: <http://tomcat.apache.org/>

[^15]: <http://ws.arg.tech/>

[^16]: To ensure full compatibility, $`\mathsf{jArgSemSAT}`$ contains an experimental implementation of an algorithm for enumerating semi-stable extensions, see Section <a href="#secconclusion" data-reference-type="ref" data-reference="secconclusion">6</a>.

[^17]: Solvers have been retrieved in September 2015 from the corresponding websites, provided in Ref. .

[^18]: http://www.icaps-conference.org/index.php/Main/Competitions

[^19]: In the following we rely on the Wilcoxon Signed-Rank Test (WSRT) as a paired difference test to establish statistically significant difference(Wilcoxon 1945).

[^20]: <http://ova.arg-tech.org/>

[^21]: <http://toast.arg-tech.org/>

[^22]: <http://rull.dbai.tuwien.ac.at:8080/ASPARTIX/index.faces>

[^23]: <http://www.dmi.unipg.it/conarg/>
