# ghostsquad-recomp translations

Fan translations of Ghost Squad's subtitles for [ghostsquad-recomp](https://github.com/KG2G/ghostsquad-recomp).

The game's own subtitles are pictures. ghostsquad-recomp hides a subtitle picture and draws the translated line in its
place, in the Commander panel where the game shows it. This repository holds those translations, one text file per
language.

**Nothing from the game is in here**: no pictures, no game files, and not the original English or Japanese lines.
Only the subtitle IDs (like `J010_000S`) and the translations people write.

## Using them

The ghostsquad-recomp launcher downloads the pack for its language setting from here (Game files page), into
`translations/<code>.txt` in the data folder. The game is in English without one. Japanese plays the game's own
Japanese version and needs no pack.

Languages: Deutsch (`de`), Français (`fr`), Español (`es`), Italiano (`it`), 한국어 (`ko`), Русский (`ru`), 简体中文 (`zh`).
They are machine-assisted first versions: corrections from native speakers are welcome.

## Files

- `subtitles/_template.txt`: every subtitle ID, empty. Copy it to start a language.
- `subtitles/<code>.txt`: one language each, named by its code: `de`, `fr`, `es`, `it`, `ko`, `ru`, `zh`, ...

## Format

```
# a comment
J010_000S = The translated subtitle
J010_001S = A subtitle on two rows:\nthis is the second row
J010_002S =
```

- One subtitle per line: its ID, ` = `, then the text. UTF-8.
- `\n` starts a new row inside a subtitle; without it, rows wrap by themselves. Keep a subtitle to two rows.
- `\t` (only in `V010_010S` and `J020_040S`) moves on to the next gap the game fills in with the code's colours.
- An empty line keeps the game's own subtitle there, so a language can be filled in bit by bit.

## Translating

To see what a subtitle says, look at it in your own copy of the game. Please don't paste the original lines into this
repository.

Before sending changes, run `python3 tools/check.py`: it lists unknown IDs, broken lines and other mistakes.

## License

The translations are licensed under [Creative Commons Attribution-NonCommercial 4.0](LICENSE) (CC BY-NC 4.0):
share and change them freely, with credit to the translators, but not commercially. By sending a translation you
agree to release it under this license. The license covers the translators' own words only; Ghost Squad and its
script belong to their owners.
