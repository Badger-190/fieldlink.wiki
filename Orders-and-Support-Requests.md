# Orders and Support Requests

Orders send tasks and map locations to eligible players. Support requests coordinate work with human pilots, logistics personnel and artillery crews. Neither system automatically moves AI, spawns aircraft or supplies, or aims/fires weapons.

## Send an order

1. Carry a Fieldlink Communications Tablet, log in, and open **Orders**.
2. Choose a recipient offered by the directory and select **Move**, **Hold**, **Defend**, **Attack**, **Regroup**, or **Withdraw**.
3. Add written instructions if your role offers them.
4. Choose **Choose on BFT**, double-click the intended location, and return to the draft.
5. Optionally use **Draw route** and return to the order after drawing.
6. Review and send. Check the order's recipient responses rather than assuming everyone has acknowledged it.

### Who can issue orders?

| Issuer | Current target selection |
| --- | --- |
| Battlefield Commander | Eligible same-side logged-in leaders across Infantry, Armor and Air |
| Infantry Platoon Leader | Eligible same-side logged-in Infantry Squad Leaders |
| Infantry Squad Leader, or applicable expanded squad-management access | Eligible players in the issuer's actual Arma group, plus fireteams from a matching applied roster |

Initial recipients must be living same-side players carrying tablets. The sender is excluded. Ordinary Armor/Air leadership does not automatically grant the Infantry order-composition workflow. The directory is server-generated and rechecked at send time.

**Written instructions are currently accepted only for Infantry Platoon Leader orders**, up to 500 characters. Other modes send the selected type, position and optional route with blank instruction text. The current Platoon Leader directory is same-side Infantry squad leadership; do not assume it is restricted to only that leader's OrBat subordinates.

### Respond, share and review

- Recipients use **Acknowledge**, **Unable**, or **Complete**. Reading an alert is not acknowledgment.
- The sender can inspect responses and cancel their own order. A Commander can inspect same-side orders, but that does not grant another recipient's response controls.
- An original recipient logged in as Squad Leader can **Share Squad Order** when the order came from the Platoon Leader workflow and remains uncancelled. This adds players from that recipient's current group to the same order.
- Completion removes that recipient's live target/route. **Replay Order** and **Debrief** show permitted history without changing status.

Orders are tasks for players, not engine waypoints. Completed responses cannot be reopened through the normal response transition. Cancelled orders no longer accept responses. Recipient lists are recorded when sent/shared; later group membership alone does not automatically make a player a recipient.

History belongs to the running mission and supports reconnect recovery. It is not exported in personal tablet setups and is not persistent across mission restarts. The mission retains up to **512 orders**, with up to **16 route strokes per order**. Each stroke has up to 64 points; straight lines have exactly two. Sharing is capped at 128 recipients. New orders have a two-second sender cooldown.

## Request support

See [Logistics and Resupply](Logistics-and-Resupply) for delivery workflows, Logistics assignments, config attributes and resupply code examples.

Open **Support**, **JTAC**, or **Forward Observer** as offered by your current assignment. The available request types and providers come from server-checked permissions.

| Requester capability | Requests |
| --- | --- |
| RTO, combined mode | CAS, Medevac, Transport, Air Resupply, Ground Resupply, Artillery Fire Mission |
| JTAC, split mode | CAS, Medevac, Transport, Air Resupply |
| Forward Observer, split mode | Artillery Fire Mission, Ground Resupply |
| Medic, when enabled | Medevac |
| Eligible expanded unassigned access | Both sets of RTO requests, even in split mode |

Medic/RTO are assignment duties, not separate login roles. In split mode, an assigned RTO chooses an initial specialty. **Request Specialty Change** sends subsequent changes to the current leader for approval. Leaders can approve/decline from the available support controls or Alerts. Choosing a shortcut does not grant a specialty.

### Find a provider

| Request type | Eligible provider |
| --- | --- |
| CAS, Medevac, Transport, Air Resupply | Logged-in Air Pilot, Flight Commander or Squadron Commander |
| Ground Resupply | Player with applicable logistics capability |
| Artillery Fire Mission | Player with applicable artillery capability; an assigned Armor crew is represented by its crew leader |

Providers must be living same-side players carrying tablets. **Available** and **Busy (queue)** describe request status, not ammunition, aircraft suitability, lift capacity or readiness. Air providers can appear on foot. Mission makers must supply appropriate equipment and assignments separately.

### Compose and send

1. Select **New request**, the support type and provider.
2. Choose **Select locations on BFT**. Select the locations requested by the picker, then **Confirm & return**. Returning or double-clicking to confirm does not send the request.
3. For Medevac, Air Resupply or Ground Resupply, **Use current position** can supply the location.
4. Fill the offered fields. Review automatically filled grids, headings and elevations before sending.
5. Press **Send request**, then follow **Queue / history** and Alerts.

| Type | Locations |
| --- | --- |
| CAS, simple mode | Target |
| CAS, detailed mode | IP/BP, target, egress |
| Transport | Pickup and destination |
| Medevac, Air Resupply, Ground Resupply, Artillery Fire Mission | One pickup/delivery/target position, as applicable |

Detailed forms are controlled by a server setting, not by whether you are playing alone. Transport and resupply retain simple forms.

### Detailed forms

- **CAS:** Includes IP/BP reference, heading/offset, distance, elevation, target description/grid, marking, friendly position/marking, egress and timing. The target is the second selected point. Smoke selections require the corresponding color. IP distance is displayed in nautical miles and BP distance in metres.
- **Medevac:** Requires radio frequency, patient counts, equipment, pickup security and marking. Precedence counts and litter/ambulatory counts must agree and total at least one. Each count must be a whole number from 0 to 999. Equipment **None** cannot be combined with Hoist, Extraction Equipment or Ventilator. Smoke marking requires a color.
- **Artillery:** Requires a target description in detailed mode and offers Danger Close, High Angle, At My Command, splash/time-of-flight requests, ammunition, fuse and timing fields.

These are in-game coordination forms. Marking, timing, ammunition and equipment fields describe the request; they do not configure a weapon, schedule firing, create smoke, tune radios or validate the provider's loadout.

## Handle the queue

1. The provider opens the request and chooses **Accept** or **Unable**, with an optional reason.
2. A provider can have one active accepted task at a time. Other requests can wait in Pending; busy providers cannot accept another active task until the current one is closed or released.
3. Eligible active air tasks can automatically change to **En route** or **On station** when the provider is driving an aircraft. On station uses a 2,000 m proximity threshold to the relevant request point; it is not proof the task has been fulfilled.
4. The provider marks ordinary support tasks **Complete**. The requester can **Cancel request** or **Reassign request** to another eligible provider.

If a provider becomes unavailable, the request remains in history and the requester is notified to cancel or reassign. Reassignment returns it to Pending and retains the former provider in its history audience. There is no automatic replacement provider or automatic task execution.

Requests are visible to the requester, current provider and retained previous providers, not a universal side-wide task inbox. The registry retains up to **256 requests**. New requests have a two-second sender cooldown. Update history is bounded at 64 entries before further ordinary updates are rejected; closing actions remain available.

### Artillery exchange

For an Arma artillery request, the crew accepts the task. With **At My Command = Yes**, it enters **Awaiting Fire Command** until the observer chooses **Send Fire Command**.

During the active exchange, the observer can use **Send Adjustment**, **Fire for Effect**, or **Repeat**. The crew can **Send Message to Observer**, **Firing finished**, and **Report splash**. The observer closes the task with **End Mission**. Firing finished is a report, not the same as ending the mission. These buttons exchange messages and states; the crew still operates the gun manually.

### Pins and map aids

Eligible assigned air providers and artillery recipients can **Pin to screen** to keep a compact request visible after closing the tablet. Use **Unpin request** to remove it. Providers can also toggle **Show 3D markers** on applicable open requests.

Artillery recipients can use **Add to Artillery Computer**, then **Remove from Artillery Computer**. This adds local request-location markers; it does not aim the gun, calculate a guaranteed firing solution or fire rounds. Closed/unavailable task states and current assignment affect whether these controls are offered.

## Mission setup and config attributes

There is no dedicated Orders/Support module or vehicle config flag that creates a provider. Use the existing [Squad Manager slot attributes](OrBat-and-Squad-Management#config-attributes-and-server-settings), applied rosters and branch roles.

For a small mission:

1. Give each intended sender/provider a `fieldlink_tablet`.
2. Assign an Infantry leader and an Infantryman with the **RTO** flag using Squad Manager. Add a **Medic** slot if needed.
3. Assign an Air **Pilot** for air requests. For ground services, use applicable logistics/artillery duties or an appropriately configured Armor artillery crew.
4. Configure the Support CBA settings, then verify the requester's types and provider directory in play.

Squad Manager stores the serialized plan in `fieldlink_slotPlan`. Slot rows have `[unitReference, positionLabel, role, color, medic, RTO, fireteamLeader, supportDuty]`; support duty is `""`, `"artillery"` or `"logistics"`. Assignments grant applicable tablet capabilities, not inventory or ACE qualifications. See the linked guide for complete module setup and validation examples.

Under **Configure Addons > Fieldlink Tablet > Support**:

| CBA setting | Default | Effect |
| --- | --- | --- |
| `fieldlink_tablet_supportSplit` | `false` | Split assigned RTO work into JTAC and Forward Observer |
| `fieldlink_tablet_supportRealism` | `false` | Detailed CAS/Medevac forms and detailed artillery fields/validation |
| `fieldlink_tablet_medicMedevac` | `true` | Permit assigned medics to request Medevac |

These are synchronized mission/server policies. Under **Roles and BFT**, `fieldlink_tablet_unassignedBft` defaults to false and enables broader access for eligible unassigned users. Use it deliberately: it affects more than support requests. Role/assignment and target checks remain server-side. Diagnostics use the shared default-off **Enable RPT Debug** option.

## Code examples

### Supply tablet equipment

In a unit's Eden init field:

```sqf
this addItem "fieldlink_tablet";
```

Allow inventory space. This is initial equipment only, not automatic role assignment or a respawn-loadout system.

### Validate an order payload

Run locally after Fieldlink initializes. This is a read-only schema example; it does not send an order or prove recipient eligibility:

```sqf
private _payload = [
    "Move", "person:EXAMPLE_UID", "", getPosATL player, "example-order-1"
];
private _valid = [_payload, worldSize] call fieldlink_fnc_tablet_orderValidate;
hint format ["Order structure valid: %1", _valid];
```

The five fields are `[type, targetKey, instructions, position, retryToken]`. Use a target key offered by the current Orders directory for any real integration. Normal keys describe a person, leader or applied fireteam. A structurally valid invented key will still be rejected by the server.

The `orderSend` request additionally accepts optional route strokes as field six, validated separately. Repeated sends with the same sender/token refer to the same order. Reuse a token only for retries of one intended submission; do not treat a token as permission to change an existing order. Use the UI for normal issuing, responses and sharing.

### Submit a transport request from an explicit player action

For this example, name an eligible Air provider unit `supportPilot` in Eden and create map markers `pickup` and `destination`. Run locally as an authorized RTO/JTAC tablet user. The marker names locate the two requested points; they do not create a mission provider or task by themselves.

```sqf
if (!isNil "supportPilot" && {!isNull supportPilot} && {
    "pickup" in allMapMarkers && {"destination" in allMapMarkers}
}) then {
    private _data = [
        "Transport",
        getPlayerUID supportPilot,
        [getMarkerPos "pickup", getMarkerPos "destination"],
        [],
        "example-transport-1"
    ];
    private _problem = [
        _data, worldSize,
        missionNamespace getVariable ["fieldlink_tablet_supportRealism", false],
        true
    ] call fieldlink_fnc_tablet_supportValidate;
    if (_problem == "") then {
        ["supportSend", _data] call fieldlink_fnc_tablet_request;
    } else {
        hint _problem;
    };
};
```

The five fields are `[requestType, providerPlayerUID, positions, formFields, retryToken]`. Fields are `[key, stringValue]` pairs, for example `[["description", "Vehicle at marked target"]]`; unknown keys, duplicates and oversized content are rejected. A field value has a 500-character limit and all field values total at most 4,000 characters.

With the fourth validation argument `true`, the validator returns `""` for success or a readable error string. Without it, it returns a boolean. The server independently checks type permission, same-side online provider eligibility, rate limits and history capacity.

The fixed example token prevents repeated calls from creating another request for that sender in the same mission. Use a fresh token for a genuinely new request and preserve it for retries. Do not run this in an automatic loop. Check Queue/history for confirmation; a local request call returning does not prove server acceptance. This coordinates a human flight and does not fly the aircraft.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Orders readable but no compose targets | Issuer role/branch, current group and eligible tablet-equipped recipients |
| Written instructions rejected | Only the Infantry Platoon Leader mode currently accepts them |
| Share Squad Order absent | Original Squad Leader recipient of an uncancelled Platoon Leader order |
| Support app/type missing | Assigned RTO/Medic/provider capability, specialty and server settings |
| Empty provider list | Same side, alive, player-controlled, tablet carried, authenticated eligible role/duty |
| Busy provider cannot accept | Close/release the current active task; Pending requests can queue |
| CAS picker asks for three points | Detailed forms enabled; select IP/BP, target and egress |
| Request did not send after map selection | Confirm/return only fills the draft; press Send request |
| Medevac rejected | Matching nonzero totals, whole-number counts, required fields and smoke color |
| Provider unavailable | Requester must cancel or reassign; no automatic replacement |
| Artillery waiting | Observer must send the fire command when At My Command is selected |
| Nothing happened at the scheduled time | Timing is an instruction to the provider, not a firing/dispatch scheduler |
| Pin/Artillery Computer option absent | Current provider assignment, capability, request type and open state |
| History limit reached | Records are retained for this mission; completing a task does not clear the registry |

## Version and verification

Checked against **0.1.0.236**, revision `86ce4d3`. Source, API signatures, links and formatting were reviewed. No new in-game testing was performed. Native map selection, role/duty changes, provider loss, request retries, pins, multiplayer side isolation and dedicated/JIP behavior remain runtime checks.

Source references:

- [Order targets](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_orderTargets.sqf), [order handling](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_orders.sqf), [order validation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_orderValidate.sqf), and [sharing](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_orderCanShare.sqf)
- [Request permissions](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_supportTypes.sqf), [provider eligibility](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_supportProvider.sqf), and [form validation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_supportValidate.sqf)
- [Support server](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_support.sqf), [state transitions](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_supportTransition.sqf), [automatic status updates](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_supportTick.sqf), and [pin eligibility](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_supportPinAllowed.sqf)
- [Tablet forms and controls](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/ui/tablet.html) and [CBA settings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_preInit.sqf)
