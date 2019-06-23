`*.jig` files are used by `JIGSAW` to store user-defined configuration settings. An unstructured text-file format is used, consisting of keyword-value pairs. user-defined configurations may be passed to `JIGSAW` via the command-line: 
````
>> .\jigsaw JIG-FILE-NAME.jig
````

### `REQUIRED FIELDS`

A subset of keywords are required to be specified within each `*.jig` file:
````
---> GEOM_FILE - 'GEOMNAME.MSH', a string containing the 
     name of the geometry file (is required at input). 

GEOM_FILE = GEOM-FILE-NAME.msh
````
````
---> MESH_FILE - 'MESHNAME.MSH', a string containing the 
     name of the output file (will be created on output).`

MESH_FILE = MESH-FILE-NAME.msh
````

### `OPTIONAL fields (INIT):`

Optional settings associated with the initial conditions are available. Any settings omitted revert to their default values.
````
---> INIT_FILE - 'INITNAME.MSH', a string containing the 
     name of the initial distribution file (is required 
     at input).

INIT_FILE = INIT-FILE-NAME.msh
````
````
---> INIT_NEAR - {default = 1.E-8} relative "zip" tol.
     applied when processing initial conditions. In cases
     where "sharp-feature" detection is active, nodes in 
     the initial set are zipped to their nearest feature
     node if the separation length is less than NEAR*SCAL
     where SCAL is the max. bounding-box dimension.

INIT_NEAR = 1.E-6
````

### `OPTIONAL fields (GEOM):`

Optional settings associated with the input geometry are available. Any settings omitted revert to their default values.
````
---> GEOM_SEED - {default=8} number of "seed" vertices 
     used to initialise mesh generation.

GEOM_SEED = 16
````
````
---> GEOM_FEAT - {default=false} attempt to auto-detect 
     "sharp-features" in the input geometry. Features can 
     lie adjacent to 1-dim. entities, (i.e. geometry 
     "edges") and/or 2-dim. entities, (i.e. geometry 
     "faces") based on both geometrical and/or topologic-
     al constraints. Geometrically, features are located 
     between any neighbouring entities that subtend 
     angles less than GEOM_ETAX degrees, where "X" is the 
     (topological) dimension of the feature. Topological-
     ly, features are located at the apex of non-manifold 
     connections.

GEOM_FEAT = TRUE
````
````
---> GEOM_ETA1 - {default=45deg} 1-dim. feature-angle, 
     features are located between any neighbouring 
     edges that subtend angles less than ETA1 degrees.

GEOM_ETA1 = 60
````
````
---> GEOM_ETA2 - {default=45deg} 2-dim. feature angle, 
     features are located between any neighbouring 
     faces that subtend angles less than ETA2 degrees.

GEOM_ETA2 = 60
````

### `OPTIONAL fields (HFUN):`

Optional settings associated with mesh-spacing data are available. Any settings omitted revert to their default values.
````
---> HFUN_FILE - 'HFUNNAME.MSH', a string containing the 
     name of the mesh-size file (is required at input).
     The mesh-size function is specified as a general pi-
     ecewise linear function, defined at the vertices of
     an unstructured triangulation. See SAVEMSH for addi-
     tional details.

HFUN_FILE = HFUN-FILE-NAME.msh
````
````
---> HFUN_SCAL - {default='relative'} scaling type for 
     mesh-size function. HFUN_SCAL='relative' interprets 
     mesh-size values as percentages of the (mean) length 
     of the axis-aligned bounding-box (AABB) associated 
     with the geometry. HFUN_SCAL='absolute' interprets 
     mesh-size values as absolute measures.

HFUN_SCAL = ABSOLUTE
````
````
---> HFUN_HMAX - {default=0.02} max. mesh-size function 
     value. Interpreted based on SCAL setting.

HFUN_HMAX = 0.03
````
````
---> HFUN_HMIN - {default=0.00} min. mesh-size function 
     value. Interpreted based on SCAL setting.

HFUN_HMIN = 0.01
````

### `OPTIONAL fields (MESH):`

Optional settings associated with the refinement scheme are available. Any settings omitted revert to their default values.


