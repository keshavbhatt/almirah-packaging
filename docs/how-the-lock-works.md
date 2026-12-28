# How the lock works

For people who want to know before they trust it. The short version: your password makes the key,
the key locks everything, and neither leaves your computer.

This describes Almirah 1.0 and later. An Almirah made with 1.0 can be opened by every later version.
Nobody outside has reviewed the encryption yet; this page will say so when somebody has.

## What is used

Nothing home-made. The encryption comes from [libsodium](https://libsodium.org), an open library that
many programs use.

- **Your password** goes through Argon2id with a random salt. This is slow and needs a lot of memory
  on purpose, so that guessing is slow for everybody.
- That opens the **main key**, 256 random bits. Because only this key locks the content, you can
  change the password without locking every file again.
- **The spare key** is random too, and opens the same main key by itself.
- **Everything inside** is locked with XChaCha20-Poly1305. Names, folders, dates, notes and
  records are locked the same way as the content. A changed or damaged piece is noticed and not shown.

## What can be seen without the password

Somebody who has the folder can see its name and that it is an Almirah, how many files are in it,
their rough sizes, when and how often it was saved and from how many computers, whether it has a
spare key, and whether it is open now. Not the names or kinds of the files, and nothing of what is
in them.

## What it does not protect from

- **A harmful program on the computer** while your Almirah is open. It can see what you see.
- **What the computer itself writes down**, such as the swap or hibernation file. Turn on disk
  encryption in your system settings to protect that.
- **A guessable password.** The best lock does not help when the key is "password1".
- **Somebody who puts an older copy of the folder in place of yours.** Almirah remembers on each
  computer what was open there last, and tells you when an older one is in its place. It cannot know
  this on a computer that never had the newer one, after its settings were lost, or when the folder
  was moved by hand.
- **An old password together with an old copy.** Somebody who has a copy from before you changed the
  password, and knows the old password, can open that copy. With it they can also open a newer copy.
  When a password became known, change it, then choose "Make a new lock" in Settings, under
  "Password and key". Everything is locked again with a new key, so the old password with the old
  copy does not open what you add or change afterwards. The copy they already have stays open to
  them: change the passwords that were in it. Backups made before still have the old lock.
- **The original files.** A file in the trash, or deleted, can often be found again by experts.

## Almirah and the internet

Your files, notes and passwords are never sent anywhere. The app talks to ktechpit.com for two
things only: its own status, and the list of our other apps.

## Found a weakness?

Please write to connect@ktechpit.com before you tell others, so that it can be mended first.
