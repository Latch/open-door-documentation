---
title: iOS SDK
excerpt: >-
  The SDK provides APIs to view, unlock and sync DOOR-supported locks, to
  manage guests accesses, and to read and control smart devices.
deprecated: false
hidden: false
icon: fab fa-apple
metadata:
  robots: index
---
## [Release notes](https://developers.door.com/docs/ios-release-notes)

## Setup

1. [Add OpenDOOR SDK as a dependency](https://developers.door.com/docs/ios-docs#add-opendoor-sdk-as-a-dependency)
2. [Initialize the library](https://developers.door.com/docs/ios-docs#initialize-the-library)
3. [Sign out](https://developers.door.com/docs/ios-docs#sign-out)
4. [Get locks](https://developers.door.com/docs/ios-docs#get-locks)
5. [Unlock](https://developers.door.com/docs/ios-docs#unlock)
6. [Sync](https://developers.door.com/docs/ios-docs#sync)
7. [Access logs](https://developers.door.com/docs/ios-docs#access-logs)
8. [Guest Access](https://developers.door.com/docs/ios-docs#guest-access)
9. [Smart devices](https://developers.door.com/docs/ios-docs#smart-devices)
10. [Log level](https://developers.door.com/docs/ios-docs#log-level)

<br />

### Add OpenDOOR SDK as a dependency

1. In Xcode, select “File” → “Add Packages...”
2. Enter [https://github.com/Latch/opendoor-sdk-spm.git](https://github.com/Latch/opendoor-sdk-spm.git)
3. Select OpenDOORCore library product

Or you can add the following dependency to your Package.swift:

```swift iOS
.package(url: "https://github.com/Latch/opendoor-sdk-spm.git", from: "2.3.0")
```

and add it to your target like this:

```swift iOS
dependencies: [
  .product(name: "OpenDOORCore", package: "opendoor-sdk-spm")
]
```

### Initialize the library

Use your Auth0 token retrieved from DOOR's Auth endpoint, get an instance of OpenDOOR, and call `setupWithToken()` with parameters:

token - Auth0 token

includeAllLocks - determines whether we should load all locks that user can access (partner and non-partner) or only partner-managed locks.

```swift iOS
 import OpenDOORCore

 let client = await OpenDOOR.getInstance()
 do {
    try await client.setupWithToken(token: token, includeAllLocks: true)
 } catch let error as SetupError {
     // Handle setup errors
 } catch let error as NetworkError {
  // Handle network errors
 }

```

Note:

1. Attempting to call any OpenDOOR SDK function before initialization, except `setLogLevel()`, will throw SDKError.sdkNotInitialized.

2. All OpenDOOR SDK APIs are not guaranteed to return on the main thread. If you use the result to update UI, you are responsible for dispatching back to the main thread.

3. Ensure your app declares the required Bluetooth permissions in Info.plist and enables Bluetooth backgrounds modes.

### Sign out

To clear all cached data and remove authentication token call `clear()`. After calling `clear()`, the client must be set up again with setupWithToken().

```swift iOS
 import OpenDOORCore

 let client = await OpenDOOR.getInstance()
 do {
    try await client.clear()
 } catch let error as SDKError {
     // Handle sdk general errors
 } 

```

### Get locks

You can retrieve locks in two ways: fetch them once with `fetchLocks()`, or listen for continuous updates with `listenForLocks()` variants. These methods have different behaviors:

* **`fetchLocks()`**: Waits for the server call to complete before returning. Does not return until the network request finishes (or fails). Use this when you need fresh data and can wait for the network call. Returns API results, or cached values if the API fails and the cache is not empty. If the API request fails with token expired, an error will be thrown even if there is cached data.

* **`listenForLocks`**: Returns cached data immediately, then attempts to refresh from the server in the background. Cached locks are emitted first, then updated locks when the server refresh completes. Use this when you want to show data quickly and update it when fresh data arrives. `listenForLocks` variants do not emit errors from the stream, but the call itself can throw (e.g., SDK not initialized). They can be used to work offline.

Note:

Whenever locks are retrieved from the server, configuration data is also synchronized in the background.

**Option 1: Fetch locks**

```swift iOS
 import OpenDOORCore

 do {
    try await client.fetchLocks()
 } catch let error as SDKError {
     // Handle sdk general errors
 } catch let error as NetworkError {
     // Handle network errors
 }
```

**Option 2: Listen for locks updates (AsyncStream)**

```swift iOS
 import OpenDOORCore

 do {
    let stream = try client.listenForLocks()
    for await locks in stream {
        // Use locks list
    }
 } catch let error as SDKError {
    // Handle SDK errors
 } 
```

**Option 3: Listen for locks updates (Combine Publisher)**

```swift iOS
 import Combine
 import Foundation
 import OpenDOORCore

 do {
    // Keep a strong reference to the subscription.
    locksSubscription = try client.listenForLocksPublisher()
                .receive(on: DispatchQueue.main)
                .sink(
                    receiveValue: { locks in
                       // Use locks list
                    }
                )
 } catch let error as SDKError {
    // Handle SDK errors
 } 
```

**Option 4: Listen for locks updates (Callback listener)**

Note:

The listener is weakly retained by the SDK. Keep a strong reference (for example, a stored property) or it may be deallocated. If you explicitly want to stop listening to locks updates, call `stopListenForLocks`.

```swift iOS
 import OpenDOORCore

 final class MyLocksListener: LocksListener {
     func onUpdate(locks: [Lock]) {
         // Use locks list
     }
 }

 let listener = MyLocksListener()
 do {
    try client.listenForLocks(listener: listener)
 } catch let error as SDKError {
    // Handle SDK errors
 } 

 // stop listening
 do {
    try client.stopListenForLocks(listener: listener)
 } catch let error as SDKError {
   // Handle SDK errors
 }
```

## Unlock

Unlocking a door can be done in two ways: explicitly (by calling `unlock()`) or using proximity unlock.

One unlock at a time can be done, with mention that explicit unlock has precedence over proximity unlock.

Unlock events can be tracked using different variants for publishing them, described later in this section.

### Explicit unlock

```swift iOS
 import OpenDOORCore

 let lockID = lock.id
 
 do {
    try await client.unlock(lockID: lockID)
 } catch let error as SDKError {
    // Handle SDK errors
 } catch let error as BluetoothError {
    // Handle Bluetooth errors
 } catch let error as UnlockError {
    // Handle unlock errors
 }
```

### Proximity unlock

Proximity unlock continuously scans for nearby locks after it is started. It will automatically attempt to unlock an eligible lock only when the phone is very close to the lock, similar to how proximity unlock works in the app.

This is intended for close-range unlocks, typically when the phone is within a few inches of the lock, not from several feet or meters away. For example, the phone may need to be roughly less than 3 inches from the lock before an unlock is triggered.

```swift iOS
 import OpenDOORCore
 
 do {
    try client.startProximityUnlock()
 } catch let error as SDKError {
    // Handle SDK errors
 } catch let error as BluetoothError {
    // Handle Bluetooth errors
 }
```

Proximity unlock scanning can be stopped when needed by calling `stopProximityUnlock`.

```swift iOS
 import OpenDOORCore

 do {
    try client.stopProximityUnlock()
 } catch let error as SDKError {
    // Handle SDK errors
 }
```

### Unlock events

Unlock events from both explicit unlocks and proximity are published through the unlock event stream APIs: listenForUnlockEvents, unlockEventsPublisher, and the callback-based listenForUnlockEvents.

**Option 1: Listen for unlock events (AsyncStream)**

```swift iOS
 import OpenDOORCore

 do {
    let stream = try client.listenForUnlockEvents()
    for await unlockEvent in stream {
        // Use unlock event
         switch unlockEvent.status {
          /// Unlock process has started.
          case .started: break
          /// Connecting to the lock for setup sync.
          case .connectForSetupSync(let attempt): break
          /// BLE connection established, setup sync in progress.
          case .setupSync(let attempt): break
          /// Sync package is being fetched from the network in the recovery flow.
          case .updateSyncPackage: break
          /// Connecting to the lock for unlock.
          case .connectForUnlock(let attempt): break
          /// Unlocking task (first attempt or recovery) in progress.
          case .unlock(let attempt): break
          /// Unlock failed.
          case .failed(let reason): break
          /// Unlock was canceled (e.g., when starting unlock for another lock).
          case .canceled: break
          /// Lock was successfully unlocked.
          case .success: break
          @unknown default: break
        }
    }
 } catch let error as SDKError {
    // Handle SDK errors
 } 
```

**Option 2: Listen for unlock events (Combine Publisher)**

```swift iOS
 import Combine
 import Foundation
 import OpenDOORCore

 do {
     // Keep a strong reference to the subscription.
      unlockEventsSubscription = try client.unlockEventsPublisher()
                .receive(on: DispatchQueue.main)
                .sink { unlockEvent in
                    // Use unlock event
                    switch unlockEvent.status {
                    /// Unlock process has started.
                    case .started: break
                    /// Connecting to the lock for setup sync.
                    case .connectForSetupSync(let attempt): break
                    /// BLE connection established, setup sync in progress.
                    case .setupSync(let attempt): break
                    /// Sync package is being fetched from the network in the recovery flow.
                    case .updateSyncPackage: break
                    /// Connecting to the lock for unlock.
                    case .connectForUnlock(let attempt): break
                    /// Unlocking task (first attempt or recovery) in progress.
                    case .unlock(let attempt): break
                    /// Unlock failed.
                    case .failed(let reason): break
                    /// Unlock was canceled (e.g., when starting unlock for another lock).
                    case .canceled: break
                    /// Lock was successfully unlocked.
                    case .success: break
                    @unknown default: break
                    }
                }

 } catch let error as SDKError {
        // Handle SDK errors
 }
```

**Option 3: Listen for unlock events (Callback listener)**

Note:

The listener is weakly retained by the SDK. Keep a strong reference (for example, a stored property) or it may be deallocated. If you explicitly want to stop listening to unlock events, call `stopListenForUnlockEvents`.

```swift iOS
 import OpenDOORCore

 final class MyUnlockEventsListener: UnlockEventsListener {
     func onNewEvent(event: UnlockEvent) {
         // Use unlock event
     }
 }

 let listener = MyUnlockEventsListener()
 
 do {
    try client.listenForUnlockEvents(listener: listener)
 } catch let error as SDKError {
    // Handle SDK errors
 } 
  
 // stop listening
 do {
    try client.stopListenForUnlockEvents(listener: listener)
 } catch let error as SDKError {
   // Handle SDK errors
 }
```

<br />

### Cancel unlock

Cancel the active unlock.

```swift iOS
import OpenDOORCore

 do {
    try client.cancelUnlock()
 } catch let error as SDKError {
    // Handle SDK errors
 } 
```

## Sync

Sync lets your mobile app pass data between the lock and DOOR, such as battery level, time and activity logs. When troubleshooting, run a sync to either resolve the issue or give DOOR full information about it.

After each unlock, the SDK will passively sync data with the DOOR ecosystem to keep user data as up to date as possible. Explicitly calling `sync()` will initiate a longer sync operation that attempts to sync all critical data, including the data synced after unlock, along with non-critical data.

The `sync()` operation takes about 10 seconds on average and will cancel any passive sync operations initiated after the unlock operation.

```swift iOS
 import OpenDOORCore

 let lockID = lock.id
 do {
    try await client.sync(lockID: lockID)
 } catch let error as SDKError {
    // Handle SDK errors
 } catch let error as BluetoothError {
    // Handle Bluetooth errors
 } catch let error as NetworkError {
    // Handle network errors
 } catch let error as SyncError {
    // Handle sync errors
 }
```

## Access logs

Retrieve access logs for a lock.

```swift iOS
 import OpenDOORCore

 let lockID = lock.id
 do {
    try await client.getAccessLogs(lockID: lockID)
 } catch let error as SDKError {
    // Handle SDK errors
 } catch let error as NetworkError {
    // Handle network errors
 }
```

Each entry is an [AccessLog](doc:ios-ref-accesslog). `id`, `epochTimeForEntryAttempt`, `method` and `result` are always set. Any other property can be `nil`.

- `epochTimeForEntryAttempt` is a Unix timestamp in seconds.
- `method`: an explicit unlock and a proximity unlock both log as `.ble`. A method the SDK doesn't distinguish, including one added after your SDK version, arrives as `.unknown`.
- `result`: `.unknown` also covers lock-side failures the SDK doesn't distinguish. Don't show it as a success or a failure.
- `photoAvailability` is `AVAILABLE` when the lock took an entry photo. `AVAILABLE_CORRUPT_PHOTO`, `UNAVAILABLE`, `UNAVAILABLE_LOW_POWER`, `UNAVAILABLE_NFC`, `UNAVAILABLE_SETTINGS` and `UNAVAILABLE_USER_DISABLED` mean there's no usable photo. The SDK has no API to download entry photos.

## Guest Access

### Invite guests

To share access to the selected list of eligible locks (`isShareable == true`), use `inviteGuest`.

A guest invitation can be created with temporary door code access (`TemporaryDoorcodeInvite`) or in-app access with time-based restrictions (`InAppInvite`).

This operation may partially succeed. See GuestInvitesError for details about any locks that failed.

```swift iOS
 import Foundation
 import OpenDOORCore

 let lockIDs: [UUID] = <array of lock IDs where isShareable == true>
 do {
    try await client.inviteGuest(
                    firstName: "John",
                    lastName: "Doe",
                    email: "john@example.com",
                    phone: "+1234567890",
                    lockIDs: lockIDs,
                    inviteType: InAppInvite(startTime: Date(), endTime: nil)
                )
 } catch let error as SDKError {
    // Handle SDK errors
 } catch let error as NetworkError {
    // Handle network errors
 } catch let error as GuestInvitesError {
   // Handle invites guest errors: 
   // error.successfulLockIDs - ids of locks with successful invite.
   // error.failedLockIDs - ids of locks with failed invite.
   // error.failedLockErrors - errors encountered for each lock that failed. 
 }
```

### Revoke a guest's access

To remove access to a single lock, without affecting other locks the guest may have access to, call `revokeGuestAccess`.

```swift iOS
 import OpenDOORCore

 let guestID = guest.id
 let lockID = lock.id
 do {
    try await client.revokeGuestAccess(guestID: guestID, lockID: lockID)
 } catch let error as SDKError {
    // Handle SDK errors
 } catch let error as NetworkError {
    // Handle network errors
 } catch let error as RevokeGuestError {
    // Handle revoke guest errors
 }
```

### Revoke all guest's accesses

To remove a guest's ability to unlock any DOOR lock call `revokeGuestAllAccesses`.

This method performs a best-effort operation. If some revocations fail, the operation may partially succeed and throws the first error encountered.

```swift iOS
 import OpenDOORCore

 let guestID = guest.id
 do {
    try await client.revokeGuestAllAccesses(guestID: guestID)
 } catch let error as SDKError {
    // Handle SDK errors
 } catch let error as NetworkError {
    // Handle network errors
 } catch let error as RevokeGuestError {
    // Handle revoke guest errors
 }
```

### Retrieve guest list

To get information for all guests with shared access call `guests`.

```swift iOS
 import OpenDOORCore

 do {
    let guests = try await client.guests()
 } catch let error as SDKError {
    // Handle SDK errors
 } catch let error as NetworkError {
    // Handle network errors
 }
```

## Smart devices

> 🚧 Draft
>
> Smart devices are not in a released SDK yet. Names follow the proposed contract and can still change before release.

The SDK can list and read the smart devices in a building, read a device's history, send commands to thermostats and lights, and change a device's settings and properties. What a user sees depends on their role, and some rules apply to every call: read [Smart Devices](doc:smart-devices) before you build on these methods.

All smart-device methods throw `SmartDeviceError` as well as the usual `SDKError` and `NetworkError`. See [Handle errors](#handle-errors).

### List a building's devices

`fetchSmartDevices` returns one page of devices. **Keep fetching until `nextPageToken` is `nil`.** A page can hold fewer devices than the page size, or none, and still have a next page.

```swift iOS
import OpenDOORCore

var devices: [SmartDevice] = []
var pageToken: String? = nil
do {
    repeat {
        let page = try await client.fetchSmartDevices(
            buildingID: lock.buildingID,
            spaceID: nil,       // or a unit or room, for that space only
            recursive: true,    // include the devices in the rooms inside the space
            pageSize: nil,      // 20 per page; 1 to 100 allowed
            pageToken: pageToken
        )
        devices += page.devices
        pageToken = page.nextPageToken
    } while pageToken != nil
    // Display devices.
} catch let error as SDKError {
    // Handle SDK errors
} catch let error as NetworkError {
    // Handle network errors
} catch let error as SmartDeviceError {
    // Handle smart-device errors
}
```

Keep `buildingID`, `spaceID` and `recursive` the same for every page. A device `type` of `.unknown` is a type this SDK version doesn't know: show it as a generic device.

### Read a device

`getSmartDevice` returns one device with its current state, properties and settings.

```swift iOS
import OpenDOORCore

do {
    let device = try await client.getSmartDevice(deviceID: deviceID)

    if device.traitAccess == .partial {
        // Some values were held back. Show a hint such as "Some details are hidden".
    }

    if let temperature = device.traits.temperature?.ambientCelsius {
        print("Room temperature: \(temperature) °C")
    }
} catch let error as SmartDeviceError {
    // Handle smart-device errors
}
```

A trait, property or setting is `nil` when the device doesn't have it or the user may not see it. Don't show `nil` as "off" or zero.

### Send a command

Commands change a thermostat or a light. Each command method waits until the device has carried out the change and returns the device as it is then. **This can take up to 45 seconds**, so show progress and keep your UI responsive.

```swift iOS
import OpenDOORCore

guard let range = thermostat.traits.temperatureSetpoint?.heatRangeCelsius else {
    return // The thermostat reports no heating range.
}
let target = 21.0
if let min = range.min, target < min { return }
if let max = range.max, target > max { return }

do {
    let updated = try await client.setThermostatSetpoint(
        deviceID: thermostat.id,
        heatCelsius: target,
        coolCelsius: nil // keep the current cooling setpoint
    )
    print("Heating setpoint: \(updated.traits.temperatureSetpoint?.heatCelsius ?? target) °C")
} catch SmartDeviceError.commandTimedOut {
    // The change may still have happened. Read the device before you retry.
} catch SmartDeviceError.commandFailed {
    // The device did not apply the change. Read the device before you retry.
} catch let error as SmartDeviceError {
    // Handle other smart-device errors
}
```

The other commands work the same way: `setThermostatHvacMode`, `setThermostatFanMode`, `setThermostatEcoMode`, `setThermostatSchedule`, `setLightOnOff`, `setLightDimmerLevel`, `setLightTimer`, `setLightSchedule` and `deleteLightScheduleSlots`. Before you send a mode, check that the device allows it, for example in `thermostat.traits.hvacMode?.allowedModes`.

### Change settings and properties

Settings are a device's alerts and notifications. Properties are its hardware configuration. For both, only the values you set change; the rest stay as they are.

```swift iOS
import OpenDOORCore

do {
    // Settings: turn on the wet alert of a leak detector, with a reminder every hour.
    let updatedLeakDetector = try await client.updateSmartDeviceSettings(
        deviceID: leakDetector.id,
        settings: SmartDeviceSettings(
            leakAlarm: SmartDeviceLeakAlarmSetting(
                isWetNotificationEnabled: true,
                notificationReminderIntervalSeconds: 3600
            )
        )
    )

    // Properties: set a thermostat's minimum running time.
    // Set values from one group only in each call. See the groups on the Smart Devices page.
    let updatedThermostat = try await client.updateSmartDeviceProperties(
        deviceID: thermostat.id,
        properties: SmartDevicePropertiesUpdate(minRunningTimeMinutes: 5)
    )
    // Display the updated devices.
    print(updatedLeakDetector.name, updatedThermostat.name)
} catch let error as SmartDeviceError {
    // Handle smart-device errors
}
```

A settings change returns at once. A property change reaches the device itself, so, like a command, it can take up to 45 seconds.

### Read a device's history

History is a list of events, newest first. Offer it only when `isHistoryAvailable` is `true`.

```swift iOS
import OpenDOORCore

guard device.isHistoryAvailable else { return }

do {
    var pageToken: String? = nil
    repeat {
        let page = try await client.getSmartDeviceEvents(
            deviceID: device.id,
            pageSize: nil,
            pageToken: pageToken
        )
        for event in page.events {
            // Show an event of type .unknown as a generic event.
            print(event.occurredAt, event.headline ?? "", event.subtext ?? "")
        }
        pageToken = page.nextPageToken
    } while pageToken != nil
} catch let error as SmartDeviceError {
    // Handle smart-device errors
}
```

To load as the user scrolls, fetch one page at a time and keep `nextPageToken` for the next one. An empty page with a `nextPageToken` is not the end of the history: fetch the next page.

### Handle errors

`SmartDeviceError` says why a smart-device call failed. The [Smart Devices](doc:smart-devices#errors) page says what to do in each case.

```swift iOS
import OpenDOORCore

do {
    let device = try await client.getSmartDevice(deviceID: deviceID)
    print(device.name)
} catch let error as SmartDeviceError {
    switch error {
    case .notAllowed:
        // The user may not read or change this device. Don't offer the action.
        break
    case .notFound:
        // Refresh your list of devices.
        break
    case .consentRequired:
        // Ask the user to finish the device maker's consent in the DOOR App.
        break
    case .invalidRequest(let code):
        // For a rejected page token, start again from the first page.
        print("Refused: \(code)")
    case .busy:
        // Read the device, then decide whether to try again.
        break
    case .rateLimited, .unavailable:
        // Try again later.
        break
    case .commandFailed, .commandTimedOut:
        // Read the device before you retry.
        break
    @unknown default:
        // A case added in a later SDK version.
        break
    }
} catch let error as SDKError {
    // Handle SDK errors
} catch let error as NetworkError {
    // Handle network errors
}
```

## Log level

To control how much diagnostic information the SDK logs, call `setLogLevel`. It supports 4 levels:

1. `debug` - produce more detailed output. Includes debug, info, warning and error logs.
2. `info` - Includes info, warning and error logs.
3. `warning` - Includes warning and error logs.
4. `error` - restrict logs to important issues only. Includes only error logs.

<br />

Default log level is info.

```swift iOS
 import OpenDOORCore
 
 let logLevel = LogLevel.debug
 client.setLogLevel(logLevel)
```

<br />