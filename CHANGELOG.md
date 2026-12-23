# Changelog

*🇮🇹 [Versione italiana](CHANGELOG.it.md)*

All notable changes to **Fase Groove Piano**, version by version.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow
[Semantic Versioning](https://semver.org/).

## [0.41.0] — 2026-12-23

- **Date and time in every file.** Dragged clips, saved MIDI, the whole song, song sections, all parts, presets and grooves have the date and time in their name, for example `Piano Main - Am9-D9 Soulful Push 4bars 124bpm 2026-12-23_18-05-42.mid`. Files of one export share the same date; the name of the track in the DAW stays without it. Files already saved keep their name.
- The riff generator knows three more genre rows, outside the groove menu (used by Fase Groove Arranger): Latin House (a two-bar montuno, a tumbao bass, octave triads), Techno (one dry offbeat stab, an offbeat bass roll) and Electro House (stabs and bass in 3-3-2). The menu and every existing riff stay as they were.

## [0.40.0] — 2026-12-17

- A random riff draws its beats in a fixed order, so every build plays the same riff from the same seed (macOS builds played other riffs than Linux and Windows).
- JUCE 8.0.18-security: protection against malformed audio and image files, invalid input from VST3, AU and other hosts, ZIP entries through symbolic links, deeply nested JSON, XML and saved state, and overflows with very large strings and buffers.

## [0.39.0] — 2026-12-11

- A build-up plays at the section's level with a slight crescendo (it started at 0.72 of the velocity, and the section at 0.9): a lift lowers the energy, never the level.

## [0.38.0] — 2026-12-11

- NEW GROOVE writes from twice the figures: sixteen one-bar figures per genre (Soulful, Deep, Gospel, Jackin', Jackin' Piano, Garage, Funky, Neo Soul, Chill) and sixteen Afro tails, with rests, pick-ups and answers (two takes of a genre shared one small vocabulary).

## [0.37.0] — 2026-12-04

- Accessibility: buttons and knobs have names for screen readers (their tooltip or caption), from the shared module.

## [0.36.0] — 2026-11-30

- The BROWSE button forgets the preset name when the progression changes outside it (a host state, LINK, an automation): it kept showing the old one.
- The full-screen tooltip is written only when the state changes (it was set on every tick).
- Buttons are reachable with Tab again (a click still leaves the keyboard focus where it was, so the space bar keeps playing).

## [0.35.0] — 2026-11-30

- The Afro Phrygian progression is labelled i - bII - bvii - i (Phrygian's seventh degree is minor).

## [0.34.0] — 2026-11-30

- Swing follows the family's one table (the same values as Fase Groove Drums and Guitar; Afro 0.30).
- The top voice avoids leaps of a fifth or more between chords.
- Borrowed chords are spelled flat whatever the key: Neapolitan Deep in A minor shows Bbmaj7 (it was A#maj7).
- Harmonic major's iv (the gospel minor iv) plays m6: Fm6, not the rubbing Fm(maj7).
- Two Afro bass lines at the end of the library, both leaving the four kicks to the kick drum: Afro Syncopation (..R. ..R5 ..R. .R.O) and Afro Tresillo. 26 lines.
- Clave Stabs plays on the 3-2 son clave (its right hand doubled Afro House Keys).
- A new "Afro & Latin" progression category at the end of the menu: Afro Vamp (i m9), Afro Minor Loop (i - VII - VI - VII), Afro Phrygian (i - bII - bVII - i), Afro Dorian (i - IV - VII - i), Latin Harmonic (i - iv - V - i, harmonic minor). 117 progressions.

## [0.33.0] — 2026-11-28

- Note names with their octave (keyboard, range, piano roll) follow the key signature too (C#4 in A major, not Db4).
- Notes ending in a host's count-in or pre-roll (before beat 0) get their note-off: they hung, and through MIDI out they held external instruments too.
- Strings "Rise into chords": the pad is no longer struck again on each chord's last beat in playback (it differed from the MIDI export).
- "11ths / 13ths" adds only the natural 13th on major chords and the perfect 11th on the others: harmonic and melodic minor, Lydian dominant, Mixolydian b6 and Phrygian dominant no longer get a b13 or a diminished 11th.
- Harmonic major spells its flat sixth (Abmaj7#5 in C); a high Register keeps the top note's neighbour inside the chord range.

## [0.32.0] — 2026-11-28

- Import MIDI reads seven chord kinds (major, minor, dominant, diminished, half-diminished, augmented, sus4) without overflowing its tables; a half-diminished chord comes in as the minor chord a third above (Bm7b5 = Dm6), a diminished one as the dominant a third below (G#dim7 = E7b9). A diminished, augmented or sus chord counts only with its own fifth or fourth sounding, so Dm7 voiced C F A C stays D minor.
- Harmony: Lydian Jack plays a major bVII (the scale's own VII is augmented); Funky Dominant plays two dominants; Dorian Circle is named i - IV - VII - III, as it plays. The altered V only where the fifth is perfect; pentatonics are right in every mode; chord names follow the key's spelling and show + on augmented chords.
- The gospel thirds fill walks down a step each hit (it repeated the same third).
- Bass: its gate works in root, octaves, root-fifth and walking; bass lines follow the phrase's energy lift.
- NEW RIFF keeps a voicing, colour, scale, swing or gate you changed since the last roll.
- Projects saved with another number of grooves keep their Random or User pattern.
- No allocation on the audio thread when the MIDI output is handed to the host.
- Variation Lab: a diminished chord becomes its dominant (B dim = G7) and a half-diminished one the minor chord a third above (Bm7b5 = Dm6), not a plain minor chord with the wrong fifth.
- A random riff's two halves (A and B) never come out the same.
- Preset names match their chords: Dark Deep I - bII, Phrygian Deep i - bII - i - bvii; the second Dorian Lift is Dorian Lilt.
- The project state is read safely while the host saves from another thread; an edited loop longer than 64 bars is cut to 64 as SET LOOP does.
- The editor resolves the groove once per change (not for every cell it draws); a host tempo drifting by thousandths no longer rebuilds the caches; LINK is in the dictionary.
- Chord names follow the key everywhere (C# in A major, not Db).
- NEW RIFF varies voicing, colour, scale, swing and gate again after a STYLE, a RESET, a preset or a loaded project; a swing coming from LINK is not taken for one you chose.
- A key or scale received through LINK lets NEW RIFF vary the scale again; the KEY menu shows both spellings (C#/Db), and the key and the notes outside the scale in the import report follow the key signature.

## [0.31.15] — 2026-11-24

- Bass lines: the "7" step of a line on a triad (no seventh in the chord) plays the fifth instead of an added flat seventh.

## [0.31.14] — 2026-11-22

- Every render of a song is sample-identical: each note seeds its own hammer noise and restarts its oscillators. The grand piano stops computing partials once they decay below -100 dB (less CPU). The shared guide voice gains a Sub Sine sound used by Fase Groove Arranger; the plugin's sound list is unchanged.

## [0.31.13] — 2026-11-01

- Fix macOS builds incorrectly requiring the runner OS (macOS 26, or 15 for Arranger). Apply the macOS 11 deployment target before compiler initialization, including existing CMake caches.
- Verify both Intel and Apple Silicon deployment targets and bundle metadata before signing; align the documented minimum to macOS 11+.

## [0.31.12] — 2026-10-29

- Held chords are released at the next chord change: a breakdown with half-bar chords no longer sounds the old chord over the new one. The last-bar fill and the push into the next hit keep their timing.

## [0.31.11] — 2026-10-26

- Pinned shared-module SHA and complete inventory checked offline and against its canonical source in CI; Lead included in default sync/check.
- Translation catalogs checked for duplicate keys, including multiline entries; intentional common/product overrides remain supported.
- Removed the earlier shadowed Chords only translation, preserving the currently displayed French wording.

## [0.31.10] - 2026-10-25

- The big piano roll opens on the same bars as the small one: with Groove realism on, the whole phrase with its variations, editable.

## [0.31.9] - 2026-10-25

- Changing the language keeps the selected item of every menu.
- Link between FaseGroove plugins from the shared module (same Link.xml protocol).

## [0.31.8] - 2026-10-25

- The knobs come from the shared FaseGroove widgets, with the caption under the knob. Sound and saved settings unchanged.

## [0.31.7] - 2026-10-25

- Safer updates: the download is checked (SHA-256, archive paths, size and time limits) and the installed version stays intact if anything fails. Same notice and buttons.
- Translations from the shared FaseGroove module, with a faster lookup. Texts unchanged.

## [0.31.6] - 2026-10-24

- Piano roll shows the whole Realism phrase (its other takes in the third and fourth groove), so every note that plays is on screen.
- The step lights and the playhead follow the sound without lag: the position is carried forward between audio blocks and drawn at 60 Hz, redrawing only what moves.

## [0.31.5] - 2026-10-24

- Piano roll: the parts not shown (bass, strings, piano) appear faintly behind the one being shown, and the keyboard fits them all when they fit in four octaves, so every note you hear is on screen.

## [0.31.4] - 2026-10-24

- The comping logic shared with the Arranger now lives in the engine (one file for both). MIDI unchanged.
- The update overlay comes from the shared FaseGroove module.

## [0.31.3] - 2026-10-24

- Random riffs vary more: each roll picks one of the genre's voicings and colours (with swing and gate nudged), and the second bar answers the first with an early hit or a pick-up.
- Lighter internals: parameters read through one shared table, timers on JUCE's TimedCallback (shared FaseGroove module). Sound unchanged.

## [0.31.2] - 2026-10-24

- The piano roll playhead and the step lights follow the sound again (they lagged since 0.31.1).
- Shared FaseGroove code (updater, theme, link and MIDI writing helpers) now comes from the common module; no change to the sound or to saved projects.

## [0.31.1] - 2026-10-24

- Lighter: the groove is no longer rebuilt when its settings haven't changed, the editor does less work on every tick, the strings chorus is skipped when its mix is 0 and the reverb is not reset when unchanged. No change to the sound.
- The updater no longer carries the old 2.x numbering bridge.

## [0.31.0] - 2026-10-23

- Random riffs in Soulful, Deep, Gospel, Jackin', Jackin' Piano, Garage, Afro, Funky & Disco, Neo Soul and Chill are much more varied: DENSITY now works, and every roll adds accents, ghost notes, pushes, a last-beat turn, the garage skip and a bass line of the genre (before, a single bass hit per bar). Gospel random progressions have many more outcomes. The house genres play as before.
- Fixed: loading a project while playing could leave the sustain pedal down and answer notes hanging; a random riff's genre is saved (a jackin' riff no longer reopens as house); an edited loop no longer allocates memory on the audio thread; parameters are read without allocating.

## [0.30.0] - 2026-10-22

- A random riff follows the genre of the groove already playing. New riff, New rhythm and the dice on a part each write a new figure in that genre, and the next click is a different one.
- Piano house, '90s piano house and dance stabs keep the classic offbeat house figures, and the same house seed still builds the same riff. Jackin' and jackin' piano chop swung 16ths. Garage skips beats. Deep and soulful hold 7ths and 9ths. Gospel uses a wider voicing and passing chords. Afro keeps a tresillo. Funky stays on the syncopated 16ths. Neo soul and chill sit back on extended chords.
- The GENRE control stays hidden. A project saved with GENRE still opens and that value is still ignored.

## [0.29.0] - 2026-10-22

- New riff, New rhythm and the dice on a part again write a new classic piano figure on every click, as in 0.26.0. String stabs that follow the piano move with that figure.
- The GENRE combo, the per-genre riff grids, variations, fills, voicings and progressions, and the narrowed chord slots are removed. Jackin' grooves are the library's offbeat figures again.
- A project saved with GENRE still opens. That value is kept and ignored.
- The Guitar LEAD four-bar piano roll and the other 0.26.0 fixes stay.

## [0.28.0] - 2026-10-22

- New riff, New rhythm and the dice on a part each write a new piano figure, in every genre. Gospel, jackin', jackin' piano, garage, afro, funky, neo soul and chill no longer repeat one of two grids.
- An edited piano roll follows that new figure. The dice next to Browse still changes only the chords.
- Changing GENRE updates a random riff that is already playing. The same house seed still builds the same house riff.

## [0.27.0] - 2026-10-22

- A new random riff follows the selected genre: gospel, jackin', jackin' piano, garage, afro, funky, neo soul and chill use that genre's comping grid. Piano house, soulful, deep, '90s piano house and dance stabs keep the classic house figures, and the same seed still builds the same riff.
- Variations of jackin', garage, afro, neo soul and chill only rewrite the last bar, without the house push into the next bar. House-family grooves keep that push.
- Break and build-up for those five genres keep the groove's metre. A house build-up still drives straight 8ths, then 16ths.
- Mix fills and the realism accent follow the genre. Rolling a new riff sets that genre's voicing, and a new progression uses its chord moves.
- GENRE sits where it does in Fase Groove Drums and Guitar. It is the genre the dice write in, it is saved with the project, and choosing a groove sets it to that groove's genre. The chord slots are narrower so it fits.
- Guitar LEAD: the piano roll, in the small view and in the large editor, spans the same four bars as the step grid. The small view shows the whole cycle and zooms with Ctrl + wheel; the large editor scrolls and zooms. A note edited in a later bar stays in that bar.

## [0.26.0] - 2026-10-22

- Big piano roll: while it stays open it follows the current groove and a linked guitar in LEAD, including the four-bar comping cycle.
- A note still sounding at the end of a generated loop is closed on the loop boundary. The same happens to a comping note still held at the end of a clip.
- Guitar LEAD is shown only while LINK is on, the same condition playback and MIDI export already use.
- Loading a project releases notes that were still sounding, then plays the restored groove.
- A tempo-synced MIDI export reads the host tempo at the moment of export.
- Fills no longer read past the end of a scale run that is too short to hold them.

## [0.25.2] - 2026-10-22

- Big piano roll: with a linked Fase Groove Guitar set to LEAD, the large editor opens on the four-bar comping cycle, the same length as the small piano-roll view, so the piano's answers across the whole cycle are shown.
- Edited loops keep their own length. The cycle extension does not run while edited notes are stored, so a manual edit is not repeated across the longer cycle.

## [0.25.1] - 2026-10-22

- Big piano roll: when a linked Fase Groove Guitar is set to LEAD, the editor shows the same sparse comping notes the plug-in plays and exports (not the full groove pattern). The loop length matches the four-bar comping cycle used by the small piano-roll view.

## [0.25.0] - 2026-10-20

- Thirteen additional `Arranger:` presets coordinate palettes, articulation and balance with Fase Groove Arranger 0.4.7, including the updated Jackin in the funky/disco direction.
- Previous preset indexes and values remain available; saved projects are not rewritten and the theme and control layout stay unchanged.
- Separate keyboard, bass and strings guide rendering in new presets; centred/filtered/dry bass and an independent bass-line gate. Older states retain the original renderer.

## [0.24.0] - 2026-10-19

- Bass feel (Feel menu): Classic, Sub (the root voice-led in the low octave, E1-A2) or Sub + sidechain gaps (no bass note rings into the next beat). New instances start on Sub; older projects keep Classic.
- Groove realism (Feel menu, on in new instances): timing both ways around the beat on a slow bar-to-bar drift, the bass tighter than the chords, accents by place in the bar and over a four-bar phrase, two other takes of the groove in every phrase of four, a few off-beat stabs left out, and the last stab of a phrase answering a step up.
- Pedal & expression (Feel menu): sustain pedal (CC64) lifted on every chord change and pressed just after, expression (CC11) rising through the build-up; live and in the piano's exported clips.
- Guitar leads: the piano's answers no longer overlap or hang; an anticipation plays the next chord; answers are rolled, voiced in velocity (top note louder) and follow the section's level and Humanize; the exported clip closes every answer inside it; dropped chord notes no longer cut an answer of the same pitch.
- Fixes: a song's sections now play their own chord colours (the intro no longer sets the whole song's extensions); chord range and bass on/off revoice at once; switching from a library bass line back to a groove bass takes effect at once; the Pianist feel no longer loses top notes at block boundaries or at the clip start; the left hand no longer doubles the bass's own note, and a note struck by both belongs to the bass; an edited loop plays at the length its notes were carried to.
- Library bass lines: the 5th follows the chord (b5 on half-diminished chords), the 6th follows the key, and approach notes only play when the chord changes within the beat.
- Fills over chromatic chords run on that chord's notes; Quartal and Open 5ths voicings now move smoothly from chord to chord and follow the top line; the chord range is applied after the low-register clean-up.
- Random progressions in minor modes move like minor house (i - iv - bVII - bVI...).
- MIDI export: a single-track clip with every part puts the bass on channel 2; Separate tracks always contain Piano, Bass, Fills and Strings, so the clips of a song line up; a loop clip carries the notes still ringing at its end back to its start.

## [0.23.0] - 2026-10-19

- Shared Piano/Drums/Guitar control theme: matching buttons, menus, embedded Inter fonts, focus and active states; existing layouts are preserved.
- Note-offs keep the channel used by their note-on, including a channel change while playing.
- Old presets restore defaults for missing parameters instead of inheriting the previous preset.
- MIDI Start and Song Position Pointer replace the old clock position in the current block.
- Equal-time event ordering no longer needs the temporary allocation used by stable_sort.
- Empty audio blocks are handled without invalid sample positions.
- Development version renumbered from 2.23.0 to 0.23.0. Existing plug-in IDs and preset format are unchanged. The updater treats the former 2.x line as 0.x; already-installed 2.x builds need this renumbered build installed manually once.
- Editor look-and-feel no longer changes the process-wide default, avoiding interference between editors in a DAW.

- Guitar leads: much more varied answers. Every bar answers (the last one too, often pushing into the next phrase; the second now and then stays quiet), one or two windows a bar on any 8th or 16th, eight kinds of answer (stab, two hits, push, held chord, off-beat pair, three 16ths, anticipation, ghost and hit), and the piano's own groove in about a third of them.
- KEY shows the key itself ("KEY  A Dorian"); the chord display is a little narrower to make room. KEY can be switched on before LINK: it works once linked.

## [2.22.1] - 2026-10-19

- Safer exports: every .mid (and .wav) is written to a temporary file first; the one already there is replaced only once the new one is complete (a full disk or no permission keeps the old file).
- Room reserved for very large audio blocks (offline rendering): nothing grows on the audio thread.
- LEARN: an All Notes Off from the keyboard or the DAW drops the half-learnt chord; the next one starts clean.
- Looks like Drums and Guitar: the button reads LINK, LINK and KEY are blue, the TEMPO title is no longer covered.

## [2.22.0] - 2026-10-19

- Guitar leads: the piano's answers move and change. In four bars, three to five windows placed by the groove and NEW RHYTHM; in each one the piano plays its own groove or an answer of its own (a stab, two short hits, a push, a held chord, an off-beat pair) on the chord of the moment. Sound, grid, piano roll and exported MIDI all alike.
- **KEY** beside Sequencer (with LINK on): the same key and scale in Fase Groove Piano and Guitar. The panel's title is now just TEMPO to make room.

## [2.21.2] - 2026-10-19

- Guitar leads: the rhythm grid and the piano roll show what the piano plays then (four bars, only the chords that fill in; the bass as it is). The grid is only to look at meanwhile.

## [2.21.1] - 2026-10-19

- Guitar leads: the exported MIDI (clip, whole song, sections) is the piano as it plays then, only the chords that fill in; the bass and strings as they are. The drag tile says GUITAR LEADS.

## [2.21.0] - 2026-10-19

- **Guitar leads:** with LINK on and LEAD pressed in Fase Groove Guitar, the piano plays only a chord now and then (the first beat of every other bar and a push into each phrase); the button reads GUITAR LEADS. Without LEAD nothing changes.
- Lighter interface: the chords, the harmony and the groove picture are worked out 10 times a second, the playhead 30.
- Sidechain: no memory allocated on the audio thread, even when the host sends a block larger than announced.
- Older projects without lock data load safely (everything unlocked).

## [2.20.1] - 2026-10-19

- Lighter interface: the undo history is saved only after an edit, no longer a copy of the whole state twice a second.

## [2.20.0] - 2026-10-19

- **LINK and PLAY: no more stutters.** Linked, the beat goes on block by block and follows the shared
  clock gently (reading the system time each block made notes play twice or not at all).
- **LINK with Fase Groove Drums and Guitar:** the swing goes up to 1.5 (the heaviest shuffle), the
  same range as the drums and the guitar, so the shared swing sounds the same in all three.
- A random or edited groove still shares the genre of its last preset with LINK, and keeps itself
  when another genre comes in.

## [2.19.0] - 2026-10-18

### Added
- **LINK DRUMS shares the transport too**: the tempo, SYNC DAW and the play / pause / stop buttons
  follow Fase Groove Drums (0.9 or later), and both play the same beat at the same time, also
  without the DAW (they share one clock).

## [2.18.0] - 2026-10-18

### Added
- **LINK DRUMS** (Transport & tempo): the piano and **Fase Groove Drums** share the same genre and
  swing. Change the groove's genre or the swing in either one and the other follows; saved with
  the project.

## [2.17.1] - 2026-10-17

### Fixed
- **Separate tracks are named after the part of the song** too: *Piano Intro*, *Bass Intro*,
  *Strings Drop*... (they were only *Piano*, *Bass*), in every export: loop, section, whole song,
  all sections.

## [2.17.0] - 2026-10-17

### Added
- **6 new kinds of strings** (10 in all): *Offbeat stabs*, *Answer the piano* (in the piano's
  rests), *Pulsing 8ths*, *Half-bar pad*, *Disco octaves* and *Rise into chords* (a run of 16ths
  into each chord).
- **DRAG ALL SECTIONS** in the song window: every section at once, each as its own clip (intro,
  main groove, break...), laid out one after another by the DAW.
- **12 new bass lines with their own rhythm** (24 in all), not the groove's: *Pumping Offbeat
  Octaves*, *Chicago Root Drive*, *Jackin' Skip*, *Afro House Groove*, *Deep Sub Hold*, *Deep
  Seventh Answer*, *Garage 2-Step Bounce*, *Speed Garage Octaves*, *Disco Walk Up*, *Nu Disco
  Arpeggio*, *Funky Octave Skip*, *Soulful Hold & Push*. The bass menu groups them by genre.

### Changed
- **More musical grooves**: in a burst of three or more chords in a row the inner ones are played
  light (ghost notes), and a bar keeps at most 8 full chords; with the *Piano stabs* bass the bass
  no longer strikes again on every fast chop. Busy grooves breathe and the low end is cleaner.
- **Piano tab**: the strum direction is a full-size button (*STRUM: UP ↑*), the chord range sits
  under Movement and the knobs are bigger.
- **Strum** is back to how it was before v2.16.

### Fixed
- **Clips of the same export have the same length** for every instrument: an instrument that stops
  early (the outro has no bass, strings left out) no longer gives a shorter clip in the DAW.
- **The standalone app takes the keyboard when it opens**: the space bar plays at once, without
  clicking on the window first.

## [2.16.0] - 2026-10-17

### Changed
- **Strum is much clearer**: up to ~160 ms at 100% (was 90), stronger at low settings and no
  longer cut to half the note, so short stabs roll too: 15-20% is already a clear roll, heard and
  seen in the piano roll.

### Added
- **MY GROOVES remembers your groove**: the groove you saved or opened last (also with the project)
  is offered as **Save “its name”** (save over it in one click), ticked in the list, and already
  written in *Save this groove as…*.

## [2.15.0] - 2026-10-16

### Fixed
- **HEAR BASS changed the piano's notes**: it switched the bass off, and without a bass the piano
  voices its chords lower. Now HEAR is only a mute: the notes, the piano roll and the exports stay
  exactly the same.
- **Dragging clips to the DAW** again: since v2.14 the plug-in window stayed in the way. While you
  drag, the window now becomes a **thin strip** in its top-left corner (instead of the big tile),
  so the DAW is free where you drop.

## [2.14.0] - 2026-10-16

### Changed
- **Harmony & Scales redone**: on top what every instrument shares (key, scale, extensions,
  approach chord); below, three coloured tabs **PIANO** | **BASS** | **STRINGS**, each showing only
  that instrument's controls in a frame of its colour (bass and strings with a line on what they do
  and their MIDI channel). The strum direction reads *STRUM ↑ / ↓ / ↕*.
- **Undo / redo** arrows redrawn: the classic curved arrow with a clear head.
- **No more mini window while dragging** a clip: it stayed where the plug-in window was and got in
  the way when dropping on the DAW. Still available in OPTIONS, now off by default (also for
  projects saved with it on).

## [2.13.0] - 2026-10-16

### Added
- **The strings in the piano roll**, in red, edited note by note like the piano and the bass.
- The big piano roll's **EDIT** row: **PIANO** (amber) | **BASS** (cyan) | **STRINGS** (red). Only
  that instrument's notes can be touched; the other two stay see-through in their colours. It
  replaces DRAWS and SHOW.
- **Song window: INSTRUMENT** (**ALL** | **PIANO** | **BASS** | **STRINGS** | **TRACKS**) above the
  tiles, so a section or the whole song can be dragged for any instrument without leaving it.

### Changed
- **The small piano roll shows one instrument at a time** (the piano first): PIANO / BASS / STRINGS
  at its bottom right. Double-clicking it opens the big one on the same instrument.
- **Harmony & Scales in the instruments' colours**: the captions (and a bar on the menus) say what
  each control changes: amber the piano only, cyan the bass, red the strings; key, scale and
  extensions (all of them) stay neutral. The strings' colour is now red everywhere.
- Export *Notes*: **Everything**, **Piano only**, **Bass only**, **Strings only**, then **Separate
  tracks**.

## [2.12.1] - 2026-10-16

### Fixed
- **Full screen in the standalone app** still cut off the bottom on Windows: the system's maximise
  put the window under the taskbar. Full screen (the corners button, or a double-click on the title
  bar) now fills the screen's usable area, above the taskbar.

## [2.12.0] - 2026-10-16

### Added
- **Strings**: a third part, next to the piano and the bass, for body and volume. Always on **MIDI
  channel 3**. **Pad** holds every chord until the next one (3rd, 7th, 5th and root, voice-led so
  the notes move as little as possible), **High pad** sits an octave up, **Wide pad** adds the root
  and fifth an octave above the bass, **Stabs with the piano** doubles the piano's chord hits. Off by
  default, so existing projects sound the same.
- **STRINGS** switch next to PIANO and BASS (under *Hear*): on / off, remembering the last kind.
- The guide sound plays the strings with its own string ensemble (slow bow attack, vibrato, long
  release).
- Export: **Strings only** clips (*Strings Intro - ...*), a Strings track in *Separate tracks*, and
  the strings in the clips with everything. TOTAL random can switch them on.

### Fixed
- **Full screen in the standalone app** made the interface larger than the screen: the window kept
  the interface's shape, so a wide screen forced it taller. It now takes any shape and the
  interface stays inside, centred.

## [2.11.0] - 2026-10-16

### Added
- **Drag one section of the song**: in the song window click a section on the timeline and drag it
  with **DRAG THIS SECTION**; the clip is named after it (*Piano Intro*, *Piano Main groove*,
  *Piano Drop*...). The whole song has its own **DRAG THE WHOLE SONG** tile.
- Dragged and saved clips are named after the instrument and the song section first
  (*Piano Intro - Am9-D9 ...*, *Bass Drop - ...*).

### Fixed
- **SYNC DAW in the standalone app** always showed 120 BPM: the app has no DAW to read. It now
  follows a **MIDI clock** (tempo, start / stop, song position) sent from your DAW, and says *No
  DAW* when none arrives.

## [2.10.0] - 2026-10-16

### Added
- **7 new piano grooves** (179 in all), on classic piano house and jackin' piano figures: *Rolling 16th Keys*, *Late Dotted Stabs*, *Double Hit Stabs*, *Pocket Three
  Stabs*, *Offbeat Run Chops*, *Front Loaded Hook*, *Answer Run Keys*.
- **18 new Dorian progressions** (112 in all), in *Deep house*: *Dorian Climb i - VII - ii - IV*,
  *Dorian Return i - v - IV - i*, *Dorian Bloom i - VII - III - IV*, *Dorian Arrival III - IV - v - i*
  and more.

### Changed
- **A more authentic piano house sound**: compact chords (3 notes within a 9th, the top around F4),
  the classic house stab. The plug-in now starts with the **Upper triad (house stab)** voicing and a slightly lower register, and the *House Piano Loop*, *Piano House
  Anthem* and *Classic Piano House* styles use compact stabs. Saved projects keep their sound.

## [2.9.0] - 2026-10-16

### Added
- **Groove from MIDI**: dropping a .mid file now reads its **rhythm** too (chords on top, low notes
  as the bass, with accents, ghost notes and holds); choose *Chords + rhythm*, *Chords only* or
  *Rhythm only*. The rhythm becomes your User pattern.
- **Live keys** (OPTIONS → SETTINGS): the lowest octave of a MIDI keyboard (notes 24-35) controls
  the groove - sections on the white keys, a fill in the next bar, new riff, hear piano / bass,
  sequencer, play / pause on the black ones and B.
- DNA: **Straighter** - every hit on the 8ths, no ghost notes or pushes, less swing.

### Changed
- **Sections colour the harmony**: lighter chords in the intro / outro, fuller ones in the drop,
  the main loop, break and build-up as chosen. Automatic.

## [2.8.0] - 2026-10-15

### Changed
- **Random riffs as busy as their density**: at most 12 (sparse) to 20 (busy) chord hits in two
  bars, and never more than 3 hits in a row (4 when busy) - the middle of a longer burst becomes a
  ghost note. Sparse riffs no longer come out crowded.
- **Fills that suit the groove**: *Mix* (and the fill that closes an *Evolve* cycle when the fills
  are off) picks short fills for a busy groove (push stabs, chops, a roll), runs and glissandos for
  a sparse one, something in between otherwise. A fill style you choose is still played as is.

## [2.7.0] - 2026-10-15

### Added
- **Groove evolution** (Variation menu, now also in the simple view): *Evolve over 8 / 16 bars* -
  the same groove grows in four steps: as written, + ghost notes, + a variation with a little more
  energy, and a fill on the last bar into the next round.
- **Chord range** (Harmony, ADVANCED): a two-thumb slider that keeps every chord note between a
  lowest and a highest note.

### Changed
- **Bass and chords keep clear of each other** by themselves: below E3 the chords keep only roots
  and 5ths (3rds, 7ths and extensions move up an octave), and with the bass on no chord note goes
  under it. No new control.

### Fixed
- The simple / advanced view follows a project restored while the window is open (and undo / redo).
- The sidechain's check for a host handing back the plug-in's own output now allows for rounding.
- A safety check in the random generator.

## [2.6.0] - 2026-10-15

### Changed
- **Simpler interface**: the Harmony, Groove and Guide sound panels start in a **simple view** with
  the main controls; **ADVANCED** (in each panel's header) shows them all, **SIMPLE** hides them
  again (saved with the project).
- Ready-made progressions open with a **BROWSE...** button that shows the loaded progression's name
  (instead of the grey "Load a progression..." menu).

## [2.5.0] - 2026-10-15

### Added
- **🎲 TOTAL** (top, next to PRESETS): random style, key, progression, groove and sometimes harmony,
  bass, sound and feel, all at once. Undo with ↶, RESET to start over.

### Changed
- **Piano off** now works like bass off: the chords disappear from the grid (with a hint to turn
  them back on), from the VELOCITY page and from the Launchpad / Push pads.
- Launchpad / Push: the four lower buttons of the right column are now **NEW RIFF** (they were LOCK).
- **Lighter on the CPU**: the guide sound's voices use table sines and running envelopes instead of
  per-sample sin / exp / tanh, about **2.3× faster** on average (Rhodes, organs and Wurlitzer up to
  3-4×), with the same sound. The sidechain input is only analysed when it is the pump's source.

## [2.4.0] - 2026-10-15

### Added
- **Launchpad or Push as a hardware grid** (Novation Launchpad Mini MK3, X, Pro MK3, Ableton Push 2
  and Push 3 in User mode; OPTIONS → SETTINGS):
  the pads show the groove with the playhead (chords on top, bass below) and edit it like a click
  on the grid; the round buttons play / stop, roll new rhythms, switch the sequencer and the parts,
  and roll or lock parts A-D. Works with the plug-in window closed.

## [2.3.0] - 2026-10-15

### Added
- On the **VELOCITY page** the random buttons and the A-D strip change **only the velocities**:
  🎲 PIANO / 🎲 BASS / NEW RIFF give new random velocities (the rhythm stays), the A-D menus pick
  whose velocities play in each half bar (e.g. *A A A A*), each part has its own 🎲 and LOCK.
- A **sidechain meter** next to the Sidechain menu shows the signal arriving (and *Pump 0%* when
  the depth is at zero).
- **Sequencer** switch (Transport & tempo panel): off, the groove doesn't play with the DAW, so the
  MIDI clip you dragged onto the plug-in's own track doesn't play twice. Incoming MIDI still plays
  the guide sound (and the tempo pump still follows the DAW); ▶ still previews.

### Changed
- **Holds** (a note that rings on, not a new one) look like a tail joined to their note in the grid,
  with their own tooltip. On the VELOCITY page they show their note's level, and dragging them sets
  that note's velocity.

### Fixed
- The **external sidechain** did not show up in Ableton Live (VST3): the input is now a real
  sidechain bus, active by default. After updating, rescan the plug-ins in Live once.
- A host feeding the plug-in's own output back into the sidechain no longer ducks it.

## [2.2.0] - 2026-10-15

### Added
- **VELOCITY page** (green button next to EDIT GRID, in the grid view): every hit of the chords
  and the bass is a **green fader** as tall as its velocity. Drag one (or across several) to set
  it, double-click for automatic again, right-click to reset a row or everything. The levels are
  relative to the Velocity knob, saved with the project and in *MY GROOVES*, follow the A-D order
  and are cleared by the random buttons for what they change.
- **Controllable sidechain** in the Guide sound panel:
  - **Sidechain**: *Tempo (internal)*, ducking on the tempo, or *Sidechain input (external)*,
    following a track sent to the plug-in's new **sidechain input** (e.g. the kick).
  - **Rate** (1/4, 1/8, 1/2, 1/16) for the internal one and **Release** (how fast the sound comes
    back) for both. *Pump* is the depth.

### Changed
- The *Guide sound* switch sits next to the sound menu, to make room for the sidechain controls.

## [2.1.0] - 2026-10-15

### Added
- **A bigger library**, all for soulful, deep and jackin' house, checked for how well the chords
  sound together:
  - **40 new progressions** (94 in all): soulful and gospel (Soul Cycle, Sunday Gospel, Classic
    Soul, Sunrise, Vocal Lift, Church Turn...), deep (Late Night Minor, Deep Float, Minor Two,
    Midnight...), jackin' (Jack Vamp, Funk Turn, Chicago Shuffle...), circle of fifths, borrowed
    chords and modal.
  - **30 new grooves** (172 in all): piano house loops on the dotted-8th figures, soulful
    comping with pushes, gospel chops, deep pads and dub chords, jackin' 16ths and chops.
  - **3 new extensions**: *Lush 11ths* (m11, maj9#11, 13 on dominants), *Soulful 13ths*,
    *Funky 7#9*.
  - **3 new voicings**: *Upper triad (house stab)*, *Spread 10ths (2 hands)*, *Open 5ths (deep pad)*.
  - **12 new styles** (28 in all): Sunday Soulful, Deep Night Pads, Chicago Jack, Piano House
    Anthem, Vocal House, Deep Soul Keys, Gospel Chops, Jackin' Funk, Classic Piano House, Deep
    Minimal, Soulful Lift, Jackin' Piano Chicago.
- Bass mode **Piano stabs (own rhythm)**: the piano-stab bass on the bass row's rhythm.

### Changed
- Every random button (🎲 RANDOM, 🎲 NEW RIFF, 🎲 PIANO, 🎲 BASS, the dice of the parts) looks the
  same: a neutral button with a violet dice.

### Fixed
- **🎲 PIANO changed the bass too** with the default *Piano stabs* bass (which plays under every
  piano stab). Now the bass rhythm you hear is kept on the bass row (mode *Piano stabs (own
  rhythm)*) and only the piano changes.

## [2.0.0] - 2026-10-15

### Changed
- **New interface.** A clean "studio" look: graphite surfaces, one warm accent (amber: the piano
  and the main actions) and one cool accent (cyan: the bass and "playing"), violet for fills, the
  **Inter** typeface embedded (the same on every system), flat panels with hairline borders and
  small letter-spaced titles, studio knobs, slim menus, switches, tooltips and scroll bars.
- **One family of buttons with drawn icons**: lit = on, buttons that belong together are joined,
  each group has a caption.
- **Transport** at the top (⏮ back to the start, ▶ / ❚❚ play / pause, ■ stop) instead of
  PREVIEW: pause resumes where it stopped; the space bar is play / pause.
- **HEAR 🔊 PIANO / 🔊 BASS** switches above the piano roll (🔇 when muted), **NEW RHYTHM
  🎲 PIANO / 🎲 BASS**, **🎲 RANDOM** for the progression, 🎲 NEW RIFF, undo / redo, full screen
  and options with icons.
- **Piano roll editor** toolbar in captioned groups: transport, tools, draws, grid (snap magnet,
  grid size, quantize), show, hear, zoom, follow; ✕ to close.
- The current chord in a display, a top bar for the logo and the utilities.

## [1.28.0] - 2026-10-14

### Added
- **Edits follow the settings:** after editing notes in the piano roll you can still change key,
  scale, chords, voicing, Top +8va, the groove...: the notes are generated again and your edits are
  carried over (deleted notes stay deleted, moved / lengthened / softer notes change the same way,
  added notes follow the chord).
- **Multiple selection** in the piano roll: rubber-band rectangle, Ctrl / Shift + click, Ctrl + A;
  move, transpose, delete, quantize and set the velocity of all of them.
- **HEAR BOTH / PIANO / BASS** inside the piano roll editor.
- **Full screen** button (in a DAW the plug-in fills the screen).
- **The standalone app restarts by itself after an update** (portable copy: replaced and reopened;
  setup: it closes, the setup runs and opens it again).

### Fixed
- The space bar works as soon as you come back to the window, without clicking in it first.

## [1.27.0] - 2026-10-14

### Added
- **Piano roll editor tools**, each with its own cursor: DRAW (pencil), MOVE (arrow), ERASE
  (eraser: click or drag over notes).
- **Free movement** of the notes by default; **SNAP** to stick them to the grid (Alt inverts) and
  **QUANTIZE**.
- **DRAWS PIANO / BASS** in the notes' colours, **SHOW ALL / PIANO / BASS**, **FOLLOW** (the view
  follows the playhead).
- **Space bar** plays / stops the preview, and a round **▶ / ■** button next to PREVIEW.

### Fixed
- **HEAR** in VARIANTS (and in the voicing coach) did nothing with the DAW stopped and the preview
  off: it now starts the preview, and stops it again when the window closes.

## [1.26.0] - 2026-10-14

### Added
- **Piano roll editor:** **EDIT NOTES** (or a double-click on the piano roll) opens it big, with
  zoom, to edit the notes one by one: add, move, lengthen or shorten, delete, transpose with the
  arrows, and a **velocity lane**. Your notes play and are exported instead of the generated ones
  (main groove and drop) until **BACK TO GENERATED**; they are saved with the project and undone
  with ◀.
- **Hook** in the house pedal top line: every second bar the last stab steps to the next note of
  the scale and comes back, the classic piano house hook.
- **Left-hand octaves:** with the piano-stab bass the accented stab and the push play the root
  and its octave.

### Fixed
- **Dragging the whole song** from the song window: the window now shrinks to the mini tile like
  the normal clip, so you can drop it in the DAW (before, the plug-in covered the DAW).

## [1.25.0] - 2026-10-14

### Changed
- **Piano grooves in the classic house piano style.** The chords now share **one top
  note** (new *House pedal* top line, the default: their 5th, 7th or 3rd, stepping only to the
  nearest chord tone when a chord doesn't have it), so the riff no longer sounds like random
  notes jumping around inside the bar. The ▲/▼ hits became **neighbour notes** on the top voice
  only (the chord under it stays); with the pedal top line plain ▲/▼ hits keep the top note still.
- **Bass in every stab, no flams:** *Piano stabs (bass in every chord)* is the default bass; the
  bass never plays a 16th before or after a chord any more (it sounded like two hands that
  missed each other).
- **NEW RIFF / RND PIANO** build riffs from the classic piano house loop figures (the dotted-8th
  3-3-3-3-2-2 family and its relatives), repeat their bar like a house loop and keep a steady
  touch (no random accents or ghost notes).
- House styles (STYLE menu) use the pedal top line.
- **New layout of the bottom of the window** (a little taller):
  - **PIANO ROLL** (default view): every note that plays (chords, bass, fills) on a keyboard,
    the chord names above and the playhead; **EDIT GRID** switches to the rhythm grid.
  - **BOTH / PIANO / BASS** instead of the two SOLO buttons.
  - **EXPORT MIDI** panel: notes and length, a clear drag tile that shows what it holds,
    **SAVE .MID…** and **FULL SONG…** (the mini-window switch is in OPTIONS → SETTINGS).
- **Song window:** a timeline of the sections, column names, the song length in minutes, and the
  whole-song export in one place: drag it, **SAVE SONG .MID…** or **ONE .MID PER SECTION…**.
- **Circle of fifths** redrawn: bigger, flat and clean; the chords of the scale stand out, the
  others stay faint; the chords you use are tinted with their harmony colour; the progression is
  joined by soft curves under the names instead of arrows over them.
- **MORPH:** the target is chosen in the groove browser (genres, search, favourites) or with
  ◀ ▶, instead of an endless menu.
- **FEEL:** its own heading above the knobs, with the **Feel ▾** menu and **NEW FEEL**.
- *Play mode* moved next to *MIDI out*.

## [1.24.1] - 2026-10-14

### Fixed
- **Tempo of exported MIDI files:** a tempo just typed in (with the DAW sync off) was not in the
  file until the audio had run; the file now always has the tempo set now (or the DAW's).
- **Separate tracks:** the bass follows the *MIDI out* setting like the other exports (channel 2
  only when *Bass on channel 2* is chosen).

### Added
- Tests: exported tempo (manual and DAW), bass channel in every export, and a whole song with a
  different fill on every section (no hanging or doubled notes at the changes).

## [1.24.0] - 2026-10-14

### Added
- **Chord Variation Lab** (**VARIANTS** in the Progression panel): more soulful, gospel, deep
  and chromatic versions of your progression, same key and length (the rhythm stays); HEAR each
  while the loop plays, KEEP or CANCEL.
- **Humanize per voice:** *Feel* under the Humanize knob (Even, Pianist with a singing top note,
  Laid-back bass, Tight bass) and **NEW FEEL** for another repeatable humanization (saved with
  the project).
- **A fill per song section** in **SONG**: as set, none, or any fill style on the section's last
  bar; you hear it while that section loops.
- **Separate tracks** in *Notes*: one MIDI file with Piano, Bass and Fills tracks,
  tempo and section markers.

### Fixed
- Some texts of the windows added since v1.18 (browsers, Voicing Coach, SONG, MORPH, DNA) stayed
  in English after changing the language.

## [1.23.1] - 2026-10-14

### Fixed
- **Damaged presets:** a preset file that is damaged or not a Fase Groove Piano preset is no
  longer reported as loaded; nothing changes and a message says so.
- **MIDI analyzer:** a pick-up note before the loop, inversions (F/A is F, not Am), short stabs
  over a held bass, sus4 chords and root + 3rd stabs are now read correctly. The result window
  shows a **reliability** (high, medium, low).

### Added
- Tests: damaged / foreign / empty preset files, chords on channel 1 and bass on channel 2 in the
  exported MIDI, and ten tricky cases for the MIDI analyzer.

## [1.23.0] - 2026-10-14

### Added
- **Musical DNA** (**DNA** above the grid): five intentions, *More soulful*, *Funkier*, *More
  minimal*, *More energy*, *More sophisticated*; each click takes the groove one step further
  (rhythm, feel, extensions, voicing). *Keep the rhythm* / *Keep the harmony* limit what changes;
  the chords never change and locked parts stay.

## [1.22.0] - 2026-10-14

### Added
- **Groove morph** (**MORPH** above the grid): turn your groove into another one step by step with
  an *Amount* slider, live in the grid; locked parts stay; KEEP or CANCEL.
- **Song arrangement** (**SONG** in the MIDI clip panel): bars of each section (or leave it
  out), **NEW VARIATION** for one section only (e.g. a different Drop), back to ORIGINAL, and
  **SAVE EACH SECTION AS .MID…** (one file per section). Used by the *Song* clip and by *Song
  section* while playing; saved with the project.

## [1.21.0] - 2026-10-14

### Added
- **Voicing Coach** (the **A/B** button next to *Voicing*): two voicings of your progression side
  by side, drawn note by note with the top line, plus range, voice movement per chord change,
  biggest top-note leap, muddy low notes and semitone rubs. **HEAR A / HEAR B** switch between
  them while the loop plays (the chords never change), and a short verdict says which is smoother
  or more compact.

## [1.20.0] - 2026-10-14

### Added
- **Bass line library** in the *Left-hand bass* menu (now grouped): 12 bass lines that
  follow your chords, each with its own rhythm: *Disco* (Disco Octave Gallop, Disco Octave Push,
  Philly Walk, Boogie Line), *Funky* (Funk Sixteenths, Slap & Pop, Dead Note Groove), *House*
  (Deep House Root, Offbeat House, Garage Skip), *Soulful* (Soulful Walk, Gospel Walk). They use
  3rds, 5ths, 6ths, 7ths, octaves, dead notes and approach notes into the next chord.
- The grid shows the line's rhythm; **RND BASS** picks another line; editing a bass cell turns
  the line's rhythm into your own.

### Changed
- Styles *Nu Disco*, *Funky Disco*, *Gospel House* and *Disco Piano* now use a bass line.

## [1.19.0] - 2026-10-14

### Added
- **MIDI analyzer:** drop a .mid file on the window (or *Import a MIDI file…* in the progression
  browser). It estimates key (major, Dorian or minor), chords and how long each lasts, finds the
  loop and loads it as the progression, showing the notes outside the scale. It is an estimate:
  check the chords and fix them on the circle, or undo.
- **Favourites and Recent** in the groove and progression browsers: click the ☆ star to keep
  a groove or a progression; Recent lists the last twelve you tried. Saved for all projects.

## [1.18.2] - 2026-10-14

### Fixed
- **Portable updates are now all-or-nothing:** every file is checked before anything is touched,
  and if any step fails, everything already replaced is put back (no half-updated plug-in).

### Added
- **Plug-in tests**, run on every build for Windows, macOS and Linux: project state and old
  presets, undo snapshots, exported MIDI files (note pairs, channels, length, song markers), DAW
  transport (play, stop, seek, loop, tempo changes, odd block sizes, SOLO BASS) and the update
  swap with simulated failures.

## [1.18.1] - 2026-10-13

### Fixed
- The groove and progression browsers didn't open again after being closed once.

## [1.18.0] - 2026-10-13

### Added
- **Groove browser:** the *Groove* menu is now a window with genres on the left and the grooves
  on the right, each with a picture of its rhythm, a search box and your saved grooves. Click to
  hear, double-click to close. **◀ ▶** arrows step through the grooves.
- **Progression browser:** the same window for *Load a progression…*, with the chords of each
  progression in your key.
- **SOLO PIANO / SOLO BASS** above the rhythm grid (SOLO PIANO replaces BASS: ON / OFF).

### Changed
- **Smarter updates:** a copy installed with the Windows setup is updated by the setup without
  the wizard (same folders and parts); a portable copy gets the zip and its files are replaced
  where they are (Windows, macOS, Linux). Only when the files can't be written is the download
  shown to copy by hand.

## [1.17.0] - 2026-10-13

### Added
- **MY GROOVES** above the rhythm grid: save the grid (both hands) as your own groove and load
  it back on any progression.
- **One folder for your files:** `Documents/Fase Groove Piano/` with `Presets/`, `Grooves/` and
  `MIDI clips/`. Presets saved with older versions are copied there automatically.

### Changed
- **DAW automation:** all parameters were already automatable; they are now grouped (Harmony,
  Progression, Groove, Tempo & MIDI, Guide sound) so the DAW's automation list is easy to browse.
- Dragged clips go into `MIDI clips/`, which is also where *Save .mid…* starts.

## [1.16.0] - 2026-10-13

### Changed
- **Livelier piano:** notes now ring into the space before the next hit like a pianist's hand
  (Gate is the share of that space), instead of all being cut short; normal hits play just below
  the accents and the default velocity is 118, so the piano sounds bright instead of dull.
- **House piano styles** (*House Piano Loop*, *'90s Piano House*, *Future House*) now use the
  new piano-stab bass.

### Added
- **New bass mode "Piano stabs (bass in every chord)":** the root plays with every chord hit,
  plus the bass's own hits: one big, full stab, the house piano way.
- **RND PIANO and RND BASS** above the rhythm grid: a new random rhythm for one hand only.
- **6 new Piano House grooves** (142 in total), made for the piano-stab bass.

## [1.15.0] - 2026-10-13

### Added
- **Automatic updates from GitHub:** when you open the plug-in it checks (once per session)
  whether a newer version exists. If so, it downloads it and shows you what's new (the changelog,
  in Italian when the plug-in speaks Italian); nothing is installed until you confirm with
  **INSTALL NOW**. Also **LATER** and **SKIP THIS VERSION**.
- **OPTIONS → SETTINGS:** *Check for updates automatically (GitHub)* switch (on by default) and a
  **CHECK NOW** button.

### Changed
- Privacy policy updated: the update check is the only internet connection, and it can be
  switched off.

## [1.14.0] - 2026-10-13

### Added
- **"Chromatic & borrowed" progressions:** 16 new presets (54 in total) with the chords dance
  producers borrow from outside the scale: maj9 chords sliding by a tone, the minor iv, bIII / bVI /
  bVII, the Neapolitan bII, dominant chords like III7, VI7 or bVII7. They load as free chords on the
  circle of fifths; the in-scale chords stay normal degrees.
- **Free dominant chords:** a free chord can now also be a dominant 7th (V7 of a minor key, backdoor
  bVII7, secondary dominants).
- **New voicing "Octave triads (disco)":** a plain triad doubled an octave up (R 3 5 R 3 5), the
  bright disco and nu disco piano.
- **New genre "Dance Stabs"** (8 grooves, 136 in total): short chords on 3-3-3-3-2-2 figures, with
  the bass doubling every stab.
- **Two new styles:** *Future House* and *Disco Piano*.

### Changed
- The progression menu now opens in four columns.

## [1.13.0] - 2026-10-13

### Added
- **16 "Piano House" grooves** (128 in total), first in the menu: the classic house piano loop
  language, rootless chords on syncopated offbeats (often every three 16ths) over an octave bass
  on the 1 and the "&" of 2.
- **STYLE → House Piano Loop**, now the first style.

### Changed
- **House piano voicings:** the voicing engine now accepts the semitone between the 9th and the
  minor 3rd inside the chord, so it plays the classic rootless shapes (Am9 = G B C E,
  b7-9-b3-5; Gmaj9 = A B D F#, 9-3-5-7) instead of avoiding them.
- **New defaults** (new instances and RESET): Rootless voicing, register C#4, gate 70%,
  velocity 108, Movement Off (one voicing per chord, the house way).
- **Random riffs:** half of them now start from the classic piano house loop figures (with an
  octave bass), and riffs no longer add inversion moves on their own.

## [1.12.0] - 2026-10-13

### Changed
- **Strum rewritten:** the roll is now a real time (up to ~90 ms at 100%) instead of a note
  value, so it sounds the same at any tempo; it accelerates slightly like a pianist's hand, never
  takes more than half the note (short stabs stay tight) and never rolls ghost notes.
- **Strum direction:** Up, Down or Alternate (up on the beat, down off it), with the button under
  the Strum knob.
- **Chord roll fill:** a flowing arpeggio of eight 32nd notes sweeping up the next chord from an
  octave below, instead of four stiff 16ths.

## [1.11.0] - 2026-10-13

### Added
- **Tips everywhere:** rest the mouse on any knob, menu or button and a tip explains what it
  does. They can be switched off in **OPTIONS → SETTINGS** ("Show tips when the mouse rests on a
  control"); the choice is remembered for all projects.
- **Standalone app in your language:** the window's Options menu (Audio/MIDI settings, save and
  load state, reset) and the audio/MIDI settings dialog now follow the interface language.

### Changed
- **Cleaner chord movement:** hits that move up or down now play the **top three notes** of the
  chord as a clean close-position inversion, like a pianist's right hand, instead of turning the
  whole 4–5 note chord over (which caused jumps and rubs at the top).

## [1.10.0] - 2026-10-13

### Added
- **Chords that move inside the bar:** a hit can now play the same chord one inversion **up**
  or **down** (▲ / ▼ in the grid, *Hit, voicing up / down* in the right-click menu), so the top
  note draws a little melody, the way a piano player builds a riff.
- **16 new "Jackin' Piano" grooves** (112 in total) built on that movement: Chicago Piano Bounce,
  Jack Stab Melody, Piano Call & Answer, Swing Piano Chops, Gospel Jack Keys, Offbeat Inversion
  Stabs, Three Three Two, Late Night Jack Piano, Piano Riff Runner, Warehouse Piano, Jackin'
  Gospel Answer, Shuffle Piano Stabs, Disco Jack Piano, Deep Jack Piano, Piano Hook, Organ Piano Jack.
- **STYLE → Jackin' Piano:** house piano, short swung stabs, top octave, push-stab fills.
- **Movement** (Harmony panel): voicing movement for **every** groove: Off, Subtle (default) or
  Lively. The chords move by inversions instead of sounding flat; the jackin', gospel, disco and
  organ styles use Lively.

### Changed
- Twelve existing grooves now move by inversions too (Classic Offbeat Stabs, Soulful Push,
  Gospel Bounce, Chicago Jack, Jackin' Stabs, Jack Bounce, Jackin' Push, Chicago Organ Jack,
  Jackin' Shuffle, Soulful Sunday, Offbeat Doubles, Funky Upstrokes) instead of repeating the
  identical chord on every hit.
- **Random riffs:** the answer phrase now moves by inversions against the motif (call and
  response with a melody on top).

## [1.9.0] - 2026-10-13

### Added
- **Top line:** choose the melody the top notes of the chords draw: Smooth (auto), Steady,
  Rising, Falling or Arch.
- **Manual inversions:** ▲▼ arrows on every chord slot (up to three steps each way).
- **Variations:** every 4 or 8 bars the last bar plays a variation of the groove.
- **Groove length:** 1, 2 or 4 bars (4 = the groove followed by its variation).
- **Walking** and **Syncopated octaves** bass.
- **LEARN:** play chords on your MIDI keyboard and they fill the progression slot by slot
  (scale chords become degrees, the others free chords).
- **User presets:** save, load and delete your own setups (PRESETS, top of the window).
- **Undo / redo** (◀ ▶ or Ctrl+Z / Ctrl+Shift+Z) for every change except the window size.
- **Save all parts to a folder:** the loop and the whole song, each as full, chords only and bass
  only, in one click (Save .mid… menu).
- **Three new guide sounds:** Wurlitzer, Gospel Organ (Leslie) and Warm Pad.
- **Chorus** and **Pump** (sidechain-style ducking on every beat) on the guide sound.
- Automatic **crescendo** through the build-up.
- **Website** (`docs/index.html`, English/Italian) and an animated demo in the README.
- The macOS build can now be **signed with a Developer ID and notarized** automatically, as soon
  as the Apple Developer secrets are added to the repository (otherwise ad-hoc signing, as before).

## [1.8.0] - 2026-10-13

### Added
- **8 new fill styles (11 in total):** Gospel run (2 beats), Chromatic walk-up, Push stabs,
  16th chord chops, Gospel thirds, Piano glissando, Blues lick and **Mix**, which plays a different
  fill every time. Every fill aims at the top note of the next chord.
- **Fills every bar**, besides every 2, 4 or 8 bars.
- Some STYLE setups now include fills (Soulful, Gospel, Jackin', '90s Piano, Organ Jack, Nu Disco,
  Funky Disco, Neo Soul).

### Changed
- **More musical grooves:** a pianist's touch in the engine: fast repeated chord hits play a
  lighter voicing (the top three notes), ghost notes only the top two, and steady 8th-note bass
  lines bounce between root and octave like a disco/house bass player. The busiest grooves were
  rewritten with lighter, more idiomatic bass lines and chops (Slap Bass Funk, Jackin' Stabs,
  Disco Jack Chops, Jackin' Shuffle, Ghetto Jack, Praise Break, Funky Clavinet 16ths, Samba House,
  Bassline House, Jack Bounce, Funky 16ths, Funk Clav Chops, Gospel Shout 16ths).

## [1.7.0] - 2026-10-13

### Added
- **62 new grooves (96 in total) in 10 genres:** Soulful, Deep, Gospel, Jackin', Garage & UK,
  Afro & Latin, Funky & Disco, '90s Piano House, Neo Soul & Broken, Chill & Pads. The groove menu
  opens in columns with one heading per genre.
- **STYLE:** twelve one-click setups by genre (Classic Deep House, Soulful House, Gospel House,
  Jackin' House, '90s Piano House, Organ Jack, Nu Disco, Funky Disco, UK Garage, Afro House, Neo
  Soul, Chill Lounge): progression, harmony, groove, feel and sound together; the key stays.
- **RESET:** puts every setting back to its default after a confirmation (the language stays).

### Changed
- **Much more musical voicings.** Every voicing is now chosen like a pianist would: no semitone
  rubs between neighbouring notes, no muddy small intervals in the low register, no minor 9ths,
  no clusters of seconds, the 9th above the 3rd, smooth voice leading and a singing top line.
  Rootless and Shell voicings now always keep the 3rd and the 7th (e.g. Am9 = C E G B).
- **Much more musical random riffs (NEW RIFF / RND).** They are now built from house comping
  figures: a half-bar motif, an answer, the motif again and a new ending (A B A B'), with
  accents on the right beats, an optional push into the next bar and a simple bass figure that
  locks to the riff, instead of random 16ths.
- The voiced progression is cached, so the new voicing engine costs no extra CPU while playing.

## [1.6.0] - 2026-10-12

### Added
- **Harmony colours:** every chord is coloured by how well it sounds with the chords next to it
  (shared notes, voice leading, root movement, staying in the key): green = sounds great,
  amber = good, grey = clashes. You see it as a bar on top of each chord slot (with a hint on
  hover) and on the dots and arrows of the circle of fifths.

### Changed
- **New circle of fifths:** the chords of the scale are highlighted with their Roman numerals,
  the centre shows key and mode, the progression is drawn as numbered dots with arrows showing
  the order, dots sit outside the rings so the chord names stay readable, repeated chords are
  spread out so every dot can be grabbed, a colour legend sits under the wheel, and tooltips
  explain every slice.

## [1.5.0] - 2026-10-12

### Added
- **5 new scales:** Locrian, Harmonic Major (gospel minor iv), Lydian Dominant (funky I7#11),
  Mixolydian b6 (soulful borrowed iv) and Phrygian Dominant (dark deep house): 13 in total.
- **4 new extensions:** 6/9, Add 9, Sus (9sus4) and *9ths + altered V* (degree V becomes a gospel
  13(b9), or 7(b9,b13) in minor keys).
- **2 new voicings:** Shell (3rd, 7th and top colour note) and Drop 2+4 (open pianist voicing).
- **Approach chord:** the gospel half-step slide into each chord change, from above or from below,
  for chords and bass (only where that hand is playing).
- **16 new progressions** (38 in total), including Gospel Plagal, Lydian Dom Funk, Soul Borrowed,
  Dark Deep, Deep House Classic, Neo Soul and eight new jackin' & funky ones (Jackin' Stab, Jack
  Swing, Funky Dominant, Disco Jack, Ghetto Funk, Phrygian Jack, Lydian Jack, Chicago Bounce).
- **Drag the dots on the circle of fifths:** drag a chord of the progression onto another chord of
  the scale (drop targets are outlined in pink) to change it.
- **Free chords:** with the switch under the circle on, drop a dot anywhere, even outside the scale
  (e.g. bVI). The slot shows "Free" and a chromatic numeral; free chords follow key changes.
- Guide: **quick harmony rules for house piano** and four new recipes.

### Changed
- The progression menu is grouped by style (*Soulful & Gospel*, *Circle of 5ths*, *Deep house*,
  *Modal & exotic*, *Jackin' & funky*) and opens in three columns instead of one endless list.
  Long menus such as *Groove* also open in columns.
- Mode names (Dorian, Lydian…) are translated in the interface languages.

## [1.4.0] - 2026-10-12

### Added
- **Interface languages:** English, Italiano, Español, Français, Deutsch and Português.
  Choose in **OPTIONS → SETTINGS**; the change is immediate and remembered for all projects
  (the first time, the plug-in follows your computer's language).
- **OPTIONS page** with two tabs: **SETTINGS** (language, interface size, mini window while
  dragging) and **ABOUT** (credits, license, links).
- **Spotify** in the credits: a **SPOTIFY** button and "Listen to my productions on Spotify" next
  to Fabio 'Pitch' Serra.

### Changed
- The **CREDITS** button is now **OPTIONS**; clicking the logo opens the ABOUT tab directly.

## [1.3.0] - 2026-10-12

### Added
- **Windows installer** (`FaseGroovePiano-Windows-Setup.exe`): choose *VST3 + Standalone*,
  *VST3 only*, *Standalone only* or a custom selection. It installs the VST3 in the standard
  folder, adds Start-menu (and optional desktop) shortcuts, shows the license and a short
  getting-started page, speaks English and Italian, and uninstalls from *Settings → Apps*.

## [1.2.0] - 2026-10-12

### Added
- **New guide sounds** (menu *Sound*): *Soulful Grand* (acoustic piano), *House Piano (M1 style)*
  and *House Organ*, next to the *Rhodes (FM)*. All synthesized, no samples, levels matched.
- **Fill style**: *Pentatonic run up*, *Pentatonic run down* or *Chord roll* (arpeggio of the next chord).
- **Strum**: rolls the chord notes like a real pianist.
- **Top +8va**: doubles the top note of every chord an octave higher (bright house piano).
- **8 new grooves**: *Soulful Sunday*, *Gospel Chops*, *Neo Soul Comping*, *Deep Sway*,
  *Deep Dub Stabs*, *Jackin' Shuffle*, *Jack Organ Pump*, *Funky Upstrokes*.
- **3 new progressions**: *Soulful Gospel I – iii – IV – V*, *Deep Dorian i – ii – IV – i*,
  *Funky Mixo I – IV – VII – IV*.
- New recipes in the guide (soulful grand, '90s house piano, jackin' organ) and an FAQ about fills.
- "Listen to my music" section in the guide and README: Fabio 'Pitch' Serra on Spotify and on the
  major digital music stores.

### Changed
- **Fills are now off by default** (they used to play every 4 bars). Turn them on in *Fills*.
  Projects saved with older versions keep their setting.
- *Play mode* moved to the Groove panel; the window is a little taller.

## [1.1.0] - 2026-10-12

This version comes from the first beta testers' suggestions. Thanks to **John Consalvo**!

### Added
- **Editable rhythm grid**: click a step to cycle hit → accent → ghost note → rest; right-click
  for *push* (anticipation) and *hold* (tied note). Your edits become the **User pattern**,
  saved with your project.
- **Parts A / B / C / D**: the 2-bar pattern is split into 4 half-bar parts. For each position
  you choose which part plays (e.g. *A A B C*), randomize it on its own (**RND**) or lock it
  (**LOCK**) so that **NEW RIFF** keeps it.
- **BASS: ON / OFF** on the grid: turns the bass on and off instantly and remembers the bass mode.
  When it's off, the bass row disappears from the grid.
- **Resizable interface** from 60% to 200% by dragging the bottom-right corner; the size is saved
  with your project.
- **Mini window while dragging**: while you drag a MIDI clip the window shrinks to a small tile so
  you can see your DAW (optional).
- **6 jackin' house grooves**: *Jackin' Stabs*, *Jack Bounce*, *Jackin' Push*,
  *Chicago Organ Jack*, *Ghetto Jack*, *Disco Jack Chops*.
- **2 jackin' progressions**: *Jackin' Minor i – iv* and *Jackin' Groove i – VII – VI – v*.
- "Jackin' house" recipe in the user guide.
- User guide, README, changelog and privacy policy in **English** and Italian.

### Changed
- Automatic GitHub builds only run for `main`, pull requests, releases and manual runs.

## [1.0.0] - 2026-10-12

First public release.

### Added
- **VST3 / AU / Standalone** plug-in for Windows, macOS (Intel and Apple Silicon) and Linux.
- 12 keys × 8 scales/modes, diatonic chords with 7ths, 9ths, 11ths/13ths and automatic handling
  of clashing tensions.
- 5 voicings (Close, Drop 2, Rootless, Wide, Quartal) with automatic voice leading and Register.
- 17 preset progressions, including **circle-of-fifths** progressions, and **DICE** for random
  progressions.
- Interactive **circle of fifths** showing the progression's path.
- 20 two-hand grooves, **NEW RIFF** (random funky riffs) with Density, swing, gate, velocity,
  humanize and pentatonic fills.
- Left-hand bass (root, octaves, root + 5th).
- Automatable **song sections** (Intro, Main, Break, Build-up, Drop, Outro) and a full 60-bar
  arrangement export with markers.
- **MIDI export**: drag & drop into the DAW (full, chords only, bass only) and *Save .mid*.
- Live MIDI out, with the bass optionally on channel 2.
- Tempo synced to the DAW (**SYNC DAW**) or set by hand.
- Guide sound (FM electric piano), **PREVIEW** with the DAW stopped and *Hold a key* mode.
- **CREDITS** page, app logo, donations (Ko-fi, PayPal), AGPLv3 license, user guide and privacy
  policy.

[1.3.0]: https://github.com/wsx79/fasegroovepiano/releases/tag/v1.3.0
[1.2.0]: https://github.com/wsx79/fasegroovepiano/releases/tag/v1.2.0
[1.1.0]: https://github.com/wsx79/fasegroovepiano/releases/tag/v1.1.0
[1.0.0]: https://github.com/wsx79/fasegroovepiano/releases/tag/v1.0.0
