# Installation et configuration de Nagios

[Nagios](https://www.nagios.org/)
est utilisé pour gérer le monitoring de nos différentes machines.

## Installation

Le logiciel est disponible sous forme de paquet Debian.
On peut donc l'installer facilement :

```bash
sudo aptitude update
sudo aptitude install nagios3
```

On crée le fichier de configuration d'Apache
`/etc/apache2/sites-available/nagios.conf` :

```apache
<VirtualHost *:80>
    ServerName monitoring.quai10.org
    DocumentRoot /usr/share/nagios3/htdocs
    Alias /stylesheets /etc/nagios3/stylesheets
    Include /etc/apache2/conf-enabled/nagios3.conf
</VirtualHost>
```

On active ensuite le nouvel hôte :

```bash
sudo a2ensite nagios
sudo service apache2 reload
```

## Configuration

La configuration se fait dans `/etc/nagios3/conf.d/`.

Voici un exemple d'hôte à surveiller :

```nagios
define host {
    use         generic-host
    host_name   google
    alias       Google
    address     google.fr
}
```

Pour que les modifications s'appliquent, il faut lancer :

```bash
sudo service nagios3 reload
```

On peut ensuite voir l'état du monitoring via l'[interface web](https://monitoring.quai10.org/).

## Mise à jour

Le paquet est mis à jour avec le reste du système :

```bash
sudo aptitude update
sudo aptitude upgrade
```
