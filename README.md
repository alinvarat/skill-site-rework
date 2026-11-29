# site-rework

Change, extend or fix an existing multi-page website, web demo or back-office demo so every page stays consistent with what the site promises and looks finished on desktop and mobile.

This is an agent skill: `SKILL.md` tells an AI coding agent such as Claude Code when to use it and which steps to follow. `scripts/site-audit.mjs` audits every page at desktop and mobile widths (needs Node and Chrome; installs puppeteer-core into ~/.cache on first run). `scripts/promises.py` lists each page's headings, labels and items.

## Install

```bash
git clone https://github.com/alinvarat/skill-site-rework.git ~/.claude/skills/site-rework
```

Part of the [agent-skills](https://github.com/alinvarat/agent-skills) collection.
