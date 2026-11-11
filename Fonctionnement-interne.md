# Fonctionnement interne

Cette page décrit ce que fait l'intégration, pour ceux qui veulent comprendre son comportement ou contribuer.

## Origine

Local Agenda combine deux approches :

- le **calendrier local de Home Assistant** pour le socle : événements, récurrence, stockage ICS, interface calendrier native ;
- le **principe de Jeedom**, où l'événement porte et déclenche lui-même ses actions.

## Vue d'ensemble

| Fichier | Rôle |
|---|---|
| `__init__.py` | Enregistrement du panneau et de l'API WebSocket, démarrage du scheduleur |
| `calendar.py` | Entité `calendar` : lecture, création, modification, suppression, récurrence |
| `actions.py` | Lecture du bloc `---actions---`, évaluation des conditions, exécution des actions par le moteur de scripts |
| `store.py` | Lecture et écriture du fichier ICS |
| `scheduler.py` | Scheduleur : exécution des débuts et des fins, rattrapage après redémarrage |
| `ws_api.py` | Commandes WebSocket utilisées par le panneau |
| `config_flow.py` | Création d'un agenda depuis l'interface |
| `frontend/panel.js` | Panneau de la barre latérale |

## Le scheduleur

L'intégration ne s'appuie **pas** sur les déclencheurs de calendrier de Home Assistant. Chaque agenda a son propre scheduleur (`scheduler.py`).

Le scheduleur retient **l'instant jusqu'auquel il a traité l'agenda**. À chaque passage, il traite tous les débuts et toutes les fins tombés entre cet instant et maintenant, puis avance l'instant à maintenant. Une transition est donc traitée une fois et une seule, quel que soit l'écart entre deux passages : il n'y a plus de fenêtre de temps ni de mémoire des déclenchements.

Un passage a lieu :

- **à l'heure exacte** de la prochaine transition, grâce à un minuteur posé à chaque passage ;
- **toutes les 20 secondes**, par sécurité ;
- **juste après une modification** de l'agenda (création, modification, suppression d'un événement, depuis le calendrier ou le panneau).

À chaque passage :

1. Si l'entité de l'agenda est désactivée, ou l'agenda suspendu depuis le panneau, rien n'est exécuté (voir plus bas).
2. Les événements de l'intervalle sont récupérés, occurrences récurrentes comprises.
3. Les événements sans bloc d'actions sont écartés.
4. Les transitions sont exécutées dans l'ordre chronologique. À la même heure, les **fins passent avant les débuts** : ce qu'un événement éteint ne défait pas ce que le suivant vient d'allumer.

### Après un redémarrage

L'instant traité est enregistré sur le disque (`config/.storage/local_agenda.scheduler.<entry_id>`). Au démarrage suivant, une fois Home Assistant entièrement démarré, le scheduleur rattrape ce qui s'est passé pendant l'arrêt :

| Pendant l'arrêt | Ce qui est exécuté |
|---|---|
| Un événement a commencé et il est toujours en cours | son `on_start` |
| Un événement commencé avant l'arrêt s'est terminé | son `on_stop` |
| Un événement a commencé et s'est terminé | rien |

Le rattrapage remonte au plus à 7 jours. Au tout premier démarrage (installation ou mise à jour depuis une version antérieure à 1.3.0), rien n'est rattrapé.

### Événement supprimé ou raccourci pendant qu'il est en cours

Le scheduleur retient les événements dont il a traité le début et qui ont un `on_stop`. Si l'un d'eux n'est plus en cours avant d'avoir atteint sa fin (supprimé, déplacé ou raccourci à une fin déjà passée), son `on_stop` est exécuté aussitôt, tel qu'il était au début de l'événement. Un événement simplement prolongé ou dont le début est avancé reste en cours : rien n'est exécuté. Cette mémoire est enregistrée avec l'instant traité et survit donc à un redémarrage.

### Agenda désactivé ou suspendu

Tant que l'entité de l'agenda est désactivée, ou que l'agenda est suspendu, rien n'est exécuté et ce qui tombe pendant ce temps n'est pas rattrapé. Le scheduleur **oublie** aussi les `on_stop` des événements en cours : ils ne s'exécutent pas à la réactivation, où ils déferaient, avec des heures de retard, ce qu'un autre agenda a pu régler entre-temps.

À la réactivation (ou à la reprise), seules les transitions suivantes s'appliquent. Avec l'option **Appliquer l'événement en cours à l'activation** (menu ⋮ de l'agenda dans le panneau), le `on_start` des événements alors en cours est exécuté aussitôt, comme s'ils venaient de commencer, et leur `on_stop` s'exécutera à leur fin. Exemple : une automatisation active l'agenda « Télétravail » à 00:15 ; le chauffage prend tout de suite le mode de l'événement commencé à 23:50, sans attendre le suivant.

### Historique des exécutions

Les 100 dernières exécutions sont enregistrées avec l'état du scheduleur et affichées dans la vue **Exécutions** du panneau. Les actions tournant en arrière-plan, une erreur survenue pendant leur exécution (service inconnu, entité injoignable…) met à jour la ligne correspondante après coup : elle passe en **erreur**, avec le message.

## L'exécution des actions

Pour une phase donnée :

1. Le bloc est extrait de la description et lu comme du YAML.
2. S'il y a des conditions, elles sont évaluées. Une seule condition fausse au premier niveau annule la phase.
3. Les actions sont confiées au moteur de scripts de Home Assistant, en arrière-plan : un `delay` ne retient pas le scheduleur.

Deux modes d'exécution, selon le contenu de la liste :

- **Uniquement des appels de service** (la seule forme possible avant la version 1.3.0) : chaque appel part de son côté, dans l'ordre, sans attendre le précédent. Un appel qui échoue n'empêche pas les suivants. C'est le comportement historique, conservé tel quel.
- **Toute autre liste** (`delay`, `if`, `choose`, `wait_template`…) : elle s'exécute comme un script, chaque étape attendant la précédente ; une erreur arrête la suite.

Voir [Syntaxe des actions](Syntaxe-des-actions) et [Dépannage et logs](Depannage-et-logs).

## Le stockage

Chaque agenda est un fichier ICS standard :

```
config/.storage/local_agenda_<nom>.ics
```

Ce stockage est distinct de celui de l'intégration native `local_calendar`.

Le fichier est lu une fois au démarrage, puis gardé en mémoire. Chaque modification est écrite sur le disque. Les lectures (scheduleur, panneau, calendrier de Home Assistant) partagent une copie analysée une seule fois par version enregistrée. Au chargement, les événements sans date de début (restes d'exceptions orphelines) sont retirés du fichier, avec un avertissement dans les logs.

Les événements sont regroupés par `uid` avant le calcul des occurrences, de sorte que les exceptions d'une série soient appliquées à leur événement d'origine. Un événement malformé est ignoré sans bloquer les autres.

## L'API WebSocket

Le panneau communique avec Home Assistant par des commandes dédiées.

| Commande | Rôle |
|---|---|
| `local_agenda/list_calendars` | Liste les agendas (identifiant d'entrée, nom, entité) |
| `local_agenda/get_events` | Liste les événements d'un agenda, événements d'origine uniquement |
| `local_agenda/get_actions` | Lit le bloc d'actions d'un événement |
| `local_agenda/set_actions` | Écrit le bloc d'actions dans la description et enregistre le fichier |
| `local_agenda/delete_event` | Supprime un événement, avec toutes ses exceptions |
| `local_agenda/get_ha_services` | Liste les services disponibles |
| `local_agenda/get_ha_entities` | Liste les entités et leur état |

## L'événement `local_agenda_updated`

À chaque création, modification ou suppression d'événement, l'intégration émet sur le bus de Home Assistant un événement `local_agenda_updated` contenant l'`entry_id` de l'agenda concerné. Le panneau s'y abonne pour rafraîchir sa liste.

Cet événement peut aussi servir de déclencheur dans vos propres automatisations, par exemple pour être notifié d'un changement de planning.
