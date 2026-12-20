# inventaire-legacy

Petit projet Java qui gère un panier (`Panier`) et un stock (`Stock`). Il n'utilise pas Maven.

## Ce qu'il faut avoir

- un JDK 17 ou plus récent (on vérifie avec `javac -version`)

## Compiler

```
javac src/*.java
```

## Réglages du paiement

Les réglages de l'API de paiement sont dans un fichier `.env` (variables `PAIEMENT_API_URL` et `PAIEMENT_API_KEY`). Le fichier `.env.example` sert de modèle : on le copie en `.env` et on remplit les valeurs. Le fichier `.env` ne doit jamais être commité, il est dans le `.gitignore`.

## Contribuer

Les règles de travail (branches, messages de commit, Pull Requests) sont dans `CONTRIBUTING.md`.

## Licence

Projet sous licence MIT, voir le fichier `LICENSE`.