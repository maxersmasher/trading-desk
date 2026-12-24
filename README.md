# 📈 The Trading Desk

**You have ₹10 lakh, three monitors, and a boss who is one bad call away from ringing your desk phone.**

The Trading Desk is a browser game about the one skill no textbook drills: reading the news and deciding what to do with a stock *before* the market tells you. Read the brief. Check the stock file. Make the call. Get promoted from Intern to Partner, or get told "My office. Now."

> ▶️ **Play it:** *(your Vercel link here)* — no sign-up, no install, works on laptop and phone.

---

## Why it's different

Most finance quizzes have one right answer and a fixed question bank. Memorise it once and you're done. The Trading Desk generates every brief on the spot.

| | |
|---|---|
| 🧠 **500,000+ unique briefs** | A test run of 4 million generated briefs produced 568,609 distinct ones, and the count was still climbing. |
| 🌍 **14 market events, plus a finance rulebook** | Wars, scams, elections and pandemics, and on top of them: earnings surprises, interest rate and rupee chains, valuation, and market overreactions. |
| 📈 **Difficulty that climbs with you** | Every brief has a difficulty from 0 to 10. Interns get clear headlines. Partners get three-step chains, raw numbers and red herrings, and have to do the maths. |
| 🪜 **Ranked and Casual** | Ranked starts everyone at Intern, keeps your rank between shifts, and demotes you if you slip. It resets every month. Casual lets you pick your level and practise freely. |
| 🏭 **32 sectors** | The same war is great news for a defence company and terrible news for an airline. Who an event hurts or helps is the whole game. |
| 🪤 **Trap cards** | Many briefs hide one detail in the stock file that can flip the textbook answer: a hedged fuel contract, a deal the regulator may block, a stock that already ran up 140%. Skim and you lose. |
| 🔀 **Two events at once** | Some briefs stack a second headline on the same sector. When they pull in opposite directions, more than one answer is defensible, just like real life. |
| 🎲 **A luck engine** | The textbook call usually wins, but not always. Sometimes you make the right call and the market punishes you anyway ("Right call, bad luck"), never twice in a row, and sometimes a bad call gets bailed out. That's the difference between a good *decision* and a good *outcome*. |
| 🏆 **A luck-free leaderboard** | Your desk P&L includes luck. The Employee of the Month board doesn't: it ranks you only on the quality of your calls, so gamblers can't buy their way to the top. |

## What it feels like

- 🏢 A cartoon office that **upgrades as you get promoted**: cubicle → window office → bookshelf and Employee of the Month frame → sunset corner office → a gold-trimmed penthouse with a night skyline.
- 💸 A cash shower when you're right. A spilled mug, a buzzing desk phone and a call from the boss when you're not.
- 📱 **"Ask Claude? (as usual)"**: a hint phone that types its answer live and roasts you harder every time you ask. By hint six it wants half your salary.
- 📰 Breaking-news banners, a coworker who walks past and judges your trades, and an office that slowly turns from day to night as your shift goes on.
- ❓ Every number in the stock file has a **?** that explains it in plain English. No jargon walls.
- 📲 A dedicated phone layout: zoom out to see your whole office, log on to zoom into the screens, and swipe between them.

## How a brief is built

```
event  →  which side the company is on  →  a fictional company in that sector
       →  maybe a trap in the stock file  →  maybe a second event on the same sector
       →  push score  →  textbook answer  →  luck roll  →  what the market actually did
```

The scenario is random. **The grading never is.** The right answer comes from a fixed rulebook of how each event pushes each sector, so the same situation always has the same textbook answer. Luck only changes your P&L, never your grade.

## Built to hold up

- Stress-tested on **200,000 generated scenarios**: zero crashes, zero broken text, every answer valid.
- The number-based answers were re-solved by a **separate checker** that reads only what the player sees: 260,000 briefs, zero mismatches.
- Played end to end by an automated browser on laptop and phone sizes, including click spam, double clock-outs, emoji names and names that try to inject code. All handled.
- One self-contained `index.html`: no framework, no build step, no tracking, no backend. Your scores stay on your device.

## Run it yourself

Download `index.html` and open it in any browser. That's it. To host it, drop it on Vercel, GitHub Pages or any static host.

## Roadmap

- [ ] Real historical cases with the company name hidden, then a reveal of what the stock actually did
- [ ] An interview mode: a fixed scenario set, no luck, and a scoring view for interviewers

---

⚠️ **Every company, country, leader and headline in this game is fictional. It's a learning game, not trading or investment advice. Real markets are messier.**

*Game design and finance rulebook by Aadish Bajaj. Built with Claude as a coding partner.*
