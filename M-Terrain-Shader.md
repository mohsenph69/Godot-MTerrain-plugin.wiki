As you know M Terrain divide the terrain into different region, and each region have a different material

![Terrain regions](https://user-images.githubusercontent.com/52196206/259558167-7757568a-c9aa-4b5e-b61c-9aae47317d83.png)

So the ShaderMaterial in Mterrain inspector is just a blue print for material in each region.

For creating the basic material you should use this file `addons/m_terrain/start.gdshader`

M Terrain has a special format for Shader, as each of this Shader material duplicated and used in different region, Each region set some uniform inside this material.

The uniform bellow must exist in every Shader code, reach region assume they exist and they set some value into them

``` glsl
uniform sampler2D mterrain_heightmap:filter_nearest;
uniform sampler2D mterrain_normals:filter_nearest;
uniform vec3 region_world_position;
uniform float region_size;
uniform float region_a;
uniform float region_b;
```
**So what are these**

* **mterrain_heightmap**: Is the height-map texture which provided by each region, This height-map region has a smaller size if that region is far from camera, so the size of it will change
* **mterrain_normals**: Is the normal texture for correcting terrain normals after moving vertices, this texture also change it size depend how far is that from camera
* **region_world_position**: the position of top left corner of region it is useful for some calculation
* **region_size**: Region size in meter
* **region_a**: a number for correcting uv
* **region_b**: another number for correcting uv

## Terrain Textures
Every uniform which has **mterrain_** prefix considered as terrain texture, you can add more texture for terrain like splat-map and anything else

`Currently at the time I am writing this documentation you can only import splat-map, But I will add the functionality to create and paint splat-map in future`

