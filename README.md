# MyMiraculous — Apple TV-inspired GitHub Pages site (Version 3 Beta)

A standalone static redesign of MyMiraculous. It uses the supplied Google Sites material as a content reference and does not embed Google Sites itself.

## Publish
1. Extract the ZIP.
2. Upload the contents of this folder to the root of your GitHub repository.
3. In GitHub, open **Settings → Pages** and publish from your main branch and root folder.

## Version 3 Beta additions\n- Season 1 now includes Episodes 1–18. Episodes 11–18 have auto-generated descriptions labeled as such.\n- Episodes 13–16 have a 30-second Skip Intro button; Episodes 17–18 do not.\n- The Mime, Gamer and Animan cards randomly choose among their supplied thumbnail images on each render.\n- Added Settings with Lite Mode and six selectable themes (Apple TV is the default).\n- Added repeat controls to the music audio tracks.\n- The December 7 countdown is not included; it was cancelled.\n\n## Update 2 changes
- Episodes is the main collection tab, with internal **Season 1** and **Specials** sections.
- Season 1 now includes Episodes 1–18. Episode 11, **Horrificator**, uses its supplied thumbnail, MP4 source, and English WebVTT captions in a dedicated responsive player page (`horrificator-player.html`).
- **Miraculous World: New York – United Heroez** is listed under Episodes → Specials, using the supplied thumbnail, description and TeraBox share link. The share URL opens TeraBox in a new tab; it is not a direct video-stream URL, so it is not presented as an embedded player.
- The home page uses both supplied banner images instead of the old `hero.jpg` banner.
- Music now has an internal **Miraculous Intro Theme** section, with separate season entries for Seasons 1–3 and Seasons 4, 5, 6 and 7. Each entry uses the supplied audio/video, album artwork and LRC lyric source. Season 7 includes Audio / Music video and LQ / HQ cover choices.
- The music title is **Miraculous Intro Theme**.
- The site remains a lightweight static project. Video and audio media are externally hosted and are not bundled in this ZIP.

## Existing Season 1 players
- Episodes 1–3, 6–7: Vimeo embeds.
- Episodes 4, 5 and 8: Wistia embeds.
- Episode 9: existing MP4 and English VTT track.
- Episode 10: existing two video server URLs and English VTT track.
- Episode 11: supplied MP4 and English VTT track.

## Notes
- Vimeo/Wistia caption availability is controlled by each hosted video and the provider player settings.
- The TeraBox link is a share page, not a direct media URL; the Watch button opens that page.
- The ZIP contains the website code and small local assets only. External media is loaded when the site is visited.
