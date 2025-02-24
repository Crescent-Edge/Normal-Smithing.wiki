# Normal Smithy Options

  This page documents each configurable option in the Normal Smithy application.

  Each setting directly influences how the baking process computes and outputs bent normal and occlusion maps, ultimately affecting the quality, accuracy, and visual style of your final textures.

---

## Input Files

### Load Model
  Opens a file dialog to select a 3D model (e.g., FBX, OBJ, DAE, 3DS). The selected model is loaded using the Assimp library with post-processing steps including triangulation, UV generation, and tangent space calculation.

  > **Important Note:**  
  > When creating your FBX file from Blender, you must make sure that **Tangent Space** is ticked under **Geometry** in the right-hand side bar of the export.

### Mesh Selection
  Displays a dropdown list of all meshes available in the loaded model. The user selects the mesh that will be used for map baking.

### Load Alpha Texture
  Opens a file dialog to select an alpha texture image (e.g., PNG, JPG, BMP). The alpha texture, if provided, is used during occlusion testing to simulate transparency.

  The alpha channel influences which areas are considered occluded. Transparent or semi-transparent areas may be treated differently, affecting the occlusion map’s final appearance.

---

## Output Settings

### Texture Width / Texture Height
  Text boxes where you define the resolution of the output textures.

  Higher resolutions yield more detailed maps but require more processing time. The chosen dimensions directly affect the map’s quality and file size.

---

## UV Mapping Options

### Bent Normal/Occlusion Map UV
  Selects the UV channel from the model that will be used for baking the bent normal and occlusion maps.

  The output maps are correctly aligned to the model’s UV layout, ensuring that the details and lighting information match the intended texture coordinates.

### Alpha Map UV
  Selects the UV channel used for sampling the alpha texture.

  The alpha texture is mapped correctly over the model, so the transparency data used in occlusion testing corresponds accurately to the model’s surface.

---

## Map Generation Options
### Generate Bent Normal Map
- **When ticked:**  
  The baking process creates a bent normal map based on the UV selected for "Bent Normal/Occlusion Map" in the UV Mapping Options.

### Generate Occlusion Map
- **When ticked:**  
  The baking process creates an occlusion map based on the UV selected for "Bent Normal/Occlusion Map" in the UV Mapping Options.

### Both Maps
- **When both are ticked:**  
  The baking process casts rays once to generate both maps simultaneously, saving computation time.

---
## Sampling Options

### Use Tangent Space
- **On:**  
  Transforms computed bent normals from world space into the surface’s local tangent space.  
  - Uses the surface's tangent, bitangent, and normal vectors.
  - Results in more accurate lighting and texture mapping.
- **Off:**  
  Leaves computed bent normals in world space, bypassing the transformation.  
  - Simpler processing but may lead to less precise alignment with textures and shading.

### Use Cosine Distribution
- **On:**  
  Generates sample directions using a cosine-weighted distribution.  
  - Biases rays toward the surface normal.
  - Simulates realistic light falloff and enhances efficiency for diffuse surfaces.
- **Off:**  
  Generates sample directions uniformly over the hemisphere.  
  - Distributes rays evenly without bias.
  - May be less natural for diffuse shading.

### Lerp Occlusion Towards Threshold
- **On:**  
  If the occlusion ratio is below the threshold, it gradually “pushes” the value toward the threshold using quadratic interpolation.  
  - Lightens darker areas without fully removing the variation.
- **Off:**  
  Clamps any occlusion values below the threshold directly to that minimum value.  
  - Results in dark areas being brightened to a fixed predefined level.

### Enhanced Tangent Processing
- **On:**  
  Blends the computed bent normal with the original surface normal using the mesh’s tangent basis.  
  - Provides smoother shading by easing transitions based on the proportion of unoccluded samples.
- **Off:**  
  Uses a basic fallback method for sample direction generation without blending.  
  - Produces a more direct, potentially harsher bent normal output.
  - May lead to less smooth, more abrupt shading transitions.
---

---

## Swizzle Options

### Invert X, Invert Y, Invert Z
  These checkboxes allow you to flip the corresponding channels of the output maps.

  Adjusts the orientation of the normals. This is useful for matching the output with different rendering engines or specific artistic requirements.

---

## Baking Options

### Ray Sample Count
  Sets the number of rays cast per pixel during the baking process.

  Higher counts improve the quality of the maps by providing more sampling data but increase processing time.

### Max Ray Distance
  Specifies the maximum distance that rays are cast for intersection testing.

  Limits how far the baking process looks for occluders, affecting the extent of occlusion and bent normal calculations.

### Occlusion Threshold
  Determines the minimum occlusion value applied during clamping or interpolation.

  Influences the brightness and detail of the occlusion map; adjusting this can balance shadow intensity.

### Ray Origin Bias
  A small offset added to the starting point of each ray to prevent self-intersections.

  Minimises artefacts and erroneous intersections, ensuring cleaner map outputs.

---

## Additional Options

### Fast Preview Mode (50ms)
  When enabled, the preview image updates every 50ms instead of 500ms.

  Provides quicker visual feedback during baking, though it may slightly impact performance on lower-end systems.

### Dark Mode Toggle & Set Highlight Colour
- **Dark Mode Toggle:**  
    Switches the application’s UI between light and dark themes.

    Adjusts the visual appearance for better usability in different lighting conditions.
- **Set Highlight Colour:**  
    Opens a colour picker to set the accent colour used for buttons and headers.

    Customises the UI appearance to suit user preferences or branding requirements.

---
