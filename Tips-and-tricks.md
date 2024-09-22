* Uncheck the "Delete projector" box. Then you can debug and re-bake without rendering everything again.

* If you're using 'scribble' controlnet, disconnect the textures from the shader and add a base color to the material for guidance. That way you can re-render without deleting the baked images, or have them 'contaminate' the initial render.

* All comfyui renders have the workflow attached to them. So if you prefer, you can render once in blender, then load it up in comfyui and iterate until you get the results you want.