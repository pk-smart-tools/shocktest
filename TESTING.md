# Verification and reliability testing

Tested on 14 December 2026, on the live site (https://pk-smart-tools.github.io/shocktest/) and on a local copy of the fixed version.

## 1. Automated stress test: 700 full games

A test script played the game through the real buttons on the page, exactly as a user would: it picked a business, a difficulty and an answer every month until the game ended. It used five kinds of player: always A, always B, always C, random, and "people first".

| Check | Result |
| --- | --- |
| Games played to the end | 700 (300 on the live site, 400 after the fix) |
| Script errors or crashes | 0 |
| Cash or profit showing "NaN" or blank | 0 |
| Trust or morale outside 0 to 100 | 0 |
| A game lasting more than 8 months | 0 |
| The same crisis twice in one game | 0 |
| A crisis without exactly 3 options | 0 |
| A decision without a business concept shown | 0 |
| Different crises that appeared | All 18 |
| Each business type got its own special crisis | Yes, in every game that reached it |
| Final report lists one concept per month played | Yes, in every game |

## 2. Survival rate by difficulty (400 games, fixed version)

| Business | Calm | Real | Brutal |
| --- | --- | --- | --- |
| Café | 34 of 34 | 29 of 33 | 10 of 33 |
| Clothing brand | 33 of 34 | 24 of 33 | 14 of 33 |
| Food delivery app | 34 of 34 | 22 of 33 | 10 of 33 |
| Pharmacy | 31 of 34 | 25 of 33 | 14 of 33 |

The difficulty levels work as intended: Calm is forgiving, Real is a real challenge, Brutal fails most players who do not think. These numbers come from players making fixed or random choices; a thinking player does better.

Of the 120 collapses, 119 were from running out of cash and 1 from losing customer trust.

## 3. Leadership style (bug found and fixed)

**Bug found:** in the first 300 games, "People leader" never appeared, not even once. Only 4 of the 18 crises have a "people" option, so the other styles always had more votes.

**Fix:** the style is now based on how often you chose an approach *when it was offered*, not on the raw count.

**Result after the fix (400 games):** all four styles appear. A player who always picks the people option when there is one gets "People leader" in 66 of 72 games.

## 4. Manual checks

| Check | Result |
| --- | --- |
| Pressure mode: timer bar shows | Pass |
| Pressure mode: after 25 seconds without a choice, "You froze" is applied with the concept "Decision paralysis" | Pass |
| Keyboard keys A, B and C choose an option | Pass |
| Phone screen (375 px wide): nothing spills off the screen | Pass |
| All files load from GitHub Pages (page, manifest, app helper, three icons) | Pass, all returned 200 OK |
| Copy report button | Works in normal browsers; shows a message if the browser blocks copying |

## 5. What the site connects to

| Connection | Why |
| --- | --- |
| GitHub Pages (pk-smart-tools.github.io) | Hosts the website for free |
| Google Fonts | The Red Hat Display and Red Hat Text lettering |

That is all. There is no server, no database, no AI service, no login and no tracking. The whole simulation runs inside the visitor's own browser, so it cannot go down during a demo, and no personal data leaves the device. After the first visit, the app helper (service worker) saves the files so it also opens offline.

## 6. Known limits

- The amounts are a simplified teaching model, not real company data.
- Installing as an app could not be tested inside the Claude browser pane (it blocks this for every site). Test it in Chrome on a phone: menu, then "Add to Home screen".
