## Alex Weekly Update

### PhD

Met with Dr. Gurecky, Dr. Clarno, and Dr. Chvala. The minutes are [here](https://github.com/ondrejch/Molten_salt_chemistry/wiki/Meeting-with-Dr.-Gurecky-ORNL-12-15)

##

### Review Paper

Began rereading and editing grammar and such. It's more miserable than writing by about 50x, so I'm not enjoying it. Allegedly Andres will be fulfilling his part on 12/16, so then it will be "done"

##

### PHYSOR

The only way to make sure that I'm pulling the flux correctly is to make a new sim where I deplete a single region of Xe135 and plot it. So I'm going to do that.

This is just miserable. I cannot get Docker to cooperate no matter what. It absolutely refuses to build the C API when i compile it from source and I cannot figure out why. I also have to make sure I install the right version bc newer openmc versions have changes to some of the functions used in my code. To do this I ran

git checkout e23760b0264c66fb7bb373aa0596801e5209d920 (final commit unit 0.15.2)

also after cmake .. make -j make install
then you need to go 

cd ..
python -m pip install .

then you should be good

**EDIT**

SO IT TURNS OUT that if you want to use the command "docker rm" because docker refuses to let you remove unused images, you better make sure that your target has a tag. If you try to, say, "docker rm openmc/openmc" to remove a giant unused image called "openmc/openmc" with no tag on it, you may be pleasantly surprised to find out that DOCKER DEFAULTS TO GIVING EVERY IMAGE THE "LATEST" TAG OR OTHERWISE JUST TARGETS THE ONE WITH A TAG. 
This means that I was able to seamlessly delete the image I spent a week trying to get working and have to redo the whole process. 
And, of course, the process is not being repeated as easily as planned. What a wonderful Friday

After doing that, I somehow got it to work on Docker. It shows this error every time I run a python file

assertion failed [rem_idx != -1]: Unable to find existing allocation for shared memory segment to unmap
(VMAllocationTracker.cpp:745 remove_shared_mem)
 Trace/breakpoint trap

But I've decided that I don't care because it doesn't prevent me from using it.

WHAT I FOUND:

* If you're gonna use atom density, you need to multiply your entire bateman equation by V_out/V_in. This ends up giving you a system where only the external feed has the V_out/V_in correction factor. So if you're going from A -> B then in volume B you'd have that rate multiplied by V_B/V_A. This is because the equation only really works in units of atoms so you need a workaround. 
* If you're gonna hand solve, you need to just get rid of all fissile material other than ones you know about. This is crucial because Shahbazi was reading an input that had a billion other isotopes (Pu239, U233, U238, etc) and that was messing things up real bad
* Xe135m HAS A FISSION YIELD and it DOES MATTER

**OPENMC FLUX**

I typed up something to cover [getting flux from openmc](https://github.com/ondrejch/Molten_salt_chemistry/wiki/OpenMC-Flux-%28IndependentOperator%29). I will link it.

Anyway, it works. The loop works now (except for some minor Xe-135m disagreement) and it's a miracle. I saved my checkpoints as well to show how I made sure it works. Journal progress will now begin

##

### Help/Questions 
* 

## Mina Weekly Update


**To-Do for Next Week**

### Help/Questions
*

## Meeting Minutes

* 



## New Action Items 
* 

