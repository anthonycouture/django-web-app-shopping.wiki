# Mise en place d’un projet Django
## Vérification de la version python
**Windows :** `python --version`

**Mac et Linux :** `python3 --version`

La version doit être supérieur à 3

## Création d’un environnement virtuel
Créer un dossier pour votre projet et placez vous dedans avec un terminal.

Création de l’environnement :  
**Mac et Linux :** `python3 -m venv venv`  
**Windows :** `python -m venv venv`

Démarrer l’environnement virtuel :  
**Mac et Linux :** `source venv/bin/activate`  
**Windows :** `venv\Scripts\activate`

Si au début de la ligne de votre terminal c’est marqué _(venv)_ c’est ok, cela veut dire que vous êtes bien dans l'environnement virtuel, pour toutes les prochaines commandes il faut être dans cet environnement. Si ce n'est pas le cas ré-exécuter la commande ci-dessus dans le dossier racine du projet.  
Donc pour toute les commandes nous sommes obligé d'être dans cet environnement sinon sa ne marchera pas !!

## Installation de Django
Exécuter la commande pour vérifier la dernière version de pip : `python -m pip install --upgrade pip`  
Créer un fichier **requirements.txt** et ajouter dans celui-ci cette ligne : `Django~=2.2.4`  
Exécuter la commande pour installer Django : `pip install -r requirements.txt` ou `pip3 install -r requirements.txt`

## Création d’un projet Django
**Mac et Linux :** `django-admin startproject mysite .`  
**Windows :** `django-admin.exe startproject mysite .`

Modifier la configuration pour la france :  
Modifier le fichier mysite/settings.py :  
```
TIME_ZONE = 'Europe/Paris'
LANGUAGE_CODE = 'fr'
```

Exécuter le serveur : `python manage.py runserver`  
Allez sur l’URL : http://localhost:8000/  
Vous devez obtenir cette page :
![First page django](https://github.com/anthonycouture/django-web-app-shopping/blob/master/sources-wiki/firstpageDjango.png)

Pour arrêter le serveur faite control + c
