# Planning phase

- collect all formulas, constants
- outline how to organize memory in distributed way

# Planned simulation types
- Full simulation. Calculate CL Nodes ~ 1-2*10^-20 m
 - Scalable Clusters of CL Nodes to one Vector node

- Atom "movie" mode. Precalculate the SG Fields of each used Isotope for one Proton particle round.
  Use the resulting 3d vector movie in the simulation as stencils.
- Static Atom approximation mode: Calculate the SG Fields as a Torus.
  - Static type of electrons ? even interesting ?
    Center electrons could be put into movie mode, as long as they will never have active binding properties.

TODO: Investigate opensource simulation projects as a possible basis.

# Toolkits
- scripts to convert CAD to simulation definitions
- nice description language for defining simple simulation spaces.

# GUIs

## Molecule builder
Gui Application to design molecules, based on a selectable table of all possible isotops (filters for stability and natural existence). Each isotop should have gone through the Static Atom Approximation mode to have a good perspective on the exact form. 
  
## Atom Viewer
Web based 3D atom viewer, optimal with some selected isotops at least.


# Simulation optimization
Once the simulation is fully running, we can recalculate some of the initial constants like the Avogadro constant and iterate until all values start to stabilize or break. If the Theory is correct, all values should stabilize else wise the existence of this universe would be more unlikely. The basic behaviour of nature is to find some sort of stability. 
