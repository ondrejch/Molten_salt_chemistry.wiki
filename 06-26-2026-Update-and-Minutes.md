## Alex Weekly Update

### PhD

The other two sections are obviously also part of my PhD, but I'll talk about the proposal here. 
I'm making good progress, I'd say that I've actually got it mostly written** and by that I mean that I have regurgitated everything I wanted to say that I already know and what's left is the stuff I plan on figuring out. So I need to meet with Dr. Clarno to check what I should include and what I shouldn't because if I can propose without knowing exactly how I want to do the forward problem then maybe I can just do that. I just say that because theoretically I'm kind of at the point where all that's left is to "simply solve it" and the theoretical framework is almost finalized. That seems like enough to propose with-- at least to me.

Thoughts on inverse problem: we need to be careful because we are going to be generating test data and reconstruction with the same model

I made a GitHub for MSGATR finally. Currently private but this should probably make it easier to track my changes

##

### MSGATR

My own solver code that I've developed off-and-on for a while now has the working name "MSGATR" (Molten Salt GAs TRansport). I have worked a bit with Gemini to clean it up. (Yes, I have finally caved and began using AI for the first time. Betrayal of one's self is a wound that cannot heal.) It does the same thing but now it's actually somewhat readable. Now that I can understand better what I actually made, I'll try to integrate it with ORMATEX rather than my manual CRAM solver. Maybe I'll add the option to choose your integrator. 

Ran into some issues trying to get MSGATR to run an ORMATEX integration. The first thing that needed to happen was convert all arrays to jax arrays. That wasn't so bad, but JAX also makes you have a very specific class structure to use its integration which meant I had to add a new class with a LHS and RHS attribute in it. That's fine. But the problem is that in order to assign my matrix I have to let the class know before initialization what type it's going to be. Anyway, it ended up working.

Okay so if I want this to be truly nonlinear, like in the example, I'm gonna have to make sure that I'm not generating the matrices themselves inside of the ode system class and rather I'm passing them in premade. Gemini thinks that this is because JIT doesn't let you do loops and dictionary lookups. This kind of tracks because in the example he makes the matrix out of zeros and does a very specific assignment for the mass transfer terms.  

I have created a system that should theoretically let you CRAM solve the system by precalculating the interfacial area concentration which I'm calling the "nonlinear" version of CRAM (ofc, it is linear). With help from Gemini, I have figured out how to show the nonlinear failures of the CRAM solver. If you decrease the void fraction, then the driving factor changing interfacial area is migration of xenon into the bubbles. So by changing the value of alpha_g (or gas fraction) down to 1e-8 and choosing a large time step, we see a big discrepancy in the bubble concentration after a one hour time step. This comes from the frozen matrix used in CRAM. You can really see this by running the "nonlinear" cram solve with the linear ormatex solve -> the two then agree. This is great.

I have implemented the epsilon removal constant as its own matrix, it was not hard

##

### ORMATEX

Working on making my own script with ORMATEX to practice time integration. I wanted to originally try and integrate it with OpenMC pretty much just to get access to the constants and such that OpenMC can provide. However, it turns out that JAX and OpenMC do not play nice on a Mac with an M1 chip (ARM) unless you do some fancy stuff to the architecture of the conda environment. I do not want to do this. 

I'm just going to make a script that creates .xml files with the data to read into the ORMATEX sim which is maybe the best way to do it to begin with because it will reduce the time that Python takes reading through .h5 files if you call the data in OpenMC. 
Alternatively, I could try to make it so that MSGATR can use ORMATEX's integrators but I would need to remove the OpenMC dependency to do so. Actually wait MSGATR doesn't have an OpenMC dependency. Am I the GOAT?

There were some issues with the Krylov subspace. You may need to specify a maximum Krylov subspace dimension of the same size as your matrix. Unsure. It works now. I have generated comparison plots that show that CRAM and epi3 are giving the same result for whatever it is that I'm running (I forgor)




##

### Working


Another thing is somehow it seems that in the nonlinear ormatex solve we are having an issue where the state vector getting passed into the nonlinear ode system is modifying the state before the solve even happens? Like what I am printing inside of the solver is different than the previous result even though that's what should be getting passed in. This maybe makes sense because u_dot is getting returned and that has stuff added to it but like yeah I think maybe the problem has to do with u_dot being what's returned after its modified and so we need to not have that override the actual state??

I am also having negative values for concentrations iterating on themselves and causing infinite surface area and thus infinite rate transfer which is bad

##

### TODO

* Implement a list of options to use as the integrator and check is ORMATEX has its own CRAM Solver first, if not just use mine
* Purposefully generate a system that CRAM should fail on so that I can check the behavior of the two (and thus understand what it is I want to make)
* Investigate the solvers that ORMATEX comes with so that I can know if the one I want is in there
* Currently the way the ORMATEX implementation works is that I'm solving a single time step at a time so that I can update the flux. This is not how it is done in the ORMATEX examples so it may be the case that this is wrong. We'll need to evaluate this. Potential fix is to have the flux get generated inside the Nonlinear class but that may not be possible

##

### Help/Questions 
* 

## Meeting Minutes

* 



## New Action Items 
* 

