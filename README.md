# Pegasus Scraper

A small Bash CLI wrapper around [Skyscraper](https://gemba.github.io/skyscraper/) for scraping ROM folders and generating `metadata.pegasus.txt` for [Pegasus Frontend](https://pegasus-frontend.org/).

The script scrapes game information and media with Skyscraper, generates Pegasus metadata, then patches the generated metadata with your chosen collection name, platform shortname, launcher command, and optional ROM extensions.

## What it does

`pegasus-scraper` performs three main steps:

1. Scrapes ROM metadata and media into Skyscraper's cache.
2. Generates Pegasus-compatible metadata in the ROM directory.
3. Patches `metadata.pegasus.txt` so Pegasus knows how to launch the games.

Generated files are written to the ROM directory you pass to the script:

```text
<romdir>/metadata.pegasus.txt
<romdir>/metadata.pegasus.txt.bak
<romdir>/media/
```

`metadata.pegasus.txt.bak` is a backup of the original Skyscraper-generated metadata before the script patches it.

## Requirements

You need the following installed:

- Bash
- Python 3
- Skyscraper
- Pegasus Frontend
- A supported emulator or launcher, such as RetroArch, Dolphin, PCSX2, and so on

On Arch Linux, install the common dependencies with:

```bash
sudo pacman -S --needed bash python git base-devel qt6-base p7zip
```

Skyscraper must be available in your `PATH` as `Skyscraper`.

Check with:

```bash
Skyscraper --version
```

## Installation

Copy the script somewhere in your `PATH`. For example:

```bash
mkdir -p ~/.local/bin
cp pegasus-scraper ~/.local/bin/pegasus-scraper
chmod +x ~/.local/bin/pegasus-scraper
```

If you want to use the shorter command shown in the script help, create a symlink:

```bash
ln -sf ~/.local/bin/pegasus-scraper ~/.local/bin/scrape
```

Make sure `~/.local/bin` is in your `PATH`:

```bash
echo "$PATH"
```

If it is missing, add this to your shell config, such as `~/.bashrc` or `~/.zshrc`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Then reload your shell:

```bash
source ~/.bashrc
```

## Usage

```bash
pegasus-scraper <romdir> -p <platform> -l <launcher> [options]
```

Or, if you created the `scrape` symlink:

```bash
scrape <romdir> -p <platform> -l <launcher> [options]
```

## Options

| Option | Description |
| --- | --- |
| `-p`, `--platform` | Skyscraper platform name, such as `dreamcast`, `psx`, `gba`, `snes`, `gc`, `ps2`, etc. |
| `-l`, `--launcher` | Pegasus launch command and emulator options. |
| `-s`, `--source` | Skyscraper scraping source. Defaults to `screenscraper`. |
| `-n`, `--name` | Pegasus collection name. Defaults to the platform name. |
| `-e`, `--extensions` | Comma-separated ROM extensions to write into the Pegasus metadata. |
| `-u`, `--user` | ScreenScraper crredreamtials in `username:password` format. |
| `-h`, `--help` | Show help. |

## Example: Sega Dreamcast

For Dreamcast ROMs stored in:

```text
/media/$USER/Crucial1T/roms/Dreamcast
```

run:

```bash
pegasus-scraper "/media/$USER/Crucial1T/roms/Dreamcast" \
  -p dreamcast \
  -n "Sega Dreamcast" \
  -l 'redream -f -g "{file.path}"'
```

If you use the `scrape` symlink:

```bash
scrape "/media/$USER/Crucial1T/roms/Dreamcast" \
 -p dreamcast \
  -n "Sega Dreamcast" \
  -l 'redream -f -g "{file.path}"'
```

After it finishes, Pegasus should use:

```text
/media/$USER/Crucial1T/roms/Dreamcast/metadata.pegasus.txt
```

Add this folder as a Pegasus game directory:

```text
/media/$USER/Crucial1T/roms/Dreamcast
```

Then refresh or restart Pegasus.

## Example: ScreenScraper account

Without an account, ScreenScraper may limit scraping to one thread. That is normal, but slower.

Use crredreamtials with:

```bash
pegasus-scraper "/media/$USER/Crucial1T/roms/Dreamcast" \
  -p dreamcast \
  -n "Sega Dreamcast" \
  -e xci,nsp,nro,nca \
  -l 'redream {file.path}' \
  -u "your_username:your_password"
```

You can also save crredreamtials in Skyscraper's config instead of passing `-u` every time:

```ini
[main]
userCreds="your_username:your_password"
```

The default config path is usually:

```text
~/.skyscraper/config.ini
```

## Example: RetroArch

For Game Boy Advance ROMs:

```bash
pegasus-scraper "/media/$USER/Crucial1T/roms/GBA" \
  -p gba \
  -n "Game Boy Advance" \
  -e gba,zip,7z \
  -l 'mgab {file.path}'
```

Adjust the mGBA core path for your system.

## Output locations

The script uses these Skyscraper output options during metadata generation:

```bash
-g "$ROMDIR"
-o "$ROMDIR/media"
```

This means:

- `-g` sets the Pegasus metadata output folder.
- `-o` sets the media output folder.

Expected output:

```text
<romdir>/metadata.pegasus.txt
<romdir>/metadata.pegasus.txt.bak
<romdir>/media/
```

For example:

```text
/media/$USER/Crucial1T/roms/Dreamcast/metadata.pegasus.txt
/media/$USER/Crucial1T/roms/Dreamcast/metadata.pegasus.txt.bak
/media/$USER/Crucial1T/roms/Dreamcast/media/
```

## Launcher command notes

Pegasus launcher commands usually need `{file.path}` so Pegasus can pass the selected ROM file to the emulator.

Examples:

```text
redream {file.path}
```

```text
/path/to/redream {file.path}
```

```text
retroarch -L /usr/lib/libretro/mgba_libretro.so {file.path}
```

Use single quotes around the launcher command when running the script so your shell does not alter the Pegasus placeholder:

```bash
-l 'redream {file.path}'
```

## Troubleshooting

### `Could not find generated Pegasus metadata`

This means the script could not find:

```text
<romdir>/metadata.pegasus.txt
```

Check whether Skyscraper generated the file somewhere else:

```bash
find "$HOME/RetroPie/roms" "$ROMDIR" -name 'metadata.pegasus.txt' 2>/dev/null
```

The script should generate metadata with `-g "$ROMDIR"`. If metadata is still written to `~/RetroPie/roms/<platform>/`, make sure the generation command does **not** include `-s` and does include `-g "$ROMDIR"`.

Correct metadata generation command:

```bash
Skyscraper -p "$PLATFORM" -f pegasus -i "$ROMDIR" -g "$ROMDIR" -o "$ROMDIR/media"
```

### ScreenScraper says anonymous scraping is limited to 1 thread

That is normal. It means you are scraping without a ScreenScraper account.

To avoid the anonymous limit, pass crredreamtials:

```bash
-u "username:password"
```

or configure them in:

```text
~/.skyscraper/config.ini
```

### Pegasus does not show the games

Check the following:

1. Pegasus is pointed at the ROM directory, not just the parent `roms` folder.
2. `metadata.pegasus.txt` exists in that directory.
3. The metadata file contains the right `extensions:` line.
4. Your ROM files use extensions listed in the metadata.
5. The `launch:` command works when tested manually in a terminal.

For example:

```bash
redream "/media/$USER/Crucial1T/roms/Dreamcast/Example Game.xci"
```

### No media appears

Check for downloaded media:

```bash
find "/media/$USER/Crucial1T/roms/Dreamcast" -maxdepth 4 -type f \
  \( -iname '*.png' -o -iname '*.jpg' -o -iname '*.jpeg' -o -iname '*.mp4' \) | head
```

If media is missing, try cleaning up ROM filenames and scraping again. Good filenames usually work better than scene-style names with lots of tags.

## Notes

Skyscraper has two different modes:

- Scraping mode uses `-s <source>` and gathers metadata/media into the cache.
- Game list generation mode omits `-s` and generates frontend metadata files.

This script intentionally runs Skyscraper twice: once with `-s` to scrape, then once without `-s` to generate `metadata.pegasus.txt`.

## Credits

This script is a wrapper around [Skyscraper](https://github.com/Gemba/skyscraper), the game metadata and media scraper used to scrape ROM libraries and generate Pegasus-compatible metadata.

Game metadata and media are commonly provided by [ScreenScraper.fr](https://www.screenscraper.fr/). ScreenScraper is a community-powered database, so consider creating an account and supporting the project if you use it regularly.

This project is not affiliated with Skyscraper, ScreenScraper.fr, or Pegasus Frontend.