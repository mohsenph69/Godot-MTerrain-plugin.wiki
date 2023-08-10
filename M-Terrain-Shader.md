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

## So how put some texture on Terrain?

So in `start.gdshader` to important thing has been calculated.
```glsl
varying vec2 world_pos;
varying vec2 region_uv;

void vertex(){
	world_pos = (NODE_POSITION_WORLD + VERTEX).xz;
	region_uv = (world_pos - region_world_position.xz)/region_size;
	region_uv = region_uv*region_a + region_b;
	VERTEX.y = texture(mterrain_heightmap, region_uv).r;
	world_pos.y = VERTEX.y;
	vec3 n = texture(mterrain_normals, region_uv).rgb;
	n = fma(n,vec3(2.0),vec3(-1.0));
	NORMAL = n;
	//Scale world uv for terrain texture
	world_pos /= 10.0;
}
```
Everything texture which is related to terrain and has `mterrain_` prefix should be sampled with `region_uv`

And for other texture like **sand, rock, green ground** and so on ... you should use `world_pos`

`world_pos` will give you the 3D position of that pixel in the world as you can see in code above I divide that to 10 `world_pos /= 10.0;` to scale that a little but you are free to scale that as you want.

Normally you sample with `world_pos.xz` which sample in xz plane, but you can also sample from other plane like `world_pos.xy` or `world_pos.zy` if you want to put some texture on hard slope, I suggest to learn about **Triplanar mapping**

If you never write shader for terrain I suggest to learn something about splat-map, non tiling texture and so on to be able to start creating shader

### Current ShaderMaterial Problem
For now as the material duplicated for each region if you change some uniform in shadermaterial it will not affect the terrain, you need to restart the terrain yo be able to see that. I suggest for now you create and prepare your ShaderMaterial on a small test terrain and then apply that to your big terrain in M **Terrain plugin**, `But for future I will solve this problem`

## Finally
In this plugin a shader code is not prepare for you that works out of the box, in other terrain plugin they added some shader code for texture tiling effect, But here you should write that by yourself, The reason for this is that there are many different shader type for terrain and even sometimes you don't need a non tiling shader, sometimes if your terrain contain grass, rock, ... you don't need those non-tiling shader, So I think the best is to give you the choice to how you want to handle your terrain.