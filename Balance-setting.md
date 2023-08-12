Finding a balance setting at first is a little bit difficult, But as you practice you will get use to that.

## CPU or GPU bottleneck!!!
First thing that you should find about your game is that you have a **CPU bottleneck** or **GPU bottleneck**, in another word which of these two do more calculation and which one of them cause frame rate drop!!! Godot has a good monitoring system you can use that to understand this.

Well after you understand this you can set the terrain setting in the way that push some of the calculation on CPU or GPU! **But How?**

First let's categorize which work is done by **CPU** and which work is done by **GPU**?

OK so GPU draw stuff and more **triangle** that it should draw it will do more work!!!

CPU manage what GPU should draw at each moment! basically CPU cull the **object** which are not in the camera frustum, so they will not draw by GPU! But more **object** exist in scene, CPU should do more work!

Ok now look at the image bellow, the terrain is divided to chunks! the more chunks exist more calculation is done by CPU, but if the chunks get smaller more chunk get culled and not drawn by GPU!

![CPU culling](https://user-images.githubusercontent.com/52196206/259537446-9a49c06a-69b5-4fbd-bcbc-91e0087fcf13.png)

So for example if you manage, to break the chunk to smaller pieces more chunk will get culled!

## Balance LOD Distance
LOD Distance setting is really important, because this is the main factor which detriment how many triangle will be drawn by GPU, But LOD Distance setting also a important factor that **let or prevent** chunk merging happen, The more space exist between two LOD the more chance exist that they get merged to one chunk

![M Terrain Merging](https://user-images.githubusercontent.com/52196206/259548185-572f3a44-17fb-4379-b73d-d4ed8de42bce.png)

Look at image above! One thing that I understad that perform good is that the last LOD distance should not be far from player some beyond that terrain chunk can get merged easily, For example in above terrain the size of the terrain is 256 by 256 (in Grid unit) and the last LOD finish at 32 (Grid unit) so everything beyond that can get merged easily!

**But at last I should say you should practice and find which is best for you**