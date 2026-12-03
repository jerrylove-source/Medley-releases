# Medley releases

Installers for Medley, a local music and video library and player for Windows, and the update
feed the installed app reads. This repository holds releases only; there is no source here.

To install, download `Medley-Setup-<version>.exe` from the newest release and run it. It
installs for your Windows user only. Once installed, Medley offers each new version itself
(Settings → Updates).

The installer isn't code-signed, so the first time Windows may say "Windows protected your PC":
choose More info → Run anyway. Medley needs ffmpeg for WMA and most video
(`winget install ffmpeg`).
