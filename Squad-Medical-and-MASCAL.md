# Squad Medical and MASCAL Alerts

**Squad Medical** shows read-only condition information for your squad. **MASCAL** sends a mass-casualty alert to eligible friendly medics with a position and casualty-count snapshot. These are Arma gameplay coordination tools; they do not treat patients or dispatch evacuation automatically.

## Open Squad Medical

1. Carry a Fieldlink Communications Tablet and receive an applicable **Medic** assignment, or access through the server's expanded-unassigned policy.
2. Log in and open **Squad Medical**.
3. Review the patient cards, then select a patient for body-part details.
4. Use **Locate on BFT** to locate the sampled patient position, or **Back to squad** to return to the roster.

Medic is an assignment capability, not a separate login role. A medical unit classname, medical backpack, ACE qualification or Commander login alone does not grant this app. In a normal Infantry squad, assign Medic duty to an Infantryman through the applied roster or Eden Squad Manager.

### Which patients appear?

The server selects members of the viewer's **actual Arma group**, including AI. Relevant dead squad members can remain associated until respawn or cleanup, and a living replacement suppresses the old casualty entry for that player identity. The roster is capped at **32 patients**.

Patients do not need their own tablets. OrBat company/platoon links and Mechanized attachments do not turn this into a side-wide patient directory. A selected patient ID does not let the viewer choose a different group.

Readings are collected on each patient's owning machine and checked by the server before reaching the viewer. **Awaiting readings** means no sample has arrived. **STALE DATA** appears when the displayed sample is more than six seconds old. An old sample is not evidence that the patient's condition is unchanged.

## Read the display

| Display | Meaning in Fieldlink |
| --- | --- |
| BP | Blood pressure reading, where supported |
| HR | Heart rate reading, where supported |
| BR | Breathing rate reading, where supported |
| BL | Descriptive blood-loss category, where supported |
| Active bleeding | Supported provider reports current bleeding |
| N/A | That reading is unavailable from the active provider |

Select the patient and a body region to inspect available injury lines. Supported data can include wounds, bandaged/stitched wounds, fractures, splints, tourniquets and optional airway/chest information. This is an information display. Treat patients through the game's normal medical interactions at the patient.

### Condition colors

| Color | Display category |
| --- | --- |
| Green | No supported injury/instability flags currently detected |
| Yellow | Injury, bleeding or lesser blood-loss/warning indicators |
| Red | Incapacitation, cardiac arrest, severe blood loss, unstable readings or supported critical flags |
| Black | Engine reports the patient dead |

These colors are **Fieldlink display categories**, not a medical mod's treatment/triage tags. A recoverable cardiac arrest remains red while the unit is alive. Missing readings remain N/A rather than being interpreted as zero. A green card is not a guarantee that every condition from every medical addon is represented.

### Supported medical providers

| Provider | What the integration reads |
| --- | --- |
| Vanilla | Alive/incapacitated state, damage and detailed hit-point injuries; advanced vitals are N/A |
| ACE | Supported vitals, blood loss, bleeding, wounds, fractures and tourniquets |
| KAT with ACE | Additional supported breathing/airway readings and injury flags when the relevant modules are enabled |
| ACM with ACE | Additional supported breathing, airway, chest, wound and disability information when the relevant patches are present |

Provider selection is automatic on the patient owner. Without the ACE blood-pressure function it uses Vanilla; with ACE it prefers ACM, then KAT, then ACE. Installing both optional packages does not merge their medical models. Individual optional fields still depend on the relevant modules and available values.

ACE, KAT and ACM are not mandatory dependencies for using the tablet. Fieldlink reads their supported state; it does not initialize their systems, open their examination UI, perform treatment or rewrite their patient variables. Compatibility with other versions/addons needs runtime verification.

## Send a MASCAL alert

1. In **Squad Medical**, press **Send MASCAL** when you want to request assistance.
2. Read the result showing how many other eligible medics received the alert and the sampled down/dead counts.
3. Coordinate the response through Messages, voice or Support as appropriate. MASCAL itself does not create a Medevac request.

The server records the sender's name, actual squad label, mission time, **sender position**, and casualty counts from that sender's medical roster. It sends a Critical-priority alert to currently connected same-side tablet holders with applicable Medic capability, plus a sender copy. The sender's copy starts marked read.

**Down** counts living units that are incapacitated or ACE-unconscious. **Dead** counts units that are not alive. These are not counts of every injured unit or every red card. A conscious unit with unstable readings can be red without contributing to Down. The same 32-patient roster bound applies.

There is a **30-second cooldown per sender**. No automatic casualty threshold sends an alert, and the server does not require a minimum casualty count before accepting a manual alert. Counts and coordinates are snapshots, not a live casualty tracker.

### Receive and respond

Open **Alerts** and select the MASCAL entry. Review who sent it, the squad, time, down/dead counts and grid. Use **Locate on BFT** to see the saved location. **Mark as read** clears its unread state; it does not tell the sender that a medic is responding.

MASCAL does not have the Orders acknowledgment/complete workflow. Use [Messages](Messages-and-Intel-Library) or radio to coordinate, and [Support](Orders-and-Support-Requests#request-support) for a separate Medevac request. A snapshot remains unchanged if patients recover, move, die or respawn afterward.

Alert mailboxes retain up to **100 entries per player/side**, shared with other alert types. History is mission-scoped. Reconnecting can recover retained alerts; joining later does not retroactively make a player an original MASCAL recipient.

## Notification settings

In the tablet's **Settings**, choose **MASCAL tone**, **MASCAL volume**, and **Preview MASCAL**. Volume choices are Mute and 20, 40, 60, 80 or 100 percent. These are personal preferences separate from command-alert audio.

Preview plays a local sound only. Muting the tone does not stop alert delivery or remove history. A saved tone/profile preference does not grant Medic permissions.

## Mission configuration and attributes

There is no separate Squad Medical/MASCAL module, per-patient tracking attribute, or custom medical-provider config hook in the current implementation. Use the existing Medic assignment and medical mods' own mission configuration.

| Setting or attribute | Where it belongs | Effect |
| --- | --- | --- |
| `fieldlink_slotPlan` | Eden Squad Manager | Serialized slot plan; the Medic boolean grants applicable duty access |
| `fieldlink_tablet_unassignedBft` | Configure Addons > Fieldlink Tablet > Roles and BFT | Default false; enables broader apps including medical access for eligible unassigned players |
| `fieldlink_tablet_medicMedevac` | Configure Addons > Fieldlink Tablet > Support | Default true; lets assigned medics request Medevac |
| MASCAL tone/volume | Personal tablet Settings | Local notification choice |

The CBA options are synchronized mission/server policies. Expanded unassigned access affects more than medical tools; normal assignments replace that access as applicable. The Medevac setting does not grant Squad Medical, change the MASCAL audience or summon transport.

A Squad Manager slot has `[unitReference, positionLabel, role, color, medic, RTO, fireteamLeader, supportDuty]`. For normal medic setup, use an Infantryman role with Medic true. Give the tablet and actual medical equipment separately. Setting Medic duty does not make the unit an ACE medic or enable restricted treatments. See [OrBat and Squad Management](OrBat-and-Squad-Management) for the complete module workflow.

## Code examples

### Give the intended medic a tablet

In the unit's Eden init field:

```sqf
this addItem "fieldlink_tablet";
```

Allow inventory space. This is initial equipment, not automatic assignment or a respawn-loadout script.

### Configure an Eden medic slot

Create a group with the **group variable name** `alphaSquad`. Name its units `alphaLead` and `alphaMedic`. Select exactly one Squad Manager and run in the Eden debug console:

```sqf
private _plan = [1, "alphaSquad", "Infantry", [
    ["alphaLead", "Squad leader", "Squad Leader", "YELLOW", false, false, false, ""],
    ["alphaMedic", "Medic", "Infantryman", "RED", true, false, false, ""]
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

This example requires the group to be BLUFOR. It replaces the selected module's plan. Reopen the slot editor, review the assignments, accept attributes and save the mission. The validator checks structure; runtime registration also checks group membership and conflicts. Give both units the required equipment and validate app access in play.

### Send MASCAL from an explicit player action

Run locally for an authorized living tablet user after Fieldlink initializes:

```sqf
["mascal", []] call fieldlink_fnc_tablet_request;
```

This uses the normal authenticated server path and its 30-second cooldown. It supplies no client counts, position or recipients; the server derives those. Do not place it in an automatic repeating loop. Read the returned in-game notice/Alerts entry to confirm the outcome. It is not a dedicated-server API for impersonating a medic.

### Read a local diagnostic sample

Run on the local player after initialization:

```sqf
private _sample = [player, true] call fieldlink_fnc_tablet_medicalData;
private _valid = [_sample] call fieldlink_fnc_tablet_medicalValidate;
hint format [
    "Valid: %1 | Provider: %2 | Category: %3 | Status: %4",
    _valid, _sample select 0, _sample select 1, _sample select 2
];
```

The returned schema is `[provider, category, status, BP, HR, BR, bloodLoss, bleedingBoolean, bodyParts]`. Each body-part row is `[label, injuryLines]`. The second input enables detail collection. This is read-only and does not grant app access or publish a sample.

Use this helper on the patient's owning machine. For remote patients, use the normal medical app and its server-routed collection; reading remote variables directly can produce incomplete state. `medicalValidate` checks payload structure, not clinical/game-state correctness.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Squad Medical missing/locked | Applied Medic duty or eligible expanded policy, authenticated tablet role and equipment |
| ACE medic unit cannot open the app | ACE qualification alone does not grant Fieldlink Medic capability |
| Patient missing | Actual group, 32-patient cap, respawn replacement or corpse cleanup |
| Awaiting readings / stale data | Patient owner connection, current group and permissions; do not interpret old data as a fresh sample |
| Vitals show N/A | Provider/module does not supply that field; Vanilla has no advanced vitals |
| Arrest shown red rather than black | Black requires engine death; alive arrest remains critical |
| MASCAL count differs from red cards | Down counts incapacitated/unconscious units, not every critical flag |
| Alert points somewhere other than a casualty | MASCAL records the sender's location |
| Another alert rejected | Wait 30 seconds since this sender's previous MASCAL |
| No other medics received it | Connected same-side tablet holders need current Medic capability |
| No MASCAL sound | Personal mute/volume/tone and playback; history delivery does not imply a fresh audible alert |
| No evacuation arrives | Send a separate support request and coordinate with a human provider |

## Version and verification

Checked against **0.1.0.236**, revision `86ce4d3`. Source, example signatures, links and formatting were reviewed. No new Arma test was run. Vanilla/ACE/KAT/ACM variants, disabled modules, remote ownership, stale samples, casualty cleanup, MASCAL delivery/audio and dedicated/JIP remain runtime checks.

Source references:

- [Patient selection](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_medicalMembers.sqf), [medical requests](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_medical.sqf), and [owner reply checks](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_medicalReply.sqf)
- [Provider selection](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_medicalProvider.sqf), [readings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_medicalData.sqf), [optional adapters](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_medicalExtras.sqf), and [category policy](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_medicalSeverity.sqf)
- [MASCAL and alerts](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_alerts.sqf), [capabilities](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_capabilities.sqf), [settings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_preInit.sqf), and [display controls](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/ui/tablet.html)
