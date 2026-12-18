# Custom Equipment

Create custom Fieldlink equipment in a **separate addon**, inheriting the appropriate stock classes. This retains the existing inventory checks, interactions and server behavior while allowing your own names, models, icons, textures, radio ranges and device layouts.

Load the custom equipment addon on the server and all clients. Inheritance does not supply a new model or automatically make arbitrary geometry compatible with animations, lights or placement previews.

## Basic setup

1. Create an addon with a unique class prefix and PBO prefix.
2. Declare `fieldlink_main` and the actual Fieldlink addons whose classes you inherit in CfgPatches `requiredAddons[]`.
3. Define public inventory prototypes in CfgWeapons and deployed objects in CfgVehicles as appropriate.
4. Add public items to `weapons[]` and public placed objects to `units[]`. Keep radio identities and side-bound beacon variants hidden.
5. Pack/load the addon, give players the public prototypes, and use the normal Fieldlink actions.
6. Verify deployment, pickup, loadouts, mixed stock/custom inventories and multiplayer before distributing it.

The [complete equipment/provider example](https://github.com/Badger-190/fieldlink/tree/86ce4d3/examples/ui_provider) includes radio families, devices, boosters and beacons. It is source for a separate addon, not equipment installed automatically by core Fieldlink.

## Custom SR and LR radios

Inherit **`fieldlink_radio_152`** for SR or **`fieldlink_radio_lr`** for LR. Keep the parent's canonical radio band/protocol. Your equipment family is a separate identifier.

| CfgWeapons property | Purpose |
| --- | --- |
| `fieldlink_radios_family` | Your custom prototype classname |
| `fieldlink_radios_range` | Nominal transmitter range in metres |
| `baseWeapon` | Your custom prototype, for loadout normalization |
| `ace_arsenal_uniqueBase` | Your custom prototype for ACE Arsenal identity handling |
| `fieldlink_uiProvider` | Optional registered layout provider |
| Inherited `fieldlink_radios_item` / `fieldlink_radios_base` | Fieldlink radio recognition and canonical SR/LR band; retain the parent values |

Every family needs hidden numbered subclasses named exactly `family_1` through `family_256`, or a smaller valid pool. The allocator uses existing matching-family instances. Do not hand out one numbered class as every player's radio or use an unnumbered prototype as a shared permanent radio identity.

### Minimal radio addon example

This complete config demonstrates **two identities per family**. Expand the pool for your intended mission before deployment; the full example supplies 256 each.

```cpp
class CfgPatches {
    class myunit_radios {
        requiredVersion = 2.20;
        requiredAddons[] = {"fieldlink_main", "fieldlink_short_range", "fieldlink_long_range"};
        units[] = {};
        weapons[] = {"myunit_sr", "myunit_lr"};
    };
};
class CfgWeapons {
    class fieldlink_radio_152;
    class fieldlink_radio_lr;
    class myunit_sr: fieldlink_radio_152 {
        displayName = "My Unit SR";
        fieldlink_radios_family = "myunit_sr";
        fieldlink_radios_range = 2100;
        baseWeapon = "myunit_sr";
        ace_arsenal_uniqueBase = "myunit_sr";
    };
    class myunit_sr_1: myunit_sr {
        scope = 1; scopeArsenal = 0; displayName = "My Unit SR - 1";
    };
    class myunit_sr_2: myunit_sr {
        scope = 1; scopeArsenal = 0; displayName = "My Unit SR - 2";
    };
    class myunit_lr: fieldlink_radio_lr {
        displayName = "My Unit LR";
        fieldlink_radios_family = "myunit_lr";
        fieldlink_radios_range = 12000;
        baseWeapon = "myunit_lr";
        ace_arsenal_uniqueBase = "myunit_lr";
    };
    class myunit_lr_1: myunit_lr {
        scope = 1; scopeArsenal = 0; displayName = "My Unit LR - 1";
    };
    class myunit_lr_2: myunit_lr {
        scope = 1; scopeArsenal = 0; displayName = "My Unit LR - 2";
    };
};
```

In a unit's Eden init, with sufficient inventory space:

```sqf
this addItem "myunit_sr";
this addItem "myunit_lr";
```

Use the public prototypes in Arsenal/loadouts. Numbered classes inherit the model, range, family and optional provider. A family must exist, be recognized as a Fieldlink radio and match the canonical band. Malformed identities are rejected. A restricted Arsenal must offer the custom prototype for loadout restoration.

### Range behavior

The server reads the active item's inherited range. Positive nominal values are clamped to **500-50,000 m**. Missing, nonpositive or invalid values use **5,000 m SR** or **20,000 m LR** defaults. Existing SR/LR mission coefficients and the nearby booster multiplier apply afterward; terrain, interference and propagation behavior still matter.

A 2,100 m SR at coefficient 1 without a booster has that nominal transmitter range before environmental losses and other propagation scaling. It does not extend another player's return transmission. Changing range does not change the frequency band.

Backpack LR radios read CfgVehicles range and support the existing server-side override. With `radioOperator` referring to a unit carrying a backpack, run on the server:

```sqf
if (isServer && {!isNil "radioOperator"} && {!isNull radioOperator}) then {
    private _pack = unitBackpack radioOperator;
    if (!isNull _pack) then {
        [_pack, true, 12000] call fieldlink_fnc_long_range_enableBackpack;
    };
};
```

The override requires a Bag_Base object and a finite range from 500 to 50,000 m. It does not change backpack cargo capacity. Custom backpack identity families are separate from the numbered CfgWeapons family setup above. Mounted crew radios retain their separate vehicle range coefficient and do not receive carried-booster bonuses.

## Tablet, phone, signal tool and programmer

| Device | Parent | Owning addon | Inherited capability |
| --- | --- | --- | --- |
| Tablet | `fieldlink_tablet` | `fieldlink_tablet` | `Tablet` |
| Phone | `fieldlink_phone` | `fieldlink_phone` | `Phone` |
| Signal Tool | `fieldlink_signal_detector` | `fieldlink_jamming` | `SignalTool` |
| Optional programmer item | `fieldlink_radio_programmer` | `fieldlink_radios` | `Programmer` |

Keep inherited `fieldlink_deviceType` values. Both carried and assigned items participate in the shared capability check; EMP-disabled equipment is excluded. These devices do not require numbered radio identities.

Example CfgWeapons fragment, with the corresponding dependencies in your addon's CfgPatches:

```cpp
class fieldlink_tablet;
class fieldlink_phone;
class fieldlink_signal_detector;
class fieldlink_radio_programmer;
class myunit_tablet: fieldlink_tablet { displayName = "My Unit Tablet"; };
class myunit_phone: fieldlink_phone { displayName = "My Unit Phone"; };
class myunit_signal: fieldlink_signal_detector { displayName = "My Unit Signal Tool"; };
class myunit_programmer: fieldlink_radio_programmer {
    scope = 2;
    scopeArsenal = 2;
    displayName = "My Unit Programmer";
};
```

You may add `fieldlink_uiProvider = "myunit_console";` only when that provider is registered by your addon or a declared dependency. It selects presentation, not permission. See [Custom Themes and Device Layouts](Custom-Themes-and-Device-Layouts) for full registration and callbacks.

Open a specific carried device locally using the matching function:

```sqf
["myunit_tablet"] call fieldlink_fnc_tablet_open;
// Alternatives, invoke separately for the device being opened:
// ["myunit_phone"] call fieldlink_fnc_phone_open;
// ["myunit_signal"] call fieldlink_fnc_jamming_open;
```

The requested class must be present and have the right capability. Without an explicit selection, bound custom items are preferred over unbound items, with classname sorting for multiple bound choices. The selected item's removal closes its old interface. A carried bound Programmer can override the selected radio's Programmer layout; stock Fieldlink does not require a separate programmer item.

## Custom boosters

Inherit `fieldlink_booster_antenna` and set `fieldlink_booster_object` to a CfgVehicles class derived from `OmniDirectionalAntenna_01_black_F`. Depend on `fieldlink_radios` and the assets you use.

```cpp
class CfgWeapons {
    class fieldlink_booster_antenna;
    class myunit_booster: fieldlink_booster_antenna {
        displayName = "My Unit Booster";
        fieldlink_booster_object = "myunit_booster_deployed";
    };
};
class CfgVehicles {
    class OmniDirectionalAntenna_01_black_F;
    class myunit_booster_deployed: OmniDirectionalAntenna_01_black_F {
        scope = 1;
        scopeCurator = 0;
        displayName = "My Unit Deployed Booster";
    };
};
```

Deploy with the normal inventory action. Placement locks the selected item; losing it does not substitute another booster. Collapse returns that exact item, or drops it if inventory is full. The standard effect remains **50 m radius, 2x carried-radio range, non-stacking**. Editor placement of the antenna alone does not activate a deployed booster. Invalid object configuration falls back to stock. See [Radio Boosters and Relay Towers](Radio-Boosters-and-Relay-Towers).

## Custom personal rescue beacon family

Inherit `fieldlink_personal_green` or `fieldlink_personal_grey`, depend on `fieldlink_beacon`, and define all four custom side variants. Their order is **west, east, independent, civilian**. These numbers are Fieldlink's variant indices.

```cpp
class CfgWeapons {
    class fieldlink_personal_green;
    class myunit_personal: fieldlink_personal_green {
        displayName = "My Unit Personal Beacon";
        baseWeapon = "myunit_personal";
        ace_arsenal_uniqueBase = "myunit_personal";
        fieldlink_personal_side = -1;
        fieldlink_personal_object = "myunit_personal_deployed";
        fieldlink_personal_texture = "";
        fieldlink_personal_variants[] = {
            "myunit_personal_0", "myunit_personal_1",
            "myunit_personal_2", "myunit_personal_3"
        };
    };
    class myunit_personal_0: myunit_personal { scope=1; scopeArsenal=0; fieldlink_personal_side=0; };
    class myunit_personal_1: myunit_personal { scope=1; scopeArsenal=0; fieldlink_personal_side=1; };
    class myunit_personal_2: myunit_personal { scope=1; scopeArsenal=0; fieldlink_personal_side=2; };
    class myunit_personal_3: myunit_personal { scope=1; scopeArsenal=0; fieldlink_personal_side=3; };
};
class CfgVehicles {
    class fieldlink_personal_beacon;
    class myunit_personal_deployed: fieldlink_personal_beacon {
        displayName = "My Unit Deployed Personal Beacon";
    };
};
```

Give players `myunit_personal`. The hidden variants preserve the original binding through capture/loot and inventory saves; pickup returns the actual bound custom item. An inherited list pointing to stock variants is not a valid custom family mapping. `fieldlink_personal_texture` targets deployed selection 0; empty keeps the object's configured textures. Replacement models need compatible selection, belt origin and light placement.

## Vehicle beacons and jammer objects

Inherit the operational classes to retain registration and interactions:

```cpp
class CfgVehicles {
    class fieldlink_rescue_beacon;
    class myunit_rescue: fieldlink_rescue_beacon {
        displayName = "My Unit Vehicle Rescue Beacon";
    };
    class fieldlink_jammer;
    class myunit_jammer: fieldlink_jammer {
        displayName = "My Unit Jammer";
        // Set 0 only for a replacement model without the terminal animation:
        // fieldlink_jamming_terminalAnimation = 0;
    };
};
```

Declare `fieldlink_beacon` and `fieldlink_jamming` dependencies for these fragments. A custom vehicle class can set `fieldlink_beacon_class = "myunit_rescue";` for its default supplied beacon, subject to normal storage capacity. Returning a custom beacon to empty vehicle storage retains that class for the next grab. Invalid/unrelated configured classes fall back to the stock beacon. Preserve the `deploy` animation source when using folding geometry.

Jammer range, band, side and directional settings remain owned by its normal module/configuration workflow. `fieldlink_jamming_terminalAnimation = 0` disables only stock animation calls, not operation or timed actions. Movement previews use the actual model as a local simple object, avoiding registration of a preview as a live jammer. See [Rescue Beacons](Rescue-Beacons) and [Signal Tool, Jamming and Hacking](Signal-Tool-Jamming-and-Hacking).

## Speakers and other integrations

Custom speaker inventory items can inherit `fieldlink_speaker_item_black`, with `fieldlink_speaker_class` pointing at their deployed speaker class derived from `fieldlink_speaker_charge6`. Declare `fieldlink_speaker`. For example:

```cpp
class CfgWeapons {
    class fieldlink_speaker_item_black;
    class myunit_speaker_item: fieldlink_speaker_item_black {
        displayName = "My Unit Speaker";
        fieldlink_speaker_class = "myunit_speaker";
    };
};
class CfgVehicles {
    class fieldlink_speaker_charge6;
    class myunit_speaker: fieldlink_speaker_charge6 {
        displayName = "My Unit Deployed Speaker";
    };
};
```

Inventory deployment retains the original item identity for packing and item-specific Music provider selection. Do not assume an editor-placed object has that inventory-origin record; its packing uses the existing object/item mapping. See [Music Player and Speakers](Music-Player-and-Speakers) for operation and other attributes.

Electronic recognition can also derive from inherited radio/device properties. Custom equipment is not automatically EMP-proof. Use [EMP](EMP) for the explicit electronic/protection attributes and [Placed Radios and Handsets](Placed-Radios-and-Handsets) for fixed-station setup rather than inventing new identity or deployment fields.

## Combining the examples

The booster, device, beacon, jammer and speaker blocks are **config fragments**. Merge their classes into one CfgWeapons/CfgVehicles declaration when using them in the same addon, and list their public classes/dependencies in CfgPatches. Keep model/icon paths consistent with your PBO prefix. Optional layout IDs require the actual registered provider.

Retain normal controls and base behavior while replacing assets. Check stock/custom inventory selection, ACE availability, dropped-item behavior, placement previews, animations, light positions, pickup with a full inventory, destruction and multiplayer reconnect/JIP. Enable the shared default-off **Enable RPT Debug** only when diagnostics are needed.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Custom radio not allocated | Valid family/base, correctly named numbered subclasses and enough pool entries |
| Saved radio becomes stock or disappears | Custom prototype mappings, family validity and Arsenal availability |
| Range differs from nominal | Mission coefficients, booster, terrain/jamming and the other party's return range |
| Device lacks normal actions | Correct inherited capability and operational parent class; EMP state |
| Custom layout not used | Registered provider ID, correct item binding and selected physical item |
| Booster appears but has no effect | Deploy through the inventory workflow, not just editor placement |
| Beacon custom identity not preserved | Four valid subclasses of the custom prototype, in the correct side order |
| Deployment uses stock object | Missing/wrong configured class or unsupported base inheritance |
| Replacement jammer animates incorrectly | Compatible model animations or disable stock terminal animation calls |
| Custom model lights/placement look wrong | Model origin, selections, offsets and animation sources |
| Works locally but not on server | Matching custom addon/classes and dependencies on all participants |

## Version and verification

Checked against **0.1.0.236**, revision `86ce4d3`. Source, config/API references, links and formatting were reviewed. No new example-addon build or in-game test was performed. Custom geometry, allocation/loadouts, deployment/packing, side binding and dedicated/JIP behavior require runtime validation.

Source references:

- [Radio families](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_family.sqf), [range calculation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_range.sqf), and [backpack override](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/long_range/functions/fnc_enableBackpack.sqf)
- [Device recognition](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/main/functions/fnc_deviceItem.sqf), [deployed-object validation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/main/functions/fnc_equipmentClass.sqf), and [UI provider selection](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/main/functions/fnc_uiProvider.sqf)
- [Booster lifecycle](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_boosterServer.sqf), [personal variants](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/beacon/functions/fnc_personalVariant.sqf), [vehicle beacon supply](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/beacon/functions/fnc_vehicle.sqf), [jammer animations](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/jamming/functions/fnc_animate.sqf), and [speaker config](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/speaker/config.cpp)
