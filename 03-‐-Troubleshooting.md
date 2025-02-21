# Troubleshooting
## Q - My Alpha Texture doesn't seem to be working correctly with the Baking Process
 - A - Please make sure if you are using a greyscale for the alpha texture, that it is saved as such. If it is an RGBA image format with greyscale pixels, then the baking engine will use the alpha channel of that file, which is likely fully opaque.