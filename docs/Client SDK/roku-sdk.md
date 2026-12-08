---
title: Roku SDK
deprecated: false
hidden: false
metadata:
  robots: index
---
# Overview

Roku channels are apps for Roku streaming devices, built with BrightScript and SceneGraph. Use the CleverTap Roku SDK to see how people use your channel and to reach them with relevant messages. The SDK records events, identifies users, and sends that data to CleverTap for Segmentation and Campaign targeting.

# Prerequisites

Before you start, make sure you have:

- A Roku SceneGraph channel
- Node.js and npm, if you install with ropm (Option 1)
- A CleverTap Account ID, Token, and Region, available in your CleverTap Dashboard unde&#x72;_&#x20;Settings > Integration_

For more information, refer to [CleverTap Roku SDK GitHub](https://github.com/CleverTap/clevertap-roku-sdk)​.

# Installation

The SDK is a set of BrightScript source files and SceneGraph components. There are two installation routes. Pick one, as the choice affects the node name used in your code.

The following table compares the two options.

|                       | **ropm** (recommended)                | **Manual**                         |
| --------------------- | ------------------------------------- | ---------------------------------- |
| How                   | `npx ropm install clevertap-roku-sdk` | Copy two folders into your channel |
| Requires a build step | Yes                                   | No                                 |
| Node name             | `clevertaprokusdk_CleverTap`          | `CleverTap`                        |

<Callout icon="⚠️" theme="warn">
  ### Warning

  `npm install clevertap-roku-sdk` is **not** a valid installation route. It exits successfully, downloads files into `node_modules/`, and fails silently at runtime because Roku channels do not package the `node_modules/` folder. The SDK node never loads. Use `ropm` instead.
</Callout>

## Option 1: ropm (Recommended)

Run both commands from your channel root — the folder that holds `manifest`. ropm must run from that directory, or it installs the SDK where your channel cannot find it.

```bash
npm install ropm --save-dev
npx ropm install clevertap-roku-sdk
```

ropm copies the SDK into:

* `source/roku_modules/clevertaprokusdk/`
* `components/roku_modules/clevertaprokusdk/`

Commit those folders, or re-run `npx ropm install` as part of your build.

The node is named `clevertaprokusdk_CleverTap` — ropm prefixes every package to avoid component name collisions. The prefix applies to the node name only; call names (`init`, `recordEvent`, and so on) are always written without a prefix.

<Callout icon="📘" theme="info">
  ### Tip

  Verify the install succeeded by running `ls source/roku_modules/clevertaprokusdk`. `ropm install` exits 0 even when it installs nothing — the last line of its output is the reliable signal: `ropm: Installed 1 module` vs. `ropm: No modules installed`.
</Callout>

## Option 2: Manual

Use this only if you cannot add a build step. Copy this repository's `source/` and `components/` folders into your channel's own `source/` and `components/`.

On this route the node is named `CleverTap` (no prefix). Substitute `CleverTap` for `clevertaprokusdk_CleverTap` in every example on this page.

```brightscript
ct = CreateObject("roSGNode", "CleverTap")   ' manual integration
```

# Quick Start

## 1. Add Your Credentials

Add your CleverTap credentials to your channel's `manifest` file:

```
clevertap_account_id=YOUR_ACCOUNT_ID
clevertap_token=YOUR_TOKEN
clevertap_region=YOUR_REGION
clevertap_log_level=debug
```

You can also pass credentials to `init()` directly (for more information, refer to [Initialize the SDK](#initialize-the-sdk)). Values passed to `init()` take precedence over the manifest.

## 2. Initialize the SDK

Create the SDK node once in your main scene's `init()` and store it on `m.global` so every component can reach it.

```brightscript
ct = CreateObject("roSGNode", "clevertaprokusdk_CleverTap")
m.global.addFields({ clevertap: ct })

' Credentials in manifest — no arguments needed:
ct.callfunc("init", {})

' Or pass credentials directly:
ct.callfunc("init", { accountId: "YOUR_ACCOUNT_ID", token: "YOUR_TOKEN", region: "in1" })
```

Call `init` once, before any other SDK call. The SDK records an `App Launched` event automatically.

## 3. Record Events

Access the SDK node from anywhere on the render thread using `m.global.clevertap`.

```brightscript
ct = m.global.clevertap

' Identify a user
ct.callfunc("onUserLogin", [{ "Identity": "u123", "Email": "sam@example.com", "Name": "Sam" }])

' Set attributes on the current user
ct.callfunc("profilePush", [{ "Name": "Sam", "plan": "pro" }])

' Record an event with optional properties
ct.callfunc("recordEvent", ["Product viewed", { "id": 42, "name": "Bat" }])

' Record a purchase with line items
ct.callfunc("recordChargedEvent", [{ "Amount": 300 }, [{ "id": 1 }, { "id": 2 }]])

' Get this device's CleverTap ID
ctId = ct.callfunc("getCleverTapID", invalid)
```

## Verify the Integration

To confirm the SDK started, watch the Roku debug console while the channel runs. Connect to the device before you sideload the channel:

```text brightscript
nc <roku-ip> 8085
```

With `clevertap_log_level=debug`, you see output like this:

```text brightscript
[CleverTap] initialized, account YOUR_ACCOUNT_ID, sdk 1.0.0
[CleverTap] event recorded: App Launched
[CleverTap] response status 200, body {"status":"success",...}
```

If no `[CleverTap]` lines appear, check that the account ID and token are set. The SDK reports a missing value once and then stays inactive.

# API Reference

## Core Calls

| Call                 | What it does                                    |
| -------------------- | ----------------------------------------------- |
| `init`               | Start the SDK. Call once before anything else.  |
| `recordEvent`        | Record a custom event with optional properties. |
| `recordChargedEvent` | Record a purchase with line items.              |
| `onUserLogin`        | Identify a user.                                |
| `profilePush`        | Set attributes on the current user.             |
| `getCleverTapID`     | Return this device's CleverTap ID.              |

## Profile Commands

These calls change one part of a profile property without replacing it. Each takes the property name first, then the value.

| Call                                                   | What it does                                    |
| ------------------------------------------------------ | ----------------------------------------------- |
| `profileRemoveValueForKey`                             | Remove a property.                              |
| `profileSetMultiValues`                                | Replace a whole list property.                  |
| `profileAddMultiValue` / `profileAddMultiValues`       | Add one or more values to a list property.      |
| `profileRemoveMultiValue` / `profileRemoveMultiValues` | Remove one or more values from a list property. |
| `profileIncrementValueBy` / `profileDecrementValueBy`  | Increment or decrement a number property.       |

```brightscript
ct = m.global.clevertap

ct.callfunc("profileRemoveValueForKey", ["plan"])
ct.callfunc("profileSetMultiValues", ["favTeams", ["IND", "AUS"]])
ct.callfunc("profileAddMultiValue", ["favTeams", "ENG"])
ct.callfunc("profileAddMultiValues", ["favTeams", ["NZ", "SA"]])
ct.callfunc("profileRemoveMultiValue", ["favTeams", "AUS"])
ct.callfunc("profileRemoveMultiValues", ["favTeams", ["NZ", "SA"]])
ct.callfunc("profileIncrementValueBy", ["points", 50])
ct.callfunc("profileDecrementValueBy", ["points", 20])
```

<Callout icon="📘" theme="info">
  ### Note

  * A list property holds text. Numbers are converted automatically, so `5` is stored as `"5"`. One property holds at most 100 values; values past that limit are dropped.
  * An increment or decrement amount must be greater than zero. To lower a value, use `profileDecrementValueBy` — not a negative number in `profileIncrementValueBy`.
  * The SDK sends commands to CleverTap; it does not keep a local copy of the profile. No property can be read back on the device.
</Callout>

## Privacy Calls

The following table lists the calls that control what the SDK reports.

| Call                               | What it does                                     |
| ---------------------------------- | ------------------------------------------------ |
| `setOptOut`                        | Stop or resume reporting for the current viewer. |
| `enableDeviceNetworkInfoReporting` | Turn network detail reporting on or off.         |

# Usage

## Quote Every Key

Always write property keys in quotes. This is a BrightScript requirement, not a style preference.

A key written without quotes is treated as an identifier by BrightScript, and identifiers are case-insensitive. The device stores the key in lowercase. `{ Amount: 300 }` becomes `{ amount: 300 }` before the SDK sees it, and the original spelling is gone.

CleverTap matches reserved names exactly. `Amount` records a purchase value. `amount` is an ordinary custom property, and **the purchase is not reported as revenue**. The same applies to `Identity`, `Name`, `Email`, `Phone`, and other reserved profile fields.

```brightscript
' Correct
ct.callfunc("recordChargedEvent", [{ "Amount": 300 }, []])

' Wrong — becomes "amount" (lowercase), not recorded as revenue
ct.callfunc("recordChargedEvent", [{ Amount: 300 }, []])
```

The SDK reports a reserved name sent in the wrong case:

```
[CleverTap] ERROR charge detail 'amount' is sent as a custom property. The server reads it as
'Amount' only when it is spelled that way. Write the key in quotes: { "Amount": ... }
```

## Argument Shapes

`init` takes a map of configuration options directly. Every other call takes a **list** holding its arguments in order.

```brightscript
ct.callfunc("init", { accountId: "...", token: "..." })        ' a map
ct.callfunc("recordEvent", ["Product viewed", { "id": 42 }])   ' a list
```

A call that takes a single argument still takes a list of one. A call that takes no arguments is passed `invalid`.

```brightscript
ct.callfunc("profilePush", [{ "Name": "Sam" }])    ' correct — list of one
ct.callfunc("profilePush", { "Name": "Sam" })      ' wrong — map, not a list
ct.callfunc("getCleverTapID", invalid)             ' no arguments
```

Passing a map where a list is expected fails at runtime with `Associative array indexes must be strings`. The call does not happen, so the event or profile change is never recorded.

## Dates

Write a date as a map with a single `date` key. The value can be an ISO 8601 date-time string or a Unix timestamp (seconds from 1 January 1970).

```brightscript
ct.callfunc("profilePush", [{ "DOB": { "date": "1990-04-17T00:00:00Z" } }])
ct.callfunc("profilePush", [{ "DOB": { "date": 640310400 } }])
ct.callfunc("recordEvent", ["Watched", { "airedOn": { "date": 640310400 } }])
```

<Callout icon="📘" theme="info">
  ### Note

  * A plain number is **not** read as a date. `{ "DOB": 640310400 }` stores the number as-is. Use the `{ "date": ... }` map whenever you mean a date.
  * Dates before 1970 use a negative Unix timestamp and work the same way.
  * A date the device cannot parse is reported and left out — it is not substituted with a fallback date, and it does not overwrite a date CleverTap already holds.
</Callout>

## Nested Properties

Properties can hold maps and lists, not just scalar values.

```brightscript
ct.callfunc("recordEvent", ["Product viewed", {
    "id": 42,
    "show": {
        "title": "Final over",
        "airedOn": { "date": 640310400 },
        "teams": ["IND", "AUS"]
    }
}])
```

<Callout icon="⚠️" theme="warn">
  ### Note

  Nested properties must be enabled for your CleverTap account before the server stores them — event properties and profile attributes are enabled separately. Until enabled, requests succeed and the payload is sent, but nested values are dropped on arrival with no error logged on either side. Contact your CleverTap account team to enable this feature.
</Callout>

CleverTap flattens nested values using dot notation. The `show` map above is stored as:

```
show.title     Final over
show.airedOn   17/04/1990
show.teams     IND, AUS
```

The nesting limit is three levels. Values deeper than that are dropped.

<Callout icon="📘" theme="info">
  ### Note

  Nested properties are not supported inside `Charged` event line items. Keep line items flat and put nested data on a separate custom event.
</Callout>

## Phone Numbers

Write phone numbers as a quoted string with a leading `+` and country code.

```brightscript
ct.callfunc("profilePush", [{ "Phone": "+14155550123" }])
```

A number sent without a leading `+` will be completed using the device's reported country when available. If the device reports no country, the SDK logs a warning and sends the number as-is.

# Privacy and GDPR

## Opt Out

Call `setOptOut` to stop or resume reporting for the current viewer. The preference is stored on the device and persists across launches.

```brightscript
ct.callfunc("setOptOut", [true])         ' stop reporting this viewer
ct.callfunc("setOptOut", [false])        ' report this viewer again
ct.callfunc("setOptOut", [true, true])   ' drop events, keep session bookkeeping only
```

The following table shows what the SDK sends for each opt-out setting.

|                    | Custom events | Charged events | App Launched | Profile changes |
| ------------------ | ------------- | -------------- | ------------ | --------------- |
| Opted in (default) | Sent          | Sent           | Sent         | Sent            |
| `[true, true]`     | Dropped       | Dropped        | Sent         | Sent            |
| `[true]`           | Dropped       | Dropped        | Dropped      | Dropped         |

The second argument (`true, true`) keeps the `App Launched` event flowing so session counts on the server remain accurate. Use it when a viewer has requested not to be tracked but your app still needs anonymous usage figures.

<Callout icon="📘" theme="info">
  ### Note

  The SDK sends the opt-out choice to CleverTap as a profile attribute, so server-built campaigns are also suppressed. Calling `setOptOut` with the viewer's stored preference on every launch is good practice.
</Callout>

## Device Network Info Reporting

Network reporting is off by default. Enable it to include whether the device is on Wi-Fi and to allow CleverTap to derive an approximate location from the request address.

```brightscript
ct.callfunc("enableDeviceNetworkInfoReporting", [true])
```

Roku devices have no mobile radio, so carrier information is not available.

## Marketing Opt Out

To remove a viewer from all marketing channels, set these profile attributes via `profilePush`:

```brightscript
ct.callfunc("profilePush", [{
    "MSG-email": false,
    "MSG-push": false,
    "MSG-sms": false,
    "MSG-push-all": false
}])
```

# Sample Channel

A runnable sample channel is available in the [`sample/`](https://github.com/CleverTap/clevertap-roku-sdk/tree/main/sample) folder. It starts the SDK and shows a menu of calls, select a row and press OK to fire it, then check your CleverTap dashboard.&#x20;

<br />

<br />