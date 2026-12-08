# Table maîtresse des EIA

*[English](README.md)*

Toutes les évaluations de l'incidence algorithmique (EIA) publiées sur le Portail
du gouvernement ouvert, reconstituées en tables liées et analysables : les
systèmes évalués, chaque soumission, chaque réponse donnée et le questionnaire
lui-même dans toutes ses versions. Les tables sont mises à jour chaque semaine
et publiées dans ce dépôt pour les outils de production de rapports comme
Power BI.

> **Statut : prototype de travail.** Il s'agit d'un projet de travail d'une
> équipe du Secrétariat du Conseil du Trésor du Canada (SCT), en cours de
> développement. Ce n'est pas une publication officielle du SCT. Le
> [Portail du gouvernement ouvert](https://ouvert.canada.ca/) demeure la source
> faisant autorité pour chaque EIA; en cas d'écart entre ce dépôt et le portail,
> c'est le portail qui fait foi. Les chiffres présentés ici peuvent changer d'une
> version à l'autre à mesure que les méthodes s'améliorent.

## Table des matières

- [Raison d'être](#raison-dêtre)
- [Utiliser les données](#utiliser-les-données)
- [Bien interpréter les données](#bien-interpréter-les-données)
- [Construction des tables](#construction-des-tables)
- [Exécuter le traitement vous-même](#exécuter-le-traitement-vous-même)
- [Apporter des modifications](#apporter-des-modifications)
- [Organisation du dépôt](#organisation-du-dépôt)
- [Commentaires](#commentaires)
- [Licence](#licence)

## Raison d'être

Les institutions fédérales remplissent une EIA en vertu de la
[Directive sur la prise de décisions automatisée](https://www.tbs-sct.canada.ca/pol/doc-fra.aspx?id=32592)
et la publient sur le Portail du gouvernement ouvert. Chacune est publiée
séparément, sous forme de fichier JSON, de PDF ou des deux, selon l'une des dix
versions d'un questionnaire dont les questions ont été ajoutées, reformulées,
renumérotées et retirées au fil du temps. Pour répondre à des questions comme
« combien de systèmes sont de niveau 3? » ou « quelles questions les ministères
laissent-ils sans réponse? », il fallait lire les évaluations une à une.

Ce dépôt transforme cet ensemble en un jeu de tables unique et cohérent,
entièrement dérivé des sources publiées, sans aucune saisie manuelle.

## Utiliser les données

Les tables se trouvent dans [`published/`](published/), un fichier CSV par table.

**Dirigez vos outils de rapport vers l'adresse brute du fichier**, et non vers la
page qu'affiche GitHub pendant la navigation :

```
https://raw.githubusercontent.com/CPDI-CPDI/test/main/published/<table>.csv
```

- **Commencez par [`_manifest.csv`](published/_manifest.csv).** Il énumère
  chaque table avec sa version de schéma, ses colonnes et son nombre de lignes.
  Si la version de schéma change, la structure des tables a changé.
- **[`_last_run.txt`](published/_last_run.txt)** indique l'heure de la dernière
  mise à jour, pour afficher une date « données en date du » dans un rapport.
- **[`published/README.md`](published/README.md)** (en anglais) énumère chaque
  table et fournit du code Power Query prêt à l'emploi.

Les fichiers sont encodés en UTF-8, sans indicateur d'ordre des octets. Les
réponses rédigées contiennent des sauts de ligne dans des champs entre
guillemets; le lecteur CSV doit donc respecter les guillemets. Dans Power Query,
réglez `QuoteStyle = QuoteStyle.Csv`, sans quoi une même réponse est répartie
sur plusieurs lignes, sans aucun message d'erreur.

### Principales tables

| Table | Une ligne par | Utilisation |
|---|---|---|
| `systems` | système évalué (un dossier du portail) | dénombrer les systèmes et les ministères, niveau d'incidence actuel |
| `submissions` | EIA soumise pour un système | notes, niveaux d'incidence, versions, dates |
| `answers` | réponse donnée dans une soumission | points, texte des réponses, tendances des réponses |
| `question_coverage` | question du questionnaire d'une soumission | question affichée ou non, avec ou sans réponse; taux de non-réponse |
| `questions` | question, suivie d'une version à l'autre | identité stable des questions |
| `question_map` | question dans une version du questionnaire | libellé, points possibles, embranchements, section |
| `question_changes` | question à chaque version du questionnaire | questions ajoutées, retirées, reformulées ou dont la notation a changé |
| `catalog_versions` | version du questionnaire | notes maximales, nombre de questions |
| `submission_mitigation_areas` | domaine d'atténuation dans une soumission | consultation, qualité des données, équité procédurale, protection des renseignements personnels |

Les noms des tables et des colonnes sont en anglais, comme dans les fichiers.

### Liens entre les tables

| Clé | Relie |
|---|---|
| `og_record_id` | `systems` ↔ `submissions` ↔ `og_records` |
| `submission_id` | `submissions` ↔ `answers`, `question_coverage`, `submission_mitigation_areas` |
| `catalog_version` + `field_name` | `answers`, `question_coverage`, `question_options` ↔ `question_map` |
| `question_uid` | `question_map` ↔ `questions`, `question_changes` |
| `catalog_version` | `submissions`, `question_map` ↔ `catalog_versions` |

## Bien interpréter les données

- **Les notes suivent les règles de la Directive.** La note actuelle correspond à
  la note d'incidence brute, réduite de 15 % lorsque la note d'atténuation
  atteint 80 % de son maximum. Les niveaux d'incidence I à IV couvrent
  respectivement jusqu'à 25 %, 50 %, 75 % et 100 % de la note brute maximale de
  la version.
- **Chaque note est vérifiée par rapport à ce qui a été publié.** Lorsqu'un PDF
  de résultats a été publié avec un fichier JSON, la version et les notes du PDF
  l'emportent : un fichier JSON peut conserver la version dans laquelle
  l'évaluation a été commencée, tandis que le PDF indique la version qui a
  produit le résultat publié. La colonne `version_source` précise laquelle
  s'applique.
- **Les évaluations publiées uniquement en PDF sont incluses** dès que leurs
  notes recalculées correspondent à celles qui y sont imprimées
  (`source_format = PDF`).
- **Un système peut compter plusieurs soumissions.** Filtrez sur
  `submissions[is_current] = "Y"` pour ne compter chaque système qu'une fois.
- **Les questions ne sont pas toutes présentées à tous les ministères.** Les
  questions de suivi dépendent des réponses précédentes, et les questions
  d'atténuation des phases de conception et de mise en œuvre sont des
  solutions de rechange. Une absence de réponse ne compte comme une question
  sautée que lorsque `question_coverage[shown] = "Y"`.
- **Les identifiants de questions ne changent pas.** `question_uid` et
  `section_uid` sont fixés dans un registre versionné; un rapport peut donc les
  utiliser comme filtres en toute sécurité.
- **Les points possibles peuvent changer d'une version à l'autre.** Certaines
  questions valent un nombre de points différent selon la version; comparez les
  notes au sein d'une même version, ou en proportion des points possibles.

## Construction des tables

Une série de scripts Python dans [`files/`](files/) reconstruit tout à partir des
sources publiées : les dossiers d'EIA du Portail du gouvernement ouvert et les
définitions du questionnaire dans le
[dépôt du code source de l'outil d'EIA](https://github.com/canada-ca/aia-eia-js),
pour chaque version publiée.

| Étape | Script | Rôle |
|---|---|---|
| 0 | `00_selftest.py` | Vérifie la logique du traitement sur des exemples intégrés; aucune connexion requise |
| 1 | `01_enumerate_portal.py` | Recense les dossiers d'EIA du portail; télécharge les fichiers JSON et les PDF de résultats |
| 2 | `02_parse_catalogs.py` | Lit le questionnaire de chaque version publiée |
| 3 | `03_bridge_questions.py` | Relie les questions et les sections d'une version à l'autre; applique le registre; consigne les changements entre versions |
| 4 | `04_ingest_submissions.py` | Note chaque soumission JSON et la compare à son PDF de résultats |
| 6 | `06_pdf_only_triage.py` | Détermine la version du questionnaire des évaluations publiées uniquement en PDF |
| 7 | `07_extract_pdf_answers.py` | Extrait les réponses de ces PDF et les valide par rapport aux notes imprimées |
| 9 | `09_service_crosswalk.py` | Relie les systèmes au Répertoire des services du GC (facultatif; nécessite un classeur de correspondance) |
| 5 | `05_build_workbook.py` | Assemble le classeur Excel servant à l'examen |
| 10 | `10_publish.py` | Écrit les tables publiées selon leurs contrats de colonnes fixes |
| 11 | `11_weekly_changes.py` | Compare avec l'exécution précédente; interrompt une exécution suspecte; décrit les changements |

Exécutez-les dans cet ordre : 1, 2, 3, 4, 6, 7, 9, 5, 10. L'étape 5 vient après
les étapes 7 et 9, car elle regroupe leurs résultats. L'étape 8 produit un
prototype de questionnaire mis en suspens et ne fait pas partie de l'exécution.

### Mise à jour hebdomadaire

Un flux de travail GitHub Actions
([`weekly-pipeline.yml`](.github/workflows/weekly-pipeline.yml)) s'exécute chaque
lundi à 12 h UTC :

1. Il exécute l'autovérification, puis le traitement complet.
2. Une vérification de sécurité interrompt l'exécution avant toute validation
   (« commit ») si des versions du questionnaire disparaissent, si le nombre de
   soumissions chute fortement ou si la version de schéma change.
3. Il valide les tables mises à jour et ouvre un ticket portant l'étiquette
   `new-submission` lorsque des soumissions sont ajoutées, modifiées ou retirées.

Il peut aussi être lancé manuellement à partir de l'onglet **Actions**.

## Exécuter le traitement vous-même

Il vous faut Python 3.12, `pdftotext` (de poppler-utils) et deux modules Python :

```bash
sudo apt-get install -y poppler-utils
python -m pip install openpyxl pypdf
```

Puis, à partir du dossier `files/` :

```bash
python 00_selftest.py
for step in 01_enumerate_portal 02_parse_catalogs 03_bridge_questions \
            04_ingest_submissions 06_pdf_only_triage 07_extract_pdf_answers \
            09_service_crosswalk 05_build_workbook 10_publish; do
  python "$step.py"
done
```

Les étapes 1 et 2 nécessitent un accès Internet. Les scripts fonctionnent
qu'ils se trouvent directement dans le dossier de travail ou dans un
sous-dossier `scripts/`.

## Apporter des modifications

- **L'autovérification doit réussir.** Elle s'exécute en premier à chaque mise à
  jour hebdomadaire. Ajoutez une vérification pour chaque bogue corrigé, afin
  qu'il ne réapparaisse pas.
- **Les colonnes publiées constituent un contrat.** Le fichier
  [`files/contracts.py`](files/contracts.py) fait autorité. Ajouter une colonne à
  la fin d'une table, ou ajouter une nouvelle table, est sans risque. Renommer,
  réordonner ou retirer une colonne change la version de schéma, et la mise à
  jour hebdomadaire refusera de publier le résultat. Un tel changement se fait
  et se publie manuellement.
- **Validez le registre.** [`files/registry/`](files/registry/) fixe les
  identifiants des questions et des sections. Si les règles d'appariement
  changent, le registre l'emporte quand même, et les divergences sont
  consignées dans `registry_review.csv` pour qu'une personne tranche. Pour
  corriger des identifiants délibérément, exécutez une fois
  `python 03_bridge_questions.py --rebase-registry`, examinez le résultat et
  validez-le en un seul changement.
- **Rien n'est saisi à la main.** Chaque donnée doit provenir des sources
  publiées par l'entremise des scripts, de sorte que tout le dépôt puisse être
  reconstruit à partir de zéro.

## Organisation du dépôt

```
.github/workflows/   mise à jour hebdomadaire
files/               scripts du traitement
  data/              tables intermédiaires et fichiers d'examen
  raw/               fichiers JSON et PDF téléchargés
  registry/          identifiants fixes des questions et des sections
  aia_master_table.xlsx   classeur d'examen
published/           tables destinées aux outils de rapport
```

## Commentaires

Les questions, les signalements d'erreurs dans les données et les suggestions
sont les bienvenus sous forme de [tickets GitHub](../../issues).

## Licence

- **Code :** [licence MIT](LICENSE).
- **Données :** les EIA sont publiées par les institutions fédérales sur le
  Portail du gouvernement ouvert en vertu de la
  [Licence du gouvernement ouvert – Canada](https://ouvert.canada.ca/fr/licence-du-gouvernement-ouvert-canada).
  Les tables de `published/` en sont dérivées, et la même licence s'applique.
