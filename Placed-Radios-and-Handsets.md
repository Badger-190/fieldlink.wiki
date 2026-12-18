# Placed Radios and Handsets

Fieldlink radios can function as physical receivers on a table, on the ground, or with a carrier. Players can borrow a radio's handset to listen and transmit through that set without taking it into their own inventory.

This is separate from the [handheld Phone](Phone) and the [vehicle infantry phone](Vehicle-Intercom-and-Infantry-Phone). A radio handset uses radio frequencies, codes, range and propagation.

## Find a radio to use

| Radio location | Handset availability |
| --- | --- |
| Placed SR/LR station | Its configured radio |
| Living carrier | Their available LR radio, not their SR |
| Dead carrier | Available SR/LR sets |
| Dropped radio/holder or supported radio backpack | Available physical sets discovered by Fieldlink |

You do not need your own radio to use an available handset. The radio must be functional, and another external user must not already hold its handset. There is no side/owner permission check granting exclusive faction access to a placed station.

## Pick up and use a handset

1. Get out of your vehicle and approach within **3 metres** of the station, carrier or dropped holder.
2. On a placed station, use **Pick up radio handset** through ACE interaction or the scroll menu. Stations retain the scroll action even with ACE loaded.
3. On a carrier or dropped holder, open ACE's **Radio handsets** menu and choose the set. Without ACE, use the corresponding **Use ... handset** scroll action.
4. Use your usual **PRI** and **ADD** radio push-to-talk bindings. The status display shows the handset band and both frequencies.

Default radio PTT controls are Caps Lock / Ctrl + Caps Lock for SR PRI/ADD, and Alt + Caps Lock / Ctrl + Alt + Caps Lock for LR PRI/ADD. While borrowing a handset, **either key pair maps to the handset's band**, retaining PRI versus ADD. Rebind them through Fieldlink addon controls as usual.

The handset takes precedence over your equipped radios for receiving and transmitting. RF transmission originates at the physical radio, not your character's position. Ordinary proximity speech still originates from your character.

### Sharing a carried radio

Only **one external handset user per physical radio** is allowed. The carrier can still listen. The carrier and handset share a transmitter: the first person transmitting keeps the set while sending; the other cannot transmit over them. The short transmitter lease clears after traffic stops.

A fixed station's tuning and monitor list are mission-authored and locked to handset users. Borrowing a carried radio preserves that radio's tuning and protection codes; it does not create an independent copy with different frequencies.

### Hang up

Use **Hang up radio handset** in ACE Self Actions, or the scroll action without ACE. Your ordinary radio controls resume.

The connection also ends if you move more than **5 metres** from the physical radio/carrier, enter a vehicle, become incapacitated, die, or the radio moves to a different holder, disappears or becomes unavailable. This handset has no separate animated model or cable. The distance limit is measured from the object/carrier, not a modeled cord.

## Listen through physical speakers

Placed stations start with their speakers enabled. Nearby players can hear received traffic without holding the handset. The handset user's own duplicate loudspeaker copy is muted so the same reception is not played twice to them.

For a carried radio, enable its speaker using the normal [radio listening controls](Radios-and-Channels). A numbered radio dropped with its speaker enabled keeps receiving at its new position. A dead carrier's radio can continue receiving too. Physical reception does not require a living owner or a connected owner voice client.

Numbered identities preserve tuning, codes, volume and speaker mode through normal transfers. Generic prototype items have no individually saved tuning. Taking the radio back preserves its numbered state but ends an existing borrowed connection when the holder changes.

Radio propagation, codes, jamming and EMP still apply. Acoustic obstruction affects the sound emitted into the world. A separate receiver can play the transmitting player's voice, but the transmitting radio is not its own feedback monitor. These are radio receivers, not [music speakers](Music-Player-and-Speakers).

## Place a station in Eden or Zeus

Under **Fieldlink > Communications Equipment**, use:

| Display name | CfgVehicles class | Band |
| --- | --- | --- |
| Fieldlink 152 (Handset Station) | `fieldlink_radio_152_station` | SR, 100 to 512 MHz |
| Fieldlink LR-20 (Handset Station) | `fieldlink_radio_lr_station` | LR, 30 to 99.9 MHz |

Use Eden positioning to place it on a table or the ground. These are physical objects, not inventory-item classnames. They use the corresponding Fieldlink radio models.

Unconfigured stations, including ordinary Zeus-spawned stations, start with speakers on and stock tuning:

- SR: PRI **111.0**, ADD **111.1 MHz**.
- LR: PRI **30.0**, ADD **30.1 MHz**.

There is no normal handset control for reprogramming the fixed station, and no station Pack action that converts it into an inventory radio. Use Eden programming or explicit mission scripting for the station's configuration.

## Configure fixed radio programming

1. Open the station's Eden attributes.
2. Find **Fixed radio programming**, then select **Configure Fixed Radio**.
3. Enter fallback **Default PRI / ADD** frequencies in MHz.
4. Add channel rows with a name, PRI and ADD frequency. The editor begins with ten rows and supports up to **128**.
5. Mark at most one row **Default**. If selected, its PRI/ADD replace the fallback values.
6. Mark any desired rows **Monitor**. Monitor listens to that row's **primary frequency only**.
7. Select **Use Plan**, then accept the outer object attributes and save the mission.

Use frequencies in the station's band at **0.1 MHz** resolution. Clear an entire row to remove it when saved. One scanned conversation is heard at a time; default PRI/ADD traffic has priority, followed by a short quiet period before scanning resumes.

### Import Radio Net Plan entries

See [Radio Net Plans and Presets](Radio-Net-Plans-and-Presets) for module setup, audience behavior and scripting examples.

Save your **Radio Net Plan** module attributes first, then open the station's programming editor. It automatically appends compatible entries from saved Net Plan modules in Eden: SR entries for SR stations and LR entries for LR stations. No synchronization line is needed for this import.

Exact duplicate rows are suppressed. Existing local rows and monitor/default selections remain. Imported rows retain PRI/ADD protection codes, shown in their tooltips. A single-frequency Net Plan entry supplies the same frequency/code to both slots. Manually created editor rows and fallback frequencies are unencrypted.

The import is a **saved snapshot**, not a live runtime link to the module. Reopening discovers additional/changed entries without silently replacing existing rows. Review the resulting list and default selection before saving. Invalid programming data falls back to stock tuning and speakers on; details are logged only with **Enable RPT Debug** enabled.

## Mission scripting examples

Use the Eden editor for ordinary authoring. The following examples show the current saved-data format and existing interaction interfaces, for missions needing scripted setup.

### Spawn a station

Place a marker named `radio_site`. In **initServer.sqf**, after Fieldlink initialization:

```sqf
private _station = createVehicle [
    "fieldlink_radio_lr_station", getMarkerPos "radio_site", [], 0, "NONE"
];
_station setDir 90;
```

This creates a stock-tuned LR station. Choose a clear location; a marker only supplies a position, not table-surface placement. Station initialization registers it automatically, with periodic discovery as a recovery path. Clients must not create duplicate copies.

### Program a named LR station

Name an Eden LR station `hqRadio`. Run this on the **server**, for example in `initServer.sqf` after the station exists:

```sqf
private _channels = [
    ["Command", 45.0, 46.0, "1234", "5678"],
    ["Logistics", 47.0, 48.0, "", ""]
];
private _plan = [45.0, 46.0, _channels, 1, [2]];
private _validated = ([1] + _plan) call fieldlink_fnc_radios_worldProfile;

if (_validated isNotEqualTo []) then {
    hqRadio setVariable ["fieldlink_worldPlan", str _plan];
    hqRadio setVariable ["fieldlink_worldProfile", []];
    [hqRadio] call fieldlink_fnc_radios_worldRegister;
};
```

This selects Command as the default PRI/ADD pair and monitors Logistics PRI at 47.0 MHz. The default pair uses codes 1234 and 5678; the monitored Logistics channel is unencrypted.

The format is:

```text
[fallbackPRI, fallbackADD, channelRows, defaultRow, monitoredRows]
channel row: [name, PRI, ADD, primaryCode, additionalCode]
```

- Frequencies are numbers in **MHz**, not the internal tenths-of-MHz transport values.
- Codes are empty strings for unencrypted traffic or exactly four digits as strings, preserving leading zeros.
- A three-field `[name, PRI, ADD]` row is also accepted and is unencrypted.
- `defaultRow` is **1-based**; 0 uses the fallback frequencies. Monitor indices are also 1-based.
- The validator's first argument is band **0 for SR**, **1 for LR**. For SR, change it to 0 and use SR-band frequencies.
- `fieldlink_worldPlan` is a **serialized array string**, hence `str _plan`.

The profile is cached after first use. Clearing `fieldlink_worldProfile` in this explicit setup pattern makes the next server world update parse the new plan. Without that, changing the string after initialization may leave the old tuning active. Do not run this continuously or during ordinary player interaction. The half-second world update applies the resulting state; this is not a separate in-game programming UI.

`fieldlink_fnc_radios_worldRegister` accepts a station object on the server and safely keeps it in the station registry. It does not turn arbitrary scenery into a radio, and registration alone does not assign a plan.

### Request handset pickup and release

For a custom interaction on the **intended player's client**, where `hqRadio` is the named placed station:

```sqf
[player, "take", "placed:" + netId hqRadio]
    remoteExecCall ["fieldlink_fnc_radios_handsetServer", 2];
```

The server checks the player, station, on-foot/conscious state, three-metre reach and exclusive use. This does not bypass normal access checks or force a remote player to use it.

To hang up from that same client's interaction:

```sqf
[player, "release"]
    remoteExecCall ["fieldlink_fnc_radios_handsetServer", 2];
```

Use these for explicit player actions, not repeating loops. The `placed:` key is for stations only; dropped/carried radios have different identity keys. Use the normal dynamic handset menus for those radios instead of inventing keys or assigning numbered classes manually.

A read-only local check can determine whether the player has a handset:

```sqf
private _usingHandset = (player getVariable ["fieldlink_handset", []]) isNotEqualTo [];
```

Do not write `fieldlink_handset` yourself; the server owns connection state and native audio bindings.

## Custom station config attributes

In a separate addon, inherit the concrete station for the required band. This minimal example retains the stock LR model and radio definition:

```cpp
class CfgPatches {
    class mytag_radio_stations {
        name = "My Radio Stations";
        requiredVersion = 2.20;
        requiredAddons[] = {"fieldlink_main", "fieldlink_long_range"};
        units[] = {"mytag_lr_station"};
        weapons[] = {};
    };
};

class CfgVehicles {
    class fieldlink_radio_lr_station;
    class mytag_lr_station: fieldlink_radio_lr_station {
        displayName = "My HQ Handset Station";
        fieldlink_radioClass = "fieldlink_radio_lr";
        fl_emp_electronic = 1;
    };
};
```

For SR, inherit `fieldlink_radio_152_station`, depend on `fieldlink_short_range`, and use `fieldlink_radio_152` as the radio class. Declare any additional asset dependencies and provide a proper PBO prefix. See [Configuration and Scripting](Configuration-and-Scripting#build-a-separate-equipment-addon).

| Property/interface | Purpose |
| --- | --- |
| Inheritance from `fieldlink_radio_station` | Identifies a physical handset station; inherited concrete classes supply the model and radio definition |
| `fieldlink_radioClass` | CfgWeapons radio class whose band, defaults and nominal range the station uses |
| Eden `fieldlink_worldPlan` attribute | Saved fixed programming, stored as an object variable string |
| Model `interaction` selection | Used for the ACE action point; falls back to the model's bounding center |
| `fl_emp_electronic` and EMP protection fields | Identify/protect custom electronic station classes; see [EMP](EMP#protection-attributes-and-config) |

Retain inherited station attributes and initialization behavior when extending a class. Simply adding `fieldlink_radioClass` to an unrelated prop does not make it a station. Setting `fieldlink_worldPlan` as a class config property also does not replace the object's saved programming variable.

If using a custom radio class, supply a valid Fieldlink radio definition with inherited radio capability/band fields. Its `fieldlink_radios_range` belongs on the associated **CfgWeapons radio class**, not an invented station-range attribute. See [custom radio families](Radios-and-Channels#custom-radio-and-booster-configs). Reusing a stock radio class does not require creating a new numbered family.

Fixed station speakers and tuning are not a custom music-player interface. There is no separate handset inventory classname, cable length property, or supported per-station faction-lock attribute in this implementation.

## Troubleshooting

| Problem | Check |
| --- | --- |
| No pickup action | Correct station/physical radio, within 3 metres, on foot, alive/conscious; try the station's scroll action even with ACE |
| Living carrier does not expose SR | Expected; living carriers expose LR handsets |
| Pickup does nothing | Another external user may hold the set, or the physical radio may be unavailable/EMP-disabled |
| Own radios behave differently | The borrowed handset has priority; hang up to restore ordinary use |
| Cannot transmit over carrier | One transmitter per physical set; wait for the other speaker to finish |
| Disconnect after moving | Stay within 5 metres of the radio/carrier; entering vehicles or transferring the set also disconnects |
| Station has wrong/default tuning | Check band, serialized plan format and cached profile; save both inner and outer Eden dialogs |
| Net Plan edits do not update a running station | Import is a saved snapshot; reopen the station editor and save the mission |
| Monitored ADD not heard | Monitor scans channel PRI only; the station's default ADD remains its separate priority slot |
| Dropped radio is quiet | Speaker may have been off; verify saved numbered identity, matching tuning/codes, RF path and EMP state |
| Audio differs between clients/server | Use the same complete Fieldlink package/native extension on every machine |

## Version and verification

Checked against Fieldlink **0.1.0.236**, revision `86ce4d3`. Source, link and formatting checks were performed for this guide; no new in-game testing was run. Eden save/reopen, custom models, ACE/non-ACE interactions, competing transmitters, dropped-radio audio, transfers, dedicated/JIP and EMP behavior still need runtime acceptance.

Source references:

- [Station base and attribute config](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/config.cpp), [SR station](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/short_range/config.cpp), and [LR station](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/long_range/config.cpp)
- [Eden editor](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_worldEden.sqf), [profile validation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_worldProfile.sqf), and [Net Plan import](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_worldNetRows.sqf)
- [Registration](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_worldRegister.sqf), [world state and lifecycle](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_worldTick.sqf), and [discovery](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_worldDiscover.sqf)
- [Handset actions](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_handsetActions.sqf), [server checks](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_handsetServer.sqf), and [PTT mapping](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_ptt.sqf)
- [Native receiver and transmitter routing](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/native/fieldlink.cc)
