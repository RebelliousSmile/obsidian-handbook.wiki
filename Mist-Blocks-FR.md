# Fiches Mist : exemples de blocs

[English](Mist-Blocks-EN) · [Écrire des notes](Writing-Notes-FR)

Choisissez **Legend in the Mist** dans **Game mode** pour les blocs ci-dessous. Les contrats complets et le corpus se trouvent dans [schema-in-the-mist](https://github.com/RebelliousSmile/schema-in-the-mist). Les exemples sont des points de départ éditables.

## Carte de thème

````md
```theme-card
origin
circumstance
{Born in the marsh}
{Track by moonlight}
{Know every hidden trail}
{!Trust strangers too easily}
```
````

Le niveau (`origin`, `adventure` ou `greatness`) et le themebook peuvent être omis pour une carte d'histoire. Le premier tag normal donne le titre, les suivants sont des pouvoirs et `{!…}` marque une faiblesse.

## Défi

````md
```litm-challenge
Crafty Rumormonger
roles: Watcher, Sapper
: A gossip who turns whispers into weapons.
LIMITS
Convince 2
Undermine Community 4 > The community becomes distrustful-2.
MIGHT
Numbers (caught in a lie)
TAGS
{latest juiciest scandal} chatty confident-2
FEATURES
Petty Grudge > When slighted, gains vengeful-2.
THREATS
Listen : They lean in too close.
> Your words spread further than intended (Exposure)
SECRETS
Origin: A curse cast by a Thaumaturge.
```
````

La première ligne nomme le défi. `roles:` et la description `:` sont facultatifs. `LIMITS` ouvre les limites ; une conséquence suit ` > `. Les sections `MIGHT`, `TAGS`, `FEATURES`, `THREATS` et `SECRETS` complètent la fiche. Sous `THREATS`, chaque ligne `>` appartient au déclencheur précédent. Les tags à plusieurs mots utilisent les accolades ; `nom-2` indique un statut de rang 2.

## Voyage

````md
```litm-journey
Journey - Occasion
Blood & Water Feud
: Two families have feuded for generations.
tags: hot tempers, {map of claimed territories}
CONSEQUENCES
> Someone thinks you work with their rivals (suspected-2).
VIGNETTE Tavern Slur Slinging : A tense evening turns sour.
> Someone starts a fight (New Challenge: Crafty Rumormonger).
```
````

La première ligne donne le type `Landscape`, `Occasion` ou `Undertaking`, seul ou précédé de `Journey - `. La deuxième nomme le voyage. `CONSEQUENCES` (ou `GENERAL CONSEQUENCES`) introduit les effets communs. Chaque `VIGNETTE <nom> : <déclencheur>` possède ensuite ses lignes `>`. `benefits:` est réservé à `Undertaking`. Les lignes incomprises sont signalées en pied de carte lorsqu'elles peuvent être conservées.

## Kit de thème

````md
```litm-theme-kit
Devotion
Trial of the Vulture
{scavenging} {desperation motivates me}
{find a safe spot} {fleeing danger}
{!unsympathetic} {!always in survival mode}
quest: Prove that there is a vulture inside of me.
improvement: Vulture's Endurance > Resist hunger or the elements.
```
````

La première ligne peut nommer le themebook, puis vient le nom du kit. `{tag}` et `{!tag}` désignent pouvoirs et faiblesses. `quest:` porte la quête ; `improvement:` sépare le nom de l'effet par ` > `.

## Autres formats Mist

Handbook rend également des formats City of Mist et :Otherscape déclarés par le pack actif. Par exemple, `os-theme` utilise du TOML. Le [guide des notes](Writing-Notes-FR#blocs-mist) donne un exemple. Les règles exactes des champs appartiennent aux schémas du fournisseur.
