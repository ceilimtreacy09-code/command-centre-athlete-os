# The Command Centre: Athlete OS

A training tracker in one HTML file. It starts at zero and works everything out from what you log. No libraries, no images, no build step.

## Open it

Double-click `index.html`, or open it with Live Server in VS Code.

## First five minutes

1. Tap the round button at the top left. Add your name, goal and max heart rate.
2. Plan tab, **Set weekly routine**. It fills every week for you.
3. Today tab, **Check in**. Sleep alone is enough for a readiness score.
4. The **+** button logs a session. Runs can come from a GPX or TCX file exported from Garmin, Strava and most watch apps.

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
| `body[data-look=` | Colours, fonts and corners for each look |
| `function calc()` | All the sums |
| `const TABS` | The tabs, 12 with Board |
| `const SHEETS` | The entry forms |
| `const DB=` | The food list |
| `spotlight, board and holiday scenes` | The Board tab (split-flap totals, six weeks in three views) and the calendar's snow, fireworks and lanterns |
| `function holidays` | The Irish holidays on the calendar |
| `the assistant's answer card` | The liquid answer card on Brain. The answers are set rules, not live AI |
| `everything that moves` | All the animation styles |
| `split the painted fjord` | The moving scene, sparks and gliding tab disc |

On a slow computer the background stops moving by itself so the app stays quick. If the device is set to reduce motion, the animations are off.

## The style guide

The shared look for every project is in [`.claude/skills/command-centre-style/SKILL.md`](.claude/skills/command-centre-style/SKILL.md): sliders, buttons, cards, motion, the assistant and the checks before a project ships. Claude Code picks it up when you work in this repo. To use it in another project, copy the `.claude` folder across.

## Credits

The Board, calendar scenes and answer card are based on free Uberdesigner templates: Spotlight Tabs, Runloom Flip Pricing, Three Views, Holiday Calendar and Self-fixing Chat. The flip numbers use Geist Pixel by Vercel (SIL Open Font License), which is inside the file.
