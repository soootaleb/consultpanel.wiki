## Présentation
L'application Unique Linker permet de créer des liens uniques vers n'importe quel vue.

Ce wiki est basé sur un exemple fonctionnel sur le repo, une validation d'email.
Pour cela, un model `DebugValidateEmail`dans `consult_panel` à été créé, il contient un email (`email`) et un bool indiquant s'il à été validé (`is_valid`).

## Création du lien unique
La création du lien unique se fait très simplement.
Prenons exemple de la validation de d'e-mail, rendez-vous dans le fichier `unique_linker/views.py`, la fonction `debugGenerate`.

` @user_passes_test(is_formateur)
def debugGenerate(request, mail):
    debug_validate_email = DebugValidateEmail(email=mail)
    debug_validate_email.save()

    params = {
        "id": debug_validate_email.id
    }

    unique = Unique(auteur=request.user, methode='consult_panel.models/DebugValidateEmail/valid', params=params)
    unique.save()

    logout(request)

    return HttpResponse('<pre>Done.\n\n{} Vous venez d\'être déconnecter (pour les tests), <a href="/u/{}">validater ce mail</a>. </pre>'.format(unique, unique.jeton.hex)) `