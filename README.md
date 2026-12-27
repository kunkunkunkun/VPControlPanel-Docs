# VP Control Panel

**Change an Unreal scene live while you shoot.** VP Control Panel is a Blueprint-only control panel for virtual production in Unreal Engine 5.3. It runs inside the game, so it works with any setup that runs the game on the render nodes (for example disguise RenderStream or nDisplay). No C++, no extra server, no Remote Control preset to maintain.

> Version 0.10 · Unreal Engine 5.3 · Blueprint-only · Windows

![Operator panel in the running game, with name labels](Docs/images/01_operator_overview.jpg)

> **Paid plugin, early release.** VP Control Panel will be sold on Fab (link follows). This page is the documentation; the plugin is not open source and not free. Version 0.10 is an early release. **Try it first:** [download the Windows demo](https://github.com/kunkunkunkun/VPControlPanel-Docs/releases/latest). See [Buy, support and license](#buy-support-and-license).

**中文说明：[README_CN.md](README_CN.md)**

## Highlights

- **AI-assisted workflow.** Tell the panel what you want in plain words, in English, Chinese or another language, and the AI assistant runs the matching panel commands. See [AI-assisted workflow](#ai-assisted-workflow).
- **English and Chinese.** Every panel has a language dropdown in its title bar: English to Chinese and back, while the game runs. See [Switch the language](#switch-the-language).
- **Live changes while the game runs.** Lights, sky, fog, materials, foliage, levels and sequences, with presets to go back to any look.
- **Pre-production tools.** 4K pictures of every camera and every studio position with one button.

**Contents:** [AI-assisted workflow](#ai-assisted-workflow) · [Switch the language](#switch-the-language) · [How to use it](#how-to-use-it) · [All hotkeys](#all-hotkeys) · [The panels](#the-panels) · [Guides](#guides) · [Buy, support and license](#buy-support-and-license)

## AI-assisted workflow

```mermaid
flowchart LR
    A["You type a request<br/>'turn on the labels and open lighting'"] --> B["AI assistant<br/>understands it"]
    B --> C["Fixed list of panel commands"]
    C --> D["The scene or the panel changes<br/>in the running game"]
    D --> E["You check the picture,<br/>fine-tune, save a preset"]
    E --> A
```

- **You stay in control.** The assistant can only use the panel's own commands. It cannot move or delete actors. When there is no command for a request, it opens the section where you can do it by hand.
- **Any language.** The request can be in English, Chinese or another language.
- **Your own key.** It uses DeepSeek with your own API key, which stays on your PC. The text you type is sent to DeepSeek, so leave out confidential details.
- **Optional.** Everything in the panel also works by hand, without AI and without internet.

VP Control Panel itself was also made with an AI-assisted workflow: designed and directed by Chris, with AI tools helping to build, test and document it.

Commands and examples: [AI assistant](#ai-assistant-left-shift--left-alt--j).

## Switch the language

| English | 中文 |
|---|---|
| ![Operator panel in English](Docs/images/en_01_lighting.jpg) | ![Operator panel in Chinese](Docs/images/cn_01_lighting.jpg) |

1. Open a panel in the running game, or the Artist Utility in the editor.
2. Pick **English** or **中文** in the dropdown of the title bar.

- **Every panel at once:** operator panel, pre-production panel, AI assistant and name labels change together while the game runs, without a restart. The Artist Utility in the editor has the same dropdown and uses the saved choice when it is opened.
- **Remembered:** the choice is saved on this computer and used at the next start.
- **Nothing else changes:** your levels, settings and presets stay as they are, because both languages use the same Blueprints.

These stay in English: names of your actors and presets, variable names, comments, the settings of Ultra Dynamic Sky / Easy Fog and the light types in the light list (`[Spot]`).

## How to use it

### 1. Install

- **From Fab** (when the product is listed there): add it to your library, then click *Install to Engine* in the Epic Games Launcher. Enable **VP Control Panel** under *Edit > Plugins*.
- **By hand:** copy the `VPControlPanel` folder into the `Plugins` folder of your project and open the project.
- **Optional adapters:** `VPControlPanel_UDS` (Ultra Dynamic Sky) and `VPControlPanel_EasyFog` (Easy Fog) are separate plugins. Enable one only when your project contains that product. Neither product is included.
- **Python:** the *Python Editor Script Plugin* has to be enabled for Scene Prep (editor only, not needed in the game).

### 2. Prepare the level (artist, in the editor)

1. Place **`BP_VPCP_Manager`** in the level, one per level. For pre-production, also place **`BP_VPCP_PreProduction`** and one **`BP_VPCP_StudioTemplate`** per stage position.
2. On the Manager, set **Cam Mover** (the actor the tracked camera is attached to) and the **MPCs** you want to control.
3. Optional: give actor groups a tag with the **Artist Utility** (*Editor/EUW_VPCP_ArtistUtility*, right-click > Run Editor Utility Widget).
4. Run **Scene Prep** once, then save the level. Enter this in the editor console:
   ```
   py import vpcp_artist; vpcp_artist.scene_prep()
   ```
   Scene Prep collects material parameters, sub-levels and templates, which a running game cannot read by itself. Run it again after big scene changes.

### 3. Shoot (operator, in the running game)

1. Start the game on the render nodes as usual (disguise RenderStream, nDisplay, Standalone, or Play in the editor for testing).
2. Press **Left Shift + Left Alt + X** and click **Update All**.
3. Change the scene. Save what you like as a **preset**, and use **Reset to scene default** to go back.
4. Press **Left Shift + Left Alt + X** again to close the panel. While the panel is open it is part of the game image, so close it before you go live.

---

## All hotkeys

| Key | Where | What it does |
|---|---|---|
| **Left Shift + Left Alt + X** | Game, anywhere | Operator panel: open / close |
| **Left Shift + Left Alt + Z** | Game, anywhere | Pre-production panel: open / close |
| **Left Shift + Left Alt + J** | Game, anywhere | AI assistant: open / close |
| **Backspace** | Game, while screenshots run | Stop the screenshots (also when the pre-production panel is folded) |
| **Alt + right-click** | Game view | Pick the actor under the cursor and open *Actor & Material* |
| **Ctrl + left-drag** | Game view | Move the picked actor (*Actor & Material*, "Ctrl + left-drag" ticked) or the foliage sphere (*Foliage*, sphere shown and "Ctrl + left-drag" ticked) |
| **Enter** | AI assistant, request box | Send the request (same as *Send*) |

There are no other keys: every other function is a button in the panels, so nothing happens by an accidental key press. The three panel keys only work with **Left Shift and Left Alt** held together.

**Change the keys:** select `BP_VPCP_Manager` in the level and set *Key Panel* (X), *Key Chat* (J), *Key Modifier* (Left Shift) and *Key Modifier 2* (Left Alt). The pre-production keys are on `BP_VPCP_PreProduction`: *Key Panel* (Z), *Key Modifier*, *Key Modifier 2* and *Key Cancel* (Backspace). Leave *Key Modifier 2* empty to use *Key Modifier* alone.

---

## The panels

### Operator panel (Left Shift + Left Alt + X)

The panel sits on the left of the game view and is semi-transparent, so the scene stays visible.

- **Top row:** *Update All* reads the scene again (lights, sky, fog, templates, sequences). *Show all / Hide all* opens or closes every section. *Show labels / Hide labels* writes the names of lights, fog / sky and actors into the view (click a label to select it). *Hide* folds the panel into its title bar.
- **Section buttons:** switch the sections on and off. *One at a time* keeps only one section open.
- **Message line:** every action reports what it did, for example "Scene default saved as preset".

| Section | What the operator can do |
|---|---|
| Sequencer | Play, stop, scrub and change the speed of the level sequences |
| Snap To Template | Move the tracked camera (Cam Mover) onto a studio template, so the stage sits at the right place in the scene |
| Lighting | Change any light: intensity, colour, temperature, radius, cone, shadows, position. Create new lights in front of the camera. Ultra Dynamic Sky sun and moon are included |
| Environment | Ultra Dynamic Sky and Easy Fog parameters, per instance or for all instances |
| MPC | Values of Material Parameter Collections |
| Actor & Material | Move, rotate, scale and hide any actor. Change the vector and scalar parameters of its material, then restore the original |
| Group Hide | Hide or show groups of actors by tag (hidden actors lose their collision as well) |
| Foliage | Hide foliage inside a sphere, or whole foliage meshes |
| Scalability | Engine quality settings per group |
| Labels | Name labels for actors in the view |
| Levels | Load and unload sub-levels |
| Presets | Save and load the state of the lighting, the environment, the actors or everything. *Reset to scene default* always goes back to the state at game start |

### Lighting

![Lighting section](Docs/images/02_lighting.jpg)

1. **Type** filters the list (point, spot, rect, directional, sky). **Light** picks one light. *Apply changes to ALL lights in the list* edits every light of the filter at once.
2. **Intensity & colour:** colour wheel with brightness, RGB values or colour temperature.
3. **Shape & mobility:** attenuation radius, source radius and cone angles. Static lights are made movable automatically.
4. **Transform:** move or rotate the selected light with a step size.
5. **Create light:** places a new light of the chosen type in front of the camera.
6. **Lighting presets:** load, update, save as new, rename, delete, reset to scene default.

### Environment

![Environment section with Easy Fog](Docs/images/03_environment.jpg)

- **System** chooses the adapter (Ultra Dynamic Sky or Easy Fog). **Instance** picks one fog volume, or all of them.
- **Colour:** colour wheel for the chosen colour parameter (tint, fog colour, sun colour ...).
- **Parameters:** every numeric parameter of the system as a slider, for example fog density, emissive or wind speed.
- Environment presets work like lighting presets.

### Snap To Template and Actor & Material

![Snap To Template and Actor & Material](Docs/images/04_snap_actor.jpg)

- **Snap To Template:** lines the physical stage's zero point up with a template in the scene. Choose the *Cam Mover* (the actor your tracked camera is attached to; found by name, or pick it from the list) and a **Template**, then press *Snap Cam Mover to template*. The message line shows the remaining distance (0 cm when correct). *Reset Cam Mover* goes back to the start position.
- **Actor & Material:** type 2+ letters of an actor name, or Alt + right-click it in the view (labels can be clicked too). Change location, rotation and scale with a step size, hide / unhide it, *Reset transform*. Pick a material slot and a vector or scalar parameter (the lists come from Scene Prep) and edit it with the colour wheel or the values; the original material can be restored.

### Foliage

![Foliage section](Docs/images/05_foliage.jpg)

Pick a foliage actor (foliage, PCG volumes, landscape grass, or *All foliage*) and hide whole meshes, or tick *Show selector sphere*, move it with Ctrl + left-drag and press *Hide foliage in sphere*. *Unhide all foliage* brings everything back.

### AI assistant (Left Shift + Left Alt + J)

![AI assistant: close all tabs, open lighting and show the labels](Docs/images/07_ai_assistant.jpg)

Type what you want in plain words, in any language, and press Enter, for example *close all tabs*, *open lighting and show the labels*, *play the sequence* or *quality low*. The assistant (DeepSeek) answers in one sentence and **runs panel commands** for you; the chat shows what was done, e.g. `[done: CLOSE_ALL]`. For a change it has no command for (*make the sky darker*) it opens the section where you do it.

| You say, for example | The AI runs |
|---|---|
| open / close lighting (any section) | `OPEN` / `CLOSE <section>` |
| close all tabs · open all sections | `CLOSE_ALL` · `SHOW_ALL` |
| close / open / fold / unfold the panel | `PANEL_CLOSE` · `PANEL_OPEN` · `PANEL_FOLD` · `PANEL_UNFOLD` |
| open / close pre-production · close the chat | `PREPRO_OPEN` · `PREPRO_CLOSE` · `CHAT_CLOSE` |
| update / rescan the scene | `UPDATE_ALL` |
| show / hide the labels | `LABELS_ON` · `LABELS_OFF` |
| show the hidden groups | `UNHIDE_GROUPS` |
| quality low / medium / high / epic / cinematic | `QUALITY_LOW` ... `QUALITY_CINEMATIC` |
| play / pause / stop the sequence | `SEQ_PLAY` · `SEQ_PAUSE` · `SEQ_STOP` |
| back to the normal view (stop looking through a camera) | `VIEW_PLAYER` |

Several commands in one request run in order. The AI only uses these panel commands: it cannot move actors, delete anything or change values you did not ask for. Its instructions are the variable *AI Prompt* in the Class Defaults of `BP_VPCP_Manager`.

- Each user sets their **own DeepSeek API key** in the window (*Save key*). It is stored only on that PC (save slot `VPCP_AIKey`), never in the level or the project. Empty box + *Save key* deletes it.
- Needs internet on the machine that runs the panel. The text you type is sent to DeepSeek, so don't write confidential details. DeepSeek is the only provider for now (`AI Url` / `AI Model` on the Manager).
- Uses the engine plugins *HTTP Blueprint* and *Json Blueprint Utilities* (enabled automatically by VP Control Panel).

### Pre-production panel (Left Shift + Left Alt + Z)

![Pre-production panel](Docs/images/06_preproduction.jpg)

This panel prepares a shoot: 4K pictures of every camera and every studio template for the shot list and the crew.

- **Screenshots:** *All cameras* takes lit, unlit and top pictures of every cine camera. *All templates* takes top, front and prop views of every studio template, one template visible at a time. *Top view* takes an overview of all cameras with their names. **Backspace** or *Stop* cancels.
- Pictures go to `Saved/VPControlPanel/PreProduction/<Session name>/`.
- **Cameras:** pick a camera, look through it, change focal length, sensor size and crop, and show the camera names in the view.
- **Templates:** pick a studio template. You can show only this template, hide all templates (collision off), or view it as camera shot or top shot.
- **Views:** size of the top view and lens of the front and prop views.

### Studio template (`BP_VPCP_StudioTemplate`)

![Studio template in the editor](Docs/images/08_studio_template.jpg)

A placeholder of the LED volume, placed once for every position where the stage will stand in the scene.

- **Meshes:** LED wall, LED floor, LED ceiling and turntable are placeholder meshes. They can be swapped for your own stage meshes, and three extra mesh slots are free.
- **Pivot:** the zero point of the physical stage. X points towards the LED wall, Z is up.
- **Number text:** the template number is written on the floor ("North 2"), so it can be read in the top-view pictures.
- **Rules text:** a how-to-use text is visible in the editor only.
- **Tags:** the template tags itself (`template<number>` and `VPCP_Template`), so Snap To Template and Pre-production find it.

| Setting | Meaning |
|---|---|
| Orientation | Eight directions (North, North East ... North West): the direction the LED wall faces in the scene. It is shown on the floor and in the picture names |
| Template Number | The actor gets the tag `template<number>` |
| Tag Prefix | Start of the tag, the same as *Template Tag Prefix* on the pre-production actor |
| Text Location / Text Size | Where the name is written (relative to the zero point) and the letter height in cm |
| Meshes | LED wall, floor, ceiling, turntable and three extra meshes. The pivot of every mesh has to be the zero point of the stage |
| Show | Which meshes, the floor text, the axes, the view arrows and the rules are visible (axes, arrows and rules: editor only) |
| Hide in Pictures | Which meshes are hidden in the camera / front / prop pictures and in the top pictures |
| Show All Meshes / Hide All Meshes | Buttons in the Details panel |

### Artist Utility (editor)

<img src="Docs/images/09_artist_utility.jpg" alt="Artist Utility" width="550">

An Editor Utility Widget for the artist: right-click `Editor/EUW_VPCP_ArtistUtility` > *Run Editor Utility Widget*. Every button works on the selected actors, and Ctrl + Z undoes it.

| Block | What it does |
|---|---|
| Groups (Tag / Layer / Folder) | Puts the selected actors into a group as a tag, layer and/or outliner folder; removes them; selects a whole group. Group Hide in the operator panel uses the tags |
| Labels in the level | Puts a text above each selected actor, attached to it; removes the labels made with this tool |
| Replace actors | Replaces the selected actors (or every actor of *Source Class* in the visible levels) with *Target Class*. Position, rotation, scale, name, folder, tags and sub-level are kept; the originals can be deleted |
| Pre-production | *Cameras belong to this template* tags the selected cameras with `tmp<number>`. *Selected is this template* tags an actor `template<number>`. *Add to selected names* puts a project code in front of the names (only once) |
| Scene | *Scene Prep* (collects material parameters and sub-levels for the game), *Add operator panel (Manager)* and *Add pre-production* place the actors when they are missing |

### All Blueprints

| Blueprint | Kind | Role |
|---|---|---|
| `BP_VPCP_Manager` | Actor, one per level | Heart of the plugin: scans the scene and does all the work (lights, actors, foliage, levels, presets, sequences, snap). It creates the operator panel. Panels call it, it never calls a panel |
| `BP_VPCP_PresetSave` | SaveGame | One saved preset |
| `BP_VPCP_LanguageSave` | SaveGame | The chosen language |
| `BP_VPCP_AISave` | SaveGame | The DeepSeek API key of this PC (slot `VPCP_AIKey`) |
| `BP_VPCP_EnvAdapterBase` | Actor | Parent of the environment adapters. Keeps the parameter list, the instances and a queue of changes |
| `BP_VPCP_Adapter_UDS` / `BP_VPCP_Adapter_EasyFog` | Actor (adapter plugins) | Read and write Ultra Dynamic Sky / Easy Fog |
| `BP_VPCP_PreProduction` | Actor | Pre-production logic: camera and template screenshots, top view, camera names |
| `BP_VPCP_StudioTemplate` | Actor | Placeholder stage, see above |
| `E_VPCP_Orientation` | Enum | Eight directions of the studio template |
| `WBP_VPCP_Main` | Widget | Operator panel: title bar, section buttons, message line, one card per section |
| `WBP_VPCP_PanelBase` | Widget (parent) | Parent of every section: finds the Manager and says when to refresh |
| `WBP_VPCP_Panel_*` | Widgets | The 11 sections: Sequencer, Snap, Lighting, Environment, MPC, Actor, GroupHide, Foliage, Scalability, Labels, Levels |
| `WBP_VPCP_PreProduction` | Widget | Pre-production panel. It only calls functions of `BP_VPCP_PreProduction` |
| `WBP_VPCP_AIChat` | Widget | AI assistant: sends the request to DeepSeek and lets the Manager run the commands of the answer (`AIDo`) |
| `WBP_VPCP_Labels` / `WBP_VPCP_Label` | Widgets | Full-screen overlay with clickable name labels (pooled) |
| `WBP_VPCP_ColorWheel`, `WBP_VPCP_EnvParamRow`, `WBP_VPCP_PresetBar`, `WBP_VPCP_LevelRow`, `WBP_VPCP_Language` | Widgets | Building blocks: colour wheel, parameter slider row, preset bar, sub-level row, language dropdown with the translations |
| `EUW_VPCP_ArtistUtility` | Editor Utility Widget | Artist Utility, see above |

---

## Guides

| Guide | For |
|---|---|
| [User Guide](Docs/VPControlPanel_User_Guide.md) | Operators and artists: every section and setting |
| [Pre-production Guide](Docs/VPControlPanel_PreProduction_Guide.md) | Camera and template screenshots, studio template |
| [Artist Utility Guide](Docs/VPControlPanel_ArtistUtility_Guide.md) | Tags, groups and Scene Prep in the editor |
| [Developer Guide](Docs/VPControlPanel_Developer_Guide.md) | Every Blueprint, function and variable; writing your own environment adapter |

---

## Buy, support and license

Copyright © 2026 Chris. All rights reserved. The full terms are in [LICENSE.md](LICENSE.md).

The price and the license tiers are on the Fab page of the product (link follows). Updates come through Fab.

### What "early release" means

Everything described on this page is built in and works in the tested setup: Unreal Engine 5.3 on Windows, in the editor and as a running game. Not tested yet: other engine versions, and every stage setup. Test the plugin in your project and on your stage before a shoot day.

### Try before you buy

A **demo program** for Windows is available: [download the demo](https://github.com/kunkunkunkun/VPControlPanel-Docs/releases/latest) (file `VPControlPanel_0.10.0_Demo.zip`, about 170 MB; unzip it and start `VPCPDemo.exe`). It runs the panel in a small sample scene, in English and Chinese, without Unreal Engine. The AI assistant is not part of the demo. The plugin itself has no free version.

### Support

| Included | Not included (separate service, on request) |
|---|---|
| Bugs in the plugin, in a supported engine version | New functions or a version for your project |
| Questions about installing and using it | Help on set, or remote help during a shoot |
| Fixes as updates on Fab | Problems in your project, stage, media server or other plugins |

Ask in the Q&A of the Fab page. Please write your engine version, what you clicked, what you expected and what happened, and add the log file (`Saved/Logs`). Remove project names and other confidential details first.

### What is not allowed

- Passing on, publishing or selling the plugin or its Blueprints, changed or unchanged, alone or inside a template or toolset. Sharing with people who work on the same project is covered by the Fab agreement.
- Using a copy that does not come from Fab without a written license.

### Third-party products

Unreal Engine, Ultra Dynamic Sky, Easy Fog, disguise RenderStream and DeepSeek belong to their owners, are not included and need their own licenses.
