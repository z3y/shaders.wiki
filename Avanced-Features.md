## Instanced Properties

- Instanced properties: Properties that can be changed with the script `z3y/Instanced Properties` per renderer, without creating more draw calls: `_EmissionColor`, `_Color`, `_MainTex_ST`. Requiers [PropertyBlockAdapter](https://github.com/z3y/PropertyBlockAdapter). Only works with GPU Instancing (Same Mesh). `_EmissionColor` doesnt work in the meta pass while baking.