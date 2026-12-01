# Orchard Map

Orchard Map is a free app for pinning every tree in your orchard on a satellite map. Each tree can have notes and photos. Everything is saved on the phone or computer you use it on. There are no accounts and no server, and nothing is uploaded anywhere.

## What it does

- **Find your land.** Type an address, or paste coordinates like `44.4759, -73.2121`, and the map jumps to the satellite view.
- **Drop pins.** Tap **Add tree**, then tap each tree canopy. Pins are numbered automatically. If your last pin was `R3-12`, the next one is `R3-13`. Each new pin copies the variety, rootstock and planting date from the one before, so mapping a row is fast.
- **Use GPS in the field.** Tap **Use my GPS spot** while you stand at a tree. Phone GPS is usually accurate to about 3–10 m. If trees are close together, tap the tree on the imagery instead, or use **Move pin**.
- **Keep tree records.** Each tree has a label, variety, rootstock, planting date, a health status (Healthy, Watch, Problem or Removed, shown by pin colour), dated notes, and photos.
- **Add photos.** Use **Take photo** to open the camera, or **Add from library**. Photos are shrunk to about 1600 px so storage stays manageable. Tap a pin to see its latest photo; tap **Open tree** for everything else.
- **Separate maps.** Everyone starts with a **Home orchard** map and a **Fruit exploring** map, and can add more (for example a second property). Each map keeps its own trees, counts and numbering. Exploring maps have Fruit, Variety, Ripens and Last checked fields instead of rootstock and planting date.
- **Back up and restore.** **Back up everything** in the ☰ menu saves one `.html` file with every map, tree, note and photo. It opens in any web browser without the app, and **Restore from a backup** puts it all back, on this device or another. There's also a spreadsheet (CSV) download, and the app reminds you to back up after a batch of changes or about a month without one.
- **Spare copy.** This folder is also the spare copy of the app that Hobbs Horticulture's Orchard Map page can link to. If that page is ever unavailable, people can open their backups here. Backups from older versions (`.json` files) still restore.

## Putting it online for free (GitHub Pages)

To work on a phone, the app has to be served over `https://`. Camera, GPS and "Add to Home Screen" all require that. GitHub Pages hosts it at no cost:

1. Create a free account at github.com.
2. Click **New repository**, name it something like `orchard-map`, set it to **Public**, and create it.
3. Click **uploading an existing file** and drag in every file in this folder: `index.html`, `sw.js`, `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`. Click **Commit changes**.
4. Go to **Settings → Pages**. Under "Branch", choose `main` and `/ (root)`, then **Save**.
5. After a minute or two, the app is live at `https://YOUR-USERNAME.github.io/orchard-map/`.

Anyone with the link can use it. Each person's trees stay on their own device, so nobody sees anyone else's orchard.

Cloudflare Pages and Netlify also have free plans that host a folder of files the same way.

**Testing on your computer first:** in this folder, run `python3 -m http.server 8000` and open `http://localhost:8000`.

## Put it on your phone like an app

Open the link on your phone, then:
- **iPhone (Safari):** tap Share → **Add to Home Screen**.
- **Android (Chrome):** tap ⋮ → **Add to Home screen** (or **Install app**).

It then opens full screen from its own icon. Once it has been opened, the app itself still opens with no signal. The satellite imagery and address search need a connection, but you can still add notes and photos to existing trees offline.

## Keeping your data safe

Your data lives in the browser's storage on that one device. That has a few consequences:

- Clearing your browser's site data, or uninstalling the browser, deletes your map.
- **iPhone:** Safari can erase data for websites you haven't opened in a few weeks. Adding the app to your Home Screen protects it from that.
- Data does not sync between your phone and computer. To move it, make a backup on one device and **Restore** it on the other.
- Data belongs to the web address the app is opened from. A copy of the app at a different address (like this spare copy) starts empty until you restore a backup into it.

**Back up after every big mapping session.** On a phone, the backup opens the share sheet, so you can save it to Files, Google Drive or email it to yourself.

## Costs and credits

Everything here is free to use:
- **Map:** Leaflet (open source).
- **Satellite imagery:** Esri World Imagery, free for non-commercial use with attribution. Detail varies by area, and some rural places get blurry past a certain zoom.
- **Address search:** OpenStreetMap Nominatim. It's free for light use (about one search per second), which is plenty for this app.

If this ever turns into a commercial product with heavy traffic, check those providers' terms. You may need to switch to a paid imagery key.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app (the same code as the Shopify page) |
| `sw.js` | Lets the app open with no signal |
| `manifest.webmanifest`, `icon*.png`, `icon.svg` | App name and icon for "Add to Home Screen" |
