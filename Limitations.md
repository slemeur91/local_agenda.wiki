# Limitations

## Déclenchement

- **Rattrapage limité.** Après un arrêt de Home Assistant, seuls les débuts d'événements encore en cours et les fins d'événements commencés avant l'arrêt sont rattrapés, sur 7 jours au plus. Voir [Fonctionnement interne](Fonctionnement-interne#après-un-redémarrage).
- **Pas de réapplication de l'état.** L'intégration réagit aux transitions. Elle ne réapplique pas `on_start` pour un événement déjà commencé quand une condition devient vraie plus tard, ni après la réactivation d'un agenda.
- **Agenda désactivé.** Les transitions tombées pendant qu'un agenda est désactivé ne sont pas rattrapées à sa réactivation.
- **Événements « toute la journée ».** L'intégration est prévue pour des événements avec des heures précises. Un événement sur la journée entière est ramené à minuit, heure locale ; préférez un événement de 00:00 à 23:59 si vous avez besoin de ce comportement.

## Actions

- **Actions longues interrompues.** Une action avec un `delay` ou une attente s'arrête si Home Assistant redémarre pendant son exécution, comme dans une automatisation.
- **Deux modes d'exécution.** Une liste composée uniquement d'appels de service garde le comportement historique (appels indépendants, sans attente). Pour enchaîner des appels en attendant chacun, ajoutez une autre étape, par exemple un `delay`. Voir [Syntaxe des actions](Syntaxe-des-actions#comment-les-actions-sont-exécutées).

## Conditions

- **Cinq types** : `state`, `numeric_state`, `or`, `and`, `not`. Pas de `time`, `template`, `sun`, etc. dans les conditions de l'événement ; ils restent possibles dans les actions, avec `if` ou `condition`.
- **Types inconnus bloquants** : une condition d'un type non pris en charge est considérée comme non remplie.
- **Évaluation à l'instant du déclenchement** uniquement.

Voir [Conditions](Conditions).

## Panneau

- Le panneau est récent et n'a pas encore été complètement éprouvé.
- Il modifie les actions d'événements existants ; il ne crée pas d'événements et ne change pas leurs horaires.
- Seul l'événement d'origine de chaque série récurrente est affiché, pas les occurrences modifiées individuellement.
- Les conditions complexes et les actions autres qu'un simple appel de service (`delay`, `if`, données imbriquées…) sont affichées en lecture seule et conservées telles quelles.

Voir [Panneau Local Agenda](Panneau-Local-Agenda).

## Agendas

- Deux agendas ne peuvent pas porter le même nom.
- La suppression d'un agenda ne supprime pas son fichier `.ics`.
- Les agendas sont locaux : il n'y a pas de synchronisation avec un calendrier externe (Google, CalDAV, etc.).
