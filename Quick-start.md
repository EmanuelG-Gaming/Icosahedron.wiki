# Licencing
This engine is licenced under the MIT licence, so you can use this project as usual, if you have a copy of the `LICENCE` file somewhere inside of it.

# Theory
See, in order to convert the source code into an executable, a ***Compiler*** is made specifically for this job. Since Icosahedron is written in a compiled language like C++, it's natural to assume that you need a compiler for it. On Windows and Linux, you can use g++ or even Clang, but you can also use Visual Studio's MSVC if you have Windows. Plus, there are programs that simplify compilation, linking and loading for us, like CMake, and it's something that we'll specifically use for this tutorial.


# For starters

There are 4 steps in doing this: downloading the repository, preparing the dependencies, setting up the project then building it.
There is also the optional troubleshooting step.


## 1) Downloading the Repository
First, if you want to install the repository via the command line, you need Git on all 3 operating system platforms. You can clone the project via the `git clone https://github.com/EmanuelG-Gaming/Icosahedron` command on the terminal, but you can also do that by going to the repository page, then clicking the green code button then downloading as a .zip file.

## 2) Preparing Dependencies

On Windows, you'll need to install CMake from their [official website](https://cmake.org/download/), and the rest of the dependencies are already provided via the `third-party` folder. For OpenGL, you might want to install the graphics drivers (AMD or NVidia) to get the latest version, because Windows' default software renderer only provides OpenGL 1.1, and Icosahedron works on OpenGL versions as early as 3.3.

On Linux/UNIX, dependencies have to be installed via the package manager. The dependencies are, in this case, shared binaries that are required by Icosahedron, and they can be used by other applications, for development purposes:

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

In the build directory, simply type this command:

```
cmake --build .
```

This may take some time, and if no errors have occurred, you'll receive two executables in the build folder, with the names `main` and `examples`.

## 5) Troubleshooting*

This is mostly for Linux.

Checking your OpenGL compactibility version is useful, especially if you've downloaded some older distros like Debian or Slackware. If you have a "gaming" Linux distro, like what's presented to be Pop!_OS, SteamOS or Bazzite, you might have the drivers preinstalled.
 
For detailed information about OpenGL, you'd type `glxinfo | grep OpenGL` on your command line. Also, Icosahedron lets you check the OpenGL version out of the box, but only if you've actually built and ran the code.


Rarely, and it happens, but you might not have got those drivers preinstalled, like what happened when I used Debian in a virtual machine. To fix this, I typed `sudo apt install libgl1-mesa-dev` to install the shared OpenGL MESA driver for AMD.

If you have any issues that are not present in this section, feel free to submit them on this repo, and you might have the chance to get their solutions present **here**.


# Your very first app
Here comes the actual coding. This time, for starters, let's use the main part of the engine, except the extensions, that we'll get later to. After that, you'd create a class that inherits from `ic::Application`, while optionally overriding methods such as `init()`, `load()` or `update()`. Then, you'd add the main function, while checking if the application was sucessfully created, and then you'd start the app.

In the [home](https://github.com/EmanuelG-Gaming/Icosahedron/wiki) page, we've talked about an overview of Icosahedron, where there is the source code for a similar application shown above, but I think you understand that.

In the next chapter, I'm gonna show you a more complicated example.