---
title: Aircraft survivability equipment (ASE)
lead: The warning receivers, the radar frequency interferometer, the radar and IR jammers, chaff, flares and the British countermeasure dispenser system, by mission equipment fit.
keywords: [ase, survivability, rlwr, radar warning, laser warning, missile warning, mws, rfi, radar frequency interferometer, emitter, radar jammer, rjam, jam, chaff, flares, ir jammer, cmds, hidas, consent, emergency, countermeasures, sam, aaa, threats]
seats: [PLT, CPG]
---

## Equipment

| | US equipment | British equipment (HIDAS) |
|---|---|---|
| Radar and laser warning receiver (RLWR) | Yes | Yes |
| Radar frequency interferometer (RFI) | With the radar | Yes (the radar is always fitted) |
| Radar jammer | Yes | |
| IR jammer | Yes | |
| Chaff | 30 | 64 |
| Flares | | 32 in each of two pods, left and right |
| Missile warning system (MWS) | | Yes |
| Countermeasure dispenser system (CMDS) | | MAN, SEMI or AUTO |

The equipment fit is selected in the editor or the [mission planner]({{ '/mission/planner/' | relative_url }}); see [Variants and configuration]({{ '/aircraft/variants/' | relative_url }}). All ASE requires DC power. The threat picture is aircraft common: both crew stations display and hear the same threats.

## Activation

US equipment, after start-up, on the [ASE page]({{ '/displays/mpd/ase/' | relative_url }}):

1. `R6`{: .vab} RLWR – On. A tone sounds when the receivers come on.
2. `T1`{: .vab} CHAFF – ARM.
3. `R1`{: .vab} IRJAM – On.
4. `B5`{: .vab} STBY – Select, to warm up the radar jammer.
5. AUTOPAGE (`L3`{: .vab}–`L6`{: .vab}) – Select the threat level.
{: .steps}

British equipment has no power switches: the RLWR and the MWS come on with DC power. On the ASE page:

1. `L1`{: .vab} CMDS MODE – MAN, SEMI or AUTO.
2. `R1`{: .vab} AUTOPAGE and `R2`{: .vab} VOICE – Select the threat levels.
{: .steps}

The RFI is on at power-up.

## Warning receivers

### Radar warning

The RLWR detects radar emitters within approximately 8 km. Each threat is displayed on the ASE page, and on the TSD and around the FCR scope when selected, at its bearing, and announced by voice with its type, clock position and state.

| State | Meaning | Voice |
|---|---|---|
| Search | The radar is searching. | Once, on first detection |
| Acquisition | The radar has acquired the aircraft. | On transition to acquisition |
| Track | The radar is tracking the aircraft and can fire. | On transition to track |
| Launch | A radar-guided missile has been launched. | "Missile launch", with direction |

- At most 7 threats are displayed, counted and announced: by mode, then those still detected before those lost, then nearest.
- A new threat is displayed in bold for 3 seconds. A lost threat remains dimmed at its last bearing for 10 seconds, and is not announced again if it returns in the same mode.
- The RLWR bearing is approximate. Each threat's bearing is in error by up to 25°, usually much less, and keeps that error while it is displayed. The symbol, its tracking line and the voice clock position all use it.
- Threat symbols are not deconflicted: threats at close bearings overlap.

Threat identification depends on the vehicle's configuration. Vehicles from mods with [compatibility]({{ '/mission/compatibility/' | relative_url }}) support are identified by type (for example SA-6, ZSU-23); any other vehicle with a radar is identified as a generic search radar.

### Laser warning

The RLWR also warns when a laser designator or rangefinder illuminates the aircraft, with a voice message and direction.

### Missile warning

With British equipment, the MWS detects any missile or rocket approaching the aircraft within 4 km, guided or not, and announces "missile" with its direction. Its missile symbol replaces the launcher's launch symbol on the ASE page. The RLWR detects a radar launch from further away than the MWS detects the missile, so the launch symbol is displayed first. The MWS is the only warning of an IR-guided missile.

Aircraft with US equipment receive no warning of an IR-guided missile; the IR jammer operates without cueing.

## Radar frequency interferometer (RFI) {#rfi}

The RFI is fitted on the radar mast, with the radar. `L2`{: .vab} RFI on the ASE page switches it on and off.

- It receives the radars the RLWR receives: radars pointed at the aircraft within 8 km, and radars acquiring, tracking or launching on it.
- Bearings within 135° of the radar antenna's direction are fine, within 1°; behind, they are coarse, within 10°.
- It has no range. Up to 10 emitters are listed, ranked: radars acquiring, tracking or launching on the aircraft, then air defense, then the rest; within each, by mode and then the order first received.
- An emitter not received for 30 seconds is dimmed, and after 90 seconds dropped.

RFI symbols are displayed on the ASE page, on the TSD (SHOW RFI THREATS) and around the FCR scope. Each symbol is the emitter's type characters, fine or coarse, with a homeplate on the No. 1 emitter, a box for acquisition and track, flashing for launch, and inverse video for the selected emitter.

| Use | |
|---|---|
| Selecting an emitter | `R4`{: .vab} CAQ on the ASE page or the TSD, then Cursor Enter on the emitter with the [MPD cursor]({{ '/displays/mpd/' | relative_url }}#cursor) |
| Acquisition source | RFI in the [ACQ list]({{ '/targeting/sights/' | relative_url }}#acq), with TADS or HMD as the sight: the bearing of the selected emitter, or of the No. 1 emitter |
| Cued search | {% include key.html id="fza_ah64_fcrCued" %}: the radar performs a scanburst on the No. 1 emitter. See [RFI cued search]({{ '/targeting/fcr/' | relative_url }}#cued) |

A damaged radar fails the RFI: `RFI FAIL`{: .mpd} is displayed on the HAD, and the `RFI FAULT`{: .mpd} advisory.

## Radar jammer {#radar-jammer}

US equipment only. The radar jammer is controlled with `B4`{: .vab} OFF, `B5`{: .vab} STBY and `B6`{: .vab} OPER on the ASE page. It warms up for 3 minutes after leaving OFF; OPER selected during the warm-up transmits once it is warm. While the jammer is on, `L5`{: .vab} JAM on the TSD changes it between STBY and OPER.

While it transmits, a bolt flashes on the ASE page ownship icon and the `RDR JAM ON`{: .mpd} advisory is displayed.

In OPER, a radar acquiring or tracking the aircraft starts a barrage over a cone ahead of the aircraft:

- Radars in the cone are jammed in range bands. The nearer the nearest radar, the more often the radars burn through.
- A jammed radar, and the datalink it feeds, are held off for the jam and then restored. A launcher fed only over the datalink is jammed while its side's radars are.
- Other AH-64Ds' radars in the cone can be jammed, and cannot scan until the jam ends.
- A jammed radar drops off the RLWR like any lost threat, and is announced again when it returns.

Radios ahead of the aircraft are also jammed: at full strength within 6 km, fading out by 9 km, where the terrain gives line of sight. With TFAR, the radios' range is reduced; with ACRE, the signal is weakened. Static is heard over the radio, and chat messages are scrambled.

## Countermeasures

| Countermeasure | Effective against | Release |
|---|---|---|
| Chaff | Radar-guided missiles | {% include key.html id="fza_ah64_chaffConsent" %}. US: one cartridge, with chaff at ARM. British: two cartridges in MAN, or by the CMDS |
| Flares (British) | IR-guided missiles | {% include key.html id="fza_ah64_flare" %}: a pair in MAN, or the emergency program; or by the CMDS |
| IR jammer (US) | IR-guided missiles | Continuous once the jammer displays OPER. Its decoys leave alternately left and right of the tail, one a second |

Chaff is not effective against IR-guided missiles, and flares are not effective against radar-guided missiles. A launch call from the RLWR indicates a radar-guided missile; a missile call from the MWS without a preceding launch call indicates a probable IR-guided missile. Arma's own **Countermeasures** binding has no function in the aircraft.

With ACE, a radar-guided missile can lose a helicopter:

- **Ground clutter**: a slow target is lost when the radar beam meets the ground around or behind it. A turning rotor is still seen occasionally.
- **Chaff**: chaff within the radar's resolution cell can draw the missile off. It works best with little closure between the missile and the aircraft, and not at all from 150 m/s of closure. Turning the threat onto the beam improves it.
- **Low flight**: close to the ground, the missile's aim is pulled below the target.

The chaff and flares remaining are displayed on the ASE page. A planner apply restocks them; see [Rearm and refuel]({{ '/mission/rearm/' | relative_url }}#countermeasures).

### Countermeasure dispenser system (CMDS) {#cmds}

British equipment. `L1`{: .vab} CMDS MODE on the ASE page selects:

| Mode | Function |
|---|---|
| MAN | {% include key.html id="fza_ah64_chaffConsent" %} dispenses chaff and {% include key.html id="fza_ah64_flare" %} a pair of flares. |
| SEMI | When the MWS declares an incoming missile, `CMDS CONSENT`{: .mpd} is displayed on the UFD and the HAD, with a tone. {% include key.html id="fza_ah64_chaffConsent" %} gives consent and the program is dispensed. While a threat is still incoming, consent is asked again 2 seconds after the program ends. |
| AUTO | The program is dispensed 0.5 to 0.9 seconds after the MWS declares an incoming missile, and again while a threat is still incoming: 1.5 seconds after a radar program ends, 2.5 seconds after an IR program. |

In SEMI and AUTO, {% include key.html id="fza_ah64_flare" %} dispenses the emergency program.

| Program | Dispensed |
|---|---|
| IR threat | Three bursts of 3 flares, 0.45 seconds apart |
| Radar threat | 2 chaff, then 1 chaff and 2 flares, then 2 chaff, 0.45 seconds apart |
| Emergency | Four bursts of 4 flares and 1 chaff, approximately 0.5 seconds apart |

A threat within 30° of the nose or the tail is answered from both pods; otherwise from the side facing it. The flare and chaff counts on the ASE page turn yellow at half and red when empty.

The RLWR voice volume is set with **RLWR volume Knob** in [Addon settings]({{ '/getting-started/settings/' | relative_url }}).
