# ADR 006 · Déployer MaintAI depuis la CI

**Statut :** accepté · **Date :** …

## Contexte

MaintAI doit tourner sur une machine qui n'a ni Python ni le code source, et chaque version doit pouvoir être remplacée par la précédente en quelques minutes.

## Décision

- GitHub Actions teste chaque push et chaque pull request ; un tag `v*` publie l'image sur `ghcr.io/<compte>/maintai:<tag>`.
- Le modèle et les données sortent du même run, comme artefact `maintai-modele` ; ils restent hors de l'image (TP6).
- La machine de déploiement garde `deploy/compose.yaml`, un `.env` écrit à la main, `models/` et `data/`.
- La version déployée est la ligne `MAINTAI_IMAGE` du `.env`. Revenir en arrière : remettre l'ancien tag, puis `docker compose up -d`.

## Conséquences

- Une image publiée a toujours passé les tests.
- Le paquet ghcr.io doit être public, ou la machine de déploiement doit faire `docker login ghcr.io`.
- Le modèle de l'artefact est réentraîné à chaque run : pour figer un modèle, il faudrait le prendre dans MLflow ou DVC.
