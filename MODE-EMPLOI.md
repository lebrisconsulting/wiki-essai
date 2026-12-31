# Dépôt de connaissance

Modèle à copier dans un dépôt **privé**, un par périmètre d'accès : git ne filtre pas page par page. Le code reste dans wikiIA.

| Dossier | Contenu |
| --- | --- |
| `knowledge/` | Les pages, avec leur `index.md` |
| `raw/` | Les documents d'origine |
| `packs/` | Les packs du domaine |

## Réglages, une seule fois

1. **Offre GitHub.** Un dépôt privé ne peut protéger `main` qu'avec une offre payante. Sans protection, toute personne qui peut écrire peut fabriquer une validation.
2. **Robot.** Créer une application GitHub, avec les droits `Contents: write`, `Pull requests: read` et `Metadata: read`. L'installer sur ce dépôt seulement. Mettre son numéro dans la variable `VALIDATION_APP_ID` et sa clé dans le secret `VALIDATION_APP_KEY`.
3. **Agents.** Leur donner une autre identité, qui ouvre les pull requests, sans droit de passer outre les règles. Un agent qui utilise le compte d'une personne peut approuver à sa place, et le robot ne verrait pas la différence. `proposer.yml` ouvre la pull request de toute branche `proposition/...` avec une seconde application GitHub : droits `Contents: read` et `Pull requests: write`, variable `AGENT_APP_ID`, secret `AGENT_APP_KEY`.
4. **Règles de `main`.** Exiger une pull request, une approbation, l'annulation des approbations à chaque nouveau commit, une branche à jour avec `main` et la réussite de `controle`. Interdire la suppression et la réécriture. Seul le robot peut passer outre.
5. **Version et accès.** Remplacer `REMPLACER_PAR_UN_COMMIT` par un commit de wikiIA dans `controle.yml` et `validation.yml`. Le dépôt wikiIA est privé : y ajouter une clé de déploiement en lecture seule, et mettre sa partie privée dans le secret `WIKIIA_DEPLOY_KEY` de ce dépôt. Sans elle, `controle` et le robot échouent dès l'installation.
6. **Workflows.** Relire toute proposition qui touche `.github/` : elle pourrait affaiblir ces contrôles.

Les questions de `packs/*/questions.yaml` ont des réponses figées, faites pour l'exemple. `controle` ne les rejoue pas : chaque import validé change les réponses.

## Usage

1. Un agent importe un document et pousse une branche `proposition/...` : la pull request s'ouvre seule.
2. Une personne lit les pages et leurs passages, puis approuve et fusionne.
3. Le robot inscrit son approbation dans `verified`, avec l'empreinte du contenu approuvé.

Une approbation compte si elle porte sur le dernier commit, précède la fusion et vient d'une personne qui peut écrire et n'a pas ouvert la proposition. Sinon, les pages restent en attente. Pour les revalider, les proposer de nouveau avec un `generated.at` plus récent.

Deux propositions correctes peuvent se contredire une fois fusionnées. `controle` le cherche avant la fusion, et le robot après. Ils échouent en citant les deux faits, et la page reste en attente : une personne choisit, dans une nouvelle proposition.

Si le robot échoue après une fusion, corriger la cause, puis lancer `validation` à la main depuis l'onglet Actions avec le commit de fusion. Relancer l'ancienne exécution reprendrait l'ancien workflow.
