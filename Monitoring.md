# Outils de monitoring

## Nagios

[Nagios](https://www.nagios.org/) est installé sur le Raspberry Pi
afin de surveiller le réseau local ainsi le VPS.

Il envoie à intervalle régulier un ping (ainsi qu'une requête HTTP si c'est pertinent)
vers chaque machine à surveiller et prévient par mail si une machine cesse de répondre.

L'[interface web](https://monitoring.quai10.org/nagios3/)
permet d'avoir un aperçu de l'état de chaque machine.

Les fichiers de configuration se trouvent dans `/etc/nagios3/conf.d/`.

Nagios surveille les éléments suivants :

* La box SFR ;
* Le modem OVH ;
* L'OverTheBox ;
* Le VPS.

## Sonde Atlas

Une [sonde Atlas](https://atlas.ripe.net/about/probes/)
est présente dans l'Entrepôt afin de mesurer la qualité de la connexion.
Il s'agit de la [sonde #28351](https://atlas.ripe.net/probes/28351/).

Ces sondes permettent à des chercheurs de lancer
des mesures de la qualité du réseau internet en Europe.
Elle ne surveille **pas** le réseau local.

Elle effectue des pings vers plusieurs serveurs extérieures à intervalle régulier
et prévient par mail si la connexion ne fonctionne pas correctement.
Un mail récapitulatif est également envoyé chaque mois
avec le temps de déconnexion du mois.

## OverTheBox

L'[interface d'administration de l'OverTheBox](http://overthebox.ovh/)
permet également de surveiller le réseau en temps réel.

La page d'accueil affiche l'état des différentes connexions,
le trafic sur chacune d'entre elles
et la liste des appareils connectés au réseau local.

La page *OverTheBox > LAN Traffic* permet de surveiller
la consommation en bande passante de chaque appareil
(utile pour détecter si quelqu'un abuse du débit).
