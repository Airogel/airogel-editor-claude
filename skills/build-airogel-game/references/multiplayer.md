# Multiplayer

Set player limits, actions and shared weapons with `projects_configure_multiplayer`. Set each object's behaviour in its `multiplayer` field.

- **Players:** give a character or vehicle `playerSlot` and a control script. A slot without a script does nothing.
- **Players spawned at runtime:** set `spawnTemplate` to true on the character or vehicle. In the scene script's `onPlayerJoined`, call `multiplayer.spawn(name, x, y, z, { controller = participant.id })`.
- **Camera:** point it at a slotted object or a spawn template. Otherwise it won't follow each player.
- **Shared scripted objects:** set `scriptRole` to `authority` for anything that affects play, such as doors, hazards and pickups. Use `presentation` for decoration, which has no collider.
- **Physics props without a script:** set `replicate` to true so everyone sees the same movement.
- **Actions:** only a scene script's `onPlayerAction` receives them.

Test with `multiplayer_scenario_start`. Bots don't test real browsers or networks, so use `multiplayer_test_start` when people need to try it together, and end it with `multiplayer_test_stop`. Both use the account's test-room minutes.
