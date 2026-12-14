# Viva notes: ShockTest

## 1. The problem (30 seconds)
Business students learn concepts like price elasticity, cash flow and differentiation from textbooks, but never feel what happens when a real crisis hits. Small business owners in Pakistan face fuel price hikes, a falling rupee, load-shedding and tax notices all the time, and one wrong decision can close the business. ShockTest lets you practise those decisions safely, and see the consequences instantly.

## 2. What I built (1 minute)
- A business crisis simulator: pick a business, survive 8 months of real shocks.
- Every decision changes cash, profit, customer trust and team morale on a live dashboard.
- After every decision, it names and explains the business concept behind it.
- A final report: grade, leadership style, cash chart and the list of concepts you applied.
- A public website that installs like an app and works offline.

## 3. How it works (simple version)
1. Each business type starts with its own cash, revenue and costs (in lakh rupees).
2. Each choice has effects: a one-time cash change, a permanent revenue or cost change, and trust and morale points.
3. At the end of each month: profit = revenue × trust factor × morale factor − costs. So unhappy customers buy less and an unhappy team produces less.
4. The business collapses if cash goes negative, or trust or morale drops under 15.
5. Difficulty makes only the bad effects stronger.

## 4. Marking criteria
- **Complexity:** a simulation engine with four linked variables, 18 crises with 54 different outcomes, three difficulty levels, a timed pressure mode, collapse conditions, scoring, a leadership style profile and a live chart. Installable app that works offline.
- **Relevance:** the crises are real Pakistani business conditions: petrol price hikes, rupee devaluation, load-shedding, floods, tax notices, staff strikes over inflation.
- **Utility:** a learning tool for business students and new entrepreneurs. Each decision teaches a named concept from marketing, operations, finance or HR.

## 5. Demo script (3 minutes)
1. Open the site. Read the headline: "Can your business survive eight months of crises?"
2. Type a business name, pick Café, difficulty Real, pressure mode on. Start.
3. Read the first crisis out loud. Hand the laptop to sir: "Sir, you decide."
4. Show the impact chips and the business concept box.
5. Play two or three more months quickly (keys A, B, C also work).
6. Show the final report: grade, leadership style and concepts.
7. Open the link on your phone to show it installs as an app.

## 6. Likely questions
- **Are the numbers real?** The crises are realistic and based on real Pakistani conditions. The amounts are a simplified model, so it is a learning simulator, not a forecast.
- **Why no AI?** I chose a fixed engine so the results are explainable and the demo cannot fail without internet or an API key. Future version: AI-generated crises from today's news.
- **Why does trust affect profit?** Low trust means fewer customers buy. The formula turns trust into a sales multiplier, from 0.5 at zero trust to 1.0 at full trust.
- **What would you add next?** AI crises from live news, a class leaderboard, multiplayer where students compete in the same market, and more business types.
- **What did you do and what did Claude do?** I chose the idea, decided the business types, crises and concepts, tested the game and checked the results. Claude Code wrote the code.
