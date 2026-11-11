# Panneau Local Agenda

L'intégration ajoute une entrée **Local Agenda** à la barre latérale de Home Assistant. Depuis la version 1.4.0, ce panneau permet de tout faire sans écrire de YAML : voir vos agendas, créer, déplacer et modifier les événements, et régler leurs conditions et leurs actions.

Le calendrier natif de Home Assistant reste utilisable en parallèle : les deux travaillent sur le même fichier.

## Organisation

- **À gauche, la colonne des agendas** :
  - la case colorée affiche ou masque un agenda ;
  - sous le nom, ce que fait l'agenda en ce moment (« En cours : Matin · fin à 08:30 ») ou son prochain événement ;
  - l'interrupteur **suspend** l'agenda (à ne pas confondre avec une entité désactivée dans Home Assistant, voir plus bas) : plus aucune action n'est exécutée tant qu'il est suspendu, et ce qui tombe pendant la suspension n'est pas rattrapé ;
  - le menu **⋮** change la **couleur de l'agenda**, le **renomme**, le suspend, et coche **Appliquer l'événement en cours à l'activation** : quand l'agenda est réactivé (dans Home Assistant ou par une automatisation) ou repris, les actions de début de l'événement en cours sont exécutées aussitôt, au lieu d'attendre l'événement suivant ;
  - **Nouvel agenda** crée un agenda ;
  - **Désactivés dans Home Assistant** : un agenda dont l'entité est désactivée (à la main ou par une automatisation) n'exécute rien. Il est masqué des vues par défaut et rangé dans cette section repliée ; le lien **Afficher** le fait apparaître, pâle et hachuré, pour modifier ses événements ;
  - **Autres calendriers** : les autres calendriers de Home Assistant (famille, poubelles, télétravail…) se cochent ici et s'affichent hachurés, pour information.
- **En haut** : la navigation (‹ Aujourd'hui ›) et le choix de la vue.
- **En bas à droite** : le bouton **Ajouter un événement**.

Sur un téléphone, la colonne des agendas s'ouvre avec le bouton ≡, et des pastilles en haut affichent ou masquent chaque agenda. Le panneau retient, navigateur par navigateur, la dernière vue et les agendas affichés.

## Les vues

| Vue | Contenu |
|---|---|
| **Semaine** | La semaine heure par heure (une journée sur téléphone). Un clic sur un créneau vide crée un événement à cette heure. |
| **Mois** | Les événements de chaque jour du mois. Un clic sur un jour ouvre la vue Maison de ce jour. |
| **Maison** | Tous les agendas sur une journée. Dans un agenda, les événements qui pilotent la même entité (d'après leurs actions) partagent une ligne ; ceux sans action sont sur une dernière ligne. Une ligne se dédouble si deux de ses événements se croisent. |
| **Liste** | Les événements des deux prochains mois, avec leur répétition et le nombre d'actions et de conditions. |
| **Exécutions** | Les actions prévues dans les 24 heures, avec l'état de leurs conditions en ce moment, et les dernières exécutions (exécuté, conditions non remplies, rattrapé au redémarrage, appliqué à l'activation, arrêt immédiat, manqué, erreur avec son message). |

Dans les vues, un bloc d'événement porte :

- la **couleur de l'événement**, et un liseré à la couleur de son agenda ;
- des marques : ⚡ a des actions, ↻ récurrent, ✎ occurrence modifiée seule, et son icône s'il en a une ;
- un aspect **hachuré et barré** quand les conditions de son début ne sont pas remplies en ce moment.

## Déplacer un événement

À la souris, dans la vue Semaine :

- faites **glisser** un bloc pour le déplacer, y compris vers un autre jour ;
- tirez son **bord bas** pour changer sa fin.

Les horaires avancent par quarts d'heure. Pour un événement récurrent, le panneau demande ce qu'il faut déplacer : **cette occurrence**, **celle-ci et les suivantes** ou **toute la série**.

Sur un écran tactile, un appui ouvre l'éditeur, où les horaires se modifient.

Le panneau se rafraîchit seul (chaque minute, et à chaque modification venue d'ailleurs) ; ce rafraîchissement attend la fin d'un déplacement en cours ou la fermeture d'un menu.

## L'éditeur d'événement

Un clic sur un événement ouvre l'éditeur.

- **Portée** : pour un événement récurrent, choisissez en haut ce que vous modifiez : **Celle-ci**, **Et les suivantes** ou **Toute la série**. Avec « Toute la série », les dates affichées sont celles du début de la série.
- **Titre**, **Couleur de l'événement** et **Icône** : « Aucune » laisse l'événement prendre la couleur de son agenda ; la couleur de l'agenda elle-même se change dans la colonne des agendas (menu ⋮).
- **Agenda** : pour une série entière ou un nouvel événement, il peut changer d'agenda. Une série déplacée garde ses occurrences modifiées et supprimées.
- **Début, fin, toute la journée.**
- **Répétition** : jamais, chaque jour, chaque semaine (jours au choix), chaque mois (même date, « 2e mardi » ou « dernier mardi »), chaque année, tous les N…, avec une fin (sans fin, jusqu'au, nombre de fois). Une règle que le formulaire ne sait pas représenter s'affiche en **Règle personnalisée**, modifiable telle quelle. La règle iCalendar produite est affichée en dessous.
- **Au démarrage** et **À la fin** : les conditions et les actions de chaque moment (voir plus bas).
- **Note** : texte libre, conservé au-dessus du bloc d'actions dans la description.

En bas : **Supprimer** (avec le choix de la portée pour un événement récurrent), **Dupliquer**, **Annuler** et **Enregistrer**. Fermer l'éditeur avec des modifications non enregistrées demande une confirmation.

### Conditions

« Si **toutes** / **au moins une** de ces conditions sont remplies » relie les conditions entre elles. **Ajouter une condition** propose :

- **État d'une entité** : l'entité, *est* ou *n'est pas*, et un ou plusieurs états (boutons, ou saisie libre) ;
- **Valeur numérique** : l'entité (ou l'un de ses attributs), *au-dessus de*, *en dessous de* ou *entre* ;
- **Écrire en YAML**, pour tout le reste.

Chaque condition porte un badge **remplie / non remplie**, et chaque moment un badge **Règle remplie / non remplie**, qui suivent l'état des entités en direct.

### Actions

Les actions s'exécutent dans l'ordre de la liste. **Ajouter une action** propose :

| Type | Ce qu'il fait |
|---|---|
| Régler un thermostat | Température (un modèle est accepté) et mode facultatif |
| Allumer / éteindre | Allumer, éteindre ou basculer une entité |
| Choisir une option | Une option d'un `input_select` ou d'un `select` |
| Attendre | Un délai en secondes, minutes ou heures |
| Envoyer une notification | Destinataire, titre et message, avec les boutons **Insérer** (nom de l'événement, agenda, heure de début ou de fin, phase) et un **aperçu** calculé par Home Assistant |
| Activer une scène ou lancer un script | |
| Si… alors… sinon | Un modèle YAML à compléter |
| Autre service | N'importe quel service, avec ses paramètres |
| Écrire en YAML | Toute action d'automatisation |

Chaque carte, condition ou action, se manipule de la même façon :

- la **poignée** à gauche la déplace (glisser-déposer) ;
- **copier** la duplique juste en dessous, déjà ouverte ;
- la **corbeille** la supprime ; le bandeau « … supprimée · **Annuler** » permet de la récupérer ;
- la **flèche** à droite, ou un clic sur l'en-tête, la développe ou la replie. Repliée, elle affiche un résumé (« Thermostat salon · 20 °C »).

« Tout développer / Tout replier » agit sur toute la liste des actions.

### Ce qui est conservé tel quel

Une condition ou une action que les formulaires ne savent pas représenter exactement (imbrication, paramètres complexes…) s'ouvre dans une carte **YAML**, modifiable et conservée à l'identique à l'enregistrement. Les actions sont vérifiées par Home Assistant avant l'enregistrement : un bloc invalide est refusé avec le message d'erreur.

## Accès

Le panneau est réservé aux **administrateurs** de Home Assistant : il permet de définir des actions qui s'exécutent sans contrôle de droits.

**Voir aussi :** [Syntaxe des actions](Syntaxe-des-actions) · [Conditions](Conditions) · [Limitations](Limitations)
