# Contribuer

On travaille à deux. La branche `main` est protégée : on ne pousse jamais dessus directement, tout passe par une Pull Request relue par l'autre personne.

## Nommer les branches

Une branche par issue, avec le format `type/numéro-court-nom`.

- `feature/12-calcul-tva`
- `fix/7-arrondi-total`
- `docs/3-readme`
- `chore/5-nettoyage-target`

Les types : `feature` (nouvelle fonction), `fix` (correction), `docs` (documentation), `chore` (rangement, fichiers de config).

## Écrire les messages de commit

Format : `type: ce qui a changé`, en français, court, au présent.

Les types : `feat`, `fix`, `docs`, `chore`, `refactor`.

Exemples :

- `fix: corrige l'arrondi du total du panier`
- `docs: ajoute le README`

À éviter : `fix`, `modifs`, `final`, `wip`. Ces messages ne disent pas ce qui a changé.

## Règles pour les Pull Requests

1. Une Pull Request par issue.
2. La description dit ce qui change et pourquoi. Elle contient `Closes #numéro` pour que l'issue se ferme à la fusion.
3. `javac src/*.java` doit compiler avant d'ouvrir la Pull Request.
4. L'autre membre du binôme relit et approuve. Une approbation est obligatoire, et on ne fusionne pas sa propre Pull Request sans elle.
5. Jamais de secret dans un commit (clé, mot de passe, fichier `.env`).
6. On supprime la branche une fois la Pull Request fusionnée.