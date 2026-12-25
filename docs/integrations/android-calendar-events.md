---
title: "Android calendar events"
id: 'android-calendar-events'
---

![Android](/assets/android.svg)

<span class='beta'>BETA</span> This feature is currently in beta and available only in the beta version of the Android app.

Many apps, such as email apps, browsers, and ticketing apps, offer an **Add to calendar** button for events. The Home Assistant app can receive these events and add them to a calendar in Home Assistant, instead of a calendar on your phone. Before the event is added, you can review it, change it, and choose which calendar receives it.

## Prerequisites

- At least one calendar in Home Assistant that you can add events to. If you don't have one, add the [Local Calendar](https://www.home-assistant.io/integrations/local_calendar/) integration. For more information about calendars, see [Calendar](https://www.home-assistant.io/integrations/calendar/) in the Home Assistant documentation.

## Enabling calendar events

The app doesn't receive calendar events until you enable the feature.

1. Open the Home Assistant app.
2. Go to [**Settings** > **Companion app**](https://my.home-assistant.io/redirect/companion_app/).
3. Scroll down to **Calendar**.
4. Enable **Add events to Home Assistant calendars**.

To stop receiving calendar events, disable **Add events to Home Assistant calendars**.

## Adding an event to a Home Assistant calendar

1. In another app, select its **Add to calendar** option for an event.
2. If Android asks which app to use, select **Home Assistant**.
3. Review the event. The details from the other app are already filled in.
4. If you have more than one server, select the server in **Select server**.
5. In **Calendar**, select the calendar to add the event to. The list only shows calendars that you can add events to.
6. Change the **Title**, **All day**, **Starts**, **Ends**, **Location**, or **Description** if needed.
7. Select **Add event**.

    <img alt="Screenshot of the Add calendar event screen in the Android app, showing the server, calendar, and event details" src="/assets/android/calendar_add_event.png" width='400'/>

:::note
If the event repeats, only its first occurrence is added to the calendar.
:::
