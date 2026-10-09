# Pourquoi cette intégration ?

## D'où je viens : Jeedom

Avant Home Assistant, ma domotique tournait sur Jeedom. J'y utilisais le plugin **Agenda** avec **5 agendas locaux** pour piloter, entre autres, mon chauffage.

Le principe de ce plugin est simple : c'est **l'événement lui-même qui porte ses actions**. On crée un événement, on lui donne une heure de début, une heure de fin, une récurrence, et on lui indique quoi faire au début et quoi faire à la fin. Tout est au même endroit.

## La migration vers Home Assistant

En passant sur Home Assistant, j'ai voulu retrouver un fonctionnement similaire avec l'intégration calendrier native. J'ai rencontré beaucoup de problèmes pour y arriver.

Avec le calendrier natif, l'agenda ne fait que décrire des créneaux : ce sont des automatisations, à côté, qui réagissent au début ou à la fin d'un événement. Dans mon installation, deux situations se passaient mal :

- **Les événements croisés** : A démarre, B démarre, A se termine, B se termine. Les déclenchements se mélangeaient, certains étaient incorrects ou manqués.
- **Les événements proches** : quand la fin d'un événement et le début du suivant sont très rapprochés, les transitions étaient ratées ou doublées.

Pour obtenir le même résultat que sur Jeedom, j'ai fini par créer **12 agendas et 7 automatisations**.

## Ce que Local Agenda a changé

Local Agenda reprend le socle du calendrier local de Home Assistant (événements, récurrence, stockage ICS, interface calendrier) et y ajoute le principe de Jeedom : chaque événement embarque ses actions de début et de fin.

Avec cette intégration, j'ai pu **repasser sur mes 5 agendas et retirer les 7 automatisations**.

| | Agendas | Automatisations | Où sont les actions |
|---|---|---|---|
| **Jeedom**, plugin Agenda | 5 | — | Dans l'événement |
| **Home Assistant**, calendrier natif | 12 | 7 | Dans les automatisations |
| **Home Assistant**, Local Agenda | 5 | 0 | Dans l'événement |

Au quotidien, cela veut dire :

- un événement se lit seul : son titre, ses horaires et ce qu'il fait sont au même endroit ;
- modifier un horaire ne demande pas de toucher à une automatisation ;
- les événements qui se croisent ou s'enchaînent sont traités indépendamment les uns des autres (voir [Fonctionnement interne](Fonctionnement-interne)).

## Une précision honnête

Je n'ai peut-être pas bien compris tout le fonctionnement de l'intégration native de Home Assistant, et il existe sans doute des façons de faire plus élégantes que celle à laquelle j'étais arrivé. Cette page ne dit pas que le calendrier natif est mauvais.

Ce que je peux affirmer, c'est que Local Agenda m'a permis de **simplifier mon architecture** : moins d'agendas, plus d'automatisations à maintenir pour cette partie, et une logique que je retrouve d'un coup d'œil.

## Pour qui ?

Cette intégration peut vous intéresser si :

- vous venez de Jeedom et cherchez l'équivalent du plugin Agenda ;
- vos plannings contiennent des événements qui se chevauchent ou s'enchaînent de près ;
- vous préférez que l'action soit écrite dans l'événement plutôt que dans une automatisation séparée.

Si le calendrier natif et ses déclencheurs vous conviennent, il n'y a aucune raison de changer.

**Suite :** [Installation](Installation) · [Cas d'usage : le chauffage](Cas-d-usage-chauffage)
