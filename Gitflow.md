# Introduction

Ce document présente le gitflow utilisé pour ConsultPanel.

Le modèle de versionnement utilisé sera gitflow.
Pour ceux qui ne sont pas certain de métriser le sujet ou qui ont envie d'un petit rafraichissement [voici un bon récapitulatif](http://danielkummer.github.io/git-flow-cheatsheet/index.fr_FR.html).

# Outils
Voici deux outils pratiques pour utiliser git-flow:
* Le CLI officiel: [git-flow](http://danielkummer.github.io/git-flow-cheatsheet/index.fr_FR.html#setup)
* Un interface graphique pour git qui supporte git-flow: [sourcetree](http://www.sourcetreeapp.com/) ([tuto](https://medium.com/@budioktaviyans/how-to-make-a-git-flow-using-sourcetree-20ab77fe6813))

# Branches

## Nommage

Nous utiliserons les noms de branches par défault de git-flow (pour la configuration des outils).

| Branche               | Nom            |
|-----------------------|----------------|
| Production            | `production`   |
| Dévelopement          | `developement` |
| Préfix fonctionnalité | `feature/`     |
| Préfix livraison      | `release/`     |
| Préfix hotfix         | `hotfix/`      |
| Préfix tag de version | `v`            |

## Branches déployées

Ces branches sont automatiquement déployées par AWS lors d'un `push`.

| Branche   | Environnement | Cible               | BDD    |
|-----------|---------------|---------------------|--------|
| `master`  | production    | consultpanel.fr     | `prod` |
| `develop` | developement  | dev.consultpanel.fr | `dev`  |

## Versionning

Nous utilisons le system [semver](https://semver.org/). Voici le patern utilisé pour vos [tags de version](https://github.com/Neolium/consultpanel/tags): `vMAJOR.MINOR.PATCH`

Une branch release sera créée seulement pour des versions `MAJOR` ou `MINOR`. Pour les versions `PATCH` (des modifications urgentes qui ne peuvent pas attendre une nouvelle release), les hotflix seront utilisés.