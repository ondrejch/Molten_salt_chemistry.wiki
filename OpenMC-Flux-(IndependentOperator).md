OpenMC has two different ways of running depletion: transport-dependent and transport-independent. 
If you use the latter, it allows you to bypass the portion of the algorithm with the longest runtime. 
You will, however, need to provide cross-sections and fluxes manually. 
Flux in OpenMC is almost always a headache because the units it takes are n-src/cm. 
If you run a flux tally, that is the units it will give you. 
However, you can't run a tally on a transport-independent solve. 
This means that if you FOR SOME REASON want to find your flux in units of n/cm2/s, you need to work for it. 
OpenMC doesn't just hand out that sort of useless information.

There are two ways to deal with it. 
If you want to run the simulation in "source-rate" normalization mode, that's by far the easiest way. 
You just need to pass "normalization_mode='source-rate'" to your IndependentOperator and then pass a list of source rates to your integrator class in the form of "source_rates=sr_list". 
This is a list of sources rates for every time step.
Once you've done this, you just need to multiply whatever source rate you've chosen for the source_rates list by the flux you provided from microXS. 
Lastly, you have to divide it by the volume of the cell of interest to get it in the right units. 
So it'd look something like flux (n/cm2/s) = source_rate * microXS_flux / volume 

If you instead want to provide a power, it becomes pretty miserable pretty fast. 
The best way that I found to deal with it is to compile OpenMC from source and edit the source code. 
Then, go to the python source code and find the file openmc/deplete/openmc_operator.py. 
CTRL+F "*=" to find where the code multiplies by the source rate normalization factor to get the source in units that aren't insane. 
Then just have the code print out "self._normalization_helper.factor(source_rate)". 
Don't forget to also cd to the build directory and type "make -j" followed by "make install" for your changes to go into effect. 
The float it prints out also needs to be multiplied by your microXS flux and divided by the cell volume. 

If you want, after you do this second method, you can just restructure the whole code to work in terms of source-rate and input whatever was printed out as the source rate so you don't forget. 
If I find a better way to do this at some point in the future, I'll come fix this document. 
However, if this sentence is still here, it means that I am still having to edit source code to get flux. 
