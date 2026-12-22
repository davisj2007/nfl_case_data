# Data dictionary

Generated from the data, so it cannot drift. 2026, as of 2026-W15.

## case_plays

| column | type | description |
|---|---|---|
| `season` | integer | NFL season |
| `week` | integer | week within the season |
| `season_type` | character | REG or POST |
| `game_id` | character | nflfastR game identifier. JOIN KEY. |
| `play_id` | numeric | nflfastR play identifier. JOIN KEY, with game_id. |
| `seq` | integer | play order within the game, as CASE sorts it (clock descending, ties on cumulative points). NOT the same as play_id order. |
| `home_team` | character | home team abbreviation |
| `away_team` | character | away team abbreviation |
| `posteam` | character | team with the ball |
| `defteam` | character | team on defense |
| `is_home` | logical | TRUE when posteam is the home team |
| `qtr` | numeric | quarter |
| `secs` | numeric | seconds remaining in the game. 0 THROUGHOUT overtime. |
| `fixed_drive` | numeric | nflfastR drive number |
| `series` | numeric | nflfastR series number |
| `play_context` | character | scrimmage, kickoff or try. Structural: these are different state spaces. |
| `play_type` | character | nflfastR play type |
| `down` | factor | down; 'none' on plays that carry none |
| `ydstogo` | numeric | yards to go, capped at 30 |
| `yardline_100` | numeric | yards from the opponent's end zone, for posteam |
| `margin` | numeric | score margin from posteam's perspective, BEFORE the play |
| `score_state` | factor | nine-level margin bucket cut at football thresholds (tied, up/down 1-3, 4-8, 9-16, 17+) |
| `case` | numeric | THE METRIC. Points above expectation on this play, to the team with the ball. |
| `pts` | numeric | points actually scored on the play, possession-signed |
| `v` | numeric | expected net points from this state to the end of the game, to posteam |
| `case_next` | numeric | POINTS NOW, as the posts and site call it: a CASE-implied EPA. Points on the play plus the change in v_a, which is EPA's construction on EPA's target. Correlates about 0.95 with nflfastR EPA. |
| `case_beyond` | numeric | THE GAME AFTER, as the posts and site call it: what the play changed about the game AFTER the next score. case_next + case_beyond = case, exactly. Small (3% of variance); its per-play extremes in blowouts are outliers rather than findings. |
| `v_a` | numeric | the NEXT-SCORE component of v (A in the methodology): the same quantity an expected-points model estimates |
| `v_b` | numeric | the AFTER-NEXT-SCORE component of v (B in the methodology). No expected-points model attempts this. |
| `sd_R` | numeric | how far the rest of the game can still move the final margin (one standard deviation, in points). The denominator of z, which win probability and leverage are built on. |
| `wp` | numeric | win probability for posteam, from z = (margin + v) / max(sd_R, 1); in the last minutes of regulation it also accounts for timeouts and whether the leader can run out the clock |
| `w` | numeric | leverage weight, PRE-SNAP, relative to the model version's average play: 1 is average, about 1.5 in a tied game, near 0 once decided. Changed 2026-11-19: earlier releases carried the raw slope, now w_raw. |
| `w_raw` | numeric | the raw leverage slope dWP/dz (at most about 0.4). w is w_raw divided by one constant per model version. |
| `case_w` | numeric | the play's Contested CASE, in points: case * w |
| `unit` | character | exclusive partition: pass offense, rush offense, special teams, clock management, penalty |
| `passer_id` | character | nflfastR passer id |
| `passer` | character | passer name |
| `rusher_id` | character | nflfastR rusher id |
| `rusher` | character | rusher name |
| `receiver_id` | character | nflfastR receiver id. Coverage is materially lower before 2009. |
| `receiver` | character | receiver name |
| `qb_id` | character | passer, or the rusher on a scramble. Sacks already carry a passer id. |
| `qb` | character | quarterback name, same rule |
| `shotgun` | numeric | nflfastR shotgun indicator |
| `no_huddle` | numeric | nflfastR no-huddle indicator |
| `penalty` | numeric | nflfastR penalty indicator |
| `yards_gained` | numeric | nflfastR yards gained |
| `epa` | numeric | nflfastR EPA, carried for comparison. NOT an input to CASE. |
| `desc` | character | nflfastR play description |
| `final_margin` | integer | final score margin, home minus away |
| `home_score` | integer | final home score |
| `away_score` | integer | final away score |
| `model_version` | character | the fitted model that produced this row |
| `as_of` | character | when this figure was produced. See CASE_CAVEATS.md. |

## Other tables

Summary tables are `group_by` aggregations of `case_plays` and share
its column meanings. `case_total`, `case_per_play` and `case_l` are the
sum, the mean and the leverage-weighted mean. `ess` is the effective
sample size of the weighting.

`game_timeline` carries the per-play path through a game in HOME frame:
`case_margin_home` the expected final margin (the score, `margin_home`,
plus `v_home`, the expected points still to come), `sd_R` how far the
rest of the game can still move it (one standard deviation, in points),
`wp_home` the home win probability
(from that expected margin; in the last minutes it also accounts for
timeouts and whether the leader can run out the clock), `w` the
leverage, and cumulative CASE per side.

`game_summary` also carries, for the home team:
`win_expectancy_home`, how often a team that played the way the home
team did in this game wins (descriptive, from the game's own production);
`base_case_home`, BASE CASE before kickoff - what each team's season so
far alone would say, regular season, week 2 on - with `base_case_source`:
`walk-forward` (2009-2025, each made only from earlier seasons, so
genuinely out of sample) or `production fit` (the season in progress).
BASE CASE is a projection, not a forecast.

`team_season` also carries CASE+ (`case_plus_net`, `case_plus_produced`,
`case_plus_allowed`): Contested CASE per play against that season's
league, where 100 is average and 10 points one standard deviation; above
100 is always better, allowed included. Completed seasons only.

`implied_wins` is each team's win probability summed across every game
played, at ten-second intervals: the record they would hold if every
game froze at that second. The .500 reference is `0.5 * games`.
