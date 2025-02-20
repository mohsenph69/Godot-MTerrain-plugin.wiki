# Blender Integration
Our [MTerrain_Tools](https://github.com/rossunger/mterrain_blender_addon) addon for Blender (in development) adds some advanced functionality

### Asset Tools
1. LODs: store multiple meshes under a single object and quickly swap between them
2. Material Sets: store multiple groups of materials under each mesh and quickly swap between them (see concepts for more details)
3. Variation Groups: Quickly swap between objects that are functionaly interchangeable e.g. different trees, or different wall pieces that have the same size but different geometry
4. Export assets with extra data needed for import into godot to use with mterrain

### Scene Tools
1. Open Baker Scene .tscn files in blender, and export changes directly to tscn
2. Edit Joined Mesh in Blender and reimport back with the click of a button. 
3. Autotile: draw a floor plan and automatically convert it to 3d models using the asset system. 
4. Asset Shelf: drag and drop assets from other blend files and automatically create the correct overrides for use with the mterrain system
