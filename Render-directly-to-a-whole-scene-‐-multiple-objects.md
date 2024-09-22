Consider it a "beta" feature.

You can select multiple objects (that are set up with materials and images and uv maps as described for single objects).

When rendering, it will create a joined "projector" mesh, which will be used to bake to all meshes.

Tips: 

* Uncheck the "Delete projector" box. Then you can debug and re-bake without rendering everything again.

* If you're using 'scribble' controlnet, disconnect the textures from the shader and add a base color to the material for guidance. That way you can re-render without deleting the baked images, or have them 'contaminate' the initial render.