# Présentations du SIT Pôle Marennes Oléron

Les supports de présentation du service SIT, écrits avec [open-slide](https://www.npmjs.com/package/@open-slide/core) :
une page = un composant React, rendu en 1920 × 1080.

**Voir en ligne : https://sit-pmo.github.io/presentations/**

| Deck | Événement | En ligne |
| --- | --- | --- |
| `slides/geo17-ia/` | Rencontres Géo17, 13 novembre 2026 — usages de l'IA au SIT | [ouvrir](https://sit-pmo.github.io/presentations/s/geo17-ia) |
| `slides/gt-drone/` | GT Drone n°1 CCIO, 13 octobre 2026 — réglementation & pilotage | [ouvrir](https://sit-pmo.github.io/presentations/s/gt-drone) |

## Pages autonomes

Pages HTML d'un seul fichier, hors open-slide, rangées dans `static/` et copiées telles quelles à la publication.

| Page | Contenu | En ligne |
| --- | --- | --- |
| `static/formation-telepilote/` | Formation des télépilotes débutants A1/A3 : cours, cas pratiques, quiz, fiche réflexe | [ouvrir](https://sit-pmo.github.io/presentations/formation-telepilote/) |

## Lancer

```powershell
npm install
npm run dev -- --port 5181
```

Puis ouvrir http://localhost:5181/presentations/. `F` lance le mode présentation, les notes orateur sont dans la vue présentateur.

## Construire une version statique

```powershell
npm run build
```

Le site statique sort dans `dist/` (non versionné).

## Règles

- Un deck = un dossier `slides/<id>/` avec `index.tsx` et ses `assets/`.
- Les notes orateur (export `notes`) sont publiées avec le deck : rien d'interne, aucun nom de collègue
  dans les captures, aucun secret.
- Les polices embarquées sont sous licence libre (OFL).
