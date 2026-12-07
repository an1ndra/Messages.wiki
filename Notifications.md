# Notifications

---

## The basics

When a message arrives you get a notification showing who it is from and what it says.

To turn notifications on or off for the whole app:

`Settings → Notifications`

The app also needs Android's own permission for notifications. If you declined it when asked, you can grant it at:

`Android Settings → Apps → Messages → Notifications`

On Android 13 and newer the app asks for this the first time you open it.

---

## The notification itself

A notification can show you:

- **Who it is from** — their saved contact name, or the number
- **What it says** — the message text
- **Reply** — type a reply without opening the app
- **Mark as read** — clears the unread count without opening the chat

Tap the notification itself to open the conversation.

> **Reply is not offered** for senders with a name instead of a number, such as "A1-SRB" or "MY-BANK". There is no number to reply to, so the app leaves the option out rather than showing one that cannot work.

### Expanding a notification

Pull the notification down to expand it and you see the missed messages as a
list rather than one long wall of text. Android rebuilds the notification every
time a message arrives, so the list keeps up to five lines.

The list holds **only what you have not read yet**, and only what that person
sent:

- Your own replies are never in there.
- Messages you have already read drop out, so a chat you glanced at does not
  keep replaying its backlog.
- The sender is named in the header, so a list of five lines from one person is
  never anonymous.

Each person's conversation gets its own notification, so a busy group and a
quiet friend do not overwrite each other, and dismissing one leaves the others
alone.

---

## Changing notifications for one person

Messages does not keep its own per-chat mute. Instead, each conversation can own its own Android notification channel, which you then control in Android's settings (sound, vibration, priority, or silence).

1. Open the chat
2. Tap the name at the top
3. Turn on **Notification profile**

A switch appears. While it is on, tapping the row opens Android's settings page for that conversation, where you can make it silent, change its sound, or turn it off entirely. While it is off, there is no channel for that chat and it uses the category default.

Turning it off again removes the chat's own channel and it goes back to the shared one.

> The app keeps no second switch of its own, so the channel you tune in Android's settings is the one that decides — there is nothing to disagree with.

---

## The app icon badge

The number on the Messages icon counts **chats you have not read**, not individual messages.

So three unread messages from one person show as **1**. Three unread people show as **3**.

The count only moves for messages you have not seen. If you are already reading
the chat when a message arrives, it is marked read on arrival and the badge
stays where it was — you can watch a conversation you have open without the
number climbing.

> If your launcher only shows a dot instead of a number, that is the launcher's own choice. Some launchers cannot show numbers at all. If you want to see a number, try a launcher that supports badges, such as Lawnchair.

---

## Sounds

Sounds are split into two layers.

| Where | What |
|---|---|
| `Settings → Advanced → Notifications → Send sound` | Plays a sound after you send a message |
| `Settings → Advanced → Notifications → Receive sound` | The on/off switch for incoming sounds. Off makes incoming notifications silent, but they still appear |
| `Settings → Advanced → Notifications → Manage in system settings` | Opens Android's channel page, where you set the sound, vibration and priority for each category (messages, group messages, and so on) and for any conversation that has its own profile |

To silence incoming notifications completely, turn off **Receive sound**. You will still see them — they just arrive quietly.

To silence everything, turn off **Notifications** in Settings.

### Buttons on the notification

Each notification can show **Reply**, **Mark as read**, and **Delete** buttons. You can switch each one off in `Settings → Advanced → Notifications`. Reply is never offered for senders with a name instead of a number, such as "A1-SRB" or "MY-BANK", because there is no number to reply to.

### Suggested replies

**`Settings → Advanced → Notifications → Suggested replies`**

Off by default. When on, the app offers up to three one-tap replies above the message box and on the notification. The phrases are fixed and chosen on the phone by matching the incoming message — a question gets **Yes** / **No**, thanks gets **You're welcome** / **No problem**, and a plain statement gets nothing. There is no model and no network involved.

A wrong suggestion is worse than none, which is why this is opt-in. Turning it off removes both the chips above the composer and the buttons on the notification.

### Bubbles

`Settings → Advanced → Notifications → Close bubble with Back` decides what Back does in a chat bubble: close the bubble, or return to the chat list and leave it open. Whether bubbles are offered at all is Android's own setting, reachable from `Settings → Bubbles`.

---

## Privacy mode and notifications

With **Privacy mode** on, notifications stop giving anything away. Instead of the sender and the message, you get:

- Title: **New message**
- Body: **You have a new message**

Find it at `Settings → Privacy mode`.

Android also hides notification content on your lock screen according to your own system setting.

---

## Why am I not getting notifications?

Work through these in order:

1. **Is the app switch on?** `Settings → Notifications`
2. **Did Android let the app notify you?** `Android Settings → Apps → Messages → Notifications`
3. **Is it off for this one conversation?** Chat → tap the name → **Notification profile**
4. **Is Privacy mode on?** That hides the content, but you should still get a notification.
5. **Did you block the sender?** Blocked numbers do not notify you at all.

If none of that helps, see [Troubleshooting](https://github.com/an1ndra/Messages/wiki/Troubleshooting).

---

## The "1 category removed" message

You may see Android's own message saying a notification category was removed.

The app keeps its notification sounds in two Android channels per category (sound on, and sound off), and deletes the one it is not using. Android announces each deletion, which is where the message comes from. You will see it once, when you toggle **Receive sound**, or when the app cleans up channels from an older version on first launch.

It is harmless. Nothing is lost.

---

## Next

- [Blocking and Spam](https://github.com/an1ndra/Messages/wiki/Blocking-and-Spam) — stopping notifications from certain people
- [Privacy and Security](https://github.com/an1ndra/Messages/wiki/Privacy-and-Security)
