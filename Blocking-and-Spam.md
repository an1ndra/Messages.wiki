# Blocking and Spam

Two different ways to make messages go away. Neither of them is automatic — you decide what to block.

> **Do not confuse the inbox "Spam" tab with the Spam & Blocked folder.** The
> **Spam** tab is just another inbox category: the chat is still in your inbox,
> still notifies you, and is only filed away from the other tabs. The
> **Spam & Blocked** folder is where messages from numbers you blocked and
> messages containing a blocked word are actually set aside. See
> [Conversations → Categories and tabs](https://github.com/an1ndra/Messages/wiki/Conversations#categories-and-tabs).

---

## Blocking a phone number

Good for one specific person or sender you never want to hear from.

### How to block

Any of these work:

- **From the list** — long-press the conversation → **Block**
- **From the chat** — three dots → **Block number**
- **From contact details** — tap the name at the top of the chat → **Block number**

You get a confirmation asking you to confirm.

### What blocking does

After you block a number:

- Their conversations leave your inbox and go to **Spam & Blocked**
- Their messages do not raise a notification or make a sound
- Their messages do not count as unread
- They are still saved, so you can read them later

> **Blocking stops messages, not calls.** The app does not block phone calls. The confirmation wording suggests otherwise, which is misleading — that is a known wording issue we are fixing.

### How to unblock

Go to `Settings → Spam & Blocked` → **Conversations** tab, then tap **Unblock** on the row.

You can also see and unblock everyone you have blocked from `Settings → Inbox settings → Blocking`, which lists the blocked numbers with an unblock action on each row.

The conversation returns to your inbox and their messages notify you normally again.

You can also unblock from the chat's three-dot menu.

### How to delete a blocked conversation

Same place, same tab — tap **Delete** on the row instead. That removes the
conversation and its blocked messages and lifts the block in one go, rather than
leaving you to unblock first and then clear the history.

To clear every blocked sender at once, use **Empty** at the top of the
Conversations tab. It asks first.

> **Delete** and **Unblock** differ in what they leave behind. Unblocking keeps
> the conversation and its history and sends it back to your inbox; Delete clears
> the conversation away. If you only want their messages to stop being caught,
> Unblock is the smaller change.

---

## Blocking words

Good for junk that comes from many different senders — promotional texts, prize scams, and so on.

### How to set it up

1. Go to `Settings → Advanced → Blocked keywords`
2. Tap **Add**
3. Type a word or phrase
4. Tap **Add** again for more

You can remove a word the same way, and **Close** when you are done.

### How matching works

- A message is caught if it **contains** any of your words, anywhere in the message
- It does not matter if it is upper or lower case
- Matching looks at the whole message, not just the start
- Blank spaces are ignored

So if you block **FREE**, a message reading "Get your FREE prize now" is caught.

### What happens to a caught message

The message is:

- Saved, so you can see who sent it
- Hidden from the conversation
- Not counted as unread
- Not notified, and makes no sound
- Listed under **Spam & Blocked → Messages**

To remove it for good, tap **Delete** on it in that folder. The delete happens
straight away and a short **Undo** bar follows, so a mis-tap is one tap to
reverse — you do not have to sit and watch the bar to be sure it worked.

To clear every caught message at once, use **Empty** at the top of the Messages
tab. It asks first.

> The keyword dialog says these messages are moved to Trash. That wording is out of date — they go to **Spam & Blocked → Messages**, which is where you will find them.

### Removing a keyword

`Settings → Advanced → Blocked keywords` → tap the remove icon next to the word.

Words you remove no longer catch anything. Messages already caught stay where they are until you delete them.

---

## Blocked words or a blocked number?

| | Blocked number | Blocked word |
|---|---|---|
| **Catches** | Every message from one sender | Messages from anyone containing your word |
| **Good for** | Someone you do not want to hear from | Junk with a different sender every time |
| **Where it goes** | Spam & Blocked → Conversations | Spam & Blocked → Messages |
| **Can I still read it later?** | Yes | Yes |
| **Does it notify me?** | No | No |

You can use both at the same time.

---

## Does the app spot spam on its own?

No. The app does not try to guess whether a message is junk. It only sets aside what you have told it to — through a blocked number or a blocked keyword.

It also does not have a list of known spam senders.

---

## Next

- [Folders](https://github.com/an1ndra/Messages/wiki/Folders) — where blocked things end up
- [Settings](https://github.com/an1ndra/Messages/wiki/Settings) — the Number blocking switch
