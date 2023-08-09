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

