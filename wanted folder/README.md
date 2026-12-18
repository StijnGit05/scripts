# wanted folder

Scripts for creating wanted-poster PDFs from images: paste photos onto a poster template, then combine the finished posters into a single printable PDF.

- `make_posters.py`: pastes every photo from `PHOTO_FOLDER` onto the poster template (`TEMPLATE_PATH`, the bundled `poster.jpg`) and saves the results to `OUTPUT_FOLDER` as `wanted_<photo>`.
- `make_PDF.py`: combines all images (`.png`, `.jpg`, `.jpeg`) from `folder_path` into one PDF at `output_pdf_path`, for ease of printing.

Poster template from
[nl.postermywall.com — blank wanted poster template](https://nl.postermywall.com/index.php/art/template/37a9a451cb794713d8bba77bd3c0ca6f/blank-wanted-poster-template-design).

## Usage

```bash
python "wanted folder/make_posters.py"
python "wanted folder/make_PDF.py"
```

## Configuration

Paths are currently hard-coded Windows paths at the top of each script:

- `make_posters.py`: `TEMPLATE_PATH`, `PHOTO_FOLDER`, `OUTPUT_FOLDER`
- `make_PDF.py`: `folder_path`, `output_pdf_path`

Edit these constants to your own paths before running. Consider updating them to use config files or command-line arguments for portability.

## Requirements

- `Pillow`
- `fpdf`
