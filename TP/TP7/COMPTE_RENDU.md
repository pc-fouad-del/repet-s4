# Compte rendu · TP7 : intégration continue, déploiement et surveillance

**Groupe :** …  ·  **Membres :** …  ·  **Date :** …

> Remplissez chaque partie dans ce fichier, puis rendez-le avec la pull request du TP7.
> Collez les sorties du terminal entre les lignes ``` (trois accents graves).

---

## 1. Mise en place (dans `TP/TP7`)

Où se trouve votre fichier `ci.yml` dans le dépôt (chemin complet depuis la racine) ?

…

Dernière ligne de `python -m pytest` après la mise en place :

```
(collez ici)
```

## 2. Sprint 1 : le pipeline CI

Votre partie `steps:` du job `test` :

```yaml
(collez ici)
```

| Run | Lien (onglet Actions) | Durée | Résultat |
|---|---|---|---|
| premier push | | | |
| test cassé volontairement | | | |
| test réparé | | | |

**Piège.** Avec `ci.yml` resté dans `TP/TP7/.github/workflows/`, que montre l'onglet Actions ? Pourquoi ?

…

Sur la pull request avec le test cassé, que montre GitHub ? Faut-il fusionner ?

…

## 3. Sprint 2 : publier et déployer

Le nom complet de l'image publiée (onglet Packages) :

```
ghcr.io/…/maintai:…
```

Sur la machine de déploiement (prénom du membre : …), sortie de `docker compose ps` :

```
(collez ici)
```

| Essai, depuis une **autre** machine | Adresse utilisée | Réponse |
|---|---|---|
| `GET /health` | `http://<IP>:8000/health` | |
| `POST /v1/predict` avec la clé | | |
| l'interface Streamlit | `http://<IP>:8501` | |

Mise à jour puis retour arrière :

| Étape | Valeur de `MAINTAI_IMAGE` | `model_version` ou changement visible | Durée |
|---|---|---|---|
| version 1 | | | |
| version 2 | | | |
| retour arrière | | | |

Que faut-il sur la machine de déploiement ? Qu'est-ce qui n'y est **pas** ?

…

## 4. Sprint 3 : surveiller

Trois lignes de `docker compose logs api` (ou du terminal uvicorn) :

```
(collez ici)
```

Réponse de `GET /stats` après vos essais :

```
(collez ici)
```

| Relevés envoyés | Commande | Sortie de `python -m maintai.drift` (variable, écart) | Code de sortie |
|---|---|---|---|
| normaux | `simulate --n 50` | | |
| plus chauds | `simulate --n 50 --hotter 15` | | |

Une dérive est signalée : que faites-vous, dans l'ordre ?

…

## 5. Comparaison : MLflow + Docker + GitHub Actions, Kubeflow, Azure ML

Une page au plus. Complétez le tableau avec la démonstration et vos lectures.

| Critère | Notre chaîne (MLflow, DVC, Docker, Actions) | Kubeflow | Azure ML |
|---|---|---|---|
| Où ça tourne | | | |
| Ce qu'il faut installer ou payer | | | |
| Suivi des expériences | | | |
| Pipeline d'entraînement planifié | | | |
| Mise en service du modèle | | | |
| Surveillance | | | |
| Quand ça vaut la complexité | | | |

Pour MaintAI aujourd'hui, que recommandez-vous, et à partir de quand changeriez-vous d'avis ?

…

## 6. Décision : l'ADR 006

Dans `docs/adr/006-deploiement.md` : comment l'image et le modèle arrivent sur la machine de déploiement, et comment revenir en arrière. Résumez en deux phrases :

…

## 7. Questions de compréhension

1. Intégration continue : que vérifie-t-elle, et que ne vérifie-t-elle pas ?
   …
2. Pourquoi l'image n'est-elle publiée que pour un tag `v*`, et pas à chaque push ?
   …
3. Le mot de passe de ghcr.io n'apparaît nulle part dans `ci.yml`. D'où vient-il ?
   …
4. `/health` répond `ok` mais les prédictions sont fausses. Lequel des trois niveaux de surveillance peut le voir ?
   …

## 8. Le rendu Git

- Lien de la pull request : …
- La CI est verte sur la pull request : oui / non
- Le tag `tp7` existe sur GitHub : oui / non
- `git status` avant le commit : `.env`, `models/`, `logs/` ou `data/*.csv` apparaissaient-ils ? oui / non

## 9. Ce qui reste flou

…
