## Préface
Voici l'organisation des fichiers frontend (style, javascript, fonts, images, etc.).
J'ai grandement retapé le gulpfile (fichier de configuration gulp) et l'organisation des fichiers parce que ça commençait sérieusement à être la merde.

Les précompilations de gulp pouvant prendre plus au moins de temps. J'ai décidé de fragmenter un minimum les taches gulp pour que l'ont ai pas à recompiler toutes les libraries lorsque l'on change seulement un de nos fichiers (par exemple).

## Organisation
L'ensemble des sources sont situées dans `consult_panel/static/main/src`. tous les fichiers présents dans `consult_panel/static/main` (sauf `src` bien-sûr) sont des fichiers générés par gulp, il ne sert donc à rien de les modifier.

La structure est faite pour que nous n'ayons dans aucun cas à rajouter des scripts avec des include html (`<script src="...">` ou `<link href="...">`). Tous est compilé, optimisé et minifié dans un certain nombre de fichier js et css (importés dans `admin_root.html`).

### JS

**Fichiers de sortie**
* `plugins.js` (tous les plugins nécessaires)
* `consult-panel.js` (tous les scripts de consult-panel, fait maison)
* `app.js` (le script principale de template, il initialise les plugins pour les exemples. Normalement, à la fin du projet, il sera beaucoup plus petit.)

**Plugins**

Si vous avez besoin d'ajouter un plugin (contenu dans une page du thème) il faudra ajouter son chemin dans le fichier `src/js/plugin.js`. C'est tous ! Il sera automatiquement ajouté dans le projet, compilé, minifié et tous le tralala. Le but est d'inclure le minimum de plugins possible (si on se sert pas de toutes les pages du thèmes, nous n'auront pas besoin de tous les plugins, ca sera moins (beaucoup moins) lourd).
Les plugins sont soit dans `main/src/js/lib`, soit dans `main/bower_components` (j'essayerais d'unifier le tous plus tard.)

**Consult Panel**

Si vous avez besoin de créer un script js pour un élément particulier du thème (ex: le calendrier) : 
1. Copier le code d'initialisation de l'élément dans `main/src/js/app/app.js` et le commenter dans le fichier `main/src/js/app/app.js`.
2. Créer un nouveau `.js` dans `main/src/consult-panel/elements` et coller le code.
3. Le placer dans une fonction qui prend en paramètre la div de l'élément sur lequel elle agit.
4. Se rendre dans la vue concerné et appelé la fonction qui vient d'être créer.

**Si vous n'avez rien compris :** Faites comme dans `admin_formation_index.html` et pas comme pour le calendrier (je vais recoder cette partie d'ailleurs).


### Style (less)

**Fichiers de sortie**
* `libs.css` (tous les styles des plugins nécessaires)
* `template.css` (les styles du template)
* `consult-panel.css` (tous les styles de consult-panel, fait maison)

**Plugins**

Si vous avez besoin d'ajouter la partie css d'un plugin (contenu dans une page du thème) il faudra ajouter son chemin dans le fichier `src/styles/libs.less`. C'est tous ! Il sera automatiquement ajouté dans le projet, compilé, minifié et tous le tralala.
Les plugins sont soit dans `main/src/js/lib`, soit dans `main/bower_components` (j'essayerais d'unifier le tous plus tard.)

**Consult Panel**

Le but est de ne pas toucher aux `.less` du template (pour simplifier les MAJ).

Pour ajouter du style il faudra donc :
1. Créer un nouveau `.less` dans `main/src/styles/consult-panel/` **bien organisé svp**
2. L'inclure dans `main/src/styles/consult-panel/consult-panel.less`


## Commandes gulp

Pour tous installer aller dans le dossier `consult_panel` et faire une `npm install` puis un `bower install` (Sélectionner la réponse 1 pour la version de jQuery)

J'ai créé plusieurs commande pour vous simplifier la vie.

* `gulp` : Lance tous les tâches gulp (/!\ c'est long /!\).
* `gulp front` : Lance toutes les tâches relatives au js et style.
* `gulp js`: Lance les tâches relatives au js.
* `gulp style`: Lance les tâches relatives au style.
* `gulp media`: Lance les tâches relatives aux médias (fonts & images).
* `gulp ...`: Vous pouvez remplacer "..." par une tâche bien spécifique si besoin (cf. gulpfile.js)
* `gulp watch` : Je vous conseil fortement de lancer cette commande avant chaque session de travail. Elle écoute automatiquement les modifications des fichiers, et compile après chaque enregistrement de fichier.