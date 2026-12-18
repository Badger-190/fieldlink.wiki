# Phone

The **Fieldlink Phone** provides a live player directory, five-digit dialing, private voice calls, missed-call callbacks, ringtone settings, and Snake. It uses Fieldlink's voice connection and requires no TeamSpeak or external phone service.

This handheld item is separate from the [vehicle infantry phone](Vehicle-Intercom-and-Infantry-Phone), which connects an outside player to an armored vehicle's intercom.

## Get and open a phone

1. Obtain **Fieldlink Phone** from Arsenal or mission supplies and keep it in your inventory.
2. Press **Ctrl + Shift + P** to open it.
3. Rebind **Open Fieldlink phone** under **Configure > Controls > Configure Addons > Fieldlink > Phone** if needed.

You must be alive, able to communicate, and carrying a working Phone-capable item. Close another dialog first if the phone will not open. EMP-disabled phones are unavailable. No radio item, tablet login, frequency or channel code is required.

The top of the idle phone displays your assigned number. You can drag the handset by its top area to reposition the panel.

## Make a call

### Use the directory

1. Open **Calls** on the home screen.
2. Select the intended player. Selecting a directory row calls that player; the physical Up/Down controls and Call/Open buttons also work.
3. Wait for them to answer. The screen shows the call state and other player's name.

The directory lists living players carrying a working phone. It is not restricted to your side. Being listed does not guarantee availability: the recipient may already be in a call or unable to communicate.

### Dial a number

Enter the full **five-digit number**, including leading zeros, with the handset keypad. Press **Call** or **#** to dial. **\*** clears the entered number. An unknown number produces an unavailable-number message.

Numbers are assigned automatically by the server and associated with player identity for that mission. They are not telephone numbers for external services and should not be treated as permanent numbers across mission restarts. Carrying several phones does not give you several lines.

## Answer, speak and hang up

An incoming call produces a notification and the selected ringtone or vibration. Open your phone and press **Call** or **Open/Answer** while it is ringing. Press **End** to decline or hang up.

Once connected, **speak normally using Fieldlink's voice activation**. There is no separate phone push-to-talk key. Your microphone device, activation threshold and microphone mute still apply. The default **Toggle microphone mute** binding is **Ctrl + Shift + M**, configurable under Fieldlink's voice controls.

Closing the phone window does **not** hang up. You can close it and continue the call, then reopen it and press End. Closing the UI stops sound previews and pauses Snake, not the active call.

Call audio is routed to the paired participant, but your ordinary proximity speech still operates. Nearby people may hear your spoken side of the conversation. A private call is not a silent replacement for proximity voice.

### Call timing and failures

- The recipient starts ringing about **2 seconds** after dialing.
- They must answer before approximately **14.94 seconds** from dialing.
- An unanswered call records a missed call and the caller hears an unreachable tone before returning to idle, around **18.79 seconds** from dialing.
- Busy or unavailable recipients produce the unreachable sequence immediately.

Only one call can involve a player at a time. Death, incapacitation, disconnect, loss of all working phone items, or other communication ineligibility ends the pairing. The client also rejects stale call state after about three seconds without server updates.

Current phone routing does not use SR/LR frequencies, radio range, relay-tower paths or radio-jammer attenuation. Distance and radio jamming are not phone coverage controls in this implementation. An [EMP](EMP) can disable the phone item, and a broken native voice connection can prevent conversation even when the UI is visible.

## Missed calls

Open **Missed calls** to see names and numbers of unanswered/declined calls that reached the ringing phase. Select an entry to call back. The server resolves the stored caller identity to their current player object, so an old player-object reference is not reused.

History is capped at **20 entries per player** for the mission. It does not persist across mission restarts. A callback can fail if the caller has left, is busy, no longer has a working phone, or cannot communicate.

## Ringtones, vibration and saved settings

Open **Settings** to choose one of **three ringtones** and **two vibration sounds**. Use the preview button beside each choice, and **Stop preview** to stop a long preview. Preview playback is local and does not place a call.

Use the on-screen **- / VOL / +** controls to select ringtone levels **1 through 5**. Lowering it below level 1 selects **Vibrate**. Click **Save settings** to retain your choices and volume in local saved preferences.

| Setting | Behavior |
| --- | --- |
| Ringtone levels 1 to 5 | Nearby players can hear ringing, with a configured maximum distance of 10 metres per level |
| Vibrate | Private to the receiving player; does not produce the audible ringing AI response |
| Default preferences | Ringtone 1, vibration 1, volume level 3 |

The volume buttons control **ringing mode/level**, not a separate call-audio gain. Use Fieldlink's normal audio setup for the microphone and playback device.

Audible ringing can reveal the carrier to nearby hostile AI, checked at most every four seconds within 8 metres per volume level. This is a modest knowledge update, not a new movement controller. Ringing stops on answer, cancellation, timeout or loss of valid call state; moving out of a listener's range also stops that listener's ring emitter.

## Play Snake

Open **Snake** from the home screen. Default controls are **Arrow keys** to turn and **Space** to pause/resume. Rebind the **Snake** controls in the same Fieldlink Phone addon-control category.

Eat food to gain points and grow. Hitting a wall or your body ends the game; you cannot reverse directly into yourself. Speed increases as your score grows. Use **Call** on the Snake page to restart, or **Open** to pause/resume. An incoming call pauses the game, and Back/closing the phone also pauses it. Your high score is saved locally.

## Mission-maker equipment setup

There is no phone network module, SIM item, tower-placement requirement or phone-number Eden attribute to configure. Give the item to players and run Fieldlink normally on clients and server.

In an **Eden unit Init** field, with inventory space available:

```sqf
if (local this) then {
    this addItem "fieldlink_phone";
};
```

For a shared supply crate's **Init**:

```sqf
if (isServer) then {
    this addItemCargoGlobal ["fieldlink_phone", 12];
};
```

These initialize equipment, not respawn or persistent loadouts. Integrate the item into your mission's loadout/respawn framework separately. Calls are between player units; giving a phone to AI does not make AI answer it.

## Custom phone config attributes

Create a separate addon rather than editing Fieldlink. This minimal stock-artwork example defines a custom Phone item:

```cpp
class CfgPatches {
    class mytag_phone_addon {
        name = "My Phone Equipment";
        requiredVersion = 2.20;
        requiredAddons[] = {"fieldlink_main", "fieldlink_phone"};
        units[] = {};
        weapons[] = {"mytag_phone"};
    };
};

class CfgWeapons {
    class fieldlink_phone;
    class mytag_phone: fieldlink_phone {
        displayName = "My Field Phone";
        descriptionShort = "Fieldlink calls and Snake.";
    };
};
```

Package this with a proper PBO prefix and load the addon on all clients and the server. Declare any additional model/texture dependencies you use. See [Configuration and Scripting](Configuration-and-Scripting#build-a-separate-equipment-addon).

| Property | Use |
| --- | --- |
| `fieldlink_deviceType = "Phone";` | Capability marker, already inherited from `fieldlink_phone` |
| `fieldlink_uiProvider = "mytag_phone_ui";` | Optional binding to a registered UI provider |
| `displayName`, `descriptionShort`, `model`, `picture` | Standard item presentation properties |
| `fl_emp_resistance`, `fl_emp_recovery_type`, `fl_emp_recovery_time` | Optional [EMP protection/recovery attributes](EMP#protection-attributes-and-config) |

Phone items do **not** need the 256 numbered identities used by custom radio families. The resolver checks carried and assigned items and excludes EMP-disabled equipment. A custom item automatically uses a valid bound provider when selected. Missing/invalid explicit providers fall back to stock.

### Register a custom phone layout

This **config-root fragment** binds the Phone screen to a layout callback:

```cpp
class CfgFieldlinkUIProviders {
    class mytag_phone_ui {
        apiVersion = 1;
        displayName = "My Phone Layout";
        class Phone {
            layoutFunction = "mytag_fnc_phoneLayout";
        };
    };
};
```

Add `fieldlink_uiProvider = "mytag_phone_ui";` inside your custom item class, and register/implement `mytag_fnc_phoneLayout` through CfgFunctions. The callback receives `[_display, "Phone", []]`. This registry fragment is not a complete layout implementation: preserve live controls and handlers, support repeated refreshes, and clean up resources you create.

The Phone screen also supports a replacement browser `document`, or the native renderer's `renderer = "native";` and `nativeFunction` lifecycle. Use the [complete provider example](https://github.com/Badger-190/fieldlink/blob/86ce4d3/examples/ui_provider/config.cpp) and [UI integration guide](Configuration-and-Scripting#custom-device-layouts-and-appearance) as a starting point. Layouts do not change call permissions or expose other players' local data.

Ringtones are selected from the current built-in catalog. There is no generic per-item ringtone path, custom phone number, radio frequency or range property in the current phone config. Use the phone's Settings for player ringtone preferences rather than inventing unsupported class fields.

## Local scripting examples

Run these on the **intended player's client**, after the player and Fieldlink have initialized. They use the existing UI/request functions and retain server validation. They are not a server API for forcing two players into a call.

### Open a carried phone

```sqf
// Use any available working Phone item.
[] call fieldlink_fnc_phone_open;

// Alternative: prefer this carried custom item.
["mytag_phone"] call fieldlink_fnc_phone_open;
```

Run the desired alternative, not both. Opening does not grant the item or bypass communication checks. If the preferred item is unavailable, the resolver can select another working carried phone. The opener returns false when opening is blocked.

### Check for a usable phone

```sqf
private _phoneClass = [player, "Phone"] call fieldlink_fnc_main_deviceItem;
private _hasWorkingPhone = _phoneClass != "";
```

This tests equipment availability, including EMP state. It does not prove that the native voice connection is online, that the player can communicate, or that a particular recipient is free.

### Request, answer and end a call

For a mission-defined contact action, name the intended **playable unit** `contact_1` in Eden. From the calling player's local script:

```sqf
if (!isNull contact_1 && {isPlayer contact_1}) then {
    ["call", netId contact_1] call fieldlink_fnc_phone_request;
};
```

The target argument is the player's current **network object ID**, not the five-digit displayed number or their Steam UID. The recipient must still answer. Normal phone possession, communication, busy-state and request-ownership checks apply.

On the **receiving player's client**, while actually ringing:

```sqf
["accept"] call fieldlink_fnc_phone_request;
```

On either participant's client, to decline/end:

```sqf
["end"] call fieldlink_fnc_phone_request;
```

Use these for explicit player interactions, not loops that repeatedly dial or auto-answer. The normal phone UI is the preferred player flow. Do not mutate the server's number/call maps or call the server dispatcher directly to bypass its checks.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Phone will not open | Carry a working Phone item; close other dialogs; check life/consciousness, keybind and EMP state |
| Nobody listed | Other players need a working phone; AI and disconnected players are not contacts |
| Number unavailable | Enter all five digits including leading zeros; use the current mission directory |
| Contact listed but unreachable | Busy, incapacitated or otherwise ineligible; directory presence is not an availability guarantee |
| Ringing but no audible sound | Volume may be set to Vibrate; inspect Settings and save your preference |
| Connected but cannot speak/hear | Check Fieldlink voice connection, microphone/output device, activation threshold and microphone mute |
| Call continues after closing UI | Expected; reopen and press End |
| Radio jammer does not block the call | Current phone audio does not use radio-jammer attenuation |
| Saved missed calls disappeared | History is mission-local, capped at 20 entries |
| Custom layout does not appear | Check item provider binding, registry/function setup and addon loading; invalid providers fall back to stock |

## Version and verification

Checked against Fieldlink **0.1.0.236**, source `86ce4d3`. This page was checked against current code and validated for wiki links/formatting. No new in-game tests were run. Dedicated/JIP calling, ringtone audibility, AI response, device loss, EMP recovery, custom layouts and input behavior still need runtime acceptance.

Source references:

- [Item config](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/phone/config.cpp), [initialization/keybinds](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/phone/functions/fnc_init.sqf), and [item resolver](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/main/functions/fnc_deviceItem.sqf)
- [Controls](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/phone/functions/fnc_action.sqf), [UI opener](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/phone/functions/fnc_open.sqf), and [request wrapper](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/phone/functions/fnc_request.sqf)
- [Server requests](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/phone/functions/fnc_server.sqf), [directory/call lifecycle](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/phone/functions/fnc_serverTick.sqf), and [missed calls](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/phone/functions/fnc_missed.sqf)
- [Ringtone playback](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/phone/functions/fnc_audio.sqf), [AI hearing](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/phone/functions/fnc_soundSync.sqf), and [preferences](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/phone/functions/fnc_prefs.sqf)
- [Native voice routing](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/native/fieldlink.cc) and [Snake rules](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/phone/functions/fnc_step.sqf)
