# MounteaDialogueManager Component Class Documentation
## Overview
The `UMounteaDialogueManager` is a component class designed to manage dialogues within a game. It is intended to be attached to a Player State or any other State capable of triggering dialogues. The component implements the `IMounteaDialogueManagerInterface`, providing various functionalities to start, stop, and manage dialogues, including updating the UI, handling events, and maintaining dialogue context.

---

### Properties

#### DialogueWidgetClass
The widget class used for displaying the dialogue UI. Can be configured in project settings.

| Type | TSubclassOf<UUserWidget> |
|------|--------------------------|


| Limitation | Explanation |
|------------|-------------|
| SaveGame | Persists between game sessions. |
| EditAnywhere | Editable in the editor. |
| MustImplement | Must implement `MounteaDialogueWBPInterface`. |

#### DefaultManagerState
The default state of the dialogue manager, used to initialize the manager and as a fallback state once dialogue ends. 

| Type | EDialogueManagerState |
|------|--------------------------|


| Limitation | Explanation |
|------------|-------------|
| SaveGame | Persists between game sessions. |
| EditAnywhere | Editable in the editor. |

#### ManagerState
The current state of the dialogue manager. Determines if the manager can start or close a dialogue.

| Type | EDialogueManagerState |


| Limitation | Explanation |
|------------|-------------|
| ReplicatedUsing | Synchronized across networked instances. |
| VisibleAnywhere | Read-only in the editor. |

#### DialogueWidgetPtr
A pointer to the currently active dialogue widget. Transient and used only at runtime.

| Type | TObjectPtr<UUserWidget> |
|------|--------------------------|


| Limitation | Explanation |
|------------|-------------|
| Transient | Not saved or loaded from disk. |
| VisibleAnywhere | Read-only in the editor. |

#### DialogueContext
Holds temporary data related to the current dialogue instance.

| Type | TObjectPtr<UMounteaDialogueContext> |
|------|--------------------------|


| Limitation | Explanation |
|------------|-------------|
| VisibleAnywhere | Read-only in the editor. |

#### ReplicatedDialogueContext
A structure for replicating the dialogue context across the network.

| Type | FMounteaDialogueContextReplicatedStruct |
|------|--------------------------|


| Limitation | Explanation |
|------------|-------------|
| None | None |

#### TimerHandle_RowTimer
Manages the timer for dialogue rows, ensuring they are processed correctly.

| Type | FTimerHandle |
|------|--------------------------|


| Limitation | Explanation |
|------------|-------------|
| Transient | Not saved or loaded from disk. |
| VisibleAnywhere | Read-only in the editor. |

#### bWasCursorVisible
Saves the cursor visibility state when a dialogue starts, restoring it when the dialogue ends.

| Type | uint8 |
|------|--------------------------|


| Limitation | Explanation |
|------------|-------------|
| Transient | Not saved or loaded from disk. |
| VisibleAnywhere | Read-only in the editor. |

#### DialogueContextReplicationKey
A key used to manage replication of the dialogue context.

| Type | int |
|------|--------------------------|


| Limitation | Explanation |
|------------|-------------|
| Transient | Not saved or loaded from disk. |
| VisibleAnywhere | Read-only in the editor. |
