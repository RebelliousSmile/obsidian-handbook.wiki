# Packs, sources et architecture

[English](Packs-and-Architecture-EN) · [Accueil](Home)

Cette page s'adresse aux auteurs de packs et aux personnes qui font évoluer les contrats. Pour jouer, commencez par [installer Handbook](Getting-Started-FR). Pour une évolution partagée entre dépôts, suivez le [train de release](Release-Train-FR).

## Qui possède quoi ?

Handbook possède l'adaptateur Obsidian : réglages, commandes, installation atomique dans le coffre et rendu. Chaque dépôt de schéma possède les contrats et la présentation de ses jeux : blocs, régions, ordre des sections, capacités, variantes, styles et ressources. Les notes et réglages personnels restent dans le coffre. Les contrats d'apparence `GamePack` de l'hôte se trouvent dans [`schemas/appearance/game-pack.schema.json`](https://github.com/RebelliousSmile/obsidian-handbook/blob/main/schemas/appearance/game-pack.schema.json).

```text
Obsidian
  └─ Handbook : réglages, registre, renderers, styles actifs
       └─ source publique : handbook.json
            └─ packs/<id>/pack.json et ressources déclarées
```

## Source publique

Un dépôt public place `handbook.json` à sa racine et les manifests de packs aux chemins qu'il déclare. Dans **Schema sources**, l'utilisateur sélectionne la dernière release, un tag ou une branche. Handbook valide les manifests et les ressources avant de remplacer la source installée. Les images et polices annoncées sont installées avec le pack ; les assets manquants laissent un rendu lisible. Le dépôt ne peut pas faire exécuter du JavaScript ou du TypeScript par Handbook. Les feuilles CSS déclarées sont validées et limitées à leur jeu.

Les trois fournisseurs du train sont [schema-pbta](https://github.com/RebelliousSmile/schema-pbta), [schema-adrenaline](https://github.com/RebelliousSmile/schema-adrenaline) et [schema-in-the-mist](https://github.com/RebelliousSmile/schema-in-the-mist). Chacun publie ses contrats et sa propre procédure de validation. Handbook et Lantern consomment ces contrats ; ils ne redéfinissent pas leurs règles de jeu.

## Pack personnel

Pour une adaptation locale, placez `pack.json` dans `<configDir>/handbook/packs/<id>/` ; le dossier `<id>` doit correspondre à l'identifiant du manifeste. Gardez les images, polices et CSS déclarés à l'intérieur de ce dossier. Handbook ignore un identifiant en conflit, un manifeste invalide ou une ressource qui sort du dossier. Les anciens packs `packs/*.json` restent lisibles.

Pour une simple retouche de couleurs ou de taille de texte, utilisez plutôt [`overrides.json`](Getting-Started-FR#personnaliser-sans-modifier-le-pack). Ce fichier ne modifie ni le contrat ni les données du jeu.

## Faire évoluer un contrat

1. Modifiez d'abord le dépôt de schéma qui possède le jeu et validez son corpus.
2. Publiez une candidate immuable et relevez son URL canonique et ses empreintes.
3. Faites adopter exactement cette candidate par Handbook et Lantern, puis exécutez leurs contrôles.
4. Faites prouver les deux commits par le train du fournisseur avant de promouvoir la même archive sous son tag final.
5. Adoptez les URLs finales dans les consommateurs avant une release Handbook.

Les commandes, manifests et cas d'échec propres aux trois fournisseurs sont détaillés dans le [tutoriel du train de release](Release-Train-FR). Les règles du dépôt Handbook sont dans [`.codex/rules/00-architecture/0-cross-repo-contract-flow.md`](https://github.com/RebelliousSmile/obsidian-handbook/blob/main/.codex/rules/00-architecture/0-cross-repo-contract-flow.md).
