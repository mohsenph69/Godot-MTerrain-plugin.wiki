So in this section we are going to see how we can make our first Terrain! First make sure you read the [Base Concept](https://github.com/mohsenph69/Godot-MTerrain-plugin/wiki/Base-concept)

Ok!

First download the latest **M Terrain** release from this [Link](https://github.com/mohsenph69/Godot-MTerrain-plugin/releases)!

Unpack that and put that inside your Godot project!

After that maybe for the first time you run Godot it will crash, no worry run that again and it should work.

create a 3D scene and add **MTerrain** node into your scene.

So now we go step by step trough the setting of our Terrain!

As you click on MTerrain if you click on that you will see some setting in your inspector, you will see a bunch of setting which I will explain them one by one:

![041_setting](https://github.com/mohsenph69/Godot-MTerrain-plugin/assets/52196206/52e9418e-9b18-40f8-a275-5347102088c8)

* **Data Directory**: is the place where the height-map texture normals texture and any other texture related to terrain will stored, Please create an empty folder for this, and if you create a terrain before in that folder and you want to remove that Terrain remove all file in that folder before creating new terrain
* **layersDataDir**: Height-map can have different layers, This will help a lot during develop time, when you sculpt your terrain, and this is for layer data folder, This folder also should be empty

![042_setting](https://github.com/mohsenph69/Godot-MTerrain-plugin/assets/52196206/2d29f8b9-7cbd-42a8-8507-64eca9626f8c)

As you know from [Base Concept](https://github.com/mohsenph69/Godot-MTerrain-plugin/wiki/Base-concept) section Terrain normals are generated from CPU side, if you active the option above normals get saved in data directory, Sometime this help to load faster during develop time, it's depend on your system

![051_setting](https://github.com/mohsenph69/Godot-MTerrain-plugin/assets/52196206/611a354d-9e95-48ee-877c-8d19ece0e824)

M Terrain plugin accept a Shader material, So here first create a shader material and for start shader code you can use, `addons/m_terrain/start.gdshader`, I will write another section in wiki about Shader.

**One Thing about shader in M Terrain plugin**: In this plugin a shader code is not prepare for you that works out of the box, in other terrain plugin they added some shader code for texture tiling effect, But here you should write that by yourself, The reason for this is that there are many different shader type for terrain and even sometimes you don't need a non tiling shader, sometimes if your terrain contain grass, rock, ... you don't need those non-tiling shader, So I think the best is to give you the choice to how you want to handle your terrain

![042_setting](https://github.com/mohsenph69/Godot-MTerrain-plugin/assets/52196206/9a0c1323-505c-44c9-990a-208a76baf722)

I have a plan to change some setting in the above image, and if I do I hope I change the documentation too, But for now let explain them:
* **heightmap_layers**: This is the heightmap-layers name, and it is for internal plugin things, you don't need to change anything here
* **update_chunks_interval**: Terrain will start to calculate terrain update in another CPU thread, after this interval time we check if the terrain calculation is finished or not, if it finished we update the terrain, and if not we continue the running the game and we check after another interval time. **After updating the terrain we update the grass which are child of the terrain and we update them on by one**, it means first we update terrain, then the first grass, then the second grass and so on,... We do that because we don't want to put CPU under pressure at once, and we don't need to update the terrain each frame so we update the terrain slowly slowly! (The checking process interval for all of this is decided by this option)
* **update_chunks_loop**: This enable and disable the terrain update.
* **update_physics_loop**: Physics collision shape calculation is completely separate process from terrain chunk calculation, and these two work separately in two different CPU thread, This option is the checking interval for physics process if is finished in another thread, Grass also can have collision and like before this first calculate the terrain collision and then the first grass collision and then the second and so on
* **update_physics_loop**: With this you can activate and deactivate terrain physics calculation, I always disable this in editor
* **update_physics_loop**: Each region create a collision shape, for physics, we don't create for all regions a collision shape if the terrain is big, this option will determine up to how many region around the player we should create collision shape. for better understanding how this works you can watch this video: https://www.youtube.com/watch?v=F85C1zowYOM

