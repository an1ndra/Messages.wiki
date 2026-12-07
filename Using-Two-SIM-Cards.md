# Using Two SIM Cards

If your phone has two SIM cards, Messages can send from either one, and can tell you which one was used.

On a phone with one SIM, all of this is hidden and you never need to think about it.

---

## Choosing which SIM to use

There are two places to pick, and they do the same job.

### The SIM button in the chat

The quickest way. With two SIMs active, a small SIM icon appears next to the message box, with the slot number on it.

**Tap it** to move to the next SIM. It wraps around, so with two SIMs each tap switches back and forth. A short message confirms which one you are now using.

The icon stays there for the whole time you are typing — you can change your mind after you have started a message.

### The SIM list in the chat menu

Three dots in the chat → the SIM entries are listed with the carrier name, and a tick marks the one you are using.

### The default in Settings

`Settings → SIM card` — pick **Default (System)** or a specific SIM. This is what gets used when you have not chosen otherwise.

> The app needs the **Phone** permission to see your SIM cards. It asks the first time you open this setting, and the first time a chat needs to know about them.

---

## Seeing which SIM was used

Turn on **SIM indicator**.

In the redesigned layout this switch is not on the Settings screen; it is only in the older layout: turn off **`Settings → Advanced → Redesigned interface`**, then look in Settings for **SIM indicator**.

Each message in a chat then carries a small note such as `· SIM 1`, so you can see at a glance whether a message went out on the right card.

If a message was sent before you turned this on, or sent while no particular SIM was set, it shows nothing.

---

## Naming your SIMs

The app reads the carrier name from your SIM. If a card has no carrier name — some prepaid or roaming cards do not — it falls back to **SIM 1** or **SIM 2** based on the slot.

You can rename a card in your phone's own settings, and Messages will use the new name. When a card has a name, that name is what shows next to each message it sent, instead of "· SIM 1".

---

## Checking MMS on each SIM

Not every carrier enables MMS on every SIM. To check, open `Settings → Advanced → MMS support`.

The screen has two parts:

1. **MMS** — the master switch for sending pictures, video, voice notes and contacts. Turning it off removes the attach button, tray and microphone, but incoming MMS is still received.
2. **One row per active SIM** — the carrier name and what that carrier publishes:
   - **Enabled by carrier**
   - **Off on this carrier**
   - **No network on this SIM**
   - **Could not be checked**

The row may also show the SIM's country calling code and region, and its number — or *"Number not shared by carrier"* when the network withholds it, which is normal.

This reports what the carrier **declares**, not a tested MMS service. The app is offline and cannot read the system APN settings, so "Enabled by carrier" is not a guarantee. If MMS fails on one SIM and works on the other, the check tells you which side to take up with the carrier. See [Troubleshooting → Pictures, video or voice notes will not send](https://github.com/an1ndra/Messages/wiki/Troubleshooting#pictures-video-or-voice-notes-will-not-send).

## Things worth knowing

- **The choice sticks.** The SIM you pick is remembered and used for your next message, and for quick replies from notifications and scheduled messages.
- **Each message records its SIM.** So if you switch cards halfway through a conversation, the history still shows which card sent what.
- **If you take a SIM out**, the app notices and moves to one that is actually there rather than trying to use the missing one.
- **There is nothing to set up.** If the app can see two active SIMs, the switcher appears by itself.

---

## Troubleshooting

**The SIM button has not appeared**

- Check you really have two active SIMs, both enabled and not on a network that disables one
- Make sure **Settings → SIM card** lists more than one
- Grant the **Phone** permission if you declined it

**The button shows slot "0" or the wrong number**

This used to happen after taking a SIM out. It is fixed now — if you still see it, please [report it](https://github.com/an1ndra/Messages/issues) with your phone model.

**It disappeared while I was typing**

Also fixed. It used to hide as soon as you started typing, which was exactly when you most wanted to change SIM. If it still does that, please [report it](https://github.com/an1ndra/Messages/issues).

---

## Next

- [Settings](https://github.com/an1ndra/Messages/wiki/Settings)
- [Sending Messages](https://github.com/an1ndra/Messages/wiki/Sending-Messages)
