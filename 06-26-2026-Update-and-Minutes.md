## Alex Weekly Update

### PhD

##

### MSGATR

My own solver code that I've developed off-and-on for a while now has the working name "MSGATR" (Molten Salt GAs TRansport). I have worked a bit with Gemini to clean it up. (Yes, I have finally caved and began using AI for the first time. Betrayal of one's self is a wound that cannot heal.) It does the same thing but now it's actually somewhat readable. Now that I can understand better what I actually made, I'll try to integrate it with ORMATEX rather than my manual CRAM solver. Maybe I'll make it an option. 

##

### ORMATEX

Working on making my own script with ORMATEX to practice time integration. I wanted to originally try and integrate it with OpenMC pretty much just to get access to the constants and such that OpenMC can provide. However, it turns out that JAX and OpenMC do not play nice on a Mac with an M1 chip (ARM) unless you do some fancy stuff to the architecture of the conda environment. I do not want to do this. 

I'm just going to make a script that creates .xml files with the data to read into the ORMATEX sim which is maybe the best way to do it to begin with because it will reduce the time that Python takes reading through .h5 files if you call the data in OpenMC. 
Alternatively, I could try to make it so that MSGATR can use ORMATEX's integrators but I would need to remove the OpenMC dependency to do so. Actually wait MSGATR doesn't have an OpenMC dependency. Am I the GOAT?

##



### Help/Questions 
* 

### Help/Questions
*

## Meeting Minutes

* 



## New Action Items 
* 

