---
title: Smart Devices
excerpt: >-
  What both mobile SDKs do the same way for smart devices: what a user sees,
  consent, paging, commands, settings, history and errors.
deprecated: false
hidden: false
icon: far fa-temperature-half
metadata:
  robots: index
---
> 🚧 Draft
>
> Smart devices are not in a released SDK yet. Names follow the proposed contract and can still change before release.

The iOS and Android SDKs can list and read the smart devices in a building, read a device's history, send commands to thermostats and lights, and change a device's settings and properties. This page covers the rules that are the same on both platforms. For code, see the Smart devices section of the [iOS guide](doc:ios-docs#smart-devices) and the [Android guide](doc:android-docs#smart-devices).

Names on this page are the Swift ones. Kotlin uses `Id` where Swift uses `ID` (`deviceId`), upper-case enum values with underscores (`partial` is `PARTIAL`, `notRequired` is `NOT_REQUIRED`), and an exception class for each error (`SmartDeviceError.notAllowed` is `SmartDeviceException.NotAllowedException`).

## Setup

Nothing new. The smart-device methods act for the user the SDK is already set up with, using the same user token as for locks.

## What the SDK offers

| Type | What the SDK offers |
| -- | -- |
| Thermostat | Temperature and humidity. Setpoints, HVAC mode, fan mode, eco mode and weekly schedule, each with a method to change it. Temperature and humidity alert settings on some models. Properties. |
| Light | On/off, dimmer level, one-off timer and weekly schedule, each with a method to change it. On/off notification settings. Properties. |
| Leak detector | Leak state, last detection, battery. Leak alert settings. Properties on some models. |
| Motion sensor, door sensor, temperature and humidity sensor | Current state and battery. Alert settings. Properties for motion sensors. |
| Hub | Connection and battery. Read only. |
| Door Scout | Active alerts and battery. Alert settings and quiet hours. |

Temperatures are in degrees Celsius, in what you send and in what you get back.

## What a user sees

What a call returns depends on the user's role where the device is: a **resident** of the unit, or a **property manager** of the building or space. The rules protect residents' privacy. A property manager keeps what they need to look after the building, such as device health and safety alerts, but does not see the readings of a home someone lives in.

* **Residents** see the devices in their own unit and the rooms in it.
* **Property managers** see the devices in the spaces they manage. In a unit someone else lives in, a device the resident added themselves is not shown to the manager at all.
* A device the user cannot see is left out of lists. Reading or changing it fails with `notAllowed`.
* A property manager can still send commands to a device whose readings are held back, when their role allows it.

When a property manager reads a device in a unit someone else lives in, it comes back with only what a manager needs:

| Device type | Traits returned |
| -- | -- |
| Thermostat | none |
| Light, motion sensor, door sensor, temperature and humidity sensor | `power` |
| Leak detector | `power`, `leakDetectionState`, `alertState` |
| Hub | `power`, `hubConnection`, `units` |
| Door Scout | `power`, `alertState` (only the alerts meant for the manager) |

Settings follow the same idea: the manager sees and changes only `leakAlarm` on a leak detector, and only the extreme heat, extreme cold, extreme humidity and quiet hours settings on a Door Scout. Those four Door Scout settings belong to the manager, so a resident does not get them.

A property manager who lives in the unit, or reads a device in a vacant unit or a common area, sees everything their role allows.

### A missing value is not "off"

A trait, property or setting is left out when the device does not have it or the user may not see it. Never read a missing value as "off" or "zero".

`traitAccess` says whether anything was held back:

* `complete`: nothing was held back.
* `partial`: some values were held back, for example because the device is in a unit someone else lives in, an alert was meant for someone else, or the device waits for consent. The call still succeeds.

The SDK also reports `partial` for an access value it doesn't know.

`traitAccess` is per device, so one page can hold a `complete` device next to a `partial` one. Show a hint such as "Some details are hidden" for a `partial` device.

## Consent

Some devices, such as Nest thermostats, share nothing until the user has accepted the device maker's terms in the DOOR App. `consentStatus` says where that stands. While it is anything other than `notRequired` or `nestPcmCompleted`:

* the device comes back without traits or settings, and `traitAccess` is `partial`;
* commands, settings changes and history reads on it fail with `consentRequired`, and nothing is changed.

Ask the user to finish the consent in the DOOR App, then read the device again.

The device returned by a command or a property change always has `consentStatus` `notRequired`. Read the device for its real consent status.

## Paging

Device lists and history come one page at a time. Each page carries `nextPageToken` when there may be more.

**Keep paging until `nextPageToken` is not set.** A page can hold fewer items than the page size, or none at all, and still have a token: items the user may not see are taken out after the page is put together. A short or empty page does not mean you have reached the end.

* Pages hold 20 items unless you ask for another size, from 1 to 100.
* Treat the token as opaque. Send it back with the same building, space and `recursive` value (for history, the same device), as the same user. A token used any other way fails with `invalidRequest`.
* If a call you made with a page token fails with `invalidRequest`, the token may have been refused. Start again from the first page, without a token.

## Commands

Commands change a thermostat or a light: setpoints, HVAC, fan and eco mode, and schedules on a thermostat; on/off, dimmer level, timer and schedule on a light.

Some devices carry out a command at once; others take a few seconds. The SDK waits until the device has carried it out, so a command method can take **up to 45 seconds**. When it returns, you get the device as the command left it. Don't block your UI while it runs.

* Before you send a mode, check what the device allows, for example `hvacMode.allowedModes` and the setpoint ranges in `temperatureSetpoint`. An empty `allowedModes` means the device didn't report its modes.
* After `commandTimedOut` or `commandFailed`, the command may still have run. **Read the device before you retry**.

## Settings and properties

A device has two kinds of configuration, changed by two different methods:

* **Settings** are its alerts and notifications, such as a leak detector's wet alert or a Door Scout's temperature thresholds. Send them in the same shape the device's `settings` has when you read it.
* **Properties** are its hardware configuration, such as a thermostat's minimum running time or a light's status LED.

For both, **only the values you set change**. A value you leave out stays as it is, and a value cannot be cleared.

* A settings change completes at once and returns the device with its new settings.
* Switching an alert off stops the alert itself, not only its notification.
* Reminder intervals are in seconds: `0` for no reminders, otherwise 300 to 86,400.
* Properties come in groups. One change may set values from **one group only**; mixing groups fails with `invalidRequest`. A device refuses a value it doesn't support.
* A property change reaches the device itself, so, like a command, it can take up to 45 seconds.

| Group | Properties | Devices |
| -- | -- | -- |
| Time zone | `timezoneOffsetHours` (whole hours from UTC, -12 to 12, with no daylight saving) | Some thermostats and lights |
| Thermostat | `minRunningTimeMinutes`, `auxStandbyMinutes`, `coolLimitCelsius`, `heatLimitCelsius`, `auxMaxSpanHours`, `auxThresholdCelsius` | Some thermostats; the last two on some models only |
| Light | `isStatusLedEnabled`, `isBrightnessLedEnabled`, `gentleOnSeconds`, `gentleOffSeconds`, `calibrationLowPercentage`, `calibrationHighPercentage` | Lights; all but the first on some dimmers only |
| Motion | `noMotionDelayMinutes` (1 to 120) | Motion sensors |
| Leak | `isBeepEnabled` | Some leak detectors |

Hubs, door sensors, temperature and humidity sensors, and Door Scouts have no properties.

## History

A device's history is a list of events, newest first: it went offline, a leak was detected, a door opened, a thermostat's mode changed, and so on.

* Check `isHistoryAvailable` before offering a device's history. When it is `false`, reading the history fails with `notAllowed`. When it is `true`, the history can still be empty.
* History covers only the time the device has been in its current unit or room. After a device moves, its earlier events are not returned.
* A property manager cannot read the history of a device in a unit someone else lives in, except for Door Scouts, hubs and leak detectors.
* Events say what happened, not the values involved: a setpoint change does not carry the new setpoint. Read the device for its current values.

## Unknown values

A newer server can send values this SDK version does not know. Most enums, such as device and event types, modes, consent status and connection status, have an `unknown` case for them. None of them is an error:

* A device `type` of `unknown`: show it as a generic device.
* An event `type` of `unknown`: show it as a generic event.
* Any other `unknown`: show the value as not known, and don't act on it.

You can't send `unknown`. Passing it as a mode, or as the quiet-hours `profile` in settings, fails with `invalidRequest("UNKNOWN_VALUE")`, and nothing is sent.

## Errors

Smart-device methods throw `SmartDeviceError`. The SDK's usual errors also apply: `SDKError` when the SDK is not set up, and `NetworkError` for no network or an invalid or expired token. Handle them as you do for locks.

| Error | Meaning | What to do |
| -- | -- | -- |
| `notAllowed` | The user may not read or change this device, building or space. | Don't offer the action. See [What a user sees](#what-a-user-sees). |
| `notFound` | The device can't be found. | Refresh your list of devices. |
| `consentRequired` | The device waits for the user's consent. Nothing was changed. | Ask the user to finish the consent in the DOOR App. See [Consent](#consent). |
| `invalidRequest(code)` | The values were refused, for example a missing or out-of-range value, a page size outside 1 to 100, or a rejected page token. `code` says which. | Fix the call. If the call had a page token, start again from the first page. |
| `busy` | The device is busy, or in a state that conflicts with the change. | Read the device, then decide whether to try again. |
| `rateLimited` | Too many changes were sent to the device. | Try again later. |
| `unavailable` | The device or its hub can't be reached right now. | Try again later. |
| `commandFailed` | The change failed, or its result is unknown. The device may still have applied it. | Read the device before you retry. |
| `commandTimedOut` | The device did not confirm the change in time. It may still apply it. | Read the device before you retry. |
