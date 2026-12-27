# VP Control Panel – Artist Utility Guide

> `Plugins/VPControlPanel/Content/Editor/EUW_VPCP_ArtistUtility` · Unreal Editor 5.3 · right-click the asset > **Run Editor Utility Widget**

Works on the **selected actors**. Every button is one undo step (**Ctrl + Z**). The result is written in the last line.

| Section | Button | What it does |
|---|---|---|
| **Groups** | Add selected | Gives the selected actors a tag, a layer and an Outliner folder with the group name (tick what you need). The tag is what *Group Hiding* of the operator panel uses |
| | Remove selected | Takes them out of the group again |
| | Select group | Selects every actor with this tag |
| **Labels** | Label selected | One text above each selected actor, attached to it |
| | Remove from selected / Remove all labels | Deletes only labels made with this tool |
| **Replace** | Replace selected | Replaces the selected actors by *Target Class*. Position, rotation, scale, name, folder, tags and sub-level are kept |
| | Replace all of Source Class | The same for every actor of *Source Class* in all visible levels. Hidden sub-levels are not touched |
| | Delete the originals | Not ticked: the originals stay where they are |
| **Pre-production** | Cameras belong to this template | Tag `tmp` + number, see the Pre-production Guide |
| | Selected is this template | Tag `template` + number |
| | Add to selected names | Puts the prefix (project code) in front of the names, only once |
| **Scene** | Scene Prep | Stores material parameter names and sub-levels on the Manager. Run it when materials or sub-levels change, then **save the level** |
| | Add operator panel / Add pre-production | Places the actor when the level has none |

Scene Prep needs no Python here. The Python version (`py import vpcp_artist; vpcp_artist.scene_prep()`) does the same.
