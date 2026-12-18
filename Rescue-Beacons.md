# Rescue Beacons

Fieldlink has two rescue-beacon types. Both appear in the **Signal Tool's Rescue Beacons app** when active and permitted by the mission's visibility settings.

| | Vehicle rescue beacon | Personal rescue beacon |
| --- | --- | --- |
| Source | Dedicated equipment slot on eligible vehicles | Green or Grey inventory item |
| Deployment | Place packed equipment, then set it up | Place on the ground or attach to your belt |
| Activation | Separate three-second setup | Starts when deployed from inventory |
| Recovery | Pack on the ground, then return to a vehicle | Pack back into inventory |
| Side identity | Side of the player completing setup | Retains the side assigned when first carried |
| Visual signaling | Do not assume personal-beacon strobe controls | Red and infrared SOS flashes |

## Vehicle rescue beacon

### Obtain and place it

Eligible land vehicles, aircraft, and ships with inventory capacity receive **one stored rescue beacon**. This is a separate equipment slot, not a cargo item, and taking it does not automatically refill the slot.

1. Stand on foot within **seven metres** of a stationary, living vehicle.
2. Look at the vehicle and use **Grab Rescue Beacon** in the **scroll menu**, including when ACE is loaded.
3. Aim the placement preview at a suitable floor, deck, or ground surface.
4. Rotate if needed, then confirm placement.

| Placement action | Default control |
| --- | --- |
| Confirm | Ctrl + Enter |
| Cancel | Ctrl + Backspace |
| Rotate left / right | Ctrl + Left / Right |

Rebind these under **Configure > Controls > Configure Addons > Fieldlink / Rescue Beacons**. Finish or cancel another beacon, booster, or jammer placement before starting a new one.

Confirming consumes the vehicle's stored slot and places a **packed, silent beacon**. Cancelling before placement leaves the stored beacon in the vehicle. It does not become an inventory item.

### Set up and broadcast

1. Move within **three metres**, look at the placed beacon, and choose **Set up rescue beacon** from the scroll menu.
2. Stay nearby and on foot for the **three-second setup**. Avoid interruptions such as death, unconsciousness, or entering a vehicle.
3. Wait for the **Rescue beacon broadcasting** notice.

Completing setup assigns the beacon to your current side and starts its rescue signal. Eligible rescuers can then select it in the Signal Tool. A deployed beacon remains independent of the vehicle it came from.

### Pack, move, or return it

- **Pack rescue beacon:** Stops transmission immediately. Stay within three metres for **ten seconds** while it folds. The packed beacon remains on the ground.
- **Move Rescue Beacon:** Available when packed. Use the placement preview and controls above to relocate the same object. Cancelling leaves it at its original location.
- **Return to Vehicle:** Available when packed and an eligible stationary vehicle with an empty, unreserved beacon slot is within seven metres of the beacon. It stores the beacon and removes the ground object.

You can return it to a different eligible vehicle. A full slot cannot accept another beacon. After moving a packed beacon, use **Set up rescue beacon** again to broadcast.

Vehicle-beacon actions require looking at the relevant vehicle or object. They are scroll actions in the current build, rather than ACE interaction actions described by some older notes.

## Personal rescue beacon

### Obtain and deploy it

The normal inventory items are:

- **Fieldlink Personal Rescue Beacon (Green)**, `fieldlink_personal_green`.
- **Fieldlink Personal Rescue Beacon (Grey)**, `fieldlink_personal_grey`.

While on foot, use **ACE Self Interaction > Personal Rescue Beacon**, then choose **Place on ground** or **Attach to belt**. Without ACE, use the corresponding scroll action.

Deployment removes one item from inventory and creates an active beacon with **rescue transmission, red SOS, and infrared SOS** enabled. Initial ground deployment places it on a valid surface just ahead of you; it does not use the vehicle beacon's packed-then-setup sequence.

You can wear one belt beacon at a time. Multiple ground beacons can exist. With a belt beacon attached, ACE shows its controls in the same submenu instead of the inventory-deployment choices.

### Start, stop, and control the red light

| Action | Effect |
| --- | --- |
| Start signal / Activate rescue signal | Starts the deployed beacon's transmission and enabled SOS lights |
| Stop signal / Stop rescue signal | Stops transmission and both SOS lights |
| Toggle red light / Toggle red SOS flash | Changes only the red light; infrared SOS and rescue transmission continue while active |
| Pack to inventory / Pack into inventory | Stops and removes the deployed beacon, returning its item if you have room |
| Place on ground / Move on ground | Stops broadcasting and opens relocation mode |
| Attach to belt on a ground beacon | Attaches it to your free belt slot; a stopped beacon still needs activation |

Use the **Personal Rescue Beacon** ACE self-interaction submenu for a worn beacon. Without ACE, use the **Belt beacon** scroll actions.

For a ground beacon, ACE provides object interactions. There are also nearby **Beacon #...** scroll actions within **five metres**, even with ACE loaded. These select the nearest eligible ground beacon, so check its number when several are nearby. You do not need to aim precisely at the small object in grass.

The SOS pattern is three short, three long, and three short flashes. Infrared uses the engine's IR-light mode; test visibility with your actual night-vision equipment and conditions. Detection range on the Signal Tool is separate from how far away a light can be seen.

### Move and recover it

Use **Move on ground** or the belt's **Place on ground** action to enter the shared placement preview. Confirm, cancel, and rotate with the beacon placement bindings.

Moving stops the signal. **Activate it again after placement** if you want rescuers to track it. Cancelling a ground move leaves the beacon at its original location, still stopped. When moving from a belt, it first detaches onto a safe nearby surface; cancellation leaves it there rather than automatically reattaching it.

Packing requires enough inventory space. If the transfer cannot complete, the beacon remains deployed. One player cannot pack or operate another living player's worn beacon through the ground-object controls.

### Unconsciousness, death, and captured beacons

An active personal beacon does **not** stop merely because its activator becomes unconscious. Death or disconnection of the **current activator** stops its signal and lights. A dead or disconnected wearer's beacon detaches to the ground for recovery. Another player can reactivate it.

Side identity follows a different rule: a generic personal beacon binds to the side of its first carrier and retains that identity through normal looting, cargo storage, packing, and saved loadouts. Reactivating it does not reassign its side.

An enemy can therefore capture and activate a beacon that still sends a rescue signal for its original side. The current implementation has no automatic recoding action or visible captured-beacon warning. A rescue signal is a location cue, not proof that its original owner is alive or that the location is safe.

## Find a beacon with the Signal Tool

1. Carry **Fieldlink Signal Tool** and press **Ctrl + Shift + G**, or your rebound Open / move Signal Tool control.
2. Open **Rescue Beacons** from Home.
3. Left-click near the beacon flag you want to follow.
4. Use its bearing, distance, and direction arrow to approach it.

| Map color | Meaning |
| --- | --- |
| Orange | Selected beacon |
| Green | Other eligible beacon |
| Blue | Your position |

Right-drag to pan and use the mouse wheel to zoom. **SIZE** changes the tool's size. **PIN** keeps a viewing-only display on screen while you move; reopen the tool to change selection or interact with the map. **CLOSE** removes the tool display, not the beacon's transmission.

Multiple eligible players can track the same beacon simultaneously. Selecting one does not reserve it or stop anyone else tracking it. These are local tool-map symbols, not global mission map markers.

For the tool's other apps, see [Signal Tool, Jamming and Hacking](Signal-Tool-Jamming-and-Hacking).

## Detection settings and limits

Mission/server settings are under **Configure Addons > Fieldlink Radios > Rescue Beacons**:

| Setting | Default and effect |
| --- | --- |
| Whole-map detection | On; ignores detection distance |
| Detection range (km) | 10 km, adjustable from 1 to 40; used when whole-map detection is off |
| Beacon visibility | Own side and allies; alternatives are Own side and Everyone |

Allied detection requires mutual friendliness. Vehicle beacons use their setup side; personal beacons use their retained side identity.

Tracking does not require a radio frequency or matching radio channel. The rescue scan does not apply terrain loss or radio-jammer interference. **EMP faults can suppress a supported beacon's detection and personal-beacon lights**, and a disabled Signal Tool cannot scan. Packing, stopping, destruction, or deletion also removes an eligible signal. There is no beacon battery-depletion simulation in this implementation.

Signal Tool records refresh periodically and stale records disappear. A brief update delay is possible; no signal should be treated as permanently valid after the source or server stops updating it.

## Troubleshooting

| Problem | Check |
| --- | --- |
| No Grab Rescue Beacon action | Look at the vehicle, stay on foot within seven metres, and stop it. Its equipment slot may be empty, reserved, or unsupported. |
| Vehicle beacon placed but absent from tracking | It starts packed. Complete Set up rescue beacon first, then check side/range settings and EMP state. |
| Vehicle setup or packing cancels | Stay within three metres, on foot, alive, and able to act throughout the operation. |
| Cannot return a vehicle beacon | Pack it first; find a stationary eligible vehicle with an empty, unreserved slot within seven metres of the beacon. |
| Personal deployment has no valid surface | Face a clear floor or ground area and try again. |
| Cannot pack a personal beacon | Make inventory space and check reach, ownership, and whether another action has reserved it. |
| Personal beacon stopped after moving | Movement deliberately stops transmission. Use Activate rescue signal / Start signal afterward. |
| Red flash is off but rescuers still see the beacon | The red-light toggle does not stop IR or the rescue signal. Use Stop signal to stop all three. |
| Signal vanished after a death or disconnect | Check the personal beacon's current activator; another player may need to recover/reactivate it. |
| Captured personal beacon does not appear for its new holder's side | Its original side identity is retained. Check the mission's visibility setting. |

For diagnostics, enable **Fieldlink Debug > Logging > Enable RPT Debug** on the relevant machines. It defaults off. Report the beacon type, vehicle/item classname, build, ACE/non-ACE path, side settings, and reproduction steps.

## Mission-maker and addon-author examples

### Issue personal beacons and search equipment

Use this in an Eden **unit Init** field, with sufficient inventory space:

```sqf
if (local this) then {
    this addItem "fieldlink_personal_green";
    this addItem "fieldlink_signal_detector";
};
```

Use `fieldlink_personal_grey` for the grey model. Give the public prototype item; normal server handling binds it to the first owner's side. Do not give another side's hidden bound variant as ordinary fresh equipment.

For a shared supply crate, put this in the **crate Init** field:

```sqf
if (isServer) then {
    this addItemCargoGlobal ["fieldlink_personal_green", 12];
    this addItemCargoGlobal ["fieldlink_personal_grey", 12];
    this addItemCargoGlobal ["fieldlink_signal_detector", 2];
};
```

These initialize equipment; they do not configure respawn loadouts or automatic supply replenishment.

### Vehicle beacon setup and custom classes

Eligible living LandVehicle, Air and Ship objects with `maximumLoad > 0` receive their stored beacon automatically. There is no stock `fieldlink_beacon_item` inventory item to add with `addItem`.

A custom deployed vehicle beacon derives from `fieldlink_rescue_beacon` in **CfgVehicles**:

```cpp
class fieldlink_rescue_beacon;
class mytag_rescue_beacon: fieldlink_rescue_beacon {
    displayName = "My Vehicle Rescue Beacon";
};
```

Inside your **actual custom vehicle class**, select it with:

```cpp
fieldlink_beacon_class = "mytag_rescue_beacon";
```

Declare `fieldlink_beacon` and your vehicle's real addon dependencies. The class property is read when the vehicle is first supplied; it is not a live inventory command. Retain the beacon's deployment animation source when replacing its model. Normal return/storage preserves the actual custom beacon class. An invalid configured class falls back to the stock beacon.

### Custom personal beacon family

This fragment belongs inside **CfgWeapons**:

```cpp
class fieldlink_personal_green;
class mytag_personal: fieldlink_personal_green {
    displayName = "My Personal Beacon";
    baseWeapon = "mytag_personal";
    ace_arsenal_uniqueBase = "mytag_personal";
    fieldlink_personal_side = -1;
    fieldlink_personal_object = "mytag_personal_deployed";
    fieldlink_personal_variants[] = {
        "mytag_personal_0", "mytag_personal_1",
        "mytag_personal_2", "mytag_personal_3"
    };
};
class mytag_personal_0: mytag_personal {scope=1; scopeArsenal=0; fieldlink_personal_side=0;};
class mytag_personal_1: mytag_personal {scope=1; scopeArsenal=0; fieldlink_personal_side=1;};
class mytag_personal_2: mytag_personal {scope=1; scopeArsenal=0; fieldlink_personal_side=2;};
class mytag_personal_3: mytag_personal {scope=1; scopeArsenal=0; fieldlink_personal_side=3;};
```

Add the deployed object inside **CfgVehicles**:

```cpp
class fieldlink_personal_beacon;
class mytag_personal_deployed: fieldlink_personal_beacon {
    displayName = "My Deployed Personal Beacon";
};
```

The four indices are West, East, Independent and Civilian. Keep all four variants in your own family; simply inheriting the stock variant array is not a complete custom family. `fieldlink_personal_texture` optionally overrides texture selection 0; an empty string preserves the deployed object's configured texture. The examples above retain stock artwork.

Use the complete [equipment item example](https://github.com/Badger-190/fieldlink/blob/86ce4d3/examples/ui_provider/equipment_items.hpp) and [deployed object example](https://github.com/Badger-190/fieldlink/blob/86ce4d3/examples/ui_provider/equipment_objects.hpp) as a starting point. See [Configuration and Scripting](Configuration-and-Scripting) for addon packaging and dependency rules. Normal interactions handle placement, activation, recovery and side ownership; these config examples do not bypass them.

## Version and verification

Checked against **0.1.0.236**, December 18, 2026. Current actions, timers, placement, side identity, lifecycle, and detection rules were inspected. No Arma session was run for this documentation update. Dedicated/JIP interactions, concurrent pickup, inventory transfers, belt alignment, red/IR visibility, and EMP recovery still require runtime acceptance. Deployed objects are not given cross-mission persistence by this system.

Source references: [vehicle supply](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/beacon/functions/fnc_vehicle.sqf), [vehicle actions and lifecycle](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/beacon/functions/fnc_tick.sqf), [placement and rescue scanning](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/beacon/functions/fnc_server.sqf), [personal actions](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/beacon/functions/fnc_personalServer.sqf), [personal ACE menu](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/beacon/functions/fnc_personalAce.sqf), [personal lifecycle](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/beacon/functions/fnc_personalTick.sqf), and [detection settings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/beacon/functions/fnc_preInit.sqf).
