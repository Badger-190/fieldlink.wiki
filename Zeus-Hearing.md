# Zeus Hearing

Zeus Hearing lets an assigned curator listen from the open Zeus camera and optionally from their character or one selected unit. **All microphone and radio transmissions still originate from the curator's character.** Moving the camera does not move the transmitting radio.

## Use the listening modes

1. Join as a player assigned to a Zeus curator and ensure Fieldlink voice is enabled/connected.
2. Open **Configure Addons > Fieldlink Client and Server > Client > Zeus hearing mode**.
3. Choose a mode, open Zeus and move the camera near an active sound source.
4. In selected-unit mode, select exactly one living person or supported vehicle.
5. Close Zeus or select Character only to return to ordinary hearing.

| Value | Menu option | Listening behavior |
| --- | --- | --- |
| 0 | Character only (off) | Normal character hearing |
| 1, default | Camera proximity only + own radios | Camera surroundings, while retaining your personal radio reception |
| 2 | Camera proximity + Character Hearing | Camera and character surroundings |
| 3 | Camera proximity + selected unit | Camera plus one selected living person/vehicle |

Supported vehicle targets include land vehicles, aircraft and ships. Multiple selections, no selection or an invalid/dead target leave camera listening without the selected secondary endpoint.

## What selected-unit listening includes

A selected player can add their received radio traffic. A selected vehicle can add its intercom and built-in radio reception. Monitoring follows the receiving path's volume, ear selection and processing; it does not retune equipment or transmit as that player. It does not join private phone calls.

Your ordinary radio possession, encryption, range and transmission permissions still apply. Monitoring and personal reception deduplicate the same received radio frame rather than deliberately playing it twice.

Proximity speech, physical radio speakers and active music use the listening endpoints for position and obstruction. A Zeus camera does not count as a nearby player for keeping unattended music active. See [Music Player and Speakers](Music-Player-and-Speakers) and [Vehicle Intercom and Infantry Phone](Vehicle-Intercom-and-Infantry-Phone).

## Authority and lifetime

The server accepts camera reports only for the authenticated owner of a currently assigned curator character. Reports expire after one second. Closing Zeus, losing curator assignment, disconnecting or disabling the listening mode restores normal hearing. Target position and vehicle membership are resolved on the server; scripts cannot grant another player curator listening by forging a target.

This is not a general spectator-mode audio API or an unrestricted recording tool. The mode changes receive routing; it does not move the player's body, authorize a Commander role, or publish an Op Board plan.

## Configuration and code examples

The client-only CBA variable is **`fieldlink_voice_zeusMode`**, values 0-3, default 1. There is no dedicated Fieldlink Zeus Hearing module, new port or separate keybind. Use Arma's normal Zeus assignment/open controls. Shared default-off **Enable RPT Debug** controls Fieldlink diagnostics.

For a mission, place the standard **Game Master** module and assign it to the intended player using the normal Eden setup. Fieldlink does not require an additional hearing-registration module.

A mission script can use Arma's curator assignment on the server. With `zeusLogic` naming an existing Game Master module and `zeusOperator` naming the intended player unit:

```sqf
if (isServer && {!isNil "zeusLogic"} && {!isNil "zeusOperator"} && {
    !isNull zeusLogic && {!isNull zeusOperator}
}) then {
    zeusOperator assignCurator zeusLogic;
};
```

This intentionally changes curator assignment; use it only for the mission's chosen Zeus player. Prefer the module's ordinary assignment when no scripted handover is needed. It does not set a player's audio preference or bypass Fieldlink authentication.

Read-only diagnostic, run locally after initialization:

```sqf
hint format ["Zeus hearing mode: %1 | Assigned curator: %2 | Camera open: %3",
    missionNamespace getVariable ["fieldlink_voice_zeusMode", 1],
    !isNull getAssignedCuratorLogic player,
    !isNull curatorCamera
];
```

Change the mode through Configure Addons so CBA owns its persistence. Do not call the internal report/relay handlers or write their server registries to simulate authorization.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Camera sounds like the character | Mode 0, voice disabled, no assigned curator, or Zeus camera not open |
| Selected unit adds nothing | Exactly one living supported target; check that it actually receives audio |
| Selected player radio is silent | That receiver's volume/ears, eligibility, tuning and actual incoming traffic |
| Camera position does not improve your transmission | Transmitting remains at your character's radio |
| Music stops at a remote location | Camera does not satisfy the nearby-player activity condition |
| Hearing reverts after handover | Curator authorization/report lifetime is rechecked |

## Verification

Checked against **0.1.0.236**, revision `86ce4d3`. No new in-game test was performed. Selection changes, overlapping endpoints, cabin/intercom routing, target deletion and dedicated/JIP behavior remain runtime checks.

Sources: [mode setting](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_preInit.sqf), [client endpoint selection](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_zeusClient.sqf), [server endpoint resolution](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_zeusServer.sqf), and [report validation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_zeusRequest.sqf).
