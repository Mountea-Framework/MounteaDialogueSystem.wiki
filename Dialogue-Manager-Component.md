# MounteaDialogueManager Component Class Documentation
## Overview
The `UMounteaDialogueManager` is a component class designed to manage dialogues within a game. It is intended to be attached to a Player State or any other State capable of triggering dialogues. The component implements the `IMounteaDialogueManagerInterface`, providing various functionalities to start, stop, and manage dialogues, including updating the UI, handling events, and maintaining dialogue context.

---

### Properties

#### DialogueWidgetClass

|||
|------|--------------------------|
| Type | TSubclassOf<UUserWidget> |
| Description | The widget class used for displaying the dialogue UI. Can be configured in project settings. |

| Limitation | Explanation |
|------------|-------------|
| SaveGame | Persists between game sessions. |
| EditAnywhere | Editable in the editor. |
| MustImplement | Must implement `MounteaDialogueWBPInterface`. |

#### DefaultManagerState

|||
|------|--------------------------|
| Type | EDialogueManagerState |
| Description | The default state of the dialogue manager, used to initialize the manager and as a fallback state once dialogue ends. |

| Limitation | Explanation |
|------------|-------------|
| SaveGame | Persists between game sessions. |
| EditAnywhere | Editable in the editor. |

#### ManagerState

|||
|------|--------------------------|
| Type | EDialogueManagerState |
| Description | The current state of the dialogue manager. Determines if the manager can start or close a dialogue. |

| Limitation | Explanation |
|------------|-------------|
| ReplicatedUsing | Synchronized across networked instances. |
| VisibleAnywhere | Read-only in the editor. |

#### DialogueWidgetPtr

|||
|------|--------------------------|
| Type | TObjectPtr<UUserWidget> |
| Description | A pointer to the currently active dialogue widget. Transient and used only at runtime. |

| Limitation | Explanation |
|------------|-------------|
| Transient | Not saved or loaded from disk. |
| VisibleAnywhere | Read-only in the editor. |

#### DialogueContext

|||
|------|--------------------------|
| Type | TObjectPtr<UMounteaDialogueContext> |
| Description | Holds temporary data related to the current dialogue instance. |

| Limitation | Explanation |
|------------|-------------|
| VisibleAnywhere | Read-only in the editor. |

#### ReplicatedDialogueContext

|||
|------|--------------------------|
| Type | FMounteaDialogueContextReplicatedStruct |
| Description | A structure for replicating the dialogue context across the network. |

| Limitation | Explanation |
|------------|-------------|
| None | None |

#### TimerHandle_RowTimer

|||
|------|--------------------------|
| Type | FTimerHandle |
| Description | Manages the timer for dialogue rows, ensuring they are processed correctly. |

| Limitation | Explanation |
|------------|-------------|
| Transient | Not saved or loaded from disk. |
| VisibleAnywhere | Read-only in the editor. |

#### bWasCursorVisible

|||
|------|--------------------------|
| Type | uint8 |
| Description | Saves the cursor visibility state when a dialogue starts, restoring it when the dialogue ends. |

| Limitation | Explanation |
|------------|-------------|
| Transient | Not saved or loaded from disk. |
| VisibleAnywhere | Read-only in the editor. |

#### DialogueContextReplicationKey

|||
|------|--------------------------|
| Type | int |
| Description | A key used to manage replication of the dialogue context. |

| Limitation | Explanation |
|------------|-------------|
| Transient | Not saved or loaded from disk. |
| VisibleAnywhere | Read-only in the editor. |
