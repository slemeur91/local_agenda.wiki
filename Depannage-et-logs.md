# Dépannage et logs

## Activer les logs détaillés

Ajoutez dans `configuration.yaml`, puis redémarrez Home Assistant :

```yaml
logger:
  logs:
    custom_components.local_agenda: debug
```

Les logs se consultent dans **Paramètres → Système → Journaux**.

## Lire les messages

| Niveau | Message | Signification |
|---|---|---|
| INFO | `[start] 'Titre' — 2 action(s)` | Les actions d'une phase ont été lancées, au début (`start`) ou à la fin (`stop`). |
| INFO | `catching up the start of 'Titre'` / `catching up the end of 'Titre'` | Rattrapage après un redémarrage. |
| INFO | `'Titre' started and ended while Home Assistant was stopped — skipped` | Événement entièrement passé pendant l'arrêt : rien n'est exécuté. |
| INFO | `'Titre' is no longer in progress (deleted, moved or shortened) — running its on_stop` | Un événement en cours a disparu : son `on_stop` est exécuté. |
| DEBUG | `condition not met for 'Titre' [start] — skipping` | Les conditions n'étaient pas remplies : la phase a été ignorée. |
| DEBUG | `entity '...' not found` | Une condition porte sur une entité inexistante : elle est fausse. |
| WARNING | `failed to parse actions YAML: ...` | Le bloc `---actions---` est invalide : il est ignoré. |
| WARNING | `unsupported condition type '...'` | Type de condition non pris en charge : la condition est considérée comme non remplie. |
| WARNING | `numeric_state on '...' without above or below` | Condition `numeric_state` incomplète : elle est considérée comme non remplie. |
| WARNING | `unexpected actions format for '...'` | `on_start` ou `on_stop` n'est ni une liste ni un bloc `conditions` / `actions`. |
| WARNING | `could not read the calendar: ...` | L'agenda n'a pas pu être lu : l'intervalle sera traité au passage suivant. |
| ERROR | `invalid actions for ...: ...` | Une action est invalide (service mal écrit, `delay` incorrect…). Dans une liste d'appels de service, seul cet appel est ignoré ; dans un script, rien n'est exécuté. |
| ERROR | `... Error executing script ...` | Une étape a échoué pendant l'exécution (service introuvable, modèle en erreur…). Le message de Home Assistant donne l'étape en cause. |

## Une action ne se déclenche pas

Vérifiez dans l'ordre :

1. **L'entité de l'agenda est-elle activée ?** Un agenda désactivé n'exécute rien.
2. **L'événement a-t-il des heures précises ?** Voir [Limitations](Limitations).
3. **Les balises sont-elles exactes ?** `---actions---` et `---/actions---`, chacune sur sa propre ligne.
4. **Le YAML est-il valide ?** Cherchez `failed to parse actions YAML` dans les logs. Les erreurs les plus courantes sont une indentation irrégulière et un `:` oublié.
5. **Les conditions sont-elles remplies ?** Avec les logs en `debug`, cherchez `condition not met`. Dans le [panneau](Panneau-Local-Agenda), le badge **remplie / non remplie** donne la réponse immédiatement.
6. **Le service existe-t-il ?** Testez l'appel dans **Outils de développement → Actions**.
7. **Home Assistant tournait-il à l'heure prévue ?** Après un arrêt, seuls les événements encore en cours (début) et ceux commencés avant l'arrêt (fin) sont rattrapés. Voir [Fonctionnement interne](Fonctionnement-interne#après-un-redémarrage).

L'absence de toute ligne dans les logs à l'heure prévue indique en général que le bloc n'a pas été reconnu (points 3 et 4) ou que l'agenda est désactivé (point 1).

## Une condition est toujours fausse

- **Valeur exacte** : `Travail` n'est pas `travail`, `TéléTravail` n'est pas `Télétravail`. Copiez la valeur depuis **Outils de développement → États**.
- **Guillemets** : écrivez de préférence `state: "on"`. Sans guillemets, `on` et `off` sont compris depuis la version 1.2.2, mais `yes`, `no` et les nombres doivent rester entre guillemets.
- **Entité** : un identifiant erroné rend la condition fausse.

## Une action est exécutée deux fois

Depuis la version 1.3.0, chaque début et chaque fin n'est traité qu'une fois, redémarrage compris.

Vérifiez aussi que deux événements ne font pas la même chose au même moment, par exemple une occurrence modifiée seule en plus de sa série, ou un événement présent dans deux agendas actifs.

## `on_stop` s'exécute alors que `on_start` a été ignoré

Les conditions des deux phases sont indépendantes. Ajoutez à `on_stop` la même condition qu'à `on_start` si la fin ne doit agir que lorsque le début a agi.

## Le panneau n'apparaît pas ou semble figé sur une ancienne version

- Le panneau est enregistré au démarrage de l'intégration : il faut au moins un agenda créé. Redémarrez Home Assistant après l'installation.
- Après une mise à jour, rechargez complètement la page du navigateur.
- La version du panneau chargée est affichée dans la console du navigateur : `[local_agenda] panel.js vX.Y.Z loaded`.

## Avertissement « removing N VEVENT(s) without DTSTART »

Au chargement, l'intégration retire du fichier les événements sans date de début, qui sont des restes d'exceptions orphelines. Ce nettoyage est fait une fois et n'appelle aucune action de votre part.

## Signaler un problème

Ouvrez un ticket sur [GitHub](https://github.com/slemeur91/local_agenda/issues) en précisant :

- la version de Home Assistant et celle de l'intégration ;
- le bloc `---actions---` concerné ;
- les lignes de log au niveau `debug` autour de l'heure du déclenchement.
