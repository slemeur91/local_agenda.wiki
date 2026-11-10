# Syntaxe des actions

Les actions d'un événement sont décrites dans un bloc YAML placé dans sa **description**, entre deux balises :

```
---actions---
...
---/actions---
```

Tout ce qui se trouve en dehors du bloc est du texte libre : vous pouvez décrire l'événement en clair avant ou après.

## Structure générale

Le bloc accepte deux clés, toutes deux facultatives :

| Clé | Moment du déclenchement |
|---|---|
| `on_start` | Au début de l'événement |
| `on_stop` | À la fin de l'événement |

Chacune s'écrit dans l'un des deux formats ci-dessous. Les deux formats peuvent être mélangés dans un même bloc.

## Format avec `actions` (recommandé)

```
---actions---
on_start:
  actions:
    - service: switch.turn_on
      target:
        entity_id:
          - switch.mon_interrupteur
on_stop:
  actions:
    - service: switch.turn_off
      target:
        entity_id:
          - switch.mon_interrupteur
---/actions---
```

C'est ce format qui permet d'ajouter des conditions :

```
---actions---
on_start:
  conditions:
    - condition: state
      entity_id: input_select.calendrier
      state: Travail
  actions:
    - service: switch.turn_on
      target:
        entity_id: switch.mon_interrupteur
---/actions---
```

Si les conditions ne sont pas remplies au moment du déclenchement, aucune action de cette phase n'est exécutée. Les conditions de `on_start` et de `on_stop` sont indépendantes. Voir [Conditions](Conditions).

## Format simple (liste directe)

Sans conditions, la liste des appels de service peut être écrite directement sous `on_start` ou `on_stop` :

```
---actions---
on_start:
  - service: switch.turn_on
    target:
      entity_id: switch.arrosage
on_stop:
  - service: switch.turn_off
    target:
      entity_id: switch.arrosage
---/actions---
```

## Un appel de service

| Champ | Obligatoire | Description |
|---|---|---|
| `service` ou `action` | Oui | Au format `domaine.service`, par exemple `switch.turn_on`. `action` est le nom actuel de `service` dans Home Assistant ; les deux sont acceptés. |
| `target` | Non | Cible de l'appel, le plus souvent `entity_id` (une entité ou une liste). |
| `data` | Non | Paramètres du service, par exemple `option: Confort`. |
| `entity_id` | Non | Raccourci pour `target: {entity_id: ...}`. |

## La syntaxe des automatisations

Depuis la version 1.3.0, les actions sont exécutées par le moteur de scripts de Home Assistant. Tout ce qui est possible dans les actions d'une automatisation l'est donc ici : `delay`, `wait_template`, `if` / `then`, `choose`, `repeat`, `variables`, appel d'un script ou d'une scène…

```
---actions---
on_start:
  - action: climate.set_temperature
    target:
      entity_id: climate.salon
    data:
      temperature: "{{ states('input_number.consigne_confort') | float }}"
  - delay: "00:30:00"
  - if:
      - condition: state
        entity_id: binary_sensor.fenetre_salon
        state: "on"
    then:
      - action: notify.mobile_app_telephone
        data:
          message: "Fenêtre ouverte alors que le chauffage démarre"
---/actions---
```

### Modèles et variables

Les modèles Jinja (`{{ ... }}`) sont évalués. Trois variables sont disponibles :

| Variable | Contenu |
|---|---|
| `agenda` | Nom de l'agenda |
| `phase` | `start` ou `stop` |
| `event` | L'occurrence : `summary`, `start`, `end` (dates ISO), `uid`, `description`, `location`, `all_day` |

```
---actions---
on_stop:
  - service: notify.mobile_app_telephone
    data:
      message: "{{ event.summary }} ({{ agenda }}) se termine à {{ as_datetime(event.end).strftime('%H:%M') }}"
---/actions---
```

### Comment les actions sont exécutées

- **Une liste composée uniquement d'appels de service** garde le comportement des versions précédentes : chaque appel part de son côté, dans l'ordre, sans attendre la fin du précédent. Si l'un échoue, l'erreur est journalisée et les suivants sont tout de même lancés. Les événements créés avant la version 1.3.0 fonctionnent donc exactement comme avant.
- **Dès que la liste contient autre chose** (un `delay`, un `if`…), elle s'exécute comme un script d'automatisation : chaque étape attend la fin de la précédente, et une erreur arrête la suite (sauf `continue_on_error: true` sur l'étape).

Dans les deux cas, l'exécution se fait en arrière-plan : un `delay` de 30 minutes ne retarde pas les autres événements.

Le panneau vérifie les actions à l'enregistrement et refuse un bloc invalide. Un bloc saisi depuis le calendrier n'est vérifié qu'au déclenchement : l'erreur est alors écrite dans les logs.

## Règles d'écriture

- **Indentation** : utilisez des espaces. Les tabulations sont converties en 2 espaces à la lecture, mais mieux vaut les éviter.
- **Balises** : `---actions---` et `---/actions---` doivent être chacune sur leur propre ligne.
- **Un seul bloc** par événement : seul le premier est lu.
- **Modèles** : une valeur contenant `{{ ... }}` est évaluée comme un modèle Jinja. Mettez-la entre guillemets : `message: "{{ event.summary }}"`.
- **Valeurs `on`, `off`, `yes`, `no`** : YAML les lit comme des booléens. Mettez-les entre guillemets quand vous voulez le texte : `state: "on"`.

Si le YAML est invalide, le bloc est ignoré et un avertissement est écrit dans les logs. Voir [Dépannage et logs](Depannage-et-logs).

**Suite :** [Conditions](Conditions) · [Exemples](Exemples)
