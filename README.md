<img src="gambar/wabb.png" width="72" alt="WABB logo">

# WABB for older phones

An unofficial WhatsApp client for BlackBerry 10, older Android phones and Symbian.

**[Open the download page](https://addrm.github.io/wabb/en.html)**

> **Read this first:** WABB is not an official app and is not affiliated with WhatsApp or Meta. WhatsApp may restrict or ban accounts that use it. Use it at your own risk.

## Supported phones

| Phone | File | Requirements |
|---|---|---|
| BlackBerry 10 | `.bar` | OS 10.3.1 or later, rooted |
| Android | `.apk` | Android 2.3 or later |
| Symbian Anna and Belle | `.sis` | Hacked phone. Trial version, so far only tried on a Nokia E6 with Anna |

If your BlackBerry 10 phone is not rooted, use the Android version (`.apk`) instead.

WABB signs in as a linked device, so you still need your main phone with WhatsApp.

The Android app is available in Indonesian and English. It starts in Indonesian: tap "English" on the welcome page, or change it in Settings.

## What works

| | BlackBerry 10 | Android | Symbian (trial) |
|---|---|---|---|
| Private and group chats | Yes | Yes | Yes |
| Photos, stickers and voice messages | Yes, including sound stickers | Yes, animated stickers show as still images | Yes |
| Status | Yes | View only | No |
| Answering group calls | No, notification only | No | No |

## Privacy

WABB connects directly to WhatsApp; there is no WABB server in between, and messages are stored on your phone. On BlackBerry 10 and Symbian, the app also opens the download site to check for a new version. It does not send your messages or account data there.

## Installing on Android

1. Open Settings, then Security. On Android 2.3: Settings, then Applications.
2. Turn on "Unknown sources".
3. Open the downloaded `.apk` file, then choose Install.

Browsers on older phones often cannot open secure sites. If the download fails, download the file on a computer, then copy it to the phone with a USB cable or memory card.

## Installing on Symbian

1. Make sure the phone is hacked. Without it the `.sis` file cannot be installed.
2. The Symbian browser cannot open this site yet. Download on a computer or another phone, then send the `.sis` file to the Symbian phone over USB cable or Bluetooth.
3. On the phone open Application manager, then Installation settings. Set "Software installation" to "All".
4. Open the `.sis` file, then choose Install.

## Checking that your file is genuine

Compare the SHA-256 code of your file with the code on the download page. On Windows, open Command Prompt in the download folder and type:

```
certutil -hashfile file-name SHA256
```

## What is in this repository

The download page and the ready-to-install app files. The app source code is not included.

The WABB engine, the part that connects to WhatsApp, is open source under GPL-3.0: [github.com/addrm/wabb-engine](https://github.com/addrm/wabb-engine)

---

WhatsApp, BlackBerry, Android and Symbian are trademarks of their respective owners.
