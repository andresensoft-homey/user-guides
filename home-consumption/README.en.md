<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ All guides](../README.en.md)

# Home Consumption for Homey – User guide

🌐 [Deutsch](README.md) · **English**

<img src="bilder/large.png" alt="Hand on the thermostat of a radiator, a glass of water on the windowsill" width="500">

**Version 0.6.0** (test version) · As of January 2027 · [Install the test version](https://homey.app/a/com.andresensoft.meterportal/test/) · [Questions in the forum](https://community.homey.app/t/164322)

**Home Consumption** shows you in Homey how much **heating, hot water and cold water** your flat uses each month and compares it with last year. The app fetches the values once a month from the online portal of your metering service. This works with **PROHKA portals**, with the **uVI portal of BFW** and with the **tenant portal of Techem**. You can try out seven more portals, see [chapter 1](#1-requirements).

> ℹ️ **Please note:** The app is unofficial and is not made by any of the metering services and portals named here. It only shows what the portal says. Only the figures of your metering service count for the bill.

## Contents

1. [Requirements](#1-requirements)
2. [Installation](#2-installation)
3. [Entering your credentials](#3-entering-your-credentials)
4. [Adding devices](#4-adding-devices)
5. [What the devices show](#5-what-the-devices-show)
6. [Viewing the values](#6-viewing-the-values)
7. [Dashboard widget](#7-dashboard-widget)
8. [When the app fetches the values](#8-when-the-app-fetches-the-values)
9. [Implausible values](#9-implausible-values)
10. [Privacy](#10-privacy)
11. [Frequently asked questions and errors](#11-frequently-asked-questions-and-errors)
12. [Diagnosis and help](#12-diagnosis-and-help)
13. [New in the latest versions](#13-new-in-the-latest-versions)

**Quick help:** [Entering your credentials](#3-entering-your-credentials) · [Adding devices](#4-adding-devices) · [Implausible values](#9-implausible-values) · [Fetch errors](#11-frequently-asked-questions-and-errors) · [Help](#12-diagnosis-and-help)

You can tap the pictures to see them larger.

## 1. Requirements

- **Homey Pro** with Homey 12.4.5 or newer
- Access to the **portal of your metering service**, see the lists below. You find its address in the message the metering service sends you about new consumption values.
- The **email address** and the **code** or **password** you use to sign in there in your browser

**These portals work:**

- **PROHKA:** The address ends in **prohka-cloud.de**.
- **BFW** (uVI portal): **www.bfwka.de**, without cold water
- **Techem** (tenant portal): **mieter.techem.de**

**To try out:** These portals are built in, but nobody has confirmed them with a real account yet.

- **ista EcoTrend:** **ecotrend.ista.de**, without two-factor sign-in
- **KALO:** **meine.kalo.de**
- **Minol:** **webservices.minol.com**
- **BRUNATA Munich** (BRUdirekt): **nutzerportal.brunata-muenchen.de**. Cold water is all the water there, hot water is included.
- **Aareon**, portal of many landlords: The address ends in **aareon.com**, for LEG it is **portal.leg-wohnen.de**. If your landlord uses a different address, post it in the forum.
- **araApp:** **ara-app.de**
- **Portal24** by Immoware24: **www.portal24.com**

Do you use one of them? Then try it and tell us in the [forum](https://community.homey.app/t/164322) whether it works. If it does not, the diagnosis helps ([chapter 12](#12-diagnosis-and-help)).

> 💡 First sign in to the portal once in your browser. If that works and you see your values, the app has everything it needs as well.

> ⚠️ The app signs in automatically with your access once a month. Please check the terms of use of your portal yourself to see whether this is allowed.

Does your metering service use a completely different portal? More providers can be added if someone helps with suitable data. Feel free to write about it in the [forum](https://community.homey.app/t/164322).

[↑ Contents](#contents)

## 2. Installation

The app is still a test version and cannot be found in the App Store.

1. Open this link: https://homey.app/a/com.andresensoft.meterportal/test/
2. Tap **Install** and choose your Homey.

If the app is already installed, the same link updates it to the latest test version.

You can recognise the app by this icon:

<img src="bilder/icon-app.png" alt="Home Consumption app icon: roof with bars on blue" width="72">

The app is available in German and English. In German it is called "Zählerportal".

[↑ Contents](#contents)

## 3. Entering your credentials

1. In the Homey app, open **More → Apps → Home Consumption → Settings**.
2. Under **Access to the portal**, enter the link, the email address and the code or password.
3. Tap **Save**.
4. Tap **Fetch now**. The button appears further up once you have saved. After a short while your values are shown there. With BFW, the app reads up to twelve PDFs the first time, which can take a moment.

<img src="bilder/en/settings-access.png" alt="Access to the portal: link, email address, code or password and day of the fetch" width="320">

- **Link to the portal:** The home page is enough, just as it is given in the message from your metering service. The app finds your flat by itself after signing in. The addresses are in [chapter 1](#1-requirements), put **https://** in front.
- **Code or password:** It is no longer shown once saved. If you only want to change something else, leave the field empty and the old entry stays.
- **Fetch on day of the month:** see [chapter 8](#8-when-the-app-fetches-the-values).

> ⚠️ Code and password stay on your Homey and are only sent to the portal. Never post them in the forum.

> 💡 The **Guide** button at the very top of the settings opens this page.

[↑ Contents](#contents)

## 4. Adding devices

The app only knows your types of consumption after the first successful fetch. Then:

1. In the Homey app, tap **Devices → + → Home Consumption**.
2. Select the devices you want and add them.

| Icon | Device |
|---|---|
| <img src="bilder/device-heating.png" alt="Heating icon: radiator" width="48"> | **Heating** |
| <img src="bilder/device-hot-water.png" alt="Hot water icon: drop with steam" width="48"> | **Hot water** |
| <img src="bilder/device-cold-water.png" alt="Cold water icon: drop with snowflake" width="48"> | **Cold water** |

Cold water is only available if it is in the portal. With BFW it is missing so far.

You do not have to add devices. The settings page and the widget work without them.

[↑ Contents](#contents)

## 5. What the devices show

| Value | Meaning |
|---|---|
| **Last month** | consumption in the last complete month |
| **Month** | which month that is, e.g. "November 2026" |
| **Year so far** | total from January up to this month |
| **Year vs. last year** | change compared with the same months of last year in percent. Minus means: less used. |

Heating and hot water are shown in **kWh**, cold water in **m³**, just as in the portal. With BFW they are kWh equivalents, which the metering service calculates from the heat cost allocators.

- **New only once a month:** The portal provides monthly values, not current meter readings.
- **Not in Homey Energy:** The devices do not appear there on purpose. One value per month does not fit the daily values in Homey Energy.
- **History:** Homey records the values in **Insights**.
- **No Flow cards:** The app has no cards of its own.

[↑ Contents](#contents)

## 6. Viewing the values

Under **More → Apps → Home Consumption → Settings** you see a chart with twelve months for each type of consumption. The pictures show made-up values.

<img src="bilder/en/settings-values.png" alt="Settings page: heating with last month, year so far and chart" width="320">

- The last complete month is on the **left**, the total of the year up to then on the **right**. Below you see the difference from the same period last year. Green means less, yellow means more.
- **Chart:** Blue is the current year, grey is last year. A light bar is the current month, which does not count yet.
- **Tapping a month** shows both values below the chart.
- **Reading in the portal** is the date of the last meter reading, with all portals except PROHKA the end of the last month that has values.
- **All months** opens a table with both years.

<img src="bilder/en/settings-months.png" alt="All months table with two years" width="320">

[↑ Contents](#contents)

## 7. Dashboard widget

The **Consumption by month** widget shows one type of consumption with a chart and a comparison with last year.

1. Add a widget to a dashboard in the Homey app and choose **Home Consumption**.
2. In the widget settings, choose heating, hot water or cold water under **Consumption**.

To see all three, add the widget three times.

<img src="bilder/en/widget.png" alt="Heating widget with October tapped" width="320">

Tap a month to see its values. In the picture it is October.

[↑ Contents](#contents)

## 8. When the app fetches the values

The app fetches the values by itself **once a month**, on the day you set, from 6 am. If Homey was switched off at that time, it catches up later. The default is the **20th**, you can choose the 1st to the 28th.

> 💡 Choose a day on which the new values are already in the portal, so a few days after the message from your metering service.

- **If a fetch fails,** the app tries again the next day, at most three times a month.
- **If the last month is not there yet,** the app looks again every three days, at most three times a month. Only with PROHKA this is not possible.
- **If the portal rejects the sign-in,** the app only tries again once you have changed the credentials. This keeps your access from being blocked because of failed attempts.
- If the fetch still fails after that or the sign-in was rejected, you get a notification in Homey's **timeline**.
- **Manually:** **Fetch now** in the app settings. More than once a month usually brings nothing new.

**Earlier months:** PROHKA portals only show the current and the previous year, the app fetches the same period from the other portals. Only with BFW it reads the last twelve PDFs, each of which also names the same month of last year. What the app has fetched once stays stored, even if it disappears from the portal. If the portal corrects a value, the app takes it over with the next fetch.

[↑ Contents](#contents)

## 9. Implausible values

Sometimes the portal shows a value for a month that is a thousand times too high. The app recognises this and does not count it, neither in the total nor in the comparison.

<img src="bilder/en/widget-implausible.png" alt="Hot water widget: an exclamation mark instead of the bar for August" width="320">

- The chart then shows **!** instead of a bar, the table says "implausible".
- Below it you see which month is missing, e.g. "Without August 2026".
- If it is the last month, the value on the device stays empty.

As soon as the portal corrects the value, it counts after the next fetch. If it stays wrong, ask your metering service.

[↑ Contents](#contents)

## 10. Privacy

- The app stores **the link, email address, code and consumption values** only on your Homey.
- It can **only sign in** to the portal you entered. If the portal redirects to a different address, the app stops. With Techem, Minol, ista and araApp, signing in goes through the sign-in service the portal itself uses, as it does in a browser. The app knows its address and sends your password nowhere else.
- **Delete credentials** removes the link, email address and code. The values stay visible, nothing is fetched any more.
- **PDFs from BFW** are read directly on your Homey. The app only keeps the consumption values, not the file, your name or your address.
- **To delete everything:** uninstall the app.

[↑ Contents](#contents)

## 11. Frequently asked questions and errors

Tap a question to see the answer.

<details>
<summary><b>"This link does not belong to any portal"</b></summary>

Enter the address of your portal with **https://** at the start, as given in [chapter 1](#1-requirements). The app does not know any other portals yet.

</details>

<details>
<summary><b>"The portal rejected the sign-in"</b></summary>

Check your email address and code or password, ideally by signing in with your browser. Enter both again, tap **Save** and then **Fetch now**. Until then the app does not try by itself.

</details>

<details>
<summary><b>"The portal asks for another step after the sign-in"</b></summary>

The portal may want you to accept new terms or ask for a second code. The app does not do that for you. Sign in once in your browser, complete the step there and then tap **Fetch now**. With permanent two-factor sign-in the app cannot fetch the values.

</details>

<details>
<summary><b>"Your flat could not be identified"</b></summary>

This only concerns PROHKA. Signing in worked, but the app found no flat or more than one. Open your flat in the browser and copy the address from the address bar. It contains **/flat/**. Enter it as **Link to the portal**.

</details>

<details>
<summary><b>"Your account has several flats"</b></summary>

So far the app can only show one flat and does not guess which one you mean. Please write in the [forum](https://community.homey.app/t/164322) which portal you use.

</details>

<details>
<summary><b>"The portal cannot be reached" or "reports a problem"</b></summary>

This is usually due to the portal or your internet connection. For the monthly fetch, the app tries again the next day. To do it manually, use **Fetch now**.

</details>

<details>
<summary><b>"No consumption values … were found" or "did not answer as expected"</b></summary>

Check in your browser whether your values are there. The app can only show heating if the portal gives it in kWh. Mere "units" of heat cost allocators do not work. If there are values in kWh or m³, the portal may have changed. In that case, send the diagnosis to the forum ([chapter 12](#12-diagnosis-and-help)).

</details>

<details>
<summary><b>"The app could not reliably read the newest PDF in the portal"</b></summary>

This only concerns BFW. The app looks in the PDF for the months and for "Heizung" (heating) and "Warmwasser" (hot water), small changes do not matter. If the figures do not fit together or the PDF is built completely differently, it takes over nothing, so that no wrong values appear. Your previous values stay. In that case, send the diagnosis to the forum ([chapter 12](#12-diagnosis-and-help)).

</details>

<details>
<summary><b>When adding a device it says "First enter your credentials …"</b></summary>

The app needs a successful fetch first, see [chapter 3](#3-entering-your-credentials).

</details>

<details>
<summary><b>The current month is missing</b></summary>

It is shown as a light bar in the chart and as "still running" in the table. It only counts towards "Last month" and the total once it is over.

</details>

<details>
<summary><b>The values differ from the portal</b></summary>

The app leaves out the current month and implausible months, while the portal includes them in its total. That is why the total and the percentage can look different.

</details>

<details>
<summary><b>With Techem or Minol, some months are missing</b></summary>

Techem itself considers some values implausible and hides them in the portal. Minol marks months for which not all meters have sent values. The app leaves out both, so that nothing wrong ends up in the comparison. If the portal corrects them, they arrive with a later fetch.

</details>

<details>
<summary><b>All values are gone after I changed the link</b></summary>

With a different portal or a different flat, except with PROHKA also with a different email address, the app starts over so that nothing gets mixed up. **Fetch now** gets the values of the new flat.

</details>

<details>
<summary><b>I used "PROHKA Verbrauch" or "Wohnungsverbrauch" before</b></summary>

These were the names of earlier test versions. For Homey, Home Consumption is a different app: enter the credentials again and add the devices and the widget again. Then delete the old app, otherwise both fetch the values every month.

</details>

Nothing that fits? This is how you get help: [chapter 12](#12-diagnosis-and-help).

[↑ Contents](#contents)

## 12. Diagnosis and help

Ask in the [Homey forum](https://community.homey.app/t/164322) (the topic is in German). If fetching does not work, the diagnosis helps:

1. Tap **Fetch now** in the app settings so that it is up to date.
2. Tap **Show diagnosis** at the very bottom.
3. Copy the text and paste it into the forum. Add a note about what happened.

The diagnosis only shows how the portal and the PDF were built. It does not contain consumption values, names, addresses or credentials.

[↑ Contents](#contents)

## 13. New in the latest versions

- **0.6.0:** Seven more portals to try out: ista EcoTrend, KALO, Minol, BRUNATA Munich, Aareon, araApp and Portal24. Nobody has confirmed them with a real account yet.
- **0.5.1:** The settings show the supported portals as a list. Techem has been confirmed by a user.
- **0.5.0:** New is the tenant portal of Techem (mieter.techem.de). The app tells you if the portal asks for another step after the sign-in.
- **0.4.2:** Fixed: With BFW the app still could not open the monthly PDF.
- **0.4.1:** Fixed: With BFW the app could not choose a month in the portal and showed no values.
- **0.4.0:** New is the uVI portal of BFW (www.bfwka.de). The app reads heating and hot water from the monthly PDF. The settings have a button that opens the guide.
- **0.3.1:** Link to the forum on the page of the app. In English it is called "Home Consumption".
- **0.3.0:** First version under the name "Zählerportal". It replaces "PROHKA Verbrauch".

[↑ Contents](#contents)

[‹ All guides](../README.en.md)
