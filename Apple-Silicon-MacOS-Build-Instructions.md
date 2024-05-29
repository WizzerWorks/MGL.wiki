This page provides information on how to build the MGL library on an Apple Silicon MacOS, specifically Ventura 13.4.

# Dependencies

* CMake
* Xcode

# Details

## Retrieve The Source

Use _git_ to retrieve the source code.

`````
git clone https://github.com/WizzerWorks/MGL.git
`````

## Build External Dependencies

This is done through scripts in the **external** folder. The _build_external.sh_ script uses _cmake_ to perform the build.

The patched _glfw_ library is already in this folder and is not cloned from anywhere. The _SPIRV_ headers and tools will be cloned as well as the _glslang_ libraries.

`````
cd external
./clone_external.sh
./build_external.sh
./install_external.sh
`````

## Build MGL

An Xcode project,**MGL.xcodeproj**, is provided to build the MGL components.