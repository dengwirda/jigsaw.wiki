`JIGSAW` is a Delaunay-based mesh generator for 2- and 3-dimensional domains; designed to construct optimised unstructured triangulations and polyhedral decompositions of planar, surface and volumetric geometries. `JIGSAW` includes refinement-based algorithms for the construction of new meshes, optimisation-driven techniques for the improvement of existing grids, as well as routines to assemble (restricted) Delaunay tessellations, Voronoi complexes and Power diagrams.

`JIGSAW` is written in `c++`; defining a basic command-line interface and a `c`-format API. `JIGSAW`'s command-line utilities rely on `ascii`-based file types: `*.jig` files, used to store user-defined configurations, and `*.msh` files, used to store various mesh and geometric data.

* <a href="https://github.com/dengwirda/jigsaw/wiki/JIG-File-Format">`.jig`</a> file format definition.
* <a href="https://github.com/dengwirda/jigsaw/wiki/MSH-File-Format">`.msh`</a> file format definition.