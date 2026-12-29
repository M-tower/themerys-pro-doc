---
sidebar_position: 5
description: Enregistrez le retour des articles loués, en une ou plusieurs fois, et remettez-les en stock avec les bons de retour de THEMERYS Pro.
---

# Retours de location

Enregistrez les articles loués que vos clients vous rendent : ils reviennent en stock et vous savez ce qu'il reste à récupérer.

:::info

Cette page concerne uniquement les **locations**. Pour un article vendu puis rendu par un client, voir **[Remettre en stock un article vendu](#remettre-en-stock-un-article-vendu)**.

:::

## Accéder à la liste

Dans le menu de gauche, cliquez sur `Stocks`, puis sur `Retour de location`.

La barre de filtre choisit la période. Voir **[La barre de filtre](../outils/barre-de-filtre.md)**. Pour en savoir plus sur les `tableaux de liste`, consultez la **[documentation](../outils/tableaux.md)** dédiée.

## Créer un bon de retour

La location doit d'abord avoir un **[bon de sortie](./bons-sortie.md)**. Cliquez ensuite sur `+ Créer`.

![Formulaire d'un bon de retour avec le bon de sortie de la location, la quantité, les lots et le reste à retourner](/img/v350-bons-retour-creation.webp)

1. Vérifiez la date et choisissez le bon de sortie de la location (1). La composition se remplit avec ce qu'il reste à retourner.
2. Corrigez la quantité (2) si le client n'a pas tout rendu. Le `Reste à retourner` (3) se met à jour.
3. Cliquez sur le nombre de lots (4) pour voir dans quels lots les articles reviennent.
4. Cliquez sur `Enregistrer`.

Modifier les quantités pour un retour partiel est réservé aux formules payantes.

:::note

Le retour est refusé s'il dépasse ce qui est sorti avec ce bon et n'a pas encore été rendu.

:::

## Suivre les retours attendus

Dans **[Inventaires](./inventaires.md#fil-dattente)**, l'onglet `Fil d'attente` liste les retours attendus avec leur date. Un point rouge signale un retard.

## Consulter un bon

Cliquez sur la ligne pour afficher et imprimer le bon. Son menu permet aussi de `Consulter la facture à l'origine` et de `Retrouver dans le journal` les mouvements du bon.

## Corriger ou annuler un bon

Un bon enregistré ne se modifie pas et ne se supprime pas. En cas d'erreur, annulez-le puis créez-en un autre.

1. Dans le menu du bon, cliquez sur `Annuler`. Seuls un administrateur ou un responsable voient cette option.
2. Indiquez le motif de l'annulation.
3. Confirmez.

:::warning

L'annulation est **irréversible**. Les quantités sont retirées du stock et redeviennent à retourner. Elle est refusée si les articles rendus ont déjà été utilisés.

:::

## Remettre en stock un article vendu

Un client vous rend un article acheté ? Vous pouvez enregistrer une entrée libre avec `Stocks`, puis `Entrées & Sorties libres`. Voir **[Entrées et sorties libres](./mouvements-libres.md)**.

Cette entrée corrige le stock, mais ne change pas la facture.
