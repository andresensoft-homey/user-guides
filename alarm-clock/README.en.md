<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ All guides](../README.en.md)

# Alarm Clock for Homey – Guide

🌐 [Deutsch](README.md) · **English**

<img src="bilder/large.png" alt="Blue alarm clock with two bells on a bedside table, behind it a bed in the morning sun" width="500">

**Version 0.1.2** (test version) · January 2027 · [Install the test version](https://homey.app/a/com.andresensoft.alarmclock/test/)

With **Alarm Clock** you change Homey's own alarms right on your dashboard: switch them on and off, change the time and the weekdays, or skip an alarm just once. In Flows you set alarms to a time, start something shortly before an alarm rings and use the alarm time as a tag.

Homey itself still does the ringing. Whatever you change here also applies in the Homey app right away.

> ⚠️ **First test version:** Do not rely on it alone to wake you up yet. Set another alarm as well for important appointments.

## Contents

1. [Requirements](#1-requirements)
2. [Installation](#2-installation)
3. [Add the widget to your dashboard](#3-add-the-widget-to-your-dashboard)
4. [Set an alarm](#4-set-an-alarm)
5. [Skip once](#5-skip-once)
6. [Flows](#6-flows)
7. [App settings](#7-app-settings)
8. [Privacy](#8-privacy)
9. [Questions and errors](#9-questions-and-errors)
10. [New in the latest versions](#10-new-in-the-latest-versions)

**Quick help:** [Widget](#3-add-the-widget-to-your-dashboard) · [Skip once](#5-skip-once) · [Flows](#6-flows) · [Errors](#9-questions-and-errors)

Tap a picture to see it larger.

## 1. Requirements

- **Homey Pro** with Homey 12.4.5 or newer
- At least one **alarm in the Homey app**. You always create new alarms there, this app can only change them.

[↑ To the contents](#contents)

## 2. Installation

The app is still a test version and cannot be found in the App Store.

1. Open this link: https://homey.app/a/com.andresensoft.alarmclock/test/
2. Tap **Install** and choose your Homey.

You can recognise the app by this icon:

<img src="bilder/icon-app.png" alt="Alarm Clock app icon: white alarm clock on blue" width="72">

The app is available in German and English.

[↑ To the contents](#contents)

## 3. Add the widget to your dashboard

1. Open your **dashboard** in the Homey app and add a widget.
2. Choose the app **Alarm Clock** and the widget **Alarms**.

<img src="bilder/en/widget.png" alt="Widget with the next alarm and three alarms with switches" width="320">

At the top you see which alarm rings next. Below it are all alarms, sorted by time.

The widget settings offer two options:

- **Alarm:** The widget shows only this one alarm. Empty shows all of them.
- **Hide switched-off alarms:** Only the alarms that will ring remain.

[↑ To the contents](#contents)

## 4. Set an alarm

- **On or off:** Tap the switch.
- **Change the time or the days:** Tap the alarm, change it and tap **Save**.

<img src="bilder/en/widget-bearbeiten.png" alt="Editing an alarm in the widget: time, weekdays, Save and Skip once" width="320">

With **−5** and **+5** you move the time by five minutes.

> ℹ️ Without a weekday the alarm rings once and then switches itself off. It is then listed as **Once**.

[↑ To the contents](#contents)

## 5. Skip once

Day off tomorrow? Tap the alarm and then **Skip once**. The widget then shows **Skipped** with the date.

<img src="bilder/en/widget-auslassen.png" alt="Widget with an alarm that is skipped tomorrow" width="320">

- The alarm stays silent next time and then rings again as usual.
- With **Ring after all** you take it back.
- If you change the time in the meantime, the next ring at the new time is skipped.

**How it works:** The app switches the alarm off and on again about two minutes after the skipped ring. Until then the Homey app shows it as off. If you switch it on again there yourself, it rings as usual. If Homey is off at that moment, the app switches the alarm on again at the next start.

> ⚠️ Do not delete the app while an alarm is being skipped. The alarm would stay off.

[↑ To the contents](#contents)

## 6. Flows

### When

- **An alarm rings in … minutes:** starts the Flow before the alarm rings, with 0 minutes exactly at the alarm time. Skipped and switched-off alarms do not count.
- **The next alarm has changed:** starts when another alarm or another time comes next.

### And

- **An alarm rings within … hours**
- **An alarm is skipped next time**

### Then

- **Set an alarm to a time:** You can type a time such as 06:30 or insert a tag.
- **Switch an alarm on or off**
- **Skip an alarm once:** With **The next alarm** it is always the one that rings first.
- **Do not skip an alarm after all**

### Tags

In all Flows you find the time, name and weekday of the next alarm and the time of every single alarm.

### Examples

- **Coffee when you get up:** When "Work rings in 15 minutes", then switch on the coffee machine. If you change the alarm, the Flow follows on its own.
- **Holiday:** When you switch on your holiday switch in the evening, then "Skip The next alarm once".
- **Reminder in the evening:** When it is 22:00 and no alarm rings within the next 12 hours, then send yourself a message.

[↑ To the contents](#contents)

## 7. App settings

In the Homey app under **More → Apps → Alarm Clock → Settings** you can do the same as in the widget.

<img src="bilder/en/einstellungen.png" alt="Settings page with the next alarm, all alarms and the history" width="320">

The **History** shows the last 30 changes by this app and whether they came from a Flow, the widget or the settings. The **question mark** at the top right opens this guide.

[↑ To the contents](#contents)

## 8. Privacy

The app works only on your Homey and sends nothing to the internet. It may see and change Homey's alarms. It does not access devices or Flows.

> ℹ️ On a Homey before version 13.7.1 Homey does not know this limit yet. There the app would technically have more rights, but it only uses the alarms.

[↑ To the contents](#contents)

## 9. Questions and errors

<details>
<summary><b>My alarm does not show up in the widget</b></summary>

New alarms show up after one minute at the latest. Also check the widget settings: a single alarm may be chosen there or switched-off alarms may be hidden.

</details>

<details>
<summary><b>"Homey's alarms cannot be read right now"</b></summary>

Usually Homey is just restarting. The app tries again every minute. If it stays that way, restart the app under **More → Apps → Alarm Clock**.

</details>

<details>
<summary><b>"Homey did not accept the change"</b></summary>

After every change the app checks whether it really arrived in Homey. If you see this message, the old setting still applies. Please try again in a moment.

</details>

<details>
<summary><b>"… is not a valid time" in a Flow</b></summary>

The card understands for example 06:30, 6.30, 0630, 6 and 6:30 PM. A value such as 6.5 is ambiguous and is rejected.

</details>

<details>
<summary><b>Can the app create or delete alarms?</b></summary>

No, that only works in the Homey app.

</details>

[↑ To the contents](#contents)

## 10. New in the latest versions

- **0.1.2:** The App Store page links to the guide and the [forum topic](https://community.homey.app/t/164365).
- **0.1.1:** New app image. The question mark in the settings opens this guide.
- **0.1.0:** First test version.

[↑ To the contents](#contents)

[‹ All guides](../README.en.md)
