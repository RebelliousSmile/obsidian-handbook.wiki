# Schema release train

[Français](https://github.com/RebelliousSmile/obsidian-handbook/wiki/Release-Train-FR) · [Home](https://github.com/RebelliousSmile/obsidian-handbook/wiki)

## When to use this procedure

Use this procedure when a contract or presentation change in `schema-pbta`, `schema-adrenaline`, or `schema-in-the-mist` must be adopted by Handbook and Lantern. Provider CI checks the proposal on pull requests and on `main`. Publishing a candidate, proving it in both consumers, and promoting the final archive are separate actions.

This page describes the process without naming a current release. For each run, obtain tags, commit SHAs, URLs, and SRI values from the published candidate, the consumer commits, and the provider manifest.

## Prerequisites

- Have permission to publish a candidate and run the train in the provider repository.
- Merge the schema change into `main` after its CI passes. The package version must match the intended final tag `vX.Y.Z`.
- Choose a candidate tag `vX.Y.Z-rc.N` and record the full provider commit SHA.
- Prepare Handbook and Lantern commits that the train can fetch. Both must pin **the same candidate archive**.

## Procedure

1. **Publish a candidate archive.** Run the provider workflow from `main` with the candidate tag. Wait for the candidate release. Record its canonical URL `https://github.com/RebelliousSmile/<provider>/releases/download/vX.Y.Z-rc.N/<provider>-X.Y.Z.tgz`, SHA-256, and SHA-512 SRI. The archive filename must contain the intended final version.
2. **Prepare Handbook.** Put the URL in `package.json` and `pnpm-lock.yaml` with the published SRI. Keep the other schema pins fixed. Run `pnpm install --frozen-lockfile`, `pnpm check`, and assertions relevant to the changed schema. Commit, push, and record the full SHA with `git rev-parse HEAD`.
3. **Prepare Lantern.** Adopt the same candidate URL and SRI, run its checks, then publish its commit. Record the full SHA.
4. **Fill the provider manifest.** Record the candidate and both consumer commit SHAs. Use the provider's exact format: PbtA and Adrenaline send Handbook a `protocol: 1` manifest; Mist sends a manifest with `candidate` and `consumer`. The provider README defines its own manifest fields and paths.
5. **Run consumer proofs.** Use the table below. The train checks out both declared commits, performs frozen installs, and invokes each consumer's `release-train:assert` interface. Keep the resulting evidence.
6. **Promote the same bytes.** Once both proofs pass, use the promotion entry in the table. Verify that the final archive under `vX.Y.Z` has the same SHA-256 and SRI as the candidate. Do not rebuild the package for the final release.
7. **Adopt the final archive.** In Handbook and Lantern, replace the candidate URL with the canonical final URL and rerun installation and checks. Handbook release requires `node tools/assert-consumer-schema-pins.mjs --final`: neither an RC pin nor a `candidate.tgz` asset may ship.

Save the downloaded archive as `candidate.tgz`, then calculate both digests:

```sh
node -e "const fs=require('node:fs');const crypto=require('node:crypto');const bytes=fs.readFileSync(process.argv[1]);console.log('sha256='+crypto.createHash('sha256').update(bytes).digest('hex'));console.log('integrity=sha512-'+crypto.createHash('sha512').update(bytes).digest('base64'))" candidate.tgz
```

Compare SHA-256 with the provider's published checksum and SRI with the lockfile resolution. The final archive must produce the same values.

| Provider | Candidate | Proofs | Promotion |
| --- | --- | --- | --- |
| [PbtA](https://github.com/RebelliousSmile/schema-pbta#readme) | Actions → [Publish candidate](https://github.com/RebelliousSmile/schema-pbta/actions/workflows/publish-candidate.yml): `tag`, full `commit` SHA | Commit the manifest; Actions → [Release train](https://github.com/RebelliousSmile/schema-pbta/actions/workflows/release-train.yml): `provider_commit`, `config` | Actions → [Release](https://github.com/RebelliousSmile/schema-pbta/actions/workflows/release.yml): `promote` mode |
| [Adrenaline](https://github.com/RebelliousSmile/schema-adrenaline#readme) | Actions → [Publish candidate](https://github.com/RebelliousSmile/schema-adrenaline/actions/workflows/publish-candidate.yml): `tag` | Commit the manifest; Actions → [Release train](https://github.com/RebelliousSmile/schema-adrenaline/actions/workflows/release-train.yml): `manifest` | Actions → [Release contract](https://github.com/RebelliousSmile/schema-adrenaline/actions/workflows/release.yml): final tag |
| [Mist](https://github.com/RebelliousSmile/schema-in-the-mist#readme) | Actions → [Publish candidate archive](https://github.com/RebelliousSmile/schema-in-the-mist/actions/workflows/release-candidate.yml): `tag` | `npm run release-train:assert -- release-trains/vX.Y.Z.json` | `npm run release-train:promote -- release-trains/vX.Y.Z.json --evidence <provenance.json>` |

## Verify and recover

- **Archive missing or lockfile points to a redirect:** wait for the versioned asset and pin the GitHub `/releases/download/…` URL, never a temporary storage URL.
- **Digest mismatch:** stop the train. Changed bytes require a new candidate and new proofs.
- **Consumer proof failed:** fix that consumer, publish a new commit, and replace its SHA in the manifest before rerunning the train.
- **Host proof missing:** use the runner and Obsidian setup required by the provider; local checks do not replace the host proof required by the train.
- **Promotion rejected:** verify both proofs, the manifest, and the archive bytes. Do not substitute another archive for the one that was proven.

Convergence is complete only after the final archive is published, its bytes match the proven candidate, and consumers have adopted their final pins.
