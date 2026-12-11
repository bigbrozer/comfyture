---
name: release
description: Prepare a new Comfyture release - create the release branch, update ComfyUI if needed, optionally bump the version, and open the "Prepare release" pull request.
disable-model-invocation: true
allowed-tools: Bash(scripts/next-version.sh), Bash(task update:check), Bash(task update), Bash(task bump), Bash(task preview-changelog), Bash(git status:*), Bash(git log:*), Bash(git diff:*), Bash(git switch:*), Bash(git push:*), Bash(gh pr create:*), Bash(gh pr view:*)
---

# Prepare a release

Versions are CalVer `vYY.M.MICRO` (e.g. `v26.12.2`). `MICRO` resets every month. Always get the version from `scripts/next-version.sh`. Never build it by hand. Below, `<VERSION>` is that output without the leading `v` (e.g. `26.12.2`).

## 1. Preflight

- `git status --porcelain` must be empty. If it is not, stop and ask the user to commit or stash.
- Run `scripts/next-version.sh` and note `<VERSION>`.
- Show `git log --oneline main..HEAD`, the commits going into this release. If there are none and no ComfyUI update is available (step 3), stop: there is nothing to release.

## 2. Create the release branch

Create it from the current branch (usually `features/next`):

```sh
git switch -c release/<VERSION>
```

## 3. Check for a ComfyUI update

```sh
task update:check
```

- It **fails** with `Already up-to-date (vX.Y.Z).` when there is no update. That is expected: go to step 4.
- It prints `Update available! Current version: vA, Latest version: vB.` when there is one. Then:
  1. Read the ComfyUI release notes for every release between the current and latest versions: `gh release view v<X> --repo Comfy-Org/ComfyUI` for each, or `gh release list --repo Comfy-Org/ComfyUI` to list them.
  2. Look for **breaking changes that affect this deployment**. Check them against:
     - `entrypoint.sh`: CLI flags passed to `main.py`, paths, manager setup, `install_extension`/`patch_extension`
     - `Dockerfile` and `.python-version`: required Python, CUDA or PyTorch version changes
     - `requirements.in`: new, removed or pinned core dependencies, frontend package changes
     - `compose.yaml`: environment variables, volumes, ports
     - `patches/`: patches that may no longer apply
  3. If nothing blocks, run `task update`. It bumps `COMFYUI_VERSION` in `metadata.env`, relocks `pylock.toml`, and commits `feat(comfy): bump to vX.Y.Z`.
  4. If `task update` fails (usually at the lock step), stop and report the error. Do not work around it. See the lock preferences in memory.
  5. If a breaking change needs work (a new flag, a Python bump, a patch refresh), stop and report it to the user with the relevant release-note excerpt. Do not open the PR.

## 4. Bump the version (or defer it)

Recommend one option to the user (AskUserQuestion) based on what happened:

- **Bump now (`task bump`)**: recommended when ComfyUI was **not** updated, or the update is minor and has no deployment impact. It sets `COMFYTURE_VERSION` in `metadata.env`, regenerates `CHANGELOG.md`, and commits `chore(release): prepare for v<VERSION>`.
- **Skip for now**: recommended when ComfyUI was updated with notable changes. The image built by CI for the PR needs testing first. The bump is done later on the branch, before merging.

`task bump` refuses a dirty repo, so make sure step 3 left the tree clean.

## 5. Push and open the PR

```sh
git push -u origin release/<VERSION>
task preview-changelog
```

The PR body is the output of `task preview-changelog`, **starting at the `## <VERSION> - <date>` heading** to the end. Drop everything before it: the markdownlint comment, `# Changelog` and the intro sentence. Keep the rest exactly as printed, including the `<!-- N -->` group markers.

Open the PR against `main`, passing the body through a file in the scratchpad to keep the formatting:

```sh
gh pr create --base main --head release/<VERSION> \
  --title "Prepare release v<VERSION>" \
  --body-file <scratchpad>/pr-body.md
```

## 6. Report

Tell the user:

- the PR URL
- whether ComfyUI was updated (old to new version) and any release-note items worth testing
- whether `task bump` was run or deferred. If deferred, remind them to run `task bump` on `release/<VERSION>` and push before merging, then `task tag` after the merge.
