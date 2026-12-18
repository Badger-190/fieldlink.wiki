# Armor Crew and Platoon Management

Fieldlink organizes Armor personnel into **Tank**, **Artillery** or **Mechanized** crews, then links crews of the same type into platoons. Applied records drive My Crew, Armor BFT and applicable support access.

**Applying a crew changes its Arma group. Applying a platoon only links existing crew records.** Neither workflow spawns a vehicle, assigns seats, loads ammunition, or operates a weapon.

## Roles and apps

Carry a `fieldlink_tablet` and log in under **Armor**.

| Role | Organization controls |
| --- | --- |
| Vehicle Commander | Manage Crew and My Crew |
| Crewman | Read-only My Crew |
| Platoon Leader | Manage Platoon |
| Battlefield Commander | Branch-independent Commander workflow; does not substitute for Vehicle Commander or Armor Platoon Leader |

Saved function-button shortcuts do not grant permissions. Mission-managed slots use their configured login roles.

## Create and manage a crew

1. Have intended members log in as same-side Armor **Crewmen**.
2. As **Vehicle Commander**, open **Manage Crew**.
3. Enter a **Crew name** and choose **Tank**, **Artillery** or **Mechanized**.
4. Click a name in **Crewmen**, or drag it into **Assigned crewmen**.
5. Select **Apply assignments** and check **My Crew**.
6. To remove someone, select **Remove**, then apply the revised roster.

The Vehicle Commander is implicit and cannot be added as a member row. Each crew supports up to **24 Crewmen**, plus its commander. Names are limited to **40 characters**; blank names receive a default based on the commander.

Applying creates or reuses the crew's managed Arma group, moves the commander and selected online members into it, sets the group's name, and makes the commander its leader. Removed members previously managed in that crew group are detached. This is a personnel assignment, not a command to enter a vehicle.

Transferring someone clears their earlier Armor membership and stale manual Infantry roster duties; explicit crew application also clears individual Engineer grants for the assigned personnel. Coordinate transfers before applying. There is no separate member-acceptance step.

New members must be online, same-side Armor Crewmen. Previously assigned absent identities can be retained; a returning player with a conflicting role or side can make the roster invalid. A saved name alone is not proof of eligibility.

### Changing crew type

For a crew that already has an applied record, selecting another **Crew type** sends an immediate update using the **already applied membership and name**. Unapplied member/name edits still need **Apply assignments**. A new crew needs its initial Apply first.

The change can:

- Remove the crew from a platoon of a different type.
- Clear the crew's previous **Engineer / Recovery** flag when the type changes.
- Remove its Infantry attachment when the resulting type is not Mechanized.
- Change applicable Artillery support capability.

Check the resulting state before continuing, particularly if changing type soon after another Apply. The server enforces a two-second application cooldown. Reset draft does not undo a type change already accepted by the server.

## Create and manage a platoon

1. Have Vehicle Commanders apply their individual crews first.
2. Log in as Armor **Platoon Leader** and open **Manage Platoon**.
3. Set a **Platoon name** and **Platoon type**.
4. Add matching entries from **Available crews** into **Linked crews**.
5. Select **Apply assignments**.
6. To release a crew, select **Remove** and apply again.

A platoon supports up to **32 applied same-side crews**, all matching its Tank, Artillery or Mechanized type. Each crew has one platoon link. Applying it under another same-side platoon moves that link without merging crew groups, renaming them or replacing their engine leaders.

Changing the platoon draft's type filters available crews but does not automatically repair incompatible rows already in the draft. Remove those rows and select matching crews before applying. A platoon links crews by their Vehicle Commanders' UIDs, not by group names or vehicle IDs.

## My Crew, BFT and related services

**My Crew** shows the applied name/type, Vehicle Commander, member list and linked platoon. It does not show unapplied draft edits. Platoon Leaders manage links through Manage Platoon rather than becoming Crewmen in subordinate records.

Normal Armor BFT uses the crew's linked platoon, or its own crew if unlinked. It follows occupied friendly land vehicles and deduplicates by vehicle object. A crew split between several vehicles can produce several tracks. The last known crew vehicle can remain visible after dismounting; if no valid remembered vehicle exists, its representative can fall back to the living commander. This is not a separate position dot for every dismounted Crewman.

Living enemy occupants exclude captured crew vehicles. The platoon commander's occupied land vehicle can appear as an HQ track. Same-side Infantry Squad Leaders and other Armor Platoon Leaders provide additional group contacts. All Units and other extra-track rules remain separate; see [BFT and Map Markers](BFT-and-Map-Markers).

| Crew feature | Effect |
| --- | --- |
| Artillery type | Grants applicable Artillery capability; the assigned Vehicle Commander is the crew's support-request contact |
| Mechanized type | Permits the separate Infantry attachment workflow |
| Engineer / Recovery crew | Separate duty set through Attachments & Engineers, not automatically granted by a crew type |

Artillery requests coordinate human crews. They do not check gun suitability/ammunition or aim/fire it. Mechanized attachments do not replace platoon links. Engineer service labels do not automatically grant Logistics provider access. See [Orders and Support Requests](Orders-and-Support-Requests), [Attachments and Engineers](Attachments-and-Engineers), and [Logistics and Resupply](Logistics-and-Resupply).

## Templates and persistence

| Control | Effect |
| --- | --- |
| Save template | Saves the draft locally without assigning members |
| Load template | Loads the saved draft; Apply is still required |
| Apply assignments | Replaces the current roster after server validation |
| Reset draft | Returns the editor to the current applied record |

Crew and platoon templates have separate local save slots. Saving replaces that type's previous template. They contain names, type and identity links, not permission grants or vehicle allocations.

Applied records remain in mission server memory across reconnects. New-mission organization requires explicit application. A loaded platoon template cannot recreate missing subordinate crew records; those commanders must apply their crews first.

## Config attributes and settings

There is no dedicated Armor Crew/Platoon Eden module, vehicle crew-membership config flag, or CBA option for the 24/32 roster limits. Configure role slots and vehicles separately, then apply the live crews/platoon.

| Existing setup | Purpose |
| --- | --- |
| `fieldlink_tablet` | Tablet equipment |
| `fieldlink_squadManagerModule` / `fieldlink_slotPlan` | Mission slot roles, including Armor Vehicle Commander, Crewman and Platoon Leader |
| `fieldlink_orbatManagerModule` / `fieldlink_orbatPlan` | Authored organizational directory; does not create the live Armor crew/platoon records |

Place **Systems > Fieldlink > Squad Manager** and use **Slot assignments > Edit Squad Slots and Radios** for the intended group. Choose branch Armor and the appropriate unit roles, then confirm **Use assignments**, accept attributes and save. See [OrBat and Squad Management](OrBat-and-Squad-Management) for module ownership and role binding. Account for crew Apply changing actual groups when designing other mission scripts.

Under **Configure Addons > Fieldlink Tablet > Roles and BFT**:

| CBA variable | Default | Effect |
| --- | --- | --- |
| `fieldlink_tablet_platoonLimit` | `"4"` | Numeric Platoon Leader limit per side, shared by that role across branches |
| `fieldlink_tablet_platoonUnlimited` | `true` | Ignores the numeric Platoon Leader limit |
| `fieldlink_tablet_unassignedBft` | `false` | Expanded access for eligible unassigned users; does not bypass Armor management role checks |
| `fieldlink_tablet_allowAllUnits` | `false` | Allows alternative leadership BFT view, not broader roster-editing authority |

These are synchronized mission/server policies. There are no separate Vehicle Commander/Crewman quota settings. Default-off **Enable RPT Debug** controls Fieldlink-authored diagnostics. Crew type is a live roster field, not a vehicle class attribute.

## Code examples

### Give a unit a tablet

In its Eden init field, allowing sufficient inventory space:

```sqf
this addItem "fieldlink_tablet";
```

### Configure Armor login slots in Eden

Create a BLUFOR group with group variable name `armorTeam`, containing units named `vehicleLead` and `armorGunner`. Select exactly one Squad Manager and run in the Eden debug console:

```sqf
private _plan = [1, "armorTeam", "Armor", [
    ["vehicleLead", "Vehicle commander", "Vehicle Commander", "YELLOW", false, false, false, ""],
    ["armorGunner", "Crewman", "Crewman", "MAIN", false, false, false, ""]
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

This replaces that module's saved plan. Review its bindings, confirm and save. The schema is `[version, groupReference, branch, slots, radioRows, sideKey]`; a slot is `[unitReference, positionLabel, role, color, medic, RTO, fireteamLeader, supportDuty]`. The empty radio list is intentional. A position label such as Crewman or Gunner does not assign a vehicle seat.

Use an Armor `"Platoon Leader"` slot for the platoon leader's group. Module roles do not apply crew/platoon links. Structural validation does not check that named units exist or that another module owns them. Do not reset initialization flags or directly edit server registries to change live roles.

### Apply a crew from an explicit player action

Name the intended logged-in Armor Crewman unit `armorGunner`. Run locally as the Armor Vehicle Commander after Fieldlink initializes:

```sqf
if (!isNil "armorGunner" && {!isNull armorGunner}) then {
    private _uid = getPlayerUID armorGunner;
    if (_uid != "") then {
        private _draft = ["Anvil 1", "Tank", [[_uid, name armorGunner]]];
        private _validated = [_draft, 24] call fieldlink_fnc_tablet_armorValidate;
        if (_validated isNotEqualTo []) then {
            ["armorApply", [_validated, "example-crew-1"]]
                call fieldlink_fnc_tablet_request;
        };
    };
};
```

This replaces the caller's roster and performs the group changes described above. Include every member you intend to retain. The commander is implicit and cannot be included as a member row.

### Link an applied crew into a platoon

Name the Vehicle Commander unit `vehicleLead`; that player must already have applied a Tank crew. Run locally as the Armor Platoon Leader:

```sqf
if (!isNil "vehicleLead" && {!isNull vehicleLead}) then {
    private _uid = getPlayerUID vehicleLead;
    if (_uid != "") then {
        private _draft = ["Anvil Platoon", "Tank", [[_uid, "Anvil 1"]]];
        private _validated = [_draft, 32] call fieldlink_fnc_tablet_armorValidate;
        if (_validated isNotEqualTo []) then {
            ["armorApply", [_validated, "example-platoon-1"]]
                call fieldlink_fnc_tablet_request;
        };
    };
};
```

The template is `[name, type, [[UID, label], ...]]`. `armorValidate` returns a copied valid template or `[]`. Names are limited to 40 characters, member UIDs/labels to 64; duplicate IDs and control characters are rejected. The second validator argument is the applicable member limit. The server independently chooses 24 or 32 from the caller's role, checks identities/type/side, and refreshes labels.

Both requests use a nonempty retry token of at most 100 characters. Reuse it only to retry the same intended application. Only the currently stored application token is deduplicated; this is not permanent replay protection. Use a fresh token for a new edit and wait at least two seconds between applications. Do not run roster replacement in a loop. Empty lists are valid: they remove member links but retain the named crew/platoon record.

### Change your applied crew's type

Run locally as its Vehicle Commander:

```sqf
["armorType", ["Mechanized"]] call fieldlink_fnc_tablet_request;
```

Supported values are `"Tank"`, `"Artillery"` and `"Mechanized"`. This uses the applied roster, follows the normal application path and cooldown, and can clear Engineer duty/incompatible links. It cannot create a new crew. Verify the resulting UI state; the dispatcher returning does not prove server acceptance.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Management app missing | Correct Armor role, not only a shortcut or BFC login |
| Crewmen list empty | Same-side players logged in specifically as Armor Crewman |
| No crews offered for platoon | Applied same-side crews matching the draft's type |
| Apply rejects a loaded template | Current identities, roles, sides, existing records and matching crew types |
| Group unexpectedly changed | Crew Apply intentionally regroups personnel and selects its commander |
| Platoon Apply did not merge groups | Platoons link records only |
| Engineer flag or attachment disappeared | Crew-type changes clear duty and incompatible relationships |
| Type changed but draft members did not apply | Immediate type update uses applied membership; Apply the edited roster separately |
| Cannot apply immediately again | Two-second application cooldown |
| Cannot create crew group | Side's engine group limit or group creation failure |
| My Crew differs from draft | My Crew reports the applied record |
| Dismounted crew still has vehicle track | Last known vehicle is retained where valid; this is not individual tracking |
| Artillery crew has one provider entry | Its Vehicle Commander is the contact; crew members operate the weapon |

## Version and verification

Checked against **0.1.0.236**, revision `86ce4d3`. Source, API signatures, links and formatting were reviewed. No new in-game testing was performed. Group locality, mission-slot interaction, transfers, immediate type changes, BFT dismount/capture cases, reconnect/JIP and dedicated-server behavior remain runtime checks.

Source references:

- [Armor server actions](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_armorServer.sqf), [template validation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_armorValidate.sqf), and [membership](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_armorContext.sqf)
- [Armor BFT](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_armorTracks.sqf), [vehicle representative](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_armorVehicle.sqf), and [support providers](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_supportProvider.sqf)
- [UI controls](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/ui/tablet.html), [template save/load bridge](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_web.sqf), [slot schema](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_slotValidate.sqf), and [settings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_preInit.sqf)
