# Troubleshooting
## Q - My Alpha Texture doesn't seem to be working correctly with the Baking Process
 - A - Please make sure if you are using a greyscale for the alpha texture, that it is saved as such. If it is an RGBA image format with greyscale pixels, then the baking engine will use the alpha channel of that file, which is likely fully opaque.

## Q - I don't seem to get a similar patterns to what you have presented on the Wiki Page.
 - A - When creating hair meshes, I sometimes had trouble with Back Facing Normals creating confusion in the baking progress in Normal Smith and other applications. If you are getting spotty parches of Red/Pink or colors other than the neutral blue/purple of unoccluded, the changes are there are issue with the normal that are forcing the rays to fire in the wrong direction. If you recalculate the normals facing outwards in blender that can fix it.