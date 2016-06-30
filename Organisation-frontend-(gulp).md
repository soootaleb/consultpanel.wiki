## Préface
Voici l'organisation des fichiers frontend (style, javascript, fonts, images, etc.).
J'ai grandement retapé le gulpfile (fichier de configuration gulp) et l'organisation des fichiers parce que ça commençait sérieusement à être la merde.

Les précompilations de gulp pouvant prendre plus au moins de temps. J'ai décidé de fragmenter un minimum les taches gulp pour que l'ont ai pas à recompiler toutes les libraries lorsque l'on change seulement un de nos fichiers (par exemple).

## Organisation
L'ensemble des sources sont situées dans `consult_panel/static/main/src`. tous les fichiers présents dans `consult_panel/static/main` (sauf `src` bien-sûr) sont des fichiers générés par gulp, il ne sert donc à rien de les modifier.

La structure est faite pour que nous n'ayons dans aucun cas à rajouter des scripts avec des include html (`<script src="...">` ou `<link href="...">`). Tous est compilé, optimisé et minifié dans un certain nombre de fichier js et css.

### JS

**Fichiers de sortie**
* 
