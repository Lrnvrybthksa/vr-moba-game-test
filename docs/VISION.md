# Vision for Kairo

**Action first.** Most MOBAs make you spend a long time killing minions before the fun part. Kairo should skip the slow build-up and get to the big team fights fast.

## Match pacing goals

| Time | What should be happening |
|---|---|
| 0-5 min | Short build-up at most, then the action starts |
| By 10 min | Peak action: big team fights |
| From 15 min | Some matches are already won |
| 20-30 min | The longest a match should ever last |

## Fast mode (built: "3v3 Fast · Fast Fight")

This is the main way to play. The normal modes stay for players who want them.

- Everyone starts at level 6 with 2,000 gold, enough for almost a full build. Both teams get the same head start.
- After 45 seconds, AI heroes group up and fight as a team. Your allies fight beside you.
- Towers and cores have 4x health, so stronger heroes don't end the match in a few minutes.
- From 10 minutes, towers weaken and minions hit harder, so matches finish.

In 57 AI-only test matches, a typical match took about 10 minutes, the longest took 13.7, and the first team fight came at about 1 minute.

To tune it, change `start`, `groupFrom`, `tough` and `late` in `MAPS.fast` in `index.html`.

## Useful numbers from the normal modes

- Starting gold is 300 (600 in Quick match).
- The six-item build the AI buys costs 2,250 gold in total.
- Heroes start at level 1, and the top level is 12.
