`easy_poll` (sondage facile) permet à des enseignants de mettre en place facilement des tests de positionnement, de les faire passer à une liste d'élèves et d'exporter les résultats dans un format lisible par tous.

# Caractéristiques
* Interface facile à utiliser
* Exportation des résultats au format CSV (lisible par Excel et LibreOffice Calc)
* Gestion de comptes administrateurs pour les enseignants, de compte utilisateurs pour les élèves

# Dépendances
Avant d'installer le programme, il est nécessaire d'installer : 
* node.js version 0.10 ou plus récent (voir https://nodejs.org/). 
* mongodb (voir https://www.mongodb.org/)
* python 2 (voir https://python.org)
* ruby (voir https://www.ruby-lang.org/fr)
* SASS (une fois ruby installé, lancer dans un terminal `gem install sass`)
* *Optionnel*, git (voir https://git-scm.com/)

# Instructions pour Linux
Ces instructions utilisent la ligne de commande et nécessitent un accès au serveur où réaliser l'installation. Si vous n'y avez pas accès, merci de me contacter directement ou de soumettre une `issue` [ici](https://github.com/cphyc/easy_poll/issues/new) (une demande) pour que les instructions dans votre cas soient spécifiées.

Une fois connecté à votre serveur, il vous faut créer le dossier où vous installerez le logiciel, le télécharger, le configurer et le lancer en suivant les commandes ci-dessous (les lignes non grisées sont à taper dans la ligne de commande, les lignes grisées sont des commentaires explicatifs) : 
```bash
# Vérifiez que vous avez les programmes demandés
## Vérifiez l'installation de node.
## vous devez voir une ligne disant 'v0.10.xx', par exemple 'v0.10.40'
node --version
## Vérifiez l'installation de python.
## Vous devez voir une ligne disant 'Python 2.xx.yy', par exemple 'Python 2.7.11'
python --version
## Vérifiez l'installation de mongodb.
## vous ne devez pas voir de ligne disant "command not found" ou "commande non trouvée"
mongod --version
## Vérifiez l'installation de git.
## vous ne devez pas voir de ligne disant "command not found" ou "commande non trouvée"
git --version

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

# Le logiciel a des dépendances qu'il installe automatiquement en lançant la commande suivante (celle-ci peut prendre du temps). Si elle renvoie des erreurs, merci de me contacter
npm install
```

# Configurer les sondages
Copiez le fichier server/config/local.env.sample.js vers server/config/local.env.js et éditez le:
```bash
cp server/config/local.env.sample.js server/config/local.env.js
nano server/config/local.ens.js
```

Le fichier est constitué de variables (par exemple `DOMAIN`) auxquelles sont attribuées des valeurs (par exemple `http://localhost:9000`). Il est *important* de respecter la structure du fichier (ne supprimez pas les guillemets doubles, simples, virgules et accolades). Vous devez configurer le serveur en attribuant aux variables ci-dessous la valeur qui correspond à votre cas.

| Variable | explication |
|----------|-------------|
| `DOMAIN` | le nom de domaine, par exemple `http://exemple.com`  |
| `SESSION_SECRET` | une chaîne de caractère aléatoire (mesure de sécurité). Vous pouvez en générer un tout seul [ici](https://duckduckgo.com/?q=password+strong+20&ia=answer) |
| `GOOGLE_ID` | si vous voulez vous connecter une utilisant votre compte google, mettez-ici l'id google |
| `GOOGLE_SECRET` | si vous voulez vous connecter une utilisant votre compte google, mettez-ici la clé google |
| `ROOTS` | Une liste d'utilisateurs administrateurs. Les mails sont optionnels, voir l'exemple ci-dessous   |

```js
ROOTS: [
    { 
      name: 'toto',
      password: 'motdepassedetoto'
    }, {
      name: 'tata',
      password: 'motdepassedetata'
    }]
```

**IMPORTANT** : vérifiez que les lignes 

# Lancement
Maitenant que tout est configuré, vous pouvez tester l'installation:

```bash
node node_modules/grunt-cli/bin/grunt serve
```

Si tout s'est bien passé, un navigateur web a du s'ouvrir (sauf si vous êtes sur un serveur distant) et vous montrer la page d'accueil des sondages. Si tel est le cas, arrêtez le serveur (Control-C dans la ligne de commande).

Vous pouvez alors lancer (enfin) le programme : 
```bash
node node_modules/grunt-cli/bin/grunt serve:dist
```

# Servir derrière un proxy
Vous avez maintenant le logiciel qui tourne sur votre serveur. Il faut y donner accès via internet. Pour cela, vous pouvez soit y accéder directement (peu recommandé pour des raisons de sécurité) ou le mettre 'derrière' un serveur web, comme Apache ou nginx. L'un d'eux devrait être installé sur votre serveur.

Dans la suite, si vous avez un nom de domaine, par exemple 'exemple.com', les instructions vous permettrons de rendre le programme accessible à l'adresse http://sondage.exemple.com.

## Configuration pour Apache (Linux)
Voici un exemple de configuration pour Apache, à sauvegarder dans `/etc/apache2/sites-available/sondage.conf` (sur Linux) : 

```Apache
<VirtualHost *:80>
    ServerAdmin <MAIL DE L'ADMINSTRATEUR>
    ServerName sondage.exemple.com

    ProxyPass / http://localhost:9000/
    ProxyPassReverse / http://localhost:9000/

    #Logfiles
    ErrorLog </chemin/vers/les/rapports/derreur.log>

</VirtualHost>
```

Il faut ensuite activer le site en lançant la commande `sudo a2ensite sondage` puis `sudo service apache2 reload`. Votre site est alors accessible à l'adresse `http://sondage.exemple.com` sur Internet!

## Configuration pour nginx (Linux) : 
Éditez le fichier: `/etc/nginx/sites-enabled/sondage` et remplissez-le comme suit:
```nginx
server {
    listen 80;
    server_name sondage.exemple.com;
    access_log </chemin/vers/les/rapports/dacces.log>;
    location / {
        proxy_pass    http://localhost:9000/;
    }
}
```
Rechargez la configuration en lançant la commande `sudo nginx -s reload`.