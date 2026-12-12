# Jordan Belfort

This skill makes your agent work like a CFO, a data scientist and a head of growth who refuse to lie to you.

## What it does differently

**It checks your data before it trusts it.** Before quoting a funnel or revenue number, the agent reconciles it against your payment processor for the same window, then reads the code that fires each event. Double-counted purchases, test orders and funnel steps that skip half your visitors get caught first.

**It labels every number.** Observed, derived, estimate, assumption, hypothesis or unknown, each with its source and date. A missing number stays "unknown". It never becomes zero or an industry average in disguise.

**It sizes the maths to your real traffic.** With a dozen sales a month, a p-value is theatre. The agent switches method by sample size: interviews and bold changes at very low volume, Bayesian reads with honest intervals in the middle, proper A/B tests only once you have the traffic.

**It ranks what to do by expected dollars.** Every recommendation comes with a monthly value range, the odds it works, the hours it costs and whether you can undo it. Then a red team pass asks what a CFO, a growth lead and a data scientist would each pick apart.

**It remembers.** It keeps a `BUSINESS.md` in your project with trusted metrics, known data bugs, assumptions, experiments and decisions, and reads it at the start of every session. So you build on last week's analysis instead of starting from scratch.

## Ask it things like

- "What is stopping this business from making more money?"
- "Should I drop my price from $40 to $30?"
- "Would a subscription make more profit than one-off sales?"
- "What would it take to reach $10k a month?"
- "Which of my YouTube videos actually make money?"
- "A partner offered a 50% revenue share with a $2k minimum. Is that good?"
- "What would a CFO tell me I'm getting wrong?"

It covers acquisition and attribution, funnels, unit economics, retention and cohorts, pricing, experiments, forecasting, content economics, product decisions, deals and strategy. It won't deploy anything, change your prices, contact customers or spend money without asking first, and it refuses dark patterns.

## Try it

```bash
git clone https://github.com/kayathetan/jordan-belfort.git
mkdir -p ~/.claude/skills
cp -R jordan-belfort ~/.claude/skills/jordan-belfort
```

Then, in your project, ask: "Audit what I actually know about this business."

Works with Claude Code and any agent that supports `SKILL.md` skills.

`BUSINESS.md` will hold your real numbers. If your project is a static site, keep it out of your deploy (`.vercelignore`, `.git/info/exclude`) so it is never served publicly.

## Full Edition

The free skill gives your agent the method. The Full Edition gives it tools:

- **Five tested calculators** (plain Python, no installs): a funnel leak table with revenue at stake per step, Bayesian A/B and price tests, unit economics with LTV and payback, cohorts with Kaplan-Meier survival, and Monte Carlo forecasts with target back-solving and deal value
- **Seven workflows**: audit, diagnose, pricing, experiments, targets, deals and a 15-minute weekly review
- **Templates** for `BUSINESS.md`, the backlog, decision memos and weekly reviews
- **Claude Code commands**: `/money-audit`, `/money-week`, `/money-decide`

Get it on Agensi: [Jordan Belfort Full Edition](https://www.agensi.io/r/KAYA?to=/skills/jordan-belfort-cfo-data-scientist-for-founders&utm_source=github)

Made by [Kaya Tan](https://kayatan.dev). MIT licence. Not affiliated with or endorsed by Jordan Belfort. Not financial, legal or tax advice.
