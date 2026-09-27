# Mist sheets: block examples

[Français](Mist-Blocks-FR) · [Writing notes](Writing-Notes-EN)

Choose **Legend in the Mist** under **Game mode** for the blocks below. Full contracts and the corpus are in [schema-in-the-mist](https://github.com/RebelliousSmile/schema-in-the-mist). These examples are editable starting points.

## Theme card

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

The level (`origin`, `adventure`, or `greatness`) and themebook may be omitted for a story card. The first normal tag supplies the title, later ones are powers, and `{!…}` marks a weakness.

## Challenge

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

The first line names the challenge. `roles:` and the `:` description are optional. `LIMITS` starts the limits; a consequence follows ` > `. `MIGHT`, `TAGS`, `FEATURES`, `THREATS`, and `SECRETS` complete the sheet. Under `THREATS`, each `>` line belongs to the preceding trigger. Multiword tags use braces; `name-2` denotes a tier-two status.

## Journey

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

The first line names a `Landscape`, `Occasion`, or `Undertaking`, alone or prefixed with `Journey - `. The second names the journey. `CONSEQUENCES` (or `GENERAL CONSEQUENCES`) starts shared effects. Each `VIGNETTE <name> : <trigger>` then owns its `>` lines. `benefits:` is reserved for `Undertaking`. Unrecognized lines are reported in a footer when they can be retained.

## Theme kit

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

The first line can name the themebook, followed by the kit name. `{tag}` and `{!tag}` mark powers and weaknesses. `quest:` gives the quest; `improvement:` separates the name and effect with ` > `.

## Other Mist formats

Handbook also renders City of Mist and :Otherscape formats declared by the active pack. For example, `os-theme` uses TOML. The [notes guide](Writing-Notes-EN#mist-blocks) has an example. The provider schemas own the precise field rules.
