# photo

Photo metadata utilities.

## Scripts

### MetaDataFotoChange.py

Updates the EXIF date and/or GPS location of every JPG/JPEG image in a folder. The same date and coordinates are written to all images; GPS values are converted from decimal degrees to the EXIF degrees/minutes/seconds format, with N/S and E/W hemisphere markers.

Configuration: copy `example.configFoto.json` to `configFoto.json` (ignored by git) and set:

| Key | Meaning |
| --- | --- |
| `FOLDER_PATH` | Folder containing the JPG/JPEG images to update |
| `UPDATE_DATE` | `true` to overwrite the EXIF date, `false` to leave it |
| `UPDATE_LOCATION` | `true` to overwrite the GPS tags, `false` to leave them |
| `NEW_DATE_STR` | New date, format `"YYYY-MM-DD HH:MM:SS"` (e.g. `"2025-09-07 12:00:00"`) |
| `NEW_LATITUDE` | New latitude in decimal degrees (positive = north) |
| `NEW_LONGITUDE` | New longitude in decimal degrees (positive = east) |

## Usage

```bash
python photo/MetaDataFotoChange.py
```

## Requirements

- `Pillow`
- `piexif`

## Warning

EXIF updates are destructive: the original date and location of your photos are overwritten. Back up your photos before running the script.
