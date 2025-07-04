There are defined a number of shaders written in `txt` files. They are loaded in by the `loadShaders` function in main and you can change which shaders are used there.

The default vertex and fragment shader implement lighting using the Blinn-Phong Model. (Ambient + Diffuse + Specular using halfway vector)

There is also just a Lambertian implementation of lighting.

Cel-shading shader draws outline around objects, and discretizes the colors displayed.