# truvoice-lexicon

A user lexicon of pronunciation corrections for the [L&H](https://en.wikipedia.org/wiki/Lernout_%26_Hauspie) [TruVoice](https://en.wikipedia.org/wiki/Microsoft_Agent) [SAPI 4](https://en.wikipedia.org/wiki/Speech_Application_Programming_Interface) text-to-speech voices. Each entry teaches the engine to say one word the way you want, written as a plain-English respelling instead of phonetic symbols.

Built for use with [OpenSAPI4](https://github.com/phyce/OpenSAPI4), the open-source reimplementation of the SAPI 4 voices, which preserves the original TruVoice user-lexicon feature (checked against the original engine, sample for sample).

## Format

One entry per line, `word;respelling`, with a semicolon between the two:

```
# word;respelling
uproar;upproar
gnu;guh noo
```

- **word**: what to look up. Letters only (A to Z), because that is all the engine's lexicon accepts. Don't add punctuation to words; the engine splits it off before lookup.
- **respelling**: how to say it, written in plain English, not phonemes. It may be several words, and each is spoken separately. The speech engine converts the respelling to its own phonemes, the same conversion the SAPI 4 `\Prn=` tag performs.
- Lines starting with `#` and blank lines are ignored.
- Words are case-insensitive; duplicate entries update the word instead of adding it.

The lexicon is checked before the engine's built-in dictionary, so entries always win for their word.

## Install

With the `sapi4out` wrapper program (or anything else that loads this lexicon into OpenSAPI4's TruVoice engine), place the file at:

```
~/.config/sapi4out/lexicon.txt      # per user
/etc/sapi4out/lexicon.txt           # system-wide
```

Or point the `SAPI4OUT_LEXICON` environment variable at it anywhere else, for example at a checkout of this repository:

```sh
export SAPI4OUT_LEXICON=/path/to/truvoice-lexicon/lexicon.txt
```

The lexicon is re-read before each synthesis, so edits apply on the next run without restarting anything.

## Contributing

Entries are welcome, especially for words the engine habitually mangles: names, technical terms, and abbreviations. Keep respellings short and stress-free; spell them the way they should sound, split into words where that helps.

## Licenses and trademarks

This lexicon file is just a list of words; use it freely.

OpenSAPI4's code is under the MIT License, but the voice data packs distributed with its releases are converted from the original Microsoft and Lernout & Hauspie voice files and are not covered by it. This repository contains no voice data. TruVoice is a trademark of its respective owners; this project is not affiliated with, endorsed by, or sponsored by Microsoft or Lernout & Hauspie.
