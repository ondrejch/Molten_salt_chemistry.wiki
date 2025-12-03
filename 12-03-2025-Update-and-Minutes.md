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
*For now I have the standalone local install with what seems to be limited capability.

_Summary of what I've learned so far_
[U-235 Sourdough Cycle] Process of continuously adding fresh fuel salt in a way analogous to maintaining sourdough. The in core fuel salt volume will increase until it eventually doubles, which can theoretically be used to start another core.
[In core fuel salt] Salt (chloride or fluoride salts) that have nuclear fuel dissolved in them that are actually in the part of the reactor where the fission is occurring.
[Criticality] When a nuclear chain reaction is self sustaining because the fission produces more than 1 neutron on average that goes on to strike another nucleus.
> Sub-critical: Less than 1 neutron produced
> Super-critical: More than 1 neutron produced

* U-235 produces 2-3 neutrons on average



**To-Do for Next Week**

### Help/Questions
*

## Meeting Minutes

* 



## New Action Items 
* 

