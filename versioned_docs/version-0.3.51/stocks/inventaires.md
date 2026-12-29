---
sidebar_position: 2
description: Suivez vos quantités en stock, les lots, les mouvements et les livraisons en attente, et vérifiez la cohérence de votre stock dans THEMERYS Pro.
---

# Inventaires

Voyez en un écran ce que vous avez en stock, ce qui manque et ce qui reste à livrer ou à recevoir.

## Accéder à la page

Dans le menu de gauche, cliquez sur `Stocks`, puis sur `Inventaires`.

## Structure de la page

![Page Inventaires avec les indicateurs, les onglets, les quantités disponibles, la colonne État et le menu d'actions](/img/v350-inventaires-etat.webp)

- Les indicateurs (1) comptent les lots expirés, les stocks en état critique, les stocks en alerte, les réceptions et les livraisons en attente. Cliquez sur le lien d'un indicateur pour voir le détail.
- Les onglets (2) sont `Etat des stocks`, `Fil d'attente`, `Lots` et `Journal`.

Pour en savoir plus sur les `tableaux de liste`, consultez la **[documentation](../outils/tableaux.md)** dédiée.

## Etat des stocks

Cet onglet donne une ligne par article. Seuls les articles dont l'option `Activer la gestion de stock` est activée y figurent. Voir **[Articles & Prestations](../articles-prestations.md)**.

- `Qté dispo.` (3) : la quantité disponible.
- `À recevoir` et `À livrer` : ce que vous attendez de vos fournisseurs et ce que vous devez à vos clients.
- `Lots actifs` et `Valeur` : le nombre de lots et la valeur du stock.
- `État` (4) :
  - `En stock` : la quantité est suffisante ;
  - `Seuil atteint` : la quantité est au `Seuil d'Alerte` de l'article, ou en dessous ;
  - `Critique` : la quantité est à la `Qté minimale` de l'article, ou en dessous.

La flèche (5) permet de :

- `Consulter les lots` de l'article ;
- `Consulter le journal` de ses mouvements ;
- `Retrouver dans la liste des articles` ;
- `Ajuster le stock final`, avec un **[bon d'ajustement](./bons-ajustement.md)**.

## Fil d'attente

Une facture qui contient des articles crée des livraisons en attente. Une dépense `Achat de marchandise` crée des réceptions en attente. Une location crée une sortie, puis un retour.

![Onglet Fil d'attente avec les quantités commandées et traitées, l'état, les options et le menu d'actions](/img/v350-inventaires-attente.webp)

- `Q. Cmdée` et `Q. Traitée` (1) comparent la quantité commandée à celle déjà livrée, reçue ou retournée.
- `État` (2) indique :
  - `Attente...` : il reste une quantité à traiter ;
  - `Traitée` : tout est livré, reçu ou retourné ;
  - `Anomalie` : la quantité traitée dépasse la quantité commandée.
- La flèche (3) ouvre la facture ou la dépense d'origine, et les bons correspondants.

Pour une location, un point orange signale une date proche et un point rouge un retard.

### Vider la file d'attente

Le menu `Options` (4) permet de retirer toutes les entrées, toutes les sorties ou toutes les locations en attente.

:::warning

Cette action est **irréversible**. Les factures ou les dépenses concernées sont marquées comme livrées, sans qu'aucun bon soit créé.

:::

## Lots

Un lot regroupe des articles identiques rangés au même emplacement, avec leur date d'arrivée et leur date d'expiration éventuelle. Un même article peut avoir plusieurs lots.

![Onglet Lots avec le bouton Vérifier le stock, les quantités, les dates, l'état et le menu d'actions](/img/v350-inventaires-lots.webp)

- `Qté départ` et `Qté dispo.` (1) : la quantité à la création du lot et celle qui reste.
- `Arrivée` et `Exp` (2) : les dates d'arrivée et d'expiration.
- `État` (3) : lot actif, épuisé ou expiré.

Les lots ne se créent pas ici. Ils se créent avec un **[bon de réception](./bons-reception.md)**, un **[bon de transfert](./bons-transfert.md)** ou un **[bon d'ajustement](./bons-ajustement.md)**.

Dans le menu de la ligne (4) :

- `Modifier` change l'emplacement, le numéro ou les dates du lot. L'article ne peut pas être changé. Vérifiez la `Date expiration` avant d'enregistrer ;
- `Restaurer` remet en service un lot expiré qui contient encore des articles. Sa date d'expiration est retirée ;
- `Consulter le journal` affiche les mouvements.

### Vérifier le stock

`Vérifier le stock` (5) compare chaque lot à la somme de ses mouvements. Ce bouton est réservé aux administrateurs et aux responsables.

![Fenêtre Vérification du stock avec le résumé, l'écart d'un lot, son origine probable et le lien Ajuster ce lot](/img/v350-inventaires-verification.webp)

1. Lisez le résumé (1) : lots vérifiés, écarts et lots en négatif.
2. Pour chaque lot en écart, comparez la quantité affichée à la quantité calculée (2).
3. Consultez l'`Origine probable` (3).
4. Cliquez sur `Ajuster ce lot` (4) pour corriger avec un bon d'ajustement.

La vérification ne modifie rien. Si tout est juste, le message « Aucun écart » s'affiche.

:::note

Un lot peut être en négatif sans écart. Les sorties depuis les écrans de stock sont refusées sur ce lot tant qu'il n'a pas été ajusté.

:::

## Journal

Le journal liste tous les mouvements de stock :

- la date et l'heure, l'article et l'opération ;
- d'où vient l'article (`De`) et où il va (`Vers`) ;
- la quantité `Avant`, la quantité déplacée et la quantité `Après` ;
- le numéro du bon (`# doc. source`).

Pour ouvrir le bon, choisissez `Consulter le document à l'origine` dans le menu de la ligne.
