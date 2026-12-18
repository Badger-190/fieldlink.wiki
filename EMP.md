# EMP

Fieldlink EMP pulses disable vehicle systems and electronic equipment in an area. Equipment stays in inventory and saved radio/tablet settings remain intact. Mission makers choose the radius, strength, affected systems and recovery behavior.

## Activate an EMP device as a player

1. Find an object that the mission maker or Zeus configured as an EMP device.
2. Approach within **4 metres** and use **Activate EMP device** in the scroll menu or ACE object interaction.
3. The pulse fires immediately. A one-shot device cannot fire again; a reusable device becomes available after its cooldown.

The device must be intact, you must be alive and conscious, and player activation must be enabled. There is no separate stock EMP inventory item. Ordinary scenery becomes a device through module/script setup or custom addon configuration.

The emitting device is protected from its own pulse, along with its occupants and equipment attached directly to it. This does not protect it from other EMPs. A nearby player is not protected merely because they pressed the action.

## What an EMP affects

| System | Effect during an outage |
| --- | --- |
| Carried, mounted and placed Fieldlink radios | Transmission/reception stops; channels, tuning and volume remain saved |
| Vehicle intercom and infantry phone | The vehicle communication path stops independently of proximity speech |
| Tablet, phone, Signal Tool and carried programmer | Functions become unavailable; supported open screens close |
| Speakers and vehicle music | Streaming stops; playback intent is retained |
| Jammers, relay towers, boosters and rescue beacons | Their communications/electronic function stops |
| Vehicles | Engines/lights are held off; supported NV/TI equipment and sensors are disabled |
| UAVs and terminals | Affected UAV/terminal connections are disconnected |
| Personal electronics | Supported NVGs, GPS, weapon lights/lasers and electronic optics lose availability |

EMP does not delete loadouts or reset tablet files, operation plans, contacts or radio presets. It does not replace Fieldlink's native voice processing. Proximity speech remains a separate path.

Third-party scripted electronics may need an adapter. Marking an object as electronic does not give Fieldlink control over every custom script, MFD or mine-detector implementation.

## Recovery: Arcade and Realism

**Configure Addons > Fieldlink EMP > Behavior** selects the server-enforced default. A pulse can override that mode.

| Mode | Default vehicle recovery | Default equipment recovery |
| --- | --- | --- |
| Arcade | 120-second timed outage | 120-second timed outage |
| Realism (default) | Repair | 300-second timed outage |

Realism class/object overrides can select a timer or repair. A timer of **0 means no automatic recovery**, not immediate recovery.

For a repair-mode vehicle with suitable engine, avionics or battery hitpoints, EMP raises those hitpoints to at least 0.95 damage. Use ACE's normal vehicle repair workflow, or Arma repair without ACE. Recovery waits until the affected hitpoints are below 0.94 and the owning machine has acknowledged the damage. Greater existing damage is preserved; recovery does not heal unrelated battle damage.

For repair-mode equipment or vehicles without suitable hitpoints:

1. Use **Repair EMP electronics (10 seconds)** on the affected object/carrier through the scroll menu or ACE interaction. ACE self-interaction also supports your own affected equipment.
2. With ACE Repair loaded, you need an ACE engineer qualification **and** a toolkit. Without ACE Repair, you need the engineer trait **or** a toolkit.
3. Stay within **4 metres** for **10 seconds**. Moving away, death or unconsciousness cancels the repair.

The action is not offered as a shortcut around outstanding vehicle hitpoint repairs. Timed faults recover automatically. Repeated pulses never shorten an outage, and cannot turn an existing permanent/repair fault into an expiring timer.

Faults follow numbered radios, backpacks and supported inventory/deployment transfers. Identical unnumbered copies share a class-level fault because they lack separate item identities. Dropping or repacking equipment is not a repair method. Faults are mission state, not portable damage stored in saved loadouts.

## Set up a device in Eden

1. Place an object or vehicle to act as the emitter. Give it a variable name, for example `myDevice`.
2. Place **Modules > Fieldlink > EMP Device / Pulse**. Optionally name it `myEmpModule` for scripting.
3. Synchronize the module to the emitter.
4. Configure the attributes below. For a player-operated test, leave **Activate at mission start** off and **Allow nearby players to activate synced device** on.
5. Save and start the mission, then approach the emitter and activate it.

Without a synchronized emitter, a scripted/triggered pulse uses the module position. When a module activation has multiple synchronized emitters, each intact emitter produces a pulse. A destroyed emitter does not relocate its pulse to the module position. Avoid synchronizing unrelated physical objects, since they can become emitters too.

### Module attributes

The code key is the variable stored on the module.

| Attribute | Code key | Default / meaning |
| --- | --- | --- |
| Pulse radius (metres) | `Radius` | 500; runtime range 1 to 10000 metres |
| Pulse strength (0-100) | `Power` | 100; runtime range 0 to 100 |
| Mode: -1 settings, 0 Arcade, 1 Realism | `Mode` | -1 follows addon settings |
| Reusable cooldown (seconds) | `Cooldown` | 60; activation enforces a minimum of 1 second |
| Reusable device | `Reusable` | Off; one successful activation consumes the device |
| Activate at mission start | `AutoStart` | Off |
| Allow nearby players to activate synced device | `PlayerActivation` | On |
| Affect vehicles | `Vehicles` | On |
| Affect electronics | `Equipment` | On |
| Affect vehicle intercoms | `Intercom` | On, independent of the other target flags |
| Sound and visual effects | `Effects` | On; disabling this does not prevent outages |

Older saved modules may retain player activation as off. Check that checkbox if the action is missing.

### Trigger and hacking activation

Synchronize a trigger to the EMP module to activate when the combined trigger state changes from no active linked triggers to at least one active trigger. A trigger remaining active does **not** repeatedly fire a reusable device. It must become inactive and active again, and the cooldown must have elapsed. An edge attempted during cooldown is not queued for later firing.

For a hacking objective, synchronize the EMP module to the Fieldlink hack target or its corresponding hacking objective module. A **successful hack** activates it. One-shot/cooldown restrictions still apply. See [Signal Tool, Jamming and Hacking](Signal-Tool-Jamming-and-Hacking) for objective setup.

## Use EMP tools in Zeus

Under **Fieldlink**, use:

- **Fire EMP Pulse**: place it where you want the pulse, configure radius, strength, mode and target flags, then select **Fire EMP**.
- **Set Up EMP Device**: place it on an object, configure it, then select **Create device**. This enables its action; creating it does not fire it.
- **Configure EMP Protection**: place it on a target, change resistance/recovery fields, then select **Apply protection**.

Device and protection setup require a target object. Runtime configuration submissions are restricted to Zeus; ordinary players use the enabled device action. Protection changes affect future pulses, not already applied faults.

## Resistance and mission settings

Exposure falls linearly with distance, then resistance reduces it:

```text
effective strength = pulse strength * (1 - distance / radius) * (1 - resistance / 100)
```

A strength-100 pulse halfway through its radius produces strength 50 before resistance. A target with resistance 40 receives effective strength 30. The default equipment/vehicle failure threshold is **10**. A target exactly on the outer radius receives zero exposure.

Intercom has its own threshold, default **30**. Its resistance normally starts at vehicle resistance plus 20, capped at 100, unless overridden. Occupants who are not turned out also gain protection from the vehicle's resistance for carried electronics.

Default resistance categories under **Configure Addons > Fieldlink EMP > Resistance**:

| Category | Resistance |
| --- | --- |
| Cars | 10 |
| Armored vehicles | 40 |
| Helicopters | 20 |
| Planes | 25 |
| Artillery | 30 |
| Boats / ships | 15 |
| UAVs / UGVs | 10 |
| Static weapons | 10 |
| Other land vehicles | 10 |
| Other aircraft | 20 |
| Electronic equipment | 0 |

Artillery and UAV classification takes priority over the underlying vehicle family. Resistance **100 is immune**. Mode, category resistance, timers and thresholds are server-enforced CBA settings. Client-only **EMP effect volume** and **EMP screen effects** control local presentation, not outages. Existing **Enable RPT Debug** controls Fieldlink diagnostics and defaults off.

## Protection attributes and config

In an Eden object's **Fieldlink EMP** attributes, configure resistance, Realism recovery type/time, and separate intercom resistance. Leave recovery type blank to inherit; numeric object overrides use **-1** to inherit. Explicit **0** is valid. Zeus also accepts `inherit` in its recovery-type field.

For general resistance and Realism recovery, precedence is **object override, inherited class config, category defaults**. An intercom object value of -1 falls back to vehicle resistance plus 20; omit the object override when you want a class-specific intercom value to apply.

These properties belong inside your custom **CfgVehicles** or electronic **CfgWeapons** class, not in mission `description.ext`:

```cpp
fl_emp_resistance = 40;           // 0..100; 100 is immune
fl_emp_recovery_type = "timer";  // "timer" or "repair"
fl_emp_recovery_time = 180;       // seconds; 0 never recovers automatically
fl_emp_intercom_resistance = 60; // optional vehicle intercom protection
fl_emp_electronic = 1;           // identify additional electronic classes
```

For a three-minute Realism outage, use those values. For repair recovery, set `fl_emp_recovery_type = "repair";`; the timer is then not the recovery mechanism. Recovery overrides apply in Realism, while Arcade uses its shared timer. Class/object recovery seconds clamp to 0 through 86400.

Equivalent **Eden vehicle Init** example:

```sqf
if (isServer) then {
    this setVariable ["fl_emp_resistance", 40, true];
    this setVariable ["fl_emp_recovery_type", "timer", true];
    this setVariable ["fl_emp_recovery_time", 180, true];
    this setVariable ["fl_emp_intercom_resistance", 60, true];
};
```

Place overrides on the intended target. An override on an inventory carrier can also influence the electronic items evaluated on that carrier.

## Custom EMP device config

Device properties use **`lf_`**. Protection properties use **`fl_`**. Keep that spelling distinction.

Inside an existing placeable **CfgVehicles** class in your separate addon:

```cpp
lf_isEMP = 1;         // automatic registration; 0 opts out
lf_emp_range = 750;   // metres, clamped to 1..10000
lf_emp_strength = 90; // clamped to 1..100 for registered devices
```

Child classes inherit these fields. Declare `fieldlink_emp` and the actual base/model addon dependencies in `CfgPatches.requiredAddons[]`. These are class fragments, not a complete addon. See [Configuration and Scripting](Configuration-and-Scripting#build-a-separate-equipment-addon) for packaging.

Fieldlink registers eligible objects at initialization and creation. No module is needed. The device is one-shot by default and offers the normal activation action. An explicitly bound Eden/Zeus controller supplies its own settings. Avoid assigning multiple controllers to one object.

## Mission scripting examples

Run state-changing examples on the **server**, after Fieldlink initialization and after the named objects/modules exist. `myDevice` and `myEmpModule` are example Eden variable names; replace them with yours.

### Turn a normal object into a reusable device

Put this in **initServer.sqf** for an Eden object named `myDevice` with no other EMP controller:

```sqf
myDevice setVariable ["lf_isEMP", 1, true];
myDevice setVariable ["lf_emp_range", 750, true];
myDevice setVariable ["lf_emp_strength", 90, true];
[myDevice] call fieldlink_fnc_emp_register;

myDevice setVariable ["Reusable", true, true];
myDevice setVariable ["Cooldown", 60, true];
myDevice setVariable ["Mode", 0, true]; // Arcade for this device
```

Registration enables the action but does not fire. Re-registering an already controlled object does not overwrite its settings. Omit the final three lines for a one-shot device following the mission's mode.

### Activate a device or module

From a server-only trigger or server script:

```sqf
if (isServer) then {
    [myDevice] call fieldlink_fnc_emp_activate;
};
```

Alternatively use `[myEmpModule] call fieldlink_fnc_emp_activate;` for the module. Do not run both unless you intend two requests. This interface respects one-shot/cooldown state and returns false when unavailable. It is a trusted server call, not a public client remote-execution endpoint. Player distance/consciousness checks belong to the normal interaction path.

### Fire a direct pulse

For a scripted mission effect without device activation state:

```sqf
if (isServer) then {
    [getPosASL myDevice, 750, 90, -1, [true, true, true], true, [myDevice]]
        spawn fieldlink_fnc_emp_pulse;
};
```

| Argument | Meaning |
| --- | --- |
| `getPosASL myDevice` | ASL pulse position |
| `750` | Radius in metres |
| `90` | Strength, 0 to 100 for the direct API |
| `-1` | Use settings; 0 Arcade, 1 Realism |
| `[true, true, true]` | Affect vehicles, equipment, intercom, in that order |
| `true` | Play effects |
| `[myDevice]` | Protected sources, including occupants and directly attached equipment |

This scheduled API **bypasses device one-shot/cooldown state**. Enforce repetition limits in your script. The optional protected array defaults to empty. Include the emitter if it should be protected. For an intercom-only pulse, use target flags `[false, false, true]`.

### Query faults in a compatibility adapter

Availability queries can run where your integration needs them:

```sqf
private _vehicleOffline = [myVehicle] call fieldlink_fnc_main_empDisabled;
private _intercomOffline = [myVehicle, "intercom", false]
    call fieldlink_fnc_main_empDisabled;
private _tabletOffline = [player, "fieldlink_tablet"]
    call fieldlink_fnc_main_empDisabled; // player-client example
```

Use the actual item class/numbered radio identity for item checks. For a backpack, query that object's whole-object fault. The helper returns false without an active fault, including when the EMP addon is absent but Fieldlink main is present. Your adapter must use the result to stop its unsupported third-party behavior.

### Observe outage and recovery events

Register once in **initServer.sqf** for authoritative mission logic:

```sqf
["fieldlink_emp_disabled", {
    params ["_object", "_key", "_fault"];
    _fault params ["_faultKey", "_deadline", "_recoveryType", "_strength"];
    // Update your mission objective here.
}] call CBA_fnc_addEventHandler;

["fieldlink_emp_recovered", {
    params ["_object", "_key"];
    // Update your mission objective here.
}] call CBA_fnc_addEventHandler;
```

These are CBA global events, received wherever a handler is registered. Keep authoritative rewards on the server and tolerate repeated disable notifications. Keys are item classes, `*` for a whole object, or `intercom`. Fault rows are `[key, deadline, recoveryType, strength]`: deadline -1 means permanent timer, -2 means repair, otherwise it is a `serverTime` deadline. Query current state for late joiners instead of assuming they received old events.

### Explicit recovery and scripted item conversion

Remove specified faults on the server:

```sqf
if (isServer) then {
    [myVehicle, "*"] call fieldlink_fnc_emp_recover;
    [myVehicle, "intercom"] call fieldlink_fnc_emp_recover;
};
```

`*` means the whole-object fault, not every carried item. Item faults need their exact stored key and current carrier/object. Clearing a fault does not repair engine/avionics/battery damage or unrelated combat damage; arrange physical repairs separately.

If your addon converts an affected item into a deployed object, preserve its fault before deleting the source:

```sqf
// Server-side fragment in your conversion implementation.
// Both objects must exist; use their real source/destination keys.
[_sourceCarrier, _sourceItemClass, _deployedObject, "*"]
    call fieldlink_fnc_emp_convert;
```

This transfers an active fault's remaining timer/repair state. It does not create objects or move inventory for you. Existing Fieldlink conversions are integrated. Scripted replacement outside normal inventory events needs equivalent handling.

## Troubleshooting

| Problem | Check |
| --- | --- |
| No Activate EMP device action | Within 4 metres, intact target, player activation enabled, controller registered, not consumed/cooling down; check older module attributes |
| Zeus device setup did not fire | Expected: use the configured object's activation action |
| Reusable trigger fires only once | Linked-trigger state needs a new inactive-to-active edge after cooldown |
| Target stays online | Check target flags, falloff, resistance, thresholds and source protection; third-party electronics may need adapters |
| Equipment does not recover | Check timer 0, repair mode, repeated pulses, repair qualifications and outstanding hitpoint repairs |
| Protection changes did not fix an outage | They affect future pulses; use the existing recovery path for current faults |
| Vehicle cannot drive after scripted recovery | Recovery does not heal engine/avionics/battery hitpoints |
| Large pulse causes a hitch | Discovery is scheduled, but a 10 km radius can scan many objects; profile your mission |

## Version and verification

Checked against Fieldlink **0.1.0.236**, revision `86ce4d3`. This wiki update includes source, link and diff checks, not new in-game testing. The development checkpoint records automated EMP coverage; Eden/Zeus interaction, ACE/vanilla repair, dedicated multiplayer, JIP, locality changes and performance still need runtime acceptance.

Source references:

- [System documentation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/docs/Systems/EMP.md)
- [Config and attributes](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/emp/config.cpp) and [CBA settings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/emp/functions/fnc_preInit.sqf)
- [Player actions](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/emp/functions/fnc_device.sqf) and [server requests](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/emp/functions/fnc_request.sqf)
- [Registration](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/emp/functions/fnc_register.sqf), [activation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/emp/functions/fnc_activate.sqf), and [pulse API](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/emp/functions/fnc_pulse.sqf)
- [Protection profiles](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/emp/functions/fnc_profile.sqf), [repair requirements](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/emp/functions/fnc_repairAllowed.sqf), and [fault query](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/main/functions/fnc_empDisabled.sqf)
- [Recovery](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/emp/functions/fnc_recover.sqf) and [conversion](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/emp/functions/fnc_convert.sqf)
