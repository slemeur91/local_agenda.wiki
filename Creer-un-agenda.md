# Créer un agenda

Chaque agenda est une entrée de l'intégration. Vous pouvez en créer autant que nécessaire.

## Étapes

1. Allez dans **Paramètres → Appareils et services**.
2. Cliquez sur **+ Ajouter une intégration** et cherchez **Local Agenda**.
3. Saisissez le nom de l'agenda dans le champ **Nom du calendrier**, par exemple `Agenda Travail`.
4. Cliquez sur **Valider**.

![Boîte de dialogue de création d'un agenda](images/boite-dialogue-creation.jpg)

L'agenda est créé et utilisable immédiatement.

![Agenda créé et disponible](images/agenda-cree.png)

Pour ajouter d'autres agendas, ouvrez la page de l'intégration et cliquez sur **Ajouter une entrée**. Chaque agenda y apparaît comme une entrée distincte.

![Page de l'intégration avec cinq agendas](images/vue-5-integrations.jpg)

## Ce qui est créé

| Élément | Détail |
|---|---|
| **Entité** | Une entité `calendar`, par exemple `calendar.agenda_travail`. Son état reflète le prochain événement à venir. |
| **Fichier** | `config/.storage/local_agenda_<nom>.ics`, où `<nom>` est le nom saisi, en minuscules, espaces et caractères interdits dans un nom de fichier (`/`, `\`, `:`…) remplacés par `_`. Exemple : `local_agenda_agenda_travail.ics`. |
| **Calendrier HA** | L'agenda apparaît dans la vue **Calendrier** de Home Assistant, avec sa case à cocher. |
| **Panneau** | L'agenda apparaît dans la liste du [panneau Local Agenda](Panneau-Local-Agenda). |

## Bon à savoir

- **Deux agendas ne peuvent pas porter le même nom** (la comparaison ignore la casse). La création est refusée si le nom existe déjà.
- Le stockage est **séparé** de celui de l'intégration native `local_calendar` : les deux peuvent cohabiter sans conflit.
- Le fichier est au format ICS standard. Il peut être sauvegardé ou relu par un autre outil.

## Activer et désactiver un agenda

Désactiver l'**entité** d'un agenda dans Home Assistant suspend ses actions : le scheduleur ignore les agendas dont l'entité est désactivée. Les événements sont conservés et reprennent dès que l'entité est réactivée. Un agenda désactivé n'apparaît plus dans la vue Calendrier.

![Entités Local Agenda, dont trois désactivées](images/vue-entites.jpg)

Dans cette liste, filtrée sur l'intégration Local Agenda, l'icône barrée de la colonne **État** signale les agendas désactivés.

C'est une façon simple de garder plusieurs plannings prêts à l'emploi et de n'en laisser agir qu'un seul. Voir [Cas d'usage : le chauffage](Cas-d-usage-chauffage).

## Supprimer un agenda

Supprimez son entrée depuis **Paramètres → Appareils et services → Local Agenda**. Le fichier `.ics` reste sur le disque (voir [Installation](Installation#désinstallation)).

**Suite :** [Créer et modifier des événements](Creer-et-modifier-des-evenements)
