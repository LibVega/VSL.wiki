This page documents the binary format of the compiled shaders that are output by the `vslc` tool.

The output shader files (by default ending in `.vbc` for "Vega ByteCode") are binary files that act as a combination of reflection data and compiled SPIR-V bytecode that can be directly fed into Vulkan. The overall structure of the file is reflection information at the beginning, with raw SPIR-V bytecode at the end. This is split into three sections: Header, Reflection, Bytecode.

## Header

The header is fixed-size, and contains the information required to parse and understand the rest of the file.