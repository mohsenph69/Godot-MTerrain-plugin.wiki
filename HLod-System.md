# HLod System Concepts

### Level Of Detail (LOD)
When an object is close to the camera, we want to see it's mesh rendered in high detail. When an object is far away, it's too small for us to see the detail, so we can replace it with a different, low detail mesh. 

An LOD system does this automatically. When you initialize an LOD system, you tell it at what distances the level of detail should change 

e.g. LOD distances: 20, 50, 125, 500, 1000.

This means that when an object is 0-20 meters away from the camera, we will see it's LOD0 mesh, the highest level of detail. At a distance of 20-50 meters, we will see it's LOD1 mesh, a slightly less detailed version. At 50-125 we will see LOD2 etc.

You can currently have up to 10 levels of detail in our system. 

### Hierarchical LOD (HLOD) and Joined Mesh
A hierarchical LOD system allows you to replaced groups of objects with a single, simplified object that represents the whole group. 

E.g. if you have a house scene made of many objects such as walls and roof and furniture, when you are far away, you can replace all those objects with a single, low poly mesh of a house.

We call this single object a Joined Mesh: A single mesh that replaces many objects at higher LODs

### Scenes and Assets
In our system, first you make "assets", and then you use those assets to build "scenes" (aka HLODs). 

**Mesh Assets** can consist of meshes, simple collision shapes (cubes, spheres, cylinders, capsules), and 1 complex collision shape (convex or concave). In the scene tree they are represented by an `MAssetMesh` node.

**HLOD Assets** are baked "scenes" that you can reuse. These are created with HLOD Bakers. They store all the information needed to reproduce your scene at runtime. They also contain "variation layers", which allows you to enable/disable parts of the hlod at runtime. This is useful when you want to reuse a HLOD many times with slight variation e.g. a house where the building is the same, but the furniture is different. In the scene tree they are represented by a `MHlodScene` node

**PackedScene Assets** add packed scenes with scripts into your HLODs. These can be used to execute game logic. They can receive 3 `int` parameters and 2 object references, but cannot have any `@export` variables, as these will not be saved inside the HLOD. In the scene tree they are represented by a `MHlodNode3D` node

**Decal Assets** allows you to add decals to your HLOD. Decals are saved as an `MDecal` resource for reuse. In the scene tree they are represented by a `MDecalNode`

Scenes are assembled inside "Bakers", which are then "baked" into HLOD resources. A baker is a packed scene with a HLod_Baker node as the root. These are saved in a specific folder and must have unique names. 