# Installation et configuration de Dolibarr

[Dolibarr](http://www.dolibarr.fr/) est utilisé pour gérer la comptabilité de l'association.

## Installation

On récupère la dernière version de Dolibarr avec Git :

```bash
git clone https://github.com/Dolibarr/dolibarr.git
cd dolibarr/
git checkout 4.0.3
```

Puis on crée le fichier de configuration :

```bash
touch htdocs/conf/conf.php
chmod 777 htdocs/conf/conf.php
```

On crée le fichier de configuration d'Apache
`/etc/apache2/sites-available/dolibarr.quai10.org.conf` :

```apache
<VirtualHost *:80>
    ServerName dolibarr.quai10.org
    DocumentRoot /home/quai10/dolibarr/htdocs/
    <Directory /home/quai10/dolibarr/htdocs/>
        Require all granted
    </Directory>
</VirtualHost>
```

On active ensuite le nouvel hôte :

```bash
sudo a2ensite dolibarr.quai10.org
sudo service apache2 reload
```

Vous pouvez ensuite vous connecter sur [dolibarr.quai10.org](https://dolibarr.quai10.org/)
afin de suivre l'assistant d'installation.

À la fin de l'installation,
il reste juste à créer le fichier qui empêche de relancer l'installation.

```bash
touch documents/install.lock
```

## Mise à jour

On déverrouille l'installateur :

```bash
rm documents/install.lock
```

On récupère la dernière version :

```bash
git fetch origin
git checkout 5.0.0
```

Vous pouvez ensuite vous connecter sur [dolibarr.quai10.org](https://dolibarr.quai10.org/)
afin de suivre l'assistant de mise à jour.

À la fin de l'installation, pensez à reverrouiller l'installateur :

```bash
touch documents/install.lock
```
