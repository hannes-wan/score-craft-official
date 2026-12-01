# What survives a MusicXML round trip?

These eight bars from Pachelbel’s *Canon in D* give notation developers a small before-and-after test. The piano arrangement is in D major, in 4/4 at 72 BPM, with two staves, chords and a D5 tied across bars 5 and 6. The arrangement is dedicated to the public domain under CC0 1.0, as recorded in the input file.

| File | How to use it |
| --- | --- |
| [Input score](input.musicxml) | Open the bundled example in a notation editor. Look at the eighth-note groups and the tie at the barline. |
| [Exported score](export.musicxml) | Open alongside the input. This file came directly from Score Craft 0.1.3’s packaged read/export check. |
| [Exported performance](performance.mid) | Import into a DAW. The two piano tracks share a tempo track. The tied D5 sounds once across the barline. |

Both scores validate against the MusicXML 3.1 schema. All 74 written notes have the same bar, onset, duration, pitch spelling, voice, staff, chord membership and playback tie. The MIDI contains 73 note-on events at 480 ticks per quarter note.

Two differences in the 0.1.3 acceptance-check export are visible in the XML:

- The input specifies 16 beam elements. The export omits those elements, leaving beam grouping up to the next notation editor.
- The input carries the CC0 dedication in its rights field. The export omits that field and adds an explicit playback dynamics value to each note. Keep the input and its rights information with derived scores.

To reproduce the packaged example on Linux, run the 0.1.3 AppImage with `--acceptance-smoke --output-dir` and an existing empty directory. It writes `score.musicxml`, `score.mid` and a count report. For working with your own scores in the desktop editor, see the [MusicXML and MIDI export guide](https://hannes-software.com/score-craft/help/export-musicxml-midi-and-audio/). Editing and playback are available in Community Edition. Exporting your edits from the desktop editor requires a licensed edition.

## Hear the tie across bars 5 and 6

[Play the 14-second listening test](https://video.hannes-software.com/lessons/score-craft/hear-the-barline-6370996420df.mp4) before opening the score. Count “three, four, one” through each clip and listen for the second piano attack. The replay shows the notation.

[Download the three-minute listening activity](https://raw.githubusercontent.com/hannes-wan/score-craft-official/main/examples/musicxml-roundtrip/barline-listening.zip), extract it and open `barline-listening.html` in your browser. Compare the D5 held across the barline with the same pitch struck again on the first beat of bar 6. Both clips isolate the same three beats at the score’s 72 BPM. The download includes a silent tapping exercise and an answer for learners to check. It works offline and can be copied, adapted or printed under CC0 1.0. The [HTML source](barline-listening.html) is also available.
