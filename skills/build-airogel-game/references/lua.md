# Lua scripts

Create a script with `scripts_create`, then attach it by setting the object's `scriptId`. For small changes, use `scripts_update` with `edits`.

- `init()` runs once. `update(deltaTime)` runs every frame, with `deltaTime` in seconds.
- `gameObject` is the object the script is attached to. `input` holds the player's controls.
- +Y is up and +Z is forward.
- Call `gameObject.registerForCollisions()` in `init()` to receive `onCollisionEnter(other)`.
- Read and write per-object values with `gameObject.getVar(name)` and `gameObject.setVar(name, value)`.

Look at the project's existing scripts with `scripts_list` before writing a new one. For anything not shown here, check the [scripting overview](https://docs.airogeledit.org/docs/lua-overview) and [object API](https://docs.airogeledit.org/docs/lua-object-api). Don't invent functions.

## Character movement

```lua
local moveSpeed = 5.0

function update(deltaTime)
  local velocity = gameObject.getCharacterVelocity()
  local moveX, moveZ = 0, 0

  if input.moveForward then moveZ = moveSpeed end
  if input.moveBackward then moveZ = -moveSpeed end
  if input.moveLeft then moveX = -moveSpeed end
  if input.moveRight then moveX = moveSpeed end

  -- Set velocity before jump(), so the jump isn't overwritten.
  gameObject.setCharacterVelocity(moveX, velocity.y, moveZ)

  if input.jump and gameObject.isOnGround() then
    gameObject.jump()
  end
end
```
