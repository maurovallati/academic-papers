---
title: "Summary Report of The First International Competition on Computational Models of Argumentation"
authors: ["Matthias Thimm", "Serena Villata", "Federico Cerutti", "Nir Oren", "Hannes Strass", "Mauro Vallati"]
venue: "AI Mag."
year: 2016
type: "journal"
doi: "10.1609/AIMAG.V37I1.2640"
url: "https://doi.org/10.1609/AIMAG.V37I1.2640"
volume: "37"
issue: "1"
pages: "102"
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:journals/aim/ThimmVCOSV16"
---

> **Author accepted manuscript.** Matthias Thimm, Serena Villata, Federico Cerutti, Nir Oren, Hannes Strass, Mauro Vallati. Summary Report of The First International Competition on Computational Models of Argumentation. AI Mag., 2016.
> Published version: https://doi.org/10.1609/AIMAG.V37I1.2640

# Summary Report of The First International Competition on Computational Models of Argumentation

Matthias Thimm, Serena Villata, Federico Cerutti, Nir Oren, Hannes Strass, Mauro Vallati

> We review the First International Competition on Computational Models of Argumentation (ICMMA’15). The competition evaluated submitted solvers performance on four different computational tasks related to solving abstract argumentation frameworks. Each task evaluated solvers in ways that pushed the edge of existing performance by introducing new challenges. Despite being the first competition in this area, the high number of competitors entered, and differences in results, suggest that the competition will help shape the landscape of ongoing developments in argumentation theory solvers.

# Introduction

Computational models of argumentation are an active research discipline within Artificial Intelligence that has grown since the beginning of the 1990s (Dung 1995). While still a young field when compared to areas such as SAT solving and Logic Programming, the argumentation community is very active, with a conference series (COMMA, which began in 2006) and a variety of workshops and special issues of journals. Argumentation has also worked its way into a variety of applications. For example, Williams et al. ((2015)) described how argumentation techniques are used for recommending cancer treatments, while Toniolo et al. ((2015)) detail how argumentation-based techniques can support critical thinking and collaborative scientific inquiry or intelligence analysis.

Many of the problems that argumentation deals with are computationally difficult, and applications utilising argumentation therefore require efficient solvers. To encourage this line of research, we organised the First International Competition on Computational Models of Argumentation (ICCMA), with the intention of assessing and promoting state of the art solvers for abstract argumentation problems, and to identify families of challenging benchmarks for such solvers.

The objective of ICCMA’15 is to allow researchers to compare the performance of different solvers systematically on common benchmarks and rules. Moreover, as witnessed by competitions in other AI disciplines such as planning and SAT solving, we see ICCMA as a new pillar of the community which provides information and insights on the current state of the art, and highlights future challenges and developments.

This article summarises the first ICCMA held in 2015 (ICCMA’15). In this competition, solvers were invited to address standard decision and enumeration problems of abstract argumentation frameworks (Dunne and Wooldridge 2009). Solvers’ performance is evaluated based on their time taken to provide a correct solution for a problem; incorrect results were discarded. More information about the competition, including complete results and benchmarks, can be found on the ICCMA website.

# Tracks

In abstract argumentation (Dung 1995), a directed graph $`(A,R)`$ is used as knowledge representation formalism, where the set of nodes $`A`$ are identified with the arguments under consideration and $`R`$ represents a conflict-relation between arguments, i. e., $`aRb`$ for $`a,b\in A`$ if $`a`$ is a counterargument for $`b`$. The framework is abstract because the content of the arguments is left unspecified. They could, for example, consist of a chain of logical deductions from logic programming with defeasible rules (Simari 1992); a proof for a theorem in classical logic (Besnard and Hunter 2007); or an informal presumptive reason in favour of some conclusion (Walton et al. 2008). The notion of conflict then depends on the chosen formalisation. Irrespective of the precise formalisation used, one can identify a subset of arguments that can be collectively accepted given inter-argument conflicts. Such a subset is referred to as an *extension*, and (Dung 1995) defined four commonly used argumentation semantics  namely the complete (<span class="sans-serif">CO</span>), preferred (<span class="sans-serif">PR</span>), grounded (<span class="sans-serif">GR</span>), and stable (<span class="sans-serif">ST</span>) semantics  each of which define an extension differently. More precisely, a complete extension is a set of arguments which do not attack each other, and in which arguments defend each other; a preferred extension is a maximal (w.r.t. set inclusion) complete extension; the grounded extension is the minimal (w.r.t. set inclusion) complete extension; and a stable extension is a complete extension such that each argument not in the extension is attacked by at least one argument within the extension.

The competition was organized around four computational tasks of abstract argumentation:

1.  Given an abstract argumentation framework, determine some extension (<span class="sans-serif">SE</span>)

2.  Given an abstract argumentation framework, determine all extensions (<span class="sans-serif">EE</span>)

3.  Given an abstract argumentation framework and some argument, decide whether the given argument is contained in some extension (<span class="sans-serif">DC</span>)

4.  Given an abstract argumentation framework and some argument, decide whether the given argument is contained in all extensions (<span class="sans-serif">DS</span>)

Combining these four different tasks with the four semantics discussed above yields a total of 16 tracks that constituted ICCMA’15. Each submitted solver was free to support any number of these tracks.

# Participants

The competition received 18 solvers from research groups in Austria, China, Cyprus, Finland, France, Germany, Italy, Romania, and UK, of which eight were submitted to all tracks. The solvers used a variety of approaches and programming languages to solve the competition tasks. In particular, five solvers were based on transformations of argumentation problems to SAT, three on transformations to ASP, two on CSP, and eight were built on tailor-made algorithms. Seven solvers were implemented in C/C++, four in Java, two used shell-scripts for translations to other formalisms, and the remaining solvers were implemented in Haskell, Lisp, Prolog, Python, and Go.

All participants were required to submit the source code of their solver, which was made freely available after the competition, to foster independent evaluation and exploitation in research or real-world scenarios, and to hopefully allow for further refinements.

Submitted solvers were required to support the *probo* (Cerutti et al. 2014) command line interface, which was specifically designed for running and comparing solvers within ICCMA.

# Performance Evaluation

Each solver was evaluated over $`N`$ different argumentation graph instances within each track ($`N=192`$ for <span class="sans-serif">SE</span> and <span class="sans-serif">EE</span>, and 576 for <span class="sans-serif">DC</span> and <span class="sans-serif">DS</span>). Instances were generated with the intention of being challenging  one group of instances was generated so as to contain a large grounded extension and few extensions in the other semantics. This group’s graphs were large (1224 to 9473 arguments), and challenged solvers which scaled poorly (i.e., those which used combinatorial approaches for computing extensions). A second group of instances was smaller (141 to 400 arguments), but had a rich structure of stable, preferred, and complete extensions (up to 159 complete extensions for the largest graphs) and thus provided combinatorial challenges for solvers relying on simple search-based algorithms. A final group contained medium-sized graphs (185 to 996 arguments), and featured many strongly connected components with many extensions. This group was particularly challenging for solvers not able to decompose the graph into smaller components.

Each solver was given 10 minutes to solve an instance. For each correctly and timely solved instance the solver received one point, and a ranking for each track was obtained based on points scored on all its instances. Ties were broken by considering total runtime on all instances. Additionally, a global ranking of the solvers across all tracks was generated by computing the Borda count of all solvers in all tracks.

# Results and Concluding Remarks

The obtained rankings for all 16 tracks can be found on the competition website. The global ranking identified the following top three solvers:

1.  CoQuiAAS

2.  ArgSemSAT

3.  LabSATSolver

Another solver, Cegartix, participated in only three tracks (<span class="sans-serif">SE-PR</span>, <span class="sans-serif">EE-PR</span>, <span class="sans-serif">DS-PR</span>), but came top in all of these. It is interesting to note that these four solvers are based on SAT-solving techniques. Additionally, an Answer Set Programming based solver (ASPARTIX-D) came first in the four tracks related to the stable semantics; there is a strong relationship between these semantics and the answer set semantics which probably explains its strength in these tracks. Information on the solvers and their authors can also be found on the homepage of the competition.

Given the success of the competition, a second iteration will take place in 2017 with an extended number of tracks.

<div class="thebibliography">

Besnard, P., and Hunter, A. . . MIT Press.

Cerutti, F.; Oren, N.; Strass, H.; Thimm, M.; and Vallati, M. . A benchmark framework for a computational argumentation competition. 459.

Cerutti, F.; Oren, N.; Strass, H.; Thimm, M.; and Vallati, M. . : Supplementary notes on probo.

Dung, P. M. . . 77(2):321.

Dunne, P. E., and Wooldridge, M. . . In Rahwan, I., and Simari, G., eds., *Argumentation in AI*. Springer-Verlag. chapter 5, 85.

Simari, G. . . 53:125.

Toniolo, A.; Norman, T. J.; Etuk, A.; Cerutti, F.; Ouyang, R. W.; Srivastava, M.; Oren, N.; Dropps, T.; Allen, J. A.; and Sullivan, P. . . In *Proceedings of the 14th International Conference on Autonomous Agents and Multiagent Systems (AAMAS 2015)*, 781.

Walton, D. N.; Reed, C.; and Macagno, F. . . Cambridge University Press, NY.

Williams, M.; Liu, Z. W.; Hunter, A.; and Macbeth, F. . 87(3):290.

</div>

# Short Bios

**Matthias Thimm** is a senior lecturer at the Universität Koblenz-Landau, Germany. His main research interests are in knowledge representation and reasoning, particularly on aspects of uncertainty and inconsistency.

**Serena Villata** is a researcher at CNRS, France. Her main research interests are in knowledge representation and reasoning, particularly in argumentation theory, normative systems, and the semantic web.

**Federico Cerutti** is a lecturer at Cardiff University, UK. His main research interests are in knowledge representation and reasoning, and in computational models of trust.

**Nir Oren** is a senior lecturer at the University of Aberdeen, UK. His research interests lie in the area of agreement technologies, with specific interests in argumentation, normative reasoning, and trust and reputation systems.

**Hannes Strass** is a postdoctoral researcher at Leipzig University, Germany. His main research interest is in logic-based knowledge representation and reasoning.

**Mauro Vallati** is a research fellow at the PARK research group of the University of Huddersfield, United Kingdom. His main research interest is in AI planning. He was co-organiser of the 2014 edition of the International Planning Competition (IPC).

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-Besnard2008" class="csl-entry">

Besnard, Philippe, and Anthony Hunter. 2007. *<span class="nocase">Elements of argumentation</span>*. MIT Press. <https://doi.org/10.7551/mitpress/9780262026437.001.0001>.

</div>

<div id="ref-probo" class="csl-entry">

Cerutti, Federico, Nir Oren, Hannes Strass, Matthias Thimm, and Mauro Vallati. 2014. “A Benchmark Framework for a Computational Argumentation Competition.” *Proceedings of the 5th International Conference on Computational Models of Argument*, 459–60.

</div>

<div id="ref-dung1995" class="csl-entry">

Dung, Phan Minh. 1995. “<span class="nocase">On the Acceptability of Arguments and Its Fundamental Role in Nonmonotonic Reasoning, Logic Programming, and n-Person Games</span>.” *Artificial Intelligence* 77 (2): 321–57.

</div>

<div id="ref-dw:2009" class="csl-entry">

Dunne, Paul E., and Michael Wooldridge. 2009. “<span class="nocase">Complexity of abstract argumentation</span>.” Chap. 5 in *Argumentation in AI*, edited by I Rahwan and G Simari. Springer-Verlag.

</div>

<div id="ref-Simari1992" class="csl-entry">

Simari, G. 1992. “<span class="nocase">A mathematical treatment of defeasible reasoning and its implementation</span>.” *Artificial Intelligence* 53: 125–57. <https://doi.org/10.1016/0004-3702(92)90069-A>.

</div>

<div id="ref-Toniolo2015" class="csl-entry">

Toniolo, Alice, Timothy J. Norman, Anthony Etuk, et al. 2015. “<span class="nocase">Agent Support to Reasoning with Different Types of Evidence in Intelligence Analysis</span>.” *Proceedings of the 14th International Conference on Autonomous Agents and Multiagent Systems (AAMAS 2015)*, 781–89. <http://aamas2015.com/en/AAMAS_2015_USB/aamas/p781.pdf>.

</div>

<div id="ref-waltonetal2008" class="csl-entry">

Walton, Douglas N., Chris Reed, and Fabrizio Macagno. 2008. *Argumentation Schemes*. Cambridge University Press, NY.

</div>

<div id="ref-Williams2015" class="csl-entry">

Williams, Matt, Zi Wei Liu, Anthony Hunter, and Fergus Macbeth. 2015. “<span class="nocase">An updated systematic review of lung chemo-radiotherapy using a new evidence aggregation method.</span>” *Lung Cancer (Amsterdam, Netherlands)* 87 (3): 290–95. <https://doi.org/10.1016/j.lungcan.2014.12.004>.

</div>

</div>
