# VP Control Panel – Pre-production Guide

> `Plugins/VPControlPanel/Content/PreProduction/BP_VPCP_PreProduction` · Unreal Engine 5.3 · panel with **Left Shift + Left Alt + Z**

Takes the pictures that a shoot needs before the shoot: every plotted camera lit, unlit and from the top, every stage template from the top / front / prop position, and one top view of all cameras per template. All pictures are 4K (3840 x 2160).

It is independent of the operator panel (`BP_VPCP_Manager`): use one or the other, or both in the same level.

## 1. Prepare the level (artist, once)

1. Place **BP_VPCP_PreProduction** in the level (or *Artist Utility > Add pre-production*).
2. **Studio template:** place **BP_VPCP_StudioTemplate** on the zero point of every stage position (chapter 6), or use your own template Blueprint (next step).
3. **Cameras:** give every cine camera a real name, for example `SHOW_s1_sh2`. Cameras that are still called *CineCameraActor…* are skipped.
4. **Own templates:** give every stage template a tag `template1`, `template2` … (the number is yours), **or** add the Blueprint of the studio's template to *Template Classes* on the actor: then every actor of that class is a template, without a tag.
5. **Optional:** a camera with the tag `tmp2` is shot with the template tagged `template2`. Without a tag the nearest fitting template is used.

Steps 3 to 5 can be done with the **Artist Utility** (section *Pre-production*).

## 2. Panel: Left Shift + Left Alt + Z

| Section | What you can do |
|---|---|
| Screenshots | All cameras, all templates, top view of all cameras, stop. Camera pictures: Lit / Unlit / Top. Template pictures: Top / Front / Prop. Session name = sub folder |
| Cameras | Pick a camera: look through it, back to the player view, screenshot of this camera only, focal length, sensor size, crop. Show / hide the names. Filter by name |
| Templates | Screenshot of one template. **Show only this one / Show all**. **Hide templates** (red) / **Show templates** (green) is one button. Preview: normal, as in a camera shot, as in a top shot |
| Views | Width and height of the top view, focal lengths of the front and prop view |

The line under the title shows the latest message. Changes in the panel last until the game ends; permanent values are set on the actor (chapter 4).

**Left Shift + Left Alt + X** opens the operator panel. Opening one panel closes the other.

### Keys

| Key | What it does |
|---|---|
| **Left Shift + Left Alt + Z** | Open / close this panel |
| **Backspace** | Stop the screenshots after the current one (also when the panel is folded) |

Everything else is a button in the panel, so nothing starts by a key pressed by mistake. Both keys can be changed in the Details panel of the actor (*Key Panel*, *Key Modifier*, *Key Cancel*). *Show At Start*: the panel is open at start.

Top views are orthographic and unlit. They show every camera as a name with its focal length and its field of view. Names of cameras that stand close together move apart. The camera top view shows the camera mesh, its lens cone and its template.

### One template at a time

Templates may overlap. During a screenshot only the template that belongs to the picture is visible; all other templates are hidden and come back afterwards. An actor that is attached to a template is hidden with it, except another template.

**Hidden means no collision:** whenever the panel hides something, its collision is switched off as well and comes back with it. Things that were already hidden or had no collision stay that way.

## 3. Where the pictures are

```
<project>/Saved/VPControlPanel/PreProduction/<SessionName>/
    Cameras/SHOW_s1_sh2  35.0mm f2.8_Lit.png  _Unlit.png  _Top.png
    Templates/North 1_Top.png  _Front.png  _Prop.png
    AllCameras_Top_North 1.png
```

Change **Session Name** for every session, otherwise pictures with the same name are overwritten.

## 4. Settings (Details panel)

| Setting | Meaning |
|---|---|
| Session Name | Sub folder |
| Camera Filter | Only cameras whose name contains this text, e.g. the project code |
| Only Labelled | Skip cameras with the default name |
| Camera Tag Prefix / Template Tag Prefix | `tmp` / `template` |
| Template Classes | Blueprints of the studio's templates (no tag needed) |
| Name Component | Text component of a template that has its name (`TemplateText`). Not found: the name of the actor. Two templates with the same name: the actor name is added |
| Lit / Unlit / Cam Top | Which camera pictures are taken |
| Top / Front / Prop | Which template views are taken |
| Res X, Y | Picture size, 3840 x 2160 |
| Under Roof, Min Top Height | Inside sets: when there is a roof (with collision) above the template, the top camera goes just below it, but not lower than Min Top Height (480 cm) |
| Top Width, Top Height | Top view: width of the picture and height of the camera in cm |
| Front / Prop Focal | Focal length of these views (36 mm sensor) |
| Front / Prop Point | Name of a component inside the template that marks the view. Not found: the Location / Rotation below, relative to the template |
| Event Cam Shot / Top Shot / Normal | Events of the template that are called by name, so that a template can hide its ceiling, doors … Templates without these events work as well |
| Settle Time / Shot Time | Waiting times. Increase Shot Time for very large pictures |

## 5. Good to know

- It works with **any** stage template: there is no reference to a certain template Blueprint. Templates are found by tag or class, their view points and events by name; everything can be changed in the Details panel.
- Streamed sub-levels are scanned again every time P, U or O is pressed.
- Console commands *HighResShot* and *viewmode* are used: not available in Shipping builds.
- Large top pictures need video memory. If a picture is missing, raise *Shot Time*.
- Works in Play In Editor and in Standalone.
- The keys (Left Shift + Left Alt + Z, Backspace) avoid the keys that move the camera (W A S D Q E C).
- Top views of an inside set are white or show the roof: the roof has no collision. Lower *Top height* in the panel (for example 600).
- A template top view is centred on its template. Use **Top view** when cameras are far away from it.

## 6. Studio template (BP_VPCP_StudioTemplate)

A placeholder of the studio that is placed in the scene: where the LED wall is and what it sees. Replace its meshes with the meshes of your studio.

| Details panel | What it does |
|---|---|
| **1 Template** > Orientation | North, North East, East, South East, South, South West, West, North West |
| Template Number | Type the number. The text on the floor (`North 1`), the picture names and the tag (`template1`) follow at once. The tag `VPCP_Template` for *Snap To Template* is added as well |
| Text Location, Text Size | Place and size of the text |
| **2 Meshes** | LED wall, LED floor, LED ceiling, turntable and three extra meshes |
| **3 Show** | Hide / show every mesh, the text, the zero point axes, the view points and the rules. Buttons *Show All Meshes* / *Hide All Meshes*. Hidden meshes have no collision |
| **4 Hide in pictures** | Meshes that are hidden only in camera / front / prop pictures, or only in top pictures (the ceiling is, so that the top view is free) |

**Rules**

1. The actor stands on the zero point of the stage. Red arrow (X) = towards the LED wall, Z = up.
2. **The pivot of every mesh is the zero point of the studio, not the centre of the mesh.** Example: an LED wall 5 m in front of and 2 m above the zero point is modelled 5 m in X and 2 m in Z; its pivot stays at 0, 0, 0.
3. Units are cm, scale 1.
4. The rules, the axes and the purple view points are visible in the editor only.

**Own studio:** duplicate the Blueprint, set your meshes in *Class Defaults* and move the components `DefaultCamPoint` (front view) and `PropLayoutCamPoint` (prop view).

The orientation is a name only: rotate the actor yourself.
