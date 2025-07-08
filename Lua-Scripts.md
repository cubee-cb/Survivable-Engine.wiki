# Common

Some common methods available to all Lua scripts.

Testing:
- `DebugLog(object line)`: Write a string to the output console. May be compiled as no-op in release builds, undecided.

Audio:
- `PlaySound(string id)`: Play a sound effect by its id, e.g. `default.mob.testghost_alert`
- `PlayKeyedSound(string id, string key)`: Play a sound effect by its id with an associated key so it can be referenced later.
- `StopKeyedSound(string key)`: Stop a playing sound by its key.
- `StopAllSound()`: As on the tin. Stops all currently-playing sound effects, both keyed and unkeyed.

# Mob

Methods exposed to `Mob`.

# UI

Methods exposed to `UILayout`.

# Item

Methods exposed to `Item`.
