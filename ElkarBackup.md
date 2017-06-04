# Installation et configuration d'ElkarBackup

[ElkarBackup](http://www.elkarbackup.org/)
est utilisé pour gérer les sauvegardes de données importantes.

## Installation

Par chance, le logiciel est disponible sous forme de paquet Debian.
On peut donc l'installer facilement.

Il suffit d'ajouter cette ligne dans `/etc/apt/sources.list` :

```apt
deb http://elkarbackup.org/apt/debian jessie main
```

Puis de lancer ces commandes :

```bash
sudo aptitude update
sudo aptitude install elkarbackup
```

On crée le fichier de configuration d'Apache
`/etc/apache2/sites-available/elkarbackup.conf` :

```apache
<VirtualHost *:80>
    ServerName backup.quai10.org

    DocumentRoot /usr/share/elkarbackup/web

    <directory /usr/share/elkarbackup/web>
        RewriteEngine On
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteRule ^(.*)$ app.php [QSA,L]
        AllowOverride None
    </directory>

    ErrorLog ${APACHE_LOG_DIR}/elkarbackup.error.log

    # Possible values include: debug, info, notice, warn, error, crit,
    # alert, emerg.
    LogLevel warn

    CustomLog ${APACHE_LOG_DIR}/elkarbackup.access.log combined
</VirtualHost>
```

On active ensuite le nouvel hôte :

```bash
sudo a2ensite elkarbackup
sudo service apache2 reload
```

## Configuration

La configuration se fait via l'[interface web](https://backup.quai10.org/).

## Mise à jour

Le paquet est mis à jour avec le reste du système :

```bash
sudo aptitude update
sudo aptitude upgrade
```
