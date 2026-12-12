# Install Cheng Skills for Codex CLI <!-- omit from toc -->

Install skills individually or use the [Cheng Skills plugin](#install-or-update-the-codex-plugin) to manage all seven together. Avoid installing the same skill both ways.

## Table of contents <!-- omit from toc -->

- [Install or update the Codex plugin](#install-or-update-the-codex-plugin)
  - [Install the plugin](#install-the-plugin)
  - [Update the plugin](#update-the-plugin)
- [Install an individual skill](#install-an-individual-skill)
  - [`prefer-mazey`](#prefer-mazey)
  - [`prefer-layer`](#prefer-layer)
  - [`design-project-architecture`](#design-project-architecture)
  - [`pet-diary-notes`](#pet-diary-notes)
  - [`en-technical-writing`](#en-technical-writing)
  - [`zh-technical-writing`](#zh-technical-writing)
  - [`zh-restaurant-reviews`](#zh-restaurant-reviews)
- [Install all seven skills](#install-all-seven-skills)
- [Install for one project](#install-for-one-project)
- [Verify the installation](#verify-the-installation)
- [Update a skill](#update-a-skill)
- [Uninstall a skill](#uninstall-a-skill)
- [Official documentation](#official-documentation)

## Install or update the Codex plugin

The plugin installs all seven skills together. Use a Codex CLI with `codex plugin add` support, Node.js, and rsync.

### Install the plugin

Create `~/.agents/plugins/marketplace.json` and its parent directories if needed. If you already have a [personal marketplace](https://developers.openai.com/plugins/build/plugins), add only the `cheng-skills` entry to its `plugins` array. Keep existing entries and use your marketplace name in place of `personal` below.

```json
{
  "name": "personal",
  "plugins": [
    {
      "name": "cheng-skills",
      "source": { "source": "local", "path": "./plugins/cheng-skills" },
      "policy": { "installation": "AVAILABLE", "authentication": "ON_INSTALL" },
      "category": "Developer Tools"
    }
  ]
}
```

Run the following [update command](#update-the-plugin) for the first installation and each refresh.

### Update the plugin

From the root of this repository, run the block below. It replaces the plugin files under `~/plugins/cheng-skills/`, including local edits in the synced directories. It adds a unique version suffix only to the marketplace copy.

```bash
(
  set -e
  plugin="$HOME/plugins/cheng-skills"
  node -e 'if (require("./.codex-plugin/plugin.json").name !== "cheng-skills") process.exit(1)'
  mkdir -p "$plugin"
  if [ . -ef "$plugin" ]; then
    echo "Run this from a separate source checkout." >&2
    exit 1
  fi
  rsync -a --delete .codex-plugin assets skills LICENSE "$plugin/"
  node -e '
    const fs = require("node:fs");
    const file = process.argv[1];
    const manifest = require("./.codex-plugin/plugin.json");
    manifest.version += "+codex." + Date.now();
    fs.writeFileSync(file, JSON.stringify(manifest, null, 2) + "\n");
  ' "$plugin/.codex-plugin/plugin.json"
  codex plugin add cheng-skills@personal
)
```

Start a new Codex task after installation or an update so Codex loads the current plugin and skills.

## Install an individual skill

Paste one block into your terminal to install a skill in `~/.agents/skills/` for all your projects. If the skill directory already exists, the command stops. To replace it, see [Update a skill](#update-a-skill).

Alternatively, ask Codex to install a skill by URL. For example, paste this prompt into Codex instead of running the shell block for `prefer-mazey`:

```plain
$skill-installer install https://github.com/chengchuu/skills/tree/main/skills/prefer-mazey
```

The following maintenance instructions apply to the shell installations only.

### `prefer-mazey`

```bash
(
  set -e
  dest="$HOME/.agents/skills"
  tmp=$(mktemp -d)
  trap 'rm -rf -- "$tmp"' EXIT
  git clone --depth 1 --branch main https://github.com/chengchuu/skills.git "$tmp/repo"
  mkdir -p "$dest"
  stage=$(mktemp -d "$dest/.cheng-skills.XXXXXXXX")
  trap 'rm -rf -- "$tmp" "$stage"' EXIT
  cp -R "$tmp/repo/skills/prefer-mazey" "$stage/"
  mv -n "$stage/prefer-mazey" "$dest/"
  if [ -d "$stage/prefer-mazey" ]; then
    echo "Already exists: $dest/prefer-mazey" >&2
    exit 1
  fi
)
```

### `prefer-layer`

```bash
(
  set -e
  dest="$HOME/.agents/skills"
  tmp=$(mktemp -d)
  trap 'rm -rf -- "$tmp"' EXIT
  git clone --depth 1 --branch main https://github.com/chengchuu/skills.git "$tmp/repo"
  mkdir -p "$dest"
  stage=$(mktemp -d "$dest/.cheng-skills.XXXXXXXX")
  trap 'rm -rf -- "$tmp" "$stage"' EXIT
  cp -R "$tmp/repo/skills/prefer-layer" "$stage/"
  mv -n "$stage/prefer-layer" "$dest/"
  if [ -d "$stage/prefer-layer" ]; then
    echo "Already exists: $dest/prefer-layer" >&2
    exit 1
  fi
)
```

### `design-project-architecture`

```bash
(
  set -e
  dest="$HOME/.agents/skills"
  tmp=$(mktemp -d)
  trap 'rm -rf -- "$tmp"' EXIT
  git clone --depth 1 --branch main https://github.com/chengchuu/skills.git "$tmp/repo"
  mkdir -p "$dest"
  stage=$(mktemp -d "$dest/.cheng-skills.XXXXXXXX")
  trap 'rm -rf -- "$tmp" "$stage"' EXIT
  cp -R "$tmp/repo/skills/design-project-architecture" "$stage/"
  mv -n "$stage/design-project-architecture" "$dest/"
  if [ -d "$stage/design-project-architecture" ]; then
    echo "Already exists: $dest/design-project-architecture" >&2
    exit 1
  fi
)
```

### `pet-diary-notes`

```bash
(
  set -e
  dest="$HOME/.agents/skills"
  tmp=$(mktemp -d)
  trap 'rm -rf -- "$tmp"' EXIT
  git clone --depth 1 --branch main https://github.com/chengchuu/skills.git "$tmp/repo"
  mkdir -p "$dest"
  stage=$(mktemp -d "$dest/.cheng-skills.XXXXXXXX")
  trap 'rm -rf -- "$tmp" "$stage"' EXIT
  cp -R "$tmp/repo/skills/pet-diary-notes" "$stage/"
  mv -n "$stage/pet-diary-notes" "$dest/"
  if [ -d "$stage/pet-diary-notes" ]; then
    echo "Already exists: $dest/pet-diary-notes" >&2
    exit 1
  fi
)
```

### `en-technical-writing`

```bash
(
  set -e
  dest="$HOME/.agents/skills"
  tmp=$(mktemp -d)
  trap 'rm -rf -- "$tmp"' EXIT
  git clone --depth 1 --branch main https://github.com/chengchuu/skills.git "$tmp/repo"
  mkdir -p "$dest"
  stage=$(mktemp -d "$dest/.cheng-skills.XXXXXXXX")
  trap 'rm -rf -- "$tmp" "$stage"' EXIT
  cp -R "$tmp/repo/skills/en-technical-writing" "$stage/"
  mv -n "$stage/en-technical-writing" "$dest/"
  if [ -d "$stage/en-technical-writing" ]; then
    echo "Already exists: $dest/en-technical-writing" >&2
    exit 1
  fi
)
```

### `zh-technical-writing`

```bash
(
  set -e
  dest="$HOME/.agents/skills"
  tmp=$(mktemp -d)
  trap 'rm -rf -- "$tmp"' EXIT
  git clone --depth 1 --branch main https://github.com/chengchuu/skills.git "$tmp/repo"
  mkdir -p "$dest"
  stage=$(mktemp -d "$dest/.cheng-skills.XXXXXXXX")
  trap 'rm -rf -- "$tmp" "$stage"' EXIT
  cp -R "$tmp/repo/skills/zh-technical-writing" "$stage/"
  mv -n "$stage/zh-technical-writing" "$dest/"
  if [ -d "$stage/zh-technical-writing" ]; then
    echo "Already exists: $dest/zh-technical-writing" >&2
    exit 1
  fi
)
```

### `zh-restaurant-reviews`

```bash
(
  set -e
  dest="$HOME/.agents/skills"
  tmp=$(mktemp -d)
  trap 'rm -rf -- "$tmp"' EXIT
  git clone --depth 1 --branch main https://github.com/chengchuu/skills.git "$tmp/repo"
  mkdir -p "$dest"
  stage=$(mktemp -d "$dest/.cheng-skills.XXXXXXXX")
  trap 'rm -rf -- "$tmp" "$stage"' EXIT
  cp -R "$tmp/repo/skills/zh-restaurant-reviews" "$stage/"
  mv -n "$stage/zh-restaurant-reviews" "$dest/"
  if [ -d "$stage/zh-restaurant-reviews" ]; then
    echo "Already exists: $dest/zh-restaurant-reviews" >&2
    exit 1
  fi
)
```

## Install all seven skills

This command skips existing paths and installs the remaining skills for your user account.

```bash
(
  set -e
  dest="$HOME/.agents/skills"
  tmp=$(mktemp -d)
  trap 'rm -rf -- "$tmp"' EXIT
  git clone --depth 1 --branch main https://github.com/chengchuu/skills.git "$tmp/repo"
  mkdir -p "$dest"
  stage=$(mktemp -d "$dest/.cheng-skills.XXXXXXXX")
  trap 'rm -rf -- "$tmp" "$stage"' EXIT
  for skill in prefer-mazey prefer-layer design-project-architecture pet-diary-notes \
    en-technical-writing zh-technical-writing zh-restaurant-reviews; do
    if [ -e "$dest/$skill" ] || [ -L "$dest/$skill" ]; then
      echo "Skipping existing path: $dest/$skill"
      continue
    fi
    cp -R "$tmp/repo/skills/$skill" "$stage/"
    mv -n "$stage/$skill" "$dest/"
  done
)
```

## Install for one project

From the project root, run this example to install `prefer-mazey` in `.agents/skills/` instead of your user directory:

```bash
(
  set -e
  dest="$PWD/.agents/skills"
  tmp=$(mktemp -d)
  trap 'rm -rf -- "$tmp"' EXIT
  git clone --depth 1 --branch main https://github.com/chengchuu/skills.git "$tmp/repo"
  mkdir -p "$dest"
  stage=$(mktemp -d "$dest/.cheng-skills.XXXXXXXX")
  trap 'rm -rf -- "$tmp" "$stage"' EXIT
  cp -R "$tmp/repo/skills/prefer-mazey" "$stage/"
  mv -n "$stage/prefer-mazey" "$dest/"
  if [ -d "$stage/prefer-mazey" ]; then
    echo "Already exists: $dest/prefer-mazey" >&2
    exit 1
  fi
)
```

For any other skill or all seven, run the corresponding block from the project root after replacing the `dest=` line with `dest="$PWD/.agents/skills"`.

## Verify the installation

Check that the installed directory contains `SKILL.md` and the same supporting files as the [source directory](../../skills/). Open a new Codex session and type `$` to find the skill by name.

## Update a skill

1. Move the installed folder out of the skills directory as described in [Uninstall a skill](#uninstall-a-skill).
2. Run the installation block for the same skill and scope. Copying into a fresh directory avoids leaving obsolete files behind.
3. Verify the new copy. If installation fails, move any incomplete copy aside and restore the backup.

## Uninstall a skill

Move only the folder for the skill you want to remove to a backup location outside the skills directory. For example, to uninstall the user copy of `prefer-mazey`, run:

```bash
(
  set -e
  backup=$(mktemp -d "$HOME/cheng-skills-backup.XXXXXXXX")
  echo "Backup directory: $backup"
  mv "$HOME/.agents/skills/prefer-mazey" "$backup/"
)
```

For a project installation, move `.agents/skills/prefer-mazey` from the project root instead. Start a new session and check that the removed copy no longer appears.

## Official documentation

[Codex CLI skills](https://developers.openai.com/codex/skills/)
