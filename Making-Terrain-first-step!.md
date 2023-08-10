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

## Main Terrain setting
So this part determine the main terrain setting for you, before deciding what kind of terrain is good for your game you should play around with these setting and decide which one is best for you, because changing some of these setting after is a little bit difficult.

![061_setting](https://github.com/mohsenph69/Godot-MTerrain-plugin/assets/52196206/d0e5fb13-7fb6-4cf5-bd15-1999737c14b7)

* **terrain_size**: This is your terrain size, but not in meter in grid unit, I will explain where you can set your grid unit, but for now grid unit is **32 meter** and if you do a simple calculation you can see our terrain is 32\*32m by 32\*32m, which is **1024m by 1024m**
* **offset**: Normally Terrain will create in xz plane from zero x and zero z, and it will grow toward positive x and positive z, So in case you want to change the position of your terrain you should change that here, For example in this case if I put offset to **(-512,0,-512)** our terrain will be in center.
* **region_size**: Is region size in grid unit not in meter, regions width and height are equal, and region size should be **divisible** by terrain size, it means if I divide terrain size in each direction to region size it should give us zero remainder, for example these are some allowed terrain size (32,32), (32,64), (64,80) and so on (Also in image above regions width/height is 16*32m=512m)
* **max_range**: Is the maximum terrain be visible in grid unit, you can change this even in run time.
* **min_size**: This is the minimum terrain chunk size in meter, and this will determine the **grid unit**, This is really important, so make a wise choice, for me for most cases I used **32 meter** as the base grid size, But for some situation changing that make things better or worse!!!
* **max_size**: This is not important like the setting before and you can change that also later to get a different result, so this is the max terrain chunk size in meter which terrain can merge to that, for example if I set this 128m, after merging the terrain I will have terrain chunk with size of 32m, 64m, 128m not bigger that, but right now it can go up to 1024m. But you should consider one important thing it make no sense to set this bigger than the size of region size, because different region of the terrain can not merge, so if you create a terrain chunk bigger than that it will never get used! Even in setting in image above I should put max setting to 512m, not bigger, because region size is 512m
* **min_h_scale**: This is another important setting for your terrain which you should make a wise choice about it, This is the minimum horizontal scale, of your terrain, in another word this determine how many vertex for each meter needed for the highest resolution LOD, For the first person game which camera is close to terrain this should be at least 2 or lower, for most cases I set one vertex for one meter, For top down game which camera is far from the terrain 4 also is OK, and for flight simulator game which camera is really far from terrain 8 or 16 is ok! Also height-map texture should match this, it make no sense to use a height-map texture with more density than your horizontal scale, because they are not going to be used!
* **max_h_scale**: This is not important like the setting before and you can change that also later to get a different result. So as you know as we go further away from camera the level of detail is going to change. this is the maximum vertex per meter which terrain will make!

![071_setting](https://github.com/mohsenph69/Godot-MTerrain-plugin/assets/52196206/a8ff8462-ad2c-40ab-b62b-9403953ff560)

So as you change **min_h_scale** or **max_h_scale** the lod distance setting will also adjust itself to new setting. before explain about it let me tell you what does it mean.

In above setting for **min_h_scale** , **max_h_scale** Terrain LOD are like this:
* **LOD0**: Is one vertex for 4 meter
* **LOD1**: Is one vertex for 8 meter
* **LOD2**: Is one vertex for 16 meter
* **LOD3**: Is one vertex for 32 meter

So The Lod distance setting number are in grid unit, which 1 means 32 meter and 2 means 64 meter (In this case) and LOD distance means this:
* **M_LOD_0 = 2**: Every chunk with distance less than 2 grid unit from camera(64 meter in this case) should have **LOD0**
* **M_LOD_1 = 3**: Every chunk with distance less than 3 grid unit from camera(96 meter in this case) should have **LOD1**
* **M_LOD_2 = 4**: Every chunk with distance less than 4 grid unit from camera(128 meter in this case) should have **LOD2**
* **M_LOD_3**: Every chunk beyond 4 grid unit from camera(128 meter in this case) should have **LOD3**

And now let me **clear again** what does each vertex per meter means, Look at the image bellow:

![terrain chunks](https://user-images.githubusercontent.com/52196206/258916685-f59a1ffa-9237-4314-a608-7ef01fc8e372.png) 

Let's talk about only LOD0 in image above, if the width is **32 meter**, it has **one vertex** for each **8 meter**

**Just count how many edges it has in x_axis and divide that to 32**, But that particular terrain chunk in x axis has 4 edges and 5 vertex, So the number of the vertex always is one more.

**This things is really easy if you understand them but at first sometimes can be a little bit confusing, but at last it is easy**
***
Ok now let's continue with the last setting

![081_setting](https://github.com/mohsenph69/Godot-MTerrain-plugin/assets/52196206/b127afdb-c1b5-4ebd-99e0-1926a95961c8)

So as you change the **min_size** or **max_size** the setting above will adjust itself, So what all of these means.

We do not generate all possible chunks size with all possible LOD, because for example there is no possible way that we want to merge all chunk with LOD0 to a chunk with size of 1024 meter, the entire point of this system is that LOD0 should be smaller and as we go further terrain chunk size will increase. But if you active terrain chunk size 1024 with LOD0, if terrain find a chance to merge all LOD0 to that it will do that.

So by this setting you give the chance to terrain chunks with some LOD to merge to a terrain chunk with a bigger size chunk.

**All LOD for the min_size chunk is active always and you can not change only for this size**

## Finally
This terrain system is not too much complicated, but you require to learn some basic concept to know how to work with this. And all of these setting is not a bad thing it means you have more control over your terrain