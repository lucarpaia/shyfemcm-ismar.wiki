The Venice Lagoon is characterized by a complex system of shallow areas subjected to wet-dry processes (the average basin depth is of the order of 1 m) and deeper channels (maximum depth around 15 m). We simulate a summer period when the strong diurnal heating sums up river runoff and make the lagoon less dense than the sea-water entering from the inlets. The flow is mainly driven by the tidal currents that transport water masses with different densities along the lagoon channels. The deeper channels can experience surface stratification during summer. In this test, the lagoon is forced with analytical functions representative of a calm summer period characterized by strong solar radiation. At the inlets, the lagoon is forced with a semi-diurnal tidal signal with amplitude 0.4 m and period 12 hours, sea-water at T = 25 C and S = 35 PSU. The lagoon is initialized with constant temperature T = 25 C and salinity
S = 30 PSU. The simulation lasts ten days. A coarse horizontal grid made out of 7842 triangular elements and 4359 nodes is used. This grid however is capable of representing the main channels and islands where smaller elements are placed. We will see how to create the test case, to run it and to postprocess it.

Let's start with the mesh.

We have to prepare the ````str```` file. A minimal file will be shown here, you can try to modify it and test different physical and numerical options. The str file should always start with a long simulation name and a short one. The short one is then used to name the output files. The grid must be provided here:
````
$title
        venice_lagoon
        venlag
        GRID/venlag62
$end
````
You can finally run the code:
````
shyfem venlag.str
````
The code should take some minute. Wait for the simulation end and check if the output files have been correctly written. You should have an hydrodynamics file ````venlag.hydro.shy```` that contains water levels and currents and a thermodyanamics file with the ````venlag.ts.shy```` tracers.
 