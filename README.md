# homebrew-brewfile

A curated list of [Homebrew](https://brew.sh) software to install via [strap](https://github.com/MikeMcQuaid/strap).

## Development

### Requirements

- [Homebrew](https://brew.sh)

### Setup

Run the setup script to install dependencies and activate git hooks:

```sh
bin/setup
```

This installs [lefthook](https://github.com/evilmartians/lefthook) and registers a pre-commit hook that lints the `Brewfile` before each commit.

### Linting

To run the linter manually:

```sh
bin/lint
```

The linter checks for:

- Duplicate `brew`, `cask`, `tap`, and `mas` entries
- Lines it cannot read
- Entries out of alphabetical order, for each type in each section
- Packages from other taps with no matching `tap` line
- `mas` entries with no numeric `id`
- Deprecated taps (`homebrew/cask-drivers`, `homebrew/cask-fonts`, `homebrew/cask-versions`)

### Checking packages

To check that packages still exist in Homebrew:

```sh
bin/check-packages
```

This needs `curl`, `jq` and a network connection. It fails if a package is missing, disabled, or listed as the wrong type. It warns if a package is deprecated or has a new name.

It skips `mas` entries and packages from other taps.

### Continuous integration

The lint script runs automatically on every push and pull request via GitHub Actions.

The package check runs every Monday, and on pull requests that change the `Brewfile` or the check itself.
