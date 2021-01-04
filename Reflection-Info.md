This page describes the various values and extra information associated with the generated shader reflection.

### Shader Base Types

Reflection uses a set of base types that can describe both numeric and opaque handle types. Any time a "base type" or "component type" is referenced in the reflection, it will take one of the following **1-byte** integer values:

|Value|Type|Notes|
|:---:|:--:|:----|
|0|Void|Special type that *will not appear in the reflection*|
|1|Bool|A 32-bit boolean type|
|2|Signed|Signed integer type|
|3|Unsigned|Unsigned integer type|
|4|Float|Floating point type|
|5|Sampler|A sampler type (combined image-sampler in Vulkan terms)|
|6|Image|A read/write image|
|7|Uniform|The uniform type, which *will not appear in the reflection*|
|8|ROBuffer|A read-only structured buffer|
|9|RWBuffer|A read-write structured buffer|
|10|ROTexels|A read-only texel buffer|
|11|RWTexels|A read-write texel buffer|
|12|Input|A subpass input attachment, *will not appear in the reflection*|
|13|Struct|A struct type, *will not appear in the reflection*|

### Image Dimensions

Texel-like objects will have dimensions associated with them. They take the following *1-byte* values:

|Value|Type|Notes|
|:---:|:--:|:----|
|0|Error|Internal value that *will not appear in reflection*|
|1|1D|1-dimensional|
|2|2D|2-dimensional|
|3|3D|3-dimensional|
|4|1D Array|Array of 1-dimensional objects|
|5|2D Array|Array of 2-dimensional objects|
|6|Cube|A cube-map|
|7|Buffer|Special dimension for `ROTexels` and `RWTexels`|

### Numeric Types

Numeric types are associated with a base type (Signed, Unsigned, or Float), a size, and two dimension values. 

The base types are described above.

The size is the component size of the numeric type. Right now, this will always be `4` as numerics of different sizes are not yet supported.

The first dimension value gives the vector size (or matrix rows), and the second dimension gives the matrix columns, or zero. Examples:

|Type|Base Type|Dim[0]|Dim[1]|
|:--:|:-------:|:----:|:----:|
|`float`|Float|1|1|
|`ivec2`|Signed|2|1|
|`float2x4`|Float|4|2|
|`float4x2`|Float|2|4|
|`float4x4`|Float|4|4|

### Image Texels

Some texel-like objects have texel type information associated with them. These texel types are modified numeric types.

**`Sampler`, `ROTexels`, and `Input`**

These only have a texel type associated with them, as they always return 4-component texels. The types can be Signed, Unsigned, or Float.

**`Image` and `RWTexels`**

These have texel base types, as above, but also provide the size of the texel and the number of components. These can be used to find the format type that the binding was specified with, out of the following table:

|Format|Base Type|Type Size|Component Count|
|:----:|:-------:|:-------:|:-------------:|
|`float4`|Float|4|4|
|`float2`|Float|4|2|
|`float`|Float|4|1|
|`int4`|Signed|4|4|
|`int2`|Signed|4|2|
|`int`|Signed|4|1|
|`uint4`|Unsigned|4|4|
|`uint2`|Unsigned|4|2|
|`uint`|Unsigned|4|1|
|`unorm4`|Float|1|4|
|`unorm2`|Float|1|2|
|`unorm`|Float|1|1|