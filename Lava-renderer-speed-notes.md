**Image Based Lighting.**

As a development decision environment lights are handled as light probes. So every scene environment light is converted into internal Lava light probe light. If texture (HDRi) is provided, it's used two times inside the renderer. First, it's used as an actual light source color multiplier and second as a background texture if this light is visible to the camera. 

Here comes the trick. When using environment map texture due to the current underlying light probe sampling method we have to pre-filter such textures. This takes time. So in order to cut these times, we have to cache these prefiltered maps. But. Prefiltered maps are dependent on a bunch of things such as original texture size, bit depth, diff/spec sample count, etc. This could be handled as a special texture type (LTX based or just an EXR file with additional options) with some additional filename fields (envmap_01.2048x1024.f16.2p10.exr)... 

Also, we should implement an additional sampling strategy that works without light texture prefiltering. This would introduce some noise on
low image anti-aliasing settings, but also more physically correct specular and diffuse reflections. Sampling strategy (or algorithm) can be switched on a per-light basis. 


