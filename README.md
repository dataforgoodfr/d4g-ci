# d4g-ci

Les workflows GitHub Actions communs aux projets Data For Good : au lieu de recopier une CI d'un dépôt à l'autre, chaque projet appelle ces briques en quelques lignes.

Les paramètres sont décrits dans les `inputs` de chaque fichier. Un exemple complet est dans [d4g-project-template](https://github.com/dataforgoodfr/d4g-project-template/tree/main/.github/workflows).

```yaml
jobs:
  backend:
    uses: dataforgoodfr/d4g-ci/.github/workflows/ci-python.yml@16be6bb812aae5095ecdc73a4f201da29696aab4 # v0.1.0
    with:
      working-directory: backend

  deploy:
    needs: [backend]
    if: github.event_name == 'push'
    uses: dataforgoodfr/d4g-ci/.github/workflows/cd-clever-cloud.yml@16be6bb812aae5095ecdc73a4f201da29696aab4 # v0.1.0
    with:
      environment: prod
    secrets:
      CLEVER_TOKEN: ${{ secrets.CLEVER_TOKEN }}
      CLEVER_SECRET: ${{ secrets.CLEVER_SECRET }}
```

## Clever Cloud

Créer un environnement GitHub par environnement Clever (*Settings > Environments*), avec le même nom que `environment`. Dans chacun : la variable `CLEVER_APP_ID` et les secrets `CLEVER_TOKEN` et `CLEVER_SECRET`. Les secrets doivent être passés explicitement par le job appelant, comme dans l'exemple.

Pour revenir à une version précédente, Clever Cloud refuse par défaut de déployer un commit qui n'est pas un descendant de celui déjà déployé. Le job appelant passe alors `force: true`, par exemple depuis un `workflow_dispatch` lancé sur le tag de la version voulue :

```yaml
on:
  workflow_dispatch:
    inputs:
      force:
        description: Revenir à une version précédente
        type: boolean
        default: false

jobs:
  deploy:
    uses: dataforgoodfr/d4g-ci/.github/workflows/cd-clever-cloud.yml@<sha> # vX.Y.Z
    with:
      environment: prod
      force: ${{ inputs.force || false }}
    secrets:
      CLEVER_TOKEN: ${{ secrets.CLEVER_TOKEN }}
      CLEVER_SECRET: ${{ secrets.CLEVER_SECRET }}
```
