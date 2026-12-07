# Folders

Everything the app files away, and where to find it.

Open **Settings** by tapping your avatar at the top right of the conversation list. **Trash** and **Spam & Blocked** are both there.

---

## The quick picture

| Folder | What is in it | How to open it |
|---|---|---|
| **Inbox** | Your normal chats | The app's home screen |
| **Archived** | Chats you archived | Archive icon in the list header |
| **Trash** | Things you deleted | Settings → Trash |
| **Spam & Blocked** | Blocked numbers and blocked words | Settings → Spam & Blocked |

**Drafts are not a folder.** A draft stays on the conversation itself.

---

## Inbox

This is the main list. New messages land here, get an unread badge, and raise a notification.

With **Show categories** on, the inbox splits into tabs — **All**, **Personal**, **Transactions**, **OTP**, and **Spam**. A chat filed under another tab is still in the inbox; tap **All** to see everything. See [Conversations → Categories and tabs](https://github.com/an1ndra/Messages/wiki/Conversations#categories-and-tabs).

---

## Archived

Chats you chose to tidy away without deleting. They still receive messages, they just are not in your main list.

Open them with the **archive icon** at the top of the conversation list. That icon only shows if **Archiving** is switched on in [Settings](https://github.com/an1ndra/Messages/wiki/Settings).

Long-press a row to **Unarchive** it. Swiping does not work in this folder.

---

## Trash

Trash has two tabs.

### Trash → Conversations

A whole chat arrives here when you delete it — from the list, from inside the chat, or by swiping it away.

You can:

- **Restore** — puts the chat back in your inbox, with all its messages
- **Delete forever** — removes it for good, no going back
- **Empty Trash** — wipes everything in Trash at once

A manual chat shows the **date it was deleted**. If the chat was put in Trash by the keyword blocker, it is labelled **Keyword**.

**Trash empties itself after 30 days.** The app clears out old trash the next time you open it, so you do not have to think about it.

The auto-delete icon in the top right of this screen changes how long that is — 7, 30, 90, or 365 days. See [Auto-delete](https://github.com/an1ndra/Messages/wiki/Settings).

> If you turn on **Permanent delete** in `Settings → Advanced → Auto-delete`, deleting skips Trash entirely and cannot be undone.

### Trash → Messages

This tab holds **individual messages** you deleted from inside a chat, rather than whole conversations.

You can restore them or delete them forever. Unlike conversations, these stay until you remove them yourself.

> Messages that were blocked by a keyword are **not** here. They go to **Spam & Blocked → Messages** instead.

---

## Spam & Blocked

This is where anything the app set aside for you ends up. It has two tabs.

It does **not** try to work out what spam means on its own — it only holds things you told it to hold, using either of these:

- **A number you blocked** — see [Blocking and Spam](https://github.com/an1ndra/Messages/wiki/Blocking-and-Spam)
- **A word you blocked** — any incoming message containing that word

### Spam & Blocked → Conversations

Whole conversations from numbers you have blocked.

Blocked messages are stored, so you can still read them later, but they:

- do not appear in your inbox
- do not count as unread
- do not raise a notification

Tap a row to open the conversation. Each row has two actions:

- **Unblock** — let that number through again and send it back to your inbox
- **Delete** — remove the conversation and its blocked messages, and lift the block

### Spam & Blocked → Messages

Single messages that contained a word you blocked, from a sender you have **not** blocked.

The message is kept and you can see who it was from, but it is hidden from the chat, it does not count as unread, and it does not notify you.

Tap **Delete** to remove it. A short **Undo** bar follows, so a mis-tap is one tap to reverse.

> The keyword dialog in Settings says these go to Trash. That wording is out of date — they go to **Spam & Blocked → Messages**, which is where you will actually find them.

### Emptying the folder

**Empty** sits in the top bar while a tab has something in it. It clears the tab
you are looking at and nowhere else — **Empty** on Conversations lifts every
block, **Empty** on Messages deletes every caught message. Both ask you to
confirm first, and neither can be undone.

---

## Which folder should I use?

| I want to… | Use |
|---|---|
| Hide a chat without losing it | **Archive** |
| Get rid of a chat, but be able to undo it | **Delete** — it goes to Trash for 30 days |
| Get rid of a chat forever, right now | **Delete** with **Permanent delete** on |
| Remove just one message | Long-press it → **Delete** — it goes to Trash → Messages |
| Stop one number bothering me | **Block** the number |
| Stop messages containing a word | Add a **blocked keyword** |
| Start fresh from a backup | [Restore](https://github.com/an1ndra/Messages/wiki/Backup-and-Import) |

---

## Next

- [Blocking and Spam](https://github.com/an1ndra/Messages/wiki/Blocking-and-Spam) — setting up the blocking
- [Settings](https://github.com/an1ndra/Messages/wiki/Settings) — changing how long Trash keeps things
