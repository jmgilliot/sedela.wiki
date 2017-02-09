Pour ajouter des fonctionnalités à l'application Cozy Portfolio, il vous sera nécessaire de mettre en place l'environnement de développement qui vous permettra de lancer une instance Cozy Cloud pour le développement et d'y déployer votre application. Vous retrouver ici toutes les étapes nécessaires, de la configuration de l'environnement jusqu'au déploiement de votre application Cozy Cloud.

Installation et configuration

La configuration de l'environnement de développement en local est décrite dans un tutoriel dédié (en anglais) sur le site Cozy Cloud.

Voici la liste des éléments/logiciels indispensables pour l'environnement de développement :

Git
NodeJS (>=4.3) (Page officielle)
Virtual Box (Site web de Virtual Box)
Vagrant (Site web de Vagrant)
cozy-dev module NodeJS installé de manière globale

Vous pouvez récupérer le répertoire git (ou votre fork) en local grâce en utilisant git clone. Par exemple pour récupérer le répertoire de Cozy Portfolio (dans un dossier nommé "cozy-portfolio"), voici la commande complète :

$ git clone https://github.com/CPatchane/cozy-portfolio.git
Puis il faut se placer dans le dossier correspondant, configurer et installer les dépendances de l'application via npm (installé normalement avec NodeJS) avec la commande suivante :

$ cd cozy-portfolio
$ npm install

Démarrage de l'environnement

La toute première chose à faire est de se placer (si ce n'est pas déjà fait) dans le dossier/répertoire de votre application (ici nommé sedela) :

$ cd sedela
Puis, si c'est la première fois que vous lancer l'application, il faut configurer, installer et lancer l'environnement cozy-dev :

#Télecharger l'Environnement
$ cozy-dev vm:init

#Démarrer l'environnement
$ cozy-dev vm:start

#Vérifier si l'environnement est correctement démarré
$ cozy-dev vm:status

#Si c'est le cas, on peut mettre à jour l'environnement (fortement recommandé)
$ cozy-dev vm:update
Pour les fois suivantes, pour démarrer votre environnement déjà installé, il suffira juste de faire les trois dernières étapes ( à savoir start, status puis update). A partir de maintenant, vous pouvez accéder au Cozy Cloud local de votre environnement via localhost sur le port 9104. Cepedant, votre application n'apparait pas car il faut maintenant la démarrer et la déployer.

Pour visualiser une modification de code, il faut lancer la commande (en root dans le répertoire du projet)

$cozy-dev proxify http://localhost:9104

Vous pourrez alors visualiser les modifications sans avoir à tout réinstaller. 
