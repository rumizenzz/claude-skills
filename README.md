# Claude Skills

Custom skills for [Claude Code](https://claude.com/claude-code) by [@rumizenzz](https://github.com/rumizenzz).

Each skill is a self-contained markdown file that gives Claude new capabilities. Just drop the file into your `~/.claude/skills/` folder and Claude picks it up automatically.

## Available Skills

### 🎨 brand-assets
Generate professional brand assets (OG images, Partnerize banners, profile icons) using Puppeteer + Google Fonts. Downloads official logos from any domain. Safe image handling to avoid conversation crashes.

**Install:**
```bash
# macOS / Linux
curl -sL https://raw.githubusercontent.com/rumizenzz/claude-skills/main/brand-assets/SKILL.md -o ~/.claude/skills/brand-assets.md

# Windows (PowerShell)
Invoke-WebRequest https://raw.githubusercontent.com/rumizenzz/claude-skills/main/brand-assets/SKILL.md -OutFile $env:USERPROFILE\.claude\skills\brand-assets.md
```

## Author

Built by [Rumi Zappalorti](https://zenzadaegroup.com) — AI-Assisted Full-Stack Developer.

- Portfolio: [zenzadaegroup.com](https://zenzadaegroup.com)
- GitHub: [@rumizenzz](https://github.com/rumizenzz)
- Email: hello@zenzadaegroup.com
