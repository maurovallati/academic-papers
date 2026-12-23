---
title: "The deceitful Connected and Autonomous Vehicle: Defining the concept, contextualising its dimensions and proposing mitigation policies"
authors: ["Alexandros Nikitas", "Simon Parkinson", "Mauro Vallati"]
venue: "Transport Policy"
year: 2022
type: "journal"
doi: "10.1016/j.tranpol.2022.04.011"
url: "https://doi.org/10.1016/j.tranpol.2022.04.011"
volume: "122"
pages: "1-10"
publisher: "Elsevier BV"
version: "Author accepted manuscript"
bibtex: "paper.bib"
---

> **Author accepted manuscript.** Alexandros Nikitas, Simon Parkinson, Mauro Vallati. The deceitful Connected and Autonomous Vehicle: Defining the concept, contextualising its dimensions and proposing mitigation policies. Transport Policy, 2022.
> Published version: https://doi.org/10.1016/j.tranpol.2022.04.011

> ![Imprint logo](figures/image1.jpeg)![Journal logo](figures/image2.jpeg)

Contents lists available at [ScienceDirect](http://www.sciencedirect.com/science/journal/0967070X)

Transport Policy

journal homepage: [www.elsevier.com/locate/tranpol](https://www.elsevier.com/locate/tranpol)

> The deceitful Connected and Autonomous Vehicle: Defining the concept, ![](figures/image3.png) contextualising its dimensions and proposing mitigation policies
>
> Alexandros Nikitas <sup>[a,](#_bookmark0)[\*](#_bookmark2)</sup>[, Simon Parkinson](#_bookmark2) <sup>b</sup>[, Mauro Vallati](#_bookmark1) <sup>b</sup>
>
> <span id="_bookmark0" class="anchor"></span><sup>a</sup> *Huddersfield Business School, University of Huddersfield, Queensgate, HD1 3DH, Huddersfield, UK*
>
> <span id="_bookmark1" class="anchor"></span><sup>b</sup> *School of Computing and Engineering, University of Huddersfield, Queensgate, HD1 3DH, Huddersfield, UK*
>
> A R T I C L E I N F O
>
> *Keywords:*
>
> Connected and autonomous vehicles Deceitful connected and autonomous vehicles Artificial intelligence and deceitful behaviour Urban traffic control
>
> Future mobility disruption
>
> A B S T R A C T
>
> The Connected and Autonomous Vehicle (CAV) is an emerging mobility technology that may hold a paradigm- changing potential for the future of transport policy and planning. Despite a wealth of likely benefits that have made their eventual launch inescapable, CAVs may also be a source of unprecedented disruption for tomorrow’s travel eco-systems because of their vulnerability to cyber-threats, hacking and misinformation. CAVs manipu- lated by users, traffic controllers or third parties may act in deceitful ways. This scene-setting work introduces the *deceitful CAV*, a vehicle that operates in a deceitful manner towards routing and control functionality for ‘selfish’ or malicious purposes and contextualises its diverse expressions and dimensions. It specifically offers a sys- tematic taxonomy of eight distinctive deceitful behaviours namely: suppression/camouflage, overloading, mistake, substitution, target conditioning, repackaging capability signatures, amplification and reinforcing impression. These as exemplified by their most common attack forms (i.e., starvation, denial-of-service, session hijacking, man-in-the-middle, poisoning, masquerading, flooding and spoofing) are then benchmarked against five key dimensions referring to time frame (short to long duration), engagement (localised to systemic), urban traffic controller infrastructure (single to multiple components), scale (low to high), and impact (low to high). We then suggest mitigation strategies to protect CAV technology against these dangers. These span from purely technological measures referring to the machine-centric triad of vehicles, communication, and control system including adversarial training, heuristic decision algorithms and weighted voting mechanisms to human factor measures that focus on education, training, awareness enhancement, licensing and legislation initiatives that will enable users and controllers to prevent, control or report deceitful activities.

# Introduction

> Connected and Autonomous Vehicles (CAVs) are an Artificial Intel- ligence (AI)-based technology with the potential to change the way transportation is perceived, mobility is serviced, travel eco-systems ‘behave’, and cities and societies as a whole function ([Fagnant and](#_bookmark30) [Kockelman, 2015](#_bookmark30); [Kassens-Noor et la., 2020](#_bookmark44); [Milakis et al., 2017](#_bookmark60); [Nikitas](#_bookmark68) [et al., 2019](#_bookmark68); [Thomopoulos et al., 2015](#_bookmark88)). There are many foreseen safety, accessibility and sustainability benefits resulting from the adoption of CAVs ([Xie et al., 2017](#_bookmark99)), because of their ability in theory to operate human error-free ([May et al., 2020](#_bookmark59)) and collaboratively ([Paddeu et la.,](#_bookmark72) [2020](#_bookmark72)), ranging from accident prevention, congestion reduction and decreased carbon emissions to time savings, increased social inclusion, optimised routing, and better traffic control ([Campisi et al., 2021](#_bookmark21); [Kopelias et al., 2020](#_bookmark49); [Nikitas et al., 2021a](#_bookmark70)). However, as typical with all
>
> new technology innovations, there is the unprecedented potential of new threats ([Luo et al., 2019](#_bookmark56)). It is often the case with new and emerging technologies that advances in functionality are at the centre of their development, and it is only once fully adopted that the entire extent of what threats exist is known ([Nikitas et al., 2020](#_bookmark69)).
>
> The severity of the threats facing CAVs has resulted in an increased effort to deepen their understanding, for instance by focusing on tech- niques to validate their behaviour ([Ebert and Weyrich, 2019](#_bookmark27)), alongside the development of new functionalities. This is also because CAVs can be seen as the synthesis of two separated complex concepts, namely con- nectivity and autonomy, whose fusion leads to significant synergies, but also to potentially catastrophic vulnerabilities and previously unseen threats and hazards ([Ha et al., 2020](#_bookmark35)). CAVs are still in their embryonic form and there are many aspects that are yet to be considered even though they have already captivated the public and media interest ([Lee](#_bookmark51)
>
> <span id="_bookmark2" class="anchor"></span>\* Corresponding author.
>
> *E-mail address:* <a.nikitas@hud.ac.uk> (A. Nikitas).
>
> <https://doi.org/10.1016/j.tranpol.2022.04.011>
>
> Received 14 January 2022; Received in revised form 14 April 2022; Accepted 16 April 2022
>
> Available online 21 April 2022
>
> 0967-070X/© 2022 The Authors. Published by Elsevier Ltd. This is an open access article under the CC BY license (<http://creativecommons.org/licenses/by/4.0/>).
>
> [and Hess, 2020](#_bookmark51)) and have turned into a competitive multi-billion busi- ness arena ([Talebian and Mishra, 2018](#_bookmark86)) labelled as the ‘next big thing’ for the future mobility paradigm ([Narayanan et al., 2020](#_bookmark67)).
>
> In this work, high-level threats associated with the CAV acting in a deceitful manner towards routing and control functionality for mali- cious purposes is explored, with an emphasis on understanding how both technology and policy solutions are necessary to tackle this important challenge. Our particular traffic control angle is vital for planners and decision-makers because deceit can be a threat for a deterioration of the overall traffic conditions if CAVs are merely serving their individual user’s aims in a myopic or selfish way ([Diakaki et al.,](#_bookmark26) [2015](#_bookmark26)) or worse serve broader malicious system-threatening purposes ([Tor̈ok̈ et al., 2020](#_bookmark90)).
>
> It is widely understood that the complex machine-led and inter- connected dynamics of CAVs make them more prone to data exploitation and vulnerable to cyber-attacks than any of their predecessors, increasing the risks of privacy breaches and cyber security violations for their users ([Liu et al., 2020](#_bookmark54); [Khan et al., 2020](#_bookmark46); [Parkinson et al., 2017](#_bookmark73)). This jeopardises the enhanced safety promise, that is for now possibly the most critical advantage and prime reason to prioritise CAVs over human-driven vehicles ([Kim et al., 2019](#_bookmark48)), and could potentially generate new layers of mistrust and non-acceptance of connected and automated mobility by the society ([Chikaraishi et al., 2020](#_bookmark25); [Ekman](#_bookmark29) [et al., 2021](#_bookmark29); [Nikitas et al., 2021b](#_bookmark71)).
>
> More specifically, this new-found potential for manipulating motor traffic could give rise to adversaries seeking to deliberately disrupt the network of CAVs for malicious purposes ([Qayyum et al., 2021](#_bookmark78)). These adversaries could be hackers, system users, and even technology com- ponents within the urban traffic control (UTC) system. The spectrum of different adversary capabilities can range from a single individual to an organised group of individuals, and their capabilities can range from the use of existing ‘off-the-shelf’ tools (e.g., the script kiddy) to those willing to invest significant time and resource to expose and exploit new vul- nerabilities (e.g., state sponsored). The impacts can range from those causing nuisance to existential, but irrespective they must be considered ([Edgar and Manz, 2017](#_bookmark28)). Security is a great concern for CAVs, largely due to the necessity to maintain safety, and how with seemingly little security exploitation, any safety property can quickly be compromised presenting a potential harm to life ([Katrakazas et al., 2020](#_bookmark45); [Pham and](#_bookmark75) [Xiong, 2021](#_bookmark75)).
>
> This article aims to set the scene and generate an interdisciplinary scientific dialogue by introducing the concept of the deceitful CAV and discussing systematically its adverse repercussions. This is a CAV that, alone or in coordination with others, behaves in an irregular way and tries to exploit the transport system for malicious purposes or for the user’s (or even in some cases for the traffic controller’s) benefit. This work will be one of the very first studies to introduce a conceptual framework mapping in detail the diverse dimensions of the deceitful CAV phenomenon, predicting direct and indirect effects on the city level and beyond, and proposing possible solutions technical and policy-based ones. These forecasts correspond to an accurate reading of the present state of the art and could possibly need to be revisited as the CAV reign unfolds in real time in the decades to come.
>
> The remainder of this paper is organised as follows. Section [2](#research-context) pro- vides an overview of work on integration of AI and smart control in CAVs. Following on, the section also discusses the key vulnerabilities and weaknesses of CAVs for the UTC agenda. Section [3](#defining-the-deceitful-cav) defines and contextualises the concept of the deceitful CAV, while Section [4](#the-dimensions-and-forms-of-the-deceitful-cav-behaviour) offers a taxonomy of deceitful behaviours and relevant attacks benchmarked against key indicators like time, event scale, engagement, impact, and complexity. Section [5](#mitigation-and-policy-implications) comments on mitigation measures and ‘safe- guarding’ policies going forward. Finally, Section [6](#conclusions) concludes this paper highlighting its key messages and setting up future research directions.

\
Research context
================

> This section provides an encompassing overview of the field of integration of AI and smart control for CAVs. First, we discuss ap- proaches leveraging AI to perform smart urban traffic control. Second, we review identified vulnerabilities of CAVs and smart traffic control systems.

1.  *AI and smart control in UTC in the presence of CAVs*

> There is a plethora of studies about the use of AI for controlling AVs in general, and about the important role that communication and collaboration play in such environment, in particular ([Vallati and Chrpa,](#_bookmark91) [2018](#_bookmark91)). An extensive overview of the interplay between AI, CAVs and UTC is out of the scope of this paper, and the interested reader is referred to [Ma et al. (2020)](#_bookmark57) for an all-encompassing overview of the field. Instead, here we focus on how AI approaches, through the lens of CAVs, have been exploited to improve urban traffic management and control (UTMC), which according to [Antoniou et al. (2019)](#_bookmark15) is a primary concern for any city with an aspiration to be smart. A first line of work investi- gated techniques to perform urban traffic assignment and routing by leveraging the communication capabilities of CAVs and the presence of a centralised AI-based traffic controller. [Vallati et al. (2021)](#_bookmark93) exploited AI planning techniques to perform real-time traffic re-routing, while [Vallati](#_bookmark92) [and Chrpa (2020)](#_bookmark92) offered an empirical comparison of different ap- proaches based on the same underlying idea. Finally, [Motallebi et al.](#_bookmark63) [(2019)](#_bookmark63) proposed a set of algorithms to support route assignment for CAVs.
>
> A different body of the literature considers how junction manage- ment can be enhanced by CAVs. Several approaches investigated if the advent of CAVs is going to make traffic lights and other means for controlling traffic at junctions obsolete: CAVs can communicate and take decisions quickly and effectively, so they are in the best position to autonomously manage traffic at junctions. The interested reader is referred to a recent survey by [Khayatian et al. (2020)](#_bookmark47) for a compre- hensive overview of this area. A less radical approach focuses on tech- niques for improving traffic light management by considering data provided by CAVs navigating the network. A recent survey of this type of approaches is provided by [Jing et al. (2017)](#_bookmark41). Examples of such tech- niques include Deep Reinforcement Learning (DRL) to optimise traffic flow on road intersections coupled with Smart Re-routing (SR) for the traffic approaching intersections ([Mushtaq, 2021](#_bookmark64)).
>
> There is also a growing interest in improving emergency vehicle response by traffic light prioritisation to reduce delay, that can be per- formed in the presence of CAVs (see, for instance, [Beg et al., 2021](#_bookmark17)). Finally, [Guo et al. (2019)](#_bookmark33) studied approaches to enhance traffic signal control when both CAVs and non-CAVs are navigating the controlled region.
>
> A third line of research, that is central for the present work, focuses on the cooperative driving of CAVs. This area concentrates on designing approaches that allow nearby vehicles to cooperate and organise themselves, with the aim of maximising the capacity of the network and reduce delays. Cooperative driving includes aspects such as platooning ([Rezgui et al., 2020](#_bookmark79)), lane changes ([Liu et al., 2019](#_bookmark52)), manoeuvring ([Pirri](#_bookmark76) [et al., 2021](#_bookmark76)), and coordinated routing ([Mostafizi et al., 2021](#_bookmark62)).
>
> These areas of on-going research all focus on providing improve- ments in vehicle travel, and on developing technologies capable of handling a wide range of different traffic scenarios and different geog- raphies. To achieve that, there is a need to develop a more in-depth empirical understanding of utilised, generalised, and flexible AI methods. These generalised techniques are capable of learning and dealing with a diverse and somewhat unpredictable traffic scenario portfolio. This is achieved by acquiring large volumes of data from all aspects of the infrastructure to understand the current situation, as well as make predictions and decisions to influence future control decisions. However, as with all AI mechanisms operating in diverse environments,
>
> their flexibility results in them being susceptible to abuse, either intentionally or as unforeseen result ([Parkinson et al., 2017](#_bookmark73)).

2.  *Vulnerabilities of CAVs & smart UTC*

> The increased use of digital technologies in smart vehicles has resulted in an increased exposure to digital security threats. CAVs and smart UTC are complex technologies and as such are facing high threat levels. As presented in a recent survey, vulnerabilities arising from within the vehicle and infrastructure can be grouped into three cate- gories: sensors, engine control units (ECUs), and communication mechanisms ([Khan et al., 2020](#_bookmark46); [Parkinson et al., 2017](#_bookmark73)). Although this categorisation is useful when considering the point-of-origin of a vulnerability, a successful attack will likely involve a diverse range of vehicle or infrastructure components to successfully impact on vehicle control and routing. The multiplicity of attack origin makes it chal- lenging to predict and examine the impact of a cyber-attack on all the aspects of vehicle and infrastructure functionality.
>
> There has been significant recent interest in understanding how the specific functionality of vehicle platooning can be affected by a cyber- attack. These works often focus on defining malicious types of communication behaviour and on how they can impact on a CAV’s ability to perform safe platooning. Mitigation mechanisms are often proposed in the form of understanding and monitoring a vehicle’s behaviour against a known model of platooning ([Wang et al., 2020](#_bookmark96)). This ability to define and monitor expected behaviour is why platooning has received great attention. In [Taylor et al. (2021)](#_bookmark87), the authors review cybersecurity threats and open challenges specifically in platooning communication. The key confirmatory finding is that the variety and arrival of new attacks is the most significant challenge, and even with adopting a ‘security by design’ paradigm, unforeseen vulnerabilities will be left exposed. This problem is exacerbated with more complex control and routing operations, as their increased cooperation with a larger and more diverse range of technologies increases the potential for new vulnerabilities to be discovered. It is also the case that such functionality is less predictable and more challenging to model as the function in- volves control decisions that are reactive, safely handling diverse and unforeseen circumstances. In this section, we focus on reviewing and discussing known vulnerabilities reported in literature arising from in- side or outside the vehicle and highlight how they may impact on vehicle control and routing within the UTC network.
>
> Low-level communication channels, such as those controlling
>
> electro-mechanical systems, can be compromised to have deliberate impact on high-level communication channels and functionality ([Amoozadeh, 2015](#_bookmark14)). The authors focus on cooperative adaptive cruise control (CACC), exploring how message modification or masquerading can affect the vehicle communication stream. Here a vehicle commu- nication stream is used to refer to network communication required for cooperative driving. The paper demonstrates that the stream manipu- lation can have adverse effects, and even result in collision. It has been demonstrated how positioning technologies such as RADAR, LiDAR, and GPS can all be compromised, adversely impacting on vehicle coopera- tion and control ([van der Heijden et al., 2017](#_bookmark94)). These technologies are commonplace in smart transportation systems, exposing a significant and large attack surface.
>
> It is not just sensing technologies that are open to attack. There is a high degree of connectivity in the CAV infrastructure, creating the po- tential to introduce malicious technologies or compromise existing to infrastructure to achieve desired behaviour. For example, malware executing on the vehicles electronic control units ([Zhang et al., 2014](#_bookmark102)). Malware has great potential to compromise control components of the vehicle and infrastructure and developing malware resilient systems is essential for long-term protection ([Al-Sabaawi, 2021](#_bookmark13)). A central part to CAV protection and prevention against malware is the control of network communication to detect and mitigate any unwanted com- mands that maybe trying to exploit a vulnerability. A significant
>
> challenge with protecting a vehicle is that of considering all components to ensure that there are no weak points. For this reason, researchers have developed intrusion detection network monitoring tools that can detect unusual and potentially dangerous network activity ([Loukas, 2019](#_bookmark55)). Most intrusion detection techniques running on vehicle infrastructure have adopted either parameter monitoring or machine learning ([Wu,](#_bookmark98) [2019](#_bookmark98)). However, as those conducting the survey identify, validation is limited to detecting known attack instances.
>
> The scope of this challenge is evolving with the introduction of new communication technologies due to quickly evolving functionality and new low latency and high bandwidth network communication, placing increased demands on the network. New technologies are adopted to improve functionality, such as 5G communication mechanisms and the use of edge computing architecture to prevent centralised computing bottlenecks ([Shrestha, 2020](#_bookmark83)). The volume and velocity of the data pre- sents processing challenges to maintain functionality, without consid- ering additional security requirements/challenges. [Petrillo et al. (2020)](#_bookmark74) focus on the application layer where cyber-attacks modify information shared among vehicles in platooning. They investigate the impact of using messages to adversely impact on vehicle control in the response to sensory input to detect traffic behaviours. In their work, a technique is presented to protect and mitigate against network level denial of survey and bust attacks, which are primitive attacks aiming to overwhelm the network. The presented approach does not consider more sophisticated attacks whereby information is deliberately falsified to induce behav- iours of a deceitful nature ([Jo et al., 2019](#_bookmark42)).
>
> It is evident that there is significant body of focused research work considering the identification and mitigation focused security chal- lenges, but technology alone will not solve problems. A combination of understanding the security threats, the exploitation potential of CAVs and infrastructure components, as well as policy interventions are required.

# Defining the deceitful CAV

> Cybersecurity is an increasingly emerging research and development agenda in future mobility ([Sun et al., 2021](#_bookmark85)). There is a plethora of pa- pers, discussing ways to deceive, fool or manipulate CAVs, for example via ‘toxic’ signage ([Sitawarin et al., 2018](#_bookmark84)), purposefully crafted alter- ations of the environment and the sensory measurements ([Modas et al.,](#_bookmark61) [2020](#_bookmark61)) or through deceiving a vehicle’s perception system ([Chavarro,](#_bookmark23) [2020](#_bookmark23)), object detectors ([Li and Velipasalar, 2020](#_bookmark53)), machine learning algorithms ([Porte, 2020](#_bookmark77)) and GPS receivers ([Sheehan et al., 2019](#_bookmark82)). Nevertheless, there are still serious gaps in terms of understanding in a holistic way the full spectrum of potential CAV deception specifics, so that we can pro-actively help addressing problems that could jeopardise the safety-enhancing nature of these vehicles.
>
> In this paper we propose the term *deceitful* CAV to encompass a vehicle that is deliberately trying to deceive the smart traffic network based on an ulterior motive. This is a relatively novel approach in contextualising a concept that is still severely understudied. Literature has briefly considered similar but less holistic terms like the rogue vehicle (i.e., a vehicle which is not behaving correctly due to faulty or compromised sensors - for example, following too closely with the vehicle in front ([Abegaz et al., 2020](#_bookmark11); [Gupta et al., 2020](#_bookmark34)), or the deceiving vehicle (i.e., an agent aiming to reduce its own travel time by lying to other agents to gain a priority advantage especially in intersections as per [Modas et al. (2020)](#_bookmark61)).
>
> The concept of the deceitful CAV goes a step further and takes under consideration the three elements that can be manipulated by hacking adversaries, anti-social or ‘me-first’ drivers and ‘villain’ or compromised transport system controllers: *vehicles*, *communication*, and *control system*. Such elements are considered by a deceitful CAV in a holistic way, that goes beyond the neighbouring vehicles or the closest junction, but instead aims at gaining advantages – or generating disruptions – at a larger scale. The deceitful CAV also incorporates the human factor (i.e.,
>
> the user and the controller but also a third party) that could generate, help facilitating or prevent deception or rogue behaviour.
>
> Deceitful CAVs, in principle, are those vehicles which:

1)  Exhibit rogue behaviour by intentionally misreporting or avoid- ing revealing their position in the road network, something that jeopardises the integrity and accuracy of the control system and creates traffic distribution imbalance causing delays and time costs for other travellers.

2)  Hide, ignore, manipulate or falsify deliberately information about their travel intentions, path choices and real-time driving decisions to get an unfair advantage over the other vehicles, travel modes and road users of the transport system (i.e., gain a faster route or get priority in an intersection).

3)  Generate and disseminate false communication or report a rogue position to trigger certain responses by the traffic controller or the other actors of the travel eco-system to create traffic disrup- tion, distributional effects and in extreme cases chaos.

> There are also complex scenarios of collective, third-party or controller-based deceiving performance, which go beyond the unitary vehicle level, and can affect in a larger scale the CAV eco-system that should be also reported.
>
> First, a fleet of deceitful vehicles aiming to influence decision- making to their desired outcome. These CAVs provide together a suffi- cient volume of false information to directly influence decision-making to their advantage. For instance, a group of CAVs may decide to coop- eratively deceive the controller, by following a pre-agreed path that is not the one provided by the traffic control system (TCS). In an urban region, even a small number of vehicles acting together can lead to significant congestion (maybe aimed at disrupting traffic or slowing the movement of emergency response vehicles) and can, at the same time, leave other corridors much freer to be travelled through. As an example,

1)  excessive congestion, traffic delays, time losses, arrival time un- certainty, bottlenecks, in certain parts of the network that could generally lead to business challenges and financial losses,

2)  environmental degradation, increased greenhouse gas emissions, local air pollution and noise nuisance in certain parts of the city,

3)  road severance, social exclusion, land devaluation, land use restructure and property market demand decline in parts of the city where traffic is diverted,

4)  reduced traffic safety for the CAV eco-system and the whole transport network and accident prevention optimisation reduction,

5)  wear and tear in motorways and road infrastructure than are used more because of this behaviour and thus extra maintenance and repair costs.

# The dimensions and forms of the deceitful CAV behaviour

> As discussed in the previous Section, the deceitful CAV is a complex and multidimensional proposition with genuinely disruptive or even hazardous potential. It reflects several different behaviours, which may have multiple distributional impacts and could apply to diverse sce- narios affecting a single user, a few vehicles or a whole travel eco- system. What is lacking from the literature is an evidence-based taxon- omy recognising the dimensions and expressions of deceitful behaviour characteristics and their potential severity to a transport system. [Table 1](#_bookmark6) presents eight deceitful behaviours that could exist. These types are inspired by the study and classification of deceitful behaviours in mili- tary operations and provides a useful framework to classify deceitful behaviours (US Army, 2019); this is ultimately a technological
>
> <span id="_bookmark6" class="anchor"></span>**Table 1**
>
> Types of deceitful behaviour.
>
> [Vivek et al. (2019)](#_bookmark95) demonstrates that a very limited number of con- nected vehicles disabled via internet-based attacks can severely disrupt
>
> Deceitful Behaviour
>
> Deception Created Example Security Attack
>
> traffic in Manhattan; if vehicles are not disabled but are cooperating for achieving a hidden agenda, the potential impact on an urban network would be dramatic. Parallels can be drawn here with crypto currencies, where the ‘50%’ attack aims to bring about consensus in the majority
>
> Suppression/ camouflage
>
> To make the transport network appear less congested than it really is, resulting in re-routing or false information being relayed to the user.
>
> Starvation ([Han et al.,](#_bookmark36) [2014](#_bookmark36); [Xie et al., 2021](#_bookmark100)).
>
> involving false data, therefore verifying the false data.
>
> Second, the man-in-the-middle attack where data is intercepted and deliberately modified between the vehicles and the controller. This could be performed by a third party to directly interfere with another vehicle’s routing. For instance, an attacker can forge messages so that traffic is redirected towards some regions of the controlled network, to generate congestion, disrupt traffic, or to clear some other areas. An extreme example can be to force traffic to go near schools at start time to maximise disruption and increase the probability of accidents. However,
>
> Overloading To confuse or corrupt information systems by providing repetitive data reading.
>
> Mistake Transmitting erroneous data that has been generated through breach of security, negligence, or inefficiency.
>
> Substitution Covertly substituting transmitted
>
> data with false or real values, ensuring the change goes undetected.
>
> Denial-of-Service ([Han](#_bookmark36) [et al., 2014](#_bookmark36); [Xie et al.,](#_bookmark100) [2021](#_bookmark100)).
>
> Session Hijacking (Jeevitha et al., 2019)
>
> Man-in-the-middle (Chan et al., 2014)
>
> it is a reasonable assumption that the communication channel can be
>
> easily secured. There is still, however, the need to restrict the observ- ability of the data, as it could become a privacy concern if an adversary can inspect a vehicle’s routing information. Keeping this information private between only the controller and vehicle can minimise ‘costs’.
>
> Third, the scenario of a compromised or ‘villain’ centralised controller where information sent to the vehicles is incorrect and has been influenced by adversary behaviour or even software error within the controller or from another controller. A controller can also be pro- grammed to optimise some unfair metrics, for instance forcing heavy
>
> Target
>
> Conditioning
>
> Repackaging capability signatures
>
> Conditioning the data recipient through repetitive behaviour to ensure they believe a normal course of action is being prepared, when in fact a different course of action is being prepared.
>
> Generate new or deceptive profiles that increase or decrease the range of devices/behaviour profiles in the network, increasing ambiguity in trust.
>
> Poisoning ([Wang et al.,](#_bookmark97) [2021](#_bookmark97))
>
> Masquerading ([Ahmed](#_bookmark12) [et al., 2021](#_bookmark12); [Jo et al.,](#_bookmark42) [2019](#_bookmark42))
>
> goods vehicles (HGVs) and highly polluting vehicles through a specific
>
> zone to reduce air quality levels over a sustained period, or to maintain high traffic levels in some areas to drive properties price down.
>
> These illegitimate driving-related behaviour phenomena can have
>
> Amplification To make the transport network
>
> appear more congested that it really is, resulting in re-routing or false information being relayed to the user.
>
> Flooding ([Ji et al., 2018](#_bookmark40); [Müter and Asaj, 2011](#_bookmark65)).
>
> significant direct and indirect impacts on the travel eco-system, the
>
> transport infrastructure network and the city hosting these vehicles. These adverse economic, social, and environmental impacts can refer among others to:
>
> Reinforcing the impression
>
> To make the traffic controller believe that one or more vehicles are taking one course of actions, when a different one is taken.
>
> Spoofing ([Sanders and](#_bookmark80) [Wang, 2020](#_bookmark80))
>
> forecasting exercise using knowledge transfer from a more mature industry.
>
> This classification is useful in the context of CAVs as it helps to un- derstand the different deceitful behaviours and how the technology could be manipulated to have the desired impact. [Table 1](#_bookmark6) provides an example of a specific security attack that could take place to achieve each type of deceitful behaviour. An example of *suppression* behaviour could be a *starvation* attack, whereby the aim is to prevent legitimate communication from being processed. For instance, distributing mes- sages on a vehicle’s Controller Area Network (CAN) so that Engine Control Units (ECUs) cannot receive legitimate messages by establishing communication channels that consume and block the target resource from receiving any other communication, and therefore starving it of information necessary to make informed decisions. This could, for example, take place where control units are only expecting one communication channel from a device, meaning that the real device could be blocked if the attacker can take over the communication channel ([Han et al., 2014](#_bookmark36); [Xie et al., 2021](#_bookmark100)).
>
> An *overloading* attack can take place through the adversary launching a Denial-of-Service attack. This is where aspects of the infrastructure are overloaded with communication to prevent any legitimate communi- cation from being correctly interpreted. For example, communication protocols can be attacked through the repeated and high-frequency distribution of messages, to the point whereby the recipient cannot process them quickly enough and they become unresponsive to any legitimate messages ([Blum et al., 2008](#_bookmark20); [Hu et al., 2021](#_bookmark37)).
>
> A *mistake* could occur where a security vulnerability exists in the UTC that is a result of an incorrect configuration ([Liu et al., 2020](#_bookmark54)), which could create the possibility for a session hijacking attack whereby the adversary takes over a valid and authenticated communication channel ([Jeevitha et al., 2019](#_bookmark39)). The similar *man-in-the-middle* cyber security example is provided for the *substitution* deceitful behaviour. Here the aim is to not take over an authenticated session, rather modify network traffic to substitute data that will continue to be distributed and pro- cessed. One such example is modifying encryption keys used in the challenge-response protocol when authenticating electric vehicles at charging stations ([Chan et al., 2014](#_bookmark22)).
>
> *Target conditioning* is a behaviour with the potential to have far reaching impacts for the control of CAVs. For example, adaptive control mechanisms might change their predictive capabilities through learning patterns, and if an adversary can deliberately introduce false patterns, they could *poison* the autonomous mechanisms to result in undesirable decisions being made. This is a particularly challenging attack to detect as it would take place over a lengthy duration to ensure that the mali- cious data (the ‘poison’) is not detected. In one recent paper, the authors discuss, and present challenges focussed on preventing poisoning attacks in electric vehicle energy prediction when using Federated Learning mechanisms to share learnings between charging stations and providers ([Wang et al., 2021](#_bookmark97)).
>
> A *masquerading* attack presents a form of *repackaging capability sig- natures* to deceive other parts of the system. For example, in one recent publication, the authors present how ECU components can take on a disguise of another component to deliberately sabotage other systems ([Ahmed et al., 2021](#_bookmark12)). The prevention of such attacks is an on-going area of research, and recent efforts have been focusing on the development of robust communication protocols to prevent the attack from occurring ([Jo et al., 2019](#_bookmark42)).
>
> An example of an *amplification* deceitful behaviour could originate from a *flooding* attack, whereby the attack process is like a Denial-of- Service by distributing excessive amounts of communication; however, the key difference is that there is no single target recipient and instead the communication channel is flooded to deliver adverse impacts. One example presented in research is the flooding of the CAN to the point where the rogue messages take priority ([Ji et al., 2018](#_bookmark40); [Müter and Asaj,](#_bookmark65) [2011](#_bookmark65)).
>
> In the UTC infrastructure, the ability to deceive the controller as to
>
> the intentions or whereabouts of the vehicles could result in decisions being made that are not appropriate for the real situation. This deceitful behaviour is categorised as *reinforcing the impression* and *spoofing* is an example in terms of cyber security attack. One example in the UTC system is the potential to spoof the GPS device so that the controller believes the vehicles are in a different position ([Sanders and Wang,](#_bookmark80) [2020](#_bookmark80)). This could allow the attacker to influence routing decisions of other vehicles to their benefit, minimising their own journey time.
>
> As evident, based on the examples provided in [Table 1](#_bookmark6) and discussed above, there is great diversity in the different deceitful behaviours and types of cyber-attacks. This results in difficulty when considering the severity and impact of each for prioritisation and comparison purposes. For better defining present and future deceitful CAV behaviours, we propose a set of dimensions that can be used to model, categorise, and quantify such deceitful behaviours.

1)  **Time Frame**: This dimension indicates the duration of the deception. A short-term deception could last for seconds or mi- nutes, while a long-lasting deception can last for hours or even days – if performed for instance by the UTC centralised controller.

2)  **Engagement:** The deception can require the active action of an agent, for instance a vehicle deliberately providing false infor- mation to a decision-maker, or passive such as a vehicle ignoring instructions provided by a controller without actively falsifying them or hiding its own position. Further, a deception may be performed by a single agent, or it may require a cohort of agents that collaborate. Intuitively, the complexity of the attack in- creases with the number of vehicles that needs to be actively involved.

3)  **UTC infrastructure**: This dimension aims at defining the part of the UTC CAV-based infrastructure that is attacked and/or compromised by the deception. There are three main components that can be considered: vehicles, the controller infrastructure (the centralised controller, traffic lights, cameras, etc.), and the communication channel. One or more of the mentioned compo- nents can be exploited by a deceitful CAV.

4)  **Scale**: This dimension aims at capturing the size of the area tar- geted by the deceitful behaviour. This can range from a very localised disruption, such as reducing the capabilities of a sensor or of a traffic light, to more holistic disruptions that aim at modifying the way in which traffic is moving in the larger urban network.

5)  **Impact:** This dimension captures and informs the level of impact that each type of deceitful behaviour could generate. Effects generated as part of an attack can be reviewed in terms of their impact potential which can be used to prioritise any mitigation.

> The proposed dimensions can provide a suitable ground to categorise and analyse deceptive behaviour, and they can also be considered to analyse different aspects of the high-level behaviours presented in [Table 1](#_bookmark6). [Fig. 1](#_bookmark7) presents the relationship between the example security attacks provided in [Table 1](#_bookmark6) and the five dimensions. The classification has been performed by the authors based on examples identified in literature. It is highly likely that variations on attack types and their perceived importance will influence how they are placed in these di- mensions; however, the use of these dimensions enables the analysis of each attack and its consideration against how it may manifest deceitful behaviours in the urban traffic infrastructure. The following discussion focusses on the scales of four dimensions (*scale, time frame, engagement, UTC infrastructure*) and how they relate to the *impact* scale.
>
> In terms of the example attacks, each can easily be placed differently against the behavioural dimensions. For example, in terms of *scale*, it is evident that a *flooding* attack has the potential to deliver widespread systemic impact, whereas a *starvation* attack will likely only impact a small sub-component, such as ECU functionality. A large-scale attack, such as *flooding*, which is achieved by generating and transmitting high
>
> ![](figures/image4.jpeg)
>
> <span id="_bookmark7" class="anchor"></span>**Fig. 1.** Classification of example security attacks in the five dimensions. Scale: UTC infrastructure (single to multiple component involvement), scale (localised to systemic), time frame (short to long duration), engagement (low to high), and impact (low to high).
>
> volumes of data to simulate the road network being heavily congested, has the potential to impact many vehicles that may be re-routed due to decisions taken by the controller to alleviate congestion. Although this could clear the way for the attacker to travel on the falsely reported congested route, it would inevitably result in inconvenience for many people, through extended travel times, increasing travel costs, and negative environmental factors such as increased pollution and trans- port noise. On the contrary, a smaller and more focused attack, such as *session hijacking*, may only affect a single vehicle and individual; how- ever, the significance of the impact for that one user may be high. For example, rendering the vehicle completely unusable, or worse, turning into a significant risk to personal safety.
>
> In terms of *time frame*, a *poisoning* attack will likely require consid- erable time to gradually introduce false information into the network to influence the learning and adaptation of autonomous capabilities, whereas a *denial-of-service* attack will take place over a shorter term as the result and impact of the attack will be quickly discovered and rectified. Understanding the relationship between *time frame* and *impact* is highly beneficial as it can help to understand which of the attacks might be more likely. For example, a *poisoning* attack is going to take considerable time to perform and may have a limited impact. This is because the attacker is going to need to input enough poisoned data to influence any learning process whilst avoiding detection. This will often result in the attacker focusing on influencing small-scale learning functions with localised impact, affecting individual infrastructure components. An attack of this nature could require significant effort to achieve an impact smaller than an easier to perform an attack, such as a *denial-of-service* attack.
>
> Similarly, there is large variation in *engagement* whereby *spoofing* and *masquerading* attacks are likely to require in-depth knowledge of the system, whereas *starvation* and *denial-of-service* can be executed using primitive means, such as automatically distributing messages in high- volume. Attacks requiring high levels of engagement can have varying levels of impact. For example, a *spoofing* attack, where the attacker manipulates data being transferred throughout the network requires high levels of engagement as methods of data capture, modification and
>
> retransmission will need to be developed and used. This attack would likely have a focussed and high-impacting effect. On the contrary, a *masquerading* attack would also require high engagement where the attacker will be generating fake profiles in the network; however, this may only lead to a small impact whereby the infrastructure is making decisions including the disguised device, and to have a more significant *impact*, the attacker would need to create a high number of disguised devices.
>
> The example attacks also demonstrate a large difference in how much of the *UTC infrastructure* they impact. *Flooding* could have wide- spread effects throughout all network communication mechanisms, requiring great effort to defend against, whereas *denial-of-service* might only impact on a subset of systems and can easily be mitigated through restricting communication flow. In terms of *impact*, there is a general observation that those involving more components of the *UTC infra- structure* will have a greater overall impact. For example, *flooding* the *UTC infrastructure* to overload the network will require overloading many *UTC infrastructure* components. This will require the attacker to be highly engaged, creating high volumes of data to be directed to many individual *UTC infrastructure* components. On the other end of the scale, an attack such as a *man-in-the-middle* attack may be focussed on only a few elements of the UTC infrastructure through intercepting and uti- lising communication. Further, as it has a narrow focus, the overall *impact* is likely to be lower.

# Mitigation and policy implications

> The rise of mobility automation in general, and deceitful CAVs in particular, will create a layer of unprecedented disruption concerns and problems for authorities and transport providers as discussed. These may have major societal implications and adverse repercussions for the context of cities that could dictate appropriate policy reform. Identi- fying, contextualising and proposing a diverse policy guide of mitigation approaches to correspond to the deception behaviours we mapped out, is the pro-active step forward for ensuring that the possible transition to driverless urban futures is less challenging. This anti-deception policy
>
> map should include techno-centric measures referring to vehicles, communication and control systems but also socio-technical courses of action reflecting the human parameter of the CAV eco-system. This is important because on the one hand effective human-vehicle collabora- tion, as noted in [Xing et al. (2021)](#_bookmark101), is vital for the success of this tech- nology and on the other hand, CAV eco-systems should be ultimately prioritising humans over vehicles ([Nikitas et al., 2021a](#_bookmark70); [Thomopoulos](#_bookmark89) [and Nikitas, 2019](#_bookmark89)) meaning that the human factor should be explored and managed adequately. [Fig. 2](#_bookmark9) provides an illustration of the mitiga- tion measures and their relationship to the five dimensions and example attacks provided in [Fig. 1](#_bookmark7).

1.  *Human factor externality measures*

> Many of the key anti-deception measures should be therefore education-based and information provision-centric. Even when the transition to a machine-led vehicle and infrastructure landscape is achieved the human factor will remain crucial; people, both users and controllers, intentionally or unintentionally will be able, to lesser or higher degrees, to generate, help facilitating or prevent deception or rogue behaviour. So, while [Sheehan et al. (2019)](#_bookmark82) justifiably proposes ‘*it is humans who pose* (deliberately or not) *the greatest threat to CAVs’* humans could at the same time and at any level (i.e., as a user, controller or even observer) be capable to detect, identify, prevent, fix or report CAV deceit.
>
> People should be aware of the cyber-threat exposure they might be subjected to by a deceitful CAV and need to have some understanding and expertise about how to treat some of the challenges arising ([Nagarajan et al., 2012](#_bookmark66)). Therefore, anti-deception measures should include cybersecurity ***education and training*** ([Beuran et al., 2018](#_bookmark18);
>
> [Furman et al., 2011](#_bookmark31)) and even ***user-licenses*** that could be attained after a cybersecurity training course ([Liu et al., 2020](#_bookmark54)). Easy to follow human-machine interaction interface ([Bishop et al., 2020](#_bookmark19); [Lavrov et al.,](#_bookmark50) [2018](#_bookmark50)) and ***two-way dynamic communication*** channels to report failures and problems to the controller are also of critical importance ([Liu et al.,](#_bookmark54) [2020](#_bookmark54)). Controllers should be adequately trained to start with, completing courses that teach them how to operate according to strict ethical standards and supervised (or working in teams) at all times to avoid rogue individuals getting advantage of a ‘trusting’ system.
>
> ***Legislation*** and ***enforcement*** are equally important. Legislative sys- tems should regulate, making mandatory or highly recommended, this awareness-elevating education provision processes described above but at the same time should create ‘sticks’ making illegal this deception. New laws will be needed designed to predict, identify, describe and penalise appropriately all the deceitful behaviours that manipulate the transport system and have the capacity to ‘harm’ the individual user, the society, the built environment or the economy. Regulations built to prevent and condemn the actions of deceitful hackers, users and con- trollers linked with enforcement and prosecution measures spanning from imprisonment for severe actions to internet or CAV access denial should be introduced. There is the need for a principled way to verify and test CAVs and the automated traffic control infrastructure, to help minimise risks of vulnerabilities. Finally, a ***code of ethical CAV behaviour*** is needed ([Nikitas et al., 2019](#_bookmark68)).

2.  *Techno-centric externality measures*

> ***Machine learning and AI-based techniques*** that are network specific could help reducing cybersecurity risks and eliminate (or at least minimise) deceit in CAVs. ***Adversarial training***, in which a network is
>
> ![](figures/image5.jpeg)
>
> <span id="_bookmark9" class="anchor"></span>**Fig. 2.** A solution-based thematic map for the deceitful CAV. The eight example attack types on the five different dimensions, in addition to demonstrating their relationship with different mitigation strategies that are either of a techno-centric or human factor nature.
>
> trained on adversarial examples by learning to operate in the presence of a destabilising adversary that applies disturbance forces to the system ([Shafahi et al., 2019](#_bookmark81)), is one of the few defences against adversarial attacks that has the ability to withstand strong attacks ([Nagarajan et al.,](#_bookmark66) [2012](#_bookmark66)). Event-triggered secure path tracking control for CAVs under deception attacks is another safeguard mechanism that could be employed by relevant stakeholders. This would help relieve the burden of the shareable vehicle communication network and to improve the tracking performance in the presence of deception attacks ([Gu et al.,](#_bookmark32) [2021](#_bookmark32)).
>
> A commonly encountered attack on position sensors is one that in- jects false data into the position measurements; for example, GPS spoofing is a typical security concern in position measurements exploiting GPS signal, which is a type of deception attacks ([Ju et al.,](#_bookmark43) [2020](#_bookmark43)). ***Anti-spoofing technology*** is therefore needed.
>
> For secure message dissemination in vehicular networks against in- sider attackers, who may tamper the content of the disseminated mes- sages, solutions have to go beyond traditional ***message encryption*** and key management-based approaches since these might fall short to deliver ([Chen et al., 2019](#_bookmark24)). To help a vehicle distinguish which message is true when the messages received from multiple nearby vehicles are conflicting, [Chen et al. (2019)](#_bookmark24) proposes the employment of ***novel heu- ristic decision algorithms***, while [Huang et al. (2014)](#_bookmark38) suggests a solution based on weighted ***voting algorithms***. This holistic and interactive approach is based on having every CAV or a significant subset of CAVs monitor other vehicles and categorise their behaviour, building on the tradition of distributed systems research by establishing consensus ([Abegaz et al., 2020](#_bookmark11)). By using voting mechanisms, these monitoring CAVs can determine if a vehicle is deceitful and conduct an election to make a determination of how to respond to the deceitful vehicle ([Abegaz](#_bookmark11) [et al., 2020](#_bookmark11)). Invalid or malicious behaviour can then be reported and subsequently treated so that does not disrupt the travel eco-system.

# Conclusions

> In an era where connected and automated mobility will most likely be the mainstream standard for providing transport services, the deceitful CAV could be a force of disruption and imbalance with adverse repercussions in the individual and societal level for transport envi- ronments. This article is an interdisciplinary position contribution, combining narratives from transport planning, traffic engineering, computing and applied social science with lessons learnt from a rapidly emerging and diversifying CAV literature; a literature that is still rela- tively underdeveloped when it comes to understanding and con- textualising the risks affiliated with the CAVs’ potential ability to deceive and disrupt in unprecedent ways future travel eco-systems.
>
> Our work aims to advance the understanding in this emerging the- matic area, by introducing and thoroughly describing the deceitful CAV, which is an umbrella term that describes inappropriate CAV behaviour (and its consequences) that could be classified as: *(a) suppression/cam- ouflage, (b) overloading, (c) mistake, (d) substitution, (e) target condition- ing, (f) repackaging capability signatures, (g) amplification* and *(h) reinforcing impression*. The paper identifies the diverse dimensions and expressions of these disruptive phenomena considering their possible unwelcome impacts, and eventually generates a map-based taxonomy that contextualises critical attack examples reflecting deceitful behav- iours according to their: *time frame*, *engagement*, *UTC infrastructure component, scale* (e.g., number of vehicles involved) and *impact* (how impactful a ‘disruption’ is for a user, few CAVs or a whole travel eco- system). We then propose mitigation strategies to safeguard CAV tech- nology that focus not only on techno-centric measures looking at the machine-based triple of vehicles, communication, and control system but also consider and address the human factor (i.e., reflecting the user and the human controller externalities) that could generate, help facil- itating or prevent deception or rogue behaviour. Our work testifies that even in an AI-centric travel eco-system it is humans who pose the
>
> greatest threat to CAVs in line with [Sheehan et al. (2019)](#_bookmark82) but at the same time they are the door-openers to solutions.
>
> It should be acknowledged that the paper refers to a technology and a set of problems that are still in their infancy form. Forecasting long-term CAV technologies’ adoption is thus not easy ([Bansal and Kockelman,](#_bookmark16) [2017](#_bookmark16)); the challenges of the future could be somewhat different from what we describe in this study. CAVs and their eco-systems are a dy- namic line of work with a high degree of uncertainty and unpredict- ability. However, setting up pro-actively the research scene for thinking as early as possible these new challenges and side-effects adds to the scientific state of art and prepares policy-makers for a number of cyber-threats and system-impacting behaviours. This could add to the overall effort that will allow us to prepare the ground for a more seamless transition to CAVs from a system of conventional human-driven and unconnected vehicles ([Manivasakan et al., 2021](#_bookmark58)). Our future studies will develop further this position contribution through work involving simulations, experiments, surveys, and elite interviews.

# Author statements

> Alexandros Nikitas: Conceptualisation, Data collection, Methodol- ogy, Analysis, Visualisation, Writing – original draft, Writing – review & editing. Simon Parkinson: Conceptualisation, Data collection, Method- ology, Analysis, Visualisation, Writing – original draft, Writing – review & editing. Mauro Vallati: Conceptualisation, Data collection, Method- ology, Analysis, Visualisation, Writing – original draft, Writing – review & editing.

# Acknowledgements

> We want to thank Mr Fernando Solis for helping us design [Fig. 2](#_bookmark9). Dr Mauro Vallati was supported by a UKRI Future Leaders Fellowship \[grant number MR/T041196/1\].

# References

> <span id="_bookmark11" class="anchor"></span>[Abegaz, B., Chan-Tin, E., Klingensmith, N., Thiruvathukal, G.K., 2020. Addressing rogue](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref1) [vehicles by integrating computer vision, activity monitoring, and contextual](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref1) [information. In: Proceedings Of 12th International Conference On Automotive User](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref1) [Interfaces And Interactive Vehicular Applications, pp. 62–64](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref1).
>
> <span id="_bookmark12" class="anchor"></span>[Ahmed, S., Juliato, M., Gutierrez, C., Sastry, M., 2021. Two-Point Voltage Fingerprinting:](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref2) [Increasing Detectability of ECU Masquerading Attacks. *ArXiv Preprint ArXiv*:](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref2) [2102.10128](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref2).
>
> <span id="_bookmark13" class="anchor"></span>[Al-Sabaawi, A., Al-Dulaimi, K., Foo, E., Alazab, M., 2021. Addressing malware attacks on](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref3) [connected and autonomous vehicles: recent techniques and challenges. In:](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref3)
>
> [Stamp, M., Alazab, M., Shalaginov, A. (Eds.), Malware Analysis Using Artificial](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref3) [Intelligence and Deep Learning. Springer, Cham](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref3).
>
> <span id="_bookmark14" class="anchor"></span>[Amoozadeh, M., Raghuramu, A., Chuah, C.N., Ghosal, D., Zhang, H.M., Rowe, J.,](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref4) [Levitt, K., 2015. Security vulnerabilities of connected vehicle streams and their](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref4) [impact on cooperative driving. IEEE Commun. Mag. 53 (6), 126–132](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref4).
>
> <span id="_bookmark15" class="anchor"></span>[Antoniou, G., Batsakis, S., Davies, J., Duke, A., McCluskey, T.L., Peytchev, E., et al.,](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref5) [2019. Enabling the use of a planning agent for urban traffic management via](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref5) [enriched and integrated urban data. Transport. Res. C Emerg. Technol. 98, 284–297](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref5).
>
> <span id="_bookmark16" class="anchor"></span>[Bansal, P., Kockelman, K.M., 2017. Forecasting Americans’ long-term adoption of](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref6) [connected and autonomous vehicle technologies. Transport. Res. Pol. Pract. 95,](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref6) [49–63](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref6).
>
> <span id="_bookmark17" class="anchor"></span>[Beg, A., Qureshi, A.R., Sheltami, T., Yasar, A., 2021. UAV-enabled intelligent traffic](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref7) [policing and emergency response handling system for the smart city. Personal](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref7) [Ubiquitous Comput. 25 (1), 33–50](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref7).
>
> <span id="_bookmark18" class="anchor"></span>[Beuran, R., Tang, D., Pham, C., Chinen, K.I., Tan, Y., Shinoda, Y., 2018. Integrated](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref8) [framework for hands-on cybersecurity training: CyTrONE. Comput. Secur. 78,](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref8) [43–59](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref8).
>
> <span id="_bookmark19" class="anchor"></span>[Bishop, L.M., Morgan, P.L., Asquith, P.M., Raywood-Burke, G., Wedgbury, A., Jones, K.,](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref9) [2020. Examining human individual differences in cyber security and possible](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref9) [implications for human-machine interface design. In: International Conference On](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref9) [Human-Computer Interaction. Springer, Cham, pp. 51–66](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref9).
>
> <span id="_bookmark20" class="anchor"></span>[Blum, J.J., Neiswender, A., Eskandarian, A., 2008. Denial of service attacks on inter-](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref10) [vehicle communication networks. In: 11th International IEEE Conference On](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref10) [Intelligent Transportation Systems. IEEE, pp. 797–802](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref10).
>
> <span id="_bookmark21" class="anchor"></span>[Campisi, T., Severino, A., Al-Rashid, M.A., Pau, G., 2021. The development of the smart](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref11) [cities in the connected and autonomous vehicles (CAVs) era: from mobility patterns](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref11) [to scaling in cities. Infrastructure 6 (7), 100](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref11).
>
> <span id="_bookmark22" class="anchor"></span>[Chan, A.C.F., Zhou, J., 2014. Cyber–physical device authentication for the smart grid](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref12) [electric vehicle ecosystem. IEEE J. Sel. Area. Commun. 32 (7), 1509–1517](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref12).
>
> <span id="_bookmark23" class="anchor"></span>[Chavarro, J.M.M., Colman, E., Vásquez, L.F.N., 2020. The effect of deceiving vehicles in](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref13) [an autonomous intersection. In: 2020 IEEE 6th World Forum on Internet of Things](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref13) [(WF-IoT). IEEE, pp. 1–5](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref13).
>
> <span id="_bookmark24" class="anchor"></span>[Chen, J., Mao, G., Li, C., Zhang, D., 2019. A topological approach to secure message](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref14) [dissemination in vehicular networks. IEEE Trans. Intell. Transport. Syst. 21 (1),](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref14) [135–148](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref14).
>
> <span id="_bookmark25" class="anchor"></span>[Chikaraishi, M., Khan, D., Yasuda, B., Fujiwara, A., 2020. Risk perception and social](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref15) [acceptability of autonomous vehicles: a case study in Hiroshima, Japan. Transport](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref15) [Pol. 98, 105–115](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref15).
>
> <span id="_bookmark26" class="anchor"></span>[Diakaki, C., Papageorgiou, M., Papamichail, I., Nikolos, I., 2015. Overview and analysis](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref16) [of vehicle automation and communication systems from a motorway traffic](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref16) [management perspective. Transport. Res. Pol. Pract. 75, 147–165](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref16).
>
> <span id="_bookmark27" class="anchor"></span>[Ebert, C., Weyrich, M., 2019. Validation of automated and autonomous vehicles.](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref17)
>
> [ATZelectronics Worldwide 14 (9), 26–31](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref17).
>
> <span id="_bookmark28" class="anchor"></span>[Edgar, T., Manz, D., 2017. Research Methods for Cyber Security. Syngress](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref18).
>
> <span id="_bookmark29" class="anchor"></span>[Ekman, F., Johansson, M., Karlsson, M., Strom̈berg, H., Bligård, L.O., 2021. Trust in](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref19) [what? Exploring the interdependency between an automated vehicle’s driving style](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref19) [and traffic situations. Transport. Res. F Traffic Psychol. Behav. 76, 59–71](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref19).
>
> <span id="_bookmark30" class="anchor"></span>[Fagnant, D.J., Kockelman, K., 2015. Preparing a nation for autonomous vehicles:](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref20) [opportunities, barriers and policy recommendations. Transport. Res. Pol. Pract. 77,](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref20) [167–181](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref20).
>
> <span id="_bookmark31" class="anchor"></span>[Furman, S., Theofanos, M.F., Choong, Y.Y., Stanton, B., 2011. Basing cybersecurity](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref21) [training on user perceptions. IEEE Secuirty. Privacy. 10 (2), 40–49](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref21).
>
> <span id="_bookmark32" class="anchor"></span>[Gu, Z., Yin, T., Ding, Z., 2021. Path tracking control of autonomous vehicles subject to](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref22) [deception attacks via a learning-based event-triggered mechanism. IEEE Transact.](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref22) [Neural Networks Learn. Syst. 32 (12), 5644–5653](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref22).
>
> <span id="_bookmark33" class="anchor"></span>[Guo, Q., Li, L., Ban, X.J., 2019. Urban traffic signal control with connected and](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref23) [automated vehicles: a survey. Transport. Res. C Emerg. Technol. 101, 313–334](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref23).
>
> <span id="_bookmark34" class="anchor"></span>Gupta, M., Benson, J., Patwa, F., Sandhu, R., 2020. Secure V2V and V2I communication in intelligent transportation using cloudlets. IEEE Trans. Service. Comput. [https://](https://doi.org/10.1109/TSC.2020.3025993) [doi.org/10.1109/TSC.2020.3025993](https://doi.org/10.1109/TSC.2020.3025993).
>
> <span id="_bookmark35" class="anchor"></span>[Ha, P., Chen, S., Du, R., Dong, J., Li, Y., Labi, S., 2020. Vehicle connectivity and](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref25) [automation: a sibling relationship. Front. Built. Environ. 199](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref25).
>
> <span id="_bookmark36" class="anchor"></span>[Han, K., Weimerskirch, A., Shin, K.G., 2014. Automotive cybersecurity for in-vehicle](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref26) [communication. IQT Quarterly 6 (1), 22–25](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref26).
>
> <span id="_bookmark37" class="anchor"></span>[Hu, S., Chen, Q.A., Sun, J., Feng, Y., Mao, Z.M., Liu, H.X., 2021. Automated discovery of](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref27) [denial-of-service vulnerabilities in connected vehicle protocols. In: 30th {USENIX}](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref27) [Security Symposium. USENIX Security 21](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref27).
>
> <span id="_bookmark38" class="anchor"></span>[Huang, Z., Ruj, S., Cavenaghi, M.A., Stojmenovic, M., Nayak, A., 2014. A social network](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref28) [approach to trust management in VANETs. Peer . Netwotk. Appl. 7 (3), 229–242](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref28).
>
> <span id="_bookmark39" class="anchor"></span>[Jeevitha, R., Bhuvaneswari, N.S., 2019. Malicious node detection in VANET session](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref29) [hijacking attack. In: 2019 IEEE International Conference on Electrical, Computer and](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref29) [Communication Technologies (ICECCT). IEEE, pp. 1–6](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref29).
>
> <span id="_bookmark40" class="anchor"></span>[Ji, H., Wang, Y., Qin, H., Wang, Y., Li, H., 2018. Comparative performance evaluation of](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref30) [intrusion detection methods for in-vehicle networks. IEEE Access 6, 37523–37532](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref30).
>
> <span id="_bookmark41" class="anchor"></span>[Jing, P., Huang, H., Chen, L., 2017. An adaptive traffic signal control in a connected](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref31) [vehicle environment: a systematic review. Information 8 (3), 101](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref31).
>
> <span id="_bookmark42" class="anchor"></span>[Jo, H.J., Kim, J.H., Choi, H.Y., Choi, W., Lee, D.H., Lee, I., 2019. MAuth-CAN:](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref32)
>
> [masquerade-Attack-Proof authentication for in-vehicle networks. IEEE Trans. Veh.](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref32) [Technol. 69 (2), 2204–2218](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref32).
>
> <span id="_bookmark43" class="anchor"></span>[Ju, Z., Zhang, H., Tan, Y., 2020. Deception attack detection and estimation for a local](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref33) [vehicle in vehicle platooning based on a modified UFIR estimator. IEEE Internet](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref33) [Things J. 7 (5), 3693–3705](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref33).
>
> <span id="_bookmark44" class="anchor"></span>[Kassens-Noor, E., Dake, D., Decaminada, T., Kotval-K, Z., Qu, T., Wilson, M.,](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref34) [Pentland, B., 2020. Sociomobility of the 21st century: autonomous vehicles,](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref34) [planning, and the future city. Transport Pol. 99, 329–335](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref34).
>
> <span id="_bookmark45" class="anchor"></span>[Katrakazas, C., Theofilatos, A., Papastefanatos, G., Härri, J., Antoniou, C., 2020. Cyber](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref35)
>
> [Security and its Impact on CAV Safety: Overview, Policy Needs and Challenges.](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref35) [Policy Implications of Autonomous Vehicles. Elsevier, The Netherlands, pp. 73–94](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref35).
>
> <span id="_bookmark46" class="anchor"></span>[Khan, S.K., Shiwakoti, N., Stasinopoulos, P., Chen, Y., 2020. Cyber-attacks in the next-](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref36) [generation cars, mitigation techniques, anticipated readiness and future directions.](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref36) [Accid. Anal. Prev. 148, 105837](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref36).
>
> <span id="_bookmark47" class="anchor"></span>[Khayatian, M., Mehrabian, M., Andert, E., Dedinsky, R., Choudhary, S., Lou, Y.,](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref37) [Shirvastava, A., 2020. A survey on intersection management of connected](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref37) [autonomous vehicles. ACM Trans. Cyber Phys. Syst. 4 (4), 1–27](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref37).
>
> <span id="_bookmark48" class="anchor"></span>[Kim, M.K., Park, J.H., Oh, J., Lee, W.S., Chung, D., 2019. Identifying and prioritizing the](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref38) [benefits and concerns of connected and autonomous vehicles: a comparison of](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref38) [individual and expert perceptions. Res. Trans. Business Manage. 32, 100438](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref38).
>
> <span id="_bookmark49" class="anchor"></span>[Kopelias, P., Demiridi, E., Vogiatzis, K., Skabardonis, A., Zafiropoulou, V., 2020.](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref39)
>
> [Connected & autonomous vehicles–Environmental impacts–A review. Sci. Total](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref39) [Environ. 712, 135237](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref39).
>
> <span id="_bookmark50" class="anchor"></span>[Lavrov, E.A., Volosiuk, A.A., Pasko, N.B., Gonchar, V.P., Kozhevnikov, G.K., 2018.](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref40)
>
> [Computer simulation of discrete human-machine interaction for providing reliability](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref40) [and cybersecurity of critical systems. In: 2018 Third International Conference on](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref40) [Human Factors in Complex Technical Systems and Environments (ERGO) S and](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref40) [Environments (ERGO). IEEE, pp. 67–70](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref40).
>
> <span id="_bookmark51" class="anchor"></span>[Lee, D., Hess, D.J., 2020. Regulations for on-road testing of connected and automated](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref41) [vehicles: assessing the potential for global safety harmonization. Transport. Res. Pol.](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref41) [Pract. 136, 85–98](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref41).
>
> <span id="_bookmark53" class="anchor"></span>[Li, Y., Velipasalar, S., 2020. Weighted Average Precision: Adversarial Example Detection](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref42) [in the Visual Perception of Autonomous Vehicles, 03751. *arXiv preprint arXiv*, 2002](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref42). <span id="_bookmark52" class="anchor"></span>[Liu, J., Xiao, Y., Wu, J., 2019. From ai to ci: a definition of cooperative intelligence in](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref43) [autonomous driving. In: International Conference on Internet of Vehicles. Springer,](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref43)
>
> [Cham, pp. 64–75](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref43).
>
> <span id="_bookmark54" class="anchor"></span>[Liu, N., Nikitas, A., Parkinson, S., 2020. Exploring expert perceptions about the cyber](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref44) [security and privacy of Connected and Autonomous Vehicles: a thematic analysis](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref44) [approach. Transport. Res. F Traffic Psychol. Behav. 75, 66–86](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref44).
>
> <span id="_bookmark55" class="anchor"></span>[Loukas, G., Karapistoli, E., Panaousis, E., Sarigiannidis, P., Bezemskij, A., Vuong, T.,](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref45) [2019. A taxonomy and survey of cyber-physical intrusion detection approaches for](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref45) [vehicles. Ad Hoc Netw. 84, 124–147](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref45).
>
> <span id="_bookmark56" class="anchor"></span>[Luo, Q., Cao, Y., Liu, J., Benslimane, A., 2019. Localization and navigation in](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref46) [autonomous driving: threats and countermeasures. IEEE Wireless Commun. 26 (4),](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref46) [38–45](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref46).
>
> <span id="_bookmark57" class="anchor"></span>[Ma, Y., Wang, Z., Yang, H., Yang, L., 2020. Artificial intelligence applications in the](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref47) [development of autonomous vehicles: a survey. IEEE/CAA J. Automatica Sinica 7](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref47) [(2), 315–329](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref47).
>
> <span id="_bookmark58" class="anchor"></span>[Manivasakan, H., Kalra, R., O’Hern, S., Fang, Y., Xi, Y., Zheng, N., 2021. Infrastructure](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref48) [requirement for autonomous vehicle integration for future urban and suburban](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref48) [roads–Current practice and a case study of Melbourne, Australia. Transport. Res. Pol.](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref48) [Pract. 152, 36–53](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref48).
>
> <span id="_bookmark59" class="anchor"></span>[May, A.D., Shepherd, S., Pfaffenbichler, P., Emberger, G., 2020. The potential impacts of](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref49) [automated cars on urban transport: an exploratory analysis. Transport Pol. 98,](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref49) [127–138](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref49).
>
> <span id="_bookmark60" class="anchor"></span>[Milakis, D., Van Arem, B., Van Wee, B., 2017. Policy and society related implications of](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref50) [automated driving: a review of literature and directions for future research.](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref50)
>
> [J. Intelligent. Trans. Syst. 21 (4), 324–348](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref50).
>
> <span id="_bookmark61" class="anchor"></span>[Modas, A., Sanchez-Matilla, R., Frossard, P., Cavallaro, A., 2020. Toward robust sensing](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref51) [for autonomous vehicles: an adversarial perspective. IEEE Signal Process. Mag. 37](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref51) [(4), 14–23](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref51).
>
> <span id="_bookmark62" class="anchor"></span>[Mostafizi, A., Koll, C., Wang, H., 2021. A decentralized and coordinated routing](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref52) [algorithm for connected and autonomous vehicles. IEEE Trans. Intell. Transport.](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref52) [Syst. 1–13](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref52).
>
> <span id="_bookmark63" class="anchor"></span>[Motallebi, S., Xie, H., Tanin, E., Qi, J., Ramamohanarao, K., 2019. Streaming route](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref53) [assignment for connected autonomous vehicles (systems paper). In: Proceedings of](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref53) [the 27th ACM SIGSPATIAL International Conference on Advances in Geographic](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref53) [Information Systems, pp. 408–411](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref53).
>
> <span id="_bookmark64" class="anchor"></span>[Mushtaq, A., Haq, I.U., Imtiaz, M.U., Khan, A., Shafiq, O., 2021. Traffic flow](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref54) [management of autonomous vehicles using deep reinforcement learning and smart](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref54) [rerouting. IEEE Access 9, 51005–51019](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref54).
>
> <span id="_bookmark65" class="anchor"></span>[Müter, M., Asaj, N., 2011. Entropy-based anomaly detection for in-vehicle networks. In:](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref55) [2011 IEEE Intelligent Vehicles Symposium, vol. IV. IEEE, pp. 1110–1115](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref55).
>
> <span id="_bookmark66" class="anchor"></span>[Nagarajan, A., Allbeck, J.M., Sood, A., Janssen, T.L., 2012. Exploring game design for](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref56) [cybersecurity training. In: 2012 IEEE International Conference on Cyber Technology](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref56) [in Automation, Control, and Intelligent Systems (CYBER). IEEE, pp. 256–262](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref56).
>
> <span id="_bookmark67" class="anchor"></span>[Narayanan, S., Chaniotakis, E., Antoniou, C., 2020. Shared autonomous vehicle services:](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref57) [a comprehensive review. Transport. Res. C Emerg. Technol. 111, 255–293](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref57).
>
> <span id="_bookmark68" class="anchor"></span>[Nikitas, A., Njoya, E.T., Dani, S., 2019. Examining the myths of connected and](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref58) [autonomous vehicles: analysing the pathway to a driverless mobility paradigm. Int.](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref58)
>
> [J. Automot. Technol. Manag. 19 (1–2), 10–30](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref58).
>
> <span id="_bookmark69" class="anchor"></span>[Nikitas, A., Michalakopoulou, K., Njoya, E.T., Karampatzakis, D., 2020. Artificial](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref59) [intelligence, transport and the smart city: definitions and dimensions of a new](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref59) [mobility era. Sustainability 12 (7), 2789](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref59).
>
> <span id="_bookmark70" class="anchor"></span>[Nikitas, A., Thomopoulos, N., Milakis, D., 2021a. The environmental and resource](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref60) [dimensions of automated transport: a nexus for enabling vehicle automation to](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref60) [support sustainable urban mobility. Annu. Rev. Environ. Resour. 46, 167–192](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref60).
>
> <span id="_bookmark71" class="anchor"></span>[Nikitas, A., Vitel, A.E., Cotet, C., 2021b. Autonomous vehicles and employment: an urban](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref61) [futures revolution or catastrophe? Cities 114, 103203](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref61).
>
> <span id="_bookmark72" class="anchor"></span>[Paddeu, D., Shergold, I., Parkhurst, G., 2020. The social perspective on policy towards](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref62) [local shared autonomous vehicle services (LSAVS). Transport Pol. 98, 116–126](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref62).
>
> <span id="_bookmark73" class="anchor"></span>[Parkinson, S., Ward, P., Wilson, K., Miller, J., 2017. Cyber threats facing autonomous and](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref63) [connected vehicles: future challenges. IEEE Trans. Intell. Transport. Syst. 18 (11),](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref63) [2898–2915](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref63).
>
> <span id="_bookmark74" class="anchor"></span>[Petrillo, A., Pescape, A., Santini, S., 2020. A secure adaptive control for cooperative](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref64) [driving of autonomous connected vehicles in the presence of heterogeneous](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref64) [communication delays and cyberattacks. IEEE Trans. Cybern. 51 (3), 1134–1149](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref64).
>
> <span id="_bookmark75" class="anchor"></span>[Pham, M., Xiong, K., 2021. A Survey on Security Attacks and Defense Techniques for](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref65) [Connected and Autonomous Vehicles. Computers & Security, p. 102269](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref65).
>
> <span id="_bookmark76" class="anchor"></span>[Pirri, P., Pahl, C., El Ioini, N., Barzegar, H.R., 2021. Towards cooperative maneuvering](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref66) [simulation: tools and architecture. In: 2021 IEEE 18th Annual Consumer](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref66) [Communications & Networking Conference (CCNC). IEEE, pp. 1–6](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref66).
>
> <span id="_bookmark77" class="anchor"></span>[Porte, M., Dey, S., Joshi, A., Hespanhol, P., Aswani, A., Johnson-Roberson, M.,](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref67) [Vasudevan, R., 2020. Detecting deception attacks on autonomous vehicles via linear](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref67) [time-varying dynamic watermarking. In: 2020 IEEE Conference on Control](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref67) [Technology and Applications (CCTA). IEEE, pp. 1–8](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref67).
>
> <span id="_bookmark78" class="anchor"></span>[Qayyum, A., Usama, M., Qadir, J., Al-Fuqaha, A., 2020. Securing connected &](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref68) [autonomous vehicles: challenges posed by adversarial machine learning and the way](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref68) [forward. IEEE Commun. Survey. Tutorial. 22 (2), 998–1026](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref68).
>
> <span id="_bookmark79" class="anchor"></span>[Rezgui, J., Gagne´, E´., Blain, G., St-Pierre, O., Harvey, M., 2020. Platooning of](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref69)
>
> [autonomous vehicles with artificial intelligence V2I communications and navigation](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref69) [algorithm. In: 2020 Global Information Infrastructure and Networking Symposium](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref69) [(GIIS). IEEE, pp. 1–6](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref69).
>
> <span id="_bookmark80" class="anchor"></span>[Sanders, C., Wang, Y., 2020. Localizing spoofing attacks on vehicular GPS using vehicle-](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref70) [to-vehicle communications. IEEE Trans. Veh. Technol. 69 (12), 15656–15667](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref70).
>
> <span id="_bookmark81" class="anchor"></span>[Shafahi, A., Najibi, M., Ghiasi, A., Xu, Z., Dickerson, J., Studer, C., et al., 2019.](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref71)
>
> [Adversarial Training for Free!. *arXiv preprint arXiv:1904.12843*](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref71).
>
> <span id="_bookmark82" class="anchor"></span>[Sheehan, B., Murphy, F., Mullins, M., Ryan, C., 2019. Connected and autonomous](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref72) [vehicles: a cyber-risk classification framework. Transport. Res. Pol. Pract. 124,](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref72) [523–536](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref72).
>
> <span id="_bookmark83" class="anchor"></span>[Shrestha, R., Nam, S.Y., Bajracharya, R., Kim, S., 2020. Evolution of V2X communication](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref73) [and integration of blockchain for security enhancements. Electronics 9 (9), 1338](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref73).
>
> <span id="_bookmark84" class="anchor"></span>[Sitawarin, C., Bhagoji, A.N., Mosenia, A., Chiang, M., Mittal, P., 2018. Darts: Deceiving](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref74) [Autonomous Cars with Toxic Signs. *arXiv preprint arXiv*, 1802.06430](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref74).
>
> <span id="_bookmark85" class="anchor"></span>Sun, X., Yu, F.R., Zhang, P., 2021. A survey on cyber-security of connected and autonomous vehicles (CAVs). IEEE Trans. Intell. Transport. Syst. [https://doi.org/](https://doi.org/10.1109/TITS.2021.3085297) [10.1109/TITS.2021.3085297](https://doi.org/10.1109/TITS.2021.3085297).
>
> <span id="_bookmark86" class="anchor"></span>[Talebian, A., Mishra, S., 2018. Predicting the adoption of connected autonomous](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref76) [vehicles: a new approach based on the theory of diffusion of innovations. Transport.](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref76) [Res. C Emerg. Technol. 95, 363–380](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref76).
>
> <span id="_bookmark87" class="anchor"></span>[Taylor, S.J., Ahmad, F., Nguyen, H.N., Shaikh, S.A., Evans, D., Price, D., 2021. Vehicular](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref77) [platoon communication: cybersecurity threats and open challenges. In: 2021 51st](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref77) [Annual IEEE/IFIP International Conference on Dependable Systems and Networks](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref77) [Workshops (DSN-W). IEEE, pp. 19–26](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref77).
>
> <span id="_bookmark88" class="anchor"></span>[Thomopoulos, N., Givoni, M., 2015. The autonomous car—a blessing or a curse for the](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref78) [future of low carbon mobility? An exploration of likely vs. desirable outcomes. Eur.](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref78)
>
> [J. For. Res. 3 (1), 1–14](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref78).
>
> <span id="_bookmark89" class="anchor"></span>[Thomopoulos, N., Nikitas, A., 2019. Smart urban mobility futures: editorial for special](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref79) [issue. Int. J. Automot. Technol. Manag. 19 (1–2), 1–9](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref79).
>
> <span id="_bookmark90" class="anchor"></span>[Tor̈ok̈, A](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref80)´[., Szalay, Z., Uti, G., Verebélyi, B., 2020. Modelling the effects of certain cyber-](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref80)
>
> [attack methods on urban autonomous transport systems, case study of Budapest.](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref80)
>
> [J. Ambient Intell. Hum. Comput. 11 (4), 1629–1643](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref80).
>
> <span id="_bookmark91" class="anchor"></span>[Vallati, M., Chrpa, L., 2018. A principled analysis of the interrelation between vehicular](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref81) [communication and reasoning capabilities of autonomous vehicles. In: 2018 21st](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref81) [International Conference on Intelligent Transportation Systems (ITSC). IEEE,](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref81)
>
> [pp. 3761–3766](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref81).
>
> <span id="_bookmark92" class="anchor"></span>[Vallati, M., Chrpa, L., 2020. Reducing traffic congestion in urban areas via real-time Re-](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref82) [routing: a simulation study. In: Australasian Joint Conference on Artificial](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref82) [Intelligence. Springer, Cham, pp. 69–81](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref82).
>
> <span id="_bookmark93" class="anchor"></span>[Vallati, M., Scala, E., Chrpa, L., 2021. A hybrid automated planning approach for urban](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref83) [real-time routing of connected vehicles. In: 24th IEEE International Conference on](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref83) [Intelligent Transportation. IEEE](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref83).
>
> <span id="_bookmark94" class="anchor"></span>[van der Heijden, R., Lukaseder, T., Kargl, F., 2017. Analyzing attacks on cooperative](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref84) [adaptive cruise control (CACC). In: 2017 IEEE Vehicular Networking Conference](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref84) [(VNC). IEEE, pp. 45–52](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref84).
>
> <span id="_bookmark95" class="anchor"></span>[Vivek, S., Yanni, D., Yunker, P.J., Silverberg, J.L., 2019. Cyberphysical risks of hacked](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref85) [internet-connected vehicles. Phys. Rev. 100 (1), 012316](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref85).
>
> <span id="_bookmark96" class="anchor"></span>[Wang, P., Wu, X., He, X., 2020. Modeling and analyzing cyberattack effects on connected](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref86) [automated vehicular platoons. Transport. Res. C Emerg. Technol. 115, 102625](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref86).
>
> <span id="_bookmark97" class="anchor"></span>[Wang, W., Fida, M.H., Lian, Z., Yin, Z., Pham, Q.V., Gadekallu, T.R., Su, C., 2021. Secure-](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref87) [enhanced Federated Learning for Ai-Empowered Electric Vehicle Energy Prediction.](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref87) [IEEE Consumer Electronics Magazine](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref87).
>
> <span id="_bookmark98" class="anchor"></span>[Wu, W., Li, R., Xie, G., An, J., Bai, Y., Zhou, J., Li, K., 2019. A survey of intrusion](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref88) [detection for in-vehicle networks. IEEE Trans. Intell. Transport. Syst. 21 (3),](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref88) [919–933](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref88).
>
> <span id="_bookmark99" class="anchor"></span>[Xie, Y., Gartner, N.H., Chowdhury, M., 2017. Editors’ notes: special issue on connected](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref89) [and autonomous vehicles. Transport. Res. C Emerg. Technol. 100 (78), 34–36](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref89).
>
> <span id="_bookmark100" class="anchor"></span>[Xie, Y., Zhou, Y., Xu, J., Zhou, J., Chen, X., Xiao, F., 2021. Cybersecurity Protection on](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref90) [In-vehicle Networks for Distributed Automotive Cyber-physical Systems: State-of-](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref90) [the-art and Future Challenges. Practice and Experience, Software](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref90).
>
> <span id="_bookmark101" class="anchor"></span>[Xing, Y., Lv, C., Cao, D., Hang, P., 2021. Toward human-vehicle collaboration: review](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref91) [and perspectives on human-centered collaborative automated driving. Transport.](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref91) [Res. C Emerg. Technol. 128, 103199](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref91).
>
> <span id="_bookmark102" class="anchor"></span>[Zhang, T., Antunes, H., Aggarwal, S., 2014. Defending connected vehicles against](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref92) [malware: challenges and a solution framework. IEEE Internet Things J. 1 (1), 10–21](http://refhub.elsevier.com/S0967-070X(22)00100-7/sref92).
