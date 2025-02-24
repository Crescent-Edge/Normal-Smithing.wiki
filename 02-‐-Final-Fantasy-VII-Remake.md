# Final Fantasy VII Remake

Comparison of the base game NB and O textures (first image in the video) vs the Normal Smithy generated NB and O textures (second image in the video).
You should be able to see the increased and more natural lighting detail as opposed to the flat lighting of the base game textures. Grab and drag the timeline to switch between them rapidly.

https://github.com/user-attachments/assets/5f87da66-ff51-447b-b78c-f642946cc225

---
  This page documents the settings I've used to generate Bent Normal and Occlusion maps for Final Fantasy VII Remake.

## Input Files
### Export the FBX Model from Blender
### Blender Settings
#### Import Settings
  In Blender 3.6, import the model using the [Blender Uasset Addon](https://github.com/matyalatte/Blender-Uasset-Addon) and ensure "Keep Sections" is ticked and "Scale" is set to **Centimetres**.

  It is important to use "Keep Sections" as this will allow us to choose a mesh within Normal Smithy's settings.

  If you've extracted all of the Uassets, including textures, you can check "Load Textures".  

  This will help you later if you have an Alpha Texture you want to use.

#### Export Settings
  Go to File -> Export -> FBX.  

  - Under "Geometry", ensure that "Tangent Space" is ticked.

        Ticking Tangent Space in Blender’s FBX export ensures that your mesh includes the necessary tangent and bitangent data. This data is essential for the app to correctly transform normals into tangent space, allowing accurate blending and shading in the baked bent normal maps. Without it, the resulting maps may have incorrect normal orientations and shading artefacts.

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

---

## Output Settings

### Texture Width / Texture Height
  The standard for the game is 1024x1024.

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

### Lerp Occlusion Towards Threshold
- **On:**  
  For hair in particular, if you want higher contrast in the occluded areas but still smooth the transitions between light and dark, leave this on.
- **Off:**  
  From my testing, this is the closest to the default look in the game.  

### Enhanced Tangent Processing
- **On:**  
  Blends the computed bent normal with the original surface normal using the mesh’s tangent basis.  
  - Provides smoother shading by easing transitions based on the proportion of unoccluded samples.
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
  In the comparison video i used 1024.

### Max Ray Distance
  Leave this at 1000.

### Occlusion Threshold
  By default, the Occlusion Maps from the game appear to have a hard limit at 0.726.

### Ray Origin Bias
  Set this to 0.01.

---
