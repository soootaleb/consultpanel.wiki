# Exemple
Exemple d'un .env utilisé par 

```sh
# Ma conf pour quand je veux utiliser la bdd distante de dev ou prod que je décommante quand j'en ai besoin.
# DATABASES_DEFAULT_HOST=<DEV_CONF>
# DATABASES_DEFAULT_NAME=<DEV_CONF>
# DATABASES_DEFAULT_USER=<DEV_CONF>
# DATABASES_DEFAULT_PASSWORD=<DEV_CONF>
# DATABASES_DEFAULT_PORT=<DEV_CONF>

# Ma conf local qui utilise le PostgeSQL sur Docker
DATABASES_DEFAULT_HOST=0.0.0.0
DATABASES_DEFAULT_NAME=postgres
DATABASES_DEFAULT_USER=postgres
DATABASES_DEFAULT_PASSWORD=
DATABASES_DEFAULT_PORT=5432

EMAIL_HOST=email-smtp.eu-west-1.amazonaws.com
EMAIL_PORT=587
EMAIL_HOST_USER=AKIAJ3COYFGETMCIKJYQ
EMAIL_HOST_PASSWORD=AmCdJvq4prLbuJbvmGYlHzXPy/4/lM+mDi8lt9yYIVKT
DEFAULT_FROM_EMAIL=contact@consultpanel.fr
```

## Varenv facultatives
* `DATABASES_DEFAULT_ENGINE` (default: `django.db.backends.postgresql_psycopg2`)
* `EMAIL_BACKEND` (default: `django.core.mail.backends.smtp.EmailBackend`)