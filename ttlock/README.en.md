<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ All guides](../README.en.md)

# TTLock for Homey – Guide

🌐 [Deutsch](README.md) · **English**

<img src="bilder/large.png" alt="Door lock with keypad and fingerprint reader on a door, in grey, below it a yellow bar saying “Pausiert · Paused”" width="500">

**Version 0.1.2** (test version) · January 2027 · [Install the test version](https://homey.app/a/com.andresensoft.ttlock/test/) · [Questions in the forum](https://community.homey.app/t/164354)

With **TTLock** you lock and unlock door locks with TTLock electronics from Homey. You see whether the door is locked and how full the batteries are. And you start Flows when someone unlocks the door, with the name and whether it was a fingerprint, passcode or card. Many brands use these electronics. If you control your lock with the app “TTLock”, it is the right one.

> ⚠️ **Development paused (1 January 2027):** There already is another app for TTLock, [TTLock Guard](https://homey.app/en-us/app/com.gpm.ttlock/test/), also a test version, which can do more according to its description. New features and fixes are not planned here for now. Read more [in the forum](https://community.homey.app/t/164354).

> ⚠️ **First test version:** So far the app has only been tested with a simulated lock, not with a real one. Take your time testing while you have a key in your hand.

> ℹ️ **Note:** This app is unofficial and not made by TTLock.

## Contents

1. [Requirements](#1-requirements)
2. [Installation](#2-installation)
3. [Trying it without a lock](#3-trying-it-without-a-lock)
4. [Applying for API access](#4-applying-for-api-access)
5. [Signing in](#5-signing-in)
6. [Adding locks](#6-adding-locks)
7. [Using the lock](#7-using-the-lock)
8. [Flows](#8-flows)
9. [How often the app reads](#9-how-often-the-app-reads)
10. [Privacy and security](#10-privacy-and-security)
11. [Common questions and errors](#11-common-questions-and-errors)
12. [Log and help](#12-log-and-help)
13. [New in recent versions](#13-new-in-recent-versions)

**Quick help:** [Applying for API access](#4-applying-for-api-access) · [Signing in](#5-signing-in) · [Flows](#8-flows) · [Errors](#11-common-questions-and-errors) · [Help](#12-log-and-help)

Tap a picture to see it larger.

## 1. Requirements

- **Homey Pro** with Homey 12.4.5 or newer
- A **lock that is set up in the app “TTLock”**. You need the account it was added with.
- A **TTLock gateway** close to the lock, or a lock with its own Wi-Fi. Homey cannot reach the lock over Bluetooth alone.
- Your own free **API access from TTLock**. [Chapter 4](#4-applying-for-api-access) explains how to get it. Approval usually takes a few days.
- In the TTLock app, **Remote unlock** must be turned on in the settings of the lock if you want to unlock it from Homey.

> 💡 First try in the TTLock app whether you can open the lock remotely, for example with Bluetooth turned off. If it does not work there, it will not work with Homey either.

[↑ Back to contents](#contents)

## 2. Installation

The app is still a test version and cannot be found in the App Store.

1. Open this link: https://homey.app/a/com.andresensoft.ttlock/test/
2. Tap **Install** and choose your Homey.

You recognise the app by this icon:

<img src="bilder/icon-app.png" alt="TTLock app icon: white padlock with a pause sign on grey, below it the word PAUSED" width="72">

The app is available in English and German.

[↑ Back to contents](#contents)

## 3. Trying it without a lock

While you wait for your API access, you can test the app with two made-up locks. Nothing is sent to TTLock.

1. In the Homey app, open **More → Apps → TTLock → Settings**.
2. Tap **Try it without a lock**.
3. Add the demo locks, see [chapter 6](#6-adding-locks).

<img src="bilder/en/settings-demo.png" alt="Button Try it without a lock in the settings" width="320">

- **Front door (demo)** locks itself again after 30 seconds. Every full hour “Anna” unlocks it with a fingerprint, so you can test Flows.
- **Side door (demo)** stays the way you set it.

When you later sign in with your real account, the demo locks are no longer available. Delete them in Homey then.

[↑ Back to contents](#contents)

## 4. Applying for API access

TTLock only lets apps talk to the locks with a developer access. Every user applies for their own, and you do not have to program anything. The TTLock website is in English.

1. Open https://euopen.ttlock.com/register and create a developer account. You confirm the email address with a code.
2. Sign in and open **Management** at the top.
3. Choose **Create application** and fill it in:
   - **Application name:** for example “Homey”
   - **Description:** short and honest, for example “Private use: control my own TTLock door lock with my Homey smart home hub”
   - **Logo:** any picture of your own
   - **Type:** **Web**
4. Submit it and wait for the approval.
5. After the approval, open the application and copy the **Client ID** and **Client Secret**.

> ℹ️ The developer account is a different account than the one in your TTLock app. You need both.

> ⚠️ Treat the client secret like a password and never post it in the forum.

The free version allows 30,000 requests per month. That is enough, see [chapter 9](#9-how-often-the-app-reads).

[↑ Back to contents](#contents)

## 5. Signing in

1. In the Homey app, open **More → Apps → TTLock → Settings**.
2. Fill in all four fields under **Your API access**.
3. Tap **Sign in**. The top then shows **Signed in**.

<img src="bilder/en/settings-access.png" alt="Your API access: client ID, client secret, TTLock user name and TTLock password" width="320">

- **Client ID** and **Client secret:** from the developer website, see [chapter 4](#4-applying-for-api-access).
- **TTLock user name:** the email address or phone number you use to sign in to the TTLock app. Enter a phone number with its country code.
- **TTLock password:** the password of the TTLock app. This app does not store it.

The sign-in renews itself. If you ever get a message that you are not signed in, sign in here again.

[↑ Back to contents](#contents)

## 6. Adding locks

1. In the Homey app, tap **Devices → + → TTLock**.
2. Choose the locks you want and add them.

| Icon | Device |
|---|---|
| <img src="bilder/device-lock.png" alt="TTLock lock icon: door handle with keypad" width="48"> | **TTLock lock** |

Only locks that were set up with your account appear. The app does not support locks yet for which someone only sent you an eKey.

[↑ Back to contents](#contents)

## 7. Using the lock

Tap the device to lock or unlock it. The command goes through the TTLock cloud and the gateway to the lock, which can take a few seconds.

| Value | Meaning |
|---|---|
| **Locked** | State of the lock. After unlocking from Homey, the app checks again once the lock should have locked itself. |
| **Battery** | Charge in percent, updated once a day |

- **If a command fails,** Homey shows the reason. The app does not repeat it by itself, so the door does not open unexpectedly.
- **If the lock cannot be reached right now,** the device shows a warning and the last known state. After three failed attempts it becomes unavailable.

[↑ Back to contents](#contents)

## 8. Flows

The app's own cards under **When**:

| Card | Tags |
|---|---|
| **Someone unlocked the door** | **Name** (e.g. Anna) and **Method** (e.g. Fingerprint) |
| **The lock reports a warning** | **Warning**, e.g. Tamper alarm |

- **Method** can be: TTLock app, Passcode, Card, Fingerprint, Wristband, Key, Remote, From inside, QR code, Face, Palm, Passage mode or Heat protection.
- **Warnings** are: Force applied to the lock, Tamper alarm, Blocked after too many wrong attempts, Unlocked because of heat, The door is open, Unlocking failed and Locking failed. Which of them occur depends on the lock.
- **Lock** and **Unlock** under **Then** and the condition whether the lock is locked come with Homey for every lock.

**Example:** When “Someone unlocked the door”, then send a message to your phone with “**Name** is home (**Method**)”.

> ℹ️ The cards do not start at once but when the app reads the next time, so up to 5 minutes later with one lock. That is too slow for lights that should turn on when you come home.

> ⚠️ Think carefully about whether a Flow should unlock a door by itself. Locking it is less of a risk.

[↑ Back to contents](#contents)

## 9. How often the app reads

Under **Status** you see when the app last read the locks and how many requests you have used this month.

<img src="bilder/en/settings-status.png" alt="Status: account, last read, requests this month and interval" width="320">

- **Read the locks every:** 5, 10, 15, 30 or 60 minutes. The default is 5.
- **Several locks:** To make sure the 30,000 free requests last, the app then reads less often, every 7 minutes with two locks and every 10 with three. This is shown below the selection.
- **Read now** reads all locks immediately.

If you use the same API access elsewhere, for example in Home Assistant, those requests count too. Homey cannot see them. It is better to create a second application for that.

[↑ Back to contents](#contents)

## 10. Privacy and security

- **On your Homey** the app stores the client ID, client secret, your TTLock user name and the sign-in to TTLock. It does not store the password.
- **It only contacts** the European cloud of TTLock.
- **Passcodes and card numbers** are included in what TTLock sends. The app drops them at once, they appear neither in Flows nor in the log.
- **Names** from the record of the lock only go to your Flows.
- **Sign out** deletes the access from your Homey. The locks are then no longer available.

> ⚠️ Whoever may use your Homey can also open the door. Check whom you have invited to your Homey.

[↑ Back to contents](#contents)

## 11. Common questions and errors

Tap a question to see the answer.

<details>
<summary><b>“TTLock does not know this API access”</b></summary>

Copy the client ID and client secret from the developer website again, without spaces. If the application is still under review there, wait for the approval.

</details>

<details>
<summary><b>“Wrong user name or password”</b></summary>

This means the account of the TTLock app, not the developer account. To check it, sign out of the TTLock app and in again. A phone number needs its country code, for example +44 instead of the first 0.

</details>

<details>
<summary><b>“The lock does not allow remote unlocking”</b></summary>

In the TTLock app, open the lock, then its settings, and turn on **Remote unlock**. You usually have to stand next to the lock for this.

</details>

<details>
<summary><b>“The lock is not connected to a TTLock gateway”</b></summary>

Add a gateway in the TTLock app and place it close to the lock. Homey notices within a day. It is faster if you restart the TTLock app in Homey.

</details>

<details>
<summary><b>“The TTLock gateway is offline” or “busy”</b></summary>

Offline: check the power and Wi-Fi of the gateway. Busy: wait a few seconds and try again.

</details>

<details>
<summary><b>“The lock is asleep to save battery”</b></summary>

This is about locks with their own Wi-Fi. Touch the keypad and try again. With a gateway this problem does not exist.

</details>

<details>
<summary><b>“The free requests … are used up for this month”</b></summary>

It continues by itself at the start of the next month. Choose a longer interval and check whether you use the same API access elsewhere.

</details>

<details>
<summary><b>My lock is missing when I add devices</b></summary>

Sign in with the account the lock was set up with in the TTLock app. A shared eKey is not enough.

</details>

<details>
<summary><b>My lock is managed with “TTHotel”</b></summary>

TTHotel has its own database. The app has not been tested with it.

</details>

<details>
<summary><b>I have the G6 gateway with Matter</b></summary>

Then you can also add the lock to Homey over Matter, without this app. That lets you lock and unlock, but only this app shows who unlocked the door and how. You can read about experiences [in the forum](https://community.homey.app/t/149656).

</details>

Nothing that fits? This is how you get help: [chapter 12](#12-log-and-help).

[↑ Back to contents](#contents)

## 12. Log and help

Ask in the [Homey forum](https://community.homey.app/t/164354), in English or German. The log of the app helps:

1. In the app settings, tap **Read now** or repeat the command that fails.
2. Tap **Show log** at the very bottom.
3. Copy the text and paste it in the forum. Add what happened and which lock and gateway you have.

<img src="bilder/en/settings-log.png" alt="Log: time, kind of request and result" width="320">

The log only contains the time, the kind of request and the result. It does not contain names or credentials.

[↑ Back to contents](#contents)

## 13. New in recent versions

- **0.1.2:** The picture and the icon of the app are grey and show the pause.
- **0.1.1:** Note about the paused development in the app picture and in the app settings, which also have a button for this guide.
- **0.1.0:** First test version.

[↑ Back to contents](#contents)

[‹ All guides](../README.en.md)
