# Milo for Google Meet

Milo is a desktop voice companion. Give it a short brief, bring it into Google Meet and decide when it can speak.

## Download Milo

| Computer | Installer |
| --- | --- |
| Mac with Apple silicon | [Apple Silicon DMG · 0.1.0](https://github.com/classytic/milo-app/releases/download/v0.1.0/Milo-macOS-arm64-0.1.0.dmg) |
| Mac with an Intel processor | [Intel DMG · 0.1.0](https://github.com/classytic/milo-app/releases/download/v0.1.0/Milo-macOS-x64-0.1.0.dmg) |
| Windows x64 | [Windows installer · 0.1.1](https://github.com/classytic/milo-app/releases/download/v0.1.1/Milo-Windows-x64-0.1.1.exe) |

[Windows release notes and checksum](https://github.com/classytic/milo-app/releases/tag/v0.1.1) · [Mac release notes and checksums](https://github.com/classytic/milo-app/releases/tag/v0.1.0) · [Setup guide](https://classytic.com/milo/guide) · [Report a problem](https://github.com/classytic/milo-app/issues/new/choose)

**Mac preview · macOS 13 or later.** Open Apple menu → [About This Mac](https://support.apple.com/en-us/116943) to check your chip. Install Google Chrome in `/Applications`. Open the DMG and drag Milo to Applications. Both Mac apps are signed by Classytic LLC with a Developer ID and notarized by Apple. The 0.1.1 Meet fix is currently available for Windows only. Mac 0.1.0 may show the Windows update notice.

**Already downloaded the original Mac preview?** If macOS blocked Milo, quit the app and download the DMG again. The version is still 0.1.0. Compare the [Mac checksums](https://github.com/classytic/milo-app/releases/download/v0.1.0/macOS-SHA256SUMS.txt) before replacing the old copy in Applications. If you still see a warning, follow [Apple’s guidance](https://support.apple.com/en-us/102445).

**Windows 0.1.1.** If Milo left right after admission or stayed in the lobby while you were already in the call, quit Milo and install the update. Your profile, key and Pro activation stay on this computer. The installer is unsigned. Windows may display an unknown publisher warning. Follow your device policy. Linux has no installer yet.

## Your first call

<img src="media/setup.png" width="300" align="right" alt="Choose a name, voice and optional personality in Milo setup">

1. Install Google Chrome and Milo. You can choose **Set up later → Try controls** without a key.
2. Choose a name and voice. Under **Connect Gemini**, open [Google AI Studio](https://aistudio.google.com/apikey). Stop screen sharing before copying your key. Choose **Check and save**. [Watch the illustrated setup guide](https://raw.githubusercontent.com/classytic/milo-app/main/media/setup.mp4).
3. Try a direct voice call. Your mic stays off until you start. Direct calls have no Milo timer or local transcript.
4. Ask everyone for permission before bringing Milo into a meeting. Add a brief, paste a Meet link and choose how to join. Some meetings block guests. Sign in to Google in Milo’s separate Chrome profile if needed. On Mac, press **⌘Q** with Milo’s Chrome active. On Windows, close the sign-in window before joining.
5. Choose **My cue** and press **Respond now** to speak. Try **By name** for direct questions or **Auto** for questions from the room. Press **Esc** to stop a reply and switch to **Listen only**. Use **Leave** to stop sharing the meeting with Milo.

Each free meeting lasts five minutes from audio readiness, with no daily limit. Only Milo leaves at the limit. Google’s quotas and charges can apply separately. [Milo Pro](https://classytic.com/milo#pricing) removes the meeting timer for USD 5 per month or USD 49 per year.

<br clear="right">

## See Milo in action

[**One quick call** · 14 seconds](https://raw.githubusercontent.com/classytic/milo-app/main/media/friday.mp4) · [Captions](media/friday.vtt)

What do six people spend on a half-hour Friday meeting over a year? A fictional conversation with generated actors and voices.

[**Four ways to speak** · 12 seconds](https://raw.githubusercontent.com/classytic/milo-app/main/media/modes.mp4) · [Captions](media/modes.vtt)

See the four controls in practice mode with Gemini narration.

## Ask about a shared screen

Before joining, open **Settings → Access** and enable **Ask about one Meet frame**. In the call, choose **Ask privately → Meet frame**. Review the still image, then type a question and choose **Ask**. Only this step sends the frame and your question to Gemini. Anyone visible in the frame may be included. Auto mode alone only listens to the call.

The answer appears privately. To share a short answer, choose **Edit as spoken cue**, review it and press **Respond now**.

## What gets shared

Gemini receives audio, available speaker hints, instructions and the context you select, even in Listen only. Google may use free-tier data to improve its products. Use a project appropriate for your meeting. Optional transcript reviews, image questions and web searches share the selected content with Google. Speaker labels and answers can be wrong.

Meet transcripts are plain-text files on your computer when saving is enabled. Manage them and optional six-month cleanup under **Settings → Access**. Milo uses OS encryption for the key when available and otherwise keeps it only for the session.

## Help

Use [Issues](https://github.com/classytic/milo-app/issues) for reproducible bugs and ideas. Issues are public. Never post a key, meeting URL, names, transcript, payment details, or an unredacted screenshot. Contact info@classytic.com privately for security reports. This repository hosts downloads and support materials.
