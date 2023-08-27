# PersistentData Dictionary
The [PersistentData](https://github.com/Malcolmnixon/godot-xr-template/wiki/Game-State-Design#persistentdata) serializes its Dictionary of ID/Value to the game-state files as JSON. 
```json
{
    "rock_78754368143": { 
        "type": "rock",
        "location": "Transform3D(1,0,0,0,1,0,0,0,1,1,2,3)",
        "dynamic": true
    },
    "water_barrel": {
        "type": "barrel",
        "destroyed": true
    },
    "axe": {
        "type": "axe",
        "state": { "damage": 0.17 }
    },
    "castle_key": {
        "type": "key"
    },

    "zone_1_items": [ "rock_78754368143" ],
    "zone_2_items": [ ],

    "left_hand_item": null,
    "right_hand_item": "item_axe",
    "left_pocket": "item_key",
    "right_pocket": null
}
```


# Item Data
Items save their data in the PersistentData store as a Dictionary.
```json
"maltese_falcon": {
    "type": "falcon_statue",
    "location": "Transform3D(1,0,0,0,1,0,0,0,1,1,2,3)",
    "destroyed": true,
},
"soda_739261462759": {
    "type": "soda",
    "location": "Transform3D(1,0,0,0,1,0,0,0,1,1,2,3)",
    "dynamic": true,
    "state": { "remaining": 0.25 }
}
```
| Key | Value |
| --- | ----- |
| type | Type-ID of the object |
| location | The Transform3D position of the object when positioned in a zone |
| dynamic | If true this is a run-time item |
| destroyed | If true the design-time item has been destroyed |
| state | Optional additional state data |


# Zone Items Data
Zones persist an array of item_id strings for the items they contain.
```json
"zone_id": [ "item_id_1", "item_id_2" ]
```

# Pocket Items Data
Pockets persist the item_id string for the item they contain.
```json
"pocket_id": "item_id"
```
