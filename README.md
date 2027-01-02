# rivet-backend

What an encoder or a decoder of
**[rivet](https://github.com/safewords/rivet-transcoder)** implements, and what
it is configured with. Imported as `backend`.

- **`backend::Encoder`**, **`backend::Decoder`**: the traits. Pictures and
  packets are `rivet-frame`'s types.
- **`backend::EncoderConfig`**: size, rate, quality, codec, colour, card.
- **`backend::tuning`**: one quality target and one speed tier, turned into the
  settings of each encoder so that their results look alike; and the changes a
  caller asks for on top, for a rung or for the whole ladder.
- **`backend::vp9_header`**: reads the start of a VP9 frame's header;
  **`backend::vp9_superframe`** takes a packet apart into its frames.

The drivers `rivet-nvenc`, `rivet-amf` and `rivet-qsv` use it, and the software
encoders and decoders of `rivet-codec`. It calls no driver and picks no
encoder: that is `rivet-codec`'s work.

[How the crates fit together](https://github.com/safewords/rivet-transcoder/blob/develop/docs/crates.md)

## Committing

Formatting, clippy (with its pedantic lints) and the tests are checked before
a commit, so that what is pushed has passed them. Turn the hook on once in
each clone:

```sh
git config core.hooksPath .githooks
```

It runs the commands in [`.githooks/checks`](.githooks/checks) when a commit
stages something they could judge, and refuses the commit at the first that
fails.
