# Pages
1) [This page itself](https://github.com/EmanuelG-Gaming/Icosahedron/wiki/Home)
2) [Quick start](https://github.com/EmanuelG-Gaming/Icosahedron/wiki/Quick-start)
3) [Example](https://github.com/EmanuelG-Gaming/Icosahedron/wiki/Example)

4) **Sokoban example**
- [Part 1 - Rendering the map](https://github.com/EmanuelG-Gaming/Icosahedron/wiki/Sokoban-example-(Part-1)-%E2%80%90-Rendering-the-map)
- [Part 2 - Player controls](https://github.com/EmanuelG-Gaming/Icosahedron/wiki/Sokoban-example-(Part-2)-%E2%80%90-Player-controls)
- [Part 3 - Polishing and Levels](https://github.com/EmanuelG-Gaming/Icosahedron/wiki/Sokoban-Example-(Part-3)-%E2%80%90-Polishing-and-Levels)


# Icosahedron
What is it? An icosahedron is a solid with twenty faces, but here it is also a game engine. You can compile a project made using this library via gcc on VSCode, but I don't know if you can do the same on Visual Code. Anyways, this was created mainly to help Emanuel G make applications faster.

# How do you use it?
1) Include the headers, in this case, `Application.h` and `Colors.h`;
2) Inherit an `ic::Application` instance, naming it in the process;
3) Write program logic, like updating, handling events, or ultimately, disposing the app when no longer needed;
4) Have an instance of the engine somewhere inside a function (commonly the main loop);
5) Call the application's `construct` function, specifying both the width and height in physical pixels;
6) Call the `start` method, pretty self-explanatory.

```
/* A prime example: Displays a blue window on startup. */
#include <Icosahedron/Application.h>
#include <Icosahedron/graphics/Colors.h>

class FirstProject : public ic::Application {
    public:
        bool init() override {
            // Use this to set up window settings, although this can also be done in the constructor
            displayName = "Example window";

            return true;
        }
        
        bool load() override {
            // This function is called after init() and after setting up the window

            return true;
        }

        void window_size_changed(int w, int h) override {
            // Called when the window is resized, and also if it is changed to fullscreen mode
            
        }

        bool handle_event(ic::Event event, float dt) override { 
            // Called when events are retrieved and polled 

            return true;
        }

        bool update(float dt) override {
            // This is called once every frame
        
            clear_color(ic::Colors::blue);
            return true; 
        }

        void dispose() override {
            // Occurs when the application has to close

        }
};

// A simpler main function declaration.
// You can use int argc and char *argv[] as parameters, though.
int main() {
    FirstProject application;

    // Constructs a window that is 640 pixels wide and 480 pixels tall
    if (application.construct(640, 480)) {
        application.start();
    }

    return 0;
}
```