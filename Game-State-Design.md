```mermaid
---
Class Diagram
---
classDiagram
    class ItemType~Resource~ {
        +String name
        +String instance_scene
    }

    class ItemDatabase~Resource~ {
        +Array~ItemType~ items
    }

    ItemDatabase ..> "many" ItemType : Contains
```