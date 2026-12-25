<p align="center"><img src="screenshots/banner.png" alt="Almirah, a locked place for private files, notes and passwords"></p>

# Almirah: encrypted vault for private files, photos, notes and passwords

Almirah is a cupboard with a lock on your own computer. Put in documents, photos, notes and
passwords, close it, and only your password opens it again. Everything stays on your computer: nothing
is uploaded.

<p align="center">
  <a href="https://snapcraft.io/almirah"><img src="screenshots/badges/snap-store.png" alt="Get it from the Snap Store" height="56"></a>
  <a href="https://github.com/keshavbhatt/almirah-packaging/releases/latest"><img src="screenshots/badges/appimage.png" alt="Download as an AppImage" height="56"></a>
</p>

<!-- screenshots:lead:begin -->
![Your private files, locked](screenshots/store/01-files.png)

<p align="center">Encrypted file vault with folders and large pictures: photos and documents, locked on this computer.</p>
<!-- screenshots:lead:end -->

## Install on Linux

On any Linux distribution with [snap](https://snapcraft.io/docs/installing-snapd):

```sh
sudo snap install almirah
```

To reach USB sticks and other drives, allow it once: `sudo snap connect almirah:removable-media`.

### AppImage

For a distribution without snap, download `almirah-<version>-x86_64.AppImage` from the
[latest release](https://github.com/keshavbhatt/almirah-packaging/releases/latest), then:

```sh
chmod +x almirah-*-x86_64.AppImage
./almirah-*-x86_64.AppImage
```

It needs nothing installed and runs on distributions from 2022 on (x86_64). It does not update itself.

## Features

- **File vault** for documents, photos, videos and music. Each locked copy is checked before
  Almirah asks what to do with the original.
- **Look at files inside**: photos, PDF documents, text, videos and sound, without an open copy on the disk.
- **Password vault** for logins, cards, passports, software keys and Wi-Fi, and types of your own.
- **Secure notes** with headings, lists and bold text.
- **One password** for everything, and a spare key for the day it is forgotten.
- **Locks itself** when nobody uses it, when the screen locks and when the computer sleeps.
- **Encrypted backup** every day to another drive, and repair from it.
- **Easy to read**: large text, clear words, dark and light.

<!-- screenshots:begin -->
| | |
|---|---|
| ![The passport and its scan together](screenshots/store/02-record.png)<br>A passport with its scan and a reminder seven weeks before it expires. | ![A vault for passwords too](screenshots/store/03-password.png)<br>Password vault for logins, cards and Wi-Fi: hidden until you ask, copied with one click. |
| ![Look at files inside](screenshots/store/04-viewer.png)<br>A photo opened inside the vault, without an unlocked copy on the disk. | ![Secure notes, light or dark](screenshots/store/05-dark.png)<br>Secure notes with headings and lists, in the dark look. |
<!-- screenshots:end -->

## Help

- [Guide](docs/guide.md): every part, step by step.
- [How the lock works](docs/how-the-lock-works.md): what is used, and what it cannot protect from.
- [Changes](CHANGELOG.md)
- Found a bug or miss something? [Open an issue](https://github.com/keshavbhatt/almirah-packaging/issues).
  Never put a password, a spare key or a private file into an issue.

## Licence

See [LICENSE](LICENSE). This repository holds the guide, the screenshots and the issue tracker; the
application's source is not published here.
