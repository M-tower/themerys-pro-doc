---
sidebar_position: 2
slug: /maintenance
description: Suivez les compteurs, les échéances et les réparations de vos véhicules, et soyez alerté avant chaque vidange, assurance ou visite technique dans THEMERYS Pro.
---

# Maintenance

Suivez l'entretien de vos véhicules : compteurs, échéances et réparations, avec une alerte avant chaque date importante.

:::info

Cette page fait partie du **Pack Flotte**. Le menu `Maintenance` n'apparaît que si la gestion de flotte est active dans votre espace.

Le pack vous intéresse ? **[Contactez-nous](https://themeryspro.com/#contact)**.

:::

## Accéder à la page

Dans le menu de gauche, cliquez sur `Maintenance`.

## Structure de la page

![Page Maintenance avec les chiffres de la flotte, l'état global, les alertes et les prochaines interventions](/img/maintenance-structure.webp)

- Les chiffres de la flotte (1) : véhicules en service, en maintenance, hors service, et cycles en retard. Cliquez sur `Consulter la liste` pour voir le détail.
- L'état global de la maintenance (2) répartit vos interventions selon leur avancement.
- Les alertes (3) signalent les échéances datées : assurance, visite technique ou taxe.
- Les prochaines interventions (4) indiquent le temps restant avant chaque échéance.

Plus bas, les onglets `Relevés`, `Interventions` et `Conducteurs` ouvrent les listes détaillées.

Les conducteurs ont leur propre page : **[Conducteurs](./conducteurs.md)**.

Pour en savoir plus sur les `tableaux de liste`, consultez la **[documentation](../outils/tableaux.md)** dédiée.

## Relevé, cycle ou intervention ?

- Un **relevé** enregistre le compteur d'un véhicule à une date donnée.
- Un **cycle** est un entretien qui revient régulièrement, par exemple une vidange tous les 10 000 km.
- Une **intervention** est le travail réellement effectué sur le véhicule.

Les relevés font avancer les cycles suivis en kilomètres ou en heures, et les cycles vous disent quand intervenir.

## Enregistrer un relevé

Ouvrez l'onglet `Relevés`.

![Liste des relevés avec les onglets, le bouton Créer et la ligne de création rapide](/img/maintenance-releves.webp)

1. Vérifiez que vous êtes sur l'onglet `Relevés` (1).
2. Cliquez sur `+ Créer` (2), ou sur `Création rapide` (3) pour saisir le relevé directement dans le tableau.
3. Choisissez le véhicule et le type de relevé, kilométrage ou heure, puis saisissez la valeur du compteur.

Le compteur du véhicule est mis à jour. Si la valeur est inférieure au compteur actuel, ou très supérieure, **THEMERYS Pro** vous demande de confirmer.

:::note

Un relevé ne se modifie pas. En cas d'erreur, un administrateur ou un responsable peut l'annuler. L'annulation est définitive.

:::

## Suivre les cycles

Ouvrez l'onglet `Interventions`, puis `Cycles`.

![Liste des cycles avec l'onglet Cycles, la prochaine étape et le menu d'actions](/img/maintenance-cycles.webp)

- L'onglet `Cycles` (1) liste les entretiens réguliers, les plus urgents repérés par un point de couleur.
- La colonne `Prochaine étape` (2) donne le compteur ou la date à ne pas dépasser.
- La flèche (3) permet de modifier, dupliquer ou désactiver le cycle.

Les repères à connaître :

- **point rouge** : l'intervention est en retard ;
- **point orange** : l'échéance est proche ;
- **cloche grise** : une alerte est prévue pour ce cycle.

### Créer un cycle

Cliquez sur `+ Créer`.

![Formulaire de création d'un cycle d'intervention](/img/maintenance-cycle-creation.webp)

1. **L'entretien** (1) : choisissez le type, le véhicule et le composant concerné, puis donnez un sujet.
2. **La fréquence** (2) : indiquez l'intervalle et la valeur de la dernière intervention. La prochaine se calcule toute seule.
3. **L'alerte** (3) : choisissez combien de temps à l'avance vous voulez être prévenu, en kilomètres, en heures ou en mois selon le type.

Le type `Maintenance` se suit en kilomètres ou en heures. Les types `Assurance`, `Visite technique` et `Paiement taxe` se suivent en mois, avec une date d'échéance.

:::tip

Le même entretien concerne plusieurs véhicules ? Créez le cycle une fois, puis utilisez `Dupliquer`. Le type et le véhicule d'un cycle enregistré ne peuvent plus être modifiés.

:::

## Gérer les interventions

Ouvrez l'onglet `Interventions`, puis `Opérations`.

![Liste des interventions avec les filtres par état, la colonne État et le menu d'actions](/img/maintenance-interventions.webp)

- Les boutons d'état (1) filtrent la liste.
- La colonne `État` (2) montre l'avancement de chaque intervention.
- La flèche (3) ouvre les actions disponibles selon l'état.

### Créer une intervention

Cliquez sur `+ Créer`. Renseignez le type, le véhicule, le sujet et la date de début, puis le responsable si besoin. Vous pouvez aussi noter les pièces remplacées ou retirées et joindre des documents : photos, reçus, quitus.

Une fois l'intervention enregistrée, ajoutez ses coûts avec `Dépenses / coûts`, dans le menu de la ligne.

### De la programmation à la clôture

1. **Programmé** : l'intervention est prévue. Cliquez sur `Commencer` quand le travail démarre.
2. **En cours** : le travail est lancé. Cliquez sur `Marquer comme Exécutée` quand il est fini : le rapport de fin d'intervention s'ouvre.
3. **Exécuté** : le rapport est rempli, avec les compteurs relevés et les cycles à réinitialiser si besoin. Il attend votre validation.
4. **Terminé** : cliquez sur `Boucler l'intervention` pour valider le rapport. Les cycles choisis repartent alors pour un tour.

Une erreur dans une intervention exécutée ? `Remettre En cours` la rouvre, mais **supprime son rapport**.

:::warning

Boucler une intervention est **irréversible** : plus aucune modification, annulation ou dépense n'est possible. Enregistrez toutes les dépenses **avant** de marquer l'intervention comme exécutée.

:::

## Traiter une alerte

Dans le bloc `Alertes`, cliquez sur `Afficher tout`, puis ouvrez le menu de l'alerte.

- `Programmer une intervention` prépare le travail à faire.
- `Marquer comme lue` indique que vous en avez pris connaissance.
- `Marquer comme traitée` indique que l'échéance est réglée, par exemple une assurance renouvelée. La prochaine date est recalculée.

L'alerte d'un permis de conduire disparaît quand le permis est renouvelé ou désactivé.
