# Writing notes with Handbook

[Français](Writing-Notes-FR) · [Home](Home)

Available formats depend on **Game mode** and the capabilities published by the active pack. The editor context menu offers starter tags, callouts, and theme templates.

## Tags, statuses, and callouts

Handbook recognizes braces in editing and reading views:

```md
{power-tag}
{!weakness-tag}
{status-3}
{attention:5}
{countdown:~}
```

A `!` prefix marks a weakness; a numeric suffix such as `-3` gives a status tier. Forms such as `attention:5` and `limit:5` serve the counters and limits supported by the game.

Callouts keep standard Obsidian syntax. A PbtA pack can style `pbta-clock`, `pbta-move`, `pbta-npc-reaction`, and `pbta-playbook-change`:

```md
> [!pbta-clock] Trouble at the party
> - [x] A rumour spreads
> - [ ] Someone confronts the character

> [!pbta-npc-reaction] The host intervenes
> She asks everyone to leave.
```

These are visual note layouts; editing them does not automatically update an NPC, front, or playbook. Mist games also offer aliases such as `[!MOVE]`, `[!DESCRIPTION]`, `[!CLUE]`, `[!NOTE]`, and `[!READ-ALOUD]`. Aliases are editable in Handbook settings; the first alias in each list is inserted by the context menu.

## Column regions

Surround adjacent Markdown sections with two comments, each on its own line:

```md
<!-- handbook-layout: columns=3 -->

## First sheet

Its content.

## Second sheet

Its content.

## Third sheet

Its content.

<!-- /handbook-layout -->
```

Headings at the same level start the cells. `columns=1` isolates a table or wide block. The region uses one column when available width is at most 520 px. It works in reading view and Obsidian's native PDF export, not source view. An incomplete directive or one inside a code block is ignored. Third-party PDF exporters have their own rendering.

## Mist blocks

[schema-in-the-mist](https://github.com/RebelliousSmile/schema-in-the-mist) publishes the contracts for Mist blocks. These are starting points; the [Mist sheet tutorial](Mist-Blocks-EN) provides fuller examples.

A Legend in the Mist theme card:

````md
```theme-card
origin
circumstance
{Born in the marsh}
{Track by moonlight}
{!Trust strangers too easily}
```
````

The first line can name a level (`origin`, `adventure`, `greatness`), followed by a category or themebook. The first normal tag becomes the title; later ones are powers; `{!…}` marks weaknesses. Without a level, the card uses a standard style. The older `story-theme` identifier remains readable; use `theme-card` for new notes.

Other Legend in the Mist blocks are `litm-challenge`, `litm-journey`, and `litm-theme-kit`. A challenge separates `LIMITS`, `MIGHT`, `TAGS`, `FEATURES`, `THREATS`, and `SECRETS`. A journey can contain `CONSEQUENCES` and `VIGNETTE <name> : <trigger>` lines; each consequence starts with `>`. A theme kit accepts tags, `quest:`, and `improvement:`. Unrecognized journey fields are reported on the card instead of silently disappearing.

An :Otherscape TOML example:

````md
```os-theme
title_tag = "The Debt I Never Paid"
theme_type = "self"
power_tags = [ "they still take my call" ]
weakness_tags = [ "cannot refuse when they ask" ]
quest = "Settle the debt on my own terms."
upgrade = 2
decay = 1
```
````

## Adrenaline sheets

[schema-adrenaline](https://github.com/RebelliousSmile/schema-adrenaline) publishes the TOML shapes of `adrenaline-pj`, `adrenaline-pnj`, and `adrenaline-monstre` blocks. Enable the parsers you need in Adrenaline settings. The [Adrenaline sheet tutorial](Adrenaline-Sheets-EN) covers all three formats. A minimal NPC can be:

````md
```adrenaline-pnj
nom = "Le gardien"
[narratif]
role = "Contrôle l'accès au refuge"
```
````

To copy a sheet as TOML, place the cursor in its block and run the matching **Copy Adrenaline … as TOML** command. Optional `[meta]` provenance (`typeDePublication`, `source`, `auteurs`, `page`, `licence`) is preserved when copied but is not printed in the rendered sheet.

## Canvas and Lantern

With Advanced Canvas, copy the **Iceberg Card** snippet for City of Mist or **Mountain Card** for Legend in the Mist into `.obsidian/snippets/`, then enable it under **Settings → Appearance → CSS snippets**. Available variants appear in Handbook settings.

Handbook can open Lantern in the Mist in an embedded view; its URL is configurable in the plugin. For shared Mist formats, a rendered block's context menu offers **Paste TOML from clipboard**. Conversion to compact Handbook source happens only when content can be preserved; otherwise the TOML remains intact.
