## Connexion
Les connexions par mot de passe sont désactivées pour tous les utilisateurs, connexion SSH obligatoire. Seul l'utilisateur *master* peux se connecter en SSH (pas le *root*).

1. Ajouter l'address IP au known_hosts : `ssh-keygen -R 163.5.121.210`.
2. Télécharger des fichiers `consult_panel` et `consult_panel.ssh` depuis le slack et les placer dans votre dossier `~/.ssh`.
3. Se connecter : `ssh master@consultpanel.fr -i ~/.ssh/consult_panel`.