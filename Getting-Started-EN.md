# Getting started with Handbook

[Français](Getting-Started-FR) · [Home](Home)

Handbook is an Obsidian plugin that installs declarative game packs from public schema repositories. It applies their styles and renders their Markdown blocks in your vault.

## Install the plugin

1. Enable Community plugins in Obsidian.
2. Install [BRAT](https://github.com/TfTHacker/obsidian42-brat), then open **Settings → BRAT → Add Beta plugin**.
3. Enter `RebelliousSmile/obsidian-handbook`, install it, and enable **Handbook**.
4. On first launch without a game, choose one in the dialog. Handbook installs its source and makes the other packs from that source available.

[Advanced Canvas](https://github.com/Developer-Mike/obsidian-advanced-canvas) is optional; it is used for Iceberg and Mountain snippets.

## Add or update a game

1. Open **Settings → Handbook → Schema sources → Add source**.
2. Enter the public GitHub repository as `owner/repository`.
3. Choose latest release, a tag, or a branch, then click **Save and check**.
4. Select the installed pack under **Game mode**. Later, click **Check for update** on its source row to check and install a newer release or revision. If the source follows a fixed tag, use **Edit** to choose another tag.

Below **Game mode**, **Handbook release** shows the plugin and bundled schema versions; **Active game pack** shows the pack version and the source release or revision installed in the vault. Update the plugin through BRAT; check the pack source with **Check for update**. **Validate installed packs** under **Advanced** checks local files without downloading updates.

Handbook reads `handbook.json`, validates its listed `pack.json` files, and installs declared assets. Installation replaces that source's catalogue atomically. Network checks run only after an explicit install or check action. Notes, personal packs, and preferences stay in the vault.

## Set the appearance

In **Settings → Handbook**, choose **Game mode** and **Colour scheme**. *Follow Obsidian* uses the vault theme; light or dark can be forced. **Theme the workspace** also colors Obsidian's chrome. Switching games updates open notes without a reload.

Some packs offer additional variants in their game settings. For two-column reading modes, disable columns in one note with `adrenaline-one-column` or `pbta-one-column` in its `cssclasses`:

```yaml
---
cssclasses:
  - adrenaline-one-column
---
```

## Customize without changing the pack

Put `overrides.json` in `<configDir>/handbook/` (normally `.obsidian/handbook/`). It changes only the CSS properties it lists:

```json
{
  "base": { "note": { "--h1-size": "2.4em" } },
  "dark": { "note": { "--background-primary": "#1B1B1F" } }
}
```

`base` applies to both themes; `light` and `dark` apply only to their theme. Beside `note`, `workspace` targets the Obsidian chrome. Reload the file with **Reload illustrations and personal overrides** or **Reload** in settings. Invalid values are reported and ignored without losing the others.

For a background on one note, link an image already in the vault in its properties:

```yaml
background-image: "[[Assets/paper.webp]]"
background-position: center top
background-size: cover
background-repeat: no-repeat
background-opacity: 0.2
```

The image replaces the page texture in Live Preview and reading view. `background-position` accepts `left`, `center`, `right`, `top`, `bottom`; `background-size` accepts `cover`, `contain`, `auto`; `background-repeat` accepts `no-repeat`, `repeat`, `repeat-x`, `repeat-y`; `background-opacity` ranges from `0` to `1`. Remove the property to restore the game's background.

## Illustrations, fonts, and troubleshooting

Game images and fonts come from the pack and its declared assets. In **Illustrations**, **Check files** rereads files after you add them, without reloading Obsidian. If an asset is missing, text stays readable and rendering uses a plain frame or fallback font.

If a game is missing, check its installation under **Schema sources** and selection under **Game mode**. If only images are missing, check **Illustrations**. Vault assets are not copied into the Handbook package.
