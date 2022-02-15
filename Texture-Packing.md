# Texture Packing
Texture packing is useful for making a shader faster and have less variants when multiple textures can be combined into one. 

### Mask Map
|Channel|Map|
|-------|---|
|Red |Metallic|
|Blue |Occlusion|
|Green |Detail Mask|
|Alpha |Smoothness|

### Detail Map
|Channel|Map|
|-------|---|
|RGB |Detail Albedo|
|Alpha|Smoothness or Mask|

#
Textures can be packed right inside the shader inspector. You can select the channel from which the texture will be sampled, and invert the texture (E.g. invert Roughness Map to Smoothness Map). The modify button will slot the existing mask map to all 4 slots so channels can easily be swapped.


![texture packing](https://user-images.githubusercontent.com/33181641/153789051-8c5f8b1f-a82e-4ee4-bc4b-0c54dc3091c9.png)

Other tools for texture packing: [Smart Texture](https://github.com/s-ilent/SmartTexture), [Texture Utility](https://github.com/Dreadrith/DreadScripts/tree/main/Texture%20Utility)
