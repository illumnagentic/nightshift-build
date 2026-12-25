# Dev kit setup after cloning

The rules, agents, skills and hooks come from the `devkit` Claude Code plugin, not from
this folder. Install it once per machine, then restart Claude Code. You need access to the
private `zsolt-wvdrppr/claude-governor` repository.

```bash
claude plugin marketplace add zsolt-wvdrppr/claude-governor
claude plugin install devkit@claude-governor --scope user
```

At the start of each session the plugin installs or repairs the git pre-commit guard. By
default the guard only blocks commits made inside a Claude Code session that bypass the
plugin's `safe-commit.sh`. Your own commits pass through.

This folder keeps what belongs to the repo: `kit-config.md` (settings for the plugin),
`progress/`, `template-feedback.md` and the Mubit skills.
