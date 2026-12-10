# Night City // Secret Finder

A personal, static Cyberpunk 2077 discovery tracker designed for GitHub Pages. No account or backend required.

## Included

- Zoomable and pannable coordinate plot with clickable markers
- Search and category/progress filters
- Location detail panels with descriptions, steps, requirements, and verified in-game XYZ where available
- Completion tracking saved in this browser using `localStorage`
- JSON progress export/import
- Optional custom map-image overlay
- Responsive desktop/mobile layout

## Important accuracy and content notes

**The built-in graphic is an illustrative coordinate plot, not an official Night City map.** The included marker XYZ values are in-game world coordinates, not real-world GPS coordinates. A correct in-game map overlay needs a map image with a matching coordinate projection and calibrated bounds. The optional image overlay stretches an image to the coordinate plot bounds; it is only accurate if the chosen image matches those bounds and orientation.

The catalog contains eight community-documented FF:06:B5 statue locations plus a curated set of notable base-game and Phantom Liberty secrets, references, encounters, weapons, and vehicles. It is **not an exhaustive checklist**: Night City has hundreds of map activities and many quest-state-dependent discoveries. Catalog entries without verified in-game XYZ are intentionally unpinned; their map-site links are references for manual lookup, not converted coordinates. Do not copy external map coordinates into `x` and `y` without confirming they use the game's world-coordinate system.

## Run locally

Because the app fetches `secrets.json` beside `index.html`, run it through a local web server (opening `index.html` directly as a `file://` URL will block the fetch in some browsers).

On Windows with Python installed, open PowerShell in this folder and run:

```powershell
py -m http.server 8000
```

Then open `http://localhost:8000`.

## Publish with GitHub Pages

1. Create a new GitHub repository, for example `night-city-secret-finder`.
2. Upload **all** files from this project, keeping `index.html` and `secrets.json` in the repository root.
3. Open repository **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then Save.
6. Wait for the Pages deployment and open the URL GitHub provides.

## Saving progress

Completion state is stored in the browser on the device where you use the app. It does not automatically sync between devices or browsers. Use **Export Progress** on one device and **Import Backup** on another to transfer it.

Do not clear the browser's site data unless you have exported a backup first.

## Add or edit locations

Edit `secrets.json`. Each entry uses this structure:

```json
{
  "id": "unique-id",
  "name": "Location name",
  "category": "Mystery / Easter egg",
  "district": "District, sub-district",
  "description": "What this secret is.",
  "steps": ["First instruction", "Second instruction"],
  "requirements": "Quest or progression requirements.",
  "accuracy": "Landmark directions; in-game XYZ not independently verified",
  "source": "https://example.com/guide"
}
```

`x`, `y`, and `z` are optional until independently verified. Entries without numeric `x` and `y` are searchable and trackable but do not appear as map pins. Use the game's world X/Y/Z coordinate system consistently; do not paste map-site X/Y values into these fields unless you have converted and verified them. Keep `accuracy` explicit about what is known, and link the specific source used whenever possible.

## Custom map image

The **Add Map Image** control lets you place a local image beneath the markers. The image is stretched across the coordinate plot bounds (`x -1800..250`, `y -1500..1100`). Only use an image whose projection, orientation, and extents have been calibrated to those bounds; otherwise pins will not line up. The image is stored in local browser storage and is not uploaded to GitHub.

## Map references

- FF:06:B5 Wiki — Main Statues: https://ff06b5.fandom.com/wiki/Main_Statues
- Itemaps Cyberpunk 2077 map index: https://itemaps.com/maps/cyberpunk-2077
- Piggyback Cyberpunk 2077 map: https://maps.piggyback.com/cyberpunk-2077/maps/night-city
- Reddit — Every Easter Egg and Hidden Gem Location Revealed: https://www.reddit.com/r/LowSodiumCyberpunk/comments/1nxmn13/every_easter_egg_and_hidden_gem_location_revealed/
- Steam Community guide (ID 2349406392): https://steamcommunity.com/sharedfiles/filedetails/?l=spanish&id=2349406392

These are external lookup references; this project does not reproduce or import their map imagery or coordinate systems. This is an unofficial fan-made personal project and is not affiliated with CD PROJEKT RED. Cyberpunk 2077 and related names are trademarks of their respective owners. Respect the terms and rights of any third-party map image or dataset you choose to add.
