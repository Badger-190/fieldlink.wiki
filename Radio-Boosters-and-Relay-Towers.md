# Radio Boosters and Relay Towers

Boosters and relay towers extend radio communications in different ways. Continue using your normal radio frequencies, codes and transmit controls; neither system requires a separate player channel or tower login.

| System | Purpose |
| --- | --- |
| Booster antenna | Doubles the nominal range of carried radios within 50 metres of a deployed booster |
| Relay tower | Receives valid radio traffic and passes it through reachable towers toward listeners |

See [Radios and Channels](Radios-and-Channels) for basic tuning and PRI/ADD controls.

## Deploy a booster antenna

1. Carry a **Fieldlink Booster Antenna** and get out of your vehicle.
2. Select **Deploy booster antenna** through **ACE Self Interaction > Equipment**, or the scroll menu without ACE.
3. Move and aim to position the local preview, approximately 2.5 metres ahead. Aim up/down to choose a nearby floor, roof, platform or slope.
4. Rotate with **Ctrl + Left / Right**, in five-degree steps.
5. Press **Ctrl + Enter** to confirm, or **Ctrl + Backspace** to cancel.

Rebind **Confirm booster placement**, **Cancel booster placement**, and the rotation controls under Fieldlink addon controls. These bindings consume input only while placing a booster.

Green means a nearby supporting surface was found, not that every part of the antenna is clear of other geometry. Judge physical fit using the preview. The server checks support and a five-metre placement reach before consuming the item. If rejected, a message explains why and the item remains available.

The preview is visible only to its owner and provides no bonus. Death, incapacitation, entering a vehicle, respawn, cancellation or loss of the required item clears it. Placing on a moving support does not attach the antenna to that support.

## Use and recover a booster

Once deployed, there is no power or frequency control. Keep the radio user within **50 metres** of an active antenna. The multiplier applies to carried SR/LR radios, including radio backpacks, after the radio's nominal range and mission coefficient are calculated.

For example, a stock 5 km SR with coefficient 1 has a 10 km nominal range while boosted. This is not guaranteed usable coverage: terrain, buildings, woodland, antenna surroundings and jamming can still reduce reception.

- Overlapping boosters do **not stack**. One or several nearby antennas give the same x2 multiplier.
- Built-in vehicle radios do **not** receive the booster bonus.
- The antenna does **not relay** traffic or form a chain with other boosters.
- A boost to the transmitter does not automatically improve the other player's return transmission. Check both directions.
- The coverage check is not side-restricted. It is not a faction-owned protected bubble.
- Dead, hidden or EMP-faulted deployed antennas are excluded from the bonus.

On foot and within **3 metres**, use **Collapse booster antenna** through ACE object interaction or the non-ACE scroll action. The original inventory item is returned. If your inventory is full, it is placed on the ground instead. Collapse is not restricted to the original deployer.

## Use relay towers

Eligible towers are discovered automatically. Players do not need to occupy, tune, synchronize or claim a tower for ordinary relaying. Tower relaying must be enabled by the mission/server settings below.

A possible route is:

```text
Transmitting radio -> first tower -> further reachable towers -> receiving radio
```

Every leg must work. Your radio's own range determines whether it reaches the first tower; the tower range coefficient does not extend that first leg. Towers use elevated antenna positions based on their model bounds. Matching frequencies/codes and normal radio reception rules still apply.

The relay chooses a usable directed route and compares it with direct reception. A successful outbound route is not proof of a working return route. Terrain, tower condition, radio capabilities and interference can make the two directions differ.

### Range and clean regeneration

At tower range coefficient **1**, tower-to-tower reach is **2 km**, and a tower's nominal full-strength listener radius is **2 km** with an additional **500 metre listener fade**. The extra fade does not extend tower-to-tower hops.

Coefficient 0.5 gives 1 km; coefficient 4 gives 8 km. Coefficient 0 disables relaying. Tower-origin range checks use horizontal distance, while environmental path measurements still consider the actual 3D path.

With **Clear radio transmission** enabled, a successfully received first leg or intermediate hop is regenerated cleanly. An unreachable link still fails, and the final tower-to-listener leg still degrades. With it disabled, the weakest link's quality is retained. The displayed radius is nominal, not guaranteed terrain-adjusted coverage.

Jamming can affect reception at towers and listeners. Hidden, destroyed, EMP-disabled or hacked-offline towers do not relay. Disabling a tower only removes that route; another tower chain or a direct radio path may still work.

## Mission setup and supported towers

The current discovery list uses these CfgVehicles classes and their matching models:

| Class | Use |
| --- | --- |
| `Land_Communication_F` | Supported communication tower |
| `Land_TTowerBig_1_F` | Supported large transmitter tower |
| `Land_TTowerBig_2_F` | Supported large transmitter tower |

Discovery covers eligible terrain transmitter objects and editor/Zeus-created towers. It starts automatically and rescans at roughly **30-second intervals** after a scan completes. Allow discovery and path updates to settle after spawning a tower. Small transmitter poles and arbitrary antenna props are not included merely because they look like radio infrastructure.

For a simple mission test:

1. Place a supported tower, or use an eligible terrain tower.
2. Enable **Tower relaying** under the settings below and start with coefficient 1.
3. Place radio users where they can reach the intended first/last tower legs.
4. Give them compatible tuned radios and check transmission both ways.
5. Use debug markers to confirm discovery, then turn them off for play.

There is no general-purpose relay registration module or per-object tower range/frequency/side attribute in the current implementation. A **Hackable Relay Tower** module adds a hacking objective; it is not required for ordinary relaying and does not convert arbitrary scenery into a supported tower.

### Tower settings

Use **Configure Addons > Fieldlink Radios > Tower Relaying**. These settings are server/mission authoritative and separate from **Propagation > Radio propagation mode**. Direct-radio Arcade mode and tower relaying can therefore be configured independently.

| Setting | Variable | Default |
| --- | --- | --- |
| Tower relay mode | `fieldlink_radios_towerMode` | 1, Tower relaying; 0 disables relaying |
| Clear radio transmission | `fieldlink_radios_towerCleanAudio` | true |
| Tower range coefficient | `fieldlink_radios_towerRangeCoefficient` | 1; range 0 to 4 |
| Tower occlusion | `fieldlink_radios_towerOcclusion` | true |
| Tower terrain interception strength | `fieldlink_radios_towerTerrainCoefficient` | 7; range 0 to 20 |
| Tower building interception penalty | `fieldlink_radios_towerBuildingLoss` | 100 equivalent metres; range 0 to 500 |
| Tower woodland interception strength | `fieldlink_radios_towerWoodlandLoss` | 0.5; range 0 to 3 |
| Tower frequency effects strength | `fieldlink_radios_towerFrequencyStrength` | 1; range 0 to 1 |
| Tower antenna surroundings strength | `fieldlink_radios_towerAntennaStrength` | 1; range 0 to 2 |

Turning **Tower occlusion** off bypasses the tower-link environmental penalties, including those on the first radio-to-tower link. It does not disable jamming. Frequency/surroundings strengths require tower occlusion to have an effect.

The carried-radio coefficients under **Propagation** are `fieldlink_radios_shortRangeCoefficient` and `fieldlink_radios_longRangeCoefficient`, default 1 and range 0.1 to 4. `fieldlink_radios_vehicleRangeCoefficient` controls built-in vehicle radios, which boosters do not affect. Booster coverage radius and x2 multiplier are fixed implementation constants, not exposed CBA sliders.

### Debug markers

Enable **Configure Addons > Fieldlink Debug > Radio Towers > Debug: show discovered radio towers** temporarily. It shows discovered tower markers and nominal-radius circles to everyone. Turn it off to remove them.

Blue indicates nominal relaying availability, grey indicates relaying disabled, and red indicates unavailable towers according to marker checks. These markers are discovery/configuration diagnostics, not live reception measurements. The current marker status does not include the EMP fault check used by actual relay activation, so a blue marker alone does not prove a tower is operational.

## Equipment and scripting examples

### Give booster items

In an **Eden unit Init** field, with inventory space:

```sqf
if (local this) then {
    this addItem "fieldlink_booster_antenna";
};
```

For a supply crate's **Init**:

```sqf
if (isServer) then {
    this addItemCargoGlobal ["fieldlink_booster_antenna", 4];
};
```

These are initial inventory examples, not respawn/loadout persistence. An `OmniDirectionalAntenna_01_black_F` placed directly in Eden or created with `createVehicle` is just a prop until registered through normal booster deployment. Do not manually add objects to Fieldlink's internal booster arrays.

### Start placement or collapse from a local player action

After the player and Fieldlink have initialized, on that player's client:

```sqf
// Opens the normal preview. Requires a working carried booster and an eligible player.
["deploy"] call fieldlink_fnc_radios_boosterRequest;
```

The player confirms placement normally. To cancel an active preview:

```sqf
["cancel"] call fieldlink_fnc_radios_boosterPlacement;
```

For a custom interaction whose `_target` is an actual deployed booster:

```sqf
["collapse", _target] call fieldlink_fnc_radios_boosterRequest;
```

The server still validates the caller, target, reach and inventory transfer. These are client interaction wrappers, not dedicated-server commands for spawning free boosters.

For a server-side diagnostic, where `rto_1` is an Eden unit name:

```sqf
private _factor = [rto_1] call fieldlink_fnc_radios_boosterFactor;
// Returns 2 inside active booster coverage, otherwise 1.
```

This only reports coverage. It does not activate an antenna or prove the radio link will succeed. Call it on the server; it returns 1 elsewhere.

### Spawn a supported tower

Place an Eden marker named `relay_site`. In **initServer.sqf**:

```sqf
private _tower = createVehicle [
    "Land_TTowerBig_1_F", getMarkerPos "relay_site", [], 0, "NONE"
];
_tower setDir 0;
```

Choose a clear, suitable location for the large model. Normal discovery will register it; no client-side copies or manually assigned relay IDs are required. Spawning the object does not override disabled tower settings.

### CBA settings-file example

In the CBA settings file used by your server setup, for example `userconfig\cba_settings.sqf` with file patching configured as described in [Server Setup](Server-Setup#optional-file-based-settings):

```sqf
force force fieldlink_radios_towerMode = 1;
force force fieldlink_radios_towerCleanAudio = true;
force force fieldlink_radios_towerRangeCoefficient = 1;
force force fieldlink_radios_towerOcclusion = true;
```

These are CBA settings-file statements, not ordinary SQF to paste into a unit Init field. Alternatively configure/export the settings through Configure Addons. Use one intended source of server configuration and check it in the running mission.

## Custom booster config attributes

Create a separate addon with `fieldlink_main`, `fieldlink_radios` and any additional model/texture dependencies. These fragments retain the stock antenna model:

```cpp
class CfgVehicles {
    class OmniDirectionalAntenna_01_black_F;
    class mytag_booster_deployed: OmniDirectionalAntenna_01_black_F {
        scope = 1;
        scopeCurator = 0;
        displayName = "My Deployed Booster";
        fl_emp_electronic = 1;
    };
};

class CfgWeapons {
    class fieldlink_booster_antenna;
    class mytag_booster: fieldlink_booster_antenna {
        displayName = "My Booster Antenna";
        fieldlink_booster_object = "mytag_booster_deployed";
    };
};
```

The inventory class inherits `fieldlink_deviceType = "Booster";`. `fieldlink_booster_object` must name a CfgVehicles class derived from `OmniDirectionalAntenna_01_black_F`; an invalid class falls back to the stock object. Normal deployment remembers the exact inventory item and returns it on collapse, including the full-inventory ground-drop case.

The standard deployment interaction resolves a carried Booster-capable item. There is no separate color/custom-item picker in that action. Test the intended item alone if carrying multiple variants. Do not change `fieldlink_uiProvider` merely to influence item selection.

Use [EMP protection attributes](EMP#protection-attributes-and-config) for custom electronic equipment and see [Configuration and Scripting](Configuration-and-Scripting#build-a-separate-equipment-addon) for packaging. There is no per-item `boosterRadius` or multiplier field consumed by this code.

### Custom tower compatibility boundary

Tower discovery checks the explicit supported classes or an exact normalized model-path match to their models. A subclass retaining a supported tower model can be discovered through that path. An arbitrary replacement model is not automatically supported just because its class inherits from a tower.

There is no generic `fieldlink_isRelay` config flag or public arbitrary-tower registration API here. Adding a new model to the supported discovery system requires an implementation change. Do not write internal tower IDs/maps to simulate support.

## Hacking, shutdown and restoration

Place **Fieldlink > Hackable Relay Tower** within **100 metres** of an eligible tower to make it a player hacking objective. It binds the nearest discovered living eligible tower. Set recovery between **5 and 120 minutes**, default 10, or choose **Disable for rest of mission**. Use the [Signal Tool guide](Signal-Tool-Jamming-and-Hacking) for the player hacking flow and event/intel setup.

Zeus can use **Tower Toggle** on a registered nearby tower. For mission scripting, the existing public tower-control function accepts a registered tower, access anchor, or bound Hackable Relay Tower module.

Name that module `towerModule_1`. After it has initialized and bound a tower, run the needed alternative on the **server**:

```sqf
// Disable for ten minutes.
[towerModule_1, true, false, 600] call fieldlink_fnc_jamming_towerSet;

// Alternative: disable without timed recovery or player restoration.
[towerModule_1, true, true, 0] call fieldlink_fnc_jamming_towerSet;

// Alternative: restore and cancel the previous recovery deadline.
[towerModule_1, false] call fieldlink_fnc_jamming_towerSet;
```

Run one intended operation, not all three sequentially. The optional fifth parameter is the responsible player and the sixth is a reason string. With no responsible player, a scripted shutdown has no opposing player side for restoration by hacking. State-transition events fire when the state changes. A failed registration lookup returns false.

Restoring the hacking state does not repair a destroyed tower, unhide it, clear an EMP fault, or enable globally disabled relaying. Those conditions must be resolved separately.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Booster deployment unavailable | On foot, alive/conscious, carrying a working Booster item, no conflicting placement session |
| Preview rejects placement | Nearby support and five-metre reach; aim at the intended floor, not empty space |
| Placed antenna gives no bonus | Was it deployed through Fieldlink, rather than placed as scenery? Is the user within 50 metres? |
| Multiple boosters do not add range | Expected; coverage gives x2 once |
| Vehicle radio range unchanged | Expected; built-in vehicle radios are excluded |
| Tower not discovered | Supported class/model, scan delay, eligible terrain object; enable debug markers |
| Tower circle covers listener but traffic fails | First-leg reach, intermediate links, matching tuning, environmental penalties, jamming and actual tower state |
| Can transmit but cannot hear replies | Return path is independent; check the other transmitter's range and booster coverage |
| Tower restored but still silent | Destruction, hidden state, EMP, global settings or another broken leg |
| Collapsed booster not in inventory | Full inventory causes a ground drop at the antenna position |

## Version and verification

Checked against Fieldlink **0.1.0.236**, revision `86ce4d3`. Source, wiki link and formatting checks were performed for this page; no new in-game testing was run. Raised-surface placement, custom models, dedicated/JIP discovery, propagation, jamming and hacking recovery still need runtime acceptance.

Source references:

- [Item config](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/config.cpp), [settings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_preInit.sqf), and [shared constants](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/main/script_macros.hpp)
- [Booster placement](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_boosterPlacement.sqf), [requests](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_boosterRequest.sqf), and [server deployment/recovery](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_boosterServer.sqf)
- [Booster coverage](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_boosterFactor.sqf) and [radio range calculation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_range.sqf)
- [Tower discovery](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_towerScan.sqf), [active state](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_towerTick.sqf), and [debug markers](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_towerMarkers.sqf)
- [Native relay routing](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/native/fieldlink.cc) and [tower-control API](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/jamming/functions/fnc_towerSet.sqf)
