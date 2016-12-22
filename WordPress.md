# WordPress

Documentation du setup WordPress utilisé sur [quai10.org](https://quai10.org/).

## Installer un nouveau plugin WordPress

On utilise [Composer](https://getcomposer.org/)
et [WordPress Packagist](https://wpackagist.org/) pour gérer les plugins WordPress.

Pour ajouter un nouveau plugin, il faut donc :

1. Cloner le dépôt [quai10-wordpress](https://github.com/quai10/quai10-wordpress).
1. Éditer le fichier `composer.json`.
1. Dans `require`, ajouter une clef `wpackagist-plugin/[slug du plugin]`
    avec comme valeur la version du plugin souhaitée.
1. Lancer la commande `composer update`.
1. Commiter et pousser les modifications.
