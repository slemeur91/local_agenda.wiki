# Conditions

Une phase (`on_start` ou `on_stop`) peut être soumise à des conditions. Elles sont évaluées **au moment du déclenchement** : si elles ne sont pas remplies, les actions de cette phase sont ignorées.

```
on_start:
  conditions:
    - condition: state
      entity_id: input_select.calendrier
      state: Travail
  actions:
    - service: ...
```

Plusieurs conditions listées au premier niveau sont reliées par un **ET** : toutes doivent être vraies.

## Types pris en charge

| Type | Vraie quand |
|---|---|
| `state` | L'état de l'entité correspond à la valeur attendue. |
| `numeric_state` | La valeur de l'entité est au-dessus et/ou en dessous d'un seuil. |
| `or` | Au moins une des sous-conditions est vraie. |
| `and` | Toutes les sous-conditions sont vraies. |
| `not` | Aucune des sous-conditions n'est vraie. |

Les types `or`, `and` et `not` contiennent une liste `conditions` et peuvent s'imbriquer.

## `state`

```yaml
- condition: state
  entity_id: input_select.calendrier
  state: Travail
```

`state` accepte aussi une liste : la condition est vraie si l'état de l'entité est l'une des valeurs.

```yaml
- condition: state
  entity_id: input_select.calendrier
  state:
    - Travail
    - TéléTravail
```

À savoir :

- La comparaison est **exacte** : majuscules, accents et espaces comptent.
- Si l'entité n'existe pas, la condition est **fausse**.
- Mettez entre guillemets les valeurs que YAML interprète autrement que du texte : `"on"`, `"off"`, `"yes"`, `"no"`, ou un nombre comme `"5"`. Sans guillemets, YAML lit `on` et `off` comme des booléens : depuis la version 1.2.2 ils sont compris comme les états `on` et `off`, mais les guillemets restent la forme recommandée.

```yaml
- condition: state
  entity_id: input_boolean.chauffage_horsgel
  state: "on"
```

## `numeric_state`

Compare la valeur numérique d'une entité, ou de l'un de ses attributs, à un seuil.

```yaml
- condition: numeric_state
  entity_id: sensor.temperature_exterieure
  below: 5
```

| Champ | Description |
|---|---|
| `entity_id` | L'entité à lire. |
| `above` | La valeur doit être **strictement** supérieure. |
| `below` | La valeur doit être **strictement** inférieure. |
| `attribute` | Facultatif : lire cet attribut plutôt que l'état, par exemple `current_temperature` d'un thermostat. |

Il faut au moins `above` ou `below`, et les deux peuvent être combinés pour une plage. Une valeur qui n'est pas un nombre (`unavailable`, `unknown`…) rend la condition fausse. Le panneau affiche ces conditions en lecture seule, avec leur badge **remplie / non remplie**.

## `or`

```yaml
- condition: or
  conditions:
    - condition: state
      entity_id: input_select.calendrier
      state: Travail
    - condition: state
      entity_id: input_select.calendrier
      state: TéléTravail
```

## `and`

Utile à l'intérieur d'un `or` ou d'un `not`, puisque le premier niveau est déjà un ET.

```yaml
- condition: or
  conditions:
    - condition: state
      entity_id: input_select.calendrier
      state: Absent
    - condition: and
      conditions:
        - condition: state
          entity_id: input_select.calendrier
          state: Travail
        - condition: state
          entity_id: input_boolean.vacances
          state: "on"
```

## `not`

```yaml
- condition: not
  conditions:
    - condition: state
      entity_id: input_select.calendrier
      state: Absent
```

Avec plusieurs sous-conditions, `not` est vraie seulement si **aucune** n'est vraie.

## Types non pris en charge

Les autres types de conditions de Home Assistant (`time`, `template`, `sun`, `zone`, etc.) ne sont pas évalués dans les conditions de l'événement. Ils restent utilisables dans les actions elles-mêmes, avec `if` ou `condition` (voir [Syntaxe des actions](Syntaxe-des-actions#la-syntaxe-des-automatisations)).

Une condition d'un type inconnu est considérée comme **non remplie** : elle bloque l'exécution, et un avertissement est écrit dans les logs. Une faute de frappe dans le type ne peut donc pas rendre une action inconditionnelle. (Jusqu'à la version 1.2.1, une telle condition était considérée comme vraie.)

## Vérifier une condition

Le [panneau Local Agenda](Panneau-Local-Agenda) affiche pour chaque condition un badge **remplie** ou **non remplie**, calculé sur l'état actuel des entités avec la même logique que le scheduleur. C'est le moyen le plus rapide de vérifier qu'une règle se comporte comme prévu.

**Suite :** [Exemples](Exemples)
