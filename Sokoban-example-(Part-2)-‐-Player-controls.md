In the previous chapter, we've looked at two different ways to render a tiled level: a method that uses separate meshes for each tile, and a method that batches each tile into one map that can be rendered using a draw call. This time, we'll focus more on the gameplay side of things. Remember how I've said that arrays store discrete information? Well, the player controls can be implemented in two ways:

- Using continuous coordinates (floating-point values) - this might require some more complicated collision detection techniques
- Using discrete coordinates (integer values) - simpler, but limits our collision shapes to be the shape of a tile.

The latter seems to be a better option for a turn-based game, while the first is used more for real-time games. For our particular purposes, let's think of Sokoban as a turn-based puzzle game.

Because we're limited to integer coordinates, the collision detection becomes a tile-is-solid check for each turn. This means that the player cannot move to a wall, but can push boxes that they themselves cannot be pushed further if there's a wall in a direction.

To do this, let's declare an integer vector for the player's position:

```
ic::Vec2i playerPosition = { 2, 1 };
```
We'll also make the camera follow the player, along with the rendering:

```
camera.position.x() = playerPosition.x();
camera.position.y() = playerPosition.y();

// When rendering:
renderer.draw_rectangle(tileBatch, tileAtlas.get_entry("white"), playerPosition.x(), playerPosition.y(), 0.5f, 0.5f, ic::Colors::yellow);
```

Because this is a turn-based game, the app calls the `bool turn(int newPlayerPositionX, int newPlayerPositionY)` function when the player tries to move. The boolean flag tells us if the player succeeds or fails doing so, and is implemented as follows: 

```
bool turn(int newPlayerPositionX, int newPlayerPositionY) {
    if (is_wall_at(newPlayerPositionX, newPlayerPositionY)) {
        return false;
    }

    if (is_box_at(newPlayerPositionX, newPlayerPositionY)) {
        int dx = newPlayerPositionX - playerPosition.x();
        int dy = newPlayerPositionY - playerPosition.y();

        int nextPosX = newPlayerPositionX + dx;
        int nextPosY = newPlayerPositionY + dy;

        // Trivial case: don't push if there's a second box
        if (is_box_at(nextPosX, nextPosY) || is_wall_at(nextPosX, nextPosY)) {
            return false;
        }
    }


    return true;
}
```

The `is_<something>_at` methods are mostly applications of the `y * WIDTH + x` formula, but we can place boundary conditions so that the player cannot push boxes outside the level rectangle, because it would most likely cause a crash. However, addings walls on the perimeter of the level might save us some time on the computation, as we don't have to place if conditions around those functions.

We can add player movement via the keyboard (WASD - arrow keys).