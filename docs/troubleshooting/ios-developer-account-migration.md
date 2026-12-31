---
title: Moving to the new Home Assistant app
id: 'ios-developer-account-migration'
---

The Home Assistant ![iOS](/assets/iOS.svg) app is moving from the Nabu Casa Apple Developer account to the Open Home Foundation Apple Developer account. Apple does not allow this app to be transferred between accounts, so the move happens through a new listing on the App Store. The app itself does not change: it is the same Home Assistant Companion app, published by the Open Home Foundation.

This page explains what the move means for you, how to transfer your setup from the app you have today to the new one, and what to do if something does not go as planned.

:::info
Throughout this page, _your old app_ is the Home Assistant app installed from the old listing, and _the new app_ is the one published by the Open Home Foundation. Both can be installed on the same device at the same time, which is what makes the transfer possible. To tell them apart, look at the icon: the latest version of your old app has a light gray one, unless you picked another icon in its settings.
:::

## Why the app is moving

Home Assistant is a project of the [Open Home Foundation](https://www.openhomefoundation.org), and the apps should be published by the foundation too. Apple only allows an app to change hands between developer accounts in limited cases, and the Home Assistant app does not qualify. The only way to move is to publish the app again under the foundation's account, which gives it a new identity on the App Store.

Because iOS keeps every app's data private to that app, the new app cannot simply read what your old app stored. That is why your old app includes a built-in transfer: it packages your servers, sign-ins, and settings and hands them to the new app on the same device. Nothing is uploaded anywhere, and no server, cloud service, or third party is involved.

## What happens if you do nothing

Your old app will stop working. The date is not set yet, and we will announce it well in advance on our social channels and in this documentation. Until then the old app keeps running, but it no longer receives updates: new features and fixes only ship in the new app. Transfer as soon as the new app is available to you, while both apps are still installed and the transfer can carry everything over for you.

## Before you start

A little preparation makes the transfer quick and uneventful:

1. **Update your old app** to the latest version from the App Store. Older versions do not include the transfer and show nothing about it.
2. **Install the new app** from the App Store. Your old app offers the download when you start the transfer, or you can search the App Store for _Home Assistant_ by _Open Home Foundation_ beforehand.
3. **Do not delete your old app yet.** The transfer needs both apps on the device. You delete the old one at the very end.
4. **Keep your sign-in details within reach** as a safety net. The transfer carries your sign-ins over, but if you ever need to set a server up again, you will want the username and password for each server. If an installer set up Home Assistant for you, ask them for those details now rather than later.
5. **Stay at the device while it runs.** The system asks two or three questions during the transfer, and the two apps switch back and forth on screen, on iPhone and iPad as well as on the Mac.

:::tip
If you use the app on more than one device, the transfer is per device. Repeat it on each iPhone, iPad, and Mac.
:::

## What moves over, and what does not

The transfer brings over everything that lives inside the app:

- **Servers and sign-ins**: every Home Assistant server you added, including remote and internal addresses, and you stay signed in to each of them. Client certificates used for mutual TLS come along too.
- **App settings**: privacy, location, appearance, gestures, and the other choices under **Settings**.
- **Watch, CarPlay, and widget choices**: which entities and actions your Apple Watch, CarPlay, and widgets show.
- **NFC tags and quick actions**: approved tags and icon quick actions.

Some things live outside the app, in iOS, and iOS treats the new app as a brand new app. These you set up again by hand, and the new app reminds you of each one when the transfer completes:

- **Permissions**: location, notifications, camera, and the other permissions you granted. The new app asks for exactly the ones your old app held.
- **Widgets**: the system removes widgets when their app is deleted, so add them again to your Home Screen, or on the Mac to the desktop and Notification Center. What they show is the same as before.
- **Apple Watch app**: install the new app on your watch, sign in there, and add its complications to your watch faces again. The watch has its own sign-in, separate from your iPhone's, so it does not come with the transfer. Your complication choices do.
- **Siri and Shortcuts**: recreate any Shortcuts that used your old app, and pick the new app in the Shortcuts app if you had actions pointing at the old one.

<img alt="The What moves over screen listing what comes with you and what you'll set up again in the new app" src="/assets/ios/app-transfer/what-moves-over.png" height="500"/>

## Transferring your setup

There are two ways to start, and both end in the same place. Pick whichever app you have open.

### Starting from your old app

This is the path most people take: your old app announces the move the first time you open it after updating.

<img alt="The announcement that the Home Assistant Companion app has moved, with a Transfer button" src="/assets/ios/app-transfer/announcement.png" height="500"/>

1. Open your old Home Assistant app. On first launch after the update it shows **The Home Assistant Companion app has moved**, with what this means for you. If you dismissed it earlier, open **Settings** and select **Transfer to the new app**.
2. Select **Transfer**.
3. If the new app is not installed yet, the app shows **Get the new app first** with a **Get the new app** button that opens the App Store. Install it, then come back; the transfer continues on its own as soon as the new app is on the device.

   <img alt="The Get the new app first screen" src="/assets/ios/app-transfer/get-new-app.png" height="500"/>

4. Review **Transfer your setup**, then select **Transfer**. A short notice explains that iOS will ask you to allow a paste. Select **Continue**.
5. Your old app prepares your setup. This takes a few seconds and shows a progress ring.

   <img alt="The progress screen in the old app" src="/assets/ios/app-transfer/packaging.png" height="500"/>

6. iOS asks **Open in "Home Assistant"?** the first time one app opens the other. Select **Open**.
7. The new app opens and iOS asks whether it may paste from your old app. Select **Allow Paste**. This is the handover itself; without it nothing is transferred. See [Why iOS asks about pasting](#why-ios-asks-about-pasting) below.
8. The new app receives and applies your setup, signs in to your servers, and shows **Transfer complete**.

   <img alt="The Transfer complete screen listing the next steps" src="/assets/ios/app-transfer/transfer-complete.png" height="500"/>

Continue with [After the transfer](#after-the-transfer).

<details>
<summary>The whole path at a glance</summary>

<img alt="Flow chart of the transfer started from the old app, with the iOS prompts at each app switch" src="/assets/ios/app-transfer/flow-from-existing-app.png"/>

</details>

### Starting from the new app

If you installed the new app first and opened it, its welcome screen notices your old app and offers the transfer.

<img alt="The welcome screen of the new app with the Transfer your setup notice" src="/assets/ios/app-transfer/welcome-notice.png" height="500"/>

1. On the welcome screen, select **Start my transfer** under **Transfer your setup**. If you already dismissed it, the notice appears again each time you return to the welcome screen while your old app is installed.
2. Review what comes with you and what you'll set up again on the **Transfer your setup** screen, then select **Start transfer**. The same notice about allowing a paste appears; select **Continue**.

   <img alt="The Transfer your setup screen in the new app" src="/assets/ios/app-transfer/transfer-your-setup.png" height="500"/>

3. The new app asks iOS to open your old app. If your old app does not come to the front, select **Open again** on the **Continue in your old app** screen.

   <img alt="The Continue in your old app screen in the new app" src="/assets/ios/app-transfer/continue-in-your-old-app.png" height="500"/>

4. In your old app, review **What moves over** and select **Transfer**, then **Continue** on the paste notice. If you changed your mind, **Do it later** returns you to the new app, which reports that your old app cancelled the transfer; nothing has changed in either app.
5. Your old app prepares your setup and hands over to the new app. Select **Open** when iOS asks, and **Allow Paste** when the new app opens.
6. The new app shows **Transfer complete**.

<details>
<summary>The whole path at a glance</summary>

<img alt="Flow chart of the transfer started from the new app, with the iOS prompts at each app switch" src="/assets/ios/app-transfer/flow-from-new-app.png"/>

</details>

### Why iOS asks about pasting

Apps from different developer accounts cannot share files, keychains, or settings on iOS or macOS. The one channel they do share is the pasteboard, so your old app places an encrypted copy of your setup on the pasteboard for a moment, and the new app reads it. The encryption key never touches the pasteboard: it travels in the link that opens the new app, so nothing else on the device can read the contents.

iOS protects the pasteboard by asking before an app reads what another app placed there. That is the **would like to paste from** prompt you see once. Choosing **Don't Allow Paste** cancels the handover; the new app then reports that nothing was received, and you can try again.

The copy on the pasteboard is removed as soon as the new app has read it, and it expires on its own after a minute if the handover is interrupted.

## After the transfer

The **Transfer complete** screen confirms how many servers came over and lists your **Next steps**:

1. Work through **Next steps**: add your widgets again, install the Apple Watch app and sign in on it, and recreate Shortcuts.
2. Select **Continue**. If your old app held permissions the new app has not been granted yet, the **Choose permissions again** screen lists exactly those. Select **Allow all** to answer the iOS prompts one after another, or allow them one at a time. Anything you decline here can be changed later in the iOS **Settings** app.

   <img alt="The Choose permissions again screen listing location and notifications" src="/assets/ios/app-transfer/permissions.png" height="500"/>

3. Once everything works in the new app, you can delete your old app from your device. On iPhone and iPad, touch and hold its icon, select **Remove App**, and then **Delete App**. On the Mac, delete it from the Applications folder. There is no rush: your old app no longer connects to your servers, but it keeps its copy of your setup until you delete it.

:::note
Push notifications follow you automatically. Home Assistant sees one device, not two: your old app hands its registration to the new app, stops listening for notifications itself, and the new app registers its own notification token the first time it connects to each server. If a server is offline during the transfer, its notifications resume the next time the new app reaches it.
:::

## What your old app looks like afterwards

Once it has handed over, your old app stays on a **Transfer sent** screen and no longer connects to any server. From there you can open the new app, or select **Transfer again** if the new app did not receive everything. If you delete your old app and install it again later, it returns to this screen. An old app that has nothing set up shows **The Home Assistant Companion app has a new home** instead and only offers to get the new app: it cannot add servers any more.

<img alt="The Transfer sent screen in the old app" src="/assets/ios/app-transfer/transfer-sent.png" height="500"/>
<img alt="The old app with no servers, pointing to the new app" src="/assets/ios/app-transfer/no-servers.png" height="500"/>

## If something goes wrong

The transfer is designed so that a failed attempt never costs you anything: your old app keeps your setup until the new app has it, and you can try as many times as you like.

### The transfer did not complete

The new app shows **The transfer did not complete**. The most common reasons are that you declined **Allow Paste** or that the handover was interrupted (for example, the new app was not opened within a minute). It also happens when you select **Do it later** in your old app, or when your old app is out of date.

1. Make sure your old app is updated to its latest version.
2. Select **Try again** in the new app. It asks your old app to send your setup once more.
3. Select **Transfer** in your old app.
4. When the new app opens again, select **Allow Paste** if iOS asks.

If you also declined the paste permission permanently, iOS stops asking. Open the iOS **Settings** app, select **Home Assistant**, and set **Paste from Other Apps** to **Ask** or **Allow**, then select **Try again**.

<img alt="The transfer did not complete screen with Try again and Set up manually" src="/assets/ios/app-transfer/transfer-failed.png" height="500"/>

### Your old app could not be opened, or did not open

The new app cannot reach your old app. Make sure the old app is installed and updated, then select **Open again**. If iOS shows an **Open in** prompt, select **Open**.

### Your setup did not transfer {#the-new-app-could-not-receive-the-transfer}

Your old app shows **Your setup did not transfer**. It could not open the new app, or could not hand over your setup. Nothing has been transferred, and your old app still holds everything.

Select **Try again**, and select **Open** if iOS shows an **Open in** prompt. **Do it later** leaves the transfer for another time and your old app continues to work normally.

<img alt="The old app reporting that your setup did not transfer" src="/assets/ios/app-transfer/could-not-receive.png" height="500"/>

If it fails a second time, your old app shows **Your setup did not transfer again** with the steps to try:

1. Make sure the new app is installed and up to date. If it is missing, install it from the App Store.
2. Restart your device, then open your old app again.
3. Select **Try again**, or **Transfer** if you restarted your device. Select **Open** if iOS asks to open the new app.

If it still fails, see [Need help?](#need-help).

<img alt="The old app listing the steps to try after the transfer failed again" src="/assets/ios/app-transfer/could-not-receive-again.png" height="500"/>

### The new app is missing a server or a setting

Open your old app, which is still on its **Transfer sent** screen, and select **Transfer again**. Confirm the dialog: the new app drops what it received the first time and your old app sends everything again. This is safe to repeat.

### The new app was already set up before the transfer

If you set the new app up by hand first, or ran the transfer on it before, it asks **Replace this app's setup?** before touching anything. **Transfer and replace** discards what the new app holds and brings over your old app's setup. **Keep this app's setup** cancels the transfer and sends your old app back to normal operation.

<img alt="The Replace this app's setup question in the new app" src="/assets/ios/app-transfer/replace-setup.png" height="500"/>

### The transfer did not complete, and you want to move on

Select **Set up manually** on the failure screen and confirm. The new app starts from its welcome screen and you add your servers the usual way, signing in with your username and password. Your old app keeps its setup, so nothing is lost; delete it once the new app is set up.

### You already deleted your old app

If the transfer had completed, your setup is in the new app and there is nothing to do. If it had not, set the new app up manually with your sign-in details; this is why keeping them within reach is part of the preparation.

### You signed in again but notifications do not arrive

Give it a moment with the new app open and connected to each server. The notification token moves to the new app on its first connection to a server; a server that was unreachable during the transfer picks it up the next time the app connects. If notifications still do not arrive after that, review the steps in [Notifications](../notifications/basic.md).

### The Mac app

The Home Assistant app for Mac moves in the same way, between the old Mac app and the new one. Start the transfer from the Mac app's **Settings** and keep the transfer window in front; other Home Assistant windows close while it runs. macOS does not ask before an app reads the pasteboard, so there is no paste prompt on the Mac.

## Frequently asked questions

**Do I have to do this now?**
The sooner the better. Your old app will stop working on a date still to be announced, it already receives no updates, and the transfer only works while both apps are installed. Transferring now takes a few seconds; setting the new app up by hand later means signing in to every server again.

**Does any of my data leave my device?**
No. The transfer happens entirely on the device, from one app to the other. There is no upload, no account, and no cloud service involved.

**Will I be signed out of my servers?**
No. Your sign-ins come with you, including client certificates. You only enter a username and password again if you choose to set the new app up manually instead of transferring.

**Why does iOS ask me to allow a paste?**
Because the pasteboard is the only channel two apps from different developer accounts can share. See [Why iOS asks about pasting](#why-ios-asks-about-pasting).

**Why does iOS ask for my permissions again?**
iOS ties permissions to the app's identity, and the new app has a new one. The new app only asks for the permissions your old app actually held.

**Do my automations in Home Assistant need changes?**
No. Your server sees the same device as before, so entities such as device trackers and sensors keep their names and history. Notifications keep reaching you too.

**I have several servers. Does the transfer move all of them?**
Yes, in one go, with their sign-ins and addresses.

**Can I transfer to a second device, or back to the old app?**
No. The transfer moves a setup from your old app to the new app on the same device, once. There is no path back, and other devices transfer their own setup.

**What happens to my Apple Watch and CarPlay?**
Your choices of what they show come with you. Install the new app on your watch from the Watch app and open it: it shows a code to sign in with. In the new app on your iPhone, open the Companion app settings, select **Configuration** under **Apple Watch & CarPlay**, select **Scan Code**, and log in to Home Assistant, once for each server you want on the watch. Scan it from there rather than with the Camera app, which may open your old app while both are installed. Then add the complications to your faces again. CarPlay picks up the new app automatically.

**What about widgets and Lock Screen widgets?**
Add them again from the new app. The configuration behind each widget comes with you, so a re-added widget shows the same entities as before.

**I use a client certificate (mutual TLS) to reach my server.**
Your certificates transfer with the servers that use them. If one of them cannot be exported, the transfer stops with an error instead of leaving you with a server you cannot reach; set that server up again manually in that case.

**Can I keep using both apps for a while?**
Not for the same servers. Once your old app has handed over, it stops connecting and stays on the **Transfer sent** screen, so that Home Assistant does not see two devices fighting over one registration.

**What if I am on TestFlight?**
The TestFlight channel of the old app closes with the move. Beta builds continue under the Open Home Foundation account, and the new invitation link will be announced on our social channels and in this documentation.

## Need help?

If the transfer keeps failing or your servers do not appear in the new app, continue with the steps in [More help](./more-help.md). When you ask for help, mention which path you took (from the old app or from the new app) and the exact message on the failure screen.
