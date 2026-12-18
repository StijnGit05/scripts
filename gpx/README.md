# gpx

GPX track utilities: resample a track to evenly spaced points and fetch elevation data for its points.

## Scripts

### GPXThing.py

Interpolates points along GPX tracks so they are spaced at a fixed distance interval (default 10 meters). The result is written as a new track appended to the GPX file.

Configuration: edit the constants at the top of the file:

| Constant | Default | Meaning |
| --- | --- | --- |
| `INPUT_GPX_FILE` | `"final route.gpx"` | Input GPX file |
| `OUTPUT_GPX_FILE` | `"output.gpx"` | Output GPX file |
| `INTERVAL_METERS` | `10` | Distance between interpolated points, in meters |

You can also import the script and call `process_gpx(input_file, output_file, interval)`. It is safe to import (guarded by `if __name__ == "__main__"`).

### GPXgetHight.py

Fetches elevation for every point in a GPX file from the [OpenTopoData](https://www.opentopodata.org/) API and writes the elevations back into the output GPX. Points are requested in batches of 50 (the API's limit) with a 2-second delay between batches.

Configuration: copy `example.configGPX.json` to `configGPX.json` (ignored by git) and set:

| Key | Meaning |
| --- | --- |
| `INPUT_GPX` | Path to the input GPX file |
| `OUTPUT_GPX` | Path for the GPX file with elevation added |

Note: the script uses the `test-dataset` endpoint. Swap in another dataset from the OpenTopoData list for real elevation data.

## Usage

```bash
python gpx/GPXThing.py
python gpx/GPXgetHight.py
```

## Requirements

- `gpxpy`
- `requests`
