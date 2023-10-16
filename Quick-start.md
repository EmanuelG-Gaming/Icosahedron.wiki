# Licencing
This engine is licenced under the MIT licence, so you can use this project as usual, if you have a copy of the `LICENCE` file somewhere inside of it.

# Building
Building Icosahedron can be quite different on some platforms. Personally, I use VSCode, so for the build toolchain, I recommend using CMake, and GCC as the compiler. Here's an example that you can add to your main `CMakeLists.txt` file:

```
add_project(example-project)
add_executable(example "src/Example.cpp")

# Libraries
find_package(OpenGL REQUIRED COMPONENTS OpenGL)
find_package(OpenGL)

link_directories(${SDL2_LIBRARIES}
    ${FREETYPE2_LIBRARIES}
)

include_directories(${CMAKE_CURRENT_BINARY_DIR} ${SDL2_INCLUDES}
    ${FREETYPE2_INCLUDES}
)

target_link_libraries(example PUBLIC freetype)
target_include_directories(example PRIVATE ${FREETYPE2_INCLUDES})

target_link_libraries(example PUBLIC Icosahedron)
```

# Your very first app
Here comes the actual coding. For starters, as mentioned before, use the `Core` part of the library. It includes (almost) all the other headers, except the extensions, that we'll get later to. After that, you'd create a class that inherits from `ic::Application`, while optionally overriding methods such as `init()`, `load()` or `update()`. Then, you'd add the main function, while checking if the application was sucessfully created, and then you'd start the app.

In the [home](https://github.com/EmanuelG-Gaming/Icosahedron/wiki) page, we've talked about an overview of Icosahedron, where there is the source code for a similar application shown above, but I think you know that.

In the next chapter, we're gonna show you a more complicated example.