---
sidebar_position: 1
slug: /vehicules-pieces
description: Enregistrez vos véhicules, suivez leur état, consultez leur fiche technique et leur plan, et gérez vos pièces détachées dans THEMERYS Pro.
---

# Véhicules & pièces

Retrouvez tous vos véhicules et vos pièces détachées au même endroit, avec leur état et leurs caractéristiques.

:::info

Cette page fait partie du **Pack Flotte**. Le menu `Véhicules` n'apparaît que si la gestion de flotte est active dans votre espace.

Le pack vous intéresse ? **[Contactez-nous](https://themeryspro.com/#contact)**.

:::

## Accéder à la page

Dans le menu de gauche, cliquez sur `Véhicules`.

## Structure de la page

![Liste des véhicules avec les onglets, le bouton Créer, les caractéristiques et le menu d'actions](/img/v351-vehicules-structure.webp)

- Les onglets `Véhicules` et `Stocks de pièces` (1) font passer d'une liste à l'autre.
- Le bouton `+ Créer` (2) ajoute un véhicule.
- La colonne `Caractéristiques` (3) résume la situation de chaque véhicule par des icônes. Faites défiler le tableau vers la droite si elle n'est pas visible.
- La flèche (4) ouvre le menu d'actions du véhicule.

Dans `Options`, sous `Colonnes affichées`, choisissez les colonnes visibles : l'année, les compteurs ou le conducteur.

Pour en savoir plus sur les `tableaux de liste`, consultez la **[documentation](../outils/tableaux.md)** dédiée.

### Lire les icônes

Survolez une icône pour afficher sa signification. Les plus courantes :

- **bus barré, en rouge** : le véhicule est hors service ;
- **remorque, en vert** : le véhicule est à louer ;
- **étiquette, en vert** : le véhicule est à vendre ;
- **outils, en violet** : des pièces sont enregistrées sur le véhicule ;
- **trombone, en violet** : des fichiers sont attachés.

## Ajouter un véhicule

Cliquez sur `+ Créer`, puis remplissez le formulaire.

![Formulaire d'ajout d'un véhicule](/img/vehicules-creation-form.webp)

1. **Détails** : choisissez le modèle et donnez un nom au véhicule.
2. **Caractéristiques** : indiquez si le véhicule est à vendre, à louer ou à ne pas vendre, puis choisissez sa catégorie. Elle est obligatoire.
3. **Attributs** : renseignez l'immatriculation, le numéro de châssis, l'année, le carburant et le chauffeur.

:::tip

Saisissez le **kilométrage actuel** ou l'**horamètre actuel** dès la création. Ces valeurs sont nécessaires pour gérer des cycles d'interventions, par exemple une vidange tous les 10 000 km.

:::

:::note

Les champs marqués par un `*` sont obligatoires. Laissez `::auto::` dans `Référence` pour que **THEMERYS Pro** la génère.

:::

Vous avez déjà une liste de véhicules ? Importez-la avec un fichier Excel (`.xlsx`), depuis `Paramètres > AUTRES`.

## Agir sur un véhicule

Cliquez sur la flèche au bout de la ligne.

![Menu d'actions d'un véhicule](/img/vehicules-actions.webp)

- `Fiche technique` affiche le résumé complet du véhicule.
- `Plan du véhicule` montre l'état de ses composants.
- `Modifier` et `Dupliquer` rouvrent ou copient sa fiche.
- `Mettre hors service` et `Retirer de la flotte` changent sa situation.
- `Relevés kilométrage / horamètre`, `Cycles d'interventions` et `Interventions` ouvrent son suivi d'entretien dans un nouvel onglet. Voir la page **[Maintenance](./maintenance.md)**.

### Hors service ou retiré de la flotte ?

**Mettre hors service** signale un véhicule qui ne peut pas rouler. Il n'est jamais remis en service automatiquement : utilisez `Remettre en service`. Ces deux actions sont réservées aux administrateurs et aux responsables.

**Retirer de la flotte** désactive un véhicule que vous n'utilisez plus.

:::warning

Un véhicule retiré de la flotte ne peut plus être associé à de nouvelles opérations. Ses cycles de maintenance sont suspendus et ses interventions programmées sont **annulées**. Les cycles reprennent quand vous cliquez sur `Remettre dans la flotte`.

:::

## Consulter la fiche technique

La fiche réunit les caractéristiques du véhicule, ses relevés, ses performances, ses dernières interventions et ses pièces.

![Fiche technique d'un véhicule](/img/vehicules-fiche-technique.webp)

Les boutons en haut de la fenêtre permettent de l'imprimer, de la modifier ou de la partager par lien ou par code QR.

## Consulter le plan du véhicule

Le plan situe chaque composant sur le véhicule et montre son état.

![Plan d'un véhicule avec ses composants numérotés](/img/vehicules-plan.webp)

- Les compteurs (1) donnent le nombre de composants `OK`, en `Alerte` et en `Panne`.
- `Consultation` et `Modifier les points` (2) changent de mode. En modification, glissez un point pour le déplacer.
- La liste (3) reprend les composants du plan. Cliquez sur l'un d'eux pour voir son statut et ses pièces.
- Les composants qui ne sont pas encore sur le plan (4) s'ajoutent avec `Placer`.

Le statut d'un composant se calcule tout seul :

- **Alerte** : une pièce fuit, ou un cycle de maintenance arrive bientôt à échéance ;
- **Panne** : une pièce est abîmée ou retirée, ou un cycle de maintenance est en retard.

## Gérer les pièces détachées

L'onglet `Stocks de pièces` liste vos pièces, avec la quantité disponible et le coût unitaire.

![Liste des pièces détachées](/img/v351-pieces-liste.webp)

Cliquez sur `+ Créer` pour ajouter une pièce, ou sur `Création rapide` pour la saisir directement dans le tableau.
