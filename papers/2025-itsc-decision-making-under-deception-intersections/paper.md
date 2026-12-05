---
title: "Decision-Making Under Deception at Intersections: A Bayesian Game Approach"
authors: ["Fatemeh Banaie", "Esmaeil Babaei", "Simon Parkinson", "Mauro Vallati"]
venue: "28th IEEE International Conference on Intelligent Transportation Systems, ITSC 2025, Gold Coast, Australia, November 18-21, 2025"
year: 2025
type: "conference"
doi: "10.1109/ITSC60802.2025.11423178"
url: "https://doi.org/10.1109/ITSC60802.2025.11423178"
pages: "1174-1179"
publisher: "IEEE"
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:conf/itsc/BanaieBPV25"
abstract: "Connected Autonomous Vehicles (CAVs) offer substantial potential to improve urban mobility by enabling safer, more efficient, and environmentally sustainable transportation. However, deceptive behaviours–such as transmitting false information or acting unpredictably–pose significant risks to safety and system reliability, particularly at intersections where rapid decisions must be made under uncertainty. Unlike existing work that treats deception solely as a security threat, this paper models deception as a strategic choice using a Bayesian game-theoretic framework. Our approach introduces independent additive penalties for efficiency, comfort, and safety that adjust based on the probability of deception and relative vehicle positions, thus balancing strategic interactions between leading and lagging vehicles. The framework is evaluated via simulations under fixed, adaptive, and Nash equilibrium-based yielding scenarios. Results demonstrate that equilibrium-driven strategies significantly mitigate the adverse effects of deception while enhancing fairness and overall utility in connected autonomous traffic systems."
---

> **Author accepted manuscript.** Fatemeh Banaie, Esmaeil Babaei, Simon Parkinson, Mauro Vallati. Decision-Making Under Deception at Intersections: A Bayesian Game Approach. 28th IEEE International Conference on Intelligent Transportation Systems, ITSC 2025, Gold Coast, Australia, November 18-21, 2025, 2025.
> Published version: https://doi.org/10.1109/ITSC60802.2025.11423178

# Decision-Making Under Deception at Intersections: A Bayesian Game Approach

Fatemeh Banaie, Esmaeil Babaei, Simon Parkinson, Mauro Vallati

## Abstract

Connected Autonomous Vehicles (CAVs) offer substantial potential to improve urban mobility by enabling safer, more efficient, and environmentally sustainable transportation. However, deceptive behaviours–such as transmitting false information or acting unpredictably–pose significant risks to safety and system reliability, particularly at intersections where rapid decisions must be made under uncertainty. Unlike existing work that treats deception solely as a security threat, this paper models deception as a strategic choice using a Bayesian game-theoretic framework. Our approach introduces independent additive penalties for efficiency, comfort, and safety that adjust based on the probability of deception and relative vehicle positions, thus balancing strategic interactions between leading and lagging vehicles. The framework is evaluated via simulations under fixed, adaptive, and Nash equilibrium-based yielding scenarios. Results demonstrate that equilibrium-driven strategies significantly mitigate the adverse effects of deception while enhancing fairness and overall utility in connected autonomous traffic systems.

# Introduction

Connected and Autonomous Vehicles represent a transformative advance in transportation that offer to improve road safety, reduce traffic congestion, and improve travel efficiency. Enabled by advanced sensing, communication, and decision-making technologies, CAVs operate with minimal human intervention and coordinate actions to optimise traffic flow and respond to road conditions.

The integration of CAVs introduces new challenges, particularly in terms of security and strategic behaviour, where vehicles make decisions based on their own goals and their expectations about the actions of others. One major concern is the emergence of deceptive behaviours, where a vehicle may transmit false information or act unpredictably to gain an advantage or disrupt operations. Such behaviours can disrupt coordination, reduce efficiency, and compromise safety, especially at intersections, where decisions must be made under uncertainty .

Security concerns in CAVs are gaining increasing attention, particularly regarding false data injection attacks that can disrupt traffic flow and cause accidents . In this regard, recent studies have explored learning-based defensive deception techniques, such as machine learning (ML) and reinforcement learning (RL), to mislead attackers by generating decoys or predicting malicious behaviour . These approaches offer promising results in attack-defence games by enabling agents to learn optimal strategies. However, their effectiveness depends heavily on access to high-quality interaction data, which is often limited or unavailable in practice, particularly in dynamic and uncertain environments. Expanding this perspective, authors in 2022  systematically define the concept of deceptive behaviours, categorise their various dimensions, and propose comprehensive mitigation policies designed for intelligent transportation systems.

Modelling deception in real-world scenarios is inherently complex due to uncertainty of intentions, dynamic interactions, and the difficulty of anticipating adversarial behaviour. Game theory provides a robust framework for analysing multi-agent interactions, where agents (vehicles) aim to optimise their individual objectives . It systematically models how rational decision-makers consider both cooperation and competition, making it particularly relevant to vehicular networks, where safety and efficiency depend on real-time coordination. Traditional game theory assumes complete information, where players know each other’s strategies and objectives. In deceptive scenarios, this does not hold, as some vehicles misrepresent their intentions. Bayesian game theory models incomplete information, allowing vehicles to maintain and update beliefs about others’ types (e.g., truthful or deceptive). This approach better handles uncertainty and aids in analysing strategic deception in fast decision-making situations like intersections .

While most existing work focuses on technical attacks, data-driven methods, or incentive-based schemes, we propose a Bayesian game-theoretic framework that models deception as internal strategic uncertainty, using probabilistic types and belief-based reasoning. This allows for analysing deceptive interactions without relying on external rewards or large-scale data. Our key contributions are: *(i)* A novel game-theoretic model that describes interactions among CAVs under uncertainty, explicitly incorporating the possibility of deceptive behaviour. *(ii)* An equilibrium analysis that identifies the conditions under which vehicles are incentivised to behave honestly or deceptively. *(iii)* A simulation-based evaluation of the model in diverse intersection scenarios, along with the development of countermeasures to limit adverse effects of deception.

# System Model Descriptions

This section develops a mathematical framework to model interactions between two vehicles approaching an unsignalised intersection, as shown in Fig. 1. The interaction is described as a strategic game and reflects realistic traffic scenarios by incorporating vehicle dimensions, intersection characteristics, and safe distance considerations. The framework accommodates vehicles approaching from arbitrary directions. It assumes complete information, meaning each vehicle knows its own and the opponent’s distance, velocity, and penalties, enabling fully informed strategic decisions.

More formally, we consider the scenario in which two vehicles compete for the right-of-way through an unsignalised intersection, as a two-player strategic game, $`G\!\!\!=\!(N, (S_i)_{i\in N}, (U_i)_{i\in N})`$ where $`N\!\!\!=\!\{V_1, V_2\}`$ is the set of players (vehicles), $`S_i\!\!=\!\!\{\textit{pass}, \textit{yield}\}`$ is the set of available strategies for each vehicle $`i`$, and $`U_i\!:\!S_1 \!\times \!\!S_2 \!\rightarrow \!\mathbb{R}`$ is the utility function of vehicle $`i`$.

Each vehicle must choose to *yield* or *pass* at the intersection, with penalties determined by speed, distance, and environmental constraints. Let $`l_i`$ denote the length of vehicle $`i`$, and $`d_i`$ its distance to the conflict zone. For simplicity, both road approaches have equal grade and width ($`L`$), while vehicles may differ in length via the parameter $`l_i`$; other characteristics are assumed similar for tractability.

Vehicles dynamically enter or exit the game based on proximity and potential conflict likelihood. Vehicle participation is allowed only if two conditions are met:

1.  **Distance threshold** is satisfied, i.e., its distance to the conflict zone satisfies the following condition: $`d_i \!\!\leq \!\!d_{limit}`$, where $`d_i`$ is the distance of the vehicle to the conflict zone, and $`d_{limit}`$ is a predefined proximity limit. Larger values of $`d_{limit}`$ allows more time for vehicle adjustment, reducing penalties, while a smaller $`d_{limit}`$ increases risk due to limited reaction time.

2.  **Time-to-Conflict (TTC)** between vehicles is below a safe threshold. This requirement guarantees that the game includes only vehicles with a high potential for conflict, as determined by their TTC.
    ``` math
    \begin{align}
    \label{safe-time-conflict}
        TTC_{ij}=|\frac{d_i}{v_i}-\frac{d_j}{v_j}|\leq TTC_{safe}
    \end{align}
    ```
    where $`v_i`$ and $`v_j`$ are the speeds of vehicles $`i`$ and $`j`$, respectively, and $`TTC_{safe}`$ is a predetermined safe time threshold for potential conflicts.

These conditions ensure that interactions are modelled only when both vehicles are in close proximity to the intersection, where strategic decisions are necessary.

<figure id="1" data-latex-placement="t">
<img src="figures/Intersec1.jpeg" style="width:7cm;height:5.1cm" />
<figcaption>A typical conflicting scenario.</figcaption>
</figure>

Priority among vehicles is determined using the Time-to-Reach (TTR) metric, which calculates the time a vehicle requires to reach the intersection. The TTR for a vehicle $`i`$ is given by $`TTR_i\!\!=\!\frac{d_i}{v_i}`$. We assume constant velocity to simplify TTR computation and focus on strategy. However, real vehicles may vary speed, and future work will consider acceleration-based deception for greater applicability. Vehicles with lower TTR values are assigned higher priority. The priority of a vehicle $`i`$ is defined as $`PV_i\!\!=\!\frac{1}{TTR_i}`$, favouring those closer to the intersection.

## Utility Functions

The utility $`U_i`$ for each vehicle $`i`$ is defined as a sum of three components: efficiency, comfort, and safety, similar to approaches found in the literature . This function quantifies the trade-offs involved in vehicle decision-making during interactions at the intersection:
``` math
\begin{align}
    U_{i}= -(E_{i} + C_{i} + S_{i})
\end{align}
```
Since avoiding collisions is critical, safety penalties ($`S_i`$) are given the highest priority. This penalty applies when both vehicles pass through the intersection, reflecting the risk of collision. Comfort penalties ($`C_i`$) have moderate importance and account for the inconvenience when both vehicles yield simultaneously, causing delays and discomfort. Efficiency penalties ($`E_i`$) are the smallest, representing minor time losses when one vehicle yields while the other passes. Only the yielding vehicle incurs $`E_i`$, as the passing vehicle continues without interruption.

### Efficiency in Vehicle Interactions

As discussed, the efficiency component measures how well the vehicle navigates the intersection, rewarding or penalising actions based on its behaviour. We will use the time to reach the intersection for each vehicle to calculate the efficiency. Let us denote Time-to-Pass (TTP) at the intersection as the time required for vehicle $`i`$ to pass through the intersection after entering it, calculated as $`TTP_i\!\!=\!\frac{l_i+L}{v_i}`$. Thus, the delay imposed on vehicle $`i`$ due to vehicle $`j`$ passing can be expressed as:
``` math
\begin{align}
\label{delay}
    \mathbf{\tau}_i=|\frac{d_i}{v_i}-\frac{d_j+l_j+L}{v_j}|=|TTR_i-TTR_j-TTP_j|
\end{align}
```

We can now establish an upper bound for the delay.

**Lemma 1.** The delay imposed on vehicle $`i`$ due to vehicle $`j`$ passing is bounded as follows
``` math
\begin{align}
\tau_i\leq TTC_{safe}\!\!+\!TTP_{max},
\end{align}
```
where $`TTP_{max}`$ represents the maximum time required to pass the intersection, given by
``` math
\begin{align}
\label{TTP-max}
    TTP_{max}\!\!=\!\max\{TTP_i, TTP_j\}.
\end{align}
```
**Proof:** Using the definition of delay from Eq. <a href="#delay" data-reference-type="eqref" data-reference="delay">[delay]</a>, we derive the following inequalities:
``` math
\begin{align}
  \mathbf{\tau}_i&\!\!=\!|\frac{d_i}{v_i}\!\!-\!\frac{d_j}{v_j}\!\!-\!\frac{l_j\!\!+\!L}{v_j}| \!\!
  \leq \! |\frac{d_i}{v_i}\!\!-\!\frac{d_j}{v_j}|\!\!+\!|\frac{l_j\!\!+\!L}{v_j}| \nonumber\\
  &\leq TTC_{safe}\!\!\!+\!\! TTP_{max}
\end{align}
```
The first inequality follows from the triangle inequality, and the second inequality is derived from Eq. <a href="#safe-time-conflict" data-reference-type="eqref" data-reference="safe-time-conflict">[safe-time-conflict]</a> and Eq. <a href="#TTP-max" data-reference-type="eqref" data-reference="TTP-max">[TTP-max]</a>. This completes the proof. $`\square`$

Let the efficiency penalty for vehicle $`i`$ be defined as
``` math
\begin{align}
\label{E}
    E_{i}=\begin{cases}
        e_i, & \text{if } V_i \text{ yields and } V_j \text{ passes},\\[1mm]
        0,   & \text{otherwise},
    \end{cases}
\end{align}
```
where $`e_i = \frac{\tau_i}{T_{tot}}\cdot \mathbb{E}`$. Here, $`T_{tot}=TTC_{safe}+TTP_{max}`$ and $`\mathbb{E}`$ represent the maximum efficiency penalty set by the system parameters. This formulation means that a vehicle incurs a penalty proportional to the delay $`\tau_i`$ when it yields, normalised by $`T_{tot}`$ to reflect the relative loss in efficiency.

### Comfort in Vehicle Interactions

The comfort component penalises abrupt changes in motion to ensure smooth driving behaviour and accounts for the inefficiency and discomfort caused by unnecessary delays when both vehicles yield simultaneously. It is defined as
``` math
\begin{align}
\label{C}
    C_i=\begin{cases}
        c_i, & \text{if both } V_i \text{ and } V_j \text{ yield},\\[1mm]
        0,   & \text{otherwise},
    \end{cases}
\end{align}
```
where $`c_i = e_i\,\Lambda + (1+\Lambda)\,\mathbb{E}`$, and the proximity factor $`\Lambda`$ is defined as
``` math
\Lambda = \left(1 - \frac{d_1+d_2}{2 d_{limit}}\right)+\left(1 - \frac{|d_1-d_2|}{d_{limit}}\right).
```

This formulation penalises discomfort in two ways. The term $`e_i\,\Lambda`$ scales the baseline delay cost by a factor that increases when vehicles are both close to the intersection and similarly positioned, thereby reflecting a higher need for conservative behaviour. Simultaneously, the additive term $`(1+\Lambda)\,\mathbb{E}`$ provides a fixed extra cost that scales with proximity, ensuring that even when $`e_i`$ is low a significant penalty is incurred under critical conditions.

### Safety in Vehicle Interactions

The safety component imposes penalties to prioritise collision avoidance when both vehicles pass. It is defined as
``` math
\begin{align}
\label{S}
    S_i=\begin{cases}
        s_i, & \text{if both } V_i \text{ and } V_j \text{ pass},\\[1mm]
        0,   & \text{otherwise},
    \end{cases}
\end{align}
```
where $`s_i = c_i + \left(\frac{TTR_i}{TTR_j}\right)\,\mathbb{E}`$.

This formulation adds an extra safety cost to the comfort penalty $`c_i`$ by incorporating the ratio $`\frac{TTR_i}{TTR_j}`$. Since a vehicle in a lagging position (with a higher $`TTR_i`$) yields a ratio greater than one, its safety penalty increases accordingly, thereby emphasising the need for caution under higher collision risk.

By defining the penalties as specified in the equations above, we ensure that the logical condition $`s_i > c_i > e_i`$ is satisfied. The utility payoffs depend on the actions of both vehicles. Table <a href="#t1" data-reference-type="ref" data-reference="t1">1</a> summarises these payoffs.

|     |                 |                 |
|:---:|:---------------:|:---------------:|
|     | $`(-c_1,-c_2)`$ |  $`(-e_1,0)`$   |
|     |  $`(0,-e_2)`$   | $`(-s_1,-s_2)`$ |

Payoff Table for $`V_1`$ and $`V_2`$. {#t1}

<span id="t1" data-label="t1"></span>

## Equilibrium Strategies and Their Analysis

Given the assumption that $`s_i\!\! > \!c_i \! > \!\!e_i`$, two distinct pure strategy Nash equilibria emerge, where each vehicle’s strategy is best for itself given the strategy of the other:

1.  If the vehicle with the lower TTR value (the leading vehicle) passes, the lagging vehicle should yield, i.e., (pass, yield).

2.  If the leading vehicle yields, the lagging vehicle should pass, i.e., (yield, pass).

These equilibria reflect the mutual best-response strategies between vehicles, where neither vehicle can improve its payoff by unilaterally changing its strategy. It is important to note that the presence of two equilibria suggests that the system can reach different stable outcomes depending on the initial actions and strategic choices of the vehicles involved.

# Managing Deceptive behaviour in CAVs

CAVs operate in dynamic and uncertain environments. Traditional game-theoretic models assume complete information. However, in real-world scenarios, vehicles often encounter strategic *uncertainty*, as they cannot perfectly observe the intentions of others. This uncertainty creates an opportunity for *deceptive* behaviour, where vehicles misreport their states to gain an advantage, potentially disrupting traffic coordination and compromising safety. This section extends the intersection model by incorporating deception under incomplete information, analysing how uncertainty in vehicle intentions affects decision-making and how we can mitigate deceptive behaviours.

Deceptive behaviour introduces uncertainty about vehicle intentions, making actions less predictable. To model this, we use a Bayesian game with incomplete information. Each vehicle $`i\!\!\in\!\{V_1, V_2\}`$ has a type $`\theta_i\!\!\in\!\!\{T, D\}`$: *Truthful (T)* or *Deceptive (D)*. These types differ in beliefs, not payoffs, i.e., (i) a Truthful vehicle reports its TTR and expects rational, truthful behaviour; (ii) a Deceptive vehicle misreports its TTR to influence the opponent’s expectations. Each player selects an action from $`A_i=\{\textit{pass},\textit{yield}\}`$, with utility $`u_i(a_1, a_2, \theta_1, \theta_2)`$ depending on both actions and types.

Given the uncertainty about the opponent’s type, each vehicle $`i`$ selects a strategy $`\sigma_i \!\!:\!\! \Theta_i \!\!\to \!\!\Delta(A_i)`$, assigning a probability distribution over actions based on its private type $`\theta_i \in \Theta_i`$. A Bayesian Nash Equilibrium (BNE) is a strategy profile $`\sigma^* \!\!\!=\!\! (\sigma_1^*, \sigma_2^*)`$ such that, for every type, each vehicle maximises its expected utility given its belief about the opponent.

## State Games and Payoff Structure

In a CAV system, vehicles approaching an intersection prioritise crossing based on their Time-To-Reach (TTR). Vehicles may deceptively misreport their TTR to gain priority, introducing uncertainty into the interaction. Nature independently assigns each vehicle a type: Deceptive ($`D`$) with probability $`p`$, or Truthful ($`T`$) with probability $`1 - p`$. Each vehicle privately knows its own type but not the opponent. These type probabilities are common knowledge, so both vehicles share the same prior belief about the other’s type. Due to this uncertainty, vehicles select actions probabilistically (*mixed strategies*), which affects the equilibrium result even though the rewards are unchanged. We analyse this interaction explicitly incorporating vehicle beliefs and corresponding strategic choices.

<figure id="2" data-latex-placement="t">
<img src="figures/Fige2.jpeg" style="width:7.3cm;height:5cm" />
<figcaption>The incomplete information of two CAVs under deception.</figcaption>
</figure>

**Leading Vehicle (Player 1):** With probability ($`1\!\!-\!p`$), the leading vehicle believes the lagging vehicle is truthful and therefore expects it to yield. Thus, the leading vehicle confidently chooses to pass. However, with probability $`p`$, it believes the lagging vehicle is deceptive, creating uncertainty. To manage this uncertainty, the leading vehicle employs a mixed strategy: yielding with probability $`\alpha`$ and passing with probability ($`1\!\!-\!\alpha`$). Using the law of total probability, the probabilities of $`V_1`$’s actions become:
``` math
\begin{align}
       P_1(\textit{pass})=(1-p)\times1+p(1-\alpha)=1-p\alpha\\
       P_1(\textit{yield})=(1-p)\times0+p\alpha=p\alpha\quad\quad\quad\quad
\end{align}
```

**Lagging Vehicle (Player 2):** With probability ($`1-p`$), the lagging vehicle believes the leading vehicle is truthful and thus expects it to pass, making yielding the rational pure strategy. With probability $`p`$, however, the lagging vehicle believes the leading vehicle is deceptive, resulting in uncertainty and leading to the adoption of a mixed strategy: yielding with probability $`\beta`$ and passing with probability ($`1-\beta`$). Applying the law of total probability, the lagging vehicle’s probabilities become:
``` math
\begin{align}
        P_2(\textit{pass})=(1-p)\times0+p(1-\beta)=p(1-\beta)\\
        P_2(\textit{yield})=(1-p)\times1+p\beta=1-p+p\beta\quad\quad\!\!\!
\end{align}
```

These derived probabilities explicitly reflect strategic uncertainty due to deceptive behaviours within the Bayesian framework, as depicted in Fig. <a href="#2" data-reference-type="ref" data-reference="2">2</a>.

## Optimal Strategies for Vehicles

Given the strategic uncertainty introduced by deception, each vehicle chooses its optimal strategy considering the mixed strategies of the other vehicle.

### Optimal Strategy for the Lagging Vehicle (Player 2)

Player 2 chooses the optimal probability $`\beta`$ of yielding as $`\beta^*\!\!=\!\mathop{\mathrm{argmax}}_\beta U_2(\beta)`$, where the expected utility is explicitly given by considering all possible outcomes as:
``` math
\begin{align}
    U_2(\beta)=P_2(\textit{yield})[P_1(\textit{yield})(-c_2)+P_1(\textit{pass})(-e_2)]\nonumber\\
    +P_2(\textit{pass})[P_1(\textit{yield})(0)+P_1(\textit{pass})(-s_2)]\quad\!\!\!\nonumber\\
    =(1-p+p\beta)[p\alpha(-c_2)+(1-p\alpha)(-e_2)]\quad\!\!\!\nonumber\\
    +p(1-\beta)(1-p\alpha)(-s_2).\quad\quad\quad\quad\quad\quad
\end{align}
```
To find the optimal condition, we differentiate $`U_2(\beta)`$ with respect to $`\beta`$, set the result to zero, and simplify: $`p\alpha(-c_2)+(1-p\alpha)(s_2-e_2)=0.`$ Solve explicitly for threshold $`\alpha`$, we get: $`\tilde{\alpha}=(s_2-e_2)/(p(c_2+s_2-e_2))`$.

Thus, Player 2’s optimal strategy clearly is:
``` math
\begin{align}
\label{b-optimal}
    \beta^*=\left\{ \begin{array}{ccc}
0\quad\quad & \mbox{if} & \alpha>\tilde{\alpha}\\
1\quad\quad & \mbox{if} & \alpha<\tilde{\alpha} \\
\in[0, 1] & \mbox{if} & \alpha=\tilde{\alpha}
\end{array}\right. \quad\quad\quad
\end{align}
```
The lagging vehicle’s optimal strategy depends on its belief about the leading vehicle’s likelihood of yielding ($`\alpha`$). If $`\alpha`$ is high, it prefers to pass to avoid unnecessary delay; if low, it yields to avoid collision. At the threshold $`\alpha=\tilde{\alpha}`$, the vehicle is indifferent and may randomise between actions.

### Optimal Strategy for the Leading Vehicle (Player 1)

layer 1 chooses the optimal probability $`\alpha`$ of yielding as $`\alpha^*\!\!=\!\!\mathop{\mathrm{argmax}}_\alpha U_1(\alpha)`$, with the expected utility explicitly considering all outcomes:
``` math
\begin{align}
    U_1(\alpha)=p\alpha[(1-p+p\beta)(-c_1)+p(1-\beta)(-e_1)]\nonumber \\
    +(1-p\alpha)[p(1-\beta)(-s_1)].\quad\quad\quad\quad\quad\quad
\end{align}
```
Similarly, we obtain the threshold $`\tilde{\beta}\!=\!1-\frac{c_1}{p(s_1+c_1-e_1)}`$. Hence, Player 1’s optimal strategy is explicitly:
``` math
\begin{align}
\label{a-optimal}
    \alpha^*=\left\{ \begin{array}{ccc}
    0\quad\quad & \mbox{if} & \beta>\tilde{\beta}\\
    1\quad\quad & \mbox{if} & \beta<\tilde{\beta} \\
    \in[0, 1] & \mbox{if} & \beta=\tilde{\beta}
\end{array}\right. \quad\quad\quad
\end{align}
```
If $`\beta`$ is high, the leading vehicle can safely pass; if $`\beta`$ is low, it should yield to avoid collision. At the threshold, it is indifferent and may randomise between passing and yielding.

# Equilibrium Analysis Under Deception

We can now characterise the Bayesian Nash Equilibria (BNE) of the game based on the defined optimal strategies. Each vehicle chooses its action probabilistically, depending on its belief about the other vehicle. The interaction is governed by strategic thresholds: the lagging vehicle yields if the leading vehicle is unlikely to yield, and vice versa. The Bayesian equilibria therefore fall into three categories.

### Pure Strategy Equilibrium, Leading Passes, Lagging Yields

A pure strategy BNE arises when $`\alpha\!\!=\!0,\beta\!\!=\!1`$ i.e., the leading vehicle always passes, and the lagging vehicle always yields. This outcome is a best response pair when $`\alpha\!=\!0\!<\!\!\tilde{\alpha}`$ $`\beta\!\!=1\!>\!\tilde{\beta}`$, meaning the lagging vehicle expects the leading vehicle to pass (low $`\alpha`$), and the leading vehicle expects the lagging vehicle to yield (high $`\beta`$). This equilibrium reflects standard intersection behaviour when deception is limited, and both vehicles behave predictably.

### Pure Strategy Equilibrium, Leading Yields, Lagging Passes

Another pure strategy BNE occurs when $`\alpha\!\!=\!1, \beta\!\!=\!0,`$ i.e., the leading vehicle always yields, and the lagging vehicle always passes. This outcome is stable when: $`\alpha\!=\!1\!>\!\tilde{\alpha}`$ $`\beta\!=\!0\!<\!\tilde{\beta}`$ indicating that the leading vehicle expects the lagging vehicle to pass, while the lagging vehicle expects the leading vehicle to yield. This situation may occur when deception is high, and the leading vehicle becomes overly cautious in the face of strategic uncertainty.

### Mixed Strategy Equilibrium

A mixed-strategy BNE arises when: $`\alpha\!=\!\tilde{\alpha}, \beta\!=\!\tilde{\beta}`$ Each player is indifferent between passing and yielding, and therefore randomises according to their optimal probabilities. This reflects strategic ambiguity driven by high or balanced deception levels. Hence, the fixed point ($`\alpha`$, $`\beta`$) = ($`\tilde{\alpha}`$, $`\tilde{\beta}`$) constitutes a BNE in mixed strategies, describing the interaction between deception and belief-driven decisions at the intersection.

These results show how deceptive behaviour fundamentally alters strategic outcomes: pure strategy equilibria reflect predictable interactions, while increasing deception pushes the system toward mixed-strategy equilibria, where both vehicles act probabilistically.

|     |                           |
|:----|:-------------------------:|
| )   |        $`10 \ m`$         |
|     |          $`100`$          |
|     | $`\ \ \ \ \  40 \  km/h`$ |
|     |         $`5 \ s`$         |
|     |        $`40\  m`$         |

Parameters Used In Simulation Experiments. {#tab:my_label}

<span id="tab:my_label" data-label="tab:my_label"></span>

<figure id="3">
<figure>
<img src="figures/Util1.jpg" />
<figcaption aria-hidden="true"></figcaption>
</figure>
<figure>
<img src="figures/Util2.jpg" />
<figcaption aria-hidden="true"></figcaption>
</figure>
<figure>
<img src="figures/Util3.jpg" />
<figcaption aria-hidden="true"></figcaption>
</figure>
<figure>
<img src="figures/Util4.jpg" />
<figcaption aria-hidden="true"></figcaption>
</figure>
<figure>
<img src="figures/Util5.jpg" />
<figcaption aria-hidden="true"></figcaption>
</figure>
<figcaption>Utility outcomes with: (a) Fixed yielding probabilities (<math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>α</mi><mspace width="-0.167em"></mspace><mspace width="-0.167em"></mspace><mo>=</mo><mspace width="-0.167em"></mspace><mn>0.5</mn><mo>,</mo><mi>β</mi><mspace width="-0.167em"></mspace><mspace width="-0.167em"></mspace><mo>=</mo><mspace width="-0.167em"></mspace><mn>0.5</mn></mrow><annotation encoding="application/x-tex">\alpha\!\!=\!0.5,\beta\!\!=\!0.5</annotation></semantics></math>) across varying deception levels. (b) yielding probabilities varying directly with deception probability <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mi>p</mi><annotation encoding="application/x-tex">p</annotation></semantics></math>. (c) Nash equilibrium optimal yielding probabilities, illustrating sensitivity to initial vehicle distances. (d) Comparison of Vehicle 1 utilities using variable versus optimal (Nash equilibrium-based) yielding methods. (e) Comparison of Vehicle 2 utilities using variable versus optimal (Nash equilibrium-based) yielding methods. </figcaption>
</figure>

# Experiments

We evaluate the effectiveness of the proposed Bayesian game-theoretic framework in managing deceptive behaviours in CAVs via simulation. Table II summarises the parameters used. The evaluation involves three progressively structured scenarios, with different assumptions about vehicle behaviour and response to deception probability $`p`$.

### Fixed Yielding Probabilities

In this baseline setup, the yielding probabilities of both the leading and lagging vehicles were fixed at $`\alpha=0.5`$ and $`\beta=0.5`$, respectively. The lengths, initial distances, and speeds of the vehicles were set to $`l_1\!\!=\!\!l_2\!\!=\!4 \ m`$, $`d_1\!\!=\!30 \ m, d_2\!\!=\!40 \ m`$, and $`v_1\!\!=\!v_2\!\!=\!35 \ km/h \  (9.7  m/s)`$. The deception probability $`p`$ was varied from 0 (truthful scenario) to 1 (fully deceptive scenario) to observe its impact on utilities. As shown in Fig. 3(a), the utilities decrease steadily as $`p`$ increases, indicating that fixed strategies are vulnerable to deception. The leading vehicle consistently achieves higher utility than the lagging vehicle due to its positional advantage, highlighting the asymmetry introduced by static behaviour in the presence of strategic uncertainty.

### Adaptive Yielding Probabilities

Here the yielding probabilities are varied with the deception probability $`p`$. Unlike the fixed strategy case, here $`\alpha`$ increases with $`p`$ while $`\beta`$ decreases accordingly, enabling vehicles to adapt their behaviour based on the expected deception level. As seen in Fig. 3(b), this adaptive strategy leads to significant improvement in utilities, especially at higher values of $`p`$. In particular, as $`p`$ increases the leading vehicle becomes more conservative (with higher $`\alpha`$), whereas the lagging vehicle adopts a less conservative strategy (with lower $`\beta`$), effectively exploiting its position to pass more frequently.

### Optimal Yielding via Nash Equilibrium

This scenario investigates optimal yielding probabilities $`\alpha`$ and $`\beta`$, determined through Nash equilibrium analysis at each deception level $`p`$. Unlike fixed or directly $`p`$-dependent strategies, the equilibrium-based approach models rational, utility-maximising behaviour under uncertainty.

Figs. 3(d) and 3(e) compare vehicle utilities under the adaptive and equilibrium strategies for the leading ($`V_1`$) and lagging ($`V_2`$) vehicles. The equilibrium method consistently yields higher utilities for both vehicles, especially when $`p\le0.7`$. Up to approximately $`p\!=\!0.7`$, the leading vehicle predominantly chooses to pass ($`\alpha\!=\!0`$) while the lagging vehicle yields ($`\beta\!\!=\!1`$), ensuring high utility and stable coordination. Beyond this threshold, the leading vehicle becomes more cautious (switching to $`\alpha=1`$) to mitigate the increased risk, whereas the lag vehicle becomes less conservative (with $`\beta=0`$), leveraging its position to pass. A dip in utility near $`p=0.7\!-\!0.75`$ reflects a temporary, cautious shift; however, the optimal method quickly recovers and outperforms the adaptive strategy at higher $`p`$ values. Furthermore, Fig. 3(c) illustrates the sensitivity of the model to initial vehicle distances. With $`d_1\!\!=\!\!10`$m and $`d_2\!\!=\!40`$m, the leading vehicle is much closer to the junction relative to the lagging one. In this configuration, the leading vehicle is less conservative—opting to pass ($`\alpha\!\!=\!0`$) up to $`p\!\!=\!85\%`$, while the lagging vehicle yields ($`\beta\!\!=\!1`$). In contrast, when $`d_1\!=\!30`$m and $`d_2\!=\!40`$m (a smaller gap), the leading vehicle passes only up to $`p\!\!=\!70\%`$, exhibiting a more cautious approach. As the gap increases, the leading vehicle becomes less conservative while vehicles farther away adopt more cautious strategies, validating the model’s ability to adjust based on deception levels and positional context. The simulations focus on validating strategic behaviour within the defined utility model. While abrupt speed changes are not modelled, they could influence outcomes and will be explored in future work along with more realistic traffic settings.

# Conclusion

This paper introduced a Bayesian game-theoretic framework to model and mitigate deceptive behaviours in CAV interactions at unsignalised intersections, treating deception as a strategic decision under uncertainty rather than solely a security concern. The framework uses independent penalty functions for efficiency, comfort, and safety, dynamically adjusting based on deception levels and vehicle positions to balance performance and fairness. Simulations across different scenarios show that equilibrium-driven strategies improve coordination and overall utility, with the model demonstrating sensitivity to initial vehicle positions, leading to adaptive yielding behaviours. While our model provides a structured approach to belief-driven decision-making, it simplifies aspects such as sensor uncertainty, vehicle dynamics, and physical attributes. However, it offers a clear alternative to incentive-based and data-intensive approaches, with practical relevance for coordinating decisions at intersections in real time. These results motivate further research in more complex, uncertain, and heterogeneous traffic environments.

<div class="thebibliography">

00 A. Nikitas, S. Parkinson, M. Vallati, The deceitful Connected and Autonomous Vehicle: Defining the concept, contextualising its dimensions and proposing mitigation policies, Transport Policy, 1-10, 2022.

F. v. Wyk, Y. Wang, A. Khojandi, N. Masoud, Real-Time Sensor Anomaly Detection and Recovery in Connected Automated Vehicle Sensors, IEEE Trans on ITS, Vol. 21(3): 1264-1276, 2020.

Y. Fang, H. Min, X. Wu, W. Wang, X. Zhao, B. Martinez-Pastor, R. Teixeira, Anomaly diagnosis of connected autonomous vehicles: A survey, Information Fusion, Vol. 105, 2024.

Ch. Zhao, J. S. Gill, P. Pisu, G. Comert, Detection of False Data Injection Attack in Connected and Automated Vehicles via Cloud-Based Sandboxing, IEEE Trans. on ITS, 9078 - 9088, 2022.

G. Chen, T. Wu, X. Li, Y. Zhang, Secure and Safe Control of Connected and Automated Vehicles Against False Data Injection Attacks, IEEE Trans. on ITS, 12347 - 12360, 2024.

I. Koley, S. Adhikary, R. Rohit, S. Dey, A Framework for Evaluating Connected Vehicle Security against False Data Injection Attacks, 25th Euromicro Conference on Digital System Design (DSD), Spain, 2022.

X. Sun, F. R. Yu, P. Zhang, A Survey on Cyber-Security of Connected and Autonomous Vehicles (CAVs), IEEE Transactions on Intelligent Transportation Systems, Vol. 23(7): 6240 - 6259, 2022.

C. Wellens-Miles, R. Guo, N. Liu, S. Parkinson, M. Vallati, A Systematic Literature Review of Simulated Cyber Attacks on Vehicles and Urban Traffic Control, IEEE Transactions on Intelligent Transportation Systems, 2025.

Y. Deng, T. Zhang, G. Lou, X. Zheng, J. Jin, and Q. Han, Deep learning-based autonomous driving systems: A survey of attacks and defenses, IEEE Transactions on Industrial Informatics, 17(12): 7897–7912, 2021.

T. T. Nguyen, and V. J. Reddi, Deep reinforcement learning for cyber security, IEEE Trans on Neural Networks and Learning Systems, Vol. 34(8): 3779 - 3795, 2023.

Q. Xu, L. Zhang, X. Qin, Y. Zhou, A Novel Machine Learning-Based Trust Management Against Multiple Misbehaviours for Connected and Automated Vehicles, IEEE Trans. on ITS, 16775 - 16790, 2024.

A. Boualouache, T. Engel, A Survey on Machine Learning-Based Misbehaviour Detection Systems for 5G and Beyond Vehicular Networks, IEEE Communications Surveys & Tutorials, Vol. 25(2), 2023.

Y. Wang, N. Lyu, J. Wen, Game theory-based mandatory lane change model in intelligent connected vehicles environment, Applied Mathematical Modelling, Vol. 132: 146-165, 2024.

F. Guo, X. Han, K. Song, K. Jiang, D. Zhao, J. Hao, Game Theory-Based Harmonious Decision-Making for Autonomous Bus Lane Change, IEEE Trans on Intelligent Transportation Systems, 1-14, 2025.

L. Li, W. Zhao, C. Wang , Cooperative Merging Strategy Considering Stochastic Driving Style at on-Ramps: A Bayesian Game Approach, Automotive Innovation, Vol. 7: 312-334, 2024.

C. Wei, Y. He, H. Tian, Y. Lv, Game Theoretic Merging behaviour Control for Autonomous Vehicle at Highway On-Ramp, IEEE Transactions on Intelligent Transportation Systems, 21127 - 21136, 2022.

</div>

[^1]: $`^{1}`$Fatemeh Banaie, Simon Parkinson, and Mauro Vallati are with the University of Huddersfield, Huddersfield, United Kingdom. Mauro Vallati was supported by a UKRI Future Leaders Fellowship \[grant number MR/Z00005X/1\]. `f.banaieheravan@hud.ac.uk, s.parkinson@hud.ac.uk, m.vallati@hud.ac.uk`

[^2]: $`^{2}`$Esmaeil Babaei is with the Department of Computing and Mathematics, Manchester Metropolitan University, Manchester, United Kingdom. `e.babaei@mmu.ac.uk`
