---
title: "Optimising Dynamic Traffic Distribution for Urban Networks with Answer Set Programming"
authors: ["Matteo Cardellini", "Carmine Dodaro", "Marco Maratea", "Mauro Vallati"]
venue: "Theory Pract. Log. Program."
year: 2024
type: "journal"
doi: "10.1017/S1471068424000309"
url: "https://doi.org/10.1017/S1471068424000309"
volume: "24"
issue: "4"
pages: "825-843"
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:journals/tplp/CardelliniDMV24"
abstract: "Answer Set Programming (ASP) has demonstrated its potential as an effective tool for representing in a concise manner and reasoning about real-world problems. In this paper, we present an application in which ASP has been successfully used in the context of dynamic traffic distribution for urban networks, within a more general framework devised for solving such a real-world problem. In particular, ASP has been employed for the computation of the \"optimal\" routes for all the vehicles in the network. We also provide an empirical analysis of the performance of the whole framework, and of its part in which ASP is employed, on two European urban areas, which shows the viability of the framework and the contribution ASP can give."
---

> **Author accepted manuscript.** Matteo Cardellini, Carmine Dodaro, Marco Maratea, Mauro Vallati. Optimising Dynamic Traffic Distribution for Urban Networks with Answer Set Programming. Theory Pract. Log. Program., 2024.
> Published version: https://doi.org/10.1017/S1471068424000309

# Optimising Dynamic Traffic Distribution for Urban Networks with Answer Set Programming

Matteo Cardellini, Carmine Dodaro, Marco Maratea, Mauro Vallati

## Abstract

Answer Set Programming (ASP) has demonstrated its potential as an effective tool for representing in a concise manner and reasoning about real-world problems. In this paper, we present an application in which ASP has been successfully used in the context of dynamic traffic distribution for urban networks, within a more general framework devised for solving such a real-world problem. In particular, ASP has been employed for the computation of the "optimal" routes for all the vehicles in the network. We also provide an empirical analysis of the performance of the whole framework, and of its part in which ASP is employed, on two European urban areas, which shows the viability of the framework and the contribution ASP can give.

**Keywords:** Answer Set Programming, Optimization Problems, Traffic Distribution

# Introduction

Avoiding congestion and controlling traffic in urban scenarios is becoming nowadays of utmost importance due to the rapid growth of our cities’ population and vehicles. The effective control of urban traffic as a mean to mitigate congestion can be beneficial in an economic, environmental and health way. At the end of the 21st century, the world population is expected to increase to 10.9 Billion, adding well over 3 Billion people to the current population (Max Roser and Ortiz-Ospina 2013). This massive growth, which will directly translate in more vehicles roaming the streets of our cities, demands improvements in the transport infrastructure and a better utilisation of our roads for the purpose of avoiding congesting the network. Traffic jams have a negative impact on safety and fuel consumption, which directly translates to a higher cost for drivers and health issues for residents near highly trafficked roads, caused by bad air quality and noise pollution (Van Mierlo et al. 2004). Artificial Intelligence techniques, based on automated planning, have already been employed for optimising traffic flow, and more general in transportation (see, e.g., (Cardellini et al. 2021; Cenamor et al. 2014; Chrpa et al. 2016; Ramı́rez et al. 2018; Vallati et al. 2016; El Kouaiti et al. 2024)), with some benefits, but they fail to scale in the presence of large number of vehicles.

In this paper, we present an application in which Answer Set Programming (ASP) (Niemelä 1999; Baral 2003; Brewka et al. 2011; Gelfond and Lifschitz 1991) has been successfully used in the context of dynamic traffic distribution for urban networks, within a more general framework devised for solving such a real-world problem. The framework, which allows to efficiently optimise and simulate traffic flow in a large roads’ network with hundreds of vehicles, is composed of four phases: within the framework, ASP is employed for representing and reasoning about the optimisation of the flow of traffic inside a road network by finding the best combination (schedule) of routes for all the vehicles in the network. We have performed an analysis on real-world traffic data from two European urban areas in UK and Italy, utilising the state-of-the-art Urban Mobility Simulator <span class="smallcaps">sumo</span> (López et al. 2018) to keep track of the state of the network: the analysis tested the correctness of the solution, and proved the efficiency and capabilities of the presented solution to reduce the metrics considered, sometimes significantly. Moreover, it shows the contribution ASP gives in terms of performance and metrics: all instances of Milton Keynes and Bologna up to $`600`$ vehicles inside the network are solved, optimally, in a short time.

The paper is structured as follows. Section <a href="#sec:back" data-reference-type="ref" data-reference="sec:back">2</a> presents preliminaries about ASP. Then, Section <a href="#sec:case" data-reference-type="ref" data-reference="sec:case">3</a> introduces the problem and the solution framework. The last two phases of the framework, i.e., the optimisation via ASP and the mobility simulator, are presented in Section <a href="#sec:opt" data-reference-type="ref" data-reference="sec:opt">4</a> and Section <a href="#sec:exp" data-reference-type="ref" data-reference="sec:exp">5</a>, respectively, together with the experiments we performed on real data. The paper ends in Section <a href="#sec:related" data-reference-type="ref" data-reference="sec:related">6</a> and <a href="#sec:conc" data-reference-type="ref" data-reference="sec:conc">7</a> by discussing related work and by drawing some conclusions, respectively.

# Background on ASP

Answer Set Programming (ASP) is a programming paradigm developed in the field of non-monotonic reasoning and logic programming. In this section, we overview the language of ASP. More detailed descriptions and a more formal account of ASP, including the features of the language employed in this paper, can be found in (Brewka et al. 2011; Calimeri et al. 2020). Hereafter, we assume the reader is familiar with logic programming conventions.

#### **Syntax.**

Variables are strings starting with an uppercase letter, and constants are non-negative integers or strings starting with lowercase letters. A *term* is either a variable or a constant. A *standard atom* is an expression $`p(t_1, \ldots, t_n)`$, where $`p`$ is a *predicate* of arity $`n`$ and $`t_1, \ldots, t_n`$ are terms. An atom $`p(t_1, \ldots, t_n)`$ is ground if $`t_1, \ldots, t_n`$ are constants. A *ground set* is a set of pairs of the form $`\langle consts\! :\!conj \rangle`$, where $`consts`$ is a list of constants and $`conj`$ is a conjunction of ground standard atoms. A *symbolic set* is a set specified syntactically as $`\{Terms_1 : Conj_1; \cdots; Terms_t : Conj_t \}`$, where $`t>0`$, and for all $`i \in [1,t]`$, each $`Terms_i`$ is a list of terms such that $`|Terms_i| = k > 0`$, and each $`Conj_i`$ is a conjunction of standard atoms. A *set term* is either a symbolic set or a ground set. Intuitively, a set term $`\{X\! :\! a(X,c), p(X);Y\! :\! b(Y,m)\}`$ stands for the union of two sets: the first one contains the $`X`$-values making the conjunction $`a(X,c), p(X)`$ true, and the second one contains the $`Y`$-values making the conjunction $`b(Y,m)`$ true. An *aggregate function* is of the form $`f(S)`$, where $`S`$ is a set term, and $`f \in \{\#count, \#sum\}`$ is an *aggregate function symbol*. An *aggregate atom* is of the form $`f(S) \prec T`$, where $`f(S)`$ is an aggregate function, $`\prec\ \in \{<, \leq, >, \geq, \neq, =\}`$ is an operator, and $`T`$ is a term called guard. An aggregate atom $`f(S) \prec T`$ is ground if $`T`$ is a constant and $`S`$ is a ground set. An *atom* is either a standard atom or an aggregate atom. A *rule* $`r`$ has the following form:

<div class="center">

$`a_1 \ | \ \ldots \ | \ a_n \ \ensuremath{\mbox{\,$:$--}\,}\ b_1,\ldots, b_k, \ensuremath{not\ }b_{k+1},\ldots, \ensuremath{not\ }b_m.`$

</div>

where $`a_1,\ldots ,a_n`$ are standard atoms, $`b_1,\ldots ,b_k`$ are atoms, $`b_{k+1},\ldots ,b_m`$ are standard atoms, and $`n,k,m\geq 0`$. A literal is either a standard atom $`a`$ or its negation $`\ensuremath{not\ }a`$. The disjunction $`a_1 \ | \ \ldots  \ | \ a_n`$ is the *head* of $`r`$, while the conjunction $`b_1 , \ldots,  b_k, \ensuremath{not\ }b_{k+1} ,`$ $`\ldots, \ensuremath{not\ }b_m`$ is its *body*. Rules with empty body and with $`n=1`$ are called *facts*. Rules with empty head are called *constraints*. A variable that appears uniquely in set terms of a rule $`r`$ is said to be *local* in $`r`$, otherwise it is a *global* variable of $`r`$. An ASP program is a set of *safe* rules, where a rule $`r`$ is *safe* if the following conditions hold: *(i)* for each global variable $`X`$ of $`r`$ there is a positive standard atom $`\ell`$ in the body of $`r`$ such that $`X`$ appears in $`\ell`$, and *(ii)* each local variable of $`r`$ appearing in a symbolic set $`\{ \mathit{Terms}\! :\! \mathit{Conj}\}`$ also appears in a positive atom in $`\mathit{Conj}`$. A *weak constraint* (Buccafurri et al. 2000) $`\omega`$ is of the form:

<div class="center">

$`:\sim b_1,\ldots, b_k, \ensuremath{not\ }b_{k+1},\ldots, \ensuremath{not\ }b_m.\ [w@l]`$

</div>

where $`w`$ and $`l`$ are the weight and level of $`\omega`$, respectively. (Intuitively, $`[w@l]`$ is read as “weight $`w`$ at level $`l`$”, where the weight is the “cost” of violating the condition in the body of $`w`$, whereas levels can be specified for defining a priority among preference criteria). An ASP program with weak constraints is $`\Pi = \langle P,W \rangle`$, where $`P`$ is a program and $`W`$ is a set of weak constraints. A standard atom, a literal, a rule, a program or a weak constraint is *ground* if no variables appear in it.

#### **Semantics.**

Let $`P`$ be an ASP program. The *Herbrand universe* $`U_{P}`$ and the *Herbrand base* $`B _{P}`$ of $`P`$ are defined as usual. The ground instantiation $`G_P`$ of $`P`$ is the set of all the ground instances of rules of $`P`$ that can be obtained by substituting variables with constants from $`U_{P}`$. An *interpretation* $`I`$ for $`P`$ is a subset $`I`$ of $`B_{P}`$. A ground literal $`\ell`$ (resp., $`\ensuremath{not\ }\ell`$) is true w.r.t. $`I`$ if $`\ell \in I`$ (resp., $`\ell \not\in I`$), and false (resp., true) otherwise. An aggregate atom is true w.r.t. $`I`$ if the evaluation of its aggregate function (i.e., the result of the application of $`f`$ on the set $`S`$) w.r.t. $`I`$ satisfies the guard; otherwise, it is false. A ground rule $`r`$ is *satisfied* by $`I`$ if at least one atom in the head is true w.r.t. $`I`$ whenever all conjuncts of the body of $`r`$ are true w.r.t. $`I`$. A model is an interpretation that satisfies all rules of a program. Given a ground program $`G_P`$ and an interpretation $`I`$, the *reduct* (Faber et al. 2011) of $`G_P`$ w.r.t. $`I`$ is the subset $`G_P^I`$ of $`G_P`$ obtained by deleting from $`G_P`$ the rules in which a body literal is false w.r.t. $`I`$. An interpretation $`I`$ for $`P`$ is an *answer set* (or stable model) for $`P`$ if $`I`$ is a minimal model (under subset inclusion) of $`G_P^I`$ (i.e., $`I`$ is a minimal model for $`G_P^I`$) (Faber et al. 2011). Given a program with weak constraints $`\Pi = \langle P,W \rangle`$, the semantics of $`\Pi`$ extends from the basic case defined above. Thus, let $`G_{\Pi} = \langle G_P,G_W \rangle`$ be the instantiation of $`\Pi`$; a constraint $`\omega \in G_W`$ is violated by an interpretation $`I`$ if all the literals in $`\omega`$ are true w.r.t. $`I`$. An *optimum answer set* for $`\Pi`$ is an answer set of $`G_P`$ that minimises the sum of the weights of the violated weak constraints in $`G_W`$ in a prioritised way.

#### **Syntactic shortcuts.**

In the following, we also use *choice rules* of the form $`\{p\}`$, where $`p`$ is an atom. Choice rules can be viewed as a syntactic shortcut for the rule $`p\ | \ p'`$, where $`p'`$ is a fresh new atom not appearing elsewhere in the program, meaning that the atom $`p`$ can be chosen as true.

# Case Study and Proposed Solution Framework

In this section, we present our case study about dynamic traffic distribution for urban networks, and the solution framework we propose, in two separate subsections.

## Problem Description

Urban traffic routing aims to mitigate traffic congestion by navigating the vehicles and recommending less-congested routes, hence supporting a better use of the capacity of the urban network. Recent advances in connected autonomous vehicles (CAVs) technology provide an opportunity for routing approaches to be increasingly practicable and to revolutionise the field, as the communication capabilities of CAVs can allow roadside agents to collect real-time traffic information, and can support real-time communication between the vehicle and a centralised traffic control system (Shladover 2018; Vallati and Chrpa 2018). A centralised approach aims to provide the optimal routes for each CAV from the perspective of the traffic management centre, with the clear benefit of having a holistic vision of the controlled urban region. In other words, the centralised approach allows considering both the dynamic system optimal principle (Merchant and Nemhauser 1978) and the dynamic user optimal principle (Friesz et al. 1989) when routing vehicles, and the trade-off between the two according to traffic conditions.

In this work, we consider a centralised scenario where a controller oversees receiving as input the network structure, the list of incoming new *controlled* vehicles and the position of all the *simulated* vehicles which have already a route inside the network, and provides a route that minimises the overall congestion of the network considering the dynamic aspects of traffic. We assume that vehicles entering the controlled region communicate to the controller their destination and their current path, via an existing Vehicular Ad-hoc Network (VANET) (Cucor 2021), and the controller assesses the network status in terms of expected or recorded congestion, and returns a route to the vehicle under the form of a sequence of links to follow (Shahi et al. 2020). The vehicle then follows the given path, and such path can be considered by the traffic controller for informing the routing of future incoming vehicles.

## The Solution Framework

<figure id="fig:instanced" data-latex-placement="t!">
<embed src="figures/RiskFrameworkInstanced.eps" style="width:100.0%" />
<figcaption>The solution framework.</figcaption>
</figure>

Figure <a href="#fig:instanced" data-reference-type="ref" data-reference="fig:instanced">1</a> presents our solution framework and its four components. In the following, we describe the first two components, i.e., the Network Analyser and the Domain Independent Search, while the last two components will be presented in Sections <a href="#sec:opt" data-reference-type="ref" data-reference="sec:opt">4</a> and <a href="#sec:exp" data-reference-type="ref" data-reference="sec:exp">5</a>, respectively.

#### **Network Analyser.**

The purpose of the Network Analyser component is to simplify the topology of the network. It takes several inputs, including the network structure represented as an XML file, the list of incoming new vehicles, and the positions of vehicles that already have a route within the network. It then generates a simplified logical representation that describes the network, creating a model of the search space where viable solutions can be found in the next phase. To achieve this, the Network Analyser employs a *preprocessor* that is specifically designed to build an internal model of the road network. The preprocessor performs various tasks to simplify the network. For instance, it joins small streets together and simplifies the intersections in roundabouts. Additionally, it removes streets from the network that cannot be used by vehicles, such as no-traffic zones or streets reserved for public transportation.

It is important to highlight a technical detail implemented by the processor. The output of the Network Analyser serves as input for the Domain Independent Search component and, subsequently, to the ASP Optimiser component. Since these components need to capture the complete flow of traffic, they must be time-dependent. To achieve accurate time-dependent analysis, it is crucial to discretise time into steps that are both small enough to capture real traffic nuances and large enough to allow for efficient planning. (In our case study, the time step duration is set to 5 seconds.) This discretisation step has an impact on the network’s topology. For example, in most of the existing traffic simulation tools, a roundabout comprises multiple small streets that connect all incoming and outgoing streets at various intersections. However, representing each small street individually during the optimisation phase would not be accurate, as each one would need to be accounted for in the discretisation step. To address this, the preprocessor combines the small streets that connect the incoming and outgoing streets of the roundabout. This merging creates longer streets that can more realistically model the flow of traffic within the discretised time steps. As a result of this grouping, a single street is represented multiple times in the network. Ensuring that the total capacity of the roundabout is respected becomes the responsibility of the optimiser, which will ensure that the maximum number of vehicles inside the roundabout will be respected.

#### **Domain Independent Search.**

The Domain Independent Search component receives the simplified network representation generated by the Network Analyser as input. Its main purpose is to identify and output suitable routes for vehicles entering the network and determine the time ranges in which these vehicles will enter or exit each street along their routes. The origin and destination of each approaching vehicle are known in advance, and the framework aims to find high-quality routes that connect these two points. To achieve this, the search phase computes all possible (acyclic) paths in the network graph that connect the source and target streets for each entering vehicle. However, in large and complex maps, this would result in an unmanageable number of routes. To tackle this, the component takes an additional step by grouping similar routes together and selecting the top $`k`$ shortest from each group, with $`k`$ a parameter. This ordering and selection process enables the subsequent component, the ASP Optimiser, to have diverse routes to handle traffic more effectively. Indeed, for the execution of the ASP Optimiser component, it is crucial to compute time ranges in advance for when vehicles could enter and exit the streets along their routes. This computation serves two purposes: speeding up the simulation of traffic flow and reducing overall computation time. By utilising the knowledge of all the vehicles’ routes within the network and their expected positions at each time step (as determined when the vehicles are approaching the network), it becomes possible to compute time ranges for the entrance and exit timings in every street of a potential route. Essentially, the minimum time at which a vehicle can enter or exit a street on a route can be computed by assuming no traffic congestion, meaning the vehicle is not slowed down and streets are traversed at maximum speed. On the other hand, the maximum exit time can be determined by analysing the number of vehicles in the street at its minimum entry time: *(i)* if the number of vehicles inside the street is below its capacity, the speed within the street can be considered inversely proportional to the number of vehicles; *(ii)* if the street is congested with vehicles, a maximum exit time can be computed by estimating how long it will take for the queue of vehicles to clear.

A selection, according to a heuristic, of the generated routes are then passed to the third component of the architecture, the ASP Optimiser, dealing with optimisation of the routes.

# ASP for the Optimisation Phase

In the section, we detail the third component of the solution framework, referred to as ASP Optimiser, which has the role to select the best route for each vehicle entering the network. Specifically, the input of the component is a set of ASP facts, referred to, in the following, as Data Model, and it uses an ASP encoding to compute the best route for every vehicle approaching the network.

#### **Data Model.**

The data model consists of the following atoms:

- `streetOnRoute(S,R,MIN,MAX)` represents the relationship between street `S` and route `R`. The variables `MIN` and `MAX` define the expected time range for a vehicle starting at $`t=0`$ to traverse route `R` and enter street `S`.

- `link(S1,S2)` indicates that there is a connection from street `S1` to street `S2`.

- `vehicle(V,T)` defines the presence of a vehicle `V` of type `T` on the map. `T` can be either `con` (*controlled* vehicle) or `sim` (*simulated* vehicle). We remind that a controlled vehicle is a new vehicle without a predefined route, while a simulated vehicle already has a set route, and the system only needs to track its presence on the map.

- `origin(V,FROM)` designates street `FROM` as the starting point of vehicle `V` during the planning process. For *controlled* vehicles, the origin represents the street where the vehicle first enters the map. Similarly, `destination(V,TO)` specifies street `TO` as the final destination that will take the vehicle `V` outside the map.

- `possibleRouteOfVehicle(V,R)` indicates that vehicle `V` can follow route `R` to move from its origin to its destination. For simulated vehicles, there will be only one possible rout available, determined when the vehicle entered the network. However, for controlled vehicles, this atom represents a subset of all possible routes from the origin to the destination (as discussed in the previous section).

- `time(T)` represents the time unit used for scheduling, ranging from $`0`$ to the maximum horizon when all vehicles have left the network.

- `capacity(S,N)` denotes the capacity of street `S`, with `N` indicating the capacity value.

- `trafficTravelTime(K,S,T)` represents the time required to traverse street `S` under different traffic conditions. The variable `K` can take values of `heavy`, `medium`, or `low`, indicating traffic levels of 15 km/h, 30 km/h, or 45 km/h, respectively, based on the length of the street.

- `maxTrafficTravelTime(S,T)` models the time it would take to clear the street in case of congestion when it reaches its maximum capacity.

- `trafficThreshold(K,S,MIN,MAX)` defines the range $`(\texttt{MIN}, \texttt{MAX}]`$ of vehicles in street `S` that categorise `heavy`, `medium`, and `low` traffic, corresponding to the traffic levels mentioned in the previous points.

- `roundabout(R,C)` indicates the existence of a roundabout `R` with a maximum capacity of `C`, applicable to all streets within the roundabout.

- `streetInRoundabout(SS,R)` indicates that the simplified (result of original street’s grouping) street `SS` is part of the roundabout `R`.

- `cost(R,V,N)` is the cost `N` associated with running route `R` for vehicle `V`.

The output of the ASP Optimiser consists of the following atoms:

- `solutionRoute(V,R)` assigns a route `R` to the vehicle `V`.

- `enter(V,S,IN)` and `exit(V,S,OUT)` specify the times when a simulated vehicle `V` enters and exits street `S`. We remind that an upper and lower bound of these values is determined in the Search phase and provided as input through the atom `streetOnRoute(.,.,.,.)`.

<figure id="enc" data-latex-placement="t!">
<div class="asp">
<p><math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow></mrow><annotation encoding="application/x-tex">\label{enc:guessRoute1}</annotation></semantics></math> <span>solutionRoute(V,R): possibleRouteOfVehicle(V,R)</span> = 1 :- vehicle(V,con). <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow></mrow><annotation encoding="application/x-tex">\label{enc:guessRoute0}</annotation></semantics></math> solutionRoute(V,R) :- possibleRouteOfVehicle(V,R), vehicle(V,sim). <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow></mrow><annotation encoding="application/x-tex">\label{enc:guessEnter}</annotation></semantics></math> <span>enter(V,S,T) : time(T), T=MIN..MAX</span> = 1 :- vehicle(V,con), solutionRoute(V,R), streetOnRoute(S,R,MIN,MAX), not origin(V,S). <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow></mrow><annotation encoding="application/x-tex">\label{enc:enterOrigin}</annotation></semantics></math> enter(V,S,0) :- origin(V,S). <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow></mrow><annotation encoding="application/x-tex">\label{enc:guessExit}</annotation></semantics></math> <span>exit(V,S,T) : time(T), T=IN+1..IN+MAX</span> = 1 :- vehicle(V,con), enter(V,S,IN), maxTrafficTravelTime(S,MAX). <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow></mrow><annotation encoding="application/x-tex">\label{enc:nVehicleOnStreet}</annotation></semantics></math> nVehicleOnStreet(S,T,N) :- enter(_,S,T), N = #sum<span>1,V: enter(V,S,IN), IN &lt;= T; -1,V: exit(V,S,OUT), OUT &lt;= T</span>. <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow></mrow><annotation encoding="application/x-tex">\label{enc:travelTimeHeavy}</annotation></semantics></math> travelTime(S,T,X) :- enter(_,S,T), nVehicleOnStreet(S,T,N), trafficThreshold(heavy,S,A,_), N &gt;= A, trafficTravelTime(heavy,S,X). <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow></mrow><annotation encoding="application/x-tex">\label{enc:travelTimeMedium}</annotation></semantics></math> travelTime(S,T,X) :- enter(_,S,T), nVehicleOnStreet(S,T,N), trafficThreshold(medium,S,A,B), N &gt;= A, N &lt; B, trafficTravelTime(medium,S,X). <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow></mrow><annotation encoding="application/x-tex">\label{enc:travelTimeLight}</annotation></semantics></math> travelTime(S,T,X) :- enter(_,S,T), nVehicleOnStreet(S,T,N), trafficThreshold(low,S,_,B), N &lt; B, trafficTravelTime(low,S,X). <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow></mrow><annotation encoding="application/x-tex">\label{enc:constrTravelTime}</annotation></semantics></math> :- vehicle(V,con), exit(V,S,OUT), enter(V,S,IN), travelTime(S,IN,X), OUT &lt; IN + X. <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow></mrow><annotation encoding="application/x-tex">\label{enc:constrLink}</annotation></semantics></math> :- vehicle(V,con), exit(V,S1,OUT1), enter(V,S2,IN2), link(S1,S2), IN2 != OUT1. <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow></mrow><annotation encoding="application/x-tex">\label{enc:constrCapacity}</annotation></semantics></math> :- enter(V,S,T), vehicle(V,con), capacity(S,MAX), nVehicleOnStreet(S,T,N), N &gt; MAX. <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow></mrow><annotation encoding="application/x-tex">\label{enc:constrRoundabout}</annotation></semantics></math> :- enter(V,SR,T), streetInRoundabout(SR,R), vehicle(V,_), roundabout(R,MAX), #sum<span>X,S: nVehicleOnStreet(S,T,X), streetInRoundabout(S,R)</span> &gt; MAX. <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow></mrow><annotation encoding="application/x-tex">\label{enc:optCost}</annotation></semantics></math> :  solutionRoute(V,R), vehicle(V,con), cost(V,R,N). [N@2] <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow></mrow><annotation encoding="application/x-tex">\label{enc:optExit}</annotation></semantics></math> :  destination(V,S), exit(V,S,T). [T@1]</p>
</div>
<figcaption>ASP Encoding used during optimisation.</figcaption>
</figure>

#### **ASP Encoding.**

Figure <a href="#enc" data-reference-type="ref" data-reference="enc">2</a> presents the rules utilised in the ASP encoding. Rule $`r_{\ref{enc:guessRoute1}}`$ defines the atom `solutionRoute`, which, for every *controlled* vehicle, selects exactly one route among the different selected routes (computed during the *Search* phase) that transport the vehicle from its origin to its destination. On the other hand, rule $`r_{\ref{enc:guessRoute0}}`$ assigns the `solutionRoute` for *simulated* vehicles to be the route they are already following. Rule $`r_{\ref{enc:guessEnter}}`$ computes an entry time within the minimum and maximum range for each *controlled* vehicle, as determined in the *Search* phase. For the first street of origin, rule $`r_{\ref{enc:enterOrigin}}`$ enforces an entry time of zero. Similarly, rule $`r_{\ref{enc:guessExit}}`$ determines the exit time for vehicles at each street in their route. The atom `nVehicleOnStreet(S,T,N)` is defined by rule $`r_{\ref{enc:nVehicleOnStreet}}`$ to count the number of vehicles on street `S` at time `T`. This atom is then used in rules $`r_{\ref{enc:travelTimeHeavy}}`$ to $`r_{\ref{enc:travelTimeLight}}`$ to compute the `travelTime(S,T,X)` atom, representing the time (`X`) required for a vehicle to traverse the entire length of street `S` under different traffic conditions: heavy, medium, or low. These computations assume that the vehicle enters street `S` at time `T`. Constraint $`r_{\ref{enc:constrTravelTime}}`$ enforces that once a vehicle enters a street, it must remain on it for at least the amount of time specified by the `travelTime(.,.,.)` atom. This constraint serves as a lower-bound restriction, as the vehicle may remain congested and depart later. Constraint $`r_{\ref{enc:constrLink}}`$ establishes an order among the streets within a route. Constraints $`r_{\ref{enc:constrCapacity}}`$ and $`r_{\ref{enc:constrRoundabout}}`$ ensure that vehicles adhere to street capacities and roundabout restrictions, respectively. The weak constraint $`r_{\ref{enc:optCost}}`$ optimises the cost of each route for *controlled* vehicles. In cases where two solutions yield the same cost, weak constraint $`r_{\ref{enc:optExit}}`$ resolves the tie by favouring the scheduling that enables vehicles to reach their destinations more quickly. The ASP encoding and some solution examples can be found in the following repository: <https://github.com/matteocarde/asp-traffic>.

# Experiments, Monitoring, and Execution

For the last phase of the framework (*Mobility Simulator*), we have employed <span class="smallcaps">sumo</span> (López et al. 2018), which is a state-of-the-art Urban Mobility Simulator to monitor the state of the network, execute the computed optimal solution plan, and verify its quality through the computation of Key Performance Indicators (KPIs), such as *Total Duration* (i.e., the time the last vehicle exits the network), *Average Route Length, Speed, Duration, Waiting Time* (i.e., the time vehicles spend in queues) and *Depart Delay* (i.e., time vehicles spend waiting for the road to free to enter the network). This phase takes the responsibility for executing the optimal plan found by the ASP Optimiser and to account for all the real-world (*microscopic*) nuances not modelled in the previous phases. For example, we leave to this component the job of simulating the flow of traffic light at intersections, cadenced by the switching phases of traffic lights. The overtakes among vehicles, the use of lanes, and the order in which vehicles are queued in traffic, are other aspects overlooked in the previous phases, in which the streets are considered as buckets with no particular order between them and the managed aspect is how much each vehicle will occupy (on average) the single street. Given the fact that the previous steps reason with an abstracted representation of the problem to solve, it is possible that the execution of the plan leads to a state of the world that is different from the expected one. For instance, some roads expected to have free flows of vehicles can be congested, and there can be vehicles queuing at junctions because of particularly long red phases. These discrepancies are provided as feedback to the Domain Independent Search, that takes them into account to define the current state of the network. Further, there may be significant disruptions that are modifying the viability of part of the network. For instance, a car accident can happen (they can be simulated in <span class="smallcaps">sumo</span> by modifying the behaviour of drivers): this kind of events can reduce the capacity of roads, or completely block portions of the network, according to severity. This information is fed back to the Network Analyser to update its internal representation of the network and of the links.

<figure id="fig:bologna" data-latex-placement="t!">
<figure id="fig:milton-keynes">
<embed src="figures/MiltonKeynes.eps" />
<figcaption>Milton Keynes</figcaption>
</figure>
<figure id="fig:bologna">
<img src="figures/Bologna.png" />
<figcaption>Bologna</figcaption>
</figure>
<figcaption>The considered <span class="smallcaps">sumo</span> model of the central Milton Keynes (left) and Bologna (right) urban areas.</figcaption>
</figure>

## Empirical Settings and Results

We assess the proposed approach using <span class="smallcaps">sumo</span> and by considering two scenarios: Bologna and Milton Keynes. The Bologna (Bieker et al. 2014) scenario considers the $`7^{th}`$ city in Italy by population ($`400,000`$ person approx.). The considered area was constructed around the “Andrea Costa” road in Bologna, in which the football stadium is located. The network, represented in Fig. <a href="#fig:bologna" data-reference-type="ref" data-reference="fig:bologna">5</a>, includes more than $`110`$ junctions and more than $`170`$ links. The total length of the modelled links is more than $`33`$ kilometres. The scenario includes the demand for Bologna’s peak hour (8am – 9am) in which $`8,620`$ vehicles roam the network, in some days of November 2008. The interested reader is referred to (Bieker et al. 2014) for a detailed description of how the network was constructed.

The Milton Keynes scenario considers the largest town in Buckinghamshire, United Kingdom, with a population of approximately $`230,000`$ person. A diagram of the considered network is shown in Fig. <a href="#fig:milton-keynes" data-reference-type="ref" data-reference="fig:milton-keynes">3</a>: it covers an area of approximately $`2.9`$ square kilometres. The network includes more than $`25`$ junctions and more than $`50`$ links. The total length of the modelled links is more than $`45`$ kilometres. The model simulates the morning rush hour, and has been built by considering historical traffic data collected between 8am and 9am on non-holiday weekdays. Data has been provided by the Milton Keynes Council, and gathered by sensors distributed in the region between December 2015 and December 2016. Traffic signal control information has been provided by the Council. The model has been calibrated and validated. During the morning rush hour, $`1,900`$ vehicles are entering the controlled region, and the main traffic flows are from North to South-East, and from West to East. This is because large residential areas are located at the North and West of the modelled region.

Our approach uses the TraCI interface[^1] (Wegener et al. 2008) to interact with the <span class="smallcaps">sumo</span> simulation environment, to get the current network status, communicate with approaching vehicles, and inform vehicles of re-routing. In both scenarios, the simulation is run until all the vehicles left the network. For each set of experiments, the simulation is run five times and results are averaged. All the experiments were run on a MacBook Pro with a 2.5 GHz Intel Core i7 quad-core, with 16 GB of RAM.

<table id="tab:empirical-results">
<caption>Performance of real traffic data coming from the Milton Keynes and Bologna’s urban area, and the same vehicles routed using the proposed approach.</caption>
<thead>
<tr>
<th style="text-align: left;"></th>
<th colspan="2" style="text-align: center;">Milton Keynes</th>
<th style="text-align: center;"></th>
<th colspan="2" style="text-align: center;">Bologna</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span>2-3</span></td>
<td style="text-align: center;">Real</td>
<td style="text-align: right;">Our approach</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">Real</td>
<td style="text-align: right;">Our approach</td>
</tr>
<tr>
<td style="text-align: left;"><span>2-2</span> Total Duration [s]</td>
<td style="text-align: right;">15.729</td>
<td style="text-align: right;">5.065</td>
<td style="text-align: center;"></td>
<td style="text-align: right;">5.692</td>
<td style="text-align: right;">5.647</td>
</tr>
<tr>
<td style="text-align: left;">Avg. Route Length [m]</td>
<td style="text-align: right;">2 465</td>
<td style="text-align: right;">2 107</td>
<td style="text-align: center;"></td>
<td style="text-align: right;">1 636</td>
<td style="text-align: right;">1 678</td>
</tr>
<tr>
<td style="text-align: left;">Avg. Speed [m/s]</td>
<td style="text-align: right;">2.49</td>
<td style="text-align: right;">5.28</td>
<td style="text-align: center;"></td>
<td style="text-align: right;">6.37</td>
<td style="text-align: right;">6.58</td>
</tr>
<tr>
<td style="text-align: left;">Avg. Duration [s]</td>
<td style="text-align: right;">3 718.95</td>
<td style="text-align: right;">515.82</td>
<td style="text-align: center;"></td>
<td style="text-align: right;">283.93</td>
<td style="text-align: right;">281.13</td>
</tr>
<tr>
<td style="text-align: left;">Avg. Waiting Time [s]</td>
<td style="text-align: right;">3 132.36</td>
<td style="text-align: right;">259.39</td>
<td style="text-align: center;"></td>
<td style="text-align: right;">97.96</td>
<td style="text-align: right;">95.33</td>
</tr>
<tr>
<td style="text-align: left;">Avg. Depart Delay [s]</td>
<td style="text-align: right;">791.78</td>
<td style="text-align: right;">55.69</td>
<td style="text-align: center;"></td>
<td style="text-align: right;">192.23</td>
<td style="text-align: right;">188.33</td>
</tr>
</tbody>
</table>

To empirically assess the performance of the proposed framework, in this paragraph, we compare real traffic data of the Milton Keynes and Bologna urban areas with a simulation in which the same vehicles are routed using our proposed approach. Table <a href="#tab:empirical-results" data-reference-type="ref" data-reference="tab:empirical-results">1</a> shows a comparison between the two approaches in terms of a number of traditionally considered KPIs, that focus on delay, waiting time, speed, and path duration. As it can be seen from the comparison, in the Milton Keynes urban area, the proposed approach can greatly increase the overall performance of the network, spreading traffic and reducing congestion, increasing the average speed of vehicles and allowing the network to free faster. In Bologna, instead, the KPIs are only slightly increased with respect to the ones computed on real traffic data, but still showing how our proposed approach can capture all the nuances of urban traffic control and to deal with the risk of congesting the network. The high differences in improvement which can be seen in Milton Keys with respect to Bologna can be explained by the two very different topologies of the networks. As it can be seen, in Milton Keynes (Figure <a href="#fig:milton-keynes" data-reference-type="ref" data-reference="fig:milton-keynes">3</a>) the streets form a sort of *Manhattan Grid* in which parallel streets are more or less equal in terms of number of lanes, length, and intersections. For this reason, a car entering the network has a plethora of possible routes to choose, which are more or less of the same length, giving the possibility to better spread the traffic through the whole map. In Bologna (Figure <a href="#fig:bologna" data-reference-type="ref" data-reference="fig:bologna">5</a>), instead, it can be noted how streets in the outer ring are more structured to deal with traffic (with a high number of lanes and roundabouts to reduce traffic), while streets at the centre of the map (which constitute the residential area) have mostly one lane and a high number of intersections. For this reason, vehicles have a smaller number of promising routes to choose from, leaving no choice to the planner to let vehicles move through the streets of the outer ring.

## ASP Evaluation

We now evaluate the ASP encoding presented in Figure <a href="#enc" data-reference-type="ref" data-reference="enc">2</a> in terms of capacity to rapidly find a high-quality solution to the routing of new vehicles inside the network. Every time one vehicle approaches the network, the Network Analyser calls the Domain Independent Search, and then the ASP Optimiser is invoked to find optimal routes for the approaching vehicles. The discretisation step has been set to $`5`$ seconds according to some preliminary experiments. As ASP Optimiser, we employed <span class="smallcaps">Clingo</span> configured with the option `--parallel-mode=2` which executes the task in two threads, one using the Branch and Bound algorithm (Gebser et al. 2015), and one using the Unsatisfiable Core algorithm (Andres et al. 2012). (This approach has already been proven effective in other application domains, e.g., (Cardellini et al. 2024)). Figure <a href="#fig:scalability" data-reference-type="ref" data-reference="fig:scalability">6</a> presents the scalability results and dimensionality for the network of Milton Keynes and Bologna. It shows the correlation between the solving time of <span class="smallcaps">Clingo</span> (Top) and the number of vehicles which roam the network (Bottom). The x-axis is grouped in bins of $`50`$, and the histogram below shows the number of instances (i.e., each time a new vehicle enters the network) for each bin. The instances of Milton Keynes and Bologna with less than $`600`$ vehicles can all be solved optimally within 30 seconds (actually, in the majority of cases, in less than $`10`$ seconds). When the dimensionality increases, the solver can still find optimal solutions in most of the cases (the median of the boxplot is always under 30 seconds), but for some instances the cut-off time is reached, and a suboptimal solution is returned. As shown in Table <a href="#tab:empirical-results" data-reference-type="ref" data-reference="tab:empirical-results">1</a>, this approach can still improve the performances inside the networks.

<figure id="fig:scalability" data-latex-placement="t!">
![](figures/together.png)
<figcaption>(Top) Boxplot of the solving time of <span class="smallcaps">Clingo</span> in correlation with the number of vehicles inside the networks. (Bottom) Histogram representing the number of instances w.r.t. the number of vehicles inside the map. In the two charts, the x-axis has been clustered in bins of <math display="inline" xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mn>50</mn><annotation encoding="application/x-tex">50</annotation></semantics></math>.</figcaption>
</figure>

# Related Work

One of the most common methods in the literature to optimise traffic flow in road networks is to schedule traffic light switching phases, or *signal phase plans (SPPs)*, with the aim of minimising vehicles’ delay (Dotoli et al. 2006; Papageorgiou et al. 2003). The well-known real time adaptive traffic control system SCOOT (Bretherton 1990), for example, makes use of this methodology and is used extensively throughout Europe and the United Kingdom. Unfortunately, managing only the switching phases of traffic lights has some limitations: the only metric which is controllable and optimisable is the waiting time at intersections (which has a direct impact on the total travel time of vehicles) but is not straightforwardly expandable to consider other metrics (e.g., fuel consumption). Moreover, the (*macroscopic*) point of view of traffic lights, which manages the flow of traffic modelling incoming and outgoing lanes as queues of vehicles, does not allow for a more detailed (*microscopic*) consideration of the single vehicles and their routes inside the network. Microscopic simulation models have been largely discarded in the literature due to their high complexity and low scalability. In this paper, we leverage ASP, coupled with domain-dependent optimisations, to model the traffic flow of hundreds of vehicles inside large European cities from a *microscopic* perspective.

The use of AI techniques in road transportation was shown to be effective in optimising traffic flows (Abduljabbar et al. 2019; Miles and Walker 2006). For instance, (Vallati et al. 2016) introduced a *mixed discrete-continuous planning* (Fox and Long 2006) approach for reducing congestion through traffic signal optimisation. (Chrpa et al. 2016), instead, used a *temporal planning* approach for managing traffic, through a *microscopic* perspective, intending to reduce air pollution and respect air quality limitations. Other instances of urban traffic problems solved with automated planning technologies can be found in (Cenamor et al. 2014). Even if automated planning has been beneficial in efficiently solving several real-world problems in transportation (Cardellini et al. 2021; Ramı́rez et al. 2018), the main point of failure is the ability to scale in the presence of large number of vehicles and the limited capabilities of generating optimised solutions, which are instead not issues for our approach.

Noteworthy, ASP has already been used in this context. (Eiter et al. 2020) improve SCOOT for dynamically adjusting traffic signals via ASP. They employ sumo for simulation, but do not rely on historical data. Our works focus on different aspects of traffic control, i.e., the distribution of connected vehicles. In railway, (Abels et al. 2021) deal with the train scheduling problem, with a hybrid solution as done by (Ramı́rez et al. 2018), which integrates ASP and difference logic, tested on real-world instances crafted by domain experts at Swiss Federal Railways. (Beck et al. 2012) use ASP to address the management of inconsistent traffic regulations, such as incorrect sign postings or software errors during data acquisition.

# Conclusion

In this paper, we presented a framework for dealing with the problem of dynamic traffic distribution for urban networks. The approach relies on ASP for the computation of the optimal routes, that can significantly contribute to improving the KPIs on the considered real-world data of two urban areas in the UK and Italy. Future work will focus on extending the approach to address cases where vehicles do not follow the provided instructions, and on enhancing the encoding to consider traffic lights.

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-abduljabbar2019applications" class="csl-entry">

Abduljabbar, Rusul, Hussein Dia, Sohani Liyanage, and Saeed Asadi Bagloee. 2019. “Applications of Artificial Intelligence in Transport: An Overview.” *Sustainability* 11 (1): 189.

</div>

<div id="ref-DBLP:journals/tplp/AbelsJOSTW21" class="csl-entry">

Abels, Dirk, Julian Jordi, Max Ostrowski, Torsten Schaub, Ambra Toletti, and Philipp Wanko. 2021. “Train Scheduling with Hybrid Answer Set Programming.” *Theory and Practice of Logic Programming* 21 (3): 317–47.

</div>

<div id="ref-DBLP:conf/iclp/AndresKMS12" class="csl-entry">

Andres, Benjamin, Benjamin Kaufmann, Oliver Matheis, and Torsten Schaub. 2012. “Unsatisfiability-Based Optimization in Clasp.” *Proc. Of ICLP Technical Communications*, LIPIcs, vol. 17: 211–21.

</div>

<div id="ref-baral2003" class="csl-entry">

Baral, Chitta. 2003. *Knowledge Representation, Reasoning and Declarative Problem Solving*. Cambridge University Press.

</div>

<div id="ref-DBLP:conf/jelia/BeckEK12" class="csl-entry">

Beck, Harald, Thomas Eiter, and Thomas Krennwallner. 2012. “Inconsistency Management for Traffic Regulations: Formalization and Complexity Results.” *Proc. Of JELIA*, LNCS, vol. 7519: 80–93.

</div>

<div id="ref-dlr89354" class="csl-entry">

Bieker, Laura, Daniel Krajzewicz, Antonio Pio Morra, Carlo Michelacci, and Fabio Cartolano. 2014. “<span class="nocase">Traffic simulation for all: a real world traffic scenario from the city of Bologna</span>.” *Sumo*.

</div>

<div id="ref-bretherton1990scoot" class="csl-entry">

Bretherton, R. D. 1990. “SCOOT Urban Traffic Control System — Philosophy and Evaluation.” *IFAC Proceedings Volumes* 23 (2): 237–39.

</div>

<div id="ref-DBLP:journals/cacm/BrewkaET11" class="csl-entry">

Brewka, Gerhard, Thomas Eiter, and Miroslaw Truszczynski. 2011. “Answer Set Programming at a Glance.” *Communications of the ACM* 54 (12): 92–103.

</div>

<div id="ref-DBLP:journals/tkde/BuccafurriLR00" class="csl-entry">

Buccafurri, Francesco, Nicola Leone, and Pasquale Rullo. 2000. “<span class="nocase">Enhancing Disjunctive Datalog by Constraints</span>.” *IEEE Transactions on Knowledge and Data Engineering* 12 (5): 845–60.

</div>

<div id="ref-DBLP:journals/tplp/CalimeriFGIKKLM20" class="csl-entry">

Calimeri, Francesco, Wolfgang Faber, Martin Gebser, et al. 2020. “ASP-Core-2 Input Language Format.” *Theory and Practice of Logic Programming* 20 (2): 294–309.

</div>

<div id="ref-tplp_maugeri_2023" class="csl-entry">

Cardellini, Matteo, Paolo De Nardi, Carmine Dodaro, et al. 2024. “Solving Rehabilitation Scheduling Problems via a Two-Phase ASP Approach.” *Theory and Practice of Logic Programming* 24 (2): 344–67.

</div>

<div id="ref-cardellini2021station" class="csl-entry">

Cardellini, Matteo, Marco Maratea, Mauro Vallati, Gianluca Boleto, and Luca Oneto. 2021. “In-Station Train Dispatching: A PDDL+ Planning Approach.” *Proc. Of ICAPS*, 450–58.

</div>

<div id="ref-cenamor2014planning" class="csl-entry">

Cenamor, Isabel, Lukáš Chrpa, Falilat Jimoh, Thomas L McCluskey, and Mauro Vallati. 2014. “Planning & Scheduling Applications in Urban Traffic Management.” *Proc. Of PlanSIG 2014*.

</div>

<div id="ref-chrpa2016automated" class="csl-entry">

Chrpa, Lukás, Daniele Magazzeni, Keith McCabe, Thomas Leo McCluskey, and Mauro Vallati. 2016. “Automated Planning for Urban Traffic Control: Strategic Vehicle Routing to Respect Air Quality Limitations.” *Intelligenza Artificiale* 10 (2): 113–28.

</div>

<div id="ref-CUCOR20211312" class="csl-entry">

Cucor, Boris. 2021. “Outlines of Vehicular Ad-Hoc Networks.” *Transportation Research Procedia* 55: 1312–19.

</div>

<div id="ref-dotoli2006signal" class="csl-entry">

Dotoli, Mariagrazia, Maria Pia Fanti, and Carlo Meloni. 2006. “A Signal Timing Plan Formulation for Urban Traffic Control.” *Control Engineering Practice* 14 (11): 1297–311.

</div>

<div id="ref-DBLP:conf/ecai/EiterFSS20" class="csl-entry">

Eiter, Thomas, Andreas A. Falkner, Patrik Schneider, and Peter Schüller. 2020. “<span class="nocase">ASP-Based Signal Plan Adjustments for Traffic Flow Optimization</span>.” *Proc. Of ECAI*, FAIA, vol. 325: 3026–33.

</div>

<div id="ref-el2024pddl+" class="csl-entry">

El Kouaiti, Anas, Francesco Percassi, Alessandro Saetti, Thomas Leo McCluskey, and Mauro Vallati. 2024. “PDDL+ Models for Deployable yet Effective Traffic Signal Optimisation.” *Proceedings of the International Conference on Automated Planning and Scheduling* 34: 168–77.

</div>

<div id="ref-DBLP:journals/ai/FaberPL11" class="csl-entry">

Faber, Wolfgang, Gerald Pfeifer, and Nicola Leone. 2011. “Semantics and Complexity of Recursive Aggregates in Answer Set Programming.” *Artificial Intelligence* 175 (1): 278–98.

</div>

<div id="ref-fox2006modelling" class="csl-entry">

Fox, Maria, and Derek Long. 2006. “Modelling Mixed Discrete-Continuous Domains for Planning.” *J. Artif. Intell. Res.* 27: 235–97.

</div>

<div id="ref-friesz1989dynamic" class="csl-entry">

Friesz, Terry L, Javier Luque, Roger L Tobin, and Byung-Wook Wie. 1989. “Dynamic Network Traffic Assignment Considered as a Continuous Time Optimal Control Problem.” *Operations Research* 37 (6): 893–901.

</div>

<div id="ref-DBLP:conf/lpnmr/GebserKK0S15" class="csl-entry">

Gebser, Martin, Roland Kaminski, Benjamin Kaufmann, Javier Romero, and Torsten Schaub. 2015. “<span class="nocase">Progress in clasp Series 3</span>.” *Proc. Of LPNMR*, LNCS, vol. 9345: 368–83.

</div>

<div id="ref-DBLP:journals/ngc/GelfondL91" class="csl-entry">

Gelfond, Michael, and Vladimir Lifschitz. 1991. “<span class="nocase">Classical Negation in Logic Programs and Disjunctive Databases</span>.” *New Generation Comput.* 9 (3/4): 365–86.

</div>

<div id="ref-SUMO2018" class="csl-entry">

López, Pablo Álvarez, Michael Behrisch, Laura Bieker-Walz, et al. 2018. “Microscopic Traffic Simulation Using SUMO.” *Proc. Of ITSC*, 2575–82.

</div>

<div id="ref-roser2013world" class="csl-entry">

Max Roser, Hannah Ritchie, and Esteban Ortiz-Ospina. 2013. “World Population Growth.” In *Our World in Data*. <https://ourworldindata.org/world-population-growth>.

</div>

<div id="ref-merchant1978model" class="csl-entry">

Merchant, Deepak K, and George L Nemhauser. 1978. “A Model and an Algorithm for the Dynamic Traffic Assignment Problems.” *Transportation Science* 12 (3): 183–99.

</div>

<div id="ref-miles2006potential" class="csl-entry">

Miles, JC, and Andrew J Walker. 2006. “The Potential Application of Artificial Intelligence in Transport.” *IEE Proceedings-Intelligent Transport Systems* 153: 183–98.

</div>

<div id="ref-DBLP:journals/amai/Niemela99" class="csl-entry">

Niemelä, Ilkka. 1999. “<span class="nocase">Logic Programs with Stable Model Semantics as a Constraint Programming Paradigm</span>.” *Ann. Math. Artif. Intell.* 25 (3-4): 241–73.

</div>

<div id="ref-papageorgiou2003review" class="csl-entry">

Papageorgiou, Markos, Christina Diakaki, Vaya Dinopoulou, Apostolos Kotsialos, and Yibing Wang. 2003. “Review of Road Traffic Control Strategies.” *Proc. IEEE* 91 (12): 2043–67.

</div>

<div id="ref-ramirez2018integrated" class="csl-entry">

Ramı́rez, Miquel, Michael Papasimeon, Nir Lipovetzky, et al. 2018. “Integrated Hybrid Planning and Programmed Control for Real Time UAV Maneuvering.” *Proc. Of AAMAS*, 1318–26.

</div>

<div id="ref-shahi2020mrgm" class="csl-entry">

Shahi, Gurpreet Singh, Ranbir Singh Batth, and Simon Egerton. 2020. “MRGM: An Adaptive Mechanism for Congestion Control in Smart Vehicular Network.” *International Journal of Communication Networks and Information Security* 12 (2): 273–80.

</div>

<div id="ref-doi:10.1080/15472450.2017.1336053" class="csl-entry">

Shladover, Steven E. 2018. “Connected and Automated Vehicle Systems: Introduction and Overview.” *Journal of Intelligent Transportation Systems* 22 (3): 190–200.

</div>

<div id="ref-DBLP:conf/itsc/VallatiC18" class="csl-entry">

Vallati, Mauro, and Lukás Chrpa. 2018. “A Principled Analysis of the Interrelation between Vehicular Communication and Reasoning Capabilities of Autonomous Vehicles.” *Proc. Of ITSC*, 3761–66.

</div>

<div id="ref-vallati2016efficient" class="csl-entry">

Vallati, Mauro, Daniele Magazzeni, Bart De Schutter, Lukás Chrpa, and Thomas Leo McCluskey. 2016. “Efficient Macroscopic Urban Traffic Models for Reducing Congestion: A PDDL+ Planning Approach.” *Proc. Of AAAI*, 3188–94.

</div>

<div id="ref-van2004driving" class="csl-entry">

Van Mierlo, Joeri, G Maggetto, E Burgwal, and R Gense. 2004. “Driving Style and Traffic Measures - Influence on Vehicle Emissions and Fuel Consumption.” *Institution of Mechanical Engineers Part D Journal of Automobile Engineering* 218 (January): 43–50.

</div>

<div id="ref-wegener2008traci" class="csl-entry">

Wegener, Axel, Michał Piórkowski, Maxim Raya, Horst Hellbrück, Stefan Fischer, and Jean-Pierre Hubaux. 2008. “<span class="nocase">TraCI: an interface for coupling road traffic and network simulators</span>.” *Proc. Of the Communications and Networking Simulation Symposium*, 155–63.

</div>

</div>

[^1]: <https://sumo.dlr.de/docs/TraCI.html>
