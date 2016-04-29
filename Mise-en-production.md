Proposition de workflow simple de mise en production du site.

## À faire
* Création d'une branche `production` qui contient seulement des versions stables et déplorables.
* Création d'une page html "Site en maintenance", avec un petit lien vers l'assistance (ou un chatra ?)
* Création d'un simple script bash permettent de : 
  * Placer le serveur en mode maintenance.
  * Supprimer l'ensemble du repo
  * Cloner la branche `production` (Il sera beaucoup plus simple d'effacer et de cloner plutôt que d'effectuer des merges)
  * Passer la variable `DEBUG` à  False (Un simple coup de `sed` ferra largement l'affaire.)
  * Sortir le serveur du mode maintenance

## Workflow
1. Création d'une nouvelle feature
2. Effectuer quelques tests rapides
3. Commit sur la branche `production` (avec un petit tag de version ?)
4. Lancement du script sur le serveur

## Avantages
* On a un minimum d'organisation pour ne pas avoir trop de conflits techniques.
* La mise en place est très rapidement (± 2h)
* Le script et le système de remove/gclone permet d'avoir un temps de maintenance très réduit. (± 5/10 secondes normalement).
