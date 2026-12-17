# SSXTNX installer

The installer page of [SSXTNX](https://github.com/sBananz/OpenTrickyNX), the Nintendo Switch port of *SSX Tricky*
(USA Xbox): **https://sbananz.github.io/SSXTNX-installer/**

SSXTNX is a fork of [OpenTrickyNX](https://github.com/DevCrashDay/OpenTrickyNX) by DevCrashDay, built on
[OpenTricky](https://github.com/GiZcesi/OpenTricky) by GiZcesi and [SSX Tricky PC](https://github.com/MatiasRiveraC/SSX-Tricky-PC)
by MatiasRiveraC: the port is their work, and this installer only packages it.

You give it your own copy of the original Xbox game (a disc image, either a full dump or an xiso, or the extracted
disc with its `default.xbe`) and it gives you a zip to extract to the root of the SD card. Everything runs in your
browser: the game files never leave your computer.

It is the [NFLS2NX installer](https://github.com/sBananz/NFLS2NX-installer) and the
[SSX3NX installer](https://github.com/sBananz/SSX3NX-installer) for this game. Those are adapted from
[defjam-sw-installer](https://github.com/R-drg/defjam-sw-installer) by R-drg, which comes from
[the-simpsons-game-nx-installer](https://github.com/R-drg/the-simpsons-game-nx-installer) and
[nfsmw-nx-installer](https://github.com/StevensND/nfsmw-nx-installer) by StevensND. It uses the same three steps, the
same disc image reader and zip writer, and the same way of streaming a package of several GB to disk. It sits beside the
Windows-only SSXTNX Builder (`SSXTNX Builder.bat`), which builds the program from source.

## What it does

1. Finds `default.xbe` (in the disc image, or in the chosen folder, even one level down) and identifies it by its
   SHA-256 in `release/manifest.json`. SSXTNX is compiled from one exact executable, the USA (NTSC) release:

   | | |
   |---|---|
   | SHA-256 | `0128bbf6f86cc27307156f9206245115a9950541317d05b7037cab6ef063c84a` |
   | SHA-1 | `0b68516a3ac825049d906adbbc523673e46e2eb0` |
   | Size | 1,847,296 bytes |
   | Title ID | `45410004` |

   Any other executable is refused. The page can tell another release of SSX Tricky (same title ID in the
   executable's certificate) apart from a different game.
2. Downloads `SSXTNX.nro` and checks its SHA-256.
3. Writes the zip, everything under `switch/ssxtnx/`:

   | File | |
   |---|---|
   | `SSXTNX.nro` | the program |
   | `SSX Tricky env.txt` | settings (first install only) |
   | `README.txt`, `LICENSES.txt` | instructions, and the licences of the software in the NRO |
   | `game/` | the disc's files: `default.xbe` and `data/`, without `$SystemUpdate`, `TDATA` or `UDATA` (first install only) |

   The update package holds only the program, `README.txt` and `LICENSES.txt`, and needs only `default.xbe`. The
   player's settings and saves (`Saves/`, made by the game on its first start) are never in a package.
4. Streams the zip to disk through the service worker, so it never has to fit in memory.

The page and the downloaded program are cached by the service worker. After the first visit, the page also works
without a connection.

## Layout

| Path | Contents |
|---|---|
| `index.html`, `app.js` | The page and its interface (texts in `lib/i18n.js`, English) |
| `worker.js` | Builds the package off the main thread |
| `sw.js` | Offline cache and the download stream |
| `lib/` | Disc image reader (XDVDFS: xiso and full dumps), identification and packaging, zip writer (ZIP64) |
| `release/` | The list of builds, the settings file, the README and the licences that go into the zip |
| `test/` | A Node script that runs the same code as the page on a synthetic game |

## Deployment

The NRO is not stored here. It is the `SSXTNX.nro` asset of a release of
[sBananz/OpenTrickyNX](https://github.com/sBananz/OpenTrickyNX/releases). The workflow in `.github/workflows/deploy.yml`
tests the package code, downloads the NRO from the latest release, checks its SHA-256 against `release/manifest.json`,
and publishes the page on GitHub Pages. It runs on every push to `main`. Pages is set to deploy from GitHub Actions
(Settings > Pages > Source).

To publish a new build:

1. In OpenTrickyNX, build `SSXTNX.nro` from the commit being released and attach it to a GitHub release.
   Pre-releases are ignored.
2. Nothing else is needed. OpenTrickyNX's `notify-installer.yml` sends a `repository_dispatch` here (type
   `ssxtnx-release`, payload `{ "tag", "nro_sha256" }`). This repository's deployment then downloads that release's
   `SSXTNX.nro` and checks that its SHA-256 matches both GitHub's record of the asset and the payload. It commits the
   hash and version to `release/manifest.json` and publishes. The deployment refuses an NRO whose hash doesn't match.
3. If they changed, copy `port/switch/SSX Tricky env.txt` and `port/switch/README.txt` from OpenTrickyNX to
   `release/`. `release/LICENSES.txt` is this repository's version of the package's licences; edit it here.

Without the dispatch, use Actions > Deploy to GitHub Pages > Run workflow, give the tag and tick *Take this release
into the manifest*. Or edit `nro_sha256` and `version` in `release/manifest.json` by hand and push.

## Testing locally

```sh
node test/package_node.mjs [path/to/default.xbe]
cp /path/to/SSXTNX.nro release/
python3 serve.py           # http://127.0.0.1:8194/
```

With a path to your own `default.xbe`, the test also checks that the manifest knows it.

## Licence

GPL-3.0 (`LICENSE`), as the installers it comes from. Third-party parts are listed in [NOTICES.md](NOTICES.md).

<sub>*SSX Tricky* © 2001 Electronic Arts Inc., developed by EA Canada. This is an unofficial fan project, not affiliated
with or endorsed by Electronic Arts, EA Canada, Microsoft or Nintendo.</sub>
