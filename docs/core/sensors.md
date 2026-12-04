---
title: "Sensors"
id: 'sensors'
---

Along with providing [location services](location.md), the companion app also adds several additional sensors to Home Assistant. If you don't want the `device_tracker` entity but still want sensors to update then just disable the entity in the [entity registry](https://www.home-assistant.io/integrations/config/#entity-registry) to stop location updates and keep sensor updates.

The sensors provided by the companion app depend on which app you're using, see the lists below.

## Multi-server support

If multiple servers are connected to the companion app, you choose which sensors each server receives. A sensor can report to one server and not to another.

![iOS](/assets/iOS.svg)Each server has its own list of sensors:

1. In the companion app, go to **Settings** > **Companion app** > **Sensors**.
2. If you use more than one server, select a server under **Servers**.
3. Turn on the sensors that server should receive, including any [Apple Health sensors](#apple-health-sensors).

The update interval and the **Permissions** screen stay on the main **Sensors** screen and apply to all servers.

To stop sending all sensors to a server, go to **Settings** > **Companion app** > **Servers** and select the server. Under **Privacy**, set **Sensors Sent** to **None**. With **All**, the server receives every sensor you turned on for it.

![Android](/assets/android.svg) On Android, you choose servers from each sensor's settings instead of from a list per server. In the companion app, go to **Settings** > **Companion app** > **Manage sensors** and select a sensor. If you use more than one server, select the expand icon at the top of the screen to show a switch for each server.

## iOS & macOS sensors

### When sensors update

On iOS, sensors update in limited situations: when your location changes, periodically when the app is running in the foreground, when you pull-to-refresh the web view, in the background at a rate determined by iOS, and when performing an "Update Sensors" or via "Send Location" shortcut or push notification. When <a href="/docs/notifications/notification-local">Local Push</a> is enabled and available in ![iOS](/assets/iOS.svg) 2022.6 or later, periodic updates will also be performed.

On macOS, sensors update in the same situations as above as well as immediately when some sensors change.

### ![iOS](/assets/iOS.svg) From 2025.5
Not all ![iOS](/assets/iOS.svg) sensors are enabled by default. If you don't see your sensor in Home Assistant, go to **Companion App Settings** > **Sensors**, and enable it manually.

### Sensor list

| Sensor | Attributes | Description |
| --------- | --------- | ----------- |
| `sensor.appearance` | None | <span class='beta'>BETA</span> Whether the device is in `light` or `dark` mode. Updates with the other sensors rather than as soon as it changes. Requires app version 2026.12.1 or later. |
| `sensor.battery_level` | None | The current battery level of the device. |
| `sensor.battery_state` | `Low Power Mode` | The current charging state (either `Charging`, `Not Charging`, or `Full`) of the device. |
| `sensor.bssid` | None |  The MAC address of the wireless access point your phone is connected to. When off Wi-Fi, this sensor will report `Not Connected`. |
| `sensor.connection_type` | iOS: `Cellular Technology`<br />macOS: `Name`, `Hardware Address` | The current data connection being used by the device. On macOS, this requires app version 2021.2 or later. |
| `binary_sensor.expensive_network` | None | <span class='beta'>BETA</span> Whether the current network is one iOS considers expensive, such as cellular or a personal hotspot. Requires app version 2026.12.1 or later. |
| `binary_sensor.focus` | None | Whether focus is currently enabled. Requires iOS-2021.10 or later, macOS 12 update later this year. Will not work if Home Assistant is in the "Allowed Notifications" list, see [interruption level](../notifications/basic.md#interruption-level) for more. |
| `sensor.geocoded_location` | [See Below](#geocoded-location-sensor) | Calculated address based on GPS data. |
| `sensor.last_update_trigger` | None | The cause of the last update of location and sensor data from the device to Home Assistant |
| `sensor.local_ip_address` | `Interface`, `IPv6` | <span class='beta'>BETA</span> The device's IPv4 address on the current network, preferring Wi-Fi, then cellular. Requires app version 2026.12.1 or later. |
| `sensor.locale` | `Language`, `Region`, `Uses Metric System` | <span class='beta'>BETA</span> The device's language and region setting, for example `pt_BR`. Requires app version 2026.12.1 or later. |
| `binary_sensor.low_data_mode` | None | <span class='beta'>BETA</span> Whether **Low Data Mode** is turned on for the current network. Requires app version 2026.12.1 or later. |
| `sensor.ssid` | None | The human-readable name of the Wi-Fi network the device is currently connected to. When off Wi-Fi, this sensor will report `Not Connected`. |
| `sensor.storage` | [See Below](#storage-sensor) | The amount of total and available storage on your device. |
| `sensor.thermal_state` | None | <span class='beta'>BETA</span> How hot the device is running, as rated by iOS: `nominal`, `fair`, `serious`, or `critical`. Requires app version 2026.12.1 or later. |
| `sensor.time_zone` | `UTC Offset`, `Abbreviation`, `Daylight Saving Time` | <span class='beta'>BETA</span> The device's time zone, for example `Europe/Lisbon`. Requires app version 2026.12.1 or later. |
| `binary_sensor.vpn` | None | <span class='beta'>BETA</span> Whether a VPN is connected. Requires app version 2026.12.1 or later. |

![iOS](/assets/iOS.svg)specific sensors

| Sensor | Attributes | Description |
| --------- | --------- | ----------- |
| `sensor.activity` | `confidence`, `types` | The current activity type as computed by iOS. Requires motion permissions to be enabled. |
| `binary_sensor.apple_watch` | `Watch App Installed`, `Reachable` | <span class='beta'>BETA</span> Whether an Apple Watch is paired with the iPhone. `Reachable` is whether the watch app can be reached right now. Requires app version 2026.12.1 or later. |
| `sensor.app_version` | None | The current **Home Assistant companion App for iOS** app version. |
| [Apple Health sensors](#apple-health-sensors) | None | Health and fitness data stored in Apple Health, such as steps, heart rate, and weight. |
| `sensor.audio_output_device` | `Is Bluetooth` | <span class='beta'>BETA</span> The name of the device audio is playing on, such as your headphones or your car. Requires app version 2026.12.1 or later. |
| `sensor.average_active_pace` | None | The averaged pace calculated by iOS from pedometer data. Units: meters per second, m/s |
| `binary_sensor.camera_motion` | [See Below](#camera-motion-sensor) | Motion detected by the device's front camera.  |
| `binary_sensor.carplay` | None | <span class='beta'>BETA</span> Whether the iPhone is connected to CarPlay, from the car's audio or from the app being open on the car's screen. Requires app version 2026.12.1 or later. |
| `sensor.camera_stream` | [See Below](#camera-stream-sensor) | Status of the camera stream, which serves the front camera as an MJPEG camera on your local network.  |
| `binary_sensor.device_locked` | None | <span class='beta'>BETA</span> Whether the device is locked. Only works when a passcode is set, and follows the lock a few seconds after the screen locks. Requires app version 2026.12.1 or later. |
| `sensor.distance` | None | The estimated distance walked by the user since midnight local time. Units: meters, m |
| `sensor.floors_ascended` | None | The approximate number of floors ascended by walking since midnight local time. |
| `sensor.floors_descended` | None | The approximate number of floors descended by walking. Since |
| `sensor.hinge_angle` | None | How far a folding iPhone is open, in degrees, rounded to one decimal place. Only updates while the app is open. |
| `sensor.hinge_status` | None | Whether a folding iPhone is closed, partially open, or fully open. Only updates while the app is open. [See Below](#hinge-sensors) |
| [Kiosk sensors](#kiosk-sensors) | None | Sensors added by [Kiosk mode](../integrations/ios-kiosk-mode.md) that report the state of the kiosk device. |
| `sensor.location_permission` | None | The current location permission that was selected by the user. The permission can be set via the location permission popup or modified in the iOS settings. |
| `sensor.next_calendar_event` | `Title`, `End`, `In Progress`, `Location`, `Calendar` | <span class='beta'>BETA</span> The start time of the next timed event in your calendars over the next 7 days, or of the event under way. All-day events are left out. Requires calendar access. Requires app version 2026.12.1 or later. |
| `sensor.now_playing` | `Title`, `Artist`, `Album`, `Duration` | <span class='beta'>BETA</span> Whether the **Music** app is `playing`, `paused`, or `stopped`, and what it plays. iOS does not let apps see what other apps play. Requires **Media & Apple Music** access. Requires app version 2026.12.1 or later. |
| `sensor.phone_call` | `Calls` | <span class='beta'>BETA</span> The state of calls on the device: `idle`, `ringing`, `dialing`, `active`, or `on_hold`. Includes calls in apps that report them to iOS, such as FaceTime. Requires app version 2026.12.1 or later. |
| `sensor.pose` | None | How a folding iPhone is being held. Only updates while the app is open. [See Below](#pose-sensor) |
| `sensor.screen_orientation` | None | <span class='beta'>BETA</span> Whether the app is shown in `portrait`, `portrait_upside_down`, `landscape_left`, or `landscape_right`. Only updates while the app is open. Requires app version 2026.12.1 or later. |
| `sensor.sim_1` | [See Below](#cellular-provider-sensor) | Name of your cellular provider. |
| `sensor.sim_2` | [See Below](#cellular-provider-sensor) | Name of your cellular provider. |
| `sensor.steps` | None | The number of steps taken by the user. |
| `sensor.watch_battery_level` | None | The battery level of 1 paired Apple Watch. Requires any Home Assistant complication installed on your watch face. |
| `sensor.watch_battery_state` | None | The current charging state (either Charging, Not Charging, or Full) of 1 paired Apple Watch. Requires any Home Assistant complication installed on your watch face. |

Sensors marked <span class='beta'>BETA</span> are Labs sensors, available in TestFlight builds of the app. They are marked **Labs** in the sensor list.

![macOS](/assets/macOS.svg)specific sensors

| Sensor | Attributes | Description |
| --------- | --------- | ----------- |
| `binary_sensor.active` | [See Below](#active-sensor) | Whether the device is actively being used. |
| `sensor.active_camera` | `All`, `Active` | The name of the active camera, or `Inactive` if not in use. |
| `sensor.active_audio_input` | `All`, `Active` | The name of the active audio input (microphone), or `Inactive` if not in use. |
| `sensor.active_audio_output` | `All`, `Active` | Requires app version 2021.12 or later. The name of the active audio output (speaker), or `Inactive` if not in use. |
| `sensor.frontmost_app` | [See Below](#frontmost-app-sensor) | Requires app version 2021.2 or later. The name of the current frontmost app. |
| `binary_sensor.camera_in_use` | None | Whether a camera on the system is currently in use. |
| `binary_sensor.audio_input_in_use` | None | Whether an audio output (microphone) on the system is currently in use. |
| `binary_sensor.audio_output_in_use` | None | Requires app version 2021.12 or later. Whether an audio output (speaker) on the system is currently in use. |
| `sensor.displays` | `Display IDs`, `Display Names` | Requires app version 2021.2 or later. Number of displays connected to the device. |
| `sensor.primary_display_id` | None | Requires app version 2021.2 or later. ID of the current primary display, which is the display with the menu bar. In the form of a UUID, for example `BE82E2E6-EA40-4963-93AD-A0BDC9D2F18F`. |
| `sensor.primary_display_name` | None | Requires app version 2021.2 or later. Name of the current primary display, which is the display with the menu bar. |

Attributes such as `Cellular Technology` can be accessed with a template such as:

```
{{ states.sensor.connection_type.attributes['Cellular Technology'] }}
```

## Android sensors

Each ![Android](/assets/android.svg) sensor below can be enabled by navigating to [Settings](https://my.home-assistant.io/redirect/config/) > Companion App > Manage Sensors. By default, most are disabled with the exception of the `battery_level`, `battery_state`, `charger_type` and any that were given permission during onboarding. Once enabled the sensor will begin to send data to your Home Assistant server, if you chose to disable it later on the sensor will stop updating. Upon enabling a sensor the app will request for permissions, if required. If you do not see a sensor listed below then your device does not support it. Some of the sensors below offer custom settings for each of their own needs, read about each one to see what it offers. These settings can be found in the same location where you enable the sensor.

### How sensors update

All sensors update during a periodic 15-minute interval and they will also update if other certain conditions are met. Read about each sensor below to understand how often to expect updates. During the 15-minute update interval a low priority foreground notification is temporarily created to prevent the Android system from halting the worker. This notification does not make a sound unless the user has installed a third-party app that intercepts notifications and decides to make a sound. If you are on Android 8.0+ you are free to minimize and/or turn off the notification channel for the `SensorWorker`.

You can change the frequency of sensor updates by navigating to [Settings](https://my.home-assistant.io/redirect/config/) > Companion App > Sensor Update Frequency. You can select between Normal, Fast While Charging or Fast Always. Normal is the default mentioned in the previous paragraph. When set to Fast Always updates will come in every minute. When set to Fast While Charging updates will only come in every minute only while the device is charging, otherwise the default interval will be used. After changing this option you will need to restart the app.

### Sensor list

| Sensor | Attributes | Description |
| --------- | --------- | ----------- |
| `binary_sensor.doze` | [See Below](#doze-sensor) | Whether or not the device is in doze mode. |
| `binary_sensor.interactive` | None | Whether or not the device is in an interactive state. |
| `binary_sensor.nfc_state` | None | Whether or not the device has its NFC sensor enabled. |
| `binary_sensor.power_save` | None | Whether or not the device is in power saving mode. |
| [Activity Sensors](#activity-sensors) | See Below | The current activity type, sleep confidence and sleep segment as computed by Google. Requires activity recognition permissions on supported devices. |
| `binary_sensor.android_auto` | [See Below](#android-auto) | A binary sensor to indicate if the device is connected to Android Auto. |
| [Android OS Sensors](#android-os-sensors) | None | Several different sensors around the Android OS. |
| [App Data Sensors](#app-data-sensors) | None | Sensors that show how much data was sent or received by the app. |
| [App Importance Sensor](#app-importance-sensor) | None | The current importance of the app to determine if its in the foreground or cached. |
| `sensor.app_memory` | [See Below](#app-memory-sensor) | Information about the memory that is available for the app. |
| [App Usage Sensors](#app-usage-sensors) | None | Sensors that represent how the app is treated based on its usage. |
| [Audio Sensors](#audio-sensors) | None | Several different sensors around different types of audio detection from the device. |
| [Battery Sensors](#battery-sensors) | None | Several different sensors around the state of the device\'s battery. |
| [Bluetooth Sensors](#bluetooth-sensors) | [See Below](#bluetooth-sensors) | Several different sensors about the state of bluetooth on the device. Sensors are also available for beacon transmitting and monitoring. |
| [Car Sensors](#car-sensors) | [See Below](#car-sensors) | Several different sensors about the state of the car. |
| `sensor.current_time_zone` | [See Below](#current-time-zone-sensor) | The current time zone the device is in. |
| `sensor.current_version` | None | The current installed version of the application. |
| [Display Sensors](#display-sensors)| [See Below](#display-sensors) | Several sensors about the state of the device\'s display. |
| [Dynamic Color](#dynamic-color-sensor) | RGB Color | The hexadecimal color value for the accent color used in the current device theme. |
| `sensor.do_not_disturb` | None | The state of do not disturb on the device. |
| `sensor.geocoded_location` | [See Below](#geocoded-location-sensor) | Calculated address based on GPS data. |
| [Health Connect Sensors](#health-connect-sensors) | Varies | Health and fitness data stored by other apps on your device in Health Connect. |
| `binary_sensor.high_accuracy_mode` | None | The state of high accuracy mode on the device. |
| `sensor.high_accuracy_update_interval` | None | The update interval for high accuracy mode on the device. |
| `sensor.hinge_status` | None | <span class='beta'>BETA</span> Whether a foldable device is closed, partially open, or fully open. [See Below](#hinge-sensors) |
| [Keyguard Sensors](#keyguard-sensors) | None | Sensors that represent various states about the device being locked or secured. |
| `sensor.last_reboot` | [See Below](#last-reboot-sensor) | The timestamp of the device's last reboot. |
| `sensor.last_update` | None | The state will reflect the intent that caused the last update to get sent. |
| `sensor.last_used_app` | None | The last used application on the device. |
| `sensor.light` | None | The current level of illuminance the device detects. |
| [Mobile Data Sensors](#mobile-data-sensors) | None | Several different sensors around the state of mobile data. |
| `sensor.next_alarm` | [See Below](#next-alarm-sensor) | Date of the next scheduled alarm. |
| [Notification Sensors](#notification-sensors) | See Below | Details about the notifications on the device. |
| [Phone Sensors](#phone-sensors) | None | Sensors that represent different states of the phone modem. |
| `sensor.pressure` | None | The pressure reading from the device. |
| `sensor.proximity` | None | The current proximity reading from the device, certain devices will only show boolean value of `near` or `far`. |
| `sensor.public_ip` | None | The public IP address of the device as generated by ipify API. |
| `sensor.sim_1` | [See Below](#cellular-provider-sensor) | Name of your cellular provider. |
| `sensor.sim_2` | [See Below](#cellular-provider-sensor) | Name of your cellular provider. |
| `sensor.steps` | None | The number of steps taken from the user since the last device reboot. Requires activity recognition permissions on supported devices. |
| [Storage Sensors](#storage-sensor) | [See Below](#storage-sensor) | The amount of total and available internal & external storage on your Android device. |
| [Traffic Stats Sensor](#traffic-stats-sensor) | None | Amount of data transmitted and received from mobile and total device usage since last reboot. |
| [WiFi Sensors](#connection-type-sensor) | None | Several different sensors around the state of WiFi. |
| [Work Profile](#work-profile-sensor) | None | Whether or not the work profile is currently active on the device. |

## Active sensor
![macOS](/assets/macOS.svg) `sensor.active` provides whether the device is currently being used, based on a few different inputs which are provided as attributes to be informative.

| Attribute | Description |
| --------- | --------- |
| `Idle` | `true` when the machine is not any of the following attributes, but input devices haven't been used in a number of minutes. |
| `Screensaver` | `true` when the screensaver began playing to turn inactive |
| `Locked` | `true` when the device is showing the login screen |
| `Screen Off` | `true` when the screens have been turned off |
| `Fast User Switched` | `true` when switched to another user |
| `Sleeping` | `true` when the device is sleeping |
| `Terminating` | `true` when the app was quit available. Requires app version 2021.2 or later. |

This sensor has a setting to decide the duration that is considered 'idle'.

## Activity sensors
![iOS](/assets/iOS.svg) `sensor.activity` provides the current motion activity as calculated by iOS along with the confidence of the calculations. Activities known by iOS and given by `sensor.activity` are:
*   `Stationary`
*   `Walking`
*   `Running`
*   `Automotive`
*   `Cycling`

If iOS is unable to calculate an activity from motion data, `Unknown` will be given.

It is possible for multiple activities to be returned, such as `Cycling` and `Stationary` (if you are cycling but at a stop light), the state of the sensor is simply the first of these return by iOS (not necessarily the most likely). A complete list of calculated activities is given by the `types` attribute. See [this post](https://nshipster.com/cmmotionactivity/#traveling-without-moving) by [@Mattt](https://x.com/mattt) over at [nshipster](https://nshipster.com/) for a description of how different scenarios yield multiple activities.

The `confidence` attribute corresponds how accurate iOS believes the report of the current activity is. Possible values are:
*   `Low`
*   `Medium`
*   `High`

![Android](/assets/android.svg) This sensor is only available on the full flavor of the Android app that is found in the Google Play Store, it is not available for the minimal flavor. For android the user will have a different set of states to go by:
*   `in_vehicle`
*   `on_bicycle`
*   `on_foot`
*   `running`
*   `still`
*   `tilting`
*   `walking`
*   `unknown`

The attribute for the state will reflect the `confidence` rating from the [Activity Recognition API](https://developers.google.com/location-context/activity-recognition). This sensor requires the [Activity Recognition permission](https://developer.android.com/reference/android/Manifest.permission#ACTIVITY_RECOGNITION).

![Android](/assets/android.svg)
The Sleep Confidence and Sleep Segment sensors utilize the new [Sleep API](https://developers.google.com/location-context/sleep) from Google services. Sleep Segment updates about once a day and Sleep Confidence will update about every 10 minutes. All data is provided by Google.

## Android Auto
![Android](/assets/android.svg)
This sensor is used to determine if the device is connected to Android Auto.  The attributes will return the specific type of connection.

## Android OS sensors
![Android](/assets/android.svg)
Several different sensors around the Android OS build. These sensors make use of [android.os.Build](https://developer.android.com/reference/android/os/Build).

| Sensor                      | Description                                                                                |
|-----------------------------|--------------------------------------------------------------------------------------------|
| `android_os_version`        | Android OS release (e.g. 13).                                                              |
| `android_os_security_patch` | Android OS security patch (e.g. 2023-03-05). |

## App data sensors
![Android](/assets/android.svg)
These sensors will represent how much data was transmitted and received by the Home Assistant Android app, since the last device reboot. These sensors make use of the [Traffic Stats API](https://developer.android.com/reference/kotlin/android/net/TrafficStats).


## App importance sensor
![Android](/assets/android.svg)
This sensor will represent the state of the app to reflect if its in the `foreground` or `service` or any other state it can be. This sensor will update any time any other sensor has an update. See all of the Importance variables in [ActivityManager](https://developer.android.com/reference/android/app/ActivityManager.RunningAppProcessInfo) to see what they mean.

Possible states are:

*   `cached`
*   `cant_save_state`
*   `foreground`
*   `foreground_service`
*   `gone`
*   `not_running`
*   `perceptible`
*   `service`
*   `top_sleeping`
*   `visible`


## App memory sensor
![Android](/assets/android.svg)
This sensor will represent how much memory is being used by the application. The attributes will include how much memory is free and available for the application. This sensor makes use of the [Runtime API](https://developer.android.com/reference/java/lang/Runtime).


## App usage sensors
![Android](/assets/android.svg)
These sensors will represent how the Android system is treating the app based on its usage. There is one binary sensor `app_inactive` which will report whether or not the system currently considers the app to be inactive. The other sensor `app_standby_bucket` will reflect the current standby bucket that the Android system considers for the app. Standby buckets determine how much an app will be restricted from running background tasks such as jobs and alarms. Both of these sensors make use of the [UsageStatsManager API](https://developer.android.com/reference/android/app/usage/UsageStatsManager).

Possible states for `app_standby_bucket` sensor (please refer to the API linked above for their definitions):

*   `active`
*   `frequent`
*   `rare`
*   `restricted`
*   `working_set`
*   `never`


## Apple Health sensors

![iOS](/assets/iOS.svg) only. These sensors are not available on ![macOS](/assets/macOS.svg) macOS.

Apple Health is the app on your iPhone or iPad that stores health and fitness data, such as the steps you walk, your heart rate, or your weight. Data can come from the device itself, a paired Apple Watch, or other apps and devices that write to Apple Health. When you turn on Apple Health sensors, the companion app reads the data you select and sends it to Home Assistant as sensors.

### Turning on Apple Health sensors

Every Apple Health sensor is turned off until you turn it on. The Apple Health permission screen only asks about the sensors you turned on.

1. In the companion app, go to **Settings** > **Companion app** > **Sensors**.
2. If you use more than one server, select the server that should receive the sensors. Each server has its own selection of sensors.
3. Select **Apple Health Sensors**. The number next to it shows how many sensors are turned on for this server.
4. Turn on the sensors you want. You have three options:
   - Turn on individual sensors with their switches.
   - Select **Enable all** next to a category heading, such as **Heart**, to turn on every sensor in that category.
   - Turn on **Enable all Apple Health sensors** to turn on every sensor at once, then confirm.
5. The Apple Health screen opens automatically. Allow access to the data types you want to share, then select **Allow**.

Apple Health only asks once about each data type. If the Apple Health screen does not appear, select **Request Apple Health Access**. If you denied access before, change it in the iOS **Settings** app instead.

:::note
Apple never tells apps whether you allowed or denied access to health data. If you deny access to a data type, its sensor stays `unavailable` in Home Assistant instead of showing an error.
:::

To review or change what you shared, open the iOS **Settings** app, then go to **Privacy & Security** > **Health** > **Home Assistant**.

### When Apple Health sensors update

Apple Health sensors are read during the regular sensor updates described in [When sensors update](#when-sensors-update).

In addition, iOS wakes the app when Apple Health records new data for a sensor you turned on, even when the app is not running. To avoid a flood of updates, for example during a workout where many data types are recorded at once, new data is grouped for a few seconds, and updates are sent at most once every 30 seconds.

Values are calculated in one of four ways, depending on the sensor:

- **Totals since midnight**: the sum of everything recorded since the start of the current day in your device's local time zone, such as your steps or the energy you burned. These reset each day.
- **Most recent reading**: the newest recorded value within a lookback window, such as your weight or your last heart rate reading. The window is noted for each sensor in the lists below.
- **Last night**: the time spent asleep, in bed, or in a sleep stage during your most recent night with sleep data in the last 7 days. A night runs from 6:00 PM to 6:00 PM the next day in your local time zone, so a nap during the day counts toward the night before it. The value stays the same all day and only changes when a new night is recorded.
- **Activity rings**: the daily goals of the Fitness app's Move, Exercise, and Stand rings, and the hours counted toward the Stand ring, read from the activity summary Apple Health keeps for each day. In wheelchair mode, the Stand ring is the Roll ring, and the same sensors report rolling. Stand hours are today's and reset each day. Goals carry over from the most recent summary in the last 7 days, so they do not drop out overnight before the day's first data arrives. Changing a goal in the Fitness app records no new data, so the goal sensors do not wake the app; a changed goal appears on the next regular sensor update. The Exercise and Stand rings need an Apple Watch; without one, their sensors are `unavailable`. The Move goal is reported in kilocalories, so it is `unavailable` while the Move ring is set to move time instead of active energy.

A sensor reports `unavailable` when Apple Health has no data for it within its window, or when you turn the sensor off. When the app cannot read Apple Health at all, which happens when your device is locked, the sensor keeps its previous value instead of becoming unavailable.

### Activity sensor list

| Sensor | Unit | Description |
| --------- | ---- | --------- |
| `sensor.health_steps` | steps | Total steps taken since midnight. |
| `sensor.walking_running_distance` | kilometers | Total walking and running distance since midnight. |
| `sensor.active_energy` | kilocalories | Total active energy burned since midnight, excluding resting energy. |
| `sensor.resting_energy` | kilocalories | Total resting energy burned since midnight, which is the energy your body uses at rest. |
| `sensor.flights_climbed` | floors | Total flights of stairs climbed since midnight. |
| `sensor.exercise_time` | minutes | Total exercise minutes since midnight, as calculated by Apple Health. |
| `sensor.vo2_max` | milliliters per kilogram per minute | The last recorded VO2 max, which estimates your cardio fitness. Uses the last 365 days. |
| `sensor.walking_steadiness` | percent | <span class='beta'>BETA</span> The last walking steadiness estimate, which iOS works out about once a week from how you walk. Uses the last 14 days. Requires app version 2026.12.1 or later. |
| `sensor.time_in_daylight` | minutes | <span class='beta'>BETA</span> Time spent in daylight since midnight. Requires an Apple Watch. Requires app version 2026.12.1 or later. |
| `sensor.move_goal` | kilocalories | <span class='beta'>BETA</span> The daily Move goal of the Fitness app's Move ring. Requires app version 2026.11.0 or later. |
| `sensor.exercise_goal` | minutes | <span class='beta'>BETA</span> The daily Exercise goal of the Fitness app's Exercise ring. Requires an Apple Watch and app version 2026.11.0 or later. |
| `sensor.stand_hours` | hours | <span class='beta'>BETA</span> Hours since midnight with at least one minute of standing, as counted by the Fitness app's Stand ring, or of rolling for the Roll ring in wheelchair mode. Requires an Apple Watch and app version 2026.11.0 or later. |
| `sensor.stand_goal` | hours | <span class='beta'>BETA</span> The daily Stand goal of the Fitness app's Stand ring, or Roll goal in wheelchair mode. Requires an Apple Watch and app version 2026.11.0 or later. |

### Body measurement sensor list

| Sensor | Unit | Description |
| --------- | ---- | --------- |
| `sensor.weight` | kilograms | The last recorded weight. Uses the last 365 days. |
| `sensor.body_fat_percentage` | percent | The last recorded body fat percentage. Uses the last 365 days. |
| `sensor.lean_body_mass` | kilograms | The last recorded lean body mass, which is your weight without body fat. Uses the last 365 days. |
| `sensor.height` | centimeters | The last recorded height. Uses the last 10 years. |

### Heart sensor list

| Sensor | Unit | Description |
| --------- | ---- | --------- |
| `sensor.heart_rate` | beats per minute | The last recorded heart rate. Uses the last 24 hours. |
| `sensor.resting_heart_rate` | beats per minute | The last recorded resting heart rate. Uses the last 7 days. |
| `sensor.walking_heart_rate_average` | beats per minute | The last recorded average heart rate while walking. Uses the last 7 days. |
| `sensor.heart_rate_variability` | milliseconds | The last recorded heart rate variability. Uses the last 7 days. |
| `sensor.blood_pressure_systolic` | millimeters of mercury | The last recorded systolic blood pressure, which is the higher of the two numbers. Uses the last 30 days. |
| `sensor.blood_pressure_diastolic` | millimeters of mercury | The last recorded diastolic blood pressure, which is the lower of the two numbers. Uses the last 30 days. |

### Hearing sensor list

| Sensor | Unit | Description |
| --------- | ---- | --------- |
| `sensor.environmental_sound_level` | decibels | <span class='beta'>BETA</span> The last recorded sound level around you. Uses the last 24 hours. Requires an Apple Watch. Requires app version 2026.12.1 or later. |
| `sensor.headphone_audio_level` | decibels | <span class='beta'>BETA</span> The last recorded headphone audio level. Uses the last 24 hours. Requires app version 2026.12.1 or later. |

### Mindfulness sensor list

| Sensor | Unit | Description |
| --------- | ---- | --------- |
| `sensor.mindful_minutes` | minutes | <span class='beta'>BETA</span> Total mindful minutes since midnight, such as Mindfulness sessions on Apple Watch. Requires app version 2026.12.1 or later. |
| `sensor.state_of_mind` | None | <span class='beta'>BETA</span> How pleasant the last emotion or mood you logged in the last 24 hours was, from `-1` for very unpleasant to `1` for very pleasant. Requires app version 2026.12.1 or later. |

### Nutrition sensor list

| Sensor | Unit | Description |
| --------- | ---- | --------- |
| `sensor.water` | milliliters | Total water intake since midnight. |

### Respiratory sensor list

| Sensor | Unit | Description |
| --------- | ---- | --------- |
| `sensor.respiratory_rate` | breaths per minute | The last recorded respiratory rate. Uses the last 7 days. |
| `sensor.blood_oxygen` | percent | The last recorded blood oxygen level. Uses the last 7 days. |

### Sleep sensor list

| Sensor | Unit | Description |
| --------- | ---- | --------- |
| `sensor.sleep_duration` | minutes | Total time asleep last night, across all sleep stages. |
| `sensor.in_bed` | minutes | Total time in bed last night. |
| `sensor.awake` | minutes | Time awake during last night's sleep. |
| `sensor.core_sleep` | minutes | Time in core sleep last night. |
| `sensor.deep_sleep` | minutes | Time in deep sleep last night. |
| `sensor.rem_sleep` | minutes | Time in REM sleep last night. |

`sensor.awake`, `sensor.core_sleep`, `sensor.deep_sleep`, and `sensor.rem_sleep` need a source that records sleep stages, such as an Apple Watch. If your sleep data comes from a source that does not record stages, these sensors report `unavailable`, while `sensor.sleep_duration` still reports the total time asleep.

Apple Watch records sleep stages but not time in bed, so `sensor.in_bed` reports `unavailable` until a source records it. To record it, open the **Health** app, go to **Sleep** > **Options**, and turn on **Track Time in Bed with iPhone**. You can also use a sleep tracking app that records time in bed.

### Vitals sensor list

| Sensor | Unit | Description |
| --------- | ---- | --------- |
| `sensor.body_temperature` | degrees Celsius | The last recorded body temperature. Uses the last 7 days. |
| `sensor.basal_body_temperature` | degrees Celsius | The last recorded basal body temperature, which is your temperature at rest. Uses the last 7 days. |
| `sensor.blood_glucose` | milligrams per deciliter | The last recorded blood glucose reading. Uses the last 24 hours. |
| `sensor.falls` | falls | <span class='beta'>BETA</span> Falls detected since midnight. Requires an Apple Watch with Fall Detection turned on. Requires app version 2026.12.1 or later. |
| `sensor.sleeping_wrist_temperature` | degrees Celsius | <span class='beta'>BETA</span> The last wrist temperature recorded while you slept. Uses the last 2 days. Requires an Apple Watch. Requires app version 2026.12.1 or later. |

## Audio sensors
![Android](/assets/android.svg) <br />
These sensors use the [AudioManager API](https://developer.android.com/reference/kotlin/android/media/AudioManager?hl=en) to retrieve their state. Look at the table below to find out more about each sensor including how often they update.

| Sensor | Attributes | Description |
| --------- | --------- | --------- |
| `audio_mode` | None | The current audio mode of the device can be either: `normal`, `ringing` (identical to [phone sensor](#phone-state-sensor)), `call_redirect`, `communication_redirect`, `in_call`, `in_communication`, `assistant_conversation`, or `unknown`. This sensor will update during the normal interval. |
| `is_headphones` | None | Boolean value if headsets or headphones are plugged in, will update as soon as the device detects the change. |
| `is_mic_muted` | None | Boolean value if the microphone is currently muted, Android 10+ will update as this value changes. |
| `is_music_active` | None | Boolean value if the device is actively playing music, this sensor will update during the normal interval. |
| `is_speakerphone_on` | None | Boolean value if the device speakerphone is enabled, Android 10+ will update as this value changes. |
| `ringer_mode` | None | The ringer mode on the device, possible values are `normal`, `vibrate` or `silent`. This sensor will update as soon as the ringer mode changes.<br />On Android 9 and newer, the ringer mode will always be `silent` when do not disturb is turned on. |
| [`volume_level_*`](#volume-levels) | [See below](#volume-levels) | The current device volume level for the given volume streams. |

### Volume levels

The current device volume level for the given volume streams (`volume_level_*`). These sensors will update during the normal interval, or as soon as a change is detected.

Possible volume streams are:
* `accessibility`
* `alarm`
* `assistant` (Android 17+)
* `call`
* `dtmf`
* `music`
* `notification`
* `ring`
* `system`

Attributes indicate the minimum and maximum value.

| Attribute | Description |
| --------- | --------- |
| `min` | Provides the minimum value of the volume level. Usually this is `0`, but it can also be different based on the Android version and device manufacturer. |
| `max` | Provides the maximum value of the volume level. This value differs between Android versions and device manufacturers. |

## Battery sensors
![iOS](/assets/iOS.svg) <br />
The Battery State sensor (`sensor.battery_state`) provides information on the current status of the device\'s battery. The three possible values are `Charging`, `Not Charging`, or `Full` when the device is 100 % charged. The Battery Level sensor (`sensor.battery_level`) reports the current battery level of the device from 0–100 %. The charge level is reflected in the sensor icon. Additionally there is a "Low Power Mode" attribute that reports `true` or `false` depending on whether your iOS device is in [Low Power Mode](https://support.apple.com/en-us/HT205234) or not.

![Android](/assets/android.svg)<br />
The battery sensors listed below describe the state of the battery for a few different data points. The sensor's icon reflects the charging status, and type of charging being used. The `battery_state`, `charger_type` and `is_charging` sensor will be updated when the device has a charger connected or disconnected. The `battery_health`, `battery_level`, `battery_power` and `battery_temperature` sensors will be updated any time any of the other sensors get an update as well as when the device reports low battery or when it has recovered from the low battery alert. All of these sensors make use of [BatteryManager](https://developer.android.com/reference/android/os/BatteryManager).

| Sensor | Description |
| --------- | --------- |
| `battery_cycle_count` | The number of charge cycles completed by the battery. Requires Android 14 or newer. Note: not all devices will report or update the cycle count. |
| `battery_health` | The health of the battery |
| `battery_level` | The percentage of battery remaining |
| `battery_power` | The current wattage on the device |
| `battery_state` | The state of charging on the device |
| `battery_temperature` | The current battery temperature |
| `charger_type` | The type of charger being used on the device |
| `is_charging` | Whether or not the device is actively charging |
| `remaining_charge_time` | Computed remaining charge time in minutes. Returns `unavailable` if no time can be computed: either there is not enough current data to make a decision or the battery is currently discharging. Returns `0` if calculation is not complete but device is currently charging. Requires Android 9 or newer. |

:::info
The `battery_power` sensor converts the values returned by the device to amperes and volts. However, some devices do not follow Android documentation and may return values in a different unit, which results in the sensor being incorrect. For these devices you may need to adjust the sensor setting for 'Battery current divisor' to properly convert the `current` to amperes or 'Battery voltage divisor' to properly convert the `voltage` to volts.

Common values for the Battery current divisor: 1000000 (default, microamperes), 1000 (milliamperes), 1000000000 (nanoamperes)

Common values for the Battery voltage divisor: 1000 (default, millivolts), 1 (no conversion required, volts)
:::

## Bluetooth sensors
![Android](/assets/android.svg)<br />
This Bluetooth Connection state will be the total number of connected bluetooth devices. The sensor will update as soon as the bluetooth state of the device changes. This sensor makes use of Android's [Bluetooth](https://developer.android.com/reference/android/bluetooth/package-summary?hl=en) package.

| Attribute | Description |
| --------- | --------- |
| `Connected Paired Devices` | The list of paired devices that are currently connected. |
| `Connected Not Paired Devices` | The list of devices that are connected but not paired. |
| `Paired Devices` | The list of devices that are paired. |

There will also be a binary sensor for the `bluetooth_state` that will represent whether or not bluetooth is turned on for the device. This sensor will update anytime the state of bluetooth changes.

![Android](/assets/android.svg)
A BLE Transmitter sensor allows your device to transmit a BLE iBeacon. The iBeacon is capable of being detected by the [iBeacon integration](https://www.home-assistant.io/integrations/ibeacon) if your device sends the device name ([see why here](https://github.com/home-assistant/android/pull/2941#issuecomment-1272379540)). If your device does not send its device name, it can still be detected if you explicitly allow the UUID via the iBeacon integration options. This sensor can also be useful in conjunction with projects like [roomassistant](https://www.room-assistant.io/) and [esp32-mqtt-room ](https://jptrsn.github.io/ESP32-mqtt-room/) to allow room level tracking.  The current transmitting ID (UUID-Major-Minor) is reported as an attribute that can be copied for use with these systems.

:::caution
This sensor can impact battery life, particularly if used wih Transmit Power set to High. The iBeacon is transmitted every second (low latency to save battery, but sufficient for room presence).
:::

Settings are available to change the UUID, Major and Minor masks. These can be used to change the overall identifier, as well as to allow groups, e.g. family phone devices can have particular Major value which can be whitelisted in apps like roomassistant. These settings are validated: UUID should be the [standard format](https://en.wikipedia.org/wiki/Universally_unique_identifier), Major and Minor need to be within 0 and 65535.

There are also settings to alter:
*   the Transmit power (between Ultra Low, Low, Medium and High)
*   the Advertise mode (between Low Power (1Hz), Balanced (3Hz) and Low latency (10Hz))
*   the Measured power at 1 meter (must be a negative number)
*   whether Transmit is only enabled on Home Wifi Network SSIDs 

A Transmit setting toggle will start or stop the BLE transmissions. This setting as well as most of the above settings can be changed via the [notification command](../notifications/commands.md#ble-beacon-transmitter).

![Android](/assets/android.svg) <br />
The Beacon Monitor shows scans for BLE iBeacons. The state of the sensor shows if the app is monitoring or not. All beacons in range and their distance are listed in the attributes. This sensor will update when there is a new distance measurement available.

Settings are available to change scan period and interval which can be useful to preserve battery life. The setting Filter Iterations and Filter RSSI Multiplier can be adjusted to archive more stable measurements. All of these settings will affect the responsiveness of the sensor. A UUID filter is also available, to limit the reported beacons to those matching (or not matching) a list of UUIDs.

A Monitor setting toggle will start or stop the scans - this setting can also be adjusted via the [notification command](../notifications/commands.md#beacon-monitor).

When the app is actively scanning for beacons a notification will be shown to make background scanning more reliable. If you are on Android 8.0+ you are free to minimize and/or turn off the notification channel for the `Beacon Monitor Scanning`.

## Camera motion sensor

![iOS](/assets/iOS.svg)`binary_sensor.camera_motion` reports motion detected by the device's front camera, using a lightweight comparison between consecutive camera images. It is designed for wall-mounted tablets, for example to trigger automations when someone walks up to the device, and works together with the [kiosk mode screensaver](../integrations/ios-kiosk-mode.md#wake-on-camera-motion).

This sensor is disabled by default so the camera never turns on without your explicit choice. When you enable it, iOS asks for camera permission and shows the camera indicator (a green dot) in the status bar while the camera runs. Like all camera use, the sensor only works while the app is open and in the foreground.

You can adjust the detection in the sensor's settings, under **Settings** > **Companion app** > **Sensors** > **Camera Motion**:

- **Frame rate**: How many images per second are analyzed, from 1 to 30 (default 8). Higher frame rates may impact performance and make the device run hotter.
- **Changed area threshold**: How much of the image must change for it to count as motion, from 1% to 100% (default 40%). Lower values make the sensor more sensitive, but also more likely to react to lighting changes, like a TV or a light turning on.
- **Clear delay**: How long without motion before the sensor turns off again, from 2 seconds to 5 minutes (default 15 seconds).

| Attribute | Description |
| --------- | ----------- |
| `Frame Rate` | The configured detection frame rate. |
| `Area Threshold (%)` | The configured changed area threshold. |
| `Clear Delay (s)` | The configured clear delay. |
| `Last Changed Ratio (%)` | How much of the image changed in the last analyzed frame. Useful to tune the threshold. |
| `Last Motion` | When motion was last detected. |

## Camera stream sensor

![iOS](/assets/iOS.svg)`sensor.camera_stream` reports the status of the camera stream: `streaming` while at least one client is watching, `idle` otherwise. The sensor is only available while the camera stream is enabled.

The camera stream turns the device's front camera into a camera you can view in Home Assistant: while it is enabled, the app runs a small MJPEG server on the device. To enable it, turn on the **Camera Stream** sensor in the app, under **Settings** > **Companion app** > **Sensors**. It is disabled by default, so the camera never turns on without your explicit choice. While the stream is enabled, the camera runs continuously (foreground only) and iOS shows the camera indicator (a green dot) in the status bar.

To view the camera in Home Assistant, add the [MJPEG camera integration](https://www.home-assistant.io/integrations/mjpeg/) and use the address from the sensor's `Stream URL` attribute, for example `http://192.168.1.20:8090/camera`. The device and your Home Assistant server must be on the same network, and giving the device a fixed IP address (a DHCP reservation) is recommended.

You can adjust the stream in the sensor's settings, under **Settings** > **Companion app** > **Sensors** > **Camera Stream**:

- **Frame rate**: The stream frame rate, from 1 to 30 (default 15). Higher frame rates may impact performance and make the device run hotter.
- **Stream port**: The port the server listens on (default 8090).
- **Username** and **Password**: Optional credentials. When set, clients must authenticate to view the stream; enter the same credentials in the MJPEG camera integration. When left empty, anyone on your network can view the stream.

| Attribute | Description |
| --------- | ----------- |
| `Stream URL` | The address to use in the MJPEG camera integration. |
| `Port` | The configured port. |
| `Clients` | The number of clients currently watching the stream. |

## Car sensors
![Android](/assets/android.svg)

The sensors listed below describe the state of the car for a few different data points. Currently this is only available for Android Auto. These sensors may not provide data depending on your phone and/or car software. If you see a state of `unknown` check the `status` attribute to see the reason for why it has no data.

:::caution
 Note that you need to start the Home-Assistant app on your Android Auto screen each time that you connect the phone to the car to allow these sensors to work (once started, you can dismiss the app). If the app is not started the state will be `unavailable`.

 To make things easier, you may want to use the [`car_ui` parameter](../android-auto/android-auto.md#notifications) to show a notification on your car when you [connect your phone](./sensors.md#android-auto).
:::

| Sensor | Description |
| --------- | --------- |
| `car_battery` | The percentage of battery remaining |
| `car_charging_status` | The charging status of the car (only for EVs). The state of the charging port is in the attributes  |
| `car_ev_connector` | List of available EV connectors for the car |
| `car_fuel` | The percentage of fuel remaining |
| `car_fuel_type` | List of available fuel types for the car. |
| `car_name` | The name of the car. The manufacturer name and manufactured year are in the attributes |
| `car_odometer` | The value of the car odometer in meters |
| `car_range_remaining` | The range remaining for the car in meters |
| `car_speed` | The speed of the car in meters per second |

## Cellular provider sensor
The cellular provider sensor displays information about the user’s cellular service provider, such as its unique identifier and whether it allows VoIP calls on its network. `sensor.sim_1` corresponds to the physical SIM card installed and `sensor.sim_2` corresponds to the eSIM (this is only shown if the eSIM is enabled).

![Android](/assets/android.svg) Android users will see these sensors update anytime the network has changed, which makes use of [SubscriptionManager](https://developer.android.com/reference/android/telephony/SubscriptionManager?hl=en). These sensors require the [Read Phone State permission](https://developer.android.com/reference/android/Manifest.permission#READ_PHONE_STATE).

| Attribute | Description |
| --------- | --------- |
| `Carrier Name` | The name of the user’s home cellular service provider. |
| `Current Radio Technology` | ![iOS](/assets/iOS.svg) only. |
| `ISO Country Code` | The ISO country code for the user’s cellular service provider. |
| `Mobile Country Code` | The mobile country code (MCC) for the user’s cellular service provider. |
| `Mobile Network Code` | The mobile network code for the user’s cellular service provider. |
| `Carrier ID` |  |
| `Allows VoIP` | Indicates if the carrier allows making VoIP calls on its network. ![iOS](/assets/iOS.svg) |
| `Is Opportunistic` | An opportunistic subscription connects to a network that is limited in functionality and / or coverage. ![Android](/assets/android.svg) |
| `Data Roaming` | Is data roaming enabled for the device. ![Android](/assets/android.svg) |


## Connection type sensor
![iOS](/assets/iOS.svg)<br />
The following connection types are known by the companion app:
*   `Wi-Fi`
*   `Cellular`
*   `No Connection`

A more specific description of the data connection can be found in the `Cellular Technology` attribute of the sensor (which only appears when on cellular). Possible values for this attribute are:

*   `4G`
*   `3G`
*   `2G`
*   `Cellular`
*   `No Connection`

If the connection type is not recognized, either `Unknown` or `Unknown Technology` will be returned.

![Android](/assets/android.svg)<br />
For Android several different types of connection sensors are available and they will update when a network state change has been detected:

| Sensor | Description |
| --------- | --------- |
| `wifi_connection` | The name of the current connected network |
| `bssid` | The mac address of the current connected network |
| `frequency` | The frequency band of the connected network |
| `wifi_ip_address` | The current IP address of the device on the network |
| `link_speed` | The current link speed of the device to the connected network |
| `signal_strength` | The signal strength of the device to the WiFi network |
| `wifi_state` | Whether or not WiFi is turned on for the device |
| `transport_type` | The transport type for the current network connection. An attribute will reflect if the current network is metered. |
| `hotspot_state` | Whether or not the device is currently broadcasting a WiFi hotspot. (Not available on Wear OS) |
| `ip6_addresses` | The ip6_addresses bound to the currently active network |

![Android](/assets/android.svg) The `bssid` sensor offers settings to let you rename the current mac address to help avoid the need for templates and secret usage in automations and the front end. This is generally useful if you have multiple access points and want an easy way to differentiate between them. These settings are turned off by default. These sensors require either [Background Location](https://developer.android.com/reference/android/Manifest.permission#ACCESS_BACKGROUND_LOCATION) or [Fine Location](https://developer.android.com/reference/android/Manifest.permission#ACCESS_FINE_LOCATION) permissions, depending on what version of Android you run.

## Current time zone sensor
![Android](/assets/android.svg)
This sensor will represent the current time zone the device is in. There are also a few attributes to help describe this time zone. Data is provided by the [TimeZone API](https://developer.android.com/reference/java/util/TimeZone.html).

| Attribute | Description |
| --------- | ----------- |
| `in_daylight_time` | If the  time zone is currently observing daylight time. |
| `time_zone_id` | The display name of the time zone. |
| `time_zone_short` | The short name of the time zone. |
| `uses_daylight_time` | If the current time zone observes daylight time. |

## Current version sensor
![Android](/assets/android.svg)
This sensor will represent the current installed version of the Android app.

## Display sensors

### Screen brightness sensor
![Android](/assets/android.svg)<br />
This sensor will report the screen brightness value as its state. An attribute also exists if the screen is currently using automatic brightness mode or not. This sensor makes use of the [Settings.System API](https://developer.android.com/reference/android/provider/Settings.System).

### Screen off timeout sensor
![Android](/assets/android.svg) <br />
This sensor will report the screen off timeout value as its state, in milliseconds. This sensor makes use of the [Settings.System API](https://developer.android.com/reference/android/provider/Settings.System).

### Screen orientation sensor
![Android](/assets/android.svg) <br />
This sensor reports the screen's orientation, when the screen is on and the orientation changes this sensor will update immediately. This sensor uses the [Orientation API](https://developer.android.com/reference/android/content/res/Configuration.html#orientation).

### Screen rotation sensor
![Android](/assets/android.svg) <br />
This sensor reports the degrees of rotation relative to the device's "natural" orientation. This sensor will only update for following rotation angles: `0`, `90`, `180` & `270`. This sensor uses the [Rotation API](https://developer.android.com/reference/android/view/Display.html#getRotation()).


## Do Not Disturb sensor
![Android](/assets/android.svg) 6+ only<br />
This sensor will represent the state of Do Not Disturb (DND) on the device. The functionality of DND depends on the version of Android. Possible state values are `off`, `priority_only`, `total_silence`, `alarms_only`, `unavailable` or `unknown`. Not all states will show up on all versions of Android, for example a Pixel 4 XL will only show `off` or `priority_only`. If you never used DND you may see `unavailable` until you change the setting on your device. This sensor will update as soon as the state of DND changes. This sensor uses the [NotificationManager API](https://developer.android.com/reference/android/app/NotificationManager#getCurrentInterruptionFilter()).


## Dynamic color sensor

![Android](/assets/android.svg) Only available on devices with support for Material 3 Dynamic color.

This sensor uses the [Dynamic Colors API](https://developer.android.com/reference/com/google/android/material/color/DynamicColors).

### Accent color sensor

This sensor's state will be a hexadecimal color value for the accent color used in the current device theme. An attribute also exists for `rgb_color` in case you wanted to use this color in an automation for the [`light.turn_on`](https://www.home-assistant.io/integrations/light/#service-lightturn_on) service call.

### Tonal palette sensor

This sensor's state will be the name of the tonal palette used for generating the current device theme. Expected values are:

- `TONAL_SPOT`
- `VIBRANT`
- `EXPRESSIVE`
- `SPRITZ`
- `MONOCHROMATIC`
- `FRUIT_SALAD`
- `RAINBOW`

## Doze sensor
![Android](/assets/android.svg)<br />
The state will reflect whether or not the device is in doze mode. The state will update immediately upon a state change and data is provided by [PowerManager](https://developer.android.com/reference/android/os/PowerManager.html). There is one attribute `ignoring_battery_optimizations` which will show `true` or `false` if the Companion app is ignoring battery optimizations. If you are curious about how the state actually changes you may test it by following these [outlined steps](https://developer.android.com/training/monitoring-device-state/doze-standby#testing_doze).


## Frontmost app sensor
![macOS](/assets/macOS.svg)<br />
This sensor updates immediately when the frontmost app changes.

| Attribute | Description |
| --------- | --------- |
| `Bundle Identifier` | The bundle identifier of the app. For example, `io.home-assistant.example`. |
| `Is Hidden` | Whether the application is hidden. |
| `Launch Date` | The date (in ISO 8601, RFC 3339 format) the app was launched. For example, `2021-01-06T22:17:30-08:00`. |
| `Owns Menu Bar` | Whether the application "owns" the menu bar. For example, a menu-bar-only app will not change the contents of the menu bar, even when it is frontmost it is not necessarily as primary. |

## Geocoded location sensor
The [geocoded](https://en.wikipedia.org/wiki/Geocoding) location sensor provides a user-friendly description of a users current location coordinates, often containing the name of the place, its address, and other relevant information. This sensor reports many detailed attributes allowing you to create useful [template sensors](https://www.home-assistant.io/components/template/).

Geocoding is handled directly by iOS's [MapKit](https://developer.apple.com/documentation/mapkit) and [Core Location](https://developer.apple.com/documentation/corelocation/converting_between_coordinates_and_user-friendly_place_names) services. In Android geocoding is handled by the internal [Geocoder](https://developer.android.com/reference/android/location/Geocoder).

| Attribute | Description |
| --------- | --------- |
| `Location` | The latitude and longitude coordinates of the placemark. |
| `Name` | The name of the placemark. ![iOS](/assets/iOS.svg)only and ![Android](/assets/android.svg) |
| `Country` | The name of the country associated with the placemark. |
| `ISOCountryCode` | The abbreviated country name. |
| `TimeZone` | The time zone associated with the placemark. ![iOS](/assets/iOS.svg)only |
| `AdministrativeArea` | The state or province associated with the placemark. |
| `SubAdministrativeArea` | Additional administrative area information for the placemark. |
| `PostalCode` | The postal code associated with the placemark. |
| `Locality` | The city associated with the placemark. |
| `SubLocality` | Additional city-level information for the placemark. |
| `Thoroughfare` | The street address associated with the placemark. |
| `SubThoroughfare` | Additional street-level information for the placemark. |
| `AreasOfInterest` | The relevant areas of interest associated with the placemark. ![iOS](/assets/iOS.svg)only |
| `Ocean` | The name of the ocean associated with the placemark. ![iOS](/assets/iOS.svg)only |
| `InlandWater` | The name of the inland water body associated with the placemark. ![iOS](/assets/iOS.svg)only |
| `phone` | The phone number for the placemark, if available. ![Android](/assets/android.svg) |
| `premises` | The premises for the placemark, if available. ![Android](/assets/android.svg) |
| `url` | The URL for the placemark, if available. ![Android](/assets/android.svg) |

![Android](/assets/android.svg) Android users will have a sensor setting for the minimum required accuracy, that defaults to 200m. Users may adjust this to fit their own needs if they find inaccurate reports or not enough reports. This sensor requires either [Background Location](https://developer.android.com/reference/android/Manifest.permission#ACCESS_BACKGROUND_LOCATION) or [Fine Location](https://developer.android.com/reference/android/Manifest.permission#ACCESS_FINE_LOCATION) permissions, depending on what version of Android you run. All attributes will be lowercase and all spaces are replaced with an underscore. The sensor will only send an update if it is accurate and recent. In the `full` flavor, the sensor also updates with location changes if location tracking is enabled. A setting is available to keep the sensor synchronized with location updates. By default, this setting is turned off.

![iOS](/assets/iOS.svg) and ![macOS](/assets/macOS.svg) users will have a sensor setting for whether to use the name of an active Zone if present instead of the geocoded state, defaulting to not using it.

## Health Connect sensors

![Android](/assets/android.svg) 9+ with Play Store version • Android 14+ with all versions

:::note
On Android 13 or older, you need to install and set up the [Health Connect app](https://play.google.com/store/apps/details?id=com.google.android.apps.healthdata) to use these sensors.
:::

These sensors will reflect health and fitness data stored by other apps on your device in [Health Connect](https://health.google/health-connect-android/). Unless otherwise noted, only the last 30 days of data is used.

| Sensor | Unit | Description |
| --------- | ---- | --------- |
| `health_connect_active_calories_burned` | kilocalories | The last estimate for number of active calories burned, excluding basal metabolic rate (BMR). |
| `health_connect_basal_body_temperature` | celsus | The last recorded basal body temperature. |
| `health_connect_basal_metabolic_rate` | kilocalories per day | The last recorded basal metabolic rate. |
| `health_connect_blood_glucose` | milligrams per deciliter | The last recorded blood glucose reading. |
| `health_connect_body_fat` | percent | The last recorded body fat percentage. |
| `health_connect_body_temperature` | celsius | The last recorded body temperature. |
| `health_connect_body_water_mass` | grams | The last recorded body water mass. |
| `health_connect_bone_mass` | grams | The last recorded bone mass. |
| `health_connect_daily_distance` | meters | Total distance traveled since midnight. |
| `health_connect_daily_elevation_gained` | meters | Total elevation gained since midnight. |
| `health_connect_daily_floors` | floors | Total floors climbed since midnight. |
| `health_connect_daily_hydration` | milliliters | Total hydration since midnight. |
| `health_connect_daily_steps` | steps | Total steps taken since midnight. |
| `health_connect_diastolic_blood_pressure` | millimeters of Mercury | The last recorded diastolic blood pressure. |
| `health_connect_heart_rate` | beats per minute | The last recorded heart rate. |
| `health_connect_heart_rate_variability` | milliseconds | The last recorded heart rate variability. |
| `health_connect_height` | meters | The last recorded height. |
| `health_connect_lean_body_mass` | grams | The last recorded lean body mass. |
| `health_connect_oxygen_saturation` | percent | The last recorded oxygen saturation percentage. |
| `health_connect_respiratory_rate` | breaths per minute | The last recorded respiratory rate. |
| `health_connect_resting_heart_rate` | beats per minute | The last recorded resting heart rate. |
| `health_connect_sleep_duration` | minutes | The last recorded sleep duration. |
| `health_connect_sleep_start` | timestamp | The start time of the last recorded sleep session. |
| `health_connect_sleep_end` | timestamp | The end time of the last recorded sleep session. |
| `health_connect_sleep_light_duration` | minutes | The amount of light sleep in the last recorded sleep session. |
| `health_connect_sleep_deep_duration` | minutes | The amount of deep sleep in the last recorded sleep session. |
| `health_connect_sleep_rem_duration` | minutes | The amount of rapid eye movement (REM) sleep in the last recorded sleep session. |
| `health_connect_sleep_awake_duration` | minutes | The amount of awake time in the last recorded sleep session. |
| `health_connect_sleep_awake_in_bed_duration` | minutes | The amount of awake-in-bed time in the last recorded sleep session. |
| `health_connect_sleep_out_of_bed_duration` | minutes | The amount of out-of-bed time in the last recorded sleep session. |
| `health_connect_sleep_unspecified_duration` | minutes | The amount of sleeping time without a more specific sleep stage in the last recorded sleep session. |
| `health_connect_sleep_unknown_duration` | minutes | The amount of time with an unknown sleep stage in the last recorded sleep session. |
| `health_connect_systolic_blood_pressure` | millimeters of Mercury | The last recorded systolic blood pressure. |
| `health_connect_total_calories_burned` | kilocalories | Total amount of calories burned since midnight, including active & basal energy burned (BMR). |
| `health_connect_vo2_max` | milliliters per minute per kilogram | The last recorded VO2 max score. |
| `health_connect_weight` | grams | The last recorded weight. |


The `health_connect_sleep_duration` sensor also provides a sleep stage timeline through the `stageTypes`, `stageStartTimes`, and `stageEndTimes` attributes. These are parallel lists: entries at the same index identify a sleep stage and its corresponding start and end timestamps in ISO 8601 format. The timeline can be used to visualize sleep stages or analyze transitions between stages.

## High accuracy mode
![Android](/assets/android.svg) This sensors state will reflect if the device has [high accuracy mode](location.md#high-accuracy-mode) currently enabled or not. This sensor will update as soon as the state of high accuracy mode changes, the sensor will not appear until high accuracy mode is enabled for the first time.

## High accuracy update interval
![Android](/assets/android.svg) This sensors state will reflect the update interval for the device in seconds for [high accuracy mode](location.md#high-accuracy-mode). This sensor will update as soon as the value changes either manually or by the [notification command](../notifications/commands.md#high-accuracy-mode).

## Hinge sensors
On a foldable device, these sensors report the position of the hinge. On a device that does not fold, they are not available.

![iOS](/assets/iOS.svg)On a folding iPhone, the sensors only update while the app is open.

![Android](/assets/android.svg) <span class="beta">BETA</span> On Android 11 and later, the `sensor.hinge_status` sensor updates as soon as the device is folded or unfolded, even when the app is in the background. It uses the [WindowInfoTracker API](https://developer.android.com/reference/androidx/window/layout/WindowInfoTracker).

The `sensor.hinge_status` sensor reports how far open the system considers the device. Possible states:

- `closed`: the device is folded shut.
- `partially_open`: the device is open, but not as far as it goes.
- `fully_open`: the device is open as far as it goes.
- ![iOS](/assets/iOS.svg)`unknown`: the system cannot tell how far the hinge is open.

![iOS](/assets/iOS.svg)To also know how the device is being held, such as upright like a book or on its side like a laptop, use the [Pose sensor](#pose-sensor).

## Interactive sensor
![Android](/assets/android.svg) This sensors state will reflect if the device is in an interactive state. This is typically when the screen comes on and off but may vary from device to device. This sensor will update as soon state changes are detected, data is provided by [PowerManager](https://developer.android.com/reference/android/os/PowerManager.html).

Using the [History Stats Integration](https://www.home-assistant.io/integrations/history_stats/), it is possible to monitor both the daily screen time `type: time` as well as the amount of times the screen has been turned on that day `type: count`.

## Keyguard sensors
![Android](/assets/android.svg)

These sensors will reflect various states from the [Keyguard Manager](https://developer.android.com/reference/android/app/KeyguardManager). You will be able to determine if the device is actively locked, has a password setup or even if the device requires a password to unlock. These sensors will update with the periodic sensor interval.

## Kiosk sensors
![iOS](/assets/iOS.svg)<br />
[Kiosk mode](../integrations/ios-kiosk-mode.md) adds sensors so automations can react to the state of the kiosk device.

The `binary_sensor.kiosk_mode` sensor reports whether the device is currently acting as a kiosk (`on`) or running the app normally (`off`).

The other kiosk sensors provide details about the device while it is in kiosk mode. When you turn on kiosk mode, the app enables them. When you turn off kiosk mode, the app disables them, because they don't provide reliable data outside kiosk mode. Their entities are then disabled in Home Assistant, instead of showing `unavailable`.

| Sensor | Description |
| ------ | ----------- |
| `sensor.kiosk_brightness` | The current screen brightness, as a percentage. |
| `binary_sensor.kiosk_screensaver` | `on` while the screensaver is visible on screen, `off` when it is not. |
| `sensor.kiosk_volume` | The current device output volume, as a percentage. |

## Last reboot sensor
![Android](/assets/android.svg)<br />
This sensors state will be the date and time of the last reboot from the device in UTC format. The sensor will update during the normal sensor update interval. The state will be `unavailable` if the timestamp cannot be determined. This sensor uses the [SystemClock](https://developer.android.com/reference/android/os/SystemClock?hl=en) and current [System](https://developer.android.com/reference/java/lang/System?hl=en) time to calculate the timestamp. This sensor offers a deadband setting, that defaults to 1 minute, to account for time calculation issues seen over certain carriers.

| Attribute | Description |
| --------- | --------- |
| `Local Time` | The date and time of the last reboot in local time. |
| `Time in Milliseconds` | The time date and time of the last reboot in milliseconds. |


## Last update trigger sensor
![Android](/assets/android.svg)

For Android this sensors state will reflect the [intent](https://developer.android.com/reference/android/content/Intent) of the most recent update sent. Additionally the sensor offers settings to allow the user to receive [app events](../integrations/app-events.md) from other Android apps that broadcast an intent. Users can register for as many intents as they like, an event will be sent to Home Assistant once the intent has been received. Once you save an intent be sure to restart the application to register for the intent.

If you notice an intent you registered for in settings is no longer being triggered by the app then you will need to add categories that the intent is expecting. You can add categories after the intent by editing the setting for the intent and adding a `,` followed by the category. If more than 1 category is required then you will need to add each category followed by a `,` until there are no more categories to add. For example if your intent requires 2 categories the format will be: `intent,category1,category2`. After saving the intent and category make sure to restart the application.

![iOS](/assets/iOS.svg)<br />
This sensor displays exactly what caused the last update of location and sensor data from the device to Home Assistant.

| State | Description |
| --------- | --------- |
| Manual | A manual update is triggered when the user pulls to refresh. |
| Launch | Sensors are updated upon initial app launch. |
| Periodic | Updates periodically according to your settings in [Configuration](https://my.home-assistant.io/redirect/config/) -> Companion App -> Sensors. |
| Significant Location Change | Triggers when there has been a significant change in the device’s location, such as 500 meters or more. See [location](location.md) for additional details. |
| Geographic Region Entered | Triggered when entering any user-specified Home Assistant [zone](https://www.home-assistant.io/components/zone/) (also known as geofencing). |
| Geographic Region Exited | Triggered when exiting any user-specified Home Assistant [zone](https://www.home-assistant.io/components/zone/) (also known as geofencing). |
| Push Notification | [Requesting location updates](../notifications/notification-commands#request-location-updates) via push notification.  |
| Background Fetch | When the app refreshes sensor information in the background. |
| Siri | Location updates triggered via the [Siri Shortcuts](../integrations/siri-shortcuts.md) "Send Location" shortcut. |
| iBeacon Region Entered | Triggered when an iBeacon is seen that corresponds to a known zone. |
| Registration | Triggered once when the app is first connected to your Home Assistant instance. |
| Signaled | Triggered when the app detects a change, such as battery state changes, while running. |

## Last used app sensor
![Android](/assets/android.svg) 6+<br />

The state of the sensor will always be the package name of the last used application to ensure it is always a unique value. The label of the application will be an attribute of the sensor, if it is known. This sensor updates during the normal sensor update interval and makes use of [UsageStatsManager API](https://developer.android.com/reference/android/app/usage/UsageStatsManager).

## Light sensor
![Android](/assets/android.svg)<br />
This sensor will reflect the current level of illuminance the device detects. The sensor updates during the normal sensor update interval or with the other sensor updates and makes use of [Environment Sensors](https://developer.android.com/guide/topics/sensors/sensors_environment).

## Mobile data sensors
![Android](/assets/android.svg)<br />
Several different sensors around the state of mobile data. These sensors make use of [Settings.Global](https://developer.android.com/reference/kotlin/android/provider/Settings.Global?hl=en) and [TelephonyManager](https://developer.android.com/reference/android/telephony/TelephonyManager?hl=en) to get the mobile data states.

| Sensor | Description |
| ------ | ----------- |
| `mobile_data` | Whether or not mobile data is turned on for the device. |
| `mobile_data_roaming` | Whether or not mobile data roaming is turned on for the device. |

## Next alarm sensor
![Android](/assets/android.svg)<br />
This sensors state will be the date and time of the next alarm in UTC format. The sensor will update as soon as the next alarm is scheduled. The state will be `unavailable` when there is no next alarm. This sensor makes use of [AlarmManager](https://developer.android.com/reference/android/app/AlarmManager?hl=en) to get the next scheduled alarm which can be set by any app at any time. This sensor has settings that will let you create an allow list by selecting the packages you want to get alarm events from, just keep in mind the API is only able to get the next scheduled alarm. This setting is turned off by default.

| Attribute | Description |
| --------- | --------- |
| `Local Time` | The date and time of the next alarm in local time. |
| `Package` | The package that scheduled the next alarm. |
| `Time in Milliseconds` | The time date and time of the next alarm in milliseconds. |


## NFC state sensor
![Android](/assets/android.svg)

 This sensors state will reflect if the device has its NFC sensor currently enabled or not. This sensor will update as soon state changes are detected. Data is provided by [NfcAdapter](https://developer.android.com/reference/android/nfc/NfcAdapter).

## Notification sensors
![Android](/assets/android.svg)<br />

Note: Sensors with allow lists will not appear as new entities in Home Assistant until one of the allowed apps receives a new notification.

### Last notification

This sensor will reflect the last notification posted on the device. This sensor requires a special permission that the app will take the user to so they can grant access to notifications. This sensors state will default to the text of the notification or if not available the posting package name. This sensor offers a setting for an Allow List to let the user select which packages they wish to get notification data from, notifications sent by Home Assistant are always ignored. You need to either create an allow list or enable the setting to "Disable Allow List Requirement". Keep in mind without an allow list this sensor has the potential to drain a lot of battery. We highly recommend creating an allow list over disabling this requirement. This can be very useful to integrate any app that sends a notification but does not offer direct integration (ex: food delivery apps or 2FA SMS codes). There are several attributes a user can expect to see, although not all attributes will contain data. This sensor makes use of the [NotificationListenerService API](https://developer.android.com/reference/android/service/notification/NotificationListenerService#onNotificationRemoved(android.service.notification.StatusBarNotification)).  More details on each attribute can be found in the [Notification Extras](https://developer.android.com/reference/android/app/Notification).

### Last removed notification

This sensor is similar to Last Notification except that it will update when a notification has been removed from the device, either by the user or an application. You can expect to see similar attributes for this sensor, some of which are outlined below. This sensor requires the same permission as mentioned up above. This sensor also has an allow list that functions similar to Last Notification.

### Active notification count

This sensor will reflect the total active notifications on the device. This count will include notifications that are persistent and/or silent. At times it may even include the Sensor Worker notification. This sensor will update whenever any of the other sensors have an update. This sensor requires the same permissions as mentioned in Last Notification. There is no allow list for this sensor.<br /><br />


Below you can find some details that can be given with some notifications. These will be provided as attributes unless you disable the corresponding sensor setting.


| Attribute | Description |
| --------- | --------- |
| `android.appInfo` | App Info that contains the package name. |
| `android.infoText` | Text that is informative to the notification. |
| `android.largeIcon` | The large icon of the notification. |
| `android.progress` | The progress of the notification, if it has a progress bar. |
| `android.progressIndeterminate` | Whether or not the progress can be determined. |
| `android.progressMax` | The max position of the progress (ex: 100 for 100%). |
| `android.reduced.images` | If images on the notification were reduced. |
| `android.remoteInputHistory` | The most recent input for the notification. |
| `android.showChronometer` | If the chronometer is shown. |
| `android.showWhen` | If the notification should be shown at a specific time. |
| `android.subText` | The subtitle of the notification. |
| `android.text` | The text of the notification. |
| `android.title` | The title of the notification. |
| `is_clearable` | If the notification can be cleared. |
| `is_ongoing` | If the notification is persistent on the device. |
| `package` | The package that posted the notification. |
| `post_time` | The time the notification was posted on the device. |
| `channel_id` | The ID of the channel the notification posted to. This attribute is only available on Android 8+. |
| `group_id` | The ID of the group the notification posted to. |
| `category` | The category that the notification defined. |


### Media session sensor
![Android](/assets/android.svg)<br />
This sensor requires notification permissions in order to be enabled and send data. The state will be the playback state of the primary media session. If no media sessions are active then the state will be `unavailable`. Attributes will include a total count of active sessions and media data from all active sessions separated by package name. This sensor will update during the normal sensor update interval. To get the most out of this sensor we recommend using [Last Notification](#last-notification) to hook into your media apps to send faster updates. This sensor uses the [MediaController](https://developer.android.com/reference/android/media/session/MediaController) and [MediaSessionManager](https://developer.android.com/reference/android/media/session/MediaSessionManager) APIs to get the data.


## Pedometer sensors
![iOS](/assets/iOS.svg)<br />
The pedometer sensors provide step-counting data from the device\'s built-in motion processor. They keep a tally of your daily on-foot activity, and reset at midnight. These sensors require motion permissions to be enabled.

| Sensor | Description |
| --------- | --------- |
| `sensor.steps` | The number of steps taken by the user. |
| `sensor.distance` | The estimated distance (in meters) traveled by the user. |
| `sensor.average_active_pace` | The average pace of the user, measured in seconds per meter. |
| `sensor.floors_ascended` | The approximate number of floors ascended by walking. |
| `sensor.floors_descended` | The approximate number of floors descended by walking. |

![Android](/assets/android.svg) Android users will only have a `sensor.steps` entity which will represent the total number of steps taken since the last device reboot. A recommended approach to getting your daily step count is to use the [Utility Meter integration](https://www.home-assistant.io/integrations/utility_meter) with `cycle: daily`. This sensor will update during the normal sensor update interval and makes use of the [Motion Sensor](https://developer.android.com/guide/topics/sensors/sensors_motion?hl=en). This sensor requires the [Activity Recognition permission](https://developer.android.com/reference/android/Manifest.permission#ACTIVITY_RECOGNITION).


## Phone sensors

### Data network type sensor
![Android](/assets/android.svg)<br />

The radio technology (network type) provided by the SIM slot for data transmission. Data is provided by [TelephonyManager](https://developer.android.com/reference/android/telephony/TelephonyManager?hl=en).

:::info
Not all 5G networks are created equally, therefore some networks may identify as LTE
:::


### Phone state sensor
![Android](/assets/android.svg)<br />
This sensor will only show up if a user explicitly grants the `Phone` permission for the app in your device\'s `App Info` screen. The only data tracked for this sensor are the following states: `idle`, `ringing`, `offhook`. This sensor will update anytime a phone state change is detected and makes use of [TelephonyManager](https://developer.android.com/reference/android/telephony/TelephonyManager?hl=en). This sensor requires the [Read Phone State permission](https://developer.android.com/reference/android/Manifest.permission#READ_PHONE_STATE).


### Signal strengh sensor
![Android](/assets/android.svg)<br />

A sensor that represents the cellular signal strength in dBm provided by the SIM slot. Attributes will exist for signal quality and also Arbritary Strength Units. Due to power saving this data may not always be current. Data is provided by [TelephonyManager](https://developer.android.com/reference/android/telephony/TelephonyManager?hl=en).


## Pose sensor
![iOS](/assets/iOS.svg)<br />
On a folding iPhone, this sensor reports how the device is being held, worked out from its hinge and orientation. It only updates while the app is open. Possible states:

- `closed`: the device is folded shut.
- `book`: partially open and held upright, like a book.
- `laptop`: partially open on its side, with one half resting flat and the other upright.
- <span class="beta">BETA</span> `tent`: partially open and standing on both edges with the hinge on top, however wide it is open.
- `partially_open`: partially open in any other position.
- <span class="beta">BETA</span> `flat_portrait`: fully open and held upright, with the screen taller than it is wide.
- <span class="beta">BETA</span> `flat_landscape`: fully open and held upright, with the screen wider than it is tall.
- `flat`: fully open and lying face up.
- `flat_face_down`: fully open and lying face down.
- `unknown`: the system cannot tell how far the hinge is open.


## Power save sensor
![Android](/assets/android.svg)<br />
This sensor will show the state of power save mode on the device. Depending on the device this is usually a user configurable option to indicate when the device should enter a special power saving mode. The state will update as soon as a state change is detected and the sensor makes use of [PowerManager](https://developer.android.com/reference/android/os/PowerManager.html).


## Pressure sensor
![Android](/assets/android.svg) ![iOS](/assets/iOS.svg)<br />
This sensor will show the current barometric pressure reading from the device.

![Android](/assets/android.svg) On Android, this sensor will update during the normal sensor update interval and makes use of [Environment Sensors](https://developer.android.com/guide/topics/sensors/sensors_environment).

![iOS](/assets/iOS.svg) On iOS, this sensor reads barometric pressure from the device's built-in barometer using [CMAltimeter](https://developer.apple.com/documentation/coremotion/cmaltimeter). The value is reported in hectopascals (hPa). This sensor requires motion permissions to be enabled.


## Proximity sensor
![Android](/assets/android.svg)<br />
This sensor will show the current proximity reading from the device. This sensor will update during the normal sensor update interval. Not all devices report an actual reading so those devices will show either `near` or `far` depending if the sensors maximum range is `5`. This sensor makes use of [Position Sensors](https://developer.android.com/guide/topics/sensors/sensors_position?hl=en).


## Public IP sensor
![Android](/assets/android.svg)<br />
This sensor uses the [ipify API](https://www.ipify.org/) in order to determine the device\'s public IP address. This sensor will update during the normal sensor update interval.

## Storage sensor
![iOS](/assets/iOS.svg)<br />
This sensor displays information on the device storage. The file sizes reported are in Base-10.

| Attribute | Description |
| --------- | --------- |
| `Available` | The amount of available storage remaining on your device. |
| `Available (Important)` | The volume’s available capacity in bytes for storing important resources. |
| `Available (Opportunistic)` | The volume’s available capacity in bytes for storing nonessential resources. |
| `Total` | The total storage capacity of your device. |

![Android](/assets/android.svg)<br />
For Android the behavior is slightly different due to the differences in the 2 operating systems. The state will be the same as iOS where we show the percentage of free space, the attributes will not be identical. These sensors will update during the normal sensor update interval, calculations are done with the help of [StatFs](https://developer.android.com/reference/android/os/StatFs?hl=en).

`sensor.internal_storage`

| Attribute | Description |
| --------- | --------- |
| `Free internal storage` | The amount of free internal storage space remaining on your device. |
| `Total internal storage` | The total internal storage capacity of your device. |

`sensor.external_storage`

| Attribute | Description |
| --------- | --------- |
| `Free external storage` | The amount of free external storage remaining on your SD card, for devices without a SD card it will reflect `No SD Card`. |
| `Total external storage` | The total external storage of your SD card, for devices without a SD card it will reflect `No SD Card`. |


## Traffic stats sensors
![Android](/assets/android.svg)<br />
These sensors will show the total data transmitted and received by the device. There are both total and mobile sensors to use and the statistics reset on device reboot. These sensors use the [Traffic Stats API](https://developer.android.com/reference/android/net/TrafficStats).


## Work profile sensor
![Android](/assets/android.svg)<br />
This sensor will be `on` if the device's work profile has been enabled, otherwise it will be `off`. This sensor makes use of the [Device Policy Manager API](https://developer.android.com/reference/android/app/admin/DevicePolicyManager).
