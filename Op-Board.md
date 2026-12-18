# Op Board

Op Board shares operation plans made from map markers, drawings and named phase areas. Players can review published plans and add them to BFT. Battlefield Commanders and Zeus can publish; mission makers can prepare private plans in Eden and export portable files.

## Read a published operation

1. Carry a Fieldlink Communications Tablet, log in, and open **Op Board > Published operations**.
2. Find the operation and read its phase descriptions.
3. Choose **View phase** to inspect a phase, or **Add phase to BFT** to use it as your map overlay.
4. Use the following controls to choose how your overlay behaves.

| Control | Result |
| --- | --- |
| Add phase to BFT | Keep the chosen phase selected manually |
| Add all phases | Show the complete operation overlay |
| Follow commander phase | Follow the operation's published current phase |
| Auto from here | Follow the phase area you occupy, starting with the selected phase |
| Hide operation overlays | Remove the operation overlay from your display |

Auto mode supports backward travel. Overlapping areas retain the current phase; otherwise the first occupied phase in plan order is selected. Outside every area, the last phase stays selected. Death/respawn does not advance the plan; automatic selection waits until you leave the areas occupied at respawn. It changes your own overlay, not the commander's phase for everyone.

A Battlefield Commander can use **Set current phase** in the published list. Players following the commander then use that selection. Published content is side-filtered; a tablet does not grant access to opposing plans. Late joiners retrieve the running mission's published operations.

## Open the full-map planner

| Entry point | How to open it |
| --- | --- |
| Eden | Place **Systems > Fieldlink > Op Board Planner**, open **Private planning draft**, then **Open Op Board Planner** |
| Zeus | Place **Fieldlink > Op Board Planner** while assigned as curator |
| Tablet | Log in as Battlefield Commander, then **Op Board > Full-map planner / Load file** |

Zeus does not need a tablet or Commander login to use its planner. Eden authoring needs neither. Opening the planner does not change your role or grant publication authority. Closing it restores the previous tablet draft/display; save or export the planner's changes before leaving.

## Draw the operation

1. Enter the **Operation name**.
2. Choose **Pan / Markers** and double-click the map to place or edit markers.
3. Select a marker to change its color or use **Move marker**. Hold Rotate, default **Ctrl**, or Resize, default **Alt**, while dragging it.
4. Use **Freehand** or **Straight line** and choose a line color to draw routes or annotations. **Undo line** and **Undo marker** remove the last additions.
5. Create phases to divide the plan into areas for review and overlays.

Rotate and Resize are rebindable under **Configure > Controls > Configure Addons > Fieldlink / Tablet**, including use in Eden. Marker sizes are bounded from 0.5 to 3.

### Create and review phases

1. Choose **Select phase area**.
2. Click each corner of the boundary, then click the first point or **Close outline**.
3. Select a point and click elsewhere to move it. Use **Undo point**, **Delete selected point**, or **Clear outline** to correct the shape. Crossing edges are rejected.
4. Choose **Confirm phase**. The map stays open for the next outline.
5. When finished, choose **Complete phase placement** with no unfinished outline remaining.
6. Give every phase a name and description. Use **Edit boundary**, **Review phase**, **Move up**, and **Remove** as needed.

Review clips the plan's drawings and markers to the selected phase area. Use **Back to editing** to continue work. Confirm or clear unfinished outlines before saving, publishing or accepting an Eden module draft.

### Import existing map markers

Expand **Import existing map markers**, choose **Refresh markers**, select entries, then **Import selected markers**. Existing Eden marker selections are initially checked.

Import copies visible mission markers and leaves the originals unchanged. Supported icons retain their symbol, label, rotation, bounded size and palette/custom color. Rectangle and ellipse markers become drawing outlines; area fill styles are not retained. Unsupported shapes, missing icon classes and entries exceeding limits are reported or skipped.

For custom icons, load the same marker addon on the authoring client, server and recipients. Plans accept configured marker classes, not arbitrary texture paths or executable scripts.

## Save, export and share

There are three different places a plan can live:

| Storage | What it means |
| --- | --- |
| Eden module draft | Private plan retained in the mission's module attributes |
| Portable `.flop` file | Local, shareable plan in **Op Boards** beside the loaded Fieldlink DLL |
| Published operation | Shared plan in the current mission's operation registry |

### Save into the Eden mission

Choose **Use draft in Eden module**, accept the outer attribute dialog, and save the mission. No synchronization lines are required. Reopening the module lets you continue editing the retained draft.

**The module never publishes automatically at mission start.** Export the plan, then load and publish it through the tablet or Zeus during play.

### Export a portable file

1. Enter a filename and use **Save Draft** or **Save As / Export**.
2. Find `<loaded Fieldlink mod folder>/Op Boards/<name>.flop`. The folder is created on first use.
3. Share that file with another mission maker, who places it in their own **Op Boards** folder.
4. In their planner, choose **Refresh files**, select the file, and **Open private draft**.

File names allow up to 64 ASCII letters, numbers, spaces, underscores and hyphens. Do not include `.flop`, a directory path, leading/trailing spaces, or a reserved Windows filename. The operation title inside the file can differ from its filename.

Save Draft overwrites the current file. Save As / Export asks before replacing an existing filename. Replacements retain a `.bak`. The list shows title, terrain, phase count and modification time in UTC. Wrong-terrain and invalid files cannot be opened. Copying a file does not publish it, and no restart is needed to refresh the list.

Exports are **unencrypted and portable**. They are separate from encrypted personal settings and named tablet setups. Use the folder beside the DLL actually loaded by Arma, which may differ from your source checkout. Live operations are mission-scoped; export is the portable persistence mechanism.

## Publish and revise

1. Finish all outlines and name the operation and every phase. At least one named phase is required for publication.
2. Choose the **Receiving side**: BLUFOR, OPFOR, Independent or Civilian.
3. Choose **Publish**, or select a saved file and **Load and publish**.
4. Wait for the server's **Operation published** confirmation, then verify the receiving side's tablet list.

Loading a file publishes it as a separate operation by default. Replacing an existing operation is an explicit selection and confirmation. Only an authenticated living Battlefield Commander carrying a tablet, or an assigned Zeus curator, can publish. The server verifies the caller and content; opening the UI through a script does not bypass that check.

Zeus can inspect operations across sides. Commanders can inspect their own side's operations. New publication offers a receiving-side selection; a replacement must keep the existing operation's side.

### Edit a published plan

Select the **Published operation**, then **Edit private copy**. Edit and review locally; the live operation stays unchanged until **Publish Changes**.

Stable phase IDs preserve the current phase when you rename, reorder or reshape it. If you remove the active phase, choose **Replacement current phase** before publishing. If another editor has changed the operation, the server rejects the stale revision and retains your private work. Use **Publish as separate operation**, or save/export your work before reopening the latest live version.

If confirmation is missing, refresh published operations before retrying. The upload protocol reuses its retry token to avoid duplicate publication after a lost acknowledgement. Closing while edits, an outline or publication are pending prompts before discarding local work.

### The tablet's private-draft workflow

The compact tablet editor also remains available: **My private draft > Load / create private draft > Build plan on BFT**. Use **Save private draft** before **Publish saved draft**. This is a private server-held draft for the current mission, not a portable `.flop` export. The full-map planner's **Save Draft** writes a local file instead. For files, receiving-side selection and revision-aware live-copy editing, use the full-map planner.

## Config attributes and limits

| Item | Identifier or value |
| --- | --- |
| Eden/Zeus module class | `fieldlink_opBoardPlannerModule` |
| Private planning draft Eden property | `fieldlink_opBoard_plan` |
| Runtime module variable | `fieldlink_opBoard_plan` |
| Property type/default | String, `"[]"` |
| Stock tablet item | `fieldlink_tablet` |

The property stores a serialized **versioned envelope**, not a filename: `[1, terrain, plan, stablePhaseIds]`. Terrain is the exact `worldName`. The plan is `[title, drawingStrokes, markers, phases]`; each phase is `[name, description, boundary]`. Polygon boundaries use `[x,y]` world-coordinate points. IDs must be nonempty, unique, up to 96 characters each, with exactly one ID per phase.

| Content | Limit |
| --- | --- |
| Operation or phase name | 80 characters |
| Phase description | 2,000 characters |
| Drawing strokes | 64, up to 64 points each |
| Markers | 96 |
| Phases | 24, up to 128 points per polygon |
| Serialized plan | 180,000 characters |
| Running operation registry | 128 operations |

No per-item Op Board config flag or automatic-publication module attribute is provided. Tablet equipment and authenticated roles supply normal access. Diagnostics use the shared **Enable RPT Debug** option in Configure Addons, default off.

## Code examples

### Create a private Eden module draft

Select exactly one Op Board Planner module and run this in the **Eden debug console**. It creates a demonstration phase around the map center; move the boundary to your intended mission area before use.

```sqf
private _c = worldSize / 2;
private _boundary = [
    [_c - 200, _c - 200], [_c + 200, _c - 200],
    [_c + 200, _c + 200], [_c - 200, _c + 200]
];
private _plan = ["Operation Example", [], [], [
    ["Assembly", "Assemble here before moving to the objective.", _boundary]
]];
private _file = [1, worldName, _plan, ["example-assembly"]];
private _modules = (get3DENSelected "logic") select {
    typeOf _x == "fieldlink_opBoardPlannerModule"
};
if (count _modules == 1 && {
    [_file] call fieldlink_fnc_tablet_plannerValidate
}) then {
    (_modules select 0) set3DENAttribute ["fieldlink_opBoard_plan", str _file];
};
```

Reopen **Open Op Board Planner**, review the phase, accept the attributes and save the mission. This replaces the selected module's draft. It does not spawn units, create objectives or publish an operation. Keep a phase's stable ID when editing that same phase; assign a new ID for a new phase.

### Export the selected module's draft

After accepting its attributes, select the same module and run locally in Eden:

```sqf
private _modules = (get3DENSelected "logic") select {
    typeOf _x == "fieldlink_opBoardPlannerModule"
};
if (count _modules == 1) then {
    private _raw = ((_modules select 0) get3DENAttribute "fieldlink_opBoard_plan") param [0, "[]"];
    private _file = parseSimpleArray _raw;
    if ([_file] call fieldlink_fnc_tablet_plannerValidate) then {
        private _result = ["write", "Operation Example", _file, false]
            call fieldlink_fnc_tablet_planFile;
        hint str _result;
    };
};
```

The result is `[success, message]`. The final `false` prevents replacing an existing file. Use the UI's confirmed replacement workflow when needed. `planFile` handles encoding and filesystem access but does not itself validate the plan schema, which is why the example validates first. The loaded native extension and a writable mod location are required.

### Open an exported file for private editing

Run locally on a client with an Arma UI, after Fieldlink initializes:

```sqf
private _result = ["read", "Operation Example"] call fieldlink_fnc_tablet_planFile;
if (_result select 0) then {
    private _file = _result select 1;
    if ([_file] call fieldlink_fnc_tablet_plannerValidate) then {
        [_file] call fieldlink_fnc_tablet_plannerOpen;
    } else {
        hint "Invalid plan or different terrain.";
    };
} else {
    hint format ["Could not read plan: %1", _result select 1];
};
```

This opens a private copy only. Publish through the authenticated planner controls. `plannerValidate` returns a boolean; it does not publish, assign roles, or test live reception by other clients. Do not write directly to the operation registry or replay internal upload chunks as an automatic startup-publication API.

## Troubleshooting

| Problem | Check |
| --- | --- |
| No published operations | Someone must publish to your side; Eden drafts and copied files do not publish automatically |
| Publication controls missing/rejected | Current Commander role and tablet, or assigned Zeus curator; Eden cannot publish |
| Save/publish blocked by outline | Confirm or clear the current polygon, then complete placement |
| Phase rejected | Self-intersection, duplicate adjacent points, insufficient area, point/content limits |
| File missing | Correct loaded mod's Op Boards folder, `.flop` file present, then Refresh files |
| File cannot open | Exact terrain match, valid schema, required marker addons |
| Export fails | Valid filename, write access, native extension available, existing file replacement policy |
| Private changes not visible to others | Exporting and saving do not publish; use Publish Changes and wait for confirmation |
| Current phase removed | Select a replacement current phase before publishing |
| Revision conflict | Preserve/export edits, publish separately, or reopen the latest live copy |
| Auto mode stays on an old phase | Outside all areas, overlapping current area, or waiting to leave respawn areas |
| Plan disappears after mission restart | Runtime registry is mission-scoped; load and publish the exported plan again |

## Version and verification

Checked against **0.1.0.236**, revision `86ce4d3`. Source, example signatures, links and formatting were reviewed. No new in-game test was run. Eden save/reopen, embedded map focus, cross-PC files, multiplayer publication/revisions, side filtering and dedicated/JIP remain runtime acceptance checks.

Source references:

- [Planner documentation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/docs/Systems/Op-Board-Planner.md), [module attributes](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/config.cpp), and [planner controls](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/ui/planner.html)
- [Plan validation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_opsValidate.sqf), [envelope validation](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_plannerValidate.sqf), and [polygon geometry](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_opsArea.sqf)
- [File API](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_planFile.sqf), [planner opening](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_plannerOpen.sqf), and [local workflows](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_planner.sqf)
- [Server authority](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_plannerServer.sqf), [revision/active-phase policy](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_plannerPublish.sqf), and [automatic phase selection](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_opsAdvance.sqf)
