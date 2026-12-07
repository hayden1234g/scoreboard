# Scoreboard

A fast, no-clutter scoreboard for the phone. One static `index.html`, no backend, no login.

| Sport | Picker | Game page |
|---|---|---|
| College football | Week | Box score, drives, live down and distance |
| NFL | Week | Box score, drives, live down and distance |
| Men's and women's college basketball | Day | Box score, play-by-play |
| NBA, NHL | Day | Box score |
| MLB | Day | Box score (R H E), pitch by pitch |
| College baseball and softball | Day | Box score (R H E), pitch by pitch, where ESPN has them (about 1 in 8 regular-season games; all postseason games) |
| Premier League | Matchweek | Match stats, timeline |
| Women's World Cup 2027 | Day | Match stats, timeline, group tables (shown in the sport row from May 15 to Aug 15, 2027) |

- **College:** AP, Coaches and CFP ranks on every game. Ranked games are sorted first. Filters for Top 25 and conference, plus a full rankings page with movement, previous rank and points.
- **Favorites:** the ★ tab shows your teams' games today across every sport, then each team's next game, sorted by date. Star teams from a game page, or in bulk from Settings (⚙): a searchable team picker per sport, with star-all and clear buttons for each college conference. Favorites are saved on the device and pinned to the top of every scoreboard.
- **Standings:** NFL, NBA, NHL and MLB by division or conference/league (playoff seeds), and the Premier League table with Champions League and relegation zones. Open them from each league's scoreboard.
- **Game names:** bowls, playoff rounds, title games and named events are shown on each game, along with neutral-site games and where they're played.
- **Team pages:** tap a team name in a game, the rankings, standings or Favorites to see every game this season. Tap any game for its box score.
- **Settings (⚙):** reorder the sports along the top, or hide the ones you don't follow.
- **Live:** scores refresh every 20 seconds while games are live, and stop while the app is in the background.
- **Install:** in Chrome on Android, open the menu and choose *Add to home screen*. It opens full-screen like an app.

## Data

All data comes from ESPN's public site API (`site.api.espn.com`). ESPN doesn't document or support it, so it can change without notice. Every request is in the `api` block at the top of the script, so moving to another source means changing only that part.

Premier League matchweeks are worked out from each team's match count, because ESPN doesn't give them. A postponed match can show up in the wrong week.

College baseball and softball: ESPN files softball under baseball (`baseball/college-softball`). Ranks come from the rank ESPN puts on each game. There's no conference filter, because ESPN groups these teams only as Division I. For college games ESPN sends the pitches only inside the play text, e.g. "struck out looking (1-2 KSBFK)": B ball, K called strike, S swinging strike, F foul.
