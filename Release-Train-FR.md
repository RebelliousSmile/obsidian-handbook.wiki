# Train de release des schémas

[English](https://github.com/RebelliousSmile/obsidian-handbook/wiki/Release-Train-EN) · [Accueil](https://github.com/RebelliousSmile/obsidian-handbook/wiki)

## Quand utiliser cette procédure

Utilisez-la lorsqu'un changement de contrat ou de présentation dans `schema-pbta`, `schema-adrenaline` ou `schema-in-the-mist` doit être adopté par Handbook et Lantern. La CI du fournisseur vérifie la proposition sur PR et sur `main`. La publication d'une candidate, les preuves des deux consommateurs et la promotion finale sont des actions distinctes.

Cette page décrit le processus, sans version courante. Pour une exécution donnée, les tags, SHA, URLs et SRI proviennent de la release candidate, des commits des consommateurs et du manifeste du fournisseur.

## Préparer le train

- Disposer des droits nécessaires pour publier la candidate et lancer le train dans le dépôt fournisseur.
- Fusionner le changement de schéma dans `main` après validation de sa CI. La version du package doit correspondre au tag final prévu `vX.Y.Z`.
- Prévoir un tag candidat `vX.Y.Z-rc.N` et relever le SHA complet du commit fournisseur.
- Prévoir des commits Handbook et Lantern accessibles au train. Ils doivent épingler **la même archive candidate**.

## Procédure

1. **Publier une archive candidate.** Lancez le workflow du fournisseur depuis `main` avec le tag candidat. Attendez que la release candidate soit publiée. Relevez son URL canonique `https://github.com/RebelliousSmile/<fournisseur>/releases/download/vX.Y.Z-rc.N/<fournisseur>-X.Y.Z.tgz`, son SHA-256 et son SRI SHA-512. L'archive doit porter la version finale prévue dans son nom.
2. **Préparer Handbook.** Mettez cette URL dans `package.json` et dans `pnpm-lock.yaml`, avec son SRI. Conservez les autres pins de schémas. Exécutez `pnpm install --frozen-lockfile`, `pnpm check` et les assertions liées au schéma modifié. Commitez, poussez, puis relevez le SHA complet avec `git rev-parse HEAD`.
3. **Préparer Lantern.** Faites adopter la même URL candidate et le même SRI, exécutez ses contrôles, puis publiez son commit. Relevez son SHA complet.
4. **Renseigner le manifeste du fournisseur.** Inscrivez la candidate et les deux SHA de consommateurs. Utilisez le format exact du fournisseur : PbtA et Adrenaline transmettent à Handbook un manifeste `protocol: 1` ; Mist lui transmet un manifeste avec `candidate` et `consumer`. Les champs et chemins du manifeste fournisseur sont décrits dans son README.
5. **Lancer les preuves.** Utilisez l'entrée du tableau ci-dessous. Le train extrait les deux commits déclarés, effectue une installation gelée et appelle `release-train:assert` dans chaque consommateur. Conservez les preuves produites.
6. **Promouvoir les mêmes octets.** Une fois les deux preuves réussies, utilisez l'entrée « Promotion » du tableau. Vérifiez que l'archive finale sous `vX.Y.Z` a le même SHA-256 et le même SRI que la candidate. Ne reconstruisez pas le package pour la finale.
7. **Adopter la finale.** Dans Handbook et Lantern, remplacez l'URL candidate par l'URL canonique finale, puis vérifiez l'installation et les contrôles. La release Handbook exige `node tools/assert-consumer-schema-pins.mjs --final` : aucun pin RC ou asset `candidate.tgz` ne peut être publié.

Enregistrez l'archive téléchargée sous `candidate.tgz`, puis calculez ses deux empreintes :

```sh
node -e "const fs=require('node:fs');const crypto=require('node:crypto');const bytes=fs.readFileSync(process.argv[1]);console.log('sha256='+crypto.createHash('sha256').update(bytes).digest('hex'));console.log('integrity=sha512-'+crypto.createHash('sha512').update(bytes).digest('base64'))" candidate.tgz
```

Comparez le SHA-256 au checksum publié par le fournisseur et le SRI à la résolution du lockfile. La vérification de l'archive finale doit donner les mêmes valeurs.

| Fournisseur | Candidate | Preuves | Promotion |
| --- | --- | --- | --- |
| [PbtA](https://github.com/RebelliousSmile/schema-pbta#readme) | Actions → [Publish candidate](https://github.com/RebelliousSmile/schema-pbta/actions/workflows/publish-candidate.yml) : `tag`, SHA complet `commit` | Commiter le manifeste ; Actions → [Release train](https://github.com/RebelliousSmile/schema-pbta/actions/workflows/release-train.yml) : `provider_commit`, `config` | Actions → [Release](https://github.com/RebelliousSmile/schema-pbta/actions/workflows/release.yml) : mode `promote` |
| [Adrenaline](https://github.com/RebelliousSmile/schema-adrenaline#readme) | Actions → [Publish candidate](https://github.com/RebelliousSmile/schema-adrenaline/actions/workflows/publish-candidate.yml) : `tag` | Commiter le manifeste ; Actions → [Release train](https://github.com/RebelliousSmile/schema-adrenaline/actions/workflows/release-train.yml) : `manifest` | Actions → [Release contract](https://github.com/RebelliousSmile/schema-adrenaline/actions/workflows/release.yml) : tag final |
| [Mist](https://github.com/RebelliousSmile/schema-in-the-mist#readme) | Actions → [Publish candidate archive](https://github.com/RebelliousSmile/schema-in-the-mist/actions/workflows/release-candidate.yml) : `tag` | `npm run release-train:assert -- release-trains/vX.Y.Z.json` | `npm run release-train:promote -- release-trains/vX.Y.Z.json --evidence <provenance.json>` |

## Vérifier et reprendre après un échec

- **Archive absente ou URL redirigée dans le lockfile :** attendez la publication de l'asset versionné et épinglez l'URL GitHub `/releases/download/…`, jamais l'URL temporaire de stockage.
- **Empreinte différente :** arrêtez le train. Une modification des octets exige une nouvelle candidate et de nouvelles preuves.
- **Preuve consommateur échouée :** corrigez le consommateur, publiez un nouveau commit et remplacez son SHA dans le manifeste avant de relancer le train.
- **Preuve de l'hôte manquante :** utilisez le runner et la préparation d'Obsidian prévus par le fournisseur ; le contrôle local seul ne remplace pas la preuve demandée par le train.
- **Promotion refusée :** vérifiez les deux preuves, le manifeste et l'identité des octets. Ne substituez pas une autre archive à celle qui a été prouvée.

La convergence est terminée seulement lorsque la finale est publiée, que ses octets correspondent à la candidate prouvée et que les consommateurs ont adopté leurs pins finaux.
