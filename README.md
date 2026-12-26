# The Command Centre: Athlete OS

A training tracker in one HTML file. It starts at zero and works everything out from what you log. No libraries, no images, no build step. The two fonts are inside the file.

## Open it

Double-click `index.html`, or open it with Live Server in VS Code.

## First five minutes

1. Tap **You and your goal** at the bottom of the sidebar (on a phone, open the menu first). Add your name, goal and max heart rate.
2. Plan tab, **Set weekly routine**. It fills every week for you.
3. Today tab, **Check in**. Sleep alone is enough for a readiness score.
4. **Add a session** logs a run, lift or anything else. Runs can come from a GPX or TCX file exported from Garmin, Strava and most watch apps.

## Where your data lives

- Opened from this repo: in the browser you use, on that device only.
- Opened inside Claude: also saved privately to your Claude account.

The two copies do not talk to each other. Use **Back up everything** and **Restore a backup** on the Sources tab to move between them. No entries are stored in this repo.

## How the numbers are worked out

| Number | Method |
| --- | --- |
| Readiness | Sleep against target 40 %, HRV 25 %, resting heart rate 15 %, load 20 %. Uses whatever you logged |
| Load | Minutes x effort / 5. Fitness is the 42 day average, fatigue the 7 day average |
| VO2 max | Daniels formula, from your best run over 1.5 km in the last 90 days |
| Race predictor | Riegel formula, from that same run |
| Estimated max | Epley: weight x (1 + reps / 30) |
| Meals typed in words | Rough common portions. Use exact numbers when you have the label |

These are training estimates, not medical advice.

## Finding your way around `index.html`

| Search for | What it holds |
| --- | --- |
| `body[data-look=` | Colours, fonts and corners for dark and light |
| `function calc()` | All the sums |
| `const TABS` | The 11 tabs |
| `const SHEETS` | The entry forms |
| `const DB=` | The food list |
| `const light=` | The coloured light on Today, which rises with your readiness |

## The look

Built on Melune, a free Uberdesigner template: black ground, large lowercase type and one field of coloured light. The light sits only on Today and climbs as readiness goes up. The sidebar folds to icons. The sun or moon beside your name switches between dark and light. The previous design is in the Git history at `cc8dd0a`.

Fonts: Questrial and Geist, both under the SIL Open Font License.

## The style guide

This guide describes the previous look. The controls, data rules and checks in it still apply.


The shared look for every project is in [`.claude/skills/command-centre-style/SKILL.md`](.claude/skills/command-centre-style/SKILL.md): sliders, buttons, cards, motion, the assistant and the checks before a project ships. Claude Code picks it up when you work in this repo. To use it in another project, copy the `.claude` folder across.
