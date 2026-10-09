# Limitations

## Déclenchement

- **Précision d'une vingtaine de secondes.** Le scheduleur passe toutes les 20 secondes : une action part au premier passage qui suit l'heure prévue, donc avec 0 à 20 secondes de retard environ. L'intégration ne convient pas aux besoins à la seconde près.
- **Pas de rattrapage.** Si Home Assistant est arrêté au moment d'un début ou d'une fin d'événement, l'action correspondante n'est pas exécutée au redémarrage.
- **Rejeu possible au redémarrage.** La déduplication est en mémoire. Si Home Assistant redémarre dans les secondes qui suivent une transition, l'action peut être exécutée une seconde fois.
- **Pas d'état « en cours ».** L'intégration réagit aux transitions. Elle ne réapplique pas `on_start` pour un événement déjà commencé, par exemple après un redémarrage ou après la réactivation d'un agenda.
- **Événements « toute la journée ».** L'intégration est prévue pour des événements avec des heures précises. Un événement sur la journée entière est ramené à minuit, heure locale ; préférez un événement de 00:00 à 23:59 si vous avez besoin de ce comportement.

## Actions

- **Services uniquement.** Un événement lance des appels de service. Il n'y a ni délai, ni attente, ni enchaînement conditionnel entre actions : pour cela, appelez un script.
- **Pas de modèles.** Les valeurs sont transmises telles quelles ; les modèles Jinja ne sont pas évalués.
- **Appels non bloquants.** Les services sont lancés sans attendre leur résultat. Un appel qui échoue n'empêche pas les suivants.

## Conditions

- **Quatre types** : `state`, `or`, `and`, `not`. Pas de `numeric_state`, `time`, `template`, etc.
- **Types inconnus bloquants** : une condition d'un type non pris en charge est considérée comme non remplie.
- **Évaluation à l'instant du déclenchement** uniquement.

Voir [Conditions](Conditions).

## Panneau

- Le panneau est récent et n'a pas encore été complètement éprouvé.
- Il modifie les actions d'événements existants ; il ne crée pas d'événements et ne change pas leurs horaires.
- Seul l'événement d'origine de chaque série récurrente est affiché, pas les occurrences modifiées individuellement.
- Les conditions complexes sont affichées en lecture seule, et les données imbriquées dans `data` ne sont pas gérées par le formulaire.

Voir [Panneau Local Agenda](Panneau-Local-Agenda).

## Agendas

- Deux agendas ne peuvent pas porter le même nom.
- La suppression d'un agenda ne supprime pas son fichier `.ics`.
- Les agendas sont locaux : il n'y a pas de synchronisation avec un calendrier externe (Google, CalDAV, etc.).
