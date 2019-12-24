This guide assumes the entire llvm-project source tree is local on your file system.
All paths will be referenced from the llvm-project root path.
I am using `mybackend` as a placeholder for the name of the backend you're trying to add.

Each backend has its own folder at:
`llvm-project/llvm/target/mybackend`

build files:
CMakeLists.txt
LLVMBuild.txt


llvm/include:
Triple.h

llvm/support:
Triple.cpp