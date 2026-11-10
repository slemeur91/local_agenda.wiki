# Créer et modifier des événements

Les événements se gèrent depuis la vue **Calendrier** de Home Assistant, comme pour n'importe quel autre calendrier. La seule particularité est le bloc `---actions---` à placer dans la description.

## Accéder au calendrier

Dans la barre latérale, cliquez sur **Calendrier**. Vos agendas Local Agenda actifs figurent dans la liste, chacun avec une case à cocher pour l'afficher ou le masquer. Un agenda dont l'entité est désactivée n'y apparaît pas.

## Créer un événement

1. Cliquez sur un créneau, ou sur le bouton de création d'événement.
2. Saisissez le **titre**.
3. Choisissez l'**agenda de destination**.
4. Réglez l'heure de début et l'heure de fin. Utilisez des **heures précises** plutôt que « toute la journée » (voir [Limitations](Limitations)).
5. Dans le champ **Description**, écrivez éventuellement un texte libre, puis le bloc `---actions---`. Voir [Syntaxe des actions](Syntaxe-des-actions).
6. Réglez la **récurrence** si besoin : quotidienne, hebdomadaire avec choix des jours, etc.
7. Enregistrez.

![Formulaire d'ajout d'un événement](images/creation-evenement.jpg)

Un événement sans bloc `---actions---` reste un événement ordinaire : il s'affiche, mais ne déclenche rien.

## Modifier un événement

Cliquez sur l'événement : sa fiche affiche ses horaires, sa récurrence et sa description. L'indentation du bloc YAML n'y est pas rendue, ce qui est normal.

![Fiche d'un événement](images/modification-evenement-1.jpg)

Cliquez sur **Modifier l'événement**. Le champ Description contient le texte complet, bloc YAML compris, avec son indentation. Modifiez et enregistrez.

![Formulaire de modification d'un événement](images/modification-evenement-2.jpg)

Le [panneau Local Agenda](Panneau-Local-Agenda) fait la même chose avec des formulaires, sans écrire le YAML à la main, et permet en plus de déplacer les événements à la souris.

## Événements récurrents

Pour un événement récurrent, Home Assistant demande sur quoi porte la modification ou la suppression.

| Choix | Modification | Suppression |
|---|---|---|
| **Cet événement uniquement** | Une exception est créée pour cette occurrence. | L'occurrence est exclue de la série. |
| **Cet événement et les suivants** | La série d'origine est arrêtée à cette date et une nouvelle série démarre. | La série est arrêtée juste avant cette occurrence. |
| **Toute la série** | L'événement d'origine est modifié. | Tout est supprimé, exceptions comprises. |

Chaque occurrence est traitée séparément par le scheduleur : elle déclenche ses propres `on_start` et `on_stop`.

Une occurrence modifiée seule peut porter un bloc d'actions différent de celui de la série. Ce bloc est pris en compte au déclenchement ; dans le panneau, ouvrez l'occurrence avec la portée « Celle-ci » pour le voir et le modifier.

## Supprimer un événement

Depuis le calendrier, ouvrez l'événement et supprimez-le. Depuis le panneau, ouvrez-le et cliquez sur **Supprimer** ; pour un événement récurrent, choisissez cette occurrence, celle-ci et les suivantes, ou toute la série.

**Suite :** [Syntaxe des actions](Syntaxe-des-actions)
