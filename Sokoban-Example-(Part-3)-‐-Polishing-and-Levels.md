We've looked at two player movement methods: one that uses the mouse while the other uses the keyboard's WASD/arrow keys. This seems fine, until the player actually moves. He moves instantly and in an abrupt way, which isn't very realistic.

Every animation (including the one that we'll talk about) requires timing, and animations can have keyframes. In our case, the keyframes are at the previous position and the next position, and we'll linearly interpolate between those, in an arbitrary interval of time, that we'll call `MOVE_TIME`.

Let's define a floating-point shown position, a previous position and whether or not the player is moving:

```
ic::Vec2i playerPosition, previousPlayerPosition;
ic::Vec2f shownPlayerPosition;
bool playerMoving = false;
```

Then, inside the `move_by` function, just before setting the `playerPosition`:

```
void move_by(int dx, int dy) {
    //...

    shownPlayerPosition.x() = playerPosition.x();
    shownPlayerPosition.y() = playerPosition.y();
    previousPlayerPosition.x() = playerPosition.x();
    previousPlayerPosition.y() = playerPosition.y();

    playerMoving = true;

    
    playerPosition.x() = nextPosX;
    playerPosition.y() = nextPosY;

    //...
}
```

```
bool update(float dt) override {
    if (playerMoving) {
        time += dt;

        float t = time / MOVE_TIME; // t is the normalised percentage between 0 and 1
        ic::Vec2f floatPos = playerPosition.as<float>();
        shownPlayerPosition = previousPlayerPosition.as<float>().interpolate(floatPos, t);

        if (time >= MOVE_TIME) {
            shownPlayerPosition = floatPos;
            time = 0.0f;
            playerMoving = false;
        }
    }

    camera.position.x() = shownPlayerPosition.x();
    camera.position.y() = shownPlayerPosition.y();

    // Rendering
    // ...

    renderer.draw_rectangle(tileBatch, tileAtlas.get_entry("white"), shownPlayerPosition.x(), shownPlayerPosition.y(), 0.5f, 0.5f, ic::Colors::yellow);
    
    // ...
}
```

This looks better, but to make the movement feel less robotic, we can add a shaping function that takes the `t` value that we've just calculated and returns another number that represents how the action will evolve over time. One such example is the `smoothstep` function that is available in the `Icosahedron/math/Interpolation.h` header. It looks like a sigmoid curve, too:

```
shownPlayerPosition = previousPlayerPosition.as<float>().interpolate(floatPos, ic::Interpolation::get().smoothstep(t));
```

Also, what about the boxes? Because the player can move one crate at a time, there is no need to do some data structure gibberish with the crates, in order to make `The Newest and most Advanced Crate Animation Routine V69`. It is easy to calculate the moving position of a box that's being pushed, it is literally the direction vector of the movement plus the interpolated player's position.

To do so, let's define the aforementioned direction vector and whether or not a box is pushed:

```
ic::Vec2f pushDir;
bool isBoxPushed = false;
```

Then, when the player turns, we'll set these variables accordingly. Please note that we'll not directly put the box at this moment, only when it has been fully pushed, because there would be a copy of the box on the direction of displacement, otherwise:

```
if (is_box_at(playerPosition.x(), playerPosition.y())) {
    boxes[playerPosition.y() * WIDTH + playerPosition.x()] = 0;

    pushDir = { (float) dx, (float) dy };
    isBoxPushed = true;
}
```

Then, in the animation section in the `update()` method:

```
bool update(float dt) override {
    if (playerMoving) {
        // ...
        shownBoxPosition = shownPlayerPosition + pushDir;

        if (time >= MOVE_TIME) {
            shownPlayerPosition = floatPos;
            shownBoxPosition = floatPos + pushDir;

            time = 0.0f;
            playerMoving = false;

            if (isBoxPushed) {
                boxes[(playerPosition.y() + pushDir.y()) * WIDTH + (playerPosition.x() + pushDir.x())] = 1;
                isBoxPushed = false;
            }
        }
    }

    // ...
}
```

```
bool turn(int newPlayerPositionX, int newPlayerPositionY) {
     // Do not do a turn when the player is still moving (this fixes the instant movement when the input is spammed)
     if (playerMoving) {
         return false;
     }

     //...
}
```

# Levels

Previously, our game only has one level, with no way of finishing. However, this section will .

First of all, we'll make five levels for the game, but you can add more of them, if you want. A level will contain the width and height and three tilesets.

```
struct Level {
    std::size_t width, height;
    int *tileValues, *boxes, *overlays;

    Level(std::size_t w, std::size_t h) {
        width = w;
        height = h;

        tileValues = boxes = overlays = new int[width * height];
        memset(&tileValues, 0, sizeof(tileValues));
        memset(&overlays, 0, sizeof(overlays));
        memset(&boxes, 0, sizeof(boxes));
    }
};
```

A list of levels comes in handy...

```
Level *currentLevel = nullptr;
std::vector<Level> levels;
int levelIndex = 0;
```
 
We'll skip over each level layout, but you can browse the source code to find them.
