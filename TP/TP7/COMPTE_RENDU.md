# Compte rendu · TP7 : intégration continue, surveillance et déploiement

**Groupe :** à compléter  ·  **Membres :** MEEDamrane  ·  **Date :** 03/12/2026

## 1. Mise en place

Le workflow se trouve à la racine du dépôt : `.github/workflows/ci.yml`.

Dernière ligne de `python -m pytest` :

```text
======================= 50 passed, 4 warnings in 53.94s =======================
```

## 2. Sprint 1 : le fichier ci.yml

```yaml
name: ci

on:
  push:
    branches: [main]
    tags: ["v*"]
  pull_request:

defaults:
  run:
    working-directory: TP/TP7

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-python@v6
        with:
          python-version: "3.11"
          cache: pip
          cache-dependency-path: TP/TP7/requirements.txt
      - run: pip install -r requirements.txt
      - run: pip install -e .
      - run: ruff check maintai tests ui
      - run: python -m maintai.dataset
      - run: python -m maintai.train
      - run: python -m pytest
      - uses: actions/upload-artifact@v6
        with:
          name: maintai-modele
          path: |
            TP/TP7/models/
            TP/TP7/data/sensors.csv

  image:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v5
      - run: docker build -t maintai:ci .
      - name: Publier l'image (tags v* seulement)
        if: startsWith(github.ref, 'refs/tags/v')
        run: |
          IMAGE=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/maintai:${GITHUB_REF_NAME}
          echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin
          docker tag maintai:ci "$IMAGE"
          docker push "$IMAGE"
```

| Question | Réponse |
|---|---|
| lien du premier run corrigé | https://github.com/MEEDamrane/CI-CD-TP7/actions/runs/47092764050 |
| durée | 1 min 33 s |
| étape en échec | `python -m pytest` |
| étapes et job « skipped » | dépôt de l'artefact et job `image` |
| tests en échec | 5 tests de `tests/test_monitoring.py`, prévus au Sprint 2 |

Si `ci.yml` reste dans `TP/TP7/.github/workflows/`, aucun workflow n'apparaît : GitHub ne découvre les workflows que dans `.github/workflows/` à la racine. Il ne faut pas fusionner une pull request rouge, car elle peut introduire une régression ou un code ne respectant pas les critères du projet.

## 3. Sprint 2 : surveiller

Format des lignes produites dans les logs de l'API :

```text
INFO POST /v1/predict 200 26.6 ms
INFO POST /v1/predict 200 23.4 ms
INFO GET /stats 200 1.4 ms
```

Réponse de `GET /stats` après la simulation :

```json
{
  "requests": 103,
  "errors": 0,
  "mean_latency_ms": 29.0,
  "by_status": {"200": 103}
}
```

| Relevés envoyés | Commande | Résultat de `python -m maintai.drift` | Code |
|---|---|---|---|
| normaux | `python -m maintai.simulate --key ...` | aucune variable en dérive | `0` |
| plus chauds | `python -m maintai.simulate --url http://127.0.0.1:8000 --key ... --n 100 --hotter 15 --seed 2` | `temperature_c`, écart `1.51`, `DÉRIVE` | `1` |

Run après le Sprint 2 : https://github.com/MEEDamrane/CI-CD-TP7/actions/runs/47094612463 — durée 2 min 10 s — **succès**.

Validation locale : Ruff réussi, dataset généré, modèle entraîné et **50 tests réussis**.

## 4. Sprint 3 : publier et déployer

Image publiée avec le tag `v0.5.0` :

```text
ghcr.io/meedamrane/maintai:v0.5.0
```

Le premier essai a échoué avec `denied` malgré un login réussi. Il fallait accorder au dépôt `CI-CD-TP7` l'accès **Write** au package GHCR, puis relancer le job. La publication a ensuite réussi.

La seconde image `ghcr.io/meedamrane/maintai:v0.5.1` a été publiée avec succès par le run https://github.com/MEEDamrane/CI-CD-TP7/actions/runs/47099930855.

Déploiement local avec Docker Desktop :

```text
deploy-api-1   ghcr.io/meedamrane/maintai:v0.5.0   Up   0.0.0.0:8000->8000/tcp
deploy-ui-1    ghcr.io/meedamrane/maintai:v0.5.0   Up   0.0.0.0:8501->8501/tcp
```

| Essai local | Adresse | Réponse |
|---|---|---|
| `GET /health` | `http://127.0.0.1:8000/health` | `{"status":"ok","model_loaded":true}` |
| Streamlit | `http://127.0.0.1:8501` | HTTP 200 |
| simulation plus chaude | `http://127.0.0.1:8000` | 100 relevés, 37 alertes |

```text
temperature_c    écart  1.51   DÉRIVE
vibration_mm_s   écart  0.01   ok
load_pct         écart  0.11   ok
runtime_hours    écart  0.06   ok
```

L'écart de température peut être plus grand sur le PC de déploiement si le journal contient une plus forte proportion de relevés chauds. La moyenne courante s'éloigne alors davantage de la référence.

| Étape | `MAINTAI_IMAGE` | Version `/docs` | Durée |
|---|---|---|---|
| version 1 | `ghcr.io/meedamrane/maintai:v0.5.0` | `0.5.0` | déploiement initial validé |
| version 2 | `ghcr.io/meedamrane/maintai:v0.5.1` | `0.5.1` | 95,9 s, téléchargement de l'image inclus |
| retour arrière | `ghcr.io/meedamrane/maintai:v0.5.0` | `0.5.0` | 7 s, image déjà en cache |

Le PC de déploiement a besoin de Docker, Docker Compose, `compose.yaml`, `.env` et d'un accès au registre si l'image est privée. Il n'a pas besoin du code Python, d'un environnement virtuel, de `pip` ou des outils d'entraînement : l'application et le modèle sont inclus dans l'image.

## 5. Comparaison

| Critère | MLflow, DVC, Docker, Actions | Kubeflow | Azure ML |
|---|---|---|---|
| Où ça tourne | PC, runner GitHub et serveur Docker | Kubernetes | cloud Azure |
| Installation ou coût | open source, infrastructure à gérer | cluster et composants à administrer | service cloud facturé |
| Expériences | MLflow | Kubeflow Metadata/Experiments | MLflow et Azure ML |
| Pipeline planifié | Actions ou ordonnanceur | Kubeflow Pipelines | Azure ML pipelines |
| Mise en service | Docker Compose | KServe/Kubernetes | endpoints managés |
| Surveillance | logs, `/stats`, prédictions et drift | métriques Kubernetes/MLOps | Azure Monitor |
| Usage pertinent | petite équipe, infrastructure simple | nombreuses équipes Kubernetes | entreprise utilisant Azure |

Pour MaintAI aujourd'hui, la chaîne actuelle est suffisante, compréhensible et peu coûteuse. Kubeflow ou Azure ML serait pertinent avec davantage de modèles, plusieurs équipes, des entraînements fréquents ou de fortes contraintes de disponibilité.

## 6. Décision : ADR 006

L'ADR `docs/adr/006-deploiement.md` retient une image versionnée publiée dans GHCR et lancée localement avec Docker Compose. Le retour arrière consiste à remettre l'ancien tag dans `MAINTAI_IMAGE`, puis à exécuter `docker compose pull` et `docker compose up -d`.

## 7. Questions de compréhension

1. **Que vérifie la CI ?** Elle vérifie le lint, la génération des données, l'entraînement, les tests et la construction de l'image dans un environnement propre. Elle ne garantit pas la qualité des données réelles, les performances en production, toute la sécurité ou le réseau de déploiement.
2. **Pourquoi publier seulement pour un tag `v*` ?** Un tag identifie une version stable. Publier chaque commit créerait trop d'images intermédiaires difficiles à gérer.
3. **D'où vient le mot de passe GHCR ?** GitHub fournit automatiquement `secrets.GITHUB_TOKEN` au workflow, avec la permission `packages: write`.
4. **`/health` est vert, mais les prédictions sont fausses : qui le voit ?** La surveillance du modèle et des données, grâce au journal des prédictions, au drift et au suivi de la qualité. `/health` vérifie seulement la disponibilité.

## 8. Rendu Git

- Pull request : aucune, travail poussé directement sur `main`.
- CI verte sur `main` : **oui**, run `ci #4`.
- Tag de publication : **oui, `v0.5.0`**.
- Tag littéral `tp7` : **non**.
- `.env`, `models/`, `logs/` et `data/*.csv` dans `git status` : **non**, ils sont ignorés.
- `poudpusdjoxnp` est resté non suivi et n'a pas été ajouté.

## 9. Ce qui reste flou

Le déploiement demandé par l'enseignant a été réalisé localement avec Docker Desktop. Un essai réseau depuis un second PC n'a pas été demandé dans cette variante du TP.
