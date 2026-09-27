# Adrenaline TOML sheets

[Français](Adrenaline-Sheets-FR) · [Writing notes](Writing-Notes-EN)

Install the [schema-adrenaline](https://github.com/RebelliousSmile/schema-adrenaline) source, select **Adrenaline System** under **Game mode**, then enable the sheet parsers you need in Adrenaline settings. The provider owns the schemas and full field definitions; Handbook renders the blocks in Obsidian.

## Player character

A minimal `adrenaline-pj` block gives a name, eight characteristics, both health tracks, and their solidities:

````md
```adrenaline-pj
nom = "Claire"
[caracteristiques]
for = 30
con = 40
dex = 40
rap = 30
log = 40
vol = 40
per = 50
cha = 30
[sante.physique.superficiel]
base = 6
[sante.physique.leger]
base = 13
[sante.physique.grave]
base = 18
[sante.physique.profond]
base = 23
[sante.mental.superficiel]
base = 5
[sante.mental.leger]
base = 12
[sante.mental.grave]
base = 17
[sante.mental.profond]
base = 22
[protections.physiques]
solidite = 6
[protections.mentales]
solidite = 5
```
````

## Non-player character and monster

An NPC can consist of a name and role:

````md
```adrenaline-pnj
nom = "Le gardien"
[narratif]
role = "Contrôle l'accès au refuge"
```
````

A monster needs its name and four physical characteristics. Mental characteristics, health, equipment, an alternate state, and contagion are optional:

````md
```adrenaline-monstre
nom = "Rôdeur"
[caracteristiques]
for = 45
con = 60
dex = 25
rap = 30
```
````

## Copy a sheet

Put the cursor inside the block and run **Copy Adrenaline player character as TOML**, **Copy Adrenaline non-player character as TOML**, or **Copy Adrenaline monster as TOML** from the command palette. Optional `[meta]` may contain `typeDePublication`, `source`, `auteurs`, `page`, and `licence`; that provenance is preserved in the TOML copy but not printed on the sheet.
