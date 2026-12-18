# misc

Utilities for simple file processing tasks: invert an image's colors and split a PDF into single pages.

## Scripts

### invert.py

Inverts the colors of an image. Non-RGB images (grayscale, black-and-white, RGBA) are converted to RGB first.

Configuration: copy `example.configInvert.json` to `configInvert.json` (ignored by git) and set:

| Key | Meaning |
| --- | --- |
| `INPUT_IMAGE` | Path to the input image |
| `OUTPUT_IMAGE` | Path for the inverted image |

### SplitPDF.py

Splits a PDF into one single-page PDF per page. Output files (`1.pdf`, `2.pdf`, ...) are written to a folder named after the input file, created next to it:

```
report.pdf          -> report/1.pdf, report/2.pdf, ...
```

Configuration: copy `example.configSplitPDF.json` to `configSplitPDF.json` (ignored by git) and set:

| Key | Meaning |
| --- | --- |
| `PDF_PATH` | Path to the PDF to split |

## Usage

```bash
python misc/invert.py
python misc/SplitPDF.py
```

Both files are safe to import; they are guarded by `if __name__ == "__main__"`.

## Requirements

- `Pillow` (invert.py)
- `PyPDF2` (SplitPDF.py)
