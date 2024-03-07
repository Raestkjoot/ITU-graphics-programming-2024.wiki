### Final Project Ideas
- [Lighting](https://docs.unity3d.com/2020.1/Documentation/Manual/BestPracticeLightingPipelines.html): Direct lighting. First implement in OpenGL and gain basic understanding. Then optimize and apply to [NovusEngine](https://github.com/novusengine/Engine/tree/master) as much as we can. Directional lights with optional bounding boxes/spheres for where to apply them (+ some kind of blending). Light binning against clusters. Where to apply lighting, should it be in material pass or in its own pass the material pass. Debug filters to show the tiles and color them based on how many lights are in them.
- [Shadows](https://learnopengl.com/Guest-Articles/2021/CSM): We can start with Casascaded Shadow Maps, then extend it to soft shadows, Variance Shadow Maps, Virtual Shadow Maps, and to the high tech approaches like [Sparse Virtual Shadow Maps](https://ktstephano.github.io/rendering/stratusgfx/svsm#introduction). Here we can also try to apply it to [NovusEngine](https://github.com/novusengine/Engine/tree/master)
- [Toon Shader](https://stylized.realtimerendering.com/#borderlands): lighting and shading, outline with Sobel operator, but adjustable line width, normal x camera angle and anti-aliasing or something. (maybe combining 2D and 3D?)
- [Water](https://youtu.be/HDABWwwlSUE?si=c1sXPGOh2qDfkeYo): lake with Fresnel style reflection, transparency, some waves and maybe a boat. Reflections: Screen-space, reflection probe, ray-tracing.
- [Model loading](https://learnopengl.com/Model-Loading/Assimp): Loading .obj files. Also, textures and maybe an editor with click-and-drag functionality.
- [GI 1.0 by AMD](https://gpuopen.com/download/publications/GPUOpen2022_GI1_0.pdf): More advanced global illumination model that dynamically
estimates global illumination without needing any content preprocessing. Can be applied to [NovusEngine](https://github.com/novusengine/Engine/tree/master). Don't know if my graphics card supports it though :p

### Final Project Ideas (Brainstorm)
- [Blood dripping](https://youtu.be/0lp3HD3RQOY?si=8m69KGNKf_n5b0R1): collision detection, surface dripping with decal texture and blood particles.
- [Slicing meshes](https://youtu.be/YGDzRVwmTgM?si=kewROW5evBOuQhiG): collision detection and creating new geometry. Cool vfx effects if we have time.
- Simple renderer, but in Vulkan or DirectX
- Read .obj file and render it
- Some more advanced lighting stuff (going through all types of lighting, dynamic and static, highly optimized)
- Raytracing
- [Deferred rendering](https://learnopengl.com/Advanced-Lighting/Deferred-Shading): just basic deferred rendering. Has potential to be expanded on with lighting, transparency and anti-aliasing.
- [Clustered rendering](https://www.aortiz.me/2018/12/21/CG.html): deferred and forward+ rendering. Also, as much as time allows: lighting, transparency and anti-aliasing.
- [Visibility Buffer Rendering](http://filmicworlds.com/blog/visibility-buffer-rendering-with-material-graphs/): Like a more advanced version of deferred rendering that saves vertex IDs and pushes the material pass to the end
- [Two-Pass Occlusion Culling](https://medium.com/@mil_kru/two-pass-occlusion-culling-4100edcad501): Optimizing occlusion culling, hierarchical z-buffer, GPU-driven occlusion technique using compute shaders, avoiding popping
- [Volume Tiled Forward Shading](https://www.3dgep.com/volume-tiled-forward-shading/)
- Textures (bump, normal, baked light)
- Animation?
- Probe based global illumination
- [Light Propagation Volumes](https://ericpolman.com/2016/06/28/light-propagation-volumes/)
- [Nanite?](https://advances.realtimerendering.com/s2021/Karis_Nanite_SIGGRAPH_Advances_2021_final.pdf)
- Fog (linear, volumetric, etc.)
- Toon Shader (fragment shaders, outline, hard shadows)
- Hades (Generate 2D animation frames from 3D animation and put it in the engine and have 2D animations)
- Toon Shader and Lighting (combining the two topics)
- Lighting for scenes with mixed 2D and 3D assets. (using normal maps)
- Study of Gunvalkyrie VFX
- 2D vector graphics (n++)
- Character Creation (Blendshapes)
- Procedural walk animation (Overgrowth)
- Blood dripping (Overgrowth)
- Water (still lake with Fresnel style reflection and transparency / wave ocean and a boat)
- Destructible terrain (worms, either using pixels or polygons)
- Slicing meshes (Metal Gear Rising: Revengeance)
- Glass shattering (Receiver)