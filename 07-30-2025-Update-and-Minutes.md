## Weekly Update
### Alex
* ML class was... I went to it
* Last day actually kind of relevant: neural ODEs are potentially something I may look into
  * Apparently they have stability issues but there are some ways being researched around this (Linot 2024)
* Weird bug where if you put a fuel assembly with an abs rod in the lattice structure, all subsequent cells are missing water, however it does not persist across rows
  * I have fixed it to where the absorption rod itself looks right but the subsequent ones still do not
* Lots to discuss from my meeting with Shahbazi
  * Kept saying that you cannot "close the loop" in a CRAM solver
### Jorge
* N/A

## Help/Questions
### Alex
* How thick to make abs rod head? Maybe we already covered this

### Jorge
* N/A

## Meeting Minutes

* Take burned salt from SCALE, use OpenMC to populate the transition matrix yourself, then solve it manually
  * Starting with burned salt is significant limitation
* Reason to use all 2k nuclides is bc they do decay into gases and stuff. Don't worry about the chemical transfer for them because you can just make that term zero
  * Probably rip the OpenMC library lookup stuff
* The reason that you can't just manually burn a salt with another transition matrix is because of flux spectrum and distribution (somehow I did not realize this so I'm writing it)
* VR1 control rod bug is FAKE and only exists in OpenMC-Plotter! BOOOO!!!

## New Action Items 
### Alex
* Make the VR1 code run
* Find in OpenMC source code where they make the transition matrix and copy that
  * Maybe run it in debug mode cause that may find it for you
* Write a section on the review paper
* Start on slides for Shahbazi

### Jorge
* where are you jorge we miss you
