# MounteaDialogueManager Component Class Documentation
## Overview
The `UMounteaDialogueManager` is a component class designed to manage dialogues within a game. It is intended to be attached to a Player State or any other State capable of triggering dialogues. The component implements the `IMounteaDialogueManagerInterface`, providing various functionalities to start, stop, and manage dialogues, including updating the UI, handling events, and maintaining dialogue context.

---

### Properties

| Name                     | Type                           | Limitations                                                                                   | Description                                                                                                    |
|--------------------------|--------------------------------|-----------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| **DialogueWidgetClass**  | TSubclassOf<UUserWidget>       | SaveGame (persists between game sessions), EditAnywhere (editable in the editor), MustImplement (must implement `MounteaDialogueWBPInterface`) | The widget class used for displaying the dialogue UI. Can be configured in project settings.                   |
| **DefaultManagerState**  | EDialogueManagerState          | SaveGame (persists between game sessions), EditAnywhere (editable in the editor)              | The default state of the dialogue manager, used to initialize the manager and as a fallback state once dialogue ends. |
| **ManagerState**         | EDialogueManagerState          | ReplicatedUsing (synchronized across networked instances), VisibleAnywhere (read-only in the editor) | The current state of the dialogue manager. Determines if the manager can start or close a dialogue.           |
| **DialogueWidgetPtr**    | TObjectPtr<UUserWidget>        | Transient (not saved or loaded from disk), VisibleAnywhere (read-only in the editor)          | A pointer to the currently active dialogue widget. Transient and used only at runtime.                         |
| **DialogueContext**      | TObjectPtr<UMounteaDialogueContext> | VisibleAnywhere (read-only in the editor)                                                     | Holds temporary data related to the current dialogue instance.                                                 |
| **ReplicatedDialogueContext** | FMounteaDialogueContextReplicatedStruct | None                                                                                          | A structure for replicating the dialogue context across the network.                                           |
| **TimerHandle_RowTimer** | FTimerHandle                   | Transient (not saved or loaded from disk), VisibleAnywhere (read-only in the editor)          | Manages the timer for dialogue rows, ensuring they are processed correctly.                                    |
| **bWasCursorVisible**    | uint8                          | Transient (not saved or loaded from disk), VisibleAnywhere (read-only in the editor)          | Saves the cursor visibility state when a dialogue starts, restoring it when the dialogue ends.                 |
| **DialogueContextReplicationKey** | int                   | Transient (not saved or loaded from disk), VisibleAnywhere (read-only in the editor)          | A key used to manage replication of the dialogue context.                                                      |