---
title: Rearm and refuel
lead: Changing the aircraft's loadout and fuel in the editor and in the field, and the pylon loading rules.
keywords: [rearm, refuel, pylons, loadout, ace, ammo truck, fuel truck, zeus, farp, countermeasures, chaff, flares, repair]
seats: [PLT, CPG]
---

## Rearm methods

| Location | Method |
|---|---|
| Editor | The aircraft's **Pylons** attribute, with its presets, and the **Loadout Config** attribute. See [Variants and configuration]({{ '/aircraft/variants/' | relative_url }}). |
| Field, with ACE | An ACE ammunition source (ammunition vehicle or container) near the aircraft; ACE interaction with the aircraft opens the ACE pylon screen. |
| Mission planner | The complete loadout and fuel, applied in one action, from an ACE or Arma ammunition and fuel source within the source distance, or with none if the server allows. See [Mission planner]({{ '/mission/planner/' | relative_url }}#apply). |
| Zeus | With Zeus Enhanced, Zeus can edit the pylons. |

The radar, the IAFS and the 1,200-round magazine are installed with ACE actions and parts crates, or in the planner. See [Variants and configuration]({{ '/aircraft/variants/' | relative_url }}#in-the-field).

## Pylon rules {#pylon-rules}

Each of the four wing stations has four slots. A loadout that breaks the following rules is corrected automatically, with a message in system chat:

- The first slot of a station sets its load. With the first slot empty, the station's other slots are cleared.
- A station carries rockets or Hellfires, not both. With Hellfires in the first slot, rockets on that station are removed, and the reverse.
- Wing stores belong to the CPG's turret, from which both crew stations fire them. Stores loaded to the pilot's turret (by the editor, Zeus or a script) are moved to the CPG's, with their rounds. In the editor this happens as they are set. In a mission it is done while the aircraft has at most one crew member; with both seats occupied, the crew is told that rockets and missiles cannot fire, and the stores move when one crew member gets out.

The slots of a rocket station are the launcher zones; see [Hydra 70 rockets]({{ '/weapons/rockets/' | relative_url }}#launchers-and-zones).

## Fuel

The aircraft is refueled from any ACE fuel source, or with the mission planner, which can set each tank. The [FUEL page]({{ '/displays/mpd/fuel/' | relative_url }}) displays the quantity in each cell. External tanks are loaded on the wing stations as stores.

With the server's **Lock Seats During Pylon Changes** setting on, any pylon change (the planner, Zeus or a script) locks the seats until it has reached the other machines, so a crew member getting in cannot undo it. The lock of a change made outside the planner ends at most 30 seconds after it was taken; a planner apply's lock lasts until the apply ends.

## Countermeasures {#countermeasures}

Chaff, and flares on aircraft with British mission equipment, are restocked when a loadout is applied with the mission planner. See [Survivability (ASE)]({{ '/weapons/ase/' | relative_url }}).

## Repairs

Repairing the aircraft (ACE repair, Zeus or a script) also refills the fire extinguisher bottles, the hydraulic reservoirs, the accumulator and the battery, and clears engine chip, oil pressure and failure faults. See [Damage and failures]({{ '/aircraft/damage/' | relative_url }}).
