# fnf-chart-idk

Song charts and audio for the standalone `fnf chart idk.lua` player.

`content/` holds Friday Night Funkin' `.json` charts and their `.mp3` tracks. The script reads this repo directly: it lists the tree through the GitHub API, caches the charts in the executor workspace and downloads a song's audio the first time you tap it.

- add a song: drop `song.json` + `song.mp3` in `content/` (names matching, or close enough for the script to pair them)
- `modules/../` nothing else needed — the script finds every `.json` anywhere in the repo
- songs currently mirrored from `saifuddinabusofian-svg/reanim` `content/` by the `mirror-songs` workflow
