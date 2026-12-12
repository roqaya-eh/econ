# Préparation du TP — GitHub Actions & SonarCloud (dépôt econ)

## 1. Avant de lancer le workflow
1. Sur `sonarcloud.io`, générez un jeton dans **My Account > Security** et copiez-le.
2. Sur GitHub (`roqaya-eh/econ`), ajoutez un secret nommé `SONAR_TOKEN` dans **Settings > Secrets and variables > Actions**.
3. Créez le projet sur SonarCloud (**With GitHub Actions**) et remplacez `VOTRE_PROJECT_KEY` et `VOTRE_ORGANIZATION` dans `sonar-project.properties`.

## 2. Commandes Git pour tester sur une branche et ouvrir une PR
```bash
git checkout -b feature/ajout-fonction
git add .
git commit -m "Ajout configuration SonarCloud et workflow GitHub Actions"
git push origin feature/ajout-fonction
```
Ensuite, ouvrez une **Pull Request** vers `main` sur GitHub et vérifiez l'onglet **Checks** ainsi que le rapport **SonarCloud**.
Test PR for SonarCloud
