## Alex Weekly Update
**PhD**

Working on mass flow loop, seems to work fine but it takes a truly incomprehensible amount of time so I'm not sure what's going on there to be honest but the 0.1 second "manual" CRAM solve gives an identical answer to like 8 decimal places so ?

Also have to do this in a notebook/use __main__() because of the tactical nuke that gets dropped every time I try to use IndependentOperator even though it is still taking like half an hour to run

There's been some deliberation over how to model the flow of xenon generated in the core as a transient. It seems that most codes that deal with this stuff create their system in terms of concentration or density. This would make sense. It seems like maybe what you'd want to do is just have the flow rate of the species be (concentration) * (mass flow rate) which makes sense intuitively but my colleagues are not completely sure how to do it

##

**Review Paper**

Draft is finally complete***

##

**OpenMC Integrator**

Insanely frustrating bug that's not allowing me to use IndependentOperator because it somehow starts a bunch of new processes seemingly from the beginning of the file every time I try to integrate. 
Doesn't happen if I call integrate inside of a function, which makes no sense so I've just created a __main__() that allows it to work

<img width="650" height="400" alt="Screenshot 2025-09-19 at 11 24 46" src="https://github.com/user-attachments/assets/42f8d64a-d564-4bf9-b4d1-503f53ab025c" />

ANYWAY it turns out that it is indeed only the transfer rates that mess it up. My prediction is that the predictor corrector from the 4th order lie group methods is creating a matrix where your terms are not all diagonal as they are supposed to be which means that when you add in the transfer rates the matrix becomes wrong. This would make sense from a coding perspective as the transfer rates are only added to the burnup matrix AFTER the matrix function is applied

##

**VR1**

Seem to have fixed the bugs and also I added in some functions to better parse the inputs of variable control rod heights and vertical channel diameters.

For example, the lattice string "\[\['v56','6_15','6','v12_6'\]\]" will generate the configuration shown below

<img width="575" height="529" alt="Screenshot 2025-09-24 at 10 04 53" src="https://github.com/user-attachments/assets/82ffcd41-069d-4263-abf3-cbb3399bc373" />


##

## Help/Questions
* 

## Meeting Minutes
try dumping the matrix out for cf4 and predictor to make sure they are identical (they should be)

giant miscommunication: we are not modeling the flow whatsoever. that means no pipes, just salt. at first i thought this was not going to work but if you think about it for more than 30 seconds you realize that the parameters that change throughout the loop matter for only specific processes. in those cases, you can just use the parameters anyway without including any sort of dimensionality

the PHYSOR paper isnt such a bad idea, though. can still make a loop and use it to test if flow speed effects isotopics and/or compare to the 0-d version

## New Action Items 
* fix review paper to make sure there are no accidental mentions of dimensionality
* also need to create a diagram of the proposed system instead of reusing e and s
* review paper include more comprehensive equation for the actual mass transfer process (aka including henry's) and also include some of andres stuff such as diffusion equations
* guess we are doing just salt to graphite solve and try to make that a matrix solve
* look at vr1 gui and see what it's doing
* try to openmc.run the vr1

