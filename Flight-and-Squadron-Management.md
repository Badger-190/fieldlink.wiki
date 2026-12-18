# Flight and Squadron Management

Fieldlink's Air organization links **Pilots** to a **Flight Commander**, then links flights to a **Squadron Commander**. These applied relationships drive My Flight and normal Air BFT visibility. They do not merge Arma groups, rename groups, move players into aircraft, change engine group leaders, or command AI flights.

## Roles and apps

Carry a `fieldlink_tablet` and log in under **Air** with the appropriate role.

| Air role | Organization controls |
| --- | --- |
| Pilot | My Flight and personal aircraft type |
| Flight Commander | Manage Flight, My Flight and personal aircraft type |
| Squadron Commander | Manage Squadron, My Flight and personal aircraft type |
| Battlefield Commander | The branch-independent Commander workflow; this login does not substitute for Flight/Squadron Commander |

Role assignments and saved function-button shortcuts are separate. A shortcut cannot grant management permission. Mission-managed slots use their configured roles instead of manual role selection.

## Create and manage a flight

1. Have the intended members log in as same-side Air **Pilots**.
2. Log in as Air **Flight Commander** and open **Manage Flight**.
3. Enter a **Flight name**.
4. Add members from **Available pilots** to **Assigned pilots**.
5. Select **Apply assignments**. Check **My Flight** to confirm the applied roster.
6. To remove a member, select **Remove**, then **Apply assignments** again.

The commander is implicit and is not added as a Pilot row. A flight can link up to **32 Pilots**, with a name of up to **40 characters**. Mixed Fixed Wing and Rotary members are supported. Blank names receive a default based on the commander.

Each Pilot can belong to one flight. Applying a roster that includes someone linked to another same-side flight removes that person's link from the previous flight. Coordinate transfers before applying; there is no separate invitation/acceptance step.

New pilots must have a current same-side Air Pilot login. Previously assigned members whose sessions are absent may be retained; a returning member with a conflicting side, branch or role can make the draft invalid. Saved identities are not proof of current eligibility.

## Create and manage a squadron

1. Have each Flight Commander create and apply their flight first.
2. Log in as Air **Squadron Commander** and open **Manage Squadron**.
3. Enter a **Squadron name**.
4. Add entries from **Available flights** to **Assigned flights**.
5. Select **Apply assignments**.
6. To release a flight, select **Remove** and apply the revised roster.

A squadron can link up to **32 applied same-side flights**. It links each flight by its commander's player UID, not by aircraft, Arma group name or display name. A flight can belong to one squadron; assigning it elsewhere moves that link. The source flight must still have an applied same-side record when the squadron is applied.

The Squadron Commander is not a Pilot member of a subordinate flight. Their My Flight page can say **No flight assigned** while still showing the squadron name. Use **Manage Squadron** to inspect the linked flights.

## My Flight and aircraft type

Open **My Flight** to see the applied flight commander, members, their selected aircraft types and the linked squadron. Each eligible Air user selects their own **My aircraft type**:

- **Fixed Wing**
- **Rotary**

Flight and Squadron Commanders who also fly can select their own type. This is a mission-scoped label used in the support directory and Air marker presentation. It does not select/spawn an aircraft, reserve a seat, validate a loadout or restrict the provider to particular support tasks. Unselected types can display as **Not selected**.

Eligible Air Pilots, Flight Commanders and Squadron Commanders can receive CAS, Medevac, Transport and Air Resupply requests, including while on foot. They do not need to belong to an applied flight to be eligible providers. See [Orders and Support Requests](Orders-and-Support-Requests) and [Logistics and Resupply](Logistics-and-Resupply) for the delivery workflow.

## BFT behavior

In the normal Air view, Pilots and Flight Commanders see their flight. A Squadron Commander sees personnel from the squadron's linked flights, as well as their own track. Only current matching Air roles, side, living units and tablet eligibility produce tracks.

Personnel aboard the same aircraft share one aircraft track. On-foot personnel use individual-position group markers. The chosen aircraft-type label influences the icon; it is not a sensor classification or a guarantee of the actual aircraft model.

Other BFT rules remain separate, including All Units leadership view, Engineer tracks and temporary accepted air-support provider visibility. Flight links do not reveal enemy aircraft or all friendly air assets. See [BFT and Map Markers](BFT-and-Map-Markers).

## Templates and persistence

| Control | Effect |
| --- | --- |
| Apply assignments | Validates and replaces your live roster, including any transfers |
| Save template | Saves the current draft locally; it does not apply it |
| Load template | Loads the saved template into a draft; apply separately |
| Reset draft | Restores the current applied roster in the editor |

Flight and squadron templates have separate local save slots. Each save replaces that type's saved template. They contain identity links and names, not permissions or aircraft allocations. Apply revalidates the identities in the current mission.

Applied rosters and aircraft-type selections belong to the running mission and can survive reconnect by identity. A new mission requires explicit assignment again. Loading a template does not automatically recreate all subordinate flights, restore another player's aircraft type, or make an offline new Pilot eligible.

## Config attributes and mission setup

There is no dedicated Flight/Squadron module, aircraft membership flag or flight-size CBA setting. Live Air organization is separate from the Eden OrBat hierarchy.

| Existing setup | Purpose |
| --- | --- |
| `fieldlink_tablet` | Tablet equipment |
| `fieldlink_squadManagerModule` / `fieldlink_slotPlan` | Mission unit slots, including Air branch login roles |
| `fieldlink_orbatManagerModule` / `fieldlink_orbatPlan` | Authored organizational directory, not automatic live flight/squadron links |

For fixed roles, place **Systems > Fieldlink > Squad Manager**, synchronize it to the intended group's leader or select the group in the editor, then use **Slot assignments > Edit Squad Slots and Radios**. Set branch **Air** and choose Pilot, Flight Commander or Squadron Commander for the appropriate slots. Confirm **Use assignments**, accept attributes and save. Configure each managed group separately. See [OrBat and Squad Management](OrBat-and-Squad-Management) for full module ownership and validation rules.

Under **Configure Addons > Fieldlink Tablet > Roles and BFT**, `fieldlink_tablet_unassignedBft` defaults to `false` and controls expanded access for eligible unassigned users. It does not replace the Air role checks on management requests. `fieldlink_tablet_allowAllUnits` defaults to `false` and permits the alternative leadership BFT view, not broader roster-editing authority. There are no separate Pilot/Flight Commander/Squadron Commander quota settings; Battlefield Commander uses the shared Commander limits.

Diagnostics use the shared default-off **Enable RPT Debug** option. Aircraft, ammunition, passenger/cargo capacity and respawn loadouts remain mission setup responsibilities.

## Code examples

### Give a unit a tablet

In its Eden init field, allowing sufficient inventory space:

```sqf
this addItem "fieldlink_tablet";
```

### Configure Air login slots in Eden

Create a BLUFOR group with group variable name `airTeam`, containing units named `flightLead` and `wingPilot`. Select exactly one Squad Manager, then run this in the Eden debug console:

```sqf
private _plan = [1, "airTeam", "Air", [
    ["flightLead", "Flight commander", "Flight Commander", "YELLOW", false, false, false, ""],
    ["wingPilot", "Pilot", "Pilot", "MAIN", false, false, false, ""]
], [], "WEST"];
private _modules = (get3DENSelected "logic") select {
    typeOf _x == "fieldlink_squadManagerModule"
};
if (count _modules == 1 && {
    [_plan] call fieldlink_fnc_tablet_slotValidate
}) then {
    (_modules select 0) set3DENAttribute ["fieldlink_slotPlan", str _plan];
};
```

This replaces the selected module's plan. Review its group bindings, confirm and save. The six fields are `[version, groupReference, branch, slots, radioRows, sideKey]`. A slot is `[unitReference, positionLabel, role, color, medic, RTO, fireteamLeader, supportDuty]`. The empty radio list is intentional. Structural validation does not prove that named units exist or that there are no conflicting managers.

The module assigns roles; the Flight Commander still applies the live flight links. Use a corresponding Air `"Squadron Commander"` slot for the squadron leader. Do not reset module initialization flags or edit server registries to reconfigure live membership.

### Select your aircraft type

Run locally after initialization as a logged-in Air Pilot, Flight Commander or Squadron Commander:

```sqf
["orgUpdate", ["pilotType", "Fixed Wing"]] call fieldlink_fnc_tablet_request;
```

Use `"Rotary"` for the other supported choice. The request changes only the caller's label.

### Apply a flight from an explicit player action

Name an eligible Pilot unit `wingPilot` in Eden. Run locally as the Air Flight Commander after both players have logged in:

```sqf
if (!isNil "wingPilot" && {!isNull wingPilot}) then {
    private _uid = getPlayerUID wingPilot;
    if (_uid != "") then {
        private _draft = ["Falcon Flight", [[_uid, name wingPilot]]];
        private _validated = [_draft] call fieldlink_fnc_tablet_airValidate;
        if (_validated isNotEqualTo []) then {
            ["orgUpdate", ["airApply", [_validated, "example-flight-1"]]]
                call fieldlink_fnc_tablet_request;
        };
    };
};
```

`airValidate` returns a copied `[name, [[UID, label], ...]]` template or `[]` on invalid structure. Names are limited to 40 characters; UIDs and member labels to 64; duplicate member IDs and control characters are rejected. The commander is implicit and must not appear in the member list.

This request **replaces** the commander's applied list. Include every member you intend to retain. The server checks roles/side and updates labels from current identity records. A structurally valid template is not permission to assign someone.

### Apply a squadron

Name an Air Flight Commander unit `flightLead`; that commander must already have applied a flight. Run locally as the Air Squadron Commander:

```sqf
if (!isNil "flightLead" && {!isNull flightLead}) then {
    private _uid = getPlayerUID flightLead;
    if (_uid != "") then {
        private _draft = ["Falcon Squadron", [[_uid, "Falcon Flight"]]];
        private _validated = [_draft] call fieldlink_fnc_tablet_airValidate;
        if (_validated isNotEqualTo []) then {
            ["orgUpdate", ["airApply", [_validated, "example-squadron-1"]]]
                call fieldlink_fnc_tablet_request;
        };
    };
};
```

The same operation interprets members as Pilot UIDs or Flight Commander UIDs according to the caller's role. Squadron row labels are refreshed from applied flight names. Empty member lists are allowed and release the roster's links while retaining its named record.

Tokens are nonempty strings up to 100 characters. Preserve a token when retrying the same submission; use a fresh token for each intended roster change. The server retains only the last eight tokens per commander/role, so this is bounded retry protection, not permanent deduplication. Do not run these replacement operations in automatic loops. Check the applied UI state for acceptance; the dispatcher returning does not prove success.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Manage Flight/Squadron missing | Correct Air commander role, not just a saved shortcut or BFC login |
| No available pilots | Same-side players currently logged in specifically as Air Pilot |
| No available flights | Flight Commanders must apply same-side flights first |
| Member disappears from another flight | Single membership; a later applied assignment transfers the link |
| Loaded template changes nothing | Load edits the draft; Apply assignments is separate |
| Previously saved member rejected | Current side/branch/role, or a new offline identity not already retained |
| Squadron Commander sees No flight assigned | Squadron ownership does not make the commander a subordinate flight member |
| BFT lacks a listed member | Live role, side, life and tablet eligibility are rechecked |
| Several pilots show one aircraft marker | Tracks are deduplicated by the occupied aircraft |
| Selected Fixed Wing but no aircraft assigned | Type is a label; supply/assign aircraft through mission gameplay |
| Reused script token ignores an edit | Use a new token for a new roster change |

## Version and verification

Checked against **0.1.0.236**, revision `86ce4d3`. Source, API signatures, links and formatting were reviewed. No new in-game testing was performed. Mission-slot roles, transfers, reconnect/JIP, stale identities, native BFT presentation and dedicated-server synchronization remain runtime checks.

Source references:

- [Organization requests and directories](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_organization.sqf), [roster validation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_airValidate.sqf) and [Air membership](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_airContext.sqf)
- [Air BFT tracks](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_airTracks.sqf), [app access](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_access.sqf) and [support provider eligibility](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_supportProvider.sqf)
- [UI controls](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/ui/tablet.html), [template save/load and submission bridge](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_web.sqf), [mission slot schema](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_slotValidate.sqf) and [CBA settings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_preInit.sqf)
