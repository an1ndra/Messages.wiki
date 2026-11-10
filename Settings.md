# Settings

Every setting in the app, in plain words, with what it does and what it starts as.

Open Settings by tapping **your avatar at the top right** of the conversation list.

Settings are split into **General settings** and **Advanced**. The first screen you see is General; tap **Advanced settings** at the bottom to reach the rest.

> The app has two layouts. Fresh installs use the **redesigned** one described here. If you switched back with **Advanced → Redesigned interface**, the older layout shows the same options grouped differently.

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

Opens the list of messages you have scheduled for later, each with a cancel and a reschedule button. The **Scheduled messages** switch in Advanced controls whether scheduling is offered at all (long-pressing send always works either way).

### Privacy mode

Blocks screenshots and screen recording, hides message previews in notifications, and turns off backups while it is on.

### App lock

Asks for your fingerprint, face, or device PIN when opening the app. Needs a screen lock set up on your phone first.

### Trash

Opens the Trash folder.

### Spam & Blocked

Opens the Spam & Blocked folder.

### Backup messages

Saves a copy of your messages. See [Backup and Import](https://github.com/an1ndra/Messages/wiki/Backup-and-Import).

While **Privacy mode** is on, this row is greyed out and says *"Turn off Privacy mode to back up messages."*

### Import messages

Brings messages in from a backup or another app. See [Backup and Import](https://github.com/an1ndra/Messages/wiki/Backup-and-Import).

### Advanced

Opens the Advanced settings screen.

### About

Version number, developer name, and four actions: **Star on GitHub**, **Report an issue** (with or without diagnostics), **Share Messages**, and **Open-source licences**.

---

## Inbox settings

`Settings → Inbox settings`

### Archiving

Shows the archive icon and the Archive option, so you can tidy chats away.

### Pinned conversations

Lets you pin chats to the top. **Turning this off unpins everything.**

### Swipe left / Swipe right

Each direction can be set independently to one of: **Archive**, **Delete**, **Mark read / unread**, **Pin**, **Block**, or **Off**. Defaults are Archive on one side and Delete on the other.

A short preview of the chosen action is shown on the row.

### Unread at top

Moves chats with unread messages above the ones you have read. Pinned chats still sit above everything. Off by default.

### Pinch to zoom conversation text

Lets you pinch a chat to scale its text between 0.7× and 2.5×. A small pill shows the current zoom and resets it to 1× with one tap. Off means a two-finger drag scrolls the chat normally.

### Forwarding

Shows the forward option when you select messages.

### Blocking

Opens the list of numbers you have blocked, with an unblock action on each row.

### Delayed sending

Tapping send starts a countdown first, giving you a moment to change your mind. When on, a second row sets how long: 1, 3, 5, 10, or 30 seconds (3 by default).

---

## Advanced settings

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
| **Close bubble with Back** | Off | When on, Back closes the chat bubble; when off, Back returns to the chat list and leaves the bubble open. |

### Font

`Settings → Advanced → Font`

System default, DM Sans, Inter, Figtree, or Poppins.

### Calendar

`Settings → Advanced → Calendar`

Which calendar dates are written in. Automatic follows your language. See [Regional Calendars](https://github.com/an1ndra/Messages/wiki/Regional-Calendars).

### Emoji button

`Settings → Advanced → Emoji button`

Shows a small emoji button next to the message box.

### Accessibility

`Settings → Advanced → Accessibility mode` — the master switch

`Settings → Advanced → Accessibility options` — the screen itself

Nothing on the accessibility screen does anything until **Accessibility mode** is on. See [Accessibility](https://github.com/an1ndra/Messages/wiki/Accessibility).

### Auto-delete

`Settings → Advanced → Auto-delete`

The cleanup that empties your folders for you. See [Auto-delete](#auto-delete) below.

### MMS support

`Settings → Advanced → MMS support`

Checks each active SIM against what its carrier publishes for MMS, and reports whether MMS is enabled, off, or unknown for that card. See [Using Two SIM Cards](https://github.com/an1ndra/Messages/wiki/Using-Two-SIM-Cards).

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

Builds a report about your phone and the app, to help with bug reports. You can copy it or save it.

---

## Auto-delete

The cleanup that empties your folders for you. The top switch turns the whole thing off; the three below choose what it applies to.

| Setting | Default | What it does |
|---|---|---|
| **Auto-delete** | On | The master switch. Off means nothing is deleted automatically. |
| **Deleted chats** | On | Clears chats you have moved to Trash |
| **Keep deleted chats for** | 30 days | How long Trash is kept before clearing. Choose 7, 30, 90, or 365 days |
| **Blocked messages** | On | Clears messages set aside by a blocked word |
| **Blocked senders** | On | Clears chats from numbers you blocked |
| **Keep blocked messages & senders for** | 30 days | How long Spam & Blocked is kept before clearing. Choose 7, 30, 90, or 365 days |

Trash and Spam & Blocked have **separate** lengths, so you can keep trash for a week and blocked messages for a year, or the other way round.

The same two numbers can be changed from the folders themselves — open Trash or Spam & Blocked and use the auto-delete icon at the top right. Both places change the same setting.

> A blocked sender is aged from **the day you blocked them**, not from their last message. A spammer who keeps texting cannot keep resetting their own clock, so the folder stays a fixed size instead of growing forever. The number stays blocked either way: if the conversation is cleared, the next message from it is caught again as a fresh entry.

The cleanup runs the next time you open the app, so you do not have to think about it.

---

## Things that are not in Settings

| Instead of a setting here... | It is in... |
|---|---|
| Turning notifications off for one person | Chat → tap the name → **Notification profile** (turns on a per-chat channel you then quiet in Android's settings) |
| Choosing 12-hour or 24-hour time | Your phone's system clock settings — the app follows whatever Android is set to |
| Seeing a blocked numbers list | **Inbox settings → Blocking** |
| Choosing which SIM a single message uses | The SIM button next to the message box, or three dots → the SIM entries |

---

## Next

- [Notifications](https://github.com/an1ndra/Messages/wiki/Notifications)
- [Privacy and Security](https://github.com/an1ndra/Messages/wiki/Privacy-and-Security)
- [Accessibility](https://github.com/an1ndra/Messages/wiki/Accessibility)
