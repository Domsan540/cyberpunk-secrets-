# Night City // Secret Finder

A personal, static Cyberpunk 2077 discovery tracker designed for GitHub Pages. No account or backend required.

## Included in this starter

- Zoomable and pannable coordinate plot with clickable markers
- Search and category/progress filters
- Location detail panels with descriptions, steps, and in-game XYZ coordinates
- Completion tracking saved in this browser using `localStorage`
- JSON progress export/import
- Optional custom map-image overlay
- Responsive desktop/mobile layout

## Important accuracy and content notes

**The built-in graphic is an illustrative coordinate plot, not an official Night City map.** The included marker XYZ values are in-game world coordinates, not real-world GPS coordinates. A correct in-game map overlay needs a map image with a matching coordinate projection and calibrated bounds. The optional image overlay stretches an image to the coordinate plot bounds; it is only accurate if the chosen image matches those bounds and orientation.

This starter includes eight community-documented FF:06:B5 statue locations. It is **not yet an exhaustive catalogue of every secret or Easter egg** in Cyberpunk 2077 or Phantom Liberty. Some secrets are quest-state dependent, difficult to reach, or described differently by different guides. Expand `data/secrets.json` with additional entries only after checking their coordinates and instructions.

## Run locally

Because the app fetches `data/secrets.json`, run it through a local web server (opening `index.html` directly as a `file://` URL will block the fetch in some browsers).

On Windows with Python installed, open PowerShell in this folder and run:

```powershell
py -m http.server 8000
```

Then open `http://localhost:8000`.

## Publish with GitHub Pages

1. Create a new GitHub repository, for example `night-city-secret-finder`.
2. Upload **all** files and folders from this project, keeping `data/secrets.json` in the `data` folder.
3. Open repository **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then Save.
6. Wait for the Pages deployment and open the URL GitHub provides.

## Saving progress

Completion state is stored in the browser on the device where you use the app. It does not automatically sync between devices or browsers. Use **Export Progress** on one device and **Import Backup** on another to transfer it.

Do not clear the browser's site data unless you have exported a backup first.

## Add or edit locations

Edit `data/secrets.json`. Each entry uses this structure:

```json
{
  "id": "unique-id",
  "name": "Location name",
  "category": "Mystery / Easter egg",
  "district": "District, sub-district",
  "x": -1564.049,
  "y": 280.393,
  "z": 9.815,
  "description": "What this secret is.",
  "steps": ["First instruction", "Second instruction"],
  "requirements": "Quest or progression requirements.",
  "accuracy": "Exact community-documented in-game XYZ",
  "source": "https://example.com/guide"
}
```

Use the game's world X/Y/Z coordinate system consistently. Do not paste map-site X/Y values into the `x` and `y` fields unless you have converted them to the same coordinate system.

## Custom map image

The **Add Map Image** control lets you place a local image beneath the markers. The image is stretched across the coordinate plot bounds (`x -1800..250`, `y -500..1100`). Only use an image whose projection, orientation, and extents have been calibrated to those bounds; otherwise pins will not line up. The image is stored in local browser storage and is not uploaded to GitHub.

## Sources for the included sample coordinates

- FF:06:B5 Wiki — Main Statues: https://ff06b5.fandom.com/wiki/Main_Statues
- Itemaps Cyberpunk 2077 map index (large public map reference): https://itemaps.com/maps/cyberpunk-2077
- Official Piggyback map: https://maps.piggyback.com/cyberpunk-2077/maps/night-city

This is an unofficial fan-made personal project and is not affiliated with CD PROJEKT RED. Cyberpunk 2077 and related names are trademarks of their respective owners. Respect the terms and rights of any third-party map image or dataset you choose to add.
