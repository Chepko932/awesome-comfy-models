# Decisions

## Scope: model files, not generation

This list only covers tools and resources for **managing model files** in ComfyUI
— discovery, organisation, deduplication, cleanup, hashing, paths, and Civitai
sync. Sampler nodes, generation pipelines, and unrelated custom nodes are out of
scope, however popular. The narrow scope is what makes the list useful rather
than a second "awesome-comfyui".

## CC0 license

The list content is released under CC0-1.0, the standard for awesome lists
(`sindresorhus/awesome` requires it). The license lives in the `license` file;
per `awesome-lint`, the readme must **not** contain a License section.

## Every entry is verified

Each GitHub entry was confirmed to exist via `gh api repos/{owner}/{repo}` (real
description, stars, license read at curation time). Web resources were each
fetched. Entries that could not be verified — dead repos, 0-star empty repos,
out-of-scope tools, or unreachable links — were dropped rather than guessed at. A
broken link in an awesome list is a credibility killer.

## Running awesome-lint

Run it with the filename argument:

```bash
npx awesome-lint readme.md
```

On Windows, `npx awesome-lint` with no argument resolves the readme to an
absolute path (`C:\…\readme.md`); awesome-lint's URL detection mistakes the `C:`
drive prefix for a URL scheme and aborts before linting. Passing the relative
filename avoids it. CI runs on Linux, where the bug does not occur.

## CI and required GitHub repo settings

`awesome-lint`'s `awesome-github` rule queries the GitHub API once the repo
exists. For CI to be green after the first push, the GitHub repository must have:

- a non-empty **description**,
- the topics **`awesome`** and **`awesome-list`**,
- a license GitHub can detect (the CC0 `license` file satisfies this).

Locally, before the repo exists, the API call returns nothing and these checks
are skipped, so local `awesome-lint` is green without them.
