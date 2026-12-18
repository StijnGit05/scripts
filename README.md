# Change Bunch Of Files

A collection of small, standalone Python utilities for batch-editing files: GPX routes, photos, PDFs, images and QR codes. Each folder contains one purpose, its scripts, and example config files.

## Requirements

- Python 3.10+
- Dependencies per folder (see the folder READMEs). Install everything needed for a folder before running its scripts, e.g.:

```bash
python -m pip install gpxpy requests Pillow piexif PyPDF2 fpdf "qrcode[pil]"
```

## Structure

| Folder | Scripts | What they do |
| --- | --- | --- |
| `gpx/` | `GPXThing.py`, `GPXgetHight.py` | Interpolate GPX tracks to a fixed distance interval; add elevation data via the OpenTopoData API |
| `photo/` | `MetaDataFotoChange.py` | Update EXIF date and GPS tags for JPG/JPEG photos |
| `misc/` | `invert.py`, `SplitPDF.py` | Invert image colors; split a PDF into one file per page |
| `qr/` | `generate_qr.py` | Generate QR codes for URLs and WiFi networks (CLI + interactive mode) |
| `wanted folder/` | `make_posters.py`, `make_PDF.py` | Paste photos onto a wanted-poster template and combine the results into a printable PDF |
| `remove white/` | `main.py` | Make near-white pixels in a PNG transparent |

## Config usage

Most scripts load their config from the same folder as the script. Copy the example config to the local config name, edit it, then run:

| Script | Example config | Local config |
| --- | --- | --- |
| `gpx/GPXgetHight.py` | `gpx/example.configGPX.json` | `gpx/configGPX.json` |
| `photo/MetaDataFotoChange.py` | `photo/example.configFoto.json` | `photo/configFoto.json` |
| `misc/invert.py` | `misc/example.configInvert.json` | `misc/configInvert.json` |
| `misc/SplitPDF.py` | `misc/example.configSplitPDF.json` | `misc/configSplitPDF.json` |

Local config files are ignored by git, so they can safely contain your personal input/output paths.

The other scripts are configured differently:

- `gpx/GPXThing.py`: edit the constants at the top of the file (or call `process_gpx(input, output, interval)` after importing it).
- `qr/generate_qr.py`: command-line arguments or interactive mode (see `qr/README.md`).
- `wanted folder/` and `remove white/`: paths are hard-coded at the top of the scripts (see `wanted folder/README.md`).

## Run

Run scripts from the repository root unless the folder README says otherwise:

```bash
python gpx/GPXThing.py
python gpx/GPXgetHight.py
python photo/MetaDataFotoChange.py
python misc/invert.py
python misc/SplitPDF.py
python qr/generate_qr.py --help
python "wanted folder/make_posters.py"
python "wanted folder/make_PDF.py"
python "remove white/main.py"
```

Each folder has its own README with details, config keys and examples.
