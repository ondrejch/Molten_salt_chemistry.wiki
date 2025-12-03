## Alex Weekly Update

### PhD

**ORNL**
Met with Daniel Orea, Bob Salko, and Will Gurecky (and Dr. Clarno) to talk about my project. 
Will Gurecky said that he ("we") is trying to do essentially the same exact thing as me and that they have run into the same problems. 
They seemed very interested in the work and made an unofficial offer to sponsor me next summer. 
He sent me some presentations that he made regarding it and talked at length about the numerical difficulties of solving it. 
While very interesting, he did seem to be rambling about things that probably don't affect me in practice. 

I did learn some very important things, though:
* mass transfer terms are non-linear because the interfacial area depends on concentration leading to a squared term
* CRAM solve probably needs to be modified due to the nonlinearity, except maybe it doesn't if the nonlinearity is weak enough which it seems like aybe it is? 
* NEAMS/MOOSE is NOT able to simply do all of this

He linked his github for the code for me to examine how he's setting up his system. 

**ORMATEX**

This is the code I mentioned just above. It does indeed seem to be attempting to do what I'm doing. 
I spent a good while examining the source code and I've come to the conclusion that he's kind of doing it in the same way that I'm doing it but he's a way better programmer. 
I haven't really gleaned anything from it to be honest, the conversation I had with him directly was far more helpful. 

Once I finally traced where the mass transfer was being calculated, it ended up being done with no helpful documentation and all default parameters that were never specified. 
This implies to me that not only are we doing the same thing but we are indeed at roughly the same stage. 

**Meeting with Shahbazi**

I will be meeting with Dr. Shahbazi shortly after this to discuss some mass transfer questions and follow-ups with what I learned from my ORNL meeting

##

### Review Paper

Corrected some things but then realized that I actually understand much less than I thought I did so I set up a meeting w/ Dr. Shahbazi

##

### PHYSOR

Met with Dr. Mascolino for a quick chat about some issues. 
Turns out I REALLY should not have been just fudging some flux number to get an intuition for behavior. 
He really didn't like that I did that even though he agreed that it isn't my main problem. 
Going to wait to keep working on this so I don't get too distracted from the PhD

##

### ME 388D

Spent some time creating a diffusion discretization homework only to realize that the way Duderstadt and Hamilton do it is the opposite of how Kevin T. Clarno does it in the slides rendering what I made essentially useless. 
I'm not 100% sure on what the difference is. 
I'm sure they give the same results, but it might be some sort of finite element vs finite volume thing. 

##

### Help/Questions 
* 

## Mina Weekly Update
* Tried installing FactSage but ran into some issues. I need to discuss which of the following options is the best:
1. If a network server already exists, then I need the drive letter for the network drive where FactSage resides 
2. If a network doesn't exist and we want one, it looks like we'll need to set up the mapped network drive on a department server.
3. If we only want local installs, then it seems that physical USB/dongly (FactSage HASP security key) must be plugged in to use

> For now I have the standalone local install with what seems to be limited capability.

*I think thermochimica is setup with Ubuntu so I can write and compile Fortran driver files. Demo worked!
<img width="778" height="967" alt="image" src="https://github.com/user-attachments/assets/855a5d16-c8f9-4e8a-8b0e-0f2899c4f53b" />


* Summary of what I've learned so far

[U-235 Sourdough Cycle] Process of continuously adding fresh fuel salt in a way analogous to maintaining sourdough. The in core fuel salt volume (fissile mass) will increase until it eventually doubles, which can theoretically be used to start another core. This means you can avoid enrichment, fuel fabrication, and handling of solid fuel/waste streams.

[In core fuel salt] Salt (chloride or fluoride salts) that have nuclear fuel dissolved in them that are actually in the part of the reactor where the fission is occurring. Fission only occurs in core because it's engineered to have high neutron flux while everything outside of the core is designed to kill (absorb) neutrons. 

$$ U^{+4}F_4^{-4}, Th^{+4}F_4^{-4}, PuF_4 $$

[Coolant salt] A good example is FLiBe. Used as a coolant over water for its ability to remain liquid at high temperature and low pressure. It also has a large heat capacity, low vapor pressure, and can dissolve fissile material directly.

$$ \mathrm{UF_4  \rightarrow U^{4+} + 4F^-} $$

$$ F^{-}Li^{+} ,  Be^{+2}F_2^{-2} $$

[Multivalency] Uranium is multivalent and has multiple oxidation states. However, only UF4 and UF6 are stable. For many heavy transition metals, shedding outer electrons (in d and f orbitals) actually makes them more stable since they're so loosely bound. Therefore, oxidation is stabilizing for U in the presence of F. You can't think in terms of the octet rule and lewis dot structures for these elements!

[Transuranic] Elements with an atomic number greater than 92. These are mostly synthetic except for Plutonium and Neptunium and are radioactively stable so they decay into other elements. 

[Criticality] When a nuclear chain reaction is self sustaining because the fission produces more than 1 neutron on average that goes on to strike another nucleus.

> Sub-critical: Less than 1 neutron produced

> Super-critical: More than 1 neutron produced

> U-235 produces 2-3 neutrons on average

[Uranium Enrichment] Increasing concentration of U-235 isotope (natural concentration of ~0.7%) since U-238 is the more abundant and the heavier isotope, via gas centrifuge (takes advantage of mass difference since there are no chemical differences).

> Enrichment starts with "yellowcake", which is uranium oxide powder that is produced via in-situ leaching at a majority of the world's uranium mines. [source1](https://world-nuclear.org/nuclear-essentials/how-is-uranium-made-into-nuclear-fuel)

> Multi-stage water process converts uranium oxide into UF6 (hex) [source2](https://ukinventory.nda.gov.uk/wp-content/uploads/2014/01/Fact-sheet-uranium-enrichment-and-fuel-manufacture.pdf)

> UF6 is solid at ambient temperature and is heated until it is vaporized  

> Gas centrifuges are cascaded, with the depleted (heavier) gases being fed back into the beginning and the enriched (lighter) gases moving forward for further processing.

[LEU] Low Enriched Uranium; <20% enriched

[Neutron moderator] Material that reduces the speed of fast neutrons without capturing any, thus converting fast neutrons into "thermal" neutrons that have minimal kinetic energy. These thermal neutrons are much more likely to propagate nuclear chain reactions. We don't want salt permeating our moderators because they change its properties and degrade the material! 

> Neutrons don't usually exist freely/unbounded and have a half life of about 10 minutes. When generated by fission/fusion, they have several MeV of energy.

$$ E = \frac{1}{2} m_n \langle v^2 \rangle = \frac{3}{2} k_B T $$

> Equipartition theorem relates the kinetic energy to temperature....therefore "thermal neutron" refers to transfer of KE to moderator

[Cross section] Characteristic area that corresponds to the probability a nuclear reaction will occur. 

> Some types:

<img src="https://github.com/user-attachments/assets/2368e8ee-a99a-49b1-90e2-478fd612c2ad" width="300">

[Form and Location of Moderators] Critical to safety since they can corrode and ablate as the hottest part of the reactor. Classically made out of high-purity graphite. Some other examples include heavy and light water.

> The ideal moderator has a high scattering cross section, low absorption cross section, and low mass (promotes elastic collision by having nearly identical mass to neutron)

> Mean logarithmic reduction of neutron energy per collision (accounts for the fact that scattering won't always occur perfectly elastically and scatter 180&deg;. There is a spread between 0-180&deg; that the logarithm captures, since sometimes no energy is transferred (0&deg;).

$$
\xi = \ln\left(\frac{E_0}{E}\right)
= 1 - \frac{(A-1)^2}{2A} \ln\left(\frac{A+1}{A-1}\right)
\approx \frac{2}{A + \frac{2}{3}}
$$

> Here, A is atomic mass and the simplification holds for heavy target molecules of A > 10.

$$ n = \frac{1}{\xi} (\ln(E_0) - \ln(E_1)) $$

> The number of collisions required for the neutron to go from E_0 to E_1

[Passive safety features of MSRs]

> Reactor overheats -> Liquid salt expands -> Leakage of neutrons from reactor core increases -> less fission -> temperature decreases

> Reactor overheats -> melts plug of solid salts -> molten salt drains -> reaction stops

[Void Coefficient] Measure of how much the reactivity of a nuclear reactor changes as voids (typically steam bubbles) form in the reactor moderator/coolant (liquid). [source3](https://nstopenresearch.org/articles/2-43)

> Negative void coefficient: Reactivity &darr; when void &uarr;

> Positive void coefficient: Reactivity &uarr; when void &uarr; . For example, if the coolant acts as a neutron absorber, then increasing the void would increase reactivity. [source4](https://en.wikipedia.org/wiki/Void_coefficient)

[Fluorine potential] The redox potential of molten fluorine salts. Controlling this parameter is key to limiting corrosion!

> High: More UF4, which wants to oxidize Cr. This is corrosive!

> Low: More UF3, which wants to reduce Cr. This can cause solid metals to plate out (when they become neutral charge) and cause fouling

[Controlling UF<sub>3</sub>/UF<sub>4</sub> ratio to control fluorine potential] Key is that UF<sub>3</sub> and UF<sub>4</sub> are both stable in certain chemical conditions. Whether they want to be reduced/oxidized depends on the availability of a donor/acceptor of electrons. The right ratio creates a redox buffer that prevents corrosion and plating. The ratio also determines the fluorine potential. 

1. UF<sub>4</sub> salt forms 

> In this step, F is reduced to F-, which is extremely stable and inert after fulfilling its octet. F- will not get oxidized.

2. UF<sub>4</sub> + e<sup>-</sup> ⇌ UF<sub>3</sub> + F<sup>-</sup>

> UF_4 oxidizes Cr and takes the electron since it is energetically favorable (because e- is available, in the Cr)

> Then U undergoes a change in oxidation state from U<sup>4+</sup> to U<sup>3+</sup>

> Now, the U<sup>3+</sup> only needs 3 F<sup>-</sup> to stabilize, kicking out one F-

3. Cr -> Cr<sup>2+</sup>. + 2e<sup>-</sup>

> Without the metallic valence electron, the cationic Cr detaches from the metal lattice and enters solution

4. Cr<sup>2+</sup> + 2F<sup>-</sup> ⇌ CrF<sub>2</sub> and Cr<sup>3+</sup> + 3F<sup>-</sup> ⇌ CrF<sub>3</sub>

> The salt is full of F<sup>-</sup> ions, so the Cr cation immediately forms an ionic compound 

> Even worse, the salt becomes _more oxidizing_ because CrF_2 and CrF_4 shift redox equilibrium, making Cr easier to dissolve

>> Because fluorine ions are consumed by the Cr<sup>2+</sup>/Cr<sup>3+</sup>, reaction 2 is shifted towards the right (according to Le Chatliers) to try and make more F<sup>-</sup>. To do so, it needs more electrons, which it will get from the metal via increased oxidation of Cr. 

5. Cr<sup>2+</sup> + 2UF<sub>3</sub> -> Cr (redeposited metal) + 2UF<sub>4</sub>

> Self-healing redox mechanism where UF<sub>3</sub> protects the Hastelloy. This occurs when fluorine potential is low enough (there's enough UF<sub>3</sub>)

> UF<sub>3</sub> getting oxidized is energetically favorable when there's an electron sink (Cr) available. 

[Add reducing agents to control fluorine potential] Reducing agents include Be, Zr, Li. They all act like UF<sub>3</sub> but are stronger.

* Reviewing Braydon's paper

"From this relation, we find that for reactions where the same number of electrons are exchanged and concentrations are constant, potential will scale in parallel, preserving the difference in standard potentials of each species. This is why the proposed pairing methodology only compares potentials of half reactions with the same valence state."

[Nernst Equation] 

$$ E = E^{0} - \frac{RT}{nF}\ln(Q_r), \quad Q_r = \frac{[\text{product}]}{[\text{reactant}]} $$

> E = electrochemical potential, E0 = Species standard potential, F = Faraday's Constant, n = number of electrons, Qr = reaction quotient

> Derivation: 

$$ E^{\circ} = E^{\circ}_{reduction} -E^{\circ}_{oxidation} $$

$$ \Delta G = \Delta G^{\circ} + RT \ln Q $$

$$ \Delta G = -nFE \,\ \Delta G^{\circ} = -nFE^{\circ} $$

[Activity] Effective concentration that is thermodynamically relevant. MSRs are extremely non-ideal due to strong ion-ion interactions 

> Ideal: concentration = activity

> Non-ideal: concentration =/= activity

RT/nF is the same for 2 half reactions since n is equal (because same valence charge between target and surrogate).

So, if Q1 and Q2 are similar, then even if absolute potentials move, the difference between the two is the same (temperature dependence isn't a problem).




**To-Do for Next Week**

### Help/Questions
*Why does delayed neutron release make criticality possible?
> Ans: System can't be controlled by just prompt neutrons. Delayed neutrons are generated from fission products decaying. These can be controlled better. 

*Why do H,O,S,P,Cl,I,N,C,Si have no surrogates?

*Why exactly is fission oxidative? From my understanding fission products have an lower average valency than UF4, so we have some excess fluorine. Does this then push reaction 2 back towards the left to create UF4? Does the increased UF4 then oxidize Cr?


## Meeting Minutes

* Why is fission oxidative?   
  * (I am just writing down exactly what he says and I don't fully understand it but maybe you will) "So it IS oxidative? It doesn't depend?" "Well it does depend in a way. The point is that uranium is tetravalent in most fuels, so if you have UO2 or UF4 then uranium has a valency of 4. Then when it fissions the uranium is gone and you have a 4+ valency (?). This 4+ should get picked up by some electrons to be reduced so you end up with eg 2 oxygens with 2- or 4 fluorines with 1- and you have lost your +4. The average valency of fission products is something like +3 if you just sum up all the fission product spectrum. This is explained in [some 1974 chemistry paper](https://www.sciencedirect.com/science/article/pii/002231157490124X). I'll find it. Basically if you have four valent fuel then per fission if you generate like 3.5 valencies per fission then that makes it oxidative. If you have a trivalent fuel though, like UCl3, then you're actually gaining valencies per fission and that makes it reductive." 

* FactSage is NOT export controlled

## New Action Items 
* 

