# The .musica format, version 0.1

Status: draft, implemented by musica (team-mirae/musica). Dedicated to the public domain under CC0 1.0.

## 1. Overview

A `.musica` file is UTF-8 text describing one musical score. It is designed for three readers at once: people, coding agents, and programs. That has four consequences:

- **Line-oriented.** One bar of one voice per line, so a diff shows exactly which bars changed and an agent can rewrite a bar by rewriting a line.
- **Semantic, not visual.** Pitches are spelled (C♯ is not D♭), durations are exact fractions, and voices are explicit. Layout is the reader's job.
- **Explicit.** Nothing musical is inferred. Tuning, in particular, is declared and never derived from a key signature.
- **Canonical.** Every score has exactly one canonical text (§10). Writers should emit it, so the same score always produces the same bytes.

Media type: `text/vnd.musica`. Extension: `.musica`.

## 2. Lexical rules

- Lines end with LF; CRLF is accepted.
- `#` starts a comment that runs to the end of the line, except inside a quoted string.
- Blank lines are ignored.
- Strings are double-quoted. `\"` and `\\` are the only escapes.
- An identifier (part or voice id) matches `[A-Za-z][A-Za-z0-9_-]*`.
- Keywords are lowercase.

## 3. File structure

The first non-blank, non-comment line is the version line:

```
musica 0.1
```

It is followed by header statements (§4), then bar lines (§6), lyric lines (§7) and placed directives (§5) in any order. Readers must not depend on the order of statements, except that the version line comes first.

## 4. Header

| Statement | Meaning |
|---|---|
| `title "…"`, `subtitle`, `composer`, `arranger`, `lyricist`, `copyright` | Metadata |
| `pickup <fraction>` | The score starts with an anacrusis. Bar 0 exists and lasts `<fraction>` of a whole note (e.g. `pickup 1/4`) |
| `part <id> "<name>" [attributes]` | A part: one instrument or singer, or a group of singers on shared staves |
| `voice <id> <part> [staff=<n>] ["<name>"]` | A voice: one line of music on one staff of a part |
| `key`, `time`, `tempo`, `rit`, `accel`, `tuning` without `at` | Directives at the start of the first bar (§5) |

### 4.1 Part attributes

| Attribute | Default | Meaning |
|---|---|---|
| `instrument=<id>` | `piano` | Instrument (Appendix A): default staves, clefs, transposition and range |
| `staves=<n>` | from the instrument | 1 to 4 |
| `clefs=<c>,<c>…` | from the instrument | One per staff: `treble`, `bass`, `alto`, `tenor`, `treble_8` |
| `transpose=<semitones>/<steps>` | from the instrument | Sounding pitch = written pitch moved by this interval. B♭ clarinet: `-2/-1` |
| `tune=<cents>` | `0` | Tuning offset for the whole part (§8) |

### 4.2 Voices

- A staff may hold up to four voices.
- When more than one voice on a staff has music in a bar, the first voice declared takes stems up, the second down, the third up, the fourth down.
- **SATB in closed score:**

```
part choir "Choir" instrument=choir staves=2 clefs=treble,bass
voice S choir staff=1 "Soprano"
voice A choir staff=1 "Alto"
voice T choir staff=2 "Tenor"
voice B choir staff=2 "Bass"
```

- **Open score:** four parts with one voice each.

## 5. Directives

A directive placed in the music is written `at <position> <directive>`. The position is a bar number, optionally followed by `+<fraction>` of a whole note into the bar: `at 9`, `at 9+1/2`. Without `at`, a directive applies from the start of the first bar.

| Directive | Example | Meaning |
|---|---|---|
| `key <tonic> major\|minor` | `key ef major` | Key signature. `key none` for none. The tonic is a pitch class (§6.2 without octave) |
| `time <n>/<d>` | `time 6/8`, `time 3+2+3/8`, `time c`, `time c\|` | Time signature. `c` is 4/4 shown as common time, `c\|` is 2/2 as cut time |
| `tempo [<unit>=<bpm>] ["<text>"]` | `tempo q.=60 "Siciliano"` | Sudden tempo change. Units `w h q e s`, optionally dotted. Text alone is allowed (§9.1) |
| `rit <unit>=<bpm> until <bar>` | `at 12 rit q=50 until 14` | Gradual slowing, reaching the target at the start of bar `until`. `accel` speeds up the same way |
| `tuning …` | §8 | Tuning from this point on |

## 6. Bar lines

```
<bar> <voice>: <events>
```

- One line per voice per bar.
- The events must add up exactly to the bar's length: the pickup for bar 0, otherwise the time signature in force at the start of the bar.
- A voice with no line in a bar is silent in that bar.
- A bar with no line in any voice is shown as rests.
- Two lines for the same bar and voice are an error.

### 6.1 Events

| Event | Syntax | Example |
|---|---|---|
| Note | `<pitch>/<duration>` | `fs5/8` |
| Chord | `<` pitches `>/<duration>` | `<c4 e4 g4>/2` |
| Rest | `r/<duration>` | `r/4` |
| Whole-bar rest | `R` | Fills the bar whatever its length. Must be the only event in its line |
| Spacer | `s/<duration>` | Takes time, draws nothing |
| Tuplet | `{<actual>:<normal> events}` | `{3:2 c5/8 d5/8 e5/8}` |
| Grace note | `^` before a note or chord | `^d5/16`. Takes no time in the bar |

Tuplets may not nest in version 0.1.

### 6.2 Pitch

```
<letter><accidental?><octave>
```

- Letter: `a`–`g`.
- Accidental: `s` sharp, `ss` double sharp, `f` flat, `ff` double flat, `n` natural (same as none).
- Octave: scientific pitch notation; `c4` is middle C, and the octave changes at C, so `b3` is just below `c4` and `bs3` sounds as `c4`.

Examples: `c4`, `fs5`, `bf3`, `eff2`, `css5`, `c-1`.

A pitch class (in `key` and `tuning`) is the same without the octave: `c`, `fs`, `bf`.

### 6.3 Duration

```
/<base><dots>
```

- Base: `1` whole, `2` half, `4` quarter, `8`, `16`, `32`, `64`.
- Each dot adds half of the previous value: `/4.` is 3/8 of a whole note, `/4..` is 7/16.
- Inside a tuplet `{a:n …}`, every duration is multiplied by n/a.

### 6.4 Modifiers

Written immediately after the duration (or after `R`), in any order, without spaces:

| Modifier | Meaning |
|---|---|
| `~` | Tie every note of the event to the same note in the voice's next event. Inside a chord, `~` after one pitch ties only that note: `<c4~ e4>/2` |
| `(` / `)` | Slur starts / ends |
| `!ppp` … `!fff`, `!sf`, `!sfz`, `!fp`, `!rfz` | Dynamic |
| `!<` / `!>` / `!.` | Crescendo hairpin starts / diminuendo hairpin starts / hairpin ends |
| `'stacc` `'ten` `'acc` `'marc` `'ferm` `'trill` `'mord` `'turn` `'arp` | Articulations, fermata, ornaments, arpeggiated chord |
| `@<cents>` | Tuning offset for this event, in cents: `@-14`, `@+3.5` |
| `"<text>"` | Expression text: `"dolce"` |

## 7. Lyrics

```
<bar> <voice> ly[<n>]: <syllables>
```

- `ly` is verse 1; `ly2`, `ly3`… are further verses.
- Syllables are separated by spaces and match the voice's notes in order, skipping grace notes.
- A syllable ending in `-` continues the word on the next syllable; `_` holds the previous syllable over this note (melisma).
- Syllables containing spaces or `"` are quoted.

## 8. Tuning

Tuning is always explicit. It is never inferred from the key signature, and readers must not "correct" it.

```
tuning tempered <temperament> [a4=<hz>] [offset=<cents>]
tuning just tonic=<pitch class> [a4=<hz>] [offset=<cents>]
tuning cents anchor=<pitch class> <12 numbers> [a4=<hz>] [offset=<cents>]
```

- **Temperaments:** `equal`, `meantone` (quarter-comma), `werckmeister3`, `vallotti`, `kirnberger3`. The temperament is anchored so that A4 sounds at `a4` (default 440).
- **`just`:** pure five-limit ratios above the declared tonic (1, 16/15, 9/8, 6/5, 5/4, 4/3, 45/32, 3/2, 8/5, 5/3, 9/5, 15/8). The tonic sounds at its equal-tempered pitch.
- **`cents`:** twelve values, the cents above the anchor for 0–11 semitones up. The anchor sounds at its equal-tempered pitch.
- **Offsets:** `offset` shifts everything the directive covers. A part's `tune` shifts that part. A note's `@` shifts that note. All three add.

Intentional mistuning (a wrong tonic, an odd table, a flat part) is valid and must be honoured.

## 9. Performance semantics

Informative: how musica plays a score. Other readers may differ, but should document how.

### 9.1 Tempo

- A tempo mark with text only takes its speed from a tempo word in the text: grave 40, largo 50, lento 52, larghetto 60, adagio 66, adagietto 72, andante 84, andantino 90, moderato 108, allegretto 116, allegro 132, vivace 156, presto 176, prestissimo 200 (quarter notes per minute).
- Without any tempo, the default is q=100.
- `rit` and `accel` change the rate (whole notes per second) linearly over score time.

### 9.2 Fermatas

A fermata holds its event for twice its written length and delays everything after it by the same amount.

### 9.3 Tied notes and grace notes

- Tied notes sound as one note.
- Grace notes sound just before the beat and take their time from the preceding music.

## 10. Canonical form

Writers should produce exactly this:

1. `musica 0.1`
2. metadata in the order title, subtitle, composer, arranger, lyricist, copyright
3. `pickup`
4. a blank line
5. `part` lines with all of `instrument`, `staves` and `clefs`, plus `transpose` and `tune` when set
6. `voice` lines with `staff`
7. opening directives in the order key, time, tempo, rit, accel, tuning
8. then for each bar in order: a blank line, then its placed directives (ordered by position, then kind), then its bar lines in voice declaration order, each followed by its lyric lines in verse order

Within events:

- the tie comes right after the duration;
- modifiers follow in the order `)`, `(`, articulations, dynamic, hairpin, cents, text;
- a tie on every note of a chord is written once after the duration.

## 11. Conformance

- **Errors** make a file invalid:
  - syntax errors;
  - unknown voices, parts or staves;
  - bars that don't add up;
  - a tie not followed by the same note;
  - just intonation without a tonic.
- **Warnings** do not make a file invalid: notes out of the instrument's range, unclosed slurs or hairpins, more syllables than notes.

## 12. Not in 0.1

Planned for later versions: repeats and voltas, D.C./D.S./coda, figured bass, cue notes, ossias, editorial markings, cross-staff notes, nested tuplets, adaptive just intonation, and articulation-specific playback such as pizzicato.

## Appendix A. Instruments

`violin viola cello contrabass piccolo flute alto-flute oboe oboe-damore cor-anglais clarinet-bb clarinet-a clarinet-eb bass-clarinet bassoon contrabassoon recorder horn natural-horn trumpet-bb trumpet-c trumpet-d piccolo-trumpet natural-trumpet cornet alto-trombone trombone bass-trombone tuba wagner-tuba timpani glockenspiel xylophone marimba vibraphone tubular-bells celesta piano fortepiano harpsichord clavichord organ harmonium harp guitar lute theorbo soprano mezzo alto tenor baritone bass choir`

Each has default clefs, a transposition and a usual sounding range. The table is in `packages/format/src/instruments.ts` of the reference implementation.
