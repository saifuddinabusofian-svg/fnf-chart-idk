# fnf-chart-idk

Song charts and audio for the standalone `fnf chart idk.lua` player.

`content/` holds Friday Night Funkin' `.json` charts and their `.mp3` tracks, mirrored from `saifuddinabusofian-svg/reanim` `content/` by the `mirror-songs` workflow.

## how the script uses this repo

- on scan it lists the repo through the GitHub API: `api.github.com/repos/saifuddinabusofian-svg/fnf-chart-idk/git/trees/main?recursive=1`
- every `.json` chart is cached in the executor workspace under `fnf_chart_idk_gh/fnf-chart-idk/`
- the matching `.mp3` is downloaded the first time you tap that song in THE SONG list
- it works from any folder in the repo; `content/` is just where they are kept

## add a song

Drop `song.json` + `song.mp3` anywhere in the repo (usually `content/`), then tap RESCAN in the script. Audio pairs with a chart by name: `huggy_music.json` finds `huggy music.mp3`, and `-hard` / `-chart` suffixes are ignored.

## songs in content/

huggy_music, mathismath, im-ballin-bro, im-boxing-match-man, obliterated, ruckus, sporting, sporting-hard-reanim, target-practice, glitcher, knockout, bad-time, burning-in-hell, devils-gambit, nightmare-run, Immortal-Voiid, King Hit-Voiid
