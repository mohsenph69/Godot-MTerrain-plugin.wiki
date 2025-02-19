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

# Asset Browser
The "Assets" button in the Godot editor bottom panel opens a tool for exploring and managing your assets. Here you can import your assets, use our robust search and filter and sort tools to explore your imported assets, and place assets into your scene. 

The top left section of the asset browser is you filter, sort, and group tools.

The top middle section of the asset browser is you placement tools

The + button allows you to create new Baker, Decal, and PackedScene assets

The i button shows you debug info about the hlod system such as how many of each asset type is currently active. 

The gear button will open the settings menu. 

### Importing Assets
You can import assets by dragging a GLB file into the Assets window
Alternatively, you can open settings, selecting the Assets tab, and either drag a GLB into the list of GLBs, or double click the empty space beneath the last imported GLB. 

In the import window you can see which assets are being imported, and replace the GLB's materials with Godot materials. 

### Settings Menu
There a 5 tabs: Grouping, Tagging, Assets, Physic/Materials, and Links

The Grouping tab is where you to define your tags and groups. Tags help organize your assets. Groups allows you to visually separate assets into separate sections.

E.g. A group called "Sizes" might include tags called "Small", "Medium", and "Large". When you group by "Sizes", you will see a heading for "Small" that contains all the assets with tag "Small", a heading for "Medium" with all the assets with tag "Medium", and "Large" with all the assets with tag "Large".

The Tagging tab is where you add tags to your assets.

The Assets tab is a list of GLB files that you've imported. You can drag and drop glb files here to import new assets. You can double click a glb path to reimport that glb with new settings. You can click the remove icon to remove the glb and it's assets from the asset browser.

The Materials tab is where you define the materials and the physics settings for your game. Selecting a material of physics setting will open it in the inspector. Replacing a material will update the resource reference in every asset that uses that material.

The Links tab is where you set paths to external programs. The materials blend file is the path to blender file that contains all the materials as assets. This allows you to open your joined meshes in blender and have the correct materials automatically assigned based on material name. 

### Sort And Filter
We have a robust search and filter system for exploring and finding the assets you need. 

Assets can be filtered by asset type: Mesh, HLOD, Decal, PackedScene

Assets can be filtered by tag. The "AND" mode only includes assets that have ALL the selected tags. The "OR" mode include any asset that has ANY of the selected tags. 

Assets can be grouped by the tag groups that you create in the settings.

Asset can be sorted by name or date modified

Assets can be filtered by name

### Placing Assets
If you double click an asset in the asset browser, it will add that asset to your scene as a child of the selected node.

Alternatively, you can press the "place" button to enter asset placement mode. This will allow you to place, rotate, and scale the asset with a preview in the 3D viewport. By default only location is enabled, but you can enable snapping, rotation, and scale in the top middle menu of the asset browser.

The X, Y, Z buttons in the top middle menu of the asset browser allow you to offset the object by 1x it's bounding box, and the O button will reset this offset. These only work when in asset placement mode

The Replace Selected Asset button will swap the currently selected node from you scene tree with the currently selected asset from the asset browser, keeping it position, rotation and scale. 


# Creating Mesh Assets
A Mesh Asset contains meshes, collisions, materials, and physics settings. These should be made in a 3d modelling software such as Blender. 

When you export it to GLB, it should be structured in one of two ways:
1. **Empty-Parent**: the asset's name is taken from an empty object which has each component of the asset as it's children. Components don't need to have the asset_name in their name. e.g. an empty node called `Table` which has children `chair_lod_0`, `chair_lod_1`, `chair_lod_4` and `collision_box`
2. **No-Parent**: Each component of the asset is a sibling in the root of the scene and begins with the asset_name. e.g. `chair_lod_0`, `chair_lod_1`, `chair_lod_4` and `chair_collision_box` are sibling in the root of the scene.

For both structures, components should have the following suffixes:
- `_Lod_0`, `_Lod_1`, `_Lod_2` etc. for meshes, indicating which lod that mesh represent. Use an empty object to indicate no mesh at that Lod
- `_col_box`, `_col_sphere`, `_col_capsule`, and `_col_cylinder` for simple collision shapes. The transform of the object will be used to determine the collision shape settings. replace `_col_` with `_collision_` also works.
- `_col_convex` or `_col_concave` for convex collision shape (only one per asset!)
- `_physics_NAME` (replace NAME with physics setting name) to set the physics body for the asset
- `_meshcutoff_#` and `_colcutoff_#` (replace # with LOD number) to set which lod the mesh or collision should stop existing at

You can add an empty object named `_global_physics_NAME` (replace name with the physics setting name) to set the physics body for ALL objects in the file.

### MMesh and Material Sets
MMesh is a special mesh resource that also stores "material sets" information. A material set is just an array of materials that can be swapped as a unit.

E.g. a house object might have 3 material slots: wall, floor, and roof. This mesh can have multiple material sets, each consisting of 3 materials. When you activate a material set, each of its materials fills one of the material slots. 

E.g. material set 1: wood_material, plaster_material, plaster_material
material set 2: tiles_material, wood_material, metal_material

In this way you can make many different houses that use one mesh, but different materials. All the LOD meshes of an asset must have the same number of material sets.

When creating your assets in a 3D modelling software such as Blender, you need to add a suffix `_set_#` (replace # with the number of material sets) to the name of a material. Then when you import your asset, you will be able to assign a different material for each "set"

 
# Creating Scenes #
A scene is assembled inside of a HLOD Baker packed scene (aka baker node). To create a baker node, click the + button in the asset browser, and select "Baker".

**Step 1 : Assembly**:

You can add Assets from the asset browser, as well as lights and extra collision shapes. 

In the inspector for the baker node you can create and edit the "joined mesh" associated with this scene. 

In the inspector For each object you can set the "Cutoff LOD" which controls the LOD at which an object should stop existing. 

You can assign assets to "Variation Layers". 

**Step 2: Bake to HLOD**:

"Baking" the scene will pack it into a single light-weight HLOD asset. At runtime, instead of loading the baker scene with many nodes, you will now use a single MHlodScene node which handles all loading/unloading of assets


# Advanced Blender Integration
Our MTerrain_Tools addon for Blender (in development) allows you to edit baker scenes in Blender by using Blender's asset library feature. You can load a baker TSCN, make changes, and export those changes straight to the tscn. 

