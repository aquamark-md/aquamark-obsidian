# AquaMark for Obsidian

Comment on notes and suggest changes to them, with the threads kept in plain
files beside each note, in the [AquaMark](https://github.com/aquamark-md/aquamark)
format: invisible HTML-comment markers in the note, and an append-only
`comments.jsonl` in the note's `.mica/` sidecar folder. Other tools that read
the format, such as the `aquamark` command, see the same threads.

This repository publishes the plugin's releases. **The source code is in the
main repository, in
[`adapters/obsidian`](https://github.com/aquamark-md/aquamark/tree/main/adapters/obsidian)**,
which also has the full description, the requirements and a manual test
checklist. Issues and pull requests go there too.

## Install

From a release on this repository's Releases page:

1. Download `main.js`, `manifest.json` and `styles.css`.
2. Put them in `<your vault>/.obsidian/plugins/aquamark/`.
3. Reload Obsidian, then turn on **AquaMark** under Settings, Community
   plugins.
4. Under the plugin's settings, set **Your name**: nothing is written until it
   is set.

Requires Obsidian 1.10.0 or newer.

## Syncing

The `.mica/` folders are dot folders. Obsidian Sync does not carry dot folders
other than the configuration folder, so threads do not travel through it.
Sync the vault with a tool that carries every file, such as git.

## Releases

Each release is built from the main repository with
`pnpm --filter @aquamark/obsidian release`, which writes `main.js`,
`manifest.json` and `styles.css`. The release tag is the plugin version, as in
`manifest.json`, with no `v`. `manifest.json` and `versions.json` here are
copies of the ones in `adapters/obsidian`.

## License

MIT. See [LICENSE](LICENSE).
