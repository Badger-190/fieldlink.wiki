# Voice and Audio Settings

Fieldlink provides proximity speech, radio voice, intercom and phone audio through its native audio connection. Local speech is voice-activated; radios use their own push-to-talk controls. TeamSpeak and a TeamSpeak plugin are not required.

## Configure your audio

1. Load matching Fieldlink/CBA versions on clients and server. Follow [Server Setup](Server-Setup) for connection requirements.
2. Open **Configure Addons > Fieldlink Client and Server > Client**.
3. Choose **Microphone** and **Playback device**. Changes apply live with a brief pause. Restart Arma to refresh the list after attaching a new device.
4. Keep **Enable local voice** enabled. Speak normally and adjust **Voice activation threshold** so speech activates reliably without constant room-noise pickup.
5. Adjust **Playback volume**, then check with another player nearby and over radio.

Do not use the threshold as a speaker-volume control. Lower thresholds activate the microphone more easily. Check microphone mute separately with **Ctrl+Shift+M**.

## Speaking levels

Use **Ctrl+mouse wheel up/down** to change speaking level. These defaults are rebindable under **Controls > Configure Addons > Fieldlink > Client Settings**.

| Level | Nominal proximity range |
| --- | --- |
| Whispering | 5 m |
| Normal, initial level | 20 m |
| Yelling | 60 m |
| Shouting | 90 m |

These are baseline ranges, not guarantees through structures or vehicle cabins. Speaking level does not retune a radio or change its equipment range. A higher level can expose your actual speech to more nearby players and, when enabled, AI.

Fieldlink also animates supported player mouths while the microphone detects speech on an allowed transmit path. This is randomized Arma lip animation, not phoneme-accurate lip sync. Silent PTT, received audio and game-background mixing do not themselves trigger it. Masks/model support can hide the animation.

## Voice, radio processing and other volumes

| Setting variable | Default / range | Scope and purpose |
| --- | --- | --- |
| `fieldlink_voice_enabled` | true | Client, enable Fieldlink local voice capture/playback |
| `fieldlink_voice_inputDevice` | `"default"` initially | Client microphone selection; use the menu's enumerated IDs |
| `fieldlink_voice_outputDevice` | `"default"` initially | Client playback selection |
| `fieldlink_voice_threshold` | 0.015, 0.001-0.1 | Client microphone activation threshold |
| `fieldlink_voice_gain` | 1, 0-2 | Client playback volume |
| `fieldlink_voice_intercomGain` | 1, 0-2 | Client intercom headset volume |
| `fieldlink_radios_voiceEffects` | true | Client received-radio voice processing |
| `fieldlink_radios_backgroundHiss` | 0.2, 0-1 | Client hiss during received radio traffic, including loudspeakers |

Disabling radio voice processing does not change tuning, range, clicks or connection tones. Setting hiss to zero removes the added hiss but does not remove weak-signal degradation. Radio PRI/ADD trims and ear selection are in [Radios and Channels](Radios-and-Channels); personal music controls are in [Music Player and Speakers](Music-Player-and-Speakers). Tablet alert volumes are separate again.

Proximity speech and physical loudspeakers use positioning, obstruction and cabin muffling. Vehicle profiles and exposed seats matter. Current voice and music code no longer provides the older experimental environmental reflection/reverb system. Do not use historical acoustics design notes as a current setting guide. See [Vehicle Intercom and Infantry Phone](Vehicle-Intercom-and-Infantry-Phone) for vehicle config examples.

## Game-background audio on radio

**Transmit game background audio** can mix actual Arma game sound into your radio transmissions. It captures the Arma process and its children, not the whole desktop. Other mods' audio played inside Arma can therefore be included.

| Variable | Default | Purpose |
| --- | --- | --- |
| `fieldlink_radios_gameBackground` | true | Client capture/mix enable |
| `fieldlink_radios_gameBackgroundLevel` | 0.25, range 0-1 | Client mix level; zero disables added sound |

The capture is used while transmitting; menus and mission music pause capture. Arma effects volume also affects the captured sound. This path does not save recordings to disk.

Keep `fieldlink_x64.dll` and `FieldlinkAudioHost.exe` with the complete mod. The hidden helper launches automatically for audio playback, even when background capture is disabled. It separates Fieldlink playback from captured Arma sound; it needs no manual launch, service installation, extra network port or virtual audio device. Process-loopback capture requires Windows build 20348 or newer. If helper separation fails, the implementation falls back to local playback and disables environmental capture. This does not prove that every audio-device combination works without testing.

## Unconscious communication

Under **Fieldlink Client and Server > Unconsciousness**, the server/mission controls:

| `fieldlink_voice_unconsciousMode` | Behavior |
| --- | --- |
| 0, Realism, default | Proximity medic-call window, then silence/no reception |
| 1, Hear only | Proximity medic-call window, then receive only |
| 2, Arcade | Receive/transmit while unconscious, with communication controls locked |

`fieldlink_voice_medicWindow` defaults to **30 seconds**, range 0-60. In Realism/Hear-only, the window permits proximity shouting, not radio transmission. Zero disables the window. AI reacts to actual speech when enabled, not to an automatic recorded medic call. Death disables communication. The policy recognizes vanilla incapacitation and ACE unconscious state.

**AI can hear local speech** (`fieldlink_voice_aiHearing`, default true) is a separate server setting. It is not permission for AI to read tablet text or react to silent PTT.

## Configuration and code examples

These controls use CBA settings, not a placed Voice module or equipment attribute. Use the in-game Client/Server/Mission settings screens for normal configuration. For repeatable server policy, the existing [CBA userconfig workflow](Server-Setup#optional-file-based-settings) accepts:

```sqf
force force fieldlink_voice_unconsciousMode = 1;
force force fieldlink_voice_medicWindow = 20;
force force fieldlink_voice_aiHearing = true;
```

These lines belong in the server's `userconfig/cba_settings.sqf` with its required `-filePatching` setup, not `server.cfg` or a unit init. They deliberately enforce those policies. Preserve other settings. Personal audio-device IDs should be selected on each client rather than copied from another computer.

An explicit local integration can request one speaking-level step after voice initialization:

```sqf
[1] call fieldlink_fnc_voice_changeLevel;
// Use -1 for one step down. Normal communication policy still applies.
```

For a read-only local diagnostic of selected settings:

```sqf
hint format ["Voice enabled: %1 | Threshold: %2 | Playback: %3",
    missionNamespace getVariable ["fieldlink_voice_enabled", false],
    missionNamespace getVariable ["fieldlink_voice_threshold", 0.015],
    missionNamespace getVariable ["fieldlink_voice_gain", 1]
];
```

This reports configuration, not microphone activity or confirmed network delivery. For actual checks use [Troubleshooting and Compatibility](Troubleshooting-and-Compatibility). Zeus listening is documented separately in [Zeus Hearing](Zeus-Hearing).

## Verification

Checked against **0.1.0.236**, revision `86ce4d3`. Source and documentation checks only; no new listening, AI-reaction, incapacitation or dedicated-server test was performed.

Sources: [voice settings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_preInit.sqf), [radio audio settings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_preInit.sqf), [speaking ranges](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/main/script_macros.hpp), [communication policy](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_communication.sqf), [level action](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_changeLevel.sqf), and [audio helper requirements](https://github.com/Badger-190/fieldlink/blob/86ce4d3/README.md).
