# Shader Stages
There are 3 "shader stages" that are accessible. Vertex, Normals, Pixels. Normals is split up from the pixel shader function due to the way custom HLSL nodes work, requiring the expression chain thats wired into the Normals material properties to be seperate, as parts of the rest of the material properties that the Pixel function plugs into it depends on the normals expressions being calculated.

## Structs
For inputs, they're specified by first letting the HLSL Generator know what the struct name for a given stages inputs/outputs is, then its declaration:
```hlsl
#pragma vsin vertex_input_struct_name

#pragma nin normals_input_struct_name

#pragma psin pixel_input_struct_name
#pragma psout pixel_output_struct_name
```
The Vertex/Normal stages dont have an output struct. This is because theres only one material pin their outputs can be plugged into [WPO/Normal] so its done directly from the function return value. In the case of WPO, there were issues when the additionalOutput of a custom HLSL node was plugged into it.
## Functions
Each "shader stage" expects a function to be declared for it, this is done as follows:
```hlsl
#pragma vert vertex_function_name
#pragma norm normal_function_name
#pragma fragment pixel_function_name
```
Depending on the shader stage, the function signature can differ. Below listed are all the possibilities that are supported.

# Vertex Shader
## Input Struct
```hlsl
#pragma vertin VertexInputStruct

struct VertexInputStruct
{
// Params
};
```

## Function
The output of this function gets plugged into WPO. Supported function signatures for vertex function are:
```hlsl
float3 VertexFunctionName(FMaterialVertexParameters Parameters, VertexInputStructInput);
float3 VertexFunctionName(VertexInputStructInput);
```
# Normals Shader
## Input Struct
```hlsl
#pragma nin NormalsInputStruct

struct NormalsInputStruct
{
// Params
};
```

## Function
The output of this function gets plugged into Normals. Supported function signatures for normals function are:
```hlsl
float3 NormalsFunctionName(FMaterialPixelParameters Parameters, NormalsInputStruct Input);
float3 NormalsFunctionName(NormalsInputStruct Input);
```
# Pixel Shader
## Input Struct
```hlsl
#pragma psin PixelInputStruct

struct PixelInputStruct
{
// Params
};
```

## Output Struct
```hlsl
#pragma psout PixelOutputStruct

struct PixelOutputStruct
{
// Outputs
};
```
## Function
The function must return void, depending on the semantics specified in the output struct, thats what gets plugged in through the custom HLSL nodes additional outputs. Supported function signatures for pixel function are:
```hlsl
void PixelFunctionName(FMaterialPixelParameters Parameters, PixelInputStruct Input, out PixelOutputStruct output);
void PixelFunctionName(PixelInputStruct Input, out PixelOutputStruct output);
```