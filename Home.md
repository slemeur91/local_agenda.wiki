# Local Agenda

**Local Agenda** est une intégration personnalisée pour Home Assistant : des agendas stockés localement, dont chaque événement peut déclencher des services Home Assistant à son **début** et à sa **fin**.

Les actions sont écrites dans l'événement lui-même, dans un petit bloc YAML placé dans sa description. Aucune automatisation n'est nécessaire pour relier un événement à ce qu'il doit faire.

```
---actions---
on_start:
  actions:
    - service: switch.turn_on
      target:
        entity_id: switch.arrosage_pelouse
on_stop:
  actions:
    - service: switch.turn_off
      target:
        entity_id: switch.arrosage_pelouse
---/actions---
```

## Par où commencer

1. [Pourquoi cette intégration ?](Pourquoi-cette-integration) — le retour d'expérience à l'origine du projet.
2. [Installation](Installation) — via HACS ou manuellement.
3. [Créer un agenda](Creer-un-agenda) — puis [créer et modifier des événements](Creer-et-modifier-des-evenements).
4. [Syntaxe des actions](Syntaxe-des-actions) — le bloc `---actions---` en détail.

## Sommaire

| Page | Contenu |
|---|---|
| [Pourquoi cette intégration ?](Pourquoi-cette-integration) | De Jeedom à Home Assistant : 12 agendas et 7 automatisations ramenés à 5 agendas |
| [Installation](Installation) | HACS, installation manuelle, mise à jour, désinstallation |
| [Créer un agenda](Creer-un-agenda) | Ajout de l'intégration, entité créée, fichier de stockage |
| [Créer et modifier des événements](Creer-et-modifier-des-evenements) | Calendrier Home Assistant, récurrence, modification, suppression |
| [Syntaxe des actions](Syntaxe-des-actions) | `on_start`, `on_stop`, appels de service |
| [Conditions](Conditions) | `state`, `or`, `and`, `not` |
| [Panneau Local Agenda](Panneau-Local-Agenda) | Les vues et l'éditeur de la barre latérale |
| [Exemples](Exemples) | Blocs prêts à copier |
| [Cas d'usage : le chauffage](Cas-d-usage-chauffage) | Une installation complète sur deux zones |
| [Fonctionnement interne](Fonctionnement-interne) | Scheduleur, rattrapage, exécution des actions, stockage, API WebSocket |
| [Limitations](Limitations) | Ce que l'intégration ne fait pas |
| [Dépannage et logs](Depannage-et-logs) | Diagnostiquer une action qui ne part pas |

## En bref

- **Version** : 1.4.2
- **Home Assistant** : 2026.4.0 ou plus récent
- **Dépôt** : [slemeur91/local_agenda](https://github.com/slemeur91/local_agenda)
- **Signaler un problème** : [issues](https://github.com/slemeur91/local_agenda/issues)
