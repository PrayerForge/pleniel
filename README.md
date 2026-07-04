# Pléniel — פְּנִיאֵל

**Mon Journal de Prière**

> *Pléniel — l'endroit où Jacob rencontra Dieu dans la nuit. Que chaque prière soit ce même seuil sacré : une lutte, une présence, une transformation.*
> — Genèse 32:30

Journal de prière personnel, bilingue (FR/EN), sous forme de PWA installable — sans compte, sans serveur, données stockées uniquement sur l'appareil.

Fait partie de la suite **[Trio](../trio)** (Pléniel → Selah → Emmaüs).

## Fonctionnalités

- **Prières actives / exaucées / toutes** — organisées par onglets et par catégories personnalisables
- **Versets et chants assortis automatiquement** — un moteur de mots-clés associe chaque prière à des versets bibliques et à des chants d'adoration (répertoire CCLI) pertinents
- **Temps de prière guidé** — minuteur avec fond audio génératif (pad + réverbération construits en Web Audio) et cloche de fin
- **Journal de bord** — historique des sessions, séries (streaks), durée cumulée
- **Combinaisons sauvegardées** — enregistre des sélections de prières pour les reprendre en un geste
- **Sync manuelle / iCloud (Fichiers)** — export/import JSON, sauvegarde locale via l'API File System (Mac)       
- **Bilingue FR/EN** — bascule de langue sur toute l'interface

## Installation (utilisatrice)

1. Ouvre le lien GitHub Pages du dépôt dans Safari (iPhone/iPad) ou Chrome (Android/desktop)
2. **iPhone/iPad** : Partager → Sur l'écran d'accueil
3. **Android** : bannière d'installation automatique, ou Menu ⋮ → Ajouter à l'écran d'accueil
4. **Mac/PC (Chrome/Edge)** : icône d'installation dans la barre d'adresse

## Structure

```
pleniel/
├── index.html       ← application complète (fichier unique)
├── import.html       ← page d'import de données (utilisée par le flux de restauration)
├── manifest.json      ← identité PWA
├── sw.js              ← service worker (cache offline)
└── icons/              ← icônes 72 → 512px
```

## Déploiement (GitHub Pages)

Réglages du dépôt → **Pages** → Source : *Deploy from branch* → `main` / `(root)`. L'app sera disponible à `https://TON_COMPTE.github.io/pleniel/`.

## Confidentialité

Toutes les prières sont stockées dans le `localStorage` de l'appareil (clé `prayer_journal_v4`). Rien n'est envoyé à un serveur, sauf si tu utilises volontairement l'export vers **Selah** (voir la suite [Trio](../trio)).
