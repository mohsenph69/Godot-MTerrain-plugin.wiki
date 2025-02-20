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
