# What's New

A plain-language list of what has changed recently, and what is coming next.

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

These are finished and tested but **not in your app yet**. They merge into the next release.

### Search will find any message, not just the last one

**Now:** searching the conversation list only looks at each chat's newest message (plus its name and number). A word buried deeper in a conversation does not bring that chat up, and opening a result starts you at the bottom of the thread.

**After:** the search looks through every message in every conversation. A chat whose history contains the word shows up, and opening it scrolls straight to the matching message and highlights it for a moment.

### You will be able to search inside a single chat

**Now:** there is no way to search one conversation on its own.

**After:** the three-dot menu in a chat gets a **Search** item. The box at the top looks only at that conversation, jumps to the newest match as you type, and gives you a counter (`2 of 5`) and up and down arrows to step through every match without leaving the chat.

### Notifications will show the whole conversation

**Now:** expanding a notification shows one long message and nothing before it.

**After:** notifications are grouped per sender, so expanding shows the recent messages from that person. Three texts from the same person appear as three lines in one notification, not three separate ones.

### Trash, blocked messages, and blocked senders will all be cleared on a schedule

**Now:** only deleted conversations are cleared automatically, after 30 days. Keyword-blocked messages and blocked senders are kept forever.

**After:** all three are cleared, and you choose how long — 7, 30, 90, or 365 days — per folder. **Trash** and **Spam & Blocked** each get their own length, under **Settings → Advanced → Auto-delete**, and each can be switched off on its own so blocked messages are never touched if you would rather keep them.

A blocked sender who is still texting is never cleared out, because their entry is aged by the last message rather than by the day you blocked them.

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
| **Reactions** | The groundwork is in the database, but there is no button to react to a message. |
| **Group chats** | "Add people" in the chat menu is a placeholder and currently does nothing. |
| **Video and file attachments** | You can send pictures only, not video, audio, or documents. |
| **Reading SMS from a blocked number in the chat list** | Blocked conversations are in Spam & Blocked, not your inbox. |

If any of these matter to you, please [open an issue](https://github.com/an1ndra/Messages/issues) or vote for an existing one.

---

## Older changes

Looking for something further back? The full history is in the [repository commits](https://github.com/an1ndra/Messages/commits/Develop), and every change has an issue or pull request explaining why it was made.

---

*Spot something wrong on this page? [Let us know](https://github.com/an1ndra/Messages/issues).*
