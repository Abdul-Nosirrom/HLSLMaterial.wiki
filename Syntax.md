# Input Specification
## Regular Parameters
### META-TAGS

## Unique Parameters

### PARTICLES
Dynamic Material Parameters for particle systems can be setup as follows:

`
[Particles(Index, (RedChannelName, GreenChannelName, BlueChannelName, AlphaChannelName))]
float4 ParticleParameters;
`

* **Index**: Specifices the parameter index
* **ChannelNames**: Optionally specify the names of some or all the channels

### PARAMETER COLLECTIONS
For all MPCs set in the HLSLShader asset, it's parameters can be accessed as follows:

`
[ParameterCollection(ParamName)]
float ScalarParamCollection;
`
`
[ParameterCollection(ParamName)]
float4 VectorParamCollection;
`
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

