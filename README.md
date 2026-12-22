# Frogmouth Log

Long microphone recordings on Windows, and transcripts made on your own PC. Free, by [Khalm Coast Labs](https://khalmcoastlabs.com/frogmouthlog/).

This is where Frogmouth Log's downloads live. The app's source code isn't public.

## Download

Go to **[Releases](../../releases)**, open the one at the top and get the file ending in **`-Setup.exe`**.

The `-win64.zip` is the same app without an installer.

## What you need

- Windows 10 (22H2) or Windows 11, 64-bit
- A microphone
- For transcription: the [Microsoft Visual C++ Redistributable (x64)](https://aka.ms/vc14/vc_redist.x64.exe). Many PCs already have it, and the app tells you if yours doesn't. Recording works without it.
- For transcription: 0.1 to 3 GB of space for a speech model, which you download once from inside the app

## Installing

Frogmouth Log isn't signed yet, so Windows may say **"Windows protected your PC"**. Click **More info**, then **Run anyway**. A PC with Smart App Control turned on may block it.

It installs for you only, so it doesn't need an admin password.

### Check your download (optional)

Each release has a `SHA256.txt` file. In PowerShell:

```
Get-FileHash .\Frogmouth-Log-1.0.0-Setup.exe
```

The result should match the line for that file.

## Privacy

Recording and transcription happen on your PC. We never receive your recordings or transcripts. [Privacy statement](https://khalmcoastlabs.com/frogmouthlog/privacy/)

## Help

Email support@khalmcoastlabs.com
