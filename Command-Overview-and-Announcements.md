# Command Overview and Announcements

**Command Overview** shows the current tablet organization, member locations, active order summaries and outstanding support requests. **Announcements** let a Battlefield Commander send a message to an audience and track individual acknowledgments.

These are player coordination tools. They do not command AI, create engine waypoints, assess ammunition/fuel readiness, or automatically execute an order.

## Open Command Overview

1. Carry a `fieldlink_tablet` and log in with a leadership role.
2. Open **Command Overview** from tablet Home.
3. Expand **Infantry**, **Armor** or **Air**, then the formation/member cards.
4. Use **Locate on BFT** to center the map on a member's reported position.
5. Use **Open Orders** to enter the Orders app for its available instructions and response controls.

| Login role | Overview scope | Send announcements |
| --- | --- | --- |
| Battlefield Commander, any branch | Same-side logged-in organization | Yes |
| Platoon Leader, Squad Leader, Vehicle Commander, Squadron Commander, Flight Commander | Own resolved formation/subtree | No |
| Ordinary member roles | No Command Overview leadership access | No; intended recipients can acknowledge through Alerts |

Command Team membership, expanded unassigned access and saved shortcuts do not make someone a Battlefield Commander. A formation leader with no resolved subordinate audience may see only their own entry.

### Read the overview

Each member card identifies the role, Arma group and player name. It offers:

- **Active orders:** Uncancelled orders with an outstanding response for that person; Complete and Unable responses are excluded from this summary.
- **Support:** Requests involving that person as requester or current provider, excluding Completed, Cancelled and Unable tasks.
- **Locate on BFT:** Centers on the position supplied in the overview snapshot. It does not grant unrestricted tracking or change BFT permissions.

The overview follows authenticated tablet sessions and resolved formations. It is not a catalogue of every AI unit, vehicle or asset on the side, and its summaries do not prove readiness or delivery. Open the relevant app for the detailed workflow and current permissions.

## Configure the formation hierarchy

Apply the relevant personnel rosters, Armor crews/platoons or Air flights/squadrons. Use **OrBat** to manage organizational parentage. Explicit OrBat parent assignments can override native branch parentage for command audiences without merging Arma groups or changing crew-seat rosters.

Mission-authored OrBat formations can also supply audiences from their bound groups and eligible logged-in members. Their audience key may be a mission formation ID rather than a leader UID. Always use the currently offered audience instead of deriving one from a display name.

The old Command Overview platoon-link editor is no longer the current workflow. Marker sharing is also handled through BFT marker controls, not an old overview share form. See [OrBat and Squad Management](OrBat-and-Squad-Management), [Armor Crew and Platoon Management](Armor-Crew-and-Platoon-Management), [Flight and Squadron Management](Flight-and-Squadron-Management), and [BFT and Map Markers](BFT-and-Map-Markers).

## Send an announcement

1. Log in as **Battlefield Commander** and open **Command Overview**.
2. In **Announcement**, choose an **Audience**. The list shows a recipient count.
3. Enter the **Message**, up to **2,000 characters**.
4. Press **Send announcement** and check the result.
5. Expand **Announcement acknowledgments** to review the message, sender, acknowledged count and individual recipient statuses.

Audiences include **Entire side**, Infantry/Armor/Air branches, available named formations and individual players. The server resolves recipients when the message is sent; the displayed count can change before submission. An empty or no-longer-available audience is rejected.

A branch audience follows the recipient's tablet branch, not a vehicle class or uniform. Formation audiences follow the resolved organization. They do not include arbitrary nearby units or everyone sharing a radio frequency.

The recipient list is frozen for that announcement. Joining or moving to the formation later does not add a player to an earlier message. Existing recipients retain their recorded acknowledgment slot after reassignment, subject to same-side access. This is not an automatic briefing delivered to future joiners.

## Receive and acknowledge

1. Open **Alerts** and expand the **ANNOUNCEMENT** entry to read its text.
2. Select **Acknowledge** to tell command you have acknowledged it.
3. The button changes to **Acknowledged**, and command's history reflects the response.

**Mark as read** alone does not acknowledge an announcement. The Acknowledge button also marks the alert read, but the two states have different purposes. Acknowledgment is not proof that the requested action has been completed; use [Orders and Support Requests](Orders-and-Support-Requests) for task responses.

Notification audio uses the recipient's tablet **Settings > Command order tone / Command order volume**, including Mute, with **Preview command** for a local preview. These are personal notification preferences, not commander-enforced loudness or radio tuning.

Battlefield Commanders can inspect retained announcements for their side, including ones sent by another same-side commander. Only a recorded recipient can acknowledge their own entry. There is no normal edit, retract or unacknowledge control; send a clearly identified correction when needed.

## History and limits

- The sender must wait **two seconds** between new announcements.
- The server retains the latest **100 announcements**, removing the oldest when a new one exceeds that bound.
- Each recipient's Alerts inbox is separately bounded at **100 entries**, shared with other alert types.
- Records and acknowledgments belong to the running mission. They are not exported as permanent history in a personal tablet setup.

A stale alert can outlive its announcement record; it cannot update a record already removed from retained history. Confirm receipt through the current acknowledgment list rather than assuming a notification sound or an old alert means the message was acknowledged.

## Config attributes and settings

There is no dedicated Command Overview/Announcement module, announcement equipment item, or CBA setting for message length/history capacity. Supply tablet equipment, configure roles and build the desired organization.

| Existing setup | Purpose |
| --- | --- |
| `fieldlink_tablet` | Tablet equipment |
| `fieldlink_squadManagerModule` / `fieldlink_slotPlan` | Mission slot roles, including Battlefield Commander and other leaders |
| `fieldlink_orbatManagerModule` / `fieldlink_orbatPlan` | Authored company/formation hierarchy and group bindings |

Under **Configure Addons > Fieldlink Tablet > Roles and BFT**:

| CBA variable | Default | Effect |
| --- | --- | --- |
| `fieldlink_tablet_commanderLimit` | `"1"` | Battlefield Commander slots per side |
| `fieldlink_tablet_commanderUnlimited` | `false` | Ignore the numeric Commander limit |
| `fieldlink_tablet_unassignedBft` | `false` | Broader apps for eligible unassigned users; does not grant BFC identity or announcement authority |

Commander capacity is shared across Infantry, Armor and Air. Numeric limits are strings containing whole numbers; zero blocks new logins when Unlimited is off. These are synchronized mission/server policies. Other leadership role limits still apply where configured. Default-off **Enable RPT Debug** controls Fieldlink-authored diagnostics.

## Code examples

### Supply a tablet

In a unit's Eden init field, allowing sufficient inventory space:

```sqf
this addItem "fieldlink_tablet";
```

### Configure a Battlefield Commander slot in Eden

Create a BLUFOR group with group variable name `commandHQ` and a leader unit named `battleCommander`. Select exactly one Squad Manager and run in the Eden debug console:

```sqf
private _plan = [1, "commandHQ", "Infantry", [
    ["battleCommander", "Battlefield commander", "Battlefield Commander",
        "YELLOW", false, false, false, ""]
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

This replaces the selected module's plan. Review the bindings, confirm attributes and save. The schema is `[version, groupReference, branch, slots, radioRows, sideKey]`; a slot is `[unitReference, positionLabel, role, color, medic, RTO, fireteamLeader, supportDuty]`. The empty radio list is intentional. Armor or Air can also host the BFC role, subject to the same shared limit.

Structural validation does not check unit existence, conflicting managers or available login capacity. This assigns a role, not a complete formation hierarchy. Use the module editors and live organization apps for that setup; do not edit server registries or reset initialization flags.

### Send a branch announcement

Run locally after Fieldlink initializes as a logged-in, eligible Battlefield Commander, from an explicit player action:

```sqf
["announce", [
    "branch:Armor",
    "Armor leaders: confirm readiness by radio before departure.",
    "example-armor-announcement-1"
]] call fieldlink_fnc_tablet_request;
```

The payload is `[audienceKey, messageText, retryToken]`. Supported branch keys are `"branch:Infantry"`, `"branch:Armor"` and `"branch:Air"`; `"side"` addresses the entire available side audience. For a particular person, use `"person:" + getPlayerUID targetUnit`, provided that person is currently offered as an eligible audience.

Use an exact current `"formation:..."` key from the audience directory for formations. Do not assume a mission-authored formation uses its leader's UID. The server resolves the audience and rejects unavailable/empty targets. A client script cannot supply its own recipient list or bypass BFC authority.

Use a nonempty token no longer than 100 characters. Keep it for retries of one intended message and use a fresh token for a new message or correction. Duplicate detection applies to retained announcements from that sender, so it is not permanent protection after history eviction. Do not run the example in a loop. Check the send result and acknowledgment history; the dispatcher returning does not prove delivery.

### Request a fresh overview snapshot

As an eligible leader, with the tablet open:

```sqf
["commandSync", [true, true]] call fieldlink_fnc_tablet_request;
```

The first flag requests overview data; the second forces a response rather than relying on change-only synchronization. The result is asynchronous and handled by the tablet response path. This does not return a roster synchronously or grant access to another formation.

### Acknowledge a received announcement

For an integration that already has the actual announcement ID from a received record:

```sqf
private _announcementId = 12; // Replace with the received announcement ID.
["announceAck", [_announcementId]] call fieldlink_fnc_tablet_request;
```

Run locally as the intended recipient. Announcement IDs and Alerts inbox IDs are different; do not pass the alert's ID. The server requires the current side and recorded recipient identity. Repeated acknowledgment leaves the same true state. This request alone does not mark the separate alert read; use the UI for the normal combined action.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Command Overview missing | Actual leadership role; saved shortcuts and inherited HQ access do not grant it |
| Only own member card visible | Applied formation, OrBat parentage and current authenticated members |
| Announcement form absent | Only Battlefield Commander can send |
| Configured commander cannot log in | Shared side Commander limit and existing role occupants |
| Audience missing or empty | Current sessions, side, group bindings and resolved organization |
| New member missed an old message | Recipients were frozen at send time; send a new message if needed |
| Marked read but still awaiting acknowledgment | Use Acknowledge |
| No notification sound | Recipient's Command order tone/volume preferences |
| Old acknowledgment does nothing | Check retained history and use the announcement ID, not the Alerts ID |
| Reused token ignores new text | A correction is a new submission and needs a new token |
| Cannot find old platoon/share controls | Use OrBat for parentage and BFT for marker sharing |

## Version and verification

Checked against **0.1.0.236**, revision `86ce4d3`. Source, API signatures, links and formatting were reviewed. No new in-game testing was performed. Formation scoping, mission-authored audiences, concurrent sends, history eviction, alert audio, reconnect/JIP and dedicated-server behavior remain runtime checks.

Source references:

- [Overview, announcement send and acknowledgment](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_commander.sqf), [audience resolution](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_commandTargets.sqf), and [mission OrBat audiences](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_orbatMissionTargets.sqf)
- [UI controls](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/ui/tablet.html), [local command actions](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_opsLocal.sqf), and [role capabilities](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_capabilities.sqf)
- [Slot schema](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_slotValidate.sqf) and [CBA settings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_preInit.sqf)
