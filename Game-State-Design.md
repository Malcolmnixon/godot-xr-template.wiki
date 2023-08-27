# Table of Contents
- [Diagram](#diagram)
- [PersistentData](#persistentdata)

# Diagram
```mermaid
---
Class Diagram
---
classDiagram
    class ItemType~Resource~ {
        +String name
        +String instance_scene
        +instantiate() Node
    }

    class ItemDatabase~Resource~ {
        +Array~ItemType~ items
        +get_type(name) ItemType
    }

    class ItemInstance~Node~ {
        +ItemType item_type
        +String item_id
        +_ready()
        +_exit_tree()
    }

    class PersistentZone~SceneBase~ {
        +String zone_name
        +ItemDatabase item_database
        +scene_loaded()
        +scene_exiting()
    }

    class PersistentData {
        -Dictionary~id|value~ data
        -String password
        +create_id(base) String
        +get_value(id, default = null) var
        +set_value(id, value)
        +clear_value(id)
        +clear_all()
        +load_file(name) bool
        +save_file(name, summary) bool
        +delete_file(name) bool
        +list_files(password) Dictionary~file_name|summary~
    }

    <<singleton>> PersistentData
    <<interface>> ItemInstance

    ItemDatabase --> "many" ItemType : Contains
    ItemInstance ..> ItemType : Refers
    PersistentZone ..> ItemDatabase : Refers
    PersistentZone --> "many" ItemInstance : Contains
```

# PersistentData
The `PersistentData` singleton class is implemented using static functions and fields in order to simplify use.

A default password is provided, however it is recommended that games set the password before performing file access for improved security.

In order to support saving and loading to encrypted JSON files, all values must be basic variant data types or collections. Specifically resources and objects are not supported.

Files are loaded and saved using the [FileAccess.open_encrypted_with_pass](https://docs.godotengine.org/en/stable/classes/class_fileaccess.html#class-fileaccess-method-open-encrypted-with-pass) method. Two chunks of data are saved in the file:
- Summary data serialized as a JSON pascal string
- Full data serialized as a JSON pascal string

Files are listed using the [DirAccess.get_files_at](https://docs.godotengine.org/en/stable/classes/class_diraccess.html#class-diraccess-method-get-files-at) method to list the files, then the Summary data is read from the file.