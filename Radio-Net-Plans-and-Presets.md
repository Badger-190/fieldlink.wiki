# Radio Net Plans and Presets

Fieldlink has separate mission-authored radio records, fixed-station programming, and personal carried-radio channels. Choose the workflow that matches what you want to configure.

| Workflow | Current purpose |
| --- | --- |
| Eden Radio Net Plan | Author reusable single-frequency presets and PRI/ADD pairs, including protection codes |
| Fixed radio programming | Import compatible Net Plan entries into a station's saved default/monitor plan |
| Zeus Configure Radio Presets | Edit the running mission preset registry |
| Carried-radio programmer | Edit, select and monitor your own personal channels |

**Current carried-radio programmers show personal channels only.** Mission presets are no longer prepended to those lists. Older instructions describing a Frequencies tab and mission preset SET buttons do not describe the current programmer.

## Create a Radio Net Plan in Eden

1. Place **Fieldlink > Radio Net Plan**. No synchronization is required.
2. Open its attributes and select **Edit Radio Channels**.
3. Fill the starting rows with a name, PRI frequency and optional PRI code.
4. Leave ADD blank for a single-frequency preset, or enter ADD frequency/code for a paired channel.
5. Use **Add Channel** for more rows. Entirely blank rows are ignored.
6. Select **Use Channels**, then set **Available to** in the outer module attributes if the mission record should have a specific audience; Everyone is the default.
7. Confirm the module attributes and save the mission.

Names must be **1 to 24 characters**. Use whole MHz or tenths, such as `45` or `45.0`. Codes are optional **four-digit strings**; `0042` must retain its leading zeros. Blank codes mean unencrypted traffic for that slot.

| Band | Frequency range |
| --- | --- |
| SR / Fieldlink 152 | 100.0 to 512.0 MHz |
| LR / Fieldlink LR-20 | 30.0 to 99.9 MHz |

The band is inferred from PRI. Both frequencies in a pair must belong to the same band. There is no separate radio-type selector in the Eden table. The editor starts with ten rows and supports up to **128**; the running mission registry is capped at **128 records across modules**, not 128 per module.

### Example plan

| Name | PRI | PRI code | ADD | ADD code |
| --- | --- | --- | --- | --- |
| Command | 45.0 | 0042 | 46.0 | 0077 |
| Logistics | 47.0 | blank | blank | blank |
| Local | 111.0 | blank | 112.0 | blank |

Command is a protected LR pair, Logistics is an unencrypted LR single-frequency preset, and Local is an unencrypted SR pair. An LR station imports Command and Logistics; an SR station imports Local.

## Apply the plan to a placed station

1. Save the Radio Net Plan module's attributes first.
2. Open the station's **Fixed radio programming > Configure Fixed Radio** editor.
3. Compatible saved Net Plan entries are appended automatically. Review them and select at most one **Default** row.
4. Mark rows **Monitor** to scan their primary frequencies.
5. Select **Use Plan**, accept the station attributes, and save the mission.

Imported codes are retained and shown in row tooltips. A single-frequency preset supplies the same frequency/code to both PRI and ADD. Exact duplicate rows are suppressed; existing local rows and selections remain.

The station stores a **snapshot**, not a live link. Changing or deleting a Net Plan entry does not rewrite an already saved station profile. Reopen the station editor, review the appended entries and remove obsolete rows yourself. See [Placed Radios and Handsets](Placed-Radios-and-Handsets) for station usage and programming details.

### What Audience does and does not do

Audience filters access to records through the mission preset listing/application path. It is not radio encryption, a station interaction lock, or a restriction on who can hear a correctly tuned radio.

The fixed-station Eden import currently reads saved module rows and filters by **band**, not Audience. A BLUFOR Net Plan can therefore still supply rows to a station you author for another side. Check the station's saved contents explicitly, and use matching protection codes where intended.

## Edit the running registry in Zeus

Place **Fieldlink > Configure Radio Presets** to open the editor. Use **New**, **Save Preset**, or **Delete**, with name, PRI/code, optional ADD/code, and audience.

Only an authenticated curator can author this registry. Concurrent edits use a revision check: if somebody else changed it, the editor reloads the current records instead of silently overwriting them. Deleting a preset does not retune a radio that already used it.

**This does not repopulate personal programmer lists or update fixed-station snapshots.** Zeus edits modify the running registry only. They are not automatically written back into the Eden mission file. For a fixed station's runtime tuning, use the explicit station setup pattern in the [placed-radio scripting examples](Placed-Radios-and-Handsets#mission-scripting-examples).

## Use personal channels on carried radios

1. Open your SR or LR radio and show its programmer if hidden.
2. Choose **Edit** on an existing channel or **Add Channel**.
3. Enter the name, PRI/ADD frequencies and optional four-digit codes, then **Save Channel**.
4. Use **Swap** on the row to apply its pair to the selected radio. Editing alone does not retune it.
5. Use **Monitor** to include that row's primary frequency in receive-only scanning.

Each band starts with ten personal slots and supports up to 128. These are your channels, not a shared mission list. No separate programmer inventory item is needed for the stock UI, and no Signal Tool apps are granted by the programmer.

Swap preserves volume, ear routing and speaker mode. Manual frequency entry still works; it displays **MANUAL** and does not overwrite a saved channel. **SWITCHING** means a channel change is awaiting server acknowledgement, not proof of successful reception.

### Shortcuts

Under **Configure > Controls > Configure Addons > Fieldlink > Radios**:

| Default binding | Action |
| --- | --- |
| Alt + Left / Right | Previous/next SR channel |
| Ctrl + Alt + Left / Right | Previous/next LR channel |
| Alt + 1 through Alt + 0 | SR slots 1 through 10 |
| Ctrl + Alt + 1 through Ctrl + Alt + 0 | LR slots 1 through 10 |

Later slots are accessible through cycling and the programmer. Use on-screen controls while a dialog is open; these channel shortcut handlers do not operate through dialogs. PRI/ADD PTT has its own bindings and behavior.

### Monitoring and saving

Monitor scans **PRI only**, never the row's ADD. One scanned conversation is heard at a time and yields to traffic on the active receivers. It waits for about 700 ms of quiet before moving on. Transmitting always uses your selected radio's PRI or ADD, not the scanned frequency.

There is no separate Scan button or scan-toggle binding. Removing the final monitored row across both bands stops scanning. The Monitoring counter counts selected rows in the displayed band, even when the receiver deduplicates identical frequency/code combinations.

Channel edits and monitor choices use Fieldlink's local saved settings. **Save radio settings** also captures an explicit snapshot of both personal plans, monitor choices and selected channels. **Restore radio settings** restores that snapshot. Later autosaved edits do not silently update the explicit snapshot. Old snapshots without channel data leave current personal plans intact.

The Audio tab has PRI/ADD volume trims, ear routing and optional priority listening. Priority lowers other active streams to 35 percent and starts off each mission. See [Radios and Channels](Radios-and-Channels) for everyday radio controls.

## Config attributes and data formats

Radio Net Plan is a mission module, not a CfgWeapons preset property. No custom addon is needed for ordinary authoring.

| Attribute/class | Identifier | Meaning |
| --- | --- | --- |
| Radio Net Plan module | `fieldlink_radioNetPlanModule` | Eden module class |
| Radio channels | `fieldlink_netPlan_channels` | Eden attribute storing a serialized row-array string; runtime variable is `Channels` |
| Available to | `fieldlink_netPlan_audience` | Eden attribute; runtime variable is `Audience` |
| Configure Radio Presets | `fieldlink_radioPresetsZeus` | Zeus authoring module |

Audience values are **0 Everyone, 1 BLUFOR, 2 OPFOR, 3 Independent, 4 Civilian**. They are this module's mapping, not a universal Arma side-number convention.

Net Plan rows contain **frequency strings**, unlike the numeric-MHz rows in fixed-station plans:

```sqf
private _rows = [
    ["Command", "45.0", "0042", "46.0", "0077"],
    ["Logistics", "47.0", ""],
    ["Local", "111.0", "", "112.0", ""]
];
```

Three fields mean `[name, PRI, code]`; five mean `[name, PRI, code, ADD, ADDcode]`. Empty ADD in a five-field row also creates a single-frequency record. Store rows with `str _rows`; do not supply compiled code or confuse this format with fixed-station or personal-channel storage.

## Code examples

### Fill a selected Eden module

Run this from an **Eden editor script/debug console**, with one Radio Net Plan module selected. It edits saved Eden attributes, not the running mission registry:

```sqf
private _modules = (get3DENSelected "logic") select {
    typeOf _x == "fieldlink_radioNetPlanModule"
};
if (count _modules == 1) then {
    private _rows = [
        ["Command", "45.0", "0042", "46.0", "0077"],
        ["Logistics", "47.0", ""]
    ];
    (_modules select 0) set3DENAttribute ["fieldlink_netPlan_channels", str _rows];
    (_modules select 0) set3DENAttribute ["fieldlink_netPlan_audience", 1];
};
```

Reopen the module editor to review the result, save the mission, then reopen any station editor that should import it. This replaces the selected module's channel rows. It does not overwrite personal saved channels or existing station snapshots.

The runtime module loader registers once. Changing `Channels` on an already registered module and calling its loader again is not a supported live-edit workflow; use Zeus for the mission registry or explicit station programming for a station.

### Validate preset input

The shared validator accepts six fields for a frequency preset or nine for a paired channel:

```sqf
private _input = [
    "Command", "45.0", "LR", 1, "0042", true,
    "46.0", "0077", true
];
private _record = [_input] call fieldlink_fnc_radios_presetValidate;
// [] means invalid. A valid record contains transport frequencies in tenths of MHz.
```

The fields are name, PRI string, band (`""` to infer, `"SR"`, or `"LR"`), audience, PRI code, PRI protection enabled, then optional ADD string/code/protection enabled. This API expects a four-digit code string even when protection is false; use `"0000", false` for an unencrypted slot. The GUI translates blank code fields into that representation.

Validation is read-only. It neither registers a preset nor retunes a radio. Do not feed the returned numeric transport record back into a format that expects MHz strings.

### Convert Net Plan rows into a fixed-station plan

On the **server**, after initialization, with an Eden LR station named `hqRadio`:

```sqf
private _rows = [
    ["Command", "45.0", "0042", "46.0", "0077"],
    ["Logistics", "47.0", ""]
];
private _stationRows = [1, _rows] call fieldlink_fnc_radios_worldNetRows;
if (count _stationRows == 2) then {
    private _plan = [45.0, 46.0, _stationRows, 1, [2]];
    private _valid = ([1] + _plan) call fieldlink_fnc_radios_worldProfile;
    if (_valid isNotEqualTo []) then {
        hqRadio setVariable ["fieldlink_worldPlan", str _plan];
        hqRadio setVariable ["fieldlink_worldProfile", []];
        [hqRadio] call fieldlink_fnc_radios_worldRegister;
    };
};
```

Band 1 means LR, 0 means SR. This selects Command as default and monitors Logistics PRI. The conversion rejects incompatible/invalid rows, preserves codes, and expands a single-frequency entry into matching PRI/ADD slots. The explicit count check prevents applying unexpected partial input in this example. Station default/monitor indices are **1-based**. Clearing the cached profile lets the next world update load the new plan.

This programs one station; it does not create a mission registry entry or change any player's personal plan.

### Add a personal channel from a player integration

Run this only as an explicit local player operation, after Fieldlink has initialized. It writes that player's saved LR plan:

```sqf
private _data = [
    "Command", "45.0", "LR", 0, "0042", true,
    "46.0", "0077", true
];
private _saved = ["put", "LR", [-1, _data]] call fieldlink_fnc_radios_channels;
```

Index **-1 appends**; nonnegative indices edit an existing **zero-based** slot. The function returns false for invalid input or an unavailable slot. Repeated appends create additional entries, so do not put this in a repeating loop or unconditional reconnect handler. Saving a row does not tune the radio.

Once a working LR radio is selected and its client state is available, these are separate local operations:

```sqf
// Select the first personal LR channel.
["swap", "LR", 0] call fieldlink_fnc_radios_channels;

// Toggle monitoring of that row. Calling again turns it back off.
["monitor", "LR", 0] call fieldlink_fnc_radios_channels;
```

They operate on slot 0, not necessarily the newly appended row. Retuning still goes through server ownership/band checks. The monitor operation is a toggle, not an idempotent enable command. Use the normal programmer when no custom integration is needed.

Custom radio addons inherit these workflows through their normal radio family definition. They do not need a separate per-item Net Plan config hook. A custom **Programmer** UI provider can change layout through [Configuration and Scripting](Configuration-and-Scripting#custom-device-layouts-and-appearance), without changing data ownership or permissions.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Mission presets missing from carried programmer | Expected in the current build; it shows personal channels only |
| No Frequencies tab or separate Scan button | Older workflow; use personal channels, manual tuning and Monitor |
| Row rejected | Name length, valid frequency strings, same-band PRI/ADD, four-digit codes |
| Leading-zero code changed | Store codes as strings, such as `"0042"`, not numbers |
| Station did not import entries | Save module attributes first; open the correct-band station editor |
| Station ignored Audience | Fixed-station import filters band, not module audience |
| Zeus edit did not retune a station | Registry edits do not rewrite its saved/cached profile |
| Later modules have missing records | Combined mission registry limit is 128 |
| Editing a personal row did not retune | Use Swap after saving |
| Monitoring hears the wrong slot | Monitor receives PRI only; PTT remains selected PRI/ADD |
| Restored settings brought back an older plan | Explicit radio snapshots are separate from autosaved edits |

## Version and verification

Checked against Fieldlink **0.1.0.236**, revision `86ce4d3`. This guide was checked against current source, with link and formatting validation. No new in-game testing was run. Eden save/reopen, curator concurrency, dedicated/JIP behavior, personal persistence and station reception remain runtime checks.

Source references:

- [Module classes/attributes](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/config.cpp), [Eden editor](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_presetEden.sqf), and [module loading](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_presetModule.sqf)
- [Validation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_presetValidate.sqf), [audience filtering](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_presetList.sqf), and [Zeus authoring](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_presetServer.sqf)
- [Station import](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_worldNetRows.sqf) and [station editor](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_worldEden.sqf)
- [Personal channel API](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_channels.sqf), [programmer](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_programmer.sqf), and [channel bindings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_channelKeys.sqf)
