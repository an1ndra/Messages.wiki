# Backup and Import

Your messages live only on your phone. Uninstall the app and they are gone. A backup is your way of keeping them.

---

## Making a backup

`Settings → Backup messages`

1. Choose where to save it (see below)
2. Enter a PIN of **4 to 16 digits**, or leave it blank
3. If you entered a PIN, enter it again to confirm
4. Tap the button to save

**With a PIN**, the backup is encrypted with AES-256-GCM and can move between phones. **Without a PIN**, the app warns you and saves an unencrypted copy of the database instead — readable by anyone who gets the file. Use a PIN if the file may leave the device or be shared.

**Write your PIN down somewhere safe.** The app cannot show it to you, and there is no way to recover an encrypted backup without it.

### Automatic backups

In the same dialog, **Periodic backup** saves an unencrypted copy on its own, every day or every week, to the folder you chose. Automatic backups are always unencrypted, because there is no one to type a PIN. They stop while Privacy mode is on.

If an automatic backup fails (for example, the folder is no longer reachable), the app retries a few times and records the result in the import & export log.

Automatic backups are always **unencrypted**, and they stop while Privacy mode is on. You can turn the schedule off in the same dialog, or change it between **Daily** and **Weekly** while it is on.

### If a periodic backup stops working

1. Turn **Privacy mode** off — backups cannot run while it is on
2. Re-pick the save folder in **Backup messages**; a moved, deleted, or unplugged SD-card folder breaks the permission
3. Read `Settings → Advanced → Import & export log` for the last error
4. Read `Settings → Advanced → Diagnostics` → **Backup** for the interval, last run, result, failure detail, and whether a retry is pending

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

If you are moving away from a different messaging app, `Settings → Import messages` asks which kind of backup you have:

- **Messages (.enc)** — the app's own backup
- **SMS Import / Export (.zip, .json)** — backups made by SMS Import / Export on Android
- **QUIK (QKSMS) backup** — a plain JSON backup from QKSMS/QUIK

Pick the source, then the file, then choose **Merge** or **Restore**.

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
- **Group threads.** A group message in the backup carries the whole member list and the other app's thread id, so the group comes back as one conversation with every member in it (and the generated title), not as a separate 1:1 chat per sender. Each imported message keeps who sent it.

Pictures are copied into the app's own storage, so they do not go missing.

### What does not

- **Contact names exported by the other app are ignored.** The app looks names up from your phone's contacts instead, so a number shows as a number unless you have that person saved.
- Video, audio, and other file types are not imported.
- Your app settings are not affected either way.

You get the same **Merge** or **Restore** choice. With **Restore**, your current messages are cleared first.

---

## Privacy mode and backups

While **Privacy mode** is on, the Backup row is greyed out and says *"Turn off Privacy mode to back up messages."*

Turn it off in `Settings → Privacy mode`, take your backup, and turn it back on.

---

## Exporting and the import & export log

The app does not produce a readable text or spreadsheet export. **Backup messages** is the only way to take your history out. An encrypted backup needs your PIN; an unencrypted one (manual, with a blank PIN, or any automatic backup) is a plain database file.

Every import and export is recorded in `Settings → Advanced → Import & export log`, newest first, with the outcome, how many messages were added or skipped, any conflicts, and whether it was retried. A **Clear log** button empties it.

The one exception: you can save an individual picture to your gallery using **Save image** on a selected message. It lands in `Pictures/Messages`.

---

## Next

- [Privacy and Security](https://github.com/an1ndra/Messages/wiki/Privacy-and-Security)
- [Settings](https://github.com/an1ndra/Messages/wiki/Settings)
