# remove white

Make near-white pixels in a PNG transparent, useful for turning logos or scanned line art with a white background into transparent images.

## Script

### main.py

Converts the image to RGBA and sets the alpha channel of every pixel whose red, green and blue values are all at or above the threshold to 0 (fully transparent).

Configuration: edit the constants at the top of the file:

| Constant | Meaning |
| --- | --- |
| `input_file` | Path to the input PNG |
| `output_file` | Path for the output PNG (default `"output.png"`) |
| `threshold` | 0–255; pixels with all channels at or above this value become transparent (default `230`) |

## Usage

```bash
python "remove white/main.py"
```

## Requirements

- `Pillow`
