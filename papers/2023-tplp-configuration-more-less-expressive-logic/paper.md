---
title: "On the Configuration of More and Less Expressive Logic Programs"
authors: ["Carmine Dodaro", "Marco Maratea", "Mauro Vallati"]
venue: "Theory Pract. Log. Program."
year: 2023
type: "journal"
doi: "10.1017/S1471068422000096"
url: "https://doi.org/10.1017/S1471068422000096"
volume: "23"
issue: "2"
pages: "415-443"
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:journals/tplp/DodaroMV23"
abstract: "The decoupling between the representation of a certain problem, i.e., its knowledge model, and the reasoning side is one of main strong points of model-based Artificial Intelligence (AI). This allows, e.g. to focus on improving the reasoning side by having advantages on the whole solving process. Further, it is also well-known that many solvers are very sensitive to even syntactic changes in the input. In this paper, we focus on improving the reasoning side by taking advantages of such sensitivity. We consider two well-known model-based AI methodologies, SAT and ASP, define a number of syntactic features that may characterise their inputs, and use automated configuration tools to reformulate the input formula or program. Results of a wide experimental analysis involving SAT and ASP domains, taken from respective competitions, show the different advantages that can be obtained by using input reformulation and configuration."
---

> **Author accepted manuscript.** Carmine Dodaro, Marco Maratea, Mauro Vallati. On the Configuration of More and Less Expressive Logic Programs. Theory Pract. Log. Program., 2023.
> Published version: https://doi.org/10.1017/S1471068422000096

# On the Configuration of More and Less Expressive Logic Programs

Carmine Dodaro, Marco Maratea, Mauro Vallati

## Abstract

The decoupling between the representation of a certain problem, i.e., its knowledge model, and the reasoning side is one of main strong points of model-based Artificial Intelligence (AI). This allows, e.g. to focus on improving the reasoning side by having advantages on the whole solving process. Further, it is also well-known that many solvers are very sensitive to even syntactic changes in the input. In this paper, we focus on improving the reasoning side by taking advantages of such sensitivity. We consider two well-known model-based AI methodologies, SAT and ASP, define a number of syntactic features that may characterise their inputs, and use automated configuration tools to reformulate the input formula or program. Results of a wide experimental analysis involving SAT and ASP domains, taken from respective competitions, show the different advantages that can be obtained by using input reformulation and configuration.

<span id="firstpage" data-label="firstpage"></span>

**Keywords:** SATisfiability; Answer Set Programming; Knowledge Configuration.

# Introduction

Model-based reasoning is one of the most prominent areas of research in Artificial Intelligence (AI). In model-based AI approaches, solvers accept input instances written in a given logical language and automatically compute their solutions (Geffner 2018).

A pillar of model-based AI is the decoupling between the knowledge model and the reasoning side, which is usually referred to as domain-independent reasoning. This supports the use of knowledge engineering approaches that separate the modelling part from the reasoning part. The main advantage of such separation is that it is possible to “optimise" one of the two parts without changing the other for obtaining overall advantage in the whole process.

We follow this path, further evidencing that this modular approach also supports the use of reformulation and configuration techniques which can automatically re-formulate, re-represent or tune the knowledge model, while keeping the same input language, in order to increase the efficiency of a general solver (see, e.g. (Vallati et al. 2015) still for the case of automated planning, where reformulation techniques have been widely applied). The idea is to make these techniques to some degree independent of domain knowledge and solver (that is, applicable to a range of domains and solvers technology), and use them to form a wrapper around a solver, improving its overall performance for the problem to which it is applied.

In this paper, we investigate how the configuration of knowledge models, i.e., the order in which elements are listed in the considered model, can affect the performance of general automated solvers in the wider field of logic programming. In particular, we focus on two areas that can be considered to end of the spectrum: Propositional Satisfiability (SAT) and Answer Set Programming (ASP) (Baral 2003; Gelfond and Lifschitz 1988, 1991; Brewka et al. 2011). In both areas, configuration has been traditionally exploited to modify the behaviour of solvers to improve performance on a considered (class of) instance(s) (Eggensperger et al. 2019). With regard to the knowledge models characteristics, SAT, particularly in its CNF connotation, has a limited expressivity in terms of the syntax of the models. On the other hand, ASP has instead a great level of expressivity, having a rich syntax (Calimeri, Faber, et al. 2020) aiming for better readability.

In fact, the two approaches, while sharing similar aspects, e.g. (i) presence of a somehow similar input format for the propositional part, (ii) the reasoning part of state-of-the-art SAT and ASP solvers employ variations of the CDCL algorithm (Mitchell 2005; Gebser et al. 2012), and (iii) the existence of linear techniques for rewriting ASP programs falling in a certain syntactic class (cf. tight, (Erdem and Lifschitz 2003)) and solvers that exploit such property to use SAT as ASP solver, are also very different on several respects. Among others: (a) ASP is a first order language allowing for variables, that are eliminated during grounding, and during grounding some kind of reformulation already happens, (b) ASP rules are somehow more “constrained" than CNF clauses, since they need to preserve the head-body structure, (c) ASP allows for a number of additional constructs, like aggregates, and (d) propositional ASP is strictly more expressive than SAT.

Building on the experience gained in our prior work on SAT (Vallati and Maratea 2019), the large experimental analysis presented in this paper provides a collection of results that help to understand the impact of knowledge model configuration on automated solvers from these two subareas of the logic programming field, and to provide valuable support to knowledge engineers. In particular, in this work we:

1.  define a number of SAT and ASP syntactic features useful for analysing the structure of the formula/program at hand,

2.  introduce a framework that, leveraging on the introduced features, allows the automated reconfiguration of the input formula/program,

3.  employ SMAC (Hutter et al. 2011) as a configuration tool to reformulate the input formula/program, and

4.  compare the performance of state-of-the-art SAT and ASP solvers on basic and reformulated formulae/programs coming from well-known benchmark domains taken for respective competitions (see. e.g. the reports of the last competitions available (Heule et al. 2019; Gebser et al. 2020).

Results show that SAT solvers can greatly benefit from such reformulation, being able to solve a consistent number of additional instances or in shorter time, and that same happens to ASP solvers, to a lesser degrees, despite the limitations (a) and (b), and the wider degrees of parameters to analyse, cf. (c).

This paper is organised as follows. First, in Section <a href="#sec:prel" data-reference-type="ref" data-reference="sec:prel">2</a>, we present needed preliminaries about SAT and ASP, their input languages, and the configuration techniques we are going to exploit in the paper. Then, Section <a href="#sec:know" data-reference-type="ref" data-reference="sec:know">3</a> is devoted to the configuration of SAT formulae and ASP programs, by defining the syntactic features we are going to employ for reformulation. Further, Section <a href="#sec:exp" data-reference-type="ref" data-reference="sec:exp">4</a> presents the results of our experimental analysis on both SAT and ASP domains. The paper ends in Section <a href="#sec:rel" data-reference-type="ref" data-reference="sec:rel">5</a> and <a href="#sec:conc" data-reference-type="ref" data-reference="sec:conc">6</a> with the analysis of related literature and conclusions, respectively.

# Preliminaries

This section provides the essential background with regard to SAT and ASP fields, and with regard to automated configuration techniques.

## SAT Formulae and Answer Set Programming

We define (ground) disjunctive ASP programs and SAT formulae so as to underline similarities, in order to make it easier in later sections to compare the presented techniques.

#### Syntax.

Let $`\mathcal{A}`$ be a propositional signature. An element $`p \in \mathcal{A}`$ is called *atom* or *positive literal*. The negation of an atom $`p`$, in symbols $`\lnot p`$, is called *negative literal*. Given a literal $`l`$, we define $`\overline{l}=p`$, if $`l=p`$ and $`\overline{l}=\neg p`$, if $`l=p`$ for some $`p\in\mathcal{A}`$. Given a set of literals $`M`$, we denote by $`M^+`$ the set of positive literals of $`M`$, by $`M^-`$ the set of negative literals of $`M`$, and by $`\overline{M}`$ the set $`\{\overline{l}\ :\  l\in M\}`$. A *clause* is a finite set of literals (seen as a disjunction), and a *SAT formula* is a finite set of clauses (seen as a conjunction).

<div id="ex:cnf" class="Example">

**Example 1**. *Let $`\varphi_{run}`$ be the following SAT formula:
``` math
\begin{align*}
    \begin{array}{ll}
    c_1:& \{p_1, \lnot p_3\} \\
    c_2:& \{p_2, p_3, \lnot p_1, \lnot p_4\} \\
    c_3:& \{\lnot p_5, \lnot p_4\}.
    \end{array}
\end{align*}
```
where $`c_1, c_2, c_3`$ are clauses. $`\lhd`$*

</div>

An aggregate atom is of the form:
``` math
\begin{align}
\label{eq:aggregate}
    \textsc{sum}\{w_1 : l_1, \ldots, w_n : l_n\} \geq b
\end{align}
```
where $`n \geq 1`$, $`l_1,\ldots,l_n`$ are distinct literals, and $`b,w_1,\ldots,w_n`$ are positive integers. For an atom $`p`$ of the form (<a href="#eq:aggregate" data-reference-type="ref" data-reference="eq:aggregate">[eq:aggregate]</a>), $`\mathit{elem}(p) := \{(w_i,l_i) | i \in [1..n]\}`$, $`\mathit{lits}(p) := \{l | (w, l) \in \mathit{elem}(p) \}`$, and $`\mathit{bound}(p) := b`$. Moreover, $`\textsc{count}\{l_1, \ldots, l_n\} \geq b`$ denotes a shortcut for $`\textsc{sum}\{w_1: l_1, w_2: l_2, \ldots, w_n: l_n\} \geq b`$ where $`w_1 = w_2 = \ldots = w_n = 1`$.

An ASP *program* $`\Pi`$ is a finite set of rules of the following form:
``` math
\begin{align}
    \label{eq:rule}
    p_1 \vee \cdots \vee p_m \leftarrow{} & \lnot p_{m+1}, \ldots, \lnot p_{k}, p_{k+1}, \ldots, p_n
\end{align}
```
where $`n > 0`$ and $`n \geq m`$, $`p_1,\ldots,p_m`$ are atoms, $`p_{m+1}, \ldots, p_n`$ are atoms or aggregate atoms. For a rule $`r`$ of the form (<a href="#eq:rule" data-reference-type="ref" data-reference="eq:rule">[eq:rule]</a>), let $`H(r)`$ denote the set $`\{p_1,\ldots,p_m\}`$ of head atoms, and $`B(r)`$ denote the set $`\{\lnot p_{m+1},\ldots, \lnot p_k, p_{k+1}, \ldots,p_n\}`$ of body literals. A rule $`r`$ of the form (<a href="#eq:rule" data-reference-type="ref" data-reference="eq:rule">[eq:rule]</a>) is said to be *disjunctive* if $`m \geq 2`$, *normal* if $`m=1`$, and a *constraint* if $`m=0`$. Moreover, a rule $`r`$ of the form $`\{p_1, p_2, \ldots, p_m\} \leftarrow{} \lnot p_{m+1}, \ldots, \lnot p_{k}, p_{k+1}, \ldots, p_n`$ is called *choice rule* and defined here as a shortcut for the following rules: $`p_1 \vee p_1' \leftarrow{} B(r),`$ $`p_2 \vee p_2' \leftarrow{} B(r),`$ $`\ldots,`$ $`p_m \vee p_m' \leftarrow{} B(r),`$ where $`p_1', \ldots, p_m'`$ are fresh atoms not appearing in other rules. Note that modern ASP solvers do not usually create any auxiliary atom to handle choice rules. For an expression (SAT formula or ASP program) $`\gamma`$, $`\mathit{atoms}(\gamma)`$ denotes the set of (aggregate) atoms occurring in $`\gamma`$.

<div id="ex:asp" class="Example">

**Example 2**. *Let $`\Pi_\mathit{run}`$ be the following program:
``` math
\begin{align*}
    \begin{array}{ll}
    r_1:& p_1 \vee p_4 \leftarrow{} \\
    r_2:& p_2 \vee p_3 \leftarrow{} \lnot p_4, p_1 \\
    r_3:& p_5 \leftarrow{} \textsc{sum}\{1 : p_1, 2 : p_2, 4 : p_4\} \geq 7.
    \end{array}
\end{align*}
```
Note that $`r_1`$ and $`r_2`$ are disjunctive rules, $`r_3`$ is a normal rule, and $`\textsc{sum}\{1 : p_1, 2 : p_2, 4 : p_4\} \geq 7`$ is an aggregate atom. $`\lhd`$*

</div>

The *dependency graph* $`G_\Pi`$ of $`\Pi`$ has nodes $`\mathit{atoms}(\Pi)`$, and an arc $`xy`$, where $`x`$ and $`y`$ are (aggregate) atoms, for each rule $`r \in \Pi`$ such that $`x \in H(r)`$ and $`y \in B(r)`$. An atom is *recursive* in $`\Pi`$ if it is involved in a cycle of $`G_\Pi`$. In the following, every program $`\Pi`$ is assumed to have no recursive aggregate atoms. Note that $`\Pi_\mathit{run}`$ has such a property.

#### Semantics.

An interpretation $`I`$ is a set of (aggregate) atoms. Given an interpretation $`I`$, relation $`\models`$ is defined as follows:

- for an atom $`p`$, $`I \models p`$ if $`p \in I`$; while $`I \models \lnot p`$ if $`p\not\in I`$;

- for an aggregate atom $`p`$ of the form (<a href="#eq:aggregate" data-reference-type="ref" data-reference="eq:aggregate">[eq:aggregate]</a>), $`I \models p`$ if $`\sum_{(w,l) \in \mathit{elem}(p),\ I \models l}{w} \geq \mathit{bound}(p)`$; while $`I \models\lnot p`$ if $`\sum_{(w,l) \in \mathit{elem}(p),\ I \models l}{w} < \mathit{bound}(p)`$;

- for a clause $`c`$, $`I \models c`$ if $`I \models l`$ for some $`l \in c`$;

- for a rule $`r`$ of the form (<a href="#eq:rule" data-reference-type="ref" data-reference="eq:rule">[eq:rule]</a>), $`I \models B(r)`$ if $`I \models l`$ for all $`l \in B(r)`$, $`I \models H(r)`$ if $`I \models p`$ for some $`p \in H(r)`$, and $`I \models r`$ if $`I \models H(r)`$ whenever $`I \models B(r)`$;

- for a SAT formula $`\varphi`$, $`I \models \varphi`$ if $`I \models c`$ for all $`c \in \varphi`$;

- for a program $`\Pi`$, $`I \models \Pi`$ if $`I \models r`$ for all $`r \in \Pi`$.

For an expression (SAT formula or ASP program) $`\gamma`$, $`I`$ is a model of $`\gamma`$ if $`I \models \gamma`$.

<div class="Example">

**Example 3**. *Consider $`\varphi_{run}`$ of Example <a href="#ex:cnf" data-reference-type="ref" data-reference="ex:cnf">1</a> and $`\Pi_{run}`$ of Example <a href="#ex:asp" data-reference-type="ref" data-reference="ex:asp">2</a>, and $`I=\{p_4\}`$. $`I \models \varphi_{run}`$ and $`I \models \Pi_{run}`$. $`\lhd`$*

</div>

The *reduct* $`\Pi^I`$ of a program $`\Pi`$ with respect to an interpretation $`I`$ is $`\{H(r) \leftarrow{} B(r) \ :\  r \in \Pi, I \models B(r)\}`$ (Faber et al. 2011). A model $`I`$ is a *stable model* of a program $`\Pi`$ if there is no model $`J`$ of $`\Pi^I`$ such that $`J \subset I`$.

<div class="Example">

**Example 4**. *Consider $`\Pi_{run}`$ of Example <a href="#ex:asp" data-reference-type="ref" data-reference="ex:asp">2</a> and $`I=\{p_4\}`$. The reduct $`\Pi_{run}^{I}`$ is equal to $`p_1 \vee p_4 \leftarrow{}`$. Thus, $`I`$ is a stable model. $`\lhd`$*

</div>

## Input format

Modern SAT and ASP solvers usually take as input CNF formulae and ASP programs represented by means of a numeric format. Concerning SAT, the numeric format is called *DIMACS*. Figure <a href="#fig:dimacscnf" data-reference-type="ref" data-reference="fig:dimacscnf">1</a> shows the representation of the formula $`\varphi_{run}`$ of Example <a href="#ex:cnf" data-reference-type="ref" data-reference="ex:cnf">1</a> in the DIMACS format.

<figure id="fig:dimacscnf" data-latex-placement="t">
<p><math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtable><mtr><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝚙 𝚌𝚗𝚏 𝟻 𝟹</mtext></mtd></mtr><mtr><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝟷 -𝟹 𝟶</mtext></mtd></mtr><mtr><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝟸 𝟹 -𝟷 -𝟺 𝟶</mtext></mtd></mtr><mtr><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">-𝟻 -𝟺 𝟶</mtext></mtd></mtr><mtr><mtd columnalign="left" style="text-align: left"></mtd></mtr></mtable><annotation encoding="application/x-tex">\begin{array}{l}
\texttt{p cnf 5 3}\\
\texttt{1 -3 0}\\
\texttt{2 3 -1 -4 0}\\
\texttt{-5 -4 0}\\
\end{array}</annotation></semantics></math></p>
<figcaption>SAT formula <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>φ</mi><mrow><mi>r</mi><mi>u</mi><mi>n</mi></mrow></msub><annotation encoding="application/x-tex">\varphi_{run}</annotation></semantics></math> encoded in the DIMACS format.</figcaption>
</figure>

The first line, starting by *p*, gives information about the formula: the instance is in CNF, and the numbers of atoms and clauses, respectively, are provided. In the DIMACS format each atom is uniquely identified by a number. After the initial descriptive line, clauses are listed. Each clause is a sequence of distinct non-null numbers ending with `0` on the same line. Positive numbers denote the corresponding positive literals, while negative numbers represent negative literals.

Concerning ASP programs, they are usually represented in the *lparse format* (Syrjänen 2002). As in the DIMACS format, each atom is uniquely identified by a number and each rule is represented by a sequence of numbers. Rules are listed, and each rule starts with an identifier of the rule type, as follows:

- $`1`$ represents normal rules and constraints;

- $`2`$ represents aggregate atoms of the type <span class="smallcaps">count</span>;

- $`3`$ represents choice rules;

- $`5`$ represents aggregate atoms of the type <span class="smallcaps">sum</span>;

- $`8`$ represents disjunctive rules.

Figure <a href="#fig:lparseasp" data-reference-type="ref" data-reference="fig:lparseasp">2</a> shows the representation of the program $`\Pi_{run}`$ of Example <a href="#ex:asp" data-reference-type="ref" data-reference="ex:asp">2</a> in the lparse format.

<figure id="fig:lparseasp" data-latex-placement="t">
<p><math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtable><mtr><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝟾 𝟸 𝟸 𝟹 𝟶 𝟶</mtext></mtd></mtr><mtr><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝟾 𝟸 𝟺 𝟻 𝟸 𝟷 𝟸 𝟹</mtext></mtd></mtr><mtr><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝟻 𝟼 𝟽 𝟹 𝟶 𝟹 𝟻 𝟸 𝟷 𝟸 𝟺</mtext></mtd></mtr><mtr><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝟷 𝟽 𝟷 𝟶 𝟼</mtext></mtd></mtr><mtr><mtd columnalign="left" style="text-align: left"><mi>⋮</mi></mtd></mtr></mtable><annotation encoding="application/x-tex">\begin{array}{l}
\texttt{8 2 2 3 0 0}\\
\texttt{8 2 4 5 2 1 2 3}\\
\texttt{5 6 7 3 0 3 5 2 1 2 4}\\
\texttt{1 7 1 0 6}\\
\vdots
%0
%2 p4
%3 p1
%4 p3
%5 p2
%7 p5
%0
%B+
%0
%B-
%1
%0
%1
\end{array}</annotation></semantics></math></p>
<figcaption>ASP program <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi mathvariant="normal">Π</mi><mrow><mi>r</mi><mi>u</mi><mi>n</mi></mrow></msub><annotation encoding="application/x-tex">\Pi_{run}</annotation></semantics></math> encoded in the lparse format.</figcaption>
</figure>

In particular, consider line `8 2 4 5 2 1 2 3` representing the disjunctive rule $`r_2`$. The first number, `8`, is the identifier of the rule type, the number `2` represents $`|H(r_2)|`$, and `4` and `5` are the numeric identifiers of atoms $`p_2`$ and $`p_3`$, respectively. Then, `2` and `1` represent $`|B(r_2)|`$ and $`|B(r_2)^-|`$, respectively. Finally, `2` and `3` are the identifiers of the atoms $`p_4`$ and $`p_1`$, respectively. Concerning the aggregate atom appearing in rule $`r_3`$, this is represented by the line `5 6 7 3 0 3 5 2 1 2 4`, where `5` is the identifier of the rule type, the number `6` represents the numeric identifier of the aggregate atom, `7` is the bound of the aggregate atom, then `3` and `0` represent the number of literals and negative literals in $`\mathit{elem}()`$, respectively. Then, literals $`p_1`$, $`p_2`$ and $`p_4`$ are listed followed by their corresponding weights. Note that rule $`r_3`$ is represented by `1 7 1 0 6`, where `7` and `6` are the identifiers of $`p_5`$ and of the aggregate atom, respectively.

## Automated Configuration Techniques

Many algorithms have parameters that can be adjusted to optimise performance (in terms of, e.g. solution cost, or runtime to solve a set of instances). Formally, this problem can be stated as follows: given a parameterised algorithm with possible configurations $`\mathcal{C}`$, a benchmark set $`\Pi`$, and a performance metric $`m(c,\pi)`$ that measures the performance of a configuration $`c\in\mathcal{C}`$ on an instance $`\pi\in\Pi`$ (the lower the better), find a configuration $`c\in\mathcal{C}`$ that minimises $`m`$ over $`\Pi`$, i.e., that minimises
``` math
\begin{equation}
\label{eq:ac}f(c) = \frac{1}{|\Pi|} \sum_{\pi\in\Pi} m(c,\pi).
\end{equation}
```

The AI community has developed dedicated algorithm configuration systems to tackle this problem (Hutter et al. 2009; Ansótegui et al. 2009; Yuan et al. 2010). In this work we exploit the sequential model-based algorithm configuration method SMAC (Hutter et al. 2011), which represents the state of the art of configuration tools and, differently from other existing tools, can handle continuous parameters. SMAC uses predictive models of algorithm performance (Hutter, Xu, et al. 2014) to guide its search for good configurations. It uses previously observed $`\langle{}`$configuration, performance$`\rangle{}`$ pairs $`\langle{}c, f(c)\rangle{}`$ and supervised machine learning (in particular, random forests (Breiman 2001)) to learn a function $`\hat{f}:\mathcal{C} \rightarrow \mathds{R}`$ that predicts the performance of arbitrary parameter configurations, and is used to select a promising configuration. Random forests are collections of regression trees, which are similar to decision trees but have real values (here: CPU-time performance) rather than class labels at their leaves. Regression trees are known to perform well for categorical input data. Random forests share this benefit and typically yield more accurate predictions; they also allow to quantify the uncertainty of a prediction. The performance data to fit the predictive models are collected sequentially.

In a nutshell, after an initialisation phase, SMAC iterates the following three steps: (1) use the performance measurements observed so far to fit a random forest model $`\hat{f}`$; (2) use $`\hat{f}`$ to select a promising configuration $`c \in \mathcal{C}`$ to evaluate next, trading off exploration of new parts of the configuration space and exploitation of parts of the space known to perform well; and (3) run $`c`$ on one or more benchmark instances and compare its performance to the best configuration observed so far.

In order to save time in evaluating new configurations, SMAC first evaluates them on a single training instance; additional evaluations are only carried out (using a doubling schedule) if, based on the evaluations to date, the new configuration appears to outperform SMAC’s best known configuration. Once the same number of runs has been evaluated for both configurations, if the new configuration still performs better then SMAC updates its best known configuration accordingly.

SMAC is an *anytime algorithm* (or *interruptible algorithm*) that interleaves the exploration of new configurations with additional runs of the current best configuration to yield both better and more confident results over time. As all anytime algorithms, SMAC improves performance over time, and for finite configuration spaces it is guaranteed to converge to the optimal configuration in the limit of infinite time.

SMAC has been used for configuring knowledge models in the fields of AI Planning (Vallati et al. 2015; Vallati and Serina 2018) and Abstract argumentation (Cerutti et al. 2018).

# Knowledge Configuration

In both SAT formulae and ASP programs, clauses and rules are usually not ordered following a principled approach, but they are ordered according to the way in which the randomised generator has been coded, or following the way in which information from the application domain has been collected, or deliberately shuffled to prevent potential biases. This is also generally true for the order in which literals of a given clause are presented in the formula, or in the program, with some differences among SAT clauses and ASP rules. However, we should consider that rules must preserve the head-body structure, so only rule’s bodies are amenable to configuration; moreover, literals in the positive and negative parts of the body can not be mixed. On the other hand, ASP programs contain further degrees of freedom given that the ASP language allows for a number of additional constructs, like aggregates.

In this section we focus on the following question: *given the set of clauses/rules, and the set of corresponding literals, in which order should they be listed to maximise the performance of a given solver, taking into account for ASP existing constraints above-mentioned and more constructs?* The underlying hypothesis is that the order in which clauses, rules and literals are listed can be tuned to highlight elements that are important for satisfying, or demonstrating the unsatisfability, of the considered instance by the considered solver. To answer the above question, here we explain how we have configured SAT formulae and ASP programs, i.e., what features have been considered, and how related scores have been computed. Noteworthy, there is a significant body of work in both SAT and ASP that deal with features selection and computation, and they are outlined in Section <a href="#sec:rel" data-reference-type="ref" data-reference="sec:rel">5</a>; they are mainly concerned at instance-level, while our goal is to analyse the structure also at clause/rule level, for ordering among those elements.

## Configuration of SAT Formulae

The CNF configuration has to be performed online: as soon as a new formula is provided as input, the formula has to be configured before being presented to the solver. In a nutshell, given a set of parameters that can be used to modify the ordering of some aspect of the CNF formula, and given the value assigned to each parameter, the online configuration is performed by re-ordering clauses and literals accordingly. Notably, the value of each parameter has to be provided, and can be identified via an appropriate off-line learning step.

Given the depicted online scenario, we are restricted to information about the CNF that can be quickly gathered and that are computationally cheap to extract. Furthermore, the configuration must consider only general aspects that are common to any CNF. As it is apparent, the use of a computationally expensive configuration of a single CNF, that considers elements that are specific to the given CNF, would nullify the potential performance improvement, by drastically reducing the time available for the solver to find a solution (or to demonstrate unsatisfiability).

In this work, we consider the possibility to order *clauses* according to the following criteria, denoted as $`\mathcal{F}_c`$:

1.  the number of literals of the clause ($`\mathit{size}`$); <span id="item:sat:clauselength" data-label="item:sat:clauselength"></span>

2.  the fact that the clause is binary ($`\mathit{bin}`$); <span id="item:sat:bin" data-label="item:sat:bin"></span>

3.  the fact that the clause is ternary ($`\mathit{ter}`$); <span id="item:sat:ter" data-label="item:sat:ter"></span>

4.  the number of positive literals of the clause ($`\mathit{positive}`$); <span id="item:sat:poslits" data-label="item:sat:poslits"></span>

5.  the number of negative literals of the clause ($`\mathit{negative}`$); <span id="item:sat:neglits" data-label="item:sat:neglits"></span>

6.  the fact that the clause is binary, and both literals are negative ($`\mathit{bin\_neg}`$);

7.  the fact that the clause has only one negative literal ($`\mathit{only\_one\_neg}`$).<span id="item:sat:oneneg" data-label="item:sat:oneneg"></span>

*Atoms* can be listed in clauses according to the following criteria, denoted as $`\mathcal{F}_m`$:

1.  the number of clauses in which the atom appears ($`\mathit{occ}`$); <span id="item:sat:occ" data-label="item:sat:occ"></span>

2.  the average size of the clauses in which the atom is involved ($`\mathit{occ\_avg}`$); <span id="item:sat:averagesize" data-label="item:sat:averagesize"></span>

3.  the number of binary clauses in which the atom in involved ($`\mathit{occ\_bin}`$); <span id="item:sat:occbin" data-label="item:sat:occbin"></span>

4.  the number of ternary clauses in which the atom is involved ($`\mathit{occ\_ter}`$); <span id="item:sat:occter" data-label="item:sat:occter"></span>

5.  the number of times the atom appears in clauses as positive ($`\mathit{occ\_pos}`$); <span id="item:sat:occpos" data-label="item:sat:occpos"></span>

6.  the number of times the atom appears in clauses as negative ($`\mathit{occ\_neg}`$); <span id="item:sat:occneg" data-label="item:sat:occneg"></span>

7.  the number of times the atom is involved in clauses where all literals are positive ($`\mathit{occ\_all\_pos}`$); <span id="item:sat:occallpos" data-label="item:sat:occallpos"></span>

8.  the number of times the atom is involved in clauses where all literals are negative ($`\mathit{occ\_all\_neg}`$). <span id="item:sat:occallneg" data-label="item:sat:occallneg"></span>

Moreover, we also include two additional categorical selectors, denoted as $`\mathcal{F}_s`$:

1.  to enable/disable the ordering of literals in the clauses ($`\mathit{ord\_lit}`$);

2.  to order clauses according to the ordering (direct or inverse) followed by the involved literals ($`\mathit{ord\_cl}`$);

The set of proposed ordering criteria, denoted as $`\mathcal{F}= \mathcal{F}_c \cup \mathcal{F}_m \cup \mathcal{F}_s`$, is aimed at being as inclusive as possible, so that different characterising aspects of clauses and atoms can be taken into account, at the same time, for the configuration process.

It is easy to notice that many of the introduced criteria focus on aspects of binary and ternary clauses. This is due to their importance in the search process. For instance, binary clauses are responsible, to a great degree, of unit propagation. There are also criteria that aim at identifying potentially relevant aspects. For instance, criterion (c<a href="#item:sat:oneneg" data-reference-type="ref" data-reference="item:sat:oneneg">[item:sat:oneneg]</a>) aims at identifying clauses that may represent implication relations between literals.

There are different ways for encoding the identified degrees of freedom in CNFs as parameters. This is due to the fact that orders are not natively supported by general configuration techniques (Hutter et al. 2011; Kadioglu et al. 2010a). Results presented by (Vallati et al. 2015) suggest that purely categorical parametrisations are not indicated for the configuration of models, as they tend to fragment the configuration space and to introduce discontinuities. Those combined aspects make the exploration of the configuration space particularly challenging for learning approaches. For this reason, here we generate $`7`$ continuous parameters for configuring the order of clauses, and $`8`$ continuous parameters for configuring the order of variables in clauses. Each parameter corresponds to one of the aforementioned criteria, and they have to be combined to generate different possible orderings of clauses and literals in CNFs. Each continuous parameter in $`\mathcal{F}_c`$ and $`\mathcal{F}_m`$ has associated a real value in the interval $`[-10.0, +10.0]`$ which represents (in absolute value) the *weight* given to the corresponding ordering criterion. Concerning selectors, $`\mathit{ord\_lit}`$ can assume a Boolean value, 0 or 1, whereas $`\mathit{ord\_cl}`$ can be 0 if clauses must be ordered using only the features of the literals appearing in the clause, 1 if clauses must be ordered using only the features of the clause, 2 if clauses must be ordered using both the features of the literals and the features of the clauses. Thus, the configuration space is $`\mathcal{C} = [-10.0,+10.0]^{15} \times \{0, 1\} \times \{0, 1, 2\}`$. A (total) function $`\omega : \mathcal{F} \mapsto [-10.0,+10.0]`$ maps parameters in $`\mathcal{F}`$ to a weight, where $`\omega(\mathit{ord\_lit})`$ is restricted to be in $`\{0,1\}`$ and $`\omega(\mathit{ord\_cl})`$ is restricted to be in $`\{0,1,2\}`$, respectively.

The configuration criteria mentioned above can be used to order any CNF. In particular, given a CNF $`\varphi`$ and a weight function $`\omega`$, the corresponding configuration of the formula is obtained as follows. For each atom $`p`$ occurring in $`\varphi`$, an ordering score of $`p`$ is defined as:

``` math
\begin{equation}
\label{eq:ordering}O_{at}(p, \varphi, \omega) =  \sum_{c \in \mathcal{F}_m} (value(p, \varphi, c) \cdot \omega(c))
\end{equation}
```

where $`c`$ is a criterion for configuring literals’ order in the set $`\mathcal{F}_m`$ (i.e., from (m<a href="#item:sat:occ" data-reference-type="ref" data-reference="item:sat:occ">[item:sat:occ]</a>) to (m<a href="#item:sat:occallneg" data-reference-type="ref" data-reference="item:sat:occallneg">[item:sat:occallneg]</a>)), and $`value(p, \varphi, c)`$ is the numerical value of the corresponding aspect for the atom $`p`$. If $`\omega(\mathit{ord\_lit}) = 1`$, then, for every clause, the involved literals are ordered (in descending order) following the score $`O_{at}`$. Ties are broken following the order in the original CNF configuration. As it is apparent from equation (<a href="#eq:ordering" data-reference-type="ref" data-reference="eq:ordering">[eq:ordering]</a>), a positive (negative) value of $`\omega(c)`$ can be used to indicate that the aspect corresponding to the parameter $`c`$ is important for the SAT solver, and that literals with that aspect should be listed early (late) in the clause to improve performance. If $`\omega(\mathit{ord\_lit}) = 0`$, literals follow the order as in the provided initial CNF.

Similarly to what is presented in equation (<a href="#eq:ordering" data-reference-type="ref" data-reference="eq:ordering">[eq:ordering]</a>) for literals, clauses are ordered according to a corresponding score $`O_{cl}(\mathit{cl}, \varphi, \omega)`$, defined as follows:
``` math
\begin{equation}
\label{eq:ordering2}
    O_{cl}(\mathit{cl}, \varphi, \omega)=
    \begin{cases}
      \sum_{p \in \mathit{cl}^+ \cup \overline{\mathit{cl}^-}} O_{at}(p, \varphi, \omega) & \text{if}\ \omega(\mathit{ord\_cl})=0 \\
      \sum_{c \in \mathcal{F}_c} (\mathit{value}(\mathit{cl}, \varphi, c) \cdot \omega(c))  & \text{if}\ \omega(\mathit{ord\_cl})=1\\
      \sum_{p \in \mathit{cl}^+ \cup \overline{\mathit{cl}^-}} O_{at}(p, \varphi, \omega) +  \sum_{c \in \mathcal{F}_c} \mathit{value}(\mathit{cl}, \varphi, c) & \text{if}\ \omega(\mathit{ord\_cl})=2
    \end{cases}
\end{equation}
```

<figure id="fig:conf-sat" data-latex-placement="t">
<p><math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtable><mtr><mtd columnalign="left" style="text-align: left"></mtd><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝚙 𝚌𝚗𝚏 𝟻 𝟹</mtext></mtd><mtd columnalign="left" style="text-align: left"></mtd><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝚙 𝚌𝚗𝚏 𝟻 𝟹</mtext></mtd></mtr><mtr><mtd columnalign="left" style="text-align: left"><msub><mi>φ</mi><mrow><mi mathvariant="italic">𝑟</mi><mi mathvariant="italic">𝑢</mi><mi mathvariant="italic">𝑛</mi><mo mathvariant="italic">:</mo></mrow></msub></mtd><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝟷 -𝟹 𝟶</mtext></mtd><mtd columnalign="left" style="text-align: left"><mspace width="2.0em"></mspace><msub><mi>φ</mi><mrow><mi mathvariant="italic">𝑐</mi><mi mathvariant="italic">𝑜</mi><mi mathvariant="italic">𝑛</mi><mi mathvariant="italic">𝑓</mi><mo mathvariant="italic">:</mo></mrow></msub></mtd><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝟹 -𝟷 -𝟺 𝟸 𝟶</mtext></mtd></mtr><mtr><mtd columnalign="left" style="text-align: left"></mtd><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝟸 𝟹 -𝟷 -𝟺 𝟶</mtext></mtd><mtd columnalign="left" style="text-align: left"></mtd><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">-𝟺 -𝟻 𝟶</mtext></mtd></mtr><mtr><mtd columnalign="left" style="text-align: left"></mtd><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">-𝟻 -𝟺 𝟶</mtext></mtd><mtd columnalign="left" style="text-align: left"></mtd><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝟷 -𝟹 𝟶</mtext></mtd></mtr><mtr><mtd columnalign="left" style="text-align: left"></mtd></mtr></mtable><annotation encoding="application/x-tex">\begin{array}{llll}
&amp; \texttt{p cnf 5 3} &amp; &amp; \texttt{p cnf 5 3}\\
\varphi_{\mathit{run:}}&amp; \texttt{1 -3 0} &amp; \qquad\varphi_{\mathit{conf:}}&amp; \texttt{3 -1 -4 2 0}\\
&amp; \texttt{2 3 -1 -4 0} &amp; &amp; \texttt{-4 -5 0}\\
&amp; \texttt{-5 -4 0} &amp; &amp;\texttt{1 -3 0}\\
\end{array}</annotation></semantics></math></p>
<figcaption>The example CNF formula non configured (<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>φ</mi><mrow><mi>r</mi><mi>u</mi><mi>n</mi></mrow></msub><annotation encoding="application/x-tex">\varphi_{run}</annotation></semantics></math>), and the configured version (<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>φ</mi><mrow><mi mathvariant="italic">𝑐</mi><mi mathvariant="italic">𝑜</mi><mi mathvariant="italic">𝑛</mi><mi mathvariant="italic">𝑓</mi></mrow></msub><annotation encoding="application/x-tex">\varphi_{\mathit{conf}}</annotation></semantics></math>). Configuration has been done by listing clauses according to their length and the number of negative literals. Literals are listed following the number of clauses they are involved.</figcaption>
</figure>

<div class="Example">

**Example 5**. *Let us consider again the CNF $`\varphi_{run}`$ of Example <a href="#ex:cnf" data-reference-type="ref" data-reference="ex:cnf">1</a> and reported, using the DIMACS format, in Figure <a href="#fig:conf-sat" data-reference-type="ref" data-reference="fig:conf-sat">3</a>. Suppose that we are interested in listing clauses according to their length (criterion (c<a href="#item:sat:clauselength" data-reference-type="ref" data-reference="item:sat:clauselength">[item:sat:clauselength]</a>)) and to the number of involved negative literals (criterion (c<a href="#item:sat:neglits" data-reference-type="ref" data-reference="item:sat:neglits">[item:sat:neglits]</a>)). Similarly, we are interested in listing the literals of a clause according to the number of clauses in which they appear (criterion (m<a href="#item:sat:occ" data-reference-type="ref" data-reference="item:sat:occ">[item:sat:occ]</a>)). In this case, we have to set $`\omega(\mathit{size}) = 10.0`$, $`\omega(\mathit{negative}) = 10.0`$, $`\omega(\mathit{occ}) = 10.0`$, $`\omega(\mathit{ord\_lit}) = 1`$, and $`\omega(\mathit{ord\_cl}) = 1`$, whereas $`\omega(c) = 0.0`$ for all other criterion $`c`$ in $`\mathcal{F}`$. Then, $`O_{\mathit{cl}}("\texttt{2 3 -1 -4 0}", \varphi_{run}, \omega) = 60.0`$, since it involves 4 literals, and 2 of them are negative, thus $`4 \cdot 10.0 + 2 \cdot 10.0 = 60.0`$. According to the same criteria, $`O_{\mathit{cl}}("\texttt{1 -3 0}", \varphi_{run}, \omega) = 30.0`$. In a similar way, but considering the corresponding criterion, the score of literals can be calculated, and literals are then ordered accordingly in each clause. Result is $`\varphi_{\mathit{conf}}`$ reported in Figure <a href="#fig:conf-sat" data-reference-type="ref" data-reference="fig:conf-sat">3</a>. Note that the first line of the considered CNF formula is unmodified, as the DIMACS format require it to be the first, and to present information in a given order. $`\lhd`$*

</div>

The way in which the considered ordering criteria are combined, via equations (<a href="#eq:ordering" data-reference-type="ref" data-reference="eq:ordering">[eq:ordering]</a>) and (<a href="#eq:ordering2" data-reference-type="ref" data-reference="eq:ordering2">[eq:ordering2]</a>), gives a high degree of freedom for encoding and testing different configurations. Very specific aspects can be prioritised: for instance, it would be possible to present first clauses that are binary, and where both literals are positive, by penalising criterion (c<a href="#item:sat:neglits" data-reference-type="ref" data-reference="item:sat:neglits">[item:sat:neglits]</a>) and giving a high positive weight to criterion (c<a href="#item:sat:bin" data-reference-type="ref" data-reference="item:sat:bin">[item:sat:bin]</a>). Furthermore, additional criteria can be added, with no need to modify or update the overall configuration framework.

## Configuration of ASP Programs

In this subsection, instead, we turn our attention to the configuration of ASP programs. Similarly to SAT, we generate <a href="#item:end" data-reference-type="ref" data-reference="item:end">[item:end]</a> continuous parameters for configuring the order of rules and aggregates. Each parameter corresponds to a feature that is syntactic and easy to compute, and they have to be combined to generate different possible orderings of rules and aggregates. Each continuous parameter has an associated real value in the interval $`[-10.0, +10.0]`$ which represents (in absolute value) the *weight* given to the corresponding ordering criterion. The continuous parameters are detailed in the following:

1.  occurrences of a literal in heads ($`\mathit{head\_occ}`$) <span id="item:initocc" data-label="item:initocc"></span>

2.  occurrences of a literal in bodies ($`\mathit{body\_occ}`$)

3.  occurrences of a literal in positive part of bodies ($`\mathit{pos\_body\_occ}`$)

4.  occurrences of a literal in negative part of bodies ($`\mathit{neg\_body\_occ}`$)

5.  occurrences of a literal in bodies of "short" size ($`\mathit{short\_body\_occ}`$)

6.  occurrences of a literal in positive part of bodies of "short" size (*short_pos_body_occ*)

7.  occurrences of a literal in negative part of bodies of "short" size (*short_neg_body_occ*)

8.  occurrences of a literal in aggregates ($`\mathit{aggregate\_occ}`$)\
    <span id="item:endocc" data-label="item:endocc"></span>

9.  constraints ($`\mathit{constraints}`$)

10. normal rules ($`\mathit{normal}`$)

11. disjunctive rules ($`\mathit{disjunctive}`$)

12. choice rules ($`\mathit{choice}`$)

13. literals in the body ($`\mathit{body}`$)<span id="item:initothers" data-label="item:initothers"></span>

14. literals in the positive part of the body ($`\mathit{p\_body}`$)

15. literals in the negative body of the body ($`\mathit{n\_body}`$)

16. ratio between positive and negative body literals ($`\mathit{ratio\_pos\_neg}`$)

17. Horn bodies ($`\mathit{horn}`$)<span id="item:horn" data-label="item:horn"></span>

18. recursive atoms in heads ($`\mathit{rec\_head}`$)

19. recursive atoms in bodies ($`\mathit{rec\_body}`$)

20. binary or ternary rules ($`\mathit{short}`$)\
    <span id="item:endothers" data-label="item:endothers"></span>

21. aggregates ($`\mathit{aggregate}`$) <span id="item:aggr" data-label="item:aggr"></span>

22. aggregate size ($`\mathit{aggregate\_size}`$) <span id="item:aggrsize" data-label="item:aggrsize"></span>

23. ratio between aggregate size and bound ($`\mathit{aggregate\_ratio\_bound\_size}`$) <span id="item:end" data-label="item:end"></span>

<div class="function">

s := 0 s += $`|\{r \ :\  r \in \Pi, l \in H(r)\}| * \omega(\mathit{head\_occ})`$ <span id="ln:init_occ" data-label="ln:init_occ"></span> s += $`|\{r \ :\  r \in \Pi, l \in B(r)\}| * \omega(\mathit{body\_occ})`$ s += $`|\{r \ :\  r \in \Pi, l \in B(r)^+\}| * \omega(\mathit{pos\_body\_occ})`$ <span id="ln:posbodyocc" data-label="ln:posbodyocc"></span> s += $`|\{r \ :\  r \in \Pi, l \in B(r)^-\}| * \omega(\mathit{neg\_body\_occ})`$ s += $`|\{r \ :\  r \in \Pi, l \in B(r), |B(r)| \leq 2\}| * \omega(\mathit{short\_body\_occ})`$ s += $`|\{r \ :\  r \in \Pi, l \in B(r)^+, |B(r)| \leq 2\}| * \omega(\mathit{short\_pos\_body\_occ})`$ s += $`|\{r \ :\  r \in \Pi, l \in B(r)^-, |B(r)| \leq 2\}| * \omega(\mathit{short\_neg\_body\_occ})`$ s += $`|\{p \ :\ p \in \mathit{atoms}(\Pi), \mathit{p\ is\ an\ aggregate\ atom}, l \in \mathit{lits}(p)\}| * \omega(\mathit{aggregate\_occ})`$ <span id="ln:end_occ" data-label="ln:end_occ"></span> s;

</div>

<div class="function">

s := 0 <span id="ln:initor" data-label="ln:initor"></span> <span id="ln:endor" data-label="ln:endor"></span>

s += $`|B(r)| * \omega(body)`$ + $`|B(r)^+| * \omega(p\_body)`$ + $`|B(r)^-| * \omega(\mathit{n\_body})`$ <span id="ln:body" data-label="ln:body"></span> s += ($`|B(r)^+| \div |B(r)^-|`$) $`*`$ $`\omega(\mathit{ratio\_pos\_neg})`$ <span id="ln:ratio" data-label="ln:ratio"></span> s += $`\omega(\mathit{horn})`$ <span id="ln:horn" data-label="ln:horn"></span> s += $`|\{p \in H(r) |\ p\ is\ recursive\}| * \omega(\mathit{rec\_head})`$ <span id="ln:rechead" data-label="ln:rechead"></span> s += $`|\{l \in B(r) |\ l\ is\ recursive\}| * \omega(\mathit{rec\_body})`$ <span id="ln:recbody" data-label="ln:recbody"></span> s+= $`\omega(\mathit{short})`$ s += $`(\sum_{l \in H(r) \cup B(r)}`$ <a href="#fn:occ" data-reference-type="ref" data-reference="fn:occ">[fn:occ]</a>($`\Pi`$, $`l`$, $`\omega`$)) $`\div\ (|H(r)| + |B(r)|)`$<span id="ln:sumocc" data-label="ln:sumocc"></span> s;

</div>

<div class="function">

s := $`t_2 * \omega(aggregate) + |\mathit{lits(p)}| * \omega(\mathit{aggregate\_size})`$ <span id="ln:initaggr" data-label="ln:initaggr"></span> s += $`(bound(p) \div \sum_{(w, l) \in \mathit{elem}(p)} w) * \omega(\mathit{aggregate\_ratio\_bound\_size})`$ <span id="ln:boundsize" data-label="ln:boundsize"></span> s += $`(\sum_{l \in \mathit{lits}(p)}`$ <a href="#fn:occ" data-reference-type="ref" data-reference="fn:occ">[fn:occ]</a>($`\Pi`$, $`l`$, $`\omega`$)) $`\div`$ $`|\mathit{lits(p)}|`$ <span id="ln:occaggr" data-label="ln:occaggr"></span> s;

</div>

Given the structure of ASP programs, richer than SAT formulae, it is not as straightforward and compact to calculate scores as for SAT formulae; in order to calculate the final score, we have introduced three functions <a href="#fn:occ" data-reference-type="ref" data-reference="fn:occ">[fn:occ]</a>, <a href="#fn:rule" data-reference-type="ref" data-reference="fn:rule">[fn:rule]</a> and <a href="#fn:aggr" data-reference-type="ref" data-reference="fn:aggr">[fn:aggr]</a> for calculating scores for literals, rules and aggregate atoms, respectively, that take as input a program, an element (a literal, a rule or an aggregate atom, respectively), and a weight function $`\omega : \mathcal{F} \mapsto [-10.0, 10.0]`$, where $`\mathcal{F} = \{\mathit{head\_occ}, \mathit{body\_occ}, \ldots, \mathit{aggregate\_ratio\_bound\_size}\}`$, i.e., it includes all the features reported from (k<a href="#item:initocc" data-reference-type="ref" data-reference="item:initocc">[item:initocc]</a>) to (k<a href="#item:end" data-reference-type="ref" data-reference="item:end">[item:end]</a>). The output of the three functions is the score of the element, computed as a sum of individual contributions brought by the features linked to the element. The score of rules and aggregates is later on used to order the rules of ASP programs.

#### Function <a href="#fn:occ" data-reference-type="ref" data-reference="fn:occ">[fn:occ]</a>

computes the score of a given literal $`l`$ by summing up, from line <a href="#ln:init_occ" data-reference-type="ref" data-reference="ln:init_occ">[ln:init_occ]</a> to <a href="#ln:end_occ" data-reference-type="ref" data-reference="ln:end_occ">[ln:end_occ]</a>, all single contributions of features (k<a href="#item:initocc" data-reference-type="ref" data-reference="item:initocc">[item:initocc]</a>)–(k<a href="#item:endocc" data-reference-type="ref" data-reference="item:endocc">[item:endocc]</a>), by multiplying the number of times $`l`$ "falls" in the category described by the respective feature to the weight of the feature. As an example, line <a href="#ln:posbodyocc" data-reference-type="ref" data-reference="ln:posbodyocc">[ln:posbodyocc]</a>, related to feature $`\mathit{pos\_body\_occ}`$, gives a contribution to $`s`$ obtained by multiplying the number of times literal $`l`$ occurs in positive bodies of the program $`\Pi`$ and the weight of the feature.

#### Function <a href="#fn:rule" data-reference-type="ref" data-reference="fn:rule">[fn:rule]</a>

computes the score of a rule $`r`$. Depending of whether $`r`$ is a constraint, a normal or disjunctive, or a choice rule, one of the lines from <a href="#ln:initor" data-reference-type="ref" data-reference="ln:initor">[ln:initor]</a> to <a href="#ln:endor" data-reference-type="ref" data-reference="ln:endor">[ln:endor]</a> is activated. If $`r`$ is a choice, an additional factor $`t_1`$ is considered, which is an arbitrary large value, set to $`10^5`$ in our experiments, and (from the configuration side) means to put priorities to such rules. Then, lines from <a href="#ln:body" data-reference-type="ref" data-reference="ln:body">[ln:body]</a> to <a href="#ln:sumocc" data-reference-type="ref" data-reference="ln:sumocc">[ln:sumocc]</a> contribute further to the score, as a bonus, for features (k<a href="#item:initothers" data-reference-type="ref" data-reference="item:initothers">[item:initothers]</a>)–(k<a href="#item:endothers" data-reference-type="ref" data-reference="item:endothers">[item:endothers]</a>): lines <a href="#ln:body" data-reference-type="ref" data-reference="ln:body">[ln:body]</a>, <a href="#ln:rechead" data-reference-type="ref" data-reference="ln:rechead">[ln:rechead]</a>, and <a href="#ln:recbody" data-reference-type="ref" data-reference="ln:recbody">[ln:recbody]</a> work similarly as within function <a href="#fn:occ" data-reference-type="ref" data-reference="fn:occ">[fn:occ]</a>, while lines <a href="#ln:ratio" data-reference-type="ref" data-reference="ln:ratio">[ln:ratio]</a>, <a href="#ln:horn" data-reference-type="ref" data-reference="ln:horn">[ln:horn]</a>, and <a href="#ln:short" data-reference-type="ref" data-reference="ln:short">[ln:short]</a> behave similarly to lines <a href="#ln:initor" data-reference-type="ref" data-reference="ln:initor">[ln:initor]</a>-<a href="#ln:endor" data-reference-type="ref" data-reference="ln:endor">[ln:endor]</a> in this function for the respective feature. Finally, line <a href="#ln:sumocc" data-reference-type="ref" data-reference="ln:sumocc">[ln:sumocc]</a> employs function <a href="#fn:occ" data-reference-type="ref" data-reference="fn:occ">[fn:occ]</a> to compute a score that is later on divided by the number of literals appearing in the rule.

#### Function <a href="#fn:aggr" data-reference-type="ref" data-reference="fn:aggr">[fn:aggr]</a>

computes the score for an aggregate atom $`a`$. In particular, line <a href="#ln:initaggr" data-reference-type="ref" data-reference="ln:initaggr">[ln:initaggr]</a> takes into account features (k<a href="#item:aggr" data-reference-type="ref" data-reference="item:aggr">[item:aggr]</a>) and (k<a href="#item:aggrsize" data-reference-type="ref" data-reference="item:aggrsize">[item:aggrsize]</a>), related to the presence of aggregates and its size, giving a high reward (value $`t_2`$ set to $`10^5`$) to the presence of aggregates as for choice rules before, line <a href="#ln:boundsize" data-reference-type="ref" data-reference="ln:boundsize">[ln:boundsize]</a> considers the ratio between bound and size of the aggregate, while line <a href="#ln:occaggr" data-reference-type="ref" data-reference="ln:occaggr">[ln:occaggr]</a> has a similar behaviour as of line <a href="#ln:sumocc" data-reference-type="ref" data-reference="ln:sumocc">[ln:sumocc]</a> of the function <a href="#fn:rule" data-reference-type="ref" data-reference="fn:rule">[fn:rule]</a>.

<figure id="fig:conf-asp" data-latex-placement="t">
<p><math display="block" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mtable><mtr><mtd columnalign="left" style="text-align: left"></mtd><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝟾 𝟸 𝟸 𝟹 𝟶 𝟶</mtext></mtd><mtd columnalign="left" style="text-align: left"></mtd><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝟻 𝟼 𝟽 𝟹 𝟶 𝟹 𝟻 𝟸 𝟷 𝟸 𝟺</mtext></mtd></mtr><mtr><mtd columnalign="left" style="text-align: left"><msub><mi mathvariant="normal">Π</mi><mrow><mi mathvariant="italic">𝑟</mi><mi mathvariant="italic">𝑢</mi><mi mathvariant="italic">𝑛</mi></mrow></msub><mo>:</mo></mtd><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝟾 𝟸 𝟺 𝟻 𝟸 𝟷 𝟸 𝟹</mtext></mtd><mtd columnalign="left" style="text-align: left"><mspace width="2.0em"></mspace><msub><mi mathvariant="normal">Π</mi><mrow><mi mathvariant="italic">𝑐</mi><mi mathvariant="italic">𝑜</mi><mi mathvariant="italic">𝑛</mi><mi mathvariant="italic">𝑓</mi></mrow></msub><mo>:</mo></mtd><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝟾 𝟸 𝟸 𝟹 𝟶 𝟶</mtext></mtd></mtr><mtr><mtd columnalign="left" style="text-align: left"></mtd><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝟻 𝟼 𝟽 𝟹 𝟶 𝟹 𝟻 𝟸 𝟷 𝟸 𝟺</mtext></mtd><mtd columnalign="left" style="text-align: left"></mtd><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝟾 𝟸 𝟺 𝟻 𝟸 𝟷 𝟸 𝟹</mtext></mtd></mtr><mtr><mtd columnalign="left" style="text-align: left"></mtd><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝟷 𝟽 𝟷 𝟶 𝟼</mtext></mtd><mtd columnalign="left" style="text-align: left"></mtd><mtd columnalign="left" style="text-align: left"><mtext mathvariant="monospace">𝟷 𝟽 𝟷 𝟶 𝟼</mtext></mtd></mtr><mtr><mtd columnalign="left" style="text-align: left"></mtd><mtd columnalign="left" style="text-align: left"><mspace width="2.0em"></mspace><mi>⋮</mi></mtd><mtd columnalign="left" style="text-align: left"></mtd><mtd columnalign="left" style="text-align: left"><mspace width="2.0em"></mspace><mi>⋮</mi></mtd></mtr><mtr><mtd columnalign="left" style="text-align: left"></mtd></mtr></mtable><annotation encoding="application/x-tex">\begin{array}{llll}
&amp; \texttt{8 2 2 3 0 0} &amp; &amp; \texttt{5 6 7 3 0 3 5 2 1 2 4} \\
\Pi_{\mathit{run}}:&amp; \texttt{8 2 4 5 2 1 2 3} &amp; \qquad \Pi_{\mathit{conf}}: &amp; \texttt{8 2 2 3 0 0}\\
&amp; \texttt{5 6 7 3 0 3 5 2 1 2 4} &amp; &amp; \texttt{8 2 4 5 2 1 2 3}\\
&amp; \texttt{1 7 1 0 6} &amp; &amp; \texttt{1 7 1 0 6}\\
&amp; \qquad \vdots &amp; &amp; \qquad \vdots\\
\end{array}</annotation></semantics></math></p>
<figcaption>The example ASP program non configured (<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi mathvariant="normal">Π</mi><mrow><mi>r</mi><mi>u</mi><mi>n</mi></mrow></msub><annotation encoding="application/x-tex">\Pi_{run}</annotation></semantics></math>), and the configured version (<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi mathvariant="normal">Π</mi><mrow><mi mathvariant="italic">𝑐</mi><mi mathvariant="italic">𝑜</mi><mi mathvariant="italic">𝑛</mi><mi mathvariant="italic">𝑓</mi></mrow></msub><annotation encoding="application/x-tex">\Pi_{\mathit{conf}}</annotation></semantics></math>). Configuration has been done by preferring aggregates and rules with literals occurring in many negative bodies.</figcaption>
</figure>

<div class="Example">

**Example 6**. *Consider again the program $`\Pi_{run}`$ of Example <a href="#ex:asp" data-reference-type="ref" data-reference="ex:asp">2</a> and its lparse representation, reported in Figure <a href="#fig:conf-asp" data-reference-type="ref" data-reference="fig:conf-asp">4</a>. Suppose that we are interested in ordering the program by giving a high priority to aggregates and then to give additional priorities to rules according to the atoms that occur in negative bodies. This can be done by leaving all the parameters to the default value $`0.0`$, but $`\omega(\mathit{aggregate})`$ and $`\omega(\mathit{p\_body})`$ that are both set to 10.0. In particular, the atom with id 2 occurs in the negative body of the second rule of $`\Pi_{run}`$, while other atoms do not occur in the negative body. Thus, <a href="#fn:occ" data-reference-type="ref" data-reference="fn:occ">[fn:occ]</a>(2, $`\Pi_{run}`$, $`\omega`$) returns 10.0, whereas <a href="#fn:occ" data-reference-type="ref" data-reference="fn:occ">[fn:occ]</a>($`l`$, $`\Pi_{run}`$, $`\omega`$) returns 0.0 for $`l \in \{1,3,4,5,6,7\}`$. Then, <a href="#fn:rule" data-reference-type="ref" data-reference="fn:rule">[fn:rule]</a>("8 2 2 3 0 0", $`\Pi_{run}`$, $`\omega`$) and <a href="#fn:rule" data-reference-type="ref" data-reference="fn:rule">[fn:rule]</a>("8 2 4 5 2 1 2 3", $`\Pi_{run}`$, $`\omega`$) return 5.0 and 2.5, respectively, whereas <a href="#fn:rule" data-reference-type="ref" data-reference="fn:rule">[fn:rule]</a>("1 7 1 0 6", $`\Pi_{run}`$, $`\omega`$) returns 0.0, and <a href="#fn:aggr" data-reference-type="ref" data-reference="fn:aggr">[fn:aggr]</a>("5 6 7 3 0 3 5 2 1 2 4", $`\Pi_{run}`$, $`\omega`$) returns 100003.33. Result is $`\Pi_{\mathit{conf}}`$ reported in Figure <a href="#fig:conf-asp" data-reference-type="ref" data-reference="fig:conf-asp">4</a>. $`\lhd`$*

</div>

# Experimental Analysis

This experimental analysis aims at evaluating the impact of the proposed automated approach for performing the configuration of knowledge models, on state-of-the-art domain-independent solvers’ performance from SAT and ASP.

## Experimental Settings

In this work we use the state-of-the-art SMAC (Hutter et al. 2011) configuration approach for identifying a configuration of the knowledge model, that aims at improving the number of solved instances and the PAR10 performance of a given solver. PAR10 is the average runtime where unsolved instances count as $`10 \times`$ cutoff time. PAR10 is a metric commonly exploited in machine learning and algorithm configuration techniques, as it allows to consider coverage and runtime at the same time (Eggensperger et al. 2019).

For each solver, a benchmark-set specific configuration was generated using SMAC 2.08. A dedicated script, either in Python 2.7 or in C++, is used as a wrapper for extracting information from a knowledge model and, according to the parameters’ values, reconfigure it and provide it as input for the solver.

Experiments, on both SAT and ASP instances, were run on a machine executing Linux Ubuntu 4.4.0-104 and equipped with Intel Xeon 2.50 Ghz processors. Each SMAC configuration process, i.e., for each pair $`\langle solver, benchmark\ set\rangle`$, has been given a budget of 7 sequential CPU-time days, and run on a dedicated processor.

To compare performance, as mentioned we rely on the number of solved instances, the PAR10, and the IPC score. For a solver $`\cal R`$ and an instance $`p`$ to be solved, *Score*$`({\cal R},p)`$ is defined as:
``` math
\begin{eqnarray*}
\hspace{-0.3cm}
  {\textrm Score}({\cal R},p) =
  \left\{ 
  \begin{array}{ll} \vspace{0.15cm}
    0  \hspace{1.3cm} & \mbox{\small \it if $p$ is unsolved} \\ 
    \frac{1}{1+ \log_{10}(\frac{T_{p}({\cal R})}{T^*_{p}})} & \mbox{\small \it otherwise} \\ 
  \end{array}
\right.\\
\end{eqnarray*}
```

where $`T^*_{p}`$ is the minimum amount of time required by any compared system to solve the instance, and $`T_{p}({\cal R})`$ denotes the CPU time required by $`\cal R`$ to solve the instance $`p`$. Higher values of the score indicate better performance, where the best performing solver obtains a score equals to 1.

All the executables, benchmarks, instances, and generators used in the experiments are available at <https://www.mat.unical.it/~dodaro/research/aspsatconfig>.

## Configuration of SAT Formulae

We selected 3 SAT solvers, based on their performance in recent SAT competitions and their widespread use: <span class="smallcaps">cadical</span> version sc17 (Biere 2017), <span class="smallcaps">glucose</span> 4.0 (Audemard et al. 2013), and <span class="smallcaps">lingeling</span> version bbc (Biere 2017).

In designing this part of the experimental analysis, we followed the Configurable SAT Solver Challenge (CSSC) (Hutter et al. 2017). The competition aimed at evaluating to which extent SAT solvers’ performance can be improved by algorithm configuration for solving instances from a given class of benchmarks. In that, the CSSC goals are similar to the goals of this experimental analysis, i.e., assessing how performance can be improved via configuration, thus their experimental settings are deemed to be appropriate for our analysis. However, CSSC focused on the configuration of SAT solvers’ behaviour by modifying exposed parameters of solvers. In this work we do not directly manipulate the behaviour of SAT solvers via exposed parameters, but we focus on the impact that the configuration of a CNF formula can have on solvers.

Following CSSC settings, a cutoff of 5 CPU-time minutes, and a memory limit of 8 GB of RAM, has been set for each solver run on both training and testing instances. This is due to the fact that many solvers have runtime distributions with heavy tails (Gomes et al. 2000), and that practitioners often use many instances and relatively short runtimes to benchmark solvers for a new application domain (Hutter et al. 2017). There is also evidence that rankings of solvers in SAT competitions would remain similar if shorter runtimes are enforced (Hutter et al. 2010).

We chose benchmark sets from the CSSC 2014 edition (Hutter et al. 2017), and the benchmarks used in the Agile track of the 2016 SAT competition.[^2] These two competitions provide benchmarks that can highlight the importance of configuration (CSSC) even though a different type of configuration than the one considered in this paper and that include instances that have to be solved quickly (Agile). In particular, CSSC benchmarks can allow us to compare the impact of the proposed CNF configuration with regard to the solvers’ configuration.

Selected CSSC 2014 benchmark sets include: Circuit Fuzz (Industrial track), 3cnf, K3 (Random SAT+UNSAT Track), and Queens and Low Autocorrelation Binary Sequence (Crafted track).[^3] Benchmark sets were selected in order to cover most of the tracks considered in CSSC, and by checking that at least 20% of the instances were solvable by considered solvers, when run on the default CNFs. Benchmarks were randomly divided into training and testing instances, aiming at having between 150-300 instances for testing purposes, and a similar amount of benchmarks for training. The size of each testing set is shown in Table <a href="#tab:exp1" data-reference-type="ref" data-reference="tab:exp1">1</a>.

<table id="tab:exp1">
<caption>Number of solved instances of the selected solvers on the considered benchmark set when running on the default and on the configured CNFs. Bold indicates the best result.</caption>
<thead>
<tr>
<th style="text-align: left;"></th>
<th style="text-align: right;"></th>
<th colspan="2" style="text-align: center;"><span class="smallcaps">cadical</span></th>
<th colspan="2" style="text-align: center;"><span class="smallcaps">glucose</span></th>
<th colspan="2" style="text-align: center;"><span class="smallcaps">lingeling</span></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>3-4</span> Problem</td>
<td style="text-align: right;">#</td>
<td style="text-align: right;">Def.</td>
<td style="text-align: right;">Conf.</td>
<td style="text-align: right;">Def.</td>
<td style="text-align: right;">Conf.</td>
<td style="text-align: right;">Def.</td>
<td style="text-align: right;">Conf.</td>
</tr>
<tr>
<td style="text-align: left;"><span>1-8</span> K3</td>
<td style="text-align: right;">150</td>
<td style="text-align: right;">61</td>
<td style="text-align: right;"><strong>66</strong></td>
<td style="text-align: right;">78</td>
<td style="text-align: right;"><strong>81</strong></td>
<td style="text-align: right;">74</td>
<td style="text-align: right;"><strong>75</strong></td>
</tr>
<tr>
<td style="text-align: left;">3cnf</td>
<td style="text-align: right;">250</td>
<td style="text-align: right;">31</td>
<td style="text-align: right;"><strong>34</strong></td>
<td style="text-align: right;">116</td>
<td style="text-align: right;"><strong>119</strong></td>
<td style="text-align: right;">37</td>
<td style="text-align: right;"><strong>40</strong></td>
</tr>
<tr>
<td style="text-align: left;">Queens</td>
<td style="text-align: right;">150</td>
<td style="text-align: right;">140</td>
<td style="text-align: right;"><strong>141</strong></td>
<td style="text-align: right;">124</td>
<td style="text-align: right;"><strong>125</strong></td>
<td style="text-align: right;">126</td>
<td style="text-align: right;"><strong>127</strong></td>
</tr>
<tr>
<td style="text-align: left;">Low Autocorrelation</td>
<td style="text-align: right;">300</td>
<td style="text-align: right;">182</td>
<td style="text-align: right;"><strong>184</strong></td>
<td style="text-align: right;">185</td>
<td style="text-align: right;"><strong>191</strong></td>
<td style="text-align: right;">177</td>
<td style="text-align: right;"><strong>180</strong></td>
</tr>
<tr>
<td style="text-align: left;">Circuit Fuzz</td>
<td style="text-align: right;">185</td>
<td style="text-align: right;">166</td>
<td style="text-align: right;"><strong>168</strong></td>
<td style="text-align: right;">176</td>
<td style="text-align: right;">176</td>
<td style="text-align: right;">173</td>
<td style="text-align: right;"><strong>175</strong></td>
</tr>
<tr>
<td style="text-align: left;">Agile16</td>
<td style="text-align: right;">250</td>
<td style="text-align: right;">219</td>
<td style="text-align: right;"><strong>221</strong></td>
<td style="text-align: right;">226</td>
<td style="text-align: right;"><strong>231</strong></td>
<td style="text-align: right;">195</td>
<td style="text-align: right;"><strong>202</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span>1-8</span> Total</td>
<td style="text-align: right;">1285</td>
<td style="text-align: right;">799</td>
<td style="text-align: right;"><strong>814</strong></td>
<td style="text-align: right;">905</td>
<td style="text-align: right;"><strong>923</strong></td>
<td style="text-align: right;">782</td>
<td style="text-align: right;"><strong>799</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span>1-8</span></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
</tr>
</tbody>
</table>

Table <a href="#tab:exp1" data-reference-type="ref" data-reference="tab:exp1">1</a> summarises the results of the selected SAT solvers on the considered benchmark sets. Results are presented in terms of the number of timeouts on testing instances, achieved by solvers run using either the default or the configured CNFs. Indeed, all of the considered solvers benefited from the configuration of the CNFs. Improvements vary according to the benchmark sets: the Agile16 set is, in general, the set where the solvers gained more by the use of configured CNFs. Remarkably, the improvements observed in Table <a href="#tab:exp1" data-reference-type="ref" data-reference="tab:exp1">1</a> are comparable to those achieved in CSSC 2013 and 2014, that were achieved by configuring the solvers’ behaviour (Hutter et al. 2017). In fact, these results may confirm our intuition that the way in which clauses and literals are ordered has an impact on the way in which solvers explore the search space. Listing “important” clauses earlier may lead the solver to tackle complex situations early in the search process, making it then easier to find a solution. In that, it may be argued that a solver’s behaviour can be controlled internally, by modifying its exposed parameters, and externally by ordering the CNF in a suitable way.

Interestingly, the overall results (last row of Table <a href="#tab:exp1" data-reference-type="ref" data-reference="tab:exp1">1</a>) indicate that the CNF configuration does not affect all the solvers in a similar way, and that can potentially lead to rank inversions in competitions or comparisons. This is the case of <span class="smallcaps">lingeling</span> (on configured formulae) and <span class="smallcaps">cadical</span> on "default" formulae. This may suggest that current competitions could benefit by exploiting a solver-specific configuration, in order to mitigate any implicit bias due to the particular CNF configuration exploited. Randomly listing clauses and variables may of course remove some bias, but it can also be the case that different biases are introduced. In that sense, allowing solvers to be provided with a specifically-configured CNF may lead to a better comparison of performance. Finally, it is worth noting that the way in which the CNFs are configured varies significantly between solvers, as well as according to the benchmark set. In other words, there is not a single ordering that allows to maximise the performance of all the SAT solvers at once.

<table id="tab:exp3">
<caption>Results of the selected solvers on the considered benchmark sets. For each solver and benchmark, we show the IPC score achieved when running on the default and on the configured CNFs. Bold indicates the best result. Results of different solvers cannot be directly compared.</caption>
<thead>
<tr>
<th style="text-align: left;"></th>
<th colspan="2" style="text-align: center;"><span class="smallcaps">cadical</span></th>
<th colspan="2" style="text-align: center;"><span class="smallcaps">glucose</span></th>
<th colspan="2" style="text-align: center;"><span class="smallcaps">lingeling</span></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>2-3</span> Problem</td>
<td style="text-align: right;">Def.</td>
<td style="text-align: right;">Conf.</td>
<td style="text-align: right;">Def.</td>
<td style="text-align: right;">Conf.</td>
<td style="text-align: right;">Def.</td>
<td style="text-align: right;">Conf.</td>
</tr>
<tr>
<td style="text-align: left;"><span>1-7</span> K3</td>
<td style="text-align: right;">56.7</td>
<td style="text-align: right;"><strong>59.9</strong></td>
<td style="text-align: right;">71.3</td>
<td style="text-align: right;"><strong>76.3</strong></td>
<td style="text-align: right;">67.8</td>
<td style="text-align: right;"><strong>68.6</strong></td>
</tr>
<tr>
<td style="text-align: left;">3cnf</td>
<td style="text-align: right;">27.3</td>
<td style="text-align: right;"><strong>31.6</strong></td>
<td style="text-align: right;">106.6</td>
<td style="text-align: right;"><strong>107.0</strong></td>
<td style="text-align: right;">33.6</td>
<td style="text-align: right;"><strong>35.9</strong></td>
</tr>
<tr>
<td style="text-align: left;">Queens</td>
<td style="text-align: right;">136.5</td>
<td style="text-align: right;"><strong>137.6</strong></td>
<td style="text-align: right;">119.3</td>
<td style="text-align: right;"><strong>121.1</strong></td>
<td style="text-align: right;">120.6</td>
<td style="text-align: right;"><strong>122.9</strong></td>
</tr>
<tr>
<td style="text-align: left;">Low Autocorrelation</td>
<td style="text-align: right;">171.8</td>
<td style="text-align: right;"><strong>173.4</strong></td>
<td style="text-align: right;">177.2</td>
<td style="text-align: right;"><strong>183.7</strong></td>
<td style="text-align: right;">171.0</td>
<td style="text-align: right;"><strong>175.3</strong></td>
</tr>
<tr>
<td style="text-align: left;">Circuit Fuzz</td>
<td style="text-align: right;">156.3</td>
<td style="text-align: right;"><strong>160.8</strong></td>
<td style="text-align: right;">175.2</td>
<td style="text-align: right;"><strong>175.3</strong></td>
<td style="text-align: right;">161.3</td>
<td style="text-align: right;"><strong>164.3</strong></td>
</tr>
<tr>
<td style="text-align: left;">Agile16</td>
<td style="text-align: right;">208.1</td>
<td style="text-align: right;"><strong>211.3</strong></td>
<td style="text-align: right;">209.1</td>
<td style="text-align: right;"><strong>215.9</strong></td>
<td style="text-align: right;">188.6</td>
<td style="text-align: right;"><strong>196.6</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span>1-7</span> Total</td>
<td style="text-align: right;">756.7</td>
<td style="text-align: right;"><strong>774.6</strong></td>
<td style="text-align: right;">858.7</td>
<td style="text-align: right;"><strong>879.3</strong></td>
<td style="text-align: right;">742.9</td>
<td style="text-align: right;"><strong>763.6</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span>1-7</span></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
</tr>
</tbody>
</table>

<table id="tab:exppar10">
<caption>Results of the selected solvers on the considered benchmark sets. For each solver and benchmark, we show the PAR10 score achieved when running on the default and on the configured CNFs. Bold indicates the best result.</caption>
<thead>
<tr>
<th style="text-align: left;"></th>
<th colspan="2" style="text-align: center;"><span class="smallcaps">cadical</span></th>
<th colspan="2" style="text-align: center;"><span class="smallcaps">glucose</span></th>
<th colspan="2" style="text-align: center;"><span class="smallcaps">lingeling</span></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>2-3</span> Problem</td>
<td style="text-align: right;">Def.</td>
<td style="text-align: right;">Conf.</td>
<td style="text-align: right;">Def.</td>
<td style="text-align: right;">Conf.</td>
<td style="text-align: right;">Def.</td>
<td style="text-align: right;">Conf.</td>
</tr>
<tr>
<td style="text-align: left;"><span>1-7</span> K3</td>
<td style="text-align: right;">1788.9</td>
<td style="text-align: right;"><strong>1692.8</strong></td>
<td style="text-align: right;">1448.7</td>
<td style="text-align: right;"><strong>1391.1</strong></td>
<td style="text-align: right;">1538.8</td>
<td style="text-align: right;"><strong>1521.5</strong></td>
</tr>
<tr>
<td style="text-align: left;">3cnf</td>
<td style="text-align: right;">2640.7</td>
<td style="text-align: right;"><strong>2601.8</strong></td>
<td style="text-align: right;">1660.5</td>
<td style="text-align: right;"><strong>1629.2</strong></td>
<td style="text-align: right;">2569.9</td>
<td style="text-align: right;"><strong>2534.7</strong></td>
</tr>
<tr>
<td style="text-align: left;">Queens</td>
<td style="text-align: right;">217.2</td>
<td style="text-align: right;"><strong>196.3</strong></td>
<td style="text-align: right;">526.3</td>
<td style="text-align: right;"><strong>507.6</strong></td>
<td style="text-align: right;">495.2</td>
<td style="text-align: right;"><strong>476.1</strong></td>
</tr>
<tr>
<td style="text-align: left;">Low Autocorrelation</td>
<td style="text-align: right;">1184.8</td>
<td style="text-align: right;"><strong>1166.3</strong></td>
<td style="text-align: right;">1155.0</td>
<td style="text-align: right;"><strong>1099.6</strong></td>
<td style="text-align: right;">1236.6</td>
<td style="text-align: right;"><strong>1208.9</strong></td>
</tr>
<tr>
<td style="text-align: left;">Circuit Fuzz</td>
<td style="text-align: right;">324.7</td>
<td style="text-align: right;"><strong>294.1</strong></td>
<td style="text-align: right;"><strong>159.4</strong></td>
<td style="text-align: right;">159.5</td>
<td style="text-align: right;">216.1</td>
<td style="text-align: right;"><strong>199.3</strong></td>
</tr>
<tr>
<td style="text-align: left;">Agile16</td>
<td style="text-align: right;">417.7</td>
<td style="text-align: right;"><strong>391.0</strong></td>
<td style="text-align: right;">327.2</td>
<td style="text-align: right;"><strong>277.1</strong></td>
<td style="text-align: right;">707.6</td>
<td style="text-align: right;"><strong>628.8</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span>1-7</span></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
</tr>
</tbody>
</table>

In Tables <a href="#tab:exp3" data-reference-type="ref" data-reference="tab:exp3">2</a> and <a href="#tab:exppar10" data-reference-type="ref" data-reference="tab:exppar10">3</a> the performance of a solver run on the default and configured formulae are compared in terms of IPC score and PAR10. Results indicate that the configuration provides, for most of the benchmark sets, a noticeable improvement.

To shed some light on the most relevant aspects of the SAT formula configuration, we assessed the importance of parameters in the considered configurations using the fANOVA tool (Hutter, Hoos, et al. 2014). We observed that in most of the cases, improvements are mainly due to the effect of the correct configuration of a single criterion, rather than to the interaction of two or more criteria together. In terms of clauses, parameters controlling the weight of criteria (c<a href="#item:sat:poslits" data-reference-type="ref" data-reference="item:sat:poslits">[item:sat:poslits]</a>) and (c<a href="#item:sat:neglits" data-reference-type="ref" data-reference="item:sat:neglits">[item:sat:neglits]</a>) are deemed to be the most important: in other words, the number of positive (or negative) literals that are involved in a clause are a very important aspect for the performance of SAT solvers. The solver that can gain the most by ordering the clauses is <span class="smallcaps">lingeling</span>. In particular, this solver shows best performance when clauses with a large number of negative literals are listed early.

Parameters related to criteria (m<a href="#item:sat:averagesize" data-reference-type="ref" data-reference="item:sat:averagesize">[item:sat:averagesize]</a>), (m<a href="#item:sat:occneg" data-reference-type="ref" data-reference="item:sat:occneg">[item:sat:occneg]</a>), and (m<a href="#item:sat:occallneg" data-reference-type="ref" data-reference="item:sat:occallneg">[item:sat:occallneg]</a>) have shown to have a significant impact with regard to the literals’ ordering in clauses. For <span class="smallcaps">glucose</span> and <span class="smallcaps">cadical</span>, criterion (m2), i.e., the average size of the clauses in which the literal is involved, is the most important single criterion that has to be correctly configured. However, it is a bit hard to derive some general rules, as their impact on orderings vary significantly with regard to the solver and the benchmark set.

Generally speaking, also in the light of the criteria that are most important for clauses, the ordering of literals appears to be the most important in a CNF formulae: this is also because, in many cases, clauses are ordered according to the (separately-calculated) weight of the involved literals. This behaviour can be due to the way in which data structures are generated by solvers: usually literals are the main element, that is also the focus of heuristic search used by SAT solvers. Instead, clauses from the CNF tend to have a less marked importance during the exploration of the search space, as they are related to literals mostly via lists, and are exploited only for checking satisfiability and performing unit propagation. Clauses learnt during the search process are not included in our analysis, as they are not part of the CNF formula–but are generated online by the solver.

Finally, we want to test if there is a single general configuration that improves the performance of a solver on any formula, despite of the benchmark and underlying structure. Therefore, we trained each of the considered solvers on a training set composed by an equal proportion of instances from each of the 6 benchmark sets. As for previous configurations, we gave 5 days of sequential CPU-time for each learning process, and obtained configurations have been tested on an independent testing set that includes instances from all the benchmark sets. Results are presented in Table <a href="#tab:exp4" data-reference-type="ref" data-reference="tab:exp4">4</a>.

<table id="tab:exp4">
<caption>Results achieved by the selected solvers on the general testing set. For each solver, we show the number of solved instances and IPC score achieved when running on the default and on the CNFs configured using the general configuration. Bold indicates the best result.</caption>
<thead>
<tr>
<th style="text-align: left;">Solver</th>
<th colspan="2" style="text-align: center;">Solved</th>
<th colspan="2" style="text-align: center;">IPC score</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>2-3</span></td>
<td style="text-align: right;">Def.</td>
<td style="text-align: right;">Conf.</td>
<td style="text-align: right;">Def.</td>
<td style="text-align: right;">Conf.</td>
</tr>
<tr>
<td style="text-align: left;"><span class="smallcaps">cadical</span></td>
<td style="text-align: right;">1184</td>
<td style="text-align: right;"><strong>1187</strong></td>
<td style="text-align: right;"><strong>172.7</strong></td>
<td style="text-align: right;">172.5</td>
</tr>
<tr>
<td style="text-align: left;"><span class="smallcaps">glucose</span></td>
<td style="text-align: right;">1205</td>
<td style="text-align: right;"><strong>1207</strong></td>
<td style="text-align: right;">207.5</td>
<td style="text-align: right;"><strong>211.2</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span class="smallcaps">lingeling</span></td>
<td style="text-align: right;">1176</td>
<td style="text-align: right;"><strong>1177</strong></td>
<td style="text-align: right;">190.7</td>
<td style="text-align: right;"><strong>191.7</strong></td>
</tr>
</tbody>
</table>

Results on the independent testing set indicate that this sort of configuration has a very limited impact on solvers’ performance. This seems to confirm our previous intuition that solvers require differently configured formulae according to the underlying structure of the benchmark: it is therefore the case that structurally different sets of instances require a very different configuration. Intuitively, this seems to point to the fact that, in different structures, the characteristics that identify challenging elements to deal with, vary. Solvers, when dealing with different sets of benchmarks, are then sensitive to different aspects of the CNF formulae, that should be appropriately highlighted and configured. On the one hand, this result may be not fully satisfying, as it suggests that there is not a quick way to improve the performance of SAT solvers. On the other hand, the results of the other experiments indicate that, for real-world applications of SAT where instances share some underlying structure, there is the possibility to further improve the SAT solving process by identifying a specific configuration for the solver at hand. As a further observation, we remark that the presented results, achieved on testing set instances, are comparable to those observed on the training set used by SMAC for the configuration process. This confirms the ability of the learned knowledge to generalise on different instances.

## Configuration of ASP Programs

We selected 3 ASP solvers, based on their performance in recent competitions, on the different approaches implemented, and for their widespread use: <span class="smallcaps">clasp</span>, (Gebser et al. 2012), <span class="smallcaps">lp2sat</span> (Janhunen 2018), and <span class="smallcaps">wasp</span> (Alviano et al. 2015).

| Benchmark              | Choice Rules | Recursive Atoms | Count | Sum |
|:-----------------------|:------------:|:---------------:|:-----:|:---:|
| Graceful Graphs        |              |                 |       |     |
| Graph Colouring        |              |                 |       |     |
| Hamiltonian            |              |                 |       |     |
| Incremental Scheduling |              |                 |       |     |
| Sokoban                |              |                 |       |     |

List of ASP constructs available for each considered benchmark. {#tab:featuresasp}

We chose benchmark sets used in ASP competitions for which either a sufficiently large number of instances or a generator is available. Selected benchmark sets include: Graceful Graphs, Graph Colouring, Hamiltonian, Incremental Scheduling, and Sokoban. Concerning Incremental Scheduling and Sokoban, we use all the instances submitted to the 2015 ASP Competition (Gebser et al. 2017), whereas for Graceful Graphs, Graph Colouring and Hamiltonian instances were randomly generated. Benchmarks were randomly divided into training and testing instances, aiming at having between 50 and 100 instances for testing purposes, and a 200-500 instances for training. In this setting, we considered a cutoff of 10 CPU-time minutes, and a memory limit of 8 GB of RAM. Table <a href="#tab:featuresasp" data-reference-type="ref" data-reference="tab:featuresasp">5</a> summarises all the ASP constructs that are available for each tested benchmark. Moreover, concerning <span class="smallcaps">lp2sat</span>, there are several levels of configurations. In particular, it is possible *(i)* to configure the ASP input and then to configure the SAT formula, *(ii)* to configure only the SAT formula, *(iii)* to configure only the ASP input. We have conducted a preliminary experiment analysis and in the following we report only the results of *(iii)* since they are the ones that obtained the best performance. Note that no domain contains (stratified) disjunction, so in this restricted setting ASP is as expressive as SAT (i.e., point (d) in the introduction is not leveraged). We are not aware of any publicly-available benchmark containing disjunctive rules with a huge number of instances and/or generators, therefore we could not extend our analysis to this kind of programs.

<table id="tab:expASP1">
<caption>Results of the selected solvers on the considered benchmark set. For each solver and benchmark, we show the number of solved instances when running on the default and on the configured ASP programs. Bold indicates the best result.</caption>
<thead>
<tr>
<th style="text-align: left;"></th>
<th style="text-align: right;"></th>
<th colspan="2" style="text-align: center;"><span class="smallcaps">clasp</span></th>
<th colspan="2" style="text-align: center;"><span class="smallcaps">lp2sat</span></th>
<th colspan="2" style="text-align: center;"><span class="smallcaps">wasp</span></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>3-4</span> Problem</td>
<td style="text-align: right;">#</td>
<td style="text-align: right;">Def.</td>
<td style="text-align: right;">Conf.</td>
<td style="text-align: right;">Def.</td>
<td style="text-align: right;">Conf.</td>
<td style="text-align: right;">Def.</td>
<td style="text-align: right;">Conf.</td>
</tr>
<tr>
<td style="text-align: left;"><span>1-8</span> Graph Colouring</td>
<td style="text-align: right;">50</td>
<td style="text-align: right;">48</td>
<td style="text-align: right;">48</td>
<td style="text-align: right;">49</td>
<td style="text-align: right;">49</td>
<td style="text-align: right;">43</td>
<td style="text-align: right;"><strong>44</strong></td>
</tr>
<tr>
<td style="text-align: left;">Graceful Graphs</td>
<td style="text-align: right;">50</td>
<td style="text-align: right;">24</td>
<td style="text-align: right;">24</td>
<td style="text-align: right;">24</td>
<td style="text-align: right;">24</td>
<td style="text-align: right;">20</td>
<td style="text-align: right;"><strong>22</strong></td>
</tr>
<tr>
<td style="text-align: left;">Hamiltonian</td>
<td style="text-align: right;">50</td>
<td style="text-align: right;">50</td>
<td style="text-align: right;">50</td>
<td style="text-align: right;">0</td>
<td style="text-align: right;">0</td>
<td style="text-align: right;">50</td>
<td style="text-align: right;">50</td>
</tr>
<tr>
<td style="text-align: left;">Incremental Scheduling</td>
<td style="text-align: right;">50</td>
<td style="text-align: right;">38</td>
<td style="text-align: right;"><strong>39</strong></td>
<td style="text-align: right;">25</td>
<td style="text-align: right;">25</td>
<td style="text-align: right;">36</td>
<td style="text-align: right;"><strong>37</strong></td>
</tr>
<tr>
<td style="text-align: left;">Sokoban</td>
<td style="text-align: right;">100</td>
<td style="text-align: right;">44</td>
<td style="text-align: right;">44</td>
<td style="text-align: right;">40</td>
<td style="text-align: right;"><strong>44</strong></td>
<td style="text-align: right;">40</td>
<td style="text-align: right;"><strong>42</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span>1-8</span> Total</td>
<td style="text-align: right;">300</td>
<td style="text-align: right;">204</td>
<td style="text-align: right;"><strong>205</strong></td>
<td style="text-align: right;">138</td>
<td style="text-align: right;"><strong>142</strong></td>
<td style="text-align: right;">189</td>
<td style="text-align: right;"><strong>195</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span>1-8</span></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
</tr>
</tbody>
</table>

Table <a href="#tab:expASP1" data-reference-type="ref" data-reference="tab:expASP1">6</a> summarises the results of the selected solvers on the considered benchmark sets. Results are presented in terms of number of solved testing instances, achieved by solvers run using either the default or the configured ASP program. It is interesting to notice that, also for ASP, solvers are differently affected by the use of the configured knowledge. On the one hand, <span class="smallcaps">clasp</span> does not benefit by the configuration in terms of coverage. On the other hand, the configuration has a widespread beneficial impact on the performance of <span class="smallcaps">wasp</span>. <span class="smallcaps">lp2sat</span> sits between the two sides of the spectrum: the configuration provided a significant improvement to the coverage performance on a single domain, Sokoban.

<table id="tab:expASP2">
<caption>Results of the selected solvers on the considered benchmark sets. For each solver and benchmark, we show the IPC score achieved when running on the default and on the configured ASP programs. Bold indicates the best result.</caption>
<thead>
<tr>
<th style="text-align: left;"></th>
<th colspan="2" style="text-align: center;"><span class="smallcaps">clasp</span></th>
<th colspan="2" style="text-align: center;"><span class="smallcaps">lp2sat</span></th>
<th colspan="2" style="text-align: center;"><span class="smallcaps">wasp</span></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>2-3</span> Problem</td>
<td style="text-align: right;">Def.</td>
<td style="text-align: right;">Conf.</td>
<td style="text-align: right;">Def.</td>
<td style="text-align: right;">Conf.</td>
<td style="text-align: right;">Def.</td>
<td style="text-align: right;">Conf.</td>
</tr>
<tr>
<td style="text-align: left;"><span>1-7</span> Graph Colouring</td>
<td style="text-align: right;">47.3</td>
<td style="text-align: right;"><strong>47.9</strong></td>
<td style="text-align: right;">49.0</td>
<td style="text-align: right;">49.0</td>
<td style="text-align: right;">41.6</td>
<td style="text-align: right;"><strong>44.0</strong></td>
</tr>
<tr>
<td style="text-align: left;">Graceful Graphs</td>
<td style="text-align: right;">18.8</td>
<td style="text-align: right;"><strong>22.3</strong></td>
<td style="text-align: right;">24.0</td>
<td style="text-align: right;">24.0</td>
<td style="text-align: right;">18.6</td>
<td style="text-align: right;"><strong>20.0</strong></td>
</tr>
<tr>
<td style="text-align: left;">Hamiltonian</td>
<td style="text-align: right;">44.8</td>
<td style="text-align: right;"><strong>46.0</strong></td>
<td style="text-align: right;">0.0</td>
<td style="text-align: right;">0.0</td>
<td style="text-align: right;">50.0</td>
<td style="text-align: right;">50.0</td>
</tr>
<tr>
<td style="text-align: left;">Incremental Scheduling</td>
<td style="text-align: right;">37.7</td>
<td style="text-align: right;"><strong>38.9</strong></td>
<td style="text-align: right;">24.6</td>
<td style="text-align: right;"><strong>24.9</strong></td>
<td style="text-align: right;">35.4</td>
<td style="text-align: right;"><strong>35.6</strong></td>
</tr>
<tr>
<td style="text-align: left;">Sokoban</td>
<td style="text-align: right;">44.0</td>
<td style="text-align: right;">44.0</td>
<td style="text-align: right;">37.6</td>
<td style="text-align: right;"><strong>39.2</strong></td>
<td style="text-align: right;">38.9</td>
<td style="text-align: right;"><strong>40.5</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span>1-7</span> Total</td>
<td style="text-align: right;">192.6</td>
<td style="text-align: right;"><strong>199.1</strong></td>
<td style="text-align: right;">135.2</td>
<td style="text-align: right;"><strong>137.1</strong></td>
<td style="text-align: right;">184.5</td>
<td style="text-align: right;"><strong>190.1</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span>1-7</span></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
</tr>
</tbody>
</table>

<table id="tab:expASP3">
<caption>Results of the selected solvers on the considered benchmark sets. For each solver and benchmark, we show the PAR10 score achieved when running on the default and on the configured ASP programs. Bold indicates the best result.</caption>
<thead>
<tr>
<th style="text-align: left;"></th>
<th colspan="2" style="text-align: center;"><span class="smallcaps">clasp</span></th>
<th colspan="2" style="text-align: center;"><span class="smallcaps">lp2sat</span></th>
<th colspan="2" style="text-align: center;"><span class="smallcaps">wasp</span></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>2-3</span> Problem</td>
<td style="text-align: right;">Def.</td>
<td style="text-align: right;">Conf.</td>
<td style="text-align: right;">Def.</td>
<td style="text-align: right;">Conf.</td>
<td style="text-align: right;">Def.</td>
<td style="text-align: right;">Conf.</td>
</tr>
<tr>
<td style="text-align: left;"><span>1-7</span> Graph Colouring</td>
<td style="text-align: right;">262.3</td>
<td style="text-align: right;"><strong>261.7</strong></td>
<td style="text-align: right;">4.6</td>
<td style="text-align: right;">4.6</td>
<td style="text-align: right;">850.8</td>
<td style="text-align: right;"><strong>734.8</strong></td>
</tr>
<tr>
<td style="text-align: left;">Graceful Graphs</td>
<td style="text-align: right;">3138.5</td>
<td style="text-align: right;"><strong>3136.4</strong></td>
<td style="text-align: right;">3126.2</td>
<td style="text-align: right;">3126.2</td>
<td style="text-align: right;">3618.7</td>
<td style="text-align: right;"><strong>3487.6</strong></td>
</tr>
<tr>
<td style="text-align: left;">Hamiltonian</td>
<td style="text-align: right;">32.3</td>
<td style="text-align: right;"><strong>26.3</strong></td>
<td style="text-align: right;">6000</td>
<td style="text-align: right;">6000</td>
<td style="text-align: right;">63.9</td>
<td style="text-align: right;">63.9</td>
</tr>
<tr>
<td style="text-align: left;">Incremental Scheduling</td>
<td style="text-align: right;">1466.1</td>
<td style="text-align: right;"><strong>1352.7</strong></td>
<td style="text-align: right;">3020.6</td>
<td style="text-align: right;"><strong>3015.3</strong></td>
<td style="text-align: right;">2089.6</td>
<td style="text-align: right;"><strong>1981.1</strong></td>
</tr>
<tr>
<td style="text-align: left;">Sokoban</td>
<td style="text-align: right;">3401.2</td>
<td style="text-align: right;">3401.2</td>
<td style="text-align: right;">3621.0</td>
<td style="text-align: right;"><strong>3410.7</strong></td>
<td style="text-align: right;">3620.5</td>
<td style="text-align: right;"><strong>3502.5</strong></td>
</tr>
<tr>
<td style="text-align: left;"><span>1-7</span></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
<td style="text-align: right;"></td>
</tr>
</tbody>
</table>

In Tables <a href="#tab:expASP2" data-reference-type="ref" data-reference="tab:expASP2">7</a> and <a href="#tab:expASP3" data-reference-type="ref" data-reference="tab:expASP3">8</a> the performance of a solver run on the default and configured programs are compared in terms of IPC score and PAR10, respectively. Here it is possible to observe that the configuration has a beneficial impact on the considered solvers in most of the benchmark domains. When considering the performance of <span class="smallcaps">clasp</span> in Hamiltonian, for instance, we observed an average runtime drop from 32 to 26 CPU-time seconds. Similar improvements have been observed also for the other solvers. The presented results indicate that the configuration of ASP programs can improve the runtime performance of ASP solvers.

Finally, we also test if there is a single general configuration that improves the performance of a solver on any ASP program, despite of the benchmark and underlying structure. As in the SAT counterpart, we trained each of the considered solvers on a training set composed by an equal proportion of instances from each of the benchmark sets. It should come as no surprise that the results indicate that this sort of configuration has no significant impact on ASP solvers’ performance. For no one of the considered solvers it has been possible to identify a configuration able to improve the average performance.

Also for ASP solvers, we used the fANOVA tool to identify the most relevant aspects of the configuration process. The lack of a general configuration that allows to improve average performance of the solvers, suggests that the importance of a configuration parameter depends on the benchmark domain. In other words, the same element can be more important in a domain, but almost irrelevant in another, according the the structure of the instances to be solved. Looking at the configured ASP program identified for <span class="smallcaps">lp2sat</span> in the Sokoban domain, it appears that features related to occurrences of literals in heads (k1), and to occurrences of literals in bodies are among the most relevant criterion. In particular, the $`5`$ most important parameters identified by the fANOVA tool are: (k1), (k23), (k7), (k15), and (k13). By analysing the configurations obtained for <span class="smallcaps">wasp</span> it is possible to derive that, for this solver, most of the important criteria are different than those of <span class="smallcaps">lp2sat</span>. Considering a domain where the configuration allowed <span class="smallcaps">wasp</span> to obtain a significant improvement, Graph Colouring, the $`5`$ most important parameters identified by the fANOVA tool are: (k16), (k1), (k13), (k14), and (k9). Only (k1), that focuses on the importance of the occurrences of a literal in heads, is shared between the configuration of <span class="smallcaps">lp2sat</span> and <span class="smallcaps">wasp</span>. This suggests that different solvers are more sensitive to different aspects of the ASP program, and therefore require different configurations. To shed some light into the relevant parameters for the same solver across different domains, we analysed the configuration of <span class="smallcaps">wasp</span> on the Graceful Graphs domain. In this case, the $`5`$ most important parameters identified by the fANOVA tool are: (k8), (k2), (k9), (k18), (k7). In this case, it is easy to notice that (k1) is not deemed to be relevant for improving the performance of the solver, and only (k9) is relevant for <span class="smallcaps">wasp</span> on both Graceful Graphs and Graph Colouring. It is worth reminding that the fANOVA analysis does not provide information on the actual value of the parameters, but only on the impact that a parameter can have on the performance of a solver. On this regards, we observed that also in cases where the same parameter is identified as very important by the fANOVA analysis, its best selected value by SMAC can be different in different domains.

Note that it is difficult to find a high level explanation on why the solvers benefit of this different order, since they present a complex structure, where each (small) change in the order of input might have an impact on several different components. However, in our view, this represents one of the strengths of our approach, since tools for automatic configuration might understand some hidden properties of the instances that are not immediately visible even to developers.

#### Discussion.

ASP solvers are more complex than SAT solvers, since they have to deal with many additional aspects that are not present in SAT, such as the minimality property of answer sets, and additional constructs, as for example the aggregates. Albeit this additional complexity, we observed that reordering is beneficial for both <span class="smallcaps">lp2sat</span> and <span class="smallcaps">wasp</span>, while the impact on the performance of <span class="smallcaps">clasp</span> is less noticeable. We conducted an additional analysis on the implementation of the solvers and we identified several reasons that can explain the results:

- The considered solvers do not work directly on the input program, since they use a technique, called Clark’s Completion, that basically produces a propositional SAT formula which is then used to compute the answer sets of the original program. In this context, the impact of the reorder might be mitigated by the additional transformation made by the solvers.

- Data structures employed by the ASP solvers might deactivate some of the parameters used for the configuration. As an example, <span class="smallcaps">wasp</span> uses a dedicated data structure for storing binary clauses which are then checked before other clauses, independently from their order in the input program. <span class="smallcaps">clasp</span> extends this special treatment also to ternary clauses. Concerning SAT solvers, as far as we know, only <span class="smallcaps">glucose</span> has a similar data structure, whereas <span class="smallcaps">lingeling</span> and <span class="smallcaps">cadical</span> have an efficient memory management of binary clauses but they do not impose an order among the clauses.

- Our tool considers the solvers as black boxes and uses their default configurations. Most of them employ parameters that were tuned on instances without specific reordering. Different results might be obtained by employing other configurations or by tuning the heuristics with instances processed by our reordering tool. However, from our perspective, the configuration tool can be already incorporated into grounders/preprocessors as an additional feature, to have a configured instance given to the solvers.

- Differently from other ASP and SAT solvers, the default configuration of <span class="smallcaps">clasp</span> uses the Maximum Occurrence of clauses of Minimum size (MOMS) heuristic to initialize its heuristic parameters. This led to a more uniform behaviour when it is executed on the same instance with different orders. We observed that the behaviour of <span class="smallcaps">wasp</span> is much more dependent on the order of the instances as confirmed in our experiment and as also shown in Section <a href="#sec:syntheticexperiment" data-reference-type="ref" data-reference="sec:syntheticexperiment">[sec:syntheticexperiment]</a>.

## Synthetic Experiment

 <span id="sec:syntheticexperiment" data-label="sec:syntheticexperiment"></span> In this section, we report the results of an experimental analysis conducted on a synthetic benchmark. Goal of the experiment is to give an explanation of the different performance between CLASP and WASP, and investigate the different qualitative results achieved in SAT and ASP. As a side effect, we show that it is possible to improve the performance of the ASP solver <span class="smallcaps">wasp</span> using a proper ordering of the input program.\
In particular, we focused on the following (synthetic) problem:
``` math
\begin{array}{llr}
r_1: & \{in(i,j) \mid j \in \{1,\ldots,h\}\} \leftarrow & \forall i \in \{1, \ldots,p\}\\
r_2: & \leftarrow \#\mathit{count}\{in(i,j) \mid j \in \{1,\ldots,h\}\} \neq 1 & \forall i \in \{1, \ldots,p\}\\
r_3: & \leftarrow in(i_1,j), in(i_2,j), i_1 < i_2 & \forall i_1,i_2 \in \{1, \ldots, p\}, j \in \{1,\ldots, h\}\\
r_4: & col(i,c_1) \vee col(i,c_2) \vee \ldots \vee col(i,c_k) \leftarrow & \forall i \in \{1,\ldots, n\}\\
r_5: & \leftarrow edge(i_1,i_2), col(i_1,c), col(i_2,c) & \forall i_1, i_2 \in \{1,\ldots,n\}, c \in \{c_1,c_2,\ldots,c_k\}\\
r_6: & edge(i,j) \leftarrow & \forall i,j \in \{1,\ldots,n\}, i \neq j \\
\end{array}
```
where rules $`r_1`$, $`r_2`$ and $`r_3`$ encode the pigeonhole problem with $`p`$ pigeons and $`h`$ holes, rules $`r_4`$ and $`r_5`$ encode the $`k`$-graph colouring problem, and $`r_6`$ encodes a complete graph with $`n`$ nodes provided as input to the graph colouring problem. It is possible to observe that $`r_1`$, $`r_2`$, and $`r_3`$ admit no stable model when $`p > h`$, whereas $`r_4`$, $`r_5`$, and $`r_6`$ admit no stable model when $`n > k`$. Concerning the pigeonhole problem, it is well-known that the performance of CDCL and resolution-based solvers are poor when $`p > h`$ and $`p`$ is greater than a given threshold (Biere et al. 2009; Haken 1985). For instance, <span class="smallcaps">clasp</span> terminates after 1.51 seconds when $`h=9`$ and $`p=10`$, after 17.81 seconds when $`h=10`$ and $`p=11`$, and it does not terminate within 5 minutes when $`h=11`$ and $`p=12`$. Similarly, concerning the $`k`$-graph colouring problem, large values of $`k`$ (e.g. $`k \geq 10`$) with $`n > k`$ are associated with poor performance of the solver. Such properties are important in our case, since we are now able to control the hardness of the instances by properly selecting values of $`h`$, $`p`$, $`k`$, and $`n`$. In particular, if the two sub-problems are combined, i.e., when the solver is executed on rules from $`r_1`$ to $`r_6`$, then we are able to create hard and easy sub-programs. For instance, if we consider the case with $`h=11`$, $`p=12`$, $`k=5`$, and $`n=100`$, then we have that the rules from $`r_1`$ to $`r_6`$ admit no stable model, which is hard to prove for rules from $`r_1`$ to $`r_3`$ and easy to prove for rules from $`r_4`$ to $`r_6`$. In this case the performance of the solver depends on the sub-program considered at hand. As noted in Section <a href="#sec:exp" data-reference-type="ref" data-reference="sec:exp">4</a>, the heuristic of <span class="smallcaps">clasp</span> is not dependent on the ordering of the input program and, in this case, it is able to automatically focus on the easy subprogram. On the other hand, we observed that the performance of <span class="smallcaps">wasp</span> depends on the processed order of the variables. This behaviour of <span class="smallcaps">wasp</span> can be explained by looking at its branching heuristic, which first selects literals with the lowest ids and then it focuses on the sub-problem related to such literals. Clearly, this might lead to poor performance on the programs described above if the hard sub-problem is considered first.

In the following we show that the performance of <span class="smallcaps">wasp</span> can be improved by performing an additional step after that the program has been configured, i.e., ids of the literals can be sorted according to the value of $`O_l`$ in descending order. In particular, we report the results of an experimental analysis conducted on instances of the rules $`r_1`$–$`r_6`$, where $`h=10`$, $`k=5`$, $`p=[20,\ldots,40]`$ and $`n=[7,\ldots,29]`$. Overall, we considered 483 instances, where 433 were used for the configuration and 50 were used for the testing. Results show that <span class="smallcaps">wasp</span> without configuration solves 33 instances out of 50 with a PAR10 equal to 2108.63, whereas <span class="smallcaps">wasp</span> after the configuration solves 39 instances out of 50 with a PAR10 equal to 1351.94.

It is important to emphasise that the results are obtained without changing the implementation of the solver. Such changes might be directly included in the grounders (e.g. as additional parameter of the system <span class="smallcaps">dlv</span> (Alviano et al. 2017)) or in specific tools dedicated to preprocess the input programs.

# Related Work

In both SAT and ASP there have been numerous papers where machine-learning-based configuration techniques based on features computation have been employed. Traditionally, such approaches aimed at modifying the behaviour of the solvers by either configuring their exposed parameters, or by combining different solvers into portfolios. In this work we consider an orthogonal perspective, where we configure the way in which the input knowledge, i.e., formula or program, is presented to the solver. This is done with the idea that the way in which instances are formulated and ordered can carry some knowledge about the underlying structure of the problem to be solved. In the following, we present main related literature in SAT and ASP, in two different paragraphs.

#### SAT.

A significant amount of work in the area has focused on approaches for configuring the exposed parameters of SAT solvers in order to affect their behaviour (Eggensperger et al. 2019). Well-known examples include the use of ParamILS for configuring SAPS and SPEAR (Hutter et al. 2009), and of ReACTR for configuring <span class="smallcaps">lingeling</span> (Fitzgerald et al. 2015). Some approaches also looked into the generation of instance-specific configurations of solvers (Kadioglu et al. 2010b). This line of work led to the development of dedicated tools, such as SpySMAC (Falkner et al. 2015) and CAVE (Biedenkapp et al. 2018), and to the organisation of the dedicated Configurable SAT Solver Challenge (Hutter et al. 2017). It also lead to the design and development of solvers, such as SATenstein (KhudaBukhsh et al. 2016), that are very modular and natively support the use of configuration to combine all the relevant modules. A large body of works also focused on techniques for automatically configuring portfolios of solvers, such as satzilla (Xu et al. 2008), based on the use of empirical prediction models of the performance of the considered solvers on the instance to be solved (Hutter, Hoos, et al. 2014). Tools for assessing the contribution of different solvers to a portfolio has been introduced (Xu et al. 2012). With regard to portfolio generation, the interested reader is referred to (Hurley et al. 2016). The use of configuration techniques to generate portfolios of solvers has also been extensively investigated: HYDRA (Xu et al. 2010) builds a set of solvers with complementary strengths by iteratively configuring new algorithms; AutoFolio (Lindauer et al. 2015) uses algorithm selection to optimise the performance of algorithm selection systems by determining the best selection approach and its hyperparameters; finally, in (Lindauer et al. 2017) an approach based on algorithm configuration for the automated construction of parallel portfolios has been introduced. The approach we follow relates also to the problem of discovering a backdoor, i.e., an ordering that will allow the problem to be solved faster, see, e.g. (Kilby et al. 2005). However, it has to be noted that this is not a characteristic of our approach to configuration, but common to many approaches mentioned above.

#### ASP.

Inspired by the solver <span class="smallcaps">satzilla</span> in the area of SAT, the <span class="smallcaps">claspfolio</span> system (Gebser et al. 2011; Hoos et al. 2014) uses support vector regression to learn scoring functions approximating the performance of several clasp variants in a training phase. Given an instance, claspfolio then extracts features and evaluates such functions in order to pick the most promising clasp variant for solving the instance. This algorithm selection approach was particularly successful in the Third ASP Competition (Calimeri et al. 2014), held in 2011, where claspfolio won the first place in the NP category and the second place overall (without participating in the BeyondNP category). The measp system (Maratea et al. 2014, 2015b) goes beyond the solver-specific setting of claspfolio and chooses among different grounders as well as solvers. Grounder selection traces back to (Maratea et al. 2013), and similar to the QBF solver aqme (Pulina and Tacchella 2009), measp uses a classification method for performance prediction. Notably, “bad” classifications can be treated by adding respective instances to the training set of measp (Maratea et al. 2015a), which enables an adjustment to new problems or instances thereof. Some of the parameters reported in Section <a href="#sec:configasp" data-reference-type="ref" data-reference="sec:configasp">3.2</a> were also adopted by <span class="smallcaps">claspfolio</span> and <span class="smallcaps">measp</span>, since they were recognised to be important to discriminate the properties of the input program. In the Seventh ASP Competition (Gebser et al. 2017), the winning system was <span class="smallcaps">i-dlv+s</span> (Calimeri, Dodaro, et al. 2020) that utilises <span class="smallcaps">i-dlv</span> (Calimeri et al. 2017) for grounding and automatically selects back-ends for solving through classification between and . Going beyond the selection of a single solving strategy from a portfolio, the aspeed system (Hoos et al. 2015) indeed runs different solvers, sequentially or in parallel, as successfully performed by ppfolio. Given a benchmark set, a fixed time limit per instance, and performance results for candidate solvers, the idea of aspeed is to assign time budgets to the solvers such that a maximum number of instances can be completed within the allotted time. In other words, the goal is to divide the total runtime per computing core among solvers such that the number of instances on which at least one solver successfully completes its run is maximised. The portfolio then consists of all solvers assigned a non-zero time budget along with a schedule of solvers to run on the same computing core. Calculating such an optimal portfolio for a benchmark set is an Optimisation problem addressed with ASP in aspeed. In (Dingess and Truszczynski 2020), an approach for encoding selection was presented as a strategy for improving the performance of answer set solvers. In particular, the idea is to create an automated process for generating alternative encodings. The presented tool, called Automated Aggregator, was able to handle non-ground count aggregates. Other automatic non-ground program rewriting techniques are presented in (Hippen and Lierler 2019).\
Further, there has been a recent growing interest in techniques for knowledge model configuration in the areas of AI Planning and Abstract Argumentation. In AI Planning, it has been demonstrated that the configuration of either the domain model (Vallati et al. 2015, 2021) or the problem model (Vallati and Serina 2018) can lead to significant performance improvement for domain-independent planning engines. On the argumentation side, it has been shown that even on syntactically simple models that represent directed graphs, the configuration process can lead to performance improvements (Cerutti et al. 2018).

# Conclusions

In this paper we proposed an approach for exploiting the fact that the order in which the main elements of CNF formulae and ASP programs, i.e., literals, clauses and rules, are listed carries some information about the structure of the problem to be solved, and therefore affect the performance of solvers. The proposed approach allows to perform the automated configuration of formulae and programs. In SAT, we considered as configurable the order in which clauses are listed and the order in which literals are listed in the clauses, while for ASP we considered as configurable similar entities, i.e., literals and rules, but taking into account that some rule’s structure has to be maintained, and that other powerful constructs like aggregates come into play. In our experimental analysis we configured formulae and programs for improving number of solved instances and PAR10 performance of solvers. The performed analysis, aimed at investigating how the configuration affects the performance of state-of-the-art solvers: (i) demonstrates that the automated configuration has a significant impact on solvers’ performance, more evident for SAT but also significant for ASP, despite the constraints on rule’s structure; (ii) indicates that the configuration should be performed on specific set of benchmarks for a given solver; and (iii) highlights what are the main features and aspects of formulae and programs that have a potentially strong impact on the performance of solvers. Such features can be taken into account by knowledge engineers to encode formulae or programs in a way that supports solvers that will reason upon them.

Our findings can have implications on both solving and encoding side. Given the positive results obtained, solver’s developers should consider rearranging internally the structure of the formula/program in order to optimise their performance, and/or users could their-selves consider these hints while writing the encoding. However, given that such positive results are obtained per-domain, and varies with solvers, care should be taken in doing so.

We see several avenues for future work. We plan to evaluate the impact of configuration on optimisation variants of SAT and ASP, i.e., weighted max SAT, or ASP including soft constraints, where the weight of the elements can provide another important information to the configuration process. We are also interested in evaluating if ordering clauses (and literals) that are learnt during the search process of a SAT solver can be beneficial for improving performance, given that all of the solvers employed are based on (variant of) the CDCL algorithm. In this paper we focused on exact solvers based on CDCL, as future work it can be interesting to consider also SAT solvers based on local search. Concerning ASP solvers, it can be also interesting to check if reordering the non-ground program can have a positive impact on the performance. This would also open the combination of reordering and systems based on lazy-grounding (Weinzierl et al. 2020). Another interesting future work can be to investigate the joint tuning of ordering and solver parameters. Moreover, in this paper we focused on parameters that are based on our knowledge of existing solvers, involving parameters, among others, that proved to be important to characterised input programs; of course, the inclusion of additional parameters is possible, e.g., taking into account theoretical properties of the input programs (see, e.g., (Fichte et al. 2015; Janhunen 2006; Lifschitz et al. 2001; Gebser and Schaub 2013)), or adding symmetric counterparts of current criteria, e.g., (c6) and (c7) of the input formula. Finally, we plan to incorporate the re-ordering into existing approaches for configuring portfolios of SAT solvers, such as SATenstein, which works in a similar way as aspeed, but differently from aspeed is not tailored on different configurations of the same solver, in order to further improve performance, and to investigate the concurrent configuration of formulae/programs and solvers.

#### Competing interests declaration.

The authors declare none.

<span id="lastpage" data-label="lastpage"></span>

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-DBLP:conf/lpnmr/AlvianoCDFLPRVZ17" class="csl-entry">

Alviano, Mario, Francesco Calimeri, Carmine Dodaro, et al. 2017. “The ASP System DLV2.” *LPNMR*, Lecture notes in computer science, vol. 10377: 215–21.

</div>

<div id="ref-DBLP:conf/lpnmr/AlvianoDLR15" class="csl-entry">

Alviano, Mario, Carmine Dodaro, Nicola Leone, and Francesco Ricca. 2015. “Advances in WASP.” In *Logic Programming and Nonmonotonic Reasoning - 13th International Conference, LPNMR 2015, Lexington, KY, USA, September 27-30, 2015. Proceedings*, edited by Francesco Calimeri, Giovambattista Ianni, and Miroslaw Truszczynski, vol. 9345. Lecture Notes in Computer Science. Springer. [https://doi.org/10.1007/978-3-319-23264-5\\\_5](https://doi.org/10.1007/978-3-319-23264-5\_5).

</div>

<div id="ref-DBLP:conf/cp/AnsoteguiST09" class="csl-entry">

Ansótegui, Carlos, Meinolf Sellmann, and Kevin Tierney. 2009. “A Gender-Based Genetic Algorithm for the Automatic Configuration of Algorithms.” In *Principles and Practice of Constraint Programming - CP 2009, 15th International Conference, CP 2009, Lisbon, Portugal, September 20-24, 2009, Proceedings*, edited by Ian P. Gent, vol. 5732. Lecture Notes in Computer Science. Springer. [https://doi.org/10.1007/978-3-642-04244-7\\\_14](https://doi.org/10.1007/978-3-642-04244-7\_14).

</div>

<div id="ref-DBLP:conf/sat/AudemardLS13" class="csl-entry">

Audemard, Gilles, Jean-Marie Lagniez, and Laurent Simon. 2013. “Improving Glucose for Incremental SAT Solving with Assumptions: Application to MUS Extraction.” In *Theory and Applications of Satisfiability Testing - SAT 2013 - 16th International Conference, Helsinki, Finland, July 8-12, 2013. Proceedings*, edited by Matti Järvisalo and Allen Van Gelder, vol. 7962. Lecture Notes in Computer Science. Springer. [https://doi.org/10.1007/978-3-642-39071-5\\\_23](https://doi.org/10.1007/978-3-642-39071-5\_23).

</div>

<div id="ref-baral2003" class="csl-entry">

Baral, Chitta. 2003. *Knowledge Representation, Reasoning and Declarative Problem Solving*. Cambridge University Press. <https://doi.org/10.1017/CBO9780511543357>.

</div>

<div id="ref-DBLP:conf/lion/BiedenkappMLH18" class="csl-entry">

Biedenkapp, Andre, Joshua Marben, Marius Lindauer, and Frank Hutter. 2018. “CAVE: Configuration Assessment, Visualization and Evaluation.” *Learning and Intelligent Optimization - 12th International Conference, LION*, 115–30.

</div>

<div id="ref-cadLing" class="csl-entry">

Biere, Armin. 2017. “CaDiCaL, Lingeling, Plingeling, Treengeling and YalSAT Entering the SAT Competition 2017.” *SAT Competition 2017, Solver and Benchmark Descriptions*.

</div>

<div id="ref-DBLP:series/faia/2009-185" class="csl-entry">

Biere, Armin, Marijn Heule, Hans van Maaren, and Toby Walsh, eds. 2009. *Handbook of Satisfiability*. Vol. 185. Frontiers in Artificial Intelligence and Applications. IOS Press.

</div>

<div id="ref-DBLP:journals/ml/Breiman01" class="csl-entry">

Breiman, Leo. 2001. “Random Forests.” *Mach. Learn.* 45 (1): 5–32. <https://doi.org/10.1023/A:1010933404324>.

</div>

<div id="ref-DBLP:journals/cacm/BrewkaET11" class="csl-entry">

Brewka, Gerhard, Thomas Eiter, and Miroslaw Truszczynski. 2011. “Answer Set Programming at a Glance.” *Commun. ACM* 54 (12): 92–103. <https://doi.org/10.1145/2043174.2043195>.

</div>

<div id="ref-DBLP:journals/tplp/CalimeriDFPZ20" class="csl-entry">

Calimeri, Francesco, Carmine Dodaro, Davide Fuscà, Simona Perri, and Jessica Zangari. 2020. “Efficiently Coupling the I-DLV Grounder with ASP Solvers.” *Theory Pract. Log. Program.* 20 (2): 205–24. <https://doi.org/10.1017/S1471068418000546>.

</div>

<div id="ref-DBLP:journals/tplp/CalimeriFGIKKLM20" class="csl-entry">

Calimeri, Francesco, Wolfgang Faber, Martin Gebser, et al. 2020. “ASP-Core-2 Input Language Format.” *Theory Pract. Log. Program.* 20 (2): 294–309. <https://doi.org/10.1017/S1471068419000450>.

</div>

<div id="ref-DBLP:journals/ia/CalimeriFPZ17" class="csl-entry">

Calimeri, Francesco, Davide Fuscà, Simona Perri, and Jessica Zangari. 2017. “I-DLV: The New Intelligent Grounder of DLV.” *Intelligenza Artificiale* 11 (1): 5–20. <https://doi.org/10.3233/IA-170104>.

</div>

<div id="ref-DBLP:journals/tplp/CalimeriIR14" class="csl-entry">

Calimeri, Francesco, Giovambattista Ianni, and Francesco Ricca. 2014. “The Third Open Answer Set Programming Competition.” *Theory Pract. Log. Program.* 14 (1): 117–35. <https://doi.org/10.1017/S1471068412000105>.

</div>

<div id="ref-DBLP:journals/ijar/CeruttiVG18" class="csl-entry">

Cerutti, Federico, Mauro Vallati, and Massimiliano Giacomin. 2018. “On the Impact of Configuration on Abstract Argumentation Automated Reasoning.” *Int. J. Approx. Reason.* 92: 120–38. <https://doi.org/10.1016/j.ijar.2017.10.002>.

</div>

<div id="ref-DBLP:journals/corr/abs-2009-10240" class="csl-entry">

Dingess, Michael, and Miroslaw Truszczynski. 2020. “Automated Aggregator - Rewriting with the Counting Aggregate.” In *Proceedings 36th International Conference on Logic Programming (Technical Communications), ICLP Technical Communications 2020, (Technical Communications) UNICAL, Rende (CS), Italy, 18-24th September 2020*, edited by Francesco Ricca, Alessandra Russo, Sergio Greco, et al., vol. 325. EPTCS. <https://doi.org/10.4204/EPTCS.325.17>.

</div>

<div id="ref-DBLP:journals/jair/EggenspergerLH19" class="csl-entry">

Eggensperger, Katharina, Marius Lindauer, and Frank Hutter. 2019. “Pitfalls and Best Practices in Algorithm Configuration.” *J. Artif. Intell. Res.* 64: 861–93. <https://doi.org/10.1613/jair.1.11420>.

</div>

<div id="ref-DBLP:journals/tplp/ErdemL03" class="csl-entry">

Erdem, Esra, and Vladimir Lifschitz. 2003. “Tight Logic Programs.” *Theory Pract. Log. Program.* 3 (4-5): 499–518. <https://doi.org/10.1017/S1471068403001765>.

</div>

<div id="ref-DBLP:journals/ai/FaberPL11" class="csl-entry">

Faber, Wolfgang, Gerald Pfeifer, and Nicola Leone. 2011. “Semantics and Complexity of Recursive Aggregates in Answer Set Programming.” *Artif. Intell.* 175 (1): 278–98.

</div>

<div id="ref-DBLP:conf/sat/FalknerLH15" class="csl-entry">

Falkner, Stefan, Marius Lindauer, and Frank Hutter. 2015. “SpySMAC: Automated Configuration and Performance Analysis of SAT Solvers.” *Theory and Applications of Satisfiability Testing - SAT 2015*, 215–22.

</div>

<div id="ref-DBLP:journals/tplp/FichteTW15" class="csl-entry">

Fichte, Johannes Klaus, Miroslaw Truszczynski, and Stefan Woltran. 2015. “Dual-Normal Logic Programs - the Forgotten Class.” *Theory Pract. Log. Program.* 15 (4-5): 495–510. <https://doi.org/10.1017/S1471068415000186>.

</div>

<div id="ref-DBLP:conf/ijcai/FitzgeraldMO15" class="csl-entry">

Fitzgerald, Tadhg, Yuri Malitsky, and Barry O’Sullivan. 2015. “ReACTR: Realtime Algorithm Configuration through Tournament Rankings.” In *Proceedings of the Twenty-Fourth International Joint Conference on Artificial Intelligence, IJCAI 2015, Buenos Aires, Argentina, July 25-31, 2015*, edited by Qiang Yang and Michael J. Wooldridge. AAAI Press. <http://ijcai.org/Abstract/15/049>.

</div>

<div id="ref-DBLP:conf/lpnmr/GebserKKSSZ11" class="csl-entry">

Gebser, Martin, Roland Kaminski, Benjamin Kaufmann, Torsten Schaub, Marius Thomas Schneider, and Stefan Ziller. 2011. “A Portfolio Solver for Answer Set Programming: Preliminary Report.” In *Logic Programming and Nonmonotonic Reasoning - 11th International Conference, LPNMR 2011, Vancouver, Canada, May 16-19, 2011. Proceedings*, edited by James P. Delgrande and Wolfgang Faber, vol. 6645. Lecture Notes in Computer Science. Springer. [https://doi.org/10.1007/978-3-642-20895-9\\\_40](https://doi.org/10.1007/978-3-642-20895-9\_40).

</div>

<div id="ref-DBLP:journals/ai/GebserKS12" class="csl-entry">

Gebser, Martin, Benjamin Kaufmann, and Torsten Schaub. 2012. “Conflict-Driven Answer Set Solving: From Theory to Practice.” *Artif. Intell.* 187: 52–89. <https://doi.org/10.1016/j.artint.2012.04.001>.

</div>

<div id="ref-DBLP:journals/jair/GebserMR17" class="csl-entry">

Gebser, Martin, Marco Maratea, and Francesco Ricca. 2017. “The Sixth Answer Set Programming Competition.” *J. Artif. Intell. Res.* 60: 41–95. <https://doi.org/10.1613/jair.5373>.

</div>

<div id="ref-DBLP:journals/tplp/GebserMR20" class="csl-entry">

Gebser, Martin, Marco Maratea, and Francesco Ricca. 2020. “The Seventh Answer Set Programming Competition: Design and Results.” *Theory Pract. Log. Program.* 20 (2): 176–204. <https://doi.org/10.1017/S1471068419000061>.

</div>

<div id="ref-DBLP:journals/tocl/GebserS13" class="csl-entry">

Gebser, Martin, and Torsten Schaub. 2013. “Tableau Calculi for Logic Programs under Answer Set Semantics.” *ACM Trans. Comput. Log.* 14 (2): 15:1–40. <https://doi.org/10.1145/2480759.2480767>.

</div>

<div id="ref-DBLP:conf/ijcai/Geffner18" class="csl-entry">

Geffner, Hector. 2018. “Model-Free, Model-Based, and General Intelligence.” In *Proceedings of the Twenty-Seventh International Joint Conference on Artificial Intelligence, IJCAI 2018, July 13-19, 2018, Stockholm, Sweden*, edited by Jérôme Lang. Ijcai.org. <https://doi.org/10.24963/ijcai.2018/2>.

</div>

<div id="ref-DBLP:conf/iclp/GelfondL88" class="csl-entry">

Gelfond, Michael, and Vladimir Lifschitz. 1988. “The Stable Model Semantics for Logic Programming.” In *Logic Programming, Proceedings of the Fifth International Conference and Symposium, Seattle, Washington, USA, August 15-19, 1988 (2 Volumes)*, edited by Robert A. Kowalski and Kenneth A. Bowen. MIT Press.

</div>

<div id="ref-DBLP:journals/ngc/GelfondL91" class="csl-entry">

Gelfond, Michael, and Vladimir Lifschitz. 1991. “Classical Negation in Logic Programs and Disjunctive Databases.” *New Gener. Comput.* 9 (3/4): 365–86. <https://doi.org/10.1007/BF03037169>.

</div>

<div id="ref-DBLP:journals/jar/GomesSCK00" class="csl-entry">

Gomes, Carla P., Bart Selman, Nuno Crato, and Henry A. Kautz. 2000. “Heavy-Tailed Phenomena in Satisfiability and Constraint Satisfaction Problems.” *J. Autom. Reason.* 24 (1/2): 67–100. <https://doi.org/10.1023/A:1006314320276>.

</div>

<div id="ref-DBLP:journals/tcs/Haken85" class="csl-entry">

Haken, Armin. 1985. “The Intractability of Resolution.” *Theor. Comput. Sci.* 39: 297–308. <https://doi.org/10.1016/0304-3975(85)90144-6>.

</div>

<div id="ref-DBLP:journals/jsat/HeuleJS19" class="csl-entry">

Heule, Marijn J. H., Matti Järvisalo, and Martin Suda. 2019. “SAT Competition 2018.” *J. Satisf. Boolean Model. Comput.* 11 (1): 133–54. <https://doi.org/10.3233/SAT190120>.

</div>

<div id="ref-DBLP:conf/padl/HippenL19" class="csl-entry">

Hippen, Nicholas, and Yuliya Lierler. 2019. “Automatic Program Rewriting in Non-Ground Answer Set Programs.” In *Practical Aspects of Declarative Languages - 21th International Symposium, PADL 2019, Lisbon, Portugal, January 14-15, 2019, Proceedings*, edited by José Júlio Alferes and Moa Johansson, vol. 11372. Lecture Notes in Computer Science. Springer. [https://doi.org/10.1007/978-3-030-05998-9\\\_2](https://doi.org/10.1007/978-3-030-05998-9\_2).

</div>

<div id="ref-DBLP:journals/tplp/HoosKLS15" class="csl-entry">

Hoos, Holger H., Roland Kaminski, Marius Lindauer, and Torsten Schaub. 2015. “Aspeed: Solver Scheduling via Answer Set Programming.” *Theory Pract. Log. Program.* 15 (1): 117–42. <https://doi.org/10.1017/S1471068414000015>.

</div>

<div id="ref-DBLP:journals/tplp/HoosLS14" class="csl-entry">

Hoos, Holger H., Marius Lindauer, and Torsten Schaub. 2014. “Claspfolio 2: Advances in Algorithm Selection for Answer Set Programming.” *Theory Pract. Log. Program.* 14 (4-5): 569–85. <https://doi.org/10.1017/S1471068414000210>.

</div>

<div id="ref-DBLP:series/lncs/0001KMMO16" class="csl-entry">

Hurley, Barry, Lars Kotthoff, Yuri Malitsky, Deepak Mehta, and Barry O’Sullivan. 2016. “Advanced Portfolio Techniques.” In *Data Mining and Constraint Programming - Foundations of a Cross-Disciplinary Approach*. Springer.

</div>

<div id="ref-DBLP:journals/amai/HutterHL10" class="csl-entry">

Hutter, Frank, Holger H. Hoos, and Kevin Leyton-Brown. 2010. “Tradeoffs in the Empirical Evaluation of Competing Algorithm Designs.” *Ann. Math. Artif. Intell.* 60 (1-2): 65–89. <https://doi.org/10.1007/s10472-010-9191-0>.

</div>

<div id="ref-DBLP:conf/lion/HutterHL11" class="csl-entry">

Hutter, Frank, Holger H. Hoos, and Kevin Leyton-Brown. 2011. “Sequential Model-Based Optimization for General Algorithm Configuration.” In *Learning and Intelligent Optimization - 5th International Conference, LION 5, Rome, Italy, January 17-21, 2011. Selected Papers*, edited by Carlos A. Coello Coello, vol. 6683. Lecture Notes in Computer Science. Springer. [https://doi.org/10.1007/978-3-642-25566-3\\\_40](https://doi.org/10.1007/978-3-642-25566-3\_40).

</div>

<div id="ref-DBLP:conf/icml/HutterHL14" class="csl-entry">

Hutter, Frank, Holger H. Hoos, and Kevin Leyton-Brown. 2014. “An Efficient Approach for Assessing Hyperparameter Importance.” *Proceedings of the 31th International Conference on Machine Learning, ICML 2014, Beijing, China, 21-26 June 2014*, JMLR workshop and conference proceedings, vol. 32: 754–62. <http://proceedings.mlr.press/v32/hutter14.html>.

</div>

<div id="ref-DBLP:journals/jair/HutterHLS09" class="csl-entry">

Hutter, Frank, Holger H. Hoos, Kevin Leyton-Brown, and Thomas Stützle. 2009. “ParamILS: An Automatic Algorithm Configuration Framework.” *J. Artif. Intell. Res.* 36: 267–306. <https://doi.org/10.1613/jair.2861>.

</div>

<div id="ref-DBLP:journals/ai/HutterLBBHL17" class="csl-entry">

Hutter, Frank, Marius Lindauer, Adrian Balint, Sam Bayless, Holger H. Hoos, and Kevin Leyton-Brown. 2017. “The Configurable SAT Solver Challenge (CSSC).” *Artif. Intell.* 243: 1–25. <https://doi.org/10.1016/j.artint.2016.09.006>.

</div>

<div id="ref-DBLP:journals/ai/HutterXHL14" class="csl-entry">

Hutter, Frank, Lin Xu, Holger H. Hoos, and Kevin Leyton-Brown. 2014. “Algorithm Runtime Prediction: Methods & Evaluation.” *Artif. Intell.* 206: 79–111. <https://doi.org/10.1016/j.artint.2013.10.003>.

</div>

<div id="ref-DBLP:journals/jancl/Janhunen06" class="csl-entry">

Janhunen, Tomi. 2006. “Some (in)translatability Results for Normal Logic Programs and Propositional Theories.” *J. Appl. Non Class. Logics* 16 (1-2): 35–86. <https://doi.org/10.3166/jancl.16.35-86>.

</div>

<div id="ref-DBLP:journals/ki/Janhunen18a" class="csl-entry">

Janhunen, Tomi. 2018. “Cross-Translating Answer Set Programs Using the ASPTOOLS Collection.” *Künstliche Intell.* 32 (2-3): 183–84. <https://doi.org/10.1007/s13218-018-0529-9>.

</div>

<div id="ref-DBLP:conf/ecai/KadiogluMST10" class="csl-entry">

Kadioglu, Serdar, Yuri Malitsky, Meinolf Sellmann, and Kevin Tierney. 2010a. “ISAC - Instance-Specific Algorithm Configuration.” In *ECAI 2010 - 19th European Conference on Artificial Intelligence, Lisbon, Portugal, August 16-20, 2010, Proceedings*, edited by Helder Coelho, Rudi Studer, and Michael J. Wooldridge, vol. 215. Frontiers in Artificial Intelligence and Applications. IOS Press. <https://doi.org/10.3233/978-1-60750-606-5-751>.

</div>

<div id="ref-kadioglu2010isac" class="csl-entry">

Kadioglu, Serdar, Yuri Malitsky, Meinolf Sellmann, and Kevin Tierney. 2010b. “ISAC-Instance-Specific Algorithm Configuration.” *Proceedings of the European Conference on AI* 215: 751–56.

</div>

<div id="ref-DBLP:journals/ai/KhudaBukhshXHL16" class="csl-entry">

KhudaBukhsh, Ashiqur R., Lin Xu, Holger H. Hoos, and Kevin Leyton-Brown. 2016. “SATenstein: Automatically Building Local Search SAT Solvers from Components.” *Artif. Intell.* 232: 20–42. <https://doi.org/10.1016/j.artint.2015.11.002>.

</div>

<div id="ref-KilbySTW05" class="csl-entry">

Kilby, Philip, John K. Slaney, Sylvie Thiébaux, and Toby Walsh. 2005. “Backbones and Backdoors in Satisfiability.” In *Proceedings of the Twentieth National Conference on Artificial Intelligence, AAAI 2005*, edited by Manuela M. Veloso and Subbarao Kambhampati. AAAI Press / The MIT Press.

</div>

<div id="ref-DBLP:journals/tocl/LifschitzPV01" class="csl-entry">

Lifschitz, Vladimir, David Pearce, and Agustı́n Valverde. 2001. “Strongly Equivalent Logic Programs.” *ACM Trans. Comput. Log.* 2 (4): 526–41. <https://doi.org/10.1145/383779.383783>.

</div>

<div id="ref-DBLP:journals/jair/LindauerHHS15" class="csl-entry">

Lindauer, Marius, Holger H. Hoos, Frank Hutter, and Torsten Schaub. 2015. “AutoFolio: An Automatically Configured Algorithm Selector.” *J. Artif. Intell. Res.* 53: 745–78. <https://doi.org/10.1613/jair.4726>.

</div>

<div id="ref-DBLP:journals/ai/LindauerHLS17" class="csl-entry">

Lindauer, Marius, Holger H. Hoos, Kevin Leyton-Brown, and Torsten Schaub. 2017. “Automatic Construction of Parallel Portfolios via Algorithm Configuration.” *Artif. Intell.* 244: 272–90. <https://doi.org/10.1016/j.artint.2016.05.004>.

</div>

<div id="ref-DBLP:conf/aiia/MarateaPR13" class="csl-entry">

Maratea, Marco, Luca Pulina, and Francesco Ricca. 2013. “Automated Selection of Grounding Algorithm in Answer Set Programming.” In *AI\*IA 2013: Advances in Artificial Intelligence - XIIIth International Conference of the Italian Association for Artificial Intelligence, Turin, Italy, December 4-6, 2013. Proceedings*, edited by Matteo Baldoni, Cristina Baroglio, Guido Boella, and Roberto Micalizio, vol. 8249. Lecture Notes in Computer Science. Springer. [https://doi.org/10.1007/978-3-319-03524-6\\\_7](https://doi.org/10.1007/978-3-319-03524-6\_7).

</div>

<div id="ref-DBLP:journals/tplp/MarateaPR14" class="csl-entry">

Maratea, Marco, Luca Pulina, and Francesco Ricca. 2014. “A Multi-Engine Approach to Answer-Set Programming.” *Theory Pract. Log. Program.* 14 (6): 841–68. <https://doi.org/10.1017/S1471068413000094>.

</div>

<div id="ref-DBLP:journals/logcom/MarateaPR15" class="csl-entry">

Maratea, Marco, Luca Pulina, and Francesco Ricca. 2015a. “Multi-Engine ASP Solving with Policy Adaptation.” *J. Log. Comput.* 25 (6): 1285–306. <https://doi.org/10.1093/logcom/ext068>.

</div>

<div id="ref-DBLP:conf/lpnmr/MarateaPR15" class="csl-entry">

Maratea, Marco, Luca Pulina, and Francesco Ricca. 2015b. “Multi-Level Algorithm Selection for ASP.” In *Logic Programming and Nonmonotonic Reasoning - 13th International Conference, LPNMR 2015, Lexington, KY, USA, September 27-30, 2015. Proceedings*, edited by Francesco Calimeri, Giovambattista Ianni, and Miroslaw Truszczynski, vol. 9345. Lecture Notes in Computer Science. Springer. [https://doi.org/10.1007/978-3-319-23264-5\\\_36](https://doi.org/10.1007/978-3-319-23264-5\_36).

</div>

<div id="ref-DBLP:journals/eatcs/Mitchell05" class="csl-entry">

Mitchell, David G. 2005. “A SAT Solver Primer.” *Bull. EATCS* 85: 112–32.

</div>

<div id="ref-DBLP:journals/constraints/PulinaT09" class="csl-entry">

Pulina, Luca, and Armando Tacchella. 2009. “A Self-Adaptive Multi-Engine Solver for Quantified Boolean Formulas.” *Constraints An Int. J.* 14 (1): 80–116. <https://doi.org/10.1007/s10601-008-9051-2>.

</div>

<div id="ref-lparse" class="csl-entry">

Syrjänen, Tommi. 2002. *Lparse 1.0 User’s Manual*. [\url{http://www.tcs.hut.fi/Software/smodels/lparse.ps.gz}](\url{http://www.tcs.hut.fi/Software/smodels/lparse.ps.gz}).

</div>

<div id="ref-DBLP:journals/jar/VallatiCMH21" class="csl-entry">

Vallati, Mauro, Lukás Chrpa, Thomas Leo McCluskey, and Frank Hutter. 2021. “On the Importance of Domain Model Configuration for Automated Planning Engines.” *J. Autom. Reason.* 65 (6): 727–73.

</div>

<div id="ref-DBLP:conf/ijcai/VallatiHCM15" class="csl-entry">

Vallati, Mauro, Frank Hutter, Lukás Chrpa, and Thomas Leo McCluskey. 2015. “On the Effective Configuration of Planning Domain Models.” In *Proceedings of the Twenty-Fourth International Joint Conference on Artificial Intelligence, IJCAI 2015, Buenos Aires, Argentina, July 25-31, 2015*, edited by Qiang Yang and Michael J. Wooldridge. AAAI Press. <http://ijcai.org/Abstract/15/243>.

</div>

<div id="ref-DBLP:conf/aiia/VallatiM19" class="csl-entry">

Vallati, Mauro, and Marco Maratea. 2019. “On the Configuration of SAT Formulae.” In *AI\*IA 2019 - Advances in Artificial Intelligence - XVIIIth International Conference of the Italian Association for Artificial Intelligence, Rende, Italy, November 19-22, 2019, Proceedings*, edited by Mario Alviano, Gianluigi Greco, and Francesco Scarcello, vol. 11946. Lecture Notes in Computer Science. Springer. [https://doi.org/10.1007/978-3-030-35166-3\\\_19](https://doi.org/10.1007/978-3-030-35166-3\_19).

</div>

<div id="ref-DBLP:conf/aips/VallatiS18" class="csl-entry">

Vallati, Mauro, and Ivan Serina. 2018. “A General Approach for Configuring PDDL Problem Models.” In *Proceedings of the Twenty-Eighth International Conference on Automated Planning and Scheduling, ICAPS 2018, Delft, the Netherlands, June 24-29, 2018*, edited by Mathijs de Weerdt, Sven Koenig, Gabriele Röger, and Matthijs T. J. Spaan. AAAI Press. <https://aaai.org/ocs/index.php/ICAPS/ICAPS18/paper/view/17624>.

</div>

<div id="ref-DBLP:journals/tplp/WeinzierlTF20" class="csl-entry">

Weinzierl, Antonius, Richard Taupe, and Gerhard Friedrich. 2020. “Advancing Lazy-Grounding ASP Solving Techniques - Restarts, Phase Saving, Heuristics, and More.” *Theory Pract. Log. Program.* 20 (5): 609–24. <https://doi.org/10.1017/S1471068420000332>.

</div>

<div id="ref-DBLP:conf/aaai/XuHL10" class="csl-entry">

Xu, Lin, Holger H. Hoos, and Kevin Leyton-Brown. 2010. “Hydra: Automatically Configuring Algorithms for Portfolio-Based Selection.” In *Proceedings of the Twenty-Fourth AAAI Conference on Artificial Intelligence, AAAI 2010, Atlanta, Georgia, USA, July 11-15, 2010*, edited by Maria Fox and David Poole. AAAI Press. <http://www.aaai.org/ocs/index.php/AAAI/AAAI10/paper/view/1929>.

</div>

<div id="ref-DBLP:journals/jair/XuHHL08" class="csl-entry">

Xu, Lin, Frank Hutter, Holger H. Hoos, and Kevin Leyton-Brown. 2008. “SATzilla: Portfolio-Based Algorithm Selection for SAT.” *J. Artif. Intell. Res.* 32: 565–606.

</div>

<div id="ref-DBLP:conf/sat/XuHHL12" class="csl-entry">

Xu, Lin, Frank Hutter, Holger H. Hoos, and Kevin Leyton-Brown. 2012. “Evaluating Component Solver Contributions to Portfolio-Based Algorithm Selectors.” *Theory and Applications of Satisfiability Testing - SAT 2012*, 228–41.

</div>

<div id="ref-DBLP:conf/ieaaie/YuanSB10" class="csl-entry">

Yuan, Zhi, Thomas Stützle, and Mauro Birattari. 2010. “MADS/f-Race: Mesh Adaptive Direct Search Meets f-Race.” In *Trends in Applied Intelligent Systems - 23rd International Conference on Industrial Engineering and Other Applications of Applied Intelligent Systems, IEA/AIE 2010, Cordoba, Spain, June 1-4, 2010, Proceedings, Part I*, edited by Nicolás Garcı́a-Pedrajas, Francisco Herrera, Colin Fyfe, José Manuel Benı́tez, and Moonis Ali, vol. 6096. Lecture Notes in Computer Science. Springer. [https://doi.org/10.1007/978-3-642-13022-9\\\_5](https://doi.org/10.1007/978-3-642-13022-9\_5).

</div>

</div>

[^1]: Mauro Vallati was supported by a UKRI Future Leaders Fellowship \[grant number MR/T041196/1\].

[^2]: https://baldur.iti.kit.edu/sat-competition-2016/

[^3]: http://aclib.net/cssc2014/benchmarks.html
