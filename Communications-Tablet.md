# Communications Tablet

The Fieldlink Communications Tablet combines friendly-force tracking, messages, organization, planning, and specialist tools. This guide covers the standard Fieldlink interface. Custom device layouts can present the same functions differently.

## Find an app

| Task | Apps and instructions |
| --- | --- |
| Track and communicate | [BFT](#blue-force-tracker-bft), [Messages](#messages), [personnel views](#my-squad-my-crew-and-my-flight), [Alerts](#alerts) |
| Gather information | [Intel Library](#intel-library), [Helmet Cameras](#helmet-cameras), [UAV](#uav) |
| Coordinate action | [Orders](#orders), [Support / JTAC / Forward Observer](#support-jtac-and-forward-observer), [Squad Medical](#squad-medical) |
| Organize and plan | [Leadership assignments](#leadership-assignment-apps), [Attachments & Engineers](#attachments--engineers), [OrBat](#orbat), [Op Board](#op-board), [Command Overview](#command-overview) |
| Personalize the tablet | [Settings and saved setups](#settings-and-saved-setups) |

## Open the tablet and log in

1. Carry a **Fieldlink Communications Tablet** (`fieldlink_tablet`) from your mission's equipment supply or Arsenal.
2. Press **Ctrl + Shift + T**. Rebind **Open communications tablet** under **Configure > Controls > Configure Addons > Fieldlink / Tablet**.
3. Choose **Infantry**, **Armor**, or **Air**, then select an available role.
4. Open an app from **Home**.

| Branch | Login roles |
| --- | --- |
| Infantry | Battlefield Commander, Platoon Leader, Squad Leader, Infantryman |
| Armor | Battlefield Commander, Platoon Leader, Vehicle Commander, Crewman |
| Air | Battlefield Commander, Squadron Commander, Flight Commander, Pilot |

The server controls role availability. Battlefield Commander capacity is shared across branches on the same side. A mission configured with **Squad Manager** can assign your branch, role, and duties automatically; those mission assignments take precedence over manual login and saved role choices.

Use **Home** to return to the app list and **Back** to retrace navigation during the current opening. Closing and reopening normally returns to your last permitted app for that mission session. This remembers the app, not every unsaved form or temporary selection.

## Why your app list may differ

Your current role, branch, applied roster duties, mission slots, and server settings determine access. Carrying a tablet or assigning a shortcut does not grant command, medical, or support permissions.

General apps include **Blue Force Tracker, Messages, Intel Library, UAV, Helmet Cameras, Alerts, OrBat, Op Board, Orders, and Settings**. Personnel views and specialist tools vary with your assignment.

- **Medic, RTO, Logistics, Artillery, and Engineer duties** come from applicable mission or roster assignments, not separate login roles.
- The optional server setting **Expanded tablet access for unassigned players** can expose additional tools. It does not make you a Battlefield Commander.
- A saved setup restores preferences and drafts; the current server still checks permissions.
- Settings shows your current BFT view and assignment status. If a role or duty is wrong, check with your leader or mission maker.

## Blue Force Tracker (BFT)

See [BFT and Map Markers](BFT-and-Map-Markers) for tracking rules, marker sharing, drawing/debrief visibility, settings and code examples.

Use BFT to navigate, view permitted friendly tracks, place markers, and display orders or operation plans.

1. Open **Blue Force Tracker**, then pan and zoom the map.
2. Use **Settings** to select Names, Squad, Groups, Vehicles, topographic-map display, and grid precision.
3. Double-click the map to open the marker menu. Choose the symbol/category and any formation or direction options, then complete the marker.
4. Select an existing marker to use the actions your role permits. Sharing targets depend on your formation and authority.

Friendly tracking is filtered on the server. Infantry personnel normally see their own squad; leadership and headquarters assignments add relevant formation-level information. Armor and Air views use their crew, platoon, flight, or squadron relationships. The map is not an unrestricted list of every friendly person.

New markers have formation audiences: squad markers initially stay with the squad, platoon-leader markers go to the platoon, and Battlefield Commander markers go to the side. Eligible leaders can share onward to the targets offered by the interface. OrBat assignments affect those audiences.

Use the map's drawing tools for freehand or straight-line annotations. Ordinary drawings, order routes, and private Op Board drafts have different audiences; do not assume everything you draw is side-wide. While selecting a location for an order or support request, double-click follows that task's picker rather than creating a normal marker.

If the server enables **All Units**, the toggle expands the view to same-side leadership markers, not every individual soldier. Friendly AI group tracking is another separate server option. Incoming-fire alerts mark the reporting friendly unit's location, not the enemy shooter's coordinates.

## Messages

See [Messages and Intel Library](Messages-and-Intel-Library) for delivery rules, limits, setup and code examples.

1. Choose an online same-side tablet user, a squad, or the side network.
2. Type a message, optionally attach your current position, and send it.
3. Select a received position attachment to open BFT at that location.

Messages allow up to **500 characters**. The Home badge shows unread messages; opening a conversation marks loaded messages read. Wait for send confirmation. If it times out, inspect history before resending. Leaving the page or closing the tablet discards unsent drafts.

Recipients do not need their screens open. Delivery targets the eligible online recipients at send time, so joining a squad later does not grant its old conversations. Mailboxes can survive reconnects within the same mission; mission restart clears them.

## My Squad, My Crew, and My Flight

See [Armor Crew and Platoon Management](Armor-Crew-and-Platoon-Management) for crew assignment, platoon links, type changes, setup attributes and scripting examples.

See [Flight and Squadron Management](Flight-and-Squadron-Management) for Air organization, templates, setup attributes and scripting examples.

These are read-only views of your current organization.

- **My Squad:** See the actual group leader and members, applied fireteams, and duties. Use the available message or BFT shortcuts for eligible squadmates.
- **My Crew:** See your Armor crew, commander, crew type, and linked platoon.
- **My Flight:** See your Air flight relationships. Air personnel can select their **Fixed Wing** or **Rotary** aircraft type for support routing.

These views show applied organization, not a leader's unsaved draft. Aircraft type and crew labels do not prove that a vehicle has suitable weapons, supplies, or passenger capacity.

## Intel Library

See [Messages and Intel Library](Messages-and-Intel-Library#read-the-intel-library) for diary integration, Communication Intel attributes and recordings.

Open **Intel Library**, select a title, and read the available entry. Use **Refresh** to discover newly available intel and the page controls to browse longer lists.

Entries can include unlocked communication intel and supported collected diary intel. Where an entry has a recording, use **Play recording**. **Stop audio** stops playback; leaving the app alone does not necessarily stop it. Mission diary formatting is displayed as readable text rather than executable diary links or embedded media.

The library respects access to the underlying intel. An empty library can simply mean that no eligible intel has been supplied or unlocked.

## Helmet Cameras

See [UAVs and Helmet Cameras](UAVs-and-Helmet-Cameras) for equipment setup, eligibility, configuration and code examples.

1. Give the intended source a **Fieldlink Helmet Camera** (`fieldlink_helmetCamera`) in their inventory.
2. Enable **Picture-in-Picture** in your Arma video settings.
3. Open **Helmet Cameras** and select an available squad member.
4. Choose **Stop viewing** to end the feed.

Sources must be alive, on your side, in your actual Arma group, and carrying the camera item. The source does not need a particular helmet or their own tablet. Self-view and eligible AI squadmates are also supported.

Leaving the app or closing the tablet stops the feed. Losing the source, equipment, or group eligibility makes it unavailable. This is a live view; the app does not record footage or add zoom, thermal, or night-vision controls.

## UAV

See [UAVs and Helmet Cameras](UAVs-and-Helmet-Cameras#use-the-uav-app) for the complete workflow and additional drone-class settings.

The UAV app lists eligible friendly drones for your selected branch:

| Branch | Default drone category |
| --- | --- |
| Infantry | Darter-style quadcopters |
| Armor | Unmanned ground vehicles |
| Air | Unmanned aircraft other than those quadcopters |

Mission settings can add compatible drone classes. Drones need a resolved friendly side, normally through their AI crew.

Select a drone to inspect its condition, fuel, distance, and operator information. **Locate on BFT** shows a position snapshot. **Connect** links your terminal, and **Open terminal** closes the tablet and opens Arma's native UAV interface. **Disconnect terminal** releases the connection.

A compatible UAV terminal must be equipped in the GPS slot. Fieldlink does not supply one, override mission connection restrictions, or force another operator out of a control seat. This app uses the native terminal for flying, cameras, waypoints, and weapons; it does not embed another UAV camera screen in the tablet.

## Alerts

Alerts collects items such as orders, support updates, mass-casualty notifications, and command announcements.

Open an alert to read it, locate its position, or follow its detail link. **Mark as read** clears its unread state. Use **Acknowledge** where offered to send the relevant acknowledgment; reading an alert alone is not the same action.

Order responses belong in **Orders**, and support responses belong in **Support**. Leaders can approve or decline an assigned RTO's specialty-change request directly from its alert. Alert locations and counts are snapshots of the event, not automatic live tracking.

## Orders

See [Orders and Support Requests](Orders-and-Support-Requests) for full workflows, exact permissions, settings and code examples.

All tablet roles can open Orders to read orders they are entitled to see. Issuing orders requires the appropriate authority: Infantry squad leadership, Infantry platoon leadership, Battlefield Commander, or the applicable expanded squad-management permission.

To issue an order:

1. Choose an eligible recipient or formation and an order type, such as Move, Hold, Defend, Attack, Regroup, or Withdraw.
2. Add instructions where offered.
3. Use **Choose on BFT**, double-click the location, and return to the draft.
4. Add any supported route information and send the order.

Recipients use **Acknowledge**, **Unable**, or **Complete**. The sender can inspect individual responses and cancel their own order. Eligible original recipients can share a squad order onward through the provided action.

Completing an order removes its live target/route for that recipient. **Replay Order** and **Debrief** display permitted history without changing its status. Order history is mission-scoped, including reconnect recovery, rather than part of a saved personal setup.

## Support, JTAC, and Forward Observer

See [Orders and Support Requests](Orders-and-Support-Requests#request-support) for detailed forms, provider eligibility, queue handling and mission setup.

Support coordinates requests with **human providers**. It does not spawn air strikes, create supplies, or automatically aim and fire artillery.

RTO permissions can offer CAS, Medevac, Transport, Air Resupply, Ground Resupply, and artillery fire missions. With split specialties enabled, **JTAC** handles air requests and **Forward Observer** handles artillery and ground resupply. Assigned medics can request Medevac when enabled by the server. Eligible pilots and assigned logistics/artillery personnel receive their applicable tasks.

To request support:

1. Open Support or your specialty app and choose an available request type and provider.
2. Fill in the form. The server can require detailed CAS and Medevac forms.
3. Select the required map locations and confirm them. Returning from the map does not send the request.
4. Review the draft and press **Send**.
5. Follow its status and replies. Cancel or reassign when necessary using the available controls.

Providers explicitly accept queued tasks or mark them **Unable**. Completing ordinary support tasks is a provider action. Artillery uses its own exchange, including adjustments, fire commands, crew replies, and the observer's **End Mission**. A typed timing instruction is not an automatic scheduler.

Eligible air and artillery recipients can **Pin to screen** for a compact request display after closing the tablet. Artillery recipients can also **Add to Artillery Computer** to show local request-location markers; the crew still aims and fires manually.

No provider in the list may mean no eligible player is logged in or assigned. Vehicle names and Available/Busy labels do not validate ammunition, equipment, or capacity. With split RTO specialties, changes require the current leader's approval through Alerts.

## Squad Medical

See [Squad Medical and MASCAL Alerts](Squad-Medical-and-MASCAL) for display meanings, provider support, casualty counts, settings and code examples.

Squad Medical is available through Medic capability or the server's applicable expanded-access policy. It shows eligible squad patients and read-only condition details.

Select a patient to inspect their status and supported injury readings. Vanilla, ACE, KAT, and ACM adapters expose different information. Missing readings show **N/A**; old readings are marked stale. The tablet does not treat injuries, open a treatment menu, or grant medical abilities.

Use **MASCAL** to notify eligible same-side medics of a mass-casualty situation. The notification contains a server-derived position and casualty-count snapshot. Its tone and volume have separate controls in Settings. Treat the display's colors as Fieldlink gameplay indicators, not the medical mod's own triage tags.

## Leadership assignment apps

| App | Typical owner | What it changes |
| --- | --- | --- |
| Squad Assignment | Infantry Squad Leader | Squad roster, fireteams, colors, and duties |
| Platoon Headquarters | Infantry Platoon Leader | The leader's headquarters personnel |
| Command Team | Battlefield Commander | The commander's personnel roster |
| Manage Crew | Armor Vehicle Commander | Crew members, name, and Tank/Artillery/Mechanized type |
| Manage Platoon | Armor Platoon Leader | Links eligible crews beneath the platoon |
| Manage Flight | Air Flight Commander | Links pilots into a flight |
| Manage Squadron | Air Squadron Commander | Links flights beneath a squadron |

Use the app's player or formation directory to fill its roster, by selecting entries or dragging where supported. Choose names, team colors, and duties as appropriate, then use **Apply squad**, **Apply headquarters**, or **Apply assignments** to commit the change.

**Save roster** or **Save template** preserves a draft/template. It does not apply it. Loading a saved template also requires applying it after reviewing current eligibility.

Applying Infantry personnel or Armor crew assignments can change actual Arma groups. Platoon links and Air organization do not merge everyone into one group. Mission-managed slots can block manual regrouping. Medic/RTO and other duty labels grant the applicable tablet access, not equipment or new ACE treatment powers.

### Attachments & Engineers

See [Attachments and Engineers](Attachments-and-Engineers) for exact role/roster requirements, BFT behavior, configuration limits and code examples.

Eligible roster managers reach **Attachments & Engineers** from their assignment app. Infantry squad leaders can attach eligible Mechanized crews; either leader can detach them. The link shares relevant BFT positions without merging groups. Tank and Artillery crews are not Mechanized attachments.

Leaders can assign Engineer / Recovery duty to eligible personnel or crews. The **Engineer** app lets those players advertise **Repair, Rearm, Recovery, and Refuel** services. These are service labels, not automatic repairs or inventory checks. Eligible engineer positions are shown to friendly tablet users.

## OrBat

See [OrBat and Squad Management](OrBat-and-Squad-Management) for the full player guide, Eden module attributes, role limits and code examples.

OrBat is the side's organizational directory: **Company > Platoon > Squad/Crew/Flight > Members**. Select a formation to drill down; use **Up one level** or **Companies** to navigate back.

All logged-in same-side tablet users can browse. Battlefield Commanders can manage companies and formation assignments. Eligible platoon leaders can edit their own formations within the server's branch and ownership rules. Missions can also preconfigure the hierarchy with Eden's OrBat Manager.

OrBat relationships affect formation audiences and command routing. They are not personal saved preferences, and placing someone in a displayed hierarchy does not itself grant a command login role.

## Op Board

Everyone with a logged-in tablet can browse published operations for their side.

1. Open **Published operations** and select an operation.
2. Read its phase descriptions and choose **View phase** or **Add phase to BFT**.
3. Use **Add all phases** to show the full plan, or **Follow commander phase** to follow the commander's selection.
4. **Auto from here** follows the phase area you occupy, including backward travel. Overlaps retain the current phase; outside all areas retains the last phase. Death/respawn does not advance it. This changes your overlay, not the commander's phase for everyone.

Battlefield Commanders can create or edit private plans using **Full-map planner / Load file**. Build the plan with markers and drawings, define and name polygon phase areas, then save and publish deliberately. Private changes do not update the live operation until publication.

The full-map planner supports **Save Draft**, **Save As / Export**, loading private drafts, and explicit publication. Portable `.flop` files live in **Op Boards** beside the Fieldlink DLL and can be shared with another mission maker on the same terrain. They are separate from saved tablet setups. Editing a published operation creates a private copy until **Publish Changes**.

Marker rotation defaults to **Ctrl + drag** and Op Board marker resizing to **Alt + drag**, with rebindable controls under Fieldlink / Tablet and on-screen alternatives. The planner is also available through Eden and Zeus. See [Op Board](Op-Board) for authoring, publication, module attributes and code examples.

## Command Overview

See [Command Overview and Announcements](Command-Overview-and-Announcements) for permissions, audiences, acknowledgment tracking, setup attributes and scripting examples.

The current implementation exposes Command Overview to leadership roles across Infantry, Armor, and Air. Battlefield Commanders receive a side-wide overview; other leaders receive information scoped to their own formation.

Use it to inspect personnel/leadership entries, locations, active orders, and outstanding support, with links into BFT and Orders. This is a summary of shared records, not an automatic readiness assessment.

Battlefield Commanders can send announcements to the offered side, branch, formation, or individual audience and inspect acknowledgments. Recipients acknowledge through Alerts. Merely having Command Overview does not grant a non-BFC leader the ability to send those announcements or publish an operation.

## Settings and saved setups

See [Tablet Settings and Saved Profiles](Tablet-Settings-and-Saved-Profiles) for settings controls, named-save behavior, storage, configuration and code examples.

Settings lets you:

- Change branch or request another role when the mission permits it.
- Assign apps to the tablet's six physical **F1-F6 function buttons**.
- Configure map layers and **6-, 8-, or 10-digit** grid display.
- Choose message, alert, MASCAL, and command tones with independent volume controls.
- Select available device layouts and applicable presentation options.
- Save settings or create named setups for different servers and roles.

For a named setup, enter a name under **Saved tablet setups** and choose **Save named setup**. Select a saved entry and **Load selected setup** to restore it. Saving the same name replaces that setup and retains its previous file as a backup.

Named setups contain role/preferences, the current squad draft, and saved tablet templates. They do not export shared messages, OrBat state, or published operations. Loading checks current permissions and role capacity; applying group assignments remains a separate step.

Files use Fieldlink's encrypted **saves** folder beside the DLL and are tied to the Windows account. They support moving between servers on that machine/account, not portable exchange with another account. Use Op Board export for portable operation plans.

## Common questions

**Why will the tablet not open?** Confirm you are alive, carrying a usable tablet, and have closed another active dialog. Check the binding and whether EMP has disabled the device.

**Why is an app missing or a shortcut locked?** Check your current branch, authenticated role, assigned duties, mission-managed slot, and server settings. A shortcut or saved setup does not unlock an app.

**Why can I not see every friendly unit?** BFT visibility depends on role, equipment, relationships, and server policy. It is intentionally different from the OrBat directory.

**Why is my camera list empty or its picture blank?** Check same-group membership, the source's Helmet Camera item, source availability, and your Picture-in-Picture setting.

**Do radio jammers block the tablet?** Current tablet synchronization, messages, orders, announcements, and support are separate from radio jamming. EMP can disable supported tablet equipment; that is a different system.

**Does closing the tablet save everything?** No. Use the relevant Save/Apply/Send/Publish action. Last-app reopening does not guarantee preservation of unfinished drafts.

## Mission-maker and addon-author examples

### Equip a tablet and camera

Place this in an Eden unit's **Init** field, with enough free inventory space:

```sqf
if (local this) then {
    this addItem "fieldlink_tablet";
    this addItem "fieldlink_helmetCamera";
};
```

The camera item is optional. Equipment alone does not grant command permissions, create a UAV crew, or bypass app role checks. This is initial equipment, not a respawn-loadout system.

### Example company and squad setup

1. Create your grouped playable units, for example a platoon HQ group and two infantry squads.
2. Place **Systems > Fieldlink > OrBat Manager**, one per company. Open **Edit Company Roster**, choose the receiving side, create an Infantry platoon, and select the existing HQ and squad groups. Each group can appear only once.
3. Click **Use roster**, accept the module attributes, and save. OrBat needs no synchronization lines. The editor saves group variable names, so recheck selections after renaming groups or copying compositions.
4. Place a **Squad Manager** for a squad. Synchronize it to that squad's leader, or select its group inside the assignment editor. Optionally synchronize its matching OrBat Manager; branch and side must agree.
5. Configure slot labels, tablet roles, fireteam colors, medic/RTO/fireteam-leader flags, and artillery/logistics duties. Add squad frequency presets, for example PRI `45.0` and ADD `46.0`, with optional four-digit codes. Both frequencies must fit the same supported radio band.
6. Choose **Use assignments**, confirm the module attributes, save, and start a new mission to apply the configuration.

OrBat describes formations; Squad Manager provisions slots and squad presets. Assigning an HQ group alone does not grant a command role. Give the required tablet equipment and verify the intended role/app access in the mission. Keep generated group/unit variable names intact.

Current carried-radio programmers show personal channels only. Squad Manager still registers scoped preset records, but those records do not appear as personal channels or automatically retune radios. See [OrBat and Squad Management](OrBat-and-Squad-Management#squad-radio-preset-limitation) for this limitation and the complete setup guide.

### Custom tablet items and opening a specific item

This fragment belongs inside **CfgWeapons** in your separate addon:

```cpp
class fieldlink_tablet;
class mytag_tablet: fieldlink_tablet {
    displayName = "My Communications Tablet";
    fieldlink_uiProvider = "mytag_console";
};
```

Declare `fieldlink_tablet` as an addon dependency. Register `mytag_console` as a real UI provider, or omit that property to retain the normal layout selection. Tablet items do not need the numbered identity pools used by radios.

From a **local player script**, after the player carries that item and Fieldlink has initialized:

```sqf
["mytag_tablet"] call fieldlink_fnc_tablet_open;
```

This selects the carried device; it does not grant it or bypass permissions. The equivalent handheld phone call is `["fieldlink_phone"] call fieldlink_fnc_phone_open;` when carried. Use the regular configurable controls for normal play. See [Configuration and Scripting](Configuration-and-Scripting) for complete provider/theme examples and packaging.

## Version and verification

Checked against **0.1.0.236**, December 18, 2026. This guide was verified against the active app list, role/access code, and current implementation notes. No Arma session was run for this documentation update. Embedded UI behavior, multiplayer permissions, camera/UAV operation, medical adapters, saved-state restoration, and dedicated/JIP workflows retain outstanding runtime checks.

Source references: [tablet interface and app list](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/ui/tablet.html), [role capabilities](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_capabilities.sqf), [assignment access](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_access.sqf), [command permissions](https://github.com/Badger-190/fieldlink/blob/86ce4d3/addons/tablet/functions/fnc_commander.sqf), and [development handoff](https://github.com/Badger-190/fieldlink/blob/Dev/docs/Technical/Development-Handoff.md).
