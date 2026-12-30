# Strata

[Try Strata](https://strata-by-kate.pages.dev/) · [Read the design case study](https://kate-pov.pages.dev/projects/strata/)

Turn a photo into a colour palette, a desktop wallpaper or a transparent gem. Strata runs in your browser and keeps your photos on your device.

![Jade and gold marble generated from the mountain lake illustration](dist/preview.jpg)

## Try it

1. Drop or paste a photo, choose a file, or start with one of 32 AI-generated illustrations. Choose Lake cat to return to the original sample.
2. Extract three to eight colours. Click a swatch to copy its HEX value.
3. Switch between Marble, Crystal and Agate. Generate New changes the pattern. Shuffle effects moves the details independently.
4. Revisit up to ten variations for the current image in History. Export a 1920 × 1080 wallpaper, a transparent gem or the palette.

## Run locally

From the repository root, run `python3 -m http.server 8000 --directory dist` and open [localhost:8000](http://localhost:8000). No build step, dependencies or API keys are required. Deploy the contents of `dist/` to a static host.

## How it works

The HTML, CSS and JavaScript live in [dist/index.html](dist/index.html). Strata samples 120 × 120 pixels, skips mostly transparent pixels and groups similar colours with 14 passes of k-means. The percentages estimate each colour’s share of the sample.

The illustrations are AI-assisted. The wallpaper generator uses procedural graphics drawn with JavaScript and Canvas. Marble uses warped noise, Crystal uses Voronoi cells and Agate uses radial bands. A worker renders textures where supported. Preview transitions respect reduced motion and stay out of exported files.

## Manual checks

Try a solid colour, a transparent PNG and a landscape photo. Check swatch copying, switching formats, independent effect shuffling and PNG exports. Changing images resets the history. Clipboard access may require localhost or HTTPS.

Designed and built by [Ekaterina Povarenko](https://kate-pov.pages.dev/).
