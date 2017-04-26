# Outils de sauvegardes

## AutoMySQLBackup

[AutoMySQLBackup](https://sourceforge.net/projects/automysqlbackup/)
est utilisé pour faire des sauvegardes quotidiennes des bases de données du VPS.
Les fichiers SQL générés sont stockés directement sur le VPS dans le dossier `/var/lib/automysqlbackup/`.

Ces fichiers peuvent être importés via phpMyAdmin ou la commande MySQL `source`
et permettent donc de restaurer facilement
une version plus ancienne de la base de données.

## ElkarBackup

Afin d'éviter de perdre nos données en cas de problème matériel avec le VPS,
[ElkarBackup](http://www.elkarbackup.org/) est installé sur le Raspberry Pi de l'Entrepôt.

Ce logiciel effectue des copies régulières des éléments suivants :

* Le code source et les documents PDF de Dolibarr ;
* Le code source et les images du site web ;
* Les sauvegardes des bases de données générées par AutoMySQLBackup.

Il est administrable via une [interface web](https://monitoring.quai10.org/elkarbackup/).
