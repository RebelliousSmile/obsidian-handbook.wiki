# Fiches Adrenaline en TOML

[English](Adrenaline-Sheets-EN) · [Écrire des notes](Writing-Notes-FR)

Installez la source [schema-adrenaline](https://github.com/RebelliousSmile/schema-adrenaline), sélectionnez **Adrenaline System** dans **Game mode**, puis activez les parseurs de fiches souhaités dans les réglages Adrenaline. Le fournisseur possède les schémas et les champs complets ; Handbook rend les blocs dans Obsidian.

## Personnage joueur

Le bloc `adrenaline-pj` minimal renseigne le nom, huit caractéristiques, les deux pistes de santé et leurs solidités :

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

## Personnage non joueur et monstre

Un PNJ peut se limiter à un nom et un rôle :

````md
```adrenaline-pnj
nom = "Le gardien"
[narratif]
role = "Contrôle l'accès au refuge"
```
````

Un monstre requiert son nom et quatre caractéristiques physiques. Les caractéristiques mentales, la santé, l'équipement, un état alternatif et la contagion sont facultatifs :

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

## Copier une fiche

Placez le curseur dans le bloc et lancez **Copy Adrenaline player character as TOML**, **Copy Adrenaline non-player character as TOML** ou **Copy Adrenaline monster as TOML** dans la palette de commandes. Une table `[meta]` facultative peut contenir `typeDePublication`, `source`, `auteurs`, `page` et `licence` ; ces données sont conservées dans la copie TOML, sans être imprimées dans la fiche.
