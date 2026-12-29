# Contributing

## This repository is the source of truth

The skills under `plugins/idea-ship/skills/` are the canonical text. People get them through the directory listing, which syncs to their account and updates when a version is published, or through the git marketplace in this repository. Neither is a copy to maintain.

The one copy that is a mirror is a project that commits the skills into its own `.claude/skills/`. Nothing updates it: after a release, copy the changed skills there again, or that project keeps running the old text.

With the directory tracking `main`, every merge is scanned as a new directory version, and it goes live only when someone selects Publish. [docs/publishing.md](docs/publishing.md) has the steps.

## Editing a skill

- Keep the principles at the top of each skill true. A new rule should follow from one of them, or earn a new one.
- Prefer a sentence that explains the reason over a rule that forbids. Agents follow reasons better than lists.
- Keep the examples neutral: `ABC-12` for an issue, `main` for the default branch, no real team keys, product names or people.
- No em dashes. Use a comma, a colon or a full stop.
- Wrap the front matter `description` in single quotes, and write an apostrophe inside it twice (`''`). A description nearly always has a colon, and an unquoted value with a colon is not valid YAML: some readers accept it, a strict one cannot read the skill.
- Stay under 500 lines per skill. A skill that needs more is two skills.
- A change in what a skill writes to the issue (a template, a section name) is a change every other skill reads. Check `build` reads what `spec` writes, `ship` reads what `build` writes, and `feature` reads all three. The same goes for the instructions file: when `build` or `ship` starts reading something new from it, `setup`'s template needs a section for it.

## Before a commit

```sh
python3 scripts/validate.py
claude plugin validate .claude-plugin/marketplace.json --strict
claude plugin validate plugins/idea-ship --strict
```

The first runs in CI. The other two need the Claude Code CLI.

## Testing a change

Dry runs with fresh agents are the cheapest test: give a fresh session the changed skill, a fixture issue in a scratch folder (for `setup`, a fixture repository with a local bare remote), and the trigger phrase, and read what it produces against what the skill promises. Then run a real small ticket. A skill change that alters behaviour gets a line in `CHANGELOG.md` and bumps the version in all three plugin manifests.

## What does not belong here

Project-specific instructions (a stack, a repository's conventions) belong in that project's instructions file. Specs and plans belong on the issue and in ignored scratch folders. Third-party skills are not copied in, and no platform (hosting, CI, a store, a tracker) is named in a skill.

A plugin folder holds only what a plugin directory accepts from any publisher: Markdown, plain text, JSON and YAML, and complete PNG, JPEG, GIF and WebP images. No SVG, script, program, font or other file type, no file that starts with `#!`, no system files such as `.DS_Store`, no symbolic links, no file names a Windows checkout cannot hold, no package manifests, lockfiles or package runners, nothing over 256 KiB except the images, and at most 512 files. Sources that are not one of those types, such as the mark's SVG, live outside `plugins/`. `python3 scripts/validate.py` checks all of it.

## The icon

The mark's source is `assets/mark.svg` at the root of the repository, with `mark-dark.svg` for dark backgrounds and `alt-paper-boat.svg` as the other direction. They stay out of the plugin folder, where a directory refuses an SVG. The directory's listing icon, `plugins/idea-ship/.claude-plugin/icon.png`, is rendered from `mark.svg` at 1024 px and found by its place, so `plugin.json` has no `icon` key. After a change to the mark, regenerate it with the one pinned rasteriser:

```sh
pip install resvg-py==0.2.0
python3 scripts/render-icon.py
```

The script also writes a 48 px check render to the system temp folder (`--check` sets another path outside the repository); look at it before committing, and never commit it. The directory fixes the icon at the first portal save, so a change after that does not reach the listing.
