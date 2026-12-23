---
title: "Leveraging process mining for modeling progression trajectories in amyotrophic lateral sclerosis"
authors: ["Erica Tavazzi", "Roberto Gatta", "Mauro Vallati", "Stefano Cotti Piccinelli", "Massimiliano Filosto", "Alessandro Padovani", "Maurizio Castellano", "Barbara Di Camillo"]
venue: "BMC Medical Informatics Decis. Mak."
year: 2022
type: "journal"
doi: "10.1186/S12911-023-02113-7"
url: "https://doi.org/10.1186/S12911-023-02113-7"
volume: "22-S"
issue: "6"
pages: "346"
keywords: ["Amyotrophic lateral sclerosis", "progression trajectories", "process mining", "process discovery", "patient stratification", "prognosis"]
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:journals/midm/TavazziGVPFPCC22"
abstract: "Background Amyotrophic Lateral Sclerosis (ALS) is a neurodegenerative disease whose spreading and progression mechanisms are still unclear. The ability to predict ALS prognosis would improve the patients' quality of life and support clinicians in planning treatments. In this paper, we investigate ALS evolution trajectories using Process Mining (PM) techniques enriched to both easily mine processes and automatically reveal how the pathways differentiate according to patients' characteristics. Methods We consider data collected in two distinct data sources, namely the Pooled Resource Open-Access ALS Clinical Trials (PRO-ACT) dataset and a real-world clinical register (ALS-BS) including data of patients followed up in two tertiary clinical centers of Brescia (Italy). With a focus on the functional abilities progressively impaired as the disease progresses, we use two Process Discovery methods, namely the Directly-Follows Graph and the CareFlow Miner, to mine the population disease trajectories on the PRO-ACT dataset. We characterize the impairment trajectories in terms of patterns, timing, and probabilities, and investigate the effect of some patients' characteristics at onset on the followed paths. Finally, we perform a comparative study of the impairment trajectories mined in PRO-ACT vs ALS-BS. Results We delineate the progression pathways on PRO-ACT, identifying the predominant disabilities at different stages of the disease: for instance, 85% of patients enter the trials without disabilities, and 48% of them experience the impairment of Walking/Self-care abilities first. We then test how a spinal onset increases the risk of experiencing the loss of Walking/Self-care ability as first impairment (52% vs 27% of patients develop it as the first impairment in the spinal vs the bulbar cohorts, respectively), as well as how an older age at onset corresponds to a more rapid progression to death. When compared, the PRO-ACT and the ALS-BS patient populations present some similarities in terms of natural progression of the disease, as well as some differences in terms of observed trajectories plausibly due to the trial scheduling and recruitment criteria. Conclusions We exploited PM to provide an overview of the evolution scenarios of an ALS trial population and to preliminary compare it to the progression observed in a clinical cohort. Future work will focus on further improving the understanding of the disease progression mechanisms, by including additional real-world subjects as well as by extending the set of events considered in the impairment trajectories."
---

> **Author accepted manuscript.** Erica Tavazzi, Roberto Gatta, Mauro Vallati, Stefano Cotti Piccinelli, Massimiliano Filosto, Alessandro Padovani, Maurizio Castellano, Barbara Di Camillo. Leveraging process mining for modeling progression trajectories in amyotrophic lateral sclerosis. BMC Medical Informatics Decis. Mak., 2022.
> Published version: https://doi.org/10.1186/S12911-023-02113-7

# Leveraging process mining for modeling progression trajectories in amyotrophic lateral sclerosis

Erica Tavazzi, Roberto Gatta, Mauro Vallati, Stefano Cotti Piccinelli, Massimiliano Filosto, Alessandro Padovani, Maurizio Castellano, Barbara Di Camillo

## Abstract

Background Amyotrophic Lateral Sclerosis (ALS) is a neurodegenerative disease whose spreading and progression mechanisms are still unclear. The ability to predict ALS prognosis would improve the patients' quality of life and support clinicians in planning treatments. In this paper, we investigate ALS evolution trajectories using Process Mining (PM) techniques enriched to both easily mine processes and automatically reveal how the pathways differentiate according to patients' characteristics. Methods We consider data collected in two distinct data sources, namely the Pooled Resource Open-Access ALS Clinical Trials (PRO-ACT) dataset and a real-world clinical register (ALS-BS) including data of patients followed up in two tertiary clinical centers of Brescia (Italy). With a focus on the functional abilities progressively impaired as the disease progresses, we use two Process Discovery methods, namely the Directly-Follows Graph and the CareFlow Miner, to mine the population disease trajectories on the PRO-ACT dataset. We characterize the impairment trajectories in terms of patterns, timing, and probabilities, and investigate the effect of some patients' characteristics at onset on the followed paths. Finally, we perform a comparative study of the impairment trajectories mined in PRO-ACT vs ALS-BS. Results We delineate the progression pathways on PRO-ACT, identifying the predominant disabilities at different stages of the disease: for instance, 85% of patients enter the trials without disabilities, and 48% of them experience the impairment of Walking/Self-care abilities first. We then test how a spinal onset increases the risk of experiencing the loss of Walking/Self-care ability as first impairment (52% vs 27% of patients develop it as the first impairment in the spinal vs the bulbar cohorts, respectively), as well as how an older age at onset corresponds to a more rapid progression to death. When compared, the PRO-ACT and the ALS-BS patient populations present some similarities in terms of natural progression of the disease, as well as some differences in terms of observed trajectories plausibly due to the trial scheduling and recruitment criteria. Conclusions We exploited PM to provide an overview of the evolution scenarios of an ALS trial population and to preliminary compare it to the progression observed in a clinical cohort. Future work will focus on further improving the understanding of the disease progression mechanisms, by including additional real-world subjects as well as by extending the set of events considered in the impairment trajectories.

<div class="frontmatter">

<div class="abstractbox">

**Keywords:** 

</div>

</div>

# Background

Amyotrophic Lateral Sclerosis (ALS) is a rare neurological disease primarily affecting motor neurons, causing progressive paralysis of voluntary muscles and leading to death following respiratory insufficiency, usually within 3-5 years from onset. Clinical picture is characterized by signs of both upper and lower motor neuron involvement combined in a variable manner in terms of severity and distribution, which results in a consistent clinical heterogeneity. Strong differences in rate of progression, age of onset, site of onset (bulbar vs spinal), duration of the disease, and association with other conditions are frequently observed in clinical practice and contribute to the wide clinical heterogeneity, making diagnosis as well as prognosis, clinical trial design, and development of therapies very challenging (<span class="nocase">Beghi et al.</span> 2011). Genetic heterogeneity is also well known in ALS with more than 40 identified genes playing a causal role or conferring susceptibility, thus further contributing to the biological heterogeneity of the disease (Goyal et al. 2020).

In this context, there is a significant need for data-driven tools capable of modeling the progression of ALS to describe the manifold nature of this disease, to identify risk factors, to group patients based on similar evolution patterns, and to support personalized prediction. For this reason, there is a growing interest in methods for mining and analyzing the progression of ALS, particularly by considering longitudinal clinical data.

## Related work

In the last decade, a number of predictive tools have been developed to forecast ALS clinical end-points such as the rate of future progression, the impairment of functional capabilities, and survival, the latter often coded as a composite outcome including the administration of tracheostomy. Moreover, several data-driven and clinical criteria aimed at stratifying patients into meaningful subgroups based on their clinical characteristics or prognosis similarity have been proposed.

In 2012 and 2015, two distinct DREAM (Dialogue for Reverse Engineering Assessments and Methods) Challenges have been organized with the purpose of boosting research on ALS towards the development of computational tools for prediction and stratification purposes, respectively (<span class="nocase">Küffner et al.</span> 2015; <span class="nocase">Kueffner et al.</span> 2019). Starting from the data of ALS patients included in both clinical trials and real-world registries and collected over the 3 first months of visit, the participants were asked in a case to predict the progression of the disease and the survival in the subsequent months, in the other to identify and characterize clinically relevant sub-populations of patients. Various solutions were proposed, with Bayesian Trees, Random Forests (RF), and non-parametric regression being predominant in the prediction challenge, and with RF, Gradient Boosting Regression Trees, Support Vector Machines, and Gaussian Process Regression largely used for stratification. As a result, these initiatives have successfully led to the identification of features with a significant predictive potential and/or discriminative effect on the patient clusters, shedding a light on the phenotypic heterogeneity of ALS. It is interesting to observe how, in both challenges, participants were provided with data collected over a time window that could be used to model the progression trend and, consequently, to infer the subjects’ prognosis or their sub-population membership. Participants implemented different strategies to effectively extract information from the supplied dynamic features and use it in their models: in the prediction challenge, for instance, some teams converted the time-resolved data collected in the first 3 months of visit of each patient into a set of derived static features representing their evolution, such as the minimum, maximum, or slope of their values.

This embedding and, more in general, the use of longitudinal information is in contrast to the choice made in other state-of-the-art works, where the prediction/stratification task is addressed starting from the patients’ information collected at a static point only, like for instance their first visit (e.g., (Grollemund et al. 2021; <span class="nocase">Westeneng et al.</span> 2018; Marin et al. 2016) for stratification, (Taylor et al. 2016; Grollemund et al. 2021) for prediction).

As another option to effectively use the dynamically collected patient information for describing the patient status and producing a prognostic prediction, Carreiro *et al.* proposed an approach based on patient snapshots and time windows (Carreiro et al. 2015). In this work, the patient condition at a given time point is enriched by grouping together the clinical tests performed inside a considered time interval using hierarchical clustering. These snapshots are then used to predict the probability of each patient to require assisted ventilation after a given time window from the clinical evaluation, using state-of-the-art classifiers. The authors showed how combining the use of patient snapshots and time windows significantly improved the performance with respect to a baseline Cox proportional hazards regression model which supported only the use of temporal windows in the analysis. This snapshot-based approach has also recently been used by Müller *et al.* (Müller et al. 2021): using longitudinal data from a large cohort of ALS patients treated in a Portuguese ALS clinic in Lisbon, the authors employed recurrent neural networks to predict the decline in breathing capability, as measured by clinical administration of non-invasive ventilation (NIV). Noticeably, in this work a specific focus was also put on the explainability of the learned predictive models, using Deep Shapley Additive Explanations (Deep-SHAP) (Lundberg and Lee 2017) and promoting the communication of the outcomes with clinical researchers to assess the approach practical utility in aiding prognostic prediction and improving patient care.

The whole range of temporal information included in six real-world clinical registers has been recently used to build two distinct disease progression models based on Dynamic Bayesian Networks (<span class="nocase">Tavazzi et al.</span> 2022). Such models are able to catch and explicitly represent the relationships occurring among the variables constituting the datasets over time in terms of conditional probabilities, as well as the pathways along which they influence the disease progression. Therefore, the networks can be employed to both identify inter-dependencies of interest and to simulate the prognosis of new sets of patients starting from their information collected during the first visit. Moreover, the implemented tool allows to predict the time to loss of independence in four characteristic functional domains affected by ALS and survival, as well as to assess the effect of different biomarkers on the disease course.

With the aim of better explaining the progressive nature of ALS and exploiting it for improving personalized prognostic forecasting, Carreiro *et al.* employed a temporal mining-based approach, namely the Sequential Pattern Mining (SPM), for finding the frequent progression patterns within an ALS population (Carreiro et al., n.d.). A pattern consists of a series of transactions, each of them being an evaluation performed during the patient’s follow-up and constituted by items coded as a pair (exam, value). Patterns allow to characterize the progression behaviors in the population, but, as a limitation, require the data variables to be prior categorized. The most frequent patterns were then extracted and included as features in a classification setting for forecasting the need of NIV by the patient, providing an enhancement in the classification performance. Similarly, Martins *et al.* employed a combination of Itemset Mining (Zaki et al. 2014) and SPM to discover both disease presentation patterns and disease progression patterns, from static data collected at diagnosis and temporal data from patient follow-up, respectively (Martins et al. 2021). These patterns were then used as features in prognostic models, allowing predictions to take disease development into account and improving model interpretability.

In other works, patient disease trajectories were modeled in terms of variations of clinical indices collected in the clinical practice to assess and keep track of the patient status. For instance, Gomeni *et al.* modeled ALS progression in terms of individual patterns of decline of functional abilities (Gomeni et al. 2014), as measured through the revised Amyotrophic Lateral Sclerosis Functional Rating Scale (revised ALSFRS, or ALSFRS-R) (<span class="nocase">Cedarbaum et al.</span> 1999). Ackrivo *et al.* employed Forced Vital Capacity (FVC) trajectories to identify three clinical phenotypes of ALS respiratory progression (Ackrivo et al. 2019); Thakore *et al.* gained insights into progression of ALS by applying Markov models to ALS stages coded by multiple functional scores, being able to adequately describe transitions from a progression stage to the next, especially in the first phase of the disease (Thakore et al. 2018).

The dynamic nature of ALS as recorded in the clinical records can also be exploited for other than descriptive or predictive purposes, such as for imputing missing data. Tavazzi *et al.* recently proposed a strategy based on a mutual information-weighted k-nearest neighbors (k-NN) algorithm able to impute clinical datasets constituted by mixed-type static and dynamic variables (Tavazzi, Daberdaku, et al. 2020). By employing as k-NN samples windowed sets of visits properly structured and an *ad hoc*-developed similarity metrics able to compare the disease evolution while handling the simultaneous presence of missing information in different types of variables, the method was proved to effectively impute an ALS clinical register.

## Aim of this work

Despite the growing interest in understanding and predicting the progressive nature of ALS, hardly any of the aforementioned works allows and the same time both to neatly represent the entire evolution of the disease and to effectively describe how the patients’ characteristics affect the progression’s trajectory. Moreover, the given models cannot provide an easy to understand and comprehensive overview of the most probable scenarios of evolution of the patient status, rather often limiting the forecasting to a single progression end-point or assigning the subject to a single, static progression phenotype.

In this work, we aim at modeling the progression trajectories of ALS employing an alternative approach based on Process Mining (PM). PM is a relatively young discipline arose in the process management context, that provides methodologies to support the analysis of operational processes starting from the Event Logs (ELs) recorded by an information system (<span class="nocase">Aalst et al.</span> 2011). Specifically, an EL is a collection of relevant activities (or events), each referred to a case and labeled with its occurrence time, plus an optional set of features, defined attributes, that characterize the case or the activity. Namely, the list of events of each case constitutes a *trace* in the EL.

There are three categories of process mining techniques:

1.  *Process Discovery*, that aims at mining the data to represent the process that produced them (Aalst et al. 2004);

2.  *Conformance Checking*, that allows to assess the compliance of an EL with regards to a given process model or, vice versa, to what extent a given process model reflects an input EL (Aalst et al. 2012);

3.  *Process Enhancement*, that enables to improve the efficiency of an existing process model using process data, by providing means for problem diagnosis or delay prediction, as well as recommending process redesigns and supporting decision making (Aalst 2011).

PM has recently gained momentum in a variety of domains, including healthcare. As more digitalized data become available, more processes can be mined, providing insights on patient care and resource allocation. Specifically, the processes in this context can be distinguished into clinical and administrative/organizational (Lenz and Reichert 2007). As reported in two recent surveys of PM in healthcare (Rojas et al. 2016; De Roock and Martin 2022), clinical processes are the object of most of the state-of-the-art works, with applications including Cardiology (see, for instance, (Kusuma et al. 2018; Balakhontceva et al. 2018)), Oncology (e.g., (Kurniati et al. 2016; Dagliati et al. 2018; Tavazzi, Gerard, et al. 2020)), Primary Care (e.g., (Williams et al. 2018; Litchfield et al. 2018)), and Emergency Care (e.g., (<span class="nocase">Martinez-Millana et al.</span> 2019; Mertens et al. 2020)). On the other side, organizational processes applications comprehend billing (Yang and Hwang 2006; Huang et al. 2016) and reimbursement (Gerhardt et al. 2018) processes.

As a limitation, most of the PM-based analyses performed in the healthcare domain focus on the application of classical Process Discovery methods (such as the Heuristic Miner (Weijters et al. 2006) and the Inductive Miner (Leemans et al. 2013)), missing the opportunity to support the discovered processes with the adoption of statistical inference. With specific reference to Process Discovery, this is reflected in two main drawbacks: (i) the evidence of the PM results is not systematically supported by statistical inference, and (ii) PM does not exploit the approaches that are most familiar to medical doctors, hence reducing the trust in the results and analysis.

To address the above-mentioned drawbacks of traditional PM-based analysis, in this work we implement a novel process-oriented analysis for mining and describing the progression of ALS, gaining insights on its mechanisms and performing inferential studies. Specifically, we focus on the progressive impairment of the patients’ functional abilities as the disease progresses, employing the ALS Milano-Torino staging system (Chiò et al. 2015) to quantitatively characterize the health worsening over time, together with the survival outcome.

Starting from two distinct ALS datasets, namely, a clinical trial and a real-world one, we first structure the patients’ longitudinal information collected during their follow-up as an EL. Then, by employing Process Discovery techniques such as the Directly-Follows Graph and the CareFlow Miner (Dagliati et al. 2018), we discover the underlying processes that generated the patients’ ELs. We are then in the position to analyze the patterns of evolution over the populations, and to investigate the inferential potential of the mined processes in terms of capability to describe and differentiate the prognosis – for instance, in terms of timing or sequence of events – based on the value of specific covariates at baseline. Finally, we compare the process built on the clinical trial data with the one obtained on the real-world setting data, to assess the differences and similarities among the pathways followed by two populations, that have been recruited and followed-up according to different criteria and scheduling. To the best of our knowledge, this is the first time that such a principled PM-based analysis has been performed on ALS: it is a step that can foster and support a better understanding of the hidden processes behind the progression of this disease.

# Methods

The proposed methodology includes the following three main phases:

1.  *Data structuring:* the data are processed and shaped in the form of an EL, with attributes and events formatted according to the aims of the analyses. More ELs can be produced, at this point, to highlight different aspects of the data. The ELs can be iteratively refined by removing irrelevant, incomplete or wrong information to enable the next analysis stage. Specifically, here we derive for each patient a trace consisting of tuples \<patient ID, Event, Timestamp, *Attributes*\>, with the Events being the functional impairments and the survival status (death/censoring), and the *Attributes* being a small set of features characterizing the patient baseline condition.

2.  *Process Discovery:* this phase aims at discovering the processes that generated the data, starting from the provided EL. However, noisy data may compromise the reliability and the accuracy of the mined processes. A number of techniques, like the Alpha algorithm (Aalst et al. 2004), the Heuristic Miner (Weijters et al. 2006), the Fuzzy Miner (Günther and Aalst 2007), or the Inductive Miner (Leemans et al. 2013) can be employed in this phase. As a positive feature, many PM algorithms provide a graphical output of the mined processes which facilitates both their interpretation and communication. In this work, we exploit two state-of-the-art Process Discovery techniques, namely the Directly-Follows Graph and the CareFlow Miner (Dagliati et al. 2018).

3.  *Process Analysis:* both descriptive and inferential analyses can be performed on the mined processes, allowing the implementation of the classical steps of statistical analysis, here in a process-oriented setting (Tavazzi, Gerard, et al. 2020).

    From a descriptive point of view, processes can be investigated to identify volumes, general data distribution and reveal statistical biases or the presence of bottlenecks. Events can be inspected in terms of cross-relationships, causality, or position in the pathways. Moreover, an analysis of the mined trajectories can help in identifying the most recurrent patterns as well as in first outlining how the data may deviate from the expected behaviors.

    From an inferential perspective, processes can be analyzed to highlight the events or attributes that characterize specific behaviors in the sample population. For instance, cases can be stratified according to their features and compared in terms of pathways or outcomes, thus estimating the impact of different data characteristics and possibly revealing markers of evolution. This kind of analysis allows to reveal statistical dependencies and correlations, with indicators such as p-values or confidence intervals, among data. This is a pivotal step of the pipeline, that allows to either confirm or reject formulated hypotheses, and to support the formulation of further theses as well. Similarly, a process built on a reference EL can be compared with the one resulting on an independent EL – here used as a kind of external testing set – to confirm or highlight differences in terms of trajectories, event frequency, or timing.

    If the descriptive and/or inferential evidences are support, domain experts can help to generate communicative reports, also integrating the graphical representation of the processes often provided as algorithms’ output. This can be used as the basis for the implementation of Decision Support Systems (DSSs), that can improve the decision process for subsequent patients.

We performed the analysis using pMineR (Gatta et al. 2017), a software library in R specifically born to support PM analysis in healthcare and recently improved in the direction of exploring differences among the mined pathways.

## Data and Preprocessing

In this work, we employed data of ALS patients sourced from two distinct datasets, that is, a clinical trial data collection and a real-world clinical register. This choice allows to assess differences and similarities between the processes happening in two distinct settings.

### The PRO-ACT dataset

As a first data source, we considered the Pooled Resource Open-Access ALS Clinical Trials (PRO-ACT) dataset (<span class="nocase">Atassi et al.</span> 2014), that is the largest publicly available repository of merged ALS clinical trials data. This dataset includes demographic and longitudinal clinical information collected over 10 million data points for more than 10,000 fully de-identified patients who participated in industry, foundation, and academia sponsored clinical trials. PRO-ACT includes data from both placebo and pharmacologically treated patients. According to the provided documentation, the medications tested in the trials were found to be no better than placebo with respect to their effects on ALS progression. For each patient, PRO-ACT collects a number of static features tracking the patients’ personal information, family and medical history, and data characterizing the first phase of the patient disease (e.g., the site of onset). Then, for each dynamic feature collected during the trial follow up – like vital signs, results of lab test, or the assessment of functional scores tracking the patient status – the value of the specific examination together with the temporal distance from the onset is reported.

On the one hand, PRO-ACT represents a precious resource for research studies, thanks to its large sample size and the high frequency of its visits that allow a precise characterization of how ALS progresses in the study population. On the other side, it consists of data from a selected pool of patients monitored over a limited period, thus not fully representing the general ALS population and possibly limiting the generalizability of the findings (<span class="nocase">Chiò et al.</span> 2011).

Starting from the comma-separated values (CSV) files downloadable on the PRO-ACT website,[^1] we preprocessed the data as follows. First, we removed the patients with an unrecorded onset date or reporting an onset following the trial start. Then, to better characterize the progression of the disease, we filtered out the subjects without functional assessment in any of their visits or without at least one visit within 6 months of the study begin. Then, we removed the visits without a functional assessment or performed before the trial start. This preprocessing reduced the number of subjects from 10,723 to 5,389, for a total of 68,654 visits performed during the trials. Table <a href="#tab:descriptive" data-reference-type="ref" data-reference="tab:descriptive">[tab:descriptive]</a> reports a characterization of the preprocessed PRO-ACT dataset.

Then, for each visit we converted the functional scoring system available in the data, that is, the ALSFRS score (ALS CNTF treatment study (ACTS) phase I-II study group 1996), into the Milano-Torino staging (MiToS) system (Chiò et al. 2015). While the ALSFRS evaluates the patient functional status through a 10-item questionnaire referred to different daily and vital abilities, each rated on a 0–4 point scale, the MiToS system defines 4 functional domains (namely Walking/Self-care, Swallowing, Communicating, and Breathing), each coded as a binary variable that switches from 0 to 1 when the specific domain is impaired. By effectively characterizing the evolution of the disease over time, the use of the MiToS also allows to overcome the limitations of the ALSFRS, mainly consisting in a reduced ability of catching the worsening in the advanced phase of the disease (Voustianiouk et al. 2008; Wicks et al. 2009) and the absence of agreement on a threshold at which changes in the ALSFRS scores are viewed as an important transition point in functional status (Chiò et al. 2015).

After obtaining the MiToS scores, we aggregated them into a new feature that encodes the overall status of the impairment. Specifically, we coded for each visit a string *M_abcd* consisting of four elements $`\{a, b, c, d\}`$, each corresponding to a functional domain in the following order: (a) Walking/Self-care, (b) Swallowing, (c) Communicating, and (d) Breathing, and assuming a value equal to 1 if the domain was impaired and 0 otherwise. For instance, M_0000 corresponds to no recorded impairments at that visit, while M_0011 to a recorded impairment in both Communicating and Breathing.

Finally, we converted the dataset into an EL, considering as activities: the *disease onset*, the *trial start*, the status of the *MiToS impairments* coded as above, and the *death* or the *censoring* event. We made the choice of coding the survival information in this way in order to be able to represent the censoring event in a dedicated region of the PM graphs (precisely, the “Censored” status itself) and be thus able to discern the contribution of complete vs truncated observations on the trajectories. This resulted in an EL of 26,426 logs referred to the 5,389 included subjects. For each subject trace, we coded as attributes some static information, namely, the age at onset and the site of onset, to perform stratification analyses for assessing their effect on the disease trajectories.

### The ALS-BS dataset

In order to extend the investigation of the ALS patterns of evolution on real-world patients, we included in this work also a second data collection (hereinafter ALS-BS) consisting of patients followed up in a tertiary clinical context. Specifically, we employed the data collected during routine clinical assessment at the NeMO - NEuroMuscolar Omnicenter of Brescia and at the Neurology Department of the Spedali Civili of Brescia (Italy), two interconnected highly specialized clinical centers dedicated to diagnosis, treatment and research in the field of neuromuscular diseases. This dataset collects in an anonymized way the salient clinical data of 43 ALS patients classified on the basis of El Escorial-Awaji criteria (Carvalho and Swash 2009) and diagnosed between between January 15th, 2014 and December 1st, 2020, including age and site of onset, vital signs, distribution of muscle weakness and atrophy, neurophysiological studies, functional scores, and genetic results. Table <a href="#tab:descriptive" data-reference-type="ref" data-reference="tab:descriptive">[tab:descriptive]</a> reports the characterization of the patients included in the ALS-BS, together with a comparison of the distribution of the features in the PRO-ACT versus the ALS-BS dataset performed in terms of Kruskal-Wallis and $`\chi^2`$ tests at .01 significance level for the continuous and categorical variables, respectively.

We preprocessed the ALS-BS data in the same way of PRO-ACT (with the exception, given the different nature of the dataset, of the trial start event), obtaining an EL of 43 traces for a total of 236 events.

## Process Discovery Methods

In this work, we employed two distinct Process Discovery methods, namely the Directly-Follows Graph (DFG) and the CareFlow Miner (CFM), to model the evolution of ALS in terms of progressive impairment of the MiToS functional domains and survival. As per their implementation in pMineR, both the DFG and CFM return the mined processes under a graphical form, directly providing the user with descriptive statistics such as the cardinality of the subjects following the different paths or the probability of transition between events. Moreover, they allow the comparison of processes built on different datasets, highlighting differences and similarities.

First, we performed a set of analyses using the DFT on the PRO-ACT dataset only, considering the entire population or sub-cohorts stratified by their site of onset. Then, CFM is discovered on the PRO-ACT dataset to reveal the most frequent path, time and statistical differences in sub-cohorts split on the base of the age of the patients and the onset site. Finally, we compared the DFG process obtained on PRO-ACT with the one built on the ALS-BS dataset, focusing on the variations in the transition probabilities between consecutive events and further inspecting the functional worsening transition times in the two datasets.

In the remaining part of this section, we detail the two above-mentioned techniques.

### Directly-Follows Graph

The DFG is probably one of the most intuitive graphical languages which simply connects two nodes representing two events with an edge when they are subsequent in at least one trace. Despite its simplicity, it can provide useful insights into the actual processes. To prune the graph, in order to make it easier to analyze, different thresholds can be applied (e.g., based on the absolute/relative number of transitions, timing, etc). In pMineR, the DFG is available by the class *firstOrderMarkovModel* implementing a number of features to allow the exploration of:

- *time to fly*: given a pair of consecutive or non-consecutive events, the time to fly corresponds to a kernel density estimation function of the times needed to move from the starting to the destination node computed over all the population;

- *survival functions*: Kaplan-Meier (KM) curves can be built, including possible constraints to select the cohort(s) of interest (e.g., passing or not through specific nodes, nodes playing the role of *censoring*), and then compared with a log-rank test to check statistically significant differences;

- *deltaGraphs*: two DFG graphs, built for instance on two cohorts with different baseline characteristics or followed up in distinct clinical centers, can be overlaid to measure the differences in terms of transaction probabilities between nodes. Thresholds can be applied to reduce the noise and focus only on the most relevant differences.

### CareFlow Miner

The CFM algorithm implemented in pMineR is an extension of the original version presented in (Dagliati et al. 2018). Starting from a *root* node, each trace in the EL contributes to create a branch of a tree where the top level (i.e., the first after the root) represents the first event of each trace, and the next levels sequentially correspond to further events of each trace. In the resulting CFM graph, each node is labeled with the name of the corresponding event and additional information such as the number of patients passing through that node or statistics about the time needed to reach it.

On the one hand, on complex ELs the tree tends to explode in terms of nodes and edges. To avoid the so-called *Spaghetti Effect*, a CFM tree is normally pruned on the base of a threshold, to exclude highly infrequent paths and reduce its complexity. On the other hand, the meaning of the language is easy to understand and the algorithm is clear. This feature, differently from existing PM algorithms such as Alpha Algorithm or Fuzzy Miner, helps in reducing the psychological barrier the clinician may have with respect to what they can feel as *black box* solutions (Aalst 2011).

By itself, CFM is an algorithm able to show the most frequent paths, thus revealing outliers and suggest further investigations, but it is not able to provide confidence intervals on their occurrence or p-values on the effect of specific data features on the followed trajectories. pMineR overcomes this limitation by offering the opportunity to compare two CFM graphs corresponding, for instance, to two different cohorts of patients, such as male vs female, with vs without a morbidity at baseline, as so on. The two obtained CFMs are measured node by node with a Fisher’s exact test or a $`\chi^2`$ test (depending on the cardinality of patients passing through the node) for dichotomic categorical variables, or with a Wilcoxon-Mann-Whitney test for the continuous one, to compare the time needed to move from the root to the node or to move from the node to a given possible event (e.g., death).

### Patient trajectories comparison between datasets

To measure the difference between the trajectories of progression in PRO-ACT versus ALS-BS, we leveraged on the simplicity and intuitiveness of DFG, and compared the processes mined on the two datasets by building a *deltaGraphs* on the two ELs. Then, we computed the kernel density estimation of the time-to-fly between each couple of consecutive and non-consecutive events for both the datasets. Finally, for each common transition, we compared the different time of transitions with a Mann-Whitney test for that cases where the cardinality of transitioning subjects was high enough; when the number of available samples was lower than 5, we employed a qualitative visual inspection of the densities instead. Where the cardinality was high enough, we also inspected the difference in terms of median transition times.

# Results and discussion

This section presents the results of the performed analysis focusing on the data characteristics and the discovered processes. We focused our analysis on the PRO-ACT dataset, due to the number of involved patients and events, and considered the ALS-BS for comparison purposes.

## Data characterization

Table <a href="#tab:descriptive" data-reference-type="ref" data-reference="tab:descriptive">[tab:descriptive]</a> reports a characterization of the two cohorts of patients included in this work. Although reduced in dimensionality, the ALS-BS dataset (sample size n = 43) shows significant similarities to PRO-ACT in terms of patients’ sex (p=0.123), age at onset (p=0.034), weight at baseline (p=0.019), and disease duration (p=0.201). In contrast, FVC and total ALSFRS as measured at the first visit significantly differ between the two datasets, possibly as a consequence of the recruitment criteria for the trials. For what concerns the site of onset, we can notice that PRO-ACT presents a further level with respect to ALS-BS, namely “Other”. It was however not possible to better investigate its meaning starting from the dataset documentation. We can notice how in PRO-ACT the observed follow-up is shorter (mean $`\pm`$ SD equal to 407.06 $`\pm`$ 175.27 days in PRO-ACT vs 931.49 $`\pm`$ 627.49 days in ALS-BS), and the number of censored patients is higher (73.6% vs 53.5% in PRO-ACT and ALS-BS respectively), coherently with a limited duration of trials. Although the almost halved follow-up, it is worth noticing how the average number of visits in PRO-ACT is approximately doubled with respect to ALS-BS. The improved visit frequency characterizing the trial follow-up has a direct repercussion on the granularity at which the MiToS impairments are collected and, correspondingly, at which a possible worsening is tracked. In line with expectations (<span class="nocase">Chiò et al.</span> 2011), these numbers actually reflect the presence of meaningful differences between trial and real-world populations, especially in terms of recruitment criteria and observational scheduling.

## Process Discovery on PRO-ACT

Here we report and comment the processes built on the PRO-ACT dataset and the investigation of the effect of baseline covariates in discriminating the patients’ trajectories.

### Process Discovery based on DFG

Figure <a href="#fig:generalFOMM" data-reference-type="ref" data-reference="fig:generalFOMM">1</a> shows the process obtained mining the whole PRO-ACT population with DFG. For the sake of readability, we report only the edges with a transition probability \>0.03 with respect to the cardinality of the patients in the node where the edge origins. Notably, the topological organization of the obtained DFG reflects the increasing trend of functional domains affected as ALS progresses: none at the top (corresponding to the first visit right after the trial start for 85% of the patients), one domain thereafter, and so on until a final state among M_1111 (all domains affected), censored, or death is reached.

We then employed DFG to shed some light into the kinetics of different clinical sub-types of ALS patients. After dividing the PRO-ACT population into two distinct groups based on their main sites of onset (spinal vs bulbar), we compared their trajectories by mean of a DFG *deltaGraph*, under the hypothesis that their impairment patterns would differ. Specifically, we expected the spinal patients to manifest an early impairment in the Walking/Self-care ability, and the bulbar to have an early deterioration of the Communication and/or Swallowing functionalities. A zoomed section of the resulting DFG *deltaGraphs* is reported in Figure <a href="#fig:FOMMSpinalBulbarxET" data-reference-type="ref" data-reference="fig:FOMMSpinalBulbarxET">2</a>(a). In order to highlight the main differences of the two cohorts, we thresholded the graph for displaying only transition differences \>0.2. We can confirm our hypothesis by observing, for instance, that the transition probability from M_0000  (first visit without an impairment) to M_1000 (impairment in Walking/Self-care) results enhanced for patients with spinal onset, namely with 52% of them losing mobility as first domain vs 27% of the bulbar ones. The corresponding difference in terms of transition times can be inspected by analyzing the KM curves reported in Figure <a href="#fig:FOMMSpinalBulbarxET" data-reference-type="ref" data-reference="fig:FOMMSpinalBulbarxET">2</a>(b), which proves to be statistically different (log-rank test p \<0.0001). When computing the KM curves, we included the possibility that some patients were censored before reaching the ending state of interest (here M_1000). These cases are represented in the plot with a $`+`$ symbol. It is worth noticing how, in this kind of analysis, it is of course pivotal to take into account the cardinality of the subjects following the considered edges in order to avoid a misinterpretation of the results due to possible overfitting of a very specific class of cases.

### Process Discovery based on CFM

Figure <a href="#fig:CFMTime" data-reference-type="ref" data-reference="fig:CFMTime">3</a> shows the most frequent patterns mined through the CFM, here built starting from the node M_0000. The graph has been thresholded for displaying only the pathways transitioned by at least 10 subjects. For each node, the total number of patients passing through is reported in brackets, while the minimum, median, and maximum time (in days) needed to reach that node from the root is shown on the second line. The edges report the percentage of patients passing through the child node with respect to the previous node (above) and the entire population (below). It is worth noting that these percentages may not sum to 1 in the graph as a result of the out-filtered infrequent patterns.

We can observe how, in the process mined using CFM, we can rediscover the DFG transitions with higher cardinality. It is the case, for instance, of the edge from M_0000 to M_1000, that emerges as predominant in both processes. It is worth reminding that by design the CFM potentially multiplies the number of times that a same node appears in the graph. This happens when the same event happens in distinct paths and is due to the fact that while the DFG only represents the transition between an Event and the next one (with no memory of the past), the CFM keeps the memory of all the steps happened before. For this reason, the former can be a cyclic graph while the latter is necessarily acyclic.

As the DFG, the CFM tree can also be stratified by a variable of interest in order to assess any significant differences in the paths’ occurrence according to the subjects characteristics. Guided by clinical hypotheses, we explored the distribution of the subjects in the nodes with respect to their baseline or static covariates, focusing in detail on:

- age at onset (quantized into two levels according to its mean value = 55 years, see Table <a href="#tab:descriptive" data-reference-type="ref" data-reference="tab:descriptive">[tab:descriptive]</a>) on the death, testing that older age at onset corresponds to a worse outcome, as reported in (<span class="nocase">Chio et al.</span> 2009);

- onset site (spinal vs bulbar) on the occurrence of the impairments, further checking that a spinal onset early affects motor skills while a bulbar one causes early dyspnea, dysphagia, or dysphonia.

Figure <a href="#fig:CFMStratifiedHits" data-reference-type="ref" data-reference="fig:CFMStratifiedHits">4</a> shows the obtained graphs. Each node reports the number of subjects passing through it for each cohort (young/aged onset or spinal/bulbar subjects, respectively), with the ratio in brackets, and the p-value of the Fisher’s exact/$`\chi^2`$ test, depending on the cardinalities involved in each node, on their distribution.

Figure <a href="#fig:CFMStratifiedHits" data-reference-type="ref" data-reference="fig:CFMStratifiedHits">4</a>(a) reports the graph obtained by stratifying the population by the age at onset. We can observe how the aged patients actually experience an early death, even if only on specific trajectories, namely: (i) M_0000 $`\rightarrow`$ M_0100 $`\rightarrow`$ M_1100 $`\rightarrow`$ Dead, with ratio young/aged equal to 0.5, and (ii) M_0000 $`\rightarrow`$ M_1100 $`\rightarrow`$ Dead, with ratio young/aged equal to 0.33. Figure <a href="#fig:CFMStratifiedHits" data-reference-type="ref" data-reference="fig:CFMStratifiedHits">4</a>(b) refers to the stratification based on the onset site. Here, it emerges a significant predominance of a first impairment in the Walking/Self-care domain for the subjects with spinal onset (M_1000, ratio spinal/bulbar equal to 1.3), and a significant predominance of first impairment in the Swallowing domain for the bulbar onset subjects (M_0100 with a ratio spinal/bulbar equal to 0.46).

These results partially match with the expectation, with the effect of the stratifying variables being investigated not emerging over all the trajectories due to a limited subject cardinality along some branches.

## Trajectories comparison of PRO-ACT and ALS-BS based on DFG

A comparison of the two datasets through the DFG is shown in Figure <a href="#fig:proact.vs.nemo" data-reference-type="ref" data-reference="fig:proact.vs.nemo">5</a>, where the differences in terms of transition probability from an event to a consecutive one are shown with different colors (red or green edges) if differing for more than 0.2 between the two datasets. In contrast, gray edges indicate transitions with similar probability. Even if this analysis is limited to adjacent events, and can thus not be exploited to evaluate long-time transitions (which might have additional events in between), it turns out to be particularly effective in revealing errors in the data (e.g., an improbable regression of the disease consisting of the recovery of a previously impaired domain). In our case, the large number of observable differences between the two datasets is probably mainly due to the different recruitment/dropping criteria between PRO-ACT and ALS-BS: in the former, the protocols were more standardized and the recruitment more homogeneous (even if with a higher percentage of early-censored patients), in the latter the patients might on one side have had the first contact with the clinical centers at various stages of the disease and, on the other, have been more frequently assisted until the final phases of the disease. It also has to be mentioned that the reduced cardinality of the ALS-BS dataset might constitute a limitation to the observed behaviours. The bottom part of Figure <a href="#fig:proact.vs.nemo" data-reference-type="ref" data-reference="fig:proact.vs.nemo">5</a> shows an example of comparison between the two datasets of the kernel density estimation for the common transitions: (a) from M_1000 to M_1010, (b) from M_1000 to M_1110, and (c) from M_1001 to M_1111. Notably, (b) and (c) do not correspond to specific edges in the DFG, representing instead the time needed to move from the source state to the target state in an arbitrary number of steps.

By comparing the median times of the distributions, we can observe how, in our examples, the ALS-BS red dotted line is always situated on the right side of the PRO-ACT dotted blue line. In other words, the ALS-BS population has in all these cases a longer median time to event. It is worth noticing how for the consequent events, whose representation is included in the DFG, the analyses of the transition probabilities and of the density distributions can be paired. For the case reported in Figure <a href="#fig:proact.vs.nemo" data-reference-type="ref" data-reference="fig:proact.vs.nemo">5</a>(a), for instance, we can conclude that the transition from the only Walking/Self-care impairment (M_1000) to the condition where also the Communication is damaged (M_1010) is similar in the two datasets both in terms of transition probability (gray edge in the DFG) and of median time of transition (dotted lines in (a)), while the corresponding time distribution slightly differ in terms of kurtosis.

# Conclusions

In this work, we implemented a process-oriented investigation of the disease trajectories of ALS modeled as a succession of impaired functional domains. Starting from two distinct ALS datasets, namely a clinical trial and a real-world one, and after a preprocessing phase aimed at cleaning data and extracting the events of interest in the form of an EL, we mined the processes that generated the observations by considering two Process Discovery algorithms, namely DFG and CFM. Enriched in their original formulation, we employed these algorithms to also reveal how the pathways may differ based on patient static attributes. We studied the processes in terms of trajectories, probabilities, and times of transition between both consecutive and non-consecutive events, and tested clinical hypotheses to better explore the process characteristics linked to nature of the datasets and the impact of the patients’ characteristics at baseline on their progression.

To the best of our knowledge, this work represents the first attempt of modeling ALS trajectories using a PM-based approach, and one of the few applications of these techniques in the domain of neurodegenerative diseases. With respect to existing methodologies that focus on the dynamics of ALS for modeling its prognosis, we are able to provide an overview of the evolution scenarios of the study populations, while at the same time maintaining a detail on the characteristics of each trajectory, also referring to the features of the patients that followed each path.

From a methodological point of view, the analysis we performed integrates statistical inference in the Process Discovery algorithms, allowing a better characterization of the patients’ trajectories and a statistical significance based on standard inferential tests for the observed differences.

A major benefit of the proposed PM-based approach is the graphical representation, that allows to establish a common ground to communicate with experts from different disciplines, and that has been leveraged to analyze the results of this study. As recently stated by Munoz-Gama *et al.* in a sort of *Process Mining for Healthcare Manifesto*, two of the pillars of analytics in healthcare actually consist in the understandability of what is being done, and the involvement of a heterogeneous team of experts to gather and exploit as much knowledge as possible (<span class="nocase">Munoz-Gama et al.</span> 2022). Related to this, the attempt to integrate the inferential analysis in our study helps to bridge the gap between what is needed and what is offered.

The use we did of data coming from two distinct sources deserves some considerations: on the one hand, we used PRO-ACT that consists of 23 aggregated clinical trial datasets, on the other we employed for a comparison of the trajectories the ALS-BS dataset that comprehends data of patients followed up in two tertiary clinical centers. As previously reported in literature (<span class="nocase">Chiò et al.</span> 2011), patients enrolled in clinical trials may differ from epidemiologic cohorts, with the former being mainly characterized by a younger age, a larger diagnostic delay, a longer tracheostomy-free survival, and being more likely men and with a spinal onset. For this reason, differences between the two included cohorts were expected and their possible impact in term of bias on the performed analyses merits an appropriate examination.\
A first consideration concerns the difference between the cardinalities of the two datasets. Being ALS a rare disease, with an incidence in Europe estimated around 2.2 per 100,000 person-years (Logroscino and Piccininni 2019), the reduced number of subjects included in the ALS-BS dataset is justified by the limited recruiting period of the cohort included in this study. This may impact in terms of generalizability on the considerations made on this dataset both in terms of patients’ characterization at baseline and comparison of the trajectories with PRO-ACT. Nevertheless, we believe that an - although limited - comparison of the process models obtained on PRO-ACT with the behaviours observed in a real-world cohort constitutes a first step in the direction of validating the results, as well as a proof that such analysis can allow inspecting the differences that can emerge between cohorts with different origins.\
Moreover, by analyzing the baseline characterization of the PRO-ACT and ALS-BS subjects reported in Table <a href="#tab:descriptive" data-reference-type="ref" data-reference="tab:descriptive">[tab:descriptive]</a> we can observe that some differences actually emerge between the two cohorts, especially in terms of recruitment criteria and observational scheduling, as already briefly mentioned. Specifically, we can observe a significant difference in the baseline FVC value and ALSFRS total score variables, which are both higher in the ALS-BS patients. This is possibly due to the fact that in the tertiary centers the patients are more likely to be taken in charge from the time of diagnosis directly, when they might present a weaker symptomatology.\
We can also detect that a possible different codification of the onset site variable has been used in the two datasets, with a further level (“Other”) being used in PRO-ACT. This could impact in the performed stratification study, with two slightly differently defined populations being considered when subsetting the population in bulbar vs. spinal subjects.\
A discrepancy for what concerns the follow-up duration and number of visits also emerges, in line with the expectations. In fact, clinical trials patients are generally observed over a shorter time window, but more frequently. This might also be reflected in the higher percentage of censored subjects in PRO-ACT. With respect to the disease progression trajectories derived in our study, this may have a dual effect: first, the paths of the PRO-ACT subjects might be shorter in terms of length of the traces (or, in other words, in the number of observed events per patient). This fact finds correspondence in the data, with the PRO-ACT traces reporting a mean number of recorded MiToS impairments per patient equal to 0.91 (median 1, IQR 0-1) versus the 1.48 (median 1, IQR 1-2) of the ALS-BS. This can impact the analysis by limiting the number and the length of common trajectories between the two datasets. In terms of DFG, this can be one of the reasons (together with the limited cardinality of the ALS-BS dataset) why not all the transitions might be observed in both the datasets; in terms of CFM, we would observe a different length of the most common paths. Second, the time of each event could be expected to be more precise in the PRO-ACT cohort due to the higher resolution of the visits. It is interesting observing how the analysis of the kernel density estimations of the (both direct and indirect) transitions examined in Figure <a href="#fig:proact.vs.nemo" data-reference-type="ref" data-reference="fig:proact.vs.nemo">5</a> actually reports median times that are longer for the ALS-BS subjects. This might be due to a small delay in the recording of the change of status for the ALS-BS patients indeed, as well as to a slightly increased quality of survival for the real-world subjects due to an improvement in the treatments in the last years or in case some of the trials included in PRO-ACT had required the recruitment of more aggressive ALS forms.

Besides these considerations on the data characteristics, another possible limitation of our approach might consist in the focus of the analyses limited to one main aspect of ALS evolution only, that is, the progressive impairment of the patients’ functional abilities, and the use of just a couple of baseline patient characteristics.

As potential developments of our study, we envisage two main directions: the former pursues the intention of enhancing the clinical knowledge on ALS and targets the creation of a multicentric study involving a higher number of ALS-specialized centers. This would allow the inclusion of more real-world patients and of additional variables, such as vital signs or lab tests, and new events, such as the administration of nutritional or respiratory support, to define new or enriched patient trajectories and to gain a better understanding of the disease progression mechanisms in real-world cohorts. In the practice, this implies reaching a consensus about the data ontology, the pathways we want to focus on and, last but not least, to develop an infrastructure to support a Rapid Learning paradigm to face the challenges of the *data ownership* and the *patient’s privacy* in PM (Gatta et al. 2019). The second direction concerns a further improvement of the Process Discovery tools, for example by exploring the predictive potential of other clinical variables investigating how they contribute to the evolution of the clinical pathways. Such application through PM is currently mainly unexplored.

We believe this work can provide an original perspective for analyzing how ALS evolves. The mined processes can be exploited as DDSs, indicating the probability of a patient to follow a given path based on his/her characteristics; further, they can allow to simulate the likely evolution of the disease and, in the future, to assess the impact of treatments.

# List of abbreviations

**ALS** – Amyotrophic Lateral Sclerosis\
**ALSFRS** – ALS Functional Rating Scale\
**ALSFRS-R** – Revised ALS Functional Rating Scale\
**CFM** – CareFlow Miner\
**CSV** – Comma-Separated Values\
**DDS** – Decision Support System\
**Deep-SHAP** – Deep Shapley Additive Explanations\
**DFG** – Directly-Follows Graph\
**DREAM** – Dialogue for Reverse Engineering Assessments and Methods\
**EL** – Event Log\
**FVC** – Forced Vital Capacity\
**KM** – Kaplan-Meier\
**k-NN** – k-Nearest Neighbours\
**MiToS** – Milano-Torino staging\
**NeMO** – NEuroMuscolar Omnicenter\
**NIV** – Non-Invasive Ventilation\
**PM** – Process Mining\
**PRO-ACT** – Pooled Resource Open-Access ALS Clinical Trials\
**RF** – Random Forests\
**SPM** – Sequential Pattern Mining\

<div class="backmatter">

# Ethics approval and consent to participate

Patient consents and approvals were obtained by the participating medical centers. Data were anonymized according to the laws for the protection of privacy. For further information on PRO-ACT, please refer to: <https://ncri1.partners.org/ProACT/Home/Index>.

# Consent for publication

Not applicable.

# Availability of data and materials

The PRO-ACT dataset is available at the following link: <https://ncri1.partners.org/ProACT/Home/Index> (registration required).

Restrictions apply to the availability of the ALS-BS dataset in order to ensure the patients’ rights to privacy and anonymity and to prevent inappropriate secondary analyses. Real data or subject identity cannot be inferred in any way from the analyses. The data used for this study are available upon reasonable request to the different centers involved in the study.

# Competing interests

The authors declare that they have no competing interests.

# Funding

This research has been partially supported by the Italian Ministry of Health grant (Ricerca Finalizzata) RF-2016-02362405 “Identification of genetic and environmental determinants of onset and progression of ALS (INITIALS)”, and by the Italian Ministry of Education, University and Research grant for Research Projects of National Relevance (PRIN) 2017SNW5MB “Deconstruct and rebuild phenotypes: a multimodal approach toward personalised medicine in ALS (DECIPHER-ALS)”. ET was founded by Department of Information Engineering, University of Padova, under the ‘Research Grant (type B) – junior’ initiative. MV was supported by a UKRI Future Leaders Fellowship \[grant number MR/T041196/1\].

# Author’s contributions

ET, RG and BDC designed the study. SCP, MF, and AP provided the patient data. ET and RG pre-processed the data, performed the analyses, and produced the results. ET, RG, and MV wrote the manuscript. BDC and MC provided the computational resources. BDC acquired the funding. All authors read and approved the final manuscript.

# Acknowledgements

MF, SCP, AP are members of HCPs part of the European Reference Network for Neuromuscular Diseases (ERN EURO-NMD).

# Figures

<figure id="fig:generalFOMM" data-latex-placement="!h">
![](figures/FOMM.proact.ef.general.png)
<figcaption><span id="fig:generalFOMM" data-label="fig:generalFOMM"></span> DFG graph representing the paths followed by the study population, delineating the increase in disability experienced by the subjects. Only the arcs with a transition probability <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo>&gt;</mo><mn>0.03</mn></mrow><annotation encoding="application/x-tex">&gt;0.03</annotation></semantics></math> are shown.</figcaption>
</figure>

<figure id="fig:FOMMSpinalBulbarxET" data-latex-placement="!h">
<embed src="figures/FOMM.proact.ef.onsetsite.zoom.new.png" style="width:90.0%" />
<figcaption><span id="fig:FOMMSpinalBulbarxET" data-label="fig:FOMMSpinalBulbarxET"></span> (a) Zoom on the DFG <em>deltaGraph</em> obtained stratifying the population by onset site (spinal vs bulbar). The highlighted edges represent an increased transition probability for the spinal (red) or bulbar (green) cohort, thresholded for displaying only differences between the probabilities greater than <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mn>0.2</mn><annotation encoding="application/x-tex">0.2</annotation></semantics></math>. (b) KM curves of the time passing from M_0000 (no impaired domains) to M_1000 (Walking/Self-care domain impaired) for the two cohorts. The log-rank test shows statistically significant differences between the cohorts. <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>+</mi><annotation encoding="application/x-tex">+</annotation></semantics></math> indicates censored subjects.</figcaption>
</figure>

<figure id="fig:CFMTime" data-latex-placement="!h">
<img src="figures/Figure.3.png" style="width:90.0%" />
<figcaption><span id="fig:CFMTime" data-label="fig:CFMTime"></span> CFM graph built starting from M_0000. Each node reports the total number of patients passing through it (round brackets) and the min-median-max time, in days, needed to reach it from the root. Colors are graded on the median times, with intervals: <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mo>&lt;</mo><annotation encoding="application/x-tex">&lt;</annotation></semantics></math>100, 101-200, 201-400, and <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mo>&gt;</mo><annotation encoding="application/x-tex">&gt;</annotation></semantics></math>401 days. The edges report the percentage of patients passing through the child node with respect to the previous node (above) and the entire population (below). The graph has been thresholded for displaying only the pathways transitioned by at least 10 subjects. </figcaption>
</figure>

<figure id="fig:CFMStratifiedHits" data-latex-placement="!h">
<img src="figures/Figure.4.ET.png" style="width:95.0%" />
<figcaption><span id="fig:CFMStratifiedHits" data-label="fig:CFMStratifiedHits"></span> CFM graphs built starting from M_0000 and stratified for (a) quantized age at onset or (b) onset site. Each node reports the number of patients passing trough it for each cohort (young/aged onset and spinal/bulbar onset, respectively). Moreover, the ratio of the two cardinalities with respect to the initial populations is reported in the round brackets, followed by the p-value for the Fisher’s exact/<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msup><mi>χ</mi><mn>2</mn></msup><annotation encoding="application/x-tex">\chi^2</annotation></semantics></math> test. The node box is colored in yellow if the p-value is lower than a given threshold (here 0.05). Both the graphs have been thresholded for displaying only the pathways transitioned by at least 10 subjects.</figcaption>
</figure>

<figure id="fig:proact.vs.nemo" data-latex-placement="!h">
<img src="figures/FOMM.con.nemo.e.tempi.v3.png" style="width:95.0%" />
<figcaption><span id="fig:proact.vs.nemo" data-label="fig:proact.vs.nemo"></span> On the top, a portion of the DFG showing the differences between PRO-ACT and ALS-BS in terms of probability to move from a state to the next one is shown. The gray edges represents the transitions whose probabilities differ for less than 0.2 in the two datasets. When this gap is larger, the edge is green if ALS-BS has a probability higher than PRO-ACT, red otherwise. On the bottom, the kernel density estimation of the probability to move (a) from M_1000 to M_0101; (b) from M_1000 to M_1110, and (c) from M_1001 to M_1111 are reported, with PRO-ACT in blue and ALS-BS in red, and with the vertical dotted line indicating the median of the distributions. </figcaption>
</figure>

# Tables

</div>

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-van2011process" class="csl-entry">

Aalst, Wil. 2011. *Process Mining: Discovery, Conformance and Enhancement of Business Processes*. In *Media*, vol. 136. <https://doi.org/10.1007/978-3-642-19345-3>.

</div>

<div id="ref-van2011manifesto" class="csl-entry">

<span class="nocase">Aalst, Wil van der, Arya Adriansyah, et al.</span> 2011. “Process Mining Manifesto.” *Int. Conf. On Business Process Management*, 169–94.

</div>

<div id="ref-van2012replaying" class="csl-entry">

Aalst, Wil van der, Arya Adriansyah, and Boudewijn van Dongen. 2012. “Replaying History on Process Models for Conformance Checking and Performance Analysis.” *Wiley Interdisciplinary Reviews: Data Mining and Knowledge Discovery* 2 (2): 182–92.

</div>

<div id="ref-van2004workflow" class="csl-entry">

Aalst, Wil van der, Ton Weijters, and Laura Maruster. 2004. “Workflow Mining: Discovering Process Models from Event Logs.” *IEEE Transactions on Knowledge and Data Engineering* 16 (9): 1128–42.

</div>

<div id="ref-ackrivo2019development" class="csl-entry">

Ackrivo, Jason, John Hansen-Flaschen, E Paul Wileyto, Richard J Schwab, Lauren Elman, and Steven M Kawut. 2019. “Development of a Prognostic Model of Respiratory Insufficiency or Death in Amyotrophic Lateral Sclerosis.” *European Respiratory Journal* 53 (4).

</div>

<div id="ref-als1996amyotrophic" class="csl-entry">

ALS CNTF treatment study (ACTS) phase I-II study group. 1996. “<span class="nocase">The Amyotrophic Lateral Sclerosis Functional Rating Scale: Assessment of Activities of Daily Living in Patients With Amyotrophic Lateral Sclerosis</span>.” *Archives of Neurology* 53 (2): 141–47. <https://doi.org/10.1001/archneur.1996.00550020045014>.

</div>

<div id="ref-atassi2014pro" class="csl-entry">

<span class="nocase">Atassi, Nazem, James Berry, Amy Shui, et al.</span> 2014. “The PRO-ACT Database Design, Initial Analyses, and Predictive Features.” *Neurology* 83 (19): 1719–25.

</div>

<div id="ref-balakhontceva2018holistic" class="csl-entry">

Balakhontceva, Marina A, Anastasia A Funkner, Anna A Semakova, et al. 2018. “Holistic Modeling of Chronic Diseases for Recommendation Elaboration and Decision Making.” *Procedia Computer Science* 138: 228–37.

</div>

<div id="ref-beghi2011epidemiology" class="csl-entry">

<span class="nocase">Beghi, Ettore, Adriano Chiò, Philippe Couratier, et al.</span> 2011. “The Epidemiology and Treatment of ALS: Focus on the Heterogeneity of the Disease and Critical Appraisal of Therapeutic Trials.” *Amyotrophic Lateral Sclerosis* 12 (1): 1–10.

</div>

<div id="ref-carreiro2015prognostic" class="csl-entry">

Carreiro, André V, Pedro MT Amaral, Susana Pinto, Pedro Tomás, Mamede de Carvalho, and Sara C Madeira. 2015. “Prognostic Models Based on Patient Snapshots and Time Windows: Predicting Disease Progression to Assisted Ventilation in Amyotrophic Lateral Sclerosis.” *Journal of Biomedical Informatics* 58: 133–44.

</div>

<div id="ref-carreiro2013classification" class="csl-entry">

Carreiro, André V, Susana Pinto, Mamede de Carvalho, Sara C Madeira, and Cláudia Antunes. n.d. “Classification of Clinical Data Using Sequential Patterns: A Case Study in Amyotrophic Lateral Sclerosis.” *2nd Workshop on Data Mining in Healthcare and Medicine, at SIAM International Conf on Data Mining (May 2013)*.

</div>

<div id="ref-carvalho2009awaji" class="csl-entry">

Carvalho, Mamede De, and Michael Swash. 2009. “Awaji Diagnostic Algorithm Increases Sensitivity of El Escorial Criteria for ALS Diagnosis.” *Amyotrophic Lateral Sclerosis* 10 (1): 53–57.

</div>

<div id="ref-cedarbaum1999alsfrs" class="csl-entry">

<span class="nocase">Cedarbaum, Jesse M, Nancy Stambler, Errol Malta, et al.</span> 1999. “The ALSFRS-R: A Revised ALS Functional Rating Scale That Incorporates Assessments of Respiratory Function.” *Journal of the Neurological Sciences* 169 (1-2): 13–21.

</div>

<div id="ref-chio2009prognostic" class="csl-entry">

<span class="nocase">Chio, Adriano, Giancarlo Logroscino, Orla Hardiman, et al.</span> 2009. “Prognostic Factors in ALS: A Critical Review.” *Amyotrophic Lateral Sclerosis* 10 (5-6): 310–23.

</div>

<div id="ref-chio2011clinical" class="csl-entry">

<span class="nocase">Chiò, Adriano, A Canosa, S Gallo, et al.</span> 2011. “ALS Clinical Trials: Do Enrolled Patients Accurately Represent the ALS Population?” *Neurology* 77 (15): 1432–37.

</div>

<div id="ref-Chio2015mitos" class="csl-entry">

Chiò, Adriano, Edward R Hammond, Gabriele Mora, Virginio Bonito, and Graziella Filippini. 2015. “Development and Evaluation of a Clinical Staging System for Amyotrophic Lateral Sclerosis.” *Journal of Neurology, Neurosurgery & Psychiatry* 86 (1): 38–44. <https://doi.org/10.1136/jnnp-2013-306589>.

</div>

<div id="ref-careflowMiner" class="csl-entry">

Dagliati, A., V. Tibollo, G. Cogni, L. Chiovato, R. Bellazzi, and L. Sacchi. 2018. “<span class="nocase">Careflow Mining Techniques to Explore Type 2 Diabetes Evolution</span>.” *J Diabetes Sci Technol* 12 (2): 251–59.

</div>

<div id="ref-de2022process" class="csl-entry">

De Roock, Emmelien, and Niels Martin. 2022. “Process Mining in Healthcare–an Updated Perspective on the State of the Art.” *Journal of Biomedical Informatics*, 103995.

</div>

<div id="ref-gatta2019feasibility" class="csl-entry">

Gatta, Roberto, Mauro Vallati, Jacopo Lenkowicz, et al. 2019. “On the Feasibility of Distributed Process Mining in Healthcare.” *International Conference on Computational Science*, 445–52.

</div>

<div id="ref-pMineRPDGraphs" class="csl-entry">

Gatta, R., M. Vallati, J. Lenkowicz, et al. 2017. “Generating and Comparing Knowledge Graphs of Medical Processes Using pMineR.” *Proceedings of the Knowledge Capture Conference, K-CAP 2017*. <https://doi.org/10.1145/3148011.3154464>.

</div>

<div id="ref-gerhardt2018investigation" class="csl-entry">

Gerhardt, Ricardo, João F Valiati, and José Vicente Canto dos Santos. 2018. “An Investigation to Identify Factors That Lead to Delay in Healthcare Reimbursement Process: A Brazilian Case.” *Big Data Research* 13: 11–20.

</div>

<div id="ref-gomeni2014amyotrophic" class="csl-entry">

Gomeni, Roberto, Maurizio Fava, and Pooled Resource Open-Access ALS Clinical Trials Consortium. 2014. “Amyotrophic Lateral Sclerosis Disease Progression Model.” *Amyotrophic Lateral Sclerosis and Frontotemporal Degeneration* 15 (1-2): 119–29.

</div>

<div id="ref-pmid31899540" class="csl-entry">

Goyal, N. A., J. D. Berry, A. Windebank, et al. 2020. “<span class="nocase">Addressing heterogeneity in amyotrophic lateral sclerosis CLINICAL TRIALS</span>.” *Muscle Nerve* 62 (2): 156–66.

</div>

<div id="ref-grollemund2021manifold" class="csl-entry">

Grollemund, Vincent, Gaétan Le Chat, Marie-Sonia Secchi-Buhour, et al. 2021. “Manifold Learning for Amyotrophic Lateral Sclerosis Functional Loss Assessment.” *Journal of Neurology* 268 (3): 825–50.

</div>

<div id="ref-gunther2007fuzzy" class="csl-entry">

Günther, Christian W, and Wil MP van der Aalst. 2007. “Fuzzy Mining–Adaptive Process Simplification Based on Multi-Perspective Metrics.” *International Conference on Business Process Management*, 328–43.

</div>

<div id="ref-huang2016extracting" class="csl-entry">

Huang, Haowei, Tao Jin, and Jianmin Wang. 2016. “Extracting Clinical-Event-Packages from Billing Data for Clinical Pathway Mining.” *International Conference on Smart Health*, 19–31.

</div>

<div id="ref-kueffner2019stratification" class="csl-entry">

<span class="nocase">Kueffner, Robert, Neta Zach, Maya Bronfeld, et al.</span> 2019. “Stratification of Amyotrophic Lateral Sclerosis Patients: A Crowdsourcing Approach.” *Scientific Reports* 9 (1): 690.

</div>

<div id="ref-kuffner2015crowdsourced" class="csl-entry">

<span class="nocase">Küffner, Robert, Neta Zach, Raquel Norel, et al.</span> 2015. “Crowdsourced Analysis of Clinical Trial Data to Predict Amyotrophic Lateral Sclerosis Progression.” *Nature Biotechnology* 33 (1): 51.

</div>

<div id="ref-kurniati2016process" class="csl-entry">

Kurniati, Angelina Prima, Owen Johnson, David Hogg, and Geoff Hall. 2016. “Process Mining in Oncology: A Literature Review.” *2016 6th International Conference on Information Communication and Management (ICICM)*, 291–97.

</div>

<div id="ref-Kusuma2018Cardiology" class="csl-entry">

Kusuma, Guntur, Marlous Hall, and Owen Johnson. 2018. “Process Mining in Cardiology: A Literature Review.” *Int. J. Biosci. Biochem. Bioinform.* 8 (October): 226–36.

</div>

<div id="ref-leemans2013discovering" class="csl-entry">

Leemans, Sander JJ, Dirk Fahland, and Wil MP van der Aalst. 2013. “Discovering Block-Structured Process Models from Event Logs-a Constructive Approach.” *International Conference on Applications and Theory of Petri Nets and Concurrency*, 311–29.

</div>

<div id="ref-lenz2007support" class="csl-entry">

Lenz, Richard, and Manfred Reichert. 2007. “<span class="nocase">IT support for healthcare processes–premises, challenges, perspectives</span>.” *Data & Knowledge Engineering* 61 (1): 39–58.

</div>

<div id="ref-litchfield2018can" class="csl-entry">

Litchfield, Ian, Ciaron Hoye, David Shukla, et al. 2018. “Can Process Mining Automatically Describe Care Pathways of Patients with Long-Term Conditions in UK Primary Care? A Study Protocol.” *BMJ Open* 8 (12): e019947.

</div>

<div id="ref-logroscino2019amyotrophic" class="csl-entry">

Logroscino, Giancarlo, and Marco Piccininni. 2019. “Amyotrophic Lateral Sclerosis Descriptive Epidemiology: The Origin of Geographic Difference.” *Neuroepidemiology* 52 (1-2): 93–103.

</div>

<div id="ref-lundberg2017unified" class="csl-entry">

Lundberg, Scott M, and Su-In Lee. 2017. “A Unified Approach to Interpreting Model Predictions.” *Advances in Neural Information Processing Systems* 30.

</div>

<div id="ref-marin2016stratification" class="csl-entry">

Marin, Benoı̂t, Philippe Couratier, Simona Arcuti, et al. 2016. “Stratification of ALS Patients’ Survival: A Population-Based Study.” *Journal of Neurology* 263 (1): 100–111.

</div>

<div id="ref-Martinez2019operatingroom" class="csl-entry">

<span class="nocase">Martinez-Millana, Antonio, Aroa Lizondo, Roberto Gatta, et al.</span> 2019. “Process Mining Dashboard in Operating Rooms: Analysis of Staff Expectations with Analytic Hierarchy Process.” *Int J Environ Res Public Health* 16 (2): 199.

</div>

<div id="ref-martins2021learning" class="csl-entry">

Martins, Andreia S, Marta Gromicho, Susana Pinto, Mamede de Carvalho, and Sara C Madeira. 2021. “Learning Prognostic Models Using DiseaseProgression Patterns: Predicting the Need forNon-Invasive Ventilation in Amyotrophic LateralSclerosis.” *IEEE/ACM Transactions on Computational Biology and Bioinformatics*.

</div>

<div id="ref-mertens2020integrated" class="csl-entry">

Mertens, Steven, Frederik Gailly, Diederik Van Sassenbroeck, and Geert Poels. 2020. “Integrated Declarative Process and Decision Discovery of the Emergency Care Process.” *Information Systems Frontiers*, 1–23.

</div>

<div id="ref-muller2021explainable" class="csl-entry">

Müller, Marcel, Marta Gromicho, Mamede de Carvalho, and Sara C Madeira. 2021. “Explainable Models of Disease Progression in ALS: Learning from Longitudinal Clinical Data with Recurrent Neural Networks and Deep Model Explanation.” *Computer Methods and Programs in Biomedicine Update* 1: 100018.

</div>

<div id="ref-munoz2022process" class="csl-entry">

<span class="nocase">Munoz-Gama, Jorge, Niels Martin, Carlos Fernandez-Llatas, et al.</span> 2022. “Process Mining for Healthcare: Characteristics and Challenges.” *Journal of Biomedical Informatics*, 103994.

</div>

<div id="ref-rojas2016process" class="csl-entry">

Rojas, Eric, Jorge Munoz-Gama, Marcos Sepúlveda, and Daniel Capurro. 2016. “Process Mining in Healthcare: A Literature Review.” *Journal of Biomedical Informatics* 61: 224–36.

</div>

<div id="ref-tavazzi2020exploiting" class="csl-entry">

Tavazzi, Erica, Sebastian Daberdaku, Rosario Vasta, Andrea Calvo, Adriano Chiò, and Barbara Di Camillo. 2020. “Exploiting Mutual Information for the Imputation of Static and Dynamic Mixed-Type Clinical Data with an Adaptive k-Nearest Neighbours Approach.” *BMC Medical Informatics and Decision Making* 20 (5): 1–23.

</div>

<div id="ref-tavazzi2022JOON" class="csl-entry">

<span class="nocase">Tavazzi, Erica, Sebastian Daberdaku, Alessandro Zandonà, et al.</span> 2022. “Predicting Functional Impairment Trajectories in Amyotrophic Lateral Sclerosis: A Probabilistic, Multifactorial Model of Disease Progression.” *Journal of Neurology*, 1–21.

</div>

<div id="ref-tavazzi2020process" class="csl-entry">

Tavazzi, Erica, Camille L Gerard, Olivier Michielin, Alexandre Wicky, Roberto Gatta, and Michel A Cuendet. 2020. “A Process Mining Approach to Statistical Analysis: Application to a Real-World Advanced Melanoma Dataset.” *International Conference on Process Mining*, 291–304.

</div>

<div id="ref-taylor2016predicting" class="csl-entry">

Taylor, Albert A, Christina Fournier, Meraida Polak, et al. 2016. “Predicting Disease Progression in Amyotrophic Lateral Sclerosis.” *Annals of Clinical and Translational Neurology* 3 (11): 866–75.

</div>

<div id="ref-thakore2018deconstructing" class="csl-entry">

Thakore, Nimish J, Brittany R Lapin, Tyler G Kinzy, and Erik P Pioro. 2018. “Deconstructing Progression of Amyotrophic Lateral Sclerosis in Stages: A Markov Modeling Approach.” *Amyotrophic Lateral Sclerosis and Frontotemporal Degeneration* 19 (7-8): 483–94.

</div>

<div id="ref-voustianiouk2008alsfrs" class="csl-entry">

Voustianiouk, Andrei, Gregory Seidel, Janki Panchal, et al. 2008. “ALSFRS and Appel ALS Scores: Discordance with Disease Progression.” *Muscle & Nerve: Official Journal of the American Association of Electrodiagnostic Medicine* 37 (5): 668–72.

</div>

<div id="ref-weijters2006process" class="csl-entry">

Weijters, AJMM, Wil MP van der Aalst, and AK Alves De Medeiros. 2006. “Process Mining with the Heuristics Miner-Algorithm.” *Technische Universiteit Eindhoven, Tech. Rep. WP* 166: 1–34.

</div>

<div id="ref-westeneng2018prognosis" class="csl-entry">

<span class="nocase">Westeneng, Henk-Jan, Thomas PA Debray, Anne E Visser, et al.</span> 2018. “Prognosis for Patients with Amyotrophic Lateral Sclerosis: Development and Validation of a Personalised Prediction Model.” *The Lancet Neurology* 17 (5): 423–33.

</div>

<div id="ref-wicks2009measuring" class="csl-entry">

Wicks, P, MP Massagli, C Wolf, and J Heywood. 2009. “Measuring Function in Advanced ALS: Validation of ALSFRS-EX Extension Items.” *European Journal of Neurology* 16 (3): 353–59.

</div>

<div id="ref-williams2018process" class="csl-entry">

Williams, Richard, Eric Rojas, Niels Peek, and Owen A Johnson. 2018. “Process Mining in Primary Care: A Literature Review.” *Studies in Health Technology and Informatics* 247: 376–80.

</div>

<div id="ref-yang2006process" class="csl-entry">

Yang, Wan-Shiou, and San-Yih Hwang. 2006. “A Process-Mining Framework for the Detection of Healthcare Fraud and Abuse.” *Expert Systems with Applications* 31 (1): 56–68.

</div>

<div id="ref-zaki2014data" class="csl-entry">

Zaki, Mohammed J, Wagner Meira Jr, and Wagner Meira. 2014. *Data Mining and Analysis: Fundamental Concepts and Algorithms*. Cambridge University Press.

</div>

</div>

[^1]: <https://nctu.partners.org/proact> (download time: March, 2021)
