# Music Player and Speakers

BBB (Beats by Badger) plays local MP3 files through portable speakers and built-in vehicle music radios. The source player's computer supplies the audio through Fieldlink's music relay. Listeners do not need matching music files, a tablet or a speaker of their own.

## Set up your music library

1. Put MP3 files in a local folder, for example `C:\FieldlinkMusic`.
2. Open **Configure Addons > Fieldlink Client and Server > BBB Speakers**.
3. Set **BBB music folder** to that absolute folder path.
4. Open a speaker or vehicle music player and use **Refresh Music** after adding files. Wait for scanning to finish.

Only MP3 files are scanned. Use a local drive path, not a web URL, network share, or playlist-service link. Immediate subfolders become named playlists; deeper nested folders and directory links/junctions are skipped.

Example folder layout:

```text
C:\FieldlinkMusic\
    Arrival.mp3
    Convoy\
        Track One.mp3
        Track Two.mp3
    Camp\
        Evening.mp3
```

Loose tracks appear under **Main folder**. **My Music** combines scanned tracks and deduplicates identical file contents. **Playlists** lets you choose a folder playlist. The scanner supports up to **32 playlists** and **4096 scanned tracks**, displayed in pages of 64 with **Back / More**.

Refresh does not replace the current shared queue or restart the song. Select a track and use **Play Selected** when you want to change playback. Changing the configured root folder stops your existing music source.

The absolute folder path and original files stay on the source computer. Track labels and live audio are shared. A dedicated server does not need a copy of the library. See [Server Setup](Server-Setup) if the music relay is disconnected: music normally uses the UDP port immediately after voice, default **9989**.

## Deploy and open a portable speaker

Obtain a **BBB Portable Speaker** inventory item from Arsenal or mission supplies. Seven colors are available: black, gray, pink, blue, purple, red and orange.

On foot, choose **Place on ground: BBB Portable Speaker (...)** or **Attach to rear belt: BBB Portable Speaker (...)**:

- With ACE: **Self Interaction > Equipment > BBB Speaker**.
- Without ACE: use the inventory deployment actions in the scroll menu.

For a ground speaker, approach within **5 metres** and use **Turn on / control BBB speaker**, or ACE's **BBB music controls**. Speakers placed directly in Eden/Zeus work too.

For a belt speaker, use ACE **Open music controls**, or the non-ACE scroll action **Control belt BBB speaker**. A player can have one rear-belt speaker at a time. Another player cannot move or pack a living wearer's speaker.

## Play and manage music

1. Open the controls and select **My Music** or a folder under **Playlists**.
2. Choose a song and click **Play Selected**. Your computer becomes the source for that emitter.
3. Use **Pause / Resume**, **Previous / Next**, the timeline, **Shuffle**, or **Loop** as needed.
4. Close the window to leave music playing. Use **Settings > Turn Off** to stop and clear the source.

Browsing another playlist does not change playback until **Play Selected**. Loop repeats the queue; without Loop, automatic playback stops at the end. Resume after a finished queue restarts its final track.

**Shared Speaker Volume** changes what everyone hears and the exterior range. Sound presets are **Normal**, **Portable Speaker**, **Bass Boost**, **Voice Boost**, and **Treble Boost**. EQ remains positional and subject to distance and obstruction.

### Playlists and local files

- **Create New Playlist** creates a folder under your configured music directory. Use a simple folder name without path characters.
- **Add Currently Playing to Playlist** copies your own source's current song into the selected playlist. It does not download another player's files.
- **Delete Playlist** preserves its songs in the main music folder before removing that playlist. If the folder contains other files/subfolders, the operation refuses and asks you to manage it manually.

These actions change files on your own computer. They do not create a shared server-side music library.

## Who controls playback?

| Emitter | Shared control |
| --- | --- |
| Ground speaker | One nearby controller at a time; opening controls claims an available speaker, and closing releases it |
| Belt speaker | Its living wearer |
| Vehicle with one eligible human occupant | That occupant, regardless of seat |
| Vehicle with multiple eligible human occupants | Driver, or the passenger delegated through Pass Aux |

Eligible vehicle occupants are living, conscious players. A multi-occupant vehicle without a player driver or valid delegation has no shared controller. Shared actions require proximity within 5 metres or occupancy of that vehicle. The **Playback controls** label shows the current controller.

The controller and music source can be different people. A controller can pause, skip or change shared volume without accessing the source's files. **Play Selected** replaces the source with the controller's own selected library. Each client supplies only **one outgoing music source** at a time, so starting another emitter stops that client's previous source.

## Personal volume and mute

Use **Nearby music: personal volume / mute** from the scroll menu, or **ACE Self Interaction > Equipment > Nearby Music**. This opens the nearest playing source within **200 metres** without claiming control. Select another source from **NEARBY MUSIC SOURCES**.

- **Your Volume** and **Mute for Me** affect only your listening to that emitter.
- **Mute This Player's Music** follows the library supplier, even if a different person holds the aux or the source moves to another emitter. It persists by player identity across sessions.
- **Settings > MUTED MUSIC PLAYERS > Unmute Player** removes a saved player mute.
- **Configure Addons > Fieldlink Client and Server > BBB Speakers > Hear music** disables all BBB music for you.
- **Personal music volume** is your overall music limit.

These controls do not stop other players' playback or mute voice. Nearby Music is a listening-only entry, so shared controls remain disabled even when you stand beside the speaker. Use the normal object/vehicle controls to operate shared playback.

## Vehicle music and belt handoffs

Living land vehicles, aircraft and boats provide **Vehicle music radio** to occupants. No portable speaker item is required. With ACE, it is also under **Self Interaction > Equipment > BBB Speaker**.

The driver can choose a living player occupant under **PASS THE AUX** and click **Pass Aux**. Delegation remains tied to that driver and occupant; changing driver invalidates it.

Enclosed vehicles normally play clearly inside and leak muffled music outside. **Play outside: ON** removes the source cabin muffling while retaining environmental obstruction. Open vehicles force outside playback on and disable the toggle. Doors, hatches, windows, damaged glass and turned-out crew can increase leakage.

A playing belt speaker can hand its track to an empty vehicle music source when its owner enters the driver seat. Its track position is preserved. An already occupied music source is not automatically replaced. **Switch to My Belt Music** lets the driver deliberately select their belt source when they hold playback control.

Belt speakers pause their own emitter while riding. Passengers do not automatically replace vehicle music. An untouched automatic handoff can return to the belt when the wearer leaves the vehicle or driver seat. Deliberate shared vehicle changes, such as volume, pause or track changes, keep that music assigned to the vehicle instead of automatically returning it.

## Move, pack and destroy speakers

A ground speaker's player window offers **Attach to Rear Belt** and **Pack Away**. Packing requires inventory space, preserves the speaker item/color, deletes the deployed emitter and stops playback.

For a worn speaker, ACE's BBB Speaker menu provides **Place on ground** and **Pack to inventory**, plus Pause and Turn off. In the current non-ACE UI, the player window hides its ground-only attachment/packing controls once the speaker is worn; the belt scroll action opens playback controls but does not supply a separate ground/pack action. Mission authors can provide the validated action example below.

Deployed speakers can be destroyed and are removed without a speaker explosion or salvage. Vehicle destruction follows the vehicle's own behavior. Built-in vehicle radios cannot be packed. EMP can interrupt music; see [EMP](EMP).

## Range and automatic pauses

At full shared volume, portable speakers have an open-air cutoff of **100 metres**. Built-in vehicle music uses up to **200 metres** with outside playback, or a **50 metre** exterior range before closed-cabin losses. Lower volume reduces range and amplitude. These are limits, not guaranteed hearing distances: obstruction and cabin conditions still matter.

Portable playback auto-pauses when no human is within **150 metres**; vehicle playback uses **250 metres**. AI and headless clients do not keep it awake. Returning players resume automatically paused playback, not manual Pause or Turn Off.

The server permits up to **eight simultaneous music streams**. Additional emitters show **Waiting for a music stream**. The source player can be beyond hearing range, but must stay connected. Disconnecting stops their stream. AI can investigate audible music when Fieldlink AI hearing is enabled; personal mute does not silence the emitter for AI or others.

## Mission equipment and object examples

### Give an inventory speaker

In an **Eden unit Init** field, with sufficient inventory space:

```sqf
if (local this) then {
    this addItem "fieldlink_speaker_item_black";
};
```

For a supply crate's **Init**:

```sqf
if (isServer) then {
    this addItemCargoGlobal ["fieldlink_speaker_item_black", 4];
    this addItemCargoGlobal ["fieldlink_speaker_item_blue", 4];
};
```

| Color | Inventory class (CfgWeapons) | Deployed class (CfgVehicles) |
| --- | --- | --- |
| Black | `fieldlink_speaker_item_black` | `fieldlink_speaker_charge6` |
| Gray | `fieldlink_speaker_item_gray` | `fieldlink_speaker_charge6_gray` |
| Pink | `fieldlink_speaker_item_pink` | `fieldlink_speaker_charge6_pink` |
| Blue | `fieldlink_speaker_item_blue` | `fieldlink_speaker_charge6_blue` |
| Purple | `fieldlink_speaker_item_purple` | `fieldlink_speaker_charge6_purple` |
| Red | `fieldlink_speaker_item_red` | `fieldlink_speaker_charge6_red` |
| Orange | `fieldlink_speaker_item_orange` | `fieldlink_speaker_charge6_orange` |

These are initial equipment examples, not respawn/loadout persistence. Do not use a deployed object classname with `addItem`.

### Spawn a ground or externally mounted prop

Name an Eden marker `speaker_spawn`. In **initServer.sqf**, after the mission objects exist:

```sqf
private _speaker = createVehicle [
    "fieldlink_speaker_charge6", getMarkerPos "speaker_spawn", [], 0, "NONE"
];
_speaker setVectorUp surfaceNormal getPosATL _speaker;
```

Fieldlink discovers deployed subclasses automatically; no manual stream registration is needed. This creates the speaker, not a playing library. A player must supply music through the controls.

For a deliberately attached external prop, use `attachTo` on the server after creating it:

```sqf
// myVehicle is an Eden vehicle name; adjust this model-space offset for its model.
_speaker attachTo [myVehicle, [0, 0, 1]];
```

This is a separate external emitter, not the vehicle's built-in radio. The offset is illustrative and needs visual testing. The current player window does not offer a generic vehicle-mount button; use the built-in vehicle radio for ordinary vehicle music.

## Custom item and speaker config

Create a separate addon with `fieldlink_speaker` and its actual asset dependencies in `CfgPatches.requiredAddons[]`. These config fragments retain the stock model/artwork:

```cpp
class CfgVehicles {
    class fieldlink_speaker_charge6;
    class mytag_speaker: fieldlink_speaker_charge6 {
        displayName = "My Portable Speaker";
        fl_emp_electronic = 1;
    };
};

class CfgWeapons {
    class fieldlink_speaker_item_black;
    class mytag_speaker_item: fieldlink_speaker_item_black {
        displayName = "My Portable Speaker";
        fieldlink_speaker_class = "mytag_speaker";
    };
};
```

`fieldlink_speaker_class` maps the carried item to a deployed class derived from `fieldlink_speaker_charge6`. The normal deployment path remembers the exact item for packing; directly placed props look for an item mapping back to their exact deployed class. Provide that mapping if the prop should be packable.

The stock model has `body` and `details` hidden selections. Replace `hiddenSelectionsTextures[]` with two texture paths when reskinning it. Keep a compatible model/selection layout or adapt your own model accordingly. The inherited inventory item already identifies itself as electronic for EMP; the explicit deployed-object flag above also identifies your custom-named object.

Without ACE, inventory deployment discovers custom items through `fieldlink_speaker_class`. **The stock ACE inventory submenu currently lists only the seven stock item classes.** Custom items need an addon/mission action invoking the same validated deployment request. Deployed custom subclasses inherit the class-based ACE object controls.

### Custom deployment or non-ACE belt actions

These are **player-client** examples after Fieldlink has initialized. They use the existing authenticated request endpoint; the server still checks ownership, inventory, consciousness, distance and control.

```sqf
// The player must carry mytag_speaker_item and be on foot.
[player, objNull, "deployGround", "mytag_speaker_item"]
    remoteExecCall ["fieldlink_fnc_speaker_server", 2];
```

Use `deployBelt` instead of `deployGround` for the rear belt. Run one request per interaction, not both together. For a mission-provided local action to place your worn speaker on the ground:

```sqf
// Add once per local player object; re-add through your respawn framework if needed.
player addAction ["Place belt speaker on ground", {
    params ["_target", "_caller"];
    private _speaker = (attachedObjects _caller select {
        _x isKindOf "fieldlink_speaker_charge6"
    }) param [0, objNull];
    if (!isNull _speaker) then {
        [_caller, _speaker, "ground"]
            remoteExecCall ["fieldlink_fnc_speaker_server", 2];
    };
}];
```

Use `pack` in place of `ground` for packing, with sufficient inventory space. The endpoint deliberately rejects ordinary direct server `call` usage; do not bypass its checks by writing internal source/controller variables. It is a player-action interface, not a server playlist loader.

### Open the music UI from a local script

```sqf
// mySpeaker is a named deployed speaker; does not grant playback control.
["open", mySpeaker] call fieldlink_fnc_speaker_ui;

// Alternative: personal listening to the nearest playing source.
["nearby"] call fieldlink_fnc_speaker_ui;
```

Run the desired alternative, not both. For a vehicle, use `["open", vehicle player] call fieldlink_fnc_speaker_ui;` while aboard. No tablet item is required. Custom UI addons can register the **Music** screen through the [UI provider mechanism](Configuration-and-Scripting#custom-device-layouts-and-appearance); this changes presentation, not file access or controller permissions.

## Vehicle cabin config attributes

Music uses Fieldlink's [vehicle acoustic profile](Vehicle-Intercom-and-Infantry-Phone#mission-maker-and-addon-author-examples). For enclosed vehicles, it discovers recognizable door, hatch and window animations/sources automatically. Custom models can provide explicit arrays **inside their CfgVehicles class**:

```cpp
fieldlink_speaker_cabinAnimations[] = {
    {"door_left", 0, 1, 1},
    {"window_right", 0, 1, 0.65}
};
fieldlink_speaker_cabinSources[] = {};
```

Each row is `{name, closedPhase, fullyOpenPhase, acousticWeight}`. Replace the example names with your model's actual animation names. Use `fieldlink_speaker_cabinSources[]` for AnimationSources names with the same row format. An explicitly empty array disables automatic discovery for that array; an absent property enables discovery. Reversed phase ranges are supported.

Weight is 0 to 1: a fully open door at weight 1 can remove source cabin loss, while a window at 0.65 reduces it partially. The largest opening wins rather than summing every door. Destroyed door/glass/window hitpoints and turned-out crew also contribute.

For a scripted opening override, put this in the **vehicle's Eden Init**:

```sqf
if (isServer) then {
    this setVariable ["fieldlink_speaker_cabinOpening", 0.5, true];
};
```

Use 0 for closed, 1 for fully open, or -1 to return to automatic sampling. This is an acoustic override; it does not animate doors or repair glass. It is relevant to enclosed built-in music with outside playback off. Declare `fieldlink_speaker` when shipping these mappings in an addon.

## Troubleshooting

| Problem | Check |
| --- | --- |
| No tracks | Set an absolute local folder, use MP3 files, keep playlists one folder deep, then Refresh Music and wait |
| Tracks added but current queue unchanged | Refresh updates the library; use Play Selected to start a new selection |
| Music relay disconnected | Matching Fieldlink package/native helper and server music UDP port; see Server Setup |
| Shared controls disabled | Check controller/driver/aux ownership; Nearby Music intentionally grants listening controls only |
| Only you cannot hear music | Hear music, personal master, emitter mute/volume, saved source-player mute, distance and obstruction |
| Paused while riding | Belt emitter pauses in vehicles; use the vehicle radio or driver handoff |
| Waiting for a music stream | Eight streams are already active |
| Music stopped after starting another speaker | One outgoing source per client |
| Pack Away fails | Need inventory space and a matching item class; another living wearer's speaker cannot be taken |
| Custom inventory item missing under ACE | Add a custom deployment action; stock ACE inventory entries enumerate stock colors |
| EMP outage | Follow [EMP recovery](EMP#recovery-arcade-and-realism) |

## Version and verification

Checked against Fieldlink **0.1.0.236**, source `86ce4d3`. This wiki update includes source, link and diff checks, not new runtime tests. Dedicated/JIP playback, seat handoffs, custom ACE actions, attachment positions, destruction, and subjective acoustics still need in-game verification.

Source references:

- [Classes and item mapping](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/speaker/config.cpp) and [settings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/speaker/functions/fnc_preInit.sqf)
- [Player UI](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/speaker/player.html) and [UI operations](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/speaker/functions/fnc_ui.sqf)
- [Server requests](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/speaker/functions/fnc_server.sqf), [ACE actions](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/speaker/functions/fnc_ace.sqf), and [discovery/playback tick](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/speaker/functions/fnc_tick.sqf)
- [Controller policy](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/speaker/functions/fnc_controlPolicy.sqf), [seat handoffs](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/speaker/functions/fnc_seats.sqf), and [playback limits](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/speaker/functions/fnc_playbackPolicy.sqf)
- [Local library and playlists](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/speaker/native/music_source.hpp)
- [Cabin mappings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/speaker/functions/fnc_cabinOpening.sqf) and [opening calculation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/speaker/functions/fnc_openingLevel.sqf)
