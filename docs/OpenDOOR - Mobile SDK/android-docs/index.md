---
title: Android SDK
excerpt: >-
  The SDK provides APIs to view, unlock and sync DOOR-supported locks, to
  manage guest access, and to read and control smart devices. This tutorial
  corresponds with version X.Y.Z of the SDK
deprecated: false
hidden: false
icon: fab fa-android
metadata:
  robots: index
---
<br />

## [Release notes](https://developers.door.com/docs/android-release-notes)

## Setup

1. [Declare SDK as a dependency](https://developers.door.com/docs/android-docs#declare-sdk-as-a-dependency)
2. [Initialize the library](https://developers.door.com/docs/android-docs#initialize-the-library)
3. [Clear SDK state](https://developers.door.com/docs/android-docs#clear-sdk-state)
4. Code reference: [Android API Reference](doc:android-api-reference)
5. [Thread Requirements](https://developers.door.com/docs/android-docs#thread-requirements)
6. [View the locks and select one to unlock](https://developers.door.com/docs/android-docs#view-the-locks-and-select-one-to-unlock)
7. [Unlock](https://developers.door.com/docs/android-docs#unlock)
8. [Unlock the closest lock that's available](https://developers.door.com/docs/android-docs#unlock-the-closest-lock-thats-available)
9. [Sync](https://developers.door.com/docs/android-docs#sync)
10. [Access Logs](https://developers.door.com/docs/android-docs#access-logs)
11. [Guest Access](https://developers.door.com/docs/android-docs#guest-access)
12. [Smart Devices](https://developers.door.com/docs/android-docs#smart-devices)
13. [Log Level](https://developers.door.com/docs/android-docs#log-level)

<br />

### Declare SDK as a dependency

Add **Maven Central** to the repositories in your `settings.gradle.kts` (if not already present), then declare the dependency and turn on core library desugaring in your **application module's** `build.gradle.kts`:

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}

// Application module build.gradle.kts
android {
    compileOptions {
        isCoreLibraryDesugaringEnabled = true
    }
}

dependencies {
    implementation("com.door:opendoor.android:2.3.1")
    coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:2.0.4")
}
```

### Initialize the library

Use your Auth0 token retrieved from DOOR's Auth endpoint, then call `setupWithToken()`.

The OpenDOOR SDK uses Kotlin coroutines to perform actions asynchronously. SDK operations are exposed as `suspend` functions, `Flow` streams, or callback listeners depending on the use case.

**Important:** `setupWithToken()` takes a live `Activity` because it may show permission and consent UI.

Note that `activity` must be a foreground `Activity`, not the `applicationContext`.

```kotlin
import com.door.opendoor.android.core.api.OpenDOOR
import com.door.opendoor.android.core.api.exceptions.NetworkException
import com.door.opendoor.android.core.api.exceptions.SetupException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

val client = OpenDOOR.instance

CoroutineScope(Dispatchers.Main).launch {
    try {
        client.setupWithToken(
            activity = activity,
            token = token,
            includeAllLocks = true
        )
        // SDK is ready
    } catch (e: SetupException.InvalidTokenException) {
        // Handle invalid token - refresh and retry
    } catch (e: SetupException) {
        // Handle other setup errors
    } catch (e: NetworkException) {
        // Handle network errors
    } catch (e: IllegalArgumentException) {
        // The Activity can't host setup UI
    }
}
```

The `includeAllLocks` parameter determines whether the SDK loads:

* `true`: all locks that the user can access, including partner and non-partner locks
* `false`: only partner-managed locks

### Clear SDK state

To sign out, clear cached SDK data, and remove the stored token, call `clear()`. After calling `clear()`, call `setupWithToken()` again before using other SDK APIs.

```kotlin
import com.door.opendoor.android.core.api.exceptions.SDKException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

CoroutineScope(Dispatchers.Main).launch {
    try {
        client.clear()
    } catch (e: SDKException) {
        // Handle SDK errors
    }
}
```

### Thread Requirements

The SDK doesn't require a specific calling thread.

**Can be called from any thread:**

* `setupWithToken()`
* `clear()`
* `unlock()`
* `cancelUnlock()`
* `sync()`
* `startProximityUnlock()`
* `stopProximityUnlock()`
* `fetchLocks()`
* `listenForLocks()`
* `stopListenForLocks()`
* `listenForUnlockEvents()`
* `stopListenForUnlockEvents()`
* `getAccessLogs()`
* `inviteGuest()`
* `guests()`
* `revokeGuestAllAccesses()`
* `revokeGuestAccess()`
* All smart-device methods, such as `fetchSmartDevices()` and `getSmartDevice()`
* `setLogLevel()`

All coroutine examples in this tutorial use `Dispatchers.Main`. `LocksListener` and `UnlockEventsListener` callbacks can arrive on a background thread, so switch to the main thread before you update UI from a callback.

### View the locks and select one to unlock

You can retrieve locks in two ways: fetch them once with `fetchLocks()`, or listen for continuous updates with `listenForLocks()`.

* **`fetchLocks()`** waits for the server request to complete before returning. Use this when you need fresh data and can wait for the network request. If the request fails with a network error other than an invalid or expired token, `fetchLocks()` returns cached locks when there are any.
* **`listenForLocks()`** emits cached data immediately, then refreshes from the server in the background. Use this when you want to show available locks quickly and update the list when fresh data arrives.

**Option 1: Fetch locks once**

```kotlin
import com.door.opendoor.android.core.api.exceptions.NetworkException
import com.door.opendoor.android.core.api.exceptions.SDKException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

CoroutineScope(Dispatchers.Main).launch {
    try {
        val locks = client.fetchLocks()
        // Use locks list
    } catch (e: SDKException) {
        // Handle SDK errors
    } catch (e: NetworkException) {
        // Handle network errors
    }
}
```

**Option 2: Listen for lock updates with Flow**

```kotlin
import com.door.opendoor.android.core.api.exceptions.SDKException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.flow.collect
import kotlinx.coroutines.launch

val locksJob = CoroutineScope(Dispatchers.Main).launch {
    try {
        client.listenForLocks().collect { locks ->
            // First emission may be cached data.
            // Later emissions contain refreshed lock data.
        }
    } catch (e: SDKException) {
        // Handle SDK errors
    }
}

// Stop collecting Flow updates when the UI no longer needs them.
locksJob.cancel()
```

**Option 3: Listen for lock updates with a callback**

```kotlin
import com.door.opendoor.android.core.api.listeners.LocksListener
import com.door.opendoor.android.core.api.model.Lock

val locksListener = object : LocksListener {
    override fun onUpdate(locks: List<Lock>) {
        // Use locks list
    }
}

client.listenForLocks(locksListener)

// Stop callback updates when the UI no longer needs them.
client.stopListenForLocks(locksListener)
```

With the locks retrieved, call `unlock()` to unlock a DOOR lock.

## Unlock

To unlock a lock, call `unlock()` and listen for unlock events to track progress and the final result.

```kotlin
import com.door.opendoor.android.core.api.model.UnlockEventStatus
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.flow.collect
import kotlinx.coroutines.launch

// Start listening for unlock events first.
val unlockEventsJob = CoroutineScope(Dispatchers.Main).launch {
    client.listenForUnlockEvents().collect { event ->
        when (val status = event.status) {
            UnlockEventStatus.Started -> {
                // Unlock process has started.
            }
            UnlockEventStatus.Success -> {
                val unlockedLock = event.lock
                // Lock is unlocked.
            }
            is UnlockEventStatus.Failed -> {
                handleUnlockFailure(status.reason)
            }
            UnlockEventStatus.Canceled -> {
                // Unlock was canceled.
            }
            is UnlockEventStatus.ConnectForSetupSync,
            is UnlockEventStatus.SetupSync,
            UnlockEventStatus.UpdateSyncPackage,
            is UnlockEventStatus.ConnectForUnlock,
            is UnlockEventStatus.Unlock -> {
                // Optional progress status. Retry phases expose attempt.
            }
        }
    }
}
```

`UnlockEventStatus.Failed` carries an `UnlockFailureReason`:

```kotlin
import com.door.opendoor.android.core.api.model.UnlockFailureReason

fun handleUnlockFailure(reason: UnlockFailureReason) {
    when (reason) {
        UnlockFailureReason.BluetoothDisabled -> {
            // Bluetooth was disabled during unlock.
        }
        UnlockFailureReason.OutOfSchedule -> {
            // The user is outside the allowed access schedule.
        }
        UnlockFailureReason.LockNotFound -> {
            // The requested lock could not be found nearby.
        }
        UnlockFailureReason.ConnectionFailed -> {
            // BLE connection to the lock failed.
        }
        is UnlockFailureReason.AuthFailed -> {
            // Credentials were rejected or could not be refreshed. reason.error has the cause.
        }
        is UnlockFailureReason.Internal -> {
            // Handle any other SDK failure. reason.error.code is stable for diagnostics.
        }
    }
}
```

Then initiate the unlock:

```kotlin
import com.door.opendoor.android.core.api.exceptions.BluetoothException
import com.door.opendoor.android.core.api.exceptions.SDKException
import com.door.opendoor.android.core.api.exceptions.UnlockException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

CoroutineScope(Dispatchers.Main).launch {
    try {
        client.unlock(lock.id)
        // You can also call client.unlock(lock) if you already have the Lock model.
    } catch (e: SDKException) {
        // Handle SDK errors
    } catch (e: BluetoothException) {
        // Handle Bluetooth errors
    } catch (e: UnlockException.LockNotFoundException) {
        // The lock wasn't found before the unlock started
    }
}
```

To cancel an active explicit unlock attempt, call `cancelUnlock()`. Cancellation is reported through `UnlockEventStatus.Canceled`. If no unlock is active, `cancelUnlock()` completes without emitting an event.

```kotlin
import com.door.opendoor.android.core.api.exceptions.SDKException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

CoroutineScope(Dispatchers.Main).launch {
    try {
        client.cancelUnlock()
    } catch (e: SDKException) {
        // Handle SDK errors
    }
}
```

**Using a callback listener**

```kotlin
import com.door.opendoor.android.core.api.listeners.UnlockEventsListener
import com.door.opendoor.android.core.api.model.UnlockEvent
import com.door.opendoor.android.core.api.model.UnlockEventStatus

val unlockEventsListener = object : UnlockEventsListener {
    override fun onNewEvent(event: UnlockEvent) {
        when (val status = event.status) {
            UnlockEventStatus.Success -> {
                // Lock is unlocked.
            }
            is UnlockEventStatus.Failed -> {
                // Unlock failed. Check status.reason.
            }
            UnlockEventStatus.Canceled -> {
                // Unlock was canceled.
            }
            else -> {
                // Handle in-progress statuses.
            }
        }
    }
}

client.listenForUnlockEvents(unlockEventsListener)

// Stop callback updates when the UI no longer needs them.
client.stopListenForUnlockEvents(unlockEventsListener)
```

Your DOOR lock should be unlocked now.

## Unlock the closest lock that's available

Another way to unlock is through proximity unlock. Proximity unlock continuously scans for nearby locks and unlocks the closest eligible lock when it is within the SDK's BLE range threshold.

Real-world range depends on phone model, lock type, installation, and local BLE conditions, so use unlock events to drive UI state instead of assuming a fixed distance.

First, set up an unlock event listener. Then start proximity unlock, and stop it when needed.

```kotlin
import com.door.opendoor.android.core.api.exceptions.BluetoothException
import com.door.opendoor.android.core.api.exceptions.SDKException
import com.door.opendoor.android.core.api.model.UnlockEventStatus
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.flow.collect
import kotlinx.coroutines.launch

val proximityEventsJob = CoroutineScope(Dispatchers.Main).launch {
    client.listenForUnlockEvents().collect { event ->
        when (event.status) {
            UnlockEventStatus.Success -> {
                val unlockedLock = event.lock
                // The closest eligible lock was unlocked.
            }
            is UnlockEventStatus.Failed -> {
                // Handle unlock failure.
            }
            UnlockEventStatus.Canceled -> {
                // Handle unlock cancellation.
            }
            else -> {
                // Handle in-progress statuses.
            }
        }
    }
}

CoroutineScope(Dispatchers.Main).launch {
    try {
        client.startProximityUnlock()
    } catch (e: SDKException) {
        // Handle SDK errors
    } catch (e: BluetoothException) {
        // Handle Bluetooth errors
    }
}

CoroutineScope(Dispatchers.Main).launch {
    try {
        client.stopProximityUnlock()
        proximityEventsJob.cancel()
    } catch (e: SDKException) {
        // Handle SDK errors
    }
}
```

Use `cancelUnlock()` to cancel only the current proximity unlock attempt. Proximity unlock mode remains active and can continue scanning. Use `stopProximityUnlock()` when you want to stop proximity unlock mode.

## Sync

Sync lets your mobile app pass data between the lock and DOOR, such as battery level, time and activity logs. When troubleshooting, run a sync to either resolve the issue or give DOOR full information about it.

After each unlock, the SDK will passively sync data with the DOOR ecosystem to keep user data as up to date as possible. Explicitly calling `sync()` will initiate a longer sync operation that attempts to sync all critical data, including the data synced after unlock, along with non-critical data. The `sync()` operation takes about 10 seconds on average and will cancel any passive sync operations initiated after the unlock operation.

```kotlin
import com.door.opendoor.android.core.api.exceptions.BluetoothException
import com.door.opendoor.android.core.api.exceptions.NetworkException
import com.door.opendoor.android.core.api.exceptions.SDKException
import com.door.opendoor.android.core.api.exceptions.SyncException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

CoroutineScope(Dispatchers.Main).launch {
    try {
        client.sync(lock.id)
        // Sync completed successfully.
    } catch (e: SDKException) {
        // Handle SDK errors
    } catch (e: BluetoothException) {
        // Handle Bluetooth errors
    } catch (e: NetworkException) {
        // Handle network errors
    } catch (e: SyncException) {
        // Handle sync-specific errors
    }
}
```

Your DOOR lock is synced now.

## Access Logs

Retrieve access logs for a lock.

```kotlin
import com.door.opendoor.android.core.api.exceptions.NetworkException
import com.door.opendoor.android.core.api.exceptions.SDKException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

CoroutineScope(Dispatchers.Main).launch {
    try {
        val accessLogs = client.getAccessLogs(lock.id)
        // Use accessLogs list.
    } catch (e: SDKException) {
        // Handle SDK errors
    } catch (e: NetworkException) {
        // Handle network errors
    }
}
```

Each entry is an [AccessLog](doc:android-ref-accesslog). `id`, `epochTimeForEntryAttempt`, `method` and `result` are always set. Any other field can be `null`.

- `epochTimeForEntryAttempt` is a Unix timestamp in seconds.
- `method`: an explicit unlock and a proximity unlock both log as `BLE`. A method the SDK doesn't distinguish, including one added after your SDK version, arrives as `UNKNOWN`.
- `result`: `UNKNOWN` also covers lock-side failures the SDK doesn't distinguish. Don't show it as a success or a failure.
- `photoAvailability` is `AVAILABLE` when the lock took an entry photo. `AVAILABLE_CORRUPT_PHOTO`, `UNAVAILABLE`, `UNAVAILABLE_LOW_POWER`, `UNAVAILABLE_NFC`, `UNAVAILABLE_SETTINGS` and `UNAVAILABLE_USER_DISABLED` mean there's no usable photo. The SDK has no API to download entry photos.

## Guest Access

### Invite guests

Use `inviteGuest()` with an `InviteType` that describes the access you want to grant.

**In-app access**

```kotlin
import com.door.opendoor.android.core.api.exceptions.GuestInvitesException
import com.door.opendoor.android.core.api.exceptions.NetworkException
import com.door.opendoor.android.core.api.exceptions.SDKException
import com.door.opendoor.android.core.api.model.InAppInvite
import java.time.Instant
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

CoroutineScope(Dispatchers.Main).launch {
    try {
        client.inviteGuest(
            firstName = "John",
            lastName = "Doe",
            email = "john@example.com",
            phone = null,
            lockIds = listOf(lock.id),
            inviteType = InAppInvite(
                startTime = Instant.now(),
                endTime = null
            )
        )
        // Guest invitation successful.
    } catch (e: GuestInvitesException) {
        // Handle invite-specific errors.
    } catch (e: SDKException) {
        // Handle SDK errors.
    } catch (e: NetworkException) {
        // Handle network errors.
    }
}
```

**Temporary doorcode access**

```kotlin
import com.door.opendoor.android.core.api.exceptions.GuestInvitesException
import com.door.opendoor.android.core.api.exceptions.NetworkException
import com.door.opendoor.android.core.api.exceptions.SDKException
import com.door.opendoor.android.core.api.model.Duration as DoorcodeDuration
import com.door.opendoor.android.core.api.model.Period
import com.door.opendoor.android.core.api.model.TemporaryDoorcodeInvite
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

CoroutineScope(Dispatchers.Main).launch {
    try {
        client.inviteGuest(
            firstName = "John",
            lastName = "Doe",
            email = "john@example.com",
            phone = null,
            lockIds = listOf(lock.id),
            inviteType = TemporaryDoorcodeInvite(
                duration = DoorcodeDuration.FullDay,
                period = Period.Today
            )
        )
        // Temporary doorcode invitation successful.
    } catch (e: GuestInvitesException) {
        // Handle invite-specific errors.
    } catch (e: SDKException) {
        // Handle SDK errors.
    } catch (e: NetworkException) {
        // Handle network errors.
    }
}
```

### Retrieve guest list

```kotlin
import com.door.opendoor.android.core.api.exceptions.NetworkException
import com.door.opendoor.android.core.api.exceptions.SDKException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

CoroutineScope(Dispatchers.Main).launch {
    try {
        val guestList = client.guests()
        // Use guestList.
    } catch (e: SDKException) {
        // Handle SDK errors.
    } catch (e: NetworkException) {
        // Handle network errors.
    }
}
```

### Revoke guest access

Revoke operations are network-backed. After revoking, call `guests()` again to refresh local state.

**Revoke a guest's access to a single lock:**

```kotlin
import com.door.opendoor.android.core.api.exceptions.NetworkException
import com.door.opendoor.android.core.api.exceptions.RevokeGuestException
import com.door.opendoor.android.core.api.exceptions.SDKException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

CoroutineScope(Dispatchers.Main).launch {
    try {
        val guestList = client.guests()
        val guest = guestList.first()
        val guestId = guest.id
        val lockId = guest.guestAccesses.first().lockId

        client.revokeGuestAccess(
            guestId = guestId,
            lockId = lockId
        )

        val refreshedGuests = client.guests()
    } catch (e: RevokeGuestException.PasscodeTypeCantBeRevokedException) {
        // The passcode type cannot be revoked for this guest access.
    } catch (e: RevokeGuestException) {
        // Handle other revoke failures.
    } catch (e: SDKException) {
        // Handle SDK errors.
    } catch (e: NetworkException) {
        // Handle network errors.
    }
}
```

**Revoke all of a guest's accesses:**

```kotlin
import com.door.opendoor.android.core.api.exceptions.NetworkException
import com.door.opendoor.android.core.api.exceptions.RevokeGuestException
import com.door.opendoor.android.core.api.exceptions.SDKException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

CoroutineScope(Dispatchers.Main).launch {
    try {
        val guestList = client.guests()
        val guestId = guestList.first().id

        client.revokeGuestAllAccesses(guestId)

        val refreshedGuests = client.guests()
    } catch (e: RevokeGuestException.PasscodeTypeCantBeRevokedException) {
        // The passcode type cannot be revoked for one or more guest accesses.
    } catch (e: RevokeGuestException) {
        // Handle other revoke failures.
    } catch (e: SDKException) {
        // Handle SDK errors.
    } catch (e: NetworkException) {
        // Handle network errors.
    }
}
```

## Smart Devices

> 🚧 Draft
>
> Smart devices are not in a released SDK yet. Names follow the proposed contract and can still change before release.

The SDK can list and read the smart devices in a building, read a device's history, send commands to thermostats and lights, and change a device's settings and properties. What a user sees depends on their role, and some rules apply to every call: read [Smart Devices](doc:smart-devices) before you build on these methods.

All smart-device methods throw `SmartDeviceException` as well as the usual `SDKException` and `NetworkException`. See [Handle errors](#handle-errors).

### List a building's devices

`fetchSmartDevices` returns one page of devices. **Keep fetching until `nextPageToken` is `null`.** A page can hold fewer devices than the page size, or none, and still have a next page.

```kotlin
import com.door.opendoor.android.core.api.exceptions.NetworkException
import com.door.opendoor.android.core.api.exceptions.SDKException
import com.door.opendoor.android.core.api.exceptions.SmartDeviceException
import com.door.opendoor.android.core.api.model.SmartDevice
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

CoroutineScope(Dispatchers.Main).launch {
    try {
        val devices = mutableListOf<SmartDevice>()
        var pageToken: String? = null
        do {
            val page = client.fetchSmartDevices(
                buildingId = lock.buildingId,
                spaceId = null,      // or a unit or room, for that space only
                recursive = true,    // include the devices in the rooms inside the space
                pageSize = null,     // 20 per page; 1 to 100 allowed
                pageToken = pageToken,
            )
            devices += page.devices
            pageToken = page.nextPageToken
        } while (pageToken != null)
        // Display devices.
    } catch (e: SDKException) {
        // Handle SDK errors
    } catch (e: NetworkException) {
        // Handle network errors
    } catch (e: SmartDeviceException) {
        // Handle smart-device errors
    }
}
```

Keep `buildingId`, `spaceId` and `recursive` the same for every page. A device `type` of `UNKNOWN` is a type this SDK version doesn't know: show it as a generic device.

### Read a device

`getSmartDevice` returns one device with its current state, properties and settings.

```kotlin
import com.door.opendoor.android.core.api.exceptions.SmartDeviceException
import com.door.opendoor.android.core.api.model.SmartDeviceTraitAccess
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

CoroutineScope(Dispatchers.Main).launch {
    try {
        val device = client.getSmartDevice(deviceId)

        if (device.traitAccess == SmartDeviceTraitAccess.PARTIAL) {
            // Some values were held back. Show a hint such as "Some details are hidden".
        }

        device.traits.temperature?.ambientCelsius?.let { temperature ->
            println("Room temperature: $temperature °C")
        }
    } catch (e: SmartDeviceException) {
        // Handle smart-device errors
    }
}
```

A trait, property or setting is `null` when the device doesn't have it or the user may not see it. Don't show `null` as "off" or zero.

### Send a command

Commands change a thermostat or a light. Each command method waits until the device has carried out the change and returns the device as it is then. **This can take up to 45 seconds**, so show progress and keep your UI responsive.

```kotlin
import com.door.opendoor.android.core.api.exceptions.SmartDeviceException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

val target = 21.0
CoroutineScope(Dispatchers.Main).launch {
    try {
        val updated = client.setThermostatSetpoint(
            deviceId = thermostat.id,
            heatCelsius = target,
            coolCelsius = null, // keep the current cooling setpoint
        )
        println("Heating setpoint: ${updated.traits.temperatureSetpoint?.heatCelsius ?: target} °C")
    } catch (e: SmartDeviceException.CommandTimedOutException) {
        // The change may still have happened. Read the device before you retry.
    } catch (e: SmartDeviceException.CommandFailedException) {
        // The change failed, or its result is unknown. Read the device before you retry.
    } catch (e: SmartDeviceException) {
        // Handle other smart-device errors
    }
}
```

The other commands work the same way: `setThermostatHvacMode`, `setThermostatFanMode`, `setThermostatEcoMode`, `setThermostatSchedule`, `setLightOnOff`, `setLightDimmerLevel`, `setLightTimer`, `setLightSchedule` and `deleteLightScheduleSlots`. Before you send a value, check that the device allows it: a setpoint must be inside `thermostat.traits.temperatureSetpoint?.heatRangeCelsius` (or `coolRangeCelsius` for cooling), and a mode must be in `thermostat.traits.hvacMode?.allowedModes`.

### Change settings and properties

Settings are a device's alerts and notifications. Properties are its hardware configuration. For both, only the values you set change; the rest stay as they are.

```kotlin
import com.door.opendoor.android.core.api.exceptions.SmartDeviceException
import com.door.opendoor.android.core.api.model.SmartDeviceLeakAlarmSetting
import com.door.opendoor.android.core.api.model.SmartDevicePropertiesUpdate
import com.door.opendoor.android.core.api.model.SmartDeviceSettings
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

CoroutineScope(Dispatchers.Main).launch {
    try {
        // Settings: turn on the wet alert of a leak detector, with a reminder every hour.
        val updatedLeakDetector = client.updateSmartDeviceSettings(
            deviceId = leakDetector.id,
            settings = SmartDeviceSettings(
                leakAlarm = SmartDeviceLeakAlarmSetting(
                    isWetNotificationEnabled = true,
                    notificationReminderIntervalSeconds = 3600,
                ),
            ),
        )

        // Properties: set a thermostat's minimum running time.
        // Set values from one group only in each call. See the groups on the Smart Devices page.
        val updatedThermostat = client.updateSmartDeviceProperties(
            deviceId = thermostat.id,
            properties = SmartDevicePropertiesUpdate(minRunningTimeMinutes = 5),
        )
        // Display the updated devices.
        println("${updatedLeakDetector.name}, ${updatedThermostat.name}")
    } catch (e: SmartDeviceException) {
        // Handle smart-device errors
    }
}
```

A settings change returns at once. A property change reaches the device itself, so, like a command, it can take up to 45 seconds.

### Read a device's history

History is a list of events, newest first. Offer it only when `isHistoryAvailable` is `true`.

```kotlin
import com.door.opendoor.android.core.api.exceptions.SmartDeviceException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

if (!device.isHistoryAvailable) return

CoroutineScope(Dispatchers.Main).launch {
    try {
        var pageToken: String? = null
        do {
            val page = client.getSmartDeviceEvents(
                deviceId = device.id,
                pageSize = null,
                pageToken = pageToken,
            )
            page.events.forEach { event ->
                // Show an event of type UNKNOWN as a generic event.
                println("${event.occurredAt} ${event.headline.orEmpty()} ${event.subtext.orEmpty()}")
            }
            pageToken = page.nextPageToken
        } while (pageToken != null)
    } catch (e: SmartDeviceException) {
        // Handle smart-device errors
    }
}
```

To load as the user scrolls, fetch one page at a time and keep `nextPageToken` for the next one. An empty page with a `nextPageToken` is not the end of the history: fetch the next page.

### Handle errors

`SmartDeviceException` says why a smart-device call failed. The [Smart Devices](doc:smart-devices#errors) page says what to do in each case.

```kotlin
import com.door.opendoor.android.core.api.exceptions.NetworkException
import com.door.opendoor.android.core.api.exceptions.SDKException
import com.door.opendoor.android.core.api.exceptions.SmartDeviceException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

CoroutineScope(Dispatchers.Main).launch {
    try {
        val device = client.getSmartDevice(deviceId)
        println(device.name)
    } catch (e: SmartDeviceException) {
        when (e) {
            is SmartDeviceException.NotAllowedException -> {
                // The user may not read or change this device. Don't offer the action.
            }
            is SmartDeviceException.NotFoundException -> {
                // Refresh your list of devices.
            }
            is SmartDeviceException.ConsentRequiredException -> {
                // Ask the user to finish the device maker's consent in the DOOR App.
            }
            is SmartDeviceException.InvalidRequestException -> {
                // If the call had a page token, start again from the first page.
                println("Refused: ${e.code}")
            }
            is SmartDeviceException.BusyException -> {
                // Read the device, then decide whether to try again.
            }
            is SmartDeviceException.RateLimitedException,
            is SmartDeviceException.UnavailableException -> {
                // Try again later.
            }
            is SmartDeviceException.CommandFailedException,
            is SmartDeviceException.CommandTimedOutException -> {
                // Read the device before you retry.
            }
        }
    } catch (e: SDKException) {
        // Handle SDK errors
    } catch (e: NetworkException) {
        // Handle network errors
    }
}
```

## Log Level

Set the SDK log level to control diagnostic output. `LogLevel.ERROR` is appropriate for most release builds. `LogLevel.DEBUG` can be useful while developing or troubleshooting an integration.

```kotlin
import com.door.opendoor.android.core.api.model.LogLevel

client.setLogLevel(LogLevel.DEBUG)
```