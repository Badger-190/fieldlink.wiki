# Radio Propagation and Realism Settings

Fieldlink reception depends on transmitter reach and the permitted radio path. **Realism** adds terrain, structures, woodland and antenna-surroundings penalties. **Arcade (distance only)** removes direct-link environmental penalties while retaining configured ranges and jamming. Tower relaying has separate controls.

These are gameplay approximations, not a measured electromagnetic simulation. A nominal range circle is not guaranteed coverage or evidence that the other party can transmit back.

## Player use

1. Check compatible band, frequency, protection code/state and receiver volume first.
2. Test a short clear path before diagnosing terrain loss.
3. In Realism, try moving out of heavy cover, leaving a shielded cabin, turning out where supported, or finding a clearer path around terrain.
4. Use an appropriate LR set, a deployed booster or a reachable relay route when the mission provides them.
5. Test both directions. A longer-range transmitter does not extend the other radio's return transmission.

Radio hiss/voice processing are personal playback choices; they do not fix an unreachable link. Acoustic muffling of a physical speaker is also separate from the RF path that delivered its signal.

## Direct-radio settings

Open **Configure Addons > Fieldlink Radios > Propagation** on the appropriate Mission/Server tab. These are server/mission-authoritative settings.

All variables below start with **`fieldlink_radios_`**.

| Variable suffix | Default | Range / effect |
| --- | --- | --- |
| `propagationMode` | 1 | 1 Realism; 0 Arcade (distance only) |
| `shortRangeCoefficient` | 1 | 0.1-4, carried SR range multiplier |
| `longRangeCoefficient` | 1 | 0.1-4, carried LR/backpack multiplier |
| `vehicleRangeCoefficient` | 1 | 0.1-4, built-in crew-radio multiplier |
| `terrainCoefficient` | 7 | 0-20, terrain interception strength |
| `buildingLoss` | 100 | 0-500 equivalent metres per intersected structure |
| `woodlandLoss` | 0.5 | 0-3, equivalent-distance woodland strength |
| `frequencyStrength` | 1 | 0-1, blend frequency-dependent terrain/cover penalties |
| `antennaStrength` | 1 | 0-2, extra endpoint surroundings strength |

At frequency strength 0, Realism still applies frequency-independent terrain/cover losses. At antenna strength 0, only the extra endpoint shielding is disabled. Neither switch alone turns all Realism losses off.

Endpoint calibration includes carried sets in closed cabins, armor and aircraft, indoor roof/wall cover and nearby foliage. Open/exposed seats avoid the additional cabin term. Both ends can contribute. Geometry is cached and refreshed, so a move or setting change is not an every-frame delivery guarantee.

The server supplies path measurements; native reception evaluates the actual transmitting frequency for PRI, ADD and monitored traffic. Direct loss changes are eased over time. Missing/stale route information is not treated as proof of a clear path.

## Equipment and boosters

Stock nominal range is **5 km SR** and **20 km LR**. A custom radio's `fieldlink_radios_range` is bounded to 500-50,000 m before coefficients. Carried boosters double range within their standard 50 m radius and do not stack. Built-in vehicle radios use the vehicle coefficient and are not boosted by carried antennas.

See [Custom Equipment](Custom-Equipment) for radio families/backpack overrides, [Radios and Channels](Radios-and-Channels) for tuning, and [Placed Radios and Handsets](Placed-Radios-and-Handsets) for station paths. These settings do not change an SR radio into an LR receiver.

## Tower relaying is independent

Under **Fieldlink Radios > Tower Relaying**:

| Variable suffix, prefix `fieldlink_radios_` | Default | Effect |
| --- | --- | --- |
| `towerMode` | 1 | 1 relay enabled; 0 relaying off |
| `towerRangeCoefficient` | 1 | 0-4; 0 disables relay; scales tower reach/nominal listener radius |
| `towerCleanAudio` | true | Regenerates successfully received tower traffic; final leg can still degrade |
| `towerOcclusion` | true | Apply tower-specific path losses |
| `towerTerrainCoefficient` | 7 | 0-20 |
| `towerBuildingLoss` | 100 | 0-500 equivalent metres |
| `towerWoodlandLoss` | 0.5 | 0-3 |
| `towerFrequencyStrength` | 1 | 0-1; requires tower occlusion |
| `towerAntennaStrength` | 1 | 0-2; requires tower occlusion |

Direct Arcade does not automatically disable relays or make their legs distance-only. To remove tower environmental penalties, disable tower occlusion. To remove relaying, disable tower mode. Tower range does not increase the handheld's reach to the first tower.

See [Radio Boosters and Relay Towers](Radio-Boosters-and-Relay-Towers) for supported tower classes, discovery, coverage/fade rules, hacking and shutdown examples. Jamming's own Arcade/Realism choice is another independent policy; see [Signal Tool, Jamming and Hacking](Signal-Tool-Jamming-and-Hacking).

## Configuration examples

No Propagation Eden module is required. Use the CBA UI for ordinary mission tuning. A server using the [CBA userconfig workflow](Server-Setup#optional-file-based-settings) can enforce this clear-distance test configuration:

```sqf
force force fieldlink_radios_propagationMode = 0;
force force fieldlink_radios_towerMode = 0;
force force fieldlink_radios_shortRangeCoefficient = 1;
force force fieldlink_radios_longRangeCoefficient = 1;
force force fieldlink_radios_vehicleRangeCoefficient = 1;
```

This deliberately removes environmental direct-link losses and tower routes. It does not disable jammers, remove EMP faults or repair mismatched tuning. Do not leave it enabled accidentally after a comparison test.

A Realism baseline can instead use:

```sqf
force force fieldlink_radios_propagationMode = 1;
force force fieldlink_radios_frequencyStrength = 1;
force force fieldlink_radios_antennaStrength = 1;
force force fieldlink_radios_towerMode = 1;
force force fieldlink_radios_towerOcclusion = true;
```

These are server `userconfig/cba_settings.sqf` examples, requiring that workflow's startup configuration. They are not `server.cfg` lines or runtime `setVariable` substitutes for CBA persistence. Restore all other test settings explicitly when comparing runs.

Read-only local inspection after settings synchronization:

```sqf
hint format ["Direct mode: %1 | Tower mode: %2 | SR multiplier: %3",
    missionNamespace getVariable ["fieldlink_radios_propagationMode", 1],
    missionNamespace getVariable ["fieldlink_radios_towerMode", 1],
    missionNamespace getVariable ["fieldlink_radios_shortRangeCoefficient", 1]
];
```

This reports settings, not measured path quality. Do not manipulate internal path caches or relay registries to force coverage.

## Test and troubleshoot

Compare the same pair of players and tuning at short range, across a hill, near buildings/trees, and in/out of a vehicle. Record actual positions, equipment, both transmission directions and all propagation/jamming settings. For frequency comparisons, match nominal range and remember that different bands need compatible equipment.

Debug tower circles show nominal discovery/range information, not terrain-adjusted reception. Fieldlink path diagnostics require default-off **Enable RPT Debug** and may be throttled. Test dedicated-server frame time and refresh latency with realistic player counts; a two-person clear-path result does not establish large-mission performance.

## Verification

Checked against **0.1.0.236**, revision `86ce4d3`. Source/settings checks only; no new terrain, listening or performance test was performed.

Sources: [all propagation/tower settings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_preInit.sqf), [equipment range calculation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_range.sqf), and [booster factor](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/radios/functions/fnc_boosterFactor.sqf).
