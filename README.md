# mydbv plugin for AI coding agents

An AI coding agent skill for the `mydbv` CLI of MyDbv, the macOS app that designs MySQL, MariaDB and PostgreSQL schemas as diagrams. A model is one JSON file (`.mydbv`) that a team edits together with Git.

With it your agent can read and check a model, change tables, columns, keys, relations (FKs and Virtual FKs), comments, groups, colors and layouts, make DDL, import from a database or from DDL files and migrations, write the migration script that makes a database like the model, resolve Git merge conflicts in model files, compare two versions, and show its changes in the open MyDbv app.

The agent only reads databases (their catalogs). It never changes a database or runs SQL (a migration script is text for you to review and run), and it never handles database passwords: connections go through MyConfig or the app's Keychain.

## Install

### Claude Code

```bash
# Add the marketplace (first time only)
claude plugin marketplace add my-dbv/mydbv-plugin

# Install the plugin
claude plugin install mydbv@mydbv
```

For local development:

```bash
git clone https://github.com/my-dbv/mydbv-plugin.git
claude --plugin-dir ./mydbv-plugin
```

### OpenAI Codex CLI

```bash
codex plugin marketplace add my-dbv/mydbv-plugin
codex plugin install mydbv
```

### Google Antigravity CLI

```bash
agy plugin install https://github.com/my-dbv/mydbv-plugin
```

## Requirements

Installing MyDbv with Homebrew also links the `mydbv` CLI that comes inside the app.

```bash
brew tap my-dbv/mydbv
brew trust --tap my-dbv/mydbv
brew install --cask mydbv
mydbv schema > /dev/null && echo ok
```

If you installed from the DMG, link the CLI into `~/.local/bin` with MyDbv > Install Command Line Tool… in the app.

## What's included

| Agent | File | Scope |
|---|---|---|
| Claude Code | `skills/mydbv/SKILL.md` | `/mydbv` skill: triggers on requests about `.mydbv` models, DDL, imports, merge conflicts and the MyDbv app |
| Codex CLI | `skills/mydbv/SKILL.md` | `@mydbv` skill |
| Antigravity CLI | `skills/mydbv/SKILL.md` | Plugin skill |

## Update

```bash
claude plugin update mydbv        # Claude Code
codex plugin upgrade mydbv        # Codex CLI
agy plugin install https://github.com/my-dbv/mydbv-plugin   # Antigravity CLI
```

If Claude Code stays on an old version, or says "GitHub didn't say whether this is still the same repository", add the marketplace again. Removing it also uninstalls the plugin, so install it once more, then restart Claude Code.

```bash
claude plugin marketplace remove mydbv
claude plugin marketplace add my-dbv/mydbv-plugin
claude plugin install mydbv@mydbv
```

## Uninstall

```bash
claude plugin uninstall mydbv     # Claude Code
codex plugin uninstall mydbv      # Codex CLI
agy plugin uninstall mydbv        # Antigravity CLI
```

## Feedback

Bugs and ideas go to the [issues of my-dbv/homebrew-mydbv](https://github.com/my-dbv/homebrew-mydbv/issues), in English or 한국어.

## License

Apache 2.0. See [LICENSE](LICENSE).
