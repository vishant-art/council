# council

Five advisors give short views on a decision question, then one verdict and one next step.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/council ~/.claude/skills/council
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

Nothing to install.

## First run

In Claude Code, ask a decision question, for example: "Council this: should I add cash on delivery to my store? We get 300 orders a month, all prepaid."

You should see five short labelled views (Skeptic, Optimist, Operator, Contrarian, Advisor), then a one-word verdict (Go, No-Go or Needs More Info) and one next step. It all fits on one screen.

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
