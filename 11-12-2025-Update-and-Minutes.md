## Alex Weekly Update
**PhD**

Wasted some time working on trying to get an analytic form of the loop matrix exponential, no luck

Weird numerical instability from the mass flux equation from ORNL-4069 as mentioned last week comes from the ratio of bessel functions that come from the first derivative of the result for the cylindrical coordinate differential equation. Not really any way to fix that so I tried just using J = K(C-C) (aka basically fick's law) as the mass flux relation and found that it actually looks pretty good and is roughly the same value as using ORNL-4069.
<img width="567" height="480" alt="image" src="https://github.com/user-attachments/assets/04e27726-f0b2-4b34-8ad4-70f761fa54f5" />
<img width="567" height="480" alt="image" src="https://github.com/user-attachments/assets/af2ed8c0-9046-44df-9391-d98fe104b57a" />

Also found from the second graph that the explosion of the bessel function leads to a case where km=0 and thus it matches the data seen in "ctrl." Pretty interesting.

Now, it's definitely possible that there is some sort of manipulation I can do to the Bessel arguments, but I don't really feel like it. Especially when it seems that the Fick's law relation gives more or less the expected outcome from the mass transfer anyway

##

**Review Paper**

Read some new literature that may be worth citing from this year, helped me with some concepts but not too much with relations. Still no word from Andres

##

**PHYSOR**

Paper *done* done, still waiting on Clarno to approve and Shahbazi to fix like two things

**VR1**

Worked on this a bit for Soha for the first time in 5 weeks. It wasn't working previously because I messed it up but now the control rod varying heights works and the GUI also has a color code on it. There's also a function in there to SCRAM the reactor and to take all the rods out so that's fun

##

### Help/Questions 
* 

## Mina Weekly Update

### Help/Questions
*

## Meeting Minutes

* No meeting



## New Action Items 
* 

