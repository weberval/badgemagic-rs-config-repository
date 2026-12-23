# BadgeMagic Config Repository

Configuration files and image assets for an LED badge driven by BadgeMagic.
Each config is a TOML file that lists the messages to show on the badge: text,
bitmap art, or a static image or animated GIF. The badge display is 11 pixels
high, which is why the artwork in this repo is sized to 11 rows.

## How to use this repo

1. Pick a config, for example `general/hearts/hearts.toml`.
2. Send the TOML file to the badge with the BadgeMagic tool:

   ```sh
   <badgemagic-command> general/hearts/hearts.toml
   ```

   Replace `<badgemagic-command>` with the command from the BadgeMagic
   documentation.

To make your own display, copy an existing TOML file and edit its `[[message]]`
entries. Use `text` for words, or `bitstring` with rows from
`general/templates.md` for pixel art. Any new image or GIF should be 11 pixels
high to match the display.

## Contents

### `general/`

- **`hearts/`**: A heart display with seven static PNG frames, `0_0` through
  `3_0` in half steps, plus an animated `Hearts.gif`. The frame names suggest a
  0 to 3 heart rating. `hearts.toml` shows each frame in `fast` mode at speed 4,
  with brightness 1.
- **`heartbeat/`**: A single animated GIF shown in `fast` mode at speed 7.
- **`templates.md`**: ASCII sprites for use with the 

## Config format

A config file is a list of `[[message]]` tables. An optional top-level
`brightness` key sets the overall brightness.

```toml
brightness = 1

[[message]]
mode = "center"   # left, right, up, down, center, fast, drop, curtain, laser
speed = 4         # 0..7
text = "hello"    # or: bitstring = """…""", img_file = "…png", gif_file = "…gif"
```

Each message uses exactly one content key:

| Key         | Content                                           |
|-------------|---------------------------------------------------|
| `text`      | Scrolling or static text                          |
| `bitstring` | Pixel art drawn with `X` (on) and `_` (off) rows  |
| `img_file`  | Static image, referenced by path                  |
| `gif_file`  | Animated GIF, referenced by path                  |
