## Weekly Update
### Alex
**PhD**
* Met with Dr. Clarno
  * He strongly supports testing the OpenMC algorithms and writing a paper on them, likely because of his experience trying to ORNL what's wrong with SCALE
  * Got batch results from TACC for this
  * Dr. Gentry pointed me in the direction of some papers that could help with this (and my own model)
* He also thinks doing a progressive addition of fidelity to my system is a good idea which I agree with
  * IE take a super simple system still (2 volume) and just add graphite migration and see what happens there
* Somewhat skeptical of the premise of the thesis due to physical uncertainty
* Started working on the actual math, some things I've noticed
  * All reports seem to deal with these things in terms of concentration. This is potentially a problem because we are interested in simulating gamma spectroscopy, meaning we definitely want atom counts
  * But maybe it's fine because we will know the total volume of gases in the off-gas tank? If you do it anywhere else though it won't work
  * Another concern is that we definitely do not know the value of any of the concentrations at the interfaces of these locations (graphite and bubbles)
    * Going to be meeting with a professor on my floor who would know the answer to this one
##

**Review Paper**
* Might be getting scope creeped but I'm not sure
  * Considering adding in section about wall deposition for aerosols in the off-gas system
  * Considering adding table of solubility data like Henry's constants

##

**VR1**
* It's looking rough the way I've been coding it

## Help/Questions
### Alex
* We definitely do not know the value of any of the concentrations at the interfaces of these locations... what to do?

## Meeting Minutes
* idea: do sample calculation of mass transfer within regions and see if interface is appreciable different that you can just do bulk stuff such as j = ka(C_bulk1 - C_bulk2)


## New Action Items 
### Alex
* reformat the solving section so that it talks about LWRs/CRAM first and then give an example of the MSR thing
  * show tiled matrix version of the different GBRs with some sort of diagram
* final section start sketching methodology
* add that in future work we will implement into toy problem, then into MSR problem, then use reduced order methods to turn it into something that works with a real system. can also constrain the parameters experimentally (probably should do that)
* use openmc plot with colors in log scale


