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
    }

    class ItemInstance~Node~ {
        +ItemType item_type
        +String item_id
    }

    class PersistentData~static~ {
        -Dictionary~id|value~ data
        +create_id(base) String
        +get_value(id, default = null) var
        +set_value(id, value)
        +clear_value(id)
        +clear_all()
        +load_file(file_name, password) bool
        +save_file(file_name, password, summary) bool
        +delete_file(file_name) bool
        +list_files() Dictionary~file_name|summary~
    }

    ItemDatabase ..> "many" ItemType : Contains
    ItemInstance ..> ItemType
```