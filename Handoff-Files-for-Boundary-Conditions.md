# Description

Handoff files can be used to specify specific boundary conditions that might not be otherwise specified with constant values. We use the work "handoff" because sometimes this information might be coming from another simulation. For example, a very fine simulation of an inlet can be coarsened and then mapped to a less expensive, coarse simulation that simulates a larger domain. 

# InteriorFace Handoff 

A Uintah InteriorFace is specified in the <Grid><BoundaryCondition> section of the input file. It specifies a two-dimensional plane with a specified Uintah shape (e.g., side, rectangle, circle,...). This plane is oriented within the computational volume. The two-dimensional plane serves to introduce mass, momentum and energy sources to the transported variables as the user specifies with the mapping defined in the handoff file. Additionally, one may choose not to use a handoff file for some or all quantities and simply specify Dirichlet fluxes (constant values across the entire Interior Face).

## Units

Discrete fluxes, F(i,j), are specified in the handoff file where F(i,j) = \rho(i,j) u(i,j) \phi(i,j) and (i,j) specifies the discrete location. These fluxes have SI units where mass = kg, length = meters, time = seconds, energy = kJ. 

## UPS Specification

An example specification for an InteriorFace using handoff information looks like this: 
```      
<Grid><BoundaryConditions>
  <InteriorFace rectangle="x-" lower="0.1 .75 .75" upper="0.1 2.25 2.25">
    <BCType var="Custom" label="fx_injector">
      <value>0.</value> <!-- required by Uintah but ignored -->
     </BCType>
     <BCType var="Dirichlet" label="cc_injector">
       <value>0.123</value> <!-- a constant value across inlet -->
     </BCType>
  </InteriorFace>
  ...
</BoundaryConditions></Grid> 
```
with a corresponding ```<Source>``` definition: 
```
<Sources>
  <src label="fx_injector" type="fx_inject_src">
    <inputfile>u.handoff</inputfile>
    <relative_xyz>[0,.75,.75]</relative_xyz>
  </src> 
  <src label="cc_injector" type="cc_inject_src">
    <!-- no handoff file spec needed because it is a constant --> 
    <relative_xyz>[0,.75,.75]</relative_xyz>
  </src> 
</Sources> 
```
The sources (fx_injector and cc_injector) are then attached to the appropriate transport equation: 

(for scalars)
```
<Eqn label="mixture_fraction_2" type="CCscalar">
  ...
  <src label="cc_injector"/>
</Eqn>
```
(for momentum) 
```
<MomentumSolver>
  ...
  <src label="fx_injector"/>
</MomentumSolver>
```
Notes: 
* The labels should match exactly when pairing sources with the boundary condition and transported variable
* The Custom boundary spec should specify the location of the handoff file relative to the location from where sus is executed
* For momentum sources, make sure you use fx_inject_src for u-mom, fy_inject_src for v-mom, and fz_inject_src for w-mom when specifying "type" to accommodate the staggered momentum quantities.  

## Handoff file format

The format of a handoff file is: 
<pre>
Variable Name (for user reference)
Intended grid spacing (also for reference)
Number of handoff points
i j k value
. . . …
. . . …
</pre>
The handoff file specifies a two-dimension plane, so only two of the three (i,j,k) indices are registered. The third index must be held constant. Note that the code isn't sensitive to the name or extension on the file. 

## Relative XYZ

The handoff file contains the index information indexed from 0 onward. The (x,y) position of the (0,0) index is specified using the relative_xyz specifier in the UPS file. Thus, the same handoff file can be used multiple times but translated with this specification.   

## Helpers
### Scripts
Helper python scripts are located in inputs/ARCHES/handoff/scripts. The ArchesHandoffGenerator.py script provides a set of tools for coarsening data from finer simulations. The okcProc.py combines patch data extracted from VisIt (with Xmdv format). 

### Example Handoff Case
Run an example case (8-cores), extract the data with VisIt, coarsen the data to make handoff files, and finally run the coarse simulation with the handoff information. This problem simulates a methane fire using the RCCE model. The physics and the quality of the simulation itself is ignored. This example just demonstrates the procedure for creating and using a handoff file. 

From the Uintah/src/StandAlone directory: 

1. Execute sus using inputs/ARCHES/handoff/genHandoffExample/methaneFire_fine.ups
2. Visualize with VisIt and select an x-cutting plane at coord (0.15,0,0) at the last output timestep and add a threshold to narrow in on the input with y =[.75, 2.25] and z=[.75, 2.25] 
3. Using the filename “fine”, export [u,v,w]VelocitySPBC, mixture_fraction, mixture_fraction_2, enthalpy and heat_loss in Xmdv format, which should produce three files ( 4 x fine.00*.okc and 1 x fine.visit files). Make sure to export the coordinates with the data when prompted. 
4. Run the inputs/ARCHES/handoff/scripts/okcProc.py python script, passing the fine.visit file as the argument. This produces seven *.dat files corresponding to the five variables of interest. These files are the combined information across all patches. 
5. Note that PDF files are created to aid in seeing the extracted variables are the extracted surface with all the combined information 
6. Now run python inputs/ARCHES/handoff/genHandoffExample/make_handoff.py which will read in the combined fine grid simulation information and make coarse_grid handoff files (refinement ration = 2). The make_handoff.py script is specific to this example. Currently, one would need to make her/his own script and deploy her/his desired strategy for conservation at the fine/coarse interface. 
7. When running the make_handoff.py script, contour plots are shown for each variable with the coarse data plotted as a contour and the fine data as a filled contour. This provides a sense of the how the interpolator is working.
8. Finally, run sus on inputs/ARCHES/handoff/genHandoffExample/methaneFire_coarse.ups and visualize the output
9. The two cases are time stepping and producing output at the same frequency. Compare the two and see how the coarsening operation changes the results. 


