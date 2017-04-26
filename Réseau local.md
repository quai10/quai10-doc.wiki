# Structure du réseau local

## Connexion internet

Le local possède deux connexions internet :

* Une connexion FTTLA fournie par SFR (100 mb/s en download et 5 mb/s en upload).
  Son adresse IP est dynamique
  (susceptible de changer à chaque redémarrage de la box).
* Une connexion ADSL fournie par OVH (~14 mb/s en download et ~1 mb/s en upload).
  Son adresse IP est fixe (`entrepot.quai10.org`).

Les deux connexions sont agrégées
grâce au système [OverTheBox](https://www.ovhtelecom.fr/overthebox/) d'OVH.
Les coworkers peuvent donc se connecter à n'importe quel réseau wi-fi ou par cable
et les connexion sont réparties de manière transparente en SFR et OVH.
Comme le système utilise un VPN,
de l'extérieur toutes les connexions viennent d'OVH (de `vpn.quai10.org` plus précisément).

### Réseaux wi-fi

Il existe plusieurs réseaux wi-fi dans le local :

* **Quai_10_Openspace** : relié à la box OVH, passe par l'OTB
* **Quai_10_Réunion** : relié à la box SFR, passe par l'OTB
* **Quai_10_Réunion_5Ghz** : relié à la box SFR, passe par l'OTB
* **Quai_10_Public** : relié à la box SFR, passe par la connexion SFR (sans OTB),
  isolé du reste du réseau local

Le réseau *Quai_10_Public* est prévu pour les personnes de passages,
les autres sont utilisés par les coworkers.

## Carte du réseau

![Carte du réseau](img/network.png)
