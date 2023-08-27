# Player Moves Rock
The player moves a design-time rock in a zone then leaves the zone. When they come back the rock is still in the new location.

At design-time the the developer:
1. Designs rock instance [ItemInstance](https://github.com/Malcolmnixon/godot-xr-template/wiki/Game-State-Design#iteminstance) scene.
2. Designs rock [ItemType](https://github.com/Malcolmnixon/godot-xr-template/wiki/Game-State-Design#itemtype) resource.
3. Places rock instance in [PersistentZone](https://github.com/Malcolmnixon/godot-xr-template/wiki/Game-State-Design#persistentzone) scene.
4. Gives rock instance a unique `item_id`

When playing:
1. The player enters the PersistentZone for the first time.
2. The `PersistentZone.scene_loaded()` inspects the WorldData and finds no `zone_items` field (first time) and does nothing.
3. The player moves the rock instance to a new location
4. The player leaves the zone
5. The `PersistentZone.scene_exiting()`:
   - Finds all ItemInstance in the scene
   - Calls `ItemInstance.save_to_world()` on all items:
     - The rock writes its `world_transform` to the WorldData
   - Writes the `zone_items` array containing all `item_id` to the WorldData
6. The player enters the PersistentZone for the second time.
7. The `PersistentZone.scene_loaded()` inspects the WorldData and finds a `zone_items` field, so:
   - Finds all ItemInstance in the scene
   - If an ItemInstance `item_id` is in the `zone_items` then the `ItemInstance.load_from_world()` is called
     - The rock restores its `world_transform`
   - If an ItemInstance `item_id` is not in `zone_items` then `queue_free()` is called
