# How the lock works

For people who want to know before they trust it. The short version: your password makes the key,
the key locks everything, and neither leaves your computer.

This describes the first test versions. The format may still change before 1.0. An
outside review of the encryption has not been done yet; this page will say so when it has.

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

Somebody who has the folder can see that it is an Almirah, how many files are in it, their rough
sizes, and when they were saved. Not their names or kinds.

## What it does not protect from

- **A harmful program on the computer** while your Almirah is open. It can see what you see.
- **What the computer itself writes down**, such as the swap or hibernation file. Turn on disk
  encryption in your system settings to protect that.
- **A guessable password.** The best lock does not help when the key is "password1".
- **Somebody who puts an older copy of the folder in place of yours.** Almirah notices this only on a
  computer that has seen the newer one.
- **The original files.** A file in the trash, or deleted, can often be found again by experts.

## Almirah and the internet

Your files, notes and passwords are never sent anywhere. The app talks to ktechpit.com for two
things only: its own status, and the list of our other apps.

## Found a weakness?

Please write to connect@ktechpit.com before you tell others, so that it can be mended first.
