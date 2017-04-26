# Installation et configuration de WordPress

Documentation du setup WordPress utilisé sur [quai10.org](https://quai10.org/).

## Workflow

Tout le WordPress est géré dans le dépôt [quai10-wordpress](https://github.com/quai10/quai10-wordpress).
Il possède deux branches, `master` et `develop`.

`master` correspond à ce qui est en [production](https://quai10.org/)
et `develop` à ce qui est en [préproduction](https://quai10.org/preprod/).
Afin de suivre plus facilement l'historique des modifications, on utilise des tags
avec un [versioning sémantique](http://semver.org/).

Pour mettre facilement en ligne des modifications,
il existe des commandes `grunt staging` et `grunt prod`
qui se connectent automatiquement via SSH pour mettre à jour le code sur quai10.org.

### Le thème

Le thème se trouve dans le dépôt [quai10-template](https://github.com/quai10/quai10-template).

Tout comme le WordPress, il possède des branches `master` et `develop`.

## Installer un nouveau plugin WordPress

On utilise [Composer](https://getcomposer.org/)
et [WordPress Packagist](https://wpackagist.org/) pour gérer les plugins WordPress.

Pour ajouter un nouveau plugin, il faut donc (dans `quai10-wordpress`) :

1. Éditez le fichier `composer.json`.
1. Dans `require`, ajoutez une clef `wpackagist-plugin/[slug du plugin]`
    avec comme valeur la version du plugin souhaitée.
    (Exemple: `"wpackagist-plugin/events-manager": "~5.6.0"`)
1. Lancez la commande `composer update`.
1. Commitez et poussez les modifications.

## Mettre le site à jour (en préproduction)

Dans `quai10-template` :

1. Commitez et poussez vos modifications du thème (dans la branche `develop`).

Dans `quai10-wordpress` :

1. Assurez-vous que `composer.json`
    demande la version de développement du thème :
    `"quai10/quai10-template": "dev-develop"`
1. Lancez `composer update`.
1. Committez les modifications de `composer.lock`.
1. Lancez `grunt staging`.

## Mettre le site à jour (en production)

Dans `quai10-template` :

1. Taguez et poussez une nouvelle version du thème (dans la branche `master`).

Dans `quai10-wordpress` :

1. Assurez-vous que `composer.json`
    ne demande que des versions stables (pas de version commençant `dev-`).
1. Assurez-vous que le fichier `composer.json`
    ne comporte pas d'erreur : `composer validate`.
1. Taguez et poussez une nouvelle version du WordPress
    (dans la branche `master`).
1. Lancez `grunt prod`.
