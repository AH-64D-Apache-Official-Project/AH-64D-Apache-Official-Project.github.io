---
title: ASE page
lead: Aircraft survivability equipment — the threat indications on the ASE footprint, and the controls for the warning receivers, the RFI, chaff, the IR and radar jammers, or the British CMDS.
keywords: [ase, rlwr, rwr, lwr, radar warning, laser warning, rfi, emitter, chaff, flares, ir jammer, radar jammer, rjam, mws, cmds, hidas, voice, autopage, caq, threats]
seats: [PLT, CPG]
redirect_from:
  - /mpd-ase.html
---

The ASE page is selected from the TSD (`T2`{: .vab} ASE), the WPN page or the MENU page. Detection and countermeasures are described in [Survivability (ASE)]({{ '/weapons/ase/' | relative_url }}).

{% include fig.html id="mpd-ase" %}

## Threat indications

The ownship icon is in the center of the ASE footprint, the circular area in the center of the page, nose up. Each RLWR threat indication is displayed on the ASE footprint at its bearing relative to the ownship, with a symbol that identifies the threat and indicates its mode:

| Mode | Meaning |
|---|---|
| Search mode | The radar is searching. |
| Acquisition mode | The radar has acquired the aircraft. |
| Tracking mode | The radar is tracking the aircraft and can fire. |
| Launch mode | A radar-guided missile has been launched. The symbol flashes. |
| Laser | The aircraft is being ranged or designated by a laser. |
| Missile | British equipment only: the missile warning system has detected an approaching missile or rocket. The symbol flashes. |

From tracking mode upward, including laser and missile, a dashed yellow line is displayed between the ownship icon and the threat symbol. A new threat is bold for 3 seconds; a lost threat is dimmed at its last bearing for 10 seconds. At most 7 RLWR threats are displayed. With US equipment their number is displayed beside RLWR; with British equipment the threat count is boxed at the top right (ASE).

With British equipment, threats are also placed on rings around the ownship by mode; launches and missiles are on the track ring and flash.

With the RFI on, RFI emitters are displayed around the footprint at their bearing; see [RFI]({{ '/weapons/ase/' | relative_url }}#rfi).

The heading status window at the top displays the aircraft heading; the window at the bottom, the bearing to the active waypoint (blank with none). While the radar jammer transmits, a bolt flashes on the ownship icon.

## Buttons: US equipment

| Button | Label | Function |
|---|---|---|
| `T1`{: .vab} | `CHAFF`{: .mpd} | Modes the chaff dispense system between SAFE and ARM; ARM is required to dispense chaff |
| `T2`{: .vab} | | TSD page |
| `L2`{: .vab} | `RFI`{: .mpd} | RFI on or off, with the radar fitted |
| `L3`{: .vab}–`L6`{: .vab} | `SRH` `ACQ` `TRK` `OFF` | AUTOPAGE threshold: when a new RLWR threat is detected in the selected mode, or a threat transitions to a higher mode, the right MPD changes to this page, unless an MPD in the crew station already displays it. A laser designating the aircraft is treated as above track. |
| `R1`{: .vab} | `IRJAM`{: .mpd} | IR jammer on or off. The IR jammer displays WARM for two seconds, then OPER. |
| `R4`{: .vab} | `CAQ`{: .mpd} | Cursor acquisition: Cursor Enter on an RFI emitter selects it. Requires the RFI on and a sight other than FCR |
| `R6`{: .vab} | `RLWR`{: .mpd} | RLWR on or off; a tone sounds when it is powered on |
| `B1`{: .vab} | | MENU page |
| `B4`{: .vab}–`B6`{: .vab} | `OFF` `STBY` `OPER` | Radar jammer mode; see [Radar jammer]({{ '/weapons/ase/' | relative_url }}#radar-jammer). STBY or OPER is marked during the 3-minute warm-up |

The CHAFF status window below the ownship icon displays the chaff cartridges remaining.

CHAFF MODE, UTIL and 360 are not simulated.

> The RLWR, chaff and the IR jammer are off or SAFE at power-up and are selected on after start-up. Without DC power the RLWR turns off and chaff reverts to SAFE.
{: .note}

## Buttons: British equipment

| Button | Label | Function |
|---|---|---|
| `T2`{: .vab} | | TSD page |
| `L1`{: .vab} | `CMDS MODE`{: .mpd} | MAN, SEMI or AUTO in turn; see [CMDS]({{ '/weapons/ase/' | relative_url }}#cmds) |
| `L2`{: .vab} | `RFI`{: .mpd} | RFI on or off |
| `R1`{: .vab} | `AUTOPAGE`{: .mpd} | AUTOPAGE threshold, as for US equipment: SRCH, ACQ, TRCK or OFF in turn |
| `R2`{: .vab} | `VOICE`{: .mpd} | The lowest threat mode announced by voice: SRCH, ACQ, TRCK or OFF in turn |
| `R4`{: .vab} | `CAQ`{: .mpd} | As for US equipment |
| `B1`{: .vab} | | MENU page |

The RLWR and MWS are on whenever DC power is available. The flare counts for the left and right pods and the chaff count are displayed on the page, each boxed, with the flare (FL) and chaff (CH) totals; each count turns yellow at half and red when empty.

RVW and UTIL are not simulated.
