# Homebrew Tap

This is the Homebrew tap for `NanoNative` projects.

## Install

```bash
brew tap nanonative/tap
brew install --cask nanonative/tap/example # macOS
brew install nanonative/tap/example         # Linux
brew upgrade nanonative/tap/example
```

Casks and formulae are updated from public stable GitHub releases. Add one
`# nanonative-release: owner/repository` marker and one
`# nanonative-release-asset: name-{version}.zip` marker for each release asset.
The updater downloads each declared asset, writes its version, URL, and
SHA-256, then opens one `bot/maintenance-homebrew` pull request. It dispatches
formula CI for that exact commit; NanoNative's Monday maintenance merges it
only when that CI is green.

Architecture-specific Casks retain Homebrew's normal `arch` and dual
`sha256 arm:` / `intel:` stanza. Markers name their ARM64 and x64 release
assets, and the updater maps those names to the matching checksum.

The updater uses this repository's `GITHUB_TOKEN`; it needs no bot token. See
[automation ownership](https://github.com/NanoNative/NanoNative/blob/main/AUTOMATION.md).
