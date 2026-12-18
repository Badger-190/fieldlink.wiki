# Welcome to the Fieldlink Wiki

**Fieldlink is an independent Arma 3 communications mod that brings voice, radios, command tools, and electronic warfare into the same battlefield.**

Talk to nearby players, coordinate over short-range and long-range radios, communicate with vehicle crews, and build shared plans through the Fieldlink tablet. Mission makers can add communications infrastructure, jamming, hacking objectives, rescue equipment, and EMP devices to their scenarios.

Fieldlink provides its own native voice transport and audio playback. It does not require TeamSpeak or a TeamSpeak plugin.

[Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3854082067) | [Source code](https://github.com/Badger-190/fieldlink) | [Report an issue](https://github.com/Badger-190/fieldlink/issues) | [Full change history](https://github.com/Badger-190/fieldlink/blob/Dev/docs/Changelog/Full-Change-History.md)

## Start here

- [Getting Started](Getting-Started): install Fieldlink, configure audio, and make your first radio call.
- [Server Setup](Server-Setup): install the server package, configure networking, and verify player connections.
- [Radios and Channels](Radios-and-Channels): tune radios, program channels, monitor traffic, and save settings.
- [Vehicle Intercom and Infantry Phone](Vehicle-Intercom-and-Infantry-Phone): use Crew/Passenger networks and the external armored-vehicle handset.
- [Communications Tablet](Communications-Tablet): learn the apps, roles, planning tools, and saved setups.
- [Signal Tool, Jamming and Hacking](Signal-Tool-Jamming-and-Hacking): locate jammer signals, operate jammers, and complete hacking objectives.
- [Rescue Beacons](Rescue-Beacons): deploy, track, and recover vehicle and personal beacons.
- [EMP](EMP): activate devices, configure protection and recovery, and integrate mission scripts.
- [Music Player and Speakers](Music-Player-and-Speakers): set up MP3 playlists, portable and vehicle speakers, personal listening, and custom integrations.
- [Phone](Phone): make calls, manage ringtones and missed calls, play Snake, and configure custom phones.
- [Radio Boosters and Relay Towers](Radio-Boosters-and-Relay-Towers): deploy boosters, use tower networks, and configure custom equipment and mission scripts.
- [Placed Radios and Handsets](Placed-Radios-and-Handsets): operate physical radios, borrow handsets, and program fixed stations.
- [Radio Net Plans and Presets](Radio-Net-Plans-and-Presets): author mission radio plans, import station channels, manage personal presets, and use configuration and scripting examples.
- [Configuration and Scripting](Configuration-and-Scripting): equipment, config attributes, mission setup and supported code examples.
- [OrBat and Squad Management](OrBat-and-Squad-Management): organize companies and squads, assign mission roles and duties, and configure Eden plans with scripting examples.
- [Op Board](Op-Board): draw phased operation plans, share portable files, publish to a side, and use module attributes and code examples.
- [BFT and Map Markers](BFT-and-Map-Markers): track friendlies, create and share markers, draw annotations, and configure visibility with code examples.
- [Orders and Support Requests](Orders-and-Support-Requests): issue player orders, coordinate human support providers, configure duties and settings, and use SQF examples.
- [UAVs and Helmet Cameras](UAVs-and-Helmet-Cameras): connect friendly drones, view squad camera feeds, and configure equipment and branch access with code examples.
- [Messages and Intel Library](Messages-and-Intel-Library): send text and position snapshots, recover and read intel, and configure mission records and recordings with code examples.
- [Squad Medical and MASCAL Alerts](Squad-Medical-and-MASCAL): read patient information, send casualty alerts, and configure medic access with code examples.
- [Attachments and Engineers](Attachments-and-Engineers): attach Mechanized crews, assign Engineer duties, advertise services, and use authorized scripting examples.
- [Logistics and Resupply](Logistics-and-Resupply): request and deliver ground/air resupply, configure Logistics slots, and use scripting examples.
- [Flight and Squadron Management](Flight-and-Squadron-Management): organize pilots and flights, manage templates and aircraft labels, and configure Air roles with code examples.
- [Armor Crew and Platoon Management](Armor-Crew-and-Platoon-Management): assign crews, link platoons, manage types and templates, and configure Armor roles with code examples.
- [Command Overview and Announcements](Command-Overview-and-Announcements): inspect formations, send announcements, track acknowledgments, and configure command roles with code examples.
- [Tablet Settings and Saved Profiles](Tablet-Settings-and-Saved-Profiles): customize shortcuts, map and audio preferences, save named setups, and understand restoration and storage with code examples.
- [Custom Themes and Device Layouts](Custom-Themes-and-Device-Layouts): select appearances and layouts, bind custom equipment, and author theme/provider addons with config and code examples.
- [Custom Equipment](Custom-Equipment): create custom radio families and devices, configure ranges and deployed objects, and preserve equipment identity with code examples.

## Additional guides

- [Voice and Audio Settings](Voice-and-Audio-Settings): configure microphones, playback, speaking levels and unconscious communication.
- [Zeus Hearing](Zeus-Hearing): choose camera and selected-unit listening modes and configure curator access.
- [Radio Propagation and Realism Settings](Radio-Propagation-and-Realism-Settings): tune direct-radio and tower reception with documented settings and examples.
- [Controls Reference](Controls-Reference): find default bindings, unbound actions and placement controls.
- [Troubleshooting and Compatibility](Troubleshooting-and-Compatibility): diagnose connection, audio, equipment and tablet problems and collect useful evidence.
- [Mission-Maker Quick Start](Mission-Maker-Quick-Start): build a six-slot mission with equipment, roles, an OrBat and cooperative checks.

## What does Fieldlink do?

### Voice and radio communications

- **Positional voice:** Voice-activated local speech with adjustable speaking levels, microphone and playback settings, environmental obstruction, and configurable AI hearing.
- **Short-range and long-range radios:** Separate primary and additional frequencies, push-to-talk controls, protection codes, volume adjustments, ear routing, and speaker playback.
- **Personal channel programming:** Name and save up to 128 channels per radio family. Monitor selected channels to scan their primary frequencies automatically while your active radio receivers retain priority.
- **Physical radios and shared handsets:** Place radio stations in the world, configure their channels, listen through their speakers, and use supported handsets.
- **Radio propagation:** Choose Realism or distance-based Arcade reception. Realism accounts for terrain, structures, woodland, frequency, and antenna surroundings through a gameplay model. Boosters and relay towers provide additional communications infrastructure.

### Vehicle communications and phones

- **Vehicle intercom:** Supported armored vehicles and aircraft have Crew and Passenger networks, headset controls, and a control for speaking to both networks. Ordinary cars use proximity speech inside the cabin.
- **Infantry phone:** Supported vehicles let an outside player connect to the crew network through a handset.
- **Fieldlink Phone:** Call other equipped players through an in-game directory and dialer, with incoming-call alerts, missed calls, and configurable ringtone or vibration settings.

### Command, coordination, and planning

The **Fieldlink Communications Tablet** brings together friendly-force tracking, shared map markers, messages, an intel library, helmet cameras, and squad and formation management. Available information and tools depend on your side, role, and assignments.

The **OrBat** tools organize companies, platoons, squads, crews, and flights. Mission makers can prepare company rosters from existing Eden groups using the OrBat Manager.

The **Op Board** supports operation plans with map symbols, drawings, and named phases. Its full-map planner is available through Eden, Zeus, and the battlefield commander's tablet. Plans can be saved to portable files and explicitly published to the intended side.

### Electronic warfare and rescue

- **Jamming:** Configurable frequency bands, directional or omnidirectional coverage, and separate Realism and Arcade reception rules.
- **Signal Tool and hacking:** Detect jammers, track rescue signals, and complete configurable hacking minigames against eligible equipment and mission objectives.
- **EMP devices:** Mission makers can configure pulses that interrupt supported electronics and vehicle systems, with adjustable resistance, protection, and recovery rules.
- **Rescue beacons:** Deploy vehicle rescue equipment or carry personal beacons with rescue transmissions and red/infrared SOS strobes.

### Music and customization

Portable speakers and supported vehicle radios play music from a player's local MP3 library. Controls include playlists, shared playback, vehicle aux ownership, and personal volume and mute options.

Addon authors can integrate custom equipment, radio ranges, themes, and supported device interfaces through Fieldlink's configuration and extension points.

## Before you play

- Use **Arma 3 and CBA_A3**, with matching Fieldlink versions on clients and the server.
- The current native audio components target **Windows**. Fieldlink includes an automatically launched audio helper; details and source are in the [repository README](https://github.com/Badger-190/fieldlink/blob/Dev/README.md).
- **ACE is optional.** Supported equipment uses ACE interactions when available and provides non-ACE actions where implemented.
- Server hosts must configure a reachable voice-server address and open the configured UDP ports. Defaults are **9988 for voice** and **9989 for music**.
- Find settings in **Configure Addons** and rebind controls in **Configure > Controls > Configure Addons**, under the relevant Fieldlink categories.

## Current development status

This overview was checked against **0.1.0.236** on **December 18, 2026**. The project handoff records this version as the published multiplayer checkpoint.

The features above have implementations in the current source. Automated checks and packaging have passed for the checkpoint, but full in-game acceptance across multiple clients, dedicated servers, and players joining an ongoing mission is still in progress. Shared-radio use, intercom separation, EMP recovery, and performance remain among the required group checks.

Saved settings and portable plans do not imply full mission persistence. Custom third-party electronics may need explicit integration, and radio propagation is a gameplay approximation rather than a complete electromagnetic simulation.

For version-specific evidence and outstanding checks, see the [development handoff](https://github.com/Badger-190/fieldlink/blob/Dev/docs/Technical/Development-Handoff.md).

