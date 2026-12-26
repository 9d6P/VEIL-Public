<p align="center">
  <img src="images/veil-header-hd.png" width="244" alt="VEIL">
</p>

<p align="center">
  <strong>Live chat translation, drop alerts and custom crosshairs</strong><br>
  Windows x64 · <a href="https://github.com/9d6P/VEIL-Public/releases/tag/v4.0.1h">4.0.1h pre-release</a> · 26 December 2026
</p>

<p align="center">
  <a href="https://github.com/9d6P/VEIL-Public/releases/download/v4.0.1h/VEIL-4.0.1h-Public.zip"><img src="images/download-public-hd.png" width="40%" alt="Download Public"></a><br>
  <sub>82.9 MB · Windows x64 · <a href="https://github.com/9d6P/VEIL-Public/releases/tag/v4.0.1h">Release notes and checksum</a></sub>
</p>

<p align="center">
  <strong>Requires Windows x64</strong> · Extract the full ZIP into a writable folder. PaddleOCR is included.<br>
  <sub>Optional · <a href="https://ffmpeg.org/download.html">FFmpeg for video</a> · <a href="https://translatelocally.com/downloads/">translateLocally Compat</a> · <a href="https://tesseract-ocr.github.io/tessdoc/Installation.html">Tesseract OCR</a> · Language packs in Settings → Languages</sub>
</p>

## New in 4.0.1h

- **Crosshair Studio** draws reticles 30% larger at the same scale. Adjust **Boldness** under Opacity. Favourites appear first and Mouse 1 requires confirmation.
- **Detection → Performance Mode** reduces background work during play. Uncertain chat headers get extra confirmation.
- **Advanced → More Tools** lets you drop a screenshot to test local translation, export settings, reset one tab or enable startup update checks. Keep backups private because they can include names and folder paths.
- **Updates** open the matching ZIP in your browser after backing up settings. Quit VEIL and extract into the same folder to keep tutorial progress. A fresh folder starts setup.

[![Settings recovery and local screenshot translation](images/advanced-tools.png)](images/advanced-tools.png)

## Quick start

1. **Install** — Extract the entire ZIP into a writable folder and run `Veil.exe`.
2. **Choose languages** — Open **Settings → Appearance → Language Setup**. Choose your menu, game and translation languages. Install offline packs under **Languages**.
3. **Frame the chat** — Click the crimson **Select Chat Area** button and drag around the bottom-left chat and typing border. Gold confirms a manual selection. For automatic capture, use **Settings → Detection → Auto Capture** and press **Enter**. Green **Auto Chat On** confirms capture is working.
4. **Check your setup** — Enter your name under **Mentions**, test your alerts under **Sounds** and run **Advanced → Setup Check**.

## In-game features

### Live chat

- **Translation** — Capture chat with PaddleOCR or optional Tesseract. Auto-detect incoming languages or choose a pair. Use offline packs, local Ollama or optional cloud translation.
- **Floating window** — Adjust text, icons, spacing and opacity. Hide the border or select the globe to read the original message.
- **Automatic moderation** — While the translation window scans live chat, VEIL logs flagged messages and player names. Enable **Settings → Moderation → Automatic Reports** to save local report drafts with available evidence for qualifying cases. Review each draft yourself. **Nothing is submitted automatically.**
- **History** — Revisit messages across sessions. Clearing chat leaves your daily logs intact.

[![Chat preview with team callouts and weapon drop icons](images/chat-preview.png)](images/chat-preview.png)

<details>
<summary>Gemini setup and local fallback</summary>

Open **Settings → Appearance → Language Setup**. Local keeps chat on your PC. Gemini and Hybrid can send confirmed messages to Google. Hybrid tries local translation first.

1. Install the Russian pack for its shared Python runtime. Open **Gemini Setup** and save your API key in Windows Credential Manager.
2. **Test Connection** sends a sample greeting and counts as a request. Choose an online mode when ready.
3. Set **Daily Limit** to control requests from this installation. The default is **500 requests per day**. Cached translations cost no requests. At the limit, VEIL uses Local until midnight on your PC or until you raise the limit. Google’s quotas and charges are separate.

[![Translation provider dropdown](images/gemini-dropdown.png)](images/gemini-dropdown.png)
[![Gemini key setup and editable daily limit](images/gemini-panel.png)](images/gemini-panel.png)

</details>

### Sounds and drop alerts

- **Team drops** — See coloured icons and hear custom alerts for Machinegun, Shotgun, Nailgun, Tri-bolt, Rocket Launcher, Lightning Gun and Railgun drops. Quad Damage and Protection share a Power-Up alert.
- **Personal alerts** — Highlight your name and alternate spellings. Assign separate sounds to mentions and whispers.
- **Mixer** — Open **Choose**, click a clip to preview it, then select **Use** to assign it. The Default folder stays available.
- **Flag Dropped** — Each preview plays one of two voices at random. Live flag detection is coming soon.

In Sounds and Crosshair, select a weapon to highlight it. Other rows dim and stay clickable.

[![Sounds tab with weapon drops, Power-Up, mentions and whisper volume controls](images/sounds.png)](images/sounds.png)

### Crosshair Studio

Open **Settings → Crosshair**, tick **Overlay** and select **Apply**. Press **Numpad −** to show or hide it in a match.

- **Eight weapon slots** — Keep one design, change colour by weapon or set each weapon’s bind, visibility, scale, colour and opacity.
- **47 presets** — Star favourites, import a transparent PNG or draw your own reticle with four-way symmetry.
- **Four profile slots** — Switch setups, share profiles with their artwork and fine-tune placement on your chosen display.

[![Crosshair settings with eight weapon rows and a live reticle preview](images/crosshair-studio.png)](images/crosshair-studio.png)

<details>
<summary>Preset picker, pixel editor and keybinds</summary>

#### Preset picker

Click a weapon’s reticle to browse designs. Right-click a preset to edit a copy.

[![Crosshair picker with nine preset tiles and favourite stars](images/crosshair-picker.png)](images/crosshair-picker.png)

#### Pixel editor

| Action | Control |
| --- | --- |
| Draw or erase | Left-drag or right-drag |
| Zoom or scroll vertically | Wheel or Shift + wheel |
| Pan | Middle-drag or Space + drag |
| Undo / Redo | Ctrl+Z / Ctrl+Y or Ctrl+Shift+Z |
| Save | **Save Copy & Use** → **Apply** |

[![Pixel editor with a 64 × 64 grid, yellow brackets and a live crosshair preview](images/crosshair-editor.png)](images/crosshair-editor.png)

#### Weapon binds

| Profile | Melee | Machinegun | Shotgun | Nailgun | Tri-bolt | Rocket | Lightning | Railgun |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Default | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| qdbp | 1 | 2 | X | F | C | Q | E | R |

Click a bind to change it. VEIL follows key presses. If wheel selection or an empty weapon puts the reticle out of sync, press the current weapon’s key again.

</details>

## Review and player records

### Eye of VEIL

- Paste a screenshot or drop in images, folders or videos. Video review requires FFmpeg.
- Check flagged messages in context, correct misread text and mark each finding as a violation or clear it.
- Create a report manually from chat history or review a saved draft against the original message. Click a thumbnail in **View Report** to open a resizable preview. Press **Esc** to close or right-click the thumbnail to edit the date.

[![Eye of VEIL reviewing a fictional message with a masked slur](images/eye-of-veil.png)](images/eye-of-veil.png)

### User List

Search names and aliases, keep private notes, manage watch lists and check a player’s latest message, mentions and reports.

[![VEIL User List with UnnamedPlayer selected, showing a sample alias, note and latest team message](images/user-list.png)](images/user-list.png)

### Hall of Shame

Review local moderation rankings and flagged terms. Switch to **Activity** for player, mention and message totals.

[![Hall of Shame showing sample rankings for UnnamedPlayer](images/hall-of-shame.png)](images/hall-of-shame.png)

## Desktop and privacy

- **System tray** — Double-click to restore your last window. Right-click to pause capture, toggle the crosshair, mute alerts, open Settings or quit.
- **Diagnostics** — Adjust scan timing in [Detection](images/detection.png). Compare CPU and GPU recognition and record local diagnostics in **Advanced**.
- **Privacy** — Local translation keeps chat on your PC. Gemini and Hybrid can send chat to Google. Remove private chat and player names from bug reports.

<details>
<summary>Testing status and troubleshooting</summary>

Live Windows gameplay, scaling, tray recovery, audio and Google requests still need testing. For overlay issues, try windowed or borderless mode and include your VEIL edition, Windows version, display mode and steps to reproduce the problem.

</details>

---

<sub>made with ai and i</sub>
