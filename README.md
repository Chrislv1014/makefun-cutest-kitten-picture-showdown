# Cutest Kitten Picture Showdown — make.fun entry

Entry for the make.fun bounty
[Cutest Kitten Picture Showdown](https://make.fun/bounty/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)
($2, one prize for the cutest kitten picture).

## What it does

`main.py` (Python 3, standard library only) writes one AI-generated
kitten picture to `$MAKEFUN_OUTPUT_DIR/entry.png` (default
`/output/entry.png`).

The picture is embedded in `main.py` as base64 PNG data, so the program
reproduces it byte-for-byte, deterministically, on every run, with no
network access and nothing read from outside this repository.

## The picture

A single AI-generated picture of one kitten: a small cream-and-ginger
kitten with big amber eyes, curled in a sunlit basket. No text, no
watermark, no border, no filter, no collage. It was generated for this
entry with an image model and then scaled to 1024x683.

Gate compliance (checked locally):

- Format: PNG
- Size: 955,700 bytes (limit 1,048,576)
- Dimensions: 1024x683 (limit 1024x1024)

## Run it

```sh
python3 main.py
# writes /output/entry.png (or $MAKEFUN_OUTPUT_DIR/entry.png)
```

## License

MIT — see `LICENSE`.
