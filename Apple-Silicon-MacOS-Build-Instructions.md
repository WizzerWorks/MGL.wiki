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

> [!NOTE]
> If you see the following message while running build_external.sh
>
> -- Google Mock was not found - tests based on that will not build
> CMake Error at CMakeLists.txt:300 (message):
>   ENABLE_OPT set but SPIR-V tools not found.  Please run
>   update_glslang_sources.py, set the ALLOW_EXTERNAL_SPIRV_TOOLS option to use
>   a local install of SPIRV-Tools, or set ENABLE_OPT=0.
>
> Then run './external/glslang/update_glslang_sources.py' and rebuild.

## Build MGL

An Xcode project, **MGL.xcodeproj**, is provided to build the MGL components.

Open the xcodeproj and build any of:

* **MGL**: produces libMGL.dylib
* **GLFW**: produces libMGL.dylib and a patched GLFW that uses MGL, libGLFW.dylib
* **test_mgl_glfw**: runs the tests

> [!NOTE]
> Use the Xcode "**Product->Scheme**" menu to select one of the above three targets, activating it as the current build.

> [!NOTE]
> The build artifacts will be placed in the _$HOME/Library/Developer/Xcode/DerivedData_ directory. For example, the libMGL.dylib
> dynamic library might be found in _$HOME/Library/Developer/Xcode/DerivedData/MGL-dyyyehfhaopfgwexwfammefnalop/Build/Products/Debug/_
>
> Use the Xcode menu "**Product->Show Build Folder in Finder**" to open this directory to locate the libMGL.dylib library.