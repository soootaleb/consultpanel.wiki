# Organisation

## Release

Une release est une version numérotée à la semver, qui est nommée suivant l'objectif opérationnel qu'elle représente, ou une hypothèse forte sur laquelle elle repose. Exemple:
- v1.1.0: Réduire la friction jusqu'à la génération de la convention

### Format

Pour chaque release, il faudra:
* Faire une issue pour réfléchir au contenu de la prochaine release ([exemple](https://github.com/Neolium/consultpanel/issues/94))
  * Elle aura obligatoirement le tag 'release discussion'
  * Les débats, discussions, proposition se feront ici.
  * Lorsque les points clefs auront été défini, ils devront être présenté sous forme de liste dans le premier commentaire de l'issue. Chaque points seront détaillés dans une nouvelle issue, les codes des issues seront mentionnés dans la liste précédemment décrite (une issue par point).

* Faire un nouveau projet github ([exemple](https://github.com/Neolium/consultpanel/projects/3)). Il devra contenir toutes les issues qui concernent la version en question.

* Faire une nouvelle release ([exemple](https://github.com/Neolium/consultpanel/releases/tag/1.0.0))

## Qu'est-ce qu'une Github Issue ?

D’après moi une issue est vraiment un endroit isolé et très pratique pour parler des features et pour prendre des décisions. A l’inverse qu’une conversation sur slack qui est mal organisée et difficile à tracker, retrouver

## Que fais-ton du projet MLP ?
Moi je propose de le close, et de faire un nouveau projet pour chaque version mineur (https://semver.org/) qui sera close quand la version mineur d’au dessus est release (https://github.com/Neolium/consultpanel/releases). On fait des release branch comme ça on utilise gitflow (intégré à sourcetree)