---
layout: default
title: User Guide
description: Learn how to install, configure and use Claim & Auction Reminder for Facebook claim sales and auctions.
---

<section class="hero">
  <div class="hero-inner">
    <div>
      <p class="eyebrow">The official user guide</p>
      <h1>Never miss the claim sale that matters.</h1>
      <p class="hero-lead">
        Have you ever commented <strong>“F”</strong> on a Facebook sale and still
        forgotten when it starts? Save the one time that matters and let Claim &amp;
        Auction Reminder alert you when it is time to act.
      </p>
      <div class="hero-actions">
        <span class="button button-primary button-disabled" aria-disabled="true">
          Chrome Web Store — Coming Soon
        </span>
        <a class="button button-secondary" href="#install-the-extension">Read the guide</a>
      </div>
      <p class="hero-note">For Chromium-based desktop browsers · Guide version 1.5.1</p>
    </div>
    <div class="hero-art" aria-hidden="true">
      <img src="{{ '/assets/images/logo.png' | relative_url }}" alt="" />
    </div>
  </div>
</section>

<div class="guide-shell">
  <aside class="table-of-contents" aria-label="On this page">
    <strong>On this page</strong>
    <nav>
      <a href="#before-you-start">Before you start</a>
      <a href="#install-the-extension">Install</a>
      <a href="#enable-notifications">Notifications</a>
      <a href="#use-the-extension">Add reminders</a>
      <a href="#active-reminders">Active reminders</a>
      <a href="#past-reminders">Past reminders</a>
      <a href="#settings">Settings</a>
      <a href="#update-without-losing-reminders">Update</a>
      <a href="#common-problems">Common problems</a>
      <a href="#privacy">Privacy</a>
    </nav>
  </aside>

  <article class="guide-article" markdown="1">

## Before you start

**Claim & Auction Reminder** lets you save a title, the one time that matters and a link, then receive a desktop notification when it is time to act. For a Claim Sale, that is the start time. For an Auction, it is the end time.

The extension works with Facebook links and other websites. You enter each reminder yourself; it does not read your Facebook account or automatically monitor posts.

You will need:

- Google Chrome, Microsoft Edge, Brave or another Chromium-based desktop browser.
- Desktop notifications enabled for that browser.
- A computer that is awake, with the browser running, when an important alert is due.

<div class="callout callout-gold">
<strong>Chrome Web Store release coming soon:</strong> this guide currently includes the manual installation steps used by private testers. Once the Store listing is live, regular users will be able to install it with <strong>Add to Chrome</strong> without enabling Developer mode.
</div>

## Install the extension

### 1. Extract the ZIP file

The browser cannot load a ZIP file directly. It needs the extracted extension folder.

#### Windows

1. Open your **Downloads** folder.
2. Right-click `Claim-Auction-Reminder-Chromium-v1.5.1.zip`.
3. Select **Extract Here**.
4. If **Extract Here** is unavailable, select **Extract All…**, choose a location and complete the extraction.

#### macOS

1. Open **Downloads** in Finder.
2. Double-click `Claim-Auction-Reminder-Chromium-v1.5.1.zip`.
3. macOS creates an extracted folder beside the ZIP automatically.

Open the extracted folder and check that it directly contains `manifest.json`, `popup.html`, `background.js` and an `icons` folder.

<figure class="guide-shot">
  <img src="{{ '/images/01-extract-the-zip.png' | relative_url }}" alt="Illustrated Windows and macOS instructions for extracting the extension ZIP file" />
  <figcaption>Extract the ZIP and locate the folder that directly contains manifest.json.</figcaption>
</figure>

> **Important:** Keep the extracted extension folder after installation. Moving or deleting it can prevent an unpacked extension from loading.

### 2. Open the browser’s Extensions page

Enter the appropriate address in the browser address bar:

| Browser | Address |
| --- | --- |
| Google Chrome | `chrome://extensions` |
| Microsoft Edge | `edge://extensions` |
| Brave | `brave://extensions` |

### 3. Enable Developer mode and load the extension

1. Turn on **Developer mode**. It is normally in the upper-right corner of the Extensions page.
2. Select **Load unpacked**.
3. Select the extracted folder that directly contains `manifest.json`.
4. Select **Select Folder** on Windows or **Open** on macOS.
5. Confirm that **Claim & Auction Reminder** appears on the Extensions page.

<figure class="guide-shot">
  <img src="{{ '/images/02-enable-developer-mode.png' | relative_url }}" alt="Chrome Extensions page showing Developer mode and the Load unpacked button" />
  <figcaption>Private testers can load the extracted extension folder from the browser’s Extensions page.</figcaption>
</figure>

> Only load unpacked extensions from sources you trust. Developer mode is used here for the private testing copy and will not be required for the Chrome Web Store version.

### 4. Pin the extension

Pinning keeps the reminder icon visible, so you do not have to search for it each time.

1. Select the **Extensions** puzzle-piece icon on the browser toolbar.
2. Find **Claim & Auction Reminder**.
3. Select the **Pin** icon beside it.
4. Confirm that the pixel-clock icon remains visible on the toolbar.

<figure class="guide-shot">
  <img src="{{ '/images/03-pin-the-extension.png' | relative_url }}" alt="Illustration showing how to pin Claim and Auction Reminder in the browser toolbar" />
  <figcaption>Pin the extension for quick access whenever a sale appears.</figcaption>
</figure>

## Enable notifications

The extension may be installed correctly but still appear silent if Windows or macOS is suppressing browser notifications.

### Windows 10

1. Open **Start → Settings → System → Notifications & actions**.
2. Turn on **Get notifications from apps and other senders**.
3. Find **Google Chrome** or your Chromium browser and turn its notifications on.
4. Open **Settings → System → Focus assist**.
5. Select **Off**.
6. Review automatic Focus assist rules if it keeps turning on during games, full-screen apps or screen duplication.

### macOS

1. Open **Apple menu → System Settings → Notifications**.
2. Select **Google Chrome** or your Chromium browser.
3. Turn on **Allow notifications**.
4. Choose a visible alert style and enable sound if desired.
5. Open **Control Centre → Focus**.
6. Turn off **Do Not Disturb**.

<div class="callout callout-success">
<strong>For the most reliable alert:</strong> keep the browser running and the computer awake around the scheduled time. A sleeping computer cannot show the notification at the exact moment it is due.
</div>

## Use the extension

### Add a Claim Sale reminder

1. Select the pinned reminder icon.
2. Enter the title under **Claim / Auction Sale title**.
3. Under **Claim Start Time / Auction End Time**, enter the Claim Sale start date and time. The extension uses your computer’s local time zone.
4. Keep **Exact start** selected to be notified at the start time, or clear it and enter how many minutes beforehand you want the alert.
5. Leave the preselected **Claim Sale** option selected.
6. Paste the Facebook post or sale-page link into **Link**.
7. Select **Add reminder**.

<figure class="guide-shot guide-shot--portrait">
  <img src="{{ '/images/04-add-reminder.png' | relative_url }}" alt="Claim and Auction Reminder form with Claim Sale selected" />
  <figcaption>Create a Claim Sale reminder at the exact start time or a chosen number of minutes beforehand.</figcaption>
</figure>

### Add an Auction reminder

1. Enter the auction title under **Claim / Auction Sale title**.
2. Under **Claim Start Time / Auction End Time**, enter only the auction end date and time. No auction start time is needed.
3. Keep **Exact end** selected to be notified when the auction ends, or clear it and enter how many minutes before the end you want the alert.
4. Under **What would you like to track?**, select **Auction**.
5. Paste the auction link into **Link**.
6. Select **Add reminder**.

## Active Reminders

Open **Active Reminders** to see upcoming Claim Sales and Auctions.

- A Claim Sale remains active until its start time.
- An Auction remains active until its end time.
- Select **Open now** to open the saved link.
- Select the **pencil** icon to edit an active reminder.
- Select the **bin** icon to delete it.

When you edit a reminder, the extension automatically replaces its old alarms with the updated schedule.

<figure class="guide-shot guide-shot--portrait">
  <img src="{{ '/images/05-active-reminders.png' | relative_url }}" alt="Active Reminders tab showing a Claim Sale and an Auction" />
  <figcaption>Review countdowns, alert times and links for every active reminder.</figcaption>
</figure>

## Past Reminders

Completed items move automatically to **Past Reminders**:

- A Claim Sale moves there after it starts.
- An Auction moves there after it ends.
- Past reminders cannot be edited.
- You can still open their saved links or delete them.

<figure class="guide-shot guide-shot--portrait">
  <img src="{{ '/images/06-past-reminders.png' | relative_url }}" alt="Past Reminders tab showing completed Claim Sale and Auction reminders" />
  <figcaption>Completed reminders remain available as a useful history until you delete them.</figcaption>
</figure>

## Settings

Select the **cog and Settings** at the bottom-left corner of the extension.

### Appearance

Choose **Light** or **Dark**. Your selection is saved automatically in that browser.

### Troubleshooting

The Troubleshooting section shows whether notifications are ready and displays the next scheduled alert.

Select **Send test reminder**. A desktop notification should appear immediately.

<figure class="guide-shot guide-shot--portrait">
  <img src="{{ '/images/07-settings-troubleshooting.png' | relative_url }}" alt="Settings screen with Appearance and Troubleshooting sections" />
  <figcaption>Check notification readiness, send a test alert and change the extension’s appearance.</figcaption>
</figure>

If the test reminder says it was sent but nothing appears:

1. Open Windows Notification Centre or macOS Notification Centre and check whether it arrived silently.
2. Turn off **Focus assist** on Windows 10 or **Do Not Disturb** on macOS.
3. Confirm that notifications are allowed for Google Chrome or your chosen browser.
4. Completely close and reopen the browser, then try again.

## Update without losing reminders

For a manually installed testing copy, update the same installed extension rather than loading a second copy:

1. Extract the new ZIP file.
2. Copy the new files into the folder used by your existing extension, replacing the old extension files.
3. Open the browser’s Extensions page.
4. Find **Claim & Auction Reminder** and select **Reload**.
5. Open the extension and confirm that your existing reminders remain available.

> Loading the new files as a separate extension creates separate local storage. Updating the existing extension is what preserves its reminders.

## Common problems

### “Manifest file is missing or unreadable”

The wrong folder was selected. Choose the folder that directly contains `manifest.json`. Do not select the ZIP file itself.

### The reminder does not appear

- Open **Settings → Troubleshooting** and send a test reminder.
- Turn off Focus assist or Do Not Disturb.
- Enable notifications for the browser in the operating-system settings.
- Keep the browser running and the computer awake.
- Check the reminder time and your computer’s time zone.

### My reminders disappeared after an update

You may have loaded the new files as a separate extension. Return to the original extension entry and update its existing folder instead. Each separately loaded extension has its own local storage.

### The extension stopped loading after I moved the folder

Move the folder back to its original location or remove the broken extension entry and load the folder again. Keep an unpacked testing copy in a permanent location.

## Privacy

<div class="privacy-grid">
  <div class="privacy-card"><strong>No Google sign-in</strong><span>No Gmail or Google account is required.</span></div>
  <div class="privacy-card"><strong>No Facebook sign-in</strong><span>The extension does not request access to your Facebook account.</span></div>
  <div class="privacy-card"><strong>Local storage</strong><span>Titles, times, links and preferences stay in Chromium’s extension storage.</span></div>
  <div class="privacy-card"><strong>No tracking</strong><span>The extension does not include analytics or automatically read Facebook posts.</span></div>
</div>

## Official help

- [Load an unpacked extension — Chrome for Developers](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world#load-unpacked)
- [Install, manage and pin Chrome extensions — Google Chrome Help](https://support.google.com/chrome/answer/2664769)
- [Windows notification and Focus guidance — Microsoft Support](https://support.microsoft.com/en-us/accessibility/windows/make-it-easier-to-focus-on-tasks)
- [Turn a Focus on or off on Mac — Apple Support](https://support.apple.com/guide/mac-help/turn-a-focus-on-or-off-mchl999b7c1a/mac)
- [Notification settings on Mac — Apple Support](https://support.apple.com/guide/mac-help/notifications-settings-mh40583/mac)

  </article>
</div>
