# Privacy Policy

Wavoscribe for Android, iPhone and iPad. Last updated 24 December 2026.

**The short version.** Wavoscribe recognizes your speech on your phone. Your voice, your recordings
and the text made from them never leave it unless you share them yourself. The app has no account,
no analytics, no advertising, no crash reporting and no tracking of any kind. It uses the network for
one thing only: downloading the speech models you choose, from Hugging Face.

## 1. Who this is about

Wavoscribe ("the app") is a smart voice recorder and dictation app for Android, published on Google Play as
`com.wavoscribe.app`, and for iPhone and iPad, given to testers through Apple's TestFlight; its web page is [8n1.dev/wavoscribe](https://8n1.dev/wavoscribe/). This policy explains
what the app does with your data. Contact: see section 9. Sections 2 to 4 name Android's own parts;
what differs on iPhone and iPad is in "On iPhone and iPad" after section 4.

## 2. What stays on your device

All of the following is kept in the app's private storage, which other apps cannot read, and is
never sent anywhere by the app:

- **Microphone audio.** It is recorded only while a dictation runs and is processed on the phone. With
  Settings › Recording › *Microphone* on *Car or headset when connected* (off by default), it comes
  from a connected car's or headset's Bluetooth microphone instead, as a hands-free call's would; it
  is still recorded and processed on the phone. Your audio and text are never sent to the car or
  headset; only the app's spoken phrases and whether a dictation is recording or paused may reach it
  (section 3).
- **Recordings.** With Settings › Recording › *Keep recordings* (on by default), each dictation's audio
  is saved as a WAV file so you can play it back or transcribe it again. While a dictation runs, its
  audio is written to a file on the phone as it is recorded, so a long recording doesn't fill the
  memory. Beside each kept recording the app stores when it started and when it resumed after each
  pause, to stamp turns with the time of day, and the words each model heard in it with their times,
  so *Who said what…* can tell the speakers apart without transcribing it again; both are deleted with the
  recording. Turn the setting off and only the text is kept: the file is deleted when the dictation
  ends, or the next time the app starts if it closed during one.
- **Notes.** Each dictation is a Markdown (`.md`) file: its text, and at its top when it was made,
  how long it is, the model used and an id the app recognizes it by; its name is the file's name.
  By default the files are in the app's private storage. With Settings › Notes › *Notes folder* set
  to a folder you pick (for example inside an Obsidian vault), they are written to that folder in
  your phone's shared storage instead (section 3). The app also keeps an index of its notes (their
  file names, text and the recording each belongs to) in its private storage.
- **History.** What History shows comes from those notes: the text of each dictation, its name, the
  model used, how long it took and when it was made. With Settings › Recording › *Add location* (off by default), also the phone's own position
  for each dictation — latitude, longitude and how accurate the fix was — and a line at the end of
  its text with the recording's time and those coordinates. The position is not looked up on the
  network and is deleted with the dictation.
- **Trash.** A dictation you delete in History (or with *Clear all*) is moved, with its note's text
  and its recording, to a Trash in the app's private storage, never to your notes folder. It stays
  there for the days Settings › Storage › *Keep deleted notes* says (30 by default; 7 or 90 can be
  chosen) and is then deleted. Settings › Storage › *Trash* restores a dictation or deletes it at
  once, and *Empty trash* deletes them all. With the setting *Off*, a deleted dictation is deleted
  at once and nothing goes to the Trash.
- **Vault.** With the experimental Settings › Developer mode › *Vault* on (off by default), a note you move to
  the Vault is kept, with its recording, encrypted in the app's private storage, and its plain copies in
  the app and in your notes folder are deleted, along with any in the Trash. It opens with your
  fingerprint, face or screen lock, which Android checks: the app only learns that you were recognized
  and never receives your biometric data. Copies another app made earlier are not touched. The details
  are in the [security policy](SECURITY.md).
- **Local LLM models and chat (optional Developer mode).** If you unlock Developer mode and enable *Local LLMs*, any language model you download is stored in the app's private storage until you delete it. The prototype chat and its read-only Markdown note tools run entirely on the phone; chat messages are kept only in memory and cleared when you clear the chat or close the app. When a picked notes folder is configured, the local LLM's read-only tools can read Markdown (`.md`) files inside that folder (skipping hidden `.` folders) to answer your questions on-device; nothing is written or sent over the network.
- **Downloaded models**, your personal dictionary and your settings.
- **Model files you add.** A speech model file you add yourself (Settings › Models › *Add a model…*, or
  *Open with* / Share from another app) is copied into the app's private storage, with the name you
  give it, and stays there until you delete it. The file you picked stays where it was; the app does
  not change or delete it. A file that fails the app's check is deleted from the app, but a small
  record stays in Settings › Models, with the name you gave it, the original file's name and the
  reason, until you delete it. Adding a model uses no network connection: you download the file yourself,
  with your own browser.

The app sets `allowBackup="false"`, so none of this is copied into Android's cloud backup.

## 3. What leaves your device, and when

| Data | Goes to | When |
|---|---|---|
| A request for a model file (the file's name; your IP address, as with any download) | Hugging Face (`huggingface.co`) | Only when you tap *Download* for a speech model in Settings › Models, for the speaker model *Who said what…* uses to tell speakers apart (NVIDIA's Nemotron 3 Diarization), downloaded once, or for an optional local language model in Settings › Local LLMs (Developer mode). No audio, text, notes or identifier of yours is sent. |
| Text (which ends with the location when *Add location* was on) or a recording you share | The app you pick in Android's share sheet | Only when you tap *Share as text* or *Share the audio* in a card's ⋯ menu in History, or *Share text…* in the Vault. The app you choose then handles it under its own policy. |
| Your notes (the `.md` files, with their text, date, length, model and place when *Add location* was on) | The folder you picked in Settings › Notes › *Notes folder*, in your phone's shared storage | Only when you pick a folder there (off by default: the notes stay in the app's private storage). Other apps that can read that folder — Obsidian, a file manager, a sync app — can read the notes and may copy them elsewhere, for example to their cloud, under their own policies. Wavoscribe itself sends nothing over the network. |
| An `.m4a` copy of a recording | The place you pick in Android's file picker (for example Downloads or a cloud drive's folder) | Only when you tap *Save audio as…* in a card's ⋯ menu in History. The file is made on the phone; what happens to it there is up to that place's app. |
| Text you copy | Android's clipboard | Only when you tap *Copy*, tap a dictation in History, or choose *Copy the text* in the Vault (or *Copy the code* for its recovery code). Other apps you use may read the clipboard. |
| Whether a dictation is recording or paused (no title, no text, no audio) | Android, which passes it to a connected car or headset | Only while a dictation runs with *Record in the background* on, so the steering wheel's or headset's play/pause button can pause and resume it. |

Hugging Face's handling of download requests is described in
[its privacy policy](https://huggingface.co/privacy). The downloads use HTTPS.

Nothing else is sent: no audio, no transcripts, no usage statistics, no device identifiers. The
"Start recording" shortcut on the app's icon only opens the app; it sends nothing. *Website* and *Privacy*
in Settings › About open a page in your browser when you tap them; the app adds nothing about you to the link.

## 4. Permissions

- `RECORD_AUDIO` — to hear you while a dictation runs. The microphone is never opened at any other time.
- `INTERNET` — only to download speech models (section 3).
- `MODIFY_AUDIO_SETTINGS` — only with Settings › Recording › *Microphone* on *Car or headset when
  connected*: to record from a car's or headset's Bluetooth microphone while a dictation runs. Using it
  may pause the car's music, as a call would.
- `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MICROPHONE`, `POST_NOTIFICATIONS` — only with Settings ›
  Recording › *Record in the background* (off by default): they keep a dictation going after you leave
  the app, and show a notification with its time and pause and stop while it does.
- `ACCESS_COARSE_LOCATION`, `ACCESS_FINE_LOCATION` — only with Settings › Recording › *Add location*
  (off by default): when a dictation starts, to put the coordinates in its text and history. The app
  does not use the location in the background.
- `USE_BIOMETRIC` — only for the Vault: to show Android's own fingerprint, face or screen-lock prompt.

## On iPhone and iPad

The iPhone and iPad app does the same work on the device and, like the Android app, uses the network
only to download the speech models you choose, from Hugging Face. What differs:

- **Storage.** Recordings, notes, history, the Trash, the Vault and the models are in the app's own
  container, which other apps cannot read, and are marked to be left out of iCloud and computer
  backups. Your settings, the personal dictionary among them, are in iOS's standard settings
  storage, which your device's backups, iCloud's included, may contain.
- **Notes folder.** A folder you pick (off by default) is reached through iOS's folder picker. If it is
  in iCloud Drive or another cloud's folder, that service copies the notes under its own policy.
- **Sharing and copying.** Text and audio go to the app you pick in iOS's share sheet, and an `.m4a`
  copy to the place you pick in Files. Text you copy goes to iOS's clipboard, which Apple's Universal
  Clipboard may hand to your own nearby devices; text copied in the Vault is kept to this device.
- **Permissions.** Microphone: to hear you while a dictation runs. Location, while the app is in use:
  only with *Add location* (off by default). Face ID: only for the Vault; iOS checks your face or
  finger and the app never receives biometric data.
- **Recording in the background** (off by default) uses iOS's audio background mode, and iOS shows its
  microphone indicator. While a dictation runs, a Live Activity on the Lock Screen and in the Dynamic
  Island can show its time and whether it is paused, never its text.
- **Siri and Shortcuts** can start, pause, resume and stop a dictation. What you say to Siri is
  handled by Apple, under its policy; the dictation itself is not sent to Siri.
- **TestFlight.** If you test the app through TestFlight, Apple collects crash reports and usage
  information about the test build, and any feedback you send, and shows them to us, as
  [Apple describes](https://www.apple.com/legal/privacy/data/en/testflight/). The app itself adds
  nothing to them.
- **Deleting.** Deleting the app removes everything in its container, the Vault included; notes in a
  folder you picked stay there.

## 5. What we do not do

- No accounts and no sign-in
- No analytics, advertising or tracking SDKs, and no advertising identifiers
- No crash reporting or telemetry in the app (TestFlight, Apple's, has its own: see "On iPhone and iPad")
- No cloud speech recognition: every model runs on the phone
- We do not collect, sell, rent or share personal data, because the app sends us none

## 6. Retention and deletion

Everything is on your phone and stays until you delete it. Delete a dictation from History and its
note's file, with its audio file when no other version of the recording uses it, moves to the Trash
(section 2), which deletes it after the days you chose (30 by default), or at once with *Keep deleted
notes* off or *Empty trash*. Models, including the
ones you added, can be deleted in Settings › Models; for a model you added, the original file you
picked is not touched. Clearing the app's storage in Android's settings, or uninstalling the app,
removes all of it, the Vault included, except notes in a folder you picked: those are yours, in shared storage, and stay
there until you delete them. We hold no copy, so there is nothing for us to delete.

## 7. Children

The app is not directed at children under 13, and it collects no personal data from anyone.

## 8. Changes

If this policy changes, the new version is published at this address with a new date at the top. A
change to what leaves the device will be stated in the app's release notes too.

## 9. Contact

Questions about this policy: [info@8n1.dev](mailto:info@8n1.dev).
