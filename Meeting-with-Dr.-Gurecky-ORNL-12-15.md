Gurecky

It is NOT a linear + nonlinear term apparently because you can’t do a matrix exponential like that?

Problem with using previous concentrations to get interfacial area? 
If you’re bubbling manually then your diameter is primarily defined by what you’re using to bubble it which means you can assume that it’s constant. In which case it would be linear. 
You can probably just calculate it at each step ONLY IF it doesn’t change too much over the time step

It also seems like the mass transfer is pretty fast which helps it stay “stiff”
Some radio isotopes, namely Krypton which winds up with strontium (kr90), you have to be careful bc some of them have super low half-lives. This means your detection location matters A LOT 

The novelty for my dissertation is supposed to be figuring out what is happening in system based on what we see in the gas. 

Mole never ended up getting to use thermochimica stuff? Which means they never figured out how to deal with stuff like F2 and I2. 
To get equilibrium stuff: run thermochimcia for temp and iso comp (sum isotopes into elements) and it spits out partial pressures basically and it also gives the vapor pressures in the vapor phase. But after you get that you have to get the Henry’s stuff and spilt it into each isotope. wait but why do you split it into isotopes if you want it per element? I think he means to split the mass transfer term into isotopes but you give them all the same henry’s? No apparently he doesn’t mean that I have no idea what he means I think I’m just dumb

Factsage vs thermochimica: factsage is a “professional library” that is hard to couple but it comes with data. We bought factsage primarily for the data bc it has a lot of stuff that MSTDB has. Factsage has SOME data for oxygen, for example, although it’s unsure of how accurate it is

If you do 0D lumped what does that do to th problem? Well, you have a large coupled ODE system just straight up, and if you can manage it on your own it’s probably not that hard you can just do it in python.
What you need to worry about is: 
1. how many species do I want? If I track a lot some will have fast and slow -> care about how “stiff” system is for the solving strategy. A small number is like 40-50 apparently. * YOU NEED TO TRACK LIQUID AND VAPOR PHASES * 
2. What mass transfer and chemical processes do I need to bring in? Do I need to bring in factsage/thermochimica (probably yes)

He said he would just use some time integration scheme someone else already wrote (you could try ormatex), or you could just find some random one that you find online. Like download scipy or something like crank Nicholson (what is that)
The only worry is performance like how fast you can actually run it

Last note tho is technically you could also use SAM
SAM is basically the new Mole bc it can species track and it uses FEM. This guy keeps saying continuous galurckin I need to look that up I guess and also crank Nicholson 
The good thing about SAM is it can handle the split transfer
If you had time or went to ORNL you could probably work on setting up the problem in SAM and see what happens (thermochimica coupling would not work tho). If you had a small problem (5 regions 5 isotopes) SAM can actually run that