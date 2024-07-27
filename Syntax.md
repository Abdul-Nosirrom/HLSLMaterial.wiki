# Input Specification
## Regular Parameters
### META-TAGS
**Note**: SortPriority is automatically set based on the order of parameter declarations

* Group: Declares the category name for a given parameter:
```hlsl
[Group(GroupName)]
float SomeParam;
```
* Channels: Specifies the channel names for float2/3/4 parameters
```hlsl
[Channels((RedChannelName, GreenChannelName, BlueChannelName, AlphaChannelName))]
float4 SomeVectorParam;
```
* Range: Specifies the range of a scalar parameter
```hlsl
[Range(Min, Max)]
float SomeParam;
```
* PrimitiveData: Specifies that the parameter is a CustomPrimitiveData, and takes in an primitive data index
```hlsl
[PrimitiveData(Index)]
float/2/3/4 SomeScalarParam;
```
* SamplerType: Specifies the sampler type for a texture object parameter
```hlsl
[SamplerType(Type)]
Texture2D SomeTextureParam;
```
> * _Color_: SAMPLERTYPE_Color
> * _Grayscale_: SAMPLERTYPE_Grayscale
> * _Alpha_: SAMPLERTYPE_Alpha
> * _Normal_: SAMPLERTYPE_Normal
> * _Masks_: SAMPLERTYPE_Masks
> * _Linear_Color_: SAMPLERTYPE_LinearColor
> * _Linear_Grayscale_: SAMPLERTYPE_LinearGrayscale
## Unique Parameters

### PARTICLES
Dynamic Material Parameters for particle systems can be setup as follows:

```hlsl
[Particles(Index, (RedChannelName, GreenChannelName, BlueChannelName, AlphaChannelName))]
float4 ParticleParameters;
```

* **Index**: Specifices the parameter index
* **ChannelNames**: Optionally specify the names of some or all the channels

### PARAMETER COLLECTIONS
For all MPCs set in the HLSLShader asset, it's parameters can be accessed as follows:

```hlsl
[ParameterCollection(ParamName)]
float ScalarParamCollection;
[ParameterCollection(ParamName)]
float4 VectorParamCollection;
```
* **ParamName**: Name of a parameter that exists on one of the MPCs specified in the HLSLShader asset

This will create a CollectionsParameter expression in the material graph, then based on the ParamName metatag, it'll search all MPCs in the HLSLShader asset to find one which contains the given parameter.

# Output Specificaton
## Output Semantics
### VERTEX STAGE
- WPO
### NORMAL STAGE
- NORMAL
### PIXEL STAGE
- EMISSIVE

