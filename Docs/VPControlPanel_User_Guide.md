# VP Control Panel – Virtual Production Toolkit for Unreal Engine

> Version **0.10** · Engine **UE 5.3** · **Blueprint-only** · Runs inside the game: works with any setup that runs the game on the render nodes (for example disguise RenderStream or nDisplay)
>
> Other guides: [Pre-production](VPControlPanel_PreProduction_Guide.md) · [Artist Utility](VPControlPanel_ArtistUtility_Guide.md) · [Developer Guide](VPControlPanel_Developer_Guide.md)

VP Control Panel lets the operator change the scene **while shooting**. Drop one Manager into the level and press **Left Shift + Left Alt + X** in the game: the operator panel opens (again: it closes). **Left Shift + Left Alt + Z** opens the pre-production panel when its actor is in the level. **Left Shift + Left Alt + J** opens the AI assistant.

All are closed at start. *Show At Start*, *Key Panel*, *Key Chat*, *Key Modifier* and *Key Modifier 2* on the actors change this (Key Modifier 2 set to *None*: Left Shift alone).

| Plugin | Contents | Needs |
|---|---|---|
| `VPControlPanel` | Manager, operator panel, Scene Prep script | – |
| `VPControlPanel_UDS` (optional) | Ultra Dynamic Sky adapter | Ultra Dynamic Sky in your project |
| `VPControlPanel_EasyFog` (optional) | Easy Fog adapter | Easy Fog in your project |

Programmers: see [VPControlPanel_Developer_Guide.md](VPControlPanel_Developer_Guide.md).

Ultra Dynamic Sky and Easy Fog are **not included**. If you don't own one, disable its adapter plugin; nothing else changes.

- **Easy Fog** may be in any folder: the adapter looks for Blueprints whose name starts with `BP_EasyFog` (*Class Name* on the adapter). When a fog is changed in the panel, its own Tick stops (some versions write their material again in every frame).
- **Ultra Dynamic Sky** is expected in `/Game/Shared/AssetPacks/UltraDynamicSky`. When it is somewhere else, add a redirect to `Config/DefaultEngine.ini` and restart:

```
[CoreRedirects]
+PackageRedirects=(OldName="/Game/Shared/AssetPacks/UltraDynamicSky/",NewName="/Game/UltraDynamicSky/",MatchSubstring=true)
```

---

## 1. Who does what

| Artist (editor, before the shoot) | Operator (runtime, during the shoot) |
|---|---|
| Place `BP_VPCP_Manager` (one per level) and the adapters you use | Press **Update All** after the scene changes |
| Give groups a Tag with the Artist Utility | Hide / show groups |
| Set Cam Mover, Template Class and MPCs on the Manager | Snap, adjust lights / sky / fog / materials |
| Run **Scene Prep**, then save the level | Save and load presets; **Reset to scene default** at any time |

### Manager settings (Details panel)

| Setting | Meaning |
|---|---|
| Cam Mover | Actor your tracked camera is attached to (for example the disguise / RenderStream camera). Leave empty to find it by name |
| Cam Mover Label | Name to search for (default `CamMover`) |
| Template Tag / Template Tag Prefix / Template Class | Which actors are snap templates: the studio template, actors with a tag `template1`, `template2` …, or every actor of a class |
| MPCs | Material Parameter Collections shown in the MPC section |
| Hide Screen Messages (`bHideScreenMessages`) | On: Unreal's on-screen print messages are switched off while playing, so that they don't cover the panel. They are still written to the log |
| Hide Widgets (`HideWidgets`) | Screen widgets whose name contains this text are removed at start, for example an older control panel (default empty: none) |
| Key Panel / Key Chat / Key Modifier / Key Modifier 2 | X / J / Left Shift / Left Alt: the keys of the operator panel and the AI assistant |
| AI Url / AI Model | Where the AI assistant sends questions (default `https://api.deepseek.com/chat/completions`, `deepseek-chat`) |

### Scene Prep

A running game cannot read material parameter names or the list of sub-levels, so the editor collects them once. In the console (`Cmd` box) type:

```
py import vpcp_artist; vpcp_artist.scene_prep()
```

Save the level afterwards. Run it again when materials or sub-levels change. It needs the *Python Editor Script Plugin*.

---

## 2. The panel

- The **section buttons** at the top are on / off switches: on (bright) = the card is shown, off = the card is gone. **Show all / Hide all** switch every card; **One at a time** keeps only the last one. A click on a card's header folds it. **Hide** folds the panel **upwards into its title bar** (the labels disappear as well) and **Show** opens it again; the area below lets mouse clicks through. The mouse shortcuts are written under the title, in the visible top-left part of the screen.
- The panel is see-through so that the scene stays visible behind it.
- Both panels use the **full height** of the screen; longer sections scroll inside. Upper half only: add a Spacer with the same slot fill below `SZ_Main` (WBP_VPCP_Main); in WBP_VPCP_PreProduction set `Spc_PreBelow` to *Hidden*.
- Hide / unhide pairs are **one button**: **red = press to hide**, **green = press to unhide**.
- **Hidden means no collision:** hiding an actor, a group or foliage switches its collision off as well; showing it brings the collision back.
- Only the **latest message** is shown, in the box under the section buttons.
- **The same controls in every section:** Location, Rotation and Scale are one row each (X / Roll red, Y / Pitch green, Z / Yaw blue); colours are a colour wheel followed by one R G B (A) row. Drag a box or click and type. **Drag step** sets how far one drag step moves.

**All hotkeys** (there are no others; every other function is a button):

| Key | Where | Action |
|---|---|---|
| **Left Shift + Left Alt + X** | Game, anywhere | Operator panel: open / close |
| **Left Shift + Left Alt + Z** | Game, anywhere | Pre-production panel: open / close |
| **Left Shift + Left Alt + J** | Game, anywhere | AI assistant: open / close |
| **Backspace** | Game, while screenshots run | Stop the screenshots (also when the pre-production panel is folded) |
| **Alt + right-click** | Game view | Select the actor under the cursor and open *Actor & Material* |
| **Ctrl + left-drag** | Game view | Move the selected actor, or the foliage sphere (only when its "Ctrl + left-drag" box is ticked) |
| **Enter** | AI assistant, request box | Send the request (same as *Send*) |

The keys are settings: *Key Panel*, *Key Chat*, *Key Modifier*, *Key Modifier 2* on `BP_VPCP_Manager`; *Key Panel*, *Key Modifier*, *Key Modifier 2*, *Key Cancel* on `BP_VPCP_PreProduction`.

### Language

The dropdown in the title bar of every panel switches between **English** and **中文**. All panels in the game, their messages and the name labels change at once, while it runs. The Artist Utility (editor) reads the saved choice when it is opened. The choice is saved on this computer (save slot `VPCP_Language`). Names of actors and presets and the settings of Ultra Dynamic Sky / Easy Fog are not translated.

### AI assistant (Left Shift + Left Alt + J)

Type what you want in plain words, in any language, and press **Enter** (or *Send*), for example *close all tabs*, *open lighting and
show the labels*, *play the sequence*, *quality low*. The assistant answers in one sentence and **runs panel commands** for you; the chat
log shows what was done, e.g. `[done: CLOSE_ALL]`. For a change it has no command for (*make the sky darker*, *remove foliage*) it
opens the section where you make it yourself.

| Command | What it does |
|---|---|
| `OPEN <section>` / `CLOSE <section>` | Open / close one section of the operator panel (Pre-production opens the pre-production panel) |
| `CLOSE_ALL` / `SHOW_ALL` | Close / open every section (same as *Hide all* / *Show all*) |
| `PANEL_OPEN` / `PANEL_CLOSE` / `PANEL_FOLD` / `PANEL_UNFOLD` | Show, close, fold or unfold the operator panel |
| `PREPRO_OPEN` / `PREPRO_CLOSE` / `CHAT_CLOSE` | Pre-production panel on / off, close the chat window |
| `UPDATE_ALL` | Read the scene again (same as *Update All*) |
| `LABELS_ON` / `LABELS_OFF` | Name labels on / off |
| `UNHIDE_GROUPS` | Show every group Group Hiding has hidden |
| `QUALITY_LOW` ... `QUALITY_CINEMATIC` | Scalability of all groups |
| `SEQ_PLAY` / `SEQ_PAUSE` / `SEQ_STOP` | The first level sequence |
| `VIEW_PLAYER` | Stop looking through a camera, back to the normal view |

Several commands in one request run in order. The AI only uses these commands: it cannot move actors, delete anything or change
values you did not ask for. Its instructions are the variable **AI Prompt** in the Class Defaults of `BP_VPCP_Manager` (one line, no double quotes).

1. Create a key at **platform.deepseek.com** (API keys). DeepSeek charges per use; one question costs a fraction of a cent.
2. Paste it into the key box of the assistant and press **Save key**. It is saved **only on this PC** (save slot `VPCP_AIKey` in the
   game's SaveGames folder), never in the level or the project, so every operator uses their own key. Empty box + *Save key* deletes it.
3. Ask. The answer and the opened section appear in the chat log; errors (no key, wrong key, no internet) appear there too.

DeepSeek is the only provider for now. The window uses the engine plugins *HTTP Blueprint* and *Json Blueprint Utilities*, which
VP Control Panel enables by itself.

---

## 3. Sections

### Sequencer
Pick a sequence, then Play / Pause, Stop / Reset, Loop, scrub, play rate.

### Snap To Template
Lines the physical stage's zero point up with a plotted template.

1. **Cam Mover** shows the actor that will move. At start VP Control Panel looks for an actor whose name contains `CamMover`.
2. **Not found?** The list fills with actors whose name contains "Cam". Pick yours, or type 2+ letters in *Find actor*, then press **Use as Cam Mover**.
3. Pick a template and press **Snap Cam Mover to template**.
4. **Verify:** the message box shows the remaining distance to the template (should be 0 cm). With *Show the template axes* ticked, the template's axes are drawn for 8 seconds. *Pre-production > Look through* shows the shot.
5. **Reset Cam Mover** goes back to the start position.

> The snap writes the template transform as the Cam Mover's *relative* transform. If the Cam Mover has a moved parent, the distance will not be 0.

### Lighting
- Lists **every light in the level**: Point, Spot, Rect, Directional, Sky, lights inside Blueprints and the Sun / Moon / Sky light of Ultra Dynamic Sky. **Type** filters the list.
- Only the rows that fit the selected light are shown: on / off, cast shadows, intensity, colour wheel, temperature, volumetric scattering, attenuation, cone, rect size, source angle, transform.
- Ultra Dynamic Sky lights are changed through Ultra Dynamic Sky itself: intensity, colour and, for the Sun, Time Of Day / Yaw / Pitch.
- Attenuation, cone, source size of a *Stationary* light, and everything of a *Static* light, can only be changed after the light became *Movable*: the section does this by itself. **Reset to scene default** puts it back.
- **Apply changes to ALL lights in the list** affects the filtered list, except sky lights and Ultra Dynamic Sky.
- **Create in front of camera** adds a new light. Created lights are stored in lighting presets and recreated on load.
- Lighting presets also store the sun, moon, sky and time of day.

### Environment
1. **System**: Ultra Dynamic Sky or Easy Fog.
2. **Find instance / Instance**: choose one actor, or *All instances*.
3. **Colour**: pick a colour (Easy Fog: Tint; Ultra Dynamic Sky: Sun, Moon, Sky, Fog, Dust, Volumetric Fog, Cloud, Stars) and use the colour wheel or the R / G / B boxes.
4. Adjust the sliders. Environment presets store **every** instance.

### Material Collections (MPC)
Edit scalar and vector parameters (colour wheel or R G B A) of the collections listed on the Manager; **Default** restores one.

### Actor & Material
- Type 2+ letters (the list shows up to 50 actors), Alt + right-click, or click a label. Blueprints, including snap templates, can be selected too; the selected actor is always first in the list.
- Alt + right-click needs collision. Templates usually have none: click their label or type their name.
- Transform, hide / unhide and reset work on every actor, also when its material cannot be edited (the material rows stay empty).
- Material slot and parameter dropdowns come from Scene Prep.

### Group Hiding
One button hides / unhides every actor sharing a Tag; **Unhide all groups** restores all.

### Foliage
1. **Foliage actor**: every actor with instanced meshes (foliage, PCG volumes, landscape grass), or *All foliage*.
2. **Static mesh**: the meshes of that actor with their instance count; hidden ones are marked `[hidden]`. **Hide / Unhide all meshes** (or **this mesh** when one is chosen) switches them.
3. **Selector sphere**: tick **Show selector sphere**, move it with Ctrl + left-drag or the Centre row, set the radius, press **Hide foliage in sphere**. The button turns green while the sphere contains hidden foliage: **Unhide foliage in sphere** brings it back. Landscape grass is not affected by the sphere.
4. **Unhide all foliage** brings back everything hidden in this section.

### Labels
Names drawn on the screen that always face the viewport.

- Switch them with the **Show / Hide labels** button at the top of the panel.
- **Follow the open sections**: Environment open = fog labels, Lighting open = light labels, and so on. **Always show** adds types permanently.
- **Click a label** to select that fog, light or actor; its card opens. The thing being edited has an orange label.
- There is **no distance limit and no maximum number**: everything of the chosen types is labelled, however far away.

### Levels
Every sub-level of the scene, one row each. **Unload** (red) removes it, **Load** (green) brings it back; the lists refresh by themselves about 2 seconds later. The names come from Scene Prep. Sub-levels set to *Always Loaded* are hidden but stay in memory.

With several lighting levels, each with its own Ultra Dynamic Sky / Weather, the UDS adapter keeps every weather actor linked to a sky that is still loaded.

### Scalability
Pick a group and a quality (Low to Cinematic), then **Set Scalability**.

### Presets
Available in Lighting, Environment, Actor, and *Presets (everything)*.

| Button | Action |
|---|---|
| Load | Apply the selected preset |
| Update | Overwrite the selected preset with the current state |
| Save as new / Rename | Uses the typed name |
| Delete | Click twice to confirm |
| Reset to scene default | Back to the state at game start |

`_Default` is saved automatically at game start and cannot be changed, renamed or deleted. Presets are stored on this machine in `Saved/SaveGames`.

---

## 4. Performance

- Collapsed sections and a hidden panel do no per-frame work.
- Environment adapters tick only in the frame after a change.
- The scene is scanned only at start and on **Update All**; lists are capped at 50 entries.
- Labels: off = no cost. Measured in a large scene (824 actors, editor `-game`): fog, lights, cameras and templates about +1 ms; **all types with several hundred labels about +8 ms on the game thread** (about +2 ms per frame there). Tick only the types you need.

---

## 5. Known limitations

- Presets match actors by **level path + object name**. Renaming or replacing an actor, or renaming its level, breaks the match. Presets made before 0.6 still load (by object name only).
- In a packaged build, names shown are internal object names, not Outliner labels.
- The template axes marker is a debug drawing and does not appear in Shipping builds.
- Labels are drawn through walls.
- Unloading a sub-level that contains Ultra Dynamic Sky can make Ultra Dynamic Sky write a few *No world was found* warnings to the log (harmless).
- *Video memory has been exhausted* in red is an Unreal message (for example when the editor and the game run at the same time); it cannot be hidden by VP Control Panel.
- Only the first mesh component of an actor can be re-materialed.
- Other tools in the level that toggle actors (older Production / Manager / Selector Blueprints) keep working: remove them when things flicker or keys react twice.
- With a Chinese input method in Chinese mode, letter keys do not reach the game: switch it to English.
- **Left Alt + Left Shift** is also the Windows shortcut for switching the input language. When several keyboard languages are
  installed, pressing it may switch the language as well: turn that shortcut off (Windows Settings > Time & language > Typing >
  Advanced keyboard settings > Input language hot keys), or set *Key Modifier 2* to *None*.
- The AI assistant needs internet on the machine that runs the panel, and a DeepSeek key of the user.

---

## Changelog

| Version | Date | Notes |
|---|---|---|
| 0.1 – 0.2 | 2026-11-22 | First documentation; collapsible panel; plugin split |
| 0.5 | 2026-11-23 | Full rebuild: status lines, one-row XYZ, all light types, colour wheel, create lights, per-instance environment, preset update / rename / default, Cam Mover picker, material dropdowns, foliage sphere |
| 0.6 | 2026-11-24 | Section on / off buttons, all light types incl. Ultra Dynamic Sky, environment colour wheel, foliage mesh list, on-screen labels, unique preset names across sublevels |
| 0.7 | 2026-11-24 | See-through panel, red / green hide-unhide buttons, one message line, labels without limits, Blueprints and templates selectable, foliage sphere can be undone, Levels section |
| 0.8 | 2026-11-24 | Ultra Dynamic Weather error after level unload fixed; hints moved to the top, Hide folds upwards; same transform and colour rows in every section, colour wheel for MPC; comments in every Blueprint and script; Developer Guide |
| 0.9 | 2026-11-25 | Pre-production (camera, template and all-cameras screenshots, own panel) and Artist Utility inside the plugin; panels open with Left Shift + Left Alt + Z (pre-production) / Left Shift + Left Alt + X (operator); comment boxes and categories in every Blueprint. Cameras moved from the operator panel to pre-production; camera pictures lit / unlit / top, one template at a time, 4K; hiding also switches collision off; Template Classes; placeholder studio template |
| 0.10 | 2026-12-06 | AI assistant (Left Shift + Left Alt + J): ask in plain words, DeepSeek runs panel commands (close all tabs, labels, quality, sequence ...) or opens the section; own API key per PC. All panel keys now need Left Shift + Left Alt (Key Modifier 2) so they are not pressed by accident |
