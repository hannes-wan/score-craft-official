# Score Craft — Offline Sheet Music Scanner Software & PDF to MusicXML Converter

<div align="center">

<h3>Scan printed PDFs or sheet music photos into playable grand-staff notation offline — proofread flagged bars beside the cropped original scan and export clean MusicXML, MIDI, or WAV.</h3>

![Community Edition — Free 1-Page OMR](https://img.shields.io/badge/Community_Edition-Free%201--Page%20OMR-10b981?style=for-the-badge)
![Offline Sheet Music OCR — Zero Cloud](https://img.shields.io/badge/OMR-100%25%20Local%20Offline-8b5cf6?style=for-the-badge)
![PDF + PNG + JPG to MusicXML / MIDI / WAV](https://img.shields.io/badge/Convert-PDF%20%E2%86%92%20MusicXML%20%2F%20MIDI-2563eb?style=for-the-badge)
![Side-by-Side Cropped Source Proofreading](https://img.shields.io/badge/Proofread-Side--by--Side%20Source-d97706?style=for-the-badge)
![Piano Playback + Continuous Tempo Control](https://img.shields.io/badge/Playback-Piano%20%2B%20Tempo%20Control-0f766e?style=for-the-badge)
![Native Rust Engine — Archival Ivory Paper](https://img.shields.io/badge/Engine-Native%20Rust%20%E2%80%A2%20Offline-475569?style=for-the-badge)

[![Community Edition: Free](https://img.shields.io/badge/Community_Edition-Free-16a34a?style=for-the-badge)](https://hannes-software.com/score-craft/download/) [![Linux](https://img.shields.io/badge/Linux-Desktop-f59e0b?style=flat-square&logo=linux)](https://hannes-software.com/score-craft/download/) [![Windows](https://img.shields.io/badge/Windows-Desktop-2563eb?style=flat-square&logo=windows)](https://hannes-software.com/score-craft/download/) [![macOS](https://img.shields.io/badge/macOS-Desktop-64748b?style=flat-square&logo=apple)](https://hannes-software.com/score-craft/download/)

**[Download Community Edition](https://hannes-software.com/score-craft/download/)** · [Watch demo](https://hannes-software.com/watch/score-craft/) · **[Try Glass Harbor Sample](https://hannes-software.com/score-craft/#media-samples)** · **[Free MusicXML to MIDI Tool](https://hannes-software.com/tools/musicxml-to-midi/)**

[Why Score Craft](#why-score-craft) · [Compare](#how-score-craft-compares) · [Pipeline](#offline-omr--side-by-side-proofreading-pipeline) · [Glass Harbor](#test-on-one-real-page-the-glass-harbor-benchmark) · [Proofread & Edit](#pinpoint-proofreading--notation-editing-reference) · [Export](#exporting-to-musescore-dorico-sibelius--daws) · [Editions](#community-edition-vs-optional-licensed-workflows) · [Downloads](#downloads) · [FAQ](#frequently-asked-questions)

![Score Craft showing the cropped original PDF sheet music right beside the recognized grand staff notation for fast proofreading.](https://images.hannes-software.com/assets/score-craft/screenshots/score-source-pages-01-7c49244bf0.webp)

<sub><strong>Side-by-side source proofreading</strong> on <code>canon-in-d.png</code> — cropped original scan zoomed under <strong>Original</strong> (right), engraved grand staff and note lanes (center), and the Left <strong>Notation</strong> dock inspecting <code>C#5</code> (left).</sub>

</div>

---

> [!TIP]
> **Scan and hear your first page in 60 seconds:** Download the one-page **`Glass Harbor`** reference PDF from **[hannes-software.com/score-craft/#media-samples](https://hannes-software.com/score-craft/#media-samples)** (or pick any single-page PDF, PNG, or JPG score on your drive), open **File → Scan a new score from image or PDF…** in free Community Edition, switch on **Score review → Original**, and press Play to hear the grand staff at `96 BPM` — or slow bar 5 down to `72 BPM` to check both hands note for note.

---

## Why Score Craft?

Musicians looking for a **sheet music scanner**, **music score scanner**, or **PDF to MusicXML converter** usually hit the same frustration: blind optical music recognition (OMR) tools dump a messy XML file straight into MuseScore or Dorico with broken beat totals, missing rests, and unpaired ties — forcing you to flip back and forth between a separate PDF reader and your score editor until retyping feels faster than scanning.

**Score Craft** treats proofreading as the core workflow rather than an afterthought:

- **100% local offline sheet music scanner software:** Open printed `PDF`, `PNG`, or `JPG` sheet music (or existing `.musicxml`, `.xml`, and `.mxl` files) directly on Windows, macOS, and Linux. Unpublished arrangements, conservatory exams, and copyrighted rehearsal repertoire never leave your hard drive.
- **Cropped original page beside every flagged bar:** Instead of guessing why a measure drags, open **Score review** and click **Show in score** on any flagged bar (`Too long`, `Too short`, `Pitch or Octave`, `Rhythm or Rest`, `Voices or Tie`). Score Craft zooms the matching cropped excerpt from your original PDF right beside the recognized grand staff.
- **Verify every bar by ear with slowed piano playback:** Listen straight from any flagged bar on a built-in physically modeled grand piano and lower the tempo smoothly to expose an early entrance, a missed eighth rest, or a stray accidental before you touch a single export button.
- **MuseScore-style Left Notation Dock & one-click repairs (Pro / Team):** Fix pitches by dragging vertically on the staff or pressing arrow keys, toggle durations (`1`–`6`), dots (`.`), rests (`R`), and ties (`T`), or apply one-click structural repairs (`Fill with rests`, `Clear unpaired tie`, `Shift +8va/-8va`, `Separate voices`) before exporting.
- **Test real recognition quality free before committing:** Community Edition scans any single-page PDF, PNG, or JPG offline with full flagged-bar review and piano tempo playback — zero cloud account and zero subscription lock-in.

---

## How Score Craft Compares

Different music scanning tools shine in different setups — phone-camera reading, open-source batch OMR, web learning players, or desktop MusicXML proofreading. Here is how **Score Craft** compares against common alternatives:

| Tool | Offline Desktop | Platforms | Side-by-Side Source Proofread | Built-In Audio Slowdown | Editable Notes & Fixes | Exports | Account / Cloud |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Score Craft** | ✅ Native Rust | Win / macOS / Linux | ✅ Cropped Bar View | ✅ Piano + 5 Pro Voices | ✅ Left Dock (Pro) | `.musicxml`, `.mid`, `.wav` | ✅ Local (Community: None) |
| **ScanScore** | ✅ Desktop | Win / macOS | ✅ Side-by-Side | ✅ Built-In | ✅ Built-In | MusicXML, MIDI | ⚠️ Desktop License |
| **PlayScore 2** | ⚠️ Mobile-First | iOS / Android | ⚠️ Overlay Playhead | ✅ Multi-Part | ❌ Minimal | MusicXML, MIDI (Sub) | ⚠️ Subscription |
| **PhotoScore & NotateMe** | ✅ Desktop | Win / macOS | ✅ Source Strip | ✅ Built-In | ✅ Built-In | MusicXML, Sibelius | ⚠️ Commercial |
| **Soundslice** | ❌ Web Cloud | Browser | ✅ Synced Slice | ✅ Built-In | ✅ Web Editor | MusicXML (Paid Plan) | ❌ Account + Upload |
| **Audiveris** | ✅ Java Open Source | Win / macOS / Linux | ⚠️ Technical UI | ❌ External Player | ⚠️ Raw OMR Tree | MusicXML / MXL | ✅ Free OSS |

**[Read our complete PDF-to-MusicXML scanner comparison guide →](https://hannes-software.com/score-craft/help/compare-pdf-to-musicxml-sheet-music-scanners/)**

> [!NOTE]
> **Honest scope boundary:** Optical Music Recognition (OMR) works best on crisp, high-contrast typeset scores (`300 DPI+` PDFs or flat, evenly lit page photos). Creased spines, deep shadows, skewed phone angles, and handwritten manuscripts increase recognition errors in every OMR engine — which is why Score Craft puts cropped source excerpts and beat diagnostics front and center. Scanning from a phone camera on Android or iOS? Check out **[Score Craft Mobile](https://hannes-software.com/score-craft/mobile/)**. Need to transcribe an **audio recording** (MP3/WAV) into piano sheet music instead of scanning a PDF? Use **[Keys Forge](https://hannes-software.com/keys-forge/)**.

---

## Offline OMR & Side-by-Side Proofreading Pipeline

Every page decode, staff/symbol recognition pass, diagnostic check, and playback render executes locally on your workstation:

```text
  PDF / PNG / JPG Scan
  (or .musicxml / .mxl)
            │
            ▼
   Local Offline OMR
   Grand-Staff Analysis
            │
            ▼
  Score Review Flags
  + Cropped Original Bar
            │
            ▼
  Piano Playback & BPM
  Slowdown Check (Free)
            │
            ▼
  Left Notation Dock
  + Structural Fixes (Pro)
            │
   ┌────────┼────────┐
   ▼        ▼        ▼
.musicxml  .mid     .wav
Notation   DAW      Rehearsal
Editor     Tracks   Audio
```

---

## Test on One Real Page: The `Glass Harbor` Benchmark

Before scanning an entire 40-page book, test OMR accuracy and proofreading speed on one transparent page using our **[Glass Harbor piano benchmark](https://hannes-software.com/score-craft/#media-samples)** (8 bars of 4/4 piano notation at `96 BPM`, plus a slowed practice excerpt from bar 5 at `72 BPM`).

> [!IMPORTANT]
> **Sample transparency note:** The downloadable `Glass Harbor` `.musicxml` and two-track `.mid` (`Treble` / `Bass`) files on the website are **original reference files** — not untouched automatic OMR output — so you have an objective ground truth to inspect in MuseScore or your DAW. To evaluate Score Craft’s real offline recognition engine, download the **`Glass Harbor` 1-page PDF** and run **File → Scan a new score from image or PDF…** yourself locally.

### 4-Step Real-Page Evaluation Protocol

1. **Scan the single-page PDF locally:** Choose **File → Scan a new score from image or PDF…** and select `Glass Harbor` (or extract 1 representative page with chords and ties from your own multi-page PDF).
2. **Inspect the first entrance & key signature:** Open **Score review** on the right and switch to **Original**. Verify the key signature and first notes (`E` right hand, `C` left hand in *Glass Harbor*).
3. **Audit bar 5 at `72 BPM`:** Listen to all eight bars at `96 BPM`, then click bar 5 and slow playback to `72 BPM`. In *Glass Harbor* bar 5, the right hand climbs through **C, E, G, B, C, E** while the left hand starts on **A2** and climbs to **middle C** on beat 3.
4. **Trace any early entrance backward:** If one hand sounds early at bar 5, check the **last beat of bar 4** — a missed eighth rest or broken tie immediately before an entrance shifts every note that follows it, even when the note pitches themselves are right. (Version `0.1.8` improves multi-measure rest detection at the start of photographed parts and preserves remaining note duration when starting playback mid-note.)

### Best Practices for Phone Photos & Scanned PDFs

| Source Type | Capture Tip for Clean OMR | Common Pitfall to Avoid |
| --- | --- | --- |
| **Digital / Vector PDF** | Scan directly — crisp staff lines and beams yield the cleanest first pass | Avoid re-exporting a clean PDF as a low-resolution JPEG first |
| **Flatbed Scanner** | Scan at `300 DPI` grayscale/monochrome with straight margins | Avoid heavy gutter shadow down the binding edge |
| **Phone Camera Photo** | Flatten the page completely, include all 4 page corners, shoot straight down under even light | Curved inner staves toward a book spine warp staff-line geometry and cause octave flags |
| **Multi-Page Book** | Test 1 dense page free in Community Edition first; append pages in reading order with Pro (`File → Scan and append to this score…`) | Always check ties crossing the last bar of page *N* into beat 1 of page *N+1* |

[Read the full step-by-step PDF scanning guide →](https://hannes-software.com/score-craft/help/scan-pdf-and-sheet-music-to-notation/)

---

## Pinpoint Proofreading & Notation Editing Reference

### Diagnostic Flag Reference (`Score review`)

![Score Craft pinpoint OMR proofreading diagnostics highlighting measures to verify before exporting.](https://images.hannes-software.com/assets/score-craft/screenshots/score-proofread-01-1e36884693.webp)

<sub><strong>Pinpoint proofreading diagnostics</strong> — click <strong>Show in score</strong> to center a flagged measure beside its cropped source excerpt, click <strong>Listen from this bar</strong> to audition timing, and click <strong>Mark as reviewed</strong> once verified.</sub>

When Score Craft detects a structural mismatch in a scanned page, the **Score review** counter highlights every measure worth checking before export:

| Diagnostic Flag | What Triggered It | Where to Look on the Cropped Original |
| --- | --- | --- |
| **`Too long`** | Measure beat total exceeds the active time signature | Check augmentation dots, faint beams turned into quarter notes, or duplicate noteheads — one extra eighth shifts the next bar |
| **`Too short`** | Measure ends before filling the time signature | Look for a missed rest symbol or a secondary voice terminating early before the barline |
| **`Pitch or Octave`** | Note sits unusually far outside local hand range or clef context | Verify notehead placement, ledger lines, and treble/bass/alto clef changes against the printed staff |
| **`Rhythm or Rest`** | Ambiguous stem flag, beam count, or rest glyph | Zoom the cropped bar under **Original** to check eighth vs. sixteenth flags and rest values |
| **`Voices or Tie`** | Unpaired tie or colliding overlapping voices | Trace each voice across the barline and confirm whether a tie connects identical pitches |
| **`Passage`** | Multi-bar structural anomaly across neighboring measures | Listen starting one full bar earlier and compare surrounding measures together |

### One-Click Structural Repairs (Pro / Team)

- **`Fill with rests`** — Completes missing beat duration cleanly at the end of a short voice so downstream MusicXML import never rejects the measure.
- **`Clear unpaired tie`** — Removes a dangling tie mark that has no matching continuation note.
- **`Shift +8va` / `Shift -8va`** — Moves a misread note up or down by one exact octave.
- **`Separate voices`** — Splits overlapping chords/melodies into distinct notation voices; audition across the barline right after applying.

[Read the complete pinpoint proofreading walkthrough →](https://hannes-software.com/score-craft/help/proofread-pinpoint-diagnostics/)

### Left Notation Dock Controls & Keyboard Shortcuts (Pro / Team)

![Score Craft side-by-side PDF source and editable sheet music dock for fixing pitches and rhythms.](https://images.hannes-software.com/assets/score-craft/screenshots/score-edit-dock-01-31d0e0afb1.webp)

<sub><strong>Left Notation Dock</strong> — direct vertical pitch dragging on the staff, duration & accidental controls, velocity (`1–127`), and per-bar clef/key/meter/tempo settings without leaving the side-by-side source view.</sub>

| Action | Shortcut / Control | Practical Use |
| --- | --- | --- |
| **Move pitch diatonically** | Drag vertically on staff or <kbd>↑</kbd> / <kbd>↓</kbd> | Nudge a misread notehead by one staff line or space |
| **Move pitch chromatically** | <kbd>Alt</kbd> + <kbd>↑</kbd> / <kbd>↓</kbd> | Shift a selected note by one exact semitone |
| **Shift octave / build chord** | **`−8va`** / **`+8va`** · **`+3`** / **`+5`** | Fix clef octave jumps or restore a missed third/fifth in a chord |
| **Set accidental** | **Flat / Natural / Sharp** buttons | Fix single-bar accidentals (check the bar’s key signature first if every instance is off) |
| **Set note or rest duration** | Keys <kbd>1</kbd> through <kbd>6</kbd> | Pick durations from whole note (`1`) down to thirty-second (`6`) |
| **Toggle augmentation dot** | <kbd>.</kbd> | Add or remove a dotted rhythm on any selected note or rest |
| **Convert note ↔ rest** | <kbd>R</kbd> | Turn a misread stray note into a rest (or vice versa) without shifting following beats |
| **Toggle tie** | <kbd>T</kbd> | Select the first of two identical pitches across a beat or barline and toggle a tie |
| **Insert a missed note** | **`+`** → **Note entry** → **Add note** | Pick duration, staff (right/left hand), and voice, then place the pitch on the staff |
| **Adjust note dynamics** | **Velocity** (`1–127`) | Balance inner voices or melody emphasis for clearer rehearsal playback |
| **Bar & score settings** | **Clef · Key · Meter · Barline · Tempo** | Treble/Bass/Alto clef, `7♭`–`7♯` key signatures, 13 time signatures, repeat/double/final barlines, `30–300 BPM`, **Add/Remove bar** |

[Read the full measure, pitch, and rhythm editing guide →](https://hannes-software.com/score-craft/help/edit-measures-pitches-and-rhythms/)

---

## Exporting to MuseScore, Dorico, Sibelius & DAWs

Once every flagged measure plays cleanly across barlines, choose the exact output format your next stage needs (`Professional` or `Team`):

| Export Format | Menu Command | Best Destination | Key Verification Step |
| --- | --- | --- | --- |
| **MusicXML (`.musicxml`)** | **File → Save MusicXML…** | **MuseScore**, **Dorico**, **Sibelius**, **Finale** | Open in your notation suite and verify measure count, time signature changes, and corrected bars (page layout breaks will reflow naturally in the target engraver). *Note: scans export `.musicxml`; compressed `.mxl` saving is available when saving an existing `.mxl` file you opened.* |
| **Standard MIDI (`.mid`)** | **File → Export MIDI…** | **REAPER**, **Logic Pro**, **Ableton Live**, **Cubase**, **FL Studio** | Assign a piano instrument first, confirm imported project BPM matches the printed tempo (e.g., `96 BPM`), and solo **Treble** or **Bass** tracks separately to audit hand independence. |
| **Rendered Audio (`.wav`)** | **File → Export audio (WAV)…** | Rehearsal phones, choir folders, student practice tracks | Audition the rendered WAV in an external player — verify beat 1 starts cleanly and the final chord decays naturally before sharing. |

> [!TIP]
> **Already have a clean MusicXML file and just want MIDI right now?** Skip desktop scanning and convert it instantly in your browser with our free **[MusicXML to MIDI Converter](https://hannes-software.com/tools/musicxml-to-midi/)**.

[Read the full MusicXML, MIDI, and WAV export guide →](https://hannes-software.com/score-craft/help/export-musicxml-midi-and-audio/)

---

## Community Edition vs. Optional Licensed Workflows

**Score Craft Community Edition is free to download and use** so you can verify offline OMR quality, inspect flagged bars against the original PDF, and audition piano playback on your own sheet music before enabling optional licensing.

| Capability | Free Community Edition | Optional Licensed (Professional / Team) |
| --- | :---: | :---: |
| Scan a **single-page `PDF`, `PNG`, or `JPG`** offline | ✅ Included | ✅ Included |
| Open existing `.musicxml`, `.xml`, and `.mxl` files | ✅ Included | ✅ Included |
| Side-by-side **cropped original source** & **Score review** diagnostics | ✅ Included | ✅ Included |
| Physically modeled **grand piano playback** with continuous tempo slowdown | ✅ Included | ✅ Included |
| Multi-page PDF & batch photo scanning (**Scan and append**) | — | ✅ Unlocked |
| Full **Left Notation Dock** editing (pitch, accidentals, rests, ties, meter) + one-click auto-fixes | — | ✅ Unlocked |
| **6 built-in playback sounds** (grand piano + 5 additional studio voices) | — | ✅ Unlocked |
| Export **MusicXML (`.musicxml`)**, multi-track **MIDI (`.mid`)**, and **WAV** audio *(plus `.mxl` when saving an opened `.mxl`)* | — | ✅ Unlocked |

> [!NOTE]
> **Local scanning vs. website license verification:** All PDF/image OMR scanning, proofreading, notation editing, and audio playback execute **100% locally on your computer** — your scores are never uploaded. Community Edition requires no account or internet connection. Optional Website Direct licenses (`Professional` 1 seat / `Team` 3 seats) require an internet connection for initial key activation and periodic verification. [Compare desktop editions on hannes-software.com →](https://hannes-software.com/score-craft/license/)

---

<div id="downloads"></div>

## Download Score Craft 0.1.11

Score Craft Community Edition is free to download and use.

- **Linux x64 (AppImage)** [score-craft-0.1.11-linux-x64.AppImage](https://github.com/hannes-wan/score-craft-official/releases/download/v0.1.11/score-craft-0.1.11-linux-x64.AppImage) · 55.0 MiB
- **macOS universal** [score-craft-0.1.11-macos-universal.dmg](https://github.com/hannes-wan/score-craft-official/releases/download/v0.1.11/score-craft-0.1.11-macos-universal.dmg) · 62.1 MiB
- **Windows x64** [score-craft-0.1.11-windows-x64-setup.exe](https://github.com/hannes-wan/score-craft-official/releases/download/v0.1.11/score-craft-0.1.11-windows-x64-setup.exe) · 48.9 MiB

[SHA-256 checksums](SHA256SUMS) · [Installation help](https://hannes-software.com/score-craft/download/)

<details>
<summary><strong>Platform Installation Notes & SHA-256 Checksum Verification (Click to Expand)</strong></summary>

<br>

Every official release includes a verified [`SHA256SUMS`](SHA256SUMS) manifest so you can check file integrity before launching:

- **Windows (`x64` `.exe`):** Direct NSIS installer for `Windows 10` / `Windows 11` (Score Craft is also available on the Microsoft Store). Verify via PowerShell:
  `Get-FileHash .\score-craft-*-windows-x64-setup.exe -Algorithm SHA256`
- **macOS (`Universal` `.dmg` — Apple Silicon & Intel):** Developer ID signed and notarized universal DMG. Drag **Score Craft** into **Applications** and verify via Terminal:
  `shasum -a 256 -c SHA256SUMS --ignore-missing`
- **Linux (`x64` `.AppImage`):** Portable bundle for mainstream `x64` distributions (`glibc 2.35+`, PipeWire / PulseAudio / ALSA). Verify and run via Terminal:
  `sha256sum -c SHA256SUMS --ignore-missing && chmod +x score-craft-*.AppImage && ./score-craft-*.AppImage`

</details>

---

## Troubleshooting, Architecture & Privacy

<details>
<summary><strong>Troubleshooting Matrix — Scan Quality, Rhythm Drift, Playback & Exports (Click to Expand)</strong></summary>

<br>

| Symptom | What to Check First | Exact Fix |
| --- | --- | --- |
| **One hand enters a beat early during playback** | Rest or tie right **before** that entrance | Play starting one full bar earlier at `72 BPM` or slower, open **Original**, and check the final beat of the preceding bar for a missed rest or shortened note. |
| **Same error repeats across every system on a photographed page** | Spine curve, uneven lighting, or missing corners | Flatten the book, keep all four page corners inside the camera frame, shoot straight down without angle tilt, and rescan. |
| **Multi-page PDF won’t scan in Community Edition** | Free 1-page Community scan scope | Print or save 1 representative page from your PDF as a separate single-page PDF to test OMR quality free; multi-page and batch append scans unlock in Pro / Team. |
| **MIDI plays at the wrong tempo in a DAW** | DAW MIDI tempo import setting | Confirm your DAW imported the MIDI tempo track (e.g., `96 BPM` for *Glass Harbor*) or set the project tempo manually to match the score. |
| **Cannot save compressed `.mxl` after scanning a PDF** | Scan export format rule | Scans export uncompressed **`.musicxml`** (readable by MuseScore, Dorico, Sibelius, and Finale); compressed `.mxl` saving is available when editing an existing `.mxl` file. |
| **Linux AppImage won’t open on double-click** | Execute permission or missing FUSE 2 | Run `chmod +x score-craft-*.AppImage && ./score-craft-*.AppImage`, or launch with `--appimage-extract-and-run`. |

</details>

<details>
<summary><strong>Under the Hood — Native Rust OMR Workbench, Ivory Engraving & Privacy (Click to Expand)</strong></summary>

<br>

- **Native Rust + `egui` desktop app:** Runs natively on Windows, macOS, and Linux without Java runtimes, Electron browsers, or cloud upload workers.
- **Grand-staff engraving & 88-key studio piano:** Renders on warm archival Ivory manuscript paper with a MuseScore-style permanent Left Notation Dock, full-width 88-key studio piano visual feedback, and physically modeled grand piano playback.
- **Privacy-first local OMR:** Every scanned PDF, camera image, MusicXML document, and rehearsal WAV stays strictly on your workstation. Zero telemetry uploads of your scores, and zero cloud queues.
- **Third-party notices:** Complete component credits and license notices ship inside every installer and in [LICENSE.md](LICENSE.md).

</details>

---

## Frequently Asked Questions

<details open>
<summary><strong>1. Which music score scanner app works best for converting scanned scores into editable MusicXML or MIDI?</strong></summary>

<br>

Look for three capabilities: **local offline OMR**, **side-by-side verification against cropped original bars**, and **slowed audio playback** so you catch wrong rhythms before exporting. **Score Craft** puts all three in one native desktop app for Windows, macOS, and Linux — letting you test any single-page PDF, PNG, or JPG free in Community Edition and export verified `.musicxml`, `.mid`, and `.wav` files in Professional or Team.

</details>

<details open>
<summary><strong>2. What are the differences between Score Craft, ScanScore, PlayScore 2, and Audiveris?</strong></summary>

<br>

- **Score Craft:** Native Windows/macOS/Linux offline OMR desktop app focused on cropped side-by-side flagged-bar proofreading, slowed piano playback, and clean `.musicxml`/`.mid`/`.wav` export (with free 1-page offline evaluation).
- **ScanScore:** Desktop OMR for Windows and macOS (no native Linux build) with MusicXML and MIDI export.
- **PlayScore 2:** Mobile-first camera scanner and player for phones/tablets with subscription-gated MusicXML export.
- **Audiveris:** Free open-source Java OMR engine with strong technical controls but a steeper setup curve and no built-in rehearsal audio playback.

See our **[sheet music scanner comparison guide](https://hannes-software.com/score-craft/help/compare-pdf-to-musicxml-sheet-music-scanners/)**.

</details>

<details open>
<summary><strong>3. How much sheet music can I scan and play for free in Community Edition?</strong></summary>

<br>

**Score Craft Community Edition is free to download and use** on any single-page `PDF`, `PNG`, or `JPG` scan (and lets you open existing `.musicxml`, `.xml`, and `.mxl` files). You get full offline OMR recognition, side-by-side cropped original comparison, pinpoint flagged-bar diagnostics, and grand piano playback with continuous tempo slowdown — no account needed. If your PDF has multiple pages, save one page as a separate PDF to test your exact repertoire free.

</details>

<details>
<summary><strong>4. Can I play sheet music from a picture or PDF without uploading files to the cloud?</strong></summary>

<br>

Yes. Score Craft runs sheet music OCR and piano playback completely offline on your computer. Open a `PDF`, `PNG`, or `JPG` photo via **File → Scan a new score from image or PDF…**, start playback on any bar, and adjust tempo smoothly without uploading private scores to remote servers.

</details>

<details>
<summary><strong>5. How do I convert PDF sheet music to MusicXML and open it in MuseScore, Dorico, or Sibelius?</strong></summary>

<br>

Scan your PDF in Score Craft, resolve flagged measures (`Too long`, `Too short`, `Voices or Tie`) using the cropped original bar view, and choose **File → Save MusicXML…** (in Professional or Team) to write a standard `.musicxml` file. Open that `.musicxml` directly in MuseScore, Dorico, Sibelius, or Finale and compare key signatures, measure counts, and corrected bars.

</details>

<details>
<summary><strong>6. How do I convert a scanned music score to MIDI for a DAW?</strong></summary>

<br>

After proofreading your scanned score, choose **File → Export MIDI…** (Professional or Team) to write a multi-track `.mid` file (splitting piano parts into separate **Treble** and **Bass** tracks). Import the `.mid` into your DAW, confirm the project tempo matches the score’s BPM, and assign your preferred virtual instrument.

</details>

<details>
<summary><strong>7. How do I scan a multi-page PDF book or multiple photographed pages into one score?</strong></summary>

<br>

With **Professional** or **Team**, open a multi-page PDF directly or select sequential `PNG`/`JPG` photos in reading order — or add pages to an already-open score via **File → Scan and append to this score…**. Always inspect the last bar of each page and the first bar of the next page for ties spanning the page break.

</details>

<details>
<summary><strong>8. What playback sounds are included?</strong></summary>

<br>

Community Edition includes a physically modeled **grand piano** voice with continuous tempo control and bar-level playback start. **Professional** and **Team** unlock **6 total playback sounds** (grand piano plus 5 additional studio instrument voices) as well as WAV audio export.

</details>

<details>
<summary><strong>9. Is there a mobile version for scanning sheet music with a phone camera?</strong></summary>

<br>

Yes — see **[Score Craft Mobile](https://hannes-software.com/score-craft/mobile/)** for phone and tablet sheet music scanning workflows alongside the Windows, macOS, and Linux desktop editions.

</details>

<details>
<summary><strong>10. Can I already convert an existing MusicXML file to MIDI in my browser without installing?</strong></summary>

<br>

Yes. If you already have a clean `.musicxml` or `.mxl` file and only need a fast format conversion, use our free browser **[MusicXML to MIDI Converter](https://hannes-software.com/tools/musicxml-to-midi/)** — or preview MIDI notation with **[MIDI to Sheet Music](https://hannes-software.com/tools/midi-to-sheet-music/)**.

</details>

<details>
<summary><strong>11. Does Score Craft transcribe MP3 or WAV audio recordings into sheet music?</strong></summary>

<br>

No — Score Craft is an **optical sheet music scanner (OMR)** for printed PDFs and images. If you want to transcribe **audio recordings** (`MP3`/`WAV`) into playable notation or tab, use **[Keys Forge](https://hannes-software.com/keys-forge/)** (piano audio to sheet music & MIDI), **[LowEnd Forge](https://hannes-software.com/lowend-forge/)** (audio to bass tab), or **[Backbeat Forge](https://hannes-software.com/backbeat-forge/)** (audio to drum notation).

</details>

<details>
<summary><strong>12. How do I move a Website Direct license to another computer?</strong></summary>

<br>

Deactivate the license on the old machine inside Score Craft’s license panel, install the Website Direct build on your new computer, connect to the internet, and enter your license email and key to activate.

</details>

---

## Explore More Offline Music Apps & Free Web Tools

Every app in the Hannes Software suite runs **100% locally** on Windows, macOS, and Linux with zero subscription lock-in:

| Tool | What It Does | Link |
| --- | --- | --- |
| **Score Craft Mobile** | Phone & tablet camera sheet music scanning companion | [hannes-software.com/score-craft/mobile/](https://hannes-software.com/score-craft/mobile/) |
| **Keys Forge** | Offline AI piano audio-to-sheet-music & MIDI transcription | [hannes-software.com/keys-forge/](https://hannes-software.com/keys-forge/) |
| **Type Piano** *(100% Free)* | 88-key offline virtual piano app with 4 engines & live chord OLED | [hannes-software.com/type-piano/](https://hannes-software.com/type-piano/) |
| **LowEnd Forge** | Offline AI bass isolation & 4-/5-string editable bass tab generator | [hannes-software.com/lowend-forge/](https://hannes-software.com/lowend-forge/) |
| **Backbeat Forge** | Offline audio-to-drum sheet music & General MIDI transcription | [hannes-software.com/backbeat-forge/](https://hannes-software.com/backbeat-forge/) |
| **Free Browser Notation Tools** | [MusicXML to MIDI](https://hannes-software.com/tools/musicxml-to-midi/) · [MIDI to Sheet Music](https://hannes-software.com/tools/midi-to-sheet-music/) · [Note Reading Trainer](https://hannes-software.com/tools/note-reading-trainer/) · [Online Piano](https://hannes-software.com/tools/online-piano/) | [All Web Tools](https://hannes-software.com/tools/) |

---

## System requirements

- **Windows:** Windows 10 or Windows 11 on x64.
- **Linux:** a mainstream x64 distribution with glibc 2.35 or newer, such as Ubuntu 22.04+, Debian 12+, Fedora, or openSUSE. New releases ship as AppImage.
- **macOS:** a current 64-bit macOS release.

## Community, Support & Legal

[Score Craft help](https://hannes-software.com/score-craft/help/) · [Report a bug](https://github.com/hannes-wan/score-craft-official/issues/new?template=bug_report.yml) · [Private support](mailto:support@hannes-software.com) · [Security reports](SECURITY.md)

Hannes Software publishes Score Craft installers here. The [software license](LICENSE.md) covers use and redistribution.
