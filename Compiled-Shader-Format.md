This page documents the binary format of the compiled shaders that are output by the `vslc` tool.

The output shader files (by default ending in `.vbc` for "Vega ByteCode") are binary files that act as a combination of reflection data and compiled SPIR-V bytecode that can be directly fed into Vulkan. The overall structure of the file is reflection information at the beginning, with raw SPIR-V bytecode at the end. This is split into three sections: Header, Reflection, Bytecode.

Unless otherwise noted, the shader stages appear in the following order in the file: `vert`, `tesc`, `tese`, `geom`, `frag`.

## Header

The header is fixed-size, and contains the information required to parse and understand the rest of the file.

|Offset|Type|Value|Description|
|:----:|:--:|:---:|:----------|
|0|`u8[3]`|Magic Number|The ascii characters "VBC" identifying the file type|
|3|`u8`|Version|The file format version, currently always `1`|
|4|`u8`|Shader Type|The pipeline type of the shader, currently always `1` for graphics|
|5|`u16[5]`|Bytecode Sizes|The number of 4-byte instructions in each stage, zero denotes that the stage was not present in the shader|
|25|`u16[5]`|Binding Table Sizes|The size of the binding tables for the binding types, in the order: samplers, images, buffers, rotexels, rwtexels.|

Total header size: **45 bytes**