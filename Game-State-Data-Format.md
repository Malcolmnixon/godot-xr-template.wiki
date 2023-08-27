# PersistentData Dictionary
The PersistentData serializes its Dictionary of ID/Value to the game-state files as JSON. 
```json
{
    "item_rock": { "location": "Transform3D(1,0,0,0,1,0,0,0,1,1,2,3)" },
    "item_barrel": { "destroyed": true },
    "item_axe": { },
    "item_key": { },

    "zone_1_items": [ "item_rock" ],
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
"item_id": {
    "location": "Transform3D(1,0,0,0,1,0,0,0,1,1,2,3)",
    "destroyed": true,
    "state": { }
}
```
| Key | Value |
| --- | ----- |
| location | The Transform3D position of the object when positioned in a zone |
| destroyed | If true the design-time item has been destroyed |
| state | Optional additional state data |

The ItemInfo 

# Zone Items Data
Zones persist an array of item_id strings for the items they contain.
```json
"zone_id": [ "item_id_1", "item_id_2" ]
```
