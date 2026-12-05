---
title: "Cyberattack impacts and mitigation tradeoff in CAV-based fixed-route and demand-responsive transit systems"
authors: ["Rongge Guo", "Mauro Vallati", "Simon Parkinson", "Jihui Ma"]
venue: "Reliab. Eng. Syst. Saf."
year: 2026
type: "journal"
doi: "10.1016/J.RESS.2026.112352"
url: "https://doi.org/10.1016/J.RESS.2026.112352"
volume: "274"
pages: "112352"
keywords: ["connected and autonomous vehicles", "cyberattacks", "fixed-route transit system", "demand-responsive transit system"]
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:journals/ress/GuoVPM26"
abstract: "Connected and autonomous vehicles (CAVs) can improve public transit (PT) systems, yet their vulnerability to cyberattacks threatens efficiency and public trust, making it crucial to identify risks, measure disruptions, and design mitigation strategies. This study introduces a scenario-based framework to quantify cyberattack impacts and mitigation trade-offs in CAV-based fixed-route transit (FRT) and demand-responsive transit (DRT) systems. Within the framework, FRT is formulated through an on-demand bus scheduling model, while DRT is captured via a two-phase optimization approach; model-informed mitigation strategies are developed for both systems, and a multidimensional set of quantitative metrics is established to evaluate disruptions across operational, financial, energy, service quality, and trust dimensions. Using real-world data, single- and multi-vehicle attack scenarios are evaluated to quantify disruptions and assess the effectiveness of mitigation strategies. The findings indicates that CAV-based PT operations may suffer severe disruptions from cyberattacks, even if only a single vehicle is compromised. This framework enables scenario-based quantification of cyberattack consequences and mitigation benefits, showing that mitigation reduces service disruption but increases operating cost, which motivates integrating cybersecurity monitoring with resilience mechanisms for future autonomous PT systems."
---

> **Author accepted manuscript.** Rongge Guo, Mauro Vallati, Simon Parkinson, Jihui Ma. Cyberattack impacts and mitigation tradeoff in CAV-based fixed-route and demand-responsive transit systems. Reliab. Eng. Syst. Saf., 2026.
> Published version: https://doi.org/10.1016/J.RESS.2026.112352

# Cyberattack impacts and mitigation tradeoff in CAV-based fixed-route and demand-responsive transit systems

Rongge Guo, Mauro Vallati, Simon Parkinson, Jihui Ma

## Abstract

Connected and autonomous vehicles (CAVs) can improve public transit (PT) systems, yet their vulnerability to cyberattacks threatens efficiency and public trust, making it crucial to identify risks, measure disruptions, and design mitigation strategies. This study introduces a scenario-based framework to quantify cyberattack impacts and mitigation trade-offs in CAV-based fixed-route transit (FRT) and demand-responsive transit (DRT) systems. Within the framework, FRT is formulated through an on-demand bus scheduling model, while DRT is captured via a two-phase optimization approach; model-informed mitigation strategies are developed for both systems, and a multidimensional set of quantitative metrics is established to evaluate disruptions across operational, financial, energy, service quality, and trust dimensions. Using real-world data, single- and multi-vehicle attack scenarios are evaluated to quantify disruptions and assess the effectiveness of mitigation strategies. The findings indicates that CAV-based PT operations may suffer severe disruptions from cyberattacks, even if only a single vehicle is compromised. This framework enables scenario-based quantification of cyberattack consequences and mitigation benefits, showing that mitigation reduces service disruption but increases operating cost, which motivates integrating cybersecurity monitoring with resilience mechanisms for future autonomous PT systems.

<div class="frontmatter">

,

<div class="highlights">

A novel framework is proposed for CAV-based public transport system, jointly covering fixed-route (FRT) and demand-responsive (DRT) transit services.

CAV-based fixed-route and demand-responsive transit systems are defined and formulated.

Targeted mitigation strategies and comprehensive quantitative metrics are introduced to assess the severity and impact of cyberattacks.

Empirical evaluations are conducted on single- and multi-vehicle attack scenarios using real-world data to quantify attack impacts and mitigation effectiveness.

</div>

**Keywords:** connected and autonomous vehicles, cyberattacks, fixed-route transit system, demand-responsive transit system

</div>

# Introduction

Connected and autonomous vehicles (CAVs) are expected to bring significant benefits to public transport (PT) systems by enhancing accessibility, reliability, punctuality, and responsiveness with more flexible routing and scheduling . CAVs offer the potential to transform PT services by supporting the design and implementation of advanced Fixed-Route Transit (FRT) and Demand-Responsive Transit (DRT) Systems.

The integration of CAVs in PT systems, however, introduces a critical vulnerability: the threat of cyberattacks that can compromise vehicle safety and functionality . Given that PT systems serve countless passengers, a single compromised CAV is not just a technical glitch; it is a potential catalyst for severe financial losses, operational disruption, and even life-threatening incidents . Beyond isolated incidents, coordinated attacks could cause cascading disruptions, increasing operational and safety risks and leading to system-wide instability . Such attacks could erode public trust, revert commuters to private vehicle use, and undermine the achievement of collective goals of sustainable, efficient urban mobility.

Although prior research has acknowledged the cybersecurity risks to CAVs , little attention has been paid to systematically quantifying their impacts on PT operations. Existing studies have primarily focused on vulnerabilities or theoretical models, leaving a significant gap in understanding how successful attacks translate into service disruptions, safety risks, and financial losses. In particular, most studies focus on a single system, and existing evaluations typically rely on a narrow set of metrics. Addressing this gap requires an integrated framework capable of capturing impacts across both rigid (FRT) and flexible (DRT) transit models. Without such quantification, decision-makers and operators lack the evidence base needed to design effective mitigation strategies, potentially leaving PT systems vulnerable to cascading failures and loss of public confidence.

To address the identified gaps, this work leverages the concept of a deceitful CAV, i.e., the compromised vehicle, that deliberately manipulates sensory data to deceive control systems , building on the previous work . The focus is not on the technical process of executing attacks, but on understanding the consequences once CAVs in PT systems are compromised. While earlier research mainly examined small-scale single-vehicle incidents, the analysis here is further extended to both FRT and DRT systems with multi-vehicle attack scenarios, capturing more complex and realistic threats to PT operations.

To this end, this study introduces a novel analytical framework that integrates system modeling, cyberattack scenarios, mitigation strategies, and evaluation metrics into a comparative structure that enables evaluation across both CAV-based FRT and DRT systems. By jointly formulating FRT and DRT systems, the framework supports the design and comparison of mitigation strategies, while providing a rich quantitative assessment of impacts on service reliability, passenger safety, and overall system performance. In this context, the central research question addressed is: *how do cyberattacks impact the operational efficiency, service quality, and resilience of FRT and DRT systems, and how effective are the proposed mitigation strategies in reducing disruptions and what trade-offs do they introduce?* The main contributions are:

- A CAV-based PT system is formulated to enable the evaluation of cyberattack impacts under both service paradigms. For FRT, an on-demand scheduling approach that leverages dynamic trajectory control is developed to optimize CAV headways; for DRT, a two-phase optimization framework is applied to efficiently manage both static and dynamic requests.

- Three mitigation strategies are developed, enabling a direct evaluation of mitigation effectiveness and service-level trade-offs across CAV-based FRT and DRT systems.

- A multidimensional set of quantitative metrics is introduced to evaluate the full impacts of cyberattacks, covering safety, privacy, financial performance, operational efficiency, environmental factors, service quality, and public trust.

- Cyberattack impacts and mitigation effectiveness are evaluated for CAV-FRT and CAV-DRT under single- and multi-vehicle scenarios using real-world demand data compared to the non-attack baseline. The results indicate that cyberattacks lead to an increase of 27.3% in travel time and a 0.54-minute increase in average passenger waiting time across both systems, whereas the proposed mitigation reduces disruptions and improves overall service performance.

The remainder of this paper is organized as follows: Section <a href="#sec:related" data-reference-type="ref" data-reference="sec:related">2</a> presents related work. Section <a href="#overview" data-reference-type="ref" data-reference="overview">3</a> describes the framework implemented to assess the impact of cyberattacks on CAV-based PT systems. Section <a href="#method" data-reference-type="ref" data-reference="method">4</a> defines and formulates the CAV-based FRT and DRT systems. Section <a href="#sec:mitigation" data-reference-type="ref" data-reference="sec:mitigation">5</a> presents the mitigation strategies developed for both systems. Section <a href="#sec:metrics" data-reference-type="ref" data-reference="sec:metrics">6</a> outlines the metrics used to evaluate the impacts. Section <a href="#sec:exp" data-reference-type="ref" data-reference="sec:exp">7</a> analyzes the impact of cyberattacks and the importance of mitigation using real-world data. Finally, Section <a href="#limitation" data-reference-type="ref" data-reference="limitation">8</a> provides a discussion and Section <a href="#sec:conclusion" data-reference-type="ref" data-reference="sec:conclusion">9</a> gives the conclusion of the work.

# Related Work

Research on CAVs in PT systems has expanded rapidly in recent years, with a growing focus on operational optimizations. In FRT systems, vehicles operate on predetermined routes with fixed schedules, but face challenges such as crew scheduling and fluctuating traffic conditions, which affect punctuality . CAV technology eliminates human-related issues, allowing the central control to maintain route adherence and timetables, thereby improving punctuality, reducing delays, and preventing vehicle bunching . Studies in the field demonstrate that autonomous buses enhance network design and ridership, while reducing denied boardings. In contrast, DRT systems offer flexible, door-to-door services to reduce travel time and fuel consumption, especially in suburban and low-demand areas . The integration of CAVs allows for dynamic route and schedule adjustments based on real-time requests, improving adaptability, accessibility, and cost efficiency . Research further shows that vehicle automation in DRT improves economies of scale and cost efficiency , while recent works also highlight benefits in reducing private vehicle use and boosting profitability . However, alongside these operational benefits, cybersecurity has emerged as a critical concern for CAV-based systems.

The literature on cyberattacks targeting CAVs covers a wide range of aspects . Early studies primarily focused on attack categorization and conceptual frameworks . More recent reviews have provided systematic surveys of cybersecurity challenges and mitigation techniques for CAVs , and emphasized the need for regulatory frameworks and knowledge-based resilience . These developments paved the way for the notion of the *deceitful* CAV, referring to a compromised vehicle that intentionally misleads intelligent traffic systems. Nikitas et al. classified deceitful behaviors into eight types, including suppression, overloading, amplification, reinforcing the impression, mistake, substitution, target conditioning, and repackaging. This perspective has been widely adopted to conceptualize malicious vehicle behaviors .

Beyond categorization, numerous studies have examined the impact of cyberattacks on CAV-based systems, often focusing on vehicle dynamics, driving behaviors, platooning, and stability . For example, Khan et al. developed a conceptual system dynamics model to analyze cybersecurity in the complex, uncertain deployment of CAVs; Silwal et al. explored the cybersecurity vulnerabilities of CAVs caused by malicious external information and simulated the impact on traffic patterns through an innovative car-following model. Evaluation measures such as the rear-end collision risk index , time-to-collision , and deceleration rates required to avoid collisions have been used to quantify the impact of such attacks. These studies highlight that even a small number of compromised vehicles can have disproportionate effects, potentially bringing urban traffic to a standstill . At the system level, Zou et al. analyzed cyberattacks on shared mobility services and outlined resilience strategies, yet quantitative assessments of real-world service disruptions and their implications for PT networks remain limited.

When it comes to mitigation strategies, existing works present a complex picture. Some studies emphasize organizational and behavioral approaches, such as user education, training, regulatory interventions, and continuous system improvement , while others focus on technical and resource allocation mechanisms tailored to CAV networks . Despite these advances, few studies have explored mitigation strategies specifically designed for CAV-based PT systems, where service continuity and passenger safety are directly at stake.

In summary, while existing studies provide valuable insights into CAV cybersecurity and general mitigation approaches , research on CAV-based PT systems under cyberattacks remains scarce. The lack of quantitative assessment of disruptions and operationally tailored mitigation motivates this work, which develops system-specific models, strategies, and evaluation frameworks for FRT and DRT under attack conditions.

# Framework for CAV-based Public Transit Systems under Cyberattacks

This section introduces the general framework adopted in this study, which integrates system modeling, cyberattack scenarios, mitigation strategies, and evaluation metrics into a unified structure. Figure <a href="#fig.1" data-reference-type="ref" data-reference="fig.1">1</a> illustrates the conceptual framework. Two important PT systems in the context of CAVs are considered, namely Fixed-Route Transit (FRT) and Demand-Responsive Transit (DRT). During operation, cyberattacks may occur and compromise one or more vehicles, turning them into deceitful CAVs that deviate from their assigned routes or mislead the central control platform. Such disruptions trigger a system-level response, in which the control platform attempts to detect abnormal behavior and, when successful, activates mitigation strategies to restore services. The effectiveness of these responses, as well as the severity of the disruptions, is evaluated using a comprehensive set of metrics developed for the studied systems. The key elements of this framework are summarized below.

<figure id="fig.1" data-latex-placement="htbp">
<embed src="figures/Framework.eps" style="width:5.6in" />
<figcaption>Framework of CAV-based public transit systems under cyberattacks.</figcaption>
</figure>

## System Description

The proposed framework encompasses both FRT and DRT systems. FRT refers to services in which vehicles operate on predetermined routes and timetables, whereas DRT provides on-demand services in which vehicles dynamically pick up and drop off passengers .

- CAV-based FRT. By leveraging trajectory control mechanisms, CAVs autonomously regulate bus headways in response to time-varying passenger demand. This enables smooth speed adjustments based on forward and backward headways, thereby maintaining vehicle spacing and mitigating bunching.

- CAV-based DRT. The CAV-based DRT system is modeled as an autonomous customized bus service that accommodates both pre-submitted and real-time requests. Vehicles are dynamically dispatched and routed according to incoming demand to improve responsiveness.

The modeling of each system is detailed in Section <a href="#method" data-reference-type="ref" data-reference="method">4</a>. However, the reliance of both systems on connectivity and centralized control also exposes them to potential cyberattacks.

## Attack Scenarios

Cyberattacks can compromise CAVs by injecting false data or overriding control instructions, causing vehicles to deviate from their assigned routes and mislead the central platform. Such attacks lead to two affected passenger categories: **stranded passengers** $`P_S`$ at unvisited stations and **misdelivered passengers** $`P_M`$ dropped off at unauthorized locations. This work systematically adopts a three-layer scenario design, as summarized in Table <a href="#tab_1" data-reference-type="ref" data-reference="tab_1">1</a>.

- Single-vehicle attack. Four outcome classes depending on whether the compromised vehicle is empty or loaded, and whether mitigation is applied, denoted as S1, S2, S3, and S4.

- Deterministic multi-vehicle attack. Coordinated attacks simultaneously compromise several predetermined vehicles. Each compromised vehicle is individually classified into S1–S4 depending on its load state and whether mitigation is applied.

- Stochastic multi-vehicle attack. Real-world attacks are inherently uncertain and are modeled by treating the number of compromised vehicles, attack timing, and detection delays as random variables (e.g., Poisson arrivals). Each realized event is then mapped back to one of the S1–S4 classes.

<div class="center">

<table id="tab_1">
<caption>Attack scenarios considered in the framework.</caption>
<thead>
<tr>
<th style="text-align: left;"><strong>Scenario</strong></th>
<th style="text-align: left;"><strong>Empty</strong></th>
<th style="text-align: left;"><strong>Mitigation</strong></th>
<th style="text-align: left;"><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="4" style="text-align: left;"><em>Single Vehicle</em></td>
</tr>
<tr>
<td style="text-align: left;">S1</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>✓</mi><annotation encoding="application/x-tex">\checkmark</annotation></semantics></math></td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>×</mi><annotation encoding="application/x-tex">\times</annotation></semantics></math></td>
<td style="text-align: left;">Empty vehicle compromised, undetected; disruption found after service failure</td>
</tr>
<tr>
<td style="text-align: left;">S2</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>✓</mi><annotation encoding="application/x-tex">\checkmark</annotation></semantics></math></td>
<td style="text-align: left;"></td>
<td style="text-align: left;">Empty vehicle compromised, detected; mitigation applied</td>
</tr>
<tr>
<td style="text-align: left;">S3</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>×</mi><annotation encoding="application/x-tex">\times</annotation></semantics></math></td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>×</mi><annotation encoding="application/x-tex">\times</annotation></semantics></math></td>
<td style="text-align: left;">Loaded vehicle compromised, undetected; passengers unsatisfied or unserved</td>
</tr>
<tr>
<td style="text-align: left;">S4</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>×</mi><annotation encoding="application/x-tex">\times</annotation></semantics></math></td>
<td style="text-align: left;"></td>
<td style="text-align: left;">Loaded vehicle compromised, detected; mitigation applied; passengers unsatisfied</td>
</tr>
<tr>
<td colspan="4" style="text-align: left;"><em>Multiple Vehicle</em></td>
</tr>
<tr>
<td style="text-align: left;">Deterministic</td>
<td style="text-align: left;">Mixed</td>
<td style="text-align: left;">Mixed</td>
<td style="text-align: left;">Multiple determined vehicles compromised, each classified into S1–S4</td>
</tr>
<tr>
<td style="text-align: left;">Stochastic</td>
<td style="text-align: left;">Mixed</td>
<td style="text-align: left;">Mixed</td>
<td style="text-align: left;">Multiple vehicles compromised, attack timing, and detection delays follow distributions</td>
</tr>
</tbody>
</table>

</div>

## Mitigation Strategy

To alleviate disruptions caused by deceitful CAVs, the framework incorporates tailored mitigation mechanisms to address all attack scenarios. In CAV-based FRT, mitigation relies on idle CAV dispatching with a skip-stop tactic, which enables rapid redeployment to serve passengers while bypassing unnecessary stops. In DRT, mitigation is designed with two complementary strategies, namely idle CAV dispatching and en-route CAV rerouting, without violating spatio-temporal requirements. These strategies act at the operational level and are triggered once abnormal behavior is detected. Mitigation outcomes are classified into two categories of affected passengers: **unsatisfied passengers** $`P_F`$, who are eventually served by mitigation but experience delays, and **unserved passengers** $`P_U`$, who fail to reach their intended destinations. Detailed formulations are provided in Section <a href="#sec:mitigation" data-reference-type="ref" data-reference="sec:mitigation">5</a>.

## Evaluation Metrics

To assess the disruptions caused by deceitful CAVs, the framework employs a set of complementary metrics, including **severity metrics**, which capture safety, privacy, financial, and operational consequences, and **system and service metrics**, which evaluate broader impacts on operations and passengers. These measures provide a structured basis for quantifying the harm of cyberattacks and the effectiveness of mitigation responses. Detailed definitions are given in Section <a href="#sec:metrics" data-reference-type="ref" data-reference="sec:metrics">6</a>.

# Modeling of CAV-Based Public Transit System

Building on the overall framework introduced in Section <a href="#overview" data-reference-type="ref" data-reference="overview">3</a>, this section provides detailed formulations of the two CAV-based PT systems.

## Modeling of CAV-based Fixed-Route Transit

To design an efficient CAV-based FRT system, the existing methodology is refined for autonomous bus operations and a scheduling problem for on-demand FRT services is introduced. This problem focuses on optimizing CAV-based bus dispatch headways to minimize operating costs, in response to time-varying passenger demands.

### Problem Description

Let $`\mathcal{T}`$ denote the operational horizon, which is divided into $`n`$ intervals of duration $`\Delta t`$, yielding a set of discrete time points $`T = \{0, ..., t, ..., t_n\}`$. Within this system, the CAV-based bus headways, namely the dispatching decisions $`x_{k,t}`$ for each CAV $`k \in K`$, are optimized across these intervals according to system state and passenger demand. The studied FRT system operates along a predefined route consisting of a set of stations $`V`$. At each station, CAVs incur a constant dwell time $`dw`$ for passenger boarding and alighting.

<div class="center">

<table id="tab_2">
<caption>Model notations.</caption>
<thead>
<tr>
<th style="text-align: left;">Symbol</th>
<th style="text-align: left;">Definition</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" style="text-align: left;"><strong>Sets</strong></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>T</mi><annotation encoding="application/x-tex">T</annotation></semantics></math></td>
<td style="text-align: left;">Set of time points, <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>t</mi><mo>∈</mo><mi>T</mi></mrow><annotation encoding="application/x-tex">t\in T</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>K</mi><annotation encoding="application/x-tex">K</annotation></semantics></math></td>
<td style="text-align: left;">Set of CAVs, <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>k</mi><mo>∈</mo><mi>K</mi></mrow><annotation encoding="application/x-tex">k\in K</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>K</mi><mi>I</mi></msub><mo>,</mo><msub><mi>K</mi><mi>E</mi></msub></mrow><annotation encoding="application/x-tex">K_I,K_E</annotation></semantics></math></td>
<td style="text-align: left;">Set of idle and en-route CAVs</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>V</mi><annotation encoding="application/x-tex">V</annotation></semantics></math></td>
<td style="text-align: left;">Set of stations of studied route, <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>v</mi><mo>∈</mo><mi>V</mi></mrow><annotation encoding="application/x-tex">v\in V</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>V</mi><mi>u</mi></msub><annotation encoding="application/x-tex">V_u</annotation></semantics></math></td>
<td style="text-align: left;">Set of unvisited stations after a deceitful CAV is detected</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>V</mi><mo stretchy="false" form="prefix">(</mo><msub><mi>R</mi><mi>k</mi></msub><mo stretchy="false" form="postfix">)</mo></mrow><annotation encoding="application/x-tex">V(R_k)</annotation></semantics></math></td>
<td style="text-align: left;">Set of stations on the repair route <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>R</mi><mi>k</mi></msub><annotation encoding="application/x-tex">R_k</annotation></semantics></math> for idle CAV <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>k</mi><annotation encoding="application/x-tex">k</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>P</mi><annotation encoding="application/x-tex">P</annotation></semantics></math></td>
<td style="text-align: left;">Set of passengers, <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>p</mi><mo>∈</mo><mi>P</mi></mrow><annotation encoding="application/x-tex">p\in P</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>P</mi><mi>S</mi></msub><mo>,</mo><msub><mi>P</mi><mi>M</mi></msub><mo>,</mo><msub><mi>P</mi><mi>U</mi></msub><mo>,</mo><msub><mi>P</mi><mi>F</mi></msub></mrow><annotation encoding="application/x-tex">P_S,P_M,P_U,P_F</annotation></semantics></math></td>
<td style="text-align: left;">Set of stranded, misdelivered, unserved and unsatisfied passengers</td>
</tr>
<tr>
<td colspan="2" style="text-align: left;"><strong>Parameters</strong></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>c</mi><mi>f</mi></msub><mo>,</mo><msub><mi>c</mi><mi>t</mi></msub></mrow><annotation encoding="application/x-tex">c_{f}, c_{t}</annotation></semantics></math></td>
<td style="text-align: left;">Fixed cost, running cost per time of each CAV</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mover><mi>h</mi><mo accent="true">¯</mo></mover><mo>,</mo><munder><mi>h</mi><mo accent="true">_</mo></munder></mrow><annotation encoding="application/x-tex">\overline{h}, \underline{h}</annotation></semantics></math></td>
<td style="text-align: left;">Maximum and minimum headways</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>d</mi><mi>w</mi></mrow><annotation encoding="application/x-tex">dw</annotation></semantics></math></td>
<td style="text-align: left;">Dwell time</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi><mi>a</mi><mi>p</mi></mrow><annotation encoding="application/x-tex">cap</annotation></semantics></math></td>
<td style="text-align: left;">Vehicle capacity</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>w</mi><mi>p</mi></msub><annotation encoding="application/x-tex">w_{p}</annotation></semantics></math></td>
<td style="text-align: left;">Waiting time of passenger <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>p</mi><annotation encoding="application/x-tex">p</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mover><mi>w</mi><mo accent="true">¯</mo></mover><annotation encoding="application/x-tex">\overline{w}</annotation></semantics></math></td>
<td style="text-align: left;">Average waiting time</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mover><mi>w</mi><mo accent="true">̂</mo></mover><annotation encoding="application/x-tex">\hat{w}</annotation></semantics></math></td>
<td style="text-align: left;">Maximum waiting time</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mover><mrow><mi>t</mi><mi>t</mi></mrow><mo accent="true">¯</mo></mover><mrow><mi>k</mi><mo>,</mo><mi>v</mi></mrow></msub><annotation encoding="application/x-tex">\overline{tt}_{k,v}</annotation></semantics></math></td>
<td style="text-align: left;">Estimated travel time of CAV <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>k</mi><annotation encoding="application/x-tex">k</annotation></semantics></math> from stations <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>v</mi><annotation encoding="application/x-tex">v</annotation></semantics></math> to <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>v</mi><mo>+</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">v+1</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>t</mi><msub><mi>t</mi><mrow><mi>k</mi><mo>,</mo><mi>v</mi></mrow></msub></mrow><annotation encoding="application/x-tex">tt_{k,v}</annotation></semantics></math></td>
<td style="text-align: left;">Actual travel time of CAV <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>k</mi><annotation encoding="application/x-tex">k</annotation></semantics></math> from stations <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>v</mi><annotation encoding="application/x-tex">v</annotation></semantics></math> to <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>v</mi><mo>+</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">v+1</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mover><mrow><mi>t</mi><mi>t</mi></mrow><mo accent="true">̂</mo></mover><mrow><mi>k</mi><mo>,</mo><mi>v</mi></mrow></msub><annotation encoding="application/x-tex">\hat{tt}_{k,v}</annotation></semantics></math></td>
<td style="text-align: left;">Shortest travel time of idle/repair CAV <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>k</mi><annotation encoding="application/x-tex">k</annotation></semantics></math> between <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>v</mi><annotation encoding="application/x-tex">v</annotation></semantics></math> and <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>v</mi><mo>+</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">v+1</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>a</mi><mi>r</mi><msubsup><mi>r</mi><mi>p</mi><mrow><msub><mi>v</mi><mi>a</mi></msub><mo>,</mo><msub><mi>v</mi><mi>b</mi></msub></mrow></msubsup></mrow><annotation encoding="application/x-tex">arr_{p}^{v_{a}, v_{b}}</annotation></semantics></math></td>
<td style="text-align: left;">Arrival time of passenger <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>p</mi><annotation encoding="application/x-tex">p</annotation></semantics></math> at station <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>v</mi><mi>a</mi></msub><annotation encoding="application/x-tex">v_a</annotation></semantics></math> who travel from <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>v</mi><mi>a</mi></msub><annotation encoding="application/x-tex">v_{a}</annotation></semantics></math> to <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>v</mi><mi>b</mi></msub><annotation encoding="application/x-tex">v_{b}</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>h</mi><mrow><mi>k</mi><mo>,</mo><msub><mi>d</mi><mrow><mi>k</mi><mo>,</mo><mi>v</mi></mrow></msub></mrow></msub><annotation encoding="application/x-tex">h_{k,d_{k,v}}</annotation></semantics></math></td>
<td style="text-align: left;">Headway of CAV <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>k</mi><annotation encoding="application/x-tex">k</annotation></semantics></math> at time <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>d</mi><mrow><mi>k</mi><mo>,</mo><mi>v</mi></mrow></msub><annotation encoding="application/x-tex">d_{k,v}</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>v</mi><mi>o</mi></msub><annotation encoding="application/x-tex">v_o</annotation></semantics></math></td>
<td style="text-align: left;">Depot/terminal of repair CAVs</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mover><mi>v</mi><mo accent="true">̂</mo></mover><annotation encoding="application/x-tex">\hat{v}</annotation></semantics></math></td>
<td style="text-align: left;">Unauthorized point where misdelivery occurs</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>ϵ</mi><mi>k</mi></msub><annotation encoding="application/x-tex">\epsilon_k</annotation></semantics></math></td>
<td style="text-align: left;">Dispatching/response time of repair CAV <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>k</mi><annotation encoding="application/x-tex">k</annotation></semantics></math> after detection</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>λ</mi><mi>r</mi></msub><annotation encoding="application/x-tex">\lambda_r</annotation></semantics></math></td>
<td style="text-align: left;">Weight of recovery time</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>λ</mi><mi>u</mi></msub><annotation encoding="application/x-tex">\lambda_u</annotation></semantics></math></td>
<td style="text-align: left;">Penalty coefficient for unserved passengers</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>λ</mi><mi>f</mi></msub><annotation encoding="application/x-tex">\lambda_f</annotation></semantics></math></td>
<td style="text-align: left;">Penalty coefficient for unsatisfied passengers</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>r</mi><mi>p</mi></msub><annotation encoding="application/x-tex">r_p</annotation></semantics></math></td>
<td style="text-align: left;">Service recovery time of <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>p</mi><annotation encoding="application/x-tex">p</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>B</mi><annotation encoding="application/x-tex">B</annotation></semantics></math></td>
<td style="text-align: left;">A sufficiently large constant</td>
</tr>
<tr>
<td colspan="2" style="text-align: left;"><strong>Intermediate variables</strong></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>d</mi><mrow><mi>k</mi><mo>,</mo><mi>v</mi></mrow></msub><annotation encoding="application/x-tex">d_{k,v}</annotation></semantics></math></td>
<td style="text-align: left;">Departure time of CAV <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>k</mi><annotation encoding="application/x-tex">k</annotation></semantics></math> from station <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>v</mi><annotation encoding="application/x-tex">v</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>μ</mi><mrow><mi>k</mi><mo>,</mo><mi>v</mi></mrow></msub><mo>,</mo><msub><mi>ξ</mi><mrow><mi>k</mi><mo>,</mo><mi>v</mi></mrow></msub></mrow><annotation encoding="application/x-tex">\mu_{k,v}, \xi_{k,v}</annotation></semantics></math></td>
<td style="text-align: left;">Number of boarding/alighting passengers at station <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>v</mi><annotation encoding="application/x-tex">v</annotation></semantics></math> for CAV <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>k</mi><annotation encoding="application/x-tex">k</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>m</mi><mrow><mi>k</mi><mo>,</mo><mi>v</mi></mrow></msub><annotation encoding="application/x-tex">m_{k,v}</annotation></semantics></math></td>
<td style="text-align: left;">Number of in-vehicle passengers of CAV <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>k</mi><annotation encoding="application/x-tex">k</annotation></semantics></math> at station <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>v</mi><annotation encoding="application/x-tex">v</annotation></semantics></math></td>
</tr>
<tr>
<td colspan="2" style="text-align: left;"><strong>Decision variables</strong></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>x</mi><mrow><mi>k</mi><mo>,</mo><mi>t</mi></mrow></msub><annotation encoding="application/x-tex">x_{k,t}</annotation></semantics></math></td>
<td style="text-align: left;">Equal to 1 if CAV <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>k</mi><annotation encoding="application/x-tex">k</annotation></semantics></math> is dispatched at time point <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>t</mi><annotation encoding="application/x-tex">t</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msubsup><mi>z</mi><mrow><mi>p</mi><mo>,</mo><mi>k</mi></mrow><mrow><msub><mi>v</mi><mi>a</mi></msub><mo>,</mo><msub><mi>v</mi><mi>b</mi></msub></mrow></msubsup><annotation encoding="application/x-tex">z_{p,k}^{v_{a},v_{b}}</annotation></semantics></math></td>
<td style="text-align: left;">Equal to 1 if CAV <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>k</mi><annotation encoding="application/x-tex">k</annotation></semantics></math> serves passenger <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>p</mi><annotation encoding="application/x-tex">p</annotation></semantics></math> from stations <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>v</mi><mi>a</mi></msub><annotation encoding="application/x-tex">v_{a}</annotation></semantics></math> to <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>v</mi><mi>b</mi></msub><annotation encoding="application/x-tex">v_{b}</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msubsup><mover><mi>z</mi><mo accent="true">̂</mo></mover><mrow><mi>p</mi><mo>,</mo><mi>k</mi></mrow><mrow><mi>v</mi><mo>,</mo><msub><mi>v</mi><mi>b</mi></msub></mrow></msubsup><annotation encoding="application/x-tex">\hat{z}_{p,k}^{v,v_b}</annotation></semantics></math></td>
<td style="text-align: left;">Equal to 1 if passenger <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>p</mi><annotation encoding="application/x-tex">p</annotation></semantics></math> misdelivered to unauthorized point <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mover><mi>v</mi><mo accent="true">̂</mo></mover><annotation encoding="application/x-tex">\hat{v}</annotation></semantics></math> is reassigned to CAV <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>k</mi><annotation encoding="application/x-tex">k</annotation></semantics></math> to reach the intended destination <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>v</mi><mi>b</mi></msub><annotation encoding="application/x-tex">v_b</annotation></semantics></math></td>
</tr>
</tbody>
</table>

</div>

A fleet of homogeneous CAV-based buses $`K = \{1, ..., |K|\}`$ is deployed, each with uniform capacity $`cap`$. The operating costs include a fixed cost $`c_f`$ (for maintenance and repair) and a running cost $`c_t`$ related to the actual vehicle travel time $`tt_{k,v}`$ between stations $`v`$ and $`v+1`$. The headways between consecutive vehicles are controlled within a safe range, defined by a minimum $`\underline{h}`$ and maximum headway $`\overline{h}`$. The actual travel time of each CAV is dynamically adjusted according to the headways of preceding and following vehicles to prevent bunching.

For each passenger $`p \in P`$, traveling from an origin station $`v_a`$ to a destination station $`v_b`$, an estimated arrival time $`arr_p^{v_a,v_b}`$ at $`v_a`$ is given. Passengers are also associated with an average waiting time $`\overline{w}`$ to ensure high-quality service. The *inputs* of the model include real-time operational conditions of the system, such as the availability of CAV-based buses, arrival and departure times at previous stations, passenger loads, and the number of passengers waiting at each station. The *outputs* consist of the optimal dispatching decisions $`x_{k,t}`$ and passenger assignments $`z_{p,k}^{v_a,v_b}`$, together with the corresponding operating costs. Table <a href="#tab_2" data-reference-type="ref" data-reference="tab_2">2</a> summarizes the key parameters and decision variables used in this model.

To optimize bus dispatching times over the operational horizon, the system leverages trajectory control of CAVs under the following assumptions: (1) the studied problem focuses on a single route; (2) time-dependent passenger demands within the operational horizon are known, based on historical travel data; (3) the fleet size is given, and all CAVs are homogeneous; and (4) CAVs can dynamically adjust their travel times based on the headways of the vehicles ahead and behind, allowing headway equalization when possible.

### Formulation

The proposed on-demand FRT scheduling problem aims to minimize the total operating costs of CAV operations, including fixed costs (maintenance and repair) and running costs (actual travel times). The problem is formally defined as follows:
``` math
\begin{equation}
    \text{min } z=\sum_{t\in T}\sum_{k\in K}c_{f}x_{k,t}+\sum_{k\in K}\sum_{v\in V}c_{t}tt_{k,v}
\end{equation}
```

s.t.
``` math
\begin{equation}
    \sum_{k\in K}x_{k,t}\le 1, \forall t\in T
\end{equation}
```
``` math
\begin{equation}
    \sum_{t\in T}\sum_{k\in K}x_{k,t}\le |K|
\end{equation}
```

``` math
\begin{equation}
    d_{k,v+1}=d_{k,v}+tt_{k,v}+dw, \forall k\in K, v\in V:v>1
\end{equation}
```
``` math
\begin{equation}
    d_{k,1}=min\{t: x_{k,t}=1, t\in T\}, \forall k\in K
\end{equation}
```
``` math
\begin{equation}
    tt_{k,v}=\overline{tt}_{k,v}+max\{0,0.5(h_{k+1,d_{k,v}}-h_{k,d_{k,v}})\}
\end{equation}
```
``` math
\begin{equation}
 \sum_{k\in K}\sum_{v_{b}\in V:v_{b}>v_{a}}z_{p,k}^{v_{a}, v_{b}}=1, \forall p\in P, v_{a}\in V
\end{equation}
```
``` math
\begin{equation}
\begin{aligned}
    w_{p}=
    \begin{cases}
        d_{k,v_{a}} - arr_{p}^{v_{a}, v_{b}}, & \text{if } arr_{p}^{v_{a}, v_{b}} \le d_{k,v_{a}},\\[4pt]
        d_{k+1,v_{a}} - arr_{p}^{v_{a}, v_{b}}, & \text{if } arr_{p}^{v_{a}, v_{b}} > d_{k,v_{a}},
    \end{cases}
    \\
   \forall\, p\in P,\; k\in K, v_a,v_b\in V: v_b>v_a
\end{aligned}
\end{equation}
```
``` math
\begin{equation}
   w_{p}\le \overline{w}, \forall p\in P
\end{equation}
```
``` math
\begin{equation}
    \mu_{k, v_{a}}= \sum_{p\in P}\sum_{v_{b}\in V: v_{a}<v_{b}}z_{p,k}^{v_{a}, v_{b}}, \forall k\in K, v_{a}\in V
\end{equation}
```
``` math
\begin{equation}
    \xi_{k, v_{a}}= \sum_{p\in P}\sum_{v_{b}\in V: v_{b}<v_{a}}z_{p,k}^{v_{b}, v_{a}}, \forall k\in K, v_{a}\in V
\end{equation}
```
``` math
\begin{equation}
    m_{k,v}=\begin{cases}0 &\text{if}\ v=1\\
    m_{k,v-1}+\mu_{k,v-1}-\xi_{k,v-1} &\text{if}\ v>1
\end{cases}
\end{equation}
```
``` math
\begin{equation}
    \mu_{k,v_{a}}+m_{k,v_{a}}-\xi_{k,v_{a}}\le cap,  \forall v_{a}\in V, k\in K
\end{equation}
```

Constraints (2)–(3) ensure that at most one CAV is dispatched at any discretized time point $`t`$, and that the total number of dispatched CAVs does not exceed the available fleet $`|K|`$. Constraints (4) enforce safety by requiring that the headway between consecutive CAVs remains within the specified range. Constraints (5) determine the departure time of CAV $`k`$ at station $`v+1`$, calculated as the sum of the departure time from station $`v`$, the dwell time, and the actual travel time between $`v`$ and $`v+1`$. Constraints (6) determine the actual travel time of each CAV between stations. Constraints (7) ensure that every passenger is served. Constraints (8) define the waiting time of each passenger $`p`$ as the difference between the CAV departure time and the passenger’s arrival time at the boarding station. If the passenger arrives before the departure of CAV $`k`$ at station $`v_a`$, the waiting time is calculated with departure time $`d_{k,v_a}`$; otherwise, the departure time of the subsequent CAV, $`d_{k+1,v_a}`$ is used to compute $`w_p`$. Constraints (9) impose an upper bound on the individual passenger waiting time. Constraints (10)–(13) compute the number of in-vehicle passengers at each station and ensure that vehicle capacity is not violated. Specifically, constraints (10)-(11) calculate the number of boarding and alighting passengers based on the passenger assignment variables, while constraints (12) update the number of in-vehicle passengers for each CAV along the sequence of visited stations.

### Solution Approach

In this study, we apply a dynamic programming (DP) approach to efficiently solve the proposed scheduling model for CAV-based FRT . Since the operational horizon is discretized into $`n`$ consecutive time intervals, each time point $`t \in T`$ corresponds to a stage in the DP process. At each stage, decisions are made regarding vehicle dispatching and passenger assignments. The objective of the DP approach is to solve this multi-stage decision problem by determining the actions at each stage that transition the system to its next state while minimizing operating costs and maintaining service quality.

The state variables $`\mathcal{S}(t,k,v,p)`$ represent the system at time $`t`$, where $`k`$ denotes the CAV, $`v`$ the current station, and $`p`$ the number of onboard passengers. The system then transitions from state $`\mathcal{S}(t,k,v,p)`$ to $`\mathcal{S}(t+1,k,v',p')`$ at the next stage, based on the decision taken at time $`t`$.

## Modeling of CAV-based Demand-Responsive Transit

The DRT system provides on-demand transit services, with routes typically scheduled before service begins .

In this study, the DRT system is implemented as an autonomous customized bus service, accommodating both static demands (submitted before operation) and dynamic demands (submitted during operation). Each demand group provides details including the origin $`o_p`$, destination $`d_p`$, passenger quantity $`q_p`$, and preferred pick-up and drop-off time windows $`[ear_{o_p}, lat_{o_p}]`$ and $`[ear_{d_p}, lat_{d_p}]`$. Unlike traditional DRT, where routes are fixed before service starts, the CAV-based DRT system operates continuously and updates routes in real time, with vehicles idling at the depot only when no requests are received. The service design problem thus focuses on jointly optimizing routes and schedules to minimize operating costs while satisfying heterogeneous demands.

To address this challenge, this study adopts the two-phase optimization framework from our previous work , adapted here to a fuel-powered CAV setting:

- **Phase 1 (static planning):** Before operation, the system optimizes routes, schedules, and vehicle assignments for all static requests, ensuring service within passenger time windows.

- **Phase 2 (dynamic adjustment):** During operation, new requests are collected periodically and incorporated through rolling updates. Idle CAVs are reassigned to accommodate dynamic demand while minimizing disruptions to the initial plan, until the end of the operational horizon $`\mathcal{T}`$.

The CAV-based DRT service design problem is formulated as a two-phase optimization model that addresses the joint routing and scheduling of autonomous buses under both static and dynamic demand scenarios. The objective is to minimize the total operating cost, including fixed departure costs and travel costs. The model is subject to operational constraints that ensure passenger service feasibility (e.g., time windows), vehicle operation (capacity, route connectivity), and system performance (load requirements, service continuity). In the dynamic phase, additional constraints are incorporated to capture real-time demand updates and the reassignment of idle vehicles. To solve the two-phase optimization framework, a tailored Adaptive Large Neighborhood Search (ALNS) is employed. For the detailed mathematical formulation and solution method, refereed to .

# Mitigation Strategies

When a deceitful CAV is detected deviating from its predefined route, the system triggers mitigation strategies to recover affected passengers, namely stranded passengers $`P_S`$ and misdelivered passengers $`P_M`$. These strategies are tailored for FRT and DRT operations, with the objective of minimizing repair costs and passenger inconvenience. After mitigation, affected passengers are reclassified as either unserved passengers $`P_U`$ (not successfully recovered) or unsatisfied passengers $`P_F`$ (recovered but experiencing delays beyond tolerable thresholds).

## Mitigation for FRT

To mitigate service disruptions in FRT, an **idle CAV dispatching with skip-stop** strategy is employed. Once a deceitful CAV is detected, an idle CAV $`k \in K_I`$ is dispatched from the depot, and its repair route $`R_k`$ is designed to skip already visited stations and directly cover unserved demand nodes, thereby minimizing both delay and cost. Two recovery scenarios are considered:

- If the deceitful CAV is **empty**, the repair route starts from the first unvisited station $`v_1 \in V_u`$. In this case, the repair route is defined as
  ``` math
  R_k = \{v_{o} \rightarrow \pi(V_u) \rightarrow v_{o}\},
  ```
  where $`\pi(V_u)`$ denotes the visiting sequence for the set of unvisited stations $`V_u`$.

- If the deceitful CAV is **loaded**, the dispatched CAV first visits the unauthorized point $`\hat{v}`$ to recover unsatisfied passengers and then continues to serve $`V_u`$. The repair route is defined as
  ``` math
  R_k = \{v_{o} \rightarrow \hat{v} \rightarrow \pi(V_u) \rightarrow v_{o}\}.
  ```

**Formulation**. The mitigation aims to minimize the service repair cost $`C_R^F`$, penalty of unserved and unsatisfied passengers $`C_P^F`$ and service recovery time for passenger $`T_R^F`$, as follows:
``` math
\begin{equation}
    \min z = C_R^F + C_P^F + \lambda_rT_R^F
\end{equation}
```
``` math
\begin{equation}
    C_R^F=\sum_{k \in K_I}\sum_{t \in T}c_f x_{k,t} + \sum_{k\in K_I}\sum_{v \in V_{R_k}}c_t \hat{tt}_{k,v}
\end{equation}
```
``` math
\begin{equation}
\begin{aligned}
  C_P^F = \sum_{k\in K_I}\Bigg[ 
     &\sum_{v_a,v_b\in V(R_k)} \sum_{p\in P_S} 
       \Big(\lambda_u \big(q_p - z_{p,k}^{v_a,v_b}\big) 
           + \lambda_f z_{p,k}^{v_a,v_b}\Big) \\
     + &\sum_{\hat{v},v_b\in V(R_k)} \sum_{p\in P_M} 
       \Big(\lambda_u \big(q_p - z_{p,k}^{\hat{v},v_b}\big) 
           + \lambda_f z_{p,k}^{\hat{v},v_b}\Big)
  \Bigg]
\end{aligned}
\end{equation}
```
``` math
\begin{equation}
    T_R^F = \sum_{k\in K_I}r_p(\sum_{v_a,v_b\in V_{R_k}}\sum_{p \in P_S} z_{p,k}^{v_{a}, v_{b}}+\sum_{\hat{v},v_b\in V_{R_k}}\sum_{p \in P_M} z_{p,k}^{\hat{v}, v_{b}})
\end{equation}
```

s.t.

``` math
\begin{equation}
    d_{k,v+1}=d_{k,v}+\hat{tt}_{k,v}+dw, \quad\forall k\in K_I, v\in V(R_k):v>1
\end{equation}
```
``` math
\begin{equation}
    d_{k,v_o}=\epsilon_k, \quad \forall k \in K_I
\end{equation}
```
``` math
\begin{equation}
   \sum_{k\in K}\sum_{v_{b}\in V(R_k): v_{b}>v_{a}}z_{p,k}^{v_{a}, v_{b}}\le 1, \quad\forall p\in P_S, v_{a}\in V(R_k)
\end{equation}
```
``` math
\begin{equation}
   \sum_{k\in K}\sum_{v_{b}\in V(R_k): v_{b}>\hat{v}}z_{p,k}^{\hat{v}, v_{b}}\le 1, \quad\forall p\in P_M, \hat{v}\in V(R_k)
\end{equation}
```
``` math
\begin{equation}
    r_{p}=\begin{cases}
        d_{k,v_{a}}-arr_{p}^{v_{a}, v_{b}}, \quad\forall p\in P_S,v_{a}, v_{b}\in V(R_k): v_{b}>v_{a}\\
        d_{k,\hat{v}}-\epsilon_k,\ \ \quad\quad\quad\forall p\in P_M
    \end{cases}k\in K_I
\end{equation}
```
``` math
\begin{equation}
r_p\le B(1-\sum_{k\in K}\sum_{v_a\in V(R_k):v_{b}>v_{a}}z_{p,k}^{v_a,v_b}),\quad \forall p\in P_S, v_{b}\in V(R_k)
\end{equation}
```
``` math
\begin{equation}
r_p\le B(1-\sum_{k\in K}\sum_{\hat{v}\in V(R_k):v_{b}>\hat{v}}z_{p,k}^{\hat{v},v_b}),\quad \forall p\in P_M, v_{b}\in V(R_k)
\end{equation}
```
``` math
\begin{equation*}
\begin{aligned}
&\text{Constraints (2)--(3), applied to } k\in K_I;\\
&\text{Constraints (10)--(13), applied to } v_a,v_b\in V(R_k),\; v_a < v_b.
\end{aligned}
\end{equation*}
```

Constraints (18) calculate the departure time of CAV $`k`$ at station $`v+1`$, obtained by adding the shortest CAV travel time between $`v`$ to $`v+1`$ and the dwell time to departure time from $`v`$. Constraints (19) initialize the dispatching time of each repair CAV by the react time, which is same as the detection time of system. Constraints (20)-(21) enforce that not each unserved/unsatisfied passenger is served with mitigation. Constraints (22) define the service recovery time $`r_p`$ of each passenger. Constraints (23)-(24) ensure that passengers can only be served by mitigation if their recovery time does not exceed the tolerated waiting time. In addition to the above constraints, the mitigation model also inherits the dispatching constraints derived from Constraints (2)–(3), where $`k\in K_I`$. In a similar manner, the vehicle capacity constraints are inherited from Constraints (10)–(13), where $`v_a,v_{b}\in V(R_k): v_{a}<v_{b}`$.

After applying mitigation in CAV-FRT service, the affected passengers are reclassified according to the recovery outcome:

- For stranded passengers $`p \in P_S`$, the mitigation assignments are determined by $`z_{p,k}^{v_a,v_b}`$. Those successfully reassigned with experience excessive delays are labeled as unsatisfied passengers $`P_F^{S}`$, and those not assigned are defined as unserved passengers $`P_U^{S}`$:
  ``` math
  \begin{equation}
  P_F^{S} = \bigl\{\, p \in P_S \,\big|\,
  \sum_{k \in K}\sum_{v_a \in V}\sum_{v_b \in V:v_b>v_a} z_{p,k}^{v_a,v_b} = 1\bigl\}
  \end{equation}
  ```
  ``` math
  \begin{equation}
      P_U^{S} = \bigl\{\, p \in P_S \,\big|\,
  \sum_{k \in K}\sum_{v_a \in V}\sum_{v_b \in V:v_b>v_a} z_{p,k}^{v_a,v_b} = 0 \bigl\}
  \end{equation}
  ```

- For misdelivered passengers $`p \in P_M`$, the mitigation assignments are determined by $`\hat{z}_{p,k}^{\hat{v},v_b}`$:
  ``` math
  \begin{equation}
      P_F^{M} = \bigl\{\, p \in P_M \,\big|\,
  \sum_{k \in K}\sum_{v_b \in V} \hat{z}_{p,k}^{\hat{v},v_b} = 1\bigr\}
  \end{equation}
  ```
  ``` math
  \begin{equation}
  P_U^{M} = \bigl\{\, p \in P_M \,\big|\,
  \sum_{k \in K}\sum_{v_b \in V} \hat{z}_{p,k}^{\hat{v},v_b} = 0 \,\bigr\},
  \end{equation}
  ```

The overall sets of unserved and unsatisfied passengers are given $`P_U = P_U^{S} \cup P_U^{M}`$, $`P_F = P_F^{S} \cup P_F^{M}`$.

## Mitigation for DRT

Due to the nature of the service, DRT offers more flexibility to implement a wider range of mitigation strategies. In particular, **idle CAV dispatching** and **en-route CAV rerouting** are employed, as characterized below.

### Idle CAV dispatching

Once a deceitful CAV is detected, an idle CAV $`k \in K_I`$ is dispatched from the nearest depot, and its repair route is optimized to directly serve $`P_S`$ and $`P_M`$, including those dropped at the unauthorized points $`\hat{v}`$ or still waiting at their origins. Let $`V_k`$ be the set of demand points that vehicle $`k`$ can visit (including depot, origin stations, and unauthorized stations $`\hat{v}`$), and $`A_k`$ the corresponding set of feasible arcs $`(i,j)`$ connecting nodes $`i,j \in V_k`$.

**Decision variables.** Since the mitigation procedure in Section 5.2.1 is built upon the CAV-based DRT framework (Section 4.2) introduced in our previous work , the decision variables used here are restated for clarity:

- Routing decision variable $`x_{i,j}^k`$: equal to 1 if CAV $`k`$ travels from stations $`i`$ to $`j`$, and 0 otherwise.

- Passenger assignment variable $`y_p^k`$: the number of passengers of group $`p`$ assigned to CAV $`k`$.

- Time variable $`\xi_i^k`$: actual departure time of CAV $`k`$ at station $`i`$.

**Formulation**.The mitigation aims to minimize the repair cost $`C_R^D`$, passenger penalty $`C_P^D`$ and recovery time $`T_R^D`$:
``` math
\begin{equation}
    \min z = C_R^D + C_P^D + \lambda_rT_P^D
\end{equation}
```
``` math
\begin{equation}
    C_R^D = \sum_{i\in O}\sum_{k \in K_I}c_f x_{i,j}^{k} +\sum_{(i,j)\in A_k}\sum_{k\in K_I}c_t x^{k}_{i,j}
\end{equation}
```
``` math
\begin{equation}
    C_P^D = \sum_{k\in K_I}\sum_{p\in P_S\cup P_M}\big(\lambda_u(q_p-y_p^k) +\lambda_fy_p^k\big)
\end{equation}
```
``` math
\begin{equation}
    T_P^D = \sum_{k \in K_I}\sum_{p\in P_S\cup P_M}r_py_p^k
\end{equation}
```

s.t.
``` math
\begin{equation}
\sum_{i\in V_k}\sum_{k\in K_I}x_{i,j}^{k}\le 1,\, j\in V_k \label{eq3}
\end{equation}
```
``` math
\begin{equation}
\sum_{i\in O}\sum_{j \in V_k}x_{i,j}^{k}=\sum_{i\in O}\sum_{j \in V_k}x_{j,i}^{k}=0,\, k\in K_I
\end{equation}
```
``` math
\begin{equation}
\sum_{i\in V_k}x_{i,j}^{k}=\sum_{i\in V_k}x_{j,i}^{k},\, j\in V_k,k\in K_I
\end{equation}
```
``` math
\begin{equation}
\sum_{k\in K_I}y_{p}^{k}\le q_p,\, p\in P_S\cup P_S
\end{equation}
```
``` math
\begin{equation}
y_{p}^{k}\le\begin{cases}
    \sum_{j \in  V_k}x_{o_p,j}^kq_p,\, p\in P_S\\
    \sum_{j \in  V_k}x_{\hat{v},j}^kq_p,\, p\in P_M
\end{cases}k\in K_I
\end{equation}
```
``` math
\begin{equation}
y_{p}^{k}\le \sum_{i \in V_k}x_{i,d_p}^kq_p,\, p\in P_S\cup P_M,k\in K_I
\end{equation}
```
``` math
\begin{equation}
\sum_{p\in P_S\cup P_M}y_{p}^{k}\le cap,\, k\in K_I
\end{equation}
```
``` math
\begin{equation}
\xi_j^k+B\ge\xi_i^k+(\hat{tt}_{i,j}+dw)x_{i,j}^{k}+B\cdot x_{i,j}^{k},
(i,j)\in A_k,k\in K_I
\end{equation}
```
``` math
\begin{equation}
 \xi_{i}^{k}=\epsilon_k, \quad i\in O, k\in K_I
\end{equation}
```
``` math
\begin{equation}
r_p=\begin{cases}
    \xi_{i}^{k}-lat_i, \quad\forall p\in P_S,i\in V_k:i=o_p\\
    \xi_{i}^{k}-\epsilon_k,\ \ \quad\forall p\in P_M,i=\hat{v}
\end{cases} k \in K_I
\end{equation}
```
``` math
\begin{equation}
\sum_{i\in O}\sum_{j\in V_k}\sum_{k\in K_I}x_{i,j}^k\le |K_I|
\end{equation}
```
``` math
\begin{equation}
x^k_{i,j}\in\{0,1\}, \quad\forall (i,j)\in A_k, k\in K_I
\end{equation}
```
``` math
\begin{equation}
y_p^{k}\in \mathbb{Z}_+, \quad\forall p\in P_S\cup P_M, k\in K_I
\end{equation}
```
``` math
\begin{equation}
\xi_i^{k}\in \mathbb{R}_+, \quad\forall i\in V_{R_k}, k\in K_I
\end{equation}
```

Routing constraints (33)-(35) are enforcing the connectivity of stations visits. Constraints (36)-(38) indicate the assignments of waited and misdelivered passengers. Constraints (39) are capacity constraints. Constraints (40)-(41) define time feasible constraints. Constraints (42) calculate the service recovery time of passengers. Constraints (43) ensure vehicle availability. Constraints (44)-(46) define routing $`x_{i,j}^k`$, passenger assignment $`y_{p}^{k}`$, and time variables $`\xi_{i}^{k}`$. To solve the model, the same algorithm used in is applied.

In the CAV-DRT service, the passenger reassignment of mitigation is determined with $`y_p^k`$. Accordingly, the unsatisfied and unserved passengers are defined as:
``` math
\begin{equation}
    P_U = \{p \in P_S \cup P_M \mid \sum_{k\in K_I}y_p^{k}=0\}
\end{equation}
```
``` math
\begin{equation}
    P_F = \{p \in P_S \cup P_M \mid  \sum_{k\in K_I}y_p^{k}>0\}
\end{equation}
```

### En-route CAVs Rerouting

Another strategy to address service disruptions in DRT is **en-route CAV rerouting**, which involves joint routing and scheduling re-optimization. Once a deceitful CAV is detected, a subset of en-route CAVs $`K_E`$ is selected, where the state of each vehicle is defined as $`\{\mathsf{state}_k=(loc_k,R_k,T_k,cap_k)\}`$, including its location, remaining route, visiting times, and capacity condition ($`k \in K_E`$). The remaining route $`R_k`$ is re-optimized to directly integrate affected passengers ($`P_S`$, $`P_M`$) without violating the spatio-temporal constraints of already assigned and onboard passengers.

This mitigation operates at the operational level and is triggered immediately upon detection, with the objective of minimizing additional delay and cost relative to the planned services. The procedure is outlined in Algorithm 1, which considers two rerouting cases:

- *On-route insertion*. If the demand points are already included in $`R_k`$, the system only needs to verify vehicle capacity and scheduling to accommodate them without violating time windows.

- *Off-route insertion*. If the demand points is out of $`R_k`$, routing and scheduling reoptimization is required to insert new points while ensuring both temporal and capacity feasibility of $`P`$, $`P_S`$, $`P_M`$.

<div class="algorithm">

$`R'_k\leftarrow R_k`$, $`\forall k\in K_E`$\

</div>

# Evaluation Metrics

This section details the evaluation metrics from Section <a href="#overview" data-reference-type="ref" data-reference="overview">3</a>, covering attack severity along with operational, financial, environmental, and trust-related metrics, assessed from both system and passenger perspectives to capture the overall impact of deceitful CAV behaviors.

## Severity Metrics

Attacks on systems may cause safety, privacy, financial, and operational losses. To assess severity, the concept from is adopted and reconstructed the classification shown in Table <a href="#tab_3" data-reference-type="ref" data-reference="tab_3">3</a>.

- **Safety $`S_s`$.** The risk of passenger injury increases when incorrect instructions are followed. Safety levels are categorized based on the number of onboard passengers $`N_{p}`$. The first quartile and mean values classify risk levels.

- **Privacy $`S_p`$.** Our privacy classification follows , using data accessibility and vehicle tracking as key privacy indicators.

- **Financial $`S_f`$.** $`S_f`$ evaluates the operation-related cost increase, including penalties for unserved ($`P_U`$), unsatisfied passengers ($`P_F`$), and repair costs ($`C_R`$) with mitigation. Here, the cost increase rate $`r_c`$, relative to non-attack scenarios, categorizes financial impact.

- **Operational $`S_o`$.** $`S_o`$ captures service quality loss through the rise in average passenger waiting time $`\Delta w`$ compared to non-attack scenarios.

Note that, for deterministic multi-vehicle scenarios, the values across all attacked vehicles are aggregated to evaluate severity. For stochastic multi-vehicle scenarios, the severity metrics are evaluated in expectation, i.e., by weighting the aggregated outcomes under different numbers of attacked CAVs with their corresponding probabilities.

<div class="center">

|  |  |  |  |  |
|:---|:---|:---|:---|:---|
| Severity | Safety | Privacy | Financial | Operational |
| $`S`$ | $`S_{s}`$(per) | $`S_{p}`$ | $`S_f`$ | $`S_o`$(min) |
| 0 | $`N_{p}=0`$ | No data access | 0$`<r_c<`$<!-- -->10% | 0$`<\Delta w<`$<!-- -->0.05 |
| 1 | 0$`\le N_{p}<`$First quartile | Anonymous data access | 10%$`\le r_c<`$<!-- -->20% | 0.05$`\le \Delta w <`$<!-- -->0.1 |
| 2 | First quartile$`\le N_{p}<`$Mean | Identification of CAVs | 20%$`\le r_c<`$<!-- -->50% | 0.1$`\le \Delta w<`$<!-- -->0.3 |
| 3 | Mean$`\le N_{p}`$ | CAV tracking | 50%$`\le r_c`$ | 0.3$`\le \Delta w`$ |

Attack severity $`S`$ classification of PT systems. {#tab_3}

</div>

## Comprehensive System and Service Metrics

This section presents a variety of metrics used to assess the broader impact of attacks on the system and passengers. These metrics evaluate operational, financial, environmental, quality of service (QoS), and trust-related aspects, providing a comprehensive understanding of service performance and quality. A detailed list of the metrics is provided in Table <a href="#tab_4" data-reference-type="ref" data-reference="tab_4">4</a>.

<div class="center">

<table id="tab_4">
<caption>Evaluation metrics.</caption>
<thead>
<tr>
<th style="text-align: left;">Level</th>
<th style="text-align: left;">Category</th>
<th style="text-align: left;">Metric</th>
<th style="text-align: left;">Symbol</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="11" style="text-align: left;">System</td>
<td rowspan="4" style="text-align: left;">Operation</td>
<td style="text-align: left;">Total ravel time (min)</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>T</mi><mi>T</mi></mrow><annotation encoding="application/x-tex">TT</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;">Total travel distance (km)</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>D</mi><mi>i</mi><mi>s</mi><mi>t</mi></mrow><annotation encoding="application/x-tex">Dist</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;">Vehicle quantity (veh)</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>N</mi><mi>K</mi></msub><annotation encoding="application/x-tex">N_K</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;">Average load occupancy</td>
<td style="text-align: left;">Avg.l</td>
</tr>
<tr>
<td rowspan="5" style="text-align: left;">Finance</td>
<td style="text-align: left;">Total cost()</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>C</mi><mi>T</mi></msub><annotation encoding="application/x-tex">C_T</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;">Operating cost()</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>C</mi><mi>O</mi></msub><annotation encoding="application/x-tex">C_O</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;">Repair cost ()</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>C</mi><mi>R</mi></msub><annotation encoding="application/x-tex">C_R</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;">Penalty for unserved passengers ()</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>C</mi><mrow><mi>U</mi><mi>P</mi></mrow></msub><annotation encoding="application/x-tex">C_{UP}</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;">Penalty for unsatisfied passengers ()</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>C</mi><mrow><mi>F</mi><mi>P</mi></mrow></msub><annotation encoding="application/x-tex">C_{FP}</annotation></semantics></math></td>
</tr>
<tr>
<td rowspan="2" style="text-align: left;">Energy</td>
<td style="text-align: left;">Consumption (MJ)</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>E</mi><mi>C</mi></mrow><annotation encoding="application/x-tex">EC</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;">CO2 (kg)</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>C</mi><msub><mi>O</mi><mn>2</mn></msub></mrow><annotation encoding="application/x-tex">CO_2</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;">Trust</td>
<td style="text-align: left;">React time (min)</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>R</mi><mi>T</mi></mrow><annotation encoding="application/x-tex">RT</annotation></semantics></math></td>
</tr>
<tr>
<td rowspan="7" style="text-align: left;">Passenger</td>
<td rowspan="5" style="text-align: left;">QoS</td>
<td style="text-align: left;">Avg. waiting time (min)</td>
<td style="text-align: left;">Avg.w</td>
</tr>
<tr>
<td style="text-align: left;">Avg. deviation in schedule (min)</td>
<td style="text-align: left;">Avg.d</td>
</tr>
<tr>
<td style="text-align: left;">Avg. comfort level</td>
<td style="text-align: left;">Avg.c</td>
</tr>
<tr>
<td style="text-align: left;">Avg. transfer time (min)</td>
<td style="text-align: left;">Avg.t</td>
</tr>
<tr>
<td style="text-align: left;">Served passengers (people)</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>N</mi><mi>P</mi></msub><annotation encoding="application/x-tex">N_P</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;">Finance</td>
<td style="text-align: left;">Avg. fare ()</td>
<td style="text-align: left;">Avg.f</td>
</tr>
<tr>
<td style="text-align: left;">Trust</td>
<td style="text-align: left;">Avg. recovery time (min)</td>
<td style="text-align: left;">Avg.r</td>
</tr>
</tbody>
</table>

</div>

**Fare structure.** FRT typically applies a flat fare, independent of distance or service quality . In contrast, DRT fares are distance-based and can be dynamically adjusted with service quality . Under disruptions from deceitful CAVs, each passenger’s fare is further modified by the additional waiting time $`\hat{w}_p`$, ensuring fares reflect service delays and passenger experience.
``` math
\begin{equation}
     fare^D_p =f_0+ f_d Dist_{p}
\end{equation}
```
``` math
\begin{equation}
    fare'^D_p=fare^D_p - \hat{w}_p\lambda_w
\end{equation}
```
where $`fare^D_p`$ and $`fare'^D_p`$ are fares before and after service disruption, $`f_0`$ is the fixed base fare, $`f_d`$ is the fare per unit distance, $`Dist_{p}`$ is the distance traveled by passenger $`p`$, $`\lambda_w`$ is the reduction rate of waiting time.

**Key metrics explanation.** *React time* ($`RT`$) is the time taken for the system to respond after CAV deviation: if attacks are monitored, $`RT`$ is the gap between the detection time at an unauthorized point $`\hat{v}`$ and the deviation time; otherwise, it is the gap between the expected arrival at the predefined destination and the deviation time. *Average deviation in schedule* ($`Avg.d`$) is the mean difference between expected and actual arrival times for all served passengers. *Average comfort level* ($`Avg.c`$) depends on occupancy rate, with higher loads reducing comfort; each passenger’s comfort is calculated from occupancy during their trip. *Average transfer time* ($`Avg.t`$) applies to FRT and measures mean transfer time between vehicles/routes. *Average recovery time* ($`Avg.r`$) is the time from mitigation activation until passengers are picked up, indicating recovery efficiency.

``` math
\begin{equation}
    comf_p=1-\frac{\sum_{(i,j)\in A_p}occ_{i,j}tt_{i,j}}{\sum_{(i,j)\in A_p}tt_{i,j}}
\end{equation}
```
where $`comf_p`$ denotes the comfort level of passenger $`p`$, $`occ_{i,j}`$, $`tt_{i,j}`$ are the occupancy rate and travel time of arc $`(i,j)`$, $`A_p`$ is the arc set of trip for $`p`$.

# Deceitful CAVs in FRT and DRT: Empirical Evaluation

This section analyzes the impacts of deceitful CAVs on FRT and DRT systems, focusing on severity, operational efficiency, and service levels, compared with a baseline scenario without deceitful CAVs. It also evaluates the effectiveness of the proposed mitigation strategies.

## Experimental Settings

The experiments use real-world data from Beijing’s conventional bus system, including smartcard data (SCD), route and station data, and the road network. The SCD covers about 12 million daily records collected from Nov. 2018 to Feb. 2019, including card IDs, route and vehicle IDs, and boarding/alighting events, from which passenger trip chains are extracted. Route and station data provide station coordinates, visiting sequences, and inter-station distances.

### FRT Demand Extraction and Instance Generation

Demands are extracted from smartcard data (SCD) using the trip-chain method described in . Specifically, for each card ID, passenger trip chains (boarding and alighting stations and timestamps) during the weekday morning peak (07:00–09:00) are reconstructed, from which per-passenger origin, destination, preferred boarding time, and expected schedule are extracted. Based on the extracted demand, two instances are generated, as shown in Figure <a href="#fig.3x" data-reference-type="ref" data-reference="fig.3x">2</a>.

- Route 416, with 13-15 minute headway, which runs through Chaoyang and Dongcheng districts, connecting key residential and commercial areas. A total of 10 vehicles operated and 364 passengers are considered during the studied period.

- Route 1, with 5-8 minute headway, traverses the central core of the city from east to west through Dongcheng, Xicheng, Haidian, Chaoyang, Shijingshan districts, linking key commercial areas. A total of 16 vehicles operated and 1,253 passengers are considered during the studied period.

<figure id="fig.3x" data-latex-placement="h">
<embed src="figures/FRT.eps" style="width:3in" />
<figcaption>Station distribution of FRT route 416 (represented with blue nodes) and 1 (represented with green nodes)<span id="fig.3x" data-label="fig.3x"></span>.</figcaption>
</figure>

### DRT Demand Generation and Instance Design

As commuters are treated as potential DRT demand, trip requests are extracted from SCD of conventional buses on weekdays during the morning peak (07:00–09:00). Following the method introduced in , commuter flows are identified by aggregating outflows from residential areas and inflows to business districts. In total, 85 demand points are identified, corresponding to 47 OD pairs and 420 passengers. Figure <a href="#fig.4" data-reference-type="ref" data-reference="fig.4">3</a>(a)–(b) illustrates the demand spatial distribution, with passenger volumes represented by color intensity. From the extracted demand, three representative instances are designed similar to Solomon benchmarks. For comparability, each instance contains the same number of OD pairs (i.e., 35 OD pairs), with different spatial distribution characteristics:

- *R instance*: OD pairs are randomly selected from the demand set.

- *C instance*: OD pairs are spatially clustered, between concentrated residential and commercial areas.

<figure id="fig.4" data-latex-placement="h">
<embed src="figures/heatmap.eps" style="width:5.5in" />
<figcaption>Demand distribution of origins (a) and destinations (b) in DRT.</figcaption>
</figure>

### Parameters settings

Table <a href="#tab_5" data-reference-type="ref" data-reference="tab_5">5</a> shows key parameters for both systems, focusing on aspects such as vehicle capacity, vehicle costs, fares, and penalty settings. Besides the parameters given, Table <a href="#tab_5" data-reference-type="ref" data-reference="tab_5">5</a> summarizes the key parameter settings for both FRT and DRT, including vehicle capacity, costs, fares, and penalty rules . For both systems, the dwell time at each station/location is standardized to 30 seconds. Energy consumption of fuel-powered CAVs is calculated from a baseline unit energy factor, adjusted for vehicle speed and passenger load. Following the work of , the adjustment is expressed as given below. CO2 emissions are derived proportionally from energy consumption, where the carbon emission factor of the fuel is set as 0.81g/MJ.
``` math
\begin{equation}
    e_{i,j}(v,n) = e_0(v)(1+\epsilon_o\frac{n_{i,j}^p}{cap}), EC_{i,j} = e_{i,j}\cdot d_{i,j}
\end{equation}
```
where $`e_{i,j}(v,n)`$ is the adjusted energy consumption rate per unit distance, $`e_0(v)`$ is the baseline rate at average speed $`v`$ (13.604 MJ/km) , $`n_{i,j}^p`$ is the number of onboard passengers of CAV on arc $`(i,j)`$ , $`cap`$ is the vehicle’s nominal capacity, $`\epsilon_o`$ is the elasticity of energy consumption with respect to passenger load (0.03–0.30 for buses, with 0.15 as a reference), $`EC_{i,j}`$ is the total energy consumption on arc $`(i,j)`$. Note that, the elasticity parameter $`\epsilon_o`$ affects only energy consumption and does not influence routing or attack dynamics. The experiments are conducted in Matlab 2019b on a 3.4 GHz CPU with 16 GB RAM.

<div class="center">

<table id="tab_5">
<caption>Parameter settings.</caption>
<thead>
<tr>
<th style="text-align: left;">Parameters</th>
<th colspan="2" style="text-align: center;">FRT</th>
<th colspan="2" style="text-align: center;">DRT</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi><mi>a</mi><mi>p</mi></mrow><annotation encoding="application/x-tex">cap</annotation></semantics></math>(people)</td>
<td colspan="2" style="text-align: center;">45</td>
<td colspan="2" style="text-align: center;">30</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>c</mi><mi>f</mi></msub><annotation encoding="application/x-tex">c_f</annotation></semantics></math>()</td>
<td colspan="2" style="text-align: center;">150</td>
<td colspan="2" style="text-align: center;">100</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>c</mi><mi>t</mi></msub><annotation encoding="application/x-tex">c_t</annotation></semantics></math>(/min)</td>
<td colspan="2" style="text-align: center;">2.88</td>
<td colspan="2" style="text-align: center;">1.96</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>λ</mi><mi>w</mi></msub><annotation encoding="application/x-tex">\lambda_w</annotation></semantics></math>(/min)</td>
<td colspan="2" style="text-align: center;">-</td>
<td colspan="2" style="text-align: center;">0.1</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>f</mi><mi>a</mi><mi>r</mi><mi>e</mi></mrow><annotation encoding="application/x-tex">fare</annotation></semantics></math>()</td>
<td style="text-align: left;">2(<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mo>≤</mo><annotation encoding="application/x-tex">\le</annotation></semantics></math>10km)</td>
<td style="text-align: left;">+1(per extra 5km)</td>
<td style="text-align: left;">8(<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mo>≤</mo><annotation encoding="application/x-tex">\le</annotation></semantics></math>20km)</td>
<td style="text-align: left;">13(<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mo>&gt;</mo><annotation encoding="application/x-tex">&gt;</annotation></semantics></math>20km)</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>λ</mi><mi>u</mi></msub><annotation encoding="application/x-tex">\lambda_u</annotation></semantics></math>(/person)</td>
<td style="text-align: left;">8(<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mo>≤</mo><annotation encoding="application/x-tex">\le</annotation></semantics></math>10km)</td>
<td style="text-align: left;">+4(per extra 5km)</td>
<td style="text-align: left;">24(<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mo>≤</mo><annotation encoding="application/x-tex">\le</annotation></semantics></math>20km)</td>
<td style="text-align: left;">36(<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mo>&gt;</mo><annotation encoding="application/x-tex">&gt;</annotation></semantics></math>20km)</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>λ</mi><mi>f</mi></msub><annotation encoding="application/x-tex">\lambda_f</annotation></semantics></math>(/person)</td>
<td colspan="2" style="text-align: center;">4</td>
<td colspan="2" style="text-align: center;">16</td>
</tr>
</tbody>
</table>

</div>

### Baseline validation

To provide a reliable baseline for interpreting severity and mitigation outcomes, this section first validates the proposed approach under the baseline (no attack) scenario.

**Effectiveness of solution approaches.** For the CAV-FRT system, a DP approach derived from the structure in is adopted. Appendix B.1 reports the end-to-end DP runtime for the tested single-line instances, confirming that the method remains tractable on a standard workstation. For the CAV-DRT system, the tailored ALNS is benchmarked within this paper against CPLEX and a tabu search (TS) heuristic under the same instances and stopping rules (Appendix B.2). ALNS achieves near-optimal solutions within 3% of the CPLEX optimum while requiring 93% less computation time, and it outperforms TS in both solution quality and stability. Overall, the adopted approaches are computationally efficient for the studied dynamic scheduling settings.

**Validation of CAV-based transit systems.** The studied services are compared to the human-driven vehicle transit systems. Specifically, the CAV-FRT schedules yield a 13% cost reduction and 22% average waiting-time reduction, with improved headway regularity and reduced trip requirement. The CAV-DRT system has been validated in , where CAV-DRT achieves 20% operating-cost reduction and fleet efficiency compared with human-driven services. These performance improvements show that the proposed CAV-FRT and CAV-DRT operate efficiently and generate stable service patterns, providing a reliable foundation for severity and mitigation analyses.

## Attack scenario description

Consistent with the framework (Section <a href="#overview" data-reference-type="ref" data-reference="overview">3</a>), each instance is tested under three attack paradigms. To ensure reproducibility of the results, the following rules are adopted:

**Single-vehicle attack.** The 4 scenarios with different load states and mitigation conditions are conducted for both FRT and DRT systems:

- FRT: choose the CAV with the largest observed passenger load in the instance (e.g., vehicle $`22890`$ for Route 416) and treat it as compromised.

- DRT: choose one CAV randomly from the top 10 busiest vehicles (sample with equal probability) to reflect realistic high-impact targets.

**Deterministic multi-vehicle attack.** At a representative peak instant, $`m`$ vehicles are simultaneously compromised, selected as those with the largest numbers of served passengers. The value of $`m`$ is randomly drawn from a prespecified integer range $`[m_{min}, m_{max}]`$, and each compromised vehicle’s load state is set to its observed service state at the attack moment. Here, $`m_{min}=max\{2,10\%N_K(t)\}`$ , $`m_{max}=min\{10,50\%N_K(t)\}`$, where $`N_{K}(t)`$ denotes the number of active CAVs. The mitigation is applied to 50% of the compromised vehicles, which are randomly selected.

- FRT: attack at the morning peak start, i.e., $`t^*=07:30`$.

- DRT: attack at the scenario-specific peak, i.e., $`t^*=08:15`$.

**Stochastic multi-vehicle attack.** Attack events occur according to a Poisson process with rate $`\gamma`$. For each instance, each attack event happens at time $`t`$. The number of compromised CAVs $`m`$ is sampled from a Binomial distribution $`m\sim\mathrm{Binomial}(N_{K}(t),\,pro)`$ and then truncated as $`m \leftarrow \min\{\max(2,\,m),\,\min(N_{K}(t),\,m_{\mathrm{abs,max}})\}`$, where $`(m_{\mathrm{abs,max}}=10)`$. Compromised vehicles are selected at that time by weighted random sampling with probabilities proportional to cumulative served passengers, and each compromised vehicle’s load state is set to its observed service state at the attack instant. The mitigation is applied to 50% of the compromised vehicles, which are randomly selected. All random processes (Poisson arrivals, Binomial draws, weighted sampling) are controlled by explicit random seeds to ensure reproducibility. For each instance, 100 Monte Carlo runs are applied, after verifying convergence, the mean values and 95% confidence intervals are reported:

- FRT: $`\gamma`$ is set as 0.5 attack/h, $`pro`$ is set as 0.2.

- DRT: $`\gamma`$ is set as 1.0 attack/h, $`pro`$ is set as 0.2.

## Attack Severity Evaluation

Table <a href="#tab_6" data-reference-type="ref" data-reference="tab_6">6</a> provides the severity of the attack in the FRT and DRT systems in four scenarios. Each row in Table 6 represents an attack scenario, while the columns correspond to the four severity dimensions defined in Section 5. For safety ($`S_s`$), $`N_p`$ indicates the number of onboard passengers affected. The financial ($`S_f`$) dimension is characterized by the cost increase rate $`r_c`$, and operational severity ($`S_o`$) is measured by the increase in average waiting time $`\Delta w`$. The “Value” columns provide the corresponding scores for each dimension. The final column reports the overall severity $`S`$, obtained as the maximum score across the four dimensions. This conservative aggregation reflects a safety-critical bottleneck principle, where a severe outcome in any single dimension is sufficient to trigger intervention. Note that the values of multiple vehicle scenarios are the average value of each attack CAVs.

<div class="center">

<table id="tab_6">
<caption>Attack severity <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>S</mi><annotation encoding="application/x-tex">S</annotation></semantics></math> for FRT and DRT systems.</caption>
<tbody>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;">Scenario</td>
<td colspan="2" style="text-align: center;">Safety <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>S</mi><mi>s</mi></msub><annotation encoding="application/x-tex">S_s</annotation></semantics></math></td>
<td style="text-align: left;">Privacy <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>S</mi><mi>p</mi></msub><annotation encoding="application/x-tex">S_{p}</annotation></semantics></math></td>
<td colspan="2" style="text-align: center;">Financial <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>S</mi><mi>f</mi></msub><annotation encoding="application/x-tex">S_f</annotation></semantics></math></td>
<td colspan="2" style="text-align: center;">Operational <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>S</mi><mi>o</mi></msub><annotation encoding="application/x-tex">S_o</annotation></semantics></math></td>
<td style="text-align: left;">Severity <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>S</mi><annotation encoding="application/x-tex">S</annotation></semantics></math></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>N</mi><mi>p</mi></msub><annotation encoding="application/x-tex">N_p</annotation></semantics></math></td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>r</mi><mi>c</mi></msub><annotation encoding="application/x-tex">r_c</annotation></semantics></math></td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">Δ</mi><mi>w</mi></mrow><annotation encoding="application/x-tex">\Delta w</annotation></semantics></math></td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Value</td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;">(per)</td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;">(min)</td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td rowspan="6" style="text-align: left;">F1</td>
<td style="text-align: left;">S1</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">39.4%</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">0.24</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">3</td>
</tr>
<tr>
<td style="text-align: left;">S2</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">52.6%</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">0.55</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">3</td>
</tr>
<tr>
<td style="text-align: left;">S3</td>
<td style="text-align: left;">22</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">46.9%</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">0.02</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">3</td>
</tr>
<tr>
<td style="text-align: left;">S4</td>
<td style="text-align: left;">22</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">57.6%</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">0.06</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">3</td>
</tr>
<tr>
<td style="text-align: left;">M1</td>
<td style="text-align: left;">17</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">45.2%</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">0.22</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">3</td>
</tr>
<tr>
<td style="text-align: left;">M2</td>
<td style="text-align: left;">16</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">58.6%</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">0.24</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">3</td>
</tr>
<tr>
<td rowspan="6" style="text-align: left;">F2</td>
<td style="text-align: left;">S1</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">42.4%</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">0.35</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">3</td>
</tr>
<tr>
<td style="text-align: left;">S2</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">41.2%</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">0.42</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">3</td>
</tr>
<tr>
<td style="text-align: left;">S3</td>
<td style="text-align: left;">26</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">43.9%</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">0.06</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">3</td>
</tr>
<tr>
<td style="text-align: left;">S4</td>
<td style="text-align: left;">26</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">54.4%</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">0.11</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">3</td>
</tr>
<tr>
<td style="text-align: left;">M1</td>
<td style="text-align: left;">24</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">42.8%</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">0.15</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">3</td>
</tr>
<tr>
<td style="text-align: left;">M2</td>
<td style="text-align: left;">24</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">41.8%</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">0.23</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">3</td>
</tr>
<tr>
<td rowspan="6" style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>D</mi><mi>R</mi></msub><annotation encoding="application/x-tex">D_R</annotation></semantics></math></td>
<td style="text-align: left;">S1</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">32.8%</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">0.10</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">3</td>
</tr>
<tr>
<td style="text-align: left;">S2</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">17.1%</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">0.59</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">3</td>
</tr>
<tr>
<td style="text-align: left;">S3</td>
<td style="text-align: left;">18</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">29.6%</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">0.04</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">3</td>
</tr>
<tr>
<td style="text-align: left;">S4</td>
<td style="text-align: left;">18</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">12.9%</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">0.22</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">2</td>
</tr>
<tr>
<td style="text-align: left;">M1</td>
<td style="text-align: left;">17</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">31.6%</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">0.41</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">3</td>
</tr>
<tr>
<td style="text-align: left;">M2</td>
<td style="text-align: left;">16</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">29.5%</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">0.34</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">3</td>
</tr>
<tr>
<td rowspan="6" style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>D</mi><mi>C</mi></msub><annotation encoding="application/x-tex">D_C</annotation></semantics></math></td>
<td style="text-align: left;">S1</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">29.7%</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">0.21</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">3</td>
</tr>
<tr>
<td style="text-align: left;">S2</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">12.8%</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">0.19</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">2</td>
</tr>
<tr>
<td style="text-align: left;">S3</td>
<td style="text-align: left;">11</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">27.5%</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">0.04</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">3</td>
</tr>
<tr>
<td style="text-align: left;">S4</td>
<td style="text-align: left;">11</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">10.6%</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">0.24</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">2</td>
</tr>
<tr>
<td style="text-align: left;">M1</td>
<td style="text-align: left;">10</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">21.2%</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">0.15</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">3</td>
</tr>
<tr>
<td style="text-align: left;">M2</td>
<td style="text-align: left;">9</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">19.1%</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">0.28</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">3</td>
</tr>
</tbody>
</table>

<span id="tab_6" data-label="tab_6"></span>

Note: F1 and F2 are Route 416 and Route 1 instances; $`D_R`$ and $`D_C`$ are R and C instances of DRT; S1-S4, M1, M2 correspond to single-vehicle attack scenarios 1-4, deterministic multi-vehicle and stochastic multi-vehicle scenarios, respectively.

</div>

The results indicate that across all instances (F1, F2, $`D_R`$, $`D_C`$), most attack scenarios reach the highest severity level ($`S=3`$) across multiple dimensions. Only in the single-vehicle attack scenarios with mitigation applied in the DRT instances is the severity slightly reduced.

**Severity of single-vehicle attack scenarios.** For FRT (F1 and F2), safety concerns are concentrated in S3–S4 with loaded vehicles, yielding values of 2 to 3. Privacy severity remains consistently high, highlighting persistent data vulnerabilities. Financial severity peaks in S2 and S4, with penalty rates ranging from 41% to 58% ($`S_f=2/3`$), while S1 shows lower impacts in F1. Operational severity is highest in S2 due to dispatching delays, whereas S3–S4 reflect moderate disruptions. For DRT ($`D_R`$ and $`D_C`$), safety also escalates in S3–S4, though the aggregated passenger distribution instance ($`D_C`$) exposes fewer passengers than the dispersed instance. Financial impacts vary: S1 and S3 reach 28% to 33% in both instances, while S2 and S4 remain at lower levels (i.e., 10% to 17%). Operational impacts peak in S2, whereas S4 shows minimal impact due to mitigation, which reduces waiting times in $`D_R`$.

**Severity of multi-vehicle attack scenarios.** In deterministic scenarios, compromising the most loaded vehicles results in severity levels comparable to or higher than those of single-vehicle cases. Operational impacts ($`S_o`$) worsen due to simultaneous disruptions, and financial penalties ($`S_f`$) increase as more passengers are affected. Mitigation reduces waiting time but cannot prevent high severity. In stochastic scenarios, repeated Monte Carlo runs yield average severity levels close to M1 but with greater variability in $`S_o`$ and $`S_f`$. Despite 50% mitigation, both FRT and DRT still reach maximum severity in most dimensions, with DRT (particularly $`D_R`$) showing slightly lower financial and operational impacts than FRT.

Overall, multi-vehicle attack scenarios demonstrate that simultaneous breaches sharply escalate severity. FRT is more exposed financially and operationally, while DRT exhibits somewhat smaller but still significant vulnerabilities.

## Impacts on System Performance

Tables <a href="#tab_7" data-reference-type="ref" data-reference="tab_7">7</a> and <a href="#tab_8" data-reference-type="ref" data-reference="tab_8">8</a> present the impact of deceitful CAVs on system performance in terms of operational efficiency, energy consumption, and trust metrics. Both tables report several key system-level metrics: total travel time ($`TT`$), total travel distance ($`Dist`$), dispatched vehicle quantity ($`N_K`$), the average load occupancy (Avg.l), energy consumption ($`EC`$), carbon emissions ($`CO_2`$) and the react time ($`RT`$). Diff. denotes the deviation from the baseline scenario.

<div class="center">

<table id="tab_7">
<caption>Operational impacts on FRT systems.</caption>
<tbody>
<tr>
<td rowspan="2" style="text-align: left;"></td>
<td rowspan="2" style="text-align: left;">Metric</td>
<td rowspan="2" style="text-align: left;">Baseline</td>
<td colspan="2" style="text-align: center;">S1</td>
<td colspan="2" style="text-align: center;">S2</td>
<td colspan="2" style="text-align: center;">S3</td>
<td colspan="2" style="text-align: center;">S4</td>
<td colspan="2" style="text-align: center;">M1</td>
<td colspan="2" style="text-align: center;">M2</td>
</tr>
<tr>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
</tr>
<tr>
<td rowspan="10" style="text-align: left;">F1</td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">219.6</td>
<td style="text-align: left;">268.9</td>
<td style="text-align: left;">49.3</td>
<td style="text-align: left;">294.5</td>
<td style="text-align: left;">74.9</td>
<td style="text-align: left;">277.8</td>
<td style="text-align: left;">58.2</td>
<td style="text-align: left;">298.0</td>
<td style="text-align: left;">78.4</td>
<td style="text-align: left;">357.5</td>
<td style="text-align: left;">137.9</td>
<td style="text-align: left;">332.9</td>
<td style="text-align: left;">113.3</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">152.7</td>
<td style="text-align: left;">186.8</td>
<td style="text-align: left;">34.1</td>
<td style="text-align: left;">204.8</td>
<td style="text-align: left;">52.1</td>
<td style="text-align: left;">193.2</td>
<td style="text-align: left;">40.5</td>
<td style="text-align: left;">207.2</td>
<td style="text-align: left;">54.5</td>
<td style="text-align: left;">248.6</td>
<td style="text-align: left;">95.9</td>
<td style="text-align: left;">231.5</td>
<td style="text-align: left;">78.8</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">10</td>
<td style="text-align: left;">10</td>
<td style="text-align: left;">-</td>
<td style="text-align: left;">11</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">10</td>
<td style="text-align: left;">-</td>
<td style="text-align: left;">11</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">11</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">11</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">33.8</td>
<td style="text-align: left;">31.8</td>
<td style="text-align: left;">-2.0</td>
<td style="text-align: left;">28.9</td>
<td style="text-align: left;">-4.9</td>
<td style="text-align: left;">32.1</td>
<td style="text-align: left;">-1.7</td>
<td style="text-align: left;">28.9</td>
<td style="text-align: left;">-4.9</td>
<td style="text-align: left;">26.3</td>
<td style="text-align: left;">-7.5</td>
<td style="text-align: left;">27.0</td>
<td style="text-align: left;">-6.8</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">2182.7</td>
<td style="text-align: left;">2668.5</td>
<td style="text-align: left;">485.8</td>
<td style="text-align: left;">2906.9</td>
<td style="text-align: left;">724.2</td>
<td style="text-align: left;">2754.8</td>
<td style="text-align: left;">572.1</td>
<td style="text-align: left;">2940.9</td>
<td style="text-align: left;">758.2</td>
<td style="text-align: left;">3515.4</td>
<td style="text-align: left;">1332.7</td>
<td style="text-align: left;">3276.9</td>
<td style="text-align: left;">1094.2</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">(g)</td>
<td style="text-align: left;">1767.9</td>
<td style="text-align: left;">2231.4</td>
<td style="text-align: left;">463.5</td>
<td style="text-align: left;">2354.6</td>
<td style="text-align: left;">586.7</td>
<td style="text-align: left;">2131.4</td>
<td style="text-align: left;">453.5</td>
<td style="text-align: left;">2382.2</td>
<td style="text-align: left;">614.3</td>
<td style="text-align: left;">2847.5</td>
<td style="text-align: left;">1079.6</td>
<td style="text-align: left;">2654.3</td>
<td style="text-align: left;">886.4</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">(min)</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">25.0</td>
<td style="text-align: left;">25.0</td>
<td style="text-align: left;">4.4</td>
<td style="text-align: left;">4.4</td>
<td style="text-align: left;">10.3</td>
<td style="text-align: left;">10.3</td>
<td style="text-align: left;">5.6</td>
<td style="text-align: left;">5.6</td>
<td style="text-align: left;">3.7</td>
<td style="text-align: left;">3.7</td>
<td style="text-align: left;">2.8</td>
<td style="text-align: left;">2.8</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td rowspan="10" style="text-align: left;">F2</td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">561.4</td>
<td style="text-align: left;">609.2</td>
<td style="text-align: left;">47.8</td>
<td style="text-align: left;">658.5</td>
<td style="text-align: left;">97.1</td>
<td style="text-align: left;">603.6</td>
<td style="text-align: left;">42.2</td>
<td style="text-align: left;">631.8</td>
<td style="text-align: left;">70.4</td>
<td style="text-align: left;">827.8</td>
<td style="text-align: left;">266.4</td>
<td style="text-align: left;">859.6</td>
<td style="text-align: left;">298.2</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">390.4</td>
<td style="text-align: left;">423.6</td>
<td style="text-align: left;">33.2</td>
<td style="text-align: left;">457.9</td>
<td style="text-align: left;">67.5</td>
<td style="text-align: left;">419.7</td>
<td style="text-align: left;">29.3</td>
<td style="text-align: left;">439.3</td>
<td style="text-align: left;">48.9</td>
<td style="text-align: left;">575.6</td>
<td style="text-align: left;">185.2</td>
<td style="text-align: left;">597.6</td>
<td style="text-align: left;">207.2</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">16</td>
<td style="text-align: left;">16</td>
<td style="text-align: left;">-</td>
<td style="text-align: left;">17</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">16</td>
<td style="text-align: left;">-</td>
<td style="text-align: left;">17</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">18</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">19</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">73.8</td>
<td style="text-align: left;">69.9</td>
<td style="text-align: left;">-3.9</td>
<td style="text-align: left;">71.1</td>
<td style="text-align: left;">-2.7</td>
<td style="text-align: left;">68.9</td>
<td style="text-align: left;">-4.9</td>
<td style="text-align: left;">70.3</td>
<td style="text-align: left;">-3.5</td>
<td style="text-align: left;">69.0</td>
<td style="text-align: left;">-4.8</td>
<td style="text-align: left;">71.5</td>
<td style="text-align: left;">-2.3</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">5580.3</td>
<td style="text-align: left;">6012.5</td>
<td style="text-align: left;">432.2</td>
<td style="text-align: left;">6529.2</td>
<td style="text-align: left;">948.9</td>
<td style="text-align: left;">5957.1</td>
<td style="text-align: left;">376.8</td>
<td style="text-align: left;">6212.0</td>
<td style="text-align: left;">631.7</td>
<td style="text-align: left;">8135.9</td>
<td style="text-align: left;">2555.6</td>
<td style="text-align: left;">8440.7</td>
<td style="text-align: left;">2860.4</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">(g)</td>
<td style="text-align: left;">4520.0</td>
<td style="text-align: left;">4870.1</td>
<td style="text-align: left;">350.1</td>
<td style="text-align: left;">5288.7</td>
<td style="text-align: left;">768.7</td>
<td style="text-align: left;">4825.3</td>
<td style="text-align: left;">305.3</td>
<td style="text-align: left;">5031.7</td>
<td style="text-align: left;">511.7</td>
<td style="text-align: left;">6590.0</td>
<td style="text-align: left;">2070.0</td>
<td style="text-align: left;">6837.0</td>
<td style="text-align: left;">2317.0</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">(min)</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">31.0</td>
<td style="text-align: left;">31.0</td>
<td style="text-align: left;">5.4</td>
<td style="text-align: left;">5.4</td>
<td style="text-align: left;">9.3</td>
<td style="text-align: left;">9.3</td>
<td style="text-align: left;">1.4</td>
<td style="text-align: left;">1.4</td>
<td style="text-align: left;">2.0</td>
<td style="text-align: left;">2.0</td>
<td style="text-align: left;">1.5</td>
<td style="text-align: left;">1.5</td>
<td style="text-align: left;"></td>
</tr>
</tbody>
</table>

</div>

<div class="center">

<table id="tab_8">
<caption>Operational impacts on DRT systems.</caption>
<tbody>
<tr>
<td rowspan="2" style="text-align: left;"></td>
<td rowspan="2" style="text-align: left;">Metric</td>
<td rowspan="2" style="text-align: left;">Baseline</td>
<td colspan="2" style="text-align: center;">S1</td>
<td colspan="2" style="text-align: center;">S2</td>
<td colspan="2" style="text-align: center;">S3</td>
<td colspan="2" style="text-align: center;">S4</td>
<td colspan="2" style="text-align: center;">M1</td>
<td colspan="2" style="text-align: center;">M2</td>
</tr>
<tr>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
</tr>
<tr>
<td rowspan="11" style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>D</mi><mi>R</mi></msub><annotation encoding="application/x-tex">D_R</annotation></semantics></math></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">1003.4</td>
<td style="text-align: left;">1115.5</td>
<td style="text-align: left;">112.1</td>
<td style="text-align: left;">1166.9</td>
<td style="text-align: left;">163.5</td>
<td style="text-align: left;">1071.2</td>
<td style="text-align: left;">67.8</td>
<td style="text-align: left;">1087.7</td>
<td style="text-align: left;">84.3</td>
<td style="text-align: left;">1738.8</td>
<td style="text-align: left;">735.4</td>
<td style="text-align: left;">1592.4</td>
<td style="text-align: left;">589.0</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">474.1</td>
<td style="text-align: left;">531.5</td>
<td style="text-align: left;">57.4</td>
<td style="text-align: left;">555.8</td>
<td style="text-align: left;">81.7</td>
<td style="text-align: left;">509.4</td>
<td style="text-align: left;">35.3</td>
<td style="text-align: left;">517.6</td>
<td style="text-align: left;">43.5</td>
<td style="text-align: left;">821.7</td>
<td style="text-align: left;">347.6</td>
<td style="text-align: left;">751.3</td>
<td style="text-align: left;">277.2</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">18</td>
<td style="text-align: left;">18</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">19</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">18</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">18</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">22</td>
<td style="text-align: left;">4</td>
<td style="text-align: left;">21</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">58.0</td>
<td style="text-align: left;">53.6</td>
<td style="text-align: left;">-4.4</td>
<td style="text-align: left;">55.6</td>
<td style="text-align: left;">-2.4</td>
<td style="text-align: left;">54.8</td>
<td style="text-align: left;">-3.2</td>
<td style="text-align: left;">57.6</td>
<td style="text-align: left;">-0.4</td>
<td style="text-align: left;">57.4</td>
<td style="text-align: left;">-0.6</td>
<td style="text-align: left;">57.8</td>
<td style="text-align: left;">-0.2</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">7010.8</td>
<td style="text-align: left;">7823.7</td>
<td style="text-align: left;">812.9</td>
<td style="text-align: left;">8196.0</td>
<td style="text-align: left;">1185.2</td>
<td style="text-align: left;">7543.4</td>
<td style="text-align: left;">532.6</td>
<td style="text-align: left;">7670.0</td>
<td style="text-align: left;">659.2</td>
<td style="text-align: left;">12123.9</td>
<td style="text-align: left;">5113.1</td>
<td style="text-align: left;">10493.0</td>
<td style="text-align: left;">3482.2</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">(g)</td>
<td style="text-align: left;">5678.8</td>
<td style="text-align: left;">6337.2</td>
<td style="text-align: left;">658.4</td>
<td style="text-align: left;">6638.8</td>
<td style="text-align: left;">960.0</td>
<td style="text-align: left;">6118.0</td>
<td style="text-align: left;">439.2</td>
<td style="text-align: left;">6212.7</td>
<td style="text-align: left;">533.9</td>
<td style="text-align: left;">9829.0</td>
<td style="text-align: left;">4150.2</td>
<td style="text-align: left;">8995.7</td>
<td style="text-align: left;">3316.9</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">(min)</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">32.7</td>
<td style="text-align: left;">32.7</td>
<td style="text-align: left;">8.2</td>
<td style="text-align: left;">8.2</td>
<td style="text-align: left;">25.0</td>
<td style="text-align: left;">25.0</td>
<td style="text-align: left;">2.6</td>
<td style="text-align: left;">2.6</td>
<td style="text-align: left;">2.1</td>
<td style="text-align: left;">2.1</td>
<td style="text-align: left;">2.5</td>
<td style="text-align: left;">2.5</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td rowspan="11" style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>D</mi><mi>C</mi></msub><annotation encoding="application/x-tex">D_C</annotation></semantics></math></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">953.3</td>
<td style="text-align: left;">1060.0</td>
<td style="text-align: left;">106.7</td>
<td style="text-align: left;">1108.3</td>
<td style="text-align: left;">155.0</td>
<td style="text-align: left;">1018.1</td>
<td style="text-align: left;">64.8</td>
<td style="text-align: left;">1032.6</td>
<td style="text-align: left;">79.3</td>
<td style="text-align: left;">1254.0</td>
<td style="text-align: left;">300.7</td>
<td style="text-align: left;">1211.3</td>
<td style="text-align: left;">258.0</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">450.5</td>
<td style="text-align: left;">505.0</td>
<td style="text-align: left;">54.5</td>
<td style="text-align: left;">527.4</td>
<td style="text-align: left;">76.9</td>
<td style="text-align: left;">483.6</td>
<td style="text-align: left;">33.1</td>
<td style="text-align: left;">491.3</td>
<td style="text-align: left;">40.8</td>
<td style="text-align: left;">597.4</td>
<td style="text-align: left;">146.9</td>
<td style="text-align: left;">577.1</td>
<td style="text-align: left;">126.6</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">18</td>
<td style="text-align: left;">18</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">19</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">18</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">18</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">22</td>
<td style="text-align: left;">4</td>
<td style="text-align: left;">21</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">58.0</td>
<td style="text-align: left;">53.6</td>
<td style="text-align: left;">-4.4</td>
<td style="text-align: left;">55.6</td>
<td style="text-align: left;">-2.4</td>
<td style="text-align: left;">54.8</td>
<td style="text-align: left;">-3.2</td>
<td style="text-align: left;">57.6</td>
<td style="text-align: left;">-0.4</td>
<td style="text-align: left;">57.0</td>
<td style="text-align: left;">-1.0</td>
<td style="text-align: left;">57.3</td>
<td style="text-align: left;">-0.7</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">6119.7</td>
<td style="text-align: left;">6866.5</td>
<td style="text-align: left;">746.8</td>
<td style="text-align: left;">7175.6</td>
<td style="text-align: left;">1055.9</td>
<td style="text-align: left;">6576.7</td>
<td style="text-align: left;">457.0</td>
<td style="text-align: left;">6685.9</td>
<td style="text-align: left;">566.2</td>
<td style="text-align: left;">8147.9</td>
<td style="text-align: left;">2028.2</td>
<td style="text-align: left;">7868.0</td>
<td style="text-align: left;">1748.3</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">(g)</td>
<td style="text-align: left;">4957.8</td>
<td style="text-align: left;">5561.7</td>
<td style="text-align: left;">603.9</td>
<td style="text-align: left;">5812.6</td>
<td style="text-align: left;">854.8</td>
<td style="text-align: left;">5326.7</td>
<td style="text-align: left;">368.9</td>
<td style="text-align: left;">5412.5</td>
<td style="text-align: left;">454.7</td>
<td style="text-align: left;">6606.5</td>
<td style="text-align: left;">1648.7</td>
<td style="text-align: left;">6380.0</td>
<td style="text-align: left;">1422.2</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">(min)</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;">21.6</td>
<td style="text-align: left;">21.6</td>
<td style="text-align: left;">6.2</td>
<td style="text-align: left;">6.2</td>
<td style="text-align: left;">24.0</td>
<td style="text-align: left;">24.0</td>
<td style="text-align: left;">2.8</td>
<td style="text-align: left;">2.8</td>
<td style="text-align: left;">3.5</td>
<td style="text-align: left;">3.5</td>
<td style="text-align: left;">3.2</td>
<td style="text-align: left;">3.2</td>
<td style="text-align: left;"></td>
</tr>
</tbody>
</table>

</div>

**Disruption in the FRT system.** In single-vehicle attack scenarios, disruptions are evident. In the F1 instance, S4 produces the heaviest impact, with increases of 78.4 min in travel time, 54.5 km in distance, 758.2 MJ in energy consumption, and 614.3 g in CO$`_2`$ emissions. The F2 instance shows different patterns, where S2 adds 97.1 min and 67.5 km, also requiring an additional vehicle. Across all cases, average occupancy declines, with the largest drop (–4.9%) occurring in S2 and S4, indicating greater passenger dissatisfaction. These findings highlight that mitigation strategies involving rerouting and additional vehicles can reduce disruption severity, but only at the cost of increased operational and environmental burdens. In multi-vehicle attack scenarios, impacts escalate sharply. In the F1 instance, both cases extend travel times by 137.9 and 113.3 min, respectively, while in F2 the increases are even higher (266.4 and 298.2 min). Energy consumption and CO$`_2`$ emissions also surge, and additional fleet deployment becomes unavoidable. Even with mitigation, severity remains high, confirming the vulnerability of fixed-route operations.

**Disruption in the DRT system.** For single-vehicle attacks, the dispersed-demand instance ($`D_R`$) shows the largest impact in S2 (163.5 min, 81.7 km, 1185 MJ), while S1 and S3 also prolong travel times and reduce occupancy (–4.4% and –3.2%). In contrast, S4 applies en-route rerouting, limiting impacts to 84.3 min without requiring extra vehicles, demonstrating greater adaptability than FRT. The aggregated-demand instance ($`D_C`$) follows the same pattern but with smaller increases, reflecting lower passenger exposure. In multi-vehicle scenarios, the operational burden increases further. In the $`D_R`$ instance, M1 produces increases of 735.4 min in travel time and 5113 MJ in energy consumption, while M2 reduces the impact to 589.0 min and 3482 MJ due to en-route mitigation. The $`D_C`$ instance again performs better, with increases of 300 min and 2028 MJ in the M1 scenario, dropping to 258 min and 1748 MJ in the M2 scenario. These results show that mitigation helps contain, but does not eliminate, systemic disruption.

**Comparison of both systems.** FRT exhibits larger increases in travel time, distance, energy use, and CO$`_2`$ emissions, driven by rigid routes and greater reliance on additional vehicles. DRT, although still vulnerable, demonstrates stronger resilience through adaptive rerouting, particularly in S4 and M2 scenarios. Nonetheless, once multiple vehicles are compromised, both systems suffer severe efficiency and sustainability losses, underscoring the need for proactive planning and robust mitigation strategies.

## Impacts on Service Level

This section explores the impact of attacks on the service quality for FRT and DRT systems. Tables <a href="#tab_9" data-reference-type="ref" data-reference="tab_9">9</a> and <a href="#tab_10" data-reference-type="ref" data-reference="tab_10">10</a> report the service disruptions for both FRT and DRT systems. The reported metrics include average waiting time (Avg.w), average schedule deviation (Avg.d), average comfort level (Avg.c), average transfer time (Avg.t), number of served passengers ($`N_P`$), the average fare (Avg.f) and average recovery time (Avg.r). Diff. denotes the deviation from the baseline scenario.

<div class="center">

<table id="tab_9">
<caption>Impacts on service levels of FRT systems.</caption>
<tbody>
<tr>
<td rowspan="2" style="text-align: left;"></td>
<td rowspan="2" style="text-align: left;">Metric</td>
<td rowspan="2" style="text-align: left;">Baseline</td>
<td colspan="2" style="text-align: center;">S1</td>
<td colspan="2" style="text-align: center;">S2</td>
<td colspan="2" style="text-align: center;">S3</td>
<td colspan="2" style="text-align: center;">S4</td>
<td colspan="2" style="text-align: center;">M1</td>
<td colspan="2" style="text-align: center;">M2</td>
</tr>
<tr>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
</tr>
<tr>
<td rowspan="10" style="text-align: left;">F1</td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">4.88</td>
<td style="text-align: left;">5.12</td>
<td style="text-align: left;">0.24</td>
<td style="text-align: left;">5.43</td>
<td style="text-align: left;">0.55</td>
<td style="text-align: left;">4.90</td>
<td style="text-align: left;">0.02</td>
<td style="text-align: left;">4.94</td>
<td style="text-align: left;">0.06</td>
<td style="text-align: left;">5.10</td>
<td style="text-align: left;">0.22</td>
<td style="text-align: left;">5.12</td>
<td style="text-align: left;">0.24</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">3.50</td>
<td style="text-align: left;">3.64</td>
<td style="text-align: left;">0.14</td>
<td style="text-align: left;">4.35</td>
<td style="text-align: left;">0.85</td>
<td style="text-align: left;">3.68</td>
<td style="text-align: left;">0.18</td>
<td style="text-align: left;">4.53</td>
<td style="text-align: left;">1.03</td>
<td style="text-align: left;">4.56</td>
<td style="text-align: left;">1.01</td>
<td style="text-align: left;">4.32</td>
<td style="text-align: left;">0.82</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;">0.75</td>
<td style="text-align: left;">0.76</td>
<td style="text-align: left;">0.01</td>
<td style="text-align: left;">0.74</td>
<td style="text-align: left;">-0.01</td>
<td style="text-align: left;">0.75</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">0.74</td>
<td style="text-align: left;">-0.01</td>
<td style="text-align: left;">0.74</td>
<td style="text-align: left;">-0.01</td>
<td style="text-align: left;">0.75</td>
<td style="text-align: left;">–</td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">5.98</td>
<td style="text-align: left;">3.35</td>
<td style="text-align: left;">-2.63</td>
<td style="text-align: left;">4.57</td>
<td style="text-align: left;">-1.41</td>
<td style="text-align: left;">4.70</td>
<td style="text-align: left;">-1.27</td>
<td style="text-align: left;">5.26</td>
<td style="text-align: left;">-0.72</td>
<td style="text-align: left;">5.35</td>
<td style="text-align: left;">-0.63</td>
<td style="text-align: left;">5.10</td>
<td style="text-align: left;">-0.88</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">364</td>
<td style="text-align: left;">286</td>
<td style="text-align: left;">-78</td>
<td style="text-align: left;">293</td>
<td style="text-align: left;">-71</td>
<td style="text-align: left;">301</td>
<td style="text-align: left;">-63</td>
<td style="text-align: left;">309</td>
<td style="text-align: left;">-55</td>
<td style="text-align: left;">288</td>
<td style="text-align: left;">-76</td>
<td style="text-align: left;">278</td>
<td style="text-align: left;">-86</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">()</td>
<td style="text-align: left;">2.01</td>
<td style="text-align: left;">2.01</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">2.04</td>
<td style="text-align: left;">0.03</td>
<td style="text-align: left;">2.02</td>
<td style="text-align: left;">0.01</td>
<td style="text-align: left;">2.02</td>
<td style="text-align: left;">0.01</td>
<td style="text-align: left;">2.02</td>
<td style="text-align: left;">0.01</td>
<td style="text-align: left;">2.03</td>
<td style="text-align: left;">0.02</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">(min)</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></td>
<td style="text-align: left;">4.75</td>
<td style="text-align: left;">4.75</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></td>
<td style="text-align: left;">6.69</td>
<td style="text-align: left;">6.69</td>
<td style="text-align: left;">5.35</td>
<td style="text-align: left;">5.35</td>
<td style="text-align: left;">6.02</td>
<td style="text-align: left;">6.02</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td rowspan="10" style="text-align: left;">F2</td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">3.80</td>
<td style="text-align: left;">3.96</td>
<td style="text-align: left;">0.16</td>
<td style="text-align: left;">4.19</td>
<td style="text-align: left;">0.39</td>
<td style="text-align: left;">3.85</td>
<td style="text-align: left;">0.05</td>
<td style="text-align: left;">3.98</td>
<td style="text-align: left;">0.18</td>
<td style="text-align: left;">4.12</td>
<td style="text-align: left;">0.32</td>
<td style="text-align: left;">4.03</td>
<td style="text-align: left;">0.23</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">3.50</td>
<td style="text-align: left;">3.66</td>
<td style="text-align: left;">0.16</td>
<td style="text-align: left;">4.12</td>
<td style="text-align: left;">0.62</td>
<td style="text-align: left;">3.63</td>
<td style="text-align: left;">0.13</td>
<td style="text-align: left;">4.28</td>
<td style="text-align: left;">0.78</td>
<td style="text-align: left;">4.35</td>
<td style="text-align: left;">0.85</td>
<td style="text-align: left;">4.10</td>
<td style="text-align: left;">0.60</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;">0.75</td>
<td style="text-align: left;">0.76</td>
<td style="text-align: left;">0.01</td>
<td style="text-align: left;">0.74</td>
<td style="text-align: left;">-0.01</td>
<td style="text-align: left;">0.75</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">0.74</td>
<td style="text-align: left;">-0.01</td>
<td style="text-align: left;">0.74</td>
<td style="text-align: left;">-0.01</td>
<td style="text-align: left;">0.75</td>
<td style="text-align: left;">–</td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">5.98</td>
<td style="text-align: left;">5.32</td>
<td style="text-align: left;">-0.66</td>
<td style="text-align: left;">5.21</td>
<td style="text-align: left;">-0.77</td>
<td style="text-align: left;">5.27</td>
<td style="text-align: left;">-0.71</td>
<td style="text-align: left;">5.10</td>
<td style="text-align: left;">-0.88</td>
<td style="text-align: left;">5.15</td>
<td style="text-align: left;">-0.83</td>
<td style="text-align: left;">5.18</td>
<td style="text-align: left;">-0.80</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">1253</td>
<td style="text-align: left;">1104</td>
<td style="text-align: left;">-149</td>
<td style="text-align: left;">1193</td>
<td style="text-align: left;">-60</td>
<td style="text-align: left;">1108</td>
<td style="text-align: left;">-145</td>
<td style="text-align: left;">1185</td>
<td style="text-align: left;">-68</td>
<td style="text-align: left;">1052</td>
<td style="text-align: left;">-201</td>
<td style="text-align: left;">1089</td>
<td style="text-align: left;">-164</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">()</td>
<td style="text-align: left;">2.01</td>
<td style="text-align: left;">2.01</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">2.03</td>
<td style="text-align: left;">0.02</td>
<td style="text-align: left;">2.02</td>
<td style="text-align: left;">0.01</td>
<td style="text-align: left;">2.02</td>
<td style="text-align: left;">0.01</td>
<td style="text-align: left;">2.01</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">2.02</td>
<td style="text-align: left;">0.01</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">(min)</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></td>
<td style="text-align: left;">3.75</td>
<td style="text-align: left;">3.75</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></td>
<td style="text-align: left;">7.89</td>
<td style="text-align: left;">7.89</td>
<td style="text-align: left;">8.14</td>
<td style="text-align: left;">8.14</td>
<td style="text-align: left;">6.21</td>
<td style="text-align: left;">6.21</td>
<td style="text-align: left;"></td>
</tr>
</tbody>
</table>

</div>

<div class="center">

<table id="tab_10">
<caption>Impacts on service levels of DRT systems.</caption>
<tbody>
<tr>
<td rowspan="2" style="text-align: left;"></td>
<td rowspan="2" style="text-align: left;">Metric</td>
<td rowspan="2" style="text-align: left;">Baseline</td>
<td colspan="2" style="text-align: center;">S1</td>
<td colspan="2" style="text-align: center;">S2</td>
<td colspan="2" style="text-align: center;">S3</td>
<td colspan="2" style="text-align: center;">S4</td>
<td colspan="2" style="text-align: center;">M1</td>
<td colspan="2" style="text-align: center;">M2</td>
</tr>
<tr>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
</tr>
<tr>
<td rowspan="8" style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>D</mi><mi>R</mi></msub><annotation encoding="application/x-tex">D_R</annotation></semantics></math></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">3.50</td>
<td style="text-align: left;">3.95</td>
<td style="text-align: left;">0.45</td>
<td style="text-align: left;">4.62</td>
<td style="text-align: left;">1.12</td>
<td style="text-align: left;">3.88</td>
<td style="text-align: left;">0.38</td>
<td style="text-align: left;">4.10</td>
<td style="text-align: left;">0.60</td>
<td style="text-align: left;">5.95</td>
<td style="text-align: left;">2.45</td>
<td style="text-align: left;">5.10</td>
<td style="text-align: left;">1.60</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">7.40</td>
<td style="text-align: left;">8.00</td>
<td style="text-align: left;">0.60</td>
<td style="text-align: left;">7.85</td>
<td style="text-align: left;">0.45</td>
<td style="text-align: left;">7.70</td>
<td style="text-align: left;">0.30</td>
<td style="text-align: left;">7.92</td>
<td style="text-align: left;">0.52</td>
<td style="text-align: left;">9.25</td>
<td style="text-align: left;">1.85</td>
<td style="text-align: left;">8.60</td>
<td style="text-align: left;">1.20</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;">0.54</td>
<td style="text-align: left;">0.58</td>
<td style="text-align: left;">0.04</td>
<td style="text-align: left;">0.56</td>
<td style="text-align: left;">0.02</td>
<td style="text-align: left;">0.57</td>
<td style="text-align: left;">0.03</td>
<td style="text-align: left;">0.56</td>
<td style="text-align: left;">0.02</td>
<td style="text-align: left;">0.61</td>
<td style="text-align: left;">0.07</td>
<td style="text-align: left;">0.59</td>
<td style="text-align: left;">0.05</td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">400</td>
<td style="text-align: left;">368</td>
<td style="text-align: left;">-32</td>
<td style="text-align: left;">398</td>
<td style="text-align: left;">-2</td>
<td style="text-align: left;">372</td>
<td style="text-align: left;">-28</td>
<td style="text-align: left;">399</td>
<td style="text-align: left;">-1</td>
<td style="text-align: left;">350</td>
<td style="text-align: left;">-50</td>
<td style="text-align: left;">362</td>
<td style="text-align: left;">-38</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">()</td>
<td style="text-align: left;">10.30</td>
<td style="text-align: left;">10.05</td>
<td style="text-align: left;">-0.25</td>
<td style="text-align: left;">10.28</td>
<td style="text-align: left;">-0.02</td>
<td style="text-align: left;">10.00</td>
<td style="text-align: left;">-0.30</td>
<td style="text-align: left;">10.18</td>
<td style="text-align: left;">-0.12</td>
<td style="text-align: left;">10.25</td>
<td style="text-align: left;">-0.05</td>
<td style="text-align: left;">10.30</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">(min)</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></td>
<td style="text-align: left;">11.2</td>
<td style="text-align: left;">11.2</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></td>
<td style="text-align: left;">10.7</td>
<td style="text-align: left;">10.7</td>
<td style="text-align: left;">18.5</td>
<td style="text-align: left;">18.5</td>
<td style="text-align: left;">15.2</td>
<td style="text-align: left;">15.2</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td rowspan="8" style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>D</mi><mi>C</mi></msub><annotation encoding="application/x-tex">D_C</annotation></semantics></math></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">3.62</td>
<td style="text-align: left;">3.82</td>
<td style="text-align: left;">0.20</td>
<td style="text-align: left;">4.30</td>
<td style="text-align: left;">0.68</td>
<td style="text-align: left;">3.75</td>
<td style="text-align: left;">0.13</td>
<td style="text-align: left;">3.95</td>
<td style="text-align: left;">0.33</td>
<td style="text-align: left;">5.10</td>
<td style="text-align: left;">1.48</td>
<td style="text-align: left;">4.55</td>
<td style="text-align: left;">0.93</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">7.52</td>
<td style="text-align: left;">7.85</td>
<td style="text-align: left;">0.33</td>
<td style="text-align: left;">7.70</td>
<td style="text-align: left;">0.18</td>
<td style="text-align: left;">7.60</td>
<td style="text-align: left;">0.08</td>
<td style="text-align: left;">7.80</td>
<td style="text-align: left;">0.28</td>
<td style="text-align: left;">8.70</td>
<td style="text-align: left;">1.18</td>
<td style="text-align: left;">8.05</td>
<td style="text-align: left;">0.53</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;">0.55</td>
<td style="text-align: left;">0.57</td>
<td style="text-align: left;">0.02</td>
<td style="text-align: left;">0.55</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">0.56</td>
<td style="text-align: left;">0.01</td>
<td style="text-align: left;">0.55</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">0.59</td>
<td style="text-align: left;">0.04</td>
<td style="text-align: left;">0.57</td>
<td style="text-align: left;">0.02</td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">420</td>
<td style="text-align: left;">396</td>
<td style="text-align: left;">-24</td>
<td style="text-align: left;">420</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">398</td>
<td style="text-align: left;">-22</td>
<td style="text-align: left;">420</td>
<td style="text-align: left;">–</td>
<td style="text-align: left;">380</td>
<td style="text-align: left;">-40</td>
<td style="text-align: left;">390</td>
<td style="text-align: left;">-30</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">()</td>
<td style="text-align: left;">10.42</td>
<td style="text-align: left;">10.15</td>
<td style="text-align: left;">-0.27</td>
<td style="text-align: left;">10.30</td>
<td style="text-align: left;">-0.12</td>
<td style="text-align: left;">10.08</td>
<td style="text-align: left;">-0.34</td>
<td style="text-align: left;">10.19</td>
<td style="text-align: left;">-0.23</td>
<td style="text-align: left;">10.40</td>
<td style="text-align: left;">-0.02</td>
<td style="text-align: left;">10.32</td>
<td style="text-align: left;">-0.10</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">(min)</td>
<td style="text-align: left;">0</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></td>
<td style="text-align: left;">10.8</td>
<td style="text-align: left;">10.8</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>∞</mi><annotation encoding="application/x-tex">\infty</annotation></semantics></math></td>
<td style="text-align: left;">10.5</td>
<td style="text-align: left;">10.5</td>
<td style="text-align: left;">14.5</td>
<td style="text-align: left;">14.5</td>
<td style="text-align: left;">12.5</td>
<td style="text-align: left;">12.5</td>
<td style="text-align: left;"></td>
</tr>
</tbody>
</table>

</div>

**Impact on FRT service.** For FRT, the average waiting time increases in all scenarios, with the largest rise in S2 (0.55 min), highlighting the delays caused by rerouting and additional vehicle deployment during mitigation. Although these increases may appear small at the individual level, they accumulate into significant passenger dissatisfaction when hundreds of passengers are considered. Schedule deviation also increases in most cases, especially in S4 with a 1.03 min increase, showing that mitigation routes, while effective in maintaining service, compromise reliability. Comfort levels show slight reductions in S2 and S4, reflecting the lower occupancy levels when vehicles cannot absorb rerouted passengers. Transfer times demonstrate a different trend: they are sharply reduced in S1 (by 2.63 min), as many passengers become unserved and exit the system. This effect is consistent with the reduced passenger numbers in S1 and S3. Fares remain largely stable, but show a small difference in S2 and S4, indicating potential passenger loss. Recovery times are finite only when mitigation is applied (4.75 min in S2 and 6.69 min in S4), confirming that intervention enables partial restoration, whereas no recovery is observed in non-mitigated cases (S1 and S3). In multi-vehicle scenarios, both waiting and deviation increase further, with M1 showing longer recovery times (8.14 min) and higher passenger losses compared to single attacks. This indicates that large-scale disruptions amplify reliability issues, even when mitigation is attempted.

**Impact on DRT service.** For DRT, waiting times also increase under disruption, with S2 recording the largest rise (1.12 min). This is consistent with the operational finding that mitigation adds routing complexity, slightly delaying pickups. Schedule deviation rises across scenarios, peaking at 0.60 min in S1, but overall the changes remain more moderate compared to FRT, demonstrating DRT’s flexibility in adapting routes dynamically. Comfort levels increase in all cases, especially in M1 and M2, where redistributed passengers decrease onboard load and improve overall comfort perception. Passenger numbers decrease significantly in S1 and S3 due to the absence of mitigation, but S2 and S4 maintain nearly full service, showing that rerouting and vehicle reallocation can effectively shift unserved passengers into the system, even if at a lower satisfaction level. Average fares fluctuate only slightly, with minor decreases in S1 and S3 hinting at fare adjustments to compensate for poor service. Recovery times again provide a clear distinction: they are observed in S2 (11.2 min) and S4 (10.7 min), but remain infinite in S1 and S3. In multi-vehicle attacks, recovery becomes more challenging, with M1 showing the longest recovery (18.5 min), underlining the higher coordination burden required when multiple vehicles are compromised simultaneously.

In summary, both systems suffer from increased waiting times, deviations, and reduced comfort during cyberattacks. FRT is more sensitive to schedule deviations and transfer disruptions, as its fixed routes offer limited flexibility under attack. DRT, on the other hand, shows stronger adaptability, especially in mitigation scenarios, where it retains most passengers and limits waiting time increases. However, in multi-vehicle disruptions (M1 and M2), both systems face amplified losses in metrics, confirming that large-scale coordinated attacks present a much greater challenge than single-vehicle disruptions. Mitigation therefore plays a key role in maintaining user trust and sustaining the resilience of future transit systems.

## Importance of Mitigation Strategies

Table <a href="#tab_11" data-reference-type="ref" data-reference="tab_11">11</a> provides a detailed comparison of operational-related metrics for F1 and $`D_R`$ instances. For each attack scenario (S1–S4), the column Value reports the metric under the corresponding scenarios, while Diff. indicates the percentage change relative to the baseline (i.e., without mitigation). The metrics include total cost ($`C_T`$), total travel time ($`TT`$), travel distance ($`Dist`$), number of served passengers ($`N_P`$), average load occupancy (Avg.l), carbon emissions ($`CO_2`$), and react time ($`RT`$). Figures <a href="#fig.6" data-reference-type="ref" data-reference="fig.6">4</a>-<a href="#fig.7" data-reference-type="ref" data-reference="fig.7">5</a> present the waiting time and deviation of all passengers, these two metrics may influence passengers’ travel behaviors.

<div class="center">

<table id="tab_11">
<caption>Importance of mitigation strategies.</caption>
<tbody>
<tr>
<td style="text-align: left;">Instance</td>
<td style="text-align: left;">Important</td>
<td style="text-align: left;">S1</td>
<td colspan="2" style="text-align: center;">S2</td>
<td style="text-align: left;">S3</td>
<td colspan="2" style="text-align: center;">S4</td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;">metric</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Value</td>
<td style="text-align: left;">Diff.</td>
</tr>
<tr>
<td rowspan="7" style="text-align: left;">F1</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>C</mi><mi>T</mi></msub><annotation encoding="application/x-tex">C_T</annotation></semantics></math>()</td>
<td style="text-align: left;">2898.4</td>
<td style="text-align: left;">3066.2</td>
<td style="text-align: left;">5.8%</td>
<td style="text-align: left;">2804.1</td>
<td style="text-align: left;">2948.2</td>
<td style="text-align: left;">5.1%</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>T</mi><mi>T</mi></mrow><annotation encoding="application/x-tex">TT</annotation></semantics></math>(min)</td>
<td style="text-align: left;">268.9</td>
<td style="text-align: left;">294.5</td>
<td style="text-align: left;">9.5%</td>
<td style="text-align: left;">277.8</td>
<td style="text-align: left;">298.0</td>
<td style="text-align: left;">7.3%</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>D</mi><mi>i</mi><mi>s</mi><mi>t</mi></mrow><annotation encoding="application/x-tex">Dist</annotation></semantics></math>(km)</td>
<td style="text-align: left;">186.8</td>
<td style="text-align: left;">204.8</td>
<td style="text-align: left;">9.6%</td>
<td style="text-align: left;">193.2</td>
<td style="text-align: left;">207.2</td>
<td style="text-align: left;">7.2%</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>N</mi><mi>P</mi></msub><annotation encoding="application/x-tex">N_P</annotation></semantics></math>(per)</td>
<td style="text-align: left;">286</td>
<td style="text-align: left;">293</td>
<td style="text-align: left;">2.4%</td>
<td style="text-align: left;">301</td>
<td style="text-align: left;">309</td>
<td style="text-align: left;">2.7%</td>
</tr>
<tr>
<td style="text-align: left;">Avg.l</td>
<td style="text-align: left;">31.8%</td>
<td style="text-align: left;">28.9%</td>
<td style="text-align: left;">-9.1%</td>
<td style="text-align: left;">32.1%</td>
<td style="text-align: left;">28.9%</td>
<td style="text-align: left;">-10.0%</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>C</mi><msub><mi>O</mi><mn>2</mn></msub></mrow><annotation encoding="application/x-tex">CO_2</annotation></semantics></math>(g)</td>
<td style="text-align: left;">2231.4</td>
<td style="text-align: left;">2354.6</td>
<td style="text-align: left;">5.5%</td>
<td style="text-align: left;">2231.4</td>
<td style="text-align: left;">2382.2</td>
<td style="text-align: left;">6.8%</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>R</mi><mi>T</mi></mrow><annotation encoding="application/x-tex">RT</annotation></semantics></math>(min)</td>
<td style="text-align: left;">25.0</td>
<td style="text-align: left;">4.4</td>
<td style="text-align: left;">-82.4%</td>
<td style="text-align: left;">10.3</td>
<td style="text-align: left;">5.6</td>
<td style="text-align: left;">-45.6%</td>
</tr>
<tr>
<td rowspan="7" style="text-align: left;">F2</td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>C</mi><mi>T</mi></msub><annotation encoding="application/x-tex">C_T</annotation></semantics></math>()</td>
<td style="text-align: left;">5346.5</td>
<td style="text-align: left;">5613.8</td>
<td style="text-align: left;">5.0%</td>
<td style="text-align: left;">5298.4</td>
<td style="text-align: left;">5510.3</td>
<td style="text-align: left;">4.0%</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>T</mi><mi>T</mi></mrow><annotation encoding="application/x-tex">TT</annotation></semantics></math>(min)</td>
<td style="text-align: left;">609.2</td>
<td style="text-align: left;">658.5</td>
<td style="text-align: left;">8.1%</td>
<td style="text-align: left;">603.6</td>
<td style="text-align: left;">631.8</td>
<td style="text-align: left;">4.7%</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>D</mi><mi>i</mi><mi>s</mi><mi>t</mi></mrow><annotation encoding="application/x-tex">Dist</annotation></semantics></math>(km)</td>
<td style="text-align: left;">423.6</td>
<td style="text-align: left;">457.9</td>
<td style="text-align: left;">8.1%</td>
<td style="text-align: left;">419.7</td>
<td style="text-align: left;">439.3</td>
<td style="text-align: left;">4.7%</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>N</mi><mi>P</mi></msub><annotation encoding="application/x-tex">N_P</annotation></semantics></math>(per)</td>
<td style="text-align: left;">1104</td>
<td style="text-align: left;">1193</td>
<td style="text-align: left;">8.1%</td>
<td style="text-align: left;">1108</td>
<td style="text-align: left;">1185</td>
<td style="text-align: left;">6.9%</td>
</tr>
<tr>
<td style="text-align: left;">Avg.l</td>
<td style="text-align: left;">69.9%</td>
<td style="text-align: left;">71.1%</td>
<td style="text-align: left;">1.7%</td>
<td style="text-align: left;">68.9%</td>
<td style="text-align: left;">70.3%</td>
<td style="text-align: left;">2.0%</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>C</mi><msub><mi>O</mi><mn>2</mn></msub></mrow><annotation encoding="application/x-tex">CO_2</annotation></semantics></math>(g)</td>
<td style="text-align: left;">4870.1</td>
<td style="text-align: left;">5288.7</td>
<td style="text-align: left;">8.6%</td>
<td style="text-align: left;">4825.3</td>
<td style="text-align: left;">5031.7</td>
<td style="text-align: left;">4.3%</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>R</mi><mi>T</mi></mrow><annotation encoding="application/x-tex">RT</annotation></semantics></math>(min)</td>
<td style="text-align: left;">31.0</td>
<td style="text-align: left;">5.4</td>
<td style="text-align: left;">-82.6%</td>
<td style="text-align: left;">9.3</td>
<td style="text-align: left;">1.4</td>
<td style="text-align: left;">-84.9%</td>
</tr>
<tr>
<td rowspan="7" style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>D</mi><mi>R</mi></msub><annotation encoding="application/x-tex">D_R</annotation></semantics></math></td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>C</mi><mi>T</mi></msub><annotation encoding="application/x-tex">C_T</annotation></semantics></math>()</td>
<td style="text-align: left;">4899.7</td>
<td style="text-align: left;">4419.0</td>
<td style="text-align: left;">-9.8%</td>
<td style="text-align: left;">4715.9</td>
<td style="text-align: left;">4119.5</td>
<td style="text-align: left;">-12.6%</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>T</mi><mi>T</mi></mrow><annotation encoding="application/x-tex">TT</annotation></semantics></math>(min)</td>
<td style="text-align: left;">1115.5</td>
<td style="text-align: left;">1166.9</td>
<td style="text-align: left;">4.6%</td>
<td style="text-align: left;">1071.2</td>
<td style="text-align: left;">1087.7</td>
<td style="text-align: left;">1.5%</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>D</mi><mi>i</mi><mi>s</mi><mi>t</mi></mrow><annotation encoding="application/x-tex">Dist</annotation></semantics></math>(km)</td>
<td style="text-align: left;">531.5</td>
<td style="text-align: left;">555.8</td>
<td style="text-align: left;">4.6%</td>
<td style="text-align: left;">509.4</td>
<td style="text-align: left;">517.6</td>
<td style="text-align: left;">1.6%</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>N</mi><mi>P</mi></msub><annotation encoding="application/x-tex">N_P</annotation></semantics></math>(per)</td>
<td style="text-align: left;">368</td>
<td style="text-align: left;">398</td>
<td style="text-align: left;">8.2%</td>
<td style="text-align: left;">372</td>
<td style="text-align: left;">399</td>
<td style="text-align: left;">7.3%</td>
</tr>
<tr>
<td style="text-align: left;">Avg.l</td>
<td style="text-align: left;">53.6%</td>
<td style="text-align: left;">55.6%</td>
<td style="text-align: left;">3.7%</td>
<td style="text-align: left;">54.8%</td>
<td style="text-align: left;">57.6%</td>
<td style="text-align: left;">5.1%</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>C</mi><msub><mi>O</mi><mn>2</mn></msub></mrow><annotation encoding="application/x-tex">CO_2</annotation></semantics></math>(g)</td>
<td style="text-align: left;">6337.2</td>
<td style="text-align: left;">6638.8</td>
<td style="text-align: left;">4.8%</td>
<td style="text-align: left;">6118.0</td>
<td style="text-align: left;">6212.7</td>
<td style="text-align: left;">1.5%</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>R</mi><mi>T</mi></mrow><annotation encoding="application/x-tex">RT</annotation></semantics></math>(min)</td>
<td style="text-align: left;">32.7</td>
<td style="text-align: left;">8.2</td>
<td style="text-align: left;">-74.9%</td>
<td style="text-align: left;">25.0</td>
<td style="text-align: left;">2.6</td>
<td style="text-align: left;">-89.6%</td>
</tr>
<tr>
<td rowspan="7" style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>D</mi><mi>C</mi></msub><annotation encoding="application/x-tex">D_C</annotation></semantics></math></td>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>C</mi><mi>T</mi></msub><annotation encoding="application/x-tex">C_T</annotation></semantics></math>()</td>
<td style="text-align: left;">4604.9</td>
<td style="text-align: left;">4252.9</td>
<td style="text-align: left;">-7.6%</td>
<td style="text-align: left;">4472.7</td>
<td style="text-align: left;">3989.8</td>
<td style="text-align: left;">-10.8%</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>T</mi><mi>T</mi></mrow><annotation encoding="application/x-tex">TT</annotation></semantics></math>(min)</td>
<td style="text-align: left;">1060.0</td>
<td style="text-align: left;">1108.3</td>
<td style="text-align: left;">4.6%</td>
<td style="text-align: left;">1018.1</td>
<td style="text-align: left;">1032.6</td>
<td style="text-align: left;">1.4%</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>D</mi><mi>i</mi><mi>s</mi><mi>t</mi></mrow><annotation encoding="application/x-tex">Dist</annotation></semantics></math>(km)</td>
<td style="text-align: left;">505.0</td>
<td style="text-align: left;">527.4</td>
<td style="text-align: left;">4.4%</td>
<td style="text-align: left;">483.6</td>
<td style="text-align: left;">491.3</td>
<td style="text-align: left;">1.6%</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>N</mi><mi>P</mi></msub><annotation encoding="application/x-tex">N_P</annotation></semantics></math>(per)</td>
<td style="text-align: left;">396</td>
<td style="text-align: left;">420</td>
<td style="text-align: left;">6.1%</td>
<td style="text-align: left;">398</td>
<td style="text-align: left;">420</td>
<td style="text-align: left;">5.5%</td>
</tr>
<tr>
<td style="text-align: left;">Avg.l</td>
<td style="text-align: left;">53.6%</td>
<td style="text-align: left;">55.6%</td>
<td style="text-align: left;">3.7%</td>
<td style="text-align: left;">54.8%</td>
<td style="text-align: left;">57.6%</td>
<td style="text-align: left;">5.1%</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>C</mi><msub><mi>O</mi><mn>2</mn></msub></mrow><annotation encoding="application/x-tex">CO_2</annotation></semantics></math>(g)</td>
<td style="text-align: left;">5561.7</td>
<td style="text-align: left;">5812.6</td>
<td style="text-align: left;">4.5%</td>
<td style="text-align: left;">5326.7</td>
<td style="text-align: left;">5412.5</td>
<td style="text-align: left;">1.6%</td>
</tr>
<tr>
<td style="text-align: left;"><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>R</mi><mi>T</mi></mrow><annotation encoding="application/x-tex">RT</annotation></semantics></math>(min)</td>
<td style="text-align: left;">21.6</td>
<td style="text-align: left;">6.2</td>
<td style="text-align: left;">-71.3%</td>
<td style="text-align: left;">24.0</td>
<td style="text-align: left;">2.8</td>
<td style="text-align: left;">-88.3%</td>
</tr>
</tbody>
</table>

</div>

<figure id="fig.6" data-latex-placement="ht">
<embed src="figures/Waiting.eps" style="width:90.0%" />
<figcaption>Impacts of mitigation on passenger waiting time for all passengers in both FRT (where (a) and (b) are F1 and F2 instances) and DRT (where (c) and (d) are <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>D</mi><mi>R</mi></msub><annotation encoding="application/x-tex">D_R</annotation></semantics></math> and <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>D</mi><mi>C</mi></msub><annotation encoding="application/x-tex">D_C</annotation></semantics></math> instances) systems.</figcaption>
</figure>

**Mitigation impact in FRT system.** The transitions from S1 to S2 and from S3 to S4 show that mitigation substantially improves system responsiveness, with react times reduced by more than 80% and the number of served passengers increasing by 8.1%. Vehicle occupancy also rises in F2, reflecting better utilization. However, these improvements come at the cost of higher operational burdens: total costs increase by 4-6%, while travel time, distance, and emissions all rise. Figure <a href="#fig.6" data-reference-type="ref" data-reference="fig.6">4</a> further indicates that mitigation leads to longer and more variable waiting times and deviations compared to non-mitigated cases, suggesting that route adjustments and detours introduce additional service variability. In short, FRT benefits from mitigation in terms of resilience, but at the expense of efficiency and passenger reliability.

**Mitigation impact in DRT system.** By contrast, DRT shows notable cost reductions with mitigation, with operational costs falling by 8-13%. This outcome reflects the efficiency of en-route rerouting, which reallocates vehicles to accommodate unserved passengers with less reliance on additional resources. Travel times, distances, and emissions increase slightly (around 1-5%), but remain controlled compared to FRT. Nevertheless, Figure <a href="#fig.7" data-reference-type="ref" data-reference="fig.7">5</a> shows that mitigation introduces wider spreads in waiting times and schedule deviations, with higher medians than non-mitigated cases. This indicates that, although DRT can maintain service coverage more efficiently, the variability of passenger experience becomes larger under mitigation.

Overall, both systems benefit from mitigation strategies, but in different ways. FRT achieves higher passenger coverage and system resilience, though at higher operational and environmental costs and with less predictable service times. DRT, in contrast, leverages its flexibility to reduce costs and maintain service levels more efficiently, but passengers experience greater variability in waiting and arrival times. These results suggest that mitigation design should balance system-level efficiency with passenger-level service reliability, depending on the operational priorities of each system.

<figure id="fig.7" data-latex-placement="ht">
<embed src="figures/Deviation.eps" style="width:90.0%" />
<figcaption>Impacts of mitigation strategies on service deviation for all passengers in both FRT (where (a) and (b) are F1 and F2 instances) and DRT (where (c) and (d) are <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>D</mi><mi>R</mi></msub><annotation encoding="application/x-tex">D_R</annotation></semantics></math> and <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>D</mi><mi>C</mi></msub><annotation encoding="application/x-tex">D_C</annotation></semantics></math> instances) systems.</figcaption>
</figure>

# Limitations and Discussion

This study proposes an analytical framework to evaluate the impacts of cyberattacks on CAV-based FRT and DRT systems and the effectiveness of mitigation strategies. The framework quantifies operational, financial, and service-level outcomes and supports resilience analysis under diverse attack scenarios. Although providing a new understanding of this important topic, the approach is not intended for direct deployment in real-time operational environments. Implementing such a system would require additional components, such as continuous data streaming, low-latency anomaly detection algorithms, and automated decision-making systems, which are beyond the scope of this study.

Appendix A summarizes the key modeling assumptions and their potential influence on the results, and the main limitations along with broader considerations related to the applicability of the framework are discussed below.

First, the empirical evaluation is based solely on data from Beijing, which may limit the diversity of operational environments presented in the case study. However, the operational parameters used in the experiments, such as vehicle capacity, fare structures, and service time windows, are configurable rather than city-specific assumptions. These parameters are observed widely across urban public transport systems, indicating that the framework remains broadly applicable beyond the single city. Moreover, the framework’s generalization extends beyond data input, the proposed attack scenarios, severity assessment, and mitigation are conceptually independent of local government structures, regulatory requirements, or autonomous vehicle penetration rates. The framework can be tailored to cities with varying infrastructure availability. In future research, the approach can be configured to integrate multi-city datasets to further explore cross-regional applicability.

Second, the attack scenarios considered mainly result in data manipulation and route deviation. Other cyber threats, such as denial-of-service attacks or coordinated multi-vector intrusions could result in degradation in system performance and are not explicitly modeled. The framework also assumes accurate and timely detection of deceitful CAVs, whereas in practice, detection delays and false positives or negatives can significantly affect mitigation performance. This challenge is compounded by the complexity of real-time anomaly detection, where distinguishing malicious behaviors from benign operational deviations (e.g., congestion or mechanical faults) requires context-aware models that leverage historical and real-time data. Continuous monitoring across large-scale networks introduces substantial computational demands, and detection systems must be resilient to adversarial tactics such as evasion or data poisoning, which were not addressed in this study.

Third, mitigation strategies assume sufficient idle vehicle availability. However, transport agencies often operate under tight fleet and staffing constraints, especially during peak hours or under large-scale disruptions. Implementing the proposed strategies in practice would require coordination between fleet planning, dispatching policies, and real-time decision-support tools. Additional institutional preparation, such as staff training, integration with transit scheduling systems, and data governance protocols, is required before practical implementation.

Finally, the study does not incorporate human factors, such as changes in passenger behavior, safety perceptions, or long-term variations in passenger flow following cyber incidents. Moreover, practical implementation would require organizational readiness, including upgrading legacy control centers, integrating heterogeneous data sources, training dispatchers and operational staff, and establishing clear protocols for responding to detected incidents. Existing bus fleets and control infrastructures may also require modernization to support real-time monitoring and automated mitigation.

These limitations highlight the need for future work to extend the framework to diverse contexts, integrate robust detection mechanisms, and explore socio-technical dimensions of resilience.

# Conclusion

This work addresses the major issue of cyberattacks in CAV-operated FRT and DRT systems, by introducing approaches to measure disruption, defining mitigation strategies, and leveraging real-world data to evaluate the impact and importance of mitigation in a range of scenarios. Considering FRT and DRT systems together allows us to obtain a holistic view of the disruptions that cyberattacks can cause to both rigid and flexible public transport systems, thereby supporting more informed perspectives on mitigation strategies and policies. Our analysis shows that even single-vehicle attacks can seriously disrupt transit operations: passengers experience longer waiting times (FRT: +4.9%) and higher schedule deviations (DRT: +8.4%), undermining service quality and public trust. When multiple vehicles are compromised, these disruptions escalate, amplifying delays and inefficiencies across both systems. These findings highlight that both isolated and coordinated attacks pose substantial risks to the resilience of public transport services.

Mitigation demonstrates significant potential to reduce passenger disruption. The inherent flexibility of DRT makes mitigation particularly effective, with average cost reductions of 10.2% and an average 6.8% increase in served passengers. Noticeable improvements are also observed in FRT, in terms of passenger service levels and vehicle utilization. However, these benefits come at the expense of higher operational costs for service providers, which may eventually be reflected in higher fares for passengers.

The results suggest that cybersecurity should be regarded as a public good, ensuring that the benefits of CAV adoption are not undermined by low trust and reputation risks for transit operators. In this regard, the proposed framework for assessing disruption and classifying attack severity provides a valuable basis to communicate risks in PT systems and to stimulate discussion on prevention and detection of deceitful behaviors. It is imperative that both technical and non-technical measures are implemented to proactively address cyberattacks in PT.

Several avenues for future research remain. First, future work could examine the impacts of cyberattacks on FRT and DRT in the context of wider multimodal transit systems. Second, more sophisticated types of attacks and corresponding mitigation strategies could be investigated. Third, the exploration of roles and impact of humans-in-the-loop in mitigating the impact of cyberattacks can provide valuable insights into hybrid responses. Finally, the proposed approach for assessing and classifying attack severity could be extended to other transportation systems, providing a comprehensive mechanism that supports operators and fosters knowledge exchange across systems.

# Acknowledgements

This work was supported by the National Natural Science Foundation of China \[grant No. 72371021\] and the UKRI Future Leaders Fellowship \[grant No. MR/Z00005X/1\].

<div class="thebibliography">

00

S. Tsigdinos, C. Karolemeas, E. Bakogiannis, A. Nikitas, Introducing autonomous buses into street functional classification systems: An exploratory spatial approach, Case Studies on Transport Policy 9 (2) (2021) 813–822.

R. Guo, W. Guan, M. Vallati, W. Zhang, Modular autonomous electric vehicle scheduling for customized on-demand bus services, IEEE Transactions on Intelligent Transportation Systems (2023).

Q. Tian, Y. H. Lin, D. Z. Wang, Joint scheduling and formation design for modular-vehicle transit service with time-dependent demand, Transportation Research Part C: Emerging Technologies 147 (2023) 103986.

Y. Li, Y. Tu, Q. Fan, C. Dong, W. Wang, Influence of cyber-attacks on longitudinal safety of connected and automated vehicles, Accident Analysis & Prevention 121 (2018) 148–156.

P. Wang, X. Wu, X. He, Modeling and analyzing cyberattack effects on connected automated vehicular platoons, Transportation Research Part C: Emerging Technologies 115 (2020) 102625.

R. Cheng, H. Lyu, Y. Zheng, H. Ge, Modeling and stability analysis of cyberattack effects on heterogeneous intelligent traffic flow, Physica A: Statistical Mechanics and its Applications 604 (2022) 127941.

R. Guo, A. Nikitas, S. Parkinson, M. Vallati, One bus is all it takes: The impact of cyber attacks in customised bus services, in: 2023 IEEE 26th International Conference on Intelligent Transportation Systems (ITSC), 2023, pp. 5784–5789. [](https://doi.org/10.1109/ITSC57777.2023.10422703).

R. T. Khameneh, K. Barker, J. E. Ramirez-Marquez, A hybrid machine learning and simulation framework for modeling and understanding disinformation-induced disruptions in public transit systems, Reliability Engineering & System Safety 255 (2025) 110656.

L. Zhang, M. Xu, S. Wang, Quantifying bus route service disruptions under interdependent cascading failures of a multimodal public transit system based on an improved coupled map lattice model, Reliability Engineering & System Safety 235 (2023) 109250.

Z. Wang, Y. Pei, J. Zhang, Z. Gao, Dynamic vulnerability analysis of multi-modal public transport network using generalized travel costs from a multi-layer perspective, Reliability Engineering & System Safety (2025) 111375.

Q. He, X. Meng, R. Qu, Towards a severity assessment method for potential cyber attacks to connected and autonomous vehicles, Journal of Advanced Transportation 2020 (1) (2020) 6873273.

S. K. Khan, N. Shiwakoti, P. Stasinopoulos, A conceptual system dynamics model for cybersecurity assessment of connected and autonomous vehicles, Accident Analysis & Prevention 165 (2022) 106515.

A. Nikitas, A.-E. Vitel, C. Cotet, Autonomous vehicles and employment: An urban futures revolution or catastrophe?, Cities 114 (2021) 103203.

T. Liu, A. A. Ceder, R. Bologna, B. Cabantous, Commuting by customized bus: A comparative analysis with private car and conventional public transport in two cities, Journal of Public Transportation 19 (2) (2016) 55–74.

B. Mehran, Y. Yang, S. Mishra, Analytical models for comparing operational costs of regular bus and semi-flexible transit services, Public Transport 12 (1) (2020) 147–169.

Z. Dai, X. C. Liu, X. Chen, X. Ma, Joint optimization of scheduling and capacity for mixed traffic with autonomous and human-driven buses: A dynamic programming approach, Transportation Research Part C: Emerging Technologies 114 (2020) 598–619.

J. Hatzenbühler, O. Cats, E. Jenelius, Network design for line-based autonomous bus services, Transportation 49 (2) (2022) 467–502.

M. Sadrani, A. Tirachini, C. Antoniou, Optimization of service frequency and vehicle size for automated bus systems with crowding externalities and travel time stochasticity, Transportation Research Part C: Emerging Technologies 143 (2022) 103793.

P. Vansteenwegen, L. Melis, D. Aktaş, B. D. G. Montenegro, F. S. Vieira, K. Sörensen, A survey on demand-responsive public bus systems, Transportation Research Part C: Emerging Technologies 137 (2022) 103573.

A. M. Militão, A. Tirachini, Optimal fleet size for a shared demand-responsive transport system with human-driven vs automated vehicles: A total cost minimization approach, Transportation Research Part A: Policy and Practice 151 (2021) 52–80.

A. S. Patricio, G. G. D. Santos, A. P. Antunes, Assessing the introduction of regional driverless demand-responsive transit services through agent-based modeling and simulation, Transportation (2023) 1–28.

Q. Liu, W. Liu, Y. Li, K. Sun, X. Zheng, C. Cao, J. Li, W. Qin, Quantitative risk assessment for connected automated vehicles: Integrating improved STPA-SafeSec and Bayesian network, Reliability Engineering and System Safety (2024) 110528.

S. Aliebrahimi, E. E. Miller, Effects of cybersecurity knowledge and situation awareness during cyberattacks on autonomous vehicles, Transportation Research Part F: Traffic Psychology and Behaviour 96 (2023) 82–91.

S. Gupta, C. Maple, R. Passerone, An investigation of cyber-attacks and security mechanisms for connected and autonomous vehicles, IEEE Access 11 (2023) 90641–90669.

S. M. Sarsam, Cybersecurity challenges in autonomous vehicles: Threats, vulnerabilities, and mitigation strategies, SHIFRA (2023) 34–42.

J. Petit, S. E. Shladover, Potential cyberattacks on automated vehicles, IEEE Transactions on Intelligent Transportation Systems 16 (2) (2014) 546–556.

A. Petrillo, A. Pescape, S. Santini, A secure adaptive control for cooperative driving of autonomous connected vehicles in the presence of heterogeneous communication delays and cyberattacks, IEEE Transactions on Cybernetics 51 (3) (2020) 1134–1149.

B. A. Tanaji, S. Roychowdhury, A survey of cybersecurity challenges and mitigation techniques for connected and autonomous vehicles, IEEE Transactions on Intelligent Vehicles (2024).

S. K. Khan, N. Shiwakoti, P. Stasinopoulos, M. Warren, Modelling cybersecurity regulations for automated vehicles, Accident Analysis & Prevention 186 (2023) 107054.

A. Nikitas, S. Parkinson, M. Vallati, The deceitful connected and autonomous vehicle: Defining the concept, contextualising its dimensions and proposing mitigation policies, Transport Policy 122 (2022) 1–10.

Z. H. Khattak, B. L. Smith, M. D. Fontaine, Impact of cyberattacks on safety and stability of connected and automated vehicle platoons under lane changes, Accident Analysis & Prevention 150 (2021) 105861.

F. Wang, C. Zhuge, A. Chen, Data-driven vulnerability analysis of shared electric vehicle systems to cyberattacks, Transportation Research Part D: Transport and Environment 135 (2024) 104379.

S. Silwal, L. Gao, Y. Zhang, A. Senouci, Y.-L. Mo, Assessing cybersecurity risks and traffic impact in connected autonomous vehicles, in: International Conference on Transportation and Development 2024, 2024, pp. 652–662.

R. Cheng, Q. Ji, Y. Zheng, H. Ge, Analysis of the impact of cyberattacks on the lane changing behavior of connected automated vehicles, Physica A: Statistical Mechanics and its Applications 632 (2023) 129333.

Z. Sun, R. Liu, H. Hu, D. Liu, Z. Yan, Cyberattacks on connected automated vehicles: A traffic impact analysis, IET Intelligent Transport Systems 17 (2) (2023) 295–311.

S. Vivek, D. Yanni, P. J. Yunker, J. L. Silverberg, Cyberphysical risks of hacked internet-connected vehicles, Physical Review E 100 (1) (2019) 012316.

B. Zou, P. Choobchian, J. Rozenberg, Cyber resilience of autonomous mobility systems: Cyber-attacks and resilience-enhancing strategies, Journal of Transportation Security (2021) 1–19.

B. A. Tanaji, S. Roychowdhury, A. Abraham, Cybersecurity resource allocation for connected and autonomous vehicles using Bayesian games, Reliability Engineering & System Safety (2025) 111470.

J. Wang, L. Kang, Y. Liu, Optimal scheduling for electric bus fleets based on dynamic programming approach by considering battery capacity fade, Renewable and Sustainable Energy Reviews 130 (2020) 109978.

T. Liu, A. A. Ceder, Analysis of a new public-transport-service concept: Customized bus in China, Transport Policy 39 (2015) 63–76.

N. Liu, A. Nikitas, S. Parkinson, Exploring expert perceptions about the cyber security and privacy of connected and autonomous vehicles: A thematic analysis approach, Transportation Research Part F: Traffic Psychology and Behaviour 75 (2020) 66–86.

D. Huang, Y. Gu, S. Wang, Z. Liu, W. Zhang, A two-phase optimization model for the demand-responsive customized bus network design, Transportation Research Part C: Emerging Technologies 111 (2020) 1–21.

R. Guo, W. Guan, S. Bhatnagar, M. Vallati, A two-phase optimization model for autonomous electric customized bus service design, in: 2022 IEEE 25th International Conference on Intelligent Transportation Systems (ITSC), IEEE, 2022, pp. 383–388.

J. Cui, B. Zhang, Vera: A simplified security risk analysis method for autonomous vehicles, IEEE Transactions on Vehicular Technology 69 (10) (2020) 10494–10505.

Y. Kholodov, E. Jenelius, O. Cats, N. van Oort, N. Mouter, M. Cebecauer, A. Vermeulen, Public transport fare elasticities from smartcard data: Evidence from a natural experiment, Transport Policy 105 (2021) 35–43.

Q. Guo, Y. Sun, P. Schonfeld, Z. Li, Time-dependent transit fare optimization with elastic and spatially distributed demand, Transportation Research Part A: Policy and Practice 148 (2021) 353–378.

R. Guo, W. Guan, A. Huang, W. Zhang, Exploring potential travel demand of customized bus using smartcard data, in: 2019 IEEE Intelligent Transportation Systems Conference (ITSC), 2019, pp. 2645–2650. [](https://doi.org/10.1109/ITSC.2019.8916843).

A. Bigazzi, Comparison of marginal and average emission factors for passenger transportation modes, Applied Energy 242 (2019) 1460–1466.

O. A. Hjelkrem, K. Y. Lervåg, S. Babri, et al., A battery electric bus energy consumption model for strategic purposes: Validation of a proposed model structure with data from bus fleets in China and Norway, Transportation Research Part D: Transport and Environment 94 (2021) 102804.

X. Yang, L. Liu, Analysis of the influence of passenger load on bus energy consumption: A vehicle-engine combined model-based simulation framework, Scientific Reports 12 (1) (2022) 14535.

I. Žulj, S. Kramer, M. Schneider, A hybrid of adaptive large neighborhood search and tabu search for the order-batching problem, European Journal of Operational Research 264 (2) (2018) 653–664.

</div>

# Appendix A. Summary of key modeling assumptions

## A.1 Passenger behavior assumptions

In cyberattack scenarios, passenger waiting and boarding behaviors are modeled based on standard public transportation operational rules, as no empirical datasets of malicious interference events exist. These assumptions affect only the absolute values of metrics (such as total delay time or stranded passenger counts) but do not affect the relative patterns observed across different attack types or mitigation strategies. This approach ensures that the baseline (no-attack) scenario maintains internal consistency and enables comparability across all experimental results.

## A.2 Mitigation priority assumptions

Mitigation priority rules follow the cost-oriented operational objectives widely adopted in the literature, aiming to minimize service disruptions. In practice, organizations may also incorporate factors such as equity, essential service continuity, or contractual obligations. Such criteria can be substituted without changing the framework structure, affecting only the absolute effectiveness of mitigation outcomes, instead of the comparative results among strategies.

# Appendix B. Effectiveness of solution approaches

## B.1 Dynamic programming approach

The DP runtime reported here corresponds to the total computation time aggregated over all stages $`t`$ in the studied planning horizon (07:00–09:00am) with 1-min discretization. Each instance is executed 5 times on the same workstation, and the median total time is reported. The total DP computation time is 19.3 s for instance F1 and 25.6 s for instance F2.

## B.2 Adaptive large neighborhood search algorithm

This appendix reports comparison results for the ALNS-based solution approach used in the CAV-DRT component. The experiments are conducted on small-scale benchmark instances derived from the study setting and are intended to validate algorithm effectiveness and runtime behavior for the operational problem class studied in this paper.

The performance of ALNS is evaluated by comparing its output with the optimal solutions found by the commercial solver CPLEX. Besides, ALNS is also compared with the tabu search (TS) algorithm that has proven to be effective in solving related problems . It has been tested that ALNS can obtain the best objective value within 50 iterations for the tested instances; therefore, the iteration number of ALNS and TS is set to 50 to ensure the validity of the comparison results. Since both heuristics are stochastic, each instance is executed in 10 independent runs, and the best objective value among the 10 runs is reported for solution quality comparison.

<div class="center">

<table>
<caption>Comparison results of solution approaches.</caption>
<thead>
<tr>
<th style="text-align: left;"></th>
<th colspan="2" style="text-align: center;">Fitness value ()</th>
<th colspan="2" style="text-align: center;">CPU time (min)</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>2-3</span>(r)<span>4-5</span></td>
<td style="text-align: left;"></td>
<td style="text-align: left;">Diff.</td>
<td style="text-align: left;"></td>
<td style="text-align: left;">Diff.</td>
</tr>
<tr>
<td style="text-align: left;">Cplex</td>
<td style="text-align: left;">1014.6</td>
<td style="text-align: left;"></td>
<td style="text-align: left;">88.9</td>
<td style="text-align: left;"></td>
</tr>
<tr>
<td style="text-align: left;">TS</td>
<td style="text-align: left;">1112.1</td>
<td style="text-align: left;">9.6%</td>
<td style="text-align: left;">9.1</td>
<td style="text-align: left;">-89.8%</td>
</tr>
<tr>
<td style="text-align: left;">ALNS</td>
<td style="text-align: left;">1044.0</td>
<td style="text-align: left;">2.9%</td>
<td style="text-align: left;">7.4</td>
<td style="text-align: left;">-92.8%</td>
</tr>
</tbody>
</table>

</div>

Table B1 summarizes objective values, relative differences with respect to CPLEX, and CPU times. The results indicate that ALNS consistently achieves the smallest gap to CPLEX and outperforms TS in solution quality, while requiring substantially less computation time than CPLEX. In the tested instances, ALNS typically attains near-optimal solutions with reduction in CPU time compared with CPLEX. These findings support the use of ALNS when exact optimization becomes computationally demanding, providing a practical alternative for time-constrained operational decision-making.

# Appendix C. Sensitivity analysis of parameters

<figure data-latex-placement="hbpt">
<embed src="figures/Parameter.eps" style="width:90.0%" />
<figcaption>Sensitivity analysis of <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>λ</mi><mi>r</mi></msub><annotation encoding="application/x-tex">\lambda_r</annotation></semantics></math>(where (a) and (b) are F1-S4 and <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>D</mi><mi>R</mi></msub><annotation encoding="application/x-tex">D_R</annotation></semantics></math>-S4 instances), <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>λ</mi><mi>u</mi></msub><annotation encoding="application/x-tex">\lambda_u</annotation></semantics></math>(where (c) and (d) are F1-S4 and <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>D</mi><mi>R</mi></msub><annotation encoding="application/x-tex">D_R</annotation></semantics></math>-S4 instances and <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>λ</mi><mi>f</mi></msub><annotation encoding="application/x-tex">\lambda_f</annotation></semantics></math>(where (e) and (f) are F1-S4 and <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><msub><mi>D</mi><mi>R</mi></msub><annotation encoding="application/x-tex">D_R</annotation></semantics></math>-S4 instances) .</figcaption>
</figure>

This appendix conducts the sensitivity analysis of the mitigation outcomes with respect to three key parameters used in the study, that is $`\lambda_r`$,$`\lambda_u`$ and $`\lambda_f`$. Following common practice, each parameter is perturbed by $`±50`$% around the baseline value while keeping all other parameters unchanged. The analysis is conducted under Scenario S4 for two representative settings: the route-level FRT instance (F1-S4) and the DRT instance with random passenger distribution ($`D_R`$-S4). Figure C1 reports the outcome including the total cost, number of served passengers, unserved passengers and unsatisfied passengers.

According to the data, adjusting $`\lambda_r`$ primarily impacts total cost by shifting the recovery strategy toward faster repairs, while changes in the counts of served/unserved/unsatisfied passengers remain limited since feasibility remains constrained by the tolerance threshold. In contrast, adjusting $`\lambda_u`$ most significantly affects the service completion rate. Increasing $`\lambda_u`$ incentivizes the model to avoid unserved passengers, but at the cost of higher total costs. Changing $`\lambda_f`$ primarily affects the service outcome composition: Higher $`\lambda_f`$ restricts delayed recovery behavior, thereby reducing the number of unserved passengers, while redistributing outcomes between served and unserved passengers. Its impact on total service demand is relatively minor.

Overall, sensitivity analysis results reveal a stable trade-off between cost and service, exhibiting consistent qualitative patterns.
