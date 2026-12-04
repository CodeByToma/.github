# Guide de déploiement CodeByToma

## Déploiement

Ce dépôt `.github` fournit un **workflow réutilisable** que chaque projet de l'organisation CodeByToma peut appeler pour se déployer sur le VPS.

### Ce que fait le workflow

1. **Build** : GitHub Actions construit l'image Docker (jamais sur le VPS), avec Buildx et le cache GitHub.
2. **Push** : l'image part sur `ghcr.io/<propriétaire>/<dépôt>` en minuscules, tags `:latest` et `:<sha>`.
3. **Copie** : `docker-compose.prod.yml` et `deploy/scripts/` sont envoyés par SCP dans `/opt/<app_name>/`.
4. **Lancement** : une connexion SSH exécute uniquement `sudo /opt/<app_name>/deploy/scripts/remote-deploy.sh` (après `chmod +x` sur les scripts).

### Prérequis côté projet

Dans le dépôt à déployer, tu dois avoir au minimum :

- un `Dockerfile` (ou un autre chemin passé via l'entrée `dockerfile`)
- un `docker-compose.prod.yml`
- un dossier `deploy/scripts/` avec au moins `remote-deploy.sh`

### Secrets d'organisation

Les secrets `VPS_HOST`, `VPS_USER` et `VPS_SSH_KEY` sont définis au niveau de l'organisation. Chaque projet les transmet avec `secrets: inherit` — **aucun secret dans le code**.

Le VPS est déjà connecté à `ghcr.io` (`sudo docker login` fait une fois à la main) : le workflow ne met jamais de token GHCR dans une commande SSH.

### Utiliser le modèle Actions

1. Dans ton dépôt, onglet **Actions** → choisir le modèle **Deploy VPS**.
2. GitHub crée `.github/workflows/deploy-vps.yml` qui appelle  
   `CodeByToma/.github/.github/workflows/deploy-vps.yml@main`.
3. Par défaut, `app_name` = nom du dépôt (dossier `/opt/<nom>/` sur le VPS).
4. Un push sur `main` (ou un lancement manuel `workflow_dispatch`) déclenche le déploiement.

### Appel manuel (sans le modèle)

```yaml
name: Deploy VPS

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  deploy:
    uses: CodeByToma/.github/.github/workflows/deploy-vps.yml@main
    with:
      app_name: mon-app
      # dockerfile: Dockerfile          # facultatif
      # build_args: |                   # facultatif
      #   MON_ARG=valeur
    secrets: inherit
```

### Entrées disponibles

| Entrée | Obligatoire | Défaut | Rôle |
| --- | --- | --- | --- |
| `app_name` | oui | — | Nom du dossier dans `/opt` sur le VPS |
| `dockerfile` | non | `Dockerfile` | Chemin du Dockerfile |
| `build_args` | non | (vide) | Arguments multi-lignes passés au build Docker |
