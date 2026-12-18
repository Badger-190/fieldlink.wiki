# Vehicle Intercom and Infantry Phone

Fieldlink's vehicle intercom lets occupants talk over Crew and Passenger networks. The infantry phone lets one player outside a supported armored vehicle join its Crew network.

Both use Fieldlink voice. Start with [Getting Started](Getting-Started) if your microphone or connection is not configured. This guide covers the vehicle's external infantry phone, not the separate inventory **Fieldlink Phone** used to dial other players.

## Which vehicles support them?

| Feature | Default eligibility |
| --- | --- |
| Vehicle intercom | Vehicles classified by Fieldlink as armor or aircraft, including its open-aircraft profile |
| Infantry phone | Land vehicles classified by Fieldlink as armor, normally tanks and wheeled APCs |
| Ordinary cars and trucks | Proximity speech; no dedicated intercom or infantry phone by default |

Eligibility follows the vehicle's configuration and Fieldlink acoustic profile, not its appearance or display name. Modded vehicles can inherit supported classifications or use explicit overrides. An aircraft can have intercom without having an infantry phone.

You do not need a carried radio, tablet, or inventory phone to use these features. Players still need a working Fieldlink voice connection. ACE is optional; interaction methods are described below.

## Using the vehicle intercom

1. Enter a supported vehicle. Your headset normally connects automatically.
2. Speak normally. Fieldlink uses your microphone's voice activation to send speech to your seat's network.
3. Hold **Ctrl + Shift + Space** while speaking when you need to address both Crew and Passengers.
4. Release it to return to normal network transmission.

There is **no separate ordinary-intercom push-to-talk key**. Your radio PRI/ADD bindings remain radio controls, not the normal intercom control.

### Seat networks

| Position | Normal intercom network |
| --- | --- |
| Driver, commander, gunner, and ordinary turret crew | Crew |
| Cargo passengers and passenger firing seats | Passengers |
| Connected outside infantry-phone user | Crew |

Seat classification comes from the engine's crew information. Moving seats updates your network automatically; there is no manual Crew/Passenger selector.

**Talk to crew and passengers** changes the audience for your transmission while held. It does not switch your listening network. For example, a passenger can address the crew with that control, but the crew must use it for a reply intended to reach the Passenger network.

### Connect or disconnect your headset

With ACE, use the **occupied vehicle's interaction menu**:

- **Disconnect headset** stops your intercom connection.
- **Connect headset** reconnects it.
- **Intercom: volume up / volume down** adjusts your personal listening level.

These vehicle controls are on the occupied vehicle, rather than the old ACE self-action location. Without ACE, use the corresponding scroll-menu actions.

Entering a different vehicle or respawning restores the automatic connected state. Changing seats within the same vehicle updates network membership without being a manual reconnect action. Disconnecting applies to your own headset, not everyone in the vehicle.

### Volume and bindings

Set **Configure Addons > Fieldlink Client and Server > Client > Intercom volume** to adjust headset playback from **0% to 200%**, with **100%** as the default. This setting does not change radio or proximity volume. The volume actions change it in ten-percentage-point steps.

Rebind controls under **Configure > Controls > Configure Addons > Fieldlink / Client Settings**:

| Action | Default |
| --- | --- |
| Intercom: talk to crew and passengers | Ctrl + Shift + Space, hold while speaking |
| Intercom: connect / disconnect headset | Unbound |
| Intercom: volume up | Unbound |
| Intercom: volume down | Unbound |

The combined-network control is implemented through ordinary interface screens. Arsenal, focus loss, and closing the relevant display clear a held transmission request. Microphone mute and the mission's communication/incapacitation policy still apply.

### Proximity speech still exists

Intercom networks do not make a vehicle soundproof. Nearby occupants may still hear physical speech across networks or with their headset disconnected, subject to distance and vehicle acoustics.

Disconnecting a headset therefore does not guarantee silence. Likewise, hearing a nearby passenger does not by itself establish that Passenger intercom traffic is being routed into Crew.

## Using the infantry phone

### Pick up

1. Approach a supported armored land vehicle **on foot**. You and the vehicle must be alive, and you must be conscious.
2. Move within **3 metres of the vehicle's bounds**.
3. With ACE, use the vehicle's **Main Actions > Pick up infantry phone**. Without ACE, use **Pick up infantry phone** in the scroll menu.
4. Speak normally to the connected Crew network. Crew members can reply through their ordinary intercom speech.

Only **one player per vehicle** can hold the infantry phone at a time. If someone already holds it, the pickup action is unavailable. No inventory handset item or radio-frequency setup is required.

Pickup reach is measured from the vehicle's bounding box, not from a fixed rear-right interaction point. The visible cable is attached to a detected rear hull surface and follows the holder's left hand. Its appearance is separate from the distance check.

### Talk to crew or passengers

The phone user joins **Crew**. Ordinary Passenger intercom chatter is not included in that connection.

- Speak normally to Crew.
- Hold **Ctrl + Shift + Space** while speaking to address both connected networks.
- A passenger replying to the phone user must use their combined-network control to reach Crew.

The phone user remains physically outside. Their local voice can still be heard by nearby people outside the vehicle; using the phone does not turn that speech into ordinary proximity speech inside the cabin.

Your **Intercom volume** setting also controls handset listening. With ACE, the occupied-vehicle headset actions are not an outside handset menu; use the CBA setting or assign the intercom volume/headset shortcuts if you need those controls while outside.

### Move and hang up

Stay within **10 metres of the vehicle's bounds** while connected. The server ends the connection when the holder goes out of range, enters a vehicle, becomes incapacitated/unconscious, dies, disconnects, or otherwise loses eligibility. Vehicle destruction or deletion also ends it.

To release it deliberately:

- **ACE:** Self Interaction > **Hang up infantry phone**.
- **Without ACE:** Scroll menu > **Hang up infantry phone**.

Hanging up frees the phone for another player and removes its cable. **Disconnect headset** only changes intercom participation; it is not a replacement for **Hang up infantry phone** and does not release the phone reservation.

Cable creation is part of connection setup. If Fieldlink cannot find a suitable hull surface or create the rope, it cancels the connection. Do not use cable length or appearance as a substitute for the 10-metre eligibility limit.

## A quick group check

Use a supported APC with one crew member, one passenger, and one player outside:

1. Confirm each player has working Fieldlink voice.
2. Have the crew member and passenger test normal speech, then hold/release the combined-network control. Remember that physical proximity speech may also be audible.
3. Have the outside player pick up the infantry phone and exchange normal speech with Crew.
4. Test combined-network calls and replies between the passenger and phone user.
5. Adjust personal intercom volume, disconnect/reconnect a headset, then hang up the phone and let someone else pick it up.
6. Check seat changes, the phone's range limit, reconnecting, and joining an ongoing mission on your actual server.

This is a suggested acceptance check, not a claim that those tests have already passed on your mission or vehicle mod.

## Troubleshooting

| Problem | Check |
| --- | --- |
| No intercom actions | Confirm the vehicle has an eligible Fieldlink profile. With ACE, look on the occupied vehicle, not Self Interaction. |
| Crew and passenger cannot exchange normal headset speech | They are on separate networks. Use the combined-network control for transmissions that should reach both. |
| The phone user cannot hear passenger replies | The phone listens to Crew. The passenger needs to address both networks. |
| Headset is silent | Check connection state, personal intercom volume, microphone mute, voice connection, communication policy, and EMP faults. |
| Pickup action is missing | Check armor classification, being on foot and conscious, the 3-metre reach, and whether another player holds the phone. |
| Pickup does nothing on a particular vehicle | Hull-surface detection or rope creation may have failed. Check diagnostics and test a known supported vehicle. |
| The phone disconnects while moving | Stay within 10 metres of the vehicle's bounds and check whether the holder or vehicle lost eligibility. |
| Nearby speech remains audible after headset disconnect | Ordinary proximity speech is separate from the headset connection. |

Radio jamming and intercom are separate systems. EMP can disable a vehicle's intercom independently of other vehicle faults, according to mission settings. An available action or visible cable does not prove its audio path is currently usable.

For diagnosis, enable **Fieldlink Debug > Logging > Enable RPT Debug** on the relevant machines. It defaults off. Record the vehicle classname, Fieldlink version, seat, ACE/non-ACE interaction path, and reproduction steps. Server diagnostics include intercom state changes and infantry-phone hull/rope creation failures.

## Mission-maker and addon-author examples

### Override a vehicle's communication profile

Fieldlink normally detects the vehicle type. For a custom vehicle that is classified incorrectly, put this in the **vehicle's Eden Init field**:

```sqf
if (isServer) then {
    this setVariable ["fieldlink_voice_vehicleMode", 2, true];
};
```

This sets the armored profile and broadcasts the override. Use the value appropriate to the vehicle:

| Value | Profile | Communication behavior |
| --- | --- | --- |
| 0 | Open | No armored/aircraft intercom |
| 1 | Ordinary car cabin | Ordinary cabin acoustics, no armored/aircraft intercom |
| 2 | Armored cabin | Intercom; external infantry phone on LandVehicle objects |
| 3 | Aircraft cabin | Intercom |
| 4 | Open aircraft | Intercom with exposed acoustics |

This changes the **acoustic profile as well as communication availability**. It is not a standalone phone toggle. It does not change the vehicle's inheritance or add a physical handset model. Normal access, distance and seat rules still apply.

### Set the default in an addon

Inside your actual vehicle's **CfgVehicles class**, use:

```cpp
fieldlink_voice_vehicleMode = 2;
```

Declare `fieldlink_voice` in that addon's `requiredAddons[]` along with its real vehicle dependencies. A valid object-variable override takes precedence over the config value. Without an explicit profile, `fieldlink_voice_openAircraft = 1;` selects the open-aircraft detection path. For an exposed turret seat in an ordinary car profile, `fieldlink_voice_openSeat = 1;` belongs in the relevant turret config class. These exposure properties affect acoustics, not new communication networks.

No inventory item or extra module is needed for the vehicle's built-in intercom/infantry phone. Do not substitute the handheld `fieldlink_phone`, which is a separate device. See the [profile resolver](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_vehicleProfile.sqf) and [integration conventions](Configuration-and-Scripting).

## Version and verification

Checked against **0.1.0.236**, December 18, 2026. Current controls, profile rules, server eligibility, and cleanup paths were inspected. No Arma session was run for this documentation update. Dedicated/JIP behavior, modded seat classifications, ACE action placement, audible network separation, and cable appearance/locality still require runtime acceptance.

Source references: [intercom system documentation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/docs/Systems/Vehicle-Intercom.md), [headset actions](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_intercomClient.sqf), [network membership](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_intercomProfile.sqf), [phone actions](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_infantryPhoneClient.sqf), [phone eligibility](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_infantryPhoneEligible.sqf), and [phone connection lifecycle](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/voice/functions/fnc_infantryPhoneServer.sqf).
