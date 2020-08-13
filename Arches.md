# Arches
Arches is a low-Mach code with Large-Eddy closure. It has been primarily used to investigate combustion related problems including gas and particle combustion (coal and biomass). 

There are several input options for Arches. Many of these options are documented in the UPS spec, which can be found here: 
<pre>Uintah/src/StandAlone/inputs/UPS_SPEC/arches_spec.xml</pre> 
For non-Arches spec, please see the uintah spec file in the same location. 

Some Arches features are expounded in the Documentation section.  

# Functioning on the Ash Cluster
VisIt [the main Uintah github page](https://github.com/Uintah/Uintah) to get the latest version of the source. 

Uintah+Arches can be configured on ash with the following configure line:
 
    ../src/configure \
    --enable-optimize='-O3 -g' \
    --enable-64bit \
    --enable-arches \
    --enable-pidx \
    --with-mpi=built-in \
    --with-mkl=/uufs/ash.peaks/sys/pkg/uintah/thirdparty-links/mkl-11.1.0 \
    --with-hypre=/uufs/ash.peaks/sys/pkg/uintah/thirdparty-install/HYPRE/hypre-2.11.1/icc18.0.1-mvapich2_2.2.i \
    CC=mpiicc CXX=mpiicpc F77=mpiifort \
    --no-create --no-recursion

VisIt installation is located here: 

    /uufs/ash.peaks/sys/pkg/uintah/thirdparty-install/visit/install/

# Feature Documentation
* Using a [[handoff file|Handoff Files for Boundary Conditions]] for boundary conditions 