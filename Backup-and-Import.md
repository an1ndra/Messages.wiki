# Backup and Import

Your messages live only on your phone. Uninstall the app and they are gone. A backup is your way of keeping them.

---

## Making a backup

`Settings → Backup messages`

1. Choose where to save it (see below)
2. Enter a PIN of **4 to 16 digits**
3. Enter it again to confirm
4. Tap the button to save

**Write your PIN down somewhere safe.** The app cannot show it to you, and there is no way to recover a backup without it.

### Where backups are saved

By default: **`Documents/Messages`**

You can pick a different folder the first time, and the app will remember it. If you pick a folder and it later stops working, backups will fail rather than quietly going somewhere else — go and pick the folder again.

---

## What is in a backup

Everything in the app's own database:

- All your conversations and messages
- Who sent them, and when
- Read and unread state
- Archived, pinned, and blocked state
- Drafts
- Blocked numbers
- Messages scheduled for later
- Which conversations have notifications turned off
- Which SIM each message used

### What is **not** in a backup

Worth knowing before you rely on one:

- **Your settings are not included.** Theme, sounds, blocked keywords, privacy mode, accessibility options, and your chosen backup folder are all left behind. You will need to set those up again on a new phone.
- **Pictures are not copied.** The backup keeps a reference to each picture, not a second copy of the image data.
- **Messages in Trash and Spam & Blocked** are in the backup, but restoring puts them back as normal conversations rather than leaving them filed away.

---

## How backups are protected

A backup is an encrypted file. The app encrypts it with AES-256-GCM, and your PIN is stretched into the key using PBKDF2 with 120,000 rounds.

Because the key comes from your PIN rather than the phone, **backups move between phones**. Back up on one device, reinstall on another, and the same PIN opens it.

---

## Restoring a backup

`Settings → Import messages` → choose **Messages (.enc)** → pick the file → enter your PIN.

You then get a choice of two:

| Choice | What happens |
|---|---|
| **Merge with existing messages** | Keeps what you have and adds anything from the backup that you do not already have. Safe. |
| **Restore** | **Deletes everything you have now** and replaces it with the backup. |

> **Restore wipes your current messages.** Read the confirmation carefully. It is only for moving to a new phone or recovering from a mess.

If you chose a custom backup folder earlier, the app asks you to grant access to it again.

---

## Importing from another app

If you are moving away from a different messaging app, the app can read backups made by **SMS Import / Export** on Android.

`Settings → Import messages` → **SMS Import / Export (.zip, .json)**

Two layouts are understood:

- **Version 2** — a `.zip` containing `messages.ndjson` and a `data/` folder with the picture files
- **Version 1** — a plain `.json` file

### What comes across

- The sender or recipient
- Message text
- When it was sent
- Whether you sent or received it
- Read and unread state
- Whether it was a text message or a picture message
- For picture messages, the first picture

Pictures are copied into the app's own storage, so they do not go missing.

### What does not

- **Contact names exported by the other app are ignored.** The app looks names up from your phone's contacts instead, so a number shows as a number unless you have that person saved.
- Video, audio, and other file types are not imported.
- Your app settings are not affected either way.

You get the same **Merge** or **Restore** choice. With **Restore**, your current messages are cleared first.

---

## Privacy mode and backups

While **Privacy mode** is on, the Backup row is greyed out and says *"Turn off Privacy mode to back up messages."*

Turn it off in `Settings → Advanced`, take your backup, and turn it back on.

---

## There is no "export my messages" button

The app does not produce a readable text or spreadsheet export. **Backup messages** is the only way to take your history out, and the file is encrypted by design.

The one exception: you can save an individual picture to your gallery using **Save image** on a selected message. It lands in `Pictures/Messages`.

---

## Next

- [Privacy and Security](https://github.com/an1ndra/Messages/wiki/Privacy-and-Security)
- [Settings](https://github.com/an1ndra/Messages/wiki/Settings)
