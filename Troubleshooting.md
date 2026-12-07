# Troubleshooting

The problems people hit most, and what to do about them. If a section points at Settings, the path is the redesigned layout; the older layout has the same options under slightly different names.

---

## I am not receiving any messages

This is almost always because the app is not your phone's default SMS app. Android only delivers texts to one app.

1. `Android Settings → Apps → Default apps → SMS app`
2. Make sure **Messages** is selected
3. Force stop and reopen the app

Also check you granted the SMS permission. If you skipped it, the app cannot see anything already on the phone.

If text messages arrive but pictures do not, that is a separate MMS problem — see [Pictures, video or voice notes will not send](#pictures-video-or-voice-notes-will-not-send) and [An incoming picture never finishes downloading](#an-incoming-picture-never-finishes-downloading).

---

## I am not getting notifications

Work down this list:

1. **`Settings → Notifications`** is on
2. **Android's own permission** is granted: `Android Settings → Apps → Messages → Notifications`
3. **Not switched off for that one chat** — open the chat, tap the name, and check **Notification profile**. A conversation with its own profile can be silent or turned off in Android's settings
4. **Not blocked** — blocked numbers never notify you
5. **Privacy mode** is not expected to hide the notification itself; it only hides the sender and preview
6. **Receive sound** is separate from notifications. If notifications are not appearing at all, sound is not the problem

More detail in [Notifications](https://github.com/an1ndra/Messages/wiki/Notifications).

If notifications appear but the screen does not wake:

- `Android Settings → Apps → Messages → Notifications` and allow **full-screen / full app access** if your Android version shows it
- Check **Do Not Disturb** is not silencing the app
- Open **Advanced → Diagnostics** and read `Full-screen intent`, `Channel importance`, `Keyguard locked`, and `Wake screen for new messages`

---

## The app icon has no number, just a dot

That is your launcher's doing, not the app's.

The app publishes an unread count correctly, but plenty of launchers — including the stock Android launcher — cannot show numbers and only draw a dot. There is nothing to fix in Messages.

If you want to see a number, try a launcher that supports badges, such as **Lawnchair**.

---

## "1 category removed" keeps appearing in my settings

Android announcing that a notification channel was deleted. The app switches notification sounds by keeping each choice in its own channel and removing the ones you are not using, and Android announces every removal.

It is harmless. Tidying this up is on the list.

---

## The SIM switch button has not appeared

- Confirm you have two SIMs, both enabled
- Check `Settings → SIM card` lists more than one
- Grant the **Phone** permission if you declined it

More in [Using Two SIM Cards](https://github.com/an1ndra/Messages/wiki/Using-Two-SIM-Cards).

---

## I cannot reply to a message

Some senders use a name instead of a phone number — "A1-SRB", "MY-BANK", and so on. There is no number to reply to, so the app:

- does not show a **Reply** button on the notification
- does not show a message box in that chat
- tells you the sender cannot receive replies

This is intentional. It matches how other messaging apps handle senders with no number.

If the sender really does have a number and the app has it wrong, please [report it](https://github.com/an1ndra/Messages/issues) with a screenshot.

---

## A blocked message is not in Trash

Correct, and this surprises people. Messages caught by a **blocked keyword** go to **Spam & Blocked → Messages**, not Trash.

The wording inside the keyword dialog still says "Trash". That text is out of date and we are fixing it. Where the messages really are: `Settings → Spam & Blocked → Messages`.

---

## I blocked a number but I am still getting calls

Blocking in this app stops **messages** only. It does not block phone calls — that is an Android feature, not something the app does.

The confirmation wording suggests otherwise, which is misleading. We are fixing the wording.

---

## My messages disappeared after an app update

They are probably not gone. Check, in this order:

1. **Trash** — `Settings → Trash`
2. **Archived** — the archive icon in the conversation list header
3. **Spam & Blocked** — if you have blocking set up
4. **A category tab** — with categories on, a chat can be sitting under **Transactions**, **OTP**, or **Spam** instead of **All**. Tap **All** to see every chat at once

If they really are missing, restoring a backup is the way back. See [Backup and Import](https://github.com/an1ndra/Messages/wiki/Backup-and-Import).

---

## Restoring a backup wiped my messages

**Restore** replaces everything with the contents of the backup — that is what it is for. The other option, **Merge with existing messages**, is the safe one.

If you restored the wrong file and have no backup of what was there before, the old messages cannot be recovered. This is the one action in the app that is not undoable, so read the confirmation carefully.

---

## A text message says "Tap to retry" and keeps failing

Usually the other phone is off, out of coverage, or the number is wrong. A few things to try:

- Check the number is right
- Make sure the other phone has signal
- If you have two SIMs, try switching SIM and retrying
- Restart your phone — a genuine mobile network problem sometimes clears

For messages that are not text, see the MMS section below.

---

## Pictures, video or voice notes will not send

Picture, video, voice-note and contact-card messages are all **MMS**, and MMS needs a little more than SMS: a data connection and a carrier that runs an MMSC. Work through these in order.

### 1. Is MMS switched on?

`Settings → Advanced → MMS support` → **MMS**

If this is off, the composer has no attach button, no tray and no microphone. Turn it on and try again. Turning it off never blocks incoming pictures.

### 2. Does the carrier say MMS is available on this SIM?

On the same screen, each SIM has a verdict:

- **Enabled by carrier** — worth continuing
- **Off on this carrier** — the carrier says MMS is off for this SIM; try the other SIM or ask the carrier
- **No network on this SIM** — the SIM has no signal or no registration
- **Could not be checked** — the carrier does not publish the setting; that is not a failure by itself

### 3. Is mobile data on?

MMS rides on **mobile data**, not Wi-Fi. If mobile data is off, a picture cannot go out even when Wi-Fi is connected. Turn data on and tap the message's retry.

### 4. Is the other SIM the problem?

If one SIM sends pictures and the other does not, the failure is on that carrier or that SIM's provisioning. Use the working SIM, or ask the carrier to enable MMS on the other line.

### 5. Is the attachment too big?

Carriers cap MMS size, commonly around 300 KB. The app resizes pictures to fit the carrier's declared limits, but:

- A video or a long voice note can still be too large
- A picture the app could not re-encode may go out at its original size

Try a smaller picture, a shorter clip, or a shorter voice note. A voice note runs up to about two minutes, and less when the carrier's size cap allows less.

### 6. Is the APN right?

The APN is in Android's own settings — `Android Settings → Network & internet → SIMs → [your SIM] → Access Point Names`. A new SIM, a ported number, or a carrier update is the usual reason an APN goes stale. This app cannot read or change it; if it is wrong, every messaging app on the phone fails the same way.

### A picture went out but the other person never got it

MMS delivery is not guaranteed and the app cannot show a delivery receipt for it. Ask the other person to check their own app and network. If text messages work and pictures never do, treat it as a carrier MMS problem, not a Messages problem.

---

## An incoming picture never finishes downloading

Incoming MMS is fetched from the carrier after a small "Downloading message — your carrier is fetching it" notice. The app retries automatically, but it eventually stops rather than requesting the same message forever.

What you will see, and what it means:

| What you see | What it means |
|---|---|
| **Downloading message** | A fetch is running. Give it time; do not close the app |
| The notice disappears and the picture appears | Done |
| **Couldn't download message — Tap to try again** | Every automatic attempt failed. Tapping the notice re-arms one more round |
| Nothing at all | The announcement never reached the app, or the app is not the default SMS app |

Things to try:

1. **Turn mobile data on.** A fetch with no data does not spend an attempt; it waits for data and a background check picks it up later.
2. **Tap the "Couldn't download message" notice.** That is the only thing that clears the spent attempts. It resets the count and tries again.
3. **Wait for coverage.** The app retries after 30 seconds, then 60 seconds, up to 3 automatic attempts in total, and a background check retries up to 6 times even if you never open the app.
4. **Check the sender's carrier did not discard it.** A carrier answering "not found" means the message is already gone; no app can recover it.
5. **Make sure Messages is still the default SMS app.** Only the default app is handed the download.

If the same sender's pictures never arrive while their texts do, check `Advanced → Diagnostics` → **MMS activity**. The result code on the last download says whether the carrier refused the message, the network failed, or the download succeeded but could not be read.

---

## Only one picture of several showed up

Multi-picture MMS now imports **every** attachment as its own message row, so a message with four pictures shows four pictures rather than one picture and a note about the rest. If a picture is genuinely missing, open `Advanced → Diagnostics` → **MMS** and compare:

- `Imported: N row(s), M from multi-part MMS`
- `Provider MMS: newest multi-part #…, X part(s)`

If the provider only had one part, the sender's phone or carrier dropped the others before they reached you. If the provider has several parts but the app imported fewer, that is worth [reporting](https://github.com/an1ndra/Messages/issues) with the diagnostics report attached.

---

## Voicemail or a picture shows as an unsupported attachment

An MMS with a file type the app cannot display — a document, for example — is kept and labelled `[MMS: N additional/unsupported attachment(s) not displayed]` rather than silently dropped. The text and any pictures in the same message still show.

If the attachment matters, ask the sender to share it as a photo or a link.

---

## The category tabs are missing

`Settings → Inbox settings → Categories & rules` → turn on **Show categories**.

With tabs off, every chat is in one list. Turning them back on brings the tabs back; it does not change or delete any chat.

If the tabs are there but a chat is in the wrong one:

- Check the chat against **Personal**, **Transactions**, **OTP**, and **Spam** before assuming it is lost
- A rule you wrote for a keyword or sender always wins; open **Categories & rules** and remove the rule if it is filing the chat wrongly
- A chat is filed once. If it was filed before you added a rule, saving the rule re-files the chats it matches straight away; a chat with no matching message stays where it was

---

## I cannot find a setting

On **Advanced settings**, tap the **magnifying glass** in the top bar and type part of the name. The result shows the setting and the screen it is on; tapping it opens that screen.

A few settings that moved in the redesigned layout:

| Setting | Where it is now |
|---|---|
| **Calendar** | `Settings → Inbox settings` |
| **Emoji button** | `Settings → Inbox settings` |
| **Privacy mode** and **App lock** | `Settings` (General), not Advanced |
| **Permanent delete** | `Settings → Advanced → Auto-delete` |

---

## Periodic backup is not running

- Check **Privacy mode** is off. Backups stop while it is on.
- Check the chosen folder still exists and the app still has permission to it. If the folder was moved, deleted, or is on a removed SD card, backups fail rather than quietly going somewhere else. Open **Backup messages** and pick the folder again.
- Open `Settings → Advanced → Import & export log` to see the last attempt and its error.
- Open `Settings → Advanced → Diagnostics` and read the **Backup** section: it shows the interval, the last attempt, whether it succeeded, the failure detail, and whether a retry is pending.

Automatic backups are always unencrypted, because there is no one to type a PIN. A failed automatic backup is retried a few times and recorded in the log.

---

## Auto-delete did not delete anything yet

Auto-delete runs **the next time you open the app** after the keep period has passed. It is not a background alarm, so a phone left untouched will not clear Trash until Messages is opened again.

Also check:

- **`Settings → Advanced → Auto-delete`** → the master switch is on
- The right folder is switched on: **Deleted chats**, **Blocked messages**, or **Blocked senders**
- The keep period has actually passed. A blocked sender is aged from **the day you blocked them**, not from their newest message

---

## The screen will not let me take a screenshot

That is **Privacy mode** working. Turn it off at `Settings → Privacy mode`, take your screenshot, then turn it back on.

---

## The app asks to be my default SMS app constantly

It asks once, and then asks again later if you decline. To set it without the prompt, go to:

`Android Settings → Apps → Default apps → SMS app`

---

## The widget shows "Tap to unlock" even though the app is not locked

Check that **Privacy mode** is off in `Settings → Privacy mode`. Privacy mode locks the widget the same way App lock does. See [Home Screen Widgets](https://github.com/an1ndra/Messages/wiki/Home-Screen-Widgets).

---

## Messages feel slow, or the app is using a lot of storage

A few things that help, in order:

- **Empty Trash and Spam & Blocked** — `Settings → Trash` and `Settings → Spam & Blocked`, then **Empty**
- **Turn on Auto-delete** with a shorter keep period — `Settings → Advanced → Auto-delete`
- **Check storage in Diagnostics** — `Advanced → Diagnostics` reports free storage, database size, message count and app heap
- **Pictures are kept as references, not copies**, so the message database is usually much smaller than the phone's photo library; a huge database is usually message text, not media

If the app is slow only when opening one very long conversation, that is a scroll and render cost, not storage. Reporting the conversation's approximate message count with an issue helps.

---

## How do I report a bug

Open an [issue on GitHub](https://github.com/an1ndra/Messages/issues). The more detail the better:

- Your phone model and Android version
- What you did, what you expected, what happened instead
- Whether the app is the default SMS app, and whether you have one SIM or two
- A screenshot, if you are comfortable sharing one

There is also **Settings → Advanced → Diagnostics**, which builds a report about your phone and the app. Attaching it to an issue saves a lot of back and forth. For message problems, the **MMS activity** and **Transfers** sections are the most useful parts.

---

*Still stuck? [Ask on GitHub](https://github.com/an1ndra/Messages/issues) — someone will look.*
