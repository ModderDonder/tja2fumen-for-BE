> [!CAUTION]
> This tool is not affiliated with or endorsed by Bandai Namco.
> The author assumes no responsibility for console crashes, bricks, or any other damage caused by using this tool. Proceed at your own risk.
>
> - Upstream (GitHub, archived): https://github.com/vivaria/tja2fumen
> - Upstream (tendokyu.moe, moved from GitHub): https://gitea.tendokyu.moe/vivaria/tja2fumen
>
> This tool targets big-endian consoles such as the Wii and Wii U. For little-endian consoles, please use the upstream [tja2fumen](https://github.com/vivaria/tja2fumen) instead.

&nbsp;

<p align="center">
  <img
    width="400"
    src="logo.png"
    alt="tja2fumen-for-BE – TJA chart converter"
  />
  <br>
  <code>tja2fumen-for-BE</code> is a fork of @vivaria's <code>tja2fumen</code> adapted for big-endian consoles (Wii / Wii U).
</p>

---

> [!IMPORTANT]
> If you need little-endian conversion, please use the upstream [tja2fumen](https://github.com/vivaria/tja2fumen).

> [!NOTE]
> Can be used as a drop-in replacement for <code>tja2bin</code>, though keep in mind that the output is meant for big-endian consoles.

## Features

Adapts `tja2fumen` specifically for big-endian targets.
I originally expected a massive overhaul with lots of new logic... only for it to work just by changing `<` to `>` in `order: str = "<"` inside `FumenHeader` (`src/tja2fumen/classes.py`).

A bit anticlimactic, sure, but since it works properly I'm sharing it. Internal processing logic is unchanged—only the header endianness was switched to big-endian.

## Tested Consoles

- Wii U Black Premium Set 32GB (Japan) + *Taiko no Tatsujin: Atsumete★Tomodachi Daisakusen!* (Japan)

That's all I've tested so far. In theory it should also work on Wii and arcade hardware (System357 / PS3-based), though I don't have the games or consoles to verify.

If you have them and get this working, please report it via an Issue.

## Usage

### TJA conversion

To convert a `.tja` file to `.bin`, download `tja2fumen-for-BE.exe` and run:

```bash
tja2fumen-for-BE.exe "file.tja"
```

### Decoding fumen charts in Python scripts

To inspect the structure of `.bin` or `.tja` files, run:

Bash

```shell
pip install tja2fumen-for-BE
```

> [!NOTE]
> For Python API usage, see upstream's [Decoding fumen charts in Python scripts](https://github.com/vivaria/tja2fumen/tree/main#decoding-fumen-charts-in-python-scripts). I haven't tested it in this environment, so I can't confirm whether it works as expected.

## TJA Support

TJA support is identical to upstream `tja2fumen`. See [TJA Support](https://github.com/vivaria/tja2fumen/tree/main#tja-support) for details.

## Attribution

Thanks to @vivaria for creating `tja2fumen`. This tool wouldn't exist without the source code being open.
