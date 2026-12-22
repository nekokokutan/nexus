<p align="center"><img src="media/banner.png" alt="7ZONE Nexus, a free After Effects panel" width="100%"></p>

<h3 align="center">A free After Effects panel for animators and editors who are tired of switching apps.</h3>

<p align="center">
  Most of an animator's day isn't animating. It's hunting references, reading the client's PDF,<br>
  converting a video, writing subtitles, renaming layers, fixing eases. Nexus puts all of that in one panel.
</p>

<p align="center">
  <a href="../../releases/latest"><img src="media/download.png" alt="Download Nexus" width="360"></a>
</p>

<p align="center"><b>✦ New in 2.7:</b> an optional <a href="#-is-it-safe">7ZONE account</a>. Your layout, favorites and presets come back on any PC. 2.7.1 makes the installer safer, so <b>use the latest one</b>.</p>

<p align="center"><sub>Windows showed a warning? <a href="#-is-it-safe">It's not a virus, here's why</a>.</sub></p>

<p align="center"><b>Free · Windows 64-bit only · After Effects 2024 and 2025 · English and Portuguese</b> · about 500 MB</p>

<p align="center"><a href="../../releases/latest">All downloads</a> · <a href="https://7zone.com.br/help">Help</a></p>

<br>

<p align="center"><img src="media/ease.gif" alt="Eases you can drag" width="100%"></p>
<p align="center"><img src="media/search.gif" alt="Every tool, one search" width="100%"></p>
<p align="center"><img src="media/tabs.gif" alt="A studio in one panel" width="100%"></p>

<p align="center"><img src="media/highlights.png" alt="40+ animation tools, browser and downloads, docs side by side, subtitles, media tools, render in the background, audio mixer, notes time and games, free" width="100%"></p>

<details>
<summary><b>Everything that's inside</b></summary>

- **Tools (40+)**: an ease graph you drag, keyframe helpers, expressions with controls (overshoot, bounce, wiggle, pendulum, loop…), on-screen controllers, 72 text animation presets, rename, align, palettes, export to GIF / MP4 / WebM.
- **Browser**: tabs, bookmarks, ad blocker. Right-click an image to drop it in the project. Download video or audio from most sites straight into the project folder (only download what you have the rights to).
- **Docs**: PDF (highlight, draw, write), Word, images, video. Two panes side by side to compare versions. Built-in image editor with PSD support.
- **Subtitles**: transcribe locally (nothing leaves your PC), fix the text, then create animated captions in 10 styles.
- **Media**: convert video and audio, cut silences, clean a voice, split vocals, remove backgrounds, upscale 2x to 4x.
- **Render**: a render queue in a separate process, so you keep working while it renders. Discord alerts when it's done.
- **Audio**: a small mixer inside AE: tracks, 29 effects, AI noise reduction, and cutting pauses and retakes from the transcript.
- **Notes, Time, Games**: project notes with timecode links, real time tracking per project, and 26 games, most of them teaching After Effects.

</details>

## ✦ Install

1. Save your project and close After Effects.
2. Download `7ZONE-Nexus-Setup.exe` from **[Releases](../../releases/latest)** and run it. Windows asks for permission because a small helper plug-in goes into the After Effects folder.
3. Open After Effects and go to **Window › Extensions › 7ZONE Nexus**. It opens in the language you picked in the installer, and a short setup helps you choose your tabs.

Run the same installer again to repair, do a clean install or uninstall. A clean install keeps your presets and palettes. Not sure what something in the panel does? Rest the mouse on it, or press and hold.

**Why is it so big?** The AI models (subtitles, background removal, depth, upscale) and FFmpeg, the video converter, come inside. That's why those tools run on your PC instead of on a website.

The setup also offers free trials of our [paid plug-ins](https://github.com/nekokokutan/ae-plugins). They're optional and start unticked. Nexus also comes with every [7ZONE plug-in pack](https://nekokokutan.gumroad.com/l/7zone_plugins_ae). Nexus itself is free: no account needed, no activation. Made for After Effects 2024 and 2025, no macOS version.

## ✦ Is it safe?

- **Who makes it:** Neko_Kokutan, under the name 7ZONE. Nexus is closed source, so the code isn't on this page.
- **What goes online:** the browser, downloads and update checks. Subtitles, background removal, upscale and noise reduction run on your PC. The 7ZONE account is optional: it keeps your layout, favorites, presets and options and brings them back on any PC. You sign in with a code sent to your email, no password. They're locked on your PC before they go up, and we can't open them. Save your recovery code: without it, or another signed-in PC, that copy can't be recovered. Signing in with Discord is optional too, for Games, alerts and the phone panel. If you click **Send feedback**, your message goes through our server to our Discord, where everyone can read it, without your name or email.
- **Error reports:** if something breaks, Nexus sends a report to 7zone.com.br by itself: the error, the last buttons you clicked, your app and After Effects versions, your PC specs, your screen size, whether our paid plug-ins are activated, and a random ID. File paths, emails and the names of comps and layers are removed first, though a name may still slip through. **Settings › Bugs and crashes** shows exactly what is sent and lets you turn it off.
- **Discord:** if Discord is open, your profile shows the project and comp you're working on. This starts on, so if you're on client work, hide the names or turn it off in the Discord tab. Render alerts are off until you turn them on and add your own webhook (a link that lets Nexus post in your channel).
- **Updates:** a new version downloads from this page's Releases, only runs if our signature and its SHA-256 match, and installs after you close After Effects, never during a render. The panel shows the download as it goes. Prefer to be asked first? Turn off **Update without asking** in **Settings › About**.
- **Your data:** what each app keeps, what goes online and how to delete it, in plain words, is in [Privacy](PRIVACY.md#nexus).

> [!CAUTION]
> **Windows may say this app could be a virus. It isn't.** The installer just doesn't have a paid Windows signature yet, so SmartScreen shows a blue "Windows protected your PC" screen.
>
> To open it, click **More info → Run anyway**. Want to check your file first? Its SHA-256 is next to the download on the [release page](../../releases/latest). In PowerShell, run `Get-FileHash` on the file and compare.

## ✦ Come say hi

Found a bug? Got an idea for Nexus? Need a hand? Use **Send feedback** in **Settings › About**, or tell us on the **[7ZONE Discord](https://dc.7zone.com.br)**. English and Portuguese are both fine.

## ✦ Our other apps

<p align="center">
<a href="https://github.com/nekokokutan/rittomi"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/rittomi-dark.png"><img src="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/rittomi-light.png" width="96" alt="Rittomi"></picture></a>
<a href="https://github.com/nekokokutan/rittomi"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/rittomi-studio-dark.png"><img src="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/rittomi-studio-light.png" width="96" alt="Rittomi Studio"></picture></a>
<a href="https://github.com/nekokokutan/ae-plugins"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/ae-plugins-dark.png"><img src="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/ae-plugins-light.png" width="96" alt="AE plug-ins"></picture></a>
<a href="https://github.com/nekokokutan/flare"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/vigia-dark.png"><img src="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/vigia-light.png" width="96" alt="Flare"></picture></a>
<a href="https://github.com/nekokokutan/nowbar"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/7-widget-dark.png"><img src="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/7-widget-light.png" width="96" alt="Nowbar"></picture></a>
<a href="https://github.com/nekokokutan/whisk"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/whisk-dark.png"><img src="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/whisk-light.png" width="96" alt="Whisk"></picture></a>
<a href="https://github.com/nekokokutan/tikko"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/tikko-dark.png"><img src="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/tikko-light.png" width="96" alt="Tikko"></picture></a>
<a href="https://github.com/nekokokutan/flow"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/7zone-bot-dark.png"><img src="https://raw.githubusercontent.com/nekokokutan/nekokokutan/main/media/apps/7zone-bot-light.png" width="96" alt="Flow"></picture></a>
</p>

---

<p><sub>Clips recorded from the real panel. This page hosts the downloads and shows what Nexus does. What changed in each version: <a href="CHANGELOG.md">CHANGELOG</a>. © 7ZONE.</sub></p>
