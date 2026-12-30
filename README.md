# Quickguide til DOTE 2.0

<!-- usage note: do not edit this section -->

[![HTML Manuscript](https://img.shields.io/badge/manuscript-HTML-blue.svg)](https://codeslayer84.github.io/DOTEQUICK/)
[![PDF Manuscript](https://img.shields.io/badge/manuscript-PDF-blue.svg)](https://codeslayer84.github.io/DOTEQUICK/Quickguide%20til%20DOTE%202.0.pdf)
[![GitHub Actions Status](https://github.com/codeslayer84/DOTEQUICK/workflows/Manubot/badge.svg)](https://github.com/codeslayer84/DOTEQUICK/actions)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23417099.svg)](https://doi.org/10.5281/zenodo.23417099)

## Om guiden

En dansk quickguide til [DOTE](https://www.dote.aau.dk) (Distributed Open Transcription Environment).
Guiden er *permanent beta* og bliver opdateret løbende.

Den nyeste version ligger altid her:

+ **HTML** – <https://codeslayer84.github.io/DOTEQUICK/>
+ **PDF** – <https://codeslayer84.github.io/DOTEQUICK/Quickguide%20til%20DOTE%202.0.pdf>

Citér guiden med DOI'en [10.5281/zenodo.23417099](https://doi.org/10.5281/zenodo.23417099), som altid peger på den nyeste udgivne version.
Hver GitHub-release (fx `v1.2`) bygger PDF'en og udgiver den automatisk på Zenodo som en ny version (se [`.github/workflows/zenodo-release.yaml`](.github/workflows/zenodo-release.yaml)).

Forslag til forbedringer modtages gerne som [issues](https://github.com/codeslayer84/DOTEQUICK/issues), pull requests eller på mail til <jdavidsen@ikk.aau.dk>.

## Sådan redigerer du

Teksten ligger som Markdown i [`content`](content), én fil per afsnit:

| Fil | Indhold |
|---|---|
| `content/metadata.yaml` | Titel, forfattere, sprog |
| `content/01.forord.md` | Forord |
| `content/10.installer.md` | Installer DOTE og aktiver licens |
| `content/20.interface-top.md` | Top bjælken |
| `content/30.paneler.md` | Panelerne |
| `content/40.nyt-projekt.md` | Start nyt projekt |
| `content/45.sync-codes.md` | Sync-codes og video-cues |
| `content/50.importer-eksporter.md` | Import og eksport |
| `content/55.samarbejde.md` | Samarbejd og merge transskriptioner |
| `content/60.tips.md` | Tips og tricks |
| `content/80.versionshistorik.md` | Versionshistorik |
| `content/manual-references.json` | Referencer der ikke kan slås op automatisk |
| `content/images/` | Skærmbilleder |

### Ny version

1. Hæv `guide_version` i `content/metadata.yaml` (fx `"1.4"`) og skriv hvad der er nyt øverst i `content/80.versionshistorik.md`.
2. Push til `main`.
3. Lav en release med samme nummer: `gh release create v1.4 -R codeslayer84/DOTEQUICK --title "Quickguide til DOTE 2.0 v1.4" --notes "..."`

Releasen udgives automatisk på Zenodo med PDF'en. Passer release-tagget ikke med `guide_version`, så stopper workflowet før Zenodo.
Læsere kan følge nye versioner via [RSS](https://github.com/codeslayer84/DOTEQUICK/releases.atom).

Hvert push til `main` bygger guiden via GitHub Actions og lægger HTML/PDF på `gh-pages`-branchen.
Se [`USAGE.md`](USAGE.md) for Manubots Markdown-syntaks (figurer, citationer m.m.).

## Manubot

Guiden er bygget med [Manubot](https://manubot.org/), som er en workflow til at skrive manuskripter i Markdown med automatisk build og versionering.
Skabelonen kommer fra [manubot/rootstock](https://github.com/manubot/rootstock); se [`SETUP.md`](SETUP.md) for teknisk opsætning.
Skabelonen kan opdateres med:

```sh
git fetch rootstock main
git merge rootstock/main
```

## Licens

Se [`LICENSE.md`](LICENSE.md). Medmindre andet er angivet, er teksten under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
