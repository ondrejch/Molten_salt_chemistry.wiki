## Alex Weekly Update

It has been a while. I will try to make sure I write down all of the things that I have done since the last weekly update (somewhere around mid-april).

### PhD

* Lots to say here
* I want to do my proposal before I go to ORNL. I have been working hard on it since I returned from Czech and it is coming along well. I am learning a lot while I do so and there are definitely things I had in my mind that were incorrect or that won't work
*I have learned a lot particularly about time integration and forward problems. I can talk about that here
  * If you want to use CRAM you need a system that has no non-linearity. It kind of seems like you may also just not want to use CRAM even if you're fully linear, but that much isn't clear to me yet
  * Our system, in theory, is non-linear. This comes from the mass transfer (ofc) in which you have an interfacial area that depends on concentration (bubble phase) that is multiplied by your concentration in the (C-C) term in mass transfer. However, I'm feeling like you can probably just precalculate interfacial area at the beginning of every time step (especially if it's 0d) and thi maybe won't be an issue. I haven't done any tests of this at all but I mean why wouldn't you be able to do this?
* In investigating the inverse problem, I've also finally had to think a lot more about what I'm actually doing and realized that I maybe had the wrong idea
  * Particularly we are not doing a classical inverse problem in which you solve for the state "u". We do not care about the state vector for this work. We want to reconstruct a parameter which makes this a parameter estimation problem
  * You can use the same methods for this as you would to reconstruct u but you need to employ them differently and I think it's more complicated
  * The other option is to go Bayesian (this is what Harrison is doing) but I don't love that. I'll definitely do it if I have to, though. 
  * But for now I feel it's fine to not know. The inverse problem is the crux of the dissertation and that doesn't need to be worked out perfectly before my proposal
* The proposal itself I'm kind of blind on. I have a general idea of what it is supposed to be but as far as specifics of what I should include and what I should omit I don't really know. Dr. Clarno knows. You can probably guess why I dont' know. Hopefully this will be rectified sometime soon

##

### Review Paper

* This has been accepted and published. We are waiting on reviewers but it is currently accessible from NSTOR's website. Very cool. I had to edit it a lot to add things they wanted. This place also doesn't accept LaTeX which is completely insanity. I had to edit so much formatting and rewrite every equation. Whatever, it's done

##

### PHYSOR

* This has come and gone. It was a good experience although I didn't network as much as I had hoped. Seems the MSR community is still not super large. I saw a few interesting presentations and reached out to one guy who never got back to me
* I'm happy with the work that was done for the conference paper. Unfortunately, I don't have the bandwidth to turn it into a journal as we had hoped to do. Apparently there's a "special issue" of NSTOR coming out that would've been easy to turn this conference paper into a journal for that. I don't have time and I never knew about it (my own fault) so that's not happening
* I did meet w Shahbazi and Mascolino to talk about this possibility and they both think it's work worth extending and putting into a journal eventually, but not until I'm back from ORNL at the very least

##

### VR1

* This has also come and gone. The study abroad was a good experience. It is not clear to me if the people that work at the VR1 were impressed with the DT example that me and Sree gave. They DEFINITELY didn't seem interested in what I did specifically. Not clear what will come of this but it is done

## ORNL

* I have been preparing a lot for this. Trying to work out the forward problem before I go. The plan is I will be there 07/28-10/02 and I will be working under Dr. Gurecky to develop a code that can produce OIVs for me. 
* I am also hoping to speak with and build a relationship with some other people at ORNL including Dr. Andrews and Dr. Lee

##

### Plans for Next Week
* I'm in a pretty good spot on the proposal in that I've mostly written what I can. I'll continue to add stuff a little 
* I am going to try to use ORMATEX to do a forward solve of my system. This will likely consist of mostly reading through the source code and understanding what is actually happening
  * I may need to start very small with a system I know the solution to so that I can ensure that I'm utilizing the code correctly
* I will also continue to read up on textbooks involving the forward and inverse solutions of these problems


