We've looked at two player movement methods: one that uses the mouse while the other uses the keyboard's WASD/arrow keys. This seems fine, until the player actually moves. He moves instantly and in an abrupt way, which isn't very realistic.

Every animation (including the one that we'll talk about) requires timing, and animations can have keyframes. In our case, the keyframes are at the previous position and the next position, and we'll linearly interpolate between those, in an arbitrary interval of time, that we'll call `MOVE_TIME`.

Anyways, to implement animations, let's define a floating-point shown position, a previous position and whether or not the player is moving:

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

Also, what about the boxes? Because the player can move one crate at a time, there is no need to do some data structure gibberish with the crates, in order to make `The Newest and most Advanced Crate Animation Routine V69`.


 
