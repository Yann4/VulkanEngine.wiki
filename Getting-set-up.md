**Getting Started**

These instructions are for Windows 10, using Visual Studio 2015, and are shamelessly stolen from [here](https://vulkan-tutorial.com/Development_environment) to allow for that site to go down/change.

**Getting libraries**

1. Go to the [vulkan website](https://vulkan.lunarg.com/signin) then download and install the sdk (This was built on version 1.0.17.0)

2. Download the [GLFW](http://www.glfw.org/download.html) 32-bit windows binaries to create a cross-platform window (This was built on version 3.2) and extract to a folder (Visual Studio 2015/Libraries is what I used (Had to create the "Libraries" subfolder))

3. Download the [GLM](https://github.com/g-truc/glm/releases) .zip for linear algebra and extract to the same libraries folder. (Version 0.9.7.6)

**Setting up visual studio**

1. In `Project Properties`, set the Configuration to `All Configurations`

2. Go to `C/C++ -> General -> Additional Include Directories` and hit Edit.

3. Add in the paths to `Visual Studio 2015\Libraries\glm`, `Visual Studio 2015\Libraries\glfw-32.bin.WIN32\include` and `C:\VulkanSDK\1.0.17.0\Include` then hit ok

4. Go to `Linker -> General -> Additional Library Directories` and hit edit, then add `Visual Studio 2015\Libraries\glfw-3.2.bin.WIN32\lib-vc2015` and `C:\VulkanSDK\1.0.17.0\Bin32`

5. Go to `Linker -> Input -> Additional Dependancies` and edit in `vulkan-1.lib` and `glfw3.lib` on different lines


