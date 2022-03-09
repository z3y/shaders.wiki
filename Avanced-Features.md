## Instanced Properties

- Instanced properties: Properties that can be changed with the script `z3y/Instanced Properties` per renderer, without creating more draw calls: `_EmissionColor`, `_Color`, `_MainTex_ST` and `_TextureIndex` for Tex2DArrays. Requiers [PropertyBlockAdapter](https://github.com/z3y/PropertyBlockAdapter). Only works with GPU Instancing (Same Mesh). `_EmissionColor` doesnt work in the meta pass while baking.

## Texture Arrays

- Creating Texture Arrays: If building for multiple platforms make sure to compress 2D arrays again for the target platform. Unity does not handle this automatically and it can lead to huge performance issues. Recommended tool that handles this properly and automatically [UnityTexture2DArrayImportPipeline](https://github.com/pschraut/UnityTexture2DArrayImportPipeline). Textures in the array have to be same size.

- Texture Array: Alternative to texture atlasing while still being able to tile each texture. Use `z3y/Array Index` component to modify the UV0 Z coordinate and set it as the array index per shared mesh. This doesnt work on built-in unity meshes (cube, sphere etc). When static meshes get combined uvs get saved.

- Texture Array Instanced: Useful when rendering GPU Instanced meshes with different textures in one batch. Use `z3y/Instanced Properties` component to  change the `_TextureIndex` float with a material property block per renderer. For this to work in VRChat use [PropertyBlockAdapter](https://github.com/z3y/PropertyBlockAdapter)

