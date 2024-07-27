# Syntax
An output struct is only declared for the PixelFunction. The structure of the output struct is as follows:
```hlsl
// Declare the name of the output struct
#pragma psout pixel_output_struct

struct pixel_output_struct
{
    Type Name : SEMANTIC;
};
```
Where **SEMANTIC** specifies what this output gets plugged into. Below are all the currently supported output semantics

# Supported Outputs
```hlsl
struct pixel_output_struct
{
    float3 Color           : BASECOLOR;
    float Metallic         : METALLIC;
    float Specular         : SPECULAR;
    float Roughness        : ROUGHNESS;
    float Anisotropy       : ANISOTROPY;
    float3 Emissive        : EMISSIVE;
    float Opacity          : OPACITY;
    float OpacityMask      : OPACITYMASK;
    float3 Tangent         : TANGENT;
    float3 Subsurface      : SUBSURFACE;
    float3 Refraction      : REFRACTION;
    float PixelDepthOffset : PIXELDEPTHOFFSET;
};
```