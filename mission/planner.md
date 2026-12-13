---
title: Mission planner
lead: The ground planning screen — loadout, fuel, weight and performance, application, saved loadouts, and the data transfer cartridge (DTC).
keywords: [mission planner, loadout, planning, fuel, weight, performance, rearm, apply, apply to acft, config manager, export, import, json, save, pylons, fcr, iafs, dtc, route names, seat lock]
seats: [PLT, CPG]
---

## Access

The planner is opened with ACE interaction, with the aircraft on the ground (including a ship's deck or a platform) and stationary:

- within 15 m of the aircraft: **Interact → Mission Planner**; or
- in the aircraft: **Self-interact → Mission Planner**.

## Configuration tab

The planner opens on **Configuration**, for the aircraft's loadout. The **Waypoint/Hazards**, **Control Measures**, **Target/Threats**, **Areas/Zones**, **Lines** and **Routes** tabs build a [DTC](#dtc). **Communications** is not yet implemented.

The Hatchet cockpit cursor is paused while the planner is open.

| Section | Selection |
|---|---|
| Mission equipment | **US Army** or **UK Army** equipment. See [Variants and configuration]({{ '/aircraft/variants/' | relative_url }}). |
| FCR | Radar installed or not |
| IAFS / Magazine | The IAFS with 300 gun rounds, or the 1,200-round magazine |
| Pylons 1–4 | For each wing station: empty, an **M-261** rocket launcher with a rocket type in each zone, an **M-299** Hellfire launcher with a missile type on each rail, or a 230-gallon external tank |
| Cannon | Rounds, up to 300 or 1,200 |
| Fuel | Gallons in each tank: forward (155), aft (220), center (100, with the IAFS) and the external tanks fitted. The percentage fills forward and aft together, each to the same share of its capacity, then the center tank, then the external tanks |
| Tail number | The number painted on the tail |

Changing the radar, or exchanging the IAFS and magazine, is marked with a warning: it requires 300 seconds in Per Item mode.

## Weight and performance

For the pressure altitude and temperature at the aircraft's location, the planner calculates:

- **Weights**: empty, ammunition, current and maximum gross weight, and the weight that can be jettisoned, with the corresponding torque saving of 1% per 200 lb.
- **Torque**: maximum torque available dual engine (DE) and single engine (SE), continuous DE torque, and the torque to hover in ground effect (IGE) and out of ground effect (OGE). The DE power margin is the continuous torque remaining in an OGE hover; the maximum rate of descent OGE is derived from it.
- **Airspeeds and fuel**: maximum endurance and maximum range true airspeeds, each with its fuel flow; endurance of the fuel loaded at the maximum range fuel flow; and VSSE, current and after a jettison.

These values use the same aircraft data as the [PERF page]({{ '/displays/mpd/perf/' | relative_url }}). A loadout with no power margin is reduced before flight.

## Applying a configuration {#apply}

**Apply to ACFT** loads the aircraft with the planned configuration. It is lit yellow while the planner differs from the aircraft. A panel lists each step as it is made, with a progress bar, warnings and the result; **Cancel**, Esc or closing the planner stops the apply. A gun or fuel step stopped part way keeps what it had done.

The time required depends on the server's **Rearm Mode** setting ([Addon settings]({{ '/getting-started/settings/' | relative_url }})):

| Mode | Time |
|---|---|
| Instant | None |
| 30 Seconds | 30 seconds for the complete change |
| Per Item | 5 seconds per pylon station, 1 second per rocket, 5 seconds per 50 gun rounds, 300 seconds for the radar or the IAFS exchange, 30 seconds for the mission equipment, 10 seconds for the tail number, and fuel at the server's **Fuel Rate** (8 L/s by default) |

The rearm time displayed on the page is built from the same steps. If no fuel tank was changed in the planner, the aircraft's fuel is left as it is.

Unless the server allows otherwise, supplies are required within the server's **Source Distance** (25 m by default):

- **Ammunition, pylons and gun**: an ACE ammunition source, or a vehicle with Arma ammunition cargo. With limited ACE supply, the supply is consumed, and the **AMMO TYPES** list shows what the remaining supply buys.
- **Fuel**: an ACE fuel source, or a vehicle with Arma fuel cargo. Only the net increase is taken from it. If it holds less, the forward and aft tanks are filled first, then the center tank, then the external tanks.

**FARP Status** lists the sources in reach, or Not Required. With the server's **Rearm New Pylons** setting off, rocket and missile stations the apply fits or changes are fitted empty, fired rockets and missiles are not reloaded, and a notice under FARP Status says so; they are then rearmed by hand from an ammunition source.

Chaff and flares are restocked when an apply ends. Pylons set on the pilot's station in the editor, by Zeus or by a script are moved to the CPG's.

### In multiplayer

- The pilot applies from the pilot's seat, or anyone applies from outside the aircraft with no other player aboard. An apply from the CPG's seat of an aircraft another machine controls is refused.
- The apply waits until the machine controlling the aircraft also controls the CPG's turret, where the pylons and gun are. If that takes more than 30 seconds, nothing is changed and the panel says why.
- With the server's **Lock Seats During Pylon Changes** setting on (default), every seat is locked from the start of the apply until the new loadout has reached the server and the players near the aircraft, so nobody can get in and undo it. Each seat then gets back its previous lock. With the setting off, someone getting in stops the apply.
- After the last step the controls stay locked until the loadout has reached the other machines, up to 15 seconds. An Instant apply by the pilot can take approximately 6 seconds.

Refusals and warnings are displayed in the panel. If the planner has been closed, the result is displayed as a hint. Closing the planner with changes not applied asks to confirm (**Not Applied**); **Close Without Applying** discards them.

## Saved loadouts

**CONFIG MANAGER** opens the saved loadouts. **OWN** saves are kept in the player's Arma profile and are available in any mission; **MISSION** saves are shared with every player in the mission, including players who join later, until the mission ends.

| Button | Function |
|---|---|
| Save | Saves the planner's loadout under the name entered; a save of the same name is overwritten after a confirmation |
| Load | Loads the selected save into the planner. Loading a save that differs from the aircraft lights Apply to ACFT |
| Push to Mission | Saves the loadout to the mission |
| Delete | Deletes the selected save |
| Export | Puts the loadout in the text box and on the clipboard, as JSON: the pylons with their rocket counts, external tanks, gun rounds, mission equipment, tail number and the fuel in each tank. This is the format the editor's **Loadout Config** attribute takes |
| Import | Loads JSON pasted in the text box: an export, a saved loadout, or a loadout from the loadout website |

Only the player who saved a mission loadout can overwrite or delete it. Names may contain accented and non-Latin letters.

## Data transfer cartridge (DTC) {#dtc}

The DTC carries mission data into the aircraft: points, routes, lines, engagement areas, and priority fire and no fire zones. It is built on the planner's DTC tabs, uploaded to the aircraft, and loaded in the cockpit with MASTER LOAD on the [DTU page]({{ '/displays/mpd/dms/' | relative_url }}#dtu).

### Tabs

| Tab | Contents |
|---|---|
| Waypoint/Hazards | `W01`–`W50` |
| Control Measures | `C51`–`C99` |
| Target/Threats | `T01`–`T50` |
| Areas/Zones | 12 engagement areas, 8 priority fire zones and 8 no fire zones. NF ACTIVE sets MULTI or SINGLE, as on the [ZN page]({{ '/displays/mpd/tsd/' | relative_url }}#zn). |
| Lines | 15 lines: phase (PL), boundary (BL), FLOT, FLET and FSCL |
| Routes | Routes 1 to 10 |

Each tab has its list on the left and an Arma map on the right. On the **Routes** tab, **Route name** sets the selected route's name, up to five letters or numbers. The list sets each point's ident, free text (three characters), height above ground and order, or deletes it. A line's ident is its type, up to five characters in total.

### Map

| Action | Result |
|---|---|
| Right-click on an empty position | Adds a waypoint, hazard, control measure, target or threat (with its ident), a line (with its type), or an area, PF zone or NF zone. A new line is 2 km long east–west; an area or zone is a 1 km square. |
| Right-click on a point | Changes its ident, adds it to a route (a route with points is marked with a star), or deletes it |
| Right-click on a line, area or zone | Changes a line's type, inserts a point into a line of fewer than four points, or deletes it |
| Drag a list row onto the map | Places that point or shape |
| Drag a point or a corner | Moves it; a point released next to another snaps to it |
| Drag a line's center handle | Adds a corner |
| Drag, wheel, <kbd>W</kbd><kbd>A</kbd><kbd>S</kbd><kbd>D</kbd> | Pan and zoom |
| <kbd>Esc</kbd> | Closes a menu or cancels the current action |

A corner that would make an area's or zone's sides cross is rejected.

On the **Routes** tab, a route is selected, **Add Points** pressed, and points selected on the map, up to 50. **Remove Last** and **Clear** remove them.

The current route is selected in the cockpit on the TSD [route menu]({{ '/displays/mpd/tsd/' | relative_url }}#rtm). A DTC without route names leaves the aircraft's names as they are.

### DTC controls

| Button | Function |
|---|---|
| Name | Up to eight letters or numbers |
| OPEN DTC / SAVE DTC | Opens a saved DTC, or saves the current DTC to the profile |
| Upload to Acft | Uploads the DTC to the aircraft, ready for MASTER LOAD |
| Download from Acft | Opens the data the aircraft holds, to edit or save |
| DTC MANAGER | Saved and mission DTCs. **Push to Mission** shares a DTC with the mission; **Delete** removes one; **Export** and **Import** transfer a DTC as text |
| Clear DTC | Starts a new, empty DTC |

DTCs are saved per map: a save under a name already used on the map replaces it, while the same name on another map is a separate DTC. A DTC loads only into an aircraft on the map it was made for.

### Loading

1. Build the DTC; **Upload to Acft**.
2. DTU page – MASTER LOAD.
{: .steps}

MASTER LOAD loads the mission points first, then the DTC over them. A DTC with no points of a type, or no routes, leaves the mission's data in place.
