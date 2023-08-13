Up to this point what we have discussed was about the Terrain mesh. Also if you create your Terrain with M-Terrain plugin it will automatically set the correct height-map resolution for you, But knowing how much is the Height-map resolution is good to understand how terrain system works.

Also if you want to import your height-map from another software these information are necessary.

## The main rule for height-map resolution
There is only one rule, and if you understand that you are good to go

1. For each vertex one height-map pixel **Not one more not one less**

We don't want to provide more pixels than vertex because this way we waste space for pixels, also we don't want to provide more vertex than pixels, in that case vertex exist and GPU should process that but it will not give a good terrain quality

Each Pixel in height-map should move one vertex in Terrain up or down, depend on its value.

**So let's apply this rule to our terrain**

In the image bellow you can see a terrain chunk and as you can see we have a chunk with 5\*5 vertex and we provided a height-map with the same dimension.


![one_chunk](https://github.com/mohsenph69/Godot-MTerrain-plugin/assets/52196206/7e789422-b52f-409a-9c24-99c5d11ce131)

So from this we understand one important thing, height-map resolution (width or height) is always **2^n + 1**

## So what happen when we divide terrain to regions

![regions](https://user-images.githubusercontent.com/52196206/259558167-7757568a-c9aa-4b5e-b61c-9aae47317d83.png)

Well dividing height-map is not like slicing an image. There is special rule for that, M Terrain will do that automatically But I think it is better you know about this

Well imagine that we want to divide the terrain bellow to 4 smaller terrain or in another word 4 different region

![divide terrain to region](https://github.com/mohsenph69/Godot-MTerrain-plugin/assets/52196206/65c903d5-da75-4452-918a-a346ade0d0ee)

I highlight the position that terrain should be divided, as you can see the edge of each region cut a pixel in half, and that is really correct, because vertices in edges should be in the same height, and as they are on the same pixel the will have same height.

But now we want to divide this, and the question is that that pixel which is cut in half on which region should go?

**The answer is both region**, this pixel should exist in both region, so as the same pixel exist on both side all vertices will have the same height and there will be no gap in Terrain.

**So one row of pixels in edge of the region is the shared pixel**

After we set all the region with shared pixels we should do a small correction to UV so it will be shown good, You can see that in the image bellow

![img_region](https://github.com/mohsenph69/Godot-MTerrain-plugin/assets/52196206/a70afaad-7f8a-4c26-a629-ea2c5ee6ea47)

## Formula
So if your Horizontal scale is **one vertex for each meter** and you have a terrain with the size of **1024 meter by 1024 meter**, What is the correct height-map resolution for entire terrain, and if we want to divide the terrain to **4 regions** what is the correct resolution for each region and what is the width of the each region in meter.

Ok as we have one vertex for each meter our pixel width is

Width = **((1024/1) + 1)** = **1025 pixel**

Height = **((1024/1) + 1)** = **1025 pixel**

So this will be the height-map resolution if we don't divide that.

Now we want to divide that to 4 regions each region will be **512 meter by 512 meter**, so the pixel size for each region will be:

Width = **((512/1) + 1)** = **513 pixel**

Height = **((512/1) + 1)** = **513 pixel**

One thing to note is that we store a little bit more information as we divide our terrain, because each region has shared pixels in edges, but that is not too much compare to entire terrain

## Finally
So I hope you understand this stuff, if these stuff confuse you take a paper with a pen and draw by yourself and calculate by yourself everything, also I explained some stuff in this video which can help you to understand better:

https://www.youtube.com/watch?v=PcAkWClET4U&t=105s

