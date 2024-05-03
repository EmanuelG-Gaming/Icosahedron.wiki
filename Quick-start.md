# Licencing
This engine is licenced under the MIT licence, so you can use this project as usual, if you have a copy of the `LICENCE` file somewhere inside of it.

# Library structure
The following table's contents may be prone to change:

| Directory name | Description |
| --- | --- |
| graphics | For things graphics-related. Also contains a FreeType 2 wrapper that is made to render text to a `TextAtlas`. |
| graphics/gl | OpenGL wrappers. |
| input | Contains controllers for input devices such as your keyboard or your mouse. These are added and handled via `InputHandler`. |
| audio | Audio-type abstractions. Currently supports music that plays across the entire scene. |
| math | Header-only definitions to mathematical objects and functions. |
| math/geom | Same thing, but for geometrical concepts such as the vector, or the axis-aligned rectangle. |
| scene | Contains both 2D and 3D elements of an usual scene. |
| scene/controllers | Preset controllers for scene objects, such as the `Camera3D`. |
| util | Utilities, like the `GeometryGenerator`. |
| assets | Asset loaders. |

The rest of the files that may not belong to the folders mentioned above are `Application` and `Renderer`.

- `Application` is the starting point for an usual application made with Icosahedron;
- `Core` contains include paths to almost all the headers of this library;
- `Renderer` has functions for rendering geometry;
- `Global` provides entry for global-scope variables, like the window size via `IC_WINDOW_WIDTH` and `IC_WINDOW_HEIGHT`.

# For starters

There are 4 steps in doing this: downloading the repository, preparing the dependencies, setting up the project then building it.
There is also the optional troubleshooting step.


## 1) Downloading the Repository
First, if you want to install the repository via the command line, you need Git on all 3 operating system platforms. You can clone the project via the `git clone https://github.com/EmanuelG-Gaming/Icosahedron` command on the terminal, but you can also do that by going to the repository page, then clicking the green code button then downloading as a .zip file.

## 2) Preparing Dependencies

On Windows, you'll need to install CMake from their [official website](https://cmake.org/download/), and the rest of the dependencies are already provided via the `third-party` folder. For OpenGL, you might want to install the graphics drivers (AMD or NVidia) to get the latest version, because Windows' default software renderer only provides OpenGL 1.1, yet Icosahedron works on OpenGL versions as early as 3.3.

On Linux/UNIX, dependencies have to be installed via the package manager. OpenGL is not provided by the kernel, meaning that you have to install the graphics drivers yourself in order to get the latest version of OpenGL, but some distributions may provide graphics drivers out of the box.

Below are the commands necessary for downloading the shared binaries required by Icosahedron: (I haven't found a way to do something similar to Windows, where dependencies are already provided via the aforementioned `third-party` folder)

For Arch-distributions:
```
sudo pacman -S sdl2 sdl2_image
sudo pacman -S freetype2
```

For Debian-distributions:
```
sudo apt install libsdl2-dev libsdl2-image-dev
sudo apt install libfreetype6-dev
```

For RHEL (dnf)-distributions:
```
sudo dnf install SDL2-devel SDL2_image-devel
sudo dnf install freetype-devel
```

## 3) Setting up the Project

On the terminal, go to your project's directory and make a build folder that we'll later use to set up the toolchain and build cache:

```
cd Icosahedron
mkdir build
cd build
cmake ..
```

## 4) Building the Project

In the build folder, simply type this command:

```
cmake --build .
```

This may take some time, and if no errors have occurred, you'll receive two executables in the build folder, with the names `main` and `examples`.

## 5) Troubleshooting*

On Linux, checking your OpenGL compactibility version is useful, especially if you've downloaded some older distros like Debian. To do this, along with receiving some other information, type `glxinfo | grep OpenGL`.




## On Windows

Note: Dependencies are already provided and can be extended through the `third-party` folder.

### Visual studio code (VScode):

- Download the C/C++ extension on [their website](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools), and CMake  tools might come in handy;
- Install MingW with CMake;
- Clone this repository;
- Open Visual Studio Code;
- Write some code or use an example;
- Build the project;
- Run it.

### Via the Console

Note: Quite similar to what you'd do on Linux, although with small modifications on how you'd install CMake. Anyways, you can install it from their [official website](https://cmake.org/download/).

Open your command prompt, like `CMD` or `PowerShell` and type the following commands:

```
git clone https://github.com/EmanuelG-Gaming/Icoshedron
cd Icosahedron
```


## On Linux:
Note: Some libraries like SoLoud and GLAD are already ready for linkage, but the other libraries have to be installed through the package manager. We will use development (shared) packages for Debian and RHEL distros.

To get started, run the following commands in the command prompt to install the dependencies:

### For Arch-distributions:
```
sudo pacman -S cmake g++
sudo pacman -S sdl2
sudo pacman -S sdl2_image
sudo pacman -S freetype2
```

### For Debian-distributions:
```
sudo apt install cmake g++
sudo apt install libsdl2-dev
sudo apt install libsdl2-image-dev
sudo apt install libfreetype6-dev
```
### For RHEL (dnf)-distributions:
```
sudo dnf install cmake g++
sudo dnf install SDL2-devel
sudo dnf install SDL2_image-devel
sudo dnf install freetype-devel
```

If you haven't got OpenGL installed, especially on ( virtual machine? ) Debian, do so by typing this command to install the MESA OGL driver:

```
sudo apt install libgl1-mesa-dev
```

To check if you have installed the OpenGL driver, along with supported extensions, run this command:

```
glxinfo | grep OpenGL
```


### The actual building:
Clone this repository by clicking the green button above the engine's file system or by typing the following command:
```
git clone https://github.com/EmanuelG-Gaming/Icoshedron
```

Then, move into the directory and create a folder named "build" in the root directory of the project:
```
cd Icosahedron
mkdir build
```

To get the configuration files, go to the build folder and execute:
```
cd build
cmake ..
```

To compile the executable files, do:
```
cmake --build .
```

There are two executables being created.




### Note:

If you've managed to build this project successfully, you may see a `build` folder with executables named `examples` and `main`.
On Windows, you can run `./build/main.exe` or `./build/examples.exe` to start your application.
On Linux, you can do `./build/main` or `./build/examples` on the project's directory to start your application.

# Your very first app
Here comes the actual coding. This time, for starters, let's use the main part of the engine, except the extensions, that we'll get later to. After that, you'd create a class that inherits from `ic::Application`, while optionally overriding methods such as `init()`, `load()` or `update()`. Then, you'd add the main function, while checking if the application was sucessfully created, and then you'd start the app.

In the [home](https://github.com/EmanuelG-Gaming/Icosahedron/wiki) page, we've talked about an overview of Icosahedron, where there is the source code for a similar application shown above, but I think you understand that.

In the next chapter, I'm gonna show you a more complicated example.