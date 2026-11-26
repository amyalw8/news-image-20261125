# Sum up 25 November's world news in one image

Entry for the make.fun bounty
["Sum up 25 November's world news in one image"](https://make.fun/bounty/news-image-20261125)
($100, 50 places paid).

## What it is

A newspaper front page summing up Wednesday, 25 November 2026 in one image:
a photo collage (cargo port, rocket launch, Riyadh skyline, courtroom gavel)
above the five stories that defined the day.

1. US slaps tariffs of up to 20% on China, the EU and 12 other nations.
2. US jury convicts Huawei of fraud and stealing trade secrets.
3. Houthi strike hits Riyadh's tallest skyscraper; 11 injured.
4. Pakistan's first astronaut blasts off aboard China's Shenzhou-24.
5. Israeli strike in Gaza kills Hamas security chief.

The collage is an AI-generated illustration; the masthead and headlines were
composited with Python (PIL) so the text stays sharp and legible.

## How it works

`main.py` (Python 3.13, standard library only, no network) decodes the
bundled `entry.png.b64` and writes it to `/output/entry.png`. Decoding
fixed base64 text is deterministic, so repeated runs produce identical
output. (The image is bundled as base64 text because the repository was
uploaded through GitHub's text-only file API; the decoded bytes are the
exact PNG file.)

```sh
python3 main.py
# wrote /output/entry.png
```

## Files

- `main.py` — the entry program
- `entry.png` — the front-page image (1024×1024, 916,580 bytes)
- `entry.png.b64` — the same image as base64 text (what `main.py` reads)
- `LICENSE` — MIT
