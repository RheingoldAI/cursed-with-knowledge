# Cursed With Knowledge 🟣

> An automated AI newsletter pipeline built on Claude, Substack MCP, and Claude Cowork.

**Live newsletter:** [rheezybuilds.substack.com](https://rheezybuilds.substack.com)
**By:** [@RheezyBuilds](https://twitter.com/RheezyBuilds)

---

## What This Is

"Cursed With Knowledge" is a weekly AI news recap newsletter — 5-minute read, Thanos/Avengers theme, published every Monday. This repo contains the full automation stack that generates, formats, and drafts it to Substack automatically.

Every Monday at 9 AM EST, Claude:
1. Searches the web for the week's top AI news
2. Generates the newsletter in Jake's personal writing voice
3. Creates a Substack draft automatically via MCP
4. Jake reviews and hits publish

Zero writing. Zero copy-pasting. One click to publish.

---

## Repo Structure

```
cursed-with-knowledge/
├── README.md                        ← you are here
├── prompt/
│   └── newsletter-prompt.md         ← the full system prompt that generates the newsletter
├── voice/
│   └── jake-rheezy-voice/
│       └── SKILL.md                 ← personal writing style skill for Claude
├── automation/
│   └── claude-desktop-config.md     ← how to configure Claude Desktop + Substack MCP
└── example/
    └── week-of-march-2-2026.md      ← example generated newsletter issue
```

---

## How It Works

### 1. The Prompt (`prompt/newsletter-prompt.md`)
The system prompt that tells Claude exactly how to generate the newsletter — structure, sourcing rules, the no-duplication rule between Buzzworthy Topics and Quick X Hits, styling, and automation notes.

### 2. The Voice Skill (`voice/jake-rheezy-voice/SKILL.md`)
A Claude skill file that encodes a personal writing style. Drop this into your Claude skills folder and Claude will write in your voice instead of generic AI-speak. Built using the [voice-skill-generator](https://github.com/RheingoldAI/voice-skill-generator) framework.

### 3. Substack MCP (`automation/claude-desktop-config.md`)
Claude Desktop connects to Substack via the `substack-mcp` package and creates drafts directly in your publication. No copy-pasting, no manual formatting.

### 4. Claude Cowork (coming soon)
Scheduled task that runs the whole pipeline every Monday at 9 AM EST automatically.

---

## Quick Start

### Prerequisites
- [Claude Desktop](https://claude.ai/download)
- Node.js installed
- A Substack publication

### Step 1: Clone this repo
```bash
git clone https://github.com/RheingoldAI/cursed-with-knowledge.git
cd cursed-with-knowledge
```

### Step 2: Configure Substack MCP
Follow the guide in `automation/claude-desktop-config.md` to wire up your Substack credentials.

### Step 3: Install the voice skill
Copy `voice/jake-rheezy-voice/SKILL.md` into your Claude skills folder, or swap in your own voice skill (see [voice-skill-generator](https://github.com/RheingoldAI/voice-skill-generator)).

### Step 4: Run it
Open Claude Desktop and paste the contents of `prompt/newsletter-prompt.md`. Claude will search the web, generate the newsletter, and create a Substack draft.

---

## Customizing for Your Newsletter

This stack is fully remixable:

- **Change the voice:** Swap `voice/jake-rheezy-voice/SKILL.md` with your own skill file generated via [voice-skill-generator](https://github.com/RheingoldAI/voice-skill-generator)
- **Change the topic:** Edit the sourcing rules in `prompt/newsletter-prompt.md` to cover any niche
- **Change the structure:** The prompt template is modular — add or remove sections freely
- **Change the publication:** Update your Substack credentials in Claude Desktop config

---

## Related Projects

- [voice-skill-generator](https://github.com/RheingoldAI/voice-skill-generator) — build a Claude skill from your own writing samples
- [substack-mcp](https://github.com/marcomoauro/substack-mcp) — the MCP server that powers Substack automation

---

## License

MIT — fork it, remix it, build your own.
