# Messages

A simple, offline SMS app for Android. It looks and works like Google Messages, but it does not need the internet at all. Everything stays on your phone.

**There is no account. There are no ads. There is no tracking.** The app never talks to a server.

---

## Is it working?

Yes. Messages is a working SMS app you can use every day. Sending and receiving texts and pictures, notifications, replying from a notification, scheduled messages, search, blocking, backups, app lock, reactions, group chats, starred messages, and home-screen widgets all work — it is the app the developer uses as their own SMS app.

A few things are still on the way: sending documents. [What's New](https://github.com/an1ndra/Messages/wiki/Whats-New) tracks what is finished and what is coming next.

---

## Start here

| Page | What it covers |
|---|---|
| [Getting Started](https://github.com/an1ndra/Messages/wiki/Getting-Started) | Install it, give permissions, first message |
| [Conversations](https://github.com/an1ndra/Messages/wiki/Conversations) | The message list, swipes, long-press, pinning, archiving, search scopes, multi-select, starring |
| [Sending Messages](https://github.com/an1ndra/Messages/wiki/Sending-Messages) | Writing, pictures, reactions, starring, scheduled and delayed sending, forwarding, searching inside a chat |
| [Folders](https://github.com/an1ndra/Messages/wiki/Folders) | Inbox, Archived, Trash, Spam & Blocked — what goes where |
| [Settings](https://github.com/an1ndra/Messages/wiki/Settings) | Every setting, explained in plain words |
| [Regional Calendars](https://github.com/an1ndra/Messages/wiki/Regional-Calendars) | Dates in Jalali, Hijri, and other calendars |
| [Notifications](https://github.com/an1ndra/Messages/wiki/Notifications) | Sounds, the app icon badge, replying from a notification, per-chat notification profiles |
| [Blocking and Spam](https://github.com/an1ndra/Messages/wiki/Blocking-and-Spam) | Block a number, or block words in messages |
| [Backup and Import](https://github.com/an1ndra/Messages/wiki/Backup-and-Import) | Save your messages, move them from another app, periodic backups |
| [Privacy and Security](https://github.com/an1ndra/Messages/wiki/Privacy-and-Security) | App lock, privacy mode, hiding links, locking messages |
| [Using Two SIM Cards](https://github.com/an1ndra/Messages/wiki/Using-Two-SIM-Cards) | Choosing which SIM sends a message |
| [Home Screen Widgets](https://github.com/an1ndra/Messages/wiki/Home-Screen-Widgets) | The two widgets you can put on your launcher |
| [Accessibility](https://github.com/an1ndra/Messages/wiki/Accessibility) | Bigger text, higher contrast, less movement |
| [Troubleshooting](https://github.com/an1ndra/Messages/wiki/Troubleshooting) | Fixes for the usual problems |
| [Help Translate](https://github.com/an1ndra/Messages/wiki/Help-Translate) | Translate the app into your language, for everyone who uses it after you |
| [What's New](https://github.com/an1ndra/Messages/wiki/Whats-New) | Recent changes, and what is coming next |

**Already have the app?** See [Installation Guide — Messages (F-Droid)](https://github.com/an1ndra/Messages/wiki/Installation-Guide-%E2%80%94-Messages-(F%E2%80%90Droid)) and [Installation Guide From GitHub](https://github.com/an1ndra/Messages/wiki/Installation-Guide-From-GitHub) if you need help installing it.

---

## The short version — where everything is

The app is mostly one list and one chat screen. Here is the whole map:

```
Conversation list                     ← you start here
│
├── Tap a conversation ──────────────► Chat
│                                      │
│                                      ├── Tap the name at the top ──► Contact details
│                                      │     · Call / contact info
│                                      │     · Notification profile (per chat)
│                                      │     · Bubble conversation
│                                      │     · Block number
│                                      │     · Add people (groups)
│                                      ├── Three dots (⋮) ───────────► Chat menu
│                                      │     · Search
│                                      │     · Add people
│                                      │     · Details
│                                      │     · SIM picker (two SIMs only)
│                                      │     · Archive
│                                      │     · Delete
│                                      │     · Block / Unblock number
│                                      └── Long-press a message ─────► Message actions
│
├── Tap 📁 (archive icon) ───────────► Archived chats
├── Tap the big + button ────────────► New conversation
│                                      ├── type a name or number
│                                      └── Create group ──► New group conversation
│                                           (pick people, Next, Add group name, Done)
├── Tap a category tab ──────────────► All / Personal / Transactions / OTP / Spam
├── Tap the avatar (top right) ──────► General settings
│                                      ├── Inbox settings
│                                      │     ├── Categories & rules
│                                      │     ├── Swipe actions
│                                      │     └── Delayed sending, Blocking, …
│                                      ├── Advanced
│                                      │     ├── 🔍 search every setting
│                                      │     ├── MMS support
│                                      │     ├── Auto-delete
│                                      │     └── Accessibility
│                                      ├── Trash
│                                      └── Spam & Blocked
└── Long-press a conversation ───────► Quick actions (pin, archive, delete,
                                       block, select more)
```

---

## What the app can do

**Messaging**
- Send and receive SMS
- Send pictures as MMS
- Send video, voice notes, a location or a contact card as MMS
- See when an SMS was delivered, with **Delivery reports**
- Reply without opening the app, straight from the notification
- One-tap **Suggested replies**, chosen on the phone from the message you received
- Schedule a message for later, or set a short delay before it sends
- Forward messages to someone else
- React to a message with an emoji (the reaction is mirrored to the other person as a short text, since SMS cannot carry a reaction)
- Star a message and find all your starred messages later
- Lock a message so nobody can read it by accident
- Save a picture to your gallery
- Long messages are split into parts automatically
- Pinch to zoom the text in a chat, from 0.7× to 2.5×

**Organising**
- Automatic inbox tabs: Personal, Transactions, OTP and Spam
- Write your own rules to send any word or sender to a tab
- Pin the chats that matter
- Archive chats you want to keep but not see
- Swipe a chat to archive, delete, mark read or unread, pin, or block it (each direction configurable)
- Move unread chats to the top
- Search your chats — opening a result takes you straight to the matching message
- Filter search by All, Contacts, Messages, Unread, or Starred
- Search inside one conversation, stepping through every match
- Select several conversations at once to archive or delete them
- Delete a whole chat, or just some messages inside it
- Find any setting by name with the search icon on Advanced settings

**Getting rid of junk**
- Block a phone number
- Block words, so any message containing them is set aside
- Both of those land in **Spam & Blocked**, not in your inbox
- Trash keeps deleted things for 30 days before clearing them — and you can set that per folder

**Privacy**
- Lock the app with your fingerprint or PIN
- Turn on Privacy mode to block screenshots and hide message previews
- Hide links inside messages
- Encrypt your backup with a PIN
- Per-chat notification profiles, so one conversation can be silent while the rest ring
- Home-screen widgets show nothing while the app is locked or in Privacy mode

**Looks and feels**
- Light, dark, Amoled (pure black), System default, or Dynamic (follows your wallpaper on Android 12+)
- Five different fonts
- Bigger text, bolder text, higher contrast, larger buttons
- Turn animations off
- Five notification sounds, or manage sound, vibration and priority per category in Android's settings

**Groups**
- Start a group from **New conversation → Create group**: pick people, tap **Next**, give it a name (or keep the member names), tap **Done**
- Search the To field by name or number while you build the group; picks show as pills, and backspace in the empty field removes the last one
- Go back from the naming step and your picks are still there — the group is only created by **Done**
- Group avatars stack the members' initials: two in a pair, three in a triangle, four in a grid
- Name the group, add or remove people later from the chat
- A group text is sent once per member; a group picture is sent as one MMS to everyone

**Two SIM cards**
- See which SIM sent or received each message
- Tap once to switch which SIM the next message goes out on
- Rename a SIM in your phone's settings and the app uses that name, even in the message list

**Home screen**
- Two widgets: a recent-conversations list and an unread-bubbles view
- Both refresh when your messages change, and stay blank while the app is locked

---

## Things worth knowing

- **The app needs to be your default SMS app** to receive messages. It will ask you on first launch.
- **Messages are not stored in the cloud.** If you uninstall the app, they go with it — unless you made a backup first. See [Backup and Import](https://github.com/an1ndra/Messages/wiki/Backup-and-Import).
- **Sending documents is not available yet.** You can send pictures, video, audio, a location or a contact; blocked messages stay readable in Spam & Blocked.
- **Reactions are local.** The emoji appears on your phone; the other person gets a short text such as `Reacted 👍 to "..."`.
- **MMS needs mobile data.** Pictures, video and voice notes ride on mobile data, not Wi-Fi. A failed incoming picture is retried automatically a few times; after that it shows *"Couldn't download message — Tap to try again"*, and tapping it starts a fresh round.
- **Group texts are sent separately.** A message to a group goes out once per member, so replies usually come back one-to-one rather than as a group thread.
- **Some launchers only draw a dot** for the unread badge. If you want a number, try a launcher that supports badges, such as Lawnchair.

---

## Things we know are not finished

Being straight with you about what does not work yet:

| Missing | Why it matters |
|---|---|
| **Sending documents** | You can send pictures, video, audio, a location or a contact, but not document files. Blocked messages stay readable in Spam & Blocked. |

If any of these matter to you, please [open an issue](https://github.com/an1ndra/Messages/issues) or vote for an existing one.

---

## Older changes

Looking for something further back? The full history is in the [repository commits](https://github.com/an1ndra/Messages/commits/Develop), and every change has an issue or pull request explaining why it was made.

---

*Spot something wrong on this page? [Let us know](https://github.com/an1ndra/Messages/issues).*
