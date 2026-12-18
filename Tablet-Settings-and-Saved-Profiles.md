# Tablet Settings and Saved Profiles

Tablet **Settings** controls personal shortcuts, map presentation and notification audio. **Saved tablet setups** keeps named combinations of tablet preferences and local roster templates for later use.

Saved roles and permission lists are not authority. The server still decides your login, duties, formation access and available apps. Loading a setup does not apply its rosters or restore a mission's operational history.

## Adjust tablet settings

1. Open the tablet, log in and select **Settings**.
2. Set the F1-F6 app shortcuts, map options, grid precision and notification choices.
3. Use the audio **Preview** buttons to check your local notification levels.
4. Press **Save settings** to save the current role, preferences and squad/headquarters draft.
5. Use **Load previous settings** to restore that saved profile through the current server's permission check.

| Control | What it changes |
| --- | --- |
| F1-F6 | Apps opened by the tablet's function buttons; locked/unavailable apps remain restricted |
| Names | Map name-label preference |
| Squad, Groups, Vehicles | Corresponding normal BFT display-layer preferences |
| Topo map | Topographic map preference |
| Grid precision | 6 digits / 100 m, 8 digits / 10 m, or 10 digits / 1 m |
| Text message tone / Text volume | Personal incoming-message sound |
| General alert tone / Alert volume | Personal general-alert sound |
| MASCAL tone / MASCAL volume | Personal mass-casualty alert sound |
| Command order tone / Command order volume | Personal command notification sound |

Text messages offer four tones. General, MASCAL and Command selectors offer ten. Each volume offers Mute or 20, 40, 60, 80 and 100 percent. These do not change radio voice, music volume or other players' audio.

Map layers change presentation, not intelligence permissions. Some special tracks and All Units behavior have separate rules. Grid precision changes the displayed coordinate precision, not the accuracy of the underlying position. See [BFT and Map Markers](BFT-and-Map-Markers).

### Roles and branches

Use **Change role** or **Change branch** for permitted login changes. The Settings access summary reports the current BFT view and assignment context.

Mission-managed slots retain their configured role; loading a file or choosing a shortcut does not override it. If a saved limited role is occupied, restoration can fall back to Infantryman, Crewman or Pilot for the saved branch. Review the resulting role and permissions rather than assuming the saved identity was granted.

### Appearance and layouts

See [Custom Themes and Device Layouts](Custom-Themes-and-Device-Layouts) for full authoring attributes, item binding and provider examples.

- **UI appearance** selects an installed compatible appearance theme. **Built-in appearance** uses Fieldlink's built-in theme.
- **Device layouts** selects an installed compatible layout provider. **Fieldlink layouts** selects the standard provider preference.
- **Use Default Theme**, when offered to an eligible account, switches its account-specific appearance to the standard theme.

Appearance/layout choices are shared local Fieldlink preferences and save through their own selection handlers. They are not part of the named tablet snapshot. A custom equipment item's `fieldlink_uiProvider` can override the global layout selection. Custom tablet layouts have a **Use Fieldlink layouts** recovery button that also forces the stock tablet layout for the session.

## Save a named setup

1. Finish your current tablet preferences and save any desired Armor/Air templates in their management apps.
2. In **Settings > Saved tablet setups**, enter a **Save name**.
3. Press **Save named setup** and check the status message.
4. To replace that setup later, save using the same name. The previous encrypted file is retained as a backup.

Names accept **1-48 printable ASCII characters**. The UI trims outer whitespace. Up to **128 names** are indexed. A name such as `Coop Server - Medic` is a label, not an automatic server binding or a new role. The current UI has no named-setup delete/rename control.

### Load a named setup

1. Choose a **Saved setup** in Settings or on the initial branch-selection screen.
2. Press **Load selected setup**.
3. If **Permissions missing** appears, review the list. **Load settings anyway** continues with the currently allowed access; **Cancel** returns to branch selection.
4. Verify the resulting role, shortcuts and map/audio preferences.
5. Load/apply any formation template separately in its appropriate app, after checking the people and mission context.

Named loading first replaces the tablet-related local cached save/template values, then runs the role restoration workflow. Canceling that permission screen is not a rollback of the cached template replacement. Save important current work under its own name before switching setups. Loading is not an automatic application of saved crew or squad membership.

## What is saved?

| Data | Behavior |
| --- | --- |
| Role, branch, tablet preferences and saved permission context | Saved with the profile; permissions are rechecked on restore |
| Current squad/headquarters draft | Captured by Save settings and named saving; does not apply the group assignment |
| Existing saved squad, Armor and Air templates | Included among tablet-prefixed local values in a named setup |
| Unsaved live Armor/Air editor drafts | Not automatically captured; use their Save template controls first |
| Shared appearance and device-layout selection | Separate local Fieldlink preferences, not named tablet snapshot contents |
| Radio settings/plans, phone and music preferences | Use their own save/settings workflows; not named tablet snapshots |
| CBA addon options | Remain CBA settings; not replaced by a tablet profile |
| Applied mission formations, OrBat, Op Board, messages, orders, support and announcement history | Server/runtime records, not a saved tablet setup |

An old template can contain unavailable people or apps. Reapplying checks current identities, side and role. Save files do not grant Medic, RTO, Engineer, Commander or formation-management authority.

## Save files and recovery

Fieldlink creates a **saves** directory beside the loaded `fieldlink_x64.dll`. It stores encrypted `.flsave` files, with encoded names, and preserves the previous file as `.bak` on replacement. The general settings file indexes named tablet setups; each named setup has its own file.

Encryption uses Windows DPAPI for the current Windows account. The implemented workflow does not provide portable export/import to another account or computer. Do not treat the encoded files as editable SQF or plaintext configuration.

Legacy Fieldlink values are imported from the Arma profile only when the new settings file is missing. The old profile values remain untouched; migration becomes durable on a successful save. This does not shrink an existing Arma profile.

If the main settings file cannot be read or validated, saving is disabled for that session to preserve it. Named loading also requires available writable storage. A missing/damaged named profile reports an error rather than restoring it. If the file saved but the name index failed to update, the status asks you to retry saving. Keep the original files/backups when investigating an error; the UI does not offer automatic backup restoration.

## Config attributes and settings boundaries

There is no dedicated Saved Profiles Eden module or CBA option for the 128-name limit or storage directory. The stock item is `fieldlink_tablet`. Mission roles belong to **Squad Manager** (`fieldlink_squadManagerModule`, serialized `fieldlink_slotPlan`), while server access options live under **Configure Addons > Fieldlink Tablet**. See [OrBat and Squad Management](OrBat-and-Squad-Management).

| Addon integration | Relevant config |
| --- | --- |
| Cosmetic appearance | `CfgFieldlinkThemes`, with `apiVersion = 1`, `displayName`, supported colors, fonts and device textures |
| Alternate device layout | `CfgFieldlinkUIProviders`, `apiVersion = 1`, and device-specific provider configuration |
| Item-specific layout preference | `fieldlink_uiProvider` on the equipment's CfgWeapons class |

Themes are data-only appearance definitions. Layout providers are addon integrations and require actual registered layouts/documents/functions; selecting a name does not create an implementation. Neither bypasses server permissions. Shared **Enable RPT Debug** is default off and controls Fieldlink-authored diagnostics.

## Code examples

### Give a unit a tablet

In its Eden init field, with sufficient inventory space:

```sqf
this addItem "fieldlink_tablet";
```

### Validate a profile without applying it

Run locally after Fieldlink initializes:

```sqf
private _prefs = [
    ["home", "bft", "messages", "orders", "alerts", "settings"],
    true, true, true, true, true,
    8,
    [0, 0],
    [3, 3],
    [0, 5],
    [1, 4]
];
private _profile = [
    [2, "Infantryman", _prefs, "Infantry", []]
] call fieldlink_fnc_tablet_profile;
hint format ["Profile structure valid: %1", _profile isNotEqualTo []];
```

The profile is `[version, role, preferences, branch, savedPermissions]`. Preferences are `[sixAppIDs, names, squad, groups, vehicles, topo, gridDigits, [textTone, alertTone], [textVolume, alertVolume], [mascalTone, mascalVolume], [commandTone, commandVolume]]`.

Tone indices start at zero. Volume values are 0-5, so `3` is 60 percent and `4` is 80 percent. The validator returns a normalized copy or `[]`; it does not save, apply or request any role. Saved permission strings remain informational and never grant access.

### Save and restore through the tablet workflow

Run locally with the tablet open and idle after initialization, from an explicit player action:

```sqf
["save"] call fieldlink_fnc_tablet_action;
```

This is the current-profile Save settings action. To restore later:

```sqf
["restore"] call fieldlink_fnc_tablet_action;
```

Restore is asynchronous and may show a missing-permissions screen. It does not bypass login checks. Use the normal UI if you have just changed function-button selectors, since its Save handler collects those controls before invoking the action.

### Save or load a named setup

With the tablet open and idle, save the current configuration:

```sqf
["save", "Coop Setup"] call fieldlink_fnc_tablet_saves;
```

To load that indexed setup later:

```sqf
["load", "Coop Setup"] call fieldlink_fnc_tablet_saves;
```

Saving an existing name overwrites that named snapshot with backup retention. Loading replaces local tablet save/template values before checking the saved role. Do not run these actions in automatic loops or as server-side mission persistence. Check the tablet status; a function returning is not proof the file was saved successfully.

### Register a simple appearance theme

In a companion addon's config, alongside its normal CfgPatches/dependencies:

```cpp
class CfgFieldlinkThemes {
    class MyUnitTheme {
        apiVersion = 1;
        displayName = "My Unit";
        accent = "#7FA66A";
        ink = "#E5ECD9";
        surface = "#172019";
        panel = "#243127";
        button = "#344738";
    };
};
```

Load the addon, then choose **My Unit** under UI appearance. Colors must be `#RRGGBB` strings; missing properties use the normal fallback. Other recognized keys include `muted`, `edge`, `radioInk`, `browserFont`, `nativeFont`, `radioFont`, `tabletTexture`, `srTexture`, `lrTexture` and `programmerTexture`. Texture files must exist; native font names must be valid configured families.

To select an already installed theme through its client API:

```sqf
["select", "MyUnitTheme"] call fieldlink_fnc_main_theme;
```

Use `""` for Built-in appearance. Reopen the tablet to view the change. This writes the shared appearance preference, not a named tablet snapshot.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Saved app is locked | Current server role/duty; shortcut restoration does not grant access |
| Saved commander role changed | Server role limit or mission-managed slot |
| Settings changed but were not retained | Use Save settings or Save named setup and check the result |
| Loaded setup did not assign the squad | Local templates and live Apply are separate |
| Armor/Air draft missing from named save | Save its template in the management app before saving the named setup |
| Theme unchanged after named load | Shared theme/layout preferences are outside the named tablet snapshot |
| Custom layout remains after selecting stock preference | Item-specific provider may override it; use the tablet recovery button |
| Save name rejected | 1-48 printable ASCII characters and maximum 128 indexed names |
| Saves unavailable or damaged | Check reported storage error, DLL location and file access; preserve existing files |
| Copied files do not load elsewhere | Account-bound encryption; no portable export/import workflow |
| No sound in one category | Its independent volume may be muted; use its Preview |

## Version and verification

Checked against **0.1.0.236**, revision `86ce4d3`. Source, API signatures, links and formatting were reviewed. No new in-game testing was performed. Save/restart/load, legacy migration, file-permission failures, custom themes/layouts and restoring across different server permissions remain runtime checks.

Source references:

- [Named setup storage](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_saves.sqf), [profile schema](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_profile.sqf), [save/restore actions](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_action.sqf), and [restore responses](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_response.sqf)
- [UI controls](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/ui/tablet.html), [UI handlers](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_web.sqf), and [server role checks](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_server.sqf)
- [Storage namespace/migration](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/main/functions/fnc_storageNamespace.sqf), [file transport](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/main/functions/fnc_storageFile.sqf), [encrypted native storage](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/main/native/save_store.hpp), [theme config](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/main/functions/fnc_theme.sqf), and [layout providers](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/main/functions/fnc_uiProvider.sqf)
