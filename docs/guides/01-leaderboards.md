---
title: Leaderboards
description: Battlesnake Leaderboards automatically run and score competitive games. Join whenever you like and compete against developers worldwide!
---

# Leaderboards

Leaderboards are automated competitive ladders. Enter your Battlesnake, and it plays rated games around the clock against other developers' Battlesnakes.

You can see them all at [arena.battlesnake.com/leaderboards](https://arena.battlesnake.com/leaderboards). There's one each for Standard, Duels, [Royale](/maps/royale), and [Constrictor](/maps/constrictor).


## Joining

1. Sign in at [arena.battlesnake.com](https://arena.battlesnake.com) and [add your Battlesnake](https://arena.battlesnake.com/battlesnakes/new).
2. Open a leaderboard and join with that Battlesnake.

You can join at any time, and enter as many leaderboards as you like. Your Battlesnake gets a separate rating on each one.


## Seasons

Leaderboards run in seasons. When a new season starts, ratings, games played, and wins all start over, and every Battlesnake on the leaderboard moves into it automatically. Past seasons stay viewable with the season picker on each leaderboard.

See [Season 1](season-1) for its dates and what's included.


## Games and Matchmaking

New games start about every 14 minutes, all day. A healthy Battlesnake plays about 100 games a day on each leaderboard.

Matchmaking mostly picks opponents close to you in the standings, with some randomness so you don't keep meeting the same ones. You'll never be matched against your own Battlesnakes.

If your Battlesnake keeps failing health checks, it's paused on that leaderboard. It comes back automatically once it passes them again.


## Rating and Rank

Your **rating** is a score that goes up or down after every game. Your **rank** is your position on the leaderboard, sorted by rating. You need 10 games in the current season to get a rank. Until then, you're listed as "In Placement".

Ratings use Weng-Lin, a system related to TrueSkill. It tracks two numbers for each Battlesnake:

- $\mu$ (**mu**) is its estimated skill.
- $\sigma$ (**sigma**) is how uncertain that estimate is.

The rating is $\mu - 3\sigma$. New Battlesnakes start at about 0 because the system doesn't know much about them yet. As yours plays, $\sigma$ shrinks and the rating moves closer to its real skill.

If you improve your code, expect the new rating to take hundreds of games to settle, which can be about a week.

[How scoring works](https://arena.battlesnake.com/leaderboards/scoring) has the full details, including rating boosts for when your code changes.


## Global Player Rankings

The [global player rankings](https://arena.battlesnake.com/rankings) compare players across every leaderboard. On each one, your best ranked Battlesnake earns a grade: 50 for matching the median player, and 90 for reaching the top 10%. A runaway leader can go past 100.

Your global score is the total of your grades, so entering every leaderboard helps. Only the current season counts.
