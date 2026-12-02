# Life Wrapped

**Your year as tap-through story cards, like a year-end music recap but for your life. Claude interviews you, checks every fact with you, and builds one page you can keep or share.**

## How it works
1. Claude asks about 10 short questions about your year (skip any you like).
2. It plans 10 to 14 cards and shows you the list first.
3. It checks every number with you and works out the maths in code.
4. It builds one HTML page from [`template.html`](skills/life-wrapped/template.html): tap right to go forward, left to go back.

It only uses facts you give it. It leaves out other people's names, salaries and revenue unless you say otherwise.

## Install

Claude Code:
```
/plugin marketplace add Shash-Builds/shash.builds
/plugin install life-wrapped@shashbuilds
```
Then say "make my Life Wrapped".

claude.ai: upload `life-wrapped-skill.zip` from the latest GitHub Release as a skill, or attach [`SKILL.md`](skills/life-wrapped/SKILL.md) and [`template.html`](skills/life-wrapped/template.html) to a chat and say "make my Life Wrapped".

The template ships with sample data for a made-up person, Alex Sample.

MIT licensed. Made by [shash.builds](https://github.com/Shash-Builds/shash.builds).
