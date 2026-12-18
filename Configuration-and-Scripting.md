# Configuration and Scripting

Practical examples for mission makers and addon authors, checked against Fieldlink **0.1.0.236**. Player guides also include the examples relevant to their equipment.

## Find the relevant setup

| Feature | Examples |
| --- | --- |
| Mission walkthrough | [Six playable slots, equipment, Squad Managers, OrBat and cooperative checks](Mission-Maker-Quick-Start) |
| Voice and audio | [Unconscious policy, AI hearing and local speaking controls](Voice-and-Audio-Settings#configuration-and-code-examples) |
| Zeus hearing | [Listening policy and curator assignment](Zeus-Hearing#configuration-and-code-examples) |
| Propagation | [Arcade/Realism settings and equipment ranges](Radio-Propagation-and-Realism-Settings#configuration-examples) |
| Controls | [Registered defaults and device-open scripts](Controls-Reference#mission-setup-and-code-examples) |
| Diagnostics | [Opt-in RPT logging and audio tests](Troubleshooting-and-Compatibility#enable-useful-diagnostics) |
| Server | [Launch options, advertised host/port and CBA settings file](Server-Setup) |
| Radios | [Equipment, built-in backpack LR, custom radio families and boosters](Radios-and-Channels#mission-maker-and-addon-author-examples) |
| Vehicle communications | [Eden profile override, vehicle config and exposed seats](Vehicle-Intercom-and-Infantry-Phone#mission-maker-and-addon-author-examples) |
| Tablet | [Inventory, company/squad module setup and custom tablet items](Communications-Tablet#mission-maker-and-addon-author-examples) |
| Signal Tool and hacking | [Items, jammer attributes, event counters and server tower control](Signal-Tool-Jamming-and-Hacking#configuration-and-scripting-examples) |
| Beacons | [Supply crates, custom vehicle beacon selection and personal beacon families](Rescue-Beacons#mission-maker-and-addon-author-examples) |
| Music and speakers | [Inventory/classes, custom deployment, local UI and vehicle cabin mappings](Music-Player-and-Speakers#mission-equipment-and-object-examples) |
| Phone | [Equipment, custom phone/provider config and local call requests](Phone#mission-maker-equipment-setup) |
| Boosters and relay towers | [Deployment, tower settings, custom config and shutdown/restoration scripts](Radio-Boosters-and-Relay-Towers) |
| Placed radios and handsets | [Fixed plans, station config, spawning and handset requests](Placed-Radios-and-Handsets#mission-scripting-examples) |
| UI customization | [Layouts and appearance examples below](#custom-device-layouts-and-appearance) |
| OrBat and squad management | [Company and slot attributes, role settings and Eden scripting](OrBat-and-Squad-Management#code-examples) |
| Op Board | [Private module drafts, plan validation, file export and opening examples](Op-Board#code-examples) |
| BFT and map markers | [Tracking settings, vehicle labels, marker requests, drawing validation and grids](BFT-and-Map-Markers#code-examples) |
| Orders and support requests | [Duty setup, support settings, order validation and transport requests](Orders-and-Support-Requests#code-examples) |
| UAVs and helmet cameras | [Equipment, additional UAV classes, eligibility checks and local connection examples](UAVs-and-Helmet-Cameras#code-examples) |
| Messages and Intel Library | [Message requests, diary intel, audio catalogue and server intel awards](Messages-and-Intel-Library#code-examples) |
| Squad Medical and MASCAL | [Medic slots, notification settings, alert requests and local diagnostic samples](Squad-Medical-and-MASCAL#code-examples) |
| Attachments and engineers | [Applied-roster requirements, service updates, duty grants and attachment requests](Attachments-and-Engineers#code-examples) |
| Logistics and resupply | [Logistics slot configuration and ground/air delivery request examples](Logistics-and-Resupply#code-examples) |
| Flight and squadron management | [Air role slots, aircraft type and live flight/squadron assignment examples](Flight-and-Squadron-Management#code-examples) |
| Armor crew and platoon management | [Armor role slots, crew/platoon application and crew-type request examples](Armor-Crew-and-Platoon-Management#code-examples) |
| Command overview and announcements | [Commander slot setup, announcement sending, synchronization and acknowledgment examples](Command-Overview-and-Announcements#code-examples) |
| Tablet settings and saved profiles | [Profile validation, save/restore actions, named setups and appearance config examples](Tablet-Settings-and-Saved-Profiles#code-examples) |
| Custom themes and device layouts | [Theme registration, provider config, item bindings and native/browser interfaces](Custom-Themes-and-Device-Layouts) |
| Custom equipment | [Radio families, device inheritance, ranges, boosters, beacons and speaker config examples](Custom-Equipment) |
| Radio Net Plans and presets | [Module attributes, station conversion and personal-channel examples](Radio-Net-Plans-and-Presets#code-examples) |
| EMP integration | [Player use, Eden/Zeus setup, protection, devices and scripting](EMP) |

## Where each kind of example belongs

- **Eden Init** snippets go in the indicated unit/object's Init field. `this` means that editor object. Give units enough inventory capacity.
- **initServer.sqf** runs on the server. Use it for server-owned state and event registration. Wait until the referenced object/system exists when a snippet depends on initialization.
- **Local player scripts** run on the player's client after the player and Fieldlink UI exist. They are not dedicated-server commands.
- **CfgWeapons/CfgVehicles fragments** belong in a separate addon's `config.cpp`, inside the named config container. A fragment is not a complete PBO or mission `description.ext`.
- **Module attributes** belong to the mission's placed module. Use its editor when available, and save both its inner editor and outer attributes dialog.

Initial equipment snippets are not persistence or respawn systems. Do not run supply snippets repeatedly unless you intend to add more items. Use the mission's loadout/respawn framework for replacement units.

## Build a separate equipment addon

Start from the committed [complete alternate equipment example](https://github.com/Badger-190/fieldlink/tree/86ce4d3/examples/ui_provider). It includes config, numbered radios, deployed objects, layout callback, PBO prefix and a build script. Follow its [README](https://github.com/Badger-190/fieldlink/blob/86ce4d3/examples/ui_provider/README.md). These sources are not automatically installed with Fieldlink.

Keep your custom equipment in its own addon and use your own class prefix. Load it alongside Fieldlink on all participants and the server. A minimal dependency declaration for an addon containing only a custom personal beacon could begin:

```cpp
class CfgPatches {
    class mytag_beacons {
        name = "My Beacon Equipment";
        requiredVersion = 2.20;
        requiredAddons[] = {"fieldlink_main", "fieldlink_beacon"};
        units[] = {"mytag_personal_deployed"};
        weapons[] = {"mytag_personal"};
    };
};
```

Combine this with the CfgWeapons and CfgVehicles definitions in the [beacon guide](Rescue-Beacons#custom-personal-beacon-family), and supply a proper PBO prefix/build setup. Declare every real model/base-class addon dependency too. For other features use the relevant dependency: `fieldlink_short_range`, `fieldlink_long_range`, `fieldlink_tablet`, `fieldlink_phone`, `fieldlink_voice`, `fieldlink_jamming`, or `fieldlink_emp`.

Retain inherited capability fields by deriving from supported Fieldlink bases. Radio families need a numbered hidden-identity pool, up to 256 per family, sized for the mission (see [Custom Equipment](Custom-Equipment)); personal beacons need four side-bound variants; tablet/phone/Signal Tool items do not need radio identity families. Copying only a display name or model onto an unrelated item does not implement a Fieldlink device.

## Custom device layouts and appearance

### Bind a registered provider to an item

Inside a custom device's CfgWeapons class:

```cpp
fieldlink_uiProvider = "mytag_console";
```

At config root, a provider registry fragment can be:

```cpp
class CfgFieldlinkUIProviders {
    class mytag_console {
        apiVersion = 1;
        displayName = "My Console";
        class Tablet {
            layoutFunction = "mytag_fnc_layout";
        };
    };
};
```

Register and implement `mytag_fnc_layout` through your addon's CfgFunctions. The callback receives `[_display, _screen, _context]`. This is a registry example, not a complete layout implementation. Use the working [config](https://github.com/Badger-190/fieldlink/blob/86ce4d3/examples/ui_provider/config.cpp) and [layout callback](https://github.com/Badger-190/fieldlink/blob/86ce4d3/examples/ui_provider/fn_layout.sqf) together as the starting point. Keep live control IDs and existing handlers, tolerate repeated refresh calls, and clean up any resources you create.

Supported screen names are `SR`, `LR`, `Phone`, `Tablet`, `Music`, `Programmer`, `SignalTool`, and `Jammer`. A provider can implement only the screens it needs. Optional `unloadFunction` handles cleanup. Browser screens can use an absolute PBO `document` path; Tablet/Phone also support a native renderer through `renderer = "native";` and `nativeFunction`. These advanced replacements must implement the existing lifecycle, not only draw a frame.

Items with a valid binding select their provider automatically. Otherwise players can select installed layouts through **Tablet > Settings > Device layouts**. A missing or invalid explicitly bound provider falls back to stock. Layouts do not grant app permissions or bypass equipment checks.

### Supply an appearance theme

For color/font/artwork changes, use `CfgFieldlinkThemes` instead of replacing layouts. This config-root fragment defines a simple color theme:

```cpp
class CfgFieldlinkThemes {
    class mytag_night {
        apiVersion = 1;
        displayName = "My Night Theme";
        ink = "#e3f3ff";
        muted = "#b6cadb";
        edge = "#58778f";
        accent = "#83cfff";
        surface = "#101923";
        panel = "#263e55";
        button = "#203145";
    };
};
```

The complete [theme addon example](https://github.com/Badger-190/fieldlink/tree/86ce4d3/examples/ui_theme) also shows `tabletTexture`, `srTexture`, `lrTexture`, and `programmerTexture` using absolute PBO paths, plus `browserFont`, `nativeFont`, `radioFont`, and `radioInk`. Native fonts must be registered game fonts. Declare the addons that provide any referenced textures.

Players select installed themes under **Tablet > Settings > UI appearance**. Appearance covers tablet, SR/LR and programmer surfaces, not every phone/music/HUD/map screen. It does not change interaction geometry or equipment models, and installing an addon does not automatically select its theme.

## EMP device example

See the [full EMP guide](EMP) for player use, module/protection attributes, recovery, direct pulses and adapter APIs.

EMP source fields use the **`lf_`** prefix. Protection fields use **`fl_`**. Keep that spelling distinction.

Inside a custom placeable CfgVehicles class, these properties enable a one-shot EMP device with a 750 metre range and strength 90:

```cpp
lf_isEMP = 1;
lf_emp_range = 750;
lf_emp_strength = 90;
```

Declare `fieldlink_emp` as an addon dependency. Fieldlink registers config devices during initialization/creation; a module explicitly assigned to the object takes control instead.

Alternatively, name an ordinary Eden object `myDevice` and configure it from **initServer.sqf** after it exists:

```sqf
myDevice setVariable ["lf_isEMP", 1, true];
myDevice setVariable ["lf_emp_range", 750, true];
myDevice setVariable ["lf_emp_strength", 90, true];
[myDevice] call fieldlink_fnc_emp_register;

// Optional: allow reuse with a 60 second cooldown.
myDevice setVariable ["Reusable", true, true];
myDevice setVariable ["Cooldown", 60, true];
```

Later, a server script or server-only trigger can activate it:

```sqf
if (isServer) then {
    [myDevice] call fieldlink_fnc_emp_activate;
};
```

Activation respects one-shot/cooldown rules and returns false when unavailable. This is a trusted server interface, not an unrestricted remote client command. Range clamps to 1 through 10000 metres and strength to 1 through 100.

For protection, use the object's **Fieldlink EMP** Eden attributes, or config properties such as `fl_emp_resistance = 40;`, `fl_emp_recovery_type = "timer";`, `fl_emp_recovery_time = 180;` and optional `fl_emp_intercom_resistance = 60;`. Resistance is 0 to 100, with 100 immune. Class/object recovery overrides apply in Realism; Arcade uses its shared recovery timer. `fl_emp_electronic = 1;` marks additional electronic classes. Protection changes affect future pulses, not an already applied fault. See the [full EMP setup and API documentation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/docs/Systems/EMP.md).

## Verification and further examples

These examples were checked against committed source at `86ce4d3`, with wiki link and diff checks. They have not been newly tested in Eden, multiplayer, respawn or JIP as part of this documentation update. Test custom models, inheritance, UI focus and mission locality in the actual game before using them in an operation.

Source interfaces:

- [Backpack LR enable/disable](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/long_range/functions/fnc_enableBackpack.sqf)
- [Vehicle communication profiles](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_vehicleProfile.sqf)
- [Tablet opener](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_open.sqf) and [Signal Tool opener](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/jamming/functions/fnc_open.sqf)
- [Hacking events](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/jamming/functions/fnc_hackEvent.sqf) and [tower control](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/jamming/functions/fnc_towerSet.sqf)
- [Beacon config](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/beacon/config.cpp) and [vehicle supply](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/beacon/functions/fnc_vehicle.sqf)
- [EMP device registration](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/emp/functions/fnc_register.sqf) and [activation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/emp/functions/fnc_activate.sqf)
