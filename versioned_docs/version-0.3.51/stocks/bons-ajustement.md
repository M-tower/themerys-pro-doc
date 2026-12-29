---
sidebar_position: 9
description: Corrigez vos quantités en stock après un comptage, une casse ou une erreur, et gardez le motif de chaque correction dans THEMERYS Pro.
---

# Bons d'ajustement

Mettez les quantités de **THEMERYS Pro** en accord avec ce que vous avez réellement en stock.

## Accéder à la liste

Dans le menu de gauche, cliquez sur `Stocks`, puis sur `Ajustements`.

La barre de filtre choisit la période. Voir **[La barre de filtre](../outils/barre-de-filtre.md)**. Pour en savoir plus sur les `tableaux de liste`, consultez la **[documentation](../outils/tableaux.md)** dédiée.

## Créer un bon

Cliquez sur `+ Créer`.

![Formulaire d'un bon d'ajustement avec les motifs proposés, le bouton Article, la quantité comptée, les lots et la différence](/img/v350-bons-ajustement-creation.webp)

1. Vérifiez la date et décrivez l'opération. Vous pouvez cliquer sur un motif proposé (1) : `Inventaire physique`, `Avarie ou casse` ou `Correction`.
2. Cliquez sur `Article` (2), choisissez le nombre de lignes et validez.
3. Choisissez l'article et saisissez la `Qté actuelle en stock` (3) : la quantité que vous avez comptée, pas la différence.
4. Si l'article a plusieurs lots, cliquez sur leur nombre (4) et indiquez la quantité comptée dans chacun.
5. Vérifiez la différence (5), puis cliquez sur `Enregistrer`.

:::tip

Vous partez d'un article précis ? Dans **[Inventaires](./inventaires.md#etat-des-stocks)**, ouvrez le menu de l'article et choisissez `Ajuster le stock final`. Le bon s'ouvre avec l'article déjà choisi.

:::

## Quand utiliser un ajustement ?

- Après un comptage de votre stock.
- Pour une perte ou une casse. Voir **[Avaries et casse](./bons-avarie.md)**.
- Pour corriger un écart trouvé avec **[Vérifier le stock](./inventaires.md#vérifier-le-stock)**.

Pour une livraison ou un achat, utilisez plutôt un **[bon de sortie](./bons-sortie.md)** ou un **[bon de réception](./bons-reception.md)**.

## Consulter un bon

Cliquez sur la ligne pour afficher et imprimer le bon. `Retrouver dans le journal`, dans son menu, affiche ses mouvements.

## Corriger ou annuler un bon

Un bon enregistré ne se modifie pas et ne se supprime pas. En cas d'erreur, annulez-le puis créez-en un autre.

1. Dans le menu du bon, cliquez sur `Annuler`. Seuls un administrateur ou un responsable voient cette option.
2. Indiquez le motif de l'annulation.
3. Confirmez.

:::warning

L'annulation est **irréversible**. La correction est retirée du stock : ce qui avait été ajouté est enlevé, ce qui avait été enlevé revient. Elle est refusée si des articles ajoutés par ce bon ont déjà été utilisés.

:::

Pour annuler plusieurs bons à la fois, ouvrez `Options`, puis `Actions groupées`.
