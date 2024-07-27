## Syntax
All material settings are specified with the following syntax:
```hlsl
#define SETTING SETTING_VALUE
```

## Material Domain
```hlsl
#define Domain Surface
#define Domain Decal
#define Domain LightFunction
#define Domain Volume
#define Domain PostProcess
#define Domain UI
```

## Surface Domain
### TwoSided
```hlsl
#define StencilTest True/False/1/0
```
### Shading Model
```hlsl
#define ShadingModel Unlit
#define ShadingModel DefaultLit
#define ShadingModel Subsurface
#define ShadingModel PreintegratedSkin
#define ShadingModel ClearCoat
#define ShadingModel SubsurfaceProfile
#define ShadingModel TwoSidedFoliage
#define ShadingModel Hair
#define ShadingModel Cloth
#define ShadingModel Eye
#define ShadingModel SingleLayerWater
#define ShadingModel ThinTranslucent
#define ShadingModel LightSmuggler
```

### Blendmodes
```hlsl
#define BlendMode Opaque
#define BlendMode Mask
#define BlendMode Translucent
#define BlendMode Additive
#define BlendMode Modulate
#define BlendMode Premultiplied // AlphaComposite
#define BlendMode AlphaHoldout
```

### DecalResponse
```hlsl
#define DecalResponse None
#define DecalResponse Color_Normal_Roughness
#define DecalResponse Color
#define DecalResponse Color_Normal
#define DecalResponse Color_Roughness
#define DecalResponse Normal
#define DecalResponse Normal_Roughness
#define DecalResponse Roughness
```

## Decal Domain
### DecalBlendMode
```hlsl
#define DecalBlendMode Translucent
#define DecalBlendMode Stain
#define DecalBlendMode Normal
#define DecalBlendMode Emissive
#define DecalBlendMode DBuffer_Color_Normal_Roughness
#define DecalBlendMode DBuffer_Color
#define DecalBlendMode DBuffer_Color_Normal
#define DecalBlendMode DBuffer_Color_Roughness
#define DecalBlendMode DBuffer_Normal
#define DecalBlendMode DBuffer_Normal_Roughness
#define DecalBlendMode DBuffer_Roughness
```

## Post Process Domain
### BlendableLocation
```hlsl
#define BlendableLocation Before_Translucency
#define BlendableLocation Before_Tonemapping
#define BlendableLocation Translucency_After_DoF
#define BlendableLocation SSR_Input
#define BlendableLocation Before_Bloom
#define BlendableLocation Tonemapper
#define BlendableLocation After_Tonemapping
```

### OutputAlpha
```hlsl
#define OutputAlpha True/False/1/0
```

### BlendablePriority
```hlsl
#define BlendablePriority scalar_integer
```

### IsBlendable
```hlsl
#define IsBlendable True/False/1/0
```

### StencilTest
```hlsl
#define StencilTest True/False/1/0
```

### StencilCompare
```hlsl
#define StencilCompare Less
#define StencilCompare Less_Equal
#define StencilCompare Greater
#define StencilCompare Greater_Equal
#define StencilCompare Equal
#define StencilCompare Not_Equal
#define StencilCompare Never
#define StencilCompare Always
```