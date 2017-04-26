# Caractéristiques de l'hébergement

## VPS

Le [site web](https://quai10.org/) et [Dolibarr](https://dolibarr.quai10.org/)
sont hébergés sur un [VPS OVH](https://www.ovh.com/fr/vps/)
(offre *VPS 2014 Classic 1*).

Le système d'exploitation installé est Debian Jessie.

L'utilisateur avec lequel tournent ces applications web est `quai10`.
La connexion se fait à l'aide de clefs SSH.

### Serveur Apache

Le serveur web utilisé est [Apache](http://httpd.apache.org/).
La configuration se trouve dans le dossier `/etc/apache2/sites-enabled/`.

### Base de données

Le serveur de base de données utilisé est [MySQL](https://www.mysql.com/).
Le serveur n'est accessible que depuis le VPS,
mais [phpMyAdmin](https://quai10.org/phpmyadmin/)
permet de manipuler la base de données via une interface web.

### HTTPS

Afin d'activer HTTPS sur le site, on utilise des certificats [Let's Encrypt](https://letsencrypt.org/).
Ils sont générés à l'aide de [Certbot](https://certbot.eff.org/)
et renouvelés automatiquement via le script `/etc/cron.d/certbot`.

### DNS

Le serveur DNS utilisé pour [quai10.org](https://quai10.org/) est celui d'OVH.
La configuration du domaine et des sous-domaines se fait donc dans le [manager d'OVH](https://www.ovh.com/manager/web/).

### Mails

Les mails étaient autrefois gérés par ce serveur,
mais on utilise maintenant le service de mail d'OVH.

## Raspberry Pi

En plus du VPS, un [Raspberry Pi](https://www.raspberrypi.org/)
est installé dans l'Entrepôt.
Il est utilisé principalement
pour le [monitoring](https://monitoring.quai10.org/nagios3/) du réseau local
et les [sauvegardes](https://monitoring.quai10.org/elkarbackup/) du VPS.

Le système d'exploitation utilisé est Debian Wheezy.

L'utilisateur utilisé pour se connecter est `pi`.
La connexion se fait à l'aide de clefs SSH.
