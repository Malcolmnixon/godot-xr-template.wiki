The requirements of a game state system are listed below:

# Persistence
| ID | Description |
| -- | ----------- |
| PER_001 | The system shall support saving game state to an encrypted file. |
| PER_002 | The system shall support loading game state from an encrypted file. |
| PER_003 | The system shall support persisting a summary with the game state. |
| PER_004 | The system shall support finding saved games and summaries. |
| PER_005 | The system shall support deleting game state files. |
| PER_006 | The system shall support persisting values by a string ID. |
| PER_007 | The system shall support creating new unique string IDs. |
| PER_008 | The system shall support persisting values consisting of basic data types and collections. |
| PER_009 | The system shall support getting a value by string ID. |
| PER_010 | The system shall support setting a value by string ID. |
| PER_011 | The system shall support erasing a value by string ID. |
| PER_012 | The system shall support erasing all values whose IDs start with a string. |

# Items
| ID | Description |
| -- | ----------- |
| ITM_001 | The system shall support defining types of items. |
| ITM_002 | Items shall support being assigned unique identifiers. |
| ITM_003 | Items shall be capable of persisting their positions in zones. |
| ITM_004 | Items shall support being moved to different zones. |
| ITM_005 | Items shall support persisting additional metadata. |

## Design-Time Items
| ID | Description |
| -- | ----------- |
| ITD_001 | Design-time items shall support the developer placing them in the editor. |
| ITD_002 | Design-time items shall support the developer setting their unique ID. |
| ITD_003 | Design-time items that are destroyed remain destroyed. |

## Run-time Items
| ID | Description |
| -- | ----------- |
| ITR_001 | Run-time items shall support being created via script. |
| ITR_002 | Run-time items shall be given a unique identifier based on their type. |
| ITR_003 | Run-time items that are destroyed take up no storage. |
