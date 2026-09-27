# Packs, sources, and architecture

[Français](Packs-and-Architecture-FR) · [Home](Home)

This page is for pack authors and contract maintainers. To play, start with [installing Handbook](Getting-Started-EN). For a shared cross-repository change, follow the [release train](Release-Train-EN).

## Ownership

Handbook owns the Obsidian adapter: settings, commands, atomic installation in the vault, and rendering. Each schema repository owns its games' contracts and presentation: blocks, regions, section order, capabilities, variants, styles, and assets. Personal notes and settings stay in the vault. The host's `GamePack` appearance contracts live in [`schemas/appearance/game-pack.schema.json`](https://github.com/RebelliousSmile/obsidian-handbook/blob/main/schemas/appearance/game-pack.schema.json).

```text
Obsidian
  └─ Handbook: settings, registry, renderers, active styles
       └─ public source: handbook.json
            └─ packs/<id>/pack.json and declared assets
```

## Public source

A public repository places `handbook.json` at its root and pack manifests at its declared paths. In **Schema sources**, a user chooses latest release, a tag, or a branch. Handbook validates manifests and assets before replacing the installed source. Declared images and fonts are installed with the pack; missing assets leave a readable fallback. A repository cannot make Handbook execute JavaScript or TypeScript. Declared CSS files are validated and scoped to their game.

The release train's three providers are [schema-pbta](https://github.com/RebelliousSmile/schema-pbta), [schema-adrenaline](https://github.com/RebelliousSmile/schema-adrenaline), and [schema-in-the-mist](https://github.com/RebelliousSmile/schema-in-the-mist). Each publishes its contracts and validation procedure. Handbook and Lantern consume these contracts; they do not redefine game rules.

## Personal pack

For a local adaptation, place `pack.json` in `<configDir>/handbook/packs/<id>/`; the `<id>` folder must match the manifest identifier. Keep declared images, fonts, and CSS inside that folder. Handbook ignores a conflicting identifier, an invalid manifest, or an asset outside the folder. Older `packs/*.json` packs remain readable.

For a simple color or text-size adjustment, use [`overrides.json`](Getting-Started-EN#customize-without-changing-the-pack) instead. That file changes neither the contract nor the game's data.

## Evolve a contract

1. First change the schema repository that owns the game and validate its corpus.
2. Publish an immutable candidate and record its canonical URL and digests.
3. Have Handbook and Lantern adopt that exact candidate and run their checks.
4. Prove both commits through the provider train before promoting the same archive under its final tag.
5. Adopt the final URLs in the consumers before a Handbook release.

Commands, manifests, and recovery paths for all three providers are in the [release train tutorial](Release-Train-EN). Handbook's repository rule is in [`.codex/rules/00-architecture/0-cross-repo-contract-flow.md`](https://github.com/RebelliousSmile/obsidian-handbook/blob/main/.codex/rules/00-architecture/0-cross-repo-contract-flow.md).
