# VP Control Panel – Developer Guide

> Version **0.10** · Unreal Engine **5.3** · Blueprint-only. The operator manual is [VPControlPanel_User_Guide.md](VPControlPanel_User_Guide.md).
>
> Chapter 5 lists every Blueprint, function, event and variable. The same texts are in the comment boxes and tooltips inside the Blueprints.

## 1. How it works

```
 operator panel  WBP_VPCP_Main
   ├─ section panels  WBP_VPCP_Panel_*      (children of WBP_VPCP_PanelBase)
   │      call functions of ▼, poll counters of ▼ in Tick
 BP_VPCP_Manager   (one per level; scans the scene, does all the work)
   │      ▲ AIDo(Verb, Arg) / AIOpen(Key)
   │   WBP_VPCP_Language in every panel: dropdown + translation. The panels write English; it shows the other language
   │   WBP_VPCP_AIChat   (Left Shift + Left Alt + J; DeepSeek answers 'DO: <commands>', the Manager runs them)
   │      calls ▼
 BP_VPCP_EnvAdapterBase
   ├─ BP_VPCP_Adapter_UDS       (plugin VPControlPanel_UDS)
   └─ BP_VPCP_Adapter_EasyFog   (plugin VPControlPanel_EasyFog)

 BP_VPCP_PreProduction      (own actor, Left Shift + Left Alt + Z)
   └─ WBP_VPCP_PreProduction
 BP_VPCP_StudioTemplate     (placeholder studio, one or more per level)
 EUW_VPCP_ArtistUtility     (editor only; writes tags, labels and the Scene Prep lists)
```

| Rule | Why |
|---|---|
| Panels call the Manager; the Manager never calls a panel (except `VPCP_Init`) | Panels can be removed or replaced freely |
| Panels notice changes by comparing **counters** (`RefreshCount`, `SelectionCount`, `MsgCount`, `PickCount`, `ReadCount`, `ChangeCount`) | No event dispatchers to bind and unbind |
| The scene is scanned only in `UpdateAll` | No per-frame search |
| Adapters tick only in the frame after a change | No cost while nothing happens |
| Panels of different actors (tag `VPCP_Panel`) close each other: function `HidePanel`, called by name | No reference between the two |
| Every operation ends with `Report(Section, Msg)` | One message line + log |
| `bLoading` is true while a panel fills its own controls | Otherwise the controls would write the values back |
| The core plugin has no reference to Ultra Dynamic Sky / Easy Fog | It works without them |

## 2. Where to find the comments

- **In the Blueprint:** every event and function is in a comment box with its description; the events of a Blueprint are grouped in coloured section boxes. Variables, functions and widgets are sorted into categories. Hover a Blueprint in the Content Browser for its purpose; hover a variable for its meaning.
- **In the scripts:** every Python file and function has a docstring.

## 3. How to change something

Edit the Blueprints as usual: every graph is commented, and the variables and functions are sorted into categories.

### Add a section
1. New widget, parent `WBP_VPCP_PanelBase`; react to `CheckRefresh` in Tick.
2. Copy the rows of an existing section (label column, slider + number, colour wheel, red / green toggle buttons), so that all sections look and behave the same.
3. Add a card and a section button for it to `WBP_VPCP_Main`. The order of the sections is also used by `ShownSections` and the labels.

### Add an environment adapter
New child of `BP_VPCP_EnvAdapterBase` with `ReadValues`, `ApplyOne`, BeginPlay (`AddParam` for every parameter) and Tick; `BP_VPCP_Adapter_EasyFog` is a short example. Override `OnLevelChange` when its actors refer to each other across levels.

## 4. Pitfalls (learned the hard way)

| Pitfall | Do this |
|---|---|
| Hiding foliage instances by shrinking them: the engine keeps culling them and they never come back | `RemoveInstances`, later `AddInstance` with the recorded transform |
| **Ultra Dynamic Weather** binds to the first sky it finds. When that sky's level is unloaded: *Accessed None: UltraDynamicSky* every frame | `RelinkWeather` in the UDS adapter, called before the unload (`OnLevelChange`) and after every rescan |
| Object names repeat across sub-levels | Presets store the path key (`FindActorByName`) |
| A viewport widget with a non-focusable button loses the first click after the panel was used | Keep the label button focusable |
| A pasted pin with the literal 0 becomes the pin's default (often 1) | Leave out "+ 0", use 0.001 for alpha |
| Pure nodes that return arrays run again for every loop step | Store the array in a variable first |
| `runner.remove_functions` / `patch82` crash UE 5.3 while that widget editor is open | Close the widget editors by hand first, or run headless: `UnrealEditor-Cmd.exe <project> -run=pythonscript -script=<file>` |
| After pasting the Manager event graph the first compile reports pin errors | *Refresh All Nodes* + *Compile* a second time |
| A *by ref* input (for example `SetFolderPath`) cannot have a typed value | Wire it (`str2name`) |
| `SpawnActorFromClass` puts the actor into the current level | Set the current level first (`ReplaceOne`) |
| A re-pasted function gets the name *Name_0* when the old one was removed but not compiled | Compile after removing |
| `DetailsView` shows every variable of the widget | `PropertiesToShow` |
| `LogStreamlineRHI: FStreamlineRHI::OnEndPIE` | Normal log line of the Streamline (DLSS) plugin, not an error |

## 5. Reference


### BP_VPCP_EnvAdapterBase

Parent of the environment adapters. Keeps the parameter list, the instances and a queue of changes. Children (UDS, Easy Fog) only know how to read and write their own actor. Ticks only after a change.  
`/VPControlPanel/Env/BP_VPCP_EnvAdapterBase`

| Function | What it does |
|---|---|
| `AddParam` | Add one parameter (name, slider range, value) to the list. Children call it in BeginPlay. Returns its index. |
| `CurrentTarget` | Instance being edited: Targets[TargetIndex]; the first one when 'All instances' (-1) is chosen. |
| `RecordState` | Remember the last known value of one instance's parameter (used by presets). |
| `QueueSet` | Queue a change (instance, parameter, value) and wake the adapter up. A newer value replaces the queued one. |
| `RequestSetParam` | Called by the UI: change a parameter of the current instance, or of every instance when TargetIndex is -1. |
| `SelectTarget` | Choose the instance to edit (-1 = all) and read its values. |
| `RequestRead` | Read the current instance again in the next frame (for the UI). |
| `FindTarget` | Index of the instance with this name (path key, or short name of old presets). -1 = not found. |
| `GetState` | Last known value of an instance's parameter, 0 when unknown. |
| `QueueByName` | Same as QueueSet, with the parameter name (presets, disguise bridge). |

| Event | What it does |
|---|---|
| `OnLevelChange` | Called by the Manager just BEFORE a sub-level is unloaded. Children override it to let go of actors in that level. |

| Variable | Meaning |
|---|---|
| `AdapterName` | Shown in the Environment panel |
| `ParamNames` | Parameter labels |
| `ParamMins` | Slider minimum per parameter |
| `ParamMaxs` | Slider maximum per parameter |
| `ParamValues` | Values of the instance shown in the UI |
| `Targets` | Every instance this adapter controls |
| `TargetIndex` | Instance edited by the UI (-1 = all instances) |
| `PendTarget` | Queued change: instance |
| `PendIndex` | Queued change: parameter index |
| `PendValue` | Queued change: value |
| `StateTarget` | Known state: instance |
| `StateParam` | Known state: parameter index |
| `StateValue` | Known state: value |
| `bReadRequested` | Child re-reads the current instance on its next tick |
| `KeepTarget` | Scratch: instance edited before a rescan |
| `bRescan` | Child looks for new instances on its next tick (after levels were loaded) |
| `ReadCount` | Incremented after each re-read (the UI rebuilds its rows) |

### BP_VPCP_PresetSave

SaveGame object of one preset. Parallel arrays: entry N of every array of a group belongs to the same thing.  
`/VPControlPanel/Core/BP_VPCP_PresetSave`

| Variable | Meaning |
|---|---|
| `PresetNames` | Only used in the index slot: list of saved preset names |
| `LightNames` | Light name (object name, or label of a light created in VP Control Panel) |
| `LightA` | X=Intensity Y=Temperature Z=UseTemperature |
| `LightColor` | Light colors |
| `LightXform` | Light transforms |
| `LightB` | X=AttenuationRadius Y=SourceRadius Z=InnerCone |
| `LightC` | X=OuterCone Y=Mobility (0 static, 1 stationary, 2 movable) Z=1 switched off |
| `LightE` | X=Volumetric scattering Y=Source angle (directional) Z=Casts shadows |
| `LightD` | X=Rect width Y=Rect height Z=Created kind (-1 scene light, 0 point .. 3 directional, -2 sky) |
| `EnvAdapters` | Adapter name per env value |
| `EnvTargets` | Instance (object name) per env value |
| `EnvParams` | Param name per env value |
| `EnvValues` | Env values |
| `ScalValues` | Quality per scalability group |
| `HiddenTagsSaved` | Tags hidden when the preset was saved |
| `ActorNames` | Edited actors (object names) |
| `ActorXforms` | Edited actor transforms |
| `ActorHidden` | Edited actor hidden state |
| `MatActors` | Material record: actor object name |
| `MatSlots` | Material record: element index |
| `MatParams` | Material record: parameter name |
| `MatValues` | Material record: value (scalar in R) |
| `MatKinds` | Material record: 0 scalar, 1 vector, -1 disabled |

### WBP_VPCP_PanelBase

Parent of all section panels: finds the Manager and tells the child when to refresh.  
`/VPControlPanel/UI/WBP_VPCP_PanelBase`

| Function | What it does |
|---|---|
| `VPCP_Init` | Called by the Manager when the panel registers: remember the Manager. |
| `CheckRefresh` | True once after every Manager.UpdateAll: the panel must rebuild its lists. |
| `CheckSelection` | True once after another actor was selected. |
| `CenterSpin` | Keep the drag range of a number box around its value, so that one drag step is always the same size. Skipped while dragging. |

| Variable | Meaning |
|---|---|
| `Manager` | Set by VPCP_Init |
| `SeenRefresh` | Last Manager RefreshCount this panel handled |
| `SeenSelection` | Last Manager SelectionCount this panel handled |

### BP_VPCP_Manager

Heart of VP Control Panel: one per level. Scans the scene, does all the work (lights, actors, foliage, levels, presets, sequences, snap) and creates the operator panel. Panels call it, it never calls a panel.  
`/VPControlPanel/Core/BP_VPCP_Manager`

| Function | What it does |
|---|---|
| `Report` | Every operation reports here: prints to the log and shows the text in the panel's message line (latest message only). |
| `NotifyRefresh` | Ask every registered panel to rebuild its lists. |
| `SetCamMover` | Use this actor as the Cam Mover (made movable) and remember its start transform for Reset. |
| `UpdateAll` | Scan the whole scene once and fill all lists: lights, foliage, sequences, templates, cameras, actors, adapters. Runs at start, on the Update All button and after a level was loaded. Never per frame. |
| `SelectActor` | Make this the edited actor. SelectionCount +1 tells the UI to open Actor & Material. |
| `GetSequencePlayer` | Player of sequence [Index], or nothing. |
| `SetTagHidden` | Hide / unhide every actor that has this Tag. |
| `UnhideAllTags` | Unhide every group. |
| `SetScalability` | Set quality of one scalability group (0 = all groups) through console variables. |
| `FindAdapter` | Environment adapter by name. |
| `SetEnvParam` | Change an environment parameter by name (used by the disguise bridge). |
| `GetPresetNames` | All preset names of a category. |
| `MarkActorEdited` | First edit of an actor: remember its original transform and visibility, so that it can be restored. |
| `FindActorByName` | Actor by its preset key (level path + object name; old presets: object name only). |
| `RecordMatParam` | Remember one material change (actor, slot, parameter, value) for presets and restore. |
| `ClearMatRecords` | Forget the material changes of one slot. |
| `ApplyMatParam` | Create the dynamic material if needed, set one scalar or vector (Kind). Returns the original material. |
| `AdapterOf` | The adapter that controls this actor (e.g. Ultra Dynamic Sky), or nothing. |
| `CompKind` | Light type: 0 point, 1 spot, 2 rect, 3 directional, 4 sky, -1 other. |
| `CompName` | Unique name (for presets) and display name (for the dropdown) of a light component. |
| `FindCompByName` | Light component by the name stored in a preset. |
| `GetCompParams` | Read all shape / flag values of a light (attenuation, cone, rect size ...). |
| `ApplyCompParams` | Write all shape / flag values of a light. Values that do not exist on this type are ignored. |
| `CreateLight` | Spawn a new light of this type. Created lights are saved in lighting presets. |
| `DestroyCreatedLights` | Remove every light made with CreateLight (before a lighting preset is loaded). |
| `RestoreActors` | Every edited actor back to its first state, original materials back. |
| `TraceVisible` | Line trace that skips hidden actors (and templates, unless bPickTemplates). Calls itself again behind a skipped actor. |
| `TraceCursor` | TraceVisible under the mouse cursor. |
| `ScreenCenterPoint` | Ground point in the middle of the screen (start position of the foliage sphere). |
| `SetFolSelector` | Show / move / resize the foliage selector sphere. |
| `MakeMovable` | Make all components of an actor movable. Static actors cannot be moved while playing otherwise. |
| `SetHiddenAll` | Hide / unhide an actor with everything attached to it (child actors of Blueprints), collision included. |
| `SphereCount` | Number of foliage instances hidden inside this sphere (decides red / green of the button). |
| `ApplyFolVis` | Hide / show the instanced mesh components of one owner (empty mesh = all of them). |
| `FolMeshList` | Fill FolMeshes / FolCounts / FolHid with the meshes of one owner (-1 = every owner). |
| `ReapplyFoliage` | Landscape grass is rebuilt around the camera: a 1 s timer hides its hidden meshes again. Runs only while something is hidden. |
| `SetFoliageMesh` | Hide / unhide one mesh (empty = all) of one owner (-1 = all) and remember it. |
| `SetPanel` | Open / close the operator panel (Left Shift + Left Alt + X). Opening it closes the panels of the other actors with the tag VPCP_Panel. |
| `HidePanel` | Called by name (timer) when another panel is opened. |
| `ApplyLabels` | Create / remove the label overlay. It only exists while labels are on and the panel is shown (no cost otherwise). |
| `SetLabels` | Labels on / off. |
| `SetLabelType` | Show labels of one type. The last index is 'follow the open sections'. |
| `PickLabel` | A label was clicked. PickCount +1 lets the matching section react; templates, actors and meshes go to SelectActor. |
| `RemoveOldWidgets` | Remove older panels (HideWidgets) from the screen so that they don't show through this one. |
| `ToggleChat` | Open / close the AI assistant window (Left Shift + Left Alt + J). Created the first time; FocusInput is called by name. |
| `AIOpen` | Called by the AI assistant: open the operator panel at the section Key (a SectionKeys entry, 'Presets' = All) and scroll it to the top, or open the pre-production panel (Key = PreProduction, by name: no reference). Returns false for an unknown key. |
| `AIDo` | Called by the AI assistant for every command of its answer (Verb + Arg, the list is in the Manager variable AIPrompt): open / close sections and panels, labels, quality, sequence, view. Returns false for an unknown verb or when it could not be done. |

| Event | What it does |
|---|---|
| `RegisterPanel` | Every section panel is registered here by the main panel. |
| `SeqPlay` | Play sequence [Index] (loop, play rate). |
| `SeqPause` | Pause sequence [Index]. |
| `SeqStop` | Stop sequence [Index] and go back to its start. |
| `SeqSeek` | Jump to a time (scrub slider). |
| `SeqSetRate` | Play rate of sequence [Index]. |
| `SnapToTemplate` | Write the template's transform as the Cam Mover's relative transform, report the remaining distance (must be 0) and optionally draw the template axes for 8 s. |
| `ResetSnap` | Cam Mover back to its start transform. |
| `HideFoliageInSphere` | Hide instances inside the sphere: their transforms are recorded, then the instances are REMOVED from the component. Do not shrink them instead: the engine keeps culling them and they never come back. |
| `UnhideAllFoliage` | Bring back every hidden instance and every hidden mesh. |
| `UnhideInSphere` | Bring back the instances hidden inside this sphere (AddInstance with the recorded transform). Backwards loop, because the restored records are removed. |
| `SetLevelShown` | Load / unload one sub-level. Before an unload the adapters are told (OnLevelChange). 2 s later everything is scanned again; the delay is retriggerable, so many clicks lead to one scan. |
| `SavePreset` | Write a preset. Category: All / Lighting / Actors / Environment. Sequence pins: 0 lights, 1 actors + materials, 2 environment, then scalability, hidden groups and the save file. |
| `LoadPreset` | Apply a preset (same categories and same order as SavePreset). Things that no longer exist are skipped. |
| `DeletePreset` | Delete a preset file. '_Default' is protected by the UI. |
| `RenamePreset` | Copy the preset to the new name, then delete the old one. |
| `ResetToDefault` | Restore the state at game start: load the '_Default' preset. |
| `Event BeginPlay` | Start:  1) panel and input  2) scan the scene twice (streamed levels arrive late)  3) save the '_Default' presets. |
| `Event EndPlay` | Switch Unreal's on-screen messages back on. |
| `Event Tick` | Key Modifier + Key Modifier 2 + Key Panel (Left Shift + Left Alt + X): operator panel on / off. Same modifiers + Key Chat (J): AI assistant on / off. |
| `Alt + Right Mouse Button` | Alt + right mouse button: select the actor under the cursor. A child actor selects its Blueprint. |

| Variable | Meaning |
|---|---|
| `CamMover` | Actor your tracked camera is attached to (for example the disguise / RenderStream camera). Found automatically by name (Cam Mover Label) or picked in the Snap section. |
| `CamMoverLabel` | Name searched for the Cam Mover at start (display name or object name contains it) |
| `SnapOffset` | Extra offset applied on top of the template transform when snapping |
| `TemplateTag` | Actors with this tag appear in Snap To Template |
| `TemplateTagPrefix` | Actors with a tag that starts with this text are templates as well (template1, template2 ...), same as pre-production |
| `TemplateClass` | Optional: every actor of this class is also a template (e.g. BP_VPCP_StudioTemplate) |
| `bCreateUI` | Create the VP Control Panel panel on BeginPlay |
| `KeyPanel` | Key: open / close the panel (together with Key Modifier) |
| `KeyModifier` | Key that has to be held for Key Panel |
| `KeyModifier2` | Second key that has to be held as well (empty: Key Modifier alone is enough) |
| `KeyChat` | Key: open / close the AI assistant (together with Key Modifier and Key Modifier 2) |
| `AIUrl` | AI assistant: chat completions address (DeepSeek) |
| `AIModel` | AI assistant: model name |
| `ChatUI` | The AI assistant window (created when it is opened for the first time) |
| `bShowAtStart` | Open the panel at start |
| `MainUI` | The operator panel |
| `bPanelOpen` | Panel is open |
| `MPCs` | Material Parameter Collections shown in the MPC section (e.g. MPC_MyScenery) |
| `PrepMat` | Scene Prep: material path per parameter record (filled by the Scene Prep utility) |
| `PrepParam` | Scene Prep: parameter name |
| `PrepKind` | Scene Prep: 0 scalar, 1 vector |
| `Panels` | Registered UI panels |
| `Sequences` | Level Sequence actors |
| `Lights` | Light actors (directional, point, spot, rect) |
| `SkyLights` | Sky light actors |
| `Adapters` | Environment adapters |
| `Templates` | Snap templates |
| `AllTags` | Every actor tag in the level |
| `Actors` | Actors with a primitive component |
| `Foliage` | Instanced foliage actors |
| `Cameras` | Cine camera actors |
| `SelectedActor` | Current actor (Alt + right-click or Actor section) |
| `CamMoverInitial` | Cam Mover relative transform before the first snap |
| `bCamMoverStored` |  |
| `HiddenTags` | Tags hidden by Group Hiding |
| `HiddenISM` | Foliage hide records: component |
| `HiddenIdx` | Foliage hide records: instance index |
| `HiddenXform` | Foliage hide records: original transform |
| `ScalCVars` | Scalability console variables |
| `TmpSave` | Scratch save object |
| `TmpLight` | Scratch: light created by CreateLight |
| `RefreshCount` | Incremented by NotifyRefresh; panels refresh when it changes |
| `SelectionCount` | Incremented by SelectActor; panels react when it changes |
| `EditedActors` | Actors changed in the Actor section (saved in Actor presets) |
| `ActorOrigXform` | Transform of each edited actor at the first edit |
| `ActorOrigHidden` | Hidden state of each edited actor at the first edit |
| `MatRecActor` | Material record: actor |
| `MatRecSlot` | Material record: element index |
| `MatRecParam` | Material record: parameter |
| `MatRecValue` | Material record: value (scalar in R) |
| `MatRecKind` | Material record: 0 scalar, 1 vector, -1 disabled |
| `MatRecOrig` | Material record: original material of the slot |
| `CreatedLights` | Lights created in VP Control Panel |
| `CreatedLabels` | Label (= preset name) of each created light |
| `CreatedCount` | Counter for created light labels |
| `FolSphere` | Foliage selector: wire sphere |
| `FolArrow` | Foliage selector: arrow above the sphere |
| `PickIgnore` | Scratch: actors skipped by TraceVisible |
| `LightComps` | Every light component in the level (lights, sky lights, lights inside Blueprints) |
| `LightOwners` | Actors that own a light component (labels) |
| `FolOwners` | Actors with instanced meshes (foliage, PCG, landscape grass) |
| `FolMeshes` | FolMeshList result: meshes of the foliage owner |
| `FolCounts` | FolMeshList result: instances per mesh |
| `FolHid` | FolMeshList result: mesh is hidden |
| `HidFolOwner` | Hidden foliage meshes: owner |
| `HidFolMesh` | Hidden foliage meshes: mesh |
| `TmpISM` | Scratch: instanced mesh components of one owner (a pure node in a loop would be re-evaluated every step) |
| `TmpComps` | Scratch: components of one actor |
| `TmpAtt` | Scratch: attached actors |
| `TmpI` | Scratch: loop counter |
| `HiddenLoc` | Foliage hide records: position (always inside the sphere that hid it) |
| `bPickTemplates` | Alt + right-click may pick snap templates; drags look through them |
| `LevelNames` | Sub-levels shown in the Levels section (filled by Scene Prep) |
| `bHideScreenMessages` | Switch the engine's on-screen messages off while playing (they cover the panel) |
| `HideWidgets` | Screen widgets whose name contains this text are removed at start (for example an older control panel). Empty: none |
| `TmpIdx` | Scratch: instance indices inside the sphere |
| `LabelsUI` | On-screen label overlay |
| `bLabels` | On-screen labels switched on |
| `LblTypes` | Label types shown; the last entry = follow the open sections |
| `LblDist` | Labels: maximum distance from the camera (cm) |
| `LblMax` | Labels: maximum number on screen |
| `ShownSections` | Sections shown in the panel (written by the UI) |
| `PickedActor` | Last thing picked in a list or by clicking its label |
| `PickKind` | Label type of PickedActor |
| `PickCount` | Incremented when a label is clicked |
| `LastMsg` | Last operation message |
| `LastMsgSection` | Section of the last message |
| `MsgCount` | Incremented by Report; the UI shows LastMsg when it changes |
| `TmpAIIndex` | Scratch: section index found by AIOpen |
| `AIPrompt` | Instructions sent to the AI with every question (one line, no double quotes) |

### BP_VPCP_AISave

SaveGame object of the AI assistant: the DeepSeek API key (save slot VPCP_AIKey, this PC only).  
`/VPControlPanel/Core/BP_VPCP_AISave`

| Variable | Meaning |
|---|---|
| `ApiKey` | DeepSeek API key (only in the save slot VPCP_AIKey on this PC) |

### WBP_VPCP_EnvParamRow

One parameter row (slider + number) of the Environment section.  
`/VPControlPanel/UI/Widgets/WBP_VPCP_EnvParamRow`

| Function | What it does |
|---|---|
| `Setup` | Called when the row is created: which adapter and which parameter it shows. |

| Event | What it does |
|---|---|
| `CE_RowSliderChanged` | Slider moved: send the value to the adapter, show it in the number box. |
| `CE_RowSpinChanged` | Number typed / dragged: send the value to the adapter, move the slider. |
| `Construct` | Runs once when the widget appears: find the Manager and connect every button, slider and dropdown to its event below. |

| Variable | Meaning |
|---|---|
| `Adapter` | Adapter that owns this parameter |
| `ParamIndex` | Index into the adapter arrays |
| `bLoading` | Guard while Setup fills the controls |
| `Manager` | VP Control Panel Manager (for status messages) |

### WBP_VPCP_ColorWheel

Colour wheel + brightness. Parents compare ChangeCount to notice a user change.  
`/VPControlPanel/UI/Widgets/WBP_VPCP_ColorWheel`

| Function | What it does |
|---|---|
| `UpdateVisuals` | Hue / Sat / Val -> Color, swatch, marker position and text. |
| `SetColor` | Show a colour without counting it as a user change. |
| `PickFromMouse` | Mouse position on the wheel -> hue and saturation. |

| Event | What it does |
|---|---|
| `CE_CWValue` | Brightness slider moved. |
| `CE_CWPressed` | Mouse pressed on the wheel: Tick follows the mouse until it is released. |
| `Construct` | Runs once when the widget appears: find the Manager and connect every button, slider and dropdown to its event below. |
| `Tick` | While the mouse is held on the wheel: follow it. |

| Variable | Meaning |
|---|---|
| `Hue` | 0..360 |
| `Sat` | 0..1 |
| `Val` | 0..1 |
| `Color` | Current colour (linear) |
| `ChangeCount` | Incremented on every user change (parents compare it) |

### WBP_VPCP_PresetBar

Preset list with Load / Update / Delete / Save as new / Rename / Reset. 'Category' selects what is saved.  
`/VPControlPanel/UI/Widgets/WBP_VPCP_PresetBar`

| Function | What it does |
|---|---|
| `RefreshPresetList` | Fill the dropdown with the presets of this category. |
| `ResetDeleteConfirm` | Delete button back to its first state (Delete needs two clicks). |

| Event | What it does |
|---|---|
| `CE_PresetPicked` | Preset picked in the dropdown. |
| `CE_PresetLoad` | Load the picked preset. |
| `CE_PresetUpdate` | Overwrite the picked preset with the current state. |
| `CE_PresetDelete` | First click asks, second click deletes. |
| `CE_PresetSaveNew` | Save the current state under the typed name. |
| `CE_PresetRename` | Rename the picked preset to the typed name. |
| `CE_PresetReset` | Reset to scene default (state at game start). |
| `Tick` | Refresh the list when presets changed. |
| `Construct` | Runs once when the widget appears: find the Manager and connect every button, slider and dropdown to its event below. |

| Variable | Meaning |
|---|---|
| `Category` | All / Lighting / Actors / Environment : what this bar saves and loads |
| `SelName` | Selected preset |
| `bConfirmDelete` | Delete was clicked once |

### WBP_VPCP_Panel_Environment

Environment section (Ultra Dynamic Sky / Easy Fog through the adapters).  
`/VPControlPanel/UI/Panels/WBP_VPCP_Panel_Environment`

| Function | What it does |
|---|---|
| `RebuildInstances` | Fill the instance dropdown (search text, max 50, optional 'All instances'). |
| `RebuildAdapters` | Fill the system dropdown with the adapters in the level. |
| `LoadColor` | Colour wheel and R G B boxes <- picked colour of the adapter. |
| `ApplyEnvColor` | Write the picked colour (three parameters R, G, B) to the adapter. |
| `RebuildRows` | Create one row per parameter. Colour triplets go to the colour dropdown instead. |

| Event | What it does |
|---|---|
| `CE_EnvUpdateAll` | Update All button. |
| `CE_EnvAdapterPicked` | Another system was picked. |
| `CE_EnvSearch` | Search text changed. |
| `CE_EnvInstancePicked` | Another instance was picked. |
| `CE_EnvColorPicked` | Another colour was picked. |
| `CE_EnvColorR` | Red box changed. |
| `CE_EnvColorG` | Green box changed. |
| `CE_EnvColorB` | Blue box changed. |
| `Tick` | Refresh lists, new adapter values, colour wheel changes, clicks on fog / sky labels. |
| `Construct` | Runs once when the widget appears: find the Manager and connect every button, slider and dropdown to its event below. |

| Variable | Meaning |
|---|---|
| `ColorIdx` | Parameter index of the R channel of every colour in the dropdown |
| `SelColor` | Colour picked in the dropdown |
| `bLoading` | Guard while the colour boxes are filled |
| `SeenCW` | Last colour wheel change handled |
| `SeenPick` | Last label click handled |
| `CurAdapter` | Adapter being edited |
| `InstList` | Instances in the dropdown (after the optional 'All instances' entry) |
| `bAllOption` | Dropdown starts with 'All instances' |
| `SeenRead` | Last adapter ReadCount shown |

### WBP_VPCP_Panel_Sequencer

Sequencer section.  
`/VPControlPanel/UI/Panels/WBP_VPCP_Panel_Sequencer`

| Event | What it does |
|---|---|
| `CE_SeqUpdateAll` | Update All button. |
| `CE_SeqPlayPause` | Play, or pause when it is playing. |
| `CE_SeqStop` | Stop / Reset. |
| `CE_SeqScrub` | Position slider moved by the user. |
| `CE_SeqSpeed` | Play rate changed. |
| `Tick` | Refresh the list; show the current time and the Play / Pause text. |
| `Construct` | Runs once when the widget appears: find the Manager and connect every button, slider and dropdown to its event below. |

| Variable | Meaning |
|---|---|
| `bUpdatingUI` | Guard: Tick is moving the slider |

### WBP_VPCP_Panel_Lighting

Lighting section: every light component of the scene.  
`/VPControlPanel/UI/Panels/WBP_VPCP_Panel_Lighting`

| Function | What it does |
|---|---|
| `RebuildLightList` | Fill the light dropdown (type filter). Keeps the current light. |
| `GetTargets` | Lights a change applies to: the picked one, or all in the list ('Apply to ALL'; never Ultra Dynamic Sky). |
| `LoadSelected` | Fill the UI from the picked light and show only the rows that fit its type. bLoading keeps this from being written back. |
| `ApplyColor` | Write a colour to the target lights, or to Ultra Dynamic Sky through its adapter. |

| Event | What it does |
|---|---|
| `CE_LightUpdateAll` | Update All button. |
| `CE_LightFilter` | Type filter changed. |
| `CE_LightSelected` | Another light was picked. |
| `CE_LightIntensity` | Intensity (Ultra Dynamic Sky: through the adapter). |
| `CE_LightVol` | Volumetric scattering. |
| `CE_Spn_LightTime` | Time of day (Ultra Dynamic Sky). |
| `CE_Spn_LightSunYaw` | Sun yaw (Ultra Dynamic Sky). |
| `CE_Spn_LightSunPitch` | Sun pitch (Ultra Dynamic Sky). |
| `CE_LightTemperature` | Colour temperature. |
| `CE_LightAttenuation` | Attenuation radius. |
| `CE_LightSourceRadius` | Source radius. |
| `CE_LightAngle` | Source angle (directional). |
| `CE_LightInnerCone` | Inner cone. |
| `CE_LightOuterCone` | Outer cone. |
| `CE_LightRectW` | Rect width. |
| `CE_LightRectH` | Rect height. |
| `CE_LightColorR` | Red box changed. |
| `CE_LightColorG` | Green box changed. |
| `CE_LightColorB` | Blue box changed. |
| `CE_LightUseTemp` | Use colour temperature on / off. |
| `CE_LightOn` | Light on / off. |
| `CE_LightShadow` | Cast shadows on / off. |
| `CE_LightMobility` | Mobility picked. |
| `CE_LightStep` | Drag step of the Location boxes. |
| `CE_Spn_LightLocX` | Location X of the picked light. |
| `CE_Spn_LightLocY` | Location Y of the picked light. |
| `CE_Spn_LightLocZ` | Location Z of the picked light. |
| `CE_Spn_LightRotR` | Rotation (roll) of the picked light. |
| `CE_Spn_LightRotP` | Rotation (pitch) of the picked light. |
| `CE_Spn_LightRotY` | Rotation (yaw) of the picked light. |
| `CE_LightCreate` | Create a light in front of the camera. |
| `Tick` | Refresh the list, colour wheel changes, clicks on light labels. |
| `Construct` | Runs once when the widget appears: find the Manager and connect every button, slider and dropdown to its event below. |

| Variable | Meaning |
|---|---|
| `CompList` | Light components shown in the dropdown (same order) |
| `CurComp` | Light component being edited |
| `CurAdapter` | Environment adapter that controls the current light (Ultra Dynamic Sky) |
| `CurPrefix` | Sun / Moon / Sky: parameter names of the adapter |
| `CurKind` | 0 point, 1 spot, 2 rect, 3 directional, 4 sky |
| `KindNames` | Labels per kind |
| `bLoading` | Guard: UI is being filled from a light |
| `TgtComps` | Scratch array used by GetTargets |
| `SeenCW` | Last colour wheel change handled |
| `SeenPick` | Last label click handled |

### WBP_VPCP_Panel_MPC

Material Parameter Collection section.  
`/VPControlPanel/UI/Panels/WBP_VPCP_Panel_MPC`

| Function | What it does |
|---|---|
| `LoadScalar` | Show the value of the picked scalar. |
| `LoadVector` | Show the value of the picked vector. |
| `LoadMpc` | Fill the parameter dropdowns of the picked collection. |

| Event | What it does |
|---|---|
| `CE_MpcPicked` | Another collection was picked. |
| `CE_MpcScalarPicked` | Another scalar was picked. |
| `CE_MpcVectorPicked` | Another vector was picked. |
| `CE_MpcScalar` | Scalar value changed. |
| `CE_MpcR` | Red changed. |
| `CE_MpcG` | Green changed. |
| `CE_MpcB` | Blue changed. |
| `CE_MpcA` | Alpha changed. |
| `CE_MpcScalarReset` | Scalar back to its default. |
| `CE_MpcVectorReset` | Vector back to its default. |
| `Tick` | Section panels: refresh when the Manager asks for it (UpdateAll), follow the colour wheel / label clicks. Collapsed sections do not tick. |
| `Construct` | Runs once when the widget appears: find the Manager and connect every button, slider and dropdown to its event below. |

| Variable | Meaning |
|---|---|
| `bLoading` | Guard while filling the UI |
| `SeenCW` | Last colour wheel change handled |

### WBP_VPCP_Panel_Scalability

Scalability section.  
`/VPControlPanel/UI/Panels/WBP_VPCP_Panel_Scalability`

| Function | What it does |
|---|---|
| `LoadCurrent` | Show the current quality of the picked group. |

| Event | What it does |
|---|---|
| `CE_ScalApply` | Set Scalability button. |
| `CE_ScalGroupChanged` | Another group was picked. |
| `Tick` | Section panels: refresh when the Manager asks for it (UpdateAll), follow the colour wheel / label clicks. Collapsed sections do not tick. |
| `Construct` | Runs once when the widget appears: find the Manager and connect every button, slider and dropdown to its event below. |

### WBP_VPCP_Panel_Snap

Snap To Template section: moves the Cam Mover to a template.  
`/VPControlPanel/UI/Panels/WBP_VPCP_Panel_Snap`

| Function | What it does |
|---|---|
| `RebuildCamList` | Actors that can be the Cam Mover (name contains 'Cam', or the typed text). |

| Event | What it does |
|---|---|
| `CE_CamSearch` | Search text changed. |
| `CE_UseCamMover` | Use the picked actor as Cam Mover. |
| `CE_Snap` | Snap the Cam Mover to the picked template. |
| `CE_SnapReset` | Cam Mover back to its start position. |
| `Tick` | Section panels: refresh when the Manager asks for it (UpdateAll), follow the colour wheel / label clicks. Collapsed sections do not tick. |
| `Construct` | Runs once when the widget appears: find the Manager and connect every button, slider and dropdown to its event below. |

| Variable | Meaning |
|---|---|
| `CamCandidates` | Actors in the Cam Mover dropdown |

### WBP_VPCP_Panel_GroupHide

Group Hiding section: hide / unhide every actor with a Tag.  
`/VPControlPanel/UI/Panels/WBP_VPCP_Panel_GroupHide`

| Function | What it does |
|---|---|
| `SyncTag` | Red 'Hide group' / green 'Unhide group' for the picked Tag. |
| `RebuildTagList` | Fill the Tag dropdown (search text). |

| Event | What it does |
|---|---|
| `CE_TagSearch` | Search text changed. |
| `CE_TagPicked` | Another Tag was picked. |
| `CE_TagHide` | Hide / unhide the group. |
| `CE_TagShowAll` | Unhide all groups. |
| `Tick` | Section panels: refresh when the Manager asks for it (UpdateAll), follow the colour wheel / label clicks. Collapsed sections do not tick. |
| `Construct` | Runs once when the widget appears: find the Manager and connect every button, slider and dropdown to its event below. |

| Variable | Meaning |
|---|---|
| `FilteredTags` | Tags shown in the dropdown (same order) |
| `CurTag` | Tag picked in the dropdown |

### WBP_VPCP_Panel_Actor

Actor & Material section: transform, visibility and material parameters of one actor.  
`/VPControlPanel/UI/Panels/WBP_VPCP_Panel_Actor`

| Function | What it does |
|---|---|
| `RebuildActorList` | Fill the actor dropdown (2+ letters, max 50). The selected actor is always first. |
| `SyncTransformUI` | Number boxes <- transform of the actor. |
| `LoadParamLists` | Material slots and parameter names (collected by Scene Prep). Empty when the material cannot be read. |
| `LoadMaterialValues` | Number boxes and wheel <- values of the picked parameters. |
| `EditSlot` | Get (or create) the dynamic material of the picked slot. |
| `LoadActor` | Fill the whole section from the selected actor. |
| `ApplyTransform` | Actor <- number boxes. First edit: remember the original (MarkActorEdited) and make it movable. |
| `ApplyVector` | Write the colour to the picked vector parameter and record it for presets. |

| Event | What it does |
|---|---|
| `CE_ActorSearch` | Search text changed. |
| `CE_ActorPicked` | Actor picked in the dropdown. |
| `CE_Spn_ActLocX` | Location X changed. |
| `CE_Spn_ActSclX` | Scale X changed. |
| `CE_Spn_ActLocY` | Location Y changed. |
| `CE_Spn_ActSclY` | Scale Y changed. |
| `CE_Spn_ActLocZ` | Location Z changed. |
| `CE_Spn_ActSclZ` | Scale Z changed. |
| `CE_Spn_ActRotR` | Rotation (roll) changed. |
| `CE_Spn_ActRotP` | Rotation (pitch) changed. |
| `CE_Spn_ActRotY` | Rotation (yaw) changed. |
| `CE_ActStep` | Drag step of the Location boxes. |
| `CE_ActorHide` | Hide / unhide the actor. |
| `CE_ActorReset` | Transform back to when the actor was selected. |
| `CE_MatSlotPicked` | Another slot was picked. |
| `CE_MatScalarPicked` | Another scalar was picked. |
| `CE_MatVectorPicked` | Another vector was picked. |
| `CE_MatRestore` | Original material back. |
| `CE_MatScalar` | Scalar value changed. |
| `CE_MatVecR` | Red changed. |
| `CE_MatVecG` | Green changed. |
| `CE_MatVecB` | Blue changed. |
| `CE_MatVecA` | Alpha changed. |
| `Tick` | Refresh, new selection, colour wheel changes, Ctrl + left-drag moves the actor. |
| `Construct` | Runs once when the widget appears: find the Manager and connect every button, slider and dropdown to its event below. |

| Variable | Meaning |
|---|---|
| `FilteredActors` | Actors shown in the dropdown (same order) |
| `CurActor` | Actor being edited |
| `InitXform` | Transform when the actor was selected |
| `bLoading` | Guard while filling the UI |
| `DMI` | Dynamic material being edited |
| `MatComp` | Mesh component of the edited material |
| `MatOriginal` | Original material of the slot |
| `MatSlotUsed` | Edited slot |
| `bDragging` | Ctrl + left mouse drag in progress |
| `SeenCW` | Last colour wheel change handled |

### WBP_VPCP_Panel_Foliage

Foliage section: hide / unhide meshes, or instances inside a sphere.  
`/VPControlPanel/UI/Panels/WBP_VPCP_Panel_Foliage`

| Function | What it does |
|---|---|
| `SyncButtons` | Text and red / green of the toggle buttons. |
| `PushSelector` | Send sphere centre and radius to the Manager. |
| `SetCenter` | Move the sphere to a point. |
| `ToScreenCenter` | Move the sphere to the middle of the screen. |
| `RebuildMeshes` | Fill the mesh dropdown of the picked owner (instance count, [hidden]). |
| `PickedMesh` | Mesh picked in the dropdown (nothing = all). |
| `RebuildOwners` | Fill the owner dropdown (actors with instanced meshes). |

| Event | What it does |
|---|---|
| `CE_FolUpdateAll` | Update All button. |
| `CE_FolOwnerPicked` | Another owner was picked. |
| `CE_FolMeshPicked` | Another mesh was picked. |
| `CE_FolMeshHide` | Hide / unhide the picked mesh (or all). |
| `CE_FolShow` | Show / hide the selector sphere. |
| `CE_FolCenterScreen` | Sphere to the middle of the screen. |
| `CE_FolToSelected` | Sphere to the selected actor. |
| `CE_Spn_FolCX` | Sphere centre X changed. |
| `CE_Spn_FolCY` | Sphere centre Y changed. |
| `CE_Spn_FolCZ` | Sphere centre Z changed. |
| `CE_Spn_FolRadius` | Sphere radius changed. |
| `CE_FolStep` | Drag step of the centre boxes. |
| `CE_FolHide` | Hide / unhide the foliage inside the sphere. |
| `CE_FolShowAll` | Unhide all foliage. |
| `Tick` | Refresh, clicks on foliage labels, Ctrl + left-drag moves the sphere. |
| `Construct` | Runs once when the widget appears: find the Manager and connect every button, slider and dropdown to its event below. |

| Variable | Meaning |
|---|---|
| `bLoading` | Guard while the centre boxes are filled |
| `bDragging` | Ctrl + left mouse drag in progress |
| `OwnerIx` | Foliage actor picked (-1 = all) |
| `MeshIx` | Static mesh picked (-1 = all) |
| `MeshList` | Meshes in the dropdown |
| `SeenPick` | Last label click handled |

### WBP_VPCP_LevelRow

One sub-level row (red Unload / green Load) of the Levels section.  
`/VPControlPanel/UI/Widgets/WBP_VPCP_LevelRow`

| Function | What it does |
|---|---|
| `SyncRow` | Red Unload / green Load, from the state of the streaming level. |
| `Setup` | Which level this row shows. |

| Event | What it does |
|---|---|
| `CE_LevelClicked` | Load / unload the level (Manager.SetLevelShown). |
| `Construct` | Runs once when the widget appears: find the Manager and connect every button, slider and dropdown to its event below. |
| `Tick` | Follow the state (a level can also be changed by the game). |

| Variable | Meaning |
|---|---|
| `LevelName` | Package name of the sub-level |
| `Level` | Streaming level |
| `bShown` | Level is visible |
| `Mgr` | VP Control Panel Manager |

### WBP_VPCP_Panel_Levels

Levels section: load / unload sub-levels.  
`/VPControlPanel/UI/Panels/WBP_VPCP_Panel_Levels`

| Function | What it does |
|---|---|
| `RebuildLevels` | One row per sub-level. The names were stored on the Manager by Scene Prep. |

| Event | What it does |
|---|---|
| `Tick` | Rebuild the rows after UpdateAll. |

| Variable | Meaning |
|---|---|
| `RowCount` | Rows built |

### WBP_VPCP_Label

One clickable on-screen name label.  
`/VPControlPanel/UI/Widgets/WBP_VPCP_Label`

| Function | What it does |
|---|---|
| `SetLabel` | Show another actor with this label (text, colour, selected or not). |

| Event | What it does |
|---|---|
| `CE_LabelClicked` | Tell the Manager (PickLabel). The button must stay focusable: otherwise the viewport takes the focus and the first click is lost. |
| `Construct` | Runs once when the widget appears: find the Manager and connect every button, slider and dropdown to its event below. |

| Variable | Meaning |
|---|---|
| `Target` | Actor shown by this label |
| `Kind` | Label type |
| `bSel` | Shown as selected |
| `Mgr` | VP Control Panel Manager |

### WBP_VPCP_Labels

Full-screen overlay with all labels. The scene is scanned a few actors per frame; labels are pooled and only moved.  
`/VPControlPanel/UI/WBP_VPCP_Labels`

| Function | What it does |
|---|---|
| `TypeOn` | Is this type shown? (ticked, or its section is open). |
| `BuildSources` | Collect the actors of all shown types. |
| `KindOf` | Label type of an actor. |
| `ScanSlice` | Check a few actors per frame (keeps the cost low). At the end of the list: FinishCycle. |
| `FinishCycle` | Give every found actor a label. Only labels that changed are rebuilt. |
| `MoveLabels` | Every frame: move the labels to their actors on the screen. Behind the camera = hidden. |

| Event | What it does |
|---|---|
| `Construct` | Runs once when the widget appears: find the Manager and connect every button, slider and dropdown to its event below. |
| `Tick` | ScanSlice + MoveLabels. |

| Variable | Meaning |
|---|---|
| `Mgr` | VP Control Panel Manager |
| `Items` | Label widgets (pooled) |
| `Src` | Actors of the enabled types (rebuilt every cycle) |
| `Cand` | Actors that own a label now |
| `NewCand` | Candidates collected in the running cycle |
| `ScanIndex` | Next source to test |
| `StopAt` | Last source to test in this frame |
| `CurA` | Source being tested |
| `LastCycle` | Time of the last label refresh |
| `Tags` | Text in front of the name, per type |
| `Colors` | Label colour per type |

### WBP_VPCP_Panel_Labels

Labels section: which types of things get a label.  
`/VPControlPanel/UI/Panels/WBP_VPCP_Panel_Labels`

| Event | What it does |
|---|---|
| `CE_Lbl0` | Checkbox 0: show labels of this type (7 = follow the open sections). |
| `CE_Lbl1` | Checkbox 1: show labels of this type (7 = follow the open sections). |
| `CE_Lbl2` | Checkbox 2: show labels of this type (7 = follow the open sections). |
| `CE_Lbl3` | Checkbox 3: show labels of this type (7 = follow the open sections). |
| `CE_Lbl4` | Checkbox 4: show labels of this type (7 = follow the open sections). |
| `CE_Lbl5` | Checkbox 5: show labels of this type (7 = follow the open sections). |
| `CE_Lbl6` | Checkbox 6: show labels of this type (7 = follow the open sections). |
| `CE_Lbl7` | Checkbox 7: show labels of this type (7 = follow the open sections). |
| `Tick` | Section panels: refresh when the Manager asks for it (UpdateAll), follow the colour wheel / label clicks. Collapsed sections do not tick. |
| `Construct` | Runs once when the widget appears: find the Manager and connect every button, slider and dropdown to its event below. |

| Variable | Meaning |
|---|---|
| `bLoading` | Guard while the controls are filled |

### WBP_VPCP_Main

The operator panel: title bar, section buttons, message line and one card per section.  
`/VPControlPanel/UI/WBP_VPCP_Main`

| Function | What it does |
|---|---|
| `SetSectionOpen` | Fold / unfold the body of a card. |
| `ShowSection` | Show / remove a card and colour its section button. |
| `SetAllSections` | Show / remove every card. |
| `OpenSection` | Show a card ('One at a time' closes the others first). |
| `ToggleCard` | Section button clicked. |
| `ToggleSection` | Card header clicked. |
| `ToggleUI` | Hide / Show button: the panel folds UP into its title bar. Labels disappear as well. |
| `ShowMessage` | Show the latest message of the Manager. |

| Event | What it does |
|---|---|
| `CE_MainUpdateAll` | Update All button. |
| `CE_MainShowAll` | Show all / Hide all button. |
| `CE_MainHideUI` | Hide / Show button. |
| `CE_MainToggle0` | Header of card 0 clicked. |
| `CE_MainQuick0` | Section button 0 clicked. |
| `CE_MainToggle1` | Header of card 1 clicked. |
| `CE_MainQuick1` | Section button 1 clicked. |
| `CE_MainToggle2` | Header of card 2 clicked. |
| `CE_MainQuick2` | Section button 2 clicked. |
| `CE_MainToggle3` | Header of card 3 clicked. |
| `CE_MainQuick3` | Section button 3 clicked. |
| `CE_MainToggle4` | Header of card 4 clicked. |
| `CE_MainQuick4` | Section button 4 clicked. |
| `CE_MainToggle5` | Header of card 5 clicked. |
| `CE_MainQuick5` | Section button 5 clicked. |
| `CE_MainToggle6` | Header of card 6 clicked. |
| `CE_MainQuick6` | Section button 6 clicked. |
| `CE_MainToggle7` | Header of card 7 clicked. |
| `CE_MainQuick7` | Section button 7 clicked. |
| `CE_MainToggle8` | Header of card 8 clicked. |
| `CE_MainQuick8` | Section button 8 clicked. |
| `CE_MainToggle9` | Header of card 9 clicked. |
| `CE_MainQuick9` | Section button 9 clicked. |
| `CE_MainToggle10` | Header of card 10 clicked. |
| `CE_MainQuick10` | Section button 10 clicked. |
| `CE_MainToggle11` | Header of card 11 clicked. |
| `CE_MainQuick11` | Section button 11 clicked. |
| `CE_MainLabels` | Show labels / Hide labels button. |
| `Construct` | Runs once:  1) collect the widgets in arrays (index = section)  2) find the Manager and register the panels 3) connect the buttons  4) open the default section. |
| `Tick` | New message, new selection (opens Actor & Material), label clicks (open their section). |

| Variable | Meaning |
|---|---|
| `Bodies` | Section bodies |
| `Headers` | Section header texts |
| `StatusTexts` | Blue status line per section |
| `Titles` | Section titles |
| `SectionKeys` | Report section per card |
| `Cards` | Section cards |
| `Chips` | Section on / off buttons |
| `bAllOn` | Show all / Hide all button |
| `SeenPick` | Last label click handled |
| `bUIHidden` | Panel folded away with the Hide button |
| `Mgr` | VP Control Panel Manager |
| `SeenMsg` | Last Manager MsgCount shown |
| `SeenSel` | Last Manager SelectionCount handled |

### BP_VPCP_Adapter_UDS

Ultra Dynamic Sky adapter. Also keeps Ultra Dynamic Weather linked to a sky when levels are loaded / unloaded.  
`/VPControlPanel_UDS/BP_VPCP_Adapter_UDS`

| Function | What it does |
|---|---|
| `RelinkWeather` | Every Ultra Dynamic Weather needs a sky. Prefer the sky of its own level, otherwise any sky that stays loaded. LeavingLevel = level that is about to be unloaded (empty = only repair empty links). Without this, Ultra Dynamic Weather reports 'Accessed None: UltraDynamicSky' every frame after an unload. |
| `ReadValues` | Fill ParamValues from one instance. |
| `ApplyOne` | Write one parameter to one instance (Index = position in the parameter list). |

| Event | What it does |
|---|---|
| `Event BeginPlay` | Find all instances, declare the parameters, remember the start values (scene default). |
| `Event Tick` | Runs only after a change:  0) new instances after a level was loaded  1) apply the queue 2) read the values for the UI  3) sleep. |
| `OnLevelChange` | A sub-level is about to be unloaded: link the weather to a sky that stays. |

| Variable | Meaning |
|---|---|
| `BestSky` | Scratch: sky for the weather being checked |
| `BestWeather` | Scratch: weather for the sky being checked |

### BP_VPCP_Adapter_EasyFog

Easy Fog adapter (applies to the fog's dynamic material).  
`/VPControlPanel_EasyFog/BP_VPCP_Adapter_EasyFog`

| Function | What it does |
|---|---|
| `FindTargets` | Found <- every actor whose Blueprint name starts with ClassName. No reference to the asset pack: any copy of it works. |
| `FindMaterial` | TmpMID <- dynamic material 0 of the component CompName (the fog card). |
| `ReadValues` | Fill ParamValues from one instance. |
| `ApplyOne` | Write one parameter to one instance (Index = position in the parameter list). |

| Event | What it does |
|---|---|
| `Event BeginPlay` | Find all instances, declare the parameters, remember the start values (scene default). |
| `Event Tick` | Runs only after a change:  0) new instances after a level was loaded  1) apply the queue 2) read the values for the UI  3) sleep. |

| Variable | Meaning |
|---|---|
| `ClassName` | Actors whose Blueprint name starts with this text are controlled |
| `CompName` | Mesh component with the material |
| `Found` | Scratch: result of FindTargets |
| `TmpMID` | Scratch: material of one instance |

### BP_VPCP_PreProduction

Pre-production: screenshots of every labelled camera and of every template (top / front / side / prop), and a top view with all cameras and their names. Driven by keys only, independent of BP_VPCP_Manager.  
`/VPControlPanel/PreProduction/BP_VPCP_PreProduction`

| Function | What it does |
|---|---|
| `Say` | Message on the screen and in the log. |
| `ScanScene` | Collect the cameras (CameraFilter, bOnlyLabelled) and the templates (actors with a tag that starts with TemplateTagPrefix). |
| `TagNumber` | Text after the prefix of the first matching tag, e.g. '2' of the tag template2. Empty = no such tag. |
| `CallTemplate` | Call an event of a template by its name (timer by function name). Templates without this event simply ignore it, so this Blueprint needs no reference to any template Blueprint. |
| `HideActor` | Hide / show an actor with everything attached to it, collision too. Only what was hidden here is shown again (tags VPCP_Hid, VPCP_Col). |
| `ApplyTemplates` | Mode 0 = normal, 1 = camera / front / prop shot, 2 = top shot. Keep = show only this template, empty = show all. |
| `HideTemplates` | Hide / unhide all templates, collision too. |
| `ShowTemplates` | Templates as chosen in the panel: preview, only one, hidden. |
| `ViewPoint` | OutLoc / OutRot <- component of the template with the name Point; when there is none: Loc / Rot relative to the template. |
| `BestTemplate` | The one template that is shown with a camera: the one chosen with 'Show only this one'; else the same number (tag), same direction as its front view, closest. |
| `ClearMarkers` | Remove all camera labels. |
| `MakeMarkers` | One label (name + focal length) and the field of view (two bars) per camera. bTop: everything at height Z so that nothing hides it, text readable from above (top of the picture = Yaw). |
| `AddJob` | Add one screenshot to the job list. Characters that are not allowed in file names become '_'. |
| `OutFolder` | Saved/VPControlPanel/PreProduction/<SessionName>/ |
| `SetShotCam` | Temporary camera: perspective view. |
| `RoofHeight` | TopZ <- camera height of a top picture: Height, or just below the lowest roof above the point (inside sets). Templates are ignored. |
| `SetTopCam` | Temporary camera: orthographic view from above, unlit, with camera labels. |
| `PrepareJob` | Set up camera, templates and labels for job JobIx (kinds: see JobKind). |
| `CameraBounds` | Smallest and largest position of all cameras and of the template of the running job (overview picture). |
| `ShootJob` | Take the screenshot of job JobIx (console command HighResShot). |
| `ClearJobs` | Empty the job list. |
| `Finish` | Everything back to normal: labels, templates, view mode, player view. |
| `AddCamJob` | Job list: lit, unlit and top picture of this camera (bLit, bUnlit, bCamTop). File name = name, focal length, aperture. |
| `AddTemplateJobs` | Job list: the ticked views (bTop, bFront, bProp) of this template. |
| `CamInfo` | Lens, aperture, position and templates of one camera (text of the panel). |
| `ViewCamera` | Look through a camera. Nothing happens while screenshots run. |
| `ViewPlayer` | Back to the player view. |
| `SetPreview` | 0 normal, 1 as in a camera shot, 2 as in a top shot, 3 templates hidden. |
| `SetSolo` | Show only one template (index of the list), -1 = all. |
| `SetLens` | Focal length, sensor size and crop of a camera. |
| `SetPanel` | Open / close the panel. It is created when it is opened for the first time. Opening it closes the panels of the other actors with the tag VPCP_Panel. |
| `HidePanel` | Called by name (timer) when another panel is opened. |
| `ShowPanel` | Open the panel. Called by name by the AI assistant (Manager.AIOpen). |

| Event | What it does |
|---|---|
| `StartCameras` | Panel: lit, unlit and top picture of every camera. |
| `StartTemplates` | Panel: top, front and prop view of every template (bTop, bFront, bProp). Only this template is visible. |
| `StartOneCamera` | Panel: screenshot of one camera. |
| `StartOneTemplate` | Panel: screenshots of one template. |
| `StartOverview` | Panel: top view of all cameras with their names, one picture per template. |
| `RunNext` | Job loop: prepare - wait SettleTime - shoot - wait ShotTime - next job. No jobs left: Finish. |
| `Cancel` | Key Cancel (Backspace): the running screenshot ends, the rest is skipped. |
| `ToggleLabels` | Panel: camera labels on / off. |
| `Event BeginPlay` | Spawn the temporary camera, wait for streamed levels, scan the scene, show the keys. |
| `Event EndPlay` | On-screen messages back on. |
| `Event Tick` | Key Modifier + Key Modifier 2 + Key Panel (Left Shift + Left Alt + Z): panel. Key Cancel (Backspace) stops running screenshots. Everything else is a button in the panel. The keys are variables (category Keys in the Details panel), so they can be changed without editing the graph. |

| Variable | Meaning |
|---|---|
| `SessionName` | Sub folder of Saved/VPControlPanel/PreProduction. Change it for every session |
| `CameraFilter` | Only cameras whose name contains this text (for example the project code). Empty = all |
| `bOnlyLabelled` | Skip cameras that still have the default name (CineCameraActor...) |
| `CameraTagPrefix` | A camera with the tag tmp2 is shot with the templates tagged template2 only |
| `TemplateTagPrefix` | Actors with a tag that starts with this text are templates (template1, template2 ...) |
| `bTop` | Template shots: top view, with every camera and its name |
| `bFront` | Template shots: front view |
| `bProp` | Template shots: prop layout view |
| `ResX` | Width of the pictures |
| `ResY` | Height of the pictures |
| `TopWidth` | Top shots: width of the picture in cm |
| `TopHeight` | Top shots: camera height above the template in cm |
| `FrontFocal` | Focal length of the front view (36 mm sensor) |
| `PropFocal` | Focal length of the prop layout view (36 mm sensor) |
| `FrontPoint` | Component of the template that marks the front view. Not found = FrontLocation / FrontRotation |
| `PropPoint` | Component of the template that marks the prop view. Not found = PropLocation / PropRotation |
| `FrontLocation` | Front view, relative to the template |
| `FrontRotation` | Front view, relative to the template |
| `PropLocation` | Prop view, relative to the template |
| `PropRotation` | Prop view, relative to the template |
| `EventCamShot` | Event of the template called before a camera / front / prop shot |
| `EventTopShot` | Event of the template called before a top shot |
| `EventNormal` | Event of the template called when everything is done |
| `SettleTime` | Seconds between moving the camera and the screenshot |
| `ShotTime` | Seconds after a screenshot (increase it for big resolutions) |
| `KeyCancel` | Key: stop the screenshots (also when the panel is folded) |
| `Cams` | Cameras that are shot |
| `Templates` | Templates in the level |
| `JobKind` | Jobs: what to shoot (0 camera lit, 1 top, 2 front, 3 camera unlit, 4 prop, 5 all cameras, 6 camera top) |
| `JobObj` | Jobs: camera or template |
| `JobFile` | Jobs: file name below the session folder |
| `JobIx` | Job that is running |
| `bBusy` | Screenshots are running |
| `ShotCam` | Temporary camera of top / front / prop shots |
| `Markers` | Camera labels in the level |
| `bMarkers` | Labels switched on with the key |
| `TmpActors` | Scratch |
| `TmpComps` | Scratch |
| `TmpNo` | Scratch: template number of a camera |
| `OutLoc` | Scratch: view point |
| `OutRot` | Scratch: view point |
| `MinP` | Scratch: smallest camera position |
| `MaxP` | Scratch: largest camera position |
| `Last` | Scratch: last spawned marker |
| `LabelPos` | Scratch: position of the next label |
| `LabelSpots` | Scratch: positions of the labels, so that labels of close cameras do not overlap |
| `KeyPanel` | Key: open / close the panel (together with Key Modifier) |
| `KeyModifier` | Key that has to be held for Key Panel |
| `KeyModifier2` | Second key that has to be held as well (empty: Key Modifier alone is enough) |
| `bShowAtStart` | Open the panel at start |
| `bHideScreenMessages` | Switch the engine's on-screen messages off while playing (they would be in the pictures) |
| `PanelUI` | The panel (created when it is opened for the first time) |
| `bPanelOpen` | Panel is open |
| `PreviewMode` | 0 normal, 1 camera shot, 2 top shot, 3 templates hidden |
| `LastMsg` | Last message |
| `MsgCount` | Incremented with every message (the panel compares it) |
| `RefreshCount` | Incremented after every scan (the panel compares it) |
| `TemplateClasses` | Template Blueprints of the studio: every actor of these classes is a template (no tag needed) |
| `bLit` | Camera shots: lit picture |
| `bUnlit` | Camera shots: unlit picture |
| `bCamTop` | Camera shots: top view with the camera and its template |
| `SoloTpl` | Only this template is shown (none = all) |
| `ActiveCam` | Camera of the running top view (none = every camera) |
| `BestTpl` | Scratch: best template of a camera |
| `BestScore` | Scratch: score of BestTpl |
| `bUnderRoof` | Top shots: when there is a roof above the template, the camera goes below it (inside pictures) |
| `MinTopHeight` | Top shots: lowest camera height above the template in cm (above the LED wall) |
| `TopZ` | Scratch: camera height of the running top shot |
| `TmpMin` | Scratch: lowest camera height (above the visible parts of the template) |
| `TmpTpl` | Scratch: template of the running top shot |
| `TmpRef` | Scratch: point whose roof is searched |
| `NameComponent` | Text component of a template that has its name (pictures, dropdown). Not found = name of the actor |
| `TemplateNames` | Names of Templates, for example North 1 |
| `TmpName` | Scratch: name of a template |

### WBP_VPCP_PreProduction

Panel of BP_VPCP_PreProduction (Left Shift + Left Alt + Z). It only calls functions of the Blueprint.  
`/VPControlPanel/PreProduction/WBP_VPCP_PreProduction`

| Function | What it does |
|---|---|
| `LoadSettings` | Controls <- settings of the Blueprint (once, when the panel is created). |
| `ShowInfo` | Camera info, output folder, names button. |
| `FillLists` | Dropdowns <- scan result. The selected entry stays selected when it still exists. |

| Event | What it does |
|---|---|
| `CE_PreClose` | Close the panel. |
| `CE_PCams` | Screenshots of all cameras. |
| `CE_PTpls` | Screenshots of all templates. |
| `CE_PTopAll` | Top view of all cameras. |
| `CE_PStop` | Stop after the running screenshot. |
| `CE_PPlayer` | Player view. |
| `CE_PScan` | Search cameras and templates again. |
| `CE_PView` | Look through the selected camera. |
| `CE_POneCam` | Screenshot of the selected camera. |
| `CE_POneTpl` | Screenshots of the selected template. |
| `CE_PSolo` | Show only the selected template. |
| `CE_PAll` | Show all templates. |
| `CE_PHide` | Hide / show all templates. |
| `CE_PFocal` | Lens of the selected camera. |
| `CE_PSensorW` | Lens of the selected camera. |
| `CE_PSensorH` | Lens of the selected camera. |
| `CE_PCrop` | Lens of the selected camera. |
| `CE_PPrev0` | Templates: normal. |
| `CE_PPrev1` | Templates: as in a camera shot. |
| `CE_PPrev2` | Templates: as in a top shot. |
| `CE_PLabels` | Camera names in the level on / off. |
| `CE_PCamPick` | Another camera was picked: show its info. |
| `CE_PSession` | Session name -> Blueprint. |
| `CE_PFilter` | Camera filter -> Blueprint, scan again. |
| `CE_PLit` | Camera picture on / off. |
| `CE_PUnlit` | Camera picture on / off. |
| `CE_PCamTop` | Camera picture on / off. |
| `CE_PTop` | Template view on / off. |
| `CE_PFront` | Template view on / off. |
| `CE_PProp` | Template view on / off. |
| `CE_POnly` | Only labelled cameras -> Blueprint, scan again. |
| `CE_PTopWidth` | Top view: width in cm. |
| `CE_PTopHeight` | Top view: height of the camera in cm. |
| `CE_PFrontFocal` | Focal length of the front view. |
| `CE_PPropFocal` | Focal length of the prop view. |
| `Construct` | Find the Blueprint, fill the controls, bind the buttons. |
| `Tick` | Message line and lists: two integer compares per frame, nothing while the panel is closed. |

| Variable | Meaning |
|---|---|
| `Pre` | BP_VPCP_PreProduction |
| `SeenMsg` | Last MsgCount shown |
| `SeenRefresh` | Last RefreshCount shown |
| `OldPick` | Scratch: selected entry |
| `bLoading` | Controls are being filled: do not write back |

### EUW_VPCP_ArtistUtility

Editor tool for artists (right-click > Run Editor Utility Widget): groups, labels, replace actors, pre-production tags, Scene Prep. Works on the selected actors; every button can be undone with Ctrl + Z.  
`/VPControlPanel/Editor/EUW_VPCP_ArtistUtility`

| Function | What it does |
|---|---|
| `GetSelection` | Sel <- selected actors. Returns how many. |
| `SetNumberTag` | Replace the tag that starts with Prefix by Prefix + No, e.g. tmp1 -> tmp2. |
| `RemoveLabelsOf` | Delete the labels attached to this actor. |
| `ReplaceOne` | Spawn TargetClass in place of one actor: transform, name, folder and tags are kept. The original is deleted when ticked. |
| `PrepMaterial` | Store the scalar and vector parameter names of one material (once per material). |
| `ScenePrep` | Collect the parameter names of all materials and the sub-levels, store them on the Manager. A running game cannot read them itself. |

| Event | What it does |
|---|---|
| `CE_GrpAdd` | Add the selected actors to the group: tag, layer, folder. |
| `CE_GrpRemove` | Take the selected actors out of the group. |
| `CE_GrpSelect` | Select every actor with the group's tag. |
| `CE_LblAdd` | One text label above every selected actor, attached to it. |
| `CE_LblRemove` | Remove the labels of the selected actors. |
| `CE_LblRemoveAll` | Remove all labels made with this tool. |
| `CE_RepSel` | Replace the selected actors by TargetClass. |
| `CE_RepAll` | Replace every actor of SourceClass by TargetClass. |
| `CE_PreCam` | Selected cameras belong to this template (tag tmp + number). |
| `CE_PreTmp` | Selected actors are this template (tag template + number). |
| `CE_Prefix` | Put the prefix in front of the selected names (once). |
| `CE_Prep` | Scene Prep. |
| `CE_AddMgr` | Place BP_VPCP_Manager when there is none. |
| `CE_AddPre` | Place BP_VPCP_PreProduction when there is none. |
| `Construct` | Connect every button; show SourceClass / TargetClass in the details view. |

| Variable | Meaning |
|---|---|
| `SourceClass` | Replace all of Source Class: class to replace |
| `TargetClass` | Class of the new actors |
| `Sel` | Actors a button works on |
| `TmpTags` | Scratch |
| `TmpAtt` | Scratch |
| `TmpMats` | Scratch |
| `SeenMats` | Scratch: materials already stored |
| `TmpNames` | Scratch |
| `PMat` | Scene Prep: material path per record |
| `PParam` | Scene Prep: parameter name per record |
| `PKind` | Scene Prep: 0 scalar, 1 vector |
| `PLevels` | Scene Prep: sub-levels |
| `NewActor` | Scratch: last spawned actor |
| `OldLevel` | Scratch: level that was current before Replace |

### BP_VPCP_StudioTemplate

Placeholder of a studio (LED wall, floor, ceiling, turntable): orientation, number and meshes are set in the Details panel. The pivot of every mesh is the zero point of the studio.  
`/VPControlPanel/PreProduction/BP_VPCP_StudioTemplate`

| Function | What it does |
|---|---|
| `SetPart` | One mesh: mesh and visibility. Mode 1 = camera picture, 2 = top picture. Hidden = no mesh, so there is no collision. |
| `ApplyTags` | Tags of the actor: template<number> (pre-production) and VPCP_Template (Snap To Template). Other tags stay. |
| `Refresh` | Apply everything of the Details panel: text, tags, meshes, visibility. Mode 0 normal, 1 camera picture, 2 top picture. Called by the Construction Script, so every change is visible in the editor at once. |
| `ShowAllMeshes` | Button in the Details panel: show every mesh. |
| `HideAllMeshes` | Button in the Details panel: hide every mesh. |

| Event | What it does |
|---|---|
| `Unhide All Assets` | Called by pre-production (by name) when the pictures are done. |
| `Hide For Cam Shot` | Called by pre-production (by name) before a camera, front or prop picture. |
| `Hide For Template Shot` | Called by pre-production (by name) before a top picture. |

| Variable | Meaning |
|---|---|
| `Orientation` | Direction the LED wall faces in the scene (shown on the floor and in the picture names) |
| `TemplateNumber` | Number of the template. The actor gets the tag template<number> |
| `TagPrefix` | Start of the tag. Same as Template Tag Prefix of BP_VPCP_PreProduction |
| `TextLocation` | Place of the text, relative to the zero point |
| `TextSize` | Height of the letters in cm |
| `TemplateName` | Result: orientation and number, for example North 1 |
| `MeshLEDWall` | LED wall. The pivot of the mesh has to be the zero point of the studio |
| `MeshLEDFloor` | LED floor. The pivot of the mesh has to be the zero point of the studio |
| `MeshLEDCeiling` | LED ceiling. The pivot of the mesh has to be the zero point of the studio |
| `MeshTurntable` | Turntable. The pivot of the mesh has to be the zero point of the studio |
| `MeshExtra1` | Extra mesh 1 (side walls, barriers ...). The pivot of the mesh has to be the zero point of the studio |
| `MeshExtra2` | Extra mesh 2. The pivot of the mesh has to be the zero point of the studio |
| `MeshExtra3` | Extra mesh 3. The pivot of the mesh has to be the zero point of the studio |
| `ShowLEDWall` | Show: LED wall |
| `ShowLEDFloor` | Show: LED floor |
| `ShowLEDCeiling` | Show: LED ceiling |
| `ShowTurntable` | Show: Turntable |
| `ShowExtra1` | Show: Extra mesh 1 (side walls, barriers ...) |
| `ShowExtra2` | Show: Extra mesh 2 |
| `ShowExtra3` | Show: Extra mesh 3 |
| `ShowText` | Show the orientation and the number on the floor |
| `ShowAxes` | Show the zero point (editor only): red X, green Y, blue Z |
| `ShowViewPoints` | Show the arrows of the front and the prop view (editor only). Move them to change the pictures |
| `ShowRules` | Show the rules (editor only) |
| `MeshCollision` | Collision of the visible meshes. Hidden meshes never have collision |
| `HideInCamLEDWall` | Hidden in camera, front and prop pictures: LED wall |
| `HideInCamLEDFloor` | Hidden in camera, front and prop pictures: LED floor |
| `HideInCamLEDCeiling` | Hidden in camera, front and prop pictures: LED ceiling |
| `HideInCamTurntable` | Hidden in camera, front and prop pictures: Turntable |
| `HideInCamExtra1` | Hidden in camera, front and prop pictures: Extra mesh 1 (side walls, barriers ...) |
| `HideInCamExtra2` | Hidden in camera, front and prop pictures: Extra mesh 2 |
| `HideInCamExtra3` | Hidden in camera, front and prop pictures: Extra mesh 3 |
| `HideInTopLEDWall` | Hidden in top pictures: LED wall |
| `HideInTopLEDFloor` | Hidden in top pictures: LED floor |
| `HideInTopLEDCeiling` | Hidden in top pictures: LED ceiling |
| `HideInTopTurntable` | Hidden in top pictures: Turntable |
| `HideInTopExtra1` | Hidden in top pictures: Extra mesh 1 (side walls, barriers ...) |
| `HideInTopExtra2` | Hidden in top pictures: Extra mesh 2 |
| `HideInTopExtra3` | Hidden in top pictures: Extra mesh 3 |
| `TmpTags` | Scratch: copy of the tags |

### WBP_VPCP_AIChat

AI assistant window (Left Shift + Left Alt + J): the operator types what they want, DeepSeek answers with panel commands (DO: ...), the Manager runs them with AIDo. It only uses panel commands, it does not edit the scene by itself.  
`/VPControlPanel/UI/WBP_VPCP_AIChat`

| Function | What it does |
|---|---|
| `AddLine` | Append a line to the chat log (keeps the last 6000 characters) and scroll to the end. |
| `JsonField` | Value of  "Field":"..."  in a JSON text, still JSON-escaped (escaped quotes become '). bFound false when the field is missing. |
| `HandleReply` | Answer of DeepSeek: line 1 'DO: <command>; <command>' -> Manager.AIDo for each, line 2 + what was done -> chat log. No answer: the server's error message. |
| `LoadKey` | ApiKey <- save slot VPCP_AIKey; key box and key line. |
| `ShowKeyState` | Key line under the key box. |
| `SaveKey` | Key box -> save slot VPCP_AIKey (empty box deletes the slot). |
| `FocusInput` | Keyboard focus into the question box (called by name by Manager.ToggleChat). |
| `SetBusy` | A question is on its way: Send button and status line. |

| Event | What it does |
|---|---|
| `CE_AIClose` | Close the window. |
| `CE_AISaveKey` | Save the key. |
| `CE_AISend` | Send the question. |
| `CE_AIEnter` | Enter in the question box sends it. |
| `AskAI` | Question -> chat log, JSON request (Manager.AIPrompt + question) -> DeepSeek (Http Request node). Success: HandleReply. Error: no connection. |
| `Construct` | Find the Manager, load the key, show the keys, bind the buttons and Enter. |

| Variable | Meaning |
|---|---|
| `Mgr` | VP Control Panel Manager |
| `ApiKey` | DeepSeek API key (loaded from the save slot VPCP_AIKey) |
| `ChatLog` | Text of the chat log |
| `bBusy` | A question is on its way |
| `Hdr` | HTTP headers of the request |
| `Reply` | Scratch: raw answer of the server |
| `TmpField` | Scratch: text after the field name |
| `TmpDone` | Scratch: commands run for the last answer |

### Level Blueprint (disguise bridge)

Optional disguise bridge (level Blueprint): exposes VP Control Panel to RenderStream remote parameters.  
`LEVEL`

| Event | What it does |
|---|---|
| `Event BeginPlay` | disguise bridge: find the Manager. |
| `Event Tick` | disguise bridge: forward changed remote parameters to the Manager. |

| Variable | Meaning |
|---|---|
| `Bridge var VP_SequenceIndex` | disguise / RenderStream parameter: Sequence index (0 = first) |
| `Bridge var Last_VP_SequenceIndex` | internal: last applied value |
| `Bridge var VP_SequencePlay` | disguise / RenderStream parameter: 1 = play, 0 = pause |
| `Bridge var Last_VP_SequencePlay` | internal: last applied value |
| `Bridge var VP_SequencePosition` | disguise / RenderStream parameter: 0..1 jumps the sequence; -1 = ignore |
| `Bridge var Last_VP_SequencePosition` | internal: last applied value |
| `Bridge var VP_TemplateIndex` | disguise / RenderStream parameter: Snap to template index; -1 = ignore |
| `Bridge var Last_VP_TemplateIndex` | internal: last applied value |
| `Bridge var VP_TimeOfDay` | disguise / RenderStream parameter: UDS Time Of Day (0-2400); -1 = ignore |
| `Bridge var Last_VP_TimeOfDay` | internal: last applied value |
| `Bridge var VP_Manager` | internal |

### WBP_VPCP_Language

Language switch: the dropdown in the title bars and the translation of the panel it sits in. The panels themselves stay English.  
`/VPControlPanel/UI/Widgets/WBP_VPCP_Language`

| Function | What it does |
|---|---|
| `Translate` | One text in the language in use: the whole text (Words), then the phrases inside it when bParts is set (Phrases, longest first). English = as it is. |
| `SwapParts` | Entry of a dropdown that the logic fills (All foliage ( ...), from any language to the language in use. |
| `Collect` | Once: climb to the root of the panel and list its texts, hints and dropdowns. Texts that the logic changes go to Live. |
| `TranslateLive` | Messages, toggle buttons and filled dropdowns: whatever is not what was shown last came from the logic and is translated. bAll = everything again. |
| `TranslateTags` | On-screen labels: type in front of the names (LIGHT, CAM ...). The labels are written again in their next cycle. |
| `Apply` | Translate this panel to a language (index in Languages, 0 = English: the original texts back). |
| `LoadLanguage` | Language of the save slot VPCP_Language, 0 when there is none. |
| `SaveLanguage` | Keep the choice in the save slot VPCP_Language (this PC). |
| `SetLanguage` | Translate this panel and keep watching its live texts while the language is not English. |

| Event | What it does |
|---|---|
| `CE_LanguagePicked` | Dropdown: save the choice and send it to every panel that exists. |
| `StartLanguage` | One frame after Construct: the saved language for panels whose dropdowns have fixed entries. |
| `WatchTexts` | Every frame while another language is on, also when this widget is scrolled out of view (Tick stops there). |
| `PreConstruct` | Dropdown only where bDropdown is set (title bars). |
| `Construct` | Fill the dropdown, load the saved language. English: nothing else happens. |
| `Tick` | Another language: translate new messages before they are drawn (runs after the Tick of the panel). |
