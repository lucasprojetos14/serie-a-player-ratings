# Methodology

This document explains how the Além da Tabela rating is built, block by block, following the notebook's structure. Constants are the values used in the 2026 season.

## 1. Data

- **Source:** API-Football (`v3.football.api-sports.io`): fixtures, lineups with grid positions, match events, team statistics and per-player match statistics.
- **Scope:** Série A 2020–2026 for ratings; Copa do Brasil, Libertadores and Sul-Americana for team strength and workload.
- **Caching:** every request is cached on Drive. Matches finished less than 72 hours ago are downloaded again, because the provider still revises statistics. Goalkeeper "goals prevented" is re-requested for 14 days.
- **Cleaning:** matches without player statistics are dropped. Cards whose player ID does not exist in the lineup are re-assigned by name within the same match and team, and the list of re-assignments is printed for review.

## 2. Player positions

Lineup data only says G, D, M or F. The model assigns one of 10 roles: GK, CB, RB, LB, DM, CM, AM, RW, LW, ST.

1. **Grid reading.** The lineup grid (`row:column`) gives the line and, for full-backs and wingers, the side.
2. **Formation structure.** Known formation templates (4-2-3-1 is fixed) map grid slots to roles.
3. **Rolling profile.** For each player, a per-90 profile over his last 10 appearances (minimum 3) of defensive actions, passes, key passes, shots and dribbles, using shares within the team.
4. **Gaussian mixture models** separate central midfielders into DM / CM / AM and wide players into full-backs / wingers when the grid is ambiguous.
5. **Logistic regression classifier** (standardized features) predicts the role when neither grid nor structure is conclusive. Predictions below 0.70 probability are treated as low confidence.
6. **Player history** over the last 365 days breaks ties, and a manual correction table overrides known errors.

Validation: held-out accuracy of the classifier, and sanity tests on teams whose formations are known (left/right orientation, central midfield split, a team with no grid data).

## 3. Performance index (action values)

**Team strength.** An Elo rating is computed across league and cup matches. K-factor, home advantage, a lower starting rating for teams entering the data (e.g. promoted clubs) and regression to the mean between seasons are chosen by grid search, keeping the version with the lowest log loss on the held-out 2025 season.

**Game state.** For every team and match, the minutes spent winning and losing and the red cards for and against are reconstructed from the event log.

**Two models, trained on team-match data.** Player actions are summed by team and match:

- **Attack model.** Target: team xG. Actions: shots on target without a goal, shots off target, completed and failed passes, key passes without an assist, completed and failed dribbles, duels won and lost, fouls drawn, offsides. Controls: possession, home, Elo difference, red cards, goals.
- **Defense model.** Target: opponent xG, with team-season fixed effects so that weak teams that defend a lot are not rewarded for volume. Actions: tackles, interceptions, duels won and lost, being dribbled past, fouls committed, yellow cards. Controls: possession, home, Elo difference, red cards, opponent goals and opponent completed passes.

Both are fitted by ordinary least squares, compared with an ordinal logit on the match result, trained on 2023–2024 and tested on 2025. Final coefficients come with standard errors, p-values and 95% intervals from 300 bootstrap resamples by match. The share of resamples that keep the coefficient's sign is reported for every action.

The coefficients become the weights of the **performance index (PI)**: positive for attack, sign-flipped for defense. Some weights are mirrored for consistency. A tackle or interception is worth the opposite of being dribbled past, and a foul committed is worth the opposite of a foul drawn. A block is worth the same as a tackle, so defenders on teams under pressure do not climb the ranking by volume alone.

## 4. Influence (expected points added)

**Win-probability model.** Multinomial logistic regression of the final result (win, draw, loss) on score margin (capped at ±3) interacted with time and time², Elo difference, and players on the pitch, also interacted with the time remaining. It is validated on 2025 with log loss at minutes 0, 45, 75 and 90 and a calibration table of predicted vs. observed home wins.

**Event value.** For each goal, penalty, red card and own goal, expected points are computed before and after the event. The difference is credited to the player:

- scorer: the full change; assister: 50% of it;
- penalties: valued at the league conversion rate;
- own goals and red cards: negative credit to the player responsible.

**Team defense credit.** Centre-backs (100%) and full-backs (50%) share, by minutes, the xG their team prevented relative to what the opponent usually creates that season (excluding the match itself, adjusted for home advantage). The team's own Elo is deliberately left out: otherwise strong teams would almost never earn credit, and improving teams would earn too much.

**Soft cap.** The influence multiplier is capped on the positive side (`LIMITE_INFLUENCIA = 0.3`): a decisive goal of about +1 expected point raises the grade by roughly 30% instead of doubling it. Negative influence (red cards, penalties conceded, own goals) is applied in full.

## 5. Final grade

- **Goalkeepers:** goals prevented (post-shot xG minus goals conceded). A manual file fills matches the API has not yet released, and API data always takes priority.
- **Defenders:** three standardized parts, each compared only within the position: individual defense (adjusted for opponent possession), team defense, and play with the ball. Weights: centre-backs 40/35/25, full-backs 30/20/50.
- **Minimum minutes:** grades are compared against appearances of 45+ minutes with a confident position. The threshold was chosen by how stable grades are across minute bands. Shorter appearances still enter the ranking if they include an influence event, without affecting the reference.
- **Scales:** percentile, z-score and an independent scale are kept. Posts show a 30–100 scale where 65 is the position average, and the ordering is never changed by the display scale.

## 6. Content

- **Rankings and selections:** best grade per position each round (4-3-3); month by minutes-weighted average (minimum 180 min); season by ranking points (25-18-15-12-10-8-6-4-2-1, minimum 900 min).
- **Season overall:** percentile of the minutes-weighted season grade within the position, shrunk toward the position mean for low-minute players; team and line overalls are minutes-weighted averages.
- **Jogômetro:** drama 30%, action 25%, balance 20%, late finish 15%, surprise 10%. Each is a percentile against all matches since 2023.
- **Most anticipated matches:** quality (Elo) 30%, balance 25%, expected goals from recent xG 20%, stakes 25%. Stakes come from 10,000 simulations of the rest of the season.
- **Rendering:** HTML/CSS slides rendered to PNG with Playwright. Videos are assembled from the slides, with a narration script exported as text.

## 7. Quality checks

1. **Before posting:** standings, match counts, goals vs. events, player goals vs. team goals, minutes per match, xG coverage. Any failure blocks publication.
2. **Cross-source audit:** per-player season totals compared with SofaScore.
3. **Internal audit:** player statistics compared with the match event log (goals, assists, penalties, cards).
4. **Validation tests:** grid orientation, midfield split, a team without grid data, round rankings and season selections.
