# Controls Reference

These are Fieldlink **0.1.0.236 defaults**, not guaranteed current bindings on your computer. Open **Configure > Controls > Configure Addons**, choose the relevant **Fieldlink** subgroup, and rebind conflicts there. Existing CBA bindings take precedence over defaults after updates.

## Voice and intercom

Subgroup: **Client Settings**.

| Action | Default |
| --- | --- |
| Increase speaking volume | Ctrl + mouse wheel up |
| Decrease speaking volume | Ctrl + mouse wheel down |
| Toggle microphone mute | Ctrl + Shift + M |
| Intercom: talk to crew and passengers | Hold Ctrl + Shift + Space |
| Intercom: connect / disconnect headset | Unbound |
| Intercom: volume up / down | Unbound |
| Start/stop debug speaker test | Ctrl + Shift + F9 |

Local speech is voice-activated. Speaking-volume controls change the proximity level, not output-device gain. Intercom all-call is held, not latched. Diagnostic capture requires the host/server's **Allow debug speaker tests**, default off. See [Voice and Audio Settings](Voice-and-Audio-Settings) and [Vehicle Intercom and Infantry Phone](Vehicle-Intercom-and-Infantry-Phone).

## Radios

Subgroup: **Radios**.

| Action | Default |
| --- | --- |
| Open short-range radio | Ctrl + P |
| Open long-range radio | Alt + P |
| SR primary transmit | Hold Caps Lock |
| SR additional transmit | Hold Ctrl + Caps Lock |
| LR primary transmit | Hold Alt + Caps Lock |
| LR additional transmit | Hold Ctrl + Alt + Caps Lock |
| Toggle SR primary protection code | Ctrl + Numpad 1 |
| Toggle SR additional protection code | Ctrl + Numpad 2 |
| Toggle LR primary protection code | Ctrl + Numpad 3 |
| Toggle LR additional protection code | Ctrl + Numpad 4 |
| SR next / previous channel | Alt + Right / Left |
| LR next / previous channel | Ctrl + Alt + Right / Left |
| SR select channel 1-10 | Alt + top-row 1-9, 0 |
| LR select channel 1-10 | Ctrl + Alt + top-row 1-9, 0 |
| Start/stop private radio test, last PRI/ADD selection | Ctrl + Shift + F10 |

Channel shortcuts use top-row digits, while protection toggles use the numeric keypad. Direct selection covers channels 1-10; use the Programmer for the full personal list. Channel quick actions are blocked while a dialog is open. Radio PTT has its own interface handling and remains supported through ordinary tablet/ACE treatment dialogs, but is blocked in vanilla and ACE Arsenal.

For **each SR/LR PRI/ADD receiver**, these actions are registered but **unbound** by default: Volume up, Volume down, Cycle both/left/right ear, and Toggle priority listening. Assign them only if desired. There is no separate Scan toggle binding in this build: **Monitor** on channel rows controls scanning automatically.

See [Radios and Channels](Radios-and-Channels), [Radio Net Plans and Presets](Radio-Net-Plans-and-Presets), and [Placed Radios and Handsets](Placed-Radios-and-Handsets). Equipment, mute, unconscious policy and handset ownership can still prevent transmission despite a correct key.

## Tablet, phone and Signal Tool

| Subgroup | Action | Default |
| --- | --- | --- |
| Tablet | Open communications tablet | Ctrl + Shift + T |
| Tablet | Rotate selected map marker | Hold Left Ctrl and drag |
| Tablet | Resize Op Board marker | Hold Left Alt and drag |
| Phone | Open Fieldlink phone | Ctrl + Shift + P |
| Phone | Snake up/down/left/right | Arrow keys |
| Phone | Snake pause/resume | Space |
| Jamming | Open / move Signal Tool | Ctrl + Shift + G |

Map modifiers act in the relevant marker tool. Snake bindings are interpreted by its game screen. Tablet **F1-F6** choices are app assignments configured in tablet Settings; those physical/interface buttons are not six new global keyboard shortcuts registered by this table. See [Tablet Settings and Saved Profiles](Tablet-Settings-and-Saved-Profiles).

## Placement controls

Boosters, rescue beacons and movable jammers each register their own placement actions. Shared defaults work in the active placement workflow:

| Action | Default |
| --- | --- |
| Confirm placement | Ctrl + Enter |
| Cancel placement/movement | Ctrl + Backspace |
| Rotate left | Ctrl + Left |
| Rotate right | Ctrl + Right |

Booster actions are under **Radios**, beacon actions under **Rescue Beacons**, and jammer movement under **Jamming**. Rebinding one does not automatically rebind the other two.

Deploy, pack, attach, phone-handset, speaker, EMP and other context actions use their device screens or ACE/scroll interactions where implemented. They do not all have global hotkeys. Zeus Hearing uses its CBA option and normal Arma Zeus controls, not a new Fieldlink camera key.

## Mission setup and code examples

There is no Eden module or equipment attribute that establishes another player's personal CBA bindings. Use the Controls UI, preserve player choices, and avoid a mission KeyDown handler that bypasses the registered input paths.

For a local scripted interaction, existing device-open functions provide explicit entry points after initialization:

```sqf
[] call fieldlink_fnc_tablet_open;
// Alternatives, invoke separately:
// [] call fieldlink_fnc_phone_open;
// [] call fieldlink_fnc_jamming_open;
```

These call the normal equipment-gated screens; they are not replacement global keybind definitions. Companion addons adding new actions should expose their own CBA controls and call the validated device interfaces. Do not edit the user's saved bindings to make a script work.

## Troubleshooting

If an action fails, check the current CBA binding, modifier combination and subgroup, then equipment eligibility and current UI context. Close Arsenal before radio tests. Avoid testing channel selection while a dialog is open. Check Ctrl/Alt/Shift collisions with Arma and other mods before changing several controls at once.

## Verification

Checked against current key registration source at **0.1.0.236**, revision `86ce4d3`. No new keyboard-layout, native-input or conflict test was performed.

Sources: [voice/intercom bindings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_postInit.sqf), [radio/PTT/booster bindings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_init.sqf), [channel quick controls](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_channelKeys.sqf), [SR open](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/short_range/functions/fnc_init.sqf), [LR open](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/long_range/functions/fnc_init.sqf), [tablet open](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_init.sqf), [marker modifiers](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_preInit.sqf), [phone](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/phone/functions/fnc_init.sqf), [jamming/Signal Tool](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/jamming/functions/fnc_init.sqf), and [beacons](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/beacon/functions/fnc_init.sqf).
