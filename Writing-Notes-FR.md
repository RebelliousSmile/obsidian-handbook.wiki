# Écrire des notes avec Handbook

[English](Writing-Notes-EN) · [Accueil](Home)

Les formats disponibles dépendent du **Game mode** et des capacités publiées par le pack actif. Le menu contextuel de l'éditeur propose des modèles de tags, callouts et thèmes.

## Tags, statuts et callouts

Handbook reconnaît les accolades en édition et en lecture :

```md
{power-tag}
{!weakness-tag}
{status-3}
{attention:5}
{countdown:~}
```

Un préfixe `!` désigne une faiblesse ; un suffixe numérique comme `-3` désigne le rang d'un statut. Les formes `attention:5` et `limit:5` servent aux compteurs et limites pris en charge par le jeu.

Les callouts Obsidian conservent leur syntaxe standard. Un pack PbtA peut styliser `pbta-clock`, `pbta-move`, `pbta-npc-reaction` et `pbta-playbook-change` :

```md
> [!pbta-clock] Trouble at the party
> - [x] A rumour spreads
> - [ ] Someone confronts the character

> [!pbta-npc-reaction] The host intervenes
> She asks everyone to leave.
```

Ce sont des mises en page de notes ; les éditer ne modifie pas automatiquement un PNJ, un front ou un playbook. Les jeux Mist possèdent aussi des alias comme `[!MOVE]`, `[!DESCRIPTION]`, `[!CLUE]`, `[!NOTE]` et `[!READ-ALOUD]`. Les alias se règlent dans Handbook ; le premier alias de chaque liste est inséré par le menu contextuel.

## Régions en colonnes

Encadrez des sections Markdown voisines par deux commentaires, chacun sur sa propre ligne :

```md
<!-- handbook-layout: columns=3 -->

## Première fiche

Son contenu.

## Deuxième fiche

Son contenu.

## Troisième fiche

Son contenu.

<!-- /handbook-layout -->
```

Les titres de même niveau ouvrent les cellules. `columns=1` isole un tableau ou un bloc large. La région utilise une colonne lorsque la largeur disponible est au plus 520 px. Elle agit en lecture et dans l'export PDF natif d'Obsidian, pas en vue source. Une directive incomplète ou placée dans un bloc de code est ignorée. Les plugins d'export PDF tiers ont leur propre rendu.

## Blocs Mist

Le dépôt [schema-in-the-mist](https://github.com/RebelliousSmile/schema-in-the-mist) publie les contrats des blocs Mist. Voici des points de départ ; le [tutoriel des fiches Mist](Mist-Blocks-FR) donne des exemples complets.

Une carte de thème Legend in the Mist :

````md
```theme-card
origin
circumstance
{Born in the marsh}
{Track by moonlight}
{!Trust strangers too easily}
```
````

La première ligne peut désigner un niveau (`origin`, `adventure`, `greatness`), la suivante une catégorie ou un themebook. Le premier tag normal devient le titre ; les suivants sont des pouvoirs ; `{!…}` désigne les faiblesses. Sans niveau, la carte garde un style standard. L'ancien identifiant `story-theme` reste lisible ; utilisez `theme-card` pour les nouvelles notes.

Les autres blocs Legend in the Mist sont `litm-challenge`, `litm-journey` et `litm-theme-kit`. Une fiche de défi sépare `LIMITS`, `MIGHT`, `TAGS`, `FEATURES`, `THREATS` et `SECRETS`. Un voyage peut contenir `CONSEQUENCES` et des lignes `VIGNETTE <nom> : <déclencheur>` ; chaque conséquence commence par `>`. Un kit de thème accepte des tags, `quest:` et `improvement:`. Les champs non reconnus d'un voyage sont signalés dans la carte au lieu de disparaître silencieusement.

Exemple :Otherscape en TOML :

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

## Fiches Adrenaline

Le dépôt [schema-adrenaline](https://github.com/RebelliousSmile/schema-adrenaline) publie les formes TOML des blocs `adrenaline-pj`, `adrenaline-pnj` et `adrenaline-monstre`. Activez les parseurs souhaités dans les réglages Adrenaline. Le [tutoriel des fiches Adrenaline](Adrenaline-Sheets-FR) présente les trois formats. Un PNJ minimal peut contenir :

````md
```adrenaline-pnj
nom = "Le gardien"
[narratif]
role = "Contrôle l'accès au refuge"
```
````

Pour copier une fiche en TOML, placez le curseur dans son bloc et lancez la commande **Copy Adrenaline … as TOML** correspondante. Les métadonnées facultatives `[meta]` (`typeDePublication`, `source`, `auteurs`, `page`, `licence`) sont conservées lors de la copie, sans apparaître dans la fiche rendue.

## Canvas et Lantern

Avec Advanced Canvas, copiez le snippet **Iceberg Card** pour City of Mist ou **Mountain Card** pour Legend in the Mist dans `.obsidian/snippets/`, puis activez-le sous **Réglages → Apparence → CSS snippets**. Les variantes disponibles figurent dans les réglages Handbook.

Handbook peut ouvrir Lantern in the Mist dans une vue intégrée ; son URL se règle dans le plugin. Pour les formats Mist partagés, le menu contextuel d'un bloc rendu offre **Paste TOML from clipboard**. La conversion en source Handbook compacte n'a lieu que si elle préserve le contenu ; sinon le TOML est gardé tel quel.
