---
title: "iOS native audio playback"
id: 'ios-native-audio'
---

![iOS](/assets/iOS.svg)

Audio started in a Home Assistant webpage can stop responding when iOS suspends the WebView or interrupts playback, for example during a phone or FaceTime call. Native audio playback uses the Companion app's iOS audio player instead of relying on the webpage to remain active. This also lets Home Assistant control the iPhone or iPad as a media player.

Using native audio reduces playback's dependence on the webpage remaining active. iOS can still pause audio during an interruption, and playback is not guaranteed to resume every time.

## Requirements

- An iPhone or iPad running a compatible version of the Home Assistant Companion app.
- Compatible versions of Home Assistant Core and the frontend.

The native audio playback options described here are currently available only on iOS.

## Setup

1. Open the Home Assistant app.
2. Go to **Settings** > **Companion app** > **General**.
3. Turn on **Prefer Native Player** to use the iOS audio player for media played from the Home Assistant page.
4. To control the iPhone or iPad from Home Assistant, also turn on **Allow Home Assistant Playback Control**.

Both settings are off by default. **Prefer Native Player** controls local playback from the app. **Allow Home Assistant Playback Control** lets Home Assistant send playback commands to the device.

## Play media on this device

In the Home Assistant media browser, select **This device** to play audio through the iPhone or iPad's native audio player. The media browser can browse and search Home Assistant media sources; it does not browse music stored on the device.

## Control the device from Home Assistant

When **Allow Home Assistant Playback Control** is enabled and the Companion app is connected, Home Assistant adds a `media_player` entity to the mobile app device. Use that entity to play audio from Home Assistant media sources or audio URLs, and to control playback with play, pause, stop, next, previous, seek, and volume actions.

Home Assistant cannot wake the Companion app if iOS has suspended or terminated it, or if the device is offline. Local playback and remote control have separate requirements: native playback can continue in the background, but Home Assistant commands require an active connection.

## Media compatibility

- Home Assistant media sources and direct HTTP(S) audio URLs are supported. Public HLS streams are supported when compatible with iOS.
- The native player does not browse music stored locally on the iPhone or iPad.
- Some authenticated audio is supported when the app can use the current Home Assistant connection or the matching webpage session. Authenticated progressive streams must provide a known length and support HTTP byte ranges.
- Protected HLS streams, authenticated redirects, and protected streams without a known length or byte-range support are not supported. The app does not automatically transfer credentials across origins, custom request headers, or authentication and trust decisions that only work inside WebKit.
- Media that cannot be played natively reports an error; playback does not silently fall back to the webpage player.
