# smanouab.github.io

Source du site personnel de Solym Manou-Abi, publié avec GitHub Pages à l'adresse
<https://smanouab.github.io>.

GitHub fabrique le site tout seul (avec Jekyll) à chaque modification : il n'y a rien
à installer sur votre ordinateur.

## Mettre le site en ligne (une seule fois)

1. Sur GitHub, cliquer sur **+** en haut à droite puis **New repository**.
2. *Repository name* : `smanouab.github.io` (exactement ce nom). Visibilité : **Public**.
   Ne cocher aucune option (ni README, ni .gitignore), puis **Create repository**.
3. Sur la page du dépôt vide, cliquer sur le lien **uploading an existing file**.
4. Décompresser l'archive, ouvrir le dossier, sélectionner **tout son contenu**
   (`_config.yml`, `_layouts`, `assets`, `index.md`, …) et le glisser dans la page.
   Il faut déposer le contenu du dossier, pas le dossier lui-même : `index.md` doit
   se trouver à la racine du dépôt.
5. Cliquer sur **Commit changes**.
6. Vérifier dans **Settings → Pages** que *Source* indique **Deploy from a branch**,
   branche **main**, dossier **/ (root)**.
7. Attendre une à dix minutes : le site est visible sur <https://smanouab.github.io>.
   L'avancement se suit dans l'onglet **Actions** du dépôt.

Variante en ligne de commande, depuis le dossier décompressé :

```bash
git init -b main
git add .
git commit -m "Première version du site"
git remote add origin https://github.com/smanouab/smanouab.github.io.git
git push -u origin main
```

## Modifier le contenu

Chaque page du site est un fichier texte en Markdown :

| Page du site            | Fichier                |
|-------------------------|------------------------|
| Home                    | `index.md`             |
| Professional career     | `career.md`            |
| Teaching                | `teaching.md`          |
| Publications            | `publications.md`      |
| Work in progress        | `work-in-progress.md`  |
| Projects and students   | `projects-students.md` |
| Conference              | `conferences.md`       |
| Miscellanea             | `miscellanea.md`       |
| Data                    | `data.md`              |

Pour modifier une page : ouvrir le fichier sur GitHub, cliquer sur le crayon, corriger,
puis **Commit changes**. Le site se met à jour en quelques minutes.

Rappels de syntaxe :

```markdown
## Un titre de section

- Un élément de liste, par exemple une nouvelle publication.
- Un lien avec un texte : [Paper](https://exemple.org/article.pdf)
- Un lien affiché tel quel : <https://doi.org/10.1000/xyz>
- Du **gras** et de l'*italique*.
```

Attention : le caractère `|` au milieu d'une phrase doit s'écrire `\|`, sinon la ligne
est transformée en tableau.

## Nom, coordonnées, liens et menu

Tout se trouve dans `_config.yml` : le bloc `author` (encadré de la page d'accueil :
nom, poste, affiliations, e-mails, liens) et le bloc `nav` (menu du haut). Pour ajouter
une page, créer un fichier `mapage.md` qui commence par

```yaml
---
layout: page
title: Ma page
permalink: /mapage/
---
```

puis ajouter une ligne correspondante dans `nav`.

## Photos

Déposer les images dans `assets/images/` avec exactement ces noms :

- `photo.jpg` : portrait affiché en haut de l'encadré de la page d'accueil ;
- `place-01.jpg` à `place-10.jpg` : photos de la page Miscellanea, dans l'ordre des
  légendes écrites à la fin de `miscellanea.md`.

Une image absente n'est simplement pas affichée.

## Apparence

Couleurs et polices se règlent au début de `assets/site.css` (bloc `:root`).
La structure des pages est dans `_layouts/`.
