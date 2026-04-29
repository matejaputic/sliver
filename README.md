# sliver /'slɪvər/

> A git repository slice manager using sparse-checkout.

Let's say you need *just* the docs from a few repos. Cloning each one for a couple of directories ends up pulling in way more files than you need. `git sparse-checkout` solves this, but setting it up manually for multiple repos with different paths is annoying. Sliver makes it easy.

Sliver reads a `.sliver.toml` config and syncs only the files you ask for. It uses `--filter=blob:none` so you don't download the whole repo, then configures sparse-checkout with your include patterns.

## Installation

Download the script and make it executable.

```console
$ curl -fsSL https://raw.githubusercontent.com/jorgebucaran/sliver/main/sliver -o ~/.local/bin/sliver
$ chmod +x ~/.local/bin/sliver
```

Requires [yq](https://github.com/mikefarah/yq)

## Quickstart

Create a `.sliver.toml` in your project. Each section is a source. GitHub shorthand, full HTTPS, SSH, and gitignore-style patterns all work.

```toml
# GitHub shorthand
[wezterm]
repo = "wezterm/wezterm"
include = ["docs", "README.md"]

# Full HTTPS URL
[internal-docs]
repo = "https://gitlab.internal.com/team/docs.git"
include = ["guides"]

# SSH URL
[private-skills]
repo = "git@github.com:myorg/agent-skills.git"
include = ["skills"]

# Gitignore-style patterns
[filtered-docs]
repo = "org/project"
include = ["docs/**/*.md", "*.rst"]
```

Then sync.

```console
$ sliver sync
$ ls wezterm/
docs  README.md
```

Or sync one library.

```console
$ sliver sync wezterm
```

Syncing without `keep` overwrites local edits. To preserve them, set `keep = "ours"` or `keep = "theirs"` in the source config. Without it, sliver does a `git pull --rebase`.

Sliver warns you about git repositories in your directory that aren't in your config. It won't remove them — do that yourself if you want.

## License

[MIT](LICENSE.md)
