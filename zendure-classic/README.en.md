<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ All guides](../README.en.md)

# Zendure Classic for Homey – User guide

🌐 [Deutsch](README.md) · **English** · [Nederlands](README.nl.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md)

<img src="bilder/icon-app.png" alt="Zendure Classic app icon: white hub on green" width="96">

**Version 2.0.4** · As of December 2026 · [App in the Homey App Store](https://homey.app/a/com.andresensoft.zendureclassic/) · [Questions in the forum](https://community.homey.app/t/160523)

With the **Zendure Classic** app you connect older Zendure devices to Homey Pro: above all the **SolarFlow Hub 1200** and **Hub 2000**, as well as the **AIO 2400** and **Ace 1500**. You see solar power, battery and output, can build Flows and, if you like, change some settings of the hub from Homey.

> 🔁 **Still using the old app "Zendure Classic Legacy"** (grey icon)? It keeps working, moving is recommended but not required. How to move and how the apps differ is described in [chapter 11](#11-moving-from-the-old-app).

> ℹ️ **Please note:** The app is unofficial and not made by Zendure. It has been tested with the SolarFlow Hub 2000 and the AB2000 battery. Hub 1200, AIO 2400 and Ace 1500 are supported but not tested. For newer devices (Hyper 2000, SolarFlow 800 to 4000) there is the official app **"Zendure"** in the Homey App Store.

## Contents

1. [Requirements](#1-requirements)
2. [Installation](#2-installation)
3. [Entering the Cloud Key](#3-entering-the-cloud-key)
4. [Adding devices](#4-adding-devices)
5. [What the devices show](#5-what-the-devices-show)
6. ["Display only" and control](#6-display-only-and-control)
7. [Flow cards](#7-flow-cards)
8. [Dashboard widgets](#8-dashboard-widgets)
9. [Homey Energy](#9-homey-energy)
10. [App settings and diagnosis](#10-app-settings-and-diagnosis)
11. [Moving from the old app](#11-moving-from-the-old-app)
12. [Frequently asked questions and errors](#12-frequently-asked-questions-and-errors)
13. [New in the latest versions](#13-new-in-the-latest-versions)

**Quick help:** [Finding the Cloud Key](#3-entering-the-cloud-key) · [Moving from the old app](#11-moving-from-the-old-app) · [Turning on control](#6-display-only-and-control) · [Look up an error message](#12-frequently-asked-questions-and-errors)

You can tap the pictures to see them larger.

## 1. Requirements

- **Homey Pro** with Homey version 12.3.0 or newer.
- Your Zendure device is set up in the **Zendure app** and online.
- The **Authorization Cloud Key** from the Zendure app ([chapter 3](#3-entering-the-cloud-key)).
- The app connects via the **Zendure Cloud**. So Homey needs internet access, not the same network as the hub.

> ⚠️ **Important:** Zendure allows only **one** such cloud connection per account at a time. If you already use the Cloud Key in Home Assistant, ioBroker or another Homey app, the connections keep disconnecting each other. Use the key in one place only.

[↑ Contents](#contents)

## 2. Installation

1. Open the page in the Homey App Store: https://homey.app/a/com.andresensoft.zendureclassic/
2. Tap **Install** and choose your Homey.

> 🔁 **Still using the old app "Zendure Classic Legacy"?** Then read [chapter 11](#11-moving-from-the-old-app) before adding the devices. In that case you do not need to enter the Cloud Key again.

You can recognise the app by the green icon at the very top of this page. The grey one belongs to the old app.

The app is available in German, English, Dutch, French, Italian and Spanish. It uses the language of your Homey.

[↑ Contents](#contents)

## 3. Entering the Cloud Key

1. Open the **Zendure app** on your phone and sign in with the account in which your devices are set up.
2. Go to **Profile** and tap **Authorization Cloud Key**.
3. Copy the key shown there **completely**.
4. In the Homey app: **Apps → Zendure Classic → Settings**. As long as no key is saved, you see the instructions and the **"Authorization Cloud Key"** field there.
5. Paste the key into the field and tap **Save**.

After about 15 seconds the **"Zendure Cloud"** card at the top says **"Connected via Zendure Cloud"** with a green tick. Below it, under **"Devices in the Zendure account"**, you see the devices that were found. You can change the key later using the **"Zendure Cloud Key"** row.

<img src="bilder/en/settings.png" alt="Settings page: connection to the Zendure Cloud and devices in the account" width="320">

> ⚠️ Treat the Cloud Key like a password. It gives access to the data of your devices. The app only sends it encrypted and only to Zendure servers.

The app only shows devices it supports. Meters, smart plugs and newer SolarFlow devices in the same account are hidden.

[↑ Contents](#contents)

## 4. Adding devices

1. In the Homey app, tap **Devices → +** and choose **Zendure Classic**.
2. Choose the device type and add the device:
    - **Zendure solar** for the solar values
    - **Zendure battery** for the battery
3. Add **both** for each Zendure device. The order does not matter.

If you have several Zendure devices or your device has its own name in the Zendure app, the Homey devices use that name, e.g. "Balcony solar" and "Balcony battery". The suggested name comes in the language set in Homey.

| Icon | Device |
|---|---|
| <img src="bilder/icon-solar.png" alt="Icon of the Zendure solar device" width="48"> | **Zendure solar** |
| <img src="bilder/icon-battery.png" alt="Icon of the Zendure battery device" width="48"> | **Zendure battery** |

[↑ Contents](#contents)

## 5. What the devices show

**Zendure solar:**

- total **solar power**
- **Solar input 1 and 2.** If your device reports more inputs, they appear automatically.
- **Solar yield today** (starts at 0 at midnight) and **solar yield total**
- **Output to home:** what the hub is currently sending to the inverter or into the house

**Zendure battery:**

- **Charge level** in percent
- **Battery power:** positive when charging, negative when discharging
- **Battery state:** charging, discharging or standby
- **Battery temperature** (warmest cell)
- **Highest and lowest cell voltage** and **cell voltage spread.** A small spread means that the cells are well balanced.
- **Battery health** (if the device reports it). With several batteries, the weakest one counts.
- **At discharge limit:** what the hub does when the battery is empty (standby or shut down)
- **Charged energy** and **discharged energy**
- **Energy plan:** the plan set in the Zendure app, e.g. Smart CT, Matching or Schedule
- **Charge limit, discharge limit, bypass, reset bypass, beep:** the current settings of the hub. They appear as soon as the hub reports them.
- **Charging from the grid** and **backup socket,** if your device has them

**Both devices:**

- **Connectivity alarm** (from version 2.0.3): turns on when no data has arrived for 15 minutes and off again with the next message. If the hub switches itself off at night because the battery is empty, you get the alarm as well.

The values come from the Zendure Cloud. The hub usually reports changes within a few seconds. In addition, the app requests all values every minute.

### Icons in the device

Besides Homey's own icons for power, energy, charge level, temperature and voltage, the app uses these icons:

| Icon | Value |
|---|---|
| <img src="bilder/symbol-state.png" alt="State icon" width="32"> | Battery state, At discharge limit |
| <img src="bilder/symbol-cells.png" alt="Cells icon" width="32"> | Cell voltage spread, Battery health |
| <img src="bilder/symbol-limit.png" alt="Limit icon" width="32"> | Charge limit, Discharge limit |
| <img src="bilder/symbol-bypass.png" alt="Bypass icon" width="32"> | Bypass, Reset bypass |
| <img src="bilder/symbol-bell.png" alt="Bell icon" width="32"> | Beep |
| <img src="bilder/symbol-mode.png" alt="Energy plan icon" width="32"> | Energy plan |

[↑ Contents](#contents)

## 6. "Display only" and control

For now, only the **SolarFlow Hub 1200** and **Hub 2000** can be controlled. For the AIO 2400 and Ace 1500 the app only shows values.

Every battery device starts in **"Display only"** mode. Homey then only shows values and changes nothing. This way nothing can be changed by accident.

**Turning on control:**

1. Open the **Zendure battery** device, then the **gear icon (settings)**.
2. Under **"Control"**, turn off the **"Display only"** option.
3. If you like, lock single settings: remove the tick at e.g. **"Control bypass"**.

Sliders, pickers and switches for the allowed settings then appear in the device. The Flow actions then work as well.

- **Charge limit** (70–100 %): The hub charges the battery up to this level.
- **Discharge limit** (0–50 %): The hub discharges the battery down to this level.
- **Bypass** (automatic / always off / always on): Bypass sends solar power past the battery straight to the inverter.
- **Reset bypass** (on / off): Sets bypass back to automatic the next day after you switched it manually.
- **Beep** (on / off): beep of the hub

**Good to know:**

- The hub stores these settings **permanently**. So change them only occasionally, not every minute. The app allows at most one change per minute for each setting.
- After each change the app waits until the hub confirms it (up to 20 seconds). Only then does Homey show the new value.
- If a device is set to "Display only" or a setting is locked, the app rejects every command, whether it comes from the device or a Flow.

> ℹ️ **Fixed output and energy plan** can deliberately **not** be set from Homey. With Smart CT, the Zendure Cloud itself sends the hub a new output every few seconds and would immediately overwrite any value from Homey. You set the energy plan in the Zendure app. Homey shows it and can react to it in Flows.

[↑ Contents](#contents)

## 7. Flow cards

All cards of the app belong to the **Zendure battery** device. For measured values such as power or temperature and for the connectivity alarm there are Homey's **standard cards**, e.g. "The power changed". They are available for both devices.

**When …**

- Battery state changed (with state)
- Energy plan changed (with energy plan)

**And …**

- Battery is / is not charging, discharging or standby
- Energy plan is / is not Smart CT, Matching, Schedule, Battery priority, Electricity price or No plan

**Then …**

- Set charge limit to X %
- Set discharge limit to X %
- Set bypass to automatic / always off / always on
- Reset bypass to automatic: on/off
- Turn beep on/off

The Then cards only work if "Display only" is off and the setting is allowed ([chapter 6](#6-display-only-and-control)).

**Example "Reserve for a storm":** When there is a storm warning (e.g. from a weather app) → Then *Set discharge limit to 40 %*. Later use a second Flow to go back to your normal value.

**Example "Notify when the plan changes":** When *Energy plan changed* → Then *Send a notification* with the tag *Energy plan*.

**Example "No more data":** When the *connectivity alarm* of Zendure battery turns on (Homey's standard card) → Then *Send a notification*.

[↑ Contents](#contents)

## 8. Dashboard widgets

For each widget you choose the **device** in its settings. Empty or **"All devices (combined)"** adds up all Zendure devices. The pictures show sample data.

**Zendure energy flow**: solar, battery and home with the direction of flow. With the option "Show solar inputs and battery details" you also see the inputs, temperature and battery health.

<img src="bilder/en/widget-energieflow.png" alt="Energy flow widget" width="320">

**Zendure battery**: charge level as a ring, charging or discharging with power, battery health and temperature.

<img src="bilder/en/widget-akku.png" alt="Battery widget" width="320">

**Zendure day chart**: solar, home and battery over the day in 5-minute steps, with the charge level below. Tap or hover to see the values at a certain time.

<img src="bilder/en/widget-verlauf.png" alt="Day chart widget" width="320">

**Zendure today**: today's energy in kWh: solar, to home, battery charged and discharged, plus the battery share of home power.

<img src="bilder/en/widget-bilanz.png" alt="Today widget" width="320">

**Zendure solar inputs**: power per input with today's yield and share, for each device if you have several.

<img src="bilder/en/widget-solar.png" alt="Solar inputs widget" width="320">

The daily values start again at midnight (time zone of your Homey). The app calculates them itself from the power. They can therefore differ slightly from the values in the Zendure app. While Homey is restarting or no data arrives, the app does not count.

[↑ Contents](#contents)

## 9. Homey Energy

- **Zendure solar** appears in Homey Energy as **solar panels** with power and yield.
- **Zendure battery** appears as a **home battery** with charge level, charging and discharging power as well as charged and discharged energy.

[↑ Contents](#contents)

## 10. App settings and diagnosis

Under **Apps → Zendure Classic → Settings** you find an overview:

- **Zendure Cloud:** connection to the Zendure Cloud, last message and number of messages. A green tick means connected, a red exclamation mark shows an error with the reason.
- **Devices in the Zendure account:** one card per device with name, model and, on the right, the time of the last message. "Data outdated" means that nothing has arrived for more than an hour. Tap a card to open the page of the device with its serial number, the number of messages and full reports, plus the control commands and the last message of this device only.
- **Zendure Cloud Key:** instructions and field for the key
- **Control commands:** settings Homey sent to your devices and changes made in the Zendure app, each with time and source
- **Last message:** the values last received from the hub
- **Moving from Zendure Classic Legacy:** appears at the very top while the old app is still installed ([chapter 11](#11-moving-from-the-old-app))

The button at the top left or the back gesture takes you back one level. The page follows the light or dark mode of your phone.

**If you have a problem:**

1. Reproduce the problem.
2. Send a **diagnostic report** from the app page and briefly describe what happened.
3. Questions and feedback are also welcome in the **Homey forum**: German https://community.homey.app/t/160740, English https://community.homey.app/t/160523

[↑ Contents](#contents)

## 11. Moving from the old app

Since version 2.0, Zendure Classic is a new app in the App Store. The old app is called **"Zendure Classic Legacy"** and has a grey icon. It keeps working as long as it is used but no longer gets new features. Moving is therefore **recommended but not required**.

**The new app takes over:** Cloud Key, names of the devices, "Display only" and the allowed settings, meter readings and daily values.

**This does not happen automatically:** You have to switch Flows and dashboard widgets by hand, because Homey does not let apps change either of them. History (Insights) and the values in Homey Energy start again with the new device.

### How to move

1. **Update the old app.** It needs at least version 1.1.9, otherwise it cannot hand over its connection.
2. **Install the new app.** It waits as long as the old app is still connected to the Zendure Cloud.
3. **Rename the old devices** (tip), e.g. to "Zendure battery old". Then old and new are easy to tell apart in Flows.
4. **Add the devices again:** **Devices → + → Zendure Classic**, then Zendure battery or Zendure solar. The devices of the old app are at the top of the list. With the first device, the new app takes over the connection. From then on the old app no longer shows values.
5. **Switch Flows:** Open every Flow with an old Zendure device and choose the card of the new device. Insert tags such as the power again as well.
6. **Switch dashboards:** Add the widget again, choose the device and delete the old widget.
7. **Remove the old app** when everything works. Homey then shows Flows that still use old devices as broken.

You see the progress in the app settings under **"Moving from Zendure Classic Legacy"**, e.g. "Taken over: 3 of 4 devices".

<img src="bilder/en/move.png" alt="Page for moving in the app settings with the three steps" width="320">

> ⚠️ Flows with the old devices stop working from step 4 on. Allow some time for switching and ideally do steps 4 to 6 one right after the other.

### If you stay with the old app

The old app (version 1.1.9) has the same devices, Flow cards and widgets, so this guide also applies to it. In the app settings it is called "Zendure Classic Legacy" and is grey. These improvements are only in the new app:

- Connectivity alarm after 15 minutes without data
- Meters and daily values stop when no data arrives
- more reliable reconnecting, especially with several hubs
- stricter check of the Cloud Key

New users can no longer find the old app in the App Store.

[↑ Contents](#contents)

## 12. Frequently asked questions and errors

Tap a question or message to see the answer.

<details>
<summary><b><i>Cloud Key missing …</i></b></summary>

Enter the key from the Zendure app ([chapter 3](#3-entering-the-cloud-key)).

</details>

<details>
<summary><b><i>Invalid Cloud Key …</i></b></summary>

Copy and paste the key once more, **completely**.

</details>

<details>
<summary><b><i>The Cloud Key points to an unknown server … and was not sent.</i></b></summary>

Copy the key **completely** from the Zendure app once more. If the message stays, please post the server name shown in the [forum](https://community.homey.app/t/160523), but never the key itself.

</details>

<details>
<summary><b><i>No matching device found for this Cloud Key …</i></b></summary>

Use the key of the account in which the device is set up. Newer Zendure devices are supported by the official Zendure app.

</details>

<details>
<summary><b><i>Access denied (Not authorized) · retrying at …</i></b></summary>

Usually another system uses the same key, e.g. Home Assistant, ioBroker or a second Homey app. Stop the connection there. The app tries again after 10 minutes. If you save the key in the app settings once more, it tries immediately.

</details>

<details>
<summary><b><i>Waiting for the move: Zendure Classic Legacy is still connected.</i></b></summary>

The old app still holds the connection. Add your devices in the new app, it will then take over ([chapter 11](#11-moving-from-the-old-app)).

</details>

<details>
<summary><b><i>The old Zendure Classic app … but cannot hand over the connection</i></b></summary>

Update the old app to version 1.1.9 or newer or remove it.

</details>

<details>
<summary><b><i>The old app did not hand over the connection. Trying again in a minute.</i></b></summary>

Wait a moment, the app tries again every minute. Otherwise tap **"Take over connection now"** in the app settings under "Moving from Zendure Classic Legacy".

</details>

<details>
<summary><b>The old devices no longer show values</b></summary>

The new app has taken over the connection. This is as intended. If you have removed the new app again, you can tap **"Bring connection back"** in the old app.

</details>

<details>
<summary><b><i>Zendure server unreachable …</i></b></summary>

Check Homey's internet connection. The app tries again automatically.

</details>

<details>
<summary><b><i>No Zendure devices found …</i> when adding a device</b></summary>

First enter the Cloud Key and wait until "Connected" appears.

</details>

<details>
<summary><b>Device "unavailable": <i>Waiting for data from the Zendure device …</i></b></summary>

Is the hub online in the Zendure app? After connecting it can take up to a minute.

</details>

<details>
<summary><b>Warning <i>No connection to the Zendure Cloud …</i></b></summary>

The values shown may be outdated. Look at the error in the app settings.

</details>

<details>
<summary><b>Warning <i>No message from this device for more than an hour.</i></b></summary>

The hub is offline, e.g. without Wi-Fi. Check it in the Zendure app.

</details>

<details>
<summary><b><i>Control is locked: turn off "Display only" in the device settings.</i></b></summary>

See [chapter 6](#6-display-only-and-control).

</details>

<details>
<summary><b><i>"…" is locked in the device settings.</i></b></summary>

Tick this setting in the device settings.

</details>

<details>
<summary><b><i>Control is currently only available for the SolarFlow Hub 1200/2000 …</i></b></summary>

AIO 2400 and Ace 1500 can only be displayed.

</details>

<details>
<summary><b><i>Too many changes in a row – please try again in … s.</i></b></summary>

One change per minute is possible for each setting.

</details>

<details>
<summary><b><i>The hub did not confirm the change.</i></b></summary>

Check in the Zendure app whether the change has arrived. Is the hub online?

</details>

<details>
<summary><b>I want a fixed output or zero feed-in</b></summary>

The hub does this itself: set up the Smart CT energy plan with a meter in the Zendure app, e.g. a Shelly. This cannot be set from Homey ([chapter 6](#6-display-only-and-control)).

</details>

<details>
<summary><b>The connectivity alarm turns on at night</b></summary>

The hub switches itself off when the battery is empty and then sends nothing. Whether your hub shuts down or goes to standby when the battery is empty is shown in the device under "At discharge limit".

</details>

<details>
<summary><b>Daily values differ from the Zendure app</b></summary>

The app calculates them itself from the power. Small differences are normal. If a period is missing, Homey was not connected during that time.

</details>

<details>
<summary><b>Two identical devices in the Zendure account</b></summary>

In the app settings under "Devices in the Zendure account" you see the name and model. Choose the right device when adding it.

</details>

Nothing that fits? Here is how to send a diagnostic report: [chapter 10](#10-app-settings-and-diagnosis).

[↑ Contents](#contents)

## 13. New in the latest versions

- **2.0.4:** The Cloud Key is always sent encrypted and only to Zendure servers. If a key points to an unknown server, the app tells you.
- **2.0.3:** Connectivity alarm after 15 minutes without data. Meters and daily values no longer keep running without data. More reliable reconnecting, and with several hubs a device no longer shows the values of another one.
- **2.0.2:** New devices get a name in the language of your Homey.
- **2.0.0:** New app in the App Store with a move from the old one ([chapter 11](#11-moving-from-the-old-app)).

[↑ Contents](#contents)

[‹ All guides](../README.en.md)
