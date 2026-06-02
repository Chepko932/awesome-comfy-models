# Contributing

Thanks for helping keep this list useful. Please open a pull request that adds
or fixes a single entry.

## What belongs here

This list is about **managing ComfyUI model files** — discovering, organising,
deduplicating, cleaning up, hashing, and syncing checkpoints, LoRAs, VAEs, and
similar weights. Generation nodes, samplers, and unrelated custom nodes do not
belong here, however popular.

## Entry criteria

An entry should be:

- **Real and reachable** — a working link the reviewer can open.
- **On topic** — it manages, finds, or documents model *files*, not image
  generation.
- **Still maintained or still useful** — abandoned, empty, or 0-star repos with
  no description are usually rejected.
- **Honestly described** — one factual sentence, no marketing ("powerful",
  "revolutionary", "blazing fast").

## Format

Add the entry to the right section, keeping the section alphabetical:

```
- [Name](https://link) - One factual sentence ending with a period.
```

If the licence is unusual or unclear, mention it at the end of the sentence.

## Before you open the PR

Run the linter locally:

```bash
npx awesome-lint
```

Keep the pull request to one entry where possible, and explain in a sentence why
it fits the scope above.
