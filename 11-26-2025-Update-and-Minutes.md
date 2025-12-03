## Alex Weekly Update

**PhD**

MSR workshop happened, lots of good talks with people. New contacts of interest are Hunter Andrews and Ammon Willams. Both seem pretty eager to work together.

Dr. Andrews even asked that I come up with some sort of experiment that they can do with their LIBS system to verify some of my work. The only issues are that 1) no one knows iodine volatility and 2) LIBS is mainly elemental. Maybe this means I can design an experimental concept that will help determine some iodine volatility? Not sure. But he pretty much offered an internship as well.

Spoke for a while with Joanna MacFarlane as well which was an honor. Interestingly she seems kind of unconcerned with iodine volatility as she seems convinced that most of the iodine that will show up is probably from aerosols. They spoke about chemistry stuff I didn't understand following this.

Ammon Williams at INL also seems to be doing some work similar to Dr. Andrews and Dr. MacFarlane with LIBS and he has published some interesting stuff. He seems interested in what I'm doing and wants to keep in contact so I plan on chatting with him more.

Lastly, Lee Kyoung is a very interesting guy who I spoke to again. He wants to work with me but has no funding. He knows a lot about the modeling side of gas transport so I'm hoping he can help. He mentioned being on my committee, but I think that's a bit too far too quickly.

I've tried to set up meetings with Dr. Andrews and Dr. Lee some time in the near future to discuss further.

In the meantime, I did a lot of coding to make my multiregion model more user friendly. I think it worked, but I'm still unsure of if the model is worth anything.

##

**Review Paper**

No news

##

**PHYSOR**

Journal effort: bit of a horror, seems that the hand calc actually doesn't agree with OpenMC. The reason that I thought it did was because the core region values match, but apparently the rest of the regions don't. That's pretty weird considering, so I've sent some emails asking for help. Not going to slam my head into this for much longer without help since there are certainly more pressing matters


**VR1**

No news but will work on it maybe next week


##

### Help/Questions 
* 

## Mina Weekly Update
* Slow week because of Thanksgiving break. I've digitized my learnings so far.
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

* Reviewing Brandon's paper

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


### Help/Questions
*

## Meeting Minutes

* 



## New Action Items 
* 

