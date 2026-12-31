<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ All guides](../README.en.md)

# Daily Rhythm for Homey – User guide

🌐 [Deutsch](README.md) · **English** · [Nederlands](README.nl.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Svenska](README.sv.md) · [Norsk](README.no.md) · [Dansk](README.da.md)

<img src="bilder/icon-app.png" alt="Daily Rhythm app icon: bars and clock on orange" width="96">

**Version 2.1.0** · As of December 2026 · [App in the Homey App Store](https://homey.app/a/com.andresensoft.dailyrhythm/) · [Questions in the forum](https://community.homey.app/t/161782)

**Daily Rhythm** learns when something happens at your home every day, for example when you come home or get up, and starts your Flows in good time beforehand.

> ℹ️ The App Store has version 2.0.3. Everything marked **"from version 2.1.0"** is already in the [test version](https://homey.app/a/com.andresensoft.dailyrhythm/test/) and will come to the store later.

> 🔁 **Still using the old app "Daily Rhythm Legacy"** (grey icon)? The new one takes over your events and everything it has learned. How that works is described in [chapter 12](#12-moving-from-the-old-app).

## Contents

1. [What the app is for](#1-what-the-app-is-for)
2. [Installation](#2-installation)
3. [Add an event](#3-add-an-event)
4. [Reporting events](#4-reporting-events)
5. [How the app learns](#5-how-the-app-learns)
6. [Settings of an event](#6-settings-of-an-event)
7. [Flow cards](#7-flow-cards)
8. [Examples](#8-examples)
9. [Holidays, days off and exceptions](#9-holidays-days-off-and-exceptions)
10. [Settings page of the app](#10-settings-page-of-the-app)
11. [Dashboard widgets](#11-dashboard-widgets)
12. [Moving from the old app](#12-moving-from-the-old-app)
13. [Frequently asked questions](#13-frequently-asked-questions)
14. [New in the latest versions](#14-new-in-the-latest-versions)

**Quick help:** [Add an event](#3-add-an-event) · [Preheating](#8-examples) · [Holidays and days off](#9-holidays-days-off-and-exceptions) · [Moving from the old app](#12-moving-from-the-old-app) · [Frequently asked questions](#13-frequently-asked-questions)

You can tap the pictures to see them larger.

## 1. What the app is for

Many things happen at about the same time every day: you come home, get up, go to bed. Daily Rhythm learns when such events usually happen on each weekday and starts your Flows in good time beforehand. If an event does not happen, it can start a Flow for that too.

Examples:

- **Arrival:** The underfloor heating starts preheating two hours earlier.
- **Waking up:** Hot water or the towel radiator is ready in time.
- **Bedtime:** The lights are dimmed, the bedroom is aired.

The app does not control any devices itself. It only provides the forecast. You decide in your Flows what follows from it. On the dashboard, widgets show you what is coming up today ([chapter 11](#11-dashboard-widgets)). All data stays on your Homey.

[↑ Contents](#contents)

## 2. Installation

You need a **Homey Pro** with Homey 12.4.5 or newer.

1. Open the page in the Homey App Store: https://homey.app/a/com.andresensoft.dailyrhythm/
2. Tap **Install** and choose your Homey.

During installation Homey shows a permission for the old Daily Rhythm app. The new app uses it to fetch your data when you move. It is not allowed to do anything else.

You do not need a device. From version 2.1.0 you can add two switches for holidays and days off if you like ([chapter 9](#9-holidays-days-off-and-exceptions)).

The app is available in German, English, Dutch, French, Italian, Spanish, Swedish, Norwegian and Danish. It uses the language of your Homey, and English for any other language.

[↑ Contents](#contents)

## 3. Add an event

1. In the Homey app, open **More → Apps → Daily Rhythm → Settings** and tap **Add event**.
2. Choose a **template** (see below).
3. Enter a **name**, e.g. "Arrival" or "Arrival Alex", and tap **Create**.

You can add as many events as you like, e.g. one per person.

| Template | Preset |
|---|---|
| **Arrival** | State: on = home, off = away. A long "off" counts as a holiday. |
| **Waking up** | Moment: first report between 4:00 and 12:00 |
| **Bedtime** | Moment: last report between 19:00 and 4:00 |
| **Own event as a moment** | first report of the day |
| **Own event with state on/off** | like Arrival, but without holiday |

The difference between state and moment is explained in [chapter 4](#4-reporting-events).

[↑ Contents](#contents)

## 4. Reporting events

The app only knows what you report to it. There is a Flow action for each kind of event:

### State on/off

The action is called **Report state of …: on / off**. Example Arrival:

| When … | Then … |
|---|---|
| Front door was unlocked | Report state of Arrival: **on** |
| Front door was locked | Report state of Arrival: **off** |

The event happens when the state changes to "on" after a minimum off time (2 hours "off" by default) and stays that way for at least the confirmation time (5 minutes by default). So briefly unlocking the door when leaving and short trips do not count.

### Moment

The action is called **Report …**. Example Waking up:

| When … | Then … |
|---|---|
| Bedroom light was turned on | Report Waking up |

For each day, the **first** or the **last** report in the time window counts. Reports less than 10 minutes apart count as one. So a motion sensor that reports all the time is not a problem.

> 💡 The more reliable the report, the better the forecast. Door locks, light switches and motion sensors work well.

[↑ Contents](#contents)

## 5. How the app learns

- **Forecast:** The app takes the last 4 same weekdays, e.g. the last 4 Mondays, and uses the median. A single outlier hardly shifts it.
- **Similar weekdays:** If the usual time of other weekdays lies within the same tolerance window, their days count at half weight, e.g. Tue to Fri for Monday. A single untypical day then matters less. The weekly table then says "with Tue, Wed", for example. Weekdays with their own time, such as the weekend, stay separate. You can turn this off under "Advanced" ([chapter 6](#6-settings-of-an-event)).
- **Confidence:** the share of these days on which the event happened within ±30 minutes of the expected time. Days without the event (e.g. working from home for "Arrival") count against it.
- **Learning phase:** A weekday needs 3 hits for its own forecast. Until then the app uses all weekdays (Mon–Fri) or the weekend together and shows "Provisional", with half the confidence. After about 3 weeks every weekday has its own forecast.
- **No regular pattern:** If an event never or rarely happens on a weekday, the app does not forecast anything for that day.
- **Day boundary:** For the statistics, a day starts at 4:00. So 0:30 still belongs to the evening before.
- **Next occurrence:** The triggers always look at the next expected occurrence. If the event is done today or did not happen, the forecast for tomorrow applies straight away. So lead times also work across midnight and 4:00.

### Quiet time (only for state)

If you also lock the door from the inside at night, turn on **"Off" during quiet time is not a break** for the "Arrival" event and set the quiet time (22:00–06:00 by default).

- Locking the door during quiet time then counts as night rest. Unlocking it in the morning is not an arrival.
- If you come home during quiet time and lock the door from the inside right away, that counts as an arrival.
- If you leave home early, e.g. at 5:30, the app shows "night rest" at first. If "off" lasts until 3 hours after the end of quiet time, it counts as leaving in hindsight.

[↑ Contents](#contents)

## 6. Settings of an event

Tap an event on the app's settings page, scroll down to **Settings**, change the values and tap **Save**. Changes also apply in hindsight: the app re-evaluates all stored reports.

**For all events**

- **Forecast on these days** (default: all days): buttons Mon to Sun. On days you have deselected there is no forecast and there are no triggers, but the app still learns. At least one day must be selected.
- **Minimum confidence for triggers** (50 %): Below this, the trigger "before / after the expected time" does not fire.

**Only for state on/off**

- **Confirmation time** (5 min): "on" must last this long.
- **Minimum off time** (2 h): it must have been "off" this long before.

**Only for moment**

- **Time window from / until** (depending on the template): Only reports within it count. 4:00 to 4:00 is the whole day.
- **Which report counts** (first or last): first e.g. for waking up, last for bedtime.

### Advanced

Fields you need less often are collapsed. Next to "Advanced" you see "default" or "changed (n)", and a button resets them to the values of the template.

- **Same weekdays used** (4): 3 to 8, see [chapter 5](#5-how-the-app-learns).
- **Minimum number of hits** (3): from when a weekday gets its own forecast.
- **Tolerance** (30 min): ± around the expected time. A "before" trigger still counts as in time for this long.
- **Include similar weekdays** (on): see [chapter 5](#5-how-the-app-learns).

Only for state:

- **"Off" during quiet time is not a break** (off) and **Quiet time from / until** (22:00 / 06:00): see [chapter 5](#5-how-the-app-learns).
- **Long "off" is a holiday for all events** (on for Arrival) and **Holiday after** (36 h): see [chapter 9](#9-holidays-days-off-and-exceptions).

[↑ Contents](#contents)

## 7. Flow cards

For all cards with "…", you choose the event from the list.

### When …

- **…: … minutes before / after the expected time, only if not happened yet / always:**
  - Fires once per occurrence at this distance from the expected time, 0 to 1440 minutes, also across midnight and 4:00.
  - **before + only if not happened yet:** the lead time, e.g. preheating. For state events only while the state is "off". If you were still at home at that time and leave later, the card fires when you leave.
  - **after + only if not happened yet:** "has not happened by then", e.g. stop preheating if you are still not home 45 minutes after the usual time.
  - **after + always:** X minutes after the expected time, whether the event has happened or not.
  - It does not fire below the minimum confidence of the event, during a pause or holiday, with "suspend today" or on an exception day without triggers.
  - It catches up on missed times (e.g. after a restart): "before" until the end of the tolerance, "after" at most 60 minutes late.
  - Tags: expected time, confidence, typical deviation, already happened (yes/no).
- **… detected:** The app has counted the event. Tags: time, deviation from the forecast in minutes.
- **State of … reported:** fires on every "on" or "off" report, immediately and even if the state has not changed. Unlike "… detected", it also fires when you leave. Tags: state (on/off), "State is on" (yes/no), time. Only for events with a state.
- **New forecast for …:** when the forecast for the next occurrence changes: at 4:00, with new data and right after the event is done or did not happen today (then for tomorrow).
- **Holiday detected automatically** (from version 2.1.0): when an arrival has been "off" for longer than set under "Holiday after" and all forecasts are therefore resting. Does not fire for a pause started by a Flow or switch. Tag: "Since", the start of the absence.
- **Holiday ended** (from version 2.1.0): when the detected holiday is over after the confirmed arrival. Tag: "Since".

### And …

- **… is (not) expected within … minutes:** true as long as the next occurrence has not happened yet and is at most this many minutes away, also across 4:00.
- **… has (not) happened today**
- **Confidence for … is at least / is below … %:** confidence of the next occurrence, the same value as in the "Confidence" tag.
- **Forecasts are (not) paused:** paused by a Flow or because of a holiday.
- **Today is (not) an exception day**
- **Days are (not) treated like …** (from version 2.1.0): true while "Treat days like … from today on" runs with this weekday. "Treat today like …" for a single day does not count.

### Then …

- **Report …** (for moments)
- **Report state of …: on / off** (for states)
- **Suspend the forecast for … today:** no triggers for the next occurrence, the day is not learned. If the event has already happened today, it applies to tomorrow.
- **Treat today like …:** for public holidays, applies to all events. Between 0:00 and 4:00 it applies to the new calendar day. Undo it by choosing the actual weekday.
- **Mark today as …:** exception day with triggers continuing, exception day without further triggers or normal day ([chapter 9](#9-holidays-days-off-and-exceptions)). Between 0:00 and 4:00 it applies to the new calendar day.
- **Pause all forecasts for … days:** from today, e.g. before a holiday. After a pause of more than 90 days, learning starts over because the app only keeps reports for 90 days.
- **Pause all forecasts until resumed** (from version 2.1.0): from today, without an end date, until "End pause".
- **Treat days like … from today on** (from version 2.1.0): Every day counts as the chosen weekday for all events, e.g. for days off at home ([chapter 9](#9-holidays-days-off-and-exceptions)).
- **Restore normal weekdays** (from version 2.1.0): ends "Treat days like … from today on" and also lifts "Treat today like …".
- **End pause:** ends the pause and lifts "suspend today" for all events.

### Tags for every Flow

There are three global tags for each event: "Arrival: expected time", "Arrival: confidence" and "Arrival: next day" (weekday), each with the name of the event. They refer to the **next** occurrence, so after you get up they are already about tomorrow. You can use them in any Flow, e.g. in a notification.

[↑ Contents](#contents)

## 8. Examples

### Preheating before you arrive

Create a Logic variable **Preheat** (yes/no) and these Flows:

| When … | Then … |
|---|---|
| Arrival: **120** minutes **before** the expected time, only if not happened yet | Preheat = yes |
| Arrival: **45** minutes **after** the expected time, only if not happened yet | Preheat = no |
| Front door was unlocked | Preheat = no |

In your heating Flows, treat "Preheat = yes" like "someone is home". When you get home, the normal presence takes over.

### More ideas

- *Waking up: 120 minutes before the expected time* → turn on the underfloor heating in the bathroom (so at 3:00 if you get up at 5:00).
- *Waking up: 60 minutes after the expected time, always* → turn the bathroom heating back down.
- *Bedtime: 15 minutes before the expected time* → dim the lights in the living room.
- *Arrival: 30 minutes after the expected time, only if not happened yet* → notification "Later today?".

> 💡 Just watch the app for the first few weeks. The settings page shows you how well the forecast matches your habits.

[↑ Contents](#contents)

## 9. Holidays, days off and exceptions

**What fits your situation?**

| Situation | What to use |
|---|---|
| You are away on a trip | nothing, with an "Arrival" event the app detects it by itself, or the **Vacation** switch |
| You have time off and are at home | the **Days off at home** switch |
| Today is a public holiday | **Treat today like Sunday** |
| One event does not fit today, e.g. working from home | **Suspend the forecast for … today** |
| The whole day is different, e.g. someone is ill | **Exception day** |
| An event only happens on certain weekdays | **Forecast on these days** |

### Holiday

**Automatic:** For events with "Long "off" is a holiday for all events" (Arrival template) the app detects a holiday by itself as soon as the state has been "off" for more than 36 hours. All forecasts then rest, and these days are not learned for any event. The holiday is over with the next arrival.

**Pause it yourself:** If you want quiet right from the moment you leave, there are three ways. Paused days do not fire anything and are normally not learned.

- Turn on the **Vacation** switch (from version 2.1.0, see below)
- The card **Pause all forecasts until resumed** (from version 2.1.0), ended with **End pause**
- The card **Pause all forecasts for … days**, which ends by itself

### Days off at home

From version 2.1.0, **Treat days like Saturday from today on** turns every day into a Saturday, without a daily Flow. This applies to all events, and the triggers keep running with the Saturday times. **Restore normal weekdays** ends it. The **Days off at home** switch makes it even easier.

If you have deselected Saturday for an event under "Forecast on these days", it does not fire anything during this time.

### Two switches: "Vacation" and "Days off at home" (from version 2.1.0)

<img src="bilder/device-vacation.png" alt="Vacation device: switch with a suitcase" width="110"> <img src="bilder/device-home.png" alt="Days off at home device: switch with a house and a cup" width="110">

The app comes with two devices that you can tap like any switch, put on the dashboard or switch in Flows. To add them: **Devices → + → Daily Rhythm**, then **Vacation switch** or **Days off at home switch**.

- **Vacation:** on = pause without an end date, off = end pause.
- **Days off at home:** on = every day like Saturday, off = normal weekdays. You choose another weekday in the settings of the device under **Treat days like**.

The switches always show the actual state, even if a Flow has changed it. The "Vacation" switch does not show an automatically detected holiday, because that is not a pause.

### Mode: what applies right now? (from version 2.1.0)

<img src="bilder/en/mode.png" alt="Mode section: every day like Saturday, with the two switches for learning" width="320">

The **Mode** section in the app settings and the "Routines today" widget show what applies right now and since when, e.g. "Every day like Saturday since 12/10".

<img src="bilder/en/widget-mode.png" alt="Routines today widget with the line Every day like Saturday since 12/10" width="320">

There you also decide whether the app keeps learning during this time. Both are off at first:

- **Learn days treated like another weekday:** On means that the days off count for the chosen weekday.
- **Learn paused days:** On means that nothing fires, but the reports still count. Leave it off if you are away during the pause.

> ⚠️ **More than 90 days:** The app keeps reports for 90 days. If a pause lasts longer, learning starts over afterwards. The same applies to "Treat days like … from today on" without learning. From day 30, the "Mode" section tells you the date.

### Public holidays

On a public holiday, run **Treat today like Sunday**, e.g. with a calendar app. This applies to all events and only for today.

### One event does not fit

- **Only today:** **Suspend the forecast for … today**, e.g. the arrival when you work from home. The day then does not distort the statistics of this event.
- **Regular days off:** If you only need the arrival on weekdays, for example, select only Mon to Fri for the event under **Forecast on these days**. Nothing fires at the weekend then, and on Friday evening the next occurrence is Monday. A public holiday with "Treat today like Sunday" then also counts as a day off.

### Exception days

<img src="bilder/en/exceptions.png" alt="Exception days section with one suggested day" width="320">

- **Exception day:** If the whole day is different, e.g. because someone is ill, mark it as an exception day. It is then not learned for **any** event. You can do this in the app settings, in the "Exception day" widget or with a Flow. You choose whether the triggers keep running today or not.
- **Unusual days:** If at least two events differ on a day, the app suggests it. **Don't count** turns it into an exception day afterwards, **It was fine** hides the suggestion. Nothing happens without you.
- **Afterwards for one event:** Under "History of the last 8 weeks" you take out any day with **don't count** and bring it back with **count again** ([chapter 10](#10-settings-page-of-the-app)).

[↑ Contents](#contents)

## 10. Settings page of the app

You open it under **More → Apps → Daily Rhythm → Settings**. It has three levels: overview, event and subpages. The pictures show sample data.

### Overview

<img src="bilder/en/settings-overview.png" alt="Overview with events, mode, exception days and logging" width="320">

- **Events:** one card per event with the expected time, countdown and confidence, "done" or the learning progress. Tap it to open the page of the event.
- **Mode** and **Exception days:** see [chapter 9](#9-holidays-days-off-and-exceptions).
- **Logging:** writes details to the app log, only for troubleshooting. Off by default.
- **"?"** at the top right opens the **Help** with eleven chapters to unfold.

### Page of an event

<img src="bilder/en/settings-event.png" alt="Page of the Arrival event with next occurrence, week and history for Monday" width="320">

- **Next occurrence:** time, today or tomorrow, countdown, confidence and status
- **Forecast per weekday:** one bar per day. The height shows the confidence, the expected time is above it. Grey stubs mean: no forecast ("···" still learning, "–" no pattern, "off" on deselected days).
- **History for [weekday]:** the last same weekdays as dots. The line is the expected time, the band is the tolerance window, a ring is an outlier.
- **Settings:** see [chapter 6](#6-settings-of-an-event)
- **Delete learned data:** deletes reports and what has been learned, the event stays.
- **Delete event:** deletes the event with all its data. Flows with this event then report "Event not found".

### Subpages

<img src="bilder/en/settings-history.png" alt="History of the last 8 weeks in dark mode, with the rating of each day" width="320">

- **Forecast per weekday:** time, confidence, hits and note for each weekday
- **History of the last 8 weeks:** one row per day with the actual time, the forecast at that time, the deviation and the rating
- **Last reports:** the last 30 reports with their time

Light and dark follow your phone. On the iPhone, a white strip remains at the bottom in dark mode. It belongs to the Homey app.

### Rating in the history

For each day you see the role it plays in today's forecast for its weekday:

| Rating | Meaning |
|---|---|
| ✓ counted | is included and lies within the tolerance window around the forecast |
| ⚠ outlier (yellow) | is included but lies further away. It hardly shifts the median but lowers the confidence. |
| ✗ no occurrence | is included, the event did not happen that day. Lowers the confidence. |
| · too old | no longer among the last same weekdays |
| ⊘ not counted (grey) | suspended, paused, holiday, exception day, "like another weekday" or taken out by you |
| · today | the day is still running |

On the subpage "History of the last 8 weeks", every day has **don't count**. This takes it out of the statistics completely, e.g. a day with a doctor's appointment. The next older same weekday takes its place. **count again** brings it back; this also works for days on which you used "suspend today". Pauses and holidays can only be ended through the pause or the arrival, and you lift an exception day on the overview with **count again**.

### Status of an event

- *Waiting for the first report*
- *Learning (2 of 3)*
- *Provisional: weekdays combined* or *weekend combined*
- *Forecast active*
- *Too uncertain for triggers*
- *No regular pattern*
- *No forecast today (day off)*
- *Suspended today*, *Paused through …*, *Paused until resumed*, *Holiday detected*, *Exception day, no triggers today*, *Did not happen today*

If a different weekday applies today, it says e.g. "· like Sunday" after it.

[↑ Contents](#contents)

## 11. Dashboard widgets

There are four widgets. Three of them only display something, the "Exception day" widget has buttons.

1. Add a widget to the dashboard in the Homey app and choose **Daily Rhythm** among the apps.
2. Choose one of the widgets. For "Event" and "Event tile", choose the event in the widget settings. If you choose none, they show the first event from the app settings.

The pictures show sample data.

### Routines today

All events with the expected time, countdown and confidence. You set the order: by expected time or as in the app settings.

<img src="bilder/en/widget-overview.png" alt="Routines today widget with four events" width="320">

### Event

One large event with the confidence in % and the forecast for every weekday. During the learning phase it shows the progress.

<img src="bilder/en/widget-event.png" alt="Event widget: Arrival at 17:20 with the forecast for the week" width="320">

<img src="bilder/en/widget-event-learning.png" alt="Event widget in the learning phase: 0 of 3 days" width="320">

### Event tile

One event in small.

<img src="bilder/en/widget-tile.png" alt="Two event tiles: Arrival and Waking up" width="320">

### Exception day

Shows whether today is a normal day or an exception day, plus suggested unusual days. With the buttons you mark a day and undo it again. In the widget settings you choose whether the triggers continue on an exception day or stop for the rest of the day.

<img src="bilder/en/widget-exception.png" alt="Exception day widget with one suggested day" width="320">

### What the displays mean

| Display | Meaning |
|---|---|
| **17:20**, "in 2 h 42 min" | expected time today and the time until then. Once that time is reached, it says "due now". |
| Bar | Confidence. Yellow means below the minimum confidence, the triggers do not fire then. |
| green tick with a time | already happened today, below it the expected time and "tomorrow …" |
| time crossed out | did not happen today |
| ● **learning**, "Monday: 1 of 3 days" | learning phase: how many of the required hits today's weekday already has |
| "First forecast Thu 1/10 at the earliest" | the earliest day with a forecast if the event happens every day from today |
| grey, "resting today" | pause or holiday, the reason is at the top of the widget. For "suspended today" it is shown right at the event. |
| "Every day like Saturday since 12/10" or "Paused since …" | the current mode, at the top of "Routines today" (from version 2.1.0, [chapter 9](#9-holidays-days-off-and-exceptions)) |
| "provisional" | the forecast comes from the weekdays or the weekend combined |
| grey, "No forecast today (day off) · Mon 17:00" | the day is deselected for the event, followed by the next occurrence. In the week it says "off". |
| "Waiting for the first report" | no report has arrived for the event yet |

**Icons:** door for arrival, sun for waking up, moon for bedtime, clock for your own events. The icon depends on the template the event was created with.

The widgets update with every report and every minute. Light and dark follow the dashboard.

[↑ Contents](#contents)

## 12. Moving from the old app

Since version 2.0, Daily Rhythm is a new app in the App Store. The old app is now called **"Daily Rhythm Legacy"** and has a grey icon. It keeps working until you have switched but is no longer developed. The old and the new app may run at the same time.

**The new app takes over by itself:** events with all settings, everything learned, exception days, public holidays and pauses.

**This does not happen automatically:** You switch Flows and widgets by hand, because Homey does not let apps change either of them.

### How to move

1. **Update the old app.** It needs at least version 1.2.2, otherwise it cannot pass on its data.
2. **Install the new app** and open its settings. If it has no events of its own yet, it fetches everything from the old app on its first start. The section **"Move from the old app"** appears at the top with the date of the takeover.
3. **Switch Flows:** In every Flow, replace the cards of the old app with the cards of the same name in the new app, including the tags. For the old cards "… expected in … minutes" and "… did not happen", use the card "… minutes before / after the expected time, only if not happened yet".
4. **Swap widgets:** Add the widgets of the new app to the dashboard and delete the old ones.
5. **Get the latest state:** As long as your Flows still report to the old app, only that one keeps learning. After switching, tap **Take over again** once. This replaces all events of the new app with those of the old one. The new app keeps a running "Treat days like … from today on", a pause without an end and your choice for learning (from version 2.1.0).
6. **Remove the old app.**

<img src="bilder/en/move.png" alt="Section Move from the old app in the app settings" width="320">

> ⚠️ If you have already added your own events in the new app, it does not take over anything by itself. Tap **Take over data** then. Your new events are replaced in the process.

### If you stay with the old app

The old app (version 1.2.3) learns and calculates in the same way, so most of this guide applies to it as well. These things are only in the new app:

- everything marked "from version 2.1.0": the switches "Vacation" and "Days off at home", the pause without an end, "Treat days like … from today on" and the triggers for holidays
- **Bug fixes from 2.0.3:** In the old app, "Suspend the forecast for … today" can also affect the next day during the learning phase or when used a second time. After a late arrival it also keeps showing "Did not happen today".

[↑ Contents](#contents)

## 13. Frequently asked questions

Tap a question to see the answer.

<details>
<summary><b>There is still no forecast after a few days</b></summary>

The app needs 3 hits for the weekdays combined and about 3 weeks for each single weekday. Check under "Last reports" whether the reports arrive.

</details>

<details>
<summary><b>The card says "No event yet"</b></summary>

First add an event in the app settings.

</details>

<details>
<summary><b>My event is missing in "Report state"</b></summary>

It was created as a moment. Use "Report …" or add an event with state on/off.

</details>

<details>
<summary><b>An arrival is detected in the morning although I only unlocked the door</b></summary>

The door is locked at night. Turn on the quiet time for the event ([chapter 5](#5-how-the-app-learns)).

</details>

<details>
<summary><b>After getting up, the "expected time" tag already shows the time for tomorrow</b></summary>

This is intended: the tags refer to the next occurrence. To check whether it has already happened today, use "… has happened today".

</details>

<details>
<summary><b>"… before the expected time" does not fire</b></summary>

- The event has already happened today, or the state was "on" at that time. The card then fires as soon as it changes to "off".
- The confidence is below the minimum confidence (status "Too uncertain for triggers").
- There is a pause, a holiday or an exception day without triggers, the event is suspended today, or the day is deselected under "Forecast on these days". The "Mode" section shows what applies right now (from version 2.1.0).

</details>

<details>
<summary><b>The "Vacation" switch is off although the app has detected a holiday</b></summary>

This is intended. The switch only shows a pause you started yourself. You see the detected holiday in the widget and in the app settings, and you can start a Flow with "Holiday detected automatically" (from version 2.1.0).

</details>

<details>
<summary><b>The "Event" widget shows a different event than I want</b></summary>

Choose the event in the widget settings. If you choose none, it shows the first event from the app settings.

</details>

<details>
<summary><b>The widget says "Event not found"</b></summary>

The event was deleted. Choose another one in the widget settings.

</details>

<details>
<summary><b>The first forecast comes later than the widget says</b></summary>

The widget shows the earliest day if the event happens every day from today. Days without a report, pauses or holidays push it back.

</details>

<details>
<summary><b>I have renamed an event, the card still shows the old name</b></summary>

The card still works. Select the event again so that the new name appears.

</details>

<details>
<summary><b>A single day does not fit at all (outlier)</b></summary>

It is marked yellow in the history. It hardly shifts the median but lowers the confidence. If the day was an exception, take it out with "don't count".

</details>

<details>
<summary><b>I also want to start a Flow when I leave</b></summary>

Use the trigger "State of … reported" and check the tag "State is on" in the Flow. "… detected" only fires on arrival.

</details>

<details>
<summary><b>"Please update the old app to version 1.2.2 or later first."</b></summary>

The old app is too old for the move. Update it in the Homey app and open the settings of the new app again.

</details>

<details>
<summary><b>"The old app does not answer. Is it running?"</b></summary>

The old app is installed but stopped or just starting. Start it and tap "Take over data".

</details>

<details>
<summary><b>"The old app has no events, there is nothing to take over."</b></summary>

No event has been added in the old app. Add your events directly in the new app ([chapter 3](#3-add-an-event)).

</details>

<details>
<summary><b>What happens when the clocks change?</b></summary>

Nothing special. The app calculates in local time, 17:00 stays 17:00.

</details>

<details>
<summary><b>What data does the app store?</b></summary>

The times of your reports of the last 90 days and your exceptions, locally on Homey. The app does not send anything to a cloud.

</details>

### Getting help

Ask in the Homey forum: [German](https://community.homey.app/t/161783) or [English](https://community.homey.app/t/161782).

If there is a bug, a diagnostic report helps:

1. At the bottom of the app settings, turn on **Enable logging** and wait until the problem occurs again.
2. In the Homey app, open **More → Apps → Daily Rhythm** and send a **diagnostic report**.
3. Post the log ID shown in the forum.

[↑ Contents](#contents)

## 14. New in the latest versions

- **2.1.0** (test version): Holidays and days off without a daily Flow, with a pause without an end, "Treat days like … from today on" and the switches "Vacation" and "Days off at home". New triggers "Holiday detected automatically" and "Holiday ended". Settings and widget show the mode and since when it applies ([chapter 9](#9-holidays-days-off-and-exceptions)).
- **2.0.3:** "Suspend the forecast for … today" always affects the right day. "Take over data" no longer deletes your events if the old app has none. The status is correct again after a late arrival.
- **2.0.1:** "Pause all forecasts for … days" accepts more than 60 days.
- **2.0.0:** New app in the App Store with a move from the old one ([chapter 12](#12-moving-from-the-old-app)).

[↑ Contents](#contents)

[‹ All guides](../README.en.md)
