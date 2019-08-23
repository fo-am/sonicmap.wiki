# Install instructions

On a clean ubuntu/debian server:

Install web framework and spatial database

    sudo apt install python-django python-pip postgis libpq-dev

Configure a user and database for the project:

    sudo -u postgres psql
    create database sonicmap;
    create user sonicmap with  encrypted password 'paddle';
    grant all privileges on database sonicmap to sonicmap;
    alter role sonicmap superuser;

(ctrl-d to quit psql)

Create the settings.py file with these details:

    DATABASES = {
        'default': {
            'ENGINE': 'django.contrib.gis.db.backends.postgis',
            "NAME": "sonicmap", 
            "USER": "sonicmap",
            "PASSWORD": "paddle",
            "HOST": "localhost",
            "PORT": "", 
        }
    }

Install django-accounts - which we use for user account registering, and a postgres thingy for django to talk to the database:

    sudo pip install django-user-accounts
    sudo pip install psycopg2

Now build the database with:

    ./manage.py migrate

And you should be able to run the server locally with:

    ./manage.py runserver

And then navigate to http://localhost:8000 if running on a laptop. 

Info on setting up on a server via apache to be done...


