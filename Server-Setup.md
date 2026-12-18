# Server Setup

This guide covers adding Fieldlink to an existing **Windows x64 Arma 3 server**, configuring its voice connection, and checking it with players. For individual player setup, see [Getting Started](Getting-Started).

## Requirements

- Arma 3 x64 dedicated server, or a Windows client hosting a multiplayer mission.
- **CBA_A3** and the complete **Fieldlink** package on the server and all participating clients.
- Matching Fieldlink versions across clients and server.
- Two available UDP ports for Fieldlink, in addition to your existing Arma server ports.

ACE is optional. Fieldlink does not require TeamSpeak, a TeamSpeak plugin, or a separately installed voice-server application. Its native extension runs the voice and music relays inside the Arma server process.

The current package supplies `fieldlink_x64.dll` and Windows native source, with no Linux `.so` counterpart. Use a Windows x64 host for this setup; a native Linux deployment is not supplied by this package.

## 1. Install the complete package

Download [Fieldlink from Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3854082067), item **3854082067**, using your normal server mod-management workflow. Stop the server before replacing its mod files.

Install the complete mod folder. The relevant layout is:

```text
@Fieldlink/
  addons/                  PBO files and matching .bisign files
  keys/                    Public .bikey file
  fieldlink_x64.dll         Native voice and music extension
  FieldlinkAudioHost.exe    Automatic client playback helper
  mod.cpp
```

Other supplied files can remain in place. Copy the included Fieldlink `.bikey` into the server installation's **keys** directory, alongside the keys for your other accepted mods. Build 236 supplies `fieldlink_0.1.0.236.bikey`; use the key delivered with the version you install. Keep each signature beside its matching PBO.

Clients need the audio helper beside the DLL. It launches automatically for playback; a dedicated server does not need you to launch it. The helper is not the voice-server executable and does not need an extra network port. See the [native audio documentation](https://github.com/Badger-190/fieldlink/blob/Dev/README.md).

## 2. Load CBA and Fieldlink

Add both mods to the server's normal **-mod** list. For folders named `@CBA_A3` and `@Fieldlink` beside the server executable, the relevant launch argument is:

```text
"-mod=@CBA_A3;@Fieldlink"
```

Merge these entries into your existing mod list and keep your existing config, profile, mission, and game-port arguments. In a hosting panel, use its ordinary client/server mod list rather than its server-only list. Players also load CBA and Fieldlink.

Use `arma3server_x64.exe` for a dedicated server. The mod-folder names are examples; substitute your actual paths. General launch-parameter reference: [Bohemia's startup parameters](https://community.bistudio.com/wiki/Arma_3_Startup_Parameters).

## 3. Set the advertised address and port

Log into the running server as an administrator. Open **Configure Addons**, choose the **Server** tab, then find **Fieldlink Client and Server > Server**. Use **Overwrite Mission** for connection settings that must remain fixed across missions. CBA documents server settings and their precedence in its [settings guide](https://github.com/CBATeam/CBA_A3/wiki/CBA-Settings-System#server-settings).

| Setting | What to enter |
| --- | --- |
| Voice server address | The server's reachable IPv4 address or a hostname with a DNS A record |
| Voice server UDP port | An available UDP port, **9988** by default |

Enter only the address, such as `voice.example.com`, without `https://`, a path, or `:9988`. Replace the example with your own host. IPv6-only addresses are not supported by the current resolver.

For Internet players, advertise a public address they can reach. For a LAN-only game, use the server's LAN address. The default **127.0.0.1** points each remote player at their own computer and must be changed.

This address is advertised to clients; it does not select the server's network interface. The relay binds to local IPv4 interfaces, and the session response tells joining clients where to connect. A listen-server host receives a loopback address for its own connection, so hearing audio on the host does not prove remote connectivity.

**Restart the mission after changing the address or port.** The server captures these values during mission initialization.

### Optional file-based settings

For repeatable server configuration, put the following in **`userconfig/cba_settings.sqf` beneath the server installation**, replacing the example address:

```sqf
force force fieldlink_voice_host = "voice.example.com";
force force fieldlink_voice_port = 9988;
```

This file method requires the server startup parameter **`-filePatching`**. Double `force` gives these server values precedence over mission and client values. File-defined settings cannot be edited through the in-game menu. Preserve other entries in an existing file. Do not paste this into `server.cfg`. See [CBA userconfig](https://github.com/CBATeam/CBA_A3/wiki/CBA-Settings-System#userconfig).

Restart the server after editing the file, then load a mission. The in-game Server-tab method above does not require this file workflow.

## 4. Allow both UDP ports

| Service | Default | Custom-port rule |
| --- | --- | --- |
| Voice relay | UDP 9988 | The configured voice port |
| Music relay | UDP 9989 | Voice port + 1; voice port 65535 uses music port 65534 |

Allow inbound traffic to both ports in the server firewall and any hosting-provider firewall. If the host is behind a router, forward both external UDP ports to the server's local IPv4 address using the same port numbers. Preserve your normal Arma game, query, and administration ports; Fieldlink's ports are additional.

With multiple Arma instances on one machine, assign each a distinct pair, for example **9988/9989** and **9990/9991**. A successful connection to Arma's game port does not establish that either Fieldlink port is reachable.

If your host does not provide reachable inbound UDP, request suitable port allocation or routing from the provider. Merely changing the advertised address cannot make an unreachable service accessible.

## 5. Start a mission and verify

The relays start during **mission initialization**. Launching the server process without loading a mission is not enough. Basic voice startup does not require a placed Fieldlink module.

1. Start a simple multiplayer mission with two human players using matching packages. For an Internet server, include someone connecting from outside the host's LAN.
2. Check that both clients report **Fieldlink local voice connected**.
3. Test nearby speech in both directions.
4. Give both players Fieldlink radios, match frequencies and codes, and test both directions using [Radios and Channels](Radios-and-Channels).
5. Test MP3 playback through a supported speaker or vehicle radio with a second player listening. This checks the separate music connection.
6. Have a player disconnect and rejoin, then repeat voice and radio checks. Restart the mission and confirm the connection settings still apply.

For a local socket check after the mission starts, run this read-only PowerShell command on the server, substituting your configured ports:

```powershell
Get-NetUDPEndpoint -LocalPort 9988,9989 |
    Select-Object LocalAddress, LocalPort, OwningProcess
```

Check that the owning process is your Arma server. Bound sockets prove only that a process opened the ports. They do not prove firewall traversal, authenticated client connections, or audible playback. TCP port tests do not validate these UDP services.

## Troubleshooting

Enable **Fieldlink Debug > Logging > Enable RPT Debug** in Configure Addons on the server and on affected clients as needed. It defaults off. Enable it before restarting the mission to capture startup diagnostics, then turn it off after collecting the required logs.

| Symptom | Checks |
| --- | --- |
| Fieldlink settings are absent | Confirm CBA and Fieldlink are loaded, then inspect the RPT for addon/config errors. |
| `Fieldlink voice server: OK` appears | Voice startup returned success. Continue with remote-player audio tests; this is not an end-to-end result. |
| `UDP bind failed; port may be in use` | Check both ports for another process or Arma instance. Assign a free pair and restart the mission. |
| `Server hostname could not resolve to IPv4; check DNS and the address` | Correct the hostname or use a reachable IPv4 address. Confirm an A record exists. |
| Host hears audio but remote players do not connect | Check the advertised address, both UDP paths, and router/provider forwarding. The host's loopback session can work independently. |
| Voice works but music does not | Check the next UDP port and any `Fieldlink music relay:` or `Fieldlink music:` error. Also check the source's MP3 library, playback state, and listeners' music settings. |
| Clients report microphone or playback errors | Follow [Getting Started](Getting-Started); these can be local audio-device problems rather than server networking. |
| Session requests fail under custom mission restrictions | Check the mission's remote-execution policy against [Fieldlink's registered functions](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/config.cpp). Do not disable all restrictions as a workaround. |

No Fieldlink debug output while logging is disabled is expected. Engine-generated load/script errors are separate. If the extension cannot load, check the x64 executable, complete matching mod files, and the exact RPT error before changing configuration.

## Updating and validation status

Stop the server, update the complete package and accepted public key, and have clients update together. Do not mix a newer DLL with older PBOs. Preserve your server configuration and any local saved data, then repeat the connection checks after restarting.

Checked against **0.1.0.236**, December 18, 2026. The package, startup code, setting names, and port calculations were inspected for this guide. No live server was configured or tested during this documentation update. Dedicated-server, join-in-progress, and wider multiplayer acceptance remain pending in the [development handoff](https://github.com/Badger-190/fieldlink/blob/Dev/docs/Technical/Development-Handoff.md).

Implementation references: [server settings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_preInit.sqf), [mission startup](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_postInit.sqf), [session advertisement](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_requestSession.sqf), and [native networking](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/native/fieldlink.cc).
