# Settings

Every setting in the app, in plain words, with what it does and what it starts as.

Open Settings by tapping **your avatar at the top right** of the conversation list.

Settings are split into **General settings** and **Advanced**. The first screen you see is General; tap **Advanced settings** at the bottom to reach the rest.

> The app has two layouts. Fresh installs use the **redesigned** one described here. If you switched back with **Advanced → Redesigned interface**, the older layout shows the same options grouped differently.

---

## Finding a setting

You do not have to scroll. On **Advanced settings**, tap the **magnifying glass** at the top right and type what you are looking for — "bubble", "delivery", "MMS", "backup", "blocked". Results show the option and the screen it lives on; tapping a result opens that screen and jumps to the row.

Search covers General, Inbox, Advanced, Notifications, Auto-delete, Link behaviour, Accessibility, MMS support and About. It searches the setting names, not the explanatory text.

---

## General settings

### Notifications

The top row, **Notifications**, does not open a page in the app. It jumps straight to Android's own notification page for Messages, where you turn notifications on or off for the whole app, change the app icon badge, and the like.

Inside the app, sounds and alerts live in **Advanced → Notifications** (see below).

### Mark all as read

Clears every unread badge in one go, with a confirmation dialog.

### Bubbles

Opens Android's per-app Bubbles page, which already carries the same All / Selected / Nothing choice. The app does not mirror it here, so there is only one place deciding.

### Theme

Light, Dark, **Amoled** (a pure-black dark theme), **System default**, and **Dynamic** (follows your wallpaper — Android 12 and newer only).

### SIM card

Which SIM sends messages by default: **Default (System)** or a specific SIM. See [Using Two SIM Cards](https://github.com/an1ndra/Messages/wiki/Using-Two-SIM-Cards).

### Inbox settings

A whole screen of its own for how the conversation list behaves. See [Inbox settings](#inbox-settings) below.

### Scheduled messages

Opens the list of messages you have scheduled for later, each with a cancel and a reschedule button. This row only appears when at least one message is actually scheduled. The **Scheduled messages** switch in Advanced controls whether scheduling is offered at all (long-pressing send always works either way).

### Privacy mode

Blocks screenshots and screen recording, hides message previews in notifications, and turns off backups while it is on.

### App lock

Asks for your fingerprint, face, or device PIN when opening the app. Needs a screen lock set up on your phone first.

### Trash

Opens the Trash folder.

### Spam & Blocked

Opens the Spam & Blocked folder.

### Backup messages

Saves a copy of your messages. The dialog also holds **Periodic backup**, which can save an unencrypted copy every day or every week. See [Backup and Import](https://github.com/an1ndra/Messages/wiki/Backup-and-Import).

While **Privacy mode** is on, this row is greyed out and says *"Turn off Privacy mode to back up messages."*

### Import messages

Brings messages in from a backup or another app. It asks which kind of file you have:

- **Messages (.enc)** — the app's own backup
- **SMS Import / Export (.zip, .json)** — a backup from that app
- **QUIK (QKSMS) backup** — a plain JSON backup

Then pick the file and choose **Merge** or **Restore**. See [Backup and Import](https://github.com/an1ndra/Messages/wiki/Backup-and-Import).

### Advanced

Opens the Advanced settings screen. A **search** icon in its top bar finds any option by name.

### About

Version number, developer name, and four actions: **Star on GitHub**, **Report an issue** (with or without diagnostics), **Share Messages**, and **Open-source licences**.

---

## Inbox settings

`Settings → Inbox settings`

This screen is about the conversation list, not the chat itself.

### Categories & rules

`Inbox settings → Categories & rules`

Files conversations into tabs on the main screen. See [Inbox categories and rules](#inbox-categories-and-rules) below.

### Calendar

Which calendar dates are written in. **Automatic** follows your language. See [Regional Calendars](https://github.com/an1ndra/Messages/wiki/Regional-Calendars).

### Archiving

Shows the archive icon and the Archive option, so you can tidy chats away.

### Pinned conversations

Lets you pin chats to the top. **Turning this off unpins everything.**

### Swipe actions

Opens a small screen with **Swipe left** and **Swipe right**. Each direction can be set independently to one of: **Archive**, **Delete**, **Mark read / unread**, **Pin**, **Block**, or **Off**.

By default, swiping **left** archives and swiping **right** deletes. A short preview of the chosen action is shown on the row. Set a direction to **Off** to stop that gesture altogether.

### Unread at top

Moves chats with unread messages above the ones you have read. Pinned chats still sit above everything. Off by default.

### Delivery reports

Asks your carrier to report when an **SMS** you sent actually reaches the other phone. When it does, the message shows **Delivered** in place of its usual **SMS** label. Off by default.

Delivery reports are an SMS feature. MMS (pictures, video, voice notes) does not show this status. Some carriers charge for them or ignore the request.

### Pinch to zoom conversation text

Lets you pinch a chat to scale its text between 0.7× and 2.5×. A small pill shows the current zoom and resets it to 1× with one tap. Off means a two-finger drag scrolls the chat normally.

### Forwarding

Shows the forward option when you select messages.

### Emoji button

Shows a small emoji button next to the message box.

### Blocking

Opens the list of numbers you have blocked, with an unblock action on each row.

### Drafts

Auto-saves what you have typed but not sent, and puts it back when you reopen the chat. It also shows in the conversation row's preview. On by default.

### SIM indicator

Shows a small note such as `· SIM 1` after a message, so you can see which SIM sent or received it. On by default when two SIMs are in use. See [Using Two SIM Cards](https://github.com/an1ndra/Messages/wiki/Using-Two-SIM-Cards).

### Delayed sending

Tapping send starts a countdown first, giving you a moment to change your mind. When on, a second row sets how long: 1, 3, 5, 10, or 30 seconds (3 by default).

---

## Inbox categories and rules

`Inbox settings → Categories & rules`

The conversation list can show tabs above your chats, the way Google Messages does:

| Tab | What belongs there |
|---|---|
| **All** | Everything |
| **Personal** | People you have saved as contacts, and ordinary phone numbers you have texted |
| **Transactions** | Banks, deliveries, shortcodes, sender IDs such as `AD-AMAZON`, and bill or payment wording |
| **OTP** | One-time passwords and verification codes |
| **Spam** | Anything your own rules send here — not a block, just filed away |

The **Show categories** switch at the top turns the tabs on or off. This is on by default. Turning it off hides the tabs and shows every chat in one list; it does not delete any chats or rules.

### How a chat is filed

The app looks at the message that starts a conversation and files the whole thread:

1. **Your rules first.** A rule you saved always wins.
2. **A one-time code.** A code the app recognises files the chat under **OTP**.
3. **A saved contact.** The chat is **Personal**.
4. **The sender's shape.** A sender ID with letters, a shortcode of six digits or fewer, or bill/payment wording files it under **Transactions**.
5. **Everything else** is **Personal**.

A chat is filed once. A later reply does not move it, except that a new verification code can move an ordinary chat into **OTP**. A chat you filed with your own rule stays where the rule put it, and **Spam** never moves on its own.

### Adding a rule

Tap the **+** at the top right of the Categories & rules screen:

1. Choose **Keyword** (matches the message text, case-insensitive) or **Sender** (matches the number in any spelling, or the sender ID exactly).
2. Type the word or sender.
3. Choose the tab: **Personal**, **Transactions**, **OTP**, or **Spam**.
4. Tap **Add**.

Rules are listed under their tab, each with a remove button. Saving or deleting a rule re-files the chats it matches straight away, so you do not have to wait for the next message.

> A number rule matches however the number is written — `+15551234567`, `5551234567`, and `(555) 123-4567` are the same person. An alphanumeric sender ID can only match itself, ignoring case.

---

## Advanced settings

`Settings → Advanced`

The magnifying glass in the top bar searches every option by name.

### Link behaviour

`Settings → Advanced → Link behaviour`

| Setting | Default | What it does |
|---|---|---|
| **Hide links from messages** | Off | Removes web addresses from messages so they cannot be tapped. Also hides them in previews and notifications. |
| **Highlight links** | On | Makes web addresses look tappable. Greyed out while Hide links is on. |
| **Link open warning** | On | Asks you to confirm before opening a link. Gives you **Open**, **Copy link**, or **Cancel**. |

### Blocked keywords

`Settings → Advanced → Blocked keywords`

Words that cause an incoming message to be set aside. See [Blocking and Spam](https://github.com/an1ndra/Messages/wiki/Blocking-and-Spam).

### Notifications (sound and alerts)

`Settings → Advanced → Notifications`

| Setting | Default | What it does |
|---|---|---|
| **Send sound** | On | Plays a sound after you send a message. |
| **Receive sound** | On | The sound for incoming messages. Turning it off makes incoming notifications silent, but they still appear. |
| **Manage in system settings** | — | Opens Android's channel page, where you set sound, vibration, and priority per category and per conversation. |
| **Reply action** | On | Shows a reply button on the notification. |
| **Mark as read action** | On | Shows a mark-as-read button on the notification. |
| **Delete action** | On | Shows a delete button on the notification. |
| **Suggested replies** | Off | Offers one-tap reply chips above the message box and on the notification. Off removes both at once. |
| **Close bubble with Back** | Off | When on, Back closes the chat bubble; when off, Back returns to the chat list and leaves the bubble open. |

Suggested replies are generated on the phone from the message you received. They are optional because a wrong suggestion is worse than none.

### Font

`Settings → Advanced → Font`

System default, DM Sans, Inter, Figtree, or Poppins. Fresh installs start on DM Sans.

### Accessibility

`Settings → Advanced → Accessibility mode` — the master switch

`Settings → Advanced → Accessibility options` — the screen itself, shown only while the master switch is on

Nothing on the accessibility screen does anything until **Accessibility mode** is on. See [Accessibility](https://github.com/an1ndra/Messages/wiki/Accessibility).

### Auto-delete

`Settings → Advanced → Auto-delete`

The cleanup that empties your folders for you. See [Auto-delete](#auto-delete) below.

### MMS support

`Settings → Advanced → MMS support`

Two things in one screen:

1. **MMS** — the master switch for sending pictures, video, voice notes and contact cards. See [MMS](#mms) below.
2. **One row per active SIM** — what that carrier publishes about MMS.

See [Using Two SIM Cards](https://github.com/an1ndra/Messages/wiki/Using-Two-SIM-Cards).

### Scheduled messages

`Settings → Advanced → Scheduled messages`

Turns the scheduling feature on or off. Off hides the option in the chat; long-pressing send still schedules regardless.

### Redesigned interface

`Settings → Advanced → Redesigned interface`

Switches between the redesigned screens (the default) and the older layout. Both read the same settings, so nothing is lost either way.

### Import & export log

`Settings → Advanced → Import & export log`

A record of every import and export this device has attempted: newest first, with the outcome, how many were added and skipped, any conflicts, and whether it was retried. A **Clear log** button empties it.

### Diagnostics

`Settings → Advanced → Diagnostics`

Builds a report about your phone and the app, to help with bug reports. You can copy it or save it. See [Diagnostics](#diagnostics) below.

---

## Auto-delete

`Settings → Advanced → Auto-delete`

The cleanup that empties your folders for you. The top switch turns the whole thing off; the rows below choose what it applies to.

| Setting | Default | What it does |
|---|---|---|
| **Auto-delete** | On | The master switch. Off means nothing is deleted automatically. |
| **Permanent delete** | Off | Delete straight away instead of moving to Trash. Not part of the master switch: it changes *where* a delete goes, not whether cleanup runs. |
| **Deleted chats** | On | Clears chats you have moved to Trash |
| **Keep deleted chats for** | 30 days | How long Trash is kept before clearing. Choose 7, 30, 90, or 365 days |
| **Blocked messages** | On | Clears messages set aside by a blocked word |
| **Blocked senders** | On | Clears chats from numbers you blocked |
| **Keep blocked messages & senders for** | 30 days | How long Spam & Blocked is kept before clearing. Choose 7, 30, 90, or 365 days |

The per-folder rows are hidden while **Auto-delete** is off, because they do nothing in that state. **Permanent delete** stays visible either way.

Trash and Spam & Blocked have **separate** lengths, so you can keep trash for a week and blocked messages for a year, or the other way round.

The same two numbers can be changed from the folders themselves — open Trash or Spam & Blocked and use the auto-delete icon at the top right. Both places change the same setting.

> A blocked sender is aged from **the day you blocked them**, not from their last message. A spammer who keeps texting cannot keep resetting their own clock, so the folder stays a fixed size instead of growing forever. The number stays blocked either way: if the conversation is cleared, the next message from it is caught again as a fresh entry.

The cleanup runs the next time you open the app, so you do not have to think about it.

---

## MMS

`Settings → Advanced → MMS support`

### The MMS switch

**MMS** is the master switch for picture, video, voice-note and contact-card messages. It is on by default.

- **On:** the composer has its attach button, the attachment tray, and the microphone.
- **Off:** those disappear and the app sends text only. A voice note is an MMS attachment, so recording goes away too. The emoji button is switched on to fill the empty slot; you can turn the emoji button off again and it stays off.
- **Incoming MMS is still downloaded and shown either way.** The switch stops you *sending*, not receiving.

Turning MMS off is for a carrier or plan where picture messages fail and you would rather not see the option at all — not a way to block incoming media.

### The per-SIM check

Each active SIM gets a row with its carrier name and a verdict:

| Verdict | What it means |
|---|---|
| **Enabled by carrier** | The carrier's own configuration says MMS is on for this SIM |
| **Off on this carrier** | The carrier's configuration says MMS is off |
| **No network on this SIM** | The SIM is not attached to a network, so there was nothing to check |
| **Could not be checked** | The carrier's configuration did not say, or could not be read |

The row may also show a country calling code, region, and the SIM's number — or **"Number not shared by carrier"** when the network withholds it, which is normal.

This check has an important limit, stated at the bottom of the screen: it reads what the carrier **declares**, and nothing else. This offline app cannot read your APN settings or test the network, so **"Enabled by carrier" is not a guarantee that MMS will work**. It is a quick way to tell whether a failure is on the carrier's side or yours.

---

## Diagnostics

`Settings → Advanced → Diagnostics`

A plain-text report you can copy or save. It is the fastest way to get a useful bug report. It includes:

- **App** — version, package, default-SMS status, locale, time zone, theme, calendar, font, accessibility, notification and privacy settings
- **Permissions** — SMS, contacts, phone state and notifications, each granted or denied
- **Device** — model, Android version, build, screen, memory, storage, battery
- **Data** — conversation and message counts, database size, pending crash reports
- **Transfers** — the last few imports and exports with their outcomes
- **Backup** — whether periodic backup is on, when it last ran, and whether it succeeded
- **SIM** — every subscription, carrier, MCC/MNC and country, plus the raw MMS carrier configuration
- **MMS** — how many imported messages came from multi-part MMS, the newest multi-part message and its parts, and group-thread information
- **MMS activity** — the app's recent MMS send/download events, including the result codes the carrier returned
- **Display** — screen mode, density and supported refresh rates

When something is wrong, the **MMS activity** and **Transfers** sections usually say why. Attach the report to a [GitHub issue](https://github.com/an1ndra/Messages/issues) with a sentence about what you did and expected.

> The report includes your phone model, carrier names, and app settings, but not the text of your messages or your contacts list. Read it before posting if you would rather not share a detail.

---

## Things that are not in Settings

| Instead of a setting here... | It is in... |
|---|---|
| Turning notifications off for one person | Chat → tap the name → **Notification profile** (turns on a per-chat channel you then quiet in Android's settings) |
| Choosing 12-hour or 24-hour time | Your phone's system clock settings — the app follows whatever Android is set to |
| Seeing a blocked numbers list | **Inbox settings → Blocking** |
| Choosing which SIM a single message uses | The SIM button next to the message box, or three dots → the SIM entries |
| Finding where a setting is | The **magnifying glass** on Advanced settings |

---

## Next

- [Conversations](https://github.com/an1ndra/Messages/wiki/Conversations) — the list these settings change
- [Notifications](https://github.com/an1ndra/Messages/wiki/Notifications)
- [Privacy and Security](https://github.com/an1ndra/Messages/wiki/Privacy-and-Security)
- [Troubleshooting](https://github.com/an1ndra/Messages/wiki/Troubleshooting)
