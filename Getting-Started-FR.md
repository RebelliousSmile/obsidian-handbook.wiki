# Démarrer avec Handbook

[English](Getting-Started-EN) · [Accueil](Home)

Handbook est un plugin Obsidian qui installe des packs de jeux déclaratifs depuis des dépôts de schémas publics. Il applique leurs styles et rend leurs blocs Markdown dans le coffre.

## Installer le plugin

1. Dans Obsidian, activez les plugins communautaires.
2. Installez [BRAT](https://github.com/TfTHacker/obsidian42-brat), puis ouvrez **Réglages → BRAT → Add Beta plugin**.
3. Saisissez `RebelliousSmile/obsidian-handbook`, installez et activez **Handbook**.
4. Au premier démarrage sans jeu, choisissez un jeu dans la fenêtre proposée. Handbook installe sa source et rend les autres packs de cette source disponibles.

[Advanced Canvas](https://github.com/Developer-Mike/obsidian-advanced-canvas) est facultatif ; il sert aux snippets Iceberg et Mountain.

## Ajouter ou mettre à jour un jeu

1. Ouvrez **Réglages → Handbook → Schema sources → Add source**.
2. Saisissez le dépôt GitHub public sous la forme `propriétaire/dépôt`.
3. Choisissez la dernière release, un tag ou une branche, puis cliquez **Save and check**.
4. Sélectionnez le pack installé dans **Game mode**. Plus tard, cliquez **Check for update** sur la ligne de sa source pour vérifier et installer une nouvelle release ou révision. Si la source suit un tag fixe, utilisez **Edit** pour choisir un autre tag.

Sous **Game mode**, **Handbook release** indique la version du plugin et du schéma embarqué ; **Active game pack** indique la version du pack et la release ou révision de sa source installée dans le coffre. Mettez le plugin à jour avec BRAT ; vérifiez la source du pack avec **Check for update**. Le contrôle **Validate installed packs**, dans **Advanced**, vérifie les fichiers locaux sans télécharger de mise à jour.

Handbook lit `handbook.json`, valide les `pack.json` annoncés et installe leurs ressources déclarées. L'installation remplace le catalogue de cette source d'un seul coup. La recherche réseau ne démarre qu'après une action explicite d'installation ou de vérification. Les notes, packs personnels et préférences restent dans le coffre.

## Régler l'affichage

Dans **Réglages → Handbook**, choisissez **Game mode** puis **Colour scheme**. *Follow Obsidian* suit le thème du coffre ; les modes clair et sombre peuvent être forcés. **Theme the workspace** applique aussi les couleurs au cadre d'Obsidian. Le changement de jeu met les notes ouvertes à jour sans rechargement.

Certains packs offrent des variantes supplémentaires dans les réglages du jeu. Les modes de lecture en deux colonnes peuvent être désactivés pour une note avec `adrenaline-one-column` ou `pbta-one-column` dans ses `cssclasses` :

```yaml
---
cssclasses:
  - adrenaline-one-column
---
```

## Personnaliser sans modifier le pack

Placez `overrides.json` dans `<configDir>/handbook/` (habituellement `.obsidian/handbook/`). Il ne change que les propriétés CSS indiquées :

```json
{
  "base": { "note": { "--h1-size": "2.4em" } },
  "dark": { "note": { "--background-primary": "#1B1B1F" } }
}
```

`base` s'applique aux deux thèmes ; `light` et `dark` ne s'appliquent que dans leur thème. À côté de `note`, `workspace` cible les couleurs du cadre. Rechargez ce fichier avec la commande **Reload illustrations and personal overrides** ou le bouton **Reload** des réglages. Une valeur invalide est signalée et ignorée sans perdre les autres valeurs.

Pour un fond propre à une note, référencez une image du coffre dans ses propriétés :

```yaml
background-image: "[[Assets/paper.webp]]"
background-position: center top
background-size: cover
background-repeat: no-repeat
background-opacity: 0.2
```

L'image remplace la texture de la page en aperçu en direct et en lecture. `background-position` accepte `left`, `center`, `right`, `top`, `bottom` ; `background-size` accepte `cover`, `contain`, `auto` ; `background-repeat` accepte `no-repeat`, `repeat`, `repeat-x`, `repeat-y` ; `background-opacity` va de `0` à `1`. Supprimez la propriété pour retrouver le fond du jeu.

## Illustrations, polices et diagnostic

Les images et polices d'un jeu proviennent du pack et de ses ressources déclarées. Dans **Illustrations**, **Check files** relit les fichiers après leur ajout, sans recharger Obsidian. Si une ressource manque, le texte reste lisible et le rendu emploie un cadre ou une police de repli.

Si un jeu manque, vérifiez sa présence dans **Schema sources** et sa sélection dans **Game mode**. Si seules les images manquent, vérifiez **Illustrations**. Les ressources du coffre ne sont pas copiées dans le package Handbook.
