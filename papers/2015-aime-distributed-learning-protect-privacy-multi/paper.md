---
title: "Distributed Learning to Protect Privacy in Multi-centric Clinical Studies"
authors: ["Andrea Damiani", "Mauro Vallati", "Roberto Gatta", "Nicola Dinapoli", "Arthur Jochems", "Timo Deist", "Johan van Soest", "Andre Dekker", "Vincenzo Valentini"]
venue: "Artificial Intelligence in Medicine - 15th Conference on Artificial Intelligence in Medicine, AIME 2015, Pavia, Italy, June 17-20, 2015. Proceedings"
year: 2015
type: "conference"
doi: "10.1007/978-3-319-19551-3\\_8"
url: "https://doi.org/10.1007/978-3-319-19551-3\\_8"
volume: "9105"
pages: "65-75"
publisher: "Springer"
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:conf/aime/DamianiVGDJDSDV15"
abstract: "Research in medicine has to deal with the growing amount of data about patients which are made available by modern technologies. All these data might be used to support statistical studies, and for identifying causal relations. To use these data, which are spread across hospitals, efficient merging techniques as well as policies to deal with this sensitive information are strongly needed. In this paper we introduce and empirically test a distributed learning approach, to train Support Vector Machines (SVM), that allows to overcome problems related to privacy and data being spread around. The introduced technique allows to train algorithms without sharing any patients-related information, ensuring privacy and avoids the development of merging tools. We tested this approach on a large dataset and we described results, in terms of convergence and performance; we also provide considerations about the features of an IT architecture designed to support distributed learning computations."
---

> **Author accepted manuscript.** Andrea Damiani, Mauro Vallati, Roberto Gatta, Nicola Dinapoli, Arthur Jochems, Timo Deist, Johan van Soest, Andre Dekker, Vincenzo Valentini. Distributed Learning to Protect Privacy in Multi-centric Clinical Studies. Artificial Intelligence in Medicine - 15th Conference on Artificial Intelligence in Medicine, AIME 2015, Pavia, Italy, June 17-20, 2015. Proceedings, 2015.
> Published version: https://doi.org/10.1007/978-3-319-19551-3\_8

# Distributed Learning to Protect Privacy in Multi-centric Clinical Studies

Andrea Damiani, Mauro Vallati, Roberto Gatta, Nicola Dinapoli, Arthur Jochems, Timo Deist, Johan van Soest, Andre Dekker, Vincenzo Valentini

## Abstract

Research in medicine has to deal with the growing amount of data about patients which are made available by modern technologies. All these data might be used to support statistical studies, and for identifying causal relations. To use these data, which are spread across hospitals, efficient merging techniques as well as policies to deal with this sensitive information are strongly needed. In this paper we introduce and empirically test a distributed learning approach, to train Support Vector Machines (SVM), that allows to overcome problems related to privacy and data being spread around. The introduced technique allows to train algorithms without sharing any patients-related information, ensuring privacy and avoids the development of merging tools. We tested this approach on a large dataset and we described results, in terms of convergence and performance; we also provide considerations about the features of an IT architecture designed to support distributed learning computations.

**Keywords:** Distributed Learning $`\cdot`$ Patient Privacy Preserving $`\cdot`$ Multi-centric Clinical Studies

# Introduction

Modern research in medicine has to deal with a growing number of variables coming from the world of images, genomics, proteomics, etc. Given this huge number of variables, medical research requires an extremely large number of clinical cases to be studied, in order to support statistical inference and avoid overfitting issues. Considering the fact that each hospital only has a limited number of patients, cooperation among hospitals is needed to recruit adequately large cohorts of patients.

The most used method to do this type of research is the multi-centric study which requires some specific techniques for collecting and merging data. Traditional approaches are based on sharing Excel files, FileMaker or Access Databases, populated and maintained locally and then sent via e-mail. This approach has been overcome by the web, and the development of *ad hoc* websites and commercial products allowing a more flexible (and reliable) way to collect clinical data (e.g., https://www.openclinica.com/). However the exploitation of the Internet and its technologies raises a number of questions related to the privacy of involved data. Also the use of a central website means hospitals need to query their own information systems and subsequently enter the data in the central study system, which is often a manual, resource intensive process. The issue of guaranteeing patients’ privacy while performing research in medicine is becoming more and more present in the public debate. In fact, IT infrastructures and Machine Learning techniques encourage the development of multi-centric studies, dealing with increasing numbers of features and patient records, thus meeting the needs expressed by the medical research community . On the other hand this poses serious questions about the need of protecting the privacy of those involved in the studies. The best way to avoiding any privacy-related issue, while still exploiting multi-centric data, is to avoid sharing clinical data among different hospitals, training algorithms by sharing only few aggregate parameters among hospitals and guaranteeing the global convergence (*consensus*) to an acceptable shared mathematical model. The use of cryptography to send clinical data is not an effective solution: in fact, in this approach, a decryption key is used to reconstruct the dataset *far from the institution that collected it* before doing the analysis. We hypothesise in this study that Distributed Learning techniques are a good answer to this pressing issue .

It is well known that many Machine Learning algorithms lead to convex optimisation problems; if this is the case, as in our examples, the well-known Method of Lagrange Multipliers offers a solution, for instance, via the *dual ascent* algorithm. Interestingly, when a condition known as *strong duality* holds, together with additivity of the objective function, dual decomposition is possible and a form of parallel, privacy-preserving learning can be achieved, as shown by Dantzig and Wolf . Unfortunately, the dual ascent method is not very robust with respect to convergence and is also quite demanding in terms of assumptions. In order to overcome these limitations, the so called *augmented Lagrangian* was introduced, in which a regularisation term is included, thus improving both the problem’s differentiability and its convergence under milder assumptions. As a trade-off, separability is lost, and with it, so is distributed learning. Recently, several authors (e.g., ) proposed a novel approach for Distributed SVMs, in which DL across nodes is achieved through the exchange of limited information, namely a (subset of) the problem’s support vectors. While this approach gives good results by reducing the amount of data being transferred, i.e. the communication overhead, among nodes, it is not the preferred approach in medical environments. In this context, support vectors correspond to patients data, which should not be shared for the aforementioned privacy reasons. Among existing methods addressing the privacy issue, such as , , we found the approach proposed by Boyd particularly interesting for two reasons. First, it addresses the problem of Privacy Protection Distributed Learning with a method that leaves all patient data, including both features and outcomes, safely at the institution that collected them; this allows performing multi-centric studies even under the strictest privacy policy, either today or in the future. Second, the method is general: different learning algorithms, all leading to a convex optimisation problem, can be implemented under the same framework: we successfully experimented Support Vector Machines, L1 regularised linear regression (LASSO), and Logistic regression.

In this paper we propose the implementation of a Distributed Learning solution to train predictive models without sharing clinical data by exploiting the well-known Alternating Direction Method of Multipliers (ADMM) algorithm , which is a technique used to solve convex optimisation problems in parallel. Although several techniques handling similar problems have been proposed (see, e.g. ), ADMM has been selected due to its generality: it can handle logistic regression, *L-$`1`$* regularised linear regression, or SVM.

# Background

In this section we present the ADMM algorithm and we introduce the notion of convergence in distributed learning algorithms. We advise the interested reader to refer to for an in-depth theoretical analysis.

## Summarising Privacy Preserving Data Mining (PPDM) through ADMM

A general convex model fitting problem, like the LASSO (*L-$`1`$* regularised linear regression), logistic regression or SVM, can be expressed as

``` math
\begin{equation}
\text{minimize}\quad l\left(A\xi-b \right)+r(\xi)
\end{equation}
```

where $`\xi \in \mathbb{R}^n`$ is the vector of unknown parameters, $`A \in \mathbb{R}^{m\times n}`$ is the feature matrix (or a matrix that can be built from it and the label vector through affine transformations), $`b \in \mathbb{R}^m`$ is the output (sometimes called *labels*) vector, $`l:\mathbb{R}^m \rightarrow \mathbb{R}^n`$ is a convex loss function, and $`r:\mathbb{R}^n \rightarrow \mathbb{R}`$ is a convex regularisation function.

We also add a further hypothesis, that both $`l()`$ and $`r()`$ are additive, and it can be proved that SVM’s, logistic regression and LASSO loss functions all fall in this category, and that the typical regularisation functions, and namely the norm-1, norm-2 and norm-$`\infty`$ functions, are all separable in the sense above described. This is crucial: if an objective function is not additive, i.e. *commutative* and *associative*, then this solution cannot be pursued.

Our examples all fall under the category of the *global variable consensus with regularisation* problem:

``` math
\begin{equation}
\begin{array}{llc}
\text{minimize} & f(x)=\sum_{i=1}^N f_i(x_i)+g(z) \\
\text{subject to} & x_i-z=0 & i=1,\dots , N
\end{array}
\end{equation}
```

in which $`g(z)=\lambda \Vert z \Vert`$ is the regularisation term with parameter $`\lambda`$ and the $`N`$ constraints enforce consensus among nodes. The ADMM iterations for this problem, with *augmented Lagrangian* parameter $`\rho`$, are

``` math
\begin{equation}
\label{ADMMiter}
\begin{aligned}
x_i^{k+1} & := \underset{x_i}{\text{argmin}}\left(f_i(x_i)+(\rho/2)\left\Vert x_i-z^k+u_i^k \right\Vert_2^2\right)\\
z^{k+1} & := \underset{z}{\text{argmin}}\left(g(z)+(N\rho/2) \left\Vert z-\overline{x}^{k+1}-\overline{u}^k\right\Vert_2^2\right)\\
u_i^{k+1} & := u_i^k + x_i^{k+1}-z^{k+1}
\end{aligned}
\end{equation}
```

The algorithm amounts to a Gauss-Seidel pass for $`x-`$ and $`z-`$ updates, followed by a dual $`u-`$update performed via gradient ascent. The $`x-`$update can be performed in parallel on all the involved nodes and then the other two updates happen at a Master, i.e. *central* level, for consensus.

By exploiting results from the Proximity Operators theory, the iterations (<a href="#ADMMiter" data-reference-type="ref" data-reference="ADMMiter">[ADMMiter]</a>) can be further simplified according to the structure of the regularisation term, as in the computation schema for for Support Vector Machines ($`L_2`$ regularised):

``` math
\begin{equation}
\begin{array}{lcl}
x_i^{k+1} & := & \mathop{\mathrm{arg\!\min}}_{\xi} \left( 1^T\left( A_i\xi+1 \right)_+ +\left(\rho/2 \right) \left\Vert \xi-z^k+u_i^k \right\Vert_2^2
\right) \\
z^{k+1} & := &  \frac{N\rho}{\left( 1/\lambda \right)+N \rho} \left( \overline{x}^{k+1} + \overline{u}^k \right) \\
u_i^{k+1} & := & u_i^k+x_i^{k+1}-z^{k+1}
\end{array}
\end{equation}
```

A similar approach can be used for Logistic Regression and LASSO.

## Convergence

When the $`f`$ and $`g`$ functions are closed, proper, and convex, and the extended Lagrangian $`L_0`$ has a saddle point, we have (proof can be found in ):

1.  *Residual Convergence* $`r^k=x^k-\overline{x}^k\rightarrow0`$ as $`k\rightarrow\infty`$, meaning that consensus is eventually achieved.

2.  *Objective convergence* $`f(x^k)+g(z^k) \rightarrow p^*`$ as $`k \rightarrow \infty`$: the iterations converge toward the unique optimal point.

3.  *Dual variable convergence* $`u^k \rightarrow u^*`$ as $`k \rightarrow \infty`$, where $`u^*`$ is a (scaled) dual optimal point.

### Stopping criteria

The stopping check is performed at the Master level, as follows:

The $`\Vert r^k \Vert_2`$ and $`\Vert s^k \Vert_2`$ quantities are obtained from

``` math
\begin{equation}
\begin{array}{ccc}
\Vert r^k \Vert_2^2= \sum_{i=1}^N \Vert x_i^k-\overline{x}^k \Vert_2^2 & \text{and} & \Vert s^k \Vert_2^2=\Vert \overline{x}^k-\overline{x}^{k-1} \Vert_2^2
\end{array}
\end{equation}
```

and the $`\epsilon^{pri}`$ and $`\epsilon^{dual}`$ are defined as

``` math
\begin{equation*}
\begin{array}{lcl}
\epsilon^{pri} & := & \sqrt{n}\, \epsilon^{abs}+\epsilon^{rel}\max{\left\lbrace \left\Vert x^k \right\Vert_2,\left\Vert -z^k \right\Vert_2 \right\rbrace }\\

\epsilon^{dual} & := & \sqrt{n}\, \epsilon^{abs}+\epsilon^{rel}\rho\left\Vert u^k \right\Vert_2
\end{array}
\end{equation*}
```

We stop the iterations when

``` math
\begin{equation}
\left\Vert r^k \right\Vert_2 \leq \epsilon^{pri}\qquad \text{and} \qquad \left\Vert s^k \right\Vert_2 \leq \epsilon^{dual}
\end{equation}
```

Reasonable values for $`\epsilon^{rel}`$ are usually in the range $`10^{-4} - 10^{-3}`$, while the value of $`\epsilon^{abs}`$ is problem-dependent.

From an analysis of the stopping conditions, we see that the first one computes the standard deviation among nodes, thus enforcing consensus; the second one computes the difference between the models obtained by two consecutive iterations. Asking that both quantities are small is equivalent to checking that consensus achievement does not happen at the cost of an excessive suboptimality.

It should also be noted that the method guarantees convergence to the optimal solution, and that this solution is the same that would have been obtained had all the data been consolidated at the same site; alas, convergence is generally not fast. On the other hand, the first ten iterations usually lead close to final solution; depending on the problem at hand, a balance can then be found between accuracy and time complexity.

# Infrastructure

In the proposed approach, software agents, called Slave Nodes (SN) are sent to each hospital, train on local data and exchange part of the results with an external arbiter, called the Master Node (MN). The MN collects all the results, calculates new coefficients and sends them back to SNs. The computation is performed and after a finite number of cycles, all the Slave Nodes converge to the same result. It should be noted that the exchanged parameters do not allow in any case, from a mathematical point of view, the derivation of any information about any single patient. The general schema of interactions is shown in Figure <a href="#fig:interactions" data-reference-type="ref" data-reference="fig:interactions">1</a>. In a first step (top left) nodes calculate the vector $`X`$ at time $`t+1`$ by considering $`X(t)`$, $`z(y)`$ and $`y(t)`$. After computation, $`X(t+1)`$ is sent to the Master node (top right). Master is now able to calculate $`z(t+1)`$ and $`u(t+1)`$ (top right), and returns $`z(t+1)`$ and $`u(t+1)`$. Finally, the value of $`t`$ is incremented, and the process is repeated until the stopping criteria are satisfied.

<figure id="fig:interactions" data-latex-placement="t">
<span class="image placeholder" data-original-image-src="dl_01" data-original-image-title=""></span>
<figcaption>The general schema of interactions between Master and Nodes.</figcaption>
</figure>

# Empirical Analysis

Our experimental analysis is aimed at investigating the adaptation proposed by Boyd et al. , in terms of convergence and performance, with regards to the number and type of clinical variables included in the model.

In order to evaluate the performance on different optimising engines, we developed three different implementations of the Distributed SVM: namely in R, Mathematica and MATLAB. Implementations were tested on 5,542 simulations, on the R implementation[^1]. Each simulated study was different and data was randomly generated [^2]. Concerning the statistical distribution of clinical variables, we considered a single clinical outcome with two classes, i.e., survived versus dead. For each centre and for each computation we defined a random number $`M`$ of clinical cases (called sample points) and an arbitrary number of $`K`$ independent clinical variables (covariates), defining a $`K-`$dimensional space. Given a centre, the $`j_{th}`$ clinical case is a t-uple built as:\
$`\{Class, V_{1}, V_{2}, ...., V_{M}  \}`$ where $`Class=\{-1,+1 \}`$ is the clinical outcome (i.e. 1 = survived, -1 = dead) and the generic $`V_{j}`$ is the clinical variable (independent variable, or covariate) which has value:

``` math
\begin{equation}
O_{j}^{Class} = N(N(Class,sd2),sd1)
\end{equation}
```

where $`N(\mu,\sigma)`$ is a normal distribution with mean and standard deviation $`\mu`$ and $`\sigma`$, respectively. In our analysis, $`sd1`$ is a factor introduced to have different levels of linear separability of the space, and $`sd2`$ is used to reproduce the presence of significantly different statistics, for a feature, across sites (i.e., a bias due to different patient population across the nodes). Both $`sd1`$ and $`sd2`$ were obtained by a uniform distribution probability: in our case $`sd1 = Unif[0.5,0.9]`$ and $`sd1= Unif[0,0.5]`$. This cited model built the clinical variables independently but not identically distributed.

Used optimisers are the optimx package for R (which itself includes a large number of optimisers), CVS for MATLAB and the embedded Quasi-Newton Methods in Mathematica. In our experimental analysis we considered, for each computation, the following features:

number of nodes:  
uniformly distributed between 2 and 10. It represents the number of hospitals involved in computation;

number of features:  
an integer, taken from a uniform distribution from 2 to 10;

$`sd1`$, $`sd2`$:  
the previously introduced factors for controlling the population of considered hospitals.

$`\rho`$, $`\alpha`$, $`\lambda`$:  
uniformly distributed between 1.2 and 1.8. These parameters control the convergence speed of the DL mathematical model;

number of samples per nodes:  
uniformly distributed from 50 to 500. It represents the simulated number of patients per hospital. Per our experience these cover small to large university hospital for rectal cancer.

The experimental analysis is focused on computations that converge within 2,000 iterations, which means 4882 experiments (660 experiments took more than 2,000 iterations). Results are shown in Figure <a href="#fig:crossCorrelationMatrix" data-reference-type="ref" data-reference="fig:crossCorrelationMatrix">2</a>. According to such results, the feature which can play a significant role seems to be the number of covariates, or clinical variables, which affects both accuracy of final model and the number of interactions needed to converge. Also, the number of clinical variables plays an important role, in particular in terms of the number of iterations. This means that a statistical analysis based on a backward elimination for covariates selection seems to be a costly strategy in terms of time. Attention should be thus be paid to feature selection, possibly by applying a forward selection or more advanced techniques, such as .

<figure id="fig:crossCorrelationMatrix" data-latex-placement="t">
<span class="image placeholder" data-original-image-src="crossCorrelationMatrix_v5" data-original-image-title=""></span>
<figcaption>Cross Correlation Matrix built using the Pearson correlation method. </figcaption>
</figure>

# Discussion

The performed analysis allows us to derive interesting insights:

- policies about Internet connections are very heterogeneous among different hospitals. In most cases, with the exception of a VPN, hospitals do not accept connections from external Internet site, including for research or clinical activities purposes. Moreover, a VPN connection can be slow and unstable. On the other hand, almost all hospitals allow web browser connection, so an HTTP connection can be a good solution both for the accessibility of the channel and the availability of technology to work with. The problem of “one way" data, in a context of web-technologies, can be solved by polling from a client located inside the hospital towards a web server, which manages the messages between nodes. This solution, while apparently solving all issues, is time consuming, because an infrastructure based on a polling strategy in normally slower than an asynchronous one, and generates a lot of redundant network traffic.

- R, Mathematica and MATLAB work well as computation engines, but they show inhomogeneous performances as optimisers. Differences in performance can be significant . This can affect convergence in terms of both efficacy and efficiency.

- In a distributed learning scenario, the Data Manager has a different role than his current one. In particular, he is no more in charge of evaluating and manipulating data directly. Although such activities are still important and can not be avoided, in a DL scenario they should be guaranteed in a different way. Distributed Learning can effectively solve the problem of privacy, but it poses new challenges regarding lexical/syntactic/semantic data check, consensus about the ontology, identification of statistical biases among centres, which still have to be solved.

<figure id="fig:mainSchema" data-latex-placement="t">
<span class="image placeholder" data-original-image-src="dlMainSchema03_v6" data-original-image-title=""></span>
<figcaption>A general architecture of technologies used (left), and a simplified sequence diagram regarding message exchanging to begin a calculus (right).</figcaption>
</figure>

Finally, we investigated the critical issues of a proposed DL architecture, by also testing some simple proofs of concept. A first set of tests was made by running the algorithm developed in Mathematica on a VPN, simulating computation among 4/5 nodes. Then we implemented the same framework in PHP, in order to experiment a web-based implementation and shed some light on weaknesses. Figure <a href="#fig:mainSchema" data-reference-type="ref" data-reference="fig:mainSchema">3</a> shows the implemented nodes structure. Node#2 plays the role of *master*. Despite the different roles in computation, the nodes structure is the same. Differences arise in the web-technologies integrating different scripts written in R. Right part of Figure <a href="#fig:mainSchema" data-reference-type="ref" data-reference="fig:mainSchema">3</a> shows a simplified sequence diagram regarding message exchanging needed to begin a calculus. (1) the *master* asks to Node#3 and Node#1 if they are available for a computation, and waits for a response. Message (1) forces Nodes \#3 and \#1 to change state to S1; they therefore become *slave* nodes, and prepare the environment for the computation. Finally, they move autonomously to state S2, which means “ready for computation". Once the *master* has received all the “ok" from recruited *slaves* (2), it changes its state to M1, in order to calculate vectors $`U`$ and $`Z`$. Then, the master goes into state M2, sends the calculated vectors (3) and waits for answers. *Slaves* receive (3), move to state S3, in which they calculate their own $`X`$ vectors, and at the end they send back $`X`$ to the *m*aster using the message (4). *Master* gets back all $`X`$ from *slaves*, and turns again to state M2 to calculate the new vectors, $`Z`$ and $`U`$, for the second iteration.

# Conclusion

Modern medical technologies are making a large and always increasing amount of information available about patients. On the one hand, this potentially allows us to gain a better understanding of causal relations between observed variables. On the other hand detecting such casual relations needs large patients data in order to perform reliable and meaningful investigations. Since each hospital only treats a limited number of patients, multi-centric studies are more and more common. Multi-centric studies raise a number of issues, mainly related to the way in which patients data are collected, merged and shared. In particular, privacy of patients is an important factor that must be guaranteed. Several countries are currently studying quite restrictive laws to protect patients privacy. Given this context, avoiding privacy-related issues, but still being able to exploit multi-centric data, is possible by using distributed learning techniques.

In this paper, we introduced and empirically tested a distributed learning approach, based on the ADMM algorithm. The proposed technique allows one to train algorithms without sharing any patient-related information, therefore ensuring privacy and avoiding the development of tools to merge patients at a central site. Our experimental analysis, performed on a large set of simulated data, showed the importance of the number of covariates, with regards to number of iterations for convergence and performance. Finally, we discussed the critical parts of the architecture that can support this sort of distributed learning computations.

Future works include the development of the required large IT infrastructure for using the distributed learning approach in real-world multi-centric studies.

[^1]: R implementation can be found at https://github.com/kbolab/pancabbestia.git

[^2]: Data used for the experimental analysis are available at: http://helios.hud.ac.uk/scommv/storage/csvData.tar.gz
