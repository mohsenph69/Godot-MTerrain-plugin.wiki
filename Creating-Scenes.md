# Creating Scenes #
A scene is assembled inside of a HLOD Baker packed scene (aka baker node). To create a baker node, click the + button in the asset browser, and select "Baker".

### Step 1 : Assembly:

You can add Assets from the [asset browser](https://github.com/mohsenph69/Godot-MTerrain-plugin/wiki/Asset-Browser), as well as lights (normal godot light nodes) and extra collision shapes (CollisionShape3d node with a box, sphere, capsule or cylinder shape). 

In the inspector For each object you can set the "Cutoff LOD" which controls the LOD at which an object should stop existing. 

You can assign assets to "Variation Layers". 

### Step 2: Joined Mesh:

There are multiple ways to work with joined mesh for your baker scene. Select a baker node and:

a) Click the create joined mesh button in the inspector. This will open a window where you can choose which mesh assets from the scene should be included in the joined mesh. When you click "make joined mesh", the joined mesh will be saved as an MMesh asset. 

b) Click the save button. This will export the current joined mesh for this baker to a GLB file. The glb file will be located in the same folder as the baker scene, and will have the same name as the baker scene with "_joined_mesh.glb" as a suffix. For sub-baker nodes (baker nodes that are children of other baker nodes) the path will be the root_baker_name + "__" + sub_baker_name + ".glb

c) Click the "reimport joined mesh" button to reimport the joined mesh glb after making changes in a 3d modelling software such as Blender. Joined Mesh can have multiple LODs, which should be named BAKER_NAME_Joined_Mesh_Lod_# (replace baker name with name of the baker, and # with the lod at which this mesh should activate). Imported joined meshes will be saved as MMesh internally. 

d) Click the "blender" button to open the joined mesh in Blender for editing. This will open a new instance of blender containing the joined mesh and there will be a menu item in the blender export menu that allows you to re-export the joined mesh to the correct location. For this button to work you need to have defined the blender path in Godot's editor settings.

e) Click the locate joined mesh button (search icon) to show the joined mesh glb file in the filesystem.

### Step 3: Bake to HLOD:

"Baking" the scene will pack it into a single light-weight HLOD asset. At runtime, instead of loading the baker scene with many nodes, you will now use a single MHlodScene node which handles all loading/unloading of assets

