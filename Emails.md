

    ### Les emails doivent être stoker suivant les chemins suivant:

    <your_template_dir>/email/<template_name>/subject.txt
    <your_template_dir>/email/<template_name>/message.html
    <your_template_dir>/email/<template_name>/message.txt

    ### Example d'envoi d'un email :
    
    >>> context = {'nom': 'La Masse', 'unique_link':'http://consultpanel.fr/uniquelink/'}
    >>> email = EmailTemplate('<template_name>', {'date', datetime.now().date})
    >>> email.send(['foo@bar.com'], context)

    ### Envoie massif d'emails :

    >>> from django.core import mail
    >>> email = EmailTemplate('<template_name>', {'date', datetime.now().date})
    >>> messages = []
    >>> messages.append(email.send(['bill@foo.bar'], context={'name': 'La masse'},
                                   commit=False))
    >>> messages.append(email.send(['jonh@foo.bar'], context={'name': 'Master'},
                                   commit=False))
    >>> connection = mail.get_connection()
    >>> connection.send_messages(messages)

Note: En local settings, les emails sont affichés en console par default. Pour ne pas les afficher, changer le paramètre CONSOLE_MAILER = False dans les settings/local.py