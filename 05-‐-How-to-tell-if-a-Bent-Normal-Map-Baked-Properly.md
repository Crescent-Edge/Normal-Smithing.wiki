# Material Setup
In blender you can project the colors of the baked bent normal map back onto the mesh using the material layout below.
> Important Note: Make sure you turn on backface culling in the hair material before attempting this. See the [Troubleshooting](https://github.com/Crescent-Edge/NormalSmithing/wiki/03-%E2%80%90-Troubleshooting) page for more details.

![Screenshot 2025-03-26 143459](https://github.com/user-attachments/assets/ec230b0a-4c17-4249-adcd-f659b4c3e64d)

> If baked without an Alpha Texture

> ![Screenshot 2025-03-26 143751](https://github.com/user-attachments/assets/38f91df1-fd9b-4b6f-9de0-b83fb0ff63ab)

> If baked with an Alpha Texture

## Analysing the Projected Bent Normal Map
You should now be looking for areas like this to show its working properly
![Screenshot 2025-03-26 143517](https://github.com/user-attachments/assets/3d2d9829-ba7c-4b2c-a246-c1f57f80d6f3)

You can see the neutral blue/purple on the surfaces that are not occluded (so nothing blocking the light),
then deep reds and blues in the underneath areas which show the occlusing.

The colors here are actaully representing vector directions, so if the bent normals are aligned with the normals, that's when you get the light purple color.

If you baked with an alpha map it'll look like this:
![Screenshot 2025-03-26 143818](https://github.com/user-attachments/assets/54a39143-a277-4053-9d65-adb4e2dfe066)

As you can see, using alpha maps while baking is necessary for hair meshes as so much of the face area is transparent. Baking with the alpha texture allows the baking rays to pass through the otherwise opaque hair card.