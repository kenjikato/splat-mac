# SPLAT! on macOS

This branch builds and runs SPLAT! 1.4.2 on macOS, on both Apple Silicon and
Intel Macs. Linux builds keep working as before.

## 1. Install the tools

```bash
xcode-select --install             # Apple clang, plus bzip2 and zlib
brew install gnuplot imagemagick   # optional: graphs (-p/-e/-h/-H/-l) and .ppm conversion
```

No other libraries are needed, because macOS already includes libbz2 and zlib.

## 2. Build

### Option A: make (recommended, no prompts)

```bash
make                         # splat + utilities, 3x3 degree analysis region
make PAGES=4                 # 4x4 degree region (95 MB)
make HD=1 HD_PAGES=3         # also build splat-hd, 3x3 degree region (468 MB)
make test                    # quick check using the bundled sample site
```

`PAGES` and `HD_PAGES` set the largest area (N x N degrees) that SPLAT! can
analyse in one run. Larger areas need more memory:

| N | standard (`PAGES`) | HD (`HD_PAGES`) |
|---|--------------------|-----------------|
| 1 | –                  | 52 MB           |
| 2 | 25 MB              | 225 MB          |
| 3 | 52 MB              | 468 MB          |
| 4 | 95 MB              | 855 MB          |
| 5 | 145 MB             | 1.3 GB          |
| 6 | 210 MB             | 1.9 GB          |
| 7 | 285 MB             | 2.6 GB ⚠        |
| 8 | 370 MB             | 3.3 GB ⚠        |

⚠ On macOS, keep `HD_PAGES` at 6 or lower. Above 2 GB, the terrain array is
too big for the macOS toolchain to link, because macOS has no equivalent of
the `-mcmodel=medium` option used on Linux.

### Option B: the original scripts

```bash
./configure        # same interactive menus as before
```

## 3. Install

```bash
sudo make install                      # into /usr/local/bin and /usr/local/share/man
make install PREFIX=$HOME/.local       # into your home folder, no sudo needed
make uninstall [PREFIX=...]            # remove it again
```

If you used the scripts, the matching commands are `sudo ./install all` or
`PREFIX=$HOME/.local ./install all`.

If the install folder isn't on your `PATH`, the installer prints the line to
add to `~/.zshrc`.

## 4. Terrain data

SPLAT! reads elevation data from its own `.sdf` files, which you make from
SRTM `.hgt` tiles. The download servers named in the original docs
(`dds.cr.usgs.gov`, `edcftp.cr.usgs.gov`) no longer exist. SRTM tiles are now
available from USGS EarthExplorer and NASA Earthdata, both of which need a
free account.

```bash
unzip N40W075.SRTMGL3.hgt.zip
srtm2sdf N40W075.hgt          # 3 arc-second data, for splat
srtm2sdf-hd N40W075.hgt       # 1 arc-second data, for splat-hd
```

Run these in your working folder. SPLAT! picks up `.sdf` files from the
current folder or from the folder named in `~/.splat_path`.

If no terrain files are present, SPLAT! assumes the ground is at sea level.
That gives a usable result for testing but not a realistic one.

## 5. Run

```bash
mkdir -p ~/splat-work && cd ~/splat-work
cp /path/to/splat/sample_data/* .
splat -t wnju-dt -L 30 -R 10 -metric -o coverage.ppm
magick coverage.ppm coverage.png     # convert for viewing (ImageMagick)
```

The `docs/english` folder has the full manual, and `man splat` works once it
is installed.

## What changed for macOS

- **splat.cpp:** removed two `register` keywords. C++17 no longer allows them,
  and C++17 is the default in current Xcode, so the build failed.
- **build:** detects macOS and leaves out the `-march=arm64`,
  `-mcmodel=medium` and `-s` flags that Apple's toolchain rejects. It also
  respects the `CXX` setting.
- **utils/build:** respects `CC` and leaves out `-s` on macOS.
- **utils/\*.c:** changed old K&R-style function definitions to modern ones,
  since C23 compilers reject the old style. Also fixed two buffer overflows in
  `citydecoder`: an off-by-one `fscanf("%80s")`, and 15-byte filename buffers
  that macOS aborted on when given a path.
- **install, utils/install:** support `PREFIX`/`BINDIR`/`MANDIR`, create
  missing folders, install man pages to `share/man`, need root only when the
  target folder isn't writable, and now install `bearing`.
- **configure:** warns about HD sizes above 6 on macOS, and its final
  instructions suggest `sudo` or `PREFIX`.
- **Scripts:** the executable bit is now set on `configure`, `build`,
  `install`, `clean` and `utils/*`. Before, `./configure` failed with
  "Permission denied" on a fresh clone.
- **New files:** `Makefile`, `.gitignore`, and this README.
