# d4g-ci

Les workflows GitHub Actions communs aux projets Data For Good : au lieu de recopier une CI d'un dépôt à l'autre, chaque projet appelle ces briques en quelques lignes.

Les paramètres sont décrits dans les `inputs` de chaque fichier. Un exemple complet est dans [d4g-project-template](https://github.com/dataforgoodfr/d4g-project-template/tree/main/.github/workflows).

```yaml
jobs:
  backend:
    uses: dataforgoodfr/d4g-ci/.github/workflows/ci-python.yml@5c1b107338feae8fd0fb579c0e4b8e37744ce78d # v0.3.0
    with:
      working-directory: backend

  deploy:
    needs: [backend]
    if: github.event_name == 'push'
    uses: dataforgoodfr/d4g-ci/.github/workflows/cd-clever-cloud.yml@5c1b107338feae8fd0fb579c0e4b8e37744ce78d # v0.3.0
    with:
      environment: prod
    secrets:
      CLEVER_TOKEN: ${{ secrets.CLEVER_TOKEN }}
      CLEVER_SECRET: ${{ secrets.CLEVER_SECRET }}
```

## Clever Cloud

L'application Clever doit recevoir son code par `git push`, pas par l'intégration GitHub de Clever Cloud. Une application créée depuis GitHub a pour adresse de déploiement le dépôt GitHub lui-même : le job échoue avec `Invalid username or token`. On la crée donc avec la CLI (`clever create <nom> --type docker --org <orga> --region par`) ou, dans la console, sans choisir de dépôt GitHub. Une application déjà liée à GitHub ne se délie pas : on en crée une nouvelle, on y reporte les variables, les add-ons (`clever service link-addon`) et les domaines, puis on supprime l'ancienne. Elle ne se redéploie plus alors qu'à travers ce workflow.

Créer un environnement GitHub par application Clever (*Settings > Environments*), avec le même nom que `environment`, et dans chacun la variable `CLEVER_APP_ID`. Un projet qui déploie plusieurs applications (une API et un site, par exemple) a un environnement par application.

`CLEVER_TOKEN` et `CLEVER_SECRET` sont des secrets du dépôt ou de l'organisation, pas de l'environnement : le job appelant n'a pas d'environnement, il ne lit donc pas ses secrets et ne peut pas les passer au workflow, qui les exige. Ils doivent être passés explicitement, comme dans l'exemple. On les obtient avec `clever login`, dans `~/.config/clever-cloud/clever-tools.json` ; mieux vaut un compte dédié au déploiement qu'un compte personnel.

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
