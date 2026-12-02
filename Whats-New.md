# What's New

A plain-language list of what has changed recently, and what is coming next.

---

## Just added — new features

### New conversation and group creation, matched to Google Messages

The start-chat screens now follow the live Google Messages app, measured against it screen by screen:

- **New conversation** is a **To:** field ("Type name or phone number") with a **Create group** pill underneath. Results appear as you type, the matching letters are highlighted, and a typed number offers **Send to**.
- **New group conversation** lists contacts as one grouped card. Picks become pills in the **To:** field, the title turns into **New group MMS**, and **Next →** appears once two people are chosen.
- **Add group name** is the optional naming step, with the member avatars, the "Only you can see this group name" note, a 100-character counter and a **Done** pill. **Back** returns to the picker with your picks intact.
- Dark theme, grouped card corners, the picked-row band, the caret and the field outline all follow the colours and geometry Google Messages uses.
- Search is by name or number only. The hint used to promise email search, which never worked, so it no longer does.
- There is no limit worth worrying about: ten people were picked, named and created end to end in the tests.
- Backing out of the naming step leaves nothing behind — the group is created by **Done**, not by **Next**.

### Sending video

The attach tray's **Video** tile opens a picker limited to clips. A picked clip waits in the composer (shown as a play tile), and **Send** delivers it as one MMS part that plays in the chat, just like a picture or voice note. The tray is now a tidy 3x2 grid of six tiles with gaps on both axes.

### Group avatars

The conversation list and chat bar show a group's members as stacked initials — two for a pair, a triangle for three, a grid for four — while a saved contact shows their own initial and an unknown number keeps the silhouette.

### Group chats come back from a backup

Importing an SMS Import / Export backup now rebuilds group threads: the members come from the message's recipient list, the exporting app's thread id keeps the group together, and each message keeps its sender. (QUIK backups are SMS-only, so they have no groups to rebuild.) See [Backup and Import](https://github.com/an1ndra/Messages/wiki/Backup-and-Import#importing-from-another-app).

### Home screen widgets

Two widgets for your launcher: a recent-conversations list and an unread-bubbles view. Both refresh on their own, follow your theme, and stay blank while the app is locked or in Privacy mode. See [Home Screen Widgets](https://github.com/an1ndra/Messages/wiki/Home-Screen-Widgets).

### Starred messages

Long-press a message and tap **Star**. All your starred messages are collected under the **Starred** search chip on the conversation list.

### Reactions

Long-press a single message to react with one of eight emoji. The reaction is kept on your phone and the other person gets a short text such as `Reacted 👍 to "..."`, because SMS cannot carry a reaction.

### Group chats

Create one from **New conversation → Create group** (see above), name it, and add or remove people later. A group text is sent once per member; a group picture is sent as one MMS to everyone.

### SIM names in the message list

If you rename a SIM in your phone's settings, that name appears next to each message it sent, instead of "· SIM 1".

### Per-conversation notification profiles

Each chat can own its own Android notification channel. Turn on **Notification profile** in the chat's details and then quiet, change the sound, or turn off that one conversation in Android's settings.

### Pinch to zoom a chat

Pinch to scale the text in a chat from 0.7× to 2.5×. A small pill shows the zoom and resets it with one tap.

### Dynamic and Amoled themes

**Dynamic** follows your wallpaper on Android 12 and newer. **Amoled** is a pure-black dark theme.

### Multi-select conversations

Long-press a conversation, then **Select more**, to archive or delete several at once.

### Search scopes

The search box on the conversation list has filter chips: **All**, **Contacts**, **Messages**, **Unread**, and **Starred**.

### Periodic backups

`Settings → Backup messages` now offers **Periodic backup**, which saves an unencrypted copy automatically every day or week.

### QUIK (QKSMS) import

`Settings → Import messages` can now read a plain JSON backup from QKSMS/QUIK.

### MMS support check

`Settings → Advanced → MMS support` reports, per SIM, whether the carrier has MMS enabled.

### Import & export log

`Settings → Advanced → Import & export log` keeps a record of every import and export, with outcomes, counts, and retries.

### Redesigned settings

Settings now split into General and Advanced, with an Inbox-settings screen for swipe actions, delayed sending, and blocking. You can switch back to the older layout with `Settings → Advanced → Redesigned interface`.

### About screen

`Settings → About` has the version, Star on GitHub, Share, Report an issue (with or without diagnostics), and open-source licences.

---

## Just added — fixes you may have hit

### Expanding a notification no longer replays the whole chat

**The problem:** expanding a conversation notification showed the last few messages of that conversation, whether you had read them or not — including **your own replies**. With a chat where you had replied, the notification mixed your words in with theirs and it was not obvious whose messages you were looking at.

**What we did:** a notification now carries only the messages that are still unread, and only the ones that person sent. Anything you have already read drops out, and your replies are never included. The sender is named in the header, so a list of lines is never anonymous.

**What you will notice:** expanding a notification from someone you have been talking to shows the messages you actually missed, not a transcript.

### The badge stops climbing while you are reading

**The problem:** the unread count went up even for messages arriving in the chat you were already looking at. The notification was correctly suppressed, but the count had already been written by then.

**What we did:** a message that lands in the chat on screen is marked read on arrival, so the badge stays where it is while you watch the conversation fill up.

### Deleting from Spam & Blocked actually deletes

**The problem:** tapping **Delete** on a blocked message did nothing if you left the screen before the undo bar ran out — the delete was tied to that bar, so walking away cancelled it. Blocked conversations could be unblocked but never deleted, and neither tab had a way to clear everything at once.

**What we did:** the message is deleted straight away and the undo bar only offers a way back. Blocked conversations now have **Delete** next to **Unblock**, and both tabs have **Empty** in the top bar behind a confirmation.

### Blocked senders now actually get cleared out

**The problem:** a blocked number that kept texting could never be auto-deleted. Its age was measured from the last message, so every new text from the spammer reset its own clock and the folder only ever grew. This was the wrong way round, and it had a nasty second effect: a number you had *just* blocked was cleared straight away if its older messages happened to be old.

**What we did:** a blocked sender is now aged from the day you blocked them. The number stays blocked either way, so if the conversation is cleared, the next message from it is caught again as a fresh entry.

### The app icon badge now shows a number

**The problem:** notifications never told Android what number to put on the app icon, so any launcher that draws numbers instead of a dot showed nothing at all. It had been broken for a while.

**What we did:** every notification now carries a count, and launchers add them up. Opening one chat no longer wipes everyone else's notifications, which had been wiping the badge entirely the moment you opened any conversation.

**What you will notice:** the icon shows how many *people* have unread messages, not how many messages. Three texts from one person shows as **1**.

> Reminder: some launchers, including the stock Android one, can only draw a dot. If so, try Lawnchair to see the number.

### The SIM switch button stays put

**The problem:** the button vanished as soon as you started typing a message, and never came back — even after you closed the keyboard. So you could not change your mind about which SIM to send from, which is exactly when you want to.

**What we did:** removed the rule that hid it. It now stays there for the whole time you are typing.

**A note on how this happened:** this was fixed once already, then accidentally undone a couple of hours later while another feature was being untangled, and the test was changed to expect the broken behaviour — so nothing caught it. It has been fixed again, and the test now checks the exact sequence that was reported. The write-up is in the repository history if you are curious.

### Blocked messages no longer bring back a deleted chat

**The problem:** if a keyword-blocked message arrived from someone whose conversation you had deleted, the conversation would reappear in your inbox — empty, with the blocked message hidden. It looked like the app had resurrected something you threw away.

**What we did:** a blocked message no longer un-deletes a conversation. Normal messages still revive a deleted chat, as they should.

### A removed SIM no longer shows slot "0"

If you took a SIM out, the button could show **0** and the app could try to send through a SIM that was not there. Fixed.

### Contact names show in blocked messages

Blocked and spam messages showed a raw phone number even when you had the person saved. They now show the contact name, the same as everywhere else.

### Numbers stay the right way round in Persian and Arabic

Inside a right-to-left message, phone numbers and codes used to be painted in reverse. The app now pins them left-to-right, so **09998882903** reads correctly rather than as **29038880999**.

### Notifications keep coming after you open a chat

**The problem:** after opening someone's chat, later messages from them arrived but never notified you — sometimes for good.

**What we did:** fixed the check that was suppressing those notifications.

---

## New features

### Dates in the calendar you actually read

Dates can now be written in **Persian (Jalali)**, **Islamic Hijri**, **Hebrew**,
**Buddhist**, **Japanese**, **Indian (Saka)**, **Coptic**, or Gregorian.

`Settings → Advanced settings → Calendar`

It starts on **Automatic**, which follows the language the app is running in:
Jalali for Persian, Hijri for Arabic, Gregorian for everything else. Pick one and
it stays picked.

Month names and digits come from your app language, so a Persian phone reads
**۴ آبان ۱۴۰۵** and an English one reads **Aban 4, 1405**. Times do not change,
and nothing about your messages is converted — see
[Regional Calendars](https://github.com/an1ndra/Messages/wiki/Regional-Calendars).

### Import from SMS Import / Export

If you are moving from another messaging app, the app can now read its backups.

`Settings → Import messages → SMS Import / Export`

Both the newer `.zip` layout and the older `.json` one work. Text messages, picture messages, timestamps, and read state all come across, and pictures are copied so they do not go missing.

You choose between **Merge** (keeps what you have) and **Restore** (replaces everything).

### One place to import from

Previously importing meant picking a file type first. Now you pick where your backup is from, in one list, and the app works out the rest.

### Faster, smoother animations

Message bubbles, the conversation list, and screen transitions now use Material's motion timings instead of their own. The app is calmer to use, and everything respects your phone's reduce-motion setting.

### Message actions

You can now select messages and:

- **Save an image** from a picture message into your gallery
- **Select text** to copy just part of a long message
- **View details** to see the type, time, and delivery status

### Blocked keywords

`Settings → Advanced → Blocked keywords`

Add any words, and any incoming message containing one is quietly set aside in **Spam & Blocked** instead of interrupting you.

### Spam & Blocked folder

Blocked numbers and blocked-keyword messages now have their own folder with two tabs — **Conversations** and **Messages** — instead of being mixed in with normal chats.

### The SIM button in the chat

You no longer have to dig through the three-dot menu to pick a SIM. With two SIM cards active, there is a button right next to the message box.

### A readable SIM button

The SIM icon used to be hard to make out in both light and dark mode. It now has a clearer shape and a slot number on it, so you can see at a glance which card is selected.

### More control over your chats

- **Reverse swipe actions** — swap which way swiping archives versus deletes
- **Unread at top** — unread chats sort above read ones
- **Accessibility mode** — one switch for bigger text, high contrast, larger buttons, and reduced motion
- **Scheduled messages** — long-press send to pick a date and time

---

## Coming next

### Some wording will be corrected

Two things in the app currently say something that is not quite true, and it has been confusing people:

- The **keyword dialog** says blocked messages go to Trash. They go to **Spam & Blocked → Messages**.
- The **block confirmation** says you will stop getting calls. The app stops messages, not calls.

The text will be corrected. The behaviour is not changing.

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
