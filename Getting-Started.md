# Getting Started

This guide takes you from loading Fieldlink to making a basic radio call with another player.

## 1. Load the required mods

Load **CBA_A3** and [Fieldlink](https://steamcommunity.com/sharedfiles/filedetails/?id=3854082067) in the Arma 3 Launcher. Clients and the server should use matching Fieldlink versions.

The current native audio components target Windows. TeamSpeak and a TeamSpeak plugin are not required. ACE is optional; it adds interactions where supported.

Keep the complete Fieldlink package together, including `fieldlink_x64.dll` and `FieldlinkAudioHost.exe`. The audio helper launches automatically when playback initializes. You do not need to launch it manually, install a service, or set up a virtual audio device.

## 2. Configure your microphone and playback

Open **Configure Addons > Fieldlink Client and Server > Client**.

1. Select your **Microphone** and **Playback device**.
2. Keep **Enable local voice** enabled.
3. Adjust **Voice activation threshold** for your microphone. Lower values activate it more easily.
4. Adjust **Playback volume** to a comfortable level.

Local speech is voice-activated. Radio transmission uses separate push-to-talk controls. If you attach a new audio device while Arma is open, restart Arma to refresh the device lists.

These default controls are rebindable through **Configure > Controls > Configure Addons**, under the Fieldlink categories:

| Action | Default control |
| --- | --- |
| Increase speaking level | Ctrl + mouse wheel up |
| Decrease speaking level | Ctrl + mouse wheel down |
| Toggle microphone mute | Ctrl + Shift + M |
| Open short-range radio | Ctrl + P |
| Open long-range radio | Alt + P |
| Transmit on short-range PRI | Caps Lock |
| Transmit on short-range ADD | Ctrl + Caps Lock |
| Transmit on long-range PRI | Alt + Caps Lock |
| Transmit on long-range ADD | Ctrl + Alt + Caps Lock |

Your saved CBA bindings take precedence over these defaults. Check for conflicts with other mods.

## 3. Make your first radio call

1. Have two players obtain a **Fieldlink 152** from the mission's equipment supply or Arsenal.
2. Close Arsenal and wait for radio assignment to finish. If Fieldlink says it is assigning the radio, try opening it again after a moment.
3. Open the short-range radio with **Ctrl + P**. Select **SHOW PROGRAMMER** if its channel panel is hidden.
4. Edit a personal channel on each player's radio. Give it a name such as `Squad`, set PRI to `100.0` and ADD to `100.1`, and leave both protection codes blank for this first check.
5. Save the channel edit, then use **Swap** on that row to select its frequencies. Editing alone does not retune the radio.
6. Outside Arsenal, hold **Caps Lock**, speak, and release it. Ask the other player to confirm reception, then test the return call.

These example frequencies are valid for the 152. Follow your unit's channel plan during an operation. Once the basic call works, see [Radios and Channels](Radios-and-Channels) for monitoring, codes, additional receivers, and saved settings.

The transmit indicator reports local state. **READY** or **TRANSMITTING** does not prove another player received your call.

## If you host the mission

For installation, persistent configuration, and verification steps, see [Server Setup](Server-Setup).

In **Configure Addons > Fieldlink Client and Server > Server**, configure:

- **Voice server address:** A hostname or IPv4 address reachable by joining players. Enter only the address, without `https://` or a port. The default `127.0.0.1` is loopback and is not a usable advertised address for remote players.
- **Voice server UDP port:** Defaults to **9988**. Music normally uses the next port, **9989** with the defaults. Allow both UDP ports through the host firewall and forward them to the server when your network requires port forwarding.

Address and voice-port changes require a mission restart. If selecting voice port 65535, music uses 65534 instead of the next port. Joining players normally use the server's advertised connection settings.

The audio helper uses local shared memory and needs no additional network port. Native Windows components are supplied; this guide does not establish Linux server compatibility.

## If you cannot hear someone

Check the microphone selection, mute state, playback device, and local voice setting first. Then confirm that both players have usable radios, matching frequencies and protection settings, and audible radio volume with suitable ear routing.

Test without active jamming or EMP faults and with a clear, short radio path. Terrain, buildings, vehicles, propagation settings, and equipment range can affect reception. Hosts should also check the advertised address, UDP ports, and matching client/server packages.

For diagnostic logs, enable **Configure Addons > Fieldlink Debug > Logging > Enable RPT Debug** on the affected client and, when investigating server behavior, on the server. It defaults off and controls Fieldlink-authored diagnostics. Include the Fieldlink version, reproduction steps, and relevant logs in an [issue report](https://github.com/Badger-190/fieldlink/issues).

## Game-background audio

**Transmit game background audio** is enabled by default in the Client settings. It can mix Arma's game audio into radio transmissions. It captures the Arma process and its child processes, not the whole desktop, and does not save recordings to disk. Other mods' audio played inside Arma can be included.

This capture feature requires Windows build 20348 or newer. Ordinary voice can remain available when capture is unsupported or disabled. See the [native audio README](https://github.com/Badger-190/fieldlink/blob/Dev/README.md) for details.

## Version and verification

Checked against build **0.1.0.236**, December 18, 2026. Instructions were verified against configuration and implementation; this documentation update did not perform an in-game test. Dedicated-server, multi-client, and join-in-progress acceptance remains in progress.

Implementation references: [voice settings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_preInit.sqf), [voice controls](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_postInit.sqf), [radio controls](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_init.sqf), and [development handoff](https://github.com/Badger-190/fieldlink/blob/Dev/docs/Technical/Development-Handoff.md).
