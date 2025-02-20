# Creating Scenes #
A scene is assembled inside of a HLOD Baker packed scene (aka baker node). To create a baker node, click the + button in the asset browser, and select "Baker".

**Step 1 : Assembly**:

You can add Assets from the asset browser, as well as lights and extra collision shapes. 

In the inspector for the baker node you can create and edit the "joined mesh" associated with this scene. 

In the inspector For each object you can set the "Cutoff LOD" which controls the LOD at which an object should stop existing. 

You can assign assets to "Variation Layers". 

**Step 2: Bake to HLOD**:

"Baking" the scene will pack it into a single light-weight HLOD asset. At runtime, instead of loading the baker scene with many nodes, you will now use a single MHlodScene node which handles all loading/unloading of assets

