---
name: "command-centre-style"
description: "Use whenever CJ builds or restyles a project, page, app or dashboard, so it matches his Command Centre: same sliders, buttons, cards, motion and assistant, then pushed to GitHub."
---

# Command Centre style

Every project CJ builds shares one look, one set of controls and one assistant. The source of truth is `index.html` in the GitHub repo `ceilimtreacy09-code/command-centre-athlete-os`. When that repo can be read, copy components from it. The values below are for when it cannot, and for checking.

## Before building

1. What he says in the current request beats this skill.
2. For a client's website, keep the controls, spacing and motion, but use the client's own name, colours, photos and logo. Do not put the fjord scene or Command Centre branding on it.
3. His private execution dashboard has its own agreed look. Do not restyle it unless he asks.
4. Take the parts the project needs. Do not add tabs or cards to fill space. He wants things simple to use.

## Foundations

- Plain HTML, CSS and JavaScript in one file unless the project needs more. System sans font stack: `Manrope,"SF Pro Display",-apple-system,BlinkMacSystemFont,"Segoe UI Variable Display","Segoe UI",Roboto,sans-serif`.
- Desktop scale: `html{font-size:clamp(8.2px,min(100vw/144,100vh/81),22px)}`. At 900px and under, set it to 10.6px and stack.
- Sizes below are in that rem.

Glass is the default look:

```css
body{--ink:#fffdf6;--dim:rgba(255,253,246,.76);--soft:rgba(240,238,225,.72);--card:rgba(22,40,37,.56);--card2:rgba(255,255,255,.09);--edge:rgba(255,255,255,.15);--blur:22px;--r:2rem;--bar:#faf5ea;--track:rgba(255,255,255,.26);--acc:#f58250;--accink:#23150d;--c2:#84ead2;--c3:#ff5277;--ok:#a2f04e;--chip:rgba(255,255,255,.14);--on:#fbf6ea;--onink:#1c2a27;--rail:rgba(18,36,32,.72);--sheet:rgba(17,34,31,.9);--tip:#fbf6ea;--tipink:#1b2523;--glow:rgba(255,236,205,.24);--dur:.52s}
```

The other looks (Calm, Editorial, Night, Kinetic) change only these variables plus fonts. Include the switcher when the project is an app or dashboard. Skip it on a simple page.

One accent colour, used only for what matters: the main action, today, the current item.

## Layout

- App or dashboard: slim icon rail on the left with a round initials button on top and an accent + button at the bottom, content to the right. On a phone the rail becomes a bar along the bottom.
- Each view: one small context line, one large two-tone headline that states the most important fact (first words bright, the rest `--soft`), three short facts split by slashes, then cards.
- Entry forms open in a panel that slides in from the right. Escape closes it.

## Controls

Main button is `.btn.p`, secondary is `.btn`. Small links inside cards use `.lnk`. Choices use pill rows, `.kinds`.

```css
.btn{padding:1.05rem 1.8rem;border-radius:9rem;background:var(--rail);border:1px solid var(--edge);font-weight:600;font-size:1.35rem;transition:translate .2s}
.btn:hover{translate:0 -2px}
.btn.p{background:var(--on);color:var(--onink);border-color:transparent}
.lnk{font-weight:600;text-decoration:underline;text-decoration-color:var(--acc);text-decoration-thickness:2px;text-underline-offset:.4rem}
.kinds{display:flex;flex-wrap:wrap;gap:.6rem}
.kinds button{padding:.8rem 1.4rem;border-radius:9rem;background:var(--card2);border:1px solid var(--track);font-weight:600}
.kinds button[aria-pressed=true]{background:var(--on);color:var(--onink);border-color:transparent}
```

The save button in a panel fills the width, uses `--acc` with `--accink` text and is 4.8rem high.

The slider is a chunky pill with stepped dots that fills as you drag. Never use a default browser slider:

```css
.sl{-webkit-appearance:none;appearance:none;width:100%;height:4.6rem;margin:0;border-radius:9rem;cursor:grab;background:radial-gradient(circle,var(--dim) 0 .22rem,transparent .26rem),linear-gradient(90deg,var(--bar) var(--p),var(--track) var(--p));background-size:calc((100% - 4.6rem)/10) 100%,auto;background-repeat:repeat-x,no-repeat;background-position:calc(2.3rem - (100% - 4.6rem)/20) 50%,0 0}
.sl::-webkit-slider-thumb{-webkit-appearance:none;width:4.6rem;height:4.6rem;border-radius:50%;border:0;background:radial-gradient(circle,var(--accink) 0 .45rem,var(--acc) .5rem)}
.sl::-moz-range-thumb{width:4.6rem;height:4.6rem;border-radius:50%;border:0;background:radial-gradient(circle,var(--accink) 0 .45rem,var(--acc) .5rem)}
```

```js
// 0 to 10 slider: set --p on load and on every input event
const fill=v=>`calc(4.6rem + (100% - 4.6rem) * ${v/10} - ${v?2.3:4.6}rem)`;
```

For another range, change the 10 in the CSS and the script to the number of steps. Show the value beside the label, and "Not set" at zero.

## Cards and motion

- Card: `--card` background, 1px `--edge` border, `--r` corners, 1.7rem padding, `backdrop-filter:blur(var(--blur)) saturate(1.15)`. Title left, small chip right.
- Hover: the card lifts .4rem, tilts up to about 2 degrees and a warm glow follows the pointer.
- Changing view: old cards vanish, the background shows alone for about 170ms, then new cards rise 10px and fade in 60ms apart.
- Numbers count up from zero in one second. Bars, rings and lines draw in the same second.
- Charts are inline SVG with a tooltip that follows the pointer.
- Turn all of it off under `prefers-reduced-motion`.

## The assistant

Keep the same one in every project that has user data:

- One rounded input with a round accent arrow button. Placeholder: "Save a note, or ask a question?"
- Text that ends in a question mark is answered. Anything else is saved as a note.
- Answers are one to three plain sentences, built only from what the user has entered. If the data is missing, it says so and says what to log.
- The standard version works by set rules, not live AI. Never describe it as live AI. If he asks for real AI, that is Jarvis, his planned assistant with a British male voice. Never put an API key in page code.
- On health questions, tell the user to stop and get help for sharp pain, chest pain or fainting.

## Data

- Start at zero. No invented numbers in a working product. Every empty card says what fills it and has a link to add it.
- Save as the user goes. Offer backup, restore and reset.
- Escape everything a user types before it goes on the page.

## Finish

1. Check it empty and filled, on desktop, on a laptop-height screen and at 390px wide, with no console errors.
2. Push it to GitHub under `ceilimtreacy09-code`, in its own repo. Make a new repo private unless he says public. For an existing project, push to its current repo and leave its visibility alone.
3. Add a short README: what it is, how to open it, where to change things.
4. Tell him what is real, what is an estimate and what is not built yet.