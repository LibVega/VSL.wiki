This page documents the binary format of the compiled shaders that are output by the `vslc` tool.

The output shader files (by default ending in `.vbc` for "Vega ByteCode") are binary files that act as a combination of reflection data and compiled SPIR-V bytecode that can be directly fed into Vulkan. The overall structure of the file is reflection information at the beginning, with raw SPIR-V bytecode at the end. This is split into three sections: Header, Reflection, Bytecode.

Unless otherwise noted, the shader stages appear in the following order in the file: `vert`, `tesc`, `tese`, `geom`, `frag`.

The compiled shader files will be in native endian format, but since the tool currently only compiles for x86_64, the files will be little endian.

## Header

The header is fixed-size, and contains the information required to parse and understand the rest of the file.

|Offset|Type|Value|Description|
|:----:|:--:|:---:|:----------|
|0|`u8[3]`|Magic Number|The ascii characters "VBC" identifying the file type|
|3|`u8`|Version|The file format version, currently always `1`|
|4|`u8`|Shader Type|The pipeline type of the shader, currently always `1` for graphics|
|5|`u16[5]`|Bytecode Sizes|The number of 4-byte instructions in each stage, zero denotes that the stage was not present in the shader|
|15|`u16[5]`|Binding Table Sizes|The size of the binding tables for the binding types, in the order: samplers, images, buffers, rotexels, rwtexels.|

Total header size: **25 bytes**

## Reflection

Next is the reflection data, which is split into a series of variable-size sections describing the external interface to the shader. This section starts immediately after the end of the header.

### Vertex Inputs

This section describes the vertex attributes that the shader requires as input. It begins with a `u32`, which gives the number of vertex attributes present. It is immediately followed by a tightly packed list of vertex attribute descriptions, which takes the following format:

|Offset|Type|Value|Description|
|:----:|:--:|:---:|:----------|
|0|`u8`|Location|The binding location as an attribute index|
|1|`u8`|Base Type|The binding base type, as described in [[Reflection Info]]|
|2|`u8[2]`|Type Dimensions|The dimensions of the type, as described in [[Reflection Info]]|
|4|`u8`|Array Size|The array size, if the attribute is an array, otherwise `1`|
|5|`u8[3]`|Padding|Currently unused padding values, which are reserved|

### Fragment Outputs

This section describes the fragment output variables that will write to renderer attachments. Its layout is identical to the Vertex Inputs section, including the format of the descriptions. For the descriptions, the location gives the attachment index of the output variable, and the output variables will never be arrays or matrices (dim[1] == 1 always).

### Bindings

The next section describes the binding variables present in the shader. Each binding is bound to a specific index in the range [0, 32), and is accessed through a binding lookup table to allow the bind-once paradigm used by Vega. Similar to the vertex/fragment sections, this section starts with a `u32` giving the number of bindings present, and is then followed by tightly-packed binding descriptions. All binding descriptions are 8 bytes, but have different internal layouts depending on the specific binding type (acting like a union of sorts).

**Buffer Types** - Including `ROBuffer` and `RWBuffer`
|Offset|Type|Value|Description|
|:----:|:--:|:---:|:----------|
|0|`u8`|Slot|The binding slot of the binding (in [0, 32))|
|1|`u8`|Base Type|The base type of the binding, as described in [[Reflection Info]]|
|2|`u16`|Stage Mask|The mask of stages in which this binding is accessed|
|4|`u16`|Buffer Size|The size of the buffer element type, in bytes|
|6|`u8[2]`|Padding|Unused but reserved padding space|

**Texel Types** - Including `Sampler`, `Image`, `ROTexels`, and `RWTexels`
|Offset|Type|Value|Description|
|:----:|:--:|:---:|:----------|
|0|`u8`|Slot|The binding slot of the binding (in [0, 32))|
|1|`u8`|Base Type|The base type of the binding, as described in [[Reflection Info]]|
|2|`u16`|Stage Mask|The mask of stages in which this binding is accessed|
|4|`u8`|Dimensions|The dimensions of the texel type|
|5|`u8`|Texel Type|The base type of the texel format|
|6|`u8`|Texel Size|The size of each texel component, in bytes|
|7|`u8`|Texel Components|The number of components in each texel, will be one of `1`, `2`, or `4`|

A description of the image dimension values and texel types can be found in [[Reflection Info]].