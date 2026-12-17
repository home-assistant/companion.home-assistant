---
title: "Overview"
id: "wear-os"
---

![Android](/assets/android.svg) 8+ only

You can access Home Assistant directly from your Wear OS watch, even when not connected to your phone using a WiFi or cellular connection on the watch.

The app does not support all Home Assistant features. Keep an eye out on this page as the app is enhanced with new features! Take a look at the [Sensors!](sensors.md)

## Prerequisites

To set up Home Assistant on a watch, you need a paired Android phone with the Home Assistant app installed to login. After logging in, the phone app is no longer used.

## Home Screen

The following list of domains are currently supported to toggle/execute once you log in and select them:

* `button`
* `cover`
* `fan`
* `input_boolean`
* `input_button`
* `light`
* `lock`
* `scene`
* `script`
* `switch`

### Favorites

Users can go to Settings in the Wear OS app and set favorite entities which will appear at the top of the list. These entities will be present before the rest of the entities are loaded so that they can be executed immediately upon launching the app. If you delete an entity from your Home Assistant instance there is also a setting option to clear the favorites to remove the stale entity.

The favorites can also be managed from the phone app by going to App Configuration > Wear OS app > Manage Favorites. The phone app also allows you to drag and drop the entities to change the order in which they appear on the home screen.

If you only wish to display the favorite entities and nothing else from the Wear OS app you can do so by opening the app and navigating to Settings then selecting "Only Show Favorites" option. This will hide the areas and domains so you only see the favorites.

### Areas

If any devices or entities have been added to areas in Home Assistant, these areas will be shown in the Wear OS app below the favorites. Tapping on an area will show all primary entities in that area. Any domains with primary entities not added to an area will be shown near the bottom of the list as 'More entities'. Configuration and diagnostic entities and hidden entities are only shown in 'All entities', at the bottom of the list.

### More details

Long pressing any entity opens the more details screen. This screen contains more information on the state and when the entity was last updated. The following options are given on the details screen, depending on what is supported for the entity:

- `fan`: Speed control
- `light`: Brightness control and Color temperature control

### Settings

The settings screen can be found at the bottom of the home screen. This is where you will be able to add favorites on the watch as well as configuring tiles. You will also find options to enable haptic feedback and/or a toast confirmation to know when you selected an entity. These settings will reflect on the home screen and the shortcuts tile.

## Tiles

* The Shortcuts tile shows up to 7 shortcuts (<span class='beta'>BETA</span>: up to 14), which can be chosen from the settings section in the Wear OS app. You will be able to select the same set of entities you can access from the home screen.  Starting from Wear OS 3, any number of separately configurable tiles can be added, only limited by Wear OS's limit for the total number of tiles.
* The Template tile shows a rendered template. The template can only be set from the Android companion app. Note: it is not possible to scroll in a tile, the template should fit on the watch screen.
* The Camera tile shows a snapshot of the selected camera.
* The Assist tile allows you to quickly [open Assist on your watch](https://www.home-assistant.io/voice_control/android/#assist-on-wear-os).
* The Thermostat tile allows you to view and adjust the temperature and HVAC mode of a climate entity, depending on its capabilities.
 
:::note About tile refreshes
Wear OS limits how frequently apps can update tiles and how interactive they can be. For the camera, template and thermostat tiles you can choose a refresh interval which indicates to the system how often the tile should be refreshed.

 - Manual (only updates when you tap the refresh button)
 - In view (only updates when you scroll a tile into view, not supported on Wear OS 6 or newer)
 - Every x minutes/hours (updates the tile in the background, even when not viewed)

For intervals other than 'Manual', the system does not guarantee updates: if the tiles are not placed at the start or end of the tiles list, they will most likely update less frequently. You may see an old version of a tile for 1-2 seconds while it updates.

The options for updating every x minutes/hours still update the tile when viewed. For example: choosing an update interval of 1 hour will indicate to the system that the tile should be updated when viewed, and every hour in the background since it was last viewed.
:::

### Styling the template tile

You may use HTML to format the text displayed. The following tags are currently supported:

* Adding a new line: `<br>`
* Changing the text style: `<b>bold</b>`, `<i>italic</i>` or `<u>underline</u>`
* Changing the text size: `<big>large</big>` or `<small>tiny</small>`
* Changing the color: `<font color='#03a9f4'>colored text</font>`
* Using headers: `<h1>title</h1>`, `<h2>subtitle</h2>`, etc.

### Thermostat tile

The Thermostat tile displays the current temperature of a selected climate entity and, when available, its HVAC activity and target temperature. The controls depend on the capabilities of the selected entity.

<span class='beta'>BETA</span> The enhanced thermostat controls described below are available in beta.

#### Refreshing the tile

The current temperature, surrounded by circular arrows, also serves as a refresh button. Tap it to request an update from Home Assistant. Wear OS limits how frequently tiles can refresh, so displayed values may temporarily differ from the current state in Home Assistant. When adjusting a target temperature, the tile obtains the current entity state and can use the result of a recent adjustment for subsequent taps while the thermostat reports the new value. For more information about automatic refresh intervals and platform limitations, see the "About tile refreshes" note above.

#### Adjusting the temperature

Use the minus and plus buttons to decrease or increase the target temperature by the configured temperature step. The tile uses the temperature step reported by the climate entity when available.

<img src="/assets/wear-os/thermostat/power-hidden-heat.png" alt="Heat mode with idle HVAC activity" width="200" /> <img src="/assets/wear-os/thermostat/power-hidden-cool.png" alt="Cool mode with idle HVAC activity" width="200" /> <img src="/assets/wear-os/thermostat/power-hidden-off.png" alt="Off mode" width="200" />

*Heat, Cool and Off modes, from left to right, on a physical watch.*

In Heat/Cool mode, if the entity supports a target temperature range, the heating and cooling targets are displayed separately. Tap either target to toggle its selection. The selected targets are highlighted with colored outlines. The selected targets determine which temperatures the minus and plus buttons adjust:

- Heating selected: adjust only the lower (heating) target.
- Cooling selected: adjust only the upper (cooling) target.
- Both or neither selected: move the entire temperature range while preserving the difference between the two targets.

Range adjustments respect the temperature limits reported by the entity and prevent the heating and cooling targets from crossing.

<img src="/assets/wear-os/thermostat/power-hidden-heat-cool-neither.png" alt="Heat/Cool thermostat tile with neither temperature target selected" width="220" /> <img src="/assets/wear-os/thermostat/power-hidden-heat-cool-heat.png" alt="Heat/Cool thermostat tile with only the heating target selected" width="220" />

*Neither target selected (left) and only the heating target selected (right).*

<img src="/assets/wear-os/thermostat/power-hidden-heat-cool-cool.png" alt="Heat/Cool with only the cooling target selected" width="220" /> <img src="/assets/wear-os/thermostat/power-hidden-heat-cool-both.png" alt="Heat/Cool with both targets selected" width="220" />

*Only the cooling target selected (left) and both targets selected (right).*

#### Changing the HVAC mode

Tap the mode button to open the HVAC mode menu when the selected entity supports multiple modes. Select the desired mode or use Back to return without changing it. If there are more than four modes, use the arrow buttons to navigate between pages. The current mode is highlighted with an outline.

Only modes reported by the climate entity are offered. These can include Heat, Cool, Heat/Cool, Off, Auto, Dry and Fan Only. The availability of a mode depends on the climate entity, not the size of the watch. The tile may display Pending while it waits for the requested mode to be reported by Home Assistant; temperature adjustments are disabled during this transition.

<img src="/assets/wear-os/thermostat/thermostat-hvac-mode-picker.png" alt="HVAC mode menu on a physical watch showing four supported modes" width="220" />

*HVAC mode menu on a physical watch with four supported modes.*

<img src="/assets/wear-os/thermostat/thermostat-small-mode-menu-page1.png" alt="First HVAC mode menu page with Heat, Cool, Heat/Cool and Off" width="220" /> <img src="/assets/wear-os/thermostat/thermostat-small-mode-menu-page2.png" alt="Second HVAC mode menu page with Auto, Dry and Fan Only" width="220" />

*Example of all seven HVAC modes on a small round display using simulated thermostat data. Heat/Cool is selected in the first example and Auto in the second. Your thermostat may support fewer modes.*

#### Power control and small displays

The separate power button can be shown or hidden in the tile settings. When shown, it provides a shortcut to turn the climate entity on or off. Hiding it does not remove Off from the HVAC mode menu if the entity supports that mode.

On displays where the smaller screen dimension is 192 dp or less, the thermostat name is automatically hidden to leave space for the controls. On larger displays, the tile follows the configured name visibility setting.

<img src="/assets/wear-os/thermostat/thermostat-small-heat-cool-power-visible.png" alt="Small thermostat tile with power button visible and entity name hidden" width="220" /> <img src="/assets/wear-os/thermostat/thermostat-small-heat-cool-power-hidden.png" alt="Small thermostat tile with power button and entity name hidden" width="220" />

*Small round display (192 dp), with the optional power button shown (left) and hidden (right), using simulated thermostat data.*

The selection borders are also visible on small displays.

<img src="/assets/wear-os/thermostat/thermostat-small-heat-cool-heat-selected.png" alt="Small thermostat tile with only the heating target selected" width="220" /> <img src="/assets/wear-os/thermostat/thermostat-small-heat-cool-cool-selected.png" alt="Small thermostat tile with only the cooling target selected" width="220" /> <img src="/assets/wear-os/thermostat/thermostat-small-heat-cool-both-selected.png" alt="Small thermostat tile with both targets selected" width="220" />

*Heating, cooling and both targets selected, from left to right, on a simulated small round display.*

## Complications

* An entity state complication can be displayed on your watchface. The complication will display the current state of the selected entity and optionally the name and unit of the measurement. Depending on the watchface, the complication may also show the entity name and icon, and supports 'short text' and 'long text' complication types.

  When you add an entity to a watchface, you can select the entity to display. This only works when editing the watchface on the watch, not in the watch app on the phone. To change the selected entity, just change the complication and select the entity state complication again. The complications are updated automatically whenever the screen is turned on and roughly every 15 minutes. You can force a complication to update by tapping it on the watchface.

  Tip: use a [template sensor](https://www.home-assistant.io/integrations/template/#state-based-template-binary-sensors-buttons-numbers-selects-and-sensors) for full flexibility.

* An Assist complication can be used to quickly interact with the Assist feature directly from the watchface.

## Notifications


Wear OS devices will relay [notifications](../notifications/basic.md) from any app on the connected device by default, meaning the notification needs to be sent to the connected device first before it reaches the wearable. The Wear OS app allows for notifications to be sent directly to the watch itself, skipping the connected device. Not all notification features supported by the connected device will be supported by the Wear OS app due to platform limitations.

Currently only the following parameters are supported.

*  [`channel`](../notifications/basic.md#notification-channels)
*  `message`
*  [`notification_icon`](../notifications/basic.md#notification-status-bar-icon) (Not all devices will show the icon)
*  [`tag`](../notifications/basic.md#replacing) (Support limited to replacing a notification only)
*  `title`
*  [`vibrationPattern`](../notifications/basic.md#notification-vibration-pattern) (May need to set the vibration if your device does not vibrate by default, the pattern may not be respected based on the device)

Example:

```yaml
automation:
  - alias: 'Send Wearable Notification'
    trigger:
      ...
    action:
      - action: notify.mobile_app_<your_device_id_here>
        data:
          message: "Notification message"
          title: "Notification title"
          data:
            notification_icon: "mdi:fire"
            tag: "notification"
```

:::info
To speed up delivery of notifications you may need to use the first critical notification format listed in the [docs](../notifications/critical.md#android). Alarm stream notifications are currently not supported in Wear OS.
:::

### Notification Commands

The Wear OS app has basic support for [notification commands](../notifications/commands.md). Unfortunately not all commands will be able to be supported in the app. The below list of commands are currently supported:

*  [BLE Transmitter](../notifications/commands.md#ble-beacon-transmitter)
*  [Beacon Monitor](../notifications/commands.md#beacon-monitor)
*  [Clearing notifications](../notifications/basic.md#clearing)
*  [Stop TTS](../notifications/commands.md#stop-tts)
*  [Update Sensors](../notifications/commands.md#update-sensors)

### Notification Cleared

The Wear OS app also has support for [Notification Cleared](../notifications/notification-cleared/) events. An event will be sent from the companion app when the notification is cleared.

### Text To Speech Notifications

The Wear OS app also has support for [Text To Speech notifications](../notifications/basic.md#text-to-speech-notifications). Please refer to the link above for the format to use as well as considerations on its usage.
