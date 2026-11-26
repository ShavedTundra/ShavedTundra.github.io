# shavedtundra.github.io

Site personnel de Paul Le Bras — ingénieur, data scientist et data engineer.

Racine de domaine hébergée sur GitHub Pages : https://shavedtundra.github.io

## Structure

- `index.html` — page d'accueil unique (HTML + CSS autonome, sans dépendance ni build)
- `README.md` — ce fichier

## Modifier le contenu

Tout le contenu vit dans `index.html`. Ouvrir le fichier, éditer le texte, committer, pousser : GitHub Pages republie en 1 à 2 minutes.

## Publier

Le dépôt doit être nommé exactement `shavedtundra.github.io` et être public. Dans Settings → Pages, la source doit être `Deploy from a branch` → `main` → `/ (root)`.

Première publication locale :

    git init
    git add .
    git commit -m "Initial site"
    git branch -M main
    git remote add origin git@github.com:ShavedTundra/shavedtundra.github.io.git
    git push -u origin main
