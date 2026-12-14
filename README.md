# homebrew-tap

Homebrew tap for [danjdewhurst](https://github.com/danjdewhurst) projects.

## Install [Jot CLI](https://github.com/danjdewhurst/jot-cli)

```bash
brew install --formula danjdewhurst/tap/jot-cli
```

Use `jot-cli` or `j`. Homebrew Core's `jot` is a separate project.

### Upgrade from this tap's old `jot` formula

If you installed `danjdewhurst/tap/jot` 0.1.0, run `brew update` first.

The separate 0.5.0 cask now has the name `danjdewhurst/tap/jot-cli-legacy`. The cask and current formula both provide `jot-cli` and `j`. If you installed both the old formula and the cask, check `brew list --cask --full-name` and remove the cask before you upgrade the formula.

```bash
# Only if the legacy cask is installed and you want to switch to the formula
brew uninstall --cask danjdewhurst/tap/jot-cli-legacy
```

Upgrade the old formula and check the new command.

```bash
brew upgrade --formula danjdewhurst/tap/jot-cli
jot-cli version
```

If you already upgraded and the cask blocked the links, uninstall the cask as above, then run `brew link --formula danjdewhurst/tap/jot-cli`.

Homebrew can retain `jot` as a compatibility link after migration. This can block a later install of `homebrew/core/jot`.
