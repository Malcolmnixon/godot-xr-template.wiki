# Player Moves Rock
The player moves a design-time rock in a zone then leaves the zone. When they come back the rock is still in the new location.

At design-time the the developer:
1. Designs rock instance [ItemInstance](https://github.com/Malcolmnixon/godot-xr-template/wiki/Game-State-Design#iteminstance) scene.
2. Designs rock [ItemType](https://github.com/Malcolmnixon/godot-xr-template/wiki/Game-State-Design#itemtype) resource.
3. Places rock instance in [PersistentZone](https://github.com/Malcolmnixon/godot-xr-template/wiki/Game-State-Design#persistentzone) scene.
4. Gives rock instance a unique item_id

When playing:
1. Player enters the [PersistentZone](https://github.com/Malcolmnixon/godot-xr-template/wiki/Game-State-Design#persistentzone) scene for the first time.
2. The rock instance `_ready()` calls its `_restore_state()`
3. The `_restore_state()` finds no entry in the [WorldData](https://github.com/Malcolmnixon/godot-xr-template/wiki/Game-State-Design#world-data) indicating this is the first time the item has been seen, and so:
  a. Creates a new [Item](https://github.com/Malcolmnixon/godot-xr-template/wiki/Game-State-Design#item) with the item_type and item_id
  b. Saves the [Item](https://github.com/Malcolmnixon/godot-xr-template/wiki/Game-State-Design#item) reference
3. The player moves the rock.
4. The player leaves the zone.
5. The rock instance `_exit_tree()` calls its `_save_state()` method which writes the new location to the [PersistentData](https://github.com/Malcolmnixon/godot-xr-template/wiki/Game-State-Design#persistentdata).
6. The player re-enters the [PersistentZone](https://github.com/Malcolmnixon/godot-xr-template/wiki/Game-State-Design#persistentzone) scene.
7. The rock instance `_ready()` calls its `_restore_state()`
8/ The `_restore_state()` finds information in the [WorldData](https://github.com/Malcolmnixon/godot-xr-template/wiki/Game-State-Design#world-data) indicating this objects state is now managed, and so:
