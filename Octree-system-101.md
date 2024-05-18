Octree is a system which divide space to different regions! it start from a root octant which can be divided into 8 other octant! each of sub ctant also can be divided to 8 other octants!You can read more about octree in [wikipedia](https://en.wikipedia.org/wiki/Octree#:~:text=An%20octree%20is%20a%20tree,subdividing%20it%20into%20eight%20octants.) or other resources but here we are going to see how you can work with Octree system in MTerrain plugin!

<img src="https://github.com/mohsenph69/Godot-MTerrain-plugin/assets/52196206/bc786fea-4426-428f-9a03-9757a9e5f9da" alt="octtre" width="350"/>

## Why we need Octree?
Usually as the size of games increase there a very big needs to make a LOD system for different things in our games! basically we need to make meshes which are closer to the camera higher quality than those further away! LOD does not use only for meshes! many time we need as player get closer to a region maybe we need to load some stuff! also activating some sound and so on ...!
Now the problem is that we can not check one by one each point in our scene and determine which are closer and which are further away! that can take some time! however using Octree help us to this kind of stuff really fast!
## How it works?
First you create a bunch of points in space! you need also to assign to each point a **32 bit signed integer** which is the id of that point! you should keep track of your point in space which can represent anything for you with that ID! In these case a Dictionary or a HashMap which has a pair of key and value can be usefull!

After you have prepared your points and their corresponding ids you need to register yourself as a system which pass points to octree! basically multiple system can work with the same octree for better performance! The way this work is that you ask a **oct_id** from octree, then each time you pass your points or you want to get the update for your points you identify your system by its oct_id!

so after these step you can pass your points and its corresponding ids into octree!

Another important thing that you should do is to define the **LOD level** for octree! LOD level is defined in a PackedFloat32Array! As an example if we have these LOD setting `[80,150,200]` it means any object which its distance to the camera is less than **80 meter** is LOD0, and between **80 meter and 150** meter is LOD1, between **150 meter and 200** is LOD2 and beyond **200 meter** is LOD3! This was just an example and you need to define more LOD for your system! also this depend how dense is your world!

**It is better to do all these steps in ready function and before that!**

After finishing ready stage in Godot in the first process call, octree will send the first update! First update contain all points with their corresponding LOD! After these you can also insert point or remove points!

After finishing the first update octree will send a **update_finished** signal! any sub system which works under this octree need to grab their points with their corresponding oct_id! and update their points! After finishing update their points they need to call `point_process_finished(oct_id)` octree will wait until all its sub system to finish updating before start a new update!

After the first update octree will send you the points which their LOD changed! if the LOD level of a point does not change it will stay the same and so there is no need to update that!

The loop of updating will continue ...
## How to set it up?
First create a gdscript code like this:
```gdscript
@tool
extends MOctree

func _init():
	enable_as_octmesh_updater()
	set_lod_setting([40,60,80,100,120,200,500,1000,2000])
	#debug_draw = true
```
this code inherit from Octree! Here @tool is enabled because we want that this works also in editor! also we use enable_as_octmesh_updater() to activate this as MOctmesh updater! please note only one Octree can update MOctMesh!

**MoctMesh is a new Node which can works as MeshInstance3D but it use Octree behind the scene to handle LOD level! In great quantity this is much faster than MeshInstance3D also use less memory, just don't use that for meshes which don't need a LOD level like player mesh and player weapon! also don't use that for things which need to be added and removed a lot in your scene like bullet mesh**

You can also activate #debug_draw to see the octree structure!

Now after this you need to add this script as a singleton! go to **Project/Project settings/Autoload** and add your script as a singleton there!


