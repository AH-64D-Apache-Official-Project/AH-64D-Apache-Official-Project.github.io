---
title: Addon settings
lead: The options the AH-64D and HeliSim add to the Arma addon options, and their function.
keywords: [settings, cba, addon options, mouse, keyboard, gamepad, sticky, auto pedal, auto taxi, environment, volume, radial, rearm, seat lock, fuel rate]
redirect_from:
  - /Settings.html
---

The settings are under **Esc → Options → Addon Options**: the aircraft's under **AH-64D Official Project**, the flight model's under **BradMick's HeliSim**. The tabs select client, mission or server settings. A value forced by the server or mission overrides the client setting.

## AH-64D Official Project

### UI

| Setting | Default | Function |
|---|---|---|
| Show Popup Intro | On | Displays the introduction pop-up on entering an aircraft. |
| Show Vanilla Targeting Information | On | Arma lock boxes and target markers. Requires a game restart. |

### Coms Panel

| Setting | Default | Function |
|---|---|---|
| Master volume Knob | 3 | Volume of the cockpit voice warnings and tones, 0 to 5. |
| RLWR volume Knob | 3 | Volume of the radar and laser warning receiver, 0 to 5. |

### TADS Controls

| Setting | Default | Function |
|---|---|---|
| NV Cycle Include DTV | On | The **Night vision** binding also selects the DTV, in addition to white-hot and black-hot FLIR. |
| NV Cycle Include DVO | On | The **Night vision** binding also selects the DVO. |
| TADS input ignores the detached cursor | Off | With TADS video on the HDU, the aim input slews the TADS and LMC while the Hatchet detached cursor is on. Holding the cursor key stops TADS input. |
| LMC Sensitivity | 0.5 | Gain of the aim input on the [linear motion compensator]({{ '/targeting/tads/' | relative_url }}#lmc). |

### Radial Menu

| Setting | Default | Function |
|---|---|---|
| Stick dwell time | 0.8 s | Time a radial menu direction binding must be held on a sector to select it. |
| Keep open after selecting | Off | The [radial menu]({{ '/targeting/radial/' | relative_url }}) remains open after a selection. |

### Animations

| Setting | Default | Function |
|---|---|---|
| Control Input Animations | On | Animates the cockpit cyclic and collective with control inputs. |
| Air Data Probe Animations | On | Animates the air data probe vanes with the airflow, including rotor wash. Server setting. |
| Rotor Swashplate Animations | On | Animates the swashplate, blade pitch and tail rotor. Server setting. |

### Mission Planner

Server settings, set by the mission maker or server administrator. The server's values apply to every player.

| Setting | Default | Function |
|---|---|---|
| Rearm Mode | 30 Seconds | Time to apply a loadout from the [mission planner]({{ '/mission/planner/' | relative_url }}): **Instant**, a fixed **30 Seconds**, or **Per Item**, a time for each change; see [Applying a configuration]({{ '/mission/planner/' | relative_url }}#apply). |
| No Ammo Source Required | On | Pylons and the gun can be changed without an ammunition source within the source distance. |
| No Fuel Source Required | On | Fuel can be changed without a fuel source within the source distance. |
| Source Distance | 25 m | How far an ammunition or fuel source can be from the aircraft for the planner to use it, 5 to 50 m. |
| Fuel Rate | 8 L/s | The rate the planner refuels and defuels at in Per Item mode. |
| Lock Seats During Pylon Changes | On | Locks every seat while a planner apply, or any other pylon change (Zeus, a script), reaches every machine, so nobody can get in and undo it. Off: someone getting in stops an apply. |
| Rearm New Pylons | On | The planner loads the rockets and missiles it fits. Off: rocket and missile stations it fits or changes are fitted empty and are rearmed by hand from an ammunition source, and fired rockets and missiles are not reloaded. The gun and external tanks are not affected. |

### Debug

| Setting | Default | Function |
|---|---|---|
| Weapon Fire Debug Log | 0 | Writes weapon triggers, fire requests and shots to the RPT log, 0 (off) to 3, for troubleshooting. |

## BradMick's HeliSim {#helisim}

These settings determine how the flight model responds to control inputs.

There is one flight model for every player. The control scheme is chosen by the bindings: the keyboard, HOTAS/gamepad and mouse each have their own cyclic and pedal bindings in **HeliSim Flight Controls** (see [Controls and bindings]({{ '/getting-started/controls/' | relative_url }}#flight-controls)), and the settings below adjust them.

### Control scheme

| Controls | Settings |
|---|---|
| Joystick, throttle and pedals | The HOTAS bindings. **Keyboard/Gamepad & Mouse Auto Pedal** is ignored while the HOTAS pedal bindings have the pedals. |
| Springless or force-feedback joystick | As above, plus **Springless Cyclic** (and **Springless Pedals** for springless pedals). |
| Keyboard | The keyboard bindings. **Keyboard/Gamepad & Mouse Auto Pedal** and **Keyboard & Mouse Auto Taxi** are on by default. |
| Gamepad | The HOTAS/Gamepad pitch and roll bindings on the sticks, and the Keyboard/Gamepad pedal bindings on buttons, worked by auto pedal. |
| Mouse | The mouse bindings, with **Mouse Sensitivity** as required. |

### Options

| Setting | Default | Function |
|---|---|---|
| Cyclic Center Trim Mode | Off | After a force trim release, the cyclic has no effect until returned to center. Prevents a control jump when the stick is not at the trim position. |
| Pedal Center Trim Mode | Off | As above, for the pedals. |
| Springless Cyclic | Off | Disables cyclic force trim, for sticks without a centering spring. |
| Springless Pedals | Off | Disables pedal force trim; also disables heading hold. |
| Mouse Sensitivity | 1.0 | Sensitivity of the mouse bindings, 0.1 to 1. |
| Keyboard Sticky Pitch / Keyboard Sticky Roll | Off | Keyboard only. The key moves the control while held and leaves it there, in place of the rate command on that axis. Sticky Pitch and Auto Taxi exclude each other. |
| Keyboard/Gamepad Sticky Yaw | Off | As above, for the keyboard or gamepad pedals. Sticky Yaw and Auto Pedal exclude each other. |
| Keyboard/Gamepad & Mouse Auto Pedal | On | Works the pedals for keyboard, gamepad and mouse pedal input. A held pedal input commands a rate of yaw (a tap 15° per second, a hold 45°, on the wheels 20°). Released, it holds the heading in the hover, keeps the ball centered in forward flight and steers the taxi. Ignored while the HOTAS pedal bindings have the pedals. |
| Keyboard & Mouse Auto Taxi | On | On the wheels, the forward and back pitch keys (or the mouse) hold a taxi speed of 6 kt forward or backward; released, the aircraft is brought to a stop. With the parking brake set, the cyclic is neutral. |
| Aircraft Environmental Settings | Europe - Summer | Server setting: every aircraft in the mission uses the server's selection. Standard Day, or a summer and a winter selection for Europe, the Middle East, Central Asia and Asia. See [Environment simulation]({{ '/flying/flight-model/' | relative_url }}#environment-simulation). |
| Enable VRS Warning | Off | On-screen warning as the aircraft approaches vortex ring state. See [Vortex ring state]({{ '/flying/flight-model/' | relative_url }}#vortex-ring-state). |
| Rotor Model | Simple | **BET** is a higher-fidelity rotor model under development; Simple is used. |
| Control Input Visualiser: Colour Scheme | Default | Colors for the control input overlay. |

The remaining HeliSim options (**Fixed Test Gross Weight**, **Disable Wind**, the debugging displays, the engine display, the forces readout and the **Flight Log**) are for flight model testing and are left off for normal operation.

> HeliSim 1.6.0 removed **Aircraft Realism Settings** (Casual and Realistic), **Mouse as Joystick**, **Keyboard Auto Pitch** and **Keyboard Auto Roll**. Keyboard and mouse cyclic input is now a rate command, which replaces auto pitch and auto roll. A saved **Keyboard Sticky Yaw** selection is not carried over to **Keyboard/Gamepad Sticky Yaw**.
{: .note}
