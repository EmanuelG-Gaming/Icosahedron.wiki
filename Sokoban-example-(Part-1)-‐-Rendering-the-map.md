# Prologue

In the previous page, we've covered some of the basics in game development. This time, however, we can apply what we've learned, and make a game ourselves, kinda.

The game that we'll cover is called Sokoban. Its name comes from the words "Warehouse keeper", in Japanese, and its objective is to push boxes towards desired locations, called "storage locations", as a warehouse worker. Most of the levels are puzzling, because some rooms are narrow, yet contain useful passages that can further help the player.

The scene is organized in a tiled formation, meaning that objects are rendered as square sprites in a rectangular level. An array can be used to discretely and contigously store data about each tile's index in memory. Oftentimes, 2D arrays are used, but you can always convert them into one-dimensional tables, and access them via the function `index(x, y) = y * WIDTH + x`, where `WIDTH` is the width of the map, and `x` and `y` are the integer coordinates of the desired point.

With that being said, let's look at the source code:
```
#include <Icosahedron/Application.h>
#include <Icosahedron/util/GeometryGenerator.h>

#include <Icosahedron/graphics/gl/Texture.h>
#include <Icosahedron/graphics/gl/Shader.h>
#include <Icosahedron/graphics/Colors.h>

#include <Icosahedron/scene/2d/Mesh2D.h>
#include <Icosahedron/scene/2d/Camera2D.h>

#include <Icosahedron/assets/loaders/ShaderLoader.h>
#include <Icosahedron/assets/loaders/TextureLoader.h>


const std::size_t WIDTH = 10, HEIGHT = 10;

class SokobanDemo : public ic::Application {
    ic::Mesh2D tiledMesh;

    ic::Texture texture;
    ic::Camera2D camera;

    ic::Shader shader;
    float time;

    public:
        bool init() override {
            displayName = "Sokoban demo";
            
            return true;
        }
        
        bool load() override {
            // Mesh
            tiledMesh = ic::GeometryGenerator::get().generate_rectangle_mesh(0.5f, 0.5f);

            shader = ic::ShaderLoader::get().load(shaders.meshShaderVertex2D, shaders.meshShaderFrag2D);
            texture = ic::TextureLoader::get().load_png("resources/textures/wood.png");
            
            camera = ic::Camera2D();
            camera.scale = 0.5f;
            
            time = 0.0f;

            return true;
        }

        void window_size_changed(int w, int h) override {
            camera.width = w;
            camera.height = h;
        }

        bool handle_event(ic::Event event, float dt) override { 
            return true;
        }
    
        bool update(float dt) override {
            time += dt;

            clear_color(ic::Colors::blue);
            
            shader.use();
            camera.use(shader);


            // Draws textured tiles
            texture.use();
            for (int y = 0; y < HEIGHT; y++) {
                for (int x = 0; x < WIDTH; x++) {
                    ic::Mat4x4 translation = ic::Mat4x4().set_translation<2>({ (float) x, (float) y });

                    tiledMesh.set_transformation(translation);
                    tiledMesh.draw(shader);
                }
            }
            
            return true; 
        }

        void dispose() {
            shader.clear();
            texture.dispose();
            tiledMesh.dispose();
        }
};
```

As you can see, we're instantiating a mesh once, then rendering it multiple times, with different matrix transformations. Each tile is rendered using a draw call, and behind the scenes, Icosahedron calls `glDrawElements` for each mesh draw call. The problem is, as the number of tiles increases, the amount of draw calls that have to be sent to the GPU also increases, and the graphics API has to make preparations before doing so (matrices, textures, uniforms, etc). If you have a lot of draw calls, they can, as a whole, cause an overhead for the CPU, and this is the case for our application, except we don't really see this effect for small numbers of tiles, and this depends on the geometry of each tile.

The solution is to use a `Batch` that works by grouping each tile under one VAO (vertex array object), meaning that the program really has to execute only one draw call for the map. This *does* limit the amount of uniforms that we can use, because they are variables that are constant between each draw call, yet can be changed over time.

Before we start optimizing, let's do a benchmark. The `windowing/FPS.cpp` example calculates the amount of frames per second of an app. Modifying this to account for our tile rendering, we get these results, on my laptop, with VSync off:

```
Separate meshes method:
10x10 map: 1905 FPS
50x50 map: 290 FPS
100x100 map: 83 FPS
200x200 map: 22 FPS
500x500 map: 3-4 FPS
1000x1000 map: 1 FPS
```

```
Batch method:
10x10 map: 1960 FPS
50x50 map: 352 FPS
100x100 map: 105 FPS
200x200 map: 27 FPS
500x500 map: 5 FPS
1000x1000 map: 1-2 FPS
```

As you can see, the batch method's performance is barely above the mesh method's, but for small maps, this is relatively okay. Note that we could also cull entire tiles that are not being rendered on the viewport, but anyways.


# Managing multiple textures
In a tiled level, there are not just tiles that have the same texture, there could be multiple textures that are used at the same time. Because we've constrained the map to be rendered with only one draw call, it is not possible to use a single texture made for multiple tiles, or is it?

Apparently, it is. If you've looked at older games' source code, you'd see something called the "texture atlas", which is a large image that contains many smaller entries. We still use one texture for the map, but we assign different sampling coordinates for each image.

Okay, so how do you make one of these? You can draw one of these by hand, but you can also use Icosahedron's packer that automatically groups said images into an atlas:

```
#include <Icosahedron/Application.h>
#include <Icosahedron/util/GeometryGenerator.h>

#include <Icosahedron/graphics/gl/Texture.h>
#include <Icosahedron/graphics/gl/Shader.h>
#include <Icosahedron/graphics/Colors.h>
#include <Icosahedron/graphics/gl/Batch.h>
#include <Icosahedron/graphics/gl/TextureAtlas.h>

#include <Icosahedron/scene/2d/Mesh2D.h>
#include <Icosahedron/scene/2d/Camera2D.h>

#include <Icosahedron/assets/loaders/ShaderLoader.h>
#include <Icosahedron/assets/loaders/TextureLoader.h>

#include <array>

const std::size_t WIDTH = 10, HEIGHT = 10;
const std::size_t AREA = WIDTH * HEIGHT;


class SokobanDemo : public ic::Application {
    ic::Batch tileBatch;
    ic::TextureAtlas tileAtlas;

    ic::Texture texture;
    ic::Camera2D camera;

    ic::Shader shader;
    float time;

    std::array<int, AREA> tileValues;

    
    public:
        bool init() override {
            displayName = "Sokoban demo";
            
            return true;
        }
        
        bool load() override {
            memset(&tileValues, 0, sizeof(tileValues));
            tileValues[0] = 1;
            tileValues[2] = 2;

            tileBatch = ic::Batch(10000, ic::TRIANGLES);
            tileAtlas = ic::TextureAtlas(256, 256);
            tileAtlas.add_entry("wood", "resources/textures/wood.png");
            tileAtlas.add_entry("stone", "resources/textures/stone.png");
            tileAtlas.add_entry("stone-bricks", "resources/textures/stone-bricks.png");
            
            shader = ic::ShaderLoader::get().load(shaders.basicTextureShaderVertex2D, shaders.basicTextureShaderFrag2D);
            
            camera = ic::Camera2D();
            camera.scale = 0.5f;
            
            time = 0.0f;

            return true;
        }

        void window_size_changed(int w, int h) override {
            camera.width = w;
            camera.height = h;
        }

        bool handle_event(ic::Event event, float dt) override { 
            return true;
        }
    
        bool update(float dt) override {
            time += dt;

            clear_color(ic::Colors::blue);
            
            shader.use();
            camera.use(shader);

            tileAtlas.use();
            
            // Draws textured tiles
            for (int y = 0; y < HEIGHT; y++) {
                for (int x = 0; x < WIDTH; x++) {
                    std::string entryName;
                    switch (tileValues[y * WIDTH + x]) {
                        case 0:
                            entryName = "wood";
                            break;
                        case 1:
                            entryName = "stone";
                            break;
                        case 2:
                            entryName = "stone-bricks";
                            break;
                    }

                    renderer.draw_rectangle(tileBatch, tileAtlas.get_entry(entryName), x, y, 0.5f, 0.5f);
                }
            }

            tileBatch.render();

            return true; 
        }

        void dispose() {
            shader.clear();
            tileAtlas.dispose();
            tileBatch.dispose();
        }
};
```

Notice how we access each entry via a string? We also use and index an array, but, it doesn't stop there. We can also add the other elements of the scene, such as the boxes, the walls, or the "storage locations". A storage location is usually below the boxes and is partitioned on the floor, so we can render the player first, then the boxes, then the storage locations, and then the floor/walls, in a very simple "Z ordering".

This usually means having multiple for loops to account for the depth in the scene, like this:

```
// Draws textured tiles
for (int y = 0; y < HEIGHT; y++) {
    for (int x = 0; x < WIDTH; x++) {
        std::string entryName;
        switch (tileValues[y * WIDTH + x]) {
            case 0:
                entryName = "wood";
                break;
            case 1:
                entryName = "stone";
                break;
            case 2:
                entryName = "stone-bricks";
                break;
        }
        renderer.draw_rectangle(tileBatch, tileAtlas.get_entry(entryName), x, y, 0.5f, 0.5f);
    }
}
for (int y = 0; y < HEIGHT; y++) {
    for (int x = 0; x < WIDTH; x++) {
        if (overlays[y * WIDTH + x] == 1) {
            // Partitions
            renderer.draw_rectangle(tileBatch, tileAtlas.get_entry("discontinuous-square"), x, y, 0.5f, 0.5f, ic::Colors::green);
        }
    }
}
for (int y = 0; y < HEIGHT; y++) {
    for (int x = 0; x < WIDTH; x++) {
        if (boxes[y * WIDTH + x] == 1) {
            // Boxes
            renderer.draw_rectangle(tileBatch, tileAtlas.get_entry("box"), x, y, 0.5f, 0.5f);
        }
    }
}

// Player renderer
renderer.draw_rectangle(tileBatch, tileAtlas.get_entry("white"), 2.0f, 1.0f, 0.5f, 0.5f, ic::Colors::yellow);
```

Yielding us this result:


In the next chapter, we're gonna take a look at player controls.


