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

# Building the code
For some, this can be pretty straightforward, but here it is:

(Assuming you've got OpenGL >= 3.0 support on your computer)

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

## On Linux:
Note: Some libraries like SoLoud and GLAD are already ready for linkage, but the other libraries have to be installed through the package manager. We will use development (shared) packages for Debian distros.

To get started, run the following commands to install the dependencies:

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

Then, create a folder named "build" in the root directory of the project:
```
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