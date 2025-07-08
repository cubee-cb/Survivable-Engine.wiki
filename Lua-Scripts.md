# Common

Some common methods available to all Lua scripts.

Testing:
- `DebugLog(object line)`: Write a string to the output console. May be compiled as no-op in release builds, undecided.

Audio:
- `PlaySound(string id)`: Play a sound effect by its id, e.g. `default.mob.testghost_alert`.
- `PlayKeyedSound(string id, string key)`: Play a sound effect by its id with an associated key so it can be referenced later.
- `StopKeyedSound(string key)`: Stop a playing sound by its key.
- `StopAllSound()`: As on the tin. Stops all currently-playing sound effects, both keyed and unkeyed.

# Mob

Methods exposed to `Mob`.

Movement:
- `MoveToward(float x, float y, float speed)`: Move toward the target coordinates. Returns a bool of `true` if the full distance was travelled, `false` otherwise.
- `Move(float x, float y, float speed)`: Move by `normalisedVector(x, y) * speed`. Returns a bool of `true` if the full distance was travelled, `false` otherwise.
  - e.g. `Move(1, 0, 2)` will move to the right with speed 2, `Move(-1, 1, 10)` will move down-left with speed 10.
- `DistanceTo(float x, float y)`: Returns a float of the distance from this entity to the target coordinates.
- `SnapPosition(float x, float y)`: Sets this mob to the specified coordinates. Returns a bool indicating success.

Targeting:
- `GetTarget(string tag, string condition)`: Finds another entity matching the specified `tag` based on `condition`. Returns a Table of `{x, y, valid}`, check `valid` to see if a target was found or not.
  - `condition` is one of the following: `Random`, `Nearest`, `Farthest`, `MostDurable`, `MostFragile`, `Strongest`, `Weakest`. Think of it like Targeting Options in a Tower Defence game.

# UI

Methods exposed to `UILayout`.

None at the moment.

# Item

Methods exposed to `Item`.

None at the moment.
