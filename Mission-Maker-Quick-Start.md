# Mission-Maker Quick Start

This walkthrough builds a small BLUFOR mission with radios, tablet roles, an OrBat directory and player-operated resupply. It uses stock equipment and fixed mission slots so the initial setup is easy to inspect. It is a configuration example, not a pretested downloadable mission.

## 1. Prepare the host

Load CBA_A3 and the same Fieldlink build on the host/server and clients. Follow [Server Setup](Server-Setup) for the advertised host, both UDP ports and full native package. Voice starts with the mission; no Fieldlink voice-registration module is needed.

For the first test, use a clear area with no active jammers or EMP effects. Keep default role limits, disable expanded unassigned access, and use combined RTO mode. This makes missing assignments visible rather than masking them with expanded permissions.

In **Configure Addons > Fieldlink Tablet**:

| Setting | Test choice |
| --- | --- |
| Expanded tablet access for unassigned players | Off |
| Split RTO into JTAC and Forward Observer | Off |
| Allow medics to request Medevac | On |
| Commander slots | One, Unlimited off |

Set these in the mission/server settings UI as appropriate. A server-enforced policy can override the mission. Do not change the host's connection settings just to run this example.

## 2. Create six playable slots in three groups

In Eden, create these BLUFOR groups. Set **group variable names** on the groups and **unit variable names** on the individual units. Keep the names distinct.

| Group variable | Unit variable | Intended tablet role/duty |
| --- | --- | --- |
| `demoHQ` | `demoCommander`, group leader | Infantry Battlefield Commander |
| `demoHQ` | `demoLogistics` | Infantryman, Logistics support duty |
| `demoRifle` | `demoLeader`, group leader | Infantry Squad Leader |
| `demoRifle` | `demoRTO` | Infantryman, RTO |
| `demoRifle` | `demoMedic` | Infantryman, Medic |
| `demoAir` | `demoPilot`, group leader | Air Pilot |

Make all six playable. Support providers must be real logged-in players, not unoccupied AI slots. You can test individual pairs first, but seeing all directories/workflows together requires the relevant slots to be occupied.

Provide appropriate vehicles and actual supplies: a truck/crates for Logistics, a suitable aircraft for the Pilot, and medical equipment according to your mission. Tablet duties do not create cargo, fuel or ACE qualifications. Keep normal loadouts and controls alongside the added equipment.

## 3. Supply equipment

In each intended radio/tablet user's Eden Init field, with room in inventory:

```sqf
this addItem "fieldlink_radio_152";
this addItem "fieldlink_tablet";
```

For command, RTO and Pilot, optionally add an LR set as well:

```sqf
this addItem "fieldlink_radio_lr";
```

These snippets are initial equipment only. For respawn, use the mission's normal loadout framework and verify that replacements receive the items. Do not repeatedly add them from a polling loop or supply numbered radio identities directly.

## 4. Configure one Squad Manager per group

Place three **Systems > Fieldlink > Squad Manager** modules, one for each group. Synchronize each to its own group leader or select its group inside **Slot assignments > Edit Squad Slots and Radios**. Do not synchronize a module to units from other groups.

Configure the roles/duties in the table above and select **Use assignments**, accept the outer attributes and save the mission. Squad Manager supplies the fixed login roles and duties; do not then try to replace the managed groups with manual Apply squad.

### Equivalent Eden script example

Select exactly one intended Squad Manager. Run this script with `_which` set to **0 for HQ, 1 for Rifle, or 2 for Air**, then repeat for the other selected modules. It replaces the selected module's plan; it does not create modules or units.

```sqf
private _which = 0;
private _plans = [
    [1, "demoHQ", "Infantry", [
        ["demoCommander", "Commander", "Battlefield Commander", "YELLOW", false, false, false, ""],
        ["demoLogistics", "Logistics", "Infantryman", "MAIN", false, false, false, "logistics"]
    ], [], "WEST"],
    [1, "demoRifle", "Infantry", [
        ["demoLeader", "Squad leader", "Squad Leader", "YELLOW", false, false, false, ""],
        ["demoRTO", "RTO", "Infantryman", "RED", false, true, false, ""],
        ["demoMedic", "Medic", "Infantryman", "BLUE", true, false, false, ""]
    ], [], "WEST"],
    [1, "demoAir", "Air", [
        ["demoPilot", "Pilot", "Pilot", "MAIN", false, false, false, ""]
    ], [], "WEST"]
];
private _modules = (get3DENSelected "logic") select {
    typeOf _x == "fieldlink_squadManagerModule"
};
private _plan = _plans select _which;
if (count _modules == 1 && {
    [_plan] call fieldlink_fnc_tablet_slotValidate
}) then {
    (_modules select 0) set3DENAttribute ["fieldlink_slotPlan", str _plan];
};
```

Reopen each module editor to review its saved group/slots, confirm and save. The schema is `[version, groupReference, branch, slots, radioRows, sideKey]`; rows contain `[unitReference, positionLabel, role, color, medic, RTO, fireteamLeader, supportDuty]`. Empty radio rows are intentional because carried programmers currently use personal channels.

The validator checks structure. Runtime module initialization also checks ownership, group side and conflicting managers. Changing a runtime variable or re-calling an already applied loader is not the supported way to replace these slots.

## 5. Add an OrBat directory

Place **OrBat Manager** and use its roster editor to organize the three existing groups. This adds directory/formation metadata; it does not substitute for the Squad Manager role setup.

For a reproducible example, select exactly one OrBat Manager and run in Eden:

```sqf
private _plan = [1, "Demo Task Force", "WEST", [
    ["demoInf", "Ground Element", "Infantry", "Infantry", "demoHQ", [
        ["demoSquad", "Rifle Squad", "Rifle", "demoRifle"]
    ]],
    ["demoAviation", "Air Element", "Air", "Air", "", [
        ["demoFlight", "Support Flight", "Rotary", "demoAir"]
    ]]
]];
private _modules = (get3DENSelected "logic") select {
    typeOf _x == "fieldlink_orbatManagerModule"
};
if (count _modules == 1 && {
    [_plan] call fieldlink_fnc_tablet_orbatValidate
}) then {
    (_modules select 0) set3DENAttribute ["fieldlink_orbatPlan", str _plan];
};
```

Review and save. Optional links from Squad Managers to this OrBat Manager must match the side/branch and group assignments already authored. Naming a formation Support Flight does not create a live Flight Commander record or assign an aircraft. This example intentionally keeps one standalone Pilot; expand it using [Flight and Squadron Management](Flight-and-Squadron-Management) when needed.

## 6. Establish the radio plan

Give players a simple briefing table:

| Net | Family | PRI | ADD | Protection |
| --- | --- | --- | --- | --- |
| Rifle | SR | 100.0 | 100.1 | Off for initial test |
| Command/Air | LR | 45.0 | 46.0 | Off for initial test |

Players edit/add these personal channels in the Programmer, then **Swap** to select them. Both parties need a compatible family. SR cannot tune to LR frequencies. Save personal radio settings explicitly if desired.

**Radio Net Plan modules do not populate the current carried personal-channel lists or automatically tune players.** Use them when authoring fixed/placed stations. For an optional station, place a supported fixed radio, configure/import its station plan and test it separately. See [Radio Net Plans and Presets](Radio-Net-Plans-and-Presets) and [Placed Radios and Handsets](Placed-Radios-and-Handsets) for those exact attributes/examples.

## 7. Run the cooperative checks

| Check | Expected evidence |
| --- | --- |
| Two nearby players speak | Both hear each other and can mute/change speaking level |
| Radio call both directions | Correct PRI/ADD and no protection mismatch; both confirm reception |
| Open tablets | Each receives its configured role/duty; no unexpected expanded access |
| Open OrBat | Correct company/groups and currently eligible members |
| Commander sends an announcement | Intended recipients see it; Acknowledge updates command history |
| RTO requests Ground Resupply | Logistics player appears, receives request, accepts and manually completes after delivery |
| RTO requests Air Resupply/Transport | Occupied eligible Pilot slot appears; request and response reach both players |
| Medic opens Squad Medical | Own group is shown; unsupported readings are N/A |
| Disconnect/rejoin or respawn | Slot role/equipment and intended UI access recover without duplicate application |

The providers carry out tasks manually. Available/Busy is task state, not inventory readiness. With combined RTO mode, the RTO can access both ground and air requests. If a server enforces split mode, the player must choose the relevant specialty and obtain approval for later changes.

For each check, record who observed what, the loaded version, and any mismatch. A solo preview with AI occupying service slots does not prove the player-provider workflow. Validate on the actual dedicated server before declaring the mission ready.

## Extend the mission

Add one system at a time after the baseline succeeds:

- [Armor crews and platoons](Armor-Crew-and-Platoon-Management), remembering crew Apply changes Arma groups.
- [Attachments and Engineers](Attachments-and-Engineers), with eligible live rosters; an OrBat label alone does not grant Engineer duty.
- [Op Board](Op-Board), with explicit publication; a stored Eden draft is not automatically published at mission start.
- [Rescue Beacons](Rescue-Beacons), [jamming/hacking](Signal-Tool-Jamming-and-Hacking) and [EMP](EMP), using their own mission attributes.
- [Custom Equipment](Custom-Equipment) and [Custom Themes and Device Layouts](Custom-Themes-and-Device-Layouts), with matching companion addons.

Use [Troubleshooting and Compatibility](Troubleshooting-and-Compatibility) if the baseline fails. Keep actual gameplay screenshots separate from editor/browser previews when recording acceptance evidence.

## Verification

Schemas and behavior checked against **0.1.0.236**, revision `86ce4d3`. The example has not been run as a six-player mission in this documentation session. Equipment capacity, native Eden attribute roundtrips, dedicated role binding and reconnect/respawn remain runtime checks.

Sources: [slot schema](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_slotValidate.sqf), [slot initialization](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_slotApply.sqf), [OrBat schema](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_orbatValidate.sqf), [capability resolution](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_access.sqf), and [support provider checks](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_supportProvider.sqf).
