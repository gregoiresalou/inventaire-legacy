# Audit de inventaire-legacy

Binôme : Grégoire et Thao. On a regardé le dépôt sans rien modifier.

## Ce qui ne va pas

### 1. Le fichier .env est dans le dépôt
- Où : le fichier `.env` à la racine, et aussi dans l'historique. Il contient `PAIEMENT_API_URL` et `PAIEMENT_API_KEY`.
- Pourquoi : c'est une clé d'API. Quelqu'un qui a le dépôt peut la lire. Si on supprime seulement le fichier, la clé reste dans les anciens commits.
- Ce qu'on fait : on enlève `.env` de tout l'historique avec `git filter-repo`, on l'ajoute au `.gitignore` et on met un `.env.example` sans les valeurs.

### 2. Un fichier compilé est dans le dépôt
- Où : `target/Panier.class`.
- Pourquoi : il est créé par `javac`, donc on peut toujours le refaire. Il n'a pas besoin d'être dans Git.
- Ce qu'on fait : on ajoute `target/` au `.gitignore` et on l'enlève de Git avec `git rm --cached`.

### 3. Une copie de sauvegarde
- Où : `src/Panier.java.bak`.
- Pourquoi : Git garde déjà les anciennes versions des fichiers. Cette copie ne sert à rien et peut embrouiller.
- Ce qu'on fait : on la supprime et on ignore les fichiers `*.bak`.

### 4. Le fichier .depot
- Où : `.depot`. Il contient juste le mot `build` et un numéro.
- Pourquoi : on dirait un fichier créé par un outil de build, mais on n'en est pas sûrs.
- Ce qu'on fait : on demande au commanditaire à quoi il sert. Si c'est bien un fichier généré, on l'enlève et on l'ignore.

### 5. Le fichier notes.txt
- Où : `notes.txt`. Il dit « À faire : README, tests, version 1.0 ».
- Pourquoi : une liste de choses à faire est plus claire sous forme d'issues GitHub.
- Ce qu'on fait : on crée les issues, puis on supprime le fichier.

### 6. Les messages de commit
- Où : dans l'historique. Il y a `init`, `modifs`, `fix`, `fix 2`, `final`, `final VRAI`, `wip`, `taux` et `ça marche ???`.
- Pourquoi : on ne comprend pas ce qui a changé sans ouvrir chaque commit.
- Ce qu'on fait : on écrit une règle de format dans `CONTRIBUTING.md`. On ne change pas les anciens messages.

### 7. Deux identités pour la même personne
- Où : `Marc Durand <marc.durand@perso.example>` (4 commits) et `m.durand <m.durand@ecole.example>` (2 commits).
- Pourquoi : `git shortlog` compte deux auteurs alors que c'est la même personne.
- Ce qu'on fait : on ajoute un fichier `.mailmap` pour les regrouper.

### 8. La branche test-marc
- Où : la branche `test-marc`. Elle a un seul commit, « wip ».
- Pourquoi : elle a l'air abandonnée.
- Ce qu'on fait : on regarde `git log main..test-marc` pour voir si elle contient quelque chose d'utile. Si non, on la supprime.

### 9. Les branches arrondi et nouvelle-tva
- Où : les branches `arrondi` et `nouvelle-tva`.
- Pourquoi : elles modifient la même ligne, donc il y aura un conflit au moment de fusionner.
- Ce qu'on fait : on fusionne par Pull Request et on explique quelle version on garde et pourquoi.

### 10. Des fichiers qui manquent
- Où : à la racine du dépôt.
- Pourquoi : sans README, LICENSE, CONTRIBUTING et `.gitignore`, on ne sait pas comment utiliser le projet, ce qu'on a le droit d'en faire, ni comment participer.
- Ce qu'on fait : on les ajoute.

### 11. Aucune version publiée
- Où : il n'y a ni tag ni CHANGELOG.
- Pourquoi : on ne sait pas quel état du code est la version livrée.
- Ce qu'on fait : on écrit `CHANGELOG.md`, puis on publie la release `v1.0.0` sur un tag annoté.

## Si le dépôt avait déjà été public

Enlever le secret de l'historique ne suffit pas, parce que quelqu'un a pu copier le dépôt avant. Il aurait fallu aussi :
- changer la clé tout de suite chez le fournisseur de paiement, comme si elle avait été volée ;
- regarder chez lui si quelqu'un d'autre s'en est servi ;
- prévenir tous ceux qui ont le dépôt : ils doivent supprimer leurs anciens clones et forks, puis cloner à nouveau ;
- pousser l'historique réécrit sur toutes les branches et tous les tags avec `--force-with-lease` ;
- demander à GitHub de vider ses caches (anciennes Pull Requests, commits encore visibles) ;
- activer le secret scanning de GitHub pour que ça ne recommence pas.

