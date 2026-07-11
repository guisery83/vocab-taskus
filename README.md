# Vocab TaskUs — app de révision

Petite app statique pour réviser du vocabulaire commercial EN ↔ FR (poste
Sales Rep chez TaskUs, campagne Uber Eats). Format : matching de paires façon
Duolingo. Un tour = 5 paires ; quand les 5 sont trouvées, 5 nouvelles
apparaissent, en boucle.

## Fichiers

- `index.html` — l'app complète (HTML + CSS + JS dans un seul fichier).
- `vocab.json` — 183 paires anglais/français, tirées du fichier
  `base-de-connaissances/raw/2026-07-11_vocabulaireventetaskus.md`. Pairs identiques
  entre les deux langues filtrées (aucun intérêt pédagogique en matching).

## Utilisation locale (test rapide)

```
cd vocab-app
python3 -m http.server 8000
```

Puis ouvrir http://localhost:8000 dans le navigateur.

## Déploiement — GitHub Pages

Choix retenu : GitHub Pages (gratuit, zéro friction, mise à jour instantanée
après un `git push`).

Guillaume doit **activer Pages une fois** dans les settings du repo :

1. Repo `app-claude-mobile` → Settings → Pages.
2. Source : « Deploy from a branch ».
3. Branch : `main` — dossier `/ (root)`.
4. Save.

L'app sera accessible à : `https://guisery83.github.io/app-claude-mobile/vocab-app/`

Sur iPhone : ouvrir cette URL dans Safari → bouton Partager → « Sur l'écran
d'accueil ». L'app se comporte comme une app native (plein écran, icône,
pas de barre Safari).

## Ajouter / modifier des mots

Éditer `vocab.json` (format `{ "en": "...", "fr": "..." }`), commit, push.
L'app tire son contenu de ce fichier à chaque chargement.
