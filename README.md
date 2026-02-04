# GitWit

AI-powered git commit messages, PR descriptions, and changelogs using **free** AI APIs.

## Features

- Generate conventional commit messages from staged changes
- Generate PR titles and descriptions from branch diffs
- Uses free AI APIs: Groq (Llama 3.3), Google Gemini, or local Ollama
- Simple CLI interface
- Interactive review: accept, edit, regenerate, or cancel

## Installation

```bash
pip install gitwit
```

## Quick Start

```bash
# Configure your API key (one-time setup)
gitwit config set provider groq
gitwit config set api-key YOUR_GROQ_API_KEY

# Stage your changes and generate a commit message
git add .
gitwit commit

# Or stage and commit in one step
gitwit commit --all
```

## Supported Providers

| Provider | Free Tier | Model |
|----------|-----------|-------|
| **Groq** | 30 req/min | llama-3.3-70b-versatile |
| **Gemini** | 1,500 req/day | gemini-1.5-flash |
| **Ollama** | Unlimited (local) | llama3.2 |

## Configuration

Config is stored in `~/.gitwit/config.toml`.

```bash
# Set provider
gitwit config set provider groq

# Set API key
gitwit config set api-key YOUR_API_KEY

# Set model (optional)
gitwit config set model llama-3.3-70b-versatile

# View current config
gitwit config show
```

## Usage

### Generate Commit Message

```bash
# From staged changes
git add src/
gitwit commit

# Stage all changes and commit
gitwit commit --all
gitwit commit -a

# Accept without confirmation
gitwit commit --yes
gitwit commit -y
```

### Generate PR Description

```bash
# Generate PR description comparing current branch to main/master
gitwit pr

# Specify base branch
gitwit pr --base develop

# Preview without clipboard copy
gitwit pr --dry-run
```

The PR command will:
1. Detect your current branch and compare it to main/master
2. Analyze the diff and generate a title + description
3. Offer to copy to clipboard, regenerate, or quit

## License

MIT
