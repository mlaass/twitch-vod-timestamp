# twitch-vod-timestamp

A one-file calculator that turns three times into a Twitch VOD link that opens at a moment in a game:

    position in VOD = (game start − broadcast start) + loading screen + in-game clock

Made for League of Legends players who know a streamer was in their game and want to jump to the fight in the streamer's
saved broadcast. Works for any game with an in-game clock: change the loading-screen seconds.

- Open `index.html` in a browser. No build, no dependencies, nothing leaves the page.
- Output: the position (`1:08:35`) and a link with Twitch's `?t=1h08m25s` parameter, started 10 seconds early.
- Paste a VOD URL or video ID and the link becomes clickable.

Hosted version, plus a guide to finding which of the other players streams and whether the VOD still exists:
https://seenonstream.netlify.app/vod-timestamp/?utm_source=github-own&utm_medium=content&utm_campaign=022-seenonstream-lol-waitlist

## Worked example

| | |
|---|---|
| Game started (match history) | 20:41 |
| Broadcast started (Twitch past broadcasts) | 19:52 |
| Game start in the VOD | 0:49:00 |
| Loading screen | + 0:01:30 |
| Fight, in-game clock | + 0:18:05 |
| Open the VOD at | 1:08:35 → `?t=1h08m25s` |

Both start times must be in the same time zone; most "it's not there" cases are one hour off.

Not affiliated with Riot Games or Twitch. MIT licence.
