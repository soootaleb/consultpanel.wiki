Cette page explique les différentes étapes organisationnelles à effectuer durant tout le cycle de vie d'une release.

## Release

Une release est une version numérotée à la semver, qui est nommée suivant l'objectif opérationnel qu'elle représente, ou une hypothèse forte sur laquelle elle repose. Exemple:
* `v1.1.0`: Réduire la friction jusqu'à la génération de la convention.

## Etapes de la release

Pour chaque release, il faudra:
# 1. Faire une issue pour réfléchir au contenu de la prochaine release ([exemple](https://github.com/Neolium/consultpanel/issues/94))
* Elle aura obligatoirement le tag `release discussion`
* Lorsqu'un point sujet de release est défini:
   * L'ajouté à la liste `To Do` du premier commentaire de l'issue.
   * Créer une issue dédiée pour en discuter plus précisément et tracker le point en question.

# 2. Faire un nouveau [projet](https://github.com/Neolium/consultpanel/projects) github ([exemple](https://github.com/Neolium/consultpanel/projects/3)).
* Il portera le nom de la version ciblée suvant le patern `vMAJOR.MINOR.PATCH` (ex: `v1.1.0`). Dans le nom du projet, le `PATCH` sera toujours `0` parce que tous les hotfix ne seront pas inclus dans les projets. ([plus d'infos](Gitflow))
* Il devra contenir toutes les issues qui concernent la version en question.

# 3. Dévelopement 👨🏿‍💻
1. Pour chaque feature (donc issue) définie dans le projet, créer une feature: `git flow feature start MYFEATURE`.
2. Dévelopement de la feature
   * Pour publish une feature sur remote: `git flow feature publish MYFEATURE`.
   * Pour pull les nouveaux commits d'une feature en local: `git flow feature pull origin MYFEATURE`.
3. Quand la feature est terminée: `git flow feature finish MYFEATURE`.
4. Quand toutes les features de la release courante sont terminées, création d'une branch d'une release: `git flow release start MYRELEASE` et `git flow release publish MYRELEASE`.
4. Paufinage de la release: Préparation de la sortie d'une nouvelle version de production
   * Corrections de bugs mineurs
   * Préparation des métadonnées de la release
      * Création d'un [GitHub release draft](https://help.github.com/articles/creating-releases/)
      * ...

5. Lorsque la nouvelle version de production est terminée: `git flow release finish RELEASE` et `git push --tags`.
6. Publier le GitHub release draft si ça n'a pas été fait automatiquement.
7. Recommencé à [Etapes de la release](Etapes de la release) jusqu'à ce qu'on ait des $$$$$$$$.

Plus d'infos sur le gitflow [ici](Gitflow) et [là](http://git-flow.readthedocs.io/fr/latest/presentation.html).

# 4. Feedback

Eh oui, on oublie pas cette bible qu'est The Lean Startup. Chaque semaine, le draft de release devra être complété afin de boucler la boucle: impressions, retours utilisateurs, état des métriques, etc etc. **Ne pas report les conséquences de nos iterations revient à faire les choses au hasard, nos décisions doivent être prises en fonction de ces retours**