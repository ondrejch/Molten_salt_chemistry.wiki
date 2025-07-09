## Weekly Update
### Alex
* Reformatted GitLab wiki for meetings
  * If you hate it let me know
* Continued work on VR1 model
* Implementing facility caused some issues with the area above and below the core so I fixed some of the geometry
* Began work on putting together the review paper, [link here](https://www.overleaf.com/read/qcbkdrgthcmm#0e97c1)
### Jorge
* still working on MSTDB access, it is proving to be a bit more complicated than expected
* wondering if Alex and I should still try to set up a meeting with Dr. Clarno 




## Help/Questions
### Alex
* Changed the "water" lattice object to just be the interior of the outermost SQC of the lattice fuel elements because when it gets inserted into the lattice it will be cut off in the z-axis accordingly. Is this okay?
* This looks wrong but I can't figure out how to fill in the grey area
![lattice_xy](https://github.com/user-attachments/assets/8e1f8316-acbe-4ec8-b8b6-273b00dc11ba)
![lattice_yz](https://github.com/user-attachments/assets/b51f60b8-e30a-4210-9a6e-79be3727b883)



### Jorge
* 

## Meeting Minutes

Missing material in the VR1 model is probably supposed to be water. Sent new plots to compare to, just got to fix what I broke.

Something like 2% of reactor power is being put into the off-gas with radioactive species. It's worth looking at the idea of whether or not you want a SLOW removal of gas in order to maximize power. Maybe something like a long off-gas pipe in the facility that continues to dump heat into the reactor area. Of course, you then want to condense and capture non-gaseous materials (probably mega radioactive) before getting your clean gases near the detector. Neither MSRR and MCRE have a bubbler. 

Doesn't seem like there's any need to meet with Clarno together as we agreed last meeting for Jorge to continue on what Braden was doing before he left. There are a couple of options with this and Alex can still talk to Clarno to check which one is best if Jorge doesn't have a specific idea of what he wants to work on

## New Action Items 
### Alex
* Keep working on paper
* Fix VR1 core water issue

### Jorge
* Get MSTDB access
* Begin repeating what Braden had done 
  * Figure out how to use the code in [this area of the GitHub](https://github.com/ondrejch/Molten_salt_chemistry/tree/main/FLiBe-TC/tcflibe). It should make a diagram of the phases in the salt based on fluorine potential
  * If you can make a graph that is a success
  * If you need any help ask Braden or Dr. Chvala, if this plan changes on Thursday after Alex talks to Dr. Clarno I'll edit this section
