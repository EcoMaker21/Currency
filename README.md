# Currency

Simple offline tracker for training sign offs and renewal dates.

Open the app: https://ecomaker21.github.io/Currency/

- Each activity goes **amber 15 months** after its last sign off and **expires at 18 months**.
- Items with a fixed renewal date go amber 3 months before it is due.
- Everything is stored on your own device. Nothing is uploaded. Use **Save backup file** now and then (a CSV file that opens in Excel or Google Sheets) and keep the file somewhere safe.

## Install on your phone

**iPhone (Safari):** open the link, tap **Share**, then **Add to Home Screen**. Always open it from the home screen icon.

**Android (Chrome):** open the link, tap the **⋮** menu, then **Install app**.

## Updating

Change `index.html`, then bump `VERSION` at the top of `sw.js` so installed copies pick up the new version. Saved data is not affected.

## Fonts

Archivo, Inter and IBM Plex Mono are included in `fonts/` under the SIL Open Font License 1.1, so the app needs no outside connection.
