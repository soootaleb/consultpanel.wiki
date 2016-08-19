## Présentation
L'application Unique Linker permet de créer des liens uniques vers n'importe quelle vue.

Ce wiki est basé sur un exemple fonctionnel sur le repo, une validation d'email.
Pour cela, un model `DebugValidateEmail`dans `consult_panel` à été créé, il contient un email (`email`) et un bool indiquant s'il à été validé (`is_valid`).

## Création du lien unique
Prenons exemple de la validation de d'e-mail, rendez-vous dans le fichier `unique_linker/views.py`, la fonction `debug_generate`.

```python
@user_passes_test(is_formateur)  # L'auteur du lien doit être connecté
def debug_generate(request, mail):
    # Création d'un mail
    debug_validate_email = DebugValidateEmail(email=mail)
    # Sauvegarde
    debug_validate_email.save()

    # Création d'un dict contenant les paramètres à passer à la méthode
    params = {"id": debug_validate_email.id}

    # Création de la chaine d'inclusion de la méthode (module/object/méthode)
    methode = 'consult_panel.models/DebugValidateEmail/valid'

    # Création de l'objet unique
    unique = Unique(auteur=request.user, methode=methode, params=params)
    unique.save()

    # Récupération de l'URL unique
    url = unique.get_url()

    return HttpResponse('<pre>{}<a href="{}">Valider ce mail</a>. </pre>'
                        .format(unique, url))
```

## Utilisation du lien unique
L'utilisation du lien doit se faire exclusivement dans la méthode renseigner dans `unique.methode`. Cette méthode doit obligatoirement être une vue (elle doit renvoyer une `Response`).

Prenons exemple de la validation de d'e-mail, rendez-vous dans le fichier `consult_panel/models.py`, la méthode `valid` de la class `DebugValidateEmail`. (`valid` devrait se trouver dans un fichier de vue, c'est simplement pour l'exemple)

```python
@staticmethod
def valid(**kwargs):
    id = kwargs.get('id', None) # Récupération de l'id (envoyé dans les params)

    # Récupération de l'objet unique
    # L'objet unique est injecté automatiquement dans les kwargs par le linker.
    unique = kwargs.get('unique', None)

    if id is None:
        return HttpResponse('<pre>Param \'id\' requis.</pre>')

    # À faire seulement si vous désirez que le lien ne soit plus
    # utilisable par la suite
    unique.perime = True
    unique.save()

    # Récupération de l'objet DebugValidateEmail
    obj = DebugValidateEmail.objects.get(id=id)

    # Validation de l'email
    obj.is_valid = True
    obj.save()

    return HttpResponse('<pre>{} is now valid and {} obsolete.</pre>'.format(obj.email, unique.jeton))
```

## Tester le l'exemple

1. Se rendre sur `cp.dev/u/generate/bross@bross.fr` pour générer un mail non validé puis un lien unique.
Un résumé du lien unique s'affiche:
```
Jeton: 67c69564-daea-47ac-87ef-2379f7087487
Auteur: master
Methode: consult_panel.models/DebugValidateEmail/valid
Params: {"id": 12}
Date Creation: 2016-08-19 14:09:46.923298
Perime: False
Valider ce mail.
```
2. Cliquer sur "valider ce mail" pour être redirigé vers le lien unique
3. Ce lien appellera la méthode `valid` et validera l'email `unique.params['id']`
```
bross@bross.fr is now valid and 67c69564-daea-47ac-87ef-2379f7087487 obsolete.
```
4. Vous pouvez aller checker dans les tables `unique_linker_unique` et `consult_panel_dabugvalidateemail` avant et après validation. :) 