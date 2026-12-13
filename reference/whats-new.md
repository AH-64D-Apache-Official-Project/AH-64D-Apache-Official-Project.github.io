---
title: What's new in 3.0
lead: The big changes since 2.2.8, the last full release, with links to where each is explained.
keywords: [whats new, new, changes, release, 3.0, helisim, ihadss, helmet, tpm, rmap, video, radial, minigames, rfi, radar jammer, hidas, cmds, suspension, sound, multicrew, mission planner, manual]
---

> Version 3.0 needs **HeliSim Core 1.6.0** or later (the HeliSim Dev Branch until 1.6.0 is released) and **CBA_A3 3.16** or later. See [Installation]({{ '/getting-started/installation/' | relative_url }}).
{: .note}

The first sections are new since the 2.3 release candidates. [Also new since 2.2.8](#since-228) lists what those pre-releases added.

## Flying

- **HeliSim Core.** The flight model and the aircraft systems (engines, electrics, hydraulics, fuel, rotor) now come from the separate HeliSim Core mod, which must be loaded, in place of the flight model built into the mod. See [HeliSim flight model]({{ '/flying/flight-model/' | relative_url }}).
- **Flight control modes** run on HeliSim Core's flight management computer. Attitude hold selects position, velocity or attitude hold by ground speed, and heading hold blends into turn coordination. See [Flight control modes]({{ '/flying/flight-control/' | relative_url }}).
- The main and tail rotors can now be **destroyed**. See [Damage and failures]({{ '/aircraft/damage/' | relative_url }}).
- **Overstress**: HeliSim provides stress damage; overstressing the aircraft (over-g) results in component loss. See [Overstress]({{ '/aircraft/damage/' | relative_url }}#overstress).
- **HeliSim Core 1.6.0**: one flight model for everyone, with separate cyclic and pedal bindings for the keyboard, HOTAS/gamepad and mouse. Keyboard and mouse fly the cyclic as a rate command, auto pedal and auto taxi work on the ground, and the environment is set by the server and follows the time of day. See [Addon settings]({{ '/getting-started/settings/' | relative_url }}#helisim).
- **Wheels and suspension** in HeliSim: the parking brake and the tail wheel lock now work. See [Wheels and suspension]({{ '/flying/flight-model/' | relative_url }}#wheels).
- **New engine sound**, driven by HeliSim's engine and rotor state, with a light-off boom, an engine-out sound and blade slap; the rotors turn at HeliSim's rotor speed. See [Sound and rotor]({{ '/aircraft/engines/' | relative_url }}#sound).
- The [PERF page]({{ '/displays/mpd/perf/' | relative_url }}) shows the same figures in both crew stations, and the [mission planner]({{ '/mission/planner/' | relative_url }}) calculates weight and performance from HeliSim's data, at the current pressure altitude and temperature.

## Helmet and symbology

- A new **IHADSS helmet**, now the AH-64D pilot's default headgear. It is required to fit the HDU and for head tracking.
- **New helmet symbology**: four flight modes (transition, cruise, hover and bob-up), the CPG's weapon symbology, missile constraints, the rocket steering cursor and the high action display. See [IHADSS]({{ '/displays/ihadss/' | relative_url }}).
- The PNVS video fills the HDU, and the CPG can display TADS video on it. Either crew station can take the PNVS or the TADS FLIR as its night vision sensor. See [Night vision]({{ '/targeting/nvs/' | relative_url }}).

## Sensors and targeting

- **Range sources**: laser, radar, navigation, manual and automatic, shown on the HAD. Targets can be **stored** along the sight's line of sight. See [Sights and acquisition]({{ '/targeting/sights/' | relative_url }}).
- The **laser spot tracker** finds someone else's laser spot and turns the TADS onto it. See [Laser]({{ '/targeting/laser/' | relative_url }}).
- The radar gains **TPM** (terrain profile) and **RMAP** modes. In TPM, **C SCP** draws the terrain profile and obstacles on the helmet. See [Fire control radar]({{ '/targeting/fcr/' | relative_url }}).
- The TADS **image auto tracker** (IAT) holds the TADS on a vehicle, a man or a point, with offset track and a polarity switch. See [TADS]({{ '/targeting/tads/' | relative_url }}#iat).
- **Priority fire and no fire zones** sort the radar's targets: targets in the active PF zone come first, and those in an active NF zone are hidden. See [Fire control radar]({{ '/targeting/fcr/' | relative_url }}#zones).
- The FCR page's **TGT** stores radar targets as target points, one at a time or all at once, and **ZOOM** enlarges part of the GTM scope. See [FCR]({{ '/displays/mpd/fcr/' | relative_url }}#tgt).
- A **radial menu** for the sight, the TADS, the radar, the laser spot tracker and the symbology. See [Radial menu]({{ '/targeting/radial/' | relative_url }}).
- The **RFI** receives the radars pointed at the aircraft, with bearings on the ASE page, TSD and FCR scope, as an acquisition source, and for an FCR **cued search**. See [RFI]({{ '/weapons/ase/' | relative_url }}#rfi).
- **FCR Continuous Scan** has its own binding, and the radar transmits only while scanning. RMAP has **ZOOM**. See [Fire control radar]({{ '/targeting/fcr/' | relative_url }}).
- In multiplayer, the other crew station's **TADS picture** stays on the aim point, and **A3TI** works in the TADS again. See [TADS]({{ '/targeting/tads/' | relative_url }}).

## Weapons

- **Each crew station holds and fires its own weapon**, at the same time as the other; the pilot can fire with a player CPG. Hellfires need the trigger held for 1 second. See [Weapon action switch]({{ '/weapons/was/' | relative_url }}).
- The **M255A1 and M261 rockets** burst at the set range, with damage worked out for each flechette and submunition. All rockets launch along their pods. See [Hydra 70 rockets]({{ '/weapons/rockets/' | relative_url }}#fuzed).
- The **AGM-114N** blast reaches people behind walls and inside the building it hits. See [AGM-114 Hellfire]({{ '/weapons/hellfire/' | relative_url }}#blast).
- **Survivability**: a radar jammer for US aircraft, the British CMDS with MAN, SEMI and AUTO, a more realistic RLWR, and ACE radar missiles that chaff, clutter and low flight can defeat. See [Survivability (ASE)]({{ '/weapons/ase/' | relative_url }}).
- Radar Hellfires are **powered and aligned** before they can be fired. See [AGM-114 Hellfire]({{ '/weapons/hellfire/' | relative_url }}#rf).
- With the gun in FXD, a reticle marks where it will hit. See [IHADSS]({{ '/displays/ihadss/' | relative_url }}#gun-fxd).
- **ALT LAUNCH** stops the gun firing straight after a rocket or missile launch. See [Weapon action switch]({{ '/weapons/was/' | relative_url }}#inhibits).

## MPDs

- The **VIDEO page** shows the TADS, the PNVS or either crew station's helmet symbology. See [VIDEO]({{ '/displays/mpd/video/' | relative_url }}).
- The **ENG page** marks the engines' actual torque and TGT limits, counts down the time left in each time-limited range, and shows the immediate action steps for a warning. See [ENG]({{ '/displays/mpd/eng/' | relative_url }}).
- An **MPD cursor** for each crew station, on its own bindings, presses buttons and picks points and targets off the TSD and FCR pages. See [Using the MPDs]({{ '/displays/mpd/' | relative_url }}#cursor).
- The **TSD** gains FRZ, PAN, ZOOM and CAQ, and the **ZN** page for drawing priority fire and no fire zones. It draws lines and engagement areas, and COORD lists them. See [TSD]({{ '/displays/mpd/tsd/' | relative_url }}).
- **Games** on the MPD, for the long wait on the ground. See [MPD games]({{ '/displays/mpd/games/' | relative_url }}).
- The VIDEO page can show the **FCR RMAP or TPM picture** as the underlay. See [VIDEO]({{ '/displays/mpd/video/' | relative_url }}#fcr-underlay).
- The TSD **route menu** selects, deletes and reverses ten named routes, and SHOW adds radar obstacles and the low priority radar targets. See [TSD]({{ '/displays/mpd/tsd/' | relative_url }}#rtm).
- The **UFD** loads when power comes on. See [Up-front display]({{ '/displays/ufd/' | relative_url }}).

## Missions

- The **mission planner** applies loadouts with a progress panel and Cancel, sets each fuel tank, exports and imports loadouts as JSON for the editor's Loadout Config attribute, and locks the seats while a loadout is applied. See [Mission planner]({{ '/mission/planner/' | relative_url }}#apply).
- The [mission planner]({{ '/mission/planner/' | relative_url }}#dtc) builds a **DTC** on a map: points, routes, lines, engagement areas and zones, saved, shared with the mission or passed on as text, and loaded in the cockpit with MASTER LOAD.

## Manual

- This manual is built into the mod and opens offline from the ACE interaction menu. See [Installation]({{ '/getting-started/installation/' | relative_url }}#in-game-manual).

## Also new since 2.2.8 {#since-228}

These came in the 2.2.9, 2.2.91 and 2.3 pre-releases:

- The **mission planner**, for loadout, fuel and performance on the ground. See [Mission planner]({{ '/mission/planner/' | relative_url }}).
- A more detailed **fuel system**, with leaking cells, and a new FUEL page. See [Fuel system]({{ '/aircraft/fuel/' | relative_url }}).
- **Transmission and gearbox damage** that grows with torque, with their own oil pressure cautions. See [Damage and failures]({{ '/aircraft/damage/' | relative_url }}).
- Radar Hellfires can be fired with a **TADS handoff**, without the radar. See [AGM-114 Hellfire]({{ '/weapons/hellfire/' | relative_url }}#rf).
- **Shot-at** markers on the TSD and FCR pages, and the TSD's [COORD]({{ '/displays/mpd/tsd/' | relative_url }}#coord) page for reviewing stored data.
- The **VERS** page, which checks the mod's files are intact. See [DMS]({{ '/displays/mpd/dms/' | relative_url }}).
- Air defense classification for **PRACS** and **PRACS SLA**. See [Compatibility]({{ '/mission/compatibility/' | relative_url }}).
- Stores loaded onto the wrong crew station or mixed on one station are corrected. See [Rearm and refuel]({{ '/mission/rearm/' | relative_url }}#pylon-rules).
- Translations of the mod's text, apart from the MPDs, into more languages.

For the full list of changes, see the [releases on GitHub]({{ site.links.github }}/releases).
