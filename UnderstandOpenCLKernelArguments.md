# Description of the behaviour of OpenCL kernel argument types


##  Mapping OpenCL C types to JavaCL 

Here are the different kinds of values accepted as kernel arguments in [CLKernel.setArgs](https://nativelibs4java.sourceforge.net/sites/javacl/apidocs/com/nativelibs4java/opencl/CLKernel.html#setArgs(java.lang.Object...))

###  Scalar data types 

|| *[OpenCL C type](https://www.khronos.org/registry/cl/sdk/1.0/docs/man/xhtml/scalarDataTypes.html)* || *JavaCL type* ||
|| int/uint || int ||
|| long/ulong || long ||
|| short/ushort || short ||
|| char/uchar || byte ||
|| float || float ||
|| double || double ||
|| size_t, ptrdiff_t, intptr_t, uintptr_t || [NativeSize](https://jnaerator.sourceforge.net/sites/jnaerator-runtime/apidocs/com/ochafik/lang/jnaerator/runtime/NativeSize.html) ||

###  Vector data types 
|| * [OpenCL C type](https://www.khronos.org/registry/cl/sdk/1.0/docs/man/xhtml/vectorDataTypes.html)* || *JavaCL type* ||
|| int2, int3, int4, int8... || int`[]` ||

###  Array/Buffer types (including arrays of vector types) 

Please also read [ReadFromAndWriteToBuffersAndImages].

|| *OpenCL C type* || *JavaCL type* ||
|| __global int`*`<br/>__global uint`*`<br/>__global int2`*`<br/>... || [CLBuffer<Integer>](https://nativelibs4java.sourceforge.net/sites/javacl/apidocs/com/nativelibs4java/opencl/CLBuffer.html) ||
|| __global long`*` || [CLBuffer<Long>](https://nativelibs4java.sourceforge.net/sites/javacl/apidocs/com/nativelibs4java/opencl/CLBuffer.html)  ||
|| __global short`*` || [CLBuffer<Short>](https://nativelibs4java.sourceforge.net/sites/javacl/apidocs/com/nativelibs4java/opencl/CLBuffer.html)  ||
|| __global char`*` || [CLBuffer<Byte>](https://nativelibs4java.sourceforge.net/sites/javacl/apidocs/com/nativelibs4java/opencl/CLBuffer.html)  ||
|| __global float`*` || [CLBuffer<Float>](https://nativelibs4java.sourceforge.net/sites/javacl/apidocs/com/nativelibs4java/opencl/CLBuffer.html)  ||
|| __global double`*` || [CLBuffer<Double>](https://nativelibs4java.sourceforge.net/sites/javacl/apidocs/com/nativelibs4java/opencl/CLBuffer.html)  ||

###  Image-related types 

Please also read [ReadFromAndWriteToBuffersAndImages].

|| *OpenCL C type* || *JavaCL type* ||
|| [sampler_t] || [https://nativelibs4java.sourceforge.net/sites/javacl/apidocs/com/nativelibs4java/opencl/CLSampler.html CLSampler](https://www.khronos.org/registry/cl/sdk/1.0/docs/man/xhtml/sampler_t.html) ||
|| image2d_t || [CLImage2D](https://nativelibs4java.sourceforge.net/sites/javacl/apidocs/com/nativelibs4java/opencl/CLImage2D.html) ||
|| image3d_t || [CLImage3D](https://nativelibs4java.sourceforge.net/sites/javacl/apidocs/com/nativelibs4java/opencl/CLImage3D.html) ||

###  Local Arguments 

Their memory storage is shared by all the work items in the same work group

|| *OpenCL C type* || *JavaCL type* ||
|| local int`*` || [LocalSize](https://nativelibs4java.sourceforge.net/sites/javacl/apidocs/com/nativelibs4java/opencl/CLKernel.LocalSize.html) : Mere indication of the size of a local argument ||
