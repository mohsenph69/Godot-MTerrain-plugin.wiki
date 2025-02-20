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


