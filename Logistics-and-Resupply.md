# Logistics and Resupply

Fieldlink coordinates **Ground Resupply** and **Air Resupply** through the tablet's Support workflow. Requests identify a provider and delivery point, track acceptance, and notify the players involved.

Players supply and transport the actual cargo. Fieldlink does not spawn crates, refill ammunition/fuel, load vehicles, dispatch AI, or check whether a provider carries the requested supplies.

## Request a delivery

1. Carry a `fieldlink_tablet`, log in, and obtain an applicable **RTO** assignment.
2. Open **Support** in combined mode. In split mode, use **Forward Observer** for Ground Resupply or **JTAC** for Air Resupply.
3. Select **New request**, then the resupply type and provider.
4. Use **Select locations on BFT** to choose one delivery point and **Confirm & return**, or choose **Use current position**.
5. Review the selected provider and location, then press **Send request**. Selecting a map point alone does not submit it.
6. Follow **Queue / history** and Alerts. Coordinate cargo quantities, vehicle suitability, landing/unloading arrangements and radio contact with the provider through Messages or voice.

Resupply uses a simple provider-and-location form even with Detailed support forms enabled. The ordinary resupply UI has no cargo manifest or quantity selector. A current-position selection is a snapshot, not a moving rendezvous.

Ground and Air Resupply are hidden independently when no eligible provider for that type is online. An assigned Medic alone does not gain resupply requests. In split mode, RTOs select an initial specialty; subsequent changes require their current leader's approval. See [Orders and Support Requests](Orders-and-Support-Requests) for specialty changes and the wider Support workflow.

## Become a provider

| Delivery | Required capability |
| --- | --- |
| Ground Resupply | Applicable **Logistics** duty |
| Air Resupply | Logged in under Air as **Pilot**, **Flight Commander** or **Squadron Commander** |

Providers must be living, same-side players carrying tablets with a valid current login. Vehicles are shown as information. Air providers can appear while on foot; an aircraft, cargo bay or supply truck does not itself register a provider.

### Ground Logistics duty

For a live roster, a **Battlefield Commander** can assign a Command Team member the **Logistics** support duty and apply the roster. The member's actual group, current assignment and leader session determine their access. Use a member role rather than assuming a command login itself grants Logistics.

Ordinary Infantry **Squad Assignment** and **Platoon Headquarters** do not offer Logistics duty; legacy duties from those manual rosters are stripped/ignored. Battlefield Commander Command Teams are exempt from that restriction. Selecting a support duty in the live roster clears the member's Medic/RTO flags, so use separate people for the requester and delivery provider.

Mission makers can instead assign `"logistics"` through **Squad Manager** slot plans. Mission slot assignments have their own server-validated path and can grant the duty to a non-command Infantryman slot. See the complete example below. Mission-managed squads reject manual Apply squad; edit the mission's module setup instead.

The server's expanded-unassigned-access option can also grant eligible unassigned users Logistics and requester capabilities. It changes access to many apps, so it is not a dedicated logistics switch.

### Logistics and Engineer duty are separate

**Engineer / Recovery crew** and the Engineer app's **Rearm** or **Refuel** service labels do not grant Ground Resupply provider capability. Conversely, Logistics duty does not automatically grant Engineer duty or its side-wide BFT service marker. Use [Attachments and Engineers](Attachments-and-Engineers) when both roles are intended.

## Deliver and close the request

1. Open **Support**, select the request in **Queue / history**, and inspect the delivery point.
2. Choose **Accept** if you can perform it, or **Unable** with an optional reason.
3. Collect and deliver the supplies using normal Arma or your mission's logistics mechanics.
4. Once delivery is finished, choose **Complete**. Arrival alone does not complete it.

**Available** and **Busy (queue)** reflect accepted support tasks, not cargo stock or vehicle readiness. A provider can have one active accepted task at a time across support types. Additional Pending requests can queue, but the next task is not automatically accepted.

For accepted Air Resupply, driving an aircraft allows automatic **En route** and **On station** updates. On station uses a 2,000 m distance threshold to the delivery point; it does not prove a landing, airdrop or transfer. Ground Resupply does not use these automatic flight status updates.

The requester can **Cancel request** or **Reassign request** to a different eligible provider. Reassignment returns the task to Pending. If the provider dies, disconnects or loses eligibility, Fieldlink reports the provider unavailable; it does not find a replacement or deliver the cargo.

### Map aids and history

Accepted Air Resupply adds the current provider to the requester's BFT while the task is active. Ground Resupply does not grant this temporary air-provider track; normal BFT access still applies. Eligible air providers can **Pin to screen**. Use the available request map/3D marker controls for navigation; pins do not control aircraft or supplies.

Requests are visible to their requester, current provider and retained previous providers, not a shared side-wide delivery inbox. History belongs to the running mission, with up to **256 requests**, a two-second new-request cooldown per sender, and bounded update history. Closing requests does not clear that registry. It is not a persistent stock ledger or a database across mission restarts.

## Config attributes and settings

There is no dedicated Logistics/Resupply module, cargo item, supply-stock attribute or vehicle provider flag. Configure tablet equipment, player assignments and actual supply assets separately.

| Setup | Value and purpose |
| --- | --- |
| Tablet item | `fieldlink_tablet` |
| Squad Manager module | `fieldlink_squadManagerModule` |
| Eden property/runtime variable | `fieldlink_slotPlan`, a serialized slot-plan array, default `"[]"` |
| Slot support duty | `"logistics"`; other supported values are `""` and `"artillery"` |
| Air provider role | Air Pilot, Flight Commander or Squadron Commander |

Place **Systems > Fieldlink > Squad Manager**, synchronize it to the group leader or select the group in its editor, and use **Slot assignments > Edit Squad Slots and Radios**. Set the provider's support duty to Logistics, and give a separate requester the RTO flag. Select **Use assignments**, confirm attributes and save the mission. See [OrBat and Squad Management](OrBat-and-Squad-Management) for role limits, conflicts and optional OrBat integration.

Under **Configure Addons > Fieldlink Tablet > Support**:

| CBA variable | Default | Resupply effect |
| --- | --- | --- |
| `fieldlink_tablet_supportSplit` | `false` | Combined RTO requests; when true, Ground goes to Forward Observer and Air to JTAC |
| `fieldlink_tablet_supportRealism` | `false` | Detailed forms for other support types; resupply remains simple |
| `fieldlink_tablet_medicMedevac` | `true` | Medic Medevac permission only; does not grant resupply |

These are synchronized mission/server policies. **Roles and BFT > Expanded tablet access for unassigned players** (`fieldlink_tablet_unassignedBft`, default `false`) is broader than logistics and stops substituting for applicable assignments. Fieldlink diagnostics use the shared default-off **Enable RPT Debug** option.

## Code examples

### Give a unit a tablet

In a unit's Eden init field, allowing enough inventory space:

```sqf
this addItem "fieldlink_tablet";
```

This supplies equipment only. Configure cargo, vehicles and respawn loadouts separately.

### Configure a Logistics provider and RTO in Eden

Create a BLUFOR group with group variable name `supplyTeam`. Name its leader `supplyLeader` and two member units `supplyDriver` and `supplyRTO`. Select exactly one Squad Manager and run this in the Eden debug console:

```sqf
private _plan = [1, "supplyTeam", "Infantry", [
    ["supplyLeader", "Team leader", "Squad Leader", "YELLOW", false, false, false, ""],
    ["supplyDriver", "Logistics", "Infantryman", "RED", false, false, false, "logistics"],
    ["supplyRTO", "RTO", "Infantryman", "BLUE", false, true, false, ""]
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

This replaces the selected module's saved plan. Reopen its editor, review the group/slots, confirm and save. The schema is `[version, groupReference, branch, slots, radioRows, sideKey]`; each slot is `[unitReference, positionLabel, role, color, medic, RTO, fireteamLeader, supportDuty]`. The empty radio list is intentional.

The validator checks structure, not whether the named units exist or conflicting modules own them. The server resolves those bindings during initialization. Do not edit server registries or reset initialization flags to change a live assignment. This example uses the mission-slot path, not a manual Infantry squad's Logistics selector.

### Submit a resupply request from a player action

Name the eligible player provider `supplyDriver` and create a map marker named `resupplyPoint`. Run locally as an authorized logged-in RTO/Forward Observer after Fieldlink initializes, from an explicit action:

```sqf
if (!isNil "supplyDriver" && {!isNull supplyDriver} && {
    "resupplyPoint" in allMapMarkers
}) then {
    private _data = [
        "Ground Resupply",
        getPlayerUID supplyDriver,
        [getMarkerPos "resupplyPoint"],
        [["remarks", "Deliver rifle ammunition; confirm quantities by radio."]],
        "example-resupply-1"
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

The payload is `[requestType, providerPlayerUID, positions, formFields, retryToken]`. Resupply takes exactly one three-number position. Form fields are supported `[key, stringValue]` pairs. The scripted `remarks` above is descriptive text, not a cargo manifest or an inventory command; the normal resupply composer does not provide that text input. Each value is limited to 500 characters, with 4,000 total across fields.

For Air Resupply, change the type to `"Air Resupply"`, use an eligible Air provider's UID and run as a combined RTO or JTAC. Give that new request its own token. The fixed example token prevents duplicate submissions by that sender in the same mission; preserve it for retries and use a fresh token for each genuinely new delivery. Do not run this in a loop.

Validation returns an empty error string on structural success because the fourth argument is `true`. The server still checks permission, provider eligibility, side, cooldown and capacity. Check Queue/history for acceptance. Calling the dispatcher successfully does not prove a request was accepted or cargo delivered.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Resupply type missing | Correct requester duty/specialty and at least one eligible online provider |
| Ground provider missing | Current Logistics assignment, same side, alive, tablet carried and valid login |
| Engineer cannot receive Ground Resupply | Engineer labels and Logistics capability are separate |
| No Logistics selector in Infantry squad | Use a BFC Command Team member or a mission-managed Logistics slot |
| Air provider listed on foot | Directory eligibility follows Air role, not aircraft occupancy |
| Busy provider cannot accept | Finish or release the current accepted task first |
| Request Pending after map selection | Press Send request, then wait for provider acceptance |
| Ground status stays Accepted | Flight auto-status does not apply; complete manually after delivery |
| On station but no supplies | Proximity status does not verify delivery; coordinate with the provider |
| Supplies did not appear | Players and mission logistics mechanics perform the actual transfer |
| Provider unavailable | Requester cancels or reassigns; no automatic replacement |
| New requests rejected at capacity | The mission retains a bounded history, even after completion |

## Version and verification

Checked against **0.1.0.236**, revision `86ce4d3`. Source, API signatures, links and formatting were reviewed. No new in-game testing was performed. Mission-slot binding, role changes, simultaneous requests, map selection, air status/BFT behavior and dedicated/JIP delivery remain runtime checks.

Source references:

- [Provider eligibility](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_supportProvider.sqf), [requester types](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_supportTypes.sqf), [assignment resolution](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_access.sqf) and [capabilities](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_capabilities.sqf)
- [Support handling](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_support.sqf), [payload validation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_supportValidate.sqf), [state transitions](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_supportTransition.sqf) and [automatic status](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_supportTick.sqf)
- [Slot schema](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_slotValidate.sqf), [settings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_preInit.sqf), [UI](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/ui/tablet.html), [BFT eligibility](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_supportTrackAllowed.sqf) and [pin eligibility](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_supportPinAllowed.sqf)
