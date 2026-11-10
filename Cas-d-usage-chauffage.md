# Cas d'usage : le chauffage

L'intégration a été conçue d'abord pour ce besoin : piloter le chauffage de deux zones indépendantes, le **rez-de-chaussée** et l'**étage**, avec des horaires qui dépendent du type de journée.

C'est l'installation décrite dans [Pourquoi cette intégration ?](Pourquoi-cette-integration) : 5 agendas, aucune automatisation pour relier les événements à leurs actions.

## Les agendas

| Agenda | Rôle |
|---|---|
| **Agenda Travail** | Horaires des jours passés au bureau |
| **Agenda TéléTravail** | Horaires des journées à domicile |
| **Agenda WE-Férié-Repos** | Horaires détendus des week-ends, jours fériés et jours de repos |
| **Agenda Absent** | Hors-gel ou température réduite pendant les absences |
| **Agenda Permanent** | Règles valables quel que soit le type de journée |

![Les cinq agendas dans la page de l'intégration](images/vue-5-integrations.jpg)

## Le type de journée

Un `input_select`, ici `input_select.calendrier`, porte le type de journée en cours. Ses valeurs correspondent aux types de journée : `Travail`, `TéléTravail`, `Repos` et `Absent`.

![Le input_select.calendrier et ses options](images/input-select-calendrier.jpg)

## Les modes de chauffage

Les événements ne pilotent pas directement les radiateurs. Ils positionnent un mode par zone :

- `input_select.chauffage_mode_rdc`
- `input_select.chauffage_mode_etage`

avec des valeurs comme `Confort` et `Réduit`. Le reste de l'installation traduit ce mode en consignes. Les agendas restent ainsi lisibles : un événement dit « le rez-de-chaussée passe en Confort de 6 h à 8 h », rien de plus.

## Deux façons de n'activer que le bon planning

Elles peuvent se combiner.

### Par conditions

Chaque événement vérifie le type de journée avant d'agir.

```
Chauffage RDC - Confort matin semaine

---actions---
on_start:
  conditions:
    - condition: or
      conditions:
        - condition: state
          entity_id: input_select.calendrier
          state: Travail
        - condition: state
          entity_id: input_select.calendrier
          state: TéléTravail
  actions:
    - service: input_select.select_option
      data:
        option: Confort
      target:
        entity_id: input_select.chauffage_mode_rdc
on_stop:
  actions:
    - service: input_select.select_option
      data:
        option: Réduit
      target:
        entity_id: input_select.chauffage_mode_rdc
---/actions---
```

Un même événement peut ainsi servir à plusieurs types de journée, ce qui évite de le dupliquer dans plusieurs agendas.

### Par désactivation des agendas

Le scheduleur ignore les agendas dont l'**entité est désactivée** dans Home Assistant. Il est donc possible de ne laisser active que l'entité de l'agenda correspondant au type de journée. L'Agenda Permanent reste toujours actif.

![Entités Local Agenda : seuls TéléTravail et Permanent sont actifs](images/vue-entites.jpg)

Sur cette capture, la journée est en télétravail : les agendas Absent, Travail et WE-Férié-Repos sont désactivés.

## Un événement sur les deux zones

```
Chauffage RDC et Étage Confort - Matin semaine

---actions---
on_start:
  conditions:
    - condition: state
      entity_id: input_select.calendrier
      state:
        - Travail
        - TéléTravail
  actions:
    - service: input_select.select_option
      data:
        option: Confort
      target:
        entity_id:
          - input_select.chauffage_mode_rdc
          - input_select.chauffage_mode_etage
on_stop:
  actions:
    - service: input_select.select_option
      data:
        option: Réduit
      target:
        entity_id:
          - input_select.chauffage_mode_rdc
          - input_select.chauffage_mode_etage
---/actions---
```

## Les absences

```
Positionnement du Chauffage du Rez De Chaussée en Réduit
Appliqué uniquement lorsque le calendrier est sur Absent

---actions---
on_start:
  conditions:
    - condition: state
      entity_id: input_select.calendrier
      state: Absent
  actions:
    - service: input_select.select_option
      data:
        option: Réduit
      target:
        entity_id: input_select.chauffage_mode_rdc
---/actions---
```

## Points d'attention

- **La condition est évaluée à l'instant du déclenchement.** Si le type de journée change à 10 h, un événement commencé à 6 h ne rejoue pas son `on_start`. Le nouveau planning s'applique à partir du prochain événement.
- **`on_stop` a ses propres conditions.** Sans condition, il s'exécute même si `on_start` a été ignoré. Selon le cas, reprenez la même condition des deux côtés.
- **Les événements qui se chevauchent sont indépendants.** Quand deux événements agissent sur la même entité, c'est le dernier déclenchement qui l'emporte : le `on_stop` de l'un peut écraser le `on_start` de l'autre.
- **Après un redémarrage de Home Assistant**, un événement encore en cours voit son `on_start` exécuté, et un événement terminé pendant l'arrêt son `on_stop`. Voir [Fonctionnement interne](Fonctionnement-interne#après-un-redémarrage).

**Voir aussi :** [Exemples](Exemples) · [Conditions](Conditions)
