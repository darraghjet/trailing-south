# Trailing South

Route dossier for a solo hiking trip, Seattle to San Diego, 17 to 30 August 2026.

Olympic Peninsula, then one Cascades summit, then the Columbia Gorge, then the Coast Starlight south to the Central Coast and home by Surfliner. No tent. One bag.

## What's in here

- `index.html` — the whole thing. Single file, no build step, no dependencies beyond a web font link.

## Viewing it locally

Double click `index.html` and it opens in your browser.

## Publishing it

This is set up for GitHub Pages. Push to the `main` branch, turn Pages on in the repository settings, and it goes live at `https://YOURUSERNAME.github.io/trailing-south/`.

## Printing it

The page has a dedicated print stylesheet. Use your browser's print dialog and choose Save as PDF. Navigation, background texture and the print button all drop away, sections break onto sensible pages, and link destinations get printed alongside the link text so a paper copy is still usable with no signal.

## Editing it

Everything lives in one file. The colour palette sits in the `:root` block at the top of the `<style>` section, so changing the whole look means changing six hex values.
