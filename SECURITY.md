# Security Policy

Wavoscribe for Android, iPhone and iPad. Last updated 2 January 2027.

What protects your data, and where each protection stops, written so each claim can be checked.
What data the app holds and sends is in the [privacy policy](PRIVACY.md).
The sections below name Android's own parts; what differs on iPhone and iPad is in
"On iPhone and iPad".

## The design: nothing to send

Speech is recognized on the phone. There is no server of ours and no account, and no cloud recognition
unless you set it up yourself (next section). Otherwise there is no copy of your audio or text anywhere but your device to be leaked, subpoenaed or
breached. The one other network use of the app is downloading speech models (below). On Android, Google Play's rating
card, shown rarely and only with Settings › About › *Ask for a rating* on, is drawn and sent by Google Play itself.

Some builds can also send a recording to an online service when you ask for it: on Android those whose
version ends in `-online`, on iPhone and iPad only our internal test builds. The next section is about
those builds only.

## Online recognition (experimental, off by default)

- **Off until you set it up.** A flag given when the app is built puts it in; Developer mode and your own
  key are needed too, and each recording is sent only when you tap *Send and transcribe*.
- **The key** you enter is encrypted with an Android Keystore key, or kept in the iOS Keychain on
  that device only. The app shows its last four characters, sends it only to its own service, in a
  request header, and writes it to no log. Hostile software on a rooted phone could read it.
  iOS can keep a Keychain item after its app is deleted: tap *Remove* first.
- **The connection** is HTTPS, checked against the system's certificates, and redirects are not followed.
  The copy made to send is in the app's private storage and is deleted when the request ends, or
  before the next one if the app was closed meanwhile.
- **Where it stops.** Once sent, the recording is protected by the service and your account
  there, not by the app.

## Data at rest

- Recordings (16 kHz WAV files), the history database (including the coordinates *Add location*
  keeps), the personal dictionary and the models are kept in the app's private storage. Android's sandbox keeps other apps from reading it, and Android's file-based encryption
  encrypts it while the phone is locked.
- Notes are Markdown files in the app's private storage, unless you pick a notes folder (Settings ›
  Notes › *Notes folder*). A picked folder is in shared storage: any app you allow to read it (a
  file manager, Obsidian, a sync app) can read the notes, and Android's sandbox no longer keeps them
  from other apps. The app reaches only that folder, through the access Android's folder picker
  grants, and writes only its own notes and the folders it makes there.
- Outside the Vault (below) the app does not add encryption of its own on top. Someone who can unlock your phone, or a rooted
  phone running hostile software, can read it. If that matters to you, turn off Settings › Recording ›
  *Keep recordings* and delete history you do not need; a deleted dictation waits in the Trash for
  the days Settings › Storage › *Keep deleted notes* says (30 by default) unless you empty it or turn
  that setting off.
- `allowBackup="false"`: the data is excluded from Android's cloud backup and device-to-device transfer.

## The Vault

The Vault is experimental and off until you turn it on (Settings › Developer mode › *Vault*). Notes you
move into it are encrypted by the app itself.

- **How.** The text, the recording and its word times are each an [age](https://age-encryption.org/v1)
  file with a post-quantum hybrid key (ML-KEM-768 with X25519). The Vault's secret is kept on the
  phone in two ways only: encrypted by an Android Keystore key that works only after your fingerprint,
  a face Android counts as strong, or your screen lock; and encrypted by the recovery code shown to
  you once. The app does not keep the code.
- **What moving does.** The encrypted copy is written and read back first. Then the note's `.md` file,
  its recording and its word times are deleted, copies of that recording's notes in the Trash are
  deleted, and the app's index is rewritten without the text. If the note's file can't be deleted from
  a folder you picked, nothing is moved and the app says so. Deleted files are removed as Android removes
  any file; the app cannot promise that nothing is recoverable from the flash memory with special tools.
- **When it locks.** When you leave the app, when the screen turns off, and after the idle time in
  the Vault's settings. The open Vault's screens are excluded from screenshots and the recent-apps preview.
- **Where it stops.** Copies made before the move (by a sync app, Obsidian's file history, a share or an
  export) are not touched. Text you copy or share out of the Vault is no longer protected. Anyone who
  knows your screen lock can open it unless *Open with* is *Biometrics only*. While the Vault is open its
  notes are in the app's memory, which hostile software on a rooted phone can read. The number of notes,
  their sizes and dates are not hidden. A keyboard app sees what you type; the app asks it not to learn
  from it, and the keyboard decides whether to obey.
- **Losing it.** Turning off the screen lock destroys the Keystore key (with *Biometrics only*, adding a
  fingerprint does too): then only the recovery code opens the Vault. Without both, nobody can, us
  included. Uninstalling the app or clearing its storage deletes the Vault.

## The microphone

The microphone is open only while a dictation runs. *Record in the background* (off by default) is
the only way it stays open after you leave the app, and then Android shows a notification for as
long as it does.

With Settings › Recording › *Microphone* on *Car or headset when connected* (off by default), the
audio comes over the Bluetooth hands-free link from the car or headset, the same link a phone call
uses, and is protected only as well as that link is. The link is opened when a dictation starts and
released when it pauses or stops; your audio and text are never sent the other way. If the car or headset goes away
mid-dictation, the recording stops there and what was recorded is kept.

## Model downloads

- Models come from Hugging Face over HTTPS (TLS by rustls, checked against Mozilla's root certificates built into the app) and are
  written only inside the app's model folder: a file name that would leave it is refused.
- An interrupted download resumes where it stopped.
- GigaAM v4 is downloaded as Sber's own files from their Hugging Face repository (`ai-sage/GigaAM-v4`), at a
  fixed commit. Each file is checked against a size and SHA-256 built into the app before the phone converts
  them into the model file; a file that doesn't match is deleted and refused, and the downloaded files are
  deleted once the model is made.
- A TinyASR model is downloaded as two compressed files: the model, from `alesha-pro/TinyASR-RU-IT` (RU-IT) or
  `TelegramMessenger/TinyASR` (the others), and its speech detector (Silero VAD), from `TelegramMessenger/TinyASR`,
  all on Hugging Face, at fixed commits. Each is checked
  against a size and SHA-256 built into the app before they are unpacked into the model file, as GigaAM v4's are.
- A model is data read by the speech engine, not code. The app does not run anything it downloads.

## Models you add

A model file you add yourself is untrusted input: the app cannot know who made it. Before it is kept,
the app checks that it is a GGUF file of version 3 in wavo's format, that it is a Whisper, Parakeet,
GigaAM, Moonshine or Cohere Transcribe 2 model, and that it is at most 2.5 GB; a file that fails the check is refused and
deleted, but its row, with the reason, stays in Settings › Languages and models until you delete it; the app keeps a small record there with the name you gave it and the original file's name. The file is copied into the app's own model folder and read as data by the speech
engine, which runs on the phone with the app's own permissions and nothing more. These checks are
on the file's format and size; they do not tell you that a model is accurate or that its maker can
be trusted, so add only files from sources you trust. Adding a model uses no network connection.

## On iPhone and iPad

The speech engine, the checks on models you add and the Vault's encryption are the same code as
Android's. What differs:

- **At rest.** The app's data is in its own container, which iOS's sandbox keeps from other apps, under
  iOS's default file protection: encrypted, and readable once the device has been unlocked after a
  restart. It is marked to be left out of backups; the settings, the personal dictionary among them,
  are not.
- **The Vault's key** is kept in the Keychain, on this device only, given after Face ID, Touch ID or the
  passcode (or only biometrics, if you choose that). Turning the passcode off destroys it; then only
  the recovery code opens the Vault.
- **The open Vault** locks when you leave it or the app, and after its idle time. Its screens are covered
  in the recent-apps preview, but iOS does not let the app prevent a screenshot you take.
- **Downloads** use iOS's own downloader and its TLS and trusted certificates, not rustls.
- **The microphone.** With *Record in the background* off, leaving the app drops the dictation. On, iOS
  shows its microphone indicator while it records.
- **Builds** for testers are uploaded to App Store Connect from a recorded commit, which Settings › About
  shows with the build number.

## Sharing

A recording you share goes out as a read-only content link to the one app you pick, through
Android's FileProvider; the app's folders are not exported otherwise. Shared text carries the
dictation's name, time and text — and, when *Add location* was on, the time-and-place line the text
ends with — and nothing else.

## Builds

Releases on Google Play are built from a recorded source commit, which Settings › About shows with
the build number, so a build can be traced to its exact source.

## Reporting a problem

Please report security problems privately to [info@8n1.dev](mailto:info@8n1.dev), not in a public issue. Describe what you
found and how to reproduce it; you will get a reply.
