This page provides information on how to build the MGL library on an Apple Silicon MacOS, specifically Ventura 13.4.

# Dependencies

* CMake
* Xcode

* Details

## Retrieve The Source

Use git to retrieve the source code.

`````
git clone 
`````

## Build External Dependencies

This is done through a script in the **external** folder. The patched _glfw_ library is already in this folder and is not cloned from anywhere. The _SPIRV_ headers and tools will be cloned as well as the _glslang_ libraries.

`````
cd external
./clone_external.sh
./build_external.sh
./install_external.sh
`````

## Build MGL