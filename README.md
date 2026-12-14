# ShockTest: Business Crisis Simulator

Run a business through eight months of real-world crises. Every month brings a new shock, such as a fuel price hike, a falling rupee, a viral one-star video, load-shedding or a staff strike. You choose how to respond. A live dashboard shows how each decision changes cash, monthly profit, customer trust and team morale, and the app explains the business concept behind it.

Part of PK Smart Tools. Free to use, installable as an app, works offline, no sign up needed.

**Live site:** https://pk-smart-tools.github.io/shocktest/

## What it does

1. **Setup:** name your business, pick a type (Café, Clothing brand, Food delivery app, Pharmacy) and a difficulty (Calm, Real, Brutal). Optional pressure mode gives 25 seconds per decision.
2. **Monthly crises:** 8 crises per game, drawn at random from 14 general crises plus one crisis specific to each business type. Each crisis has three responses.
3. **Live dashboard:** cash in bank, monthly profit, customer trust, team morale and a cash-over-time chart.
4. **Concept after every decision:** for example price elasticity, the service recovery paradox, Porter's differentiation strategy, the cash conversion cycle, efficiency wage theory and the payback period.
5. **Collapse:** the business fails if cash goes below zero, or if trust or morale falls under 15.
6. **Final report:** grade A to F, score out of 100, leadership style (Customer champion, Cost guardian, People leader or Bold strategist), the cash journey chart and every concept applied. The report can be copied.

## How the simulation works

Each business type starts with its own cash, monthly revenue and monthly costs (in Pakistani rupees, lakh).

Every response changes some of these:

| Effect | Meaning |
| --- | --- |
| Cash | One-time gain or cost, sized as a share of the business's monthly revenue, so it scales to the business |
| Revenue % | Permanent change to monthly revenue |
| Costs % | Permanent change to monthly costs |
| Trust | Customer trust, 0 to 100 |
| Morale | Team morale, 0 to 100 |

At the end of each month:

```
profit = revenue × (0.5 + trust/200) × (0.9 + morale/1000) − costs
cash   = cash + profit
```

So low trust shrinks sales, and low morale shrinks output. Difficulty multiplies only the negative effects (Calm 0.75, Real 1, Brutal 1.4).

**Final score** = cash kept (up to 40 points) + 0.3 × trust + 0.3 × morale, capped at 30 if the business collapsed.

## Tech

- HTML, CSS and JavaScript, in one page with no server and no API key, so it cannot fail during a demo.
- Installable as an app on phone and laptop (web app manifest and service worker), and it works offline.
- Hosted free on GitHub Pages.

## Run it on your computer

Open `index.html` in any browser.

## Files

| File | Purpose |
| --- | --- |
| index.html | All screens, design and the simulation engine |
| manifest.webmanifest | App name, colours and icons for installing |
| sw.js | Saves the app on the device so it works offline |
| icon.svg, icon-192.png, icon-512.png | App icons |
| VIVA.md | Viva notes and demo script |
| MISTAKES.md | What went wrong while building, and how it was fixed |
| TESTING.md | Verification and reliability test results (700 automated games) |
