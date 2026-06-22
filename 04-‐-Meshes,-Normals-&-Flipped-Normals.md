## Normals and Flipped Normals
![NormalSmithingComparison-Seperatevsjoined](https://github.com/user-attachments/assets/9dd36fc5-1369-4eab-b491-e23b09b210b7)
### Backface Culling
If you are only seeing one side of your mesh in game, then chances are the backface culling is enabled. So only the faces that have upward facing normals are shown in game.

### Blender Method
To combat this, we can duplicate the mesh in blender then flip all of the Normals. That way we have 2 hair meshes that share a material, one displaying outward facing normals, one displaying inward. We can join these mesh together into one mesh, then re pack the UV islands, that way we can bake even the back-facing triangles.

However I've found that keeping the two hair meshes seperate (one normal, one flipped) can help keep the UV Islands larger meaning I didn't need to have higher resolution Bent Normal and Occlusion maps. As if the UV islands are smaller, then there are less pixels in that island on a 2048x2048 (what i defaulted to) textures, meaning less coverage and a noisier texture map.

Technically the Flipped Normal hair mesh will be using the wrong Bent Normal and Occlusion map (since it's using the same material), but once in game it was really hard to tell the difference!

### Option in Normal Smithing
So if you choose for them to remain seperate, in the Normal Smithing app, after loading the FBX, I would just select the hair mesh without the flipped Normals and bake out the texture map with just that mesh.

However, if your mesh doesn't have many faces, or you don't mind upping the resolution of the textures and a longer bake time, you can join them in blender, then process in Normal Smithing with the `Process Back-facing Triangle` sampling option checked.

Both methods should give a good results, however the joined method will give a more accurate results on the backward facing faces (usually the ones that point inward towards the character).
