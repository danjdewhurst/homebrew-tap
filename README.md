# homebrew-tap

Homebrew tap for [danjdewhurst](https://github.com/danjdewhurst) projects.

## Install [Jot CLI](https://github.com/danjdewhurst/jot-cli)

```bash
brew install --formula danjdewhurst/tap/jot-cli
```

Use `jot-cli` or `j`. Homebrew Core's `jot` is a separate project.

### Upgrade from this tap's old `jot` formula

If you installed `danjdewhurst/tap/jot` 0.1.0, update the tap and upgrade the formula before you switch commands.

```bash
brew update
brew upgrade --formula danjdewhurst/tap/jot-cli
```

Homebrew can retain `jot` as a compatibility link after migration. This can block a later install of `homebrew/core/jot`.

The separate 0.5.0 cask now has the name `danjdewhurst/tap/jot-cli-legacy`. It still provides `jot-cli` and `j`.
