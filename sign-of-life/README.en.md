<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ All guides](../README.en.md)

# Sign of Life for Homey – User guide

🌐 [Deutsch](README.md) · **English** · [Nederlands](README.nl.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Svenska](README.sv.md) · [Norsk](README.no.md) · [Dansk](README.da.md)


<img src="bilder/large.png" alt="Hands changing the battery of a window contact" width="500">

**Version 0.6.2** · As of December 2026 · [App in the Homey App Store](https://homey.app/a/com.andresensoft.signoflife/) · [Questions in the forum](https://community.homey.app/t/164267)

**Sign of Life** tells you when a device goes silent, can no longer be reached or is running out of battery. A window contact with an empty battery does not say goodbye, it simply goes quiet. The app learns how long each device is normally silent and only speaks up when it takes unusually long.

The app only reads. It switches nothing, does not change any settings of your devices and does not add any devices itself. All data stays on your Homey.

> ℹ️ The version in the App Store is 0.5.1. Holiday mode and everything else listed from 0.5.2 on in [chapter 14](#14-new-in-the-latest-versions) is already in the [test version](https://homey.app/a/com.andresensoft.signoflife/test/) and will come to the store later.

## Contents

1. [Requirements](#1-requirements)
2. [Installation](#2-installation)
3. [First steps](#3-first-steps)
4. [What is reported](#4-what-is-reported)
5. [Messages](#5-messages)
6. [Overview and devices](#6-overview-and-devices)
7. [Batteries](#7-batteries)
8. [Holiday mode](#8-holiday-mode)
9. [Log](#9-log)
10. [Flow cards](#10-flow-cards)
11. [Dashboard widgets](#11-dashboard-widgets)
12. [All settings](#12-all-settings)
13. [Frequent questions and errors](#13-frequent-questions-and-errors)
14. [New in the latest versions](#14-new-in-the-latest-versions)

**Quick help:** [No push arrives](#push-to-the-phone) · [False alarm for a device](#13-frequent-questions-and-errors) · [What to do before a holiday?](#8-holiday-mode) · [Enter the battery type](#7-batteries)

You can tap the pictures to see them larger.

## 1. Requirements

- **Homey Pro** with Homey version 12.4.5 or newer.
- Internet only for the battery type suggestions ([chapter 7](#7-batteries)).

[↑ Contents](#contents)

## 2. Installation

1. Open the page in the Homey App Store: https://homey.app/a/com.andresensoft.signoflife/
2. Tap **Install** and choose your Homey.

You can recognise the app by this icon:

<img src="bilder/icon-app.png" alt="Sign of Life app icon: a house with a pulse line" width="72">

Homey asks for permission to access all devices. Without it the app cannot see when a device last reported.

The app is available in German, English, Dutch, French, Italian, Spanish, Swedish, Norwegian and Danish. It uses the language of your Homey.

[↑ Contents](#contents)

## 3. First steps

You set everything on the settings page: **More → Apps → Sign of Life → Settings**.

1. **Choose devices:** On the overview, tap **Choose devices** and tick the devices. **All** takes a whole room. Everything is saved right away.
2. **Send test message:** The overview asks "Do messages reach your phone?". Tap **Send test message** and then answer with **One of them**, **Both** or **None** ([chapter 5](#5-messages)).
3. **Wait two weeks:** During the learning phase, "not reporting" can be a false alarm. The app points this out with a yellow box.

<img src="bilder/en/auswaehlen.png" alt="Choosing devices: list by room with tick boxes" width="320">

> 💡 **Well suited** are devices with a battery and devices that sometimes go silent. Devices you add to Homey later are included automatically if they have a battery. You can change that under **Settings → Device selection**.

[↑ Contents](#contents)

## 4. What is reported

| Case | Meaning |
|---|---|
| **Not reporting** | The device has sent nothing for longer than usual. |
| **Unavailable** | Homey or the device's app reports it as unavailable, for longer than 30 minutes. |
| **Battery low** | The level is below 20 %. The message only ends 10 points above the threshold. |
| **Battery probably empty** | The device no longer reports or is unavailable, and the battery was already weak (30 % or less). So change the battery first. |
| **Problem solved** | The device is working again. |
| **Battery replaced** | The level rose by at least 30 points and stayed there for 3 hours, or you recorded the replacement (counts immediately). Both together give only one message. |

### How the app learns

- The limit is the **longest pause of the last 30 days times 2**. Example: if a sensor was silent for 5 hours at most, the app reports it after 10 hours.
- **A single unusually long pause** counts at most twice as much as the second longest. It only counts in full once it happens again.
- **Sensors that report regularly** learn for 7 days. Until then the app reports them after 24 hours of silence. The learned limit lies between 1 hour and 7 days.
- **Devices that only report when used** (lights, sockets, buttons, blinds, cameras, window and door contacts, pure motion sensors) learn for 14 days. Until then the app reports them after 7 days at the earliest, counted from the start of monitoring. The learned limit lies between 2 and 30 days. If such a device proves to report regularly, e.g. a socket with a measured value every minute, a limit from 12 hours is enough.
- **Smoke, water and gas alarms** and other detectors without measured values learn for 7 days. Until then, 7 days from the start of monitoring apply to them as well. The learned limit is at most 30 days.
- **The app does not learn outages as a normal pause:** an empty battery, a device that is unavailable or paused, and time in which Homey or the app was off. So if Homey was off for a longer time, the app does not report all devices as silent right away. In turn, a short dropout after a restart does not count as a sign of life.
- If Homey's history (Insights) already has values covering at least 7 days, the app uses them as a guide until the end of the learning phase, times 3 to be on the safe side.
- **Identical devices:** If you already have identical devices that have been learned, a new one takes its first limit from them.
- **Detect holidays:** If nobody is home for more than 24 hours, this time does not count for devices that only report when used. Messages about them wait until you return. This requires the presence of people to be set up in Homey. Without presence, use **holiday mode** ([chapter 8](#8-holiday-mode)).
- **Zigbee:** Here "last seen" in the Zigbee network also counts as a sign of life.
- Some devices never send values to Homey, e.g. some smoke alarms that work through a cloud. They show "no values", and the app only checks whether they are available.

### Joint outages

If a fuse, a router or a manufacturer's cloud fails, several devices go silent at once. The app recognises this by itself, there is nothing to set.

- **Reported earlier:** If at least three devices that normally report regularly go silent at the same time and belong to the same app or the same room, the message comes after about 2 hours and not only at the limit of each device.
- **One message instead of many,** with all names and the likely cause.
- **Not learned:** The time of the outage does not count as a normal pause.
- **Also bundled otherwise:** the same case on several devices at about the same time, reminders, the messages after the quiet hours and "Problem solved". For "Problem solved" the app waits up to 10 minutes for the other devices.

**This is what a joint message looks like:**

> 🔕 4 devices are not reporting  
> Workbench socket, Charger socket, Light socket, Pump socket  
> Probably a common cause: Garage · Shelly. Silent for 2 h.

[↑ Contents](#contents)

## 5. Messages

In the **Messages** tab you tick, for each case, which channels are used.

<img src="bilder/en/meldungen.png" alt="Messages tab: table with ticks per case and channel" width="320">

- **Timeline**: entry in Homey's timeline, with push if you like. *By default: on, except for "Problem solved".*
- **Flow**: starts your Flows with the cards of the app. *By default: on.*
- **Summary**: the case is counted in the summary report. *By default: ticked, the summary report itself is off.*
- **Reminder**: the case is reported again and again. *By default: ticked, the reminder itself is off.*

### Push to the phone

Homey does not let apps send push messages themselves. There are two ways.

> ⚠️ **Important:** Use only **one** way per case, otherwise the message arrives twice.

**Way A: timeline with push (without a Flow)**

1. In the table, tick the **"Timel."** column for the cases you want.
2. In the Homey app, switch on **More → Settings → Timeline → Sign of Life → Push notification**. Each user decides this for themselves.

**Way B: Flow (you choose the recipients)**

1. In the table, tick the **"Flow"** column for the cases you want.
2. Create a Flow: **When** Sign of Life *A push message is ready*, **Then** Homey *Send a push notification*.
3. Choose the recipients and insert only the tag **Text** as the text. It already names the device, type and room.

One Flow is enough for all cases. Then tap **Send test message**. The app sends one message through the timeline and one through the Flow and asks what arrived:

<p>
<img src="bilder/en/test-1.png" alt="Notice with the Send test message button" width="320">
<img src="bilder/en/test-2.png" alt="Question after the test: One of them, Both or None" width="320">
</p>

### Summary report, reminder and quiet hours

All three are off by default. Tap the row to set them up.

- **Summary report:** one message a day or a week with all open problems and a **shopping list for batteries**. It only comes if there is something to do. **Create now** sends it right away.
- **Reminder:** repeats a message as long as the problem exists, e.g. every 3 days and at most 5 times. Acknowledged problems and paused devices are not repeated.
- **Quiet hours:** Push and timeline wait until the end, e.g. from 22:00 to 7:00. After that you get one message per case with all devices. If a problem has gone by then, nothing is sent. Messages such as "Problem solved" are dropped during this time. Your other Flows still start immediately.

If holiday mode is on, the summary report says so too, with the devices that are not checked for silence.

[↑ Contents](#contents)

## 6. Overview and devices

<p>
<img src="bilder/en/uebersicht.png" alt="Overview tab: open problems, statistics and batteries" width="320">
<img src="bilder/en/geraete.png" alt="Devices tab: monitored devices by room" width="320">
</p>

The **overview** shows at the top what needs attention. Below it are statistics and batteries: problems, average time until solved, "Troublemakers" and the batteries needed in the next 30 days. **Check now** starts a check right away.

In the **Devices** tab you search, filter, sort and group the monitored devices, e.g. by room or battery level. The labels on the right mean: **Silent** (not reporting), **Offline** (unavailable), **Empty?** (battery probably empty), a percentage (battery level).

### A device's page

<img src="bilder/en/geraet.png" alt="A device's page with sign of life, battery and controls" width="320">

- **Sign of life:** when the device last reported, how much of the allowed time is used up, by when it has to report and why.
- **Battery:** level, history, type and a forecast of how long it will last.
- **Operate:**
    - **Acknowledge:** You know about it. There are no more reminders about the problem and it is left out of the summary report. In the app it stays visible until it is solved.
    - **Pause:** for 1 day, 1 week, 1 month or 3 months, e.g. if the device is off on purpose.
    - **Battery replaced:** in case the app did not notice the replacement itself.
    - **Monitor:** switches monitoring on or off.
- **Own values for this device:** own limit for "not reporting", own battery threshold, behaviour on holiday and more. An empty field uses the general value.

[↑ Contents](#contents)

## 7. Batteries

- **Level:** comes from the device. Some devices do not send a percentage, only an alarm. Then the alarm counts.
- **Forecast:** When monitoring starts, the app reads the battery history from Homey Insights (up to 6 months). If there is none, it needs about two weeks.
- **Replacement:** If the level jumps up, the app waits 3 hours. Only if it stays up does the battery count as replaced. So a short dip, e.g. caused by cold, is not a replacement.
- **Type:** Hardly any device reports its battery type itself. The app uses, in this order: your value on the device, your value for the model, a match in the community list **Battery Notes** (loaded weekly) and the information from the device's app.
- **Set the type:** **Settings → Battery types**. An entry applies to all identical devices. The type then appears in the messages and on the shopping list.
- **Apps that bring together many different devices** (e.g. Zigbee2MQTT): The app tells them apart by model. If the device's app gives no model, an entry applies to all devices of the same kind, e.g. to all its window contacts. On a device's page, **For all identical devices** is then off at first.
- **Home batteries, cars, robot vacuums and similar devices** are charged all the time. For them the app reports neither "Battery low" nor "Battery replaced". If you do want a warning, enter a value for "Battery low below" under **Own values** on the device's page.

[↑ Contents](#contents)

## 8. Holiday mode

While you are away, buttons, window and door contacts or motion sensors often stay silent for weeks because nobody uses them. Holiday mode prevents false messages about them. It is available from version 0.6.0.

<img src="bilder/en/urlaub.png" alt="Holiday mode in the settings with switch and switching device" width="360">

- **Devices that only report when used** (e.g. buttons, window and door contacts, pure motion sensors, lights): "Not reporting" is suspended.
- **Devices that report regularly** (e.g. thermostats, temperature sensors) and smoke, water and gas alarms: stay fully monitored.
- **"Battery low" and "Unavailable"**: keep running for all devices.
- **"Battery probably empty"**: for exempted devices it only comes if they are unavailable.

### Switching on and off

There are three ways. What was switched last applies.

- **By hand:** **Settings → Holiday mode**.
- **With a Flow:** Then card *Holiday mode: on* or *off*.
- **With a device, without a Flow:** Under **Device that switches holiday mode**, choose for example your virtual holiday switch. When you switch it on, holiday mode starts, when you switch it off, it ends. The app only reads the switch and never changes it.

When it is switched on or off, the app writes an entry to the timeline, even during quiet hours. The overview, the summary report and the **Sign of Life status** widget show since when the mode has been on and which devices are exempted.

### After the holiday

- For the exempted devices the time starts anew. So they are not considered silent right away.
- The app learns nothing about them from the holiday. What it learned before stays.
- If a device was already reported as silent before the holiday, the problem stays until the device reports again.

### Set it per device

On a device's page, **Own values** contains **Keep monitoring on holiday**: *automatic*, *yes* or *no*. In brackets you see what automatic means for this device. Choose *yes*, for example, for a motion sensor that someone passes even during your holiday. The choice also applies to "Detect holidays".

> ℹ️ **Difference to "Detect holidays":** That runs by itself using the presence in Homey and only takes effect after 24 hours. You switch holiday mode yourself and it applies immediately. Both work together.

[↑ Contents](#contents)

## 9. Log

<img src="bilder/en/verlauf.png" alt="Log tab: message list with time and letters" width="320">

The **log** is a message list like in an industrial plant. Each entry has a letter:

| Sign | Meaning |
|---|---|
| **C** | coming: A problem was found. "active" means it still exists. |
| **G** | going: The problem is gone, with its duration. |
| **A** | acknowledged |
| **M** | message sent, held back (quiet hours) or failed |
| **O** | operation: paused, resumed, "Battery replaced" or holiday mode on and off |
| **I** | info: short dropout or long absence, not reported. Dropouts of many devices, e.g. after a restart, are in one entry. |

The entries are kept for 30 days, 500 at most.

[↑ Contents](#contents)

## 10. Flow cards

**When …**

- Problem found: [Cause] for [Device]
- Problem solved: [Cause] for [Device]
- Battery replaced for [Device]
- Battery of [Device] is empty in [Number] days or less
- The summary report is ready
- A push message is ready

**And …**

- [Device] has a problem: [Cause]
- At least [Number] devices have a problem: [Cause]
- Monitoring of [Device] is paused
- Holiday mode is on

**Then …**

- Acknowledge the problem of [Device]
- Record battery replacement for [Device]
- Create the summary report now
- Pause [Device] for [Number] days
- Resume monitoring of [Device]
- Check devices now
- Holiday mode: [on/off]

As the device in the When cards you can also choose **Any monitored device**. The cards provide tags such as device, room, problem, battery level and battery type.

"Battery of [Device] is empty in [Number] days or less" starts only once per battery, even if the forecast fluctuates.

If several devices fail together, "Problem found" and "Problem solved" start for each device. "A push message is ready" starts once per message. "Battery replaced" starts as soon as the replacement is certain, i.e. after 3 hours or right after you recorded it.

> ⚠️ **Important:** "Problem found", "Problem solved", "Battery replaced" and "A push message is ready" only start for cases that have **Flow** ticked under **Messages**. "The summary report is ready" needs the **Fire Flow** switch in the summary report.

**Example "Water leak sensor":** When *Problem found: any problem for Basement water sensor* → Then speaker: *"The water sensor in the basement needs help"*.

**Example "Shopping":** When *The summary report is ready* → Then a note or e-mail with the tag *Shopping list*.

**Example "Renovation":** When a switch is on → Then *Pause Hallway motion sensor for 14 days*.

**Example "Tell the neighbours during a holiday":** When *Problem found: any problem for Basement water sensor*, And *Holiday mode is on* → Then an e-mail to the neighbours.

[↑ Contents](#contents)

## 11. Dashboard widgets

There are five widgets. There is nothing to set. The pictures show sample data.

**Devices with problems**: all open problems with cause and room.

<img src="bilder/en/widget-problems.png" alt="Devices with problems widget" width="320">

**Sign of Life status**: number of problems, OK, paused, acknowledged, plus holiday mode while it is on.

<img src="bilder/en/widget-status.png" alt="Sign of Life status widget" width="320">

**Batteries running out**: devices by forecast, the most urgent first.

<img src="bilder/en/widget-forecast.png" alt="Batteries running out widget" width="320">

**Last reported**: how long devices have been silent and how much of the limit is used up.

<img src="bilder/en/widget-silence.png" alt="Last reported widget" width="320">

**Rooms**: for each room, whether everything is fine.

<img src="bilder/en/widget-rooms.png" alt="Rooms widget" width="320">

[↑ Contents](#contents)

## 12. All settings

The default value is given after the colon.

### New devices

- **Monitor new devices automatically:** on. Devices you add to Homey later.
- **Only devices with a battery:** on. Applies to devices that are included automatically.
- **Watch new devices in chosen rooms automatically:** off. Only rooms you have switched on as a whole.

### Detection

- **Default: not reporting after:** 24 hours. Applies to sensors with measured values until they have been learned.
- **Learn the usual interval:** on. Own limit for each device.
- **Battery low below:** 20 %. Threshold for the warning.
- **Unavailable counts after:** 30 minutes. Avoids messages about short dropouts.

### Holiday

- **Detect holidays:** on. See [chapter 4](#4-what-is-reported).
- **Holiday mode:** off. See [chapter 8](#8-holiday-mode).
- **Device that switches holiday mode:** none. A device with on/off, e.g. a virtual switch.

### Advanced

- **Factor for the learned limit:** 2. Higher = later, but fewer false alarms.
- **Learned limit at least / at most:** 1 hour / 7 days. For sensors. The maximum also applies to lights, buttons and similar devices until they have been learned.
- **Learning phase for sensors:** 7 days. Devices that only report when used always learn for 14 days.
- **Not reporting and battery below:** 30 %. From here on it says "Battery probably empty".
- **Absence counts as long from:** 24 hours. For "Detect holidays".
- **Wait after start:** 5 minutes. No messages while Homey is starting.
- **Write log:** off. Only for troubleshooting.

<details>
<summary>Show a picture of the settings page</summary>

<img src="bilder/en/einstellungen.png" alt="Settings tab with device selection, detection and holiday mode" width="320">

</details>

The round **"?"** button at the top right opens the **Help** with all explanations to unfold.

[↑ Contents](#contents)

## 13. Frequent questions and errors

Tap a question to see the answer.

<details>
<summary><b>No push arrives</b></summary>

Set up one of the two ways under **Messages → Push to the phone** and send a test message ([chapter 5](#5-messages)).

</details>

<details>
<summary><b>Messages arrive twice</b></summary>

For this case both the timeline with push and Flow are ticked. Remove one of the two ticks.

</details>

<details>
<summary><b>"Sign of Life" is missing in Homey's timeline settings</b></summary>

It only appears after the first message. Tap **Send test message** once.

</details>

<details>
<summary><b>A device counts as "not reporting" but works</b></summary>

It rarely changes. Enter a longer time under **Own values** on the device's page or pause it.

</details>

<details>
<summary><b>Buttons or window contacts count as silent during a holiday</b></summary>

Switch on **holiday mode** ([chapter 8](#8-holiday-mode)).

</details>

<details>
<summary><b>A device is reported as silent despite holiday mode</b></summary>

It normally reports regularly, so it stays monitored. On the device's page, under **Own values**, choose *no* for **Keep monitoring on holiday**.

</details>

<details>
<summary><b>Message with "Still learning this device until …, false alarm possible"</b></summary>

The device is new. The limit gets more precise over the next few days.

</details>

<details>
<summary><b>A device shows no percentage</b></summary>

It only sends a battery alarm. Then only that counts.

</details>

<details>
<summary><b>A home battery or robot vacuum with an empty battery is not reported</b></summary>

This is intended, because these devices are charged all the time. With an own value on the device, the app does report them ([chapter 7](#7-batteries)).

</details>

<details>
<summary><b>"Battery replaced" does not come right away</b></summary>

The app waits 3 hours to see whether the new level stays. On the device's page you can also record the replacement right away.

</details>

<details>
<summary><b>No forecast</b></summary>

There is not enough history yet, or the device only reports the level in rough steps.

</details>

<details>
<summary><b>The shopping list says "unknown type"</b></summary>

Set the type for the model under **Settings → Battery types**.

</details>

<details>
<summary><b>Nothing comes right after a restart</b></summary>

During the first 5 minutes the app does not report any new problems.

</details>

<details>
<summary><b>A Flow with "Problem found" does not start</b></summary>

Under **Messages**, tick **Flow** for this case and check that the device is monitored.

</details>

<details>
<summary><b><i>Sign of Life is still starting …</i></b></summary>

Wait a few minutes and try again.

</details>

**If you have problems:** switch on the log under **Settings → Advanced** (it contains device names), reproduce the problem and send a **diagnostic report** from the app's page. Questions and feedback are welcome in the Homey forum: https://community.homey.app/t/164267

[↑ Contents](#contents)

## 14. New in the latest versions

- **0.6.2:** Fixed a crash of 0.6.1 about ten minutes after the start.
- **0.6.1:** The app needs less memory. Operation and messages are unchanged.
- **0.6.0:** [Holiday mode](#8-holiday-mode) is new. Devices from apps such as Zigbee2MQTT are told apart by model.
- **0.5.3:** If several devices fail together, one message comes instead of many. A restart of Homey no longer counts as a sign of life.
- **0.5.2:** Outages are no longer learned as a normal pause.

[↑ Contents](#contents)

[‹ All guides](../README.en.md)
