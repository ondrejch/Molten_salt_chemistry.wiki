## Weekly Update
### Alex
**PhD**

Found professor to ask about mass transfer. He helped me but didn't necessarily solve my issue. He does agree that you can ignore the "equal concentration layer" and just use the interface value, but what he said was if you don't know the bulk concentration of both the salt and the pore then it is not possible to solve for the interface layer **at steady-state**, but if you want to start from t=0 with a boundary condition of C_{pore}=0 and time step it to steady-state, you can do that

Alternatively, you can make a third region on the other side of the pore space and have it be a graphite sink with the boundary condition of C_{gr}=0 at x=inf. 

He kept emphasizing the idea that boundary conditions and limits are the main thing you should worry about, so I'm gonna take that to heart. He also kept asking if I had a function that describes the xenon behavior in the pore, which I don't, but I imagine that it is governed primarily by pressure and he advised to use Henry's law (which people already do in the literature)

Shahbazi told me to make a flowing loop in OpenMC and include an off-gas for PHYSOR. He said to include stuff about what solver/algorithm you should use to do it (AKA not the ones in OpenMC that don't work, discuss how you have to use CRAM or some other rational solver because of the eigenvalues, etc) and that he wants to help me write it

I also talked for a while with Andres. He was pretty helpful and he told me about his work at Argonne during which he compiled an extensive list of mass transfer correlations which I may include in the paper and make him a co-author because it's a lot of work. He agrees that what is likely best is to start with a transient and pore space at 0 concentration. He gave me some documents with mass transfer [here](https://docs.google.com/document/d/1oQbVYK3VDR2JJETEbZGTDN0ouQ0030BIds1TDvytP5s/edit?tab=t.0) and [here](https://docs.google.com/document/d/1Hrlno8qgUGBp_KGroZ9noRAAeQrjSLadV-i-crrFAgk/edit?tab=t.4msb1hjezyw0)

##

**Review Paper**

See final paragraph of above

##

**OpenMC Integrator Investigation**

I guess I have a 4th thing now kind of. I have created a correlation matrix to prove that the only thing that affects the accuracy of the transfer rate is the integrator. It's shown below. This can serve as a mathematical (kind of) motivation for writing a short paper about what's going wrong. I sent it to Shahbazi and he liked it

<img width="647" height="539" alt="image" src="https://github.com/user-attachments/assets/041482b5-5e95-47e7-9537-e35139f40ea1" />

Looked a bit into what separates the integrators that work from the ones that don't and it's actually very obvious: the ones that don't work use "fourth order commutator-free" algorithms. So I looked into the documentation provided in the source code and started mapping the theory to the actual functions as shown below.

This is a Runge-Kutta 4th order method. It works
<img width="969" height="651" alt="Screenshot 2025-09-17 at 09 15 38" src="https://github.com/user-attachments/assets/b5de536e-28f8-4a2f-86ce-89d7701de5d1" />

This is some sort of predictor-correct Runge-Kutta 4th order method with that commutator-free thing. It does not work
<img width="790" height="692" alt="Screenshot 2025-09-17 at 09 15 51" src="https://github.com/user-attachments/assets/f580b89f-7626-4492-81bc-463ac432cb1c" />


##

**VR1**

What is a damper? It seems to be only in the control rod assemblies but it's not in the control rod "universe" which is confusing me. 

I have restructured the way the lattice units are organized and it seems to have fixed all the bugs. I haven't closed the related issues because I didn't test it fully yet but it looks good. Yippee!

## Help/Questions
### Alex
* 

## Meeting Minutes

On startup transients: be ready for the first time trying this for it to explode. Usually what you want is to get it to steady-state from startup and then save those values for the next runs instead of doing it every time. Evey if you do get it to perfectly converge at steady-state, if you then feed it those values it will probably just instantly go to steady-state or do something weird instead of modeling a real transient. 

Also be very careful with numerical precision and values being the same -> can end up with one sig fig or even no sig figs, so definitely use other people's solvers whenever you can like scipy or whatever


## New Action Items 
### Alex

**From Last Week**

* reformat the solving section so that it talks about LWRs/CRAM first and then give an example of the MSR thing
  * show tiled matrix version of the different GBRs with some sort of diagram
* final section start sketching methodology
* add that in future work we will implement into toy problem, then into MSR problem, then use reduced order methods to turn it into something that works with a real system. can also constrain the parameters experimentally (probably should do that)

**New** 
* Look into compartment modeling
* Take a look at [this](https://www.sciencedirect.com/science/article/pii/S002954932300239X?via%3Dihub) for motivation for mass transfer loop that i'm going to try for PHYSOR (mass transfer as in flow not as in to graphite)
* Run decay only problem rather than burnup
* Add Andres stuff to appendix, do solubility section. Please just get this draft done man it's so painful
