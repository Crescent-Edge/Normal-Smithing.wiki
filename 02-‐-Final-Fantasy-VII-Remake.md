# Final Fantasy VII Remake

## Youtube Video Comparison
[![Watch the video](https://github.com/user-attachments/assets/618156ae-e90a-4d91-b152-fe796837b174)](https://youtu.be/FzzuVyddTdE)

### Comparison Description
In this video, we compare methods of baking lighting texture maps for Tifa's Hair mesh in FFVII Remake. 

I compare three approaches: the base game’s hair mesh textures, a more detailed method using Normal Smith, and the “fake” bent normal technique using Blender (by Wolfenstein on the OpenFFVIIR Discord).

Normal Smith uses ray-casting to generate bent normals by capturing how light interacts with the hair by averaging unobstructed light directions, leading to realistic self-occlusion and dynamic shading that shows fine details and natural shadows which can be seen in the video. Normal Smith can actually look better than the base game in some scenes due to better self-occlusion and dynamic shading by using higher quality ray sampling and anti-aliasing.

In contrast, using the Blender (Fake Bent Normal) approach simply assigns a uniform light direction per face, resulting in flatter shading without the nuanced shadowing that comes from nearby occluding geometry. This can be seen in several scenes where the hair in the Blender approach shows a flat black vs the better shading of the base game and Normal Smith.

---
  The rest of this page documents the settings I've used to generate Bent Normal and Occlusion maps for Final Fantasy VII Remake.

## Input Files
### How to Export the FBX Model from Blender
#### Import Settings
  In Blender 3.6, import the model using the [Blender Uasset Addon](https://github.com/matyalatte/Blender-Uasset-Addon) and ensure "Keep Sections" is ticked and "Scale" is set to **Centimetres**.

  It is important to use "Keep Sections" as this will allow us to choose a mesh within Normal Smith's settings.

  If you've extracted all of the Uassets, including textures, you can check "Load Textures".  

  This will help you later if you have an Alpha Texture you want to use.

#### Export Settings
  Go to File -> Export -> FBX.  

  - Under "Geometry", ensure that "Tangent Space" is ticked.

    - Ticking Tangent Space in Blender’s FBX export ensures that your mesh includes the necessary tangent and bitangent data. This data is essential for the app to correctly transform normals into tangent space, allowing accurate blending and shading in the baked bent normal maps. Without it, the resulting maps may have incorrect normal orientations and shading artefacts.

  - Under "Armature", uncheck "Add Leaf Bones".

  - Uncheck "Bake Animation".

### Alpha Texture
If the mesh you are trying to calculate Bent Normals or Occlusion maps for has an Alpha Texture, be sure to export this from Blender or extract it from the source Uasset.

You can use [UE4-DDS-Tools](https://github.com/matyalatte/UE4-DDS-Tools) to extract the alpha texture from the Uasset manually.

Or if you imported the textures into Blender:
- Go to "Texture Paint" on the top tabs.
- On the left-hand side at the top, click on the Image Dropdown.
- Select the correct alpha texture.
- Next to the Image Dropdown in the "Image" dropdown menu, click on that, then save the image as a PNG.  

### Load Model
  Use the "Load Model" button to import the exported model from Blender.

### Mesh Selection
  Displays a dropdown list of all meshes available in the loaded model.
  
  Selects the mesh that will be used for map baking.

### Load Alpha Texture
  If the mesh requires an Alpha Image, open the file dialog and select the alpha texture image we exported earlier.
  
  The alpha texture, if provided, is used during occlusion testing to simulate transparency.

 > Important Note:
 > When preparing your alpha texture for occlusion testing, ensure that it is formatted correctly. The application supports two approaches:
 > - RGBA Format: The texture should include an explicit alpha channel where transparency is determined by the alpha values.
 > - RGB Format (using Greyscale): If the texture lacks a dedicated alpha channel, use a greyscale image where the luminance (from Black to White) represents transparency—darker areas will be treated as more transparent, while lighter areas will be considered opaque.
 > This distinction is crucial because the alpha texture is sampled during the baking process to determine occlusion. An improperly formatted texture may lead to inaccurate occlusion results. The application uses different methods to read the pixel data depending on the file type (for example, PNG images retain their original format using a WPF decoder), so ensuring your texture meets one of these standards will help avoid unexpected behavior during the bake.

 > FFVII Remake uses the RGB Greyscale format for its Alpha textures.
---

## Output Settings

### Texture Width / Texture Height
  The standard for the game is 1024x1024. For meshes with small UV islands (or if you are encountering black triangles on the mesh in game) try a higher resolution, as there will be more Bent Normal/Occlusion pixels per UV island.

### UV Padding
  I recommend a UV Padding of 5px at a Baking Resolution of 4096x4096 (which could also be 1024x 1024 with a 4x Super Sample). It depends on the UV maps and how much space you have between the Islands, customise to take up as much space as you need.

### Supersample Factor
  I recommend 4x for a texture resolution of 1024x1024, or 2x at 4096x4096. This is to drastically reduce the image noise seen at lower resolution. Increasing this will always produce a higher quality results at the expense and time and processing power.

---

## UV Mapping Options

### Bent Normal/Occlusion Map UV
  The standard "Bent Normal/Occlusion Map" UV for FFVIIR is UV 1.

### Alpha Map UV
  The standard "Alpha Map" UV for FFVIIR is UV 0.

---

## Map Generation Options
### Generate Bent Normal Map
  Check one or both depending on what you want to generate.

---
## Sampling Options

### Use Tangent Space
- **On:**  
  Transforms computed bent normals from world space into the surface’s local tangent space.  
  - This is what the game is expecting for the Bent Normal Map.

### Use Cosine Distribution
- **On:**  
  Generates sample directions using a cosine-weighted distribution.  
  - This is what the game is expecting for the Bent Normal Map.

### Process Back-Facing Triangles
- **On:**  
  Usually unnecessary for the current game assets, may be necessary for custom meshes. You can check in blender if your mesh as back-facing triangles (flipped normals) by using the Face Orientation option under the show overlays button at the top right corner of the viewport.  

### Lerp Occlusion Towards Threshold
- **On:**  
  For hair in particular, if you want higher contrast in the occluded areas but still smooth the transitions between light and dark, leave this on.
- **Off:**  
  From my testing, this is the closest to the default look in the game.  

---

---

## Swizzle Options

### Invert X, Invert Y, Invert Z
- The game expects Y to be inverted, so Y should be ticked.

---

## Baking Options
These can be set to whatever you like.

### Ray Sample Count
  I start at 64; you can go higher for a higher quality output but that might be unnecessary for this use.  
  In the comparison video I used 1024. If i am doing a texture resolution of 4096, I usually lower to around 32 due to the long processing time. However, as a general rule the higher the Ray Sample Count the better the output.

### Max Ray Distance
  I've left this at 1000, given the size of the mesh it probably doesn't need to be that big.

### Ray Origin Bias
  Set this to 0 so that the app automatically calculate this from the geometry.

### AA Sub-Samples
  Setting this to 4 means that for each pixel, 4 sub–samples are computed and then averaged, leading to a smoother transition across edges. Increasing the AA sub-sample count can significantly improve image quality by reducing noise and aliasing, though it will also increase processing time.

### Occlusion Threshold
  By default, the Occlusion Maps from the game appear to have a hard limit at 0.726. To match the base game, ensure that "Lerp Occlusion Towards Threshold" is off. If you want higher contract between light and dark areas in the hair, you can try having "Lerp Occlusion Towards Threshold" on. Raising this will also reduce the in game contrast further (for example between hair cards that overlap).

---
