# PostIT Reddit Skill

> Reddit done right. Community first, traffic second. Every post safety-checked before it goes anywhere near a subreddit.

The most careful skill in the PostIT ecosystem. Reddit drives massive organic traffic — but permanently bans accounts that treat it like a broadcast channel. This skill enforces every Reddit best practice automatically so you build real presence without ever getting banned.

**Community first. Safety Score on everything. Zero auto-posting.**

---

## What Makes This Different

Every other Reddit tool encourages you to post more. This one tells you when **not** to post.

| Other Reddit tools | PostIT Reddit |
|-------------------|---------------|
| Generate and post | Safety Score before anything |
| Ignore subreddit rules | Web-searches rules every time |
| No karma tracking | Account health monitored throughout |
| Encourage high volume | Enforces 10:1 comment-to-post ratio |
| Auto-schedule posts | Human review always required |
| Ignore ban risk | 🔴 Stop signal when ban risk detected |

---

## The Reddit Safety Score

Every piece of content gets scored before generation:

```
🟢 SAFE TO POST    — all checks passed
🟡 PROCEED WITH CAUTION — one risk factor, explained clearly
🔴 DO NOT POST     — high ban risk, specific reason given
```

The skill **refuses to generate content** for 🔴 situations. No exceptions.

---

## What It Does

- **Text Posts** — Story / lesson / case study / discussion formats, community-native, zero promotional language
- **Strategic Comments** — Value-first replies that build trust and karma organically
- **AMA Preparation** — Full strategy for Reddit's highest-trust format
- **Weekly Calendar** — Safe contribution schedule with ratio enforcement
- **Karma Tracker** — Account health monitoring, unlocks features as you grow
- **Subreddit Rule Research** — Web-searches current rules before every post

---

## The 10:1 Rule (Enforced Automatically)

10 genuine community contributions before 1 mention of your own work. The skill tracks this per subreddit and warns you before you breach it.

---

## Account Requirements

| Karma | Account Age | Mode |
|-------|-------------|------|
| < 100 | < 3 months | Comments only (posts get auto-removed) |
| 100-500 | 3-6 months | Posts with caution |
| 500+ | 6+ months | Full access |

The skill detects your level during onboarding and adjusts automatically.

---

## Requirements

- [Claude Code](https://claude.ai/code) installed
- [Postiz](https://postiz.com) account with Reddit connected (free tier works)
- [Groq](https://console.groq.com) API key (free)
- A Reddit account (any age — skill adjusts to your level)

---

## Install

```bash
/skill install github:tonlover247-pixel/postit-reddit
```

Then say:
```
"I want to build presence in r/entrepreneur"
```

The skill checks your account health, researches subreddit rules, and tells you exactly what to do first.

---

## Usage

```
"Post in r/[subreddit] about [topic]"
"Comment on [topic] in r/[subreddit]"
"Prep an AMA for r/[subreddit]"
"Plan my Reddit week"
"How am I doing on Reddit?"
"My karma is now [number]"
```

---

## What The Skill Will Never Do

- Auto-post without your manual copy-paste confirmation
- Generate content for a 🔴 Safety Score situation
- Put links in post bodies
- Bypass subreddit rules even if you ask it to
- Let you post twice in the same subreddit within 7 days
- Skip the Safety Engine for any reason

---

## Privacy & Security

- API keys stored locally in `config/config.json` (gitignored)
- Contribution log stored locally — never sent to any server
- Never commit your `config/` folder

---

## Part of the PostIT Skill Ecosystem

| Skill | Platform | Status |
|-------|----------|--------|
| [postit-tiktok](https://github.com/tonlover247-pixel/postit-tiktok) | TikTok | ✅ Live |
| [postit-x](https://github.com/tonlover247-pixel/postit-x) | X / Twitter | ✅ Live |
| [postit-linkedin](https://github.com/tonlover247-pixel/postit-linkedin) | LinkedIn | ✅ Live |
| [postit-repurpose](https://github.com/tonlover247-pixel/postit-repurpose) | All platforms | ✅ Live |
| [postit-instagram](https://github.com/tonlover247-pixel/postit-instagram) | Instagram | ✅ Live |
| [postit-threads](https://github.com/tonlover247-pixel/postit-threads) | Threads | ✅ Live |
| [postit-youtube](https://github.com/tonlover247-pixel/postit-youtube) | YouTube | ✅ Live |
| postit-reddit | Reddit | ✅ Live |

---

## License

MIT-0 — do whatever you want with it.

---

Built with Claude Code. Part of the [PostIT](https://github.com/tonlover247-pixel) project ecosystem.
