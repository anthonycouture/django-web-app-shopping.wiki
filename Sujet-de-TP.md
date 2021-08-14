# TP Django
## Récupération des sources
1. Fork le projet git
2. Cloner le répertoire vers votre ordinateur

## Création de l'environnement virtuel
Dans le répertoire cloné ouvrez un terminal.

Création de l’environnement :  
**Mac et Linux :** `python3 -m venv venv`  
**Windows :** `python -m venv venv`

## Démarrer le projet
Démarrer l'environnement virtuel:  
**Mac et Linux :** `source venv/bin/activate`  
**Windows :** `venv\Scripts\activate`

Si au début de la ligne de votre terminal c’est marqué _(venv)_ c’est ok, cela veut dire que vous êtes bien dans l'environnement virtuel, pour toutes les prochaines commandes il faut être dans cet environnement. Si ce n'est pas le cas ré-exécuter la commande ci-dessus dans le dossier racine du projet.  
Donc pour toutes les commandes nous sommes obligés d'être dans cet environnement sinon ça ne marchera pas !!

Exécuter la commande pour installer les sources : `pip install -r requirements.txt` ou `pip3 install -r requirements.txt`

Exécuter la commande pour initialiser la BDD : `python manage.py migrate`

Démarrer le serveur : `python manage.py runserver`  
Allez sur l’URL : http://localhost:8000/  
Si vous avez un "Hello Wolrd !", c'est que le projet est bien démarré

## Exercice 1 : Création des tables de la BDD
Dans le dossier **models**, la table produit est déjà créée.  
Il faut créer la table liste qui possède trois champs :  
- produit qui est une clé étrangère de la table **produit** déjà créée
- utilisateur qui est une clé étrangère de la table **User** présente dans django
- quantite qui est un entier correspondant à la quantité du produit dans la liste  
Les champs (produit,utilisateur) forment un couple unique

Rappel :
Après avoir créé les différents fichiers correspondant chacun à une table exécuter ces commandes :  
`python manage.py makemigrations listecourse`  
Cette commande permet de créer le fichier qui sera intégré en BDD selon les modifications apportées aux modèles.

`python manage.py migrate`  
Cette commande permet à partir du fichier créé par la commande précédente d'appliquer les modifications en BDD

## Exercice 2 : Introduction à l'administration de Django
Créer un super-utilisateur et ajouter les tables à l'intérieur de l'interface d'administration.

Pour rappel voici l'url du site d'administration : http://localhost:8000/admin

Résultat attendu :  
![page_Admin](https://github.com/anthonycouture/django-web-app-shopping/blob/master/sources-wiki/page_Admin.png)

## Exercice 3 : Authentification
Créer une page de connexion et d'inscription.  
Sur la page de connexion il y aura un bouton pour rejoindre la page d'inscription et sur la page d'inscription il y aura un bouton pour rejoindre la page de connexion.

Sécuriser la page accueil pour que seule les utilisateurs connectés ont accès. Si non authentifier retour à la page de connexion. Ainsi qu'un bouton de déconnexion sur la page accueil.

La fonctionnalité qui oblige un utilisateur à être connecté pour utiliser une fonction, renvoi l'utilisateur à l'URL : http://localhost:8000/accounts/login/ si il n'est pas connecté

## Exercice 4 : Création d'un produit
Créer une page avec formulaire qui permet d'ajouter un produit dans la base de données.

Pour cela un lien sur la page d'accueil permettra d'accéder à cette page.

Pour cela l'utilisateur doit être authentifié.

## Exercice 5 : Création de la liste de course
Créer une page avec formulaire qui permet d'ajouter un produit dans la liste de course de l'utilisateur.  
Dans ce formulaire pour choisir le produit nous avons une liste déroulante contenant l'ensemble des produits en BDD en enlevant ceux déjà présent dans la liste de course. 

Nous pourrons accéder à cette page à partir de la page d'accueil


Afficher la liste de course de l'utilisateur sur la page d'accueil.  
Sous forme de tableau qui sur chaque ligne nous avons le nom du produit et sa quantité.


## Exercice 6 : Gestion de la liste de course
Améliorer le tableau de la page d'accueil pour permettre à chaque produit de la liste de course d'augmenter/diminuer la quantité ainsi que de pouvoir supprimer le produit de la liste.

Si la quantité du produit devient 0 le produit est retiré de la liste de course.

## Exercice 7 : Ajout d'illustration par produit

Pour cet exercice nous allons ajouter une image associée à un produit.
Afin de rendre notre liste de course plus visuelle.

Pour cela je vous invite à étudier la documentation de officiel Django : [form ImageFields](https://docs.djangoproject.com/en/3.1/ref/forms/fields/#imagefield) ; [model ImageFields](https://docs.djangoproject.com/en/3.1/ref/models/fields/#imagefield) ; [manage files](https://docs.djangoproject.com/en/3.1/topics/files/)

Avant de commencer cet exercice il faudra ajouter une dépendance dans le fichier **requirement.txt** : **Pillow==7.2.0**

Il s'agit de la librairie permettant de gérer les images avec Python, Django ne l'embarque pas car cela fait partie de sa philosophie le clean code Python.
