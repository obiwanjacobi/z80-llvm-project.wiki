This guide assumes the entire llvm-project source tree is local on your file system.
All paths will be referenced from the llvm-project root path.
I am using `mybackend` as a placeholder for the name of the backend you're trying to add.

Each backend has its own folder at:
`llvm-project/llvm/lib/target/mybackend`

and that new target folder has to be registered in the `LLVMBuild.txt` file in the `llvm-project/llvm/lib/target` folder:
```
[common]
subdirectories =
  ... ; other backends
  mybackend

```
That way the build system knows about the new target folder and will include it in the build.
TODO: Add minimum files in target folder

Use the `-DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD=mybackend` flag on the cmake run to create the build files for your target.
A complete command line would look something like this (executed from `llvm-project/build`):
```
cmake -G "Unix Makefiles" -DLLVM_TARGETS_TO_BUILD=X86 -DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD=mybackend ../llvm
```
See Also: https://llvm.org/docs/CMake.html

Each target is tightly coupled into the rest of the LLVM code. The Triple class is the center point of this. We need to change the Triple.h and Triple.cpp to add our new backend into the LLVM code.

The Triple.h file is located at `llvm-project/llvm/include/llvm/ADT`. Here you add an new entry to the `ArchType` enum:
```cpp
class Triple {
public:
  enum ArchType {
    UnknownArch,

    ... // other targets

    mybackend,
    LastArchType = mybackend   // if you add your backend to the end of the enum, 
                               // be sure to change the 'LastArchType' as well.
```

The Triple.cpp file is located at `llvm-project/llvm/lib/support`. There are several methods that `switch` on the value of the `ArchType` enum that need to be extended with a `case` for the new `mybackend`. Visit these functions (at time of writing):
* getArchTypeName
* getArchTypePrefix
* getArchTypeForLLVMName
* parseArch
* getDefaultFormat
* getArchPointerBitWidth
* get32BitArchVariant
* get64BitArchVariant

