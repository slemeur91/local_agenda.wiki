# Exemples

Des blocs prêts à copier dans la description d'un événement. Adaptez les identifiants d'entités à votre installation.

Le texte placé avant le bloc est libre : il sert de commentaire.

## 1. Allumer au début, éteindre à la fin

```
Session d'arrosage de la pelouse

---actions---
on_start:
  actions:
    - service: switch.turn_on
      target:
        entity_id:
          - switch.arrosage_pelouse
on_stop:
  actions:
    - service: switch.turn_off
      target:
        entity_id:
          - switch.arrosage_pelouse
---/actions---
```

## 2. Une action au début seulement, sur plusieurs entités

```
Passage des aspirateurs

---actions---
on_start:
  actions:
    - service: vacuum.start
      target:
        entity_id:
          - vacuum.aspirateur_du_bas
          - vacuum.aspirateur_de_l_etage
---/actions---
```

## 3. Activer un mode

```
Activation du Chauffage Hors Gel

---actions---
on_start:
  actions:
    - service: input_boolean.turn_on
      target:
        entity_id:
          - input_boolean.chauffage_horsgel
---/actions---
```

## 4. Action soumise à une condition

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
        entity_id:
          - input_select.chauffage_mode_rdc
---/actions---
```

## 5. Deux états possibles, deux actions

La liste dans `state` évite d'écrire un `or`.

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
    - service: input_select.select_option
      data:
        option: Confort
      target:
        entity_id:
          - input_select.chauffage_mode_etage
on_stop:
  actions:
    - service: input_select.select_option
      data:
        option: Réduit
      target:
        entity_id:
          - input_select.chauffage_mode_rdc
    - service: input_select.select_option
      data:
        option: Réduit
      target:
        entity_id:
          - input_select.chauffage_mode_etage
---/actions---
```

La même condition écrite avec `or` :

```yaml
  conditions:
    - condition: or
      conditions:
        - condition: state
          entity_id: input_select.calendrier
          state: Travail
        - condition: state
          entity_id: input_select.calendrier
          state: TéléTravail
```

## 6. Tout sauf un état

```
Aspirateurs, sauf en mode Absent

---actions---
on_start:
  conditions:
    - condition: not
      conditions:
        - condition: state
          entity_id: input_select.calendrier
          state: Absent
  actions:
    - service: vacuum.start
      target:
        entity_id: vacuum.aspirateur_du_bas
---/actions---
```

## 7. Condition sur un interrupteur

Notez les guillemets autour de `"on"` (voir [Conditions](Conditions#state)).

```
Arrosage, seulement si le mode été est actif

---actions---
on_start:
  conditions:
    - condition: state
      entity_id: input_boolean.mode_ete
      state: "on"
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

Ici `on_stop` n'a pas de condition : l'arrosage est coupé à la fin de l'événement dans tous les cas.

## 8. Format simple, sans conditions

```
---actions---
on_start:
  - service: light.turn_on
    entity_id: light.salon
    data:
      brightness_pct: 40
on_stop:
  - service: light.turn_off
    entity_id: light.salon
---/actions---
```

## 9. Lancer un script ou une scène

Les délais, modèles et notifications peuvent s'écrire directement dans l'événement (voir [Syntaxe des actions](Syntaxe-des-actions#la-syntaxe-des-automatisations)). Pour une séquence réutilisée par plusieurs événements, placez-la plutôt dans un script et appelez-le depuis l'événement.

```
---actions---
on_start:
  actions:
    - service: script.turn_on
      target:
        entity_id: script.reveil_progressif
on_stop:
  actions:
    - service: scene.turn_on
      target:
        entity_id: scene.journee
---/actions---
```

**Voir aussi :** [Cas d'usage : le chauffage](Cas-d-usage-chauffage)
