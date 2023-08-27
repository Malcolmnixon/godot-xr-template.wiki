# World Data
```mermaid
---
Class Diagram
---
classDiagram
    class WorldData{
        +WorldData instance$
        -String _password
        -Dictionary~id|value~ _data
        +_init(password)
        +set_unique(base, value) String
        +set_value(id, value)
        +get_value(id, default = null) var
        +clear_value(id)
        +clear_matching(pattern)
        +clear_all()
        +load_summary(name) var
        +load_file(name) bool
        +save_file(name, summary) bool
        +delete_file(name) bool
        +list_saves() Array~String~
    }
```

The `WorldData` class supports persisting data by unique ID strings, and saving/loading the data to file.

It contains a static `instance` field which the application is expected to populate so that all objects in the world can access the current world data by simply accessing `WorldData.instance`.

In order to support saving and loading to encrypted JSON files, all values must be basic variant data types or collections. Specifically resources and objects are not supported.

Files are loaded and saved using the [FileAccess.open_encrypted_with_pass](https://docs.godotengine.org/en/stable/classes/class_fileaccess.html#class-fileaccess-method-open-encrypted-with-pass) method. Two chunks of data are saved in the file:
- Summary data serialized as a JSON pascal string
- Full data serialized as a JSON pascal string

Files are listed using the [DirAccess.get_files_at](https://docs.godotengine.org/en/stable/classes/class_diraccess.html#class-diraccess-method-get-files-at) method to list the files.


# Item Management
```mermaid
---
Class Diagram
---
classDiagram
    class ItemType~Resource~ {
        +String type_id
        +String instance_scene
    }

    class ItemDatabase~Resource~ {
        +Array~ItemType~ items
        +get_type(name) ItemType
    }

    class Item~RefCounted~ {
        +ItemType item_type
        +String item_id
        +bool dynamic
        +instantiate() ItemInstance
    }

    class ItemInstance~Node~ {
        +Item item
        +_ready()
        +_exit_tree()
    }

    class PersistentZone~SceneBase~ {
        +String zone_name
        +ItemDatabase item_database
        +scene_loaded()
        +scene_exiting()
    }

    <<interface>> ItemInstance

    ItemDatabase --> "many" ItemType : Contains
    Item ..> ItemType : Refers
    ItemInstance ..> Item : Refers
    PersistentZone ..> ItemDatabase : Refers
    PersistentZone --> "many" ItemInstance : Contains
```


## ItemType
The developer creates `ItemType` resource instances for every type of item in the game. The `ItemType` resource contains the following fields:
| Name | Type | Description |
| --- | --- | ----------- |
| type_id | String | A unique identifier for the type (will be serialized to game data) |
| instance_scene | String | A resource-path to the tscn file to create instances of the item in the zone |


## ItemDatabase
The developer creates a single `ItemDatabase` resource containing every `ItemType` supported by the game. The `ItemDatabase` is used when creating items given their `type_id`. This occurs in the following situations:
- When entering a scene where the player has dropped items


## Item


## PersistentZone


## ItemInstance
