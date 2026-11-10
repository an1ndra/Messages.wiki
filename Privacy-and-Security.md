# Privacy and Security

What the app does to protect your messages, and — just as importantly — what it does not do.

---

## What this app never does

- **No internet access.** The app has no internet permission at all. Nothing it holds can be sent to a server, because there is no way to send it.
- **No account.** There is nothing to sign up for.
- **No ads, no analytics, no tracking.**

---

## App lock

Ask for your fingerprint, face, or device PIN every time the app opens.

`Settings → App lock`

You need a screen lock set up on your phone first. If your phone has none, the app will not let you turn this on.

If you turn this on and then remove your phone's screen lock, the app notices at next launch, turns App lock off, and explains why — rather than locking you out of your own messages.

---

## Privacy mode

The strictest setting. Turn it on and:

- **Screenshots and screen recording are blocked** for the app
- **Notifications give nothing away** — you see "New message" instead of the sender and the text
- **Backups are turned off** until you turn Privacy mode off again

`Settings → Privacy mode`

To take a screenshot of a conversation, turn Privacy mode off first, take it, then turn it back on.

### Home screen widgets

The two home-screen widgets refuse to hold any conversation data while App lock or Privacy mode is on: they show a lock icon and "Tap to unlock" instead. Tapping opens the app so you can unlock it. See [Home Screen Widgets](https://github.com/an1ndra/Messages/wiki/Home-Screen-Widgets).

---

## Hiding links

Messages often contain web addresses. Some are not ones you want to tap.

| Setting | Default | Effect |
|---|---|---|
| **Hide links from messages** | Off | Removes web addresses from messages so they cannot be tapped. Hides them in previews and notifications too. |
| **Highlight links** | On | Makes web addresses look tappable. |
| **Link open warning** | On | Asks you to confirm before opening one, with **Open**, **Copy link**, or **Cancel**. |

`Settings → Advanced → Link behaviour`

This is a good combination if you receive a lot of scam texts — turn **Hide links** on and the app will not even show you the address.

---

## Locking an individual message

You can hide one sensitive message inside an otherwise normal conversation.

1. Long-press the message to select it
2. Tap **⋮** → **Lock**

The message now shows as `@Lock`, both in the chat and in the conversation list. The app also skips it when you use **Select all**.

### Unlocking

Select the message again, tap **⋮** → **Unlock**, and confirm with your fingerprint, face, or device PIN.

### What this does and does not protect

Worth being clear about:

- The message **is hidden from the screen**, so nobody glancing at your phone sees it
- Unlocking **requires your authentication**, using a key held in Android's secure keystore that requires your fingerprint or PIN to use
- **The message text is not encrypted in the database.** The lock controls who can see it in the app; it is not encryption at rest

If you want your history encrypted at rest, that is what [Backup messages](https://github.com/an1ndra/Messages/wiki/Backup-and-Import) is for.

---

## The backup PIN

Your backup is encrypted with a PIN you choose, not with anything stored on the phone. That is what lets a backup move to a new phone.

Four to sixteen digits. The app will not show it to you again, and there is no reset — **keep it somewhere safe.**

---

## What is stored, and where

Everything is kept in a private database inside Android's app storage:

- Your conversations and message text
- Contact names looked up from your phone
- Blocked numbers and blocked keywords
- Your settings

Android isolates each app's storage, so other apps cannot read it. Back it up and you can encrypt it. Anything else would need the app itself to send it somewhere, and it has no way to do that.

---

## A note on trust

Because the app is open source, you can read exactly what it does. That is the strongest privacy feature here — you do not have to take our word for any of this.

- [Source code](https://github.com/an1ndra/Messages)
- [Report a problem](https://github.com/an1ndra/Messages/issues)

---

## Next

- [Backup and Import](https://github.com/an1ndra/Messages/wiki/Backup-and-Import)
- [Accessibility](https://github.com/an1ndra/Messages/wiki/Accessibility)
