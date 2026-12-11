---
name: new-extension
description: Add a new pre-installed ComfyUI extension (custom node) to the project - wire it into `extensions.sh`, `requirements.in`, `pylock.toml` and the README table. Use when the user asks to add, install or pre-install a ComfyUI extension or custom node, usually given as a GitHub URL.
argument-hint: [github-url]
---

# Adding a new extension

If a GitHub URL was provided ($ARGUMENTS), derive `<owner>`, `<repo>` and `<slug>` from it. Otherwise ask the user for the GitHub URL before proceeding.

The slug is lowercase and hyphen-separated (e.g. `comfyui-seedvr2-videoupscaler`).

Update the following files, keeping all entries sorted **alphabetically** (by slug in `extensions.sh` and `requirements.in`, by GitHub owner in `README.md`).

## 1. `extensions.sh`

Add:

```sh
install_extension <slug> https://github.com/<owner>/<repo>.git
```

## 2. `requirements.in`

Fetch the repository's `requirements.txt` (if any) at:
`https://raw.githubusercontent.com/<owner>/<repo>/refs/heads/main/requirements.txt`

Add a block in the `# CUSTOM NODES` section:

```plain
# <slug>
# https://github.com/<owner>/<repo>
-r "https://raw.githubusercontent.com/<owner>/<repo>/refs/heads/main/requirements.txt"
```

- If the repo has no `requirements.txt`, comment out the `-r` line (`#-r ""`).
- If extra packages are needed beyond `requirements.txt`, add them on the lines immediately after the `-r` line (see `comfyui-ipadapter-plus`).
- Keep extra constraints minimal: only the `>=` lower bounds actually needed. Check what is already locked in `pylock.toml` before adding one. Don't copy the extension's full dependency list.

## 3. `pylock.toml`

Run `task lock` to regenerate it.

`task lock` reads the current `pylock.toml` as preferred versions, so a temporary constraint (e.g. `huggingface-hub<2`) keeps its downgrade even after it is removed. When you iterate on `requirements.in`, restore the lock file before the final run so the diff stays minimal:

```sh
git checkout HEAD -- pylock.toml && task lock
```

## 4. `README.md`

Add a row to the `## Pre-installed extensions` table:

```markdown
| [<owner>/<repo>](https://github.com/<owner>/<repo>) | <one-line description>. |
```

Align column widths to match surrounding rows.

## 5. Local fixes (only if needed)

If the extension needs a fix that isn't upstream yet, don't fork it. Add a patch under `patches/<slug>/` (format in `patches/README.md`). It is applied automatically on install/update.

## 6. Commit (only when the user asks)

```plain
feat(extensions): add `<slug>` extension

* <https://github.com/<owner>/<repo>>
```

No `Co-Authored-By` line.

## Checklist

- [ ] `extensions.sh` updated in alphabetical order
- [ ] `requirements.in` updated in alphabetical order
- [ ] `pylock.toml` regenerated via `task lock` (minimal diff)
- [ ] `README.md` table row added in alphabetical order
