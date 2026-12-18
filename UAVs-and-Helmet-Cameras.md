# UAVs and Helmet Cameras

Fieldlink provides two different viewing workflows. **UAV** finds eligible friendly drones and connects you to Arma's native UAV terminal. **Helmet Cameras** displays a live view from an equipped member of your actual squad inside the tablet.

Both apps are available to normal logged-in tablet roles. They do not require a Battlefield Commander role, although UAV access follows your selected branch even when you are Commander.

## Use the UAV app

1. Carry a **Fieldlink Communications Tablet** and equip a compatible UAV terminal in the GPS slot.
2. Log in with the branch appropriate to the drone, then open **UAV**.
3. Use **Refresh** if needed. Inspect the drone's name, group, fuel, condition, distance and reported operators.
4. Choose **Locate on BFT** to view its position snapshot, or **Connect** to connect your terminal.
5. Choose **Open terminal** to close the tablet and open Arma's native UAV interface for cameras, waypoints and controls.
6. Release any active remote-control seat before using **Disconnect terminal** in the tablet app.

The app does not supply a UAV terminal, embed a separate UAV camera panel, or force another operator out of a control seat. Native terminal compatibility and mission connection restrictions still apply. A successful connection is not proof that every flight or gunner seat is available.

### Which drones appear?

| Selected branch | Default category |
| --- | --- |
| Infantry | Darter-style quadcopters inheriting `UAV_01_base_F` |
| Armor | Unmanned `LandVehicle` vehicles |
| Air | Unmanned `Air` vehicles excluding `UAV_01_base_F` quadcopters |

A candidate must be alive, recognized by `unitIsUAV`, and have exactly the same resolved side as the player's group. Merely being allied through side relations is not enough. Spawn/place drones with their AI crews so the engine can resolve their side and operate them; an empty drone with no matching side can be excluded.

The directory is sorted by distance and returns up to **64 nearest matching drones**, with a total count. It is not limited to your squad. Fuel/condition values are snapshots, and an operator label is not a reservation. The server and client recheck eligibility before connecting or opening the terminal.

### Additional drone classes

Under **Configure Addons > Fieldlink Tablet > UAV**, mission/server settings can add drone classes to each branch. These additions are cumulative with the defaults, not replacements. The same class can be available to multiple branches.

Classes still need to be real UAVs, alive and on the correct side. Listing an ordinary aircraft, tank or enemy drone does not bypass those checks. An added class also does not bypass native terminal restrictions.

## Use Helmet Cameras

1. Give the source unit a **Fieldlink Helmet Camera** (`fieldlink_helmetCamera`) in its inventory.
2. On the viewing player's PC, enable **Picture-in-Picture** in Arma's video settings.
3. Carry a tablet, log in, and open **Helmet Cameras**.
4. Select a listed squad member to start viewing. The list can include fireteam information and a self label.
5. Choose **Stop viewing**, leave the app, or close the tablet to stop the feed.

The source must be alive, on the same side and in the viewer's **actual Arma group**. A company/platoon relationship in OrBat, a Mechanized attachment, or a shared marker audience does not grant camera access to another group.

The source needs neither a specific helmet nor a tablet. Equipped AI squadmates and self-view are supported. The camera follows the source's eye direction with a small position offset. It does not add a visible helmet attachment.

The viewer must remain alive with an available tablet and authenticated role. Losing source eligibility, changing groups, removing the camera item or leaving the app stops the feed. The list considers up to the first 128 units in the actual group.

This is a live rendered view. There are no recording, replay, zoom, thermal or night-vision controls in this app. Its feed is separate from the UAV terminal and from audio/radio reception.

## Mission setup and config attributes

There is no dedicated UAV or Helmet Camera Eden module and no camera-sharing side/audience attribute. Use equipment, actual groups and the existing UAV class settings.

| Item or setting | Identifier | Purpose |
| --- | --- | --- |
| Tablet item | `fieldlink_tablet` | Viewer equipment; stock item uses `fieldlink_deviceType = "Tablet"` |
| Helmet camera item | `fieldlink_helmetCamera` | Exact inventory item required on the source |
| Additional Infantry drone classes | `fieldlink_tablet_uavClassesInfantry` | Add eligible UAV classes/base classes to Infantry |
| Additional Armor drone classes | `fieldlink_tablet_uavClassesArmor` | Add eligible UAV classes/base classes to Armor |
| Additional Air drone classes | `fieldlink_tablet_uavClassesAir` | Add eligible UAV classes/base classes to Air |

All three class-list settings are synchronized CBA **EDITBOX** settings, default `""`. Enter `CfgVehicles` classnames or base classes separated by commas, semicolons or whitespace. Matching uses `isKindOf`, so derived classes are included. Changes apply while running; refresh the app afterward.

For example, entering `UAV_01_base_F` in **Additional Air drone classes** also permits friendly Darter-family quadcopters in Air. Entering `MyAddon_ReconUAV_Base, MyAddon_ScoutUGV` in a branch's field would add those classes if they exist and pass the drone/side checks. These latter names are placeholders for your addon's real classes.

**Custom helmet-camera limitation:** source eligibility currently checks for the exact string `fieldlink_helmetCamera` in `items` inventory. A new classname inheriting from that item, a helmet property, or a generic device tag does not automatically qualify. Supply the stock item unless you also implement and validate a compatible integration. Custom Tablet devices use the normal [Configuration and Scripting](Configuration-and-Scripting) integration instead.

## Code examples

### Equip a camera source

In a source unit's Eden init field:

```sqf
this addItem "fieldlink_helmetCamera";
```

Place that unit in the viewer's group. Allow inventory space; the source can be AI or a player and does not need a tablet.

For a self-view test, use this on the viewing player:

```sqf
this addItem "fieldlink_tablet";
this addItem "fieldlink_helmetCamera";
```

Enable Picture-in-Picture, log in, then select yourself in Helmet Cameras. These are initial-equipment examples, not automatic respawn-loadout scripts.

### Supply equipment through a crate

In a supply crate's Eden init field, run the cargo addition once on the server:

```sqf
if (isServer) then {
    this addItemCargoGlobal ["fieldlink_tablet", 4];
    this addItemCargoGlobal ["fieldlink_helmetCamera", 8];
};
```

Players must take the equipment. Cameras sitting in a crate do not provide feeds. Supply an appropriate native UAV terminal separately through your mission loadout or Arsenal.

### Check a source's camera eligibility

Name a source unit `cameraSource` in Eden. Run locally on the viewer after Fieldlink initializes:

```sqf
if (!isNil "cameraSource") then {
    private _allowed = [player, cameraSource]
        call fieldlink_fnc_tablet_cameraAllowed;
    hint format ["Camera source eligible: %1", _allowed];
};
```

This returns a boolean for source/group/alive/item eligibility. It does not open a feed, check Picture-in-Picture settings, or establish the viewer's tablet login. Use the normal app so selection goes through its server check and cleanup lifecycle.

### Check a drone against a branch

Name an existing crewed drone `reconDrone` in Eden. Run locally as a diagnostic:

```sqf
if (!isNil "reconDrone") then {
    private _allowed = [player, reconDrone, "Infantry"]
        call fieldlink_fnc_tablet_uavAllowed;
    hint format ["Drone eligible for Infantry: %1", _allowed];
};
```

Use `"Infantry"`, `"Armor"` or `"Air"`. The function checks the drone, side and branch-class policy. It does not change the player's branch, connect a terminal or reserve controls. The actual app uses the authenticated branch from the current session.

### Request a connection through the open UAV app

For an explicit local player integration, with **UAV already open** and the named drone above present:

```sqf
if (!isNil "reconDrone" && {!isNull reconDrone}) then {
    ["connect", netId reconDrone] call fieldlink_fnc_tablet_uavLocal;
};
```

The normal server check, current branch, compatible terminal and native connection restrictions still apply. The app reports the result; returning from the function is not a success acknowledgement. Do not use it in an automatic loop.

Other supported local app modes include `"refresh"`, `"locate"`, `"terminal"` and `"disconnect"`. Locate takes a drone network ID; terminal connects and opens the native interface. Disconnect requires releasing remote controls first. These helpers require the app's current display/session and are not dedicated-server or mission-start control APIs.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Drone absent | Correct branch, alive UAV, resolved same side, AI crew and additional-class settings |
| Added class has no effect | Exact existing `CfgVehicles` classname/base class; still must be a UAV and same side |
| Some drones omitted | Directory returns the nearest 64 matching entries |
| Connect/Open terminal fails | Compatible terminal equipped in GPS slot, native mission restrictions and current availability |
| Cannot switch/disconnect | Release active remote controls first |
| Locate position looks old | BFT location is a snapshot; locate again for a new position |
| No helmet-camera sources | Exact stock camera item in an alive same-group source's inventory |
| Linked squad or crew missing | OrBat/attachment links do not merge actual Arma groups |
| Feed blank | Picture-in-Picture enabled; check source eligibility and available viewer tablet |
| Custom camera item not recognized | Inheritance alone does not satisfy the exact classname check |
| Feed closes when switching apps | Expected cleanup behavior |
| Need thermal, zoom or recording | Not provided by Helmet Cameras; UAV viewing uses the drone's native terminal capabilities |

## Version and verification

Checked against **0.1.0.236**, revision `86ce4d3`. Source, API signatures, links and formatting were reviewed. No new Arma test was performed. Native terminal connection/control seats, Picture-in-Picture rendering, remote camera motion, mixed-addon drones, respawn/group changes and dedicated/JIP behavior remain runtime checks.

Source references:

- [Equipment config](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/config.cpp), [CBA settings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_preInit.sqf), and [tablet controls](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/ui/tablet.html)
- [UAV eligibility](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_uavAllowed.sqf), [branch defaults](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_uavBranch.sqf), and [server directory/actions](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_uavServer.sqf)
- [Local UAV actions](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_uavLocal.sqf) and [terminal response handling](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_uavResponse.sqf)
- [Camera eligibility](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_cameraAllowed.sqf), [camera directory](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_cameraServer.sqf), and [live feed/cleanup](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_camera.sqf)
