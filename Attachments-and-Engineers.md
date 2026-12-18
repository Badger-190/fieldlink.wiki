# Attachments and Engineers

**Attachments & Engineers** links Mechanized crews to Infantry squads and assigns Engineer / Recovery duties. The **Engineer** app advertises available services to friendly tablet users through BFT.

Attachments do not merge groups. Engineer labels do not supply tools, ammunition or fuel, grant ACE qualifications, or automatically repair/recover vehicles.

## Attach a Mechanized crew

1. The Infantry leader logs in as **Squad Leader**, builds the squad roster and uses **Apply squad**.
2. The vehicle leader logs in under Armor as **Vehicle Commander**, opens **Manage Crew**, selects **Mechanized**, assigns crew members and uses **Apply assignments**.
3. The Infantry Squad Leader opens **Attachments & Engineers** from Squad Assignment.
4. Under **Attach Mechanized crew**, select the intended crew.
5. Check **Current attachments** and the resulting BFT markers. Either the owning Infantry Squad Leader or that crew's Vehicle Commander can **Detach**.

The crew must be an applied same-side **Mechanized** crew. Tank and Artillery crews cannot attach through this workflow. A squad can have up to **eight attached crews**. Each crew has one attachment link; attaching it to another eligible squad changes that link rather than creating multiple parent squads.

The UI does not implement a separate crew-acceptance handshake. Coordinate the intended attachment with the other leader before changing it.

### What changes on BFT?

The squad gains the linked crew's representative position, and the linked crew gains its attached squad leader's position. This is a separate relationship from Armor platoons and OrBat parentage.

The crew representative uses its known vehicle where possible. It can retain that vehicle when the crew dismounts, or fall back to the commander when no vehicle is known. Captured vehicles with living occupants from another side are excluded. A crew marker is not a separate dot for each dismounted crew member.

Attachment does not assign Engineer capability, move players into a different Arma group, provide shared helmet-camera access, or grant command login roles. Applying the initial Infantry/Armor personnel rosters can change Arma groups; the attachment action itself does not.

## Assign individual Engineer duty

1. Log in as an eligible **Battlefield Commander** or **Infantry Platoon Leader**.
2. Apply your Command Team or Platoon Headquarters personnel roster.
3. Open **Attachments & Engineers** from that assignment app.
4. Under **Engineer duty**, choose **Assign engineer duty** for a listed person, including yourself if appropriate.
5. The assigned player opens **Engineer** from tablet Home and selects their services.

Only personnel in the manager's eligible applied roster are offered. Their current side, actual group, owner roster and leader session remain relevant to eligibility. An unsaved/unapplied draft is insufficient. Use **Remove engineer duty** to revoke a grant you own.

**Infantry Squad Leaders cannot assign Engineer duty**, including when the panel is accessible for Mechanized attachments. Expanded unassigned access is not a replacement for an eligible applied headquarters/command roster.

## Assign an Engineer / Recovery crew

1. As an Armor **Vehicle Commander**, create and apply your crew in **Manage Crew**.
2. Open **Attachments & Engineers**.
3. Enable **Engineer / Recovery crew**.
4. The commander and assigned members logged in as Armor **Crewman** can use **Engineer**. Each chooses their own advertised services.

The crew duty is separate from Tank/Artillery/Mechanized type and from attachment status. Changing an already applied crew's type clears its previous Engineer / Recovery flag. A type other than Mechanized also removes incompatible attachment links. Reassign the duty deliberately if it is still appropriate after a type change.

Personnel transfers can revoke earlier individual duty grants. Eligibility is recalculated from current rosters and login roles, not merely a remembered service label.

## Advertise services

In **Engineer**, toggle any combination of:

| Service | Coordination label |
| --- | --- |
| Repair | You can provide repair assistance |
| Rearm | You can provide ammunition/rearming assistance |
| Recovery | You can assist vehicle recovery |
| Refuel | You can provide refueling assistance |

Selections update the advertised label. Clearing every selection leaves **Engineer** advertised while the duty remains valid. It does not revoke the duty or hide the engineer.

Eligible living friendly engineers appear across BFT views, including outside the viewer's platoon. The marker follows the person or applicable vehicle/crew representative. Engineers represented by one object have combined labels rather than duplicated dots. Incapacitated/unconscious engineers can be labeled **DOWN**; dead or disconnected players are not shown as living engineer tracks.

The labels are declarations of availability, not inventory/capacity checks. Use Messages, radio or the applicable support workflow to coordinate the work. The Engineer app does not operate vehicle service actions, tow a vehicle, or make a player an eligible Ground Resupply provider merely because Rearm/Refuel is selected. Logistics support capability is separate.

## Mission setup and config attributes

There is **no dedicated attachment/engineer Eden module, per-vehicle Engineer flag, or system-specific CBA setting** in this implementation. Author equipment and initial roles through normal mission loadouts and the existing [OrBat and Squad Management](OrBat-and-Squad-Management) workflows, then apply the required live rosters and duties.

| Existing setup | What it does |
| --- | --- |
| `fieldlink_tablet` | Supplies tablet equipment |
| Squad Manager `fieldlink_slotPlan` | Assigns mission slot branch/role and its supported duties |
| Manage Crew type | Tank, Artillery or Mechanized; Mechanized is required for attachment |
| Engineer / Recovery crew | Live duty enabled by the applied crew's Vehicle Commander |
| Engineer duty | Live grant owned by an eligible applied command/HQ roster manager |

**Squad Manager has no Engineer boolean or `"engineer"` support-duty value.** Its support-duty field accepts `""`, `"artillery"` or `"logistics"`; none substitutes for the Engineer grants described here. Merely setting slot roles or adding an OrBat formation does not create an applied player roster or an attachment. Mission-managed slots can also reject manual roster application, so verify the intended workflow before relying on it in a mission.

Default-off **Enable RPT Debug** controls Fieldlink-authored diagnostics. Equipment, repairs, ammunition, fuel and recovery mechanics remain configured by Arma and the mods providing those actions.

Duty grants, attachments and advertised services live in the running mission's server state. They are not automatically exported as a complete mission setup by saving a local roster/template. Refresh/recheck them after role changes, roster changes or mission restart.

## Code examples

The mutation examples below use the authenticated tablet dispatcher. Run them only as explicit **local player actions after Fieldlink initializes**, with a living logged-in tablet user meeting the stated role/roster requirements. They do not bypass permissions or create missing rosters. Check the resulting panel/BFT state; a local function returning is not proof of acceptance.

### Give a player a tablet

In a unit's Eden init field:

```sqf
this addItem "fieldlink_tablet";
```

Allow inventory space. Supply the tools and vehicle assets needed for your actual service gameplay separately.

### Advertise an eligible engineer's services

Run as a player who already has valid Engineer duty:

```sqf
["orgUpdate", ["services", ["Repair", "Recovery"]]]
    call fieldlink_fnc_tablet_request;
```

The list replaces that player's advertised services. Values must be unique and drawn from Repair, Rearm, Recovery and Refuel. Use `[]` to clear the service list while retaining valid Engineer status:

```sqf
["orgUpdate", ["services", []]] call fieldlink_fnc_tablet_request;
```

### Enable or remove your applied crew's duty

Run as the Armor Vehicle Commander who owns the applied crew:

```sqf
["orgUpdate", ["crewEngineer", true]] call fieldlink_fnc_tablet_request;
```

Use `false` to remove the crew duty. The value is an explicit enabled state, not a toggle. Crew membership and each member's current Armor role still determine access.

### Grant duty to a member of your applied headquarters

Name the intended player unit `recoverySpecialist` in Eden. Run as its eligible Battlefield Commander/Platoon Leader roster owner:

```sqf
if (!isNil "recoverySpecialist" && {!isNull recoverySpecialist}) then {
    private _uid = getPlayerUID recoverySpecialist;
    if (_uid != "") then {
        ["orgUpdate", ["engineerDuty", [_uid, true]]]
            call fieldlink_fnc_tablet_request;
    };
};
```

The player must already belong to the caller's eligible applied roster. Set `false` to revoke a grant owned by that caller. An arbitrary UID does not make the target eligible.

### Attach or detach an applied crew

Name its player commander `mechanizedCommander` in Eden. Run as the Infantry Squad Leader with an applied squad:

```sqf
if (!isNil "mechanizedCommander" && {!isNull mechanizedCommander}) then {
    private _crewKey = getPlayerUID mechanizedCommander;
    if (_crewKey != "") then {
        ["orgUpdate", ["attach", _crewKey]] call fieldlink_fnc_tablet_request;
    };
};
```

The crew key is the applied crew commander's UID, not a vehicle network ID or group name. Use the matching `"detach"` operation with that key as either authorized owner. This can reassign a crew's existing link, so do not run it in an automatic loop or reconnect handler. Inspect Current attachments after the request.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Panel says apply roster first | Apply the relevant squad/HQ/crew roster, not only Save template |
| No Mechanized crews listed | Applied same-side Armor crew with Mechanized type |
| Cannot attach another crew | Eight-link squad limit, correct Infantry Squad Leader role and applied roster |
| Attached crew moved to another squad | One link per crew; a later authorized attachment replaces its parent |
| No individual Engineer buttons | Only eligible applied Battlefield Commander/Platoon Leader rosters grant them |
| Engineer app missing | Current valid individual grant or applied Armor crew duty, matching role/group/side |
| Duty vanished after crew type change | Type changes clear the old crew Engineer flag |
| Engineer remains visible after clearing services | Empty service list still advertises Engineer; remove duty to revoke eligibility |
| Attachment has no vehicle position | Crew representative may fall back to commander until a vehicle is known |
| Repair/Rearm/Refuel does nothing | Buttons advertise services; actual actions and resources come from gameplay systems |
| Engineer absent from Ground Resupply directory | Logistics provider eligibility is separate from Engineer service labels |
| Eden `engineer` support duty rejected | That value is not part of Squad Manager's current schema |

## Version and verification

Checked against **0.1.0.236**, revision `86ce4d3`. Source, API signatures, links and formatting were reviewed. No new in-game test was run. Roster locality, crew-type changes, duty revocation, BFT aggregation, dismount/capture cases and dedicated/JIP behavior remain runtime checks.

Source references:

- [Organization actions and permissions](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_organization.sqf), [Engineer eligibility](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_engineerEligible.sqf), and [app controls](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/ui/tablet.html)
- [Applied crew changes](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_armorServer.sqf), [crew identity](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_armorContext.sqf), and [vehicle representative](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_armorVehicle.sqf)
- [Attachment/Engineer BFT tracks](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_extraTracks.sqf), [slot schema](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_slotValidate.sqf), and [support-provider policy](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_supportProvider.sqf)
