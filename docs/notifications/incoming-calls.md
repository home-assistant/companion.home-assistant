---
title: "Incoming calls"
id: "incoming-calls"
---

<span class='beta'>BETA</span> ![iOS](/assets/iOS.svg) iOS only.

On iOS, a notification can ring your phone like a phone call: full screen on the lock screen, with the system Answer and Decline buttons. Use it for a video doorbell, an intercom, or a video call between two homes.

What happens when you answer depends on the notification:

- **With a camera** (`entity_id`): the call carries the camera's sound and picture, like a phone call. You hear it through the earpiece, the speaker, your headphones or your car, and you see the picture on the call screen. If the camera supports two-way audio, it also hears you. This works with any camera that you can already watch live in the app.
- **Without a camera**: answering opens a page of your Home Assistant, such as a dashboard with your intercom or video card, where the conversation happens.

Android does not support incoming calls. On Android, the notification arrives as an ordinary notification.

## Turning it on

Incoming calls are opt-in. In the app, go to **Settings** > **Notifications** and switch on **Ring incoming calls**. The app then asks for access to your microphone, so that a camera with two-way audio can hear you. You can refuse: calls still ring, and you can still hear and see the camera.

When the switch is off, an incoming call arrives as a time-sensitive notification with **Answer** and **Decline** actions. Those actions send the same events as the call screen, so the same automation works either way.

:::info
Incoming calls are not available on devices set to the China region, where Apple does not allow CallKit. They arrive as notifications there.
:::

## Sending a call

```yaml
action: notify.mobile_app_<your_device_id_here>
data:
  title: "Front door"
  message: "incoming_call"
  data:
    tag: "front-door"
    caller: "Front door"
    entity_id: camera.front_door
    video: true
    url: "/lovelace/intercom"
    timeout: 45
    action_data:
      door: front
```

| Key | Required | Description |
|-----|----------|-------------|
| `tag` | yes | Identifies the call. 1 to 64 letters, digits, `-` or `_`. Use the same tag to stop the call. |
| `caller` | no | The name shown on the call screen. Defaults to the name of your Home Assistant server. Line breaks and control characters are removed, and it is cut to 64 characters. |
| `entity_id` | no | A camera, such as `camera.front_door`. When the call is answered, its sound and picture are carried in the call, and `url` is not opened. It must be a camera of the Home Assistant server that sent the call. |
| `video` | no | Shows the call as a video call. Defaults to `true`. |
| `url` | no | The page opened when a call without `entity_id` is answered: a path on your Home Assistant, such as `/lovelace/intercom`, or a full address of your own Home Assistant (its internal, external or Home Assistant Cloud address, same scheme and port). Any other address is ignored and answering just opens the app. Declining never opens it. |
| `timeout` | no | How many seconds the phone rings before the call counts as missed: between 10 and 120. Defaults to 45. |
| `action_data` | no | Sent back with every call event. |

`title`, `actions`, `push` and the other usual notification options still apply to the notification that is shown when the call cannot ring.

## Stopping a call

When the caller hangs up, or someone answered on another device, stop the call with the same tag, from the same Home Assistant server. This stops a call that is ringing, and also ends a call with a camera that you already answered:

```yaml
action: notify.mobile_app_<your_device_id_here>
data:
  message: "clear_notification"
  data:
    tag: "front-door"
```

## Reacting to the answer

A call that rings sends one `mobile_app_notification_action` event:

| `action` | When |
|----------|------|
| `CALL_ANSWER` | The call was answered. |
| `CALL_DECLINE` | The call was declined. |
| `CALL_MISSED` | Nobody answered within `timeout`, or Focus or Do Not Disturb kept the phone from ringing. |
| `CALL_BUSY` | Another call was already ringing on the phone. |
| `CALL_HANGUP` | You hung up a call with a camera, after answering it. |
| `CALL_FAILED` | You answered a call with a camera, but its sound and picture could not be connected, or the connection was lost. |

A call with a camera sends `CALL_ANSWER` when you answer it, then `CALL_HANGUP` or `CALL_FAILED` when it ends on the phone. A call without a camera sends no event after `CALL_ANSWER`: the page that opens handles the rest of the conversation.

Stopping a call with `clear_notification` sends no event. A call shown as a notification sends `CALL_ANSWER` or `CALL_DECLINE` when you choose one of its actions, but no `CALL_MISSED`: the app can't tell that a notification was ignored.

The event's `action_data` holds your own `action_data` together with the call's fields (`tag`, and `caller`, `entity_id`, `video`, `url` and `timeout` when you set them), so one automation can tell calls apart:

```yaml
triggers:
  - trigger: event
    event_type: mobile_app_notification_action
    event_data:
      action: CALL_ANSWER
conditions:
  - condition: template
    value_template: "{{ trigger.event.data.action_data.tag == 'front-door' }}"
actions:
  - action: notify.mobile_app_<other_device_id_here>
    data:
      message: "clear_notification"
      data:
        tag: "front-door"
```

## When the phone rings

| Situation | What you get |
|-----------|--------------|
| The app is open | The call screen |
| The phone is on a Wi-Fi network where [local push](/docs/notifications/notification-local) is active | The call screen, on the lock screen too |
| Anywhere else | A time-sensitive notification with **Answer** and **Decline** |

If the call has a camera, choosing **Answer** on the notification opens the call screen with the camera's sound and picture.

To keep things in check, the same tag rings only once every 10 minutes and at most 3 calls ring per minute. Further calls arrive as notifications. Calls are never answered automatically and are not added to the Phone app's call history.

## Talking to a camera

For the camera to hear you, two things are needed:

- The camera, or its integration, must support two-way audio.
- In Home Assistant, the two-way audio preview must be turned on. Go to **Settings** > **System** > **Labs** and turn on **Two-way audio**.

Without them, the call still connects, but only one way: you can hear and see the camera, and the camera cannot hear you.

Some cameras, such as some intercoms, have no picture or sound until someone rings them. Their calls show no picture in the notification, and the call may stay silent if the camera is not streaming.
