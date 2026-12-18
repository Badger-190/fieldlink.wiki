# Custom Themes and Device Layouts

Fieldlink supports two independent addon interfaces:

- **Themes** change screen colors, fonts and frame artwork while retaining the existing layout.
- **Device layout providers** can rearrange live controls, supply replacement HTML, or implement native Tablet/Phone content.

Neither changes server permissions, radio transport, role assignments or equipment capabilities. Install the companion addon that supplies the desired theme/provider before selecting it.

## Select a theme or layout

1. Open the tablet and go to **Settings**.
2. Choose an installed **UI appearance** theme or **Device layouts** provider.
3. The tablet refreshes. Reopen radios, phone and music controls to apply their changed selection.
4. To return to standard appearance, choose **Built-in appearance**. For the normal global layout preference, choose **Fieldlink layouts**.

Selections are local and persist across missions in Fieldlink's encrypted settings. They are independent of each other and are not captured by named tablet setups. Registering an addon does not automatically select it, unless a carried/interacted item binds its provider. See [Tablet Settings and Saved Profiles](Tablet-Settings-and-Saved-Profiles).

An explicit theme overrides the account-specific tablet appearance while selected. Built-in appearance restores the applicable default/personal behavior. Removing a selected theme falls back to built-in visuals; its saved ID is retained for a later reinstall.

### Item-specific layouts

See [Custom Equipment](Custom-Equipment) for complete radio-family and device inheritance examples.

An item's `fieldlink_uiProvider` overrides the global picker. An invalid item binding falls back to the stock screen instead of using an unrelated global provider.

| Device | Provider selection |
| --- | --- |
| SR/LR radio | Selected physical radio's inherited CfgWeapons binding |
| Programmer | Carried bound Programmer item, otherwise selected radio's provider |
| Tablet, Phone, Signal Tool | Selected carried/assigned item with the matching inherited device capability |
| Music | Interacted speaker/vehicle CfgVehicles binding; a deployed speaker's original inventory-item binding takes precedence |
| Jammer | Interacted object's CfgVehicles binding |

For Tablet/Phone/Signal Tool, normal opening prefers bound equipment over an unbound stock item; multiple bound classes sort by classname. An integration can explicitly open a particular carried item. Removing the selected item closes its old interface/HUD; reopening resolves the remaining equipment.

### Recover the standard tablet

Use **Use Fieldlink layouts**, the native button outside a custom tablet browser, if its custom Settings page is unusable. It bypasses the item's tablet binding for the current opening and selects the stock global preference. Reopening an item-bound tablet can restore that item's interface.

Missing functions, incompatible API versions and missing/empty documents use stock paths. Browser documents must complete their ready handshake within eight seconds or the stock HTML is restored. Native-surface failures can also fall back to HTML. These checks do not undo arbitrary changes made by an addon callback or recover every engine error/hanging script.

## Theme config attributes

Register a uniquely prefixed class under `CfgFieldlinkThemes`, with `apiVersion = 1` and `displayName`. Declare `fieldlink_main` and any device/assets/fonts actually referenced as dependencies.

| Attribute | Use |
| --- | --- |
| `tabletTexture` | Tablet frame artwork |
| `srTexture`, `lrTexture` | SR/LR panel artwork |
| `programmerTexture` | Programmer frame artwork |
| `ink`, `muted`, `edge`, `accent` | Foreground, secondary text, borders and accent colors |
| `surface`, `panel`, `button` | Browser backgrounds/panels/buttons; some native programmer colors |
| `radioInk` | Native radio LCD text, entry and ear/speaker controls |
| `browserFont` | Font family available to the embedded browser |
| `nativeFont` | Registered CfgFontFamilies family for tablet/programmer native text |
| `radioFont` | Registered CfgFontFamilies family for radio text |

Colors are six-digit `#RRGGBB` strings. Font names permit letters, digits, spaces, underscores and hyphens, up to 80 characters. Native families must exist in CfgFontFamilies. Texture paths must resolve to existing files, normally absolute PBO paths. Existence checking does not verify correct PAA encoding.

Omitted or invalid fields use their individual defaults. Preserve frame dimensions, screen apertures, button positions and transparency: themes do not move hitboxes. BFT/camera browser layers must remain transparent over their native map/feed.

Theme hooks cover Tablet, SR/LR panels and Programmer. Phone/music interfaces, unrelated HUDs, map symbology, medical overlays, Eden/Zeus editors and 3D models retain their own presentation. Some semantic status colors stay fixed. This data-only API does not import arbitrary CSS, JavaScript or web fonts.

## Theme example

This is a minimal companion addon's `config.cpp` using only color/font fields:

```cpp
class CfgPatches {
    class myunit_fieldlink_theme {
        requiredVersion = 2.20;
        requiredAddons[] = {"fieldlink_main"};
        units[] = {};
        weapons[] = {};
    };
};
class CfgFieldlinkThemes {
    class myunit_night {
        apiVersion = 1;
        displayName = "My Unit Night";
        ink = "#E3F3FF";
        muted = "#B6CADB";
        edge = "#58778F";
        accent = "#83CFFF";
        surface = "#101923";
        panel = "#263E55";
        button = "#203145";
        radioInk = "#102000";
        browserFont = "Arial";
    };
};
```

Pack it as a separate addon with your own PBO prefix, load it, then select My Unit Night. To add custom artwork, place the PAA in that addon and add, for example, `tabletTexture = "\myunit\fieldlink_theme\tablet.paa";`, matching the actual prefix/path. The [complete source example](https://github.com/Badger-190/fieldlink/tree/86ce4d3/examples/ui_theme) demonstrates all hooks and packaging structure; it is not included as an installed theme in the core package.

Client-side selection of an installed theme:

```sqf
["select", "myunit_night"] call fieldlink_fnc_main_theme;
```

Use `""` for Built-in appearance. Reopen the device when selecting through script. Check storage errors; a valid selection does not prove its file was persisted successfully.

## Layout provider config attributes

Register a unique class under `CfgFieldlinkUIProviders`, with `apiVersion = 1`, `displayName`, and any supported screen classes: **SR, LR, Phone, Tablet, Music, Programmer, SignalTool, Jammer**. Unspecified screens retain stock behavior.

| Screen field | Contract |
| --- | --- |
| `layoutFunction` | Registered function called after core controls/handlers are created |
| `unloadFunction` | Optional cleanup function for provider-owned resources |
| `document` | Absolute PBO path to replacement HTML, supported for Tablet, Phone and Music |
| `renderer = "native"` | Fully native content surface, supported for Tablet and Phone |
| `nativeFunction` | Registered native content lifecycle/state callback |

Functions resolve by name through missionNamespace, normally registered in CfgFunctions. Config does not contain compiled function source. Providers are trusted installed addon code, not sandboxed scripts. Use your own class prefix to avoid load-order overrides.

### Layout callback and controls

`layoutFunction` receives `[display, screenName, context]`. Cleanup receives `[display, screenName, []]`.

| Screen | Context / useful controls |
| --- | --- |
| SR/LR | Empty context; state 15214, entry 15215, name 15216, ear 15217, speaker 15218 |
| Phone | Empty context; browser 15301; role tags for frame/actions/digits |
| Tablet | `[page]`; frame 17801, main 17850, secondary 17851, camera 17860; display variable `mapControls` |
| Music | Empty context; browser 7867 |
| Programmer | `[radioKind, tab, controlsGroup, stockWidth, stockHeight]`; display variables `programmerGroup`, `programmerToggle`, `programmerChildren` |
| SignalTool | `[isHUD, app]`; frame 15558, group 15551 |
| Jammer | `[interactedObject]`; map 15512 and native controls starting at 15501 |

Keep core controls and state variables alive, even if hidden. Reposition existing controls to retain their event handlers. Use absolute positions and repeat-safe callbacks; Programmer/Signal Tool hooks can run during refresh. Do not add duplicate handlers/timers on each call. Release provider resources during unload.

Changing radio/phone geometry also requires handling their stored drag geometry, otherwise dragging can restore the old layout. Move tablet maps, browser header/footer and camera layers together. The [full provider example](https://github.com/Badger-190/fieldlink/tree/86ce4d3/examples/ui_provider) demonstrates radio/phone rearrangement and stock-drag handling.

## Minimal layout and item-binding example

For an addon with PBO prefix `myunit\fieldlink_layout`, this registration changes the Programmer position while retaining stock controls. The Tablet entry recolors its existing frame and provides an item binding.

```cpp
class CfgPatches {
    class myunit_fieldlink_layout {
        requiredVersion = 2.20;
        requiredAddons[] = {"fieldlink_main", "fieldlink_tablet", "fieldlink_radios"};
        units[] = {};
        weapons[] = {"myunit_tablet"};
    };
};
class CfgFunctions {
    class myunit {
        class ui {
            class layout {
                file = "\myunit\fieldlink_layout\fn_layout.sqf";
            };
        };
    };
};
class CfgFieldlinkUIProviders {
    class myunit_console {
        apiVersion = 1;
        displayName = "My Unit Console";
        class Tablet { layoutFunction = "myunit_fnc_layout"; };
        class Programmer { layoutFunction = "myunit_fnc_layout"; };
    };
};
class CfgWeapons {
    class fieldlink_tablet;
    class myunit_tablet: fieldlink_tablet {
        displayName = "My Unit Tablet";
        fieldlink_uiProvider = "myunit_console";
    };
};
```

Save this as `fn_layout.sqf` at the matching PBO path:

```sqf
disableSerialization;
params ["_display", "_screen", "_context"];
if (_screen == "Tablet") then {
    (_display displayCtrl 17801) ctrlSetText
        "#(argb,8,8,3)color(0.16,0.19,0.24,1)";
};
if (_screen == "Programmer") then {
    _context params ["_kind", "_tab", "_group", "_width", "_height"];
    _group ctrlSetPosition [
        safeZoneX + safeZoneW * 0.66,
        safeZoneY + safeZoneH * 0.12,
        _width, _height
    ];
    _group ctrlCommit 0;
};
true
```

Choose My Unit Console in Device layouts to apply its Programmer hook. Giving a unit the custom tablet selects its Tablet provider automatically:

```sqf
this addItem "myunit_tablet";
```

To open that specific carried item locally:

```sqf
["myunit_tablet"] call fieldlink_fnc_tablet_open;
```

The inherited Tablet capability remains intact; phone/tablet items need no numbered identities. Load equipment-definition addons on server and clients. For custom SR/LR equipment, also define the separate radio family, `baseWeapon`, `ace_arsenal_uniqueBase`, and matching numbered subclasses. Do not reuse one unnumbered live radio identity for every player. The complete provider example includes that setup; custom LR backpack identity support is separate from this item-family interface.

Global client selection, independent of appearance:

```sqf
["select", "myunit_console"] call fieldlink_fnc_main_uiProvider;
```

Use `""` for the stock global preference. Reopen devices; item bindings can still override that preference.

## Replacement HTML and native surfaces

For HTML, a screen can declare `document = "\myunit\fieldlink_layout\tablet.html";`. Supply the actual file and implement the device's existing bridge, not only a visual mockup. Documents are loaded as data URLs, so use inline assets or data URLs rather than relative filesystem links.

- Tablet implements `window.Fieldlink.boot()`, `render(state)` and applicable page-specific updates. Its ready event is `[-1, 0]`.
- Phone implements `window.Phone.boot()` and `update(state)`; ready is `["ready", 0]`.
- Music implements `window.Player.boot()`, `update(state)` and `wheel(delta)`; ready is `["ready", 0]`.

Send events through `A3API.SendAlert(JSON.stringify([operation, value]))`. Preserve the exact types and encoded text arrays required by each operation. The stock documents and bridges linked below are the complete protocol reference. Retain permission-based controls, busy states, scrolling and recovery access; do not construct SQF from entered text.

For fully native Tablet/Phone content, register:

```cpp
class Tablet {
    renderer = "native";
    nativeFunction = "myunit_fnc_tabletUI";
};
```

This is a screen-registration fragment, not a working UI by itself. Register and implement the callback through CfgFunctions. It receives `[display, screenName, message, arguments, rootControl]`:

- `create`: arguments `[rectangle, viewName]`; build child controls inside the supplied root group.
- State messages: typed SQF values, such as Tablet `render` with `[state]`, `status` with `[text,busy]`, or Phone `update` with `[state]`.
- `destroy`: release owned resources. Children are removed with the root; tolerate repeated closing conditions.

Return `true` for handled or deliberately ignored messages. False/nil/exception can trigger stock HTML fallback. Do not send a ready event or add a separate polling loop for native surfaces; Fieldlink delivers initial and later state.

A native button can request the normal Tablet BFT page using its retained root reference:

```sqf
[_root, [0, "bft"]] call fieldlink_fnc_main_uiEvent;
```

The event boundary rejects stale/closed surfaces and retains normal local/server checks. Implement the complete controls and messages for every app your replacement exposes. Native rendering is available for Tablet/Phone, not an automatic native replacement for every device. Eden/Zeus editors and 3D item models are outside this interface.

## Validation and troubleshooting

| Problem | Check |
| --- | --- |
| Theme/provider absent from picker | Addon loaded, unique class ID, `apiVersion = 1` |
| Colors/fonts/textures fall back | Exact formats, configured font families, PBO paths and file availability |
| Theme selected but hitboxes unchanged | Themes retain geometry; use a layout provider for rearrangement |
| Global layout seems ignored | Selected item/object has its own provider binding |
| Custom HTML becomes stock | Missing/empty document or failed ready handshake |
| Native content becomes HTML | Missing callback or callback false/nil/exception |
| Layout jumps during dragging | Update or disable the stock radio/phone drag snapshot |
| Programmer duplicates controls | Make refresh callbacks repeat-safe and track provider-created controls |
| BFT/camera is obscured | Preserve transparent browser layers and coordinate map/feed geometry |
| Broken custom tablet Settings | Use the native Use Fieldlink layouts recovery button |

No new CBA setting or keybind is required for these APIs. Provider diagnostics use the shared default-off **Enable RPT Debug** option. Test native rendering, PAA assets, fonts, focus, input, scrolling, map/camera transparency, cleanup, item removal, switching/restart and multiple UI scales in Arma. A config parse or browser preview does not establish those results.

Checked against **0.1.0.236**, revision `86ce4d3`. Source, API signatures, links and formatting were reviewed. No new in-game test or example-addon build was performed for this wiki page.

Source references:

- [Theme resolver](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/main/functions/fnc_theme.sqf), [provider resolver](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/main/functions/fnc_uiProvider.sqf), [native surfaces](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/main/functions/fnc_uiSurface.sqf), and [native events](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/main/functions/fnc_uiEvent.sqf)
- [Tablet document](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/ui/tablet.html) and [bridge](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_web.sqf)
- [Phone document](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/phone/ui/phone.html) and [bridge](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/phone/functions/fnc_web.sqf)
- [Music document](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/speaker/player.html) and [bridge](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/speaker/functions/fnc_ui.sqf)
