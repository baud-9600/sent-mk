# sent-mk

[![build](https://github.com/baud-9600/sent-mk/actions/workflows/build.yml/badge.svg)](https://github.com/baud-9600/sent-mk/actions/workflows/build.yml)

A fork of [suckless sent](https://tools.suckless.org/sent/), the plaintext
presentation tool for X11: one paragraph per slide, images through
[farbfeld](https://tools.suckless.org/farbfeld/), no office formats.

This tree is upstream sent plus the caption patch in
`sent-caption-20260224-1.diff` and a farbfeld test image,
`transparent_test.ff`. The patch is **not applied** to the committed source;
apply it before building if you want captions under image slides. Upstream is
at <https://tools.suckless.org/sent/>; this fork is mirrored on
[GitHub](https://github.com/baud-9600/sent-mk) and
[mk.gothub.org](https://mk.gothub.org/?action=summary&path=sent-mk.git).

## Dependencies

Xlib and Xft to build sent; the [farbfeld](https://tools.suckless.org/farbfeld/)
tools to use images in presentations.

## Building

```sh
patch -p1 < sent-caption-20260224-1.diff   # optional: captions
make
# -> ./sent
```

## Demo

```sh
make && ./sent example
```

Arrow keys navigate; `q` quits.

## Usage

```sh
sent [FILE]
```

If `FILE` is omitted or equals `-`, stdin is read. Produce image slides by
prepending `@` to the filename as a single paragraph. Lines starting with `#`
are ignored; a leading `\` escapes `@` and `#`. A presentation file:

```
sent

@nyan.png

depends on
- Xlib
- Xft
- farbfeld

sent FILENAME
one slide per paragraph
# This is a comment and will not be part of the presentation
\# This and the next line start with backslashes

\@FILE.png

thanks / questions?
```

With the caption patch applied, the line after an `@image` line on its slide
is drawn as the image's caption. The caption font is `CAPTIONFONTSCALE` in
`config.def.h` (8 by default; 0 is the smallest scale).

## Status

The committed source is upstream sent; the caption patch is a diff in the
tree. The farbfeld test image is `transparent_test.ff`.

## License

ISC. See [LICENSE](LICENSE). sent is © 2014-2017 Markus Teich; the caption
patch and the local files keep the same license.
