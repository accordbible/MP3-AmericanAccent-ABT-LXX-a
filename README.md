# MP3-AmericanAccent-ABT-LXX-a

Verse-by-verse Bible audio dataset in MP3 format with an American English accent for the **Accord Bible Translation of the Septuagint — alternate text (ABT-LXX-a)**.

This repository contains the *alternate text* edition of the ABT-LXX audio, generated from a parallel/refined rendering of selected books. For the complete ABT-LXX audio dataset, see [`MP3-AmericanAccent-ABT-LXX`](https://github.com/accordbible/MP3-AmericanAccent-ABT-LXX).

## Dataset Overview

- **Translation:** Accord Bible Translation of the Septuagint — alternate text (ABT-LXX-a; based on Rahlfs 1935)
- **Accent / Voice:** American English (`Easton`)
- **Coverage:** 6 books, 52 chapters (1,475 verse MP3 files): Judges, Daniel, Bel and the Dragon, Susanna, and Tobit (complete), plus Joshua (partial — chapters 15, 18 and 19 only)
- **Archives:** 6 `.zip` files (~0.10 GB total; each archive is under 99 MB to comply with GitHub file size limits)
- **Format:** MP3 (`libmp3lame`, VBR `-qscale:a 2`)

### Directory & File Structure

Extracting the `.zip` archives into a single directory produces one folder per chapter and one MP3 file per verse:

```text
<book>_<chapter>/ABT-LXX-a_<book>_<chapter>_<verse>.mp3
```

For example, Daniel 1:1 is stored at:

```text
27_1/ABT-LXX-a_27_1_1.mp3
```

Archive filenames use the LXX book numbers used by the source text, e.g. `27_Daniel.zip`, `88_Tobit.zip`.

For the British English edition with the same book coverage, see [`MP3-BritishAccent-ABT-LXX-a`](https://github.com/accordbible/MP3-BritishAccent-ABT-LXX-a).

## How It Was Generated

This audio dataset was synthetically generated using AI text-to-speech rather than human narration:

- **Script:** [`build_audio.sh`](https://github.com/accordbible/data/blob/main/scripts/audio/build_audio.sh)
- **Speech Model:** [`phonon:40m-en`](https://ollama.com/library/phonon) running locally via [Ollama](https://ollama.com/) (voice: `Easton`)
- **Encoding:** Generated WAV output converted to MP3 using `ffmpeg` (`-codec:a libmp3lame -qscale:a 2`)
- **Source Text:** Plain verse text read from `ABT-LXX-a.bible` (`VersesPlain` table), with markup tags stripped before synthesis

## License

<a href="https://github.com/accordbible/MP3-AmericanAccent-ABT-LXX-a">MP3-AmericanAccent-ABT-LXX-a</a> © 2026 by <a href="https://github.com/accordbible">AccordBible</a> is licensed under <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International</a><img src="https://mirrors.creativecommons.org/presskit/icons/nc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/by.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/nc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/sa.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;">
