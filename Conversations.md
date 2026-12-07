# Conversations

The conversation list is the app's home screen. This page covers what you can do to it.

---

## What a row shows

Each conversation shows:

- **Avatar** — the contact's photo if you have one, otherwise their initial. A group shows its members' initials: two as a stacked pair, three as a triangle, four or more as a grid
- **Name** — the saved contact name, or the number if there is no name
- **Preview** — the last message, or your draft if you left one unsent
- **Time** — a relative time like "2m" or "Yesterday"
- **Unread badge** — the number of messages you have not read
- **Pin mark** — if the conversation is pinned
- **Work profile badge** — if the person is on your work profile

A message that is locked shows as `@Lock` instead of its text, both in the list and in the chat.

---

## Opening a chat

Just tap the row. The chat opens on the newest message, and loads older ones as you scroll up.

---

## Categories and tabs

The list can sort itself into tabs, the way Google Messages does:

| Tab | What belongs there |
|---|---|
| **All** | Everything |
| **Personal** | Saved contacts and ordinary phone numbers |
| **Transactions** | Banks, deliveries, shortcodes, sender IDs, and bill or payment wording |
| **OTP** | One-time passwords and verification codes |
| **Spam** | Anything your own rules send here |

The tabs are controlled by **Show categories** in `Settings → Inbox settings → Categories & rules`. Turning them off puts every chat back in one list; it does not delete or move anything.

A chat is filed once, from the message that started it. A later reply does not move it, except that a new verification code can move an ordinary chat into **OTP**. Your own keyword or sender rules always win — see [Settings → Inbox categories and rules](https://github.com/an1ndra/Messages/wiki/Settings#inbox-categories-and-rules).

> A chat that seems to have vanished may simply be in another tab. Tap **All** first.

---

## Searching

Tap the search icon at the top of the list and type a name, a number, or words from **any** message — not just the last one. A chat whose history contains the word shows up, even if that message is old.

Five filter chips sit under the search box: **All**, **Contacts**, **Messages**, **Unread**, and **Starred**. **All** searches everything; **Contacts** only names and numbers; **Messages** only message text; **Unread** only conversations with unread messages; **Starred** collects every message you have starred, across all chats.

When you open a chat from a search result, the app does not just drop you at the bottom. It scrolls straight to the matching message and highlights it for a moment, so you can see where the words are. To search within a single conversation instead, see [Sending Messages → Searching inside a chat](https://github.com/an1ndra/Messages/wiki/Sending-Messages#searching-inside-a-chat).

---

## Long-press a row

Press and hold a conversation to bring up a small menu at the bottom.

| You see | What it does |
|---|---|
| **Pin** / **Unpin** | Keeps the chat at the top of the list |
| **Archive** | Moves the chat out of your inbox but keeps it |
| **Delete** | Moves the chat to Trash |
| **Block** | Stops this number's messages reaching you |
| **Select more** | Starts selecting several conversations at once, so you can archive or delete them together |

Some of these only show if the matching setting is turned on in [Settings](https://github.com/an1ndra/Messages/wiki/Settings). If **Archiving** is off, you will not see the Archive option here.

In the **Archived** folder, long-press only offers **Unarchive**.

---

## Swipe a row

Swipe a conversation sideways to act on it without opening it.

By default:

- **Swipe left** → Archive
- **Swipe right** → Delete

Each direction can be set on its own to one of **Archive**, **Delete**, **Mark read / unread**, **Pin**, **Block**, or **Off**. You must drag most of the way across before it triggers, so an accidental nudge does nothing.

Change them in `Settings → Inbox settings → Swipe actions`, which opens a small screen with **Swipe left** and **Swipe right**.

Swiping does not work in the **Archived** folder.

---

## Unread messages

- A new message puts a **badge** on the row and bumps the number.
- Opening the chat clears it.
- **Mark all as read** in Settings clears every conversation at once.
- **Unread at top** (off by default) moves unread chats above the ones you have already read. Pinned chats still sit above everything. Turn it on in `Settings → Inbox settings`.

---

## Pinning

Pinned chats always sit at the very top, whatever else is going on.

Turn it on and off with **Pinned conversations** in Settings. Be aware: **turning the setting off unpins everything.** You then have to pin things again if you turn it back on.

---

## Archiving

Archiving is for chats you want to keep but do not want to look at every day.

To find them, tap the **archive icon** in the conversation list header. The icon only appears when **Archiving** is on in Settings.

In the Archived folder you can long-press a row to **Unarchive** it. You can still open and read these chats normally.

---

## Drafts

If you type something and leave the chat without sending, the app saves it as a draft. You will see it in the row preview, and it comes back when you reopen the chat.

Drafts are cleared once you send the message.

The redesigned layout always saves a draft. In the older layout, **Settings → Advanced → Drafts** turns this off. Doing so also means a chat with nothing in it gets tidied into Trash instead of being kept alive by a draft.

---

## Deleting

**From the list:** long-press or swipe, then **Delete**. The chat moves to **Trash** and you get an **Undo** button straight away.

**From inside the chat:** three dots → **Delete**.

Both can be undone from the snackbar. After that, the chat waits in Trash — see [Folders](https://github.com/an1ndra/Messages/wiki/Folders).

If you would rather not keep anything at all, turn on **Permanent delete** in `Settings → Advanced → Auto-delete`. Then deleting is final and nothing goes to Trash.

> Empty chats are tidied up on their own. If you open a brand new chat, type nothing, and leave, the app deletes it so your list does not fill up with blanks.

---

## Next

- [Sending Messages](https://github.com/an1ndra/Messages/wiki/Sending-Messages) — writing and replying
- [Folders](https://github.com/an1ndra/Messages/wiki/Folders) — where deleted and blocked things go
