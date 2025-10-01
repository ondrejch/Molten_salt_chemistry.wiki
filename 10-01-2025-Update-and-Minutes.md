## Alex Weekly Update

**PhD**

the graphite transfer is a bit tougher than expected, getting slightly worried about the 0-d thing because according to [ornl-4069](https://moltensalt.org/references/static/downloads/pdf/ORNL-4069.pdf), aka my bible, they seem to have calculated an order of magnitude difference in mass transfer rate in centerline graphite vs bulk graphite

successfully recreated mass transfer coeff from ornl-4069 using their methodology, working on diffusion coefficient from chen 2024 but i'm running in to some severe viscosity issues. none of the relations that i have found seem to work whatsoever, and the one that does is from price and it's basically entirely a fit of the data from the msre 

##

**Review Paper**

Draft done, awaiting feedback. It's not even close to perfect or anything of the sort so I expect to make a lot of edits

##

**OpenMC Integrator**

Relegated to weekend work, will not have a section on following updates

##

**VR1**

It runs and gives reasonable k-eff, no real new updates though

##

## Help/Questions
* 

## Meeting Minutes
include the idea of segmenting core into end of the methodology and say we can check if it matters


## New Action Items 

checklist for paper

##

> While LWRs must remove their fuel rod when the pressure gets too higher,

* there is a lot of basic grammar issues, missing words, etc. please fix them. I originally thought these are just quick notes, so I was not worried about it

* Also fix unspecific informal speech:
> Due to its enormous neutron absorption cross-section
It shoudl say something like "Due to its large thermal neutron absorption cross-section (xx b) .. "

* What is "reactor efficiency"?  I guess you mean neutron economy. 
> This lowers reactor efficiency but also causes power adjustment to be more difficult as the built up xenon in the system will cause a delayed reactivity control response.

*I cannot quite parse " will cause a delayed reactivity control response"
Do you mean delayed reactivity increase?


* For section 3, maybe you should include Price's paper where he claims he solved the issue
https://doi.org/10.1016/j.anucene.2020.107535
"We believe that our model is the first model that is capable of doing fitting both startup and shutdown xenon behavior of the MSRE using a single set of parameters."

* Section 4 - state early on that each GBR is assumed as homogeneous in nuclide number density. It may be obvious but needs to be stated.

* UF4 -> UF\textsubscript{4}

* Experimental reports suggest it is almost certain that iodine volatilizes. 
PARTIALLY volatilizes. We still dont know to what extent.

* Add unbreakable spaces "~" in front of Figures, Tables, Equations, etc., e.g.:
Figure~\ref{fig:geng_flibe} [..]



