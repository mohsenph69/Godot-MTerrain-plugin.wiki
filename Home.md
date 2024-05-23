Making a open world game and handling large scale is the question of creating a balance between **CPU cores** and **GPU**. This plugin is not easy and does not work out of the box like others, you need a little practice to learn how it works and what is the correct setting for your terrain.

**Please note:** Terrain does not create itself automatically you should check `create` so terrain will be create in editor, also you should call `create_grid()` function in `ready` function so terrain will be create in game! And please note depend on how large is the data that should load for your terrain, this process can take a while!

Please read these, and try to understand these concept, before using this plugin.
## TERRAIN
1. [Base Concept](https://github.com/mohsenph69/Godot-MTerrain-plugin/wiki/Base-concept)
2. [Making Terrain first step!](https://github.com/mohsenph69/Godot-MTerrain-plugin/wiki/Making-Terrain-first-step!)
3. [Correct Height‐map resolution for Terrain](https://github.com/mohsenph69/Godot-MTerrain-plugin/wiki/Correct-Height%E2%80%90map-resolution-for-Terrain)
4. [Importing Terrain](https://github.com/mohsenph69/Godot-MTerrain-plugin/wiki/Importing-Terrain)
5. [M Terrain Shader](https://github.com/mohsenph69/Godot-MTerrain-plugin/wiki/M-Terrain-Shader)
6. [Balance setting](https://github.com/mohsenph69/Godot-MTerrain-plugin/wiki/Balance-setting)

## Tutorials
* [Quick Start Guide](https://github.com/mohsenph69/Godot-MTerrain-plugin/wiki/Quick-Start-Guide)

## OCTREE
0. [Octree 101](https://github.com/mohsenph69/Godot-MTerrain-plugin/wiki/Octree-system-101)
