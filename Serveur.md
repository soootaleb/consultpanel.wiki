## Connexion
Les connexions par mot de passe sont désactivées pour tous les utilisateurs, connexion SSH obligatoire. Seul l'utilisateur *master* peux se connecter en SSH (pas le *root*).

1. Ajouter l'address IP au known_hosts : `ssh-keygen -R 163.5.121.210`.
2. Télécharger des fichiers `consult_panel` et `consult_panel.ssh` depuis le slack et les placer dans votre dossier `~/.ssh`.
3. Se connecter : `ssh master@consultpanel.fr -i ~/.ssh/consult_panel`.

## Backup FTP
Le FTP de backup (fournis avec le serveur) est accessible seulement depuis le serveur. Pour le moment, seul les mails sont sauvegardés (dans `/backups/mails`) avec un taux de rétention d'une semaine.

Comment s'y connecter:
..1. Se connecter au server en SSH (cf. Connexion)
..2. `ftp dedibackup-dc3.online.net`
..3. Name = 'auto' (Online.net permet une authentification simplifiée, seulement depuis le serveur.)
..4. Pass = ''
..5. `passive` (Activer le mode FTP passif)