<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ All guides](../README.en.md)

# WARP Charger for Homey – User guide

🌐 [Deutsch](README.md) · **English**

<img src="bilder/large.png" alt="Electric car charging at a wallbox in front of a house with solar panels" width="500">

**Version 2.0.3** · As of December 2026 · [App in the Homey App Store](https://homey.app/a/com.andresensoft.warp/) · [Questions in the forum](https://community.homey.app/t/160717)

With the **WARP Charger** app you connect WARP wallboxes and the WARP Energy Manager to Homey Pro. The app talks to the devices directly over your home network, without a cloud. You see all important values, can build Flows and, if you like, control the devices from Homey.

> ℹ️ **Please note:** The app is unofficial and not made by Tinkerforge. It has been tested with the WARP3 wallbox and the WARP Energy Manager 2.0. The other generations (WARP1, WARP2, WARP4, each as Smart and Pro, and the Energy Manager 1) are supported but not tested. The control functions are still **in beta**.

## Contents

1. [Requirements](#1-requirements)
2. [Installation](#2-installation)
3. [Adding devices](#3-adding-devices)
4. [Where do I set what?](#4-where-do-i-set-what)
5. [Control and allowed functions](#5-control-and-allowed-functions)
6. [All settings at a glance](#6-all-settings-at-a-glance)
7. [What the devices show](#7-what-the-devices-show)
8. [Choosing the values shown](#8-choosing-the-values-shown)
9. [Wallbox and Energy Manager together](#9-wallbox-and-energy-manager-together)
10. [Flow cards](#10-flow-cards)
11. [Relays and SG Ready (Energy Manager 2.0)](#11-relays-and-sg-ready-energy-manager-20)
12. [API meter: sending values from Homey to WARP](#12-api-meter-sending-values-from-homey-to-warp)
13. [Dashboard widgets](#13-dashboard-widgets)
14. [Homey Energy](#14-homey-energy)
15. [Help, log, error list and diagnostic report](#15-help-log-error-list-and-diagnostic-report)
16. [Frequently asked questions and errors](#16-frequently-asked-questions-and-errors)
17. [New in the latest versions](#17-new-in-the-latest-versions)

**Quick help:** [Device is not found](#3-adding-devices) · [Switches and buttons are missing](#5-control-and-allowed-functions) · [Charge up to an amount](#charge-energy-limit) · [Look up an error message](#16-frequently-asked-questions-and-errors)

You can tap the pictures to see them larger.

## 1. Requirements

- **Homey Pro** with Homey version 12.4.5 or newer.
- **WARP device with firmware 2.x** in the same network as Homey.
- Ideally a **fixed IP address** for each WARP device, reserved in your router. The app usually finds changed addresses by itself, but a fixed address is more reliable.
- If a **login** is enabled in the WARP web interface, you need the user name and password.

[↑ Contents](#contents)

## 2. Installation

1. Open the page in the Homey App Store: https://homey.app/a/com.andresensoft.warp/
2. Tap **Install** and choose your Homey.

Or open the **App Store** in the Homey app and search for **"WARP Charger"**.

You can recognise the app by this icon:

<img src="bilder/icon-app.png" alt="WARP Charger app icon: white WARP lettering on blue" width="72">

[↑ Contents](#contents)

## 3. Adding devices

1. In the Homey app, tap **Devices → +** and choose **WARP Charger**.
2. Choose the device type:
    - **WARP Charger** for a wallbox
    - **WARP Energy Manager** for the Energy Manager
3. The app searches your network and lists the devices it finds. Select your device.
4. If your device is not found, choose **"Enter address manually …"** and enter the IP address or host name, e.g. `192.168.178.40`.
5. If a login is enabled in the WARP web interface, the app asks for the **user name and password**.

If you have a wallbox **and** an Energy Manager, add both. The order does not matter.

| Icon | Device |
|---|---|
| <img src="bilder/icon-wallbox.png" alt="Wallbox icon" width="56"> | **WARP Charger** (wallbox) |
| <img src="bilder/icon-energy_manager.png" alt="Energy Manager icon" width="56"> | **WARP Energy Manager** |

New devices only show the most important values at first. You can turn on details such as phase currents, voltages or the inputs of the Energy Manager when you need them ([chapter 8](#8-choosing-the-values-shown)).

[↑ Contents](#contents)

## 4. Where do I set what?

There are two places:

- **App settings** (**Apps → WARP Charger → Settings**): control, allowed functions, estimate, relays and SG Ready, which values a device shows, log and help. You set almost everything here.
- **Device settings** (open the device → **gear icon**): address, login and update interval. The note about the app settings is at the very top.

In the app settings, the overview has a card for each device with its current state, e.g. "Charging · ≈ 6.9 kW · PV", and shows whether control is on. Tap a card to set up the device. **"‹ Overview"** or the back gesture takes you back. The round **"?"** button at the top right opens the **help**.

<img src="bilder/en/settings-overview.png" alt="App settings: overview with one card per device" width="320">

The page of a device only lists the options that fit this device. **Changes take effect immediately**, there is no save button. The **ⓘ** next to an option opens a short explanation.

<img src="bilder/en/settings-device.png" alt="App settings: page of a wallbox with control and allowed functions" width="320">

[↑ Contents](#contents)

## 5. Control and allowed functions

New devices only show values: **"Control from Homey"** is off. This way nothing can be changed by accident.

**Turning on control:**

1. Open **Apps → WARP Charger → Settings** and tap the device.
2. Turn on **"Control from Homey"**.

Switches and pickers then appear in the device, for example charging on/off, current limit and charge mode. Flow actions and widget buttons then work as well. While control is off, all commands are rejected, whether they come from the device, a Flow or a widget. Homey then shows: *"Control from Homey is off for this device …"*.

**Locking single functions:**

When control is on, the **"Allowed functions"** row appears below it, e.g. "7 of 7 functions allowed". Tap it to show the switches. All of them are on by default. If you turn one off, only this function is locked.

- **Wallbox:** Start and stop charging · Set current limit · Change charge mode · Boost mode · Charge limits · Eco charge plan · Switch phases
- **Energy Manager:** Change charge mode · Set available current · Eco charge plan · Switch phases

Only functions that fit the device are listed. "Switch phases", for example, is only there if the device allows external switching. A locked function disappears from the device; the charge mode is then only displayed. Flow actions and widget buttons for it are rejected with: *"'Charge mode' is locked in the app settings …"*. The widget then says "Locked".

**Independent of control:**

- **Relays and SG Ready** (Energy Manager 2.0 only) have their own switch, see [chapter 11](#11-relays-and-sg-ready-energy-manager-20).
- **API meter:** The Flow action "Send value to API meter" always works, see [chapter 12](#12-api-meter-sending-values-from-homey-to-warp).

### Current limit

The **current limit** is a list from "Limit 6 A" up to the maximum of your wallbox. The maximum depends on the DIP switches in the wallbox and on the charging cable, so with 16 A it goes up to 16 A. The app automatically caps higher values, for example from a Flow. If the device has several pickers, such as the charge mode as well, choose at the top which one you want to change.

### Charge energy limit

With the **"Charge energy limit"** slider (0 to 100 kWh) you limit how much energy the current or next charge takes. **0 kWh means no limit:** the car charges until it stops by itself. When you unplug the car, the slider goes back to 0. A forgotten limit therefore never affects the next day.

- **Pro wallboxes (with meter):** The wallbox itself keeps to the limit.
- **Smart wallboxes (without meter):** Homey estimates the charged amount from the estimated power (allowed current × phases × 230 V) and stops charging when the amount is reached. For this, **"Estimate power and energy"** must be on in the app settings (default).

Good to know for the Smart:

- If the car draws less than allowed, for example on one phase or shortly before it is full, the estimate is too high. Homey then tends to stop too early rather than too late.
- Homey has to be running. If Homey fails, the wallbox keeps charging.
- Stopping only needs "Charge limits" to be allowed, not "Start and stop charging". If you want to resume charging from Homey after the stop, you need "Start and stop charging". Otherwise start it in the WARP web interface.

[↑ Contents](#contents)

## 6. All settings at a glance

The value after the colon is the default.

### App settings per device

- **Control from Homey:** off. Turn it on to control the device from Homey ([chapter 5](#5-control-and-allowed-functions)).
- **Allowed functions:** all on. Lock single functions. Only visible while control is on.
- **Estimate power and energy** (wallbox without meter): on. Power = allowed current × phases × 230 V, added up to the energy of the charge. Shown as estimated. Makes the charge energy limit possible on the Smart.
- **Switch relays and SG Ready by Flow** (Energy Manager 2.0): off. Allows the Flow actions for relays and SG Ready ([chapter 11](#11-relays-and-sg-ready-energy-manager-20)).
- **Values shown:** most important values. Which values the device shows and in which order ([chapter 8](#8-choosing-the-values-shown)).

**"Information"** lists the address, model, firmware and, for a wallbox, what controls it, or for the Energy Manager the state of its charge manager.

### Device settings

- **IP address or host name:** address of the WARP device in your network.
- **User name and password:** Only needed if a login is enabled in the WARP web interface.
- **Update interval:** 5 seconds. How often the values are read.

**"Information"** lists the model and firmware for reference.

[↑ Contents](#contents)

## 7. What the devices show

**Wallbox:**

- **Status:** e.g. Ready to charge or Charging. If the wallbox is waiting for release, the reason is given, e.g. *"Waiting for release: PV surplus"*, *"Charge mode off"*, *"Manual release"* or *"Load management"*.
- **Charging state and power.** On wallboxes without a meter the power is estimated.
- **Charging time and energy of this charge.** Measured on wallboxes with a meter (Pro), estimated on Smart models ("Energy this charge (estimated)").
- **Meter reading** (Pro), **last user** (with NFC) and **vehicle charge** (only WARP4 Pro with ISO 15118).
- Can be turned on ([chapter 8](#8-choosing-the-values-shown)): **allowed current, active phases, currents and voltages per phase** and **"Controlled by"** (its own charge manager or the Energy Manager that controls the wallbox).

**Energy Manager:**

- **Grid power** (import positive, feed-in negative) as well as **total grid import and feed-in**.
- **PV surplus, electricity price and PV forecast for today.** These need a dynamic tariff or the forecast to be set up in the WARP device.
- **§14a limit (German grid rule), relays and SG Ready.**
- **Charge mode.** It only appears if the charge manager of the Energy Manager controls at least one wallbox.
- Can be turned on ([chapter 8](#8-choosing-the-values-shown)): **inputs 1–4, PV forecast tomorrow, currents per phase, active phases and outdoor temperature.**

**"Charging"** in Homey means: electricity is really flowing to the car right now.

### Icons in the device

Besides Homey's own icons for power, energy, current, voltage, temperature and errors, the app uses these icons:

| Icon | Value and device |
|---|---|
| <img src="bilder/symbol-status.png" alt="Status icon" width="32"> | **Status (with the reason for waiting)**<br>Wallbox |
| <img src="bilder/symbol-mode.png" alt="Charge mode icon" width="32"> | **Charge mode**<br>Wallbox and Energy Manager |
| <img src="bilder/symbol-current.png" alt="Current icon" width="32"> | **Current limit, allowed current**<br>Wallbox |
| <img src="bilder/symbol-phases.png" alt="Phases icon" width="32"> | **Switch phases, active phases**<br>Wallbox and Energy Manager |
| <img src="bilder/symbol-clock.png" alt="Clock icon" width="32"> | **Charging time**<br>Wallbox |
| <img src="bilder/symbol-energy.png" alt="Energy icon" width="32"> | **Energy this charge, charge energy limit**<br>Wallbox |
| <img src="bilder/symbol-car.png" alt="Car icon" width="32"> | **Vehicle charge**<br>Wallbox (WARP4 Pro) |
| <img src="bilder/symbol-user.png" alt="User icon" width="32"> | **Last user (NFC)**<br>Wallbox |
| <img src="bilder/symbol-grid.png" alt="Grid icon" width="32"> | **Controlled by** (wallbox), **§14a limit** (Energy Manager) |
| <img src="bilder/symbol-sun.png" alt="Sun icon" width="32"> | **PV surplus**<br>Energy Manager |
| <img src="bilder/symbol-forecast.png" alt="Forecast icon" width="32"> | **PV forecast today and tomorrow**<br>Energy Manager |
| <img src="bilder/symbol-price.png" alt="Price icon" width="32"> | **Electricity price**<br>Energy Manager |
| <img src="bilder/symbol-input.png" alt="Input icon" width="32"> | **Input 1–4**<br>Energy Manager |
| <img src="bilder/symbol-relay.png" alt="Relay icon" width="32"> | **Relay 1–2**<br>Energy Manager 2.0 |
| <img src="bilder/symbol-heatpump.png" alt="Heat pump icon" width="32"> | **SG Ready blocking / boost**<br>Energy Manager 2.0 |

[↑ Contents](#contents)

## 8. Choosing the values shown

In the app settings, tap the device, then **"Values shown"**:

- Use **▲ / ▼** to change the order.
- Use the **switch** on the right to show or hide a value.
- Values marked **"needed for Homey Energy"** can be moved but not hidden.
- **"currently off"** means: the control only appears once "Control from Homey" is on and the function is allowed.
- **Save** applies the changes. You find **"Restore default"** under **"Advanced"**. The default shows the most important values, details are off.

> ⚠️ When you save, the app creates the values again in the new order. Homey's own Flow cards for values you moved may then be shown as broken. In that case, briefly open the Flows and save them again. The WARP Flow cards are not affected.

[↑ Contents](#contents)

## 9. Wallbox and Energy Manager together

If the Energy Manager has a **charge manager** that controls the wallbox, it decides on charging current and phases and sets the charge mode for all its wallboxes. In Homey, the wallbox then shows the name of the Energy Manager under "Controlled by".

**On the wallbox you can still:**

- start and stop charging
- set an upper limit for the charging current
- set the charge mode for this wallbox only. The next mode change on the Energy Manager applies to all of them again.
- use boost and charge limits

**Only on the Energy Manager** in this case:

- charge mode for all wallboxes
- available current
- Eco charge plan

If the wallbox is **its own charge manager** ("Controlled by: itself"), you set the charge mode on the wallbox. The charge mode on the Energy Manager only affects wallboxes that its charge manager controls.

[↑ Contents](#contents)

## 10. Flow cards

### Homey's standard cards

For the wallbox, the app uses Homey's **standard cards**: started/stopped charging, is charging, start/stop charging and the cards for the **charging state** (e.g. vehicle plugged in), **power** and **errors**.

> ⚠️ If control is off or "Start and stop charging" is locked, the "Charging on/off" switch is not there. Homey's cards for it are then missing too. The cards for the **charging state** are always available.

### Wallbox

**When …**

- The status changed
- An error occurred (with error text)
- The charge mode changed
- An NFC tag was presented
- A charging session ended (with duration, energy, user)
- Vehicle charge reached X %

**And …**

- Vehicle is connected
- Charge mode is …
- Charging with 1/3 phases

**Then …**

- Set current limit
- Set charge mode
- Switch phases
- Boost mode
- Limit charging time
- Limit charging energy
- Limit vehicle charge (WARP4 Pro)
- Set/turn off Eco charge plan
- Send value to API meter

### Energy Manager

**When …**

- Grid import rose above X W
- Feed-in rose above X W
- PV surplus rose above / fell below X W
- Electricity price fell below / rose above X ct
- The charge mode changed
- An input switched
- §14a limit started/ended

**And …**

- Feeding into the grid
- Electricity price is below X ct
- Now is among the X cheapest hours of today
- Relay X is on
- Charge mode is …
- §14a limit is active

**Then …**

- Set charge mode for all wallboxes
- Switch phases
- Switch relay
- Switch SG Ready output
- Set current for charge manager
- Set/turn off Eco charge plan
- Send value to API meter

### Tips and examples

If you want to react to **grid power** or to **plugged in / unplugged**, use Homey's standard cards "The power changed" and "The EV charger charging state changed". There are no separate WARP cards for this.

**Example "Charging with solar power":** When *PV surplus rose above 1400 W* → Then *Set charge mode to PV*.

**Example "Charging cheaply":** When *Now is among the 3 cheapest hours* (e.g. checked every hour) → Then *Set charge mode to Fast*.

**Example "Charging up to 80 %"** (needs a car app in Homey): When the charge level in the car app is ≥ 80 % → Then *Stop charging* (Homey's standard card).

[↑ Contents](#contents)

## 11. Relays and SG Ready (Energy Manager 2.0)

1. In the app settings of the Energy Manager, turn on **"Switch relays and SG Ready by Flow"**. This is independent of "Control from Homey".
2. They are switched by Flow (*Switch relay*, *Switch SG Ready output*). The device shows the state of the outputs.

If the heating control of the Energy Manager uses an SG Ready output, Homey cannot switch it. The app then shows a note.

[↑ Contents](#contents)

## 12. API meter: sending values from Homey to WARP

If WARP cannot read a device itself, for example a home battery, Homey can write its values to an **API meter**.

1. **In the WARP web interface**, under *Energy Meters*, set up a free slot as a meter of type **"API"** and choose the values you want.
    - For the power of a battery, use **"DC power (charge minus discharge)"** or **"Active power (draw minus feed)"**. Only then does WARP show it in the "Power" field.
2. Create a **Flow**, e.g. *When: every 5 seconds* → *Then: Send value to API meter*:
    - **API meter:** lists the API meters of your WARP device
    - **Value:** lists exactly the values set up for the meter (choose the meter first)
    - **Number:** the value or tag from the other device
    - **Sign:** "sign as is" or "sign inverted (× −1)". WARP expects: charging positive, discharging negative. If your battery reports it the other way round, choose "sign inverted".

This does not need a switch of its own. The card also works while control is off.

**Tips:**

- WARP always needs **all values** of a meter. So put one card per value into **the same** Flow. The app combines values sent at the same time into one update.
- If Homey fails, WARP no longer receives new values.

[↑ Contents](#contents)

## 13. Dashboard widgets

The pictures show sample data.

**Wallbox status**: status, power, charging time, button to start/stop.

<img src="bilder/en/widget-wallbox_status.png" alt="Wallbox status widget" width="320">

**Charge mode**: buttons to change the charge mode (wallbox or Energy Manager).

<img src="bilder/en/widget-charge_mode.png" alt="Charge mode widget" width="320">

**Energy flow**, "Full" view: grid, PV, house consumption, wallbox and battery with the direction of flow.

<img src="bilder/en/widget-energy_flow.png" alt="Energy flow widget" width="320">

**Energy flow**, "Compact" view: grid, house and wallbox in one row. You choose the view in the settings of the widget.

<img src="bilder/en/widget-energy_flow_compact.png" alt="Compact energy flow widget" width="320">

**PV surplus**: the current surplus as a gauge.

<img src="bilder/en/widget-pv_surplus.png" alt="PV surplus widget" width="320">

**Phase load**: currents L1–L3 with a limit.

<img src="bilder/en/widget-phase_load.png" alt="Phase load widget" width="320">

**Electricity price today**: price per hour, cheapest hours highlighted.

<img src="bilder/en/widget-price_today.png" alt="Electricity price today widget" width="320">

**Charging history**: the last charging sessions with duration and energy.

<img src="bilder/en/widget-charge_history.png" alt="Charging history widget" width="320">

**Charge manager**: wallboxes of the charge manager with state and current.

<img src="bilder/en/widget-charge_manager.png" alt="Charge manager widget" width="320">

Widget buttons respect "Control from Homey" and locked functions.

[↑ Contents](#contents)

## 14. Homey Energy

- The **wallbox** appears in Homey Energy as an **EV charger** with its power and, on Pro models, the meter reading.
- The **Energy Manager** provides **grid import and feed-in** and can serve as your main meter.

[↑ Contents](#contents)

## 15. Help, log, error list and diagnostic report

The **"?"** button at the top right of the app settings opens the **help** with ten chapters you can expand, from "How it works" to "Frequently asked questions".

Under **Apps → WARP Charger → Settings** → **"Log · Error list"**:

- **"Turn on logging"** (off by default): writes commands, Flow actions and errors to the app log. Passwords are never logged.
- **Error list:** While logging is on, the last 100 errors are listed here with time and device. Identical errors are counted. **"Refresh"** loads the list again, **"Clear list"** empties it. On the overview, a label shows whether logging is on or off.

**If you have a problem:**

1. Turn on logging.
2. Reproduce the problem.
3. Send a **diagnostic report** from the app page and briefly describe what happened.

Questions and feedback are also welcome in the **Homey forum**: German https://community.homey.app/t/160739, English https://community.homey.app/t/160717

[↑ Contents](#contents)

## 16. Frequently asked questions and errors

Tap a question or message to see the answer.

<details>
<summary><b><i>WARP device not reachable at …</i></b></summary>

Is the device switched on and in the same network? Is the IP address in the device settings correct? It is best to assign a fixed IP address.

</details>

<details>
<summary><b><i>Login failed</i></b></summary>

Check the user name and password in the device settings. They have to match those in the WARP web interface.

</details>

<details>
<summary><b><i>Control from Homey is off for this device</i></b></summary>

In the app settings of the device, turn on "Control from Homey" ([chapter 5](#5-control-and-allowed-functions)).

</details>

<details>
<summary><b><i>"…" is locked in the app settings</i></b></summary>

In the app settings of the device, turn on the function under "Allowed functions" ([chapter 5](#5-control-and-allowed-functions)).

</details>

<details>
<summary><b>Switches, current limit or charge mode picker are missing</b></summary>

Control is off or the function is locked under "Allowed functions" ([chapter 5](#5-control-and-allowed-functions)).

</details>

<details>
<summary><b>A value is missing in the device</b></summary>

On new devices, details are off. Turn them on in the app settings under "Values shown" ([chapter 8](#8-choosing-the-values-shown)).

</details>

<details>
<summary><b>Charge mode is missing in the device</b></summary>

The charge mode only appears with a charge manager. On the wallbox it is missing if neither its own charge manager nor an Energy Manager is active. On the Energy Manager it is missing if its charge manager does not control a wallbox.

</details>

<details>
<summary><b><i>This Energy Manager's charge manager does not control any wallbox</i></b></summary>

Set the charge mode on the wallbox ([chapter 9](#9-wallbox-and-energy-manager-together)).

</details>

<details>
<summary><b>Phases cannot be switched</b></summary>

Turn on "Switch phases" under "Allowed functions". For wallboxes managed by a charge manager, the charge manager decides on the phases and the function is not listed at all.

</details>

<details>
<summary><b>Charging does not start</b></summary>

The status shows the reason, e.g. "PV surplus" (not enough sun), "Charge mode off" or "Load management". Some cars only charge again after a stop once they wake up.

</details>

<details>
<summary><b><i>This wallbox is controlled by "…". Please set the Eco charge plan there.</i></b></summary>

Set the Eco charge plan on the Energy Manager.

</details>

<details>
<summary><b><i>Switching relays and SG Ready is off</i></b></summary>

Turn on "Switch relays and SG Ready by Flow" ([chapter 11](#11-relays-and-sg-ready-energy-manager-20)).

</details>

<details>
<summary><b>Relays cannot be switched in the device</b></summary>

Relays and SG Ready are only switched by Flow. The device shows their state ([chapter 11](#11-relays-and-sg-ready-energy-manager-20)).

</details>

<details>
<summary><b><i>The meter "…" has no value "…"</i></b></summary>

Add the value to the API meter in the WARP web interface and choose it again in the Flow card.

</details>

<details>
<summary><b>API meter: the "Power" field stays empty</b></summary>

Use "DC power (charge minus discharge)" or "Active power (draw minus feed)" as the power value ([chapter 12](#12-api-meter-sending-values-from-homey-to-warp)).

</details>

<details>
<summary><b>Occasional timeouts</b></summary>

WARP devices only have a few connection slots. Do not keep the WARP web interface open in your browser all the time. Increase the update interval if necessary.

</details>

<details>
<summary><b>The current limit is a list instead of a slider</b></summary>

This is intentional: Homey shows a single slider without a name, while the list says e.g. "Limit 16 A".

</details>

<details>
<summary><b>"Energy flow" widget is too large</b></summary>

Choose the "Compact" view in the settings of the widget ([chapter 13](#13-dashboard-widgets)).

</details>

<details>
<summary><b>I cannot find a card "Vehicle was plugged in"</b></summary>

Use Homey's card "The EV charger charging state changed" ([chapter 10](#10-flow-cards)).

</details>

<details>
<summary><b>"Charge energy limit" slider is missing (Smart)</b></summary>

Turn on "Estimate power and energy". "Control from Homey" and the function "Charge limits" must be on as well ([chapter 5](#5-control-and-allowed-functions)).

</details>

<details>
<summary><b>Charging stops before the amount you set (Smart)</b></summary>

The amount is estimated. If the car draws less than allowed, Homey stops too early. Set the limit a little higher or to 0 (no limit).

</details>

<details>
<summary><b>The car does not continue charging after the stop</b></summary>

Homey stopped at the limit. Resume with "Start charging" in Homey or in the WARP web interface.

</details>

<details>
<summary><b>Homey cards for values I moved are broken</b></summary>

After changing the display order, briefly open the Flows and save them again ([chapter 8](#8-choosing-the-values-shown)).

</details>

Nothing that fits? Here is how to send a diagnostic report: [chapter 15](#15-help-log-error-list-and-diagnostic-report).

[↑ Contents](#contents)

## 17. New in the latest versions

- **2.0.3:** More stable during short connection drops. Values no longer disappear from the device, and triggers no longer fire twice. Nothing changes in how you use the app.
- **2.0.2:** Three Flow cards that duplicated Homey's standard cards were removed: "Grid power changed", "A vehicle was connected" and "The vehicle was disconnected". Use Homey's cards "The power changed" and "The EV charger charging state changed" instead ([chapter 10](#10-flow-cards)).
- **2.0.0:** Help in the app settings, simpler settings and the current state of each device on the overview.

[↑ Contents](#contents)

[‹ All guides](../README.en.md)
