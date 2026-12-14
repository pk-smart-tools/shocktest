# What went wrong while building, and how it was fixed

1. **Wrong label on gains.** After a decision that brought cash in (for example a clearance sale), the result chip said "One-time cost" even though the money was positive. Changed the label to "Cash +Rs X lakh" or "Cash −Rs X lakh" so gains and losses read correctly.

2. **Not a real app at first.** The first version was a single page that could only be opened as a file. Added an app manifest, a service worker and icons so it installs on a phone or laptop and works offline, and published it on GitHub Pages.

3. **Choosing not to depend on an AI key.** An AI version would need an API key and internet during the viva, and could fail or give different answers each time. The engine now uses fixed, explainable rules, so every result can be traced back to the formula.

4. **"People leader" could never be won.** A 300-game automated test showed this style never appeared, because only 4 of 18 crises offer a "people" option, so other styles always had more votes. The style is now based on how often you picked an approach when it was offered. After the fix, a people-first player gets "People leader" in 66 of 72 games. See TESTING.md.

5. **The game is hard on "Real".** In a full test game with the Café, every month closed with a small loss and the business finished with Rs 2.4 lakh from Rs 20 lakh (grade D). This is on purpose (every option in a crisis has a cost), but players who want an easier first game should pick "Calm".
