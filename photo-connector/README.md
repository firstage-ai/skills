# Firstage Photos for Claude

A Claude desktop app extension that lets Claude read the photo folders you choose and upload the photos you agree to into your own Firstage library. With the Firstage connector in the same chat, Claude can then make a photobook draft from them.

It works in the Claude desktop app on macOS, where Firstage installed it and uploaded a folder of photos on 2026-12-13. Windows is untested. The step-by-step guide is at https://docs.firstage.ai/en/ai/connect/#photo-connector.

## Install

1. Download [firstage-photos.mcpb](https://github.com/firstage-ai/skills/releases/latest/download/firstage-photos.mcpb) from the latest release.
2. In the Claude desktop app, open Settings → Extensions → Advanced settings, choose Install Extension and pick the file.
3. Choose Install. The bundle is not code-signed yet, so Claude says the extension is unsigned; check that you downloaded it from this repository's release, then go on.
4. Under Photo folders, choose one or more folders. Claude can read only these folders and the folders inside them.
5. If the extension shows Disabled, switch it to Enabled.
6. In a new chat, ask Claude to connect to Firstage. On the Firstage page that opens in your browser, check the Firstage account, switch on Uploading photos and choose Allow.
7. Ask Claude to tell you how many photos a folder holds and to upload them once you say yes.

Done when Claude says how many photos it uploaded and they show in your Firstage photos by the date they were taken. Asking again reports them as already in Firstage.

## What it sends and what it never does

- Claude gets file names, capture dates and sizes. No GPS coordinates, image data or upload address reaches Claude; the extension sends the original files straight to your private Firstage storage.
- It uploads only the photos you agreed to, skips photos your library already holds, and keeps new photos private to you.
- It never changes, moves or deletes a file on your computer, and never deletes a photo in Firstage.
- The Firstage connector you add with `https://api.firstage.ai/mcp` uploads nothing. Only this extension uploads photos.
- Sign-in happens on the Firstage page in your browser. The sign-in is kept in the macOS keychain item "Firstage Photos sign-in"; removing the extension leaves it, so delete that item in Keychain Access to end it on this computer.

[manifest.json](./manifest.json) is the extension's MCPB manifest: its tools, the folder setting and the platforms it declares.

## Privacy and support

- Privacy policy: https://firstage.ai/en/legals/privacy
- Support: contact@firstage.ai
