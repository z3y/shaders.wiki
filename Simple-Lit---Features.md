## Shader Features

- Accurate PBR Shading - Uses a pre-calculated lookup texture for the environment BRFD. This gives much more accurate results for reflections and fixes the high amount of fresnel that the Standard shader has. 

- [Packed Mask](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@7.1/manual/Mask-Map-and-Detail-Map.html) - Packed Texture that contains four grayscale textures: Metallic (Red), Occlusion (Green), Detail Mask (Blue), Smoothness (Alpha). Tools for packing textures: [Smart Texture](https://github.com/s-ilent/SmartTexture), [Texture Utility](https://github.com/Dreadrith/DreadScripts/tree/main/Texture%20Utility) or use the tool in the inspector

- [Normal Map](https://docs.unity3d.com/Manual/StandardShaderMaterialParameterNormalMap.html)

- [Detail Map](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@7.1/manual/Mask-Map-and-Detail-Map.html#detail-map) Similar to HDRP/Lit but uses one Abledo(RGB) + Smoothnes (A) texture instead of the desaturated albedo with blend mode overlay and one normal map texture

- [Geometric Specular AA](https://google.github.io/filament/Materials.html#materialdefinitions/materialblock/anti-aliasing:specularantialiasing) - Remove specular shimmering on hard edges

- [Reflectance](https://google.github.io/filament/Materials.html#materialmodels/litmodel/reflectance)

- Specular Occlusion - Removes fresnel from reflections on dark parts of the lightmap

- Bicubic Lightmap - Enabled by default in the config. Bicubic sampling for a smoothner lightmap

- Baked Specular - Enables specular highlights if used with Directional, SH or RNM lightmap mode, or get specular from light probes if the object is not static

- Antialiased Cutout - Used in cutout mode, instead of the default cutout mode that standard uses. Requires Multisample anti-aliasing. For MSAA to work in unity scene view you need a post processing layer script. Makes edges of a cutout material smoother

- [Bakery SH and RNM](https://geom.io/bakery/wiki/index.php?title=Manual#RNM) - After baking is done a script will automatically change it on all materials in the scene using this shader. Requiers [Udon Bakery Adapter](https://github.com/z3y/UdonBakeryAdapter) to work in VRChat.

- Non-Linear Lightprobe SH - Recommended when using Bakery L1 mode. Fixes ringing caused by light probes.

- Experimental support for Quest/Android - Shader has all the expensive features disabled on android, most of the calculations done in fp16 and it shouldn't cause any preformance issues. VRChat hovewer still gives a warning and I cant guarantee if it will break in the future. While Quest can handle it, shaders that come with the SDK are much faster and if you care about battery life I would recommend them over anything.


## Advanced

- Instanced properties: Properties that can be changed with the script `z3y/Instanced Properties` per renderer, without creating more draw calls: `_EmissionColor`, `_Color`, `_MainTex_ST` and `_TextureIndex` for Tex2DArrays. Requiers [PropertyBlockAdapter](https://github.com/z3y/PropertyBlockAdapter). Only works with GPU Instancing (Same Mesh).

### Tex2DArray Workflow

- Creating Texture Arrays: If building for multiple platforms make sure to compress 2D arrays again for the target platform. Unity does not handle this automatically and it can lead to huge performance issues. Recommended tool that handles this properly and automatically [UnityTexture2DArrayImportPipeline](https://github.com/pschraut/UnityTexture2DArrayImportPipeline). Textures in the array have to be same size.

- Texture Array: Alternative to texture atlasing while still being able to tile each texture. TextureArraySelector script only modifies UV0 Z coordinate and sets it as the array index. This doesnt work on built in unity meshes (cube, sphere etc). When static meshes get combined uvs get saved.

- Texture Array Instanced: Useful when rendering GPU Instanced meshes with different textures in one batch. Use `z3y/Instanced Properties` component to  change the `_TextureIndex` float with a material property block per renderer. For this to work in VRChat use [PropertyBlockAdapter](https://github.com/z3y/PropertyBlockAdapter)

