# ADR 006 : Déploiement local par image Docker versionnée

Date : 03/12/2026 · Auteur : MEEDamrane

## Contexte

MaintAI doit être déployable sur une machine sans installer Python ni copier le code source. La version en service doit avoir réussi la CI, inclure le même code que celui testé et pouvoir être remplacée rapidement par la version précédente.

## Options étudiées

1. Installer Python et le dépôt sur la machine cible : simple au début, mais dépendant de l'environnement local et difficile à reproduire.
2. Publier une image Docker dans GHCR et la lancer avec Docker Compose : environnement reproductible, version explicite et retour arrière rapide, au prix de Docker et d'un registre d'images.

## Décision

Chaque tag `v*` déclenche la CI, construit l'image et la publie dans GHCR. Le modèle et les données de référence sont produits par le même run sous forme d'artefact, puis placés dans `models/` et `data/` à côté du fichier `deploy/compose.yaml`.

La machine locale utilise `MAINTAI_IMAGE` dans un fichier `.env` non versionné. Une mise à jour consiste à remplacer le tag de l'image et à exécuter `docker compose pull` puis `docker compose up -d`. Le retour arrière consiste à remettre le tag précédent et à relancer les mêmes commandes.

## Conséquences

Le déploiement ne demande que Docker Desktop, Docker Compose, le fichier de composition, le `.env` et les artefacts du modèle. L'image peut être testée et identifiée précisément par son tag. Il faut toutefois conserver les anciennes images, protéger la clé API, surveiller GHCR et sauvegarder les journaux de prédictions avant de supprimer les conteneurs ou les volumes.
