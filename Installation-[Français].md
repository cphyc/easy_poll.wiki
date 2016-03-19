`easy_poll` (sondage facile) permet à des enseignants de mettre en place facilement des tests de positionnement, de les faire passer à une liste d'élèves et d'exporter les résultats dans un format lisible par tous.

# Caractéristiques
* Interface facile à utiliser
* Exportation des résultats au format CSV (lisible par Excel et LibreOffice Calc)
* Gestion de comptes administrateurs pour les enseignants, de compte utilisateurs pour les élèves

# Dépendances
Avant d'installer le programme, il est nécessaire d'installer : 
* node.js version 0.10 (voir https://nodejs.org/)
* mongodb (voir https://www.mongodb.org/)
* python 2 (voir https://python.org)
* *Optionnel*, git (voir https://git-scm.com/)

# Instructions pour Linux
Ces instructions utilisent la ligne de commande et nécessitent un accès au serveur où réaliser l'installation. Si vous n'y avez pas accès, merci de me contacter directement ou de soumettre une `issue` [ici](https://github.com/cphyc/easy_poll/issues/new) (une demande) pour que les instructions dans votre cas soient spécifiées.

Une fois connecté à votre serveur, il vous faut créer le dossier où vous installerez le logiciel, le télécharger, le configurer et le lancer en suivant les commandes ci-dessous (les lignes non grisées sont à taper dans la ligne de commande, les lignes grisées sont des commentaires explicatifs) : 
```bash
# Vérifiez que vous avez les programmes demandés
## vous devez voir une ligne disant 'v0.10.xx', par exemple 'v0.10.40'
node --version
## vous devez voir une ligne disant 'Python 2.xx.yy', par exemple 'Python 2.7.11'

# Rendez vous dans le dossier où installer le logiciel
cd /chemin/vers/le/dossier/dinstallation

# Récupérez une copie du logiciel (si vous utilisez git)
git clone https://github.com/cphyc/easy_poll.git

# Récupérez une copie du logiciel (si vous n'utilisez pas git)
wget https://github.com/cphyc/easy_poll/archive/master.zip
unzip master.zip
mv easy_poll-master easy_poll

# Un nouveau dossier appelé "easy_poll" a été créé, entrez-dedans
cd easy_poll

# Le logiciel a des dépendances qu'il installe automatiquement en lançant la commande suivante:
npm install
```