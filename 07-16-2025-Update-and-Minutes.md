## Weekly Update
### Alex
* VR1 facility implemented
* VR1 fuel element updated to include correct water implementation (this was really annoying)
* Realized that there is now no gridplate in the Water and VertChannel classes, so I fixed that
* Big fan of OpenMC-Plotter
  * Added to VR1 wiki to show how to use it
* Met with Jorge to get MSTDB access and discuss next steps
* Expanded paper outline greatly and began work on the first section(s)

### Jorge
* setting up the FLiBe-TC area of Braden's code to be able to run a simulation and find a graph
* unsure if i should continue with this specific project since I plan on talking to Dr. Clarno about starting a different project

## Help/Questions
### Alex
* Should the vertical thickness of the vertical channel be the same as the radial one (0.1)?
* Unsure of if second red bar should be present for water channel
<img width="1314" height="850" alt="redbar" src="https://github.com/user-attachments/assets/d353716f-61ea-433c-ba07-37eb8679a097" />



### Jorge
* 

## Meeting Minutes
Just implement grid under all lattice units to make sure it's always in the simulation

Jorge is more than welcome to switch projects, Chvala emailed Clarno himself (thank you! -Jorge)

OpenMC-Plotter is nice but the wiki instructions should link to the GitHub so that non-Mac users can get it as well (maybe update instructions on VR1 as well)

Bottom thickness of radial channel should be 0.1

Radial channel should not be eating into fuel elements (obviously)

Second "red line" in the picture above is fine, it's part of the grid and it should be in every element

In the paper, you don't need to go report by report and elaborate on all of that. If there's super important ones, you can, but in general just talk about what is relevant and bring up citations and comments as you go. You can also cite and mention extensive reviews on the subject at the beginning as a disclaimer for people who want one of those

## New Action Items 
### Alex
* Fix wiki description for openmc-plotter
* Make it so middle 4 grid spots near radial channel must be water
  * Make new water unit that has no grid plate to do this
* Keep working on paper 

### Jorge
* 
