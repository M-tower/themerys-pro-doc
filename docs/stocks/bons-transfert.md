---
sidebar_position: 7
description: Déplacez des articles d'un emplacement ou d'un entrepôt à un autre, sans changer la quantité totale, avec les bons de transfert de THEMERYS Pro.
---

# Bons de transfert

Déplacez des articles d'un emplacement à un autre en gardant la trace de chaque mouvement. La quantité totale de l'article ne change pas.

## Accéder à la liste

Dans le menu de gauche, cliquez sur `Stocks`, puis sur `Transferts internes`.

La barre de filtre choisit la période. Voir **[La barre de filtre](../outils/barre-de-filtre.md)**. Pour en savoir plus sur les `tableaux de liste`, consultez la **[documentation](../outils/tableaux.md)** dédiée.

## Créer un bon

Cliquez sur `+ Créer`.

![Formulaire d'un bon de transfert avec le motif, la quantité, les lots de départ et de destination et le bouton Article](/img/v350-bons-transfert-creation.webp)

1. Vérifiez la date et décrivez l'opération. Vous pouvez cliquer sur un motif proposé (1) : `Réaménagement` ou `Mise à disposition`.
2. Cliquez sur `Article` (2), choisissez le nombre de lignes et validez.
3. Choisissez l'article et saisissez la quantité à déplacer (3).
4. Cliquez sur les lots de la colonne `Départ → Destination` (4) pour indiquer où vont les articles.

![Fenêtre des lots d'un transfert avec les lots de départ et l'emplacement de destination](/img/v350-bons-transfert-lots.webp)

5. Sous `Transfert depuis` (1), vérifiez le lot de départ et la quantité.
6. Sous `Vers` (2), choisissez l'emplacement de destination (3). Un nouveau lot y sera créé.
7. Fermez la fenêtre, puis cliquez sur `Enregistrer`.

:::note

Le transfert est refusé si la quantité dépasse le stock disponible, ou si la quantité de départ est différente de celle d'arrivée.

:::

L'emplacement n'existe pas encore ? Créez-le dans **[Entrepôts](./entrepots.md#créer-un-emplacement)**.

## Consulter un bon

Cliquez sur la ligne pour afficher et imprimer le bon. `Retrouver dans le journal`, dans son menu, affiche ses mouvements.

## Corriger ou annuler un bon

Un bon enregistré ne se modifie pas et ne se supprime pas. En cas d'erreur, annulez-le puis créez-en un autre.

1. Dans le menu du bon, cliquez sur `Annuler`. Seuls un administrateur ou un responsable voient cette option.
2. Indiquez le motif de l'annulation.
3. Confirmez.

:::warning

L'annulation est **irréversible**. Les quantités retournent dans les lots de départ. Les lots créés à la destination ne sont pas supprimés. L'annulation est refusée si les articles déplacés ont déjà été utilisés.

:::
