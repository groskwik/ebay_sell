# eBay Manual Listing Automation

This repository contains two scripts that work together to create eBay listings for printed manuals:

- `sell.py` - workflow wrapper for your manual business. It finds or accepts a PDF, generates a product cover image, reads the page count, computes shipping weight and price, then launches `ebay_sell.py` with the right arguments.
- `ebay_sell.py` - Selenium automation script. It opens eBay's Sell Similar flow, selects a seed listing, replaces photos, updates title, description page count, price, and shipping weight, then previews, pauses, or lists the item.

Use `sell.py` for the normal end-to-end workflow. Use `ebay_sell.py` directly when you already know the cover, title, pages, price, and shipping weight.

## Requirements

- Python 3.10+ recommended
- Google Chrome or Chromium
- An eBay account with access to the selling flow
- Python packages:

```bash
pip install selenium psutil numpy pillow pdf2image matplotlib pypdf
```

Optional but recommended:

- Poppler, for faster PDF page counting through `pdfinfo`
- Windows: install through conda or Poppler binaries
- Linux: `sudo apt install poppler-utils`

Selenium Manager is used by Selenium to locate or download a compatible ChromeDriver when needed.

## Files

- `sell.py` - wrapper script for PDF selection, cover generation, pricing, weight, and calling `ebay_sell.py`
- `ebay_sell.py` - eBay Sell Similar browser automation
- `ebay_links.json` - optional seed listing map used by `ebay_sell.py` to pick the best existing listing by title
- `chrome_profile_selenium/` - default Chrome profile directory created by the automation
- `cover.png` - default flat cover template used by `sell.py`, if present
- `cover_angle.jpg` - angled cover template used by `sell.py --angle`, if present

## Normal Workflow

Run the wrapper with a listing title:

```bash
python sell.py --title "Kubota L2250 L2550 L2850 L3250 Tractor Operators Owners Manual Printed Book" --cover "C:\path\to\cover.png" --profile-dir "chrome_profile_selenium" --preview
```

`sell.py` will:

1. Use the title to rank likely PDF manuals.
2. Ask you to choose or confirm the correct PDF, unless `--pdf` is provided.
3. Read the PDF page count.
4. Compute shipping weight in pounds and ounces.
5. Compute a suggested price from the page count.
6. Generate a cover image from the first PDF page.
7. Run `ebay_sell.py` with `--cover`, `--title`, `--pages`, `--price`, `--lb`, and `--oz`.

If you omit `--title`, `sell.py` prompts for it.

## PDF Folders

`sell.py` scans these folders by default:

```python
PDF_FOLDERS = [
    r"C:\Users\benoi\Downloads\ebay_manuals",
    r"C:\Users\benoi\Downloads\manuals"
]
```

Edit `PDF_FOLDERS` in `sell.py` if your manuals are stored elsewhere, or pass a PDF directly:

```bash
python sell.py --title "John Deere 755 855 955 Tractor Operator Manual" --pdf "C:\path\manual.pdf" --preview
```

## Cover Generation

Flat cover mode uses the template from `--cover`:

```bash
python sell.py --title "Some Manual" --cover "C:\path\to\cover.png" --ratio 0.5 --preview
```

Angled cover mode uses `cover_angle.jpg`:

```bash
python sell.py --title "John Deere 755 855 955 Tractor Operator Manual" --angle --ratio 0.5 --preview
```

Use `--show` to display the generated image before the eBay automation runs.

## Dry Run

Use `--dry-run` to compute everything and print the `ebay_sell.py` command without opening eBay:

```bash
python sell.py --dry-run --title "Some Manual"
```

## Pricing And Weight

`sell.py` computes weight from page count and uses a smooth page-based pricing curve.

Pricing anchor points:

| Pages | Price |
|------:|------:|
| 50    | $17   |
| 200   | $22   |
| 300   | $30   |
| 400   | $40   |
| 500   | $50   |
| 1000  | $92   |

Use `--competitor-price` to average the page-based price with a known competitor price:

```bash
python sell.py --title "Some Manual" --competitor-price 34.95 --preview
```

## eBay Automation Direct Usage

Run `ebay_sell.py` directly when you already have all listing values:

```bash
python ebay_sell.py --cover "C:\path\cover.png" --title "Canon EOS 6D User Manual" --pages 454 --price 19.85 --lb 3 --oz 3 --debug --preview
```

If no final action is provided, `ebay_sell.py` defaults to `--preview`.

## First eBay Run

The automation uses a dedicated Chrome profile so your eBay login can persist between runs.

On the first run, if eBay redirects to sign-in, log in inside the Chrome window, then press Enter in the terminal when prompted.

By default the profile is stored at:

```text
./chrome_profile_selenium
```

Use a custom profile directory with either script:

```bash
python sell.py ... --profile-dir "C:\path\to\profile"
python ebay_sell.py ... --profile-dir "C:\path\to\profile"
```

## Seed Listing Selection

`ebay_sell.py` starts from an eBay Sell Similar URL. It can choose the seed listing in three ways.

Use `ebay_links.json` automatically:

```bash
python ebay_sell.py --cover "C:\path\cover.png" --title "Olympus Camera Manual" --pages 120 --price 14.95 --lb 1 --oz 8
```

Use a shorter title query:

```bash
python ebay_sell.py ... --seed-title "Olympus"
```

Force a specific eBay item ID:

```bash
python ebay_sell.py ... --seed-item-id 357955849382
```

You can also pass `--seed-item-id` through `sell.py`.

If no seed is found, `ebay_sell.py` falls back to a built-in default seed item unless `--strict-seed` is set.

## End Actions

- `--preview` - click Preview/Review; safest option and default behavior for `ebay_sell.py`
- `--list` - click List it; creates the live listing
- `--pause` - make edits and leave the browser open without clicking Preview or List it

Example live listing through the wrapper:

```bash
python sell.py --title "Canon EOS 6D User Manual" --pdf "C:\path\manual.pdf" --list
```

Example live listing through the automation script directly:

```bash
python ebay_sell.py --cover "C:\path\cover.jpg" --title "Canon EOS 6D User Manual" --pages 454 --price 19.85 --lb 3 --oz 3 --list
```

## Useful Options

`sell.py` options:

- `--pdf` - use a specific PDF and skip interactive PDF selection
- `--angle` - generate an angled/perspective cover using `cover_angle.jpg`
- `--ratio` - control the manual page size on the cover template
- `--show` - display the generated cover image
- `--dry-run` - compute data and print the command without running `ebay_sell.py`
- `--ebay-sell` - provide a custom path to `ebay_sell.py`
- `--competitor-price` - average page-based price with a competitor price

`ebay_sell.py` options:

- `--debug` - print detailed progress and troubleshooting output
- `--headless` - run Chrome in headless mode
- `--chrome-binary` - provide a custom Chrome/Chromium executable path
- `--no-delete-photos` - keep existing seed listing photos
- `--upload-wait 60` - wait longer for cover upload verification
- `--upload-retries 0` - avoid retrying image upload if duplicate uploads are a concern
- `--no-kill-profile` - do not close stale Chrome processes using the Selenium profile

## Safety Notes

- Use `sell.py --dry-run` to verify computed pages, price, weight, and the generated command.
- Use `--preview` while testing new listings or selectors.
- Use `--list` only when you are ready to create a live eBay listing.
- eBay's page markup changes over time, so run `ebay_sell.py` with `--debug` if an element cannot be found or an upload cannot be verified.

## License

Internal / personal use. Adapt freely for your own workflow.
