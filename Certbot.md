# Installation et configuration de Certbot

[Certbot](https://certbot.eff.org/)
est un outil permettant de générer facilement des certificats SSL
délivrés par [Let's Encrypt](https://letsencrypt.org/).

## Installation

Certbot est maintenant disponible sous la forme d'un paquet Debian.
Il suffit donc de lancer :

```bash
sudo aptitude install certbot
```

## Création d'un nouveau certificat

Pour créer un nouveau certificat
et activer automatiquement HTTPS pour ce site dans la configuration d'Apache,
on utilise la commande suivante :

```bash
sudo certbot --hsts -d example.quai10.org
```

Une fois le certificat validé,
Certbot demande s'il faut forcer l'utilisation de HTTPS.
Répondez non pour un site public et oui pour une application utilisée en interne.

## Renouvellement des certificats

Les certificats sont normalement renouvelés automatiquement
(le script `/etc/cron.d/certbot` est lancé périodiquement).

Si vous souhaitez lancer le renouvellement manuellement, vous pouvez lancer :

```bash
sudo certbot renew
```

## Mise à jour

Le paquet est mis à jour avec le reste du système :

```bash
sudo aptitude update
sudo aptitude upgrade
```

## Raspberry Pi

Le paquet `certbot` n'est pas (encore) disponible sur Raspian,
donc on utilise [certbot-auto](https://certbot.eff.org/#debianother-apache).
