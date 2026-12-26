# The Command Centre: Athlete OS

A training dashboard in one HTML file. No libraries, no images, no build step.

## Open it

Double-click `index.html`, or open it with Live Server in VS Code.

## What is in it

- 11 tabs: Today, Health, Workouts, Analysis, Strength, Nutrition, Plan, Race, Year, Brain, Sources
- 5 looks that switch live: Glass, Calm, Editorial, Night, Kinetic
- A tickable checklist, a session timer, a run you can scrub, a meal log and an ask box that answers from set rules

Ticks, logged meals and the chosen look are saved in the browser you use, not in this repo.

## Most of the numbers are samples

Sleep, heart rate, lifts, runs, the goal date and all watch and app data are made up. The date is fixed to 26 December 2026.

## Where to change things

Everything is in `index.html`. Search for these names:

| Name | What it holds |
| --- | --- |
| `TODAY`, `START`, `GOAL` | The dates the plan is built on |
| `ME` | Goal time, predictions, HRV, sleep, heart rate, push-ups |
| `LOG` | Sessions done: month, day, kind, name, minutes, km, heart rate |
| `PLAN` | Sessions to come |
| `LIFTS`, `VOL`, `SETS` | Strength numbers |
| `T`, `FOOD`, `PROT` | Nutrition targets, today's meals, protein per day |
| `body[data-look=...]` | Colours, fonts and corners for each look |

Most totals and charts are worked out from these. Some headlines and notes are written by hand, so check the wording after a change.
