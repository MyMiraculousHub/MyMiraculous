# MyMiraculous — Apple TV-inspired GitHub Pages site

This is a newly designed, standalone static website based on the HTML export you supplied. It is not an embed of Google Sites.

## Publish on GitHub Pages
1. Extract this ZIP.
2. Upload the contents of this folder (including `index.html`, `styles.css`, `app.js`, `episodes.json`, and `assets/`) to the root of your GitHub repository.
3. In GitHub, open **Settings → Pages** and publish from your main branch and root folder.

## Included
- Apple TV-inspired dark interface, responsive on phones and desktops.
- Season 1 episodes 1–10, with the episode titles and descriptions from your supplied export.
- Episodes 1–3 and 6–7 retain Vimeo player embeds. Episodes 4, 5 and 8 retain Wistia player embeds. Provider caption controls remain inside those native players; availability depends on the provider/video caption settings.
- Episode 9 retains its original external MP4 and English VTT subtitle track.
- Episode 10 retains both original server URLs, the English VTT track, and the server/caption controls.
- Specials, Movies, Music and Credits sections are included.
- Dark Cupid Early Access/BETA is not included; the official Dark Cupid episode is Episode 10.

## Adding future seasons
Add new episode entries to `EPISODES` in `app.js`, then add the corresponding player type and page content. Keep video files on Vimeo, Wistia, or another external host rather than storing them in this GitHub Pages repository.

## Notes
The source export's Special Season, Untitled page and Miraculous World page did not contain substantive content/player embeds. The redesigned pages leave room for those future additions rather than inventing missing details.
