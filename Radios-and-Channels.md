# Radios and Channels

Fieldlink gives short-range and long-range radios separate **primary (PRI)** and **additional (ADD)** receivers. A saved personal channel selects a pair of frequencies and their optional protection codes.

If you have not configured your audio or made a first call, start with [Getting Started](Getting-Started).

## Choose a radio

| Radio family | Standard inventory item | Frequency band | Default nominal range | Open control |
| --- | --- | --- | --- | --- |
| Short range (SR) | Fieldlink 152 | 100.0 to 512.0 MHz | 5 km | Ctrl + P |
| Long range (LR) | Fieldlink Long Range Radio, shown as the LR-20 | 30.0 to 99.9 MHz | 20 km | Alt + P |

Frequencies use 0.1 MHz steps. Nominal range is a baseline, not guaranteed reception: mission coefficients, custom equipment, terrain, obstructions, boosters, relay routing, and jamming can change the result.

You need the appropriate usable equipment. The short-range and long-range bands do not overlap, so an SR radio cannot tune to an LR frequency.

## Program a personal channel

1. Open the radio for the family you want to configure.
2. Use **SHOW PROGRAMMER** if the panel is hidden, then open **Channels**.
3. Edit an existing row or choose **Add Channel**.
4. Enter a channel name, PRI frequency, ADD frequency, and any required four-digit codes. Both frequencies must be within that family's band. Leave a code blank to disable protection for that slot.
5. Save the edit.
6. Use **Swap** on the channel row to tune the selected radio to that PRI/ADD pair.

Each family starts with ten editable slots and supports up to **128 channels**. The displayed channel number and name identify the selected personal entry. **SWITCHING** means the server has not yet acknowledged the retune.

Editing a channel does not select it. Swap preserves master volume, ear settings, and speaker mode. Manual frequency entry remains available on the radio; it displays **MANUAL** and does not overwrite a saved personal channel.

Protection codes are part of the receiver configuration. Coordinate the frequency, code, and protection state with the people you intend to contact. Treat these as gameplay controls, not a promise of secure real-world communications.

## Transmit on PRI or ADD

| Transmission | Default control |
| --- | --- |
| SR primary | Caps Lock |
| SR additional | Ctrl + Caps Lock |
| LR primary | Alt + Caps Lock |
| LR additional | Ctrl + Alt + Caps Lock |

Hold the appropriate control while speaking, then release it. The transmit overlay identifies the radio family, slot, channel, and actual frequencies. It does not confirm that another player received you.

The four bindings are implemented through ordinary interface screens, including the tablet and ACE treatment/repair dialogs. ACE Arsenal and vanilla Arsenal explicitly block radio PTT. Equipment availability, microphone mute, and the mission's communication policy still apply.

## Monitor extra channels

Click **Monitor** on a channel to include its **primary frequency** in automatic receive-only scanning. Click it again to remove it.

- No separate Scan button or scan-toggle key is required.
- Removing the last monitored channel across both SR and LR stops scanning.
- Your SR PRI, SR ADD, LR PRI, and LR ADD receivers retain priority and can remain audible together when available.
- Scanning holds one conversation at a time and resumes after roughly 0.7 seconds of quiet. Traffic on an active receiver takes priority over scanned traffic.
- PTT always transmits on your selected radio's PRI or ADD. It does not transmit on whichever channel the scanner happens to hear.

The **Monitoring** counter counts selected rows across all pages of the displayed family. Rows sharing the same frequency and code still count separately, while the scanner deduplicates the receiver frequencies.

Monitoring respects normal equipment availability, protection codes, range, propagation, and jamming. New players start without monitored channels; saved monitor choices resume when restored.

## Adjust listening controls

The programmer's **Audio** tab provides independent PRI/ADD volume trims, ear routing, and optional priority listening. Priority lowers other active streams to 35 percent and starts off each mission. Channel switching preserves these listening controls.

Channel and audio shortcuts are rebindable under **Configure > Controls > Configure Addons > Fieldlink / Radios**:

| Action | Default control |
| --- | --- |
| Previous / next SR channel | Alt + Left / Right |
| Previous / next LR channel | Ctrl + Alt + Left / Right |
| Select SR channels 1 through 10 | Alt + 1 through Alt + 0 |
| Select LR channels 1 through 10 | Ctrl + Alt + 1 through Ctrl + Alt + 0 |

Later channels are available through cycling and the programmer. Volume, ear-cycling, and priority shortcuts are initially unbound. Channel shortcuts are gameplay controls and are suppressed while a dialog is open; use the programmer controls in the radio dialog.

## Save and restore

Personal channel plans, Monitor choices, and volume trims use Fieldlink's local encrypted saves folder beside the DLL. CBA continues to manage addon settings and keybindings separately.

With ACE interactions available, open **Self Interaction > Fieldlink radios**:

- **Save radio settings** creates an explicit snapshot including radio settings, both personal channel plans, Monitor choices, and selected channel identities.
- **Restore radio settings** restores that snapshot. It appears when a saved snapshot exists.

Autosaved channel edits do not replace your explicit snapshot. Older snapshots without channel data still restore radio settings while leaving the current personal plans intact. The explicit self-interaction entry point is ACE-specific; do not look for an equivalent vanilla scroll action in this build.

## Personal channels versus mission radio plans

The carried-radio programmer now shows **personal channels only**. Older instructions describing mission presets or a separate Frequencies tab in that programmer are superseded.

**Radio Net Plan** remains available to mission makers for fixed and placed radio programming. Those authored records are not automatically prepended to each player's personal list. See [Radio Net Plans and Presets](Radio-Net-Plans-and-Presets) for mission authoring, attributes and code examples.

For booster placement and relay-network setup, see [Radio Boosters and Relay Towers](Radio-Boosters-and-Relay-Towers).

For fixed stations and borrowed physical sets, see [Placed Radios and Handsets](Placed-Radios-and-Handsets).

## Mission-maker and addon-author examples

### Give a unit radios and a booster

In the Eden unit's **Init** field, with enough inventory space:

```sqf
if (local this) then {
    this linkItem "fieldlink_radio_152";
    this addItem "fieldlink_radio_lr";
    this addItem "fieldlink_booster_antenna";
};
```

`linkItem` equips the SR in the radio slot and replaces the radio already assigned there. `addItem` carries the LR and booster in inventory. These are initial equipment examples; apply your mission's respawn loadout separately. Use the normal booster deployment action to activate its 50 metre coverage. Merely placing the antenna model does not register a working booster.

### Enable a backpack's built-in LR

Name an Eden unit `rto_1`, give it a backpack, then run this in **initServer.sqf** after that backpack exists:

```sqf
private _bag = unitBackpack rto_1;
if (!isNull _bag) then {
    [_bag, true, 12000] call fieldlink_fnc_long_range_enableBackpack;
};
```

The arguments are backpack **object**, enabled boolean, and nominal range in metres. This server-only function returns false for a missing/non-backpack object or a range outside 500 to 50000 metres. It changes neither capacity nor cargo. To disable that same backpack's built-in radio, call `[_bag, false, 12000] call fieldlink_fnc_long_range_enableBackpack;` while `_bag` is in scope. A replacement backpack is a new object and needs its own setup.

### Custom radio and booster configs

A custom SR inherits `fieldlink_radio_152`; a custom LR inherits `fieldlink_radio_lr`. This is a **CfgWeapons fragment**, not a complete addon:

```cpp
class fieldlink_radio_152;
class mytag_sr: fieldlink_radio_152 {
    displayName = "My SR Radio";
    fieldlink_radios_family = "mytag_sr";
    fieldlink_radios_range = 2100;
    baseWeapon = "mytag_sr";
    ace_arsenal_uniqueBase = "mytag_sr";
};
```

Also provide hidden numbered identities starting at `mytag_sr_1`, inheriting `mytag_sr`, with up to 256 per family. Smaller pools are supported; supply enough identities for the intended mission. The prototype alone is not a complete radio family. Copy and rename the complete [example config](https://github.com/Badger-190/fieldlink/blob/86ce4d3/examples/ui_provider/config.cpp) and [numbered identities](https://github.com/Badger-190/fieldlink/blob/86ce4d3/examples/ui_provider/instances.hpp) together. Retain the inherited SR/LR band. A nominal range is not a guaranteed reception distance: coefficients, terrain and boosters still apply.

For a custom booster, inherit `fieldlink_booster_antenna` and set `fieldlink_booster_object` to your deployed CfgVehicles class, derived from `OmniDirectionalAntenna_01_black_F`. The normal deployment/recovery flow preserves the selected custom item. See the complete [item definitions](https://github.com/Badger-190/fieldlink/blob/86ce4d3/examples/ui_provider/equipment_items.hpp) and [object definitions](https://github.com/Badger-190/fieldlink/blob/86ce4d3/examples/ui_provider/equipment_objects.hpp).

For squad-specific PRI/ADD presets, use the [Squad Manager setup](Communications-Tablet#mission-maker-and-addon-author-examples). For packaging, dependencies and custom layouts, see [Configuration and Scripting](Configuration-and-Scripting).

## Version and verification

Checked against build **0.1.0.236**, December 18, 2026. Current code and automated checks support the behavior described here. UI scaling, rapid monitoring changes, saved-state restoration, delayed retunes, simultaneous reception, and dedicated-server/join-in-progress behavior still require in-game acceptance.

Implementation references: [channel behavior and validation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/docs/Systems/Radio-Channels.md), [programmer](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_programmer.sqf), [channel shortcuts](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_channelKeys.sqf), and [ACE save/restore actions](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/compat_ace/functions/fnc_init.sqf).
