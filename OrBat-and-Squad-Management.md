# OrBat and Squad Management

OrBat is Fieldlink's same-side formation directory. Squad management assigns personnel and duties. Mission makers can prepare both before play through Eden modules.

| Tool | Use it for |
| --- | --- |
| Tablet OrBat | Browse Company > Platoon > Squad/Crew/Flight > Members; authorized leaders edit formation relationships |
| Tablet assignment apps | Apply player rosters, fireteams, headquarters, crews and air organization |
| Eden OrBat Manager | Define a company using existing mission groups |
| Eden Squad Manager | Assign tablet roles, colors and duties to named mission slots |

**OrBat links do not merge Arma groups or grant command roles.** Applying a personnel roster can change groups. Squad Manager role assignments are a separate system and require tablet equipment.

## Browse and edit OrBat

1. Carry a **Fieldlink Communications Tablet**, open it, and log in with an available branch/role. A mission-managed slot can log you in automatically.
2. Open **OrBat** from Home.
3. Select a company, then a platoon and squad/crew/flight to see its members.
4. Use **Up one level** or **Companies** to go back. Check **Unassigned formations** for formations without a parent.

Every logged-in same-side tablet user can browse. Configured mission groups can include AI and headquarters members. An empty entry can mean the referenced group is empty or unavailable; it does not necessarily mean the formation was deleted.

### Command editing

- **Battlefield Commander:** Use **Create company**, select the platoons, and **Save roster**. Inside a company, use **Edit company roster** or **Remove company**. Removing a company leaves its platoons unassigned.
- **Platoon Leader / Squadron Commander:** Open your own formation and use **Edit platoon roster**. Change its name/type and select eligible same-branch subordinate formations, then **Save roster**.
- **Battlefield Commander reassignment:** Can move formations between parents on the same side. Ordinary formation leaders cannot take squads already assigned to another parent.

Ownership is checked against the current group leader and authenticated tablet role/branch. Assigning an HQ group does not automatically make its leader a Platoon Leader. If another user edits the roster first, the server refreshes your view and asks you to review it before saving again.

These relationships affect command recipients and marker-sharing audiences. They do not give every viewer unrestricted BFT tracking. Shared OrBat state belongs to the running mission, not your personal saved tablet setup.

## Build a squad during play

For a squad that is **not controlled by Eden Squad Manager**:

1. Log in as an Infantry **Squad Leader** and open **Squad Assignment**.
2. Name the squad and fill the two fireteams from the same-side player directory. Set team colors and Medic/RTO duties as appropriate.
3. The leader's own slot is fixed. The first slot in each fireteam acts as its fireteam leader; each team supports 1 to 12 roster slots.
4. Use **Apply squad** to send the roster to the server. Check the result and **My Squad** after applying.
5. Use **Save roster** to preserve a local draft for later use. Saving a squad draft is separate from applying it.

Applying moves eligible living players into the managed Arma group and sets its name, leader, colors and assignment duties. The directory excludes other logged-in leaders. Mission-managed slots cannot be recruited through this workflow. Duplicate personnel are rejected. Offline/dead entries can remain in the roster without being moved immediately.

Reassigning a player removes their previous managed-roster membership so another leader's saved assignment does not silently reclaim them. Review saved drafts against the current directory before applying them.

**Medic/RTO labels provide applicable tablet capabilities.** They do not supply equipment, change a unit's loadout, or grant ACE medical qualifications. Infantry roster duties are Medic/RTO; specialist access also depends on branch, mission assignments and server policy.

### Headquarters, Armor and Air

| App | Typical role | Use |
| --- | --- | --- |
| Platoon Headquarters | Infantry Platoon Leader | Apply the leader's HQ personnel roster |
| Command Team | Battlefield Commander | Apply command-team personnel |
| Manage Crew | Armor Vehicle Commander | Assign crew members and Tank/Artillery/Mechanized type |
| Manage Platoon | Armor Platoon Leader | Link eligible crews beneath the platoon |
| Manage Flight | Air Flight Commander | Assign pilots to a flight |
| Manage Squadron | Air Squadron Commander | Link flights beneath a squadron |

Use **Apply headquarters** or **Apply assignments** where offered. **Save template** and **Load template** manage drafts; loading does not itself apply assignments. Infantry personnel and Armor crew application can change Arma groups. Platoon and Air organization links do not merge all members into one group.

Eligible managers can open **Attachments & Engineers**. Mechanized crews can attach to Infantry squads without merging groups; Tank and Artillery crews are excluded from that attachment. Engineer/Recovery duties expose service coordination, not automatic vehicle repair. See [Communications Tablet](Communications-Tablet#attachments--engineers).

## Prepare OrBat in Eden

1. Create and group your units first. For example, use one HQ group and two Infantry squads, all on BLUFOR.
2. Place **Systems > Fieldlink > OrBat Manager**, one module per company.
3. Open **Company roster > Edit Company Roster**. Enter the company name and receiving side.
4. Use **Add platoon**, then enter its name/type and choose **Infantry**, **Armor**, or **Air**.
5. Select an optional HQ group. Add named squad/crew/flight rows and choose their existing groups.
6. Select **Use roster**, accept the module attributes, and save the mission.

OrBat Manager needs no synchronization lines. Each group may appear only once, including HQ assignments, and must match the chosen side. Different companies must not reuse a group. The editor gives unnamed selected groups persistent variable names and preserves existing names. Recheck the roster after renaming groups or copying compositions.

The module describes existing groups; it does not spawn units, supply tablets, assign login roles or tune radios. Runtime initialization runs once, preserving later tablet edits. Missing groups can leave empty entries rather than removing the configured formation.

Limits: 32 companies per side, 1 to 32 platoons per company, up to 64 subordinate rows per platoon and 256 subordinate rows per company. Company/formation names allow up to 80 characters; type labels up to 40. Branch is a functional selection; the type text is a descriptive label.

## Prepare mission slots with Squad Manager

1. Place **Systems > Fieldlink > Squad Manager** for the group.
2. Synchronize it to that group's leader, or select the group inside the editor.
3. Optionally synchronize **one** matching OrBat Manager. Assign the group in that OrBat roster first; its side and branch must agree.
4. Open **Slot assignments > Edit Squad Slots and Radios** and choose the group and branch.
5. For each slot, set its position label, tablet role, team color, Medic/RTO/fireteam-leader flags and optional artillery/logistics support duty.
6. Select **Use assignments**, accept the module attributes, and save the mission. Give intended players tablet equipment.

| Branch | Available login roles |
| --- | --- |
| Infantry | Battlefield Commander, Platoon Leader, Squad Leader, Infantryman |
| Armor | Battlefield Commander, Platoon Leader, Vehicle Commander, Crewman |
| Air | Battlefield Commander, Squadron Commander, Flight Commander, Pilot |

Colors are MAIN, RED, BLUE, GREEN and YELLOW. Duty flags are separate from login roles and remain subject to capability rules. One group can have only one Squad Manager; a unit slot cannot belong to multiple managers. Plans support 1 to 128 slot rows.

Keep generated group and unit variable names intact. Slot identity follows mission units, not a hard-coded player UID. The server handles tablet acquisition, slot changes and respawn/reconnect bindings. A living player in a managed slot with a tablet receives the assigned role instead of saved/manual role choices. Losing eligibility revokes the claim. Appearance preferences remain personal.

Server role limits still apply. A blocked slot reports **Configured role is occupied. Waiting for a free role slot.** Mission-managed squads reject manual **Apply squad**; change their Squad Manager in Eden instead.

### Squad radio preset limitation

The editor still accepts up to 64 squad preset rows with name, PRI, optional PRI code, optional ADD and ADD code. Codes are blank or four-digit strings. PRI/ADD must share a band: LR 30.0 to 99.9 MHz or SR 100.0 to 512.0 MHz.

**In the current build, carried programmers show personal channels only.** Squad Manager still registers scoped mission preset records, but these are not displayed as personal programmer rows. Its older editor hint suggesting they appear there is outdated. Assignments do not retune radios or overwrite personal plans. Use [Radio Net Plans and Presets](Radio-Net-Plans-and-Presets) for current personal-channel and fixed-station workflows.

## Config attributes and server settings

| Module | Classname | Eden property and runtime variable | Stored value |
| --- | --- | --- | --- |
| OrBat Manager | `fieldlink_orbatManagerModule` | `fieldlink_orbatPlan` | Serialized company array, default `"[]"` |
| Squad Manager | `fieldlink_squadManagerModule` | `fieldlink_slotPlan` | Serialized slot-plan array, default `"[]"` |

Both are Eden modules, not Zeus authoring modules. They initialize on the server. No extra CfgWeapons property is needed for these plans; the stock tablet is `fieldlink_tablet`. Custom tablet setup is covered in [Configuration and Scripting](Configuration-and-Scripting).

In **Configure Addons > Fieldlink Tablet > Roles and BFT**, the relevant synchronized CBA settings are:

| Setting variable | Default | Purpose |
| --- | --- | --- |
| `fieldlink_tablet_commanderLimit` | `"1"` | Battlefield Commander slots per side |
| `fieldlink_tablet_commanderUnlimited` | `false` | Ignore Commander numeric limit |
| `fieldlink_tablet_platoonLimit` | `"4"` | Platoon Leader slots per side |
| `fieldlink_tablet_platoonUnlimited` | `true` | Ignore Platoon Leader numeric limit |
| `fieldlink_tablet_squadLimit` | `"12"` | Squad Leader slots per side |
| `fieldlink_tablet_squadUnlimited` | `true` | Ignore Squad Leader numeric limit |
| `fieldlink_tablet_unassignedBft` | `false` | Expanded non-Commander apps and Squad Leader-level BFT for eligible unassigned users |

Numeric limits are strings containing whole numbers. Zero disables new logins for that role when Unlimited is off. Battlefield Commander capacity is shared across branches on the same side. The checks apply to the named roles, not an implied separate cap for every Air/Armor title. Use server-enforced settings for consistent mission policy. Expanded access does not grant Battlefield Commander identity.

## Code examples

### Give a slot a tablet

In a unit's Eden init field:

```sqf
this addItem "fieldlink_tablet";
```

Allow inventory space. This supplies initial equipment, not a respawn-loadout system. It does not itself assign a command role.

### Set a company roster through Eden scripting

First create BLUFOR groups and set their **group variable names** to `alphaHQ`, `alphaOne` and `alphaTwo`. These are group references, not leader unit names. Select exactly one OrBat Manager, then run this in the Eden debug console:

```sqf
private _plan = [1, "Alpha Company", "WEST", [
    ["p1", "1st Platoon", "Infantry", "Infantry", "alphaHQ", [
        ["s1", "Alpha 1", "Rifle squad", "alphaOne"],
        ["s2", "Alpha 2", "Rifle squad", "alphaTwo"]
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

The schema is `[version, companyName, sideKey, platoons]`. Each platoon is `[id, name, type, branch, HQgroupReference, squads]`; each squad is `[id, name, type, groupReference]`. HQ may be `""`. IDs must be unique within the plan, including platoon and squad IDs. Side keys are `WEST`, `EAST`, `GUER`, `CIV`.

The validator checks structure, not whether your named groups exist and match the runtime side. Reopen the editor, review group selections and save the mission. This replaces the selected module's saved roster.

### Set squad slots through Eden scripting

Using the company above, put two units in `alphaOne` and name them `a1Leader` and `a1Medic`. Select exactly one Squad Manager. This example uses an empty radio-preset list because current programmers use personal channels:

```sqf
private _plan = [1, "alphaOne", "Infantry", [
    ["a1Leader", "Squad leader", "Squad Leader", "YELLOW", false, false, false, ""],
    ["a1Medic", "Medic", "Infantryman", "RED", true, false, false, ""]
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

The six fields are `[version, groupReference, branch, slots, radioRows, sideKey]`. Each slot is `[unitReference, positionLabel, role, color, medic, RTO, fireteamLeader, supportDuty]`; support duty is `""`, `"artillery"` or `"logistics"`. A radio row is five strings, for example `["Command", "45.0", "0042", "46.0", "0077"]`.

Both validators return a boolean and perform no registration. Review the editor, optionally link the OrBat Manager, confirm and save. The module validates group ownership and conflicting managers during server initialization. Changing the stored variable later does not reset an already applied manager, and calling its apply function again preserves existing initialization. Use tablet controls for permitted live changes; do not edit server registries or reset applied flags as a live configuration shortcut.

## Troubleshooting

| Problem | Check |
| --- | --- |
| OrBat is empty | Correct side, tablet login, existing formations, saved module attributes |
| Formation is under Unassigned | Assign its parent through OrBat; creating a group alone does not create company membership |
| Cannot edit a platoon | Current leader ownership, correct branch/role, or use Battlefield Commander |
| Cannot move an already assigned squad | Reassignment between parents requires Battlefield Commander |
| Mission group has no members | Named group missing, renamed, empty or unavailable in this session |
| Slot gets no automatic role | Tablet carried, living player, correct named unit/side, accepted plan and available role capacity |
| Squad Manager fails initialization | Duplicate group/slot, wrong group membership, multiple OrBat links, or side/branch mismatch |
| Apply squad is rejected | Mission-managed slot or ineligible personnel; use the mission's Squad Manager |
| Saved roster changed nothing | Squad draft saving is separate from applying; OrBat's Save roster commits a shared hierarchy edit |
| Squad radio rows do not appear | Current personal-only programmer behavior, not automatic tuning |
| Named tablet setup lacks OrBat | Shared mission state is not exported in personal setups |

For initialization diagnostics, enable **Enable RPT Debug** in Configure Addons temporarily. Fieldlink-authored diagnostics default to off.

## Version and verification

Checked against **0.1.0.236**, revision `86ce4d3`. Source, examples, links and formatting were reviewed. No new Arma runtime test was performed. The handoff records earlier basic Squad Manager use as user-confirmed; dedicated/JIP, role contention, respawn, ownership changes and Eden save/reopen remain separate acceptance checks. Mission state is not a promise of persistence across mission/server restarts.

Source references:

- [Module config](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/config.cpp), [OrBat editor](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_orbatEden.sqf), [validation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_orbatValidate.sqf), and [initialization](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_orbatApply.sqf)
- [OrBat authority](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_orbat.sqf) and [tablet controls](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/ui/tablet.html)
- [Slot editor](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_slotEden.sqf), [slot schema](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_slotValidate.sqf), [registration](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_slotApply.sqf), and [provisioning](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_slotProvision.sqf)
- [Squad application](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_squadServer.sqf), [role limits](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_roleOccupied.sqf), and [CBA settings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_preInit.sqf)
