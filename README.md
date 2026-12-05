# musica-file

The specification of the `.musica` file format: a plain-text format for classical music scores, built to be read and edited by agents and people alike.

## Status

Not yet drafted. Version 0 will define:

- **Plain text:** UTF-8, line-oriented, one measure per voice per line, so diffs are small.
- **Semantic content:** spelled pitches, exact rational durations, explicit voices. Layout hints are kept apart from content and are optional.
- **Stable IDs** for parts, measures, events, and spanners, so edits can target exact elements.
- **Parts, staves and voices:** up to four voices per staff, so SATB works in closed score (two staves) or open score (four).
- **Tempo:** marks with display text and a playback value, gradual changes (rit., accel.), metric modulation and fermatas.
- **Tuning:** explicit declarations (temperament, just intonation with a declared tonic, or a cents table; reference pitch; offsets), down to per-note cents, so intentional mistuning is possible.
- **Classical notation:** grace notes, tuplets, ornaments, figured bass, lyrics, transposing instruments, cue notes, ossias, and editorial markings.
- **One canonical form**, so the same score always serializes to the same text.

## Layout

- `spec/`: the specification
- `schema/`: machine-readable grammar and schema
- `examples/`: example `.musica` files

## License

Everything in this repository is dedicated to the public domain under [CC0 1.0](LICENSE). Implement it, extend it, or copy it freely, with no attribution required.

CC0 does not cover trademarks. The name `musica` and its logo are covered by [the musica trademark policy](https://github.com/team-mirae/musica/blob/main/TRADEMARK.md). Saying your software supports `.musica` files is always allowed.

The reference implementation is [team-mirae/musica](https://github.com/team-mirae/musica) (MIT).
