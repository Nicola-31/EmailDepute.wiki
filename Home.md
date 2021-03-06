![](https://github.com/Nicola-31/EmailDepute/blob/master/Assemblee_nationale_francaise_100X100.png)

# 1. Environnement nécessaire pour exécuter le programme

Python2.7 doit être installé sur votre machine pour que le programme fonctionne.

Pour le vérifier, ouvrer une console et taper la commande: 

`python --version
Python 2.7.10`

S'il ne connait pas la commande python, ou qu'il affiche une autre version que celle donnée ci-dessus (2.7.10), vous devez installer python 2.7 à partir de [cette URL](https://www.python.org/downloads/release/python-2718/) en choisissant de télécharger le fichier `Windows x86-64 MSI installer` si vous êtes sous Windows.

Double cliquer sur ce fichier (`Windows x86-64 MSI installer`) pour installer Python sur votre machine.

Si vous avez déjà une autre version de python installée, vous pouvez aussi utiliser virtualenv.

# 2. Téléchargement de l'application

Pour télécharger l'application, 
* soit vous utilisez Git pour cloner le repository, 
* soit vous télécharger le zip associé. 
* soit vous utilisez github desktop

Il ne vous reste plus qu'à lancer le script `EmailDepute.py`:

![](https://github.com/Nicola-31/EmailDepute/blob/master/Aide/Aide10.png)

# 3. Utilisation de l'application

![aqzert](https://github.com/Nicola-31/EmailDepute/blob/master/Aide/Aide11.0.png)

***

_Le bouton "Appliquer la selection" a été supprimé, car inutile: dès qu'une sélection est faite, le résultat s'affiche..._

***

Vous pouvez sélectionner toutes les adresses email de tous les députés si vous cliquer directement sur le bouton "Appliquer la sélection", ou vous pouvez sélectionner :
* un parti, 
* et/ou une région,
* et/ou un département.

## 3.1 Exemple 1

![](https://github.com/Nicola-31/EmailDepute/blob/master/Aide/Aide11.1.png)

## 3.2 Exemple 2

![](https://github.com/Nicola-31/EmailDepute/blob/master/Aide/Aide11.2.png)

## 3.3 Résultats

![](https://github.com/Nicola-31/EmailDepute/blob/master/Aide/Aide11.3.png)

Le résultat de la sélection se trouve dans la zone "Adresses Email". Il suffit de sélectionner les adresses avec le pointeur de la souris, puis de faire CTRL-c pour copier les adresses dans le presse papier, puis de les coller par CTRL-v là où on le désire (dans votre client de messagerie par exemple).

## 3.4 Mise à jour des données depuis Internet

![](https://github.com/Nicola-31/EmailDepute/blob/master/Aide/Aide11.4.png)

En cliquant sur le bouton "Recharger les données depuis internet", vous pouvez récupérer les données depuis le site de l'Assemblée Nationale Française: https://data.assemblee-nationale.fr/acteurs/deputes-en-exercice

# Debug

Un fichier de trace est fourni pour le debug "trace.log".
 




 