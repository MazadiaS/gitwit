# GitWit Launch Plan

## Pitches

### One-liner (Twitter/X)
```
Just shipped GitWit — AI commit messages using free APIs (Groq/Gemini). No subscription, no OpenAI key needed. `pip install gitwit` and done.
```

### Short Pitch (Reddit Title)
```
I built a free, open-source tool that generates git commit messages with AI — no paid API required
```

### Medium Pitch (Hacker News "Show HN")
```
Show HN: GitWit – AI commit messages using free APIs (Groq, Gemini, Ollama)

I got tired of paying for AI commit message tools or needing an OpenAI key, so I built GitWit.

It uses free AI APIs:
- Groq: 30 requests/min free (fastest)
- Gemini: 1,500 requests/day free
- Ollama: Unlimited (runs locally)

Features:
- Conventional commits (feat, fix, docs, etc.)
- PR descriptions from branch diffs
- Interactive: accept, edit, regenerate, or cancel

Quick start:
  pip install gitwit
  gitwit config init
  gitwit commit

GitHub: https://github.com/MazadiaS/gitwit

Feedback welcome!
```

### Full Pitch (Product Hunt)

**Tagline:** AI commit messages that don't cost a dime

**Description:**
GitWit generates meaningful git commit messages using AI — completely free.

While other tools require OpenAI subscriptions or paid API keys, GitWit uses free-tier AI providers:

🚀 **Groq** - 30 requests/minute, fastest inference
🌟 **Gemini** - 1,500 requests/day
🏠 **Ollama** - Unlimited, runs locally

**Features:**
- Conventional commit format (feat, fix, docs, refactor...)
- PR title + description generation
- Interactive workflow: accept, edit, regenerate, or cancel
- Works offline with Ollama

**Get started in 60 seconds:**
```
pip install gitwit
gitwit config init
gitwit commit
```

Stop context-switching to write commit messages. Let AI do it.

---

## Target Subreddits

### High Priority
| Subreddit | Members | Strategy |
|-----------|---------|----------|
| r/programming | 6M+ | Share as useful tool, not promo |
| r/Python | 1.2M+ | Python CLI tool angle |
| r/git | 100k+ | Directly relevant |
| r/commandline | 300k+ | CLI enthusiasts |
| r/opensource | 200k+ | Free/open source angle |

### Medium Priority
| Subreddit | Members | Strategy |
|-----------|---------|----------|
| r/webdev | 2M+ | Developer productivity |
| r/devops | 300k+ | Workflow automation |
| r/learnprogramming | 3M+ | Beginner-friendly tool |
| r/SideProject | 100k+ | Show what you built |
| r/coolgithubprojects | 50k+ | GitHub projects |

### Niche (High Engagement)
| Subreddit | Members | Strategy |
|-----------|---------|----------|
| r/LocalLLaMA | 100k+ | Ollama support angle |
| r/selfhosted | 300k+ | Local/privacy angle |

---

## Best Times to Post

### Reddit
- **Best:** Tuesday-Thursday, 9-11am EST
- **Good:** Monday, Wednesday 2-4pm EST
- **Avoid:** Weekends, Friday afternoon

### Hacker News
- **Best:** Tuesday-Thursday, 8-10am EST
- **Good:** Monday 9am EST
- **Avoid:** Weekends

### Twitter/X
- **Best:** Tuesday-Thursday, 9am-12pm EST
- **Good:** Lunch time any weekday
- **Avoid:** Late night, weekends

### Product Hunt
- **Best:** Tuesday-Thursday
- **Launch:** 12:01am PST (midnight)
- **Prep:** Schedule hunter/makers in advance

---

## Launch Checklist

### Before Launch
- [ ] README has demo output at top
- [ ] All badges working (PyPI, license, Python version)
- [ ] pip install gitwit works
- [ ] gitwit --help looks good
- [ ] GitHub repo has description + topics

### Launch Day
- [ ] Post to Hacker News (Show HN)
- [ ] Post to r/Python
- [ ] Post to r/commandline
- [ ] Tweet with demo GIF/output
- [ ] Reply to comments quickly (first 2 hours critical)

### Post-Launch
- [ ] Monitor GitHub issues
- [ ] Thank early adopters
- [ ] Fix any reported bugs immediately
- [ ] Post update if you hit milestones (100 stars, etc.)

---

## Response Templates

### For "Why not just use X?"
```
Good question! GitWit is specifically designed to:
1. Use only free APIs (no OpenAI key needed)
2. Support local models via Ollama for privacy
3. Be a simple CLI without IDE lock-in

If X works for you, that's great! GitWit is just another option for those who want free + simple.
```

### For "How is this different from aicommits?"
```
Main differences:
- GitWit uses free APIs (Groq, Gemini) — aicommits requires OpenAI
- GitWit has PR description generation
- GitWit supports Ollama for fully local/private use
- Both generate conventional commits, so pick what works for your setup!
```

### For "Does this send my code to the cloud?"
```
By default, yes — the diff is sent to Groq or Gemini to generate the message.

If that's a concern, use Ollama mode:
  gitwit config set provider ollama

Then everything runs locally on your machine. No data leaves your computer.
```
