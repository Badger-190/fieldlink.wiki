# BFT and Map Markers

Blue Force Tracker (BFT) shows authorized friendly positions alongside shared markers, drawings, orders and operation overlays. Tracking and annotation visibility depend on your side, equipment, tablet role, assignments and server settings.

## Use BFT

1. Carry a **Fieldlink Communications Tablet**, log in, and open **Blue Force Tracker**.
2. Use **Center** to return to your position and **Map type** to switch map presentation.
3. In **Settings**, choose **Names**, **Squad**, **Groups**, **Vehicles**, **Topo map**, and grid precision: 6 digits / 100 m, 8 digits / 10 m, or 10 digits / 1 m.
4. Select a shared marker to inspect its available actions. Double-click empty map space to create a marker.
5. Use **Draw** for annotations, or [Op Board](Op-Board) for phased plans. **Clear phases** hides the operation overlay; it does not delete the published plan.

Display toggles hide or show information already authorized by the server. They do not reveal additional units. Higher grid precision changes the displayed coordinate resolution, not the reliability of a reported contact.

### Who appears on the map?

Normal Infantry views show equipped members of your actual/applied squad and role-appropriate leadership markers. The current Infantry equipment check accepts a Fieldlink Tablet device or carried/assigned item with the `fieldlink_radio_` prefix. A teammate does not need the tablet screen open to be represented. Alive state and side are checked.

Leadership views add eligible leader/group tracks. Armor and Air use their crew, platoon, flight and squadron relationships. Vehicle tracks represent authorized personnel rather than every vehicle on the side. OrBat and applied assignments affect command relationships, but the OrBat directory is not identical to the BFT track list.

Additional tracks can include accepted support providers for the requester, linked Mechanized crews/squads, and eligible friendly engineers. These have their own service/assignment rules. See [OrBat and Squad Management](OrBat-and-Squad-Management) and [Communications Tablet](Communications-Tablet).

An **IN CONTACT** warning marks the reporting friendly unit's position, not a discovered enemy position. These reports expire after 60 seconds and appear in applicable Platoon Leader/Commander views. An Enemy SALUTE marker is a player-authored report, not automatic enemy tracking.

### Optional expanded views

- **All Units:** Available only when the server enables it. It shows friendly leadership/group representatives across the side, including a representative for player groups without a logged-in tablet leader. It is not an individual dot for every friendly soldier and grants no command permissions.
- **Track friendly AI groups:** A server setting adds one leader/vehicle track for each eligible living, entirely AI-controlled friendly group. Mixed player/AI groups remain under normal player tracking. This setting applies across BFT branches.
- **Expanded tablet access for unassigned players:** Gives eligible unassigned users broader apps and Squad Leader-level BFT. This is a broader access policy, not simply a map display preference; applicable assignments replace it.

## Place and edit shared markers

1. Double-click the intended position in normal BFT.
2. Choose **Dot**, **Enemy SALUTE**, **Medical**, **General**, **Command and control**, **Manoeuvre**, **Sustainment**, or **Utility markers**.
3. Follow the offered choices for symbol, formation and direction. Enemy reports can use formation sizes such as Fireteam, Squad, Section and Platoon, plus a stationary or compass heading.
4. Use a timestamp, a prefixed timestamp, or **Custom label**. Labels allow up to 64 characters.
5. Select the resulting marker to **Edit**, **Delete**, or use sharing actions where permitted.

The placement position stays fixed while you navigate the menu. Only the author or Battlefield Commander can edit/delete a shared marker. An edit uses its current revision; if someone changes it first, select it again before retrying. There is a limit of **512 shared markers per side**.

### Shared markers versus planning markers

Normal shared BFT markers and private Op Board markers have different editing controls. In normal BFT, drag gestures mainly select markers; Rotate can change a shared **Arrow** or **Ambush** marker when you have edit authority. General movement and resizing gestures are available in the private Op Board editor, not as unrestricted shared-marker dragging.

In the planner, select a marker, use **Move marker**, or hold **Rotate** (default Ctrl) or **Resize** (default Alt) while dragging. Rebind these under **Configure > Controls > Configure Addons > Fieldlink / Tablet**. Planner changes remain private until publication. See [Op Board](Op-Board#draw-the-operation).

## Share a marker

New markers receive an audience from the author's formation: typically the squad, the leader's platoon, or the side for Battlefield Commander. The author and same-side Battlefield Commander can see the marker. A marker without a resolved formation is not automatically broadcast to everybody.

Select a visible marker and use its **Share** options. Choose an offered side/platoon/squad destination. The server checks the destination again when sharing.

| Role or assignment | Onward sharing |
| --- | --- |
| Battlefield Commander | Side, platoons and squads |
| Platoon Leader / Squadron Commander | Side and platoons |
| Squad Leader / Vehicle Commander / Flight Commander, or eligible fireteam leader | Own squad's reports to its parent platoon and eligible squads beneath that parent |
| Other personnel | No automatic onward-sharing authority |

Squad-level sharing needs the appropriate parent relationship in OrBat. If no destinations are offered, check that hierarchy and your applied role/duties. Sharing adds an audience to the existing marker; it does not make a separate editable copy or transfer authorship. Formation audiences follow their current membership.

### Debrief visibility

The **Debrief** button shows broader same-side history and annotations, including same-side shared markers and non-undone drawings outside the ordinary live formation filters. Use **Exit debrief** to return to live filtering. **Exit replay** leaves an order replay.

Formation marker and drawing audiences are therefore live-view routing rules, not secrecy boundaries between friendly squads. Debrief does not reveal enemy-side markers or turn BFT into a historical recording of every unit's movement.

## Draw routes and annotations

1. Choose **Draw**, then **Freehand** or **Straight**.
2. Select a color and draw on the map.
3. Choose the available visibility: **Squad only**, or **Entire side** for a Platoon Leader. Battlefield Commander drawings are side-wide.
4. Use **Undo stroke** for your own previous stroke, then **Done drawing** to return to normal map controls.

Live squad drawings use the actual Arma group. They do not use the formation-audience list used by shared markers. Drawings have up to 64 points per stroke; a straight line has exactly two. The mission registry holds up to 1,024 strokes, including undone records. Undo hides a stroke rather than freeing its registry entry.

Order-route drawing and private Op Board drawing are separate contexts, identified by their toolbar. Their publication and recipients follow the order or operation workflow.

## Mission setup, config attributes and settings

There is no dedicated BFT/marker Eden module or per-vehicle config flag that grants universal tracking. Use tablet equipment, [OrBat/Squad Manager](OrBat-and-Squad-Management), and the following existing settings.

Under **Configure Addons > Fieldlink Tablet > Roles and BFT**:

| CBA variable | Default | Effect |
| --- | --- | --- |
| `fieldlink_tablet_allowAllUnits` | `false` | Permits the player's All Units toggle |
| `fieldlink_tablet_trackAiGroups` | `false` | Adds eligible entirely AI-controlled friendly group tracks |
| `fieldlink_tablet_unassignedBft` | `false` | Expanded apps and BFT for eligible unassigned users |

These are synchronized mission/server policies. Configure and enforce them through CBA as appropriate for your server. Names/Squad/Groups/Vehicles/Topo map and grid precision are personal tablet preferences instead.

The optional object variable `fieldlink_tablet_callsign` supplies a label for an authorized vehicle track in the normal Infantry snapshot path. It does not grant tracking eligibility and is not a universal replacement for Armor crew or Air formation names.

Standard Arma/Eden map markers remain separate from Fieldlink's live shared-marker registry. The Op Board planner can **Import existing map markers** as copies. Custom imported icons use `CfgMarkers` classnames and require the corresponding addon on author, server and recipients. There is no documented arbitrary-texture hook for live marker requests.

## Code examples

### Supply a tablet and label an eligible vehicle

In a unit's Eden init field:

```sqf
this addItem "fieldlink_tablet";
```

In a vehicle's Eden init field:

```sqf
this setVariable ["fieldlink_tablet_callsign", "Alpha Transport", true];
```

Allow inventory space. Tablet equipment does not grant a command role. The vehicle label only appears when that tracking path already authorizes the vehicle; it does not reveal an empty vehicle or bypass side/assignment checks.

### Add a marker from a local player integration

Run locally for a living, logged-in tablet user after Fieldlink initializes. This submits through the normal authenticated server dispatcher. It is not a server-side mission-start seeding API.

```sqf
private _catalog = call fieldlink_fnc_tablet_catalog;
private _type = _catalog findIf {(_x select 0) == "Objective"};
if (_type >= 0) then {
    private _payload = [getPosATL player, _type, "OBJ ALPHA", -1, 0];
    private _valid = [_payload, worldSize] call fieldlink_fnc_tablet_markerValidate;
    if (_valid isNotEqualTo []) then {
        ["add", _valid] call fieldlink_fnc_tablet_request;
    };
};
```

This reports the player's current position as an example. Replace it with the intended position. It uses the player's normal formation audience, not an arbitrary side override. Each successful call creates a new marker, so do not run it in a repeating loop or unconditional reconnect handler. Requests are rate-limited; a function call returning is not a publication acknowledgement. Verify the resulting marker in BFT.

Core marker input is `[position, catalogIndex, label, heading, formationSize]`. Heading `-1` means stationary; other headings normalize into 0 to 359 degrees. Formation size is an integer from 0 to 6. Optional fields are marker ID, revision, palette index, display scale and planner rotation. New markers default to ID `-1`, revision `0`, default color `-1` and scale `1`; scale must be 0.5 to 3. Resolve a catalog entry instead of assuming its numeric index will never change. Validation returns a normalized array or `[]`; it does not itself send anything.

### Validate a drawing before offering it to a user

This builds a two-point line near the map center and validates it without publishing:

```sqf
private _c = worldSize / 2;
private _stroke = ["line", [[_c - 100, _c], [_c + 100, _c]], 0];
private _valid = [_stroke, worldSize] call fieldlink_fnc_tablet_drawingValidate;
hint format ["Drawing valid: %1", _valid];
```

The format is `[kind, points, optionalColor]`, with kind `"line"` or `"free"`. Points are `[x,y]` inside the terrain bounds. Colors 0 to 7 are Gold, Red, Blue, Green, White, Orange, Purple and Black. Use the normal Draw controls for live publication or include validated strokes in an [Op Board plan](Op-Board#code-examples).

### Format a position using the terrain grid

Run on an initialized client:

```sqf
private _grid = [getPosATL player, 8] call fieldlink_fnc_tablet_grid;
hint format ["GRID %1", _grid];
```

Pass 6, 8 or 10 digits. Omitting the second parameter uses the current tablet preference. The helper reads the terrain's grid configuration; avoid manually dividing world coordinates and assuming every map has the same grid origin.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Friendly missing | Side, alive state, equipment, assignment, current branch/view and display toggles |
| AI group missing | Track friendly AI groups enabled, living leader, same side, no players in that group |
| All Units unavailable | Server policy must enable it; it does not grant command apps |
| Own marker not visible to another squad | Default formation audience; share through an eligible leader |
| No sharing destinations | Correct role/fireteam duty and parent platoon in OrBat |
| Edit rejected | Author/Commander authority and current revision; select the marker again |
| Cannot drag/resize a shared marker | Normal BFT gestures differ from the private planner |
| Marker or drawing visible outside live scope | Check Debrief mode; it exposes broader same-side annotations |
| IN CONTACT is not at the enemy | It records the reporting friendly position |
| Drawings stop accepting additions | Mission registry limit; Undo does not remove stored records |
| Marker gone after restart | Live annotations are mission-scoped; use exported Op Board plans for portable persistence |

## Version and verification

Checked against **0.1.0.236**, revision `86ce4d3`. Source, API signatures, links and formatting were reviewed. No new in-game testing was performed. Actual tracking, embedded map gestures, terrain grids, changing assignments, debrief transitions and dedicated/JIP visibility remain runtime checks.

Source references:

- [BFT snapshot](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_snapshot.sqf), [All Units](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_allUnitTracks.sqf), [additional/AI tracks](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_extraTracks.sqf), and [settings](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_preInit.sqf)
- [Marker catalog](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_catalog.sqf), [validation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_markerValidate.sqf), [editing gestures](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_markerTransform.sqf), and [server requests](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_server.sqf)
- [Default audiences](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_markerDefaultAudience.sqf), [visibility/debrief](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_markerVisible.sqf), and [sharing authority](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_markerShareTargets.sqf)
- [Drawing publication](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_drawings.sqf), [drawing validation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_drawingValidate.sqf), and [grid formatting](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_grid.sqf)
