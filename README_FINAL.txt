LILY'S STRAWBERRY CAFE — DEVELOPER BUILD

Files
- index.html
- style.css
- game.js
- assets/fonts/ (Aston and Comic font files can be placed here)

Run
Open index.html using a local web server (for example VS Code Live Server).
Play in landscape orientation.

Original PNG character/item assets
The project is wired to the three Google Drive PNG links supplied by the user:
- Lily: https://drive.google.com/file/d/1RUJvGOWl_zV_XkDPJgy6-_HROAVqY5kb/view
- Sin: https://drive.google.com/file/d/1E4nXxlvghH1SnoMU4Qnfe6GZ6S4lHqSh/view
- Strawberry mug: https://drive.google.com/file/d/1Q8i1MZdua5M6DtUem6IaPV49dJtueOZK/view

IMPORTANT: Set each Google Drive file's General access to “Anyone with the link — Viewer”.
The runtime uses Drive's image-view endpoint. If Drive presents a confirmation page or blocks
hotlinking, download the PNGs and place them in assets/ as lily.png, sin.png, and mug.png;
then update the DRIVE_ASSETS constants in game.js to those local paths.

Fonts
The project references assets/fonts/aston.ttf and assets/fonts/comic.ttf. The font binaries
were not included in the provided project, so add the licensed/original .ttf files there.

Audio
The supplied full-track URL is retained as the background music source. The audio element loops
only after the source reaches its natural end; it is not intentionally trimmed or segmented.
Some browsers require a user gesture before playback.

QA status
- JavaScript syntax checked with Node.js.
- ZIP integrity checked after packaging.
- Browser/device playthrough and remote Google Drive asset access were not verifiable in this
  environment. Verify that the Drive files are link-accessible and test on the target phone.
