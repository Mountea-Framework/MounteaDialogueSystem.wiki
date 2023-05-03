<details>
<summary> <h1>Table of contents</h1> </summary>

1. [Download the Plugin](#download)
    1. [Marketplace](#marketplace-download)
    2. [GitHub](#github-download)
2. [Instal the Plugin](#install)
    1. [Marketplace](#marketplace-install)
    2. [GitHub](#github-install)
        1. [Game Folder](#game-github-install)
        1. [Engine Folder](#engine-github-install)
3. [Enable the Plugin](#enable)
    1. [Marketplace](#marketplace-enable)
    2. [GitHub](#github-enable)
4. [Open the Project](#open-project)
5. [Before you Start](#before-start)
    1. [Dialogue Defaults](#dialogue-before-start)
        1. [User Interface](#ui-dialogue-before-start)
        2. [Subtitles](#subtitles-collision-before-start)
        3. [UI Commands](#commands-subtitles-collision-before-start)
    2. [Dialogue Editor Defaults](#dialogue-editor-defaults)
        1. [Nodes Settings](#nodes-dialogue-editor-defaults)
        2. [Decorators Settings](#decorators-editor-defaults)
        3. [Wiring](#wiring-dialogue-editor-defaults)
        4. [Auto Arrange](#arrange-dialogue-editor-defaults)
6. [Dialogue Manager Component](#manager-component)
    1. [Add Component](#add-manager-component)
    2. [Setup Component](#setup-manager-component)
    3. [Component Events](#dialoguemanagerevents)
7. [Participant Component](#participant-component)
    1. [Prepare Actor](#prepareparticipantactor)
    2. [Add Component](#addparticipantcomponent)
    3. [Setup Component](#setupparticipantcomponent)
    4. [Component Events](#dialogueparticipantevents)
8. [How to make Dialogue](#how-to-dialogue)
    1. [Create Dialogue Tree](#makedialoguetree)
    2. [Graph Functions](#graph-functions)
    3. [Make dialogue data](#makedialoguedata)
    4. [Intro to Decorators](#decorators-intro)
9. [Dialogue Flow](#dialogue-flow)
    1. [Flow Graph](#flow-graph)
    2. [Node Types](#node-types)
9. [Fix Issues](#fixes)
    1. [How to start dialogue](#howtostartdialogue)

</details>

***
# 1. Download the Plugin <a id="download"></a>

## Marketplace <a id="marketplace-download"></a>
<details>
<summary> <b><i>Marketplace Download</i></b> </summary>

If you have already the plugin claimed, simply select the plugin and install it to the Engine version you are working with. Marketplace release always supports the last three major releases according to [Epic Games policies](https://www.unrealengine.com/en-US/marketplace-guidelines?sessionInvalidated=true#263d).<br>
If you don't see your Engine version listed on the Marketplace, you can always download the GitHub release.
</details>

## GitHub release <a id="github-download"></a>
<details>
<summary> <b><i>GitHub Download</i></b> </summary>

If you feel experimental or simply need an older project to work with, the GitHub release page got you covered. All releases are listed [HERE](https://github.com/Mountea-Framework/MounteaDialogueSystem/releases).<br>
There are always two versions:
* MounteaDialogueSystem
* MounteaDialogueSystem_Binaries

The _Binaries_ version skips the code build when opening the project and is recommended for Blueprint-based projects.
</details>

***
# 2. Instal the Plugin <a id="install"></a>

## Marketplace <a id="marketplace-install"></a>
<details>
<summary> <b><i>Instal from Marketplace</i></b> </summary>

Epic Games Launcher does the job for you, so you can continue to another chapter.
</details>

## GitHub <a id="github-install"></a>
<details>
<summary> <b><i>Instal from GitHub</i></b> </summary>

With the GitHub release, there are two ways to install the plugin. Both have their advantages and disadvantages.

### Game Folder <a id="game-github-install"></a>
If you instal the plugin in Game Folder, this plugin will be available for this specific project only. If you are using the Blueprint project, it might require creating a dummy C++ class for packaging.<br>
Installation to Game Folder requires you to drop the plugin into: `...`/`ProjectFolder`/`Plugins`<br>
If you have no `Plugins` folder, simply create a new one.

### Engine Folder <a id="engine-github-install"></a>
If you instal the plugin in Engine Folder, this plugin will be available to all projects using this Version! With Engine Folder you shouldn't need to create a dummy C++ class for packaging.<br>
Installation to Engine Folder requires you to drop the plugin into: `...`/`EngineFolder`/`EngineVersionFolder`/`Engine`/`Plugins`/<br>
Engine is usually installed in: `C:`/`Users`/`{user}`/`UnrealEngine`/`{engine_version}`
</details>

***
# 3. Enable the Plugin <a id="enable"></a>


## Marketplace <a id="marketplace-enable"></a>
<details>
<summary> <b><i>Marketplace</i></b> </summary>

If you are opening the project for the first time, you need to enable the plugin in `Edit`/`Plugins`/`Mountea Framework`

<p align="center" width="100%">
    <img width="35%" src="https://user-images.githubusercontent.com/37410226/229511704-64b48aad-2f52-4dbd-a6e3-90f056396067.png">
    <img width="45%" src="https://user-images.githubusercontent.com/37410226/229511430-c27513bd-f0bb-4643-a06c-891f04ce9502.png">
</p>

It will ask you to restart your Editor.
</details>

## GitHub <a id="github-enable"></a>
<details>
<summary> <b><i>GitHub</i></b> </summary>

If you are using the GitHub release, the plugin should be installed by default. If not, you need to enable the plugin in `Edit`/`Plugins`/`Mountea Framework`<br>
It will ask you to restart your Editor.
</details>

***
# 4. Open the Project <a id="open-project"></a>
<details>
<summary> <b><i>Open the Project</i> section</b> </summary>

If you are opening the project for the first time, you will be greeted by a `Welcome Screen`. This popup window shows:
* If you open the project for the first time
* If a new version is released

`Welcome Screen` contains useful links as well as full **Changelog**, so you can see what version with what features.<br>
❗ `Welcome Screen` requests those data from GitHub page, so if you have no access to the internet, this popup will not show any Changelog information ❗

<p align="center" width="100%">
    <img width="65%" src="https://user-images.githubusercontent.com/37410226/229512281-8acbbfc9-4c66-4f50-96ce-51c20c1100c0.png">
</p>
</details>

***
# 5. Before you Start <a id="before-start"></a>
Before you start creating any super complex dialogue, there are a few steps that must be done. In order to make everything work, you should set up default values and. So let's start with those annoying configurations before so we can focus on dialogues later.<br>
Dialogue System comes with two configurations, one for Runtime (Game) and the other for Editor. We will go over both configurations in more detail in a second.

Default settings can be found here: `Window`/`Project Settings`/`Mountea Framework`
<p align="center" width="100%">
    <img width="65%" src="https://user-images.githubusercontent.com/37410226/229558550-e43385a7-079c-46b8-a969-f452de0020cc.png">
</p>

## Dialogue Defaults<a id="dialogue-before-start"></a>

Dialogue Defaults are the Runtime (Game) default values we are using for in-game functionality. Runtime settings contain two categories, which are:
* User Interface
* Subtitles

### User Interface <a id="ui-dialogue-before-start"></a>
<details>
<summary> <b><i>User Interface</i></b> </summary>

User Interface category contains options to tweak what UI is displayed for the Dialogue. Version 1.0.0.x comes with this options:
* Default Dialogue Widget Class
* Input Mode

#### Default Dialogue Widget Class <a id="defaultdialoguewidgetclass"></a>
Default Dialogue Widget Class is used to determine what User Interface class is used for Dialogue. 

❗ This value is not mandatory for functionality, however, if left empty, then each Dialogue Manager must implement Dialogue UI.<br>
❗ Default Dialogie Widget class must implement `IMounteaDialogueWBPInterface` in order to be displayed in the dropdown.<br>
❗ This value is by default empty and must be populated by hand.

#### Input Mode
This value provides information on whether player is allowed to use just UI or Game and UI inputs during dialogues.<br>
❗ This value is only informative and does not provide any logic by its own.
</details>

### Subtitles <a id="subtitles-collision-before-start"></a>
<details>
<summary> <b><i>Subtitles</i></b> </summary>

Subtitles settings provide a lot of options to tweak out various options which are then propagated to Widget Classes. Subtitle Settings can be ignored if better or different option is implemented, this serves just the __safe defaults__ purpose.<br>
Subtitles settings are already containing default values and those can be changed anytime. Here is a list of individual settings with their explanation.

#### Update Frequency
This value defines how often (per second) is UI updated when using update events. This is used for progress bars, lerping colours etc. Lower the value, the higher the performance impact. The higher the value, less smooth the output is. Generally, a good balance is 0.05s to achieve solid visual results combined with a small performance impact.

#### Skip Fade Duration
This value defines how quickly (in seconds) the voice will be cut off once Skip is requested. Generally, this value should not be changed, as this provides a solid balance between the audio cutting and UI timing, however, you can always try what fits you the best.

#### Allow Subtitles
Quite a self-explanatory option, which drives if Subtitles can even be shown.<br>
Currently, C++ function is driven by this specific value, which means if this value is changed/saved in runtime, it must be overridden!

#### Subtitles Settings <a id="override-subtitles-collision-before-start"></a>
Subtitles Settings are useful, a very powerful tool providing a lot of versatility to tweak out subtitles visuals.<br>
Subtitles Settings are split into two parts: 
1. one is Subtitles Settings setting up the default subtitles
2. another is Subtitles Settings Override settings, which give one more step to tweak out specific subtitles types
<p align="center" width="100%">
    <img width="65%" src="https://user-images.githubusercontent.com/37410226/230910342-31220324-9d49-4d3b-808f-8c2df4ec8cb2.png">
</p>

##### Subtitles Settings
What options do Subtitles Settings provide you with? Basically the same you know from Widget Blueprints, the ability to set:
* Subtitles Color and Opacity
* Subtitles Font with font size and font material
* Shadow offset
* Shadow Color

All those settings are useful for making a nice font, which is readable while being editable using config write in runtime.

##### Subtitles Settings Override
Subtitles Settings Override do nothing different than Subtitles Settings but provides the ability to specify **Row ID**.<br>
But what actually is **Row ID**? Row ID is a unique identifier which consists of:
* int index
* Widget Class

This way you can specify for each Dialogue Row what unique ID it has (in the range between 0 - 255).<br>
<p align="center" width="100%">
    <img width="65%" src="https://user-images.githubusercontent.com/37410226/230912666-29ae74df-5646-40f4-830b-7e576c5f071c.png">
</p>
This is very useful to visually define story lines (let's say yellow colour) and non-story (white colour) without the need to define any new widgets or any complex logic in Blueprints.
</details>

### Dialogue Widget Commands <a id="commands-subtitles-collision-before-start"></a>
<details>
<summary> <b><i>Dialogue Widget Commands</i></b> </summary>

Dialogue Widget Commands are a list of string commands that define what actions are supposed to happen. This is to simplify the code base and provide generic functionality which can be called with specific parameters, avoiding dozens of unique functions.<br>
There are a few hard-coded values which are in use by the plugin's C++ libraries. Those values cannot be deleted from Editor and should not be deleted from the config file! Those values are:
* CreateDialogueWidget
* CloseDialogueWidget
* ShowDialogueRow
* UpdateDialogueRow
* HideDialogueRow
* AddDialogueOptions
* RemoveDialogueOptions

Those values are used in this Widget Blueprint class:
`/MounteaDialogueSystem/WBP/WBP_Dialogue`
</details>

## Dialogue Editor Defaults <a id="dialogue-editor-defaults"></a>

Same way as Runtime values have their default values saved in the Project Settings, Editor values are saved there as well. Those values are per-project, therefore once set up for one project, all other projects won't reflect those changes (unless using default config files, explained later).<br>
<p align="center" width="100%">
    <img width="65%" src="https://user-images.githubusercontent.com/37410226/231805019-f974f845-05a2-4b7d-bad5-93e0d3a73158.png">
</p>
Dialogue Editor Defaults are split into three main categories:
* Nodes Settings
* Node Wiring
* Auto Arrange

Updating any value affects the Dialogue Editor in real-time.

### Nodes Settings<a id="nodes-dialogue-editor-defaults"></a>
<details>
<summary> <b><i>Nodes Settings</i></b> </summary>

This category is the one which is probably most important and affects most visuals. In this category, you can switch Node Themes, you can switch Node Style and even set a different colour for specific Node Classes!<br>
In the screenshots below, you can see a difference between different settings, affecting the Nodes.

<p align="center" width="100%">
    <img width="45%" src="https://user-images.githubusercontent.com/37410226/232082141-629994fb-a48c-4355-ac95-48e7ac2c4a02.png">
    <img width="45%" src="https://user-images.githubusercontent.com/37410226/232082487-21b206d0-ac03-4f54-a001-270074ea074f.png">
</p>
All settings in this category have just and only visual impact and have no effect on functionality whatsoever. We made those to give you more room to make the system easier to adopt and fit your style.

##### Node Type
Node type defines whether nodes will have Hard Corners or Soft corners.<br>
Default: Soft Corners

##### Node Theme
Node theme defines whether the node foreground colour is bright or dark. This affects Node Validation too!<br>
Default: Dark Theme

##### Decorators Info Style
This setting has quite a visual impact. There are two options:
* Unified
* Stack

Unified displays one large bubble, containing all text fields. This style comes with nice icons for Inheritance.<br>
Stack breaks texts into individual chunks, in order:
1. Inheritance
2. Implementation
3. Node name

Default: Unified

##### Display Automatic names
This value allows showing node class names, instead of a manual label. This is a non-destructive operation, therefore changing this from false to true and back again doesn't remove manual names.<br>
Default: false

##### Override Node Background Colours
Using this map, you can select Node Class and give it a different background colour.<br>
In the screenshot, you can see Start Node (the first one) being pink instead of green.<br>
Some nodes are not allowed to be selected, those are not visible in the graph and serve only as base abstract classes.
<p align="center" width="100%">
    <img width="65%" src="https://user-images.githubusercontent.com/37410226/232085948-bf82d4e9-7c7b-4727-9c6e-148a5ab3a917.png">
</p>

##### Allow Native Decorator Edit
True/false value, allowing opening Decorators in IDE if those decorators are C++ based.<br>
In the screenshot below, you can see that the last decorator doesn't have the tool icon next to it. That indicates it is native C++ decorator.<br>
If Native Decorators Edit would be allowed, this decorator would have the tool icon next to it as well, opening the default IDE when clicked on.
<p align="center" width="100%">
    <img width="65%" src="https://user-images.githubusercontent.com/37410226/232087265-7cfa131b-bb3f-414f-830b-7a7a7fc9e936.png">
</p>

Default: False
</details>

### Decorators Info <a id="decorators-editor-defaults"></a>
<details>
<summary> <b><i>Decorators Info</i></b> </summary>

Decorators info is **Nodes Settings** sub-category and contains two options:
1. Show Detailed Info: Number of Decorators
2. Show Detailed Info: Does inherit Decorators

The two values define what info is visible in the Dialogue Node itself. In the screenshot below, you can the following:
1. Yes/Yes
2. Yes/False
3. False/False
4. False/Yes
<p align="center" width="100%">
    <img width="45%" src="https://user-images.githubusercontent.com/37410226/232089789-069be029-697e-498f-9fd8-d35e8383ef33.png">
    <img width="45%" src="https://user-images.githubusercontent.com/37410226/232089844-c669ce32-22f4-4387-b5fb-c5fed66db7a3.png">
</p>
<p align="center" width="100%">
    <img width="45%" src="https://user-images.githubusercontent.com/37410226/232089884-623c5f18-3b3a-49e4-b0be-76caa74d4ad8.png">
    <img width="45%" src="https://user-images.githubusercontent.com/37410226/232089974-b585061d-aa5a-4984-b441-9ac1d95e946f.png">
</p>

Default: Yes/Yes
</details>

### Wiring Settings<a id="wiring-dialogue-editor-defaults"></a>
<details>
<summary> <b><i>Wiring Settings</i></b> </summary>

Wiring settings affect only the edge wire, connecting Nodes together.<br>
In the current version, the edge is straight and goes directly from Node to Node, with no additional settings, logic or advanced visuals. For the next releases, we plan to add nicer wiring, where the edge wire would deform nicely based on tangents from point A to point B.<br>

In this category, there are only two settings:
1. Wire Width
2. Arrow Type

##### Wire Width
Wire Width defines how thick the connecting wire is, using a range to avoid strange clipping and visual artefacts.<br>
Range: 0.1 - 1.5<br>
Default: 0.5

##### Arrow Type
Arrow Type provides a simple way to change the Wire arrow. There are the following options:
* Simple Arrow
* Hollow Arrow
* Fancy Arrow
* Bubble
* Nothing

Default: Hollow Arrow
</details>

### Auto Arrange Settings<a id="arrange-dialogue-editor-defaults"></a>
<details>
<summary> <b><i>Auto Arrange Settings</i></b> </summary>

Auto arrange settings contain one main value and multiple advanced ones.<br>
Advanced settings won't be covered in this part!

##### Optimal Distance
Defines how far Dialogue nodes should stay apart.<br>
The lower the value, the closer the nodes are together. This can lead to clipping!

Default: 100
</details>

***
# 6. Dialogue Manager Component <a id="manager-component"></a>

Dialogue Manager Component is one of the major components, responsible for handling the Dialogue flow. This component implements `IMounteaDialogueManagerInterface`, which contains flow functions.<br>
Dialogue Manager Component is an Actor Component, it has no transform and is attached directly to the Actor.

❗ Dialogue Manager Component should be attached to **Player Controller**, as the Controller is responsible for handling the dialogues.

Dialogue Manager Component is blueprintable, which means, that you can create child Blueprint classes using this class. This is useful in cases when some specific logic is not implemented or new attributes are needed to better drive the dialogue flow.<br>
For easier implementation, there is premade one Blueprint, in folder `/MounteaDialoguePlugin/Blueprints/Components`.

## Add Component <a id="add-manager-component"></a>
<details>
<summary> <b><i>Add Component</i></b> </summary>

To add Dialogue Manager Component to any Actor (again, best is to add it to **Player Controller**), all you need to do is open the Actor and use the *Add Component* button, then search for `Mountea Dialogue Manager` and use whatever fits you the best.<br>
❗ BP version contains a predefined WBP class, otherwise has no extra settings.
<p align="center" width="100%">
    <img width="65%" src="https://user-images.githubusercontent.com/37410226/232316811-0550019a-163c-4ac0-bc4e-11cbe6245660.png">
</p>

This is all you need to do in order to enable the Player Controller side.
</details>

## Setup Component <a id="setup-manager-component"></a>
<details>
<summary> <b><i>Setup Component</i></b> </summary>

Once you add the component to your Actor, you will see settings similar to those in the picture below.<br>
As you can see, the Dialogue sub-category is under the **Mountea** category. This is futureproofing, as other **Mountea Framework** plugins are added, they all are added to the same category and won't be scattered across the Actor's Details panel.
<p align="center" width="100%">
    <img width="65%" src="https://user-images.githubusercontent.com/37410226/232318851-d31ea7f8-e077-4846-8d44-df64ac9166af.png">
</p>

### Dialogue Widget Class
Same as with the [Defaults](#defaultdialoguewidgetclass), this is Class picker.<br>
❗ Either this value or [Defaults](#defaultdialoguewidgetclass) value must be defined in order to make the Dialogue System work. 

The same rules and limitations apply as for the Defaults:<br>
❗ Dialogue Widget class must implement `IMounteaDialogueWBPInterface` in order to be displayed in the dropdown.

Any Widget Blueprint can implement this interface, so making your own Dialogue WBP is actually quite a simple task.

### Default Manager State
Default Manager State defines which state will be set once this component's Begin Play is called.<br>
❗ Active state is not allowed to be set as the Default state

***
All other variables in **Dialogue Manager Component** are read-only values shown for debugging purposes.
</details>

## Events <a id="dialoguemanagerevents"></a>
<details>
<summary> <b><i>Dialogue Manager Component Events</i></b> </summary>

Dialogue Manager Component comes with a handful amount of Events, which can help either debug or tie logic to them.
<p align="center" width="100%">
    <img width="65%" src="https://user-images.githubusercontent.com/37410226/232324852-772d99ab-9a06-4db1-ab11-6318eb35a321.png">
</p>

Here is a list of Events with short explanations.

##### On Dialogue Initialized <a id="on-dialogue-initialized"></a>
This Event is called once Dialogue successfully initializes, which means that Participants can start a dialogue and all needs are met.<br>
If Dialogue doesn't start, [On Dialogue Failed](#on-dialogue-failed) is called instead.<br>
This Event provides a *Dialogue Context* pin, which contains transient Dialogue data for this specific dialogue instance.

##### On Dialogue Started <a id="on-dialogue-started"></a>
This Event is called once Dialogue successfully start, which means that Participants are now in dialogue with each other.<br>
This Event provides a *Dialogue Context* pin, which contains transient Dialogue data for this specific dialogue instance.

##### On Dialogue Closed <a id="on-dialogue-closed"></a>
This Event is called once Dialogue is closed, no matter how this happened - either manually by ending the dialogue or by any other means.<br>
This Event provides a *Dialogue Context* pin, which contains transient Dialogue data for this specific dialogue instance.

##### On Dialogue Context Updated <a id="on-dialogue-context-updated"></a>
This Event is called once Dialogue Context is updated, no matter what changes.<br>
This Event provides a *Dialogue Context* pin, which contains transient Dialogue data for this specific dialogue instance. This data contains up-to-date values.

##### On Dialogue UI Changed <a id="on-dialogue-ui-changed"></a>
This Event is called once Dialogue UI has changed, either by creating a new one or closing an existing one.<br>
This Event is called once Dialogue Starts and once Dialogue is Closed.<br>
This Event provides *Dialogue UI Class* and *Dialogue UI Reference* pins, which contain what UI data are in use.<br>
❗ Those pins might be Null, please validate them before using them

##### On Dialogue Node Selected <a id="on-dialogue-node-selected"></a>
This Event is called once any Dialogue Node is selected, therefore becoming the Active Node.<br>
This Event provides a *Dialogue Context* pin, which contains transient Dialogue data for this specific dialogue instance.

##### On Dialogue Node Started <a id="on-dialogue-node-started"></a>
This Event is called once any Dialogue Node starts, indicating this is the Active Node.<br>
This Event means that Dialogue Rows are being executed if any are attached. The same for Decorators.<br>
If this Node has any Dialogue Rows, each will be executed, calling [On Dialogue Row Started](#on-dialogue-row-started).<br>
This Event provides a *Dialogue Context* pin, which contains transient Dialogue data for this specific dialogue instance.

##### On Dialogue Node Finished <a id="on-dialogue-node-finished"></a>
This Event is called once any Dialogue Node finishes, indicating this Node has no Dialogue Rows to be executed or any other logic.<br>
This Event will be called after the last Row is finished, which is called from [On Dialogue Row Finished](#on-dialogue-row-finished).<br>
This Event provides a *Dialogue Context* pin, which contains transient Dialogue data for this specific dialogue instance.

##### On Dialogue Row Started <a id="on-dialogue-row-started"></a>
This Event is called for each Dialogue Row and its data to be processed.<br>
Once Dialogue row is finished [On Dialogue Row Finished](#on-dialogue-row-finished) is called to close this Dialogue Row.<br>
This Event provides a *Dialogue Context* pin, which contains transient Dialogue data for this specific dialogue instance.

##### On Dialogue Row Finished <a id="on-dialogue-row-finished"></a>
This Event is called for each Dialogue Row and its data once it is processed.<br>
Once the last Dialogue Row is finished [On Dialogue Node Finished](#on-dialogue-node-finished) is called to close the Node itself.<br>
This Event provides a *Dialogue Context* pin, which contains transient Dialogue data for this specific dialogue instance.

##### On Dialogue Failed <a id="on-dialogue-failed"></a>
This Event is called if Dialogue fails to proceed. This could be called during initialization or during gameplay for various reasons.<br>
The reason, why the Dialogue failed, should be described in the `Error Message` pin this Event provides.

##### On Dialogue Manager State Changed <a id="on-dialogue-manager-state-changed"></a>
This Event is called once Dialogue Manager State has changed in value, providing the new value as a pin.

##### On Dialogue Voice Start Request <a id="on-dialogue-voice-start-request"></a>
This Event is called once Voice is requested to start playing.<br>
This plugin does provide a **Decorator** to handle voices, however, to avoid any hardcoded logic, this could be easily updated. This Event allows to abstract the Voice calls in Events based fashion.<br>
This Event provides the Voice Sound Base which is requested to play.

##### On Dialogue Voice Skip Request <a id="on-dialogue-voice-skip-request"></a>
In the same manner as [On Dialogue Voice Start Request](#on-dialogue-voice-start-request) provides a way to start the voice, this Event is called once Skip is requested.<br>
This Event provides the Voice Sound Base which is requested to play.
</details>

***
# 7. Dialogue Participant Component <a id="participant-component"></a>

Dialogue Participant Component is a helper Component, which identifies in-game Actors as Dialogue participants. Those Actors then can be used in Dialogues and being dialogued with.<br>
Dialogue Participant Component implements the `IMounteaDialogueParticipantInterface` interface, which contains flow functions.<br>
Dialogue Participant Component is an Actor Component, it has no transform and is attached directly to the Actor.

❗ Unless Dialogue Manager Component, Participant can be attached to any Actor. This Actor does not need any other logic.<br>
❗ In order to make Dialogue Participant work flawlessly, Audio Component is strongly recommended to add to the parent Actor.<br>
❗ Player Pawn must be Dialogue Participant as well, as this component does not differentiate between Player and NPC Actors.<br>
❗ This component must be added to `Player Pawn`.

Dialogue Participant Component is blueprintable, which means, that you can create child Blueprint classes using this class. This is useful in cases when some specific logic is not implemented or new attributes are needed to better drive the dialogue flow.<br>
For easier implementation, there is one premade Blueprint, in folder `/MounteaDialoguePlugin/Blueprints/Components`.

## Prepare Actor <a id="prepareparticipantactor"></a>
<details>
<summary> <b><i>Prepare Actor</i></b> </summary>

Actor preparation for Dialogue Participant is actually simple. There are two possible use cases for this component:
* Active Participant who can have their own dialogue
* Active Participant who doesn't have any own dialogue

The first option is useful for NPCs that can be interacted with.<br>
The second option works as a check so Dialogue can jump between its participants. This one is supposed to be set for the Player.

❗ In order to play voices all Actors involved in Dialogue must have Audio Component.<br>
Dialogue won't fail without Audio Component, however, there will be no voices.

For this example, I will use **Character** class. Let's make a new Blueprint inheriting from Pawn and call it BP_NPC.<br>
Once done, you will see something similar to this class.

<p align="center" width="100%">
    <img width="65%" src="https://user-images.githubusercontent.com/37410226/233084100-12586a77-de83-41a1-a9ad-057c84de70f3.png">
</p>

Now, we need to assign two components:
1. [Dialogue Participant Component](#addparticipantcomponent)
2. Audio Component

❔ **Why Audio Component?** <br>
Audio Component is a crucial component responsible for playing dialogue voices. Without an audio component, no voices can be heard, completely breaking the dialogue immersion.<br>
If there is no dubbing, however, there is no need for an audio component.

#### Add Audio Component
Adding an audio component is as easy as it gets. In the same way, we are adding all components, we will add the `Audio`.
<p align="center" width="100%">
    <img width="65%" src="https://user-images.githubusercontent.com/37410226/233086997-40b600e4-5efd-4ca6-a0d8-417f211023b5.png">
</p>

❗ Feel free to use any child classes of Audio Component, but the audio component must inherit from `Audio Component`

Once you have an audio component, there are a few steps that are necessary to perform.
1. Give your component a name
2. Attach it to a socket (if you have a mesh component as a parent)
3. Add a tag
4. Set `Auto Activate` to false

<p align="center" width="100%">
    <img width="65%" src="https://user-images.githubusercontent.com/37410226/233090794-25405c37-de67-4c28-8b6b-36ad8d262f0e.png">
</p>

This is all you need to do in order to prepare your Actor's audio component to be Mountea Dialogue ready!

#### Add Participant Component
[This part is covered here.](#addparticipantcomponent)
</details>

## Add Component <a id="addparticipantcomponent"></a>
<details>
<summary> <b><i>Add Component</i></b> </summary>

To add Dialogue Participant Component to any Actor, all you need to do is open the Actor and use the *Add Component* button, then search for `Mountea Dialogue Participant` and use whatever fits you the best.<br>
<p align="center" width="100%">
    <img width="65%" src="https://user-images.githubusercontent.com/37410226/232330556-c07f56a4-3651-4c00-98ad-792e38fd514d.png">
</p>

This is all you need to do in the Class definition.<br>
❗ We strongly recommend *not* defining dialogues in Class defaults, unless a very specific Actor is placed. Dialogue data should be updated on in-level instances.
</details>

## Setup Component <a id="setupparticipantcomponent"></a>
<details>
<summary> <b><i>Setup Component</i></b> </summary>

Once you add the component to your Actor, you will see settings similar to those in the picture below.<br>
As you can see, the Dialogue sub-category is under the **Mountea** category. This is futureproofing, as other **Mountea Framework** plugins are added, they all are added to the same category and won't be scattered across the Actor's Details panel.
<p align="center" width="100%">
    <img width="65%" src="https://user-images.githubusercontent.com/37410226/232331243-5d762dd4-5b0d-41ab-8838-b4deaa353049.png">
</p>

### Dialogue Graph
This is the most important single variable of this Component.<br>
This is the Dialogue Graph selector, which defines what Dialogue Graph is this Component using.

❗ In order to make Dialogue work, this value must not be Null.

This value can be changed during gameplay, however, limitations apply:
* Changing value is not allowed during Dialogue (state is *Active*)

Dialogue Graph is validated once Dialogue is requested to start.

❗ Should be updated per instance in the Level

### Default Participant State
Default Participant State defines which state will be set once this component's Begin Play is called.<br>
❗ Active state is not allowed to be set as the Default state

### Audio Component ID
Either `Name` or `Tag` of the Audio Component of this Actor. This allows an easy way to pre-define relations between Participant and its Audio Component.<br>
`SetAudioComponent` can be used instead.

❗ Should be updated per instance in the Level
</details>

## Events <a id="dialogueparticipantevents"></a>
<details>
<summary> <b><i>Dialogue Participant Component Events</i></b> </summary>

Dialogue Participant Component comes with a handful amount of Events, which can help either debug or tie logic to them.
<p align="center" width="100%">
    <img width="65%" src="https://user-images.githubusercontent.com/37410226/233092190-d5ec71b0-37a6-4c39-ad81-67f7db6f811c.png">
</p>

Here is a list of Events with short explanations.

##### On Dialogue Graph Changed <a id="on-dialogue-graph-changed"></a>
This Event is called once Dialogue Graph has changed and only if changed.<br>
This Event provides a *New Graph* pin, which holds the reference value of the Dialogue Graph that is set as a new Graph.

##### On Dialogue Participant State Changed <a id="on-dialogue-participant-state-changed"></a>
This Event is called once Participant's State has changed and only if changed.<br>
This Event provides a *New State* pin, which holds the value of the Participant State that is set as a new Participant State.

##### On Audio Component Changed <a id="on-audio-component-changed"></a>
This Event is called once Audio Component has changed and only if changed.<br>
This Event is called even when the value changes to Null.<br>
This Event provides a *New Component* pin, which holds the reference value of the Audio Component that is set as a new Audio Component.<br>
❗ This Event might provide a Null pin

##### On Starting Node Saved <a id="on-starting-node-saved"></a>
This Event is called once Audio Component has changed and only if changed.<br>
This Event provides a *New Start Node* pin, which holds the reference value of the Audio Component that is set as a new Audio Component.<br>
❗ This Event might provide a Null pin

</details>

***
# 8. How to make Dialogue <a id="how-to-dialogue"></a>

## Create Dialogue Tree <a id="makedialoguetree"></a>
<details>
<summary> <b><i>Create Dialogue Tree</i></b> </summary>

Creating a new Dialogue Tree is easy, as all major Mountea Dialogue assets are exposed to right-click quick menu. You can see those in the screenshot below.
<p align="center" height="35%">
    <img src="https://user-images.githubusercontent.com/37410226/233140695-806f7b02-30ca-4105-84c8-11586c764093.png">
</p>

Once Dialogue Tree is created, you can open the asset and start editing the Dialogue! But that is just the very first step in the journey of making an dialogue.<br>
Let's now focus on creating actually playable Dialogue Tree.

### Open Dialogue Tree
<details>
<summary> <b><i>Open Dialogue Tree</i></b> </summary>

Once you open Dialogue Tree, you will notice that there is already one Node created, and that is a *Start Node*.<br>
This is what you are greeted with upon the first arrival to the Dialogue Tree.

<p align="center" width="100%">
    <img width="65%" src="https://user-images.githubusercontent.com/37410226/233145087-90df6a11-f067-4fc0-812c-7e6875667803.png">
</p>

#### Start Node
<details>
<summary> <b><i>Start Node</i></b> </summary>

Let's now explain why is there the Start Node and what does it do.<br>

*Start Node* is a special type of Node, which indicates where the Dialogue starts. It is an anchor, helping the underlying system to get idea how the Dialogue flows. This node is specific in some other aspect, too:
* you cannot copy this node
* you cannot paste this node
* you cannot delete this node

</details>

#### Dialogue Tree Details
<details>
<summary> <b><i>Dialogue Tree Details</i></b> </summary>

Now, let's focus on the *Details Panel*. This is something you are probably familiar with from regular Blueprints, as this *Details Panel* is the same - a place to edit properties.
<p align="center" width="100%">
    <img width="65%" src="https://user-images.githubusercontent.com/37410226/233148566-12d5f5dc-455d-4d6a-93af-c3ab7430c206.png">
</p>

##### Search
<details>
<summary> <b><i>Search</i></b> </summary>

The search bar in the Details panel provides a handy tool when searching for:
* Decorators
* Tags

In the screenshot below you can see how the Search works.
<p align="center" width="100%">
    <img width="45%" src="https://user-images.githubusercontent.com/37410226/233149415-871ddd7f-ba21-4146-be22-86308279b844.png">
    <img width="45%" src="https://user-images.githubusercontent.com/37410226/233149618-813a5860-251e-4359-9b78-7950564c0fcc.png">
</p>

</details>

##### Decorators
<details>
<summary> <b><i>Decorators</i></b> </summary>

Decorators have their own [Chapter](#decorators-intro).<br>
Each Graph can have its list of Decorators, which are actions performed upon execution of the Active Dialogue Node. This is further explained in [Flow Graph](#flow-graph).

You have those options with Decorators:
* add a decorator to an array
* clear decorators array

With each Decorator, you have the options:
* delete entry
* open the documentation page

With Blueprint Decorators you have extra options:
* browse to the asset folder
* open blueprint

</details>

##### Gameplay Tags
<details>
<summary> <b><i>Gameplay Tags</i></b> </summary>

To any Graph, you can add Gameplay Tags. Those have currently no additional logic.

</details>
</details>
</details>

### Select Node
<details>
<summary> <b><i>Select Node</i></b> </summary>

Selecting any node is as easy as selecting anything in Unreal Engine. Simply *left click* on the Node.<br>
All Nodes can be Selected and Hovered. You can hover over the selected Node. Hovering over any Node will show a tooltip window with a short description of the Node.

#### Tooltip
All tooltip Nodes consist of two parts:
* Generic part
* Specific part

**Generic Part** tells you the Name and whether this Node implements and inherits decorators.

**Specific Part** gives a brief explanation of the Node itself and how to use it.

#### Node Details
Once you select any Node, will see a Details Panel.<br>
As you can see, the Node Details Panel is customized, showing a custom button.

❗ Each Node type has its unique Node Details. Node types are displayed in the screenshot below<br>
❗ All Nodes have a Documentation button

<p align="center" width="100%">
    <img width="65%" src="https://user-images.githubusercontent.com/37410226/233154460-ae7e8e9d-69c3-4490-90e3-3496a08eaf1c.png">
</p>

In the screenshot below, you can see different Node types and their Details Panels.
<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/37410226/233154725-268e1025-54b4-47c3-80de-04712ec0ee9c.png">
    <img width="33%" src="https://user-images.githubusercontent.com/37410226/233154881-20f43078-214d-4ddf-961a-e9cb05572efa.png">
    <img width="33%" src="https://user-images.githubusercontent.com/37410226/233154972-ac9d02c5-c4c5-424c-81df-6174feb09242.png">
</p>

</details>

### Create Node
<details>
<summary> <b><i>Create Node</i></b> </summary>

There are two ways how to create a Node in the Graph, and those are:
1. Right-click and select a node from Menu
2. Select a node, drag an edge from it and upon release select a node from Menu

In the end, Node creation is the same, there are just two ways how to get to it.

</details>

### Connect Nodes
<details>
<summary> <b><i>Connect Nodes</i></b> </summary>

Once you have at least 2 Nodes in the Graph, you can connect them. Connection is automatically created if you create Nodes using edge release.

❗ Some Nodes cannot have input connections<br>
❗ Some Nodes cannot have output connections<br>
❗ Some Nodes cannot be connected<br>
❗ Infinite loops are not supported<br>

To connect Nodes, you drag from the existing Node using the *left mouse button* and release the cursor above the other Node.<br>
If the connection is allowed there will be a message. A such message will be displayed for invalid connections, too.

**Valid Connection.**

https://user-images.githubusercontent.com/37410226/233164740-6956d105-350a-47b0-bc57-00e64bb42343.mp4

**Invalid Connection.**

https://user-images.githubusercontent.com/37410226/233164775-1ffb632a-23d9-45a5-9357-d4fea9b6b144.mp4

</details>

### Make Graph
<details>
<summary> <b><i>Make Graph</i></b> </summary>

Let's imagine a simple scenario:
1. Player approaches NPC
2. NPC asks if the Player can help it
3. Player can choose if Yes (dialogue continues) or not (dialogue ends)
4. If the player chooses No, then the dialogue ends
5. If the player chooses Yes, then NPC tells the Player what he needs to do
6. After that part is done, the Player tells the NPC he is going to do what he was asked for

Now, let's make this part in the Dialogue Tree editor.

https://user-images.githubusercontent.com/37410226/233414073-82e9bbac-3617-4c43-8483-2e63af37cd71.mp4

Now, let's discuss what just happened.
1. *Lead Node* was created with the title "NPC"
2. *Answer Node* was created with the title "Yes"
3. *Answer Node* was created with the title "No"
4. *Complete Dialogue Node* was created from "No"
5. *Lead Node* was created from "Yes" with the title "NPC"
6. *Complete Dialogue Node* was created from "NPC"

Different [Node Types](#node-types) are described in their own Chapter. So for this chapter let's assume the following:
* Lead Node is NPC Node
* Answer Node is Player Node
* Complete Dialogue Node completes the dialogue with dialogue data

If you save your Dialogue Tree now, you will see **Validation error**. That's correct behaviour, don't be scared. We will get through it in a moment in the [Graph Validation](#graph-validation) chapter. To skip a bit up further, we will need to [Make dialogue data](#makedialoguedata).
</details>
</details>

## Graph Functions <a id="graphfunctions">
There are currently two Graph functions available to buttons in the ribbon.
1. Auto Arrange
2. Validate Graph

### Auto Arrange
<details>
<summary> <b><i>Auto Arrange</i></b> </summary>

Auto Arrange helps with Nodes arrangement in the Dialogue Tree, rendering all Nodes in easier to read fashion.<br>
❗ This is currently **Alpha** version and may lead to crashing the Editor

https://user-images.githubusercontent.com/37410226/233423106-359f3158-26f8-4276-8af9-1c7c09d22929.mp4

As you can see, all Nodes are now easier to read. This function is using settings described in [Auto Arrange](#arrange-dialogue-editor-defaults) chapter.
</details>

### Graph Validation <a id="graph-validation"></a>
<details>
<summary> <b><i>Graph Validation</i></b> </summary>

Graph Validation is split into two parts:
1. Asset Validation
2. Graph Validation

Actually, both validations show the same data, those are just two ways to display whether anything is wrong with Dialogue Tree or not.

**Graph Validation**

https://user-images.githubusercontent.com/37410226/233425773-54422112-3394-4633-9c5a-c76445e72aef.mp4

**Asset Validation**

https://user-images.githubusercontent.com/37410226/233425976-f55310b7-f303-4f54-9ca1-05b79ad5c8f5.mp4

#### Understand Graph Validation
<details>
<summary> <b><i>Understand Graph Validation</i></b> </summary>

Graph Validation, either Graph or Asset Validation, have the same format:
```
{name}: {error message}
```

Attribute | Explanation
-------------- | --------------
`name`    | Name attribute is dynamically populated, based on which component threw the error message. It returns the displayed Name of the component (for Nodes) or a user-friendly name (for Decorators).
`error message`    | Error message attribute is populated by the component, explaining what is wrong with it
</details>
</details>
</details>


## Make dialogue data <a id="makedialoguedata">
Mountea Dialogue System is a *soft-reference* system. What does it mean? Well, you don't type dialogue lines and data to each Node, you use centralized data source ([Data Tables](https://docs.unrealengine.com/5.1/en-US/data-driven-gameplay-elements-in-unreal-engine/)) in order to achieve as *data-driven* approach as possible.

Advantages | Disadvantages
-------------- | --------------
Using data-driven approach allows you to have one source *truth* that remains the same for everything | Requires creating a lot of data
When reusing the same data for different Node, eliminates chances of human error | Not as flexible as customizable containers
Add once, use everywhere | -
If something changes, only one place needs to be updated | -

Mountea Dialogue System is using one Data Table with two structures. The plugin comes with an empty Data Table, so an easier way to start making your data is to copy that Data Table and use that copy. But let me explain how this works before we add some data.

### Data Table <a id="dialoguedatatable">
<details>
<summary> <b><i>Data Table</i></b> </summary>

Dialogue Data Table is located here: `/Plugins/MounteaDialogueSystem_Binaries/Content/Data/` and contains example data.<br>
This Data Table is using `FDialogueRow` structure, which is C++ based. This structure consists of:

Attribue | Type | Comment
-------------- | -------------- | --------------
Row Type ID | int32 | Value between 0-255, defines a specific type of Row, eg. *Open shop* or *Close dialogue* row.
Row Optional Icon | Texture | Optional texture which can be associated with Dialogue Row.
Dialogue Participant | Text | Override name of Participant. Currently has no logic applied to it.
Row Title | Text | This value is displayed for the player to choose from. Short title describing the underlying dialogue.
Dialogue Row Data | Set of `FDialogueRowData` | `FDialogueRowData` contains the actual dialogue sounds and texts. Each `FDialogueRow` can have multiple of those.
Dialogue Row Additional Data | DataAsset | Optional Data Asset which can contain more data. This is a way to easily extend C++ based structures in Blueprints.
Row GUID | GUID | Unique Dialogue Row GUID. Read-only.

To make a new data table right click, select `Miscellaneous` and select Data Table. Then select the `DialogueRow` option. You can follow the video below.

https://user-images.githubusercontent.com/37410226/233574255-5d1a8221-de00-4d67-9fbb-4c3e67e4b334.mp4

</details>

### Fill Data Table
<details>
<summary> <b><i>Data Table</i></b> </summary>

Once you have your [Data Table](#dialoguedatatable) created, you can start filling in the data.

❗ If you plan to localize your Game, use [String Tables](https://docs.unrealengine.com/5.1/en-US/using-string-tables-for-text-in-unreal-engine/) to hold your texts

If you don't understand how to fill Data Table, you can take a look at [Examples](https://github.com/Mountea-Framework/Examples) project, which contains playable Dialogue. Or you can take a look at how `DT_TestDialogue` is filled.
</details>
</details>

### Use Dialogue Data
<details>
<summary> <b><i>Data Table</i></b> </summary>

Previous chapters explained how to make and fill Dialogue Data, now it's time to use that data in the Dialogue Tree.

You can simply follow the video. Only the following Node Types require Dialogue Data:
* Answer Node
* Lead Node
* Complete Dialogue

Select the Node and in the Details, select `Data Table` and find your Dialogue Data Table.<br>
❗ In **5.1** and newer versions there is an Engine bug which breaks filtration, so you have to choose the correct Data Table

Once you have selected the Data Table, `Row Name` become editable and shows a list of Rows in the selected `Data Table`. This list shows names as they are set in the Data Table.<br>
❗ If you change the name of the Row, it will break all Dialogues, so be careful with renaming Rows after they are used

https://user-images.githubusercontent.com/37410226/233580694-cd751e50-ca80-4c52-ba0e-0fbe57e5bdce.mp4

As you can see, once Row is selected the **Preview** is updated. Not all Node Types have this Preview feature, but those who do will always show localized content of the selected Row. This is to make your life easier, as you don't need to open the Data Table and search for the row just to see what is inside.
</details>

## Intro to Decorators <a id="decorators-intro"></a>
This will be the most abstract and toughest part of the meal to digest. I will try my best to explain how Decorators work and what they are used for, however, chances are I will fail. Don't feel bad if you don't get it on the first try, this is an intermediate concept. And if you feel OK with this, you are amazing!

Before we start, if you feel lost, just jump into our [Support Discord Channel](https://discord.gg/2vXWEEN) where I will help you with anything as best as I can.

Now, let's start with Decorators.

### What are Decorators
<details>
<summary> <b><i>What are Decorators</i></b> </summary>

Decorators are an abstract concept, additional functionality and/or added logic to existing fundamentals. Those base building blocks are in this case the Dialogue Nodes.

Decorators are, in this scope, triggerable objects, which can implement all kinds of logic. Decorators come with a specific set of functions, which are expanded below.
Function | Description
-------------- | --------------
`InitializeDecorator` | Sets World context and context which `IMounteaDialogueParticipantInterface` requests this Decorator
`CleanupDecorator` | This function is called once Dialogue has finished and is responsible for undoing/cleaning up dialogue-only logic (enabling input, switching back to player camera etc.)
`ValidateDecorator` | Works as a safety measure to avoid calling broken Decorators with invalid references. If returns false, the provides an error message to [Graph Validation](#graph-validation). Invalid decorators disabled the whole Dialogue Tree!
`EvaluateDecorator` | Blocks `CanStartNode` function of its Node. Provides a way to hide/show options dynamically to the player or progress unique dialogue paths.
`ExecuteDecorator` | This function actually does the stuff, switching cameras, requestion animations to play etc.

Those functions provide a way to make Decorators to basically anything you like.
</details>

### How to add Decorators
<details>
<summary> <b><i>How to add Decorators</i></b> </summary>

Adding decorators is super easy, but before we cover how to do it, let me explain how they behave, so you know how and in which order to add them. You can add Decorators to:
1. Dialogue Tree
2. Dialogue Node

Decorators are executed in the order as the list shows, starting from **Dialogue Tree Decorators** first, then going to **Dialogue Node Decorators**. Decorators are loaded in the order they are added to the list of Decorators.

And now how to add them.<br>
The system is actually the same for both **Dialogue Tree Decorators** and **Dialogue Node Decorators**.

1. Select either Graph or a Node
2. In Details, open the `Mountea|Dialogue` category
3. Click on `+` icon in `GraphDecorators` field
4. Select the Decorator type you want to add
5. Fill dialogue data where needed

https://user-images.githubusercontent.com/37410226/233712873-86d10eed-6ba7-4135-a582-957cb1b1d2f3.mp4

As you can see in the video above, adding Decorators cannot be easier. The same logic applies to changing Decorator Type or adding some more.<br>
❗ Save the Dialogue Tree or `Validate Graph` after you add Decorators to see if they require any data that you missed to fill out.
</details>

### Stock Decorators
<details>
<summary> <b><i>Stock Decorators</i></b> </summary>

As you can see, there are some pre-made Decorators that come with the Mountea Dialogue System out of the box. Here is a simple list explaining what those are and what they do.

Decorator | Type | Description | Allowed for Graph | Allowed for Node
-------------- | -------------- | -------------- | -------------- | --------------
BPD_AllowOnlyFirstTime | Blueprint | This Decorator does nothing else but enables the selected Dialogue Node to be executable for the first time, therefore making that Node executable only once. | 🟥 | 🟩
BPD_Debug_SwitchColour | Blueprint | Debug only Decorator, updates UE Mannequin Albedo Colour to see who is currently an Active Participant. | 🟩 | 🟩
BPD_SwitchCameras | Blueprint | Switches between the Player's and NPC's camera according to who is the Active Participant at the moment. | 🟩 | 🟩
Override Dialogue Participants | C++ | Allows to specify what Actors should replace current Dialogue Participants. This allows adding another party to the Dialogue, for example, switch from NPC 1 to NPC 2. | 🟩 | 🟩
Override Dialogue Row Data | C++ | Allows to specify different Dialogue Row Data for selected Node. Useful for switching dialogue lines for very unique situations. | 🟩 | 🟩
Override Only First Time | C++ | Allows new Dialogue Data, but only for the first time Node is being executed. | 🟩 | 🟩
Save Node as Stat Node | C++ | Saves Active Node as Start Node, so next time Dialogue starts, this Node will be where it will start from. | 🟥 | 🟩
Swap Participants | C++ | Sets the Active Participant to be the one who is not Active. | 🟩 | 🟩
Use Random Dialogue Row Data | C++ | Uses random Dialogue Row Data with optional Range. Useful for repeated actions, like greetings or farewells. | 🟩 | 🟩
</details>

### Decorator Controls
<details>
<summary> <b><i>Decorators Controls</i></b> </summary>

Decorator controls are customized buttons for the Decorator entry. There are currently up to four controls.

Control | Description | Visible for C++
-------------- | --------------  | --------------
Arrow | Currently allows deletion only | 🟩
Magnifying Glass | Opens decorator's folder | 🟥
Wrench | Opens decorator for edit | 🟨
Question Mark | Opens decorator's documentation page | 🟩

🟨 means customizable in [Editor Defaults](#nodes-settings), **Allow Native Decorator Edit** config.. If enabled, open IDE.
</details>

***
# 9. Dialogue Flow <a name="dialogue-flow"></a>

Dialogue Flow explains how the Dialogue works, how to Start the dialogue, and what actions are done covers briefly Node Types as well.

## Flow <a name="flow-graph"></a>
<details open>
<summary> <b><i>Create Dialogue Tree</i></b> </summary>

Here is the simplified flow of the Dialogue. Keep in mind that his flowchart is meant to roughly explain what happens and when rather than give you deep understanding of the code. 

```mermaid
flowchart TD;
    A[Initialize Dialogue]-->A1[Failed];
    A[Initialize Dialogue]-->A2[OK];
    A2[OK]-->B[ManagerVerifyData];
    B[Manager Verify Data]-->B1[OK];
    B[Manager Verify Data]-->B2[Failed];
    B1[OK]-->C1[Open Dialogue UI];
    B1[OK]-->C2[Evaluate Nodes];
    C2[Evaulate Nodes]-->C2_1[Evaluate Decorators];
    C2_1[Evaluate Decorators]-->C2_2[Filter only Available Nodes];
    C2_2[Filter only Available Nodes]-->D2[For Each];
    D2[For Each Node]-->D1[Execute Decorators];
    D1[Execute Decorators]-->E1[Finish Up Data];
    E1[Finish Up Data]-->D2_1[Execute Node];
    D2_1[Execute Node]-->I1{Requires Input?};
    I1{Requires Input?}-->I1_1[Yes];
    I1{Requires Input?}-->I1_2[No];
    I1_2[No]-->F1[Start Dialogue Row Data];
    I1_1[Yes]-->I1_2_1[Wait for Selection...];
    I1_2_1[Wait for Selection]-->I1_2_1_1[Node Selected];
    I1_2_1_1[Node Selected]-->F1[Start Dialogue Row Data];
    F1[Start Dialogue Row Data]-->F2[Complete Dialogue Row Data];
    F2[Complete Dialogue Row Data]-->F3{Is Last?};
    F3{Is Last?}-->H1[Yes];
    F3{Is Last?}-->H2[No];
    H2[No]-->H2_1[Get Next Dialogue Row Data];
    H2_1[Get Next Dialogue Row Data]-- Next Dialogue Row Data -->F1[Start Dialogue Row Data];
    H1[Yes]-->H1_1[Complete Node];
    H1_1[Complete Node]-->K1{Is Last?};
    K1{Is Last?}-->K1_1[Yes];
    K1{Is Last?}-->K1_2[No];
    K1_1[Yes]-->L1[Complete Dialogue];
    K1_2[No]-- Next Dialogue Node -->D2[For Each Node];
    L1[Complete Dialogue]-->L1_1[Close Dialogue UI];
    L1[Complete Dialogue]-->L1_2[Cleanup Decorators];
    L1[Complete Dialogue]-->L1_3[Save Traversed Path];
    L1[Complete Dialogue]-->L1_4[Reset States];

    style A1 stroke:#f66,stroke-width:2px,color:#fff,stroke-dasharray: 5 5
    style B2 stroke:#f66,stroke-width:2px,color:#fff,stroke-dasharray: 5 5
    style D2 stroke:#fff,stroke-width:2px,color:#fff,stroke-dasharray: 5 5
    style C2 stroke:#ffff00,stroke-width:2px,color:#fff,stroke-dasharray: 5 5
    style C2_1 stroke:#ffff00,stroke-width:2px,color:#fff,stroke-dasharray: 5 5
    style L1_2 stroke:#ffff00,stroke-width:2px,color:#fff,stroke-dasharray: 5 5
```

</details>

## Node Types <a name="node-types"></a>
<details open>
<summary> <b><i>Node Types</i></b> </summary>

Node Type | Node Description | Node Details
-------------- | --------------  | --------------
Start Node |  * This Node will be added to the Dialogue Graph automatically when the Graph is created.<br>* This Node cannot be created manually.<br>* This Node cannot be deleted from Graph.<br>* Does not implement any logic, works as an Anchor starting point. | * Documentation
Answer Node |  * This Node represents the Player's answers.<br>* This Node requires the Player's input to be started.<br>* Requires Dialogue Data Table to work properly. | * Documentation<br>* Dialogue Data<br> * Data Preview
Complete Dialogue Node |  * This Node will complete Dialogue after the Player's input.<br>* Indicates that Dialogue can be manually closed.<br>* Requires Dialogue Data Table to work properly. | * Documentation<br>* Dialogue Data<br> * Data Preview
Lead Node |  * This Node represents NPC lines.<br>* This Node starts automatically upon reaching the Dialogue Tree.<br>* Requires Dialogue Data Table to work properly. | * Documentation<br>* Dialogue Data<br> * Data Preview
Return To Node |  * Provides the ability to return from Dialogue Node to a different one.<br>* Useful when dialogue branching disallows pin connections. | * Documentation<br>* Return Node Preview
</details>