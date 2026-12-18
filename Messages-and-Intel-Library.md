# Messages and Intel Library

**Messages** sends text and optional position snapshots to friendly tablet users. **Intel Library** displays unlocked Fieldlink communication intel and supported diary records already available to your player. Both apps are available to normal logged-in tablet roles.

## Send and read messages

1. Carry a Fieldlink Communications Tablet, log in, and open **Messages**.
2. Select a **Conversation / recipient**: an individual player, a squad, or **Side network**.
3. Write a message, up to **500 characters**. Empty or whitespace-only messages are rejected.
4. Optionally select **Attach my position**, then press **Send**.
5. Read replies in the conversation. Incoming messages contribute to the unread badge; position attachments can be located on BFT through the offered action.

The recipient directory contains connected same-side players carrying an available tablet. Recipients do not need the screen open or a command role. A squad destination means the actual Arma group, not an entire OrBat platoon/company. Any eligible sender can use Side network; it is not Commander-only.

The server resolves recipients **when the message is sent**. A player joining the side/group afterward does not receive old traffic merely by joining. Your own sent copy is retained alongside recipient copies. Each mailbox keeps the newest **100 messages**, keyed by player UID and side, for the running mission. Reconnect can recover that history; mission restart clears it.

An attached position is the sender's server-derived location at send time, not live tracking or an arbitrary map point. Text messages are separate from radio tuning/protection codes. There are no file, photo, audio or Intel Library attachments in the message payload. New sends have a one-second cooldown.

## Read the Intel Library

1. Open **Intel Library**.
2. Select an entry to read it. Use **Refresh** to discover newly available records and **Previous / Next** for lists longer than 50 entries per page.
3. Entries marked **[Audio]** offer **Play recording**.
4. Use **Stop audio** to stop playback. Leaving the app alone does not necessarily stop it.

Two sources populate this list:

| Source | Access |
| --- | --- |
| Fieldlink Communication Intel | Unlocked for the player's exact side through hacking, a configured event, or an explicit server award |
| Supported local diary intel | Records already present on that player under recognized Intel diary subjects |

Unlocking Fieldlink intel grants it to the whole exact side, not automatically to allied sides. Current mission synchronization includes respawns and late joiners. The original finder can receive immediate playback of attached audio; later history delivery does not repeatedly autoplay it.

Diary import does not upload local text or grant it to other players. Recognized subjects include identifiers `intel` and `BIS_fnc_initIntelObject`, and subjects whose display label matches **Intel** or its localized engine label. Ordinary Briefing/Diary entries are not all imported indiscriminately.

The library presents readable text: `<br/>` becomes a line break and other formatting tags are stripped. It does not execute diary links or embed arbitrary media. A supported diary entry can offer **Open diary** for its original subject. No collected intel is a valid empty state, not necessarily a broken app.

## Set up Communication Intel in Eden

### Directly hackable intel object

1. Place a suitable prop, such as a laptop, and a **Fieldlink > Communication Intel** module.
2. Set **Intel title**, **Intel contents**, and optional **Audio recording**.
3. Synchronize the module directly to the prop, accept its attributes and save the mission.
4. During play, use the Signal Tool's hacking workflow on that configured source. Success unlocks the record for the hacker's side.

Choose a dedicated prop. Physical intel registration disables its simulation, locks inventory, removes object actions and blocks supported ACE dragging/carrying/cargo handling. It remains in the world. Do not apply this setup to a vehicle or object whose normal interaction you need to retain.

Personnel, triggers, ordinary logic objects and objects already serving as jammers or tower hacking targets are not suitable physical intel targets. See [Signal Tool, Jamming and Hacking](Signal-Tool-Jamming-and-Hacking) for the player hacking controls.

### Award intel from a hacking event

Connect the configured source to **Hacking Event**, then connect that event to **Communication Intel**. The intel module can serve as a reward without turning a separate prop into a hack target.

Select the event you intend to watch. Events with a responsible player can award the record to that player's side. Timer/Zeus events without an actor do not supply a side automatically. See the [event setup guide](Signal-Tool-Jamming-and-Hacking#intel-rewards-and-event-outputs).

## Author intel in Zeus

Use **Attach Communication Intel** on an eligible object editable by your curator. Enter the title and contents, choose mission audio or leave it text-only, then **Save Intel**.

**Record Transmission** records up to 30 seconds from your Fieldlink microphone. Fieldlink voice must be connected and the microphone available. Stop recording, wait for **Recording ready**, then **Save Intel** to attach it. Recording/upload in progress prevents saving. Editing an existing recording offers a keep-existing option.

The authoring session is server-checked and expires after five minutes; reopen it if necessary. Attaching intel does not instantly unlock it for all players. The physical source still follows its recovery/award workflow.

Zeus recordings are runtime mission data, not automatically exported into mission files. Package audio files with the mission when you need reusable authored recordings.

## Audio setup and config attributes

| Attribute/class | Eden identifier | Runtime variable/default |
| --- | --- | --- |
| Communication Intel module | `fieldlink_communicationIntelModule` | Eden class |
| Intel title | `fieldlink_intel_Title` | `Title`, `"Communication Intel"` |
| Intel contents | `fieldlink_intel_Contents` | `Contents`, `""` |
| Audio recording | `fieldlink_intel_Audio` | `Audio`, `""` |
| Attach Communication Intel | `fieldlink_intelZeus` | Zeus module class |

Titles are stored up to **120 characters**, contents up to **12,000**. Use `<br/>` for paragraph breaks. These are module-owned attributes, not additional CBA options. There is no dedicated Messages configuration module or setting to enlarge mailbox limits.

Mission audio supports **OGG, WAV and WSS**. Paths must be mission-relative, up to 240 characters, without a leading slash, parent traversal, drive prefix or URL. An accepted path is not proof that the file exists or decodes correctly.

Eden scans mission audio files. The selector also saves a file catalogue for multiplayer Zeus; reopen the selector after adding files and save the mission. Discovery additionally reads `FieldlinkIntelAudioFiles[]` and file paths from mission `CfgSounds`. Selecting a recording uses its file path, not a CfgSounds class name.

Internally, the Audio attribute is a serialized pair `[selectedFile, fileCatalogue]`. For example:

```sqf
str ["audio\briefing.ogg", ["audio\briefing.ogg", "audio\intercept.ogg"]]
```

Use the selector for ordinary authoring. A bare filename in the raw `Audio` variable does not match this stored module format. The runtime registration API below uses a different audio descriptor.

## Code examples

### Give a player a tablet

In the unit's Eden init field:

```sqf
this addItem "fieldlink_tablet";
```

Allow inventory space. This supplies initial equipment, not a respawn system or automatic login role.

### Send a message from an explicit player action

Run locally as a living, logged-in tablet user after Fieldlink initializes:

```sqf
private _message = [
    "side", "", "Assembly complete. Position attached.", true, "assembly-message-1"
];
if ([_message] call fieldlink_fnc_tablet_mailValidate) then {
    ["mailSend", _message] call fieldlink_fnc_tablet_request;
};
```

The format is `[scope, target, text, attachPosition, retryToken]`. Scope is `"player"`, `"squad"` or `"side"`. Player targets use player UIDs; squad targets use the engine group string supplied by the current message directory. Side ignores the target string.

The validator returns a boolean and does not send anything. The dispatcher checks the sender and resolves recipients. Reuse the token for retries of that same intended message; choose a new token for a new message. Only the newest 100 sender tokens are retained, so this is not indefinite deduplication. Do not run the example in a repeating loop. Verify the sent copy/result in Messages rather than treating the local function return as delivery proof.

### Add local diary intel

Place this in **initPlayerLocal.sqf**, so each intended client creates its own record:

```sqf
player createDiarySubject ["intel", "Intel"];
player createDiaryRecord ["intel", [
    "Recovered note",
    "The convoy uses the eastern road.<br/>Check the marked crossing."
]];
```

This example gives every client running that file the entry. Add your mission's side/objective condition before creation if access should be restricted. Refresh Intel Library afterward. For repeatable triggers or respawn scripts, add an explicit guard to avoid duplicate diary records. This is local diary content, not a Fieldlink side-unlock or automatic audio attachment.

### Supply a mission audio catalogue

In **description.ext**, with the actual files included in the mission:

```cpp
FieldlinkIntelAudioFiles[] = {
    "audio\briefing.ogg",
    "audio\intercept.ogg"
};
```

This makes the paths discoverable; it does not create records, select a file for a module, or unlock intel. Reopen the Audio recording selector and save the mission after changing the catalogue.

### Register and award a dedicated intel prop

Name a dedicated prop `intelLaptop`. Run this **once on the server after Fieldlink initializes**, for example from a server-only mission event:

```sqf
if (isServer && {!isNil "intelLaptop"} && {!isNull intelLaptop}) then {
    private _registered = [
        intelLaptop,
        "Recovered transmission",
        "The relay location has been confirmed.<br/>Review the recording.",
        false,
        ["file", "audio\intercept.ogg"]
    ] call fieldlink_fnc_jamming_intelRegister;
    if (_registered) then {
        [intelLaptop, west] call fieldlink_fnc_jamming_intelAward;
    };
};
```

This deliberately unlocks the record for BLUFOR immediately. Omit the award call when players should recover it by hacking instead. Use `[]` instead of the file descriptor for text-only intel. The file must exist in the mission.

`intelRegister` takes `[object, title, body, rewardOnly, audio]` and returns a boolean. With `false`, it converts the prop into stationary protected intel, including the interaction restrictions described above. The `true` form supports reward registration and the Communication Intel logic, not a general-purpose flag for arbitrary logic objects.

`intelAward` takes `[object, side, optionalFinder]` and returns a boolean. It requires an already registered record. Valid sides are `west`, `east`, `independent` and `civilian`. Re-awarding the same side succeeds without repeating the initial award. Passing an eligible player finder allows the initial audio playback behavior; omitting it, as above, leaves manual playback in the library. These helpers are server mission APIs, not client authority overrides.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Recipient missing | Connected same-side player with an available tablet; refresh/reopen directory |
| Player missed earlier squad/side messages | Delivery uses membership/equipment at send time, not later membership |
| Old messages missing | Mailboxes retain 100 messages per player/side in this mission |
| Attached position is outdated | It is a send-time snapshot |
| Intel Library empty | Record awarded to exact side, or supported local Intel subject present |
| Diary briefing not imported | Generic briefing subjects are not all recognized Intel subjects |
| Audio absent from selector | Mission file path, extension, catalogue, then reopen selector and save |
| Audio entry exists but is silent | File included and playable; Zeus recordings also need connected Fieldlink voice playback |
| Audio continues after leaving app | Use Stop audio explicitly |
| Prop lost interactions or movement | Physical intel conversion intentionally locks and immobilizes it; use a dedicated prop |
| Event awarded nothing | Check source/event links and whether the event had a responsible player/side |
| Zeus recording cannot save | Finish recording/upload or reopen an expired authoring session |
| Intel missing after mission restart | Runtime awards and Zeus recordings are mission-scoped; retain authored modules/files in the mission |

## Version and verification

Checked against **0.1.0.236**, revision `86ce4d3`. Source, examples, links and formatting were reviewed. No new in-game test was run. Message delivery/reconnect, localized diary discovery, physical-prop protection, audio playback/recording and dedicated/JIP award behavior remain runtime checks.

Source references:

- [Message handling](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_mail.sqf) and [payload validation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_mailValidate.sqf)
- [Intel visibility](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_intelData.sqf), [local diary integration](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_intelLocal.sqf), and [recognized subjects](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_intelSubjects.sqf)
- [Module attributes](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/jamming/config.cpp), [registration](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/jamming/functions/fnc_intelRegister.sqf), [award API](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/jamming/functions/fnc_intelAward.sqf), and [physical protection](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/jamming/functions/fnc_intelProtect.sqf)
- [Audio discovery](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/jamming/functions/fnc_intelFiles.sqf), [module audio format](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/jamming/functions/fnc_intelModuleAudio.sqf), [recording/playback](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/jamming/functions/fnc_intelAudio.sqf), and [Zeus editor](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/jamming/functions/fnc_intelEditor.sqf)
