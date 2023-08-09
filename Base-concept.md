# Base concept
So we start from simple concept and as we go further we add more and more.


The base of the Terrain is made of Terrain chunks, the bellow image is an example of 3 Terrain chunk
![terrain_chunks](https://github.com/mohsenph69/Godot-MTerrain-plugin/assets/52196206/f59a1ffa-9237-4314-a608-7ef01fc8e372)

The left chunk is the chunk with higher resolution which is used in area closer to the camera, the right chunk is the chunk that is used in area further away from player, and the middle chunk is the chink that connect two LOD so there will be no gap in Terrain, Please look at the image above and process how this chunk system works. also for connecting LOD in other direction like top, bottom ... we should remove the correct vertices. At the end you should not worried about the connecting two LOD because the plugin do all the work automatically.
### terrain chunk features
We divide the terrain to these pieces, and now let us categorize terrain chunk, There are two important factor that determine what kind of chunk we have.
* the vertex amount of the chunk
* the size of the chunk

For example in the above image we have 5 vertices and 4 edges in each direction for LOD0 (I mean width and height)! and please note always the number of **vertices** is one more than the number of **edges**! The total number of vertices in LOD0 is **25** and the total number of the vertices in LOD1 is **9**, So you can see the vertex count between two LOD is changing exponentially, So consider this that LOD setting in terrain can affect a lot your **performance**.

Now let's talk about the size of the terrain chunk, the size of each terrain chunk can be anything, For example in above image the distance between two vertices can be 0.25, 0.5, 1, 2, 4, 8, ..., But consider one important thing the this distance is always in multiplication of number two, and also the width of the terrain chunk is like this, 8, 16, 32, 64, 128, ...! So you can see the width of the chunk is also in power of two. **Please take a look at terrain chunk and if it is necessary take a paper and draw some terrain chunk so you understand this concept well**
 
`So in above image if the distance between two vertices in LOD0 is 4, the distance between vertices in LOD1 is 8! But for now the width of two LOD is same`


**Congratulation the first part is done I hope everything is clear up to this point**

## Divide the terrain to a grid of chunks  
Now that we know how terrain chunks work let's divide the terrain and create our terrain from these chunks! We create a imaginary grid and then we put terrain chunk inside that imaginary grid 

![terrain_grid](https://github.com/mohsenph69/Godot-MTerrain-plugin/assets/52196206/13252eda-1899-487e-b7bc-7d188d88af2c)

Now depend on how much faraway from camera is the grid cell we set the correct LOD.

### Grid features
So there are some factor in our grid that determine the structure of our grid, I will write them down here:
* **grid cell width**: is the width of each cell in the grid in meter, This is really important, and you can change that too, if you worked with TileMap in Godot, This is same as tile-size
* **Min horizontal scale**: So we put the terrain chunk inside each cell of our grid, But the closest chunk to the camera, how much vertex in each direction it has, it has 1 vertex for each meter or 2, 4, 8, ...!
* **Max horizontal scale**: So you know as we go further away from the camera the terrain chunk LOD will decrease, but what is the maximum vertex per meter should have the lowest resolution terrain chunk 16, 32, 64, ...! `But one important thing to consider is that Max horizontal scale can not be bigger than the size of the grid cell width, because in that case we can not fit the terrain chunk inside grid. `

## The result of two base concept above
So by applying only the two concept above you can create a simple terrain. Also this terrain can have **different grid cell width** also you can adjust **different level of detail** into that terrain by a little programming. And that was the first step I made for creating the terrain and after that I just add more and more optimization to terrain.

This is the first video which I made and I apply these two concept to create a terrain and on that time I just made that with **GDScript**

https://www.youtube.com/watch?v=9olfCkPs1WU

And You can made a terrain like image bellow with these two concept

![03](https://github.com/mohsenph69/Godot-MTerrain-plugin/assets/52196206/b84d30ba-d552-484a-83bc-f3adf2e83d06)

**So now we create a simple terrain with two concept of grid and terrain chunk, These two thing are really simple concept but try to understand them well**

## Optimization
So the terrain above is good for small scale but it has a problem for big scale terrain which I will tell you later.

First let me as this question, **Why we divide terrain to chunks?**


