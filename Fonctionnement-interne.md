# Fonctionnement interne

Cette page décrit ce que fait l'intégration, pour ceux qui veulent comprendre son comportement ou contribuer.

## Origine

Local Agenda combine deux approches :

- le **calendrier local de Home Assistant** pour le socle : événements, récurrence, stockage ICS, interface calendrier native ;
- le **principe de Jeedom**, où l'événement porte et déclenche lui-même ses actions.

## Vue d'ensemble

| Fichier | Rôle |
|---|---|
| `__init__.py` | Enregistrement du panneau et de l'API WebSocket, scheduleur |
| `calendar.py` | Entité `calendar` : lecture, création, modification, suppression, récurrence |
| `actions.py` | Lecture du bloc `---actions---`, évaluation des conditions, appels de service |
| `store.py` | Lecture et écriture du fichier ICS |
| `ws_api.py` | Commandes WebSocket utilisées par le panneau |
| `config_flow.py` | Création d'un agenda depuis l'interface |
| `frontend/panel.js` | Panneau de la barre latérale |

## Le scheduleur

L'intégration ne s'appuie **pas** sur les déclencheurs de calendrier de Home Assistant. Chaque agenda possède son propre minuteur, qui s'exécute **toutes les 20 secondes**.

À chaque passage :

1. Si l'entité de l'agenda est désactivée, rien n'est fait.
2. Les événements proches de l'instant présent sont récupérés (22 secondes avant et après), occurrences récurrentes comprises.
3. Les événements sans bloc d'actions sont écartés.
4. Si le **début** de l'événement est tombé dans les 22 dernières secondes, `on_start` est exécuté.
5. Si la **fin** de l'événement est tombée dans les 22 dernières secondes, `on_stop` est exécuté.

Une action part donc au premier passage qui suit l'heure prévue : jamais en avance, et avec au plus une vingtaine de secondes de retard. La fenêtre de 22 secondes, légèrement plus large que l'intervalle de 20 secondes, garantit qu'aucune transition ne tombe entre deux passages.

## La déduplication

Comme la fenêtre est plus large que l'intervalle, une même transition peut être vue par deux passages consécutifs. Chaque déclenchement est donc mémorisé sous une clé :

```
start_key = "{entry_id}:{uid}:{start_iso}:start"
stop_key  = "{entry_id}:{uid}:{end_iso}:stop"
```

Une clé déjà enregistrée n'est pas rejouée.

La clé contient l'**horodatage de l'occurrence**. Deux conséquences :

- chaque occurrence d'un événement récurrent a sa propre clé, alors que toutes partagent le même `uid` ;
- chaque événement est suivi indépendamment des autres. Des événements qui se croisent (A démarre, B démarre, A s'arrête, B s'arrête) ou qui s'enchaînent de très près ne se perturbent pas.

Les clés sont conservées **en mémoire** et purgées régulièrement. Elles sont perdues au redémarrage de Home Assistant (voir [Limitations](Limitations)).

## L'exécution des actions

Pour une phase donnée :

1. Le bloc est extrait de la description et lu comme du YAML.
2. S'il y a des conditions, elles sont évaluées. Une seule condition fausse au premier niveau annule la phase.
3. Les appels de service sont lancés dans l'ordre, sans attendre la fin de chacun.

Une erreur sur un appel est journalisée et n'empêche pas les suivants. Voir [Dépannage et logs](Depannage-et-logs).

## Le stockage

Chaque agenda est un fichier ICS standard :

```
config/.storage/local_agenda_<nom>.ics
```

Ce stockage est distinct de celui de l'intégration native `local_calendar`.

Le fichier est lu une fois au démarrage, puis gardé en mémoire. Chaque modification est écrite sur le disque. Au chargement, les événements sans date de début (restes d'exceptions orphelines) sont retirés du fichier, avec un avertissement dans les logs.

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
