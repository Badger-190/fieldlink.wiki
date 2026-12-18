# Troubleshooting and Compatibility

Start with matching client/server versions, a complete package and a short, controlled reproduction. A working tablet does not prove voice UDP is connected; hearing the listen-server host does not prove remote players can reach the relay.

## Establish a baseline

1. Record the Fieldlink version actually loaded by each affected client and server, plus the mission and mod list.
2. Check [Server Setup](Server-Setup): Windows x64, CBA/Fieldlink on both sides, reachable advertised host and both UDP ports.
3. Start a mission so the relays initialize. Test two living players with no active jammer/EMP fault, usable stock radios, a short clear path and matching unprotected frequencies.
4. Check proximity speech first, then both radio directions, then music separately if relevant.
5. Add the original equipment, terrain, assignments and mods back into the test one factor at a time.

Do not reset a user's saved files or remove unrelated mods from their working mission. Use a separate test mission/profile where needed, and retain the original reproduction.

## Connection and audio

| Symptom | Check |
| --- | --- |
| Everyone joins Arma but Fieldlink audio fails | Advertised IPv4/DNS A address, loaded mission, voice UDP port and matching package |
| Host hears audio but remote players do not | Public/LAN reachability; loopback works only for the host's local path |
| Voice works but music does not | Music port is voice+1, normally 9989; check source/playback ownership and personal music mute |
| Only one player is silent | Selected microphone, threshold, mute, enabled voice, device access and client package |
| Only one player cannot hear | Playback device/gain, radio receiver trim/ear/speaker, relevant music or alert volume |
| Newly plugged device missing | Restart Arma to rebuild the enumerated device list |
| Background audio is absent | Capture option/level, supported Windows build, helper separation, active transmission and menu/music capture policy |
| Sound is duplicated | Check another voice mod/application or captured in-game audio; verify only the intended voice path is in use |
| Music stops when area is empty | Nearby-player activity policy; Zeus camera alone does not keep it active |

The bundled helper starts automatically and hidden. Do not launch a separate copy as a workaround. Keep `FieldlinkAudioHost.exe` beside `fieldlink_x64.dll`. The current package supplies Windows native components, not a native Linux `.so` deployment.

## Radio reception and controls

| Symptom | Check |
| --- | --- |
| PTT overlay appears but no one hears | Overlay shows transmit state, not confirmed reception; check band/frequency/code, path and listener settings |
| One-way radio contact | Different transmitter ranges, equipment state or receiver tuning |
| Channel shortcut does nothing | Dialog open, changed binding, no valid radio or missing channel |
| PTT fails in Arsenal | Intentional block in vanilla/ACE Arsenal; close it before testing |
| Several Monitor rows seem redundant | The counter counts enabled rows; receivers can deduplicate identical frequency/code pairs |
| New custom radio not assigned | Family identity config and available numbered pool |
| Vehicle or building changes reception | Realism endpoint/path loss; compare direct Arcade with relays separately controlled |
| Tower circles look reachable but traffic fails | Circles are nominal diagnostics, not terrain-adjusted coverage |
| Radio remains disabled after EMP | Configured recovery state/timing and protection; a saved profile does not clear EMP |

See [Controls Reference](Controls-Reference), [Radio Propagation and Realism Settings](Radio-Propagation-and-Realism-Settings), [EMP](EMP), and [Custom Equipment](Custom-Equipment).

## Tablet, roles and saves

| Symptom | Check |
| --- | --- |
| App missing despite saved shortcut | Server role/duty and live assignment; profiles do not grant authority |
| Saved role cannot restore | Role limit or fixed mission slot; review the Permissions missing screen |
| Manual Apply squad rejected | Mission-managed slots use Squad Manager configuration |
| Formation directory/announcement audience is wrong | Actual group bindings, applied records, current side and OrBat parentage |
| Resupply request type hidden | Appropriate RTO specialty and an eligible online provider |
| Saved setup lacks live orders/Op Board/assignments | Local tablet snapshots do not export server mission records |
| Named load canceled but templates changed | Local cached template replacement precedes the role check |
| Save fails or is disabled | Read the storage error; preserve encrypted files and backups |
| Custom tablet interface unusable | Native Use Fieldlink layouts recovery button; item binding may return on reopen |

Do not directly edit server registries, clear applied-module flags or delete save files to force a role. Use the documented workflow and keep the original files for diagnosis.

## Compatibility boundaries

| Integration | Current boundary |
| --- | --- |
| CBA_A3 | Required for settings, controls and runtime support |
| ACE | Optional integrations for supported actions/loadouts; keep ordinary controls available |
| Vanilla medical | Basic status/injuries, unavailable advanced vitals shown as N/A |
| ACE / KAT / ACM | Supported read-only tablet adapters depend on installed modules; not universal medical-mod coverage |
| Other voice systems | No general coexistence guarantee; isolate overlapping voice/PTT behavior during diagnosis |
| Custom equipment/layout addons | Matching classes/dependencies on server and clients; supported inheritance and provider contracts |
| Linux native server | Not supplied by the current Windows-native package |
| Save transfer to another computer/account | Encrypted local saves are not a portable export workflow |

Medical provider selection and field limitations are detailed in [Squad Medical and MASCAL Alerts](Squad-Medical-and-MASCAL). Appearance screenshots and build success do not establish native Arma interaction or compatibility for an arbitrary mod combination.

## Enable useful diagnostics

**Configure Addons > Fieldlink Debug > Logging > Enable RPT Debug** is off by default. Its variable is `fieldlink_main_rptDebug`. Enable it on the machine whose logs you need: server for server diagnostics, affected client for client diagnostics. It applies immediately. Engine script errors and other mods' logs are not governed by this switch.

**Allow debug speaker tests**, `fieldlink_voice_allowDebug`, is a separate server/mission setting under **Fieldlink Debug > Voice**, also off by default. With it enabled and the client connected:

1. Use **Ctrl+Shift+F9** for the private debug speaker test.
2. Use **Ctrl+Shift+F10** for the private radio test after selecting an owned handheld and the intended PRI/ADD path.
3. Speak only the intended test phrase. Diagnostic clips are five seconds, held in memory and expire automatically.
4. Stop the test and disable diagnostic permission afterward when finished.

These tests exercise their diagnostic path, not every live multiplayer radio/terrain combination. They do not prove another player heard the transmission. No test was run merely by opening this wiki page.

Read-only local setup report after initialization:

```sqf
hint format ["Fieldlink debug logging: %1 | Voice enabled: %2 | Debug tests allowed: %3",
    missionNamespace getVariable ["fieldlink_main_rptDebug", false],
    missionNamespace getVariable ["fieldlink_voice_enabled", false],
    missionNamespace getVariable ["fieldlink_voice_allowDebug", false]
];
```

For an explicitly selected client test action, the existing entry points are:

```sqf
call fieldlink_fnc_voice_debugToggle;
// Alternative private radio test, invoke separately:
// call fieldlink_fnc_radios_debugToggle;
```

Run locally as a player; the functions retain connection, server permission and communication-policy checks. Do not call them automatically at mission start or in a loop. The normal keybinds are the preferred test controls.

## Report an issue with evidence

Include the loaded versions, server type, mission/map, relevant mods, exact reproduction steps, expected versus observed behavior, affected roles/equipment, and whether both transmission directions fail. Record the time and attach relevant client/server RPT excerpts after reproducing with debug enabled. Remove credentials, private server addresses and unrelated player details before sharing publicly.

For saves, preserve the original encrypted file and backup privately; do not publish personal save files. For UI issues, include a real in-game screenshot, resolution/UI scale and selected theme/provider. Label browser previews separately. Report at [Fieldlink issues](https://github.com/Badger-190/fieldlink/issues).

## Verification

Checked against **0.1.0.236**, revision `86ce4d3`. This is a source-grounded diagnostic workflow, not evidence that each failure or mod combination has been reproduced or fixed.

Sources: [RPT option](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/main/functions/fnc_preInit.sqf), [voice/debug settings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_preInit.sqf), [speaker-test gate](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_debugToggle.sqf), [radio-test gate](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_debugToggle.sqf), [storage failure behavior](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/main/functions/fnc_storageNamespace.sqf), and [native components](https://github.com/Badger-190/fieldlink/blob/86ce4d3/README.md).
