# Signal Tool, Jamming and Hacking

The **Fieldlink Signal Tool** locates active jammer signals, opens hacking challenges, and tracks eligible rescue beacons. Jammers affect radio reception; hacking lets players gain access to configured equipment or recover mission intel.

## Open and use the Signal Tool

1. Carry **Fieldlink Signal Tool** (`fieldlink_signal_detector`) from your mission's equipment supply or Arsenal.
2. Press **Ctrl + Shift + G**. Rebind **Open / move Signal Tool** under **Configure > Controls > Configure Addons > Fieldlink / Jamming**.
3. Select **Jammer Detector**, **Hacking**, or **Rescue Beacons** from Home.

Drag the upper part of the tool to reposition it. **SIZE** switches between large and compact views. **PIN** leaves a non-interactive display on screen while you return to gameplay. Press the open control again to interact with it. **CLOSE** removes the tool display; leaving an active hacking attempt cancels it.

You need a usable tool and permission to use communication controls under the mission's current player-state rules. Close another active dialog before opening it. EMP can disable the device.

## Jammer Detector

Open **Jammer Detector** and look for **SIGNAL DETECTED**. The display provides a bearing, direction arrow, and strength bar for the strongest qualifying jammer signal at your position.

1. Turn until the arrow points up, then move in that direction.
2. Watch the bearing and strength as you approach.
3. **Jammer Nearby** indicates the selected jammer is within approximately 50 metres. It does not mean you are close enough to hack it yet.
4. Close in on the actual equipment, then use **Hacking** if its controls are locked to you.

The arrow follows your character's facing. The detector chooses one signal, so it may switch targets when overlapping jammers change which one is strongest.

**The detector is a tracking aid, not an exact radio-interference meter.** Its scan uses jammer operation, warm-up, distance, and directional coverage. It does not reproduce the receiver's Realism shielding calculation or filter the result to your currently tuned radio frequency. A detected jammer may therefore be targeting a different band. **NO SIGNAL** does not prove that no jammer exists elsewhere on the map.

## Operate a jammer

### Access the controls

Approach an available **Fieldlink Jammer** or a vehicle configured as a jammer. Use the normal scroll-menu action **Open jammer**, within roughly four metres of its bounds. These jammer actions remain scroll actions even with ACE loaded.

Access depends on the object's configuration:

- A plain, unconfigured jammer starts unclaimed. The first valid operation claims it for that player's side; friendly access then follows that ownership.
- A mission-configured jammer can permit a selected side and its allies.
- **No friendly side** locks the controls for ordinary players until they hack it.
- Hacking grants temporary access to the individual hacker, not permanent ownership for their whole side.

Opening the equipment and initiating jamming are separate actions. Wait for its opening animation before starting.

### Configure and start

1. Choose **MODE: OMNI** or **MODE: DIRECTIONAL**.
2. Select the frequency band, or enter **FROM** and **TO** manually.
3. Set the range. For Directional mode, select the compass bearing.
4. Review the nominal coverage preview.
5. Press **INITIATE JAMMING** and allow the **30-second warm-up** to build to full operation.

| Control | Available values |
| --- | --- |
| FULL band | 30.0 to 512.0 MHz |
| LONG band | 30.0 to 99.9 MHz |
| SHORT band | 100.0 to 512.0 MHz |
| Manual band | Ordered limits within 30.0 to 512.0, in 0.1 MHz steps |
| Omni range | 0.5 to 10 km |
| Directional range | 0.5 to 20 km |

The range/coverage display is nominal. Real reception also depends on warm-up, the server's jamming mode and strength, and, in Realism, the environment and incoming signal quality.

Press **STOP** before changing settings. Restarting begins another warm-up. **CLOSE SCREEN** only closes the control panel; it does not stop the jammer. Use **STOP** or the world action **Close jammer (stop jamming)** when you intend to shut it down.

**Friendly access does not mean friendly immunity.** Matching-band friendly radios can be affected too. Coordinate frequency bands with your own group.

### Move or transport a portable jammer

Use **Move jammer** while on foot to enter placement mode. Movement closes and stops the portable unit.

| Placement action | Default control |
| --- | --- |
| Confirm | Ctrl + Enter |
| Cancel | Ctrl + Backspace |
| Rotate left / right | Ctrl + Left / Right |

These controls are rebindable under Fieldlink / Jamming. Use the placement preview to find a valid location, confirm, then reopen and restart the jammer when ready.

For vehicle transport, close the portable jammer and use **Load jammer into nearby vehicle**. The current cargo system accepts an eligible stationary Car, Air, or Ship vehicle within seven metres with an empty jammer slot. Each carries one jammer through this system. Use **Unload jammer** near the stopped carrier on clear, dry ground; access permissions still apply.

A portable jammer stored, attached, or carried as vehicle cargo does not continue broadcasting. A vehicle explicitly configured as a jammer is a separate mission setup, not the same as carrying a packed unit.

## How radio jamming behaves

Server/mission settings are under **Configure Addons > Fieldlink Jamming > Reception**:

| Mode | Behavior |
| --- | --- |
| Realism, default | Evaluates interference at the receiving antenna, including environmental shielding and incoming signal quality. Multiple jammers contribute to a bounded total. |
| Arcade | Uses receiver distance and directional coverage with a softer outer edge. Terrain shielding is not evaluated; the strongest overlapping jammer wins. |

**Jamming strength** ranges from 0 to 2 and defaults to 1. Zero disables radio interference without removing jammer objects or hacking. This setting is independent of the radio propagation mode.

The **receiver** must be affected. A radio path crossing a jammer's footprint does not alone make the transmission fail. Tower links and physical radio receivers follow the receiving-antenna rule too.

Jamming targets radio reception, not ordinary proximity speech, music, intercom, phone calls, or tablet communications. It is also separate from EMP equipment outages. See [Radios and Channels](Radios-and-Channels) for ordinary tuning and reception checks.

## Start a hacking attempt

1. Carry the Signal Tool and approach an eligible target **on foot**.
2. Get within **five metres of its bounds**, open the tool, and select **Hacking**.
3. Choose the relevant nearby **Jammer**, **Tower**, or **Intel item**, then press **SELECT TARGET**.
4. Press **BEGIN HACK** and wait through the preparation countdown.
5. Complete the displayed minigame before the timer expires.

The server randomly selects from the enabled games. The default challenge limit is **15 seconds**, with a **5-second retry delay** after failure or cancellation. Mission settings can change both.

Stay nearby and on foot with the tool available. Closing/backing out of an attempt, switching apps, leaving range, entering a vehicle, losing the tool, becoming unable to use it, or a relevant target-state change can cancel the attempt. Expiry is a failure. Cancellation is a separate mission event, not an additional failure.

### The five minigames

| Game | How to complete it |
| --- | --- |
| Circuit routing | Click tiles to rotate them and connect the input to every marked output. Dual-output puzzles require both connections. |
| Signal tuning | Adjust FREQUENCY and BANDWIDTH to maximize their feedback bars. Keep both within tolerance for 1.2 seconds. |
| Sequence capture | Watch the numbered pads flash, then repeat the sequence in order. Wait for playback to finish before entering it. |
| Packet routing | Watch the incoming packet's destination. Click its router to select A, B, or C before the packet reaches it. |
| Timing locks | Press LOCK while the moving bar is in the green zone. Repeat until the required lock count is reached. |

Sequence, packet, and timing games display **Mistakes left**. By default, the first mistake fails the attempt; the server can allow up to three mistakes. Timeout still fails regardless of the remaining allowance.

## What success does

### Jammer access

Success offers **OPEN JAMMER CONTROLS**. Open the controls and press **STOP** if your objective is to stop the interference, or change its configuration as needed.

**Completing the hack alone does not stop the jammer.** Access is per player and remains local to that target. Moving beyond five metres, dying, or losing communication-control eligibility revokes the unlock. Normal operating actions still require their closer interaction reach.

### Relay-tower sabotage or restoration

Only towers designated as player-hackable by the mission appear as hacking targets. A successful shutdown disables that tower's relay for everyone; other valid relay routes can continue working.

Timed shutdowns recover after the configured delay. An opposing, non-allied side can complete a restoration hack early. The sabotaging side and its allies cannot undo their own sabotage through that restoration action.

A **Disable for rest of mission** configuration prevents both timed recovery and player restoration. Zeus or server scripts can override it. Timer recovery does not resurrect a destroyed tower.

### Communication intel

Successfully hacking a configured intel object unlocks its record for the hacker's exact side, not automatically for allies. Read it under **Communication Intel** in the map diary or through the [tablet's Intel Library](Communications-Tablet#intel-library). Available recordings use the intel playback controls.

Unlocks are retained for the current mission, including eligible late joiners, and do not disappear merely because the source object is removed. Repeated awards do not duplicate the record. A mission restart resets those unlocks.

## Rescue Beacons app

For deployment, recovery, and side-identity rules, see [Rescue Beacons](Rescue-Beacons).

Open **Rescue Beacons** to view eligible active rescue signals. Select a beacon on the interactive map to follow its arrow, bearing, and distance. Reopen a pinned tool to change selection or navigate the map.

Visibility depends on the mission's side/alliance and detection-range settings. The defaults are whole-map detection and own-side/allied visibility, configured under **Fieldlink Radios > Rescue Beacons**. This app tracks deployed signals; it does not deploy a beacon by itself.

## Mission-maker setup

### Jammers in Eden

1. Place a **Fieldlink Jammer**, or choose a supported vehicle to act as a jammer.
2. Place **Fieldlink > Configure Jammer** and synchronize it to that object.
3. Set Friendly access, mode, range, bearing, band, and Automatic activation.
4. Optionally synchronize triggers. With automatic activation enabled, an active linked trigger starts it; without linked triggers it starts automatically. When none of the linked triggers is active, the automatic controller stops it.

Use one configuration module per jammer. Zeus can use **Place / Configure Jammer** to create a jammer or configure a suitable editable target.

### Hackable relay towers

Place **Fieldlink > Hackable Relay Tower** within **100 metres** of the intended eligible tower. It binds the nearest discovered living tower, including eligible terrain towers. Set a recovery time from **5 to 120 minutes**, default **10**, or choose **Disable for rest of mission**.

Unmarked towers can still relay normally, but cannot be player-hacked. Zeus's **Tower Toggle** can toggle a registered nearby tower independently of its player-hackable designation and clears an old recovery deadline.

### Intel rewards and event outputs

For an Eden reward, connect the source to **Hacking Event**, then connect that event to **Communication Intel** and/or an output trigger:

```text
Configure Jammer -> Hacking Event -> Communication Intel
Hackable Relay Tower -> Hacking Event -> output trigger
```

The Configure Jammer module must also be synchronized to its jammer. Select the event to watch: success, failure, cancellation, tower disabled, or tower restored. Actor-driven events can award intel to the responsible player's side; timer/Zeus events without a responsible player do not supply a side-specific award.

Hacking Event takes ownership of a linked trigger's condition, activation selector, and timeout. It preserves activation/deactivation code and repeat behavior. Use a dedicated output trigger rather than expecting an existing area condition to remain an extra requirement.

Zeus can instead use **Attach Communication Intel** on an eligible editable object to make directly recoverable intel. Ordinary objects are not automatically hackable just because they look like electronics.

### Puzzle settings

**Configure Addons > Fieldlink Hacking > Puzzles** controls game availability, time limits, retry delay, difficulty, and mistake allowances. Values are captured for a new attempt. Disabling every minigame prevents hacking rather than granting access. Give longer sequences or packet challenges enough time to finish.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Tool will not open | Carry a usable Signal Tool, close other dialogs, check the binding, player state, and EMP faults. |
| Detector says NO SIGNAL | The jammer may be off, outside nominal detection coverage, facing away, transported, or still warming up. |
| Signal detected but my radio works | Check the jammer's band, server strength, receiver location, shielding, and received signal quality. Detection is not a reception-failure verdict. |
| No hackable targets | Move within five metres, stay on foot, and confirm the mission made the target hackable. An already accessible jammer does not require a hack. |
| Controls remain locked after moving away | The per-player jammer unlock expires when you leave its nearby access area. |
| Jamming continues after a successful hack | Open the jammer controls and press STOP. Success grants access rather than automatic shutdown. |
| Controls are greyed out | Stop the jammer before changing its configuration. |
| All games disabled or repeated immediate failures | Check server puzzle settings, the displayed mistake budget, countdown, time limit, and retry timer. |

For investigation, enable **Fieldlink Debug > Logging > Enable RPT Debug** on the relevant server/client. It defaults off. Report the build, target classname, mission modules, settings, and steps needed to reproduce the issue.

## Configuration and scripting examples

### Give a Signal Tool

Eden **unit Init**, with inventory space available:

```sqf
if (local this) then {
    this addItem "fieldlink_signal_detector";
};
```

A local player script can open the carried device with `["fieldlink_signal_detector"] call fieldlink_fnc_jamming_open;`. This opens the tool, not a privileged jammer-control session. A custom item should inherit `fieldlink_signal_detector`; optional `fieldlink_uiProvider` binding works as described in [Configuration and Scripting](Configuration-and-Scripting).

### Example mission jammer

Place a Fieldlink Jammer and synchronize **Configure Jammer** to it. For a west-controlled omnidirectional jammer, choose **Friendly access: West**, **Omnidirectional**, a **2 km** range, and a **30 to 512 MHz** band. Enable **Automatic activation** to start it automatically. If you also synchronize an activation trigger, it starts when a linked trigger is active and stops when none is active. Friendly access controls who can operate the jammer; it does not protect friendly radios from its interference.

For custom CfgVehicles equipment, inherit `fieldlink_jammer`. If replacing its stock model with one without terminal animations, add `fieldlink_jamming_terminalAnimation = 0;` inside the custom class. This skips stock terminal animation handling; it does not disable jamming. Declare `fieldlink_jamming` and the model's actual addon dependencies. Use the module attributes to configure range, band, bearing and access.

### Observe hacking from mission code

Name a jammer `jammer_1`. An ordinary trigger condition can detect whether it has ever had a failed attempt:

```sqf
(jammer_1 getVariable ["fieldlink_hacking_failureCount", 0]) > 0
```

Available replicated counters are `fieldlink_hacking_successCount`, `fieldlink_hacking_failureCount`, `fieldlink_hacking_cancelCount`, `fieldlink_hacking_disabledCount`, and `fieldlink_hacking_restoredCount`. A `> 0` check remains true after the first event; compare against a saved counter or use the Hacking Event module for repeatable objectives.

For server-side integration, register once in **initServer.sqf**:

```sqf
["fieldlink_hacking_event", {
    params ["_target", "_event", "_player", "_side", "_reason"];
    // Put your mission's objective integration here.
    // _player may be objNull for timer, Zeus or scripted events.
}] call CBA_fnc_addEventHandler;
```

The event is server-local. Route any client-only UI work through your mission's normal client interface; do not assume a player exists on the dedicated server. Reward logic should check the target/event and prevent duplicate rewards.

### Script a tower shutdown or restoration

Name a **Hackable Relay Tower** module `towerModule_1` and let it initialize near an eligible tower. Run these alternatives on the **server**, for example from a server-only trigger, after registration:

```sqf
// Disable for ten minutes.
[towerModule_1, true, false, 600] call fieldlink_fnc_jamming_towerSet;

// Alternative: disable without timed recovery or player restoration.
[towerModule_1, true, true, 0] call fieldlink_fnc_jamming_towerSet;

// Alternative: restore and cancel the previous recovery deadline.
[towerModule_1, false] call fieldlink_fnc_jamming_towerSet;
```

Run the required alternative, not all three sequentially. The first argument can also be a registered tower or its access anchor. The optional fifth argument is the responsible player and the sixth is a reason label. With no responsible player, a scripted shutdown has no opposing player side and cannot be restored through player hacking. State-transition events are emitted only when the state changes.

A trigger can query the bound tower's current state:

```sqf
(towerModule_1 getVariable ["fieldlink_hacking_target", objNull])
    getVariable ["fieldlink_hacking_disabled", false]
```

These examples use the supported observation and tower-control interfaces. Player hack requests still go through Fieldlink's normal interaction and server checks.

## Version and verification

Checked against **0.1.0.236**, December 18, 2026. This page was verified against current tool screens, action handlers, permissions, detector scans, hacking outcomes, and module configuration. No in-game test was run for this documentation update. Dedicated/JIP behavior, terrain-dependent interference, puzzle timing, transport, event outputs, and dense-mission performance retain runtime checks.

Source references: [jamming behavior](https://github.com/Badger-190/fieldlink/blob/86ce4d3/docs/Systems/Jamming.md), [operator actions and detector scan](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/jamming/functions/fnc_server.sqf), [hacking requests](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/jamming/functions/fnc_hackServer.sqf), [hacking outcomes](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/jamming/functions/fnc_hackFinish.sqf), [settings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/jamming/functions/fnc_preInit.sqf), and [Eden/Zeus configuration](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/jamming/config.cpp).
