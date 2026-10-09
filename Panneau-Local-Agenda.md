# Panneau Local Agenda

L'intégration ajoute une entrée **Local Agenda** à la barre latérale de Home Assistant. Ce panneau permet de consulter et de modifier les actions de tous vos agendas avec un formulaire, sans écrire le YAML à la main.

> ⚠️ Ce panneau a été développé en dernier et n'a pas encore été complètement éprouvé. La méthode de référence reste la saisie du bloc YAML dans la description de l'événement. Voir [Syntaxe des actions](Syntaxe-des-actions).

![Panneau Local Agenda : une condition dépliée](images/panneau-condition.jpg)

## Organisation

Le panneau est divisé en trois colonnes.

| Colonne | Contenu |
|---|---|
| **Agendas** | La liste de vos agendas Local Agenda. |
| **Événements** | Les événements de l'agenda sélectionné, triés par date de début. |
| **Éditeur** | Les actions de l'événement sélectionné, pour `on_start` et `on_stop`. |

Dans la liste des événements :

- ⚡ signale un événement qui possède un bloc d'actions ;
- 🔁 signale un événement récurrent ;
- ↺ recharge la liste ;
- 🗑 supprime l'événement, ou **toute la série** s'il est récurrent, après confirmation.

La liste se met à jour seule quand un événement est créé, modifié ou supprimé ailleurs (calendrier Home Assistant, autre onglet), tant qu'aucune modification n'est en attente de sauvegarde.

Le panneau sert à modifier les actions d'événements existants. La création d'un événement et le réglage de ses horaires se font dans le [calendrier Home Assistant](Creer-et-modifier-des-evenements).

## Modifier les actions d'un événement

L'éditeur présente deux blocs, **Au démarrage de l'événement** (`on_start`) et **À la fin de l'événement** (`on_stop`). Chacun contient des conditions et des appels de service.

### Conditions

1. Cliquez sur **+ Condition**.
2. Choisissez l'**entité**. Tapez une partie de son nom pour filtrer ; son état actuel s'affiche en dessous.
3. Choisissez la **comparaison** : *est* ou *n'est pas*.
4. Sélectionnez un ou plusieurs **états**. Les états connus de l'entité sont proposés sous forme de boutons ; le champ **Autre état** permet d'en saisir un librement.

Le sélecteur **ET / OU** en tête de bloc indique comment les conditions sont reliées : avec ET, toutes doivent être remplies ; avec OU, une seule suffit.

Chaque condition porte un badge **remplie** ou **non remplie**, et le bloc affiche **Règle remplie** ou **Règle non remplie**. Ces badges suivent en direct l'état des entités : ils indiquent ce que ferait le scheduleur si l'événement se déclenchait maintenant.

### Appels de service

1. Cliquez sur **+ Ajouter un appel de service**.
2. Saisissez le **service**, par exemple `input_select.select_option`. La liste se filtre à la frappe.
3. Saisissez l'**entité cible**. La liste est restreinte au domaine du service quand c'est possible. Plusieurs entités se séparent par des virgules.
4. Renseignez les **données**. Les champs connus du service sont proposés automatiquement. Quand l'entité cible expose une liste de valeurs (options d'un `input_select`, modes d'un `climate`…), la valeur se choisit dans une liste. Un champ laissé vide n'est pas enregistré.

![Panneau Local Agenda : un appel de service déplié](images/panneau-appel-de-service.jpg)

Les flèches ↑ et ↓ changent l'ordre des conditions et des appels de service. Les cartes déjà enregistrées sont repliées sur une ligne de résumé ; cliquez dessus pour les déplier.

### Sauvegarder

Cliquez sur **💾 Sauvegarder**. Le bloc `---actions---` de la description est remplacé (ou ajouté s'il n'existait pas), le fichier ICS est enregistré, et le reste de la description est conservé.

La sauvegarde est refusée si une condition est incomplète (entité ou état manquant). Changer d'événement ou d'agenda avec des modifications non sauvegardées demande une confirmation.

## Ce que le formulaire ne sait pas représenter

- **Conditions avancées** : le formulaire gère une condition d'état sur une entité, éventuellement inversée, reliée aux autres par un ET ou un OU global. Une condition plus complexe écrite à la main (imbrications, état non textuel comme `state: on` sans guillemets) apparaît en lecture seule sous le libellé **Condition avancée (non modifiable ici)**. Elle est conservée telle quelle à la sauvegarde.
- **Données imbriquées** : les valeurs de `data` sont traitées comme du texte simple. Si un appel de service écrit à la main contient un dictionnaire ou une liste dans `data`, modifiez cet événement depuis le calendrier plutôt que depuis le panneau, sous peine de l'altérer à la sauvegarde.
- **Exceptions de récurrence** : seul l'événement d'origine de chaque série est affiché. Une occurrence modifiée individuellement se gère depuis le calendrier.

## Accès

Le panneau est réservé aux **administrateurs** de Home Assistant : il permet de définir des appels de service qui s'exécutent sans contrôle de droits. (Jusqu'à la version 1.2.1, il était visible par tous les utilisateurs.)

**Voir aussi :** [Conditions](Conditions) · [Limitations](Limitations)
