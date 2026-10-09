# Installation

## Prérequis

- Home Assistant **2026.4.0** ou plus récent.
- [HACS](https://hacs.xyz/) 2.0.0 ou plus récent pour l'installation via HACS.

Les dépendances Python (`icalendar` et `recurring-ical-events`) sont installées automatiquement par Home Assistant.

## Via HACS (recommandé)

[![Ouvrir le dépôt dans HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=slemeur91&repository=local_agenda&category=integration)

1. Cliquez sur le bouton ci-dessus, ou ajoutez `https://github.com/slemeur91/local_agenda` comme dépôt personnalisé de type **Intégration** dans HACS.
2. Installez **Local Agenda**.
3. Redémarrez Home Assistant.

## Manuellement

1. Téléchargez le dépôt.
2. Copiez le dossier `custom_components/local_agenda` dans le dossier `config/custom_components/` de votre installation.
3. Redémarrez Home Assistant.

## Après l'installation

Deux choses apparaissent :

- **Local Agenda** devient disponible dans **Paramètres → Appareils et services → Ajouter une intégration**. Voir [Créer un agenda](Creer-un-agenda).
- Une entrée **Local Agenda** s'ajoute à la barre latérale dès qu'un premier agenda existe. Voir [Panneau Local Agenda](Panneau-Local-Agenda).

## Mise à jour

Mettez à jour depuis HACS (ou remplacez le dossier à la main), puis redémarrez Home Assistant.

Après une mise à jour, rechargez complètement la page du navigateur pour que le panneau utilise la nouvelle version de son script.

## Désinstallation

1. Dans **Paramètres → Appareils et services → Local Agenda**, supprimez chaque agenda.
2. Désinstallez l'intégration depuis HACS, ou supprimez le dossier `custom_components/local_agenda`.
3. Redémarrez Home Assistant.

Les fichiers d'événements ne sont **pas** supprimés : ils restent dans `config/.storage/` sous le nom `local_agenda_<nom>.ics`. Supprimez-les à la main si vous ne voulez pas les conserver. Recréer un agenda portant le même nom reprend le fichier existant.
